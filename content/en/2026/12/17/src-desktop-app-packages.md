---
lang: en
translationKey: src-desktop-app-packages
title: Source notes D10 | internal/app/packages.go: installing, detecting and removing themes and plugins
date: 2026-12-17 19:40:00
description: Reading packages.go — how normalizePackage expands short names like butterfly or rss into official package names and rejects invalid input, why installedPackages reads package.json rather than node_modules, runNpm's timeout and error shape, and why uninstall checks what is installed first.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`packages.go` backs the "Themes / plugins" tab in site management. Since xfmpress 0.4.19 themes and plugins ship as separate npm packages (`xfmpress-theme-*`, `xfm-plugin-*`), so the approach is direct: **expand a short name into a package name → run npm in the site directory → read the installed list back from `package.json`**.

## What it depends on

```go
// Official package name shape: optional scope (@org/), prefix xfmpress-theme- or xfm-plugin-, then lowercase name
var packageRE = regexp.MustCompile(`^(@[a-z0-9][a-z0-9._-]*/)?(xfmpress-theme|xfm-plugin)-[a-z0-9][a-z0-9._-]*$`)

func normalizePackage(kind, name string) (string, error) {
	name = strings.TrimSpace(name)
	if name == "" {
		return "", fmt.Errorf("请填写包名或短名")
	}
	if packageRE.MatchString(name) {
		return name, nil   // already a full official package name
	}
	if strings.HasPrefix(name, "@") {
		return "", fmt.Errorf("不支持的包名：%s（仅支持 xfmpress-theme-* / xfm-plugin-*）", name)
	}
	if strings.ContainsAny(name, `/\\:@ `) || strings.Contains(name, "..") {
		return "", fmt.Errorf("包名不合法：%s", name)
	}
	prefix := "xfmpress-theme-"
	if kind == "plugin" {
		prefix = "xfm-plugin-"
	} else if kind != "theme" {
		return "", fmt.Errorf("未知类型：%s", kind)
	}
	if strings.HasPrefix(name, "xfmpress-theme-") || strings.HasPrefix(name, "xfm-plugin-") {
		// Full package name wins over the selected kind.
	} else {
		name = prefix + name
	}
	if !packageRE.MatchString(name) {
		return "", fmt.Errorf("包名不合法：%s", name)
	}
	return name, nil
}
```

## Design decisions

1. **Package names must land on one of the two official prefixes.** The UI only installs xfmpress's own themes and plugins, not arbitrary npm packages (which would be an entry point for running any package's scripts inside a site). The regex restricts the character set too: anything beyond lowercase letters, digits and `._-` is rejected.
2. **The kind parameter is only a hint.** If the dropdown says "plugin" but the input is `xfmpress-theme-anziyu`, the full name wins and is not forced into `xfm-plugin-xfmpress-theme-anziyu`.
3. **The installed list comes from `package.json`, not `node_modules`.** `package.json` is npm's own source of truth; one JSON read yields both `dependencies` and `devDependencies` regardless of hoisted or nested install layouts.
4. **Every npm operation carries a 3-minute timeout.** On a poor network npm can hang for ages; the button must not spin forever.

## Key code

### 1. Three rejection lines when normalising input

```go
if packageRE.MatchString(name) {
	return name, nil
}
if strings.HasPrefix(name, "@") {
	return "", fmt.Errorf("不支持的包名：%s（仅支持 xfmpress-theme-* / xfm-plugin-*）", name)
}
if strings.ContainsAny(name, `/\\:@ `) || strings.Contains(name, "..") {
	return "", fmt.Errorf("包名不合法：%s", name)
}
```

