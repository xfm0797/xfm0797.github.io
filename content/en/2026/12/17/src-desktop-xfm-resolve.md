---
lang: en
translationKey: src-desktop-xfm-resolve
title: Source notes D03 | internal/xfm/resolve.go: where to find the xfmpress CLI
date: 2026-12-17 19:40:00
description: Reading resolve.go — the Launcher abstraction and its five-level lookup order (manual hint, site bin, node_modules, xfm on PATH, npm global directory), plus how launcherFor decides between "node runs a script" and "execute directly" by extension.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

The `internal/xfm` package is the adapter between the desktop app and the xfmpress engine. `resolve.go` handles the first job: **deciding which executable to run and which leading arguments to pass**. The result is a `Launcher`, and every later command derives from it.

## What it depends on

```go
// Launcher separates "how to invoke" from "what is invoked":
// either `node /path/to/bin/xfm.js` or a native xfm binary found on PATH
type Launcher struct {
	Exe    string   // node executable, or the xfm binary itself
	Prefix []string // leading arguments, e.g. the path to bin/xfm.js
	Origin string   // human-readable location, shown in the UI and errors
}

func (l Launcher) String() string {
	return strings.Join(append([]string{l.Exe}, l.Prefix...), " ")
}

func (l Launcher) Command(ctx context.Context, args ...string) *exec.Cmd {
	all := make([]string, 0, len(l.Prefix)+len(args))
	all = append(all, l.Prefix...)
	all = append(all, args...)
	return exec.CommandContext(ctx, l.Exe, all...)
}
```

Flattening "interpreter + script" into `Exe + Prefix` means upper layers never need to know whether they are running a JS script installed globally by npm or a native binary for some platform: `Command(ctx, "build", dir)` works for both.

## Design decisions

`Resolve(hint, roots...)` searches from most specific to least:

1. **The user's `cliHint`**: the `bin/xfm.js`, directory or executable set in the settings dialog.
2. **Each root in `roots`**: `bin/xfm.js` (source checkout) and `node_modules/xfmpress/bin/xfm.js` (project-local dependency).
3. **`xfm` on PATH**: `exec.LookPath("xfm")`, which covers the command shim npm creates on global install.
4. **npm's global directory**: first ask `npm root -g`, then guess `node_modules` next to the node binary.
5. If nothing is found, the error message lists every path that was tried.

Step 4 has two sources for a reason: `npm root -g` needs npm on PATH and able to run (8-second timeout); `globalNodeModules()` only guesses from the node binary's location and **never spawns npm**, covering the case where Node was just installed, PATH is stale, but `npm install -g` has already put the package in place.

## Key code

### 1. Collecting candidates and validating each

```go
var candidates []string
if hint != "" {
	candidates = append(candidates, hint)
}
for _, root := range roots {
	if root == "" {
		continue
	}
	candidates = append(candidates,
		filepath.Join(root, "bin", "xfm.js"),
		filepath.Join(root, "node_modules", "xfmpress", "bin", "xfm.js"),
	)
}

var tried []string
for _, candidate := range candidates {
	abs, err := filepath.Abs(candidate)
	if err != nil {
		abs = candidate
	}
	tried = append(tried, abs)   // record regardless of outcome so failures can show it
	if launcher, ok := launcherFor(abs); ok {
		return launcher, nil
	}
}
```

`tried` is the most practical detail here: instead of "not found", the user sees "I looked in these seven places", which usually reveals a wrong `cliHint` directory immediately.

### 2. launcherFor: dispatch by extension

```go
func launcherFor(path string) (Launcher, bool) {
	info, err := os.Stat(path)
	if err != nil || info.IsDir() {
		return Launcher{}, false
	}
	switch strings.ToLower(filepath.Ext(path)) {
	case ".js", ".mjs", ".cjs":
		node, err := FindNode()
		if err != nil {
			return Launcher{}, false   // a script without node is unusable
		}
		return Launcher{Exe: node, Prefix: []string{path}, Origin: filepath.Dir(path)}, true
	case ".exe", ".cmd", ".bat":
		return Launcher{Exe: path, Origin: filepath.Dir(path)}, true
	}
	return Launcher{}, false
}
```

Note that `cliHint` cannot usefully point at a directory: `os.Stat` returns `IsDir` and this rejects it. In practice people enter `bin/xfm.js` itself, which is what the settings placeholder suggests.

### 3. The global directory: two routes

```go
// npm root -g may fail (stale PATH, npm not on PATH), so also probe node_modules
// next to the node binary — where a fresh `npm i -g` lands
seen := map[string]bool{}
for _, dir := range []string{npmGlobalRoot(), globalNodeModules()} {
	if dir == "" || seen[dir] {
		continue
	}
	seen[dir] = true
	cli := filepath.Join(dir, "xfmpress", "bin", "xfm.js")
	tried = append(tried, cli)
	if launcher, ok := launcherFor(cli); ok {
		return launcher, nil
	}
}
```

```go
func globalNodeModules() string {
	node, err := FindNode()
	if err != nil || node == "" {
		return ""
	}
	dir := filepath.Dir(node)
	if runtime.GOOS == "windows" {
		return filepath.Join(dir, "node_modules")                    // Windows: C:\Program Files\nodejs\node_modules
	}
	return filepath.Clean(filepath.Join(dir, "..", "lib", "node_modules")) // Unix: /usr/local/lib/node_modules
}
```

The `seen` map matters: when `npm root -g` works it usually returns the same directory as `globalNodeModules()`, and deduplicating avoids a pointless `os.Stat`.

### 4. The failure message

```go
return Launcher{}, fmt.Errorf(
	"找不到 xfmpress 命令行。已尝试：\n  %s\n\n请安装：npm i -g xfmpress，或在设置里指定 bin/xfm.js 路径",
	strings.Join(tried, "\n  "),
)
```

## Details that are easy to miss

- **`npmGlobalRoot()` uses `FindNpm("")` rather than `exec.LookPath("npm")`** because the former prefers `npm-cli.js` next to node, so it still works on a fresh install where npm is not on PATH yet.
- **`findNode()` is a lowercase private alias of `FindNode()`**; the comment says "kept for tests and callers inside this package". It was the implementation before being extracted into `toolchain.go`, and the wrapper stayed so tests did not need mass signature changes.
- **`Resolve` does not fail hard when `cliHint` is broken.** The hint is only the first candidate; if it is missing, resolution keeps going. That is forgiving, but it also means a wrong path can still end in "auto-detected successfully" rather than "the path you entered is invalid" — worth remembering when debugging.
- **`Origin` currently only feeds `Launcher.String()`**, but it carries the "where did this launcher come from" semantics, ready for a UI that distinguishes manual / PATH / npm global without changing the struct.

## Further reading

- [Source notes D04 | internal/xfm/runner.go](/en/2026/12/17/src-desktop-xfm-runner/)
- [Source notes D05 | internal/xfm/toolchain.go](/en/2026/12/17/src-desktop-xfm-toolchain/)
- [XFM Desktop guide](/en/2026/12/17/xfmpress-desktop/)
