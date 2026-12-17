---
lang: en
translationKey: src-desktop-app-npm
title: Source notes D13 | internal/app/npm_*.go: why you cannot exec npm directly on Windows
date: 2026-12-17 19:40:00
description: Reading npm_windows.go and npm_other.go — the double-quoting problem with npm.cmd, why node + npm-cli.js is preferred, why the fallback assembles SysProcAttr.CmdLine by hand, quoteCmdArg's simple escaping rules, and the one-line implementation for non-Windows platforms.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`npm_windows.go` and `npm_other.go` are two sides of one problem: **when running `npm install / uninstall` inside a site directory, npm is an `npm.cmd` batch file on Windows and a script or symlink on Unix**. Go's `exec.Command` has a set of well-known quoting pitfalls with batch files, and these files work around them.

## What it depends on

```go
// npm_windows.go
//go:build windows
package app

// npmCommand avoids the quirks of cmd.exe batch-file quoting on Windows.
// Prefer running npm's CLI script with node; fall back to an explicit
// SysProcAttr.CmdLine (cmd.exe uses a different unquoting algorithm).
func npmCommand(ctx context.Context, npm string, args []string) (*exec.Cmd, error) {
	lower := strings.ToLower(npm)
	if strings.HasSuffix(lower, ".cmd") || strings.HasSuffix(lower, ".bat") {
		cli := filepath.Join(filepath.Dir(npm), "node_modules", "npm", "bin", "npm-cli.js")
		if _, err := os.Stat(cli); err == nil {
			node, err := nodeExecutable()
			if err == nil {
				return exec.CommandContext(ctx, node, append([]string{cli}, args...)...), nil
			}
		}
		line := "cmd.exe /c \"" + quoteCmdArg(npm)
		for _, arg := range args {
			line += " " + quoteCmdArg(arg)
		}
		line += "\""
		cmd := exec.CommandContext(ctx, "cmd.exe")
		cmd.SysProcAttr = &syscall.SysProcAttr{CmdLine: line}
		return cmd, nil
	}
	return exec.CommandContext(ctx, npm, args...), nil
}
```

```go
// npm_other.go
//go:build !windows
package app

func npmCommand(ctx context.Context, npm string, args []string) (*exec.Cmd, error) {
	return exec.CommandContext(ctx, npm, args...), nil
}
```

## Design decisions

1. **Prefer `node + npm-cli.js`.** The real npm is `node_modules\npm\bin\npm-cli.js` next to `C:\Program Files\nodejs\npm.cmd`; running it with node sidesteps cmd.exe quoting entirely and is immune to security software blocking `npm.cmd`. This mirrors `FindNpm` in `internal/xfm/toolchain.go`, but here it handles the case where `packages.go` obtained a `.cmd` from `npmExecutable()`.
2. **The fallback assembles `CmdLine` itself.** When Go invokes `cmd.exe` on Windows its argument escaping does not match cmd.exe's own unquoting, and a classic symptom is a path with spaces splitting into several arguments. Assigning `SysProcAttr.CmdLine` directly bypasses Go's escaping, and `quoteCmdArg` builds the whole line using cmd.exe's rules.
3. **Non-Windows needs nothing special.** npm is an ordinary executable (on macOS/Linux usually a symlink to a shell wrapper for `npm-cli.js`), so `exec.CommandContext` works out of the box.

## Key code

### 1. Why check for `.cmd` / `.bat`

```go
lower := strings.ToLower(npm)
if strings.HasSuffix(lower, ".cmd") || strings.HasSuffix(lower, ".bat") {
```

`npmExecutable()` (packages.go) may return `npm`, `npm.cmd` or the hard-coded `C:\Program Files\nodejs\npm.cmd`. Only the latter two are batch files needing the special path; if someone has an `npm.exe` (some toolchains ship one), the final ordinary branch handles it.

### 2. quoteCmdArg: quote only when needed

```go
func quoteCmdArg(value string) string {
	if value != "" && !strings.ContainsAny(value, " \t\"") {
		return value
	}
	return `"` + strings.ReplaceAll(value, `"`, `\"`) + `"`
}
```

The empty string still gets `""` (dropping it would change the argument count). Arguments containing spaces, tabs or quotes are wrapped whole, with inner `"` turned into `\"`. It is a deliberately simplified implementation that ignores `%VAR%` expansion, `^` escaping and trailing backslashes — package names and `--` flags are character-validated earlier in `packages.go`, so none of those reach here.

### 3. Hand-assembling CmdLine

```go
line := "cmd.exe /c \"" + quoteCmdArg(npm)
for _, arg := range args {
	line += " " + quoteCmdArg(arg)
}
line += "\""
cmd := exec.CommandContext(ctx, "cmd.exe")
cmd.SysProcAttr = &syscall.SysProcAttr{CmdLine: line}
return cmd, nil
```

The outer pair of quotes around everything after `cmd.exe /c` is the classic cmd.exe form: `cmd /c "a b c"` runs `a b c` rather than just `a`. `exec.CommandContext(ctx, "cmd.exe")` passes no arguments because the whole line is already in `CmdLine`; passing args too would make Go append them a second time.

### 4. nodeExecutable: only in this file

```go
func nodeExecutable() (string, error) {
	if path, err := exec.LookPath("node"); err == nil {
		return path, nil
	}
	home, _ := os.UserHomeDir()
	for _, candidate := range []string{
		`C:\Program Files\nodejs\node.exe`,
		filepath.Join(home, "AppData", "Roaming", "nvm", "current", "node.exe"),
	} {
		if _, err := os.Stat(candidate); err == nil {
			return candidate, nil
		}
	}
	return "", fmt.Errorf("找不到 node，请先安装 Node.js 18+")
}
```

Functionally it overlaps with `FindNode` in `internal/xfm/toolchain.go`, but they live in different packages; `app` deliberately avoids importing `xfm`'s node lookup to keep `packages.go` dependencies minimal, at the price of one duplicate implementation. Its candidate list is also shorter than `FindNode`'s (no scoop, no Volta).

## Details that are easy to miss

- **`npmCommand` returns an `*exec.Cmd` instead of running it**, because the caller `runNpm` still has to set `cmd.Dir = root`, attach `CombinedOutput()` and call `HideWindow`; this function only builds.
- **A missing `.cmd` path is not reported early.** `FindNpm` and `npmExecutable` only check existence with `os.Stat`; if the file disappears before the run, the error comes from `cmd.Run()` and `runNpm` wraps it as "npm 执行失败".
- **Why `packages.go` does not use `xfm.Runtime`.** `Runtime` targets the xfmpress CLI: working directory and argument assembly revolve around `xfm` subcommands. An in-site `npm install` needs the site directory as cwd and has no `xfm` prefix, so it goes through the lighter `runNpm`.
- **`strings.ToLower` folds path case.** Windows paths are case-insensitive and lowercasing before checking the suffix is necessary; the `npm` value itself is kept unchanged so case-sensitive semantics elsewhere are not broken.

## Further reading

- [Source notes D10 | internal/app/packages.go](/en/2026/12/17/src-desktop-app-packages/)
- [Source notes D05 | internal/xfm/toolchain.go](/en/2026/12/17/src-desktop-xfm-toolchain/)
- [Source notes D06 | internal/xfm/platform_*.go](/en/2026/12/17/src-desktop-xfm-platform/)