Order matters: a scoped name matching the official pattern (the regex allows `@someone/xfm-plugin-foo` even though no scoped official package exists today) is accepted by the first branch; any other name starting with `@` is rejected outright rather than treated as a short name. The `..`, `/` and `\` checks stop path fragments leaking into the package argument; spaces, `@` and `:` prevent extra arguments or a registry change to `npm install`.

### 2. installedPackages: filtering the dependency tables

```go
func installedPackages(root string) ([]string, []string) {
	themes, plugins := []string{}, []string{}
	raw, err := os.ReadFile(filepath.Join(root, "package.json"))
	...
	seen := map[string]bool{}
	names := make([]string, 0, len(pkg.Dependencies)+len(pkg.DevDependencies))
	for name := range pkg.Dependencies {
		names = append(names, name)
	}
	for name := range pkg.DevDependencies {
		names = append(names, name)
	}
	sort.Strings(names)
	for _, name := range names {
		if seen[name] || !packageRE.MatchString(name) {
			continue
		}
		seen[name] = true
		if strings.Contains(name, "xfmpress-theme-") {
			themes = append(themes, name)
		} else {
			plugins = append(plugins, name)
		}
	}
	return themes, plugins
}
```

A missing `package.json` or a JSON parse failure returns two empty slices rather than nil, so `detail.themes || []` in the frontend always receives an array. The split uses whether the name contains `xfmpress-theme-`, the same rule the xfmpress engine uses to resolve theme packages.

### 3. runNpm: one controlled npm invocation

```go
func runNpm(root string, args ...string) OpResult {
	if !HasConfig(root) {
		return failed("不是有效的 xfmpress 站点")
	}
	npm, err := npmExecutable()          // PATH → npm.cmd → common install directories
	if err != nil {
		return failed(err.Error())
	}
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Minute)
	defer cancel()
	cmd, err := npmCommand(ctx, npm, args)   // the Windows .cmd handling lives here
	...
	cmd.Dir = root
	xfm.HideWindow(cmd)
	out, err := cmd.CombinedOutput()
	text := strings.TrimSpace(string(out))
	if ctx.Err() == context.DeadlineExceeded {
		return failed("npm 超时（3 分钟）")
	}
	if err != nil {
		if text == "" {
			text = err.Error()
		}
		return OpResult{Output: text, Error: "npm 执行失败"}
	}
	return OpResult{OK: true, Output: text}
}
```

Note that the error branch fills both `Output` and `Error`: `manageLog` in the frontend dumps the full npm output, while `Error` is only a headline. The `ctx.Err()` check comes before `err != nil` because a timed-out kill yields `err` as `signal: killed`, which would otherwise surface as a baffling message.

### 4. InstallPackage and UninstallPackage

```go
func (s *Server) InstallPackage(path, kind, name string, dev bool) OpResult {
	pkg, err := normalizePackage(kind, name)
	if err != nil {
		return failed(err.Error())
	}
	args := []string{"install", "--no-audit", "--no-fund"}
	if dev {
		args = append(args, "--save-dev")   // the frontend ticks devDependencies by default
	}
	args = append(args, pkg)
	result := runNpm(path, args...)
	if result.OK {
		result.Message = "已安装 " + pkg
	}
	return result
}

func (s *Server) UninstallPackage(path, name string) OpResult {
	pkg, err := normalizePackage("plugin", name)   // the kind only feeds prefixing; a full name is never changed
	if err != nil {
		return failed(err.Error())
	}
	themes, plugins := installedPackages(path)
	if !contains(append(themes, plugins...), pkg) {
		return failed("该站点未安装 " + pkg)
	}
	result := runNpm(path, "uninstall", "--no-audit", "--no-fund", pkg)
	if result.OK {
		result.Message = "已卸载 " + pkg
	}
	return result
}
```

Uninstall checks `installedPackages` first: mistyping a package that is not installed is rejected before npm runs, saving time and avoiding a registry lookup for a package that may not exist. `normalizePackage("plugin", name)` here only affects short-name expansion, and the uninstall entry point always receives a full name, so the `kind` value never causes a wrong prefix.

## Details that are easy to miss

- **`npmExecutable()` overlaps with `xfm.FindNpm`.** The latter prefers `node + npm-cli.js`; the former checks PATH first and then hard-coded directories. So right after installing Node with a stale PATH, the global install uses the `toolchain.go` route while in-site installs may still fail to find npm — a known inconsistency. Unifying it would mean having `npmExecutable` call `xfm.FindNpm` and use `Npm.Command`.
- **`--save-dev` is the default.** The frontend `#pkgDev` box is ticked, so themes and plugins land in `devDependencies`, matching the official repo's examples; unticked they land in `dependencies` (not needed at runtime, only at build time).
- **Installing does not switch the theme.** It only appears under "installed themes"; the user clicks "Use" afterwards, which calls `SaveSiteFields({theme: shortName})`.
- **`packageRE` accepts lowercase only.** `Butterfly` is rejected rather than lowercased; the placeholder hints at short names (`butterfly / rss`), leaving normalisation to the user.

## Further reading

- [Source notes D13 | internal/app/npm_windows.go](/en/2026/12/17/src-desktop-app-npm/)
- [Source notes D09 | internal/app/manage.go](/en/2026/12/17/src-desktop-app-manage/)
- [Source notes 11 | lib/engine/theme.js](/en/2026/12/17/src-lib-engine-theme/)
