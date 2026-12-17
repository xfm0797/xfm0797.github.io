---
lang: en
translationKey: src-desktop-xfm-toolchain
title: Source notes D05 | internal/xfm/toolchain.go: find Node, find npm, install xfmpress, compare versions
date: 2026-12-17 19:40:00
description: Reading toolchain.go — why FindNode checks nvm / scoop / Homebrew paths beyond PATH, why FindNpm prefers running npm-cli.js with node instead of npm.cmd, how InstallCLI compresses a failure into its last six lines, and the hand-written three-part version comparison.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`toolchain.go` is the low-level toolbox behind the startup check. It depends on neither the UI nor `Server` and answers four questions: **where is node, how do we invoke npm, how do we install xfmpress globally, and is the version new enough**. It is shared by `resolve.go`, `bootstrap.go` and `npm_windows.go`.

## What it depends on

```go
import (
	"bytes"
	"context"
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"regexp"
	"runtime"
	"strconv"
	"strings"
	"time"
)
```

Standard library only. Apart from Wails itself the desktop app has no third-party Go dependencies, which is part of why the installer is only around 5 MB.

## Design decisions

### 1. FindNode: missing from PATH does not mean not installed

When launched from the Start menu or Finder, a desktop app inherits a shorter PATH than a terminal does (especially on macOS, where `/opt/homebrew/bin` is often absent). So `FindNode` tries `exec.LookPath("node")` first, then enumerates common install locations per platform:

```go
case "windows":
	programFiles := os.Getenv("ProgramFiles")
	if programFiles == "" {
		programFiles = `C:\Program Files`   // fallback when the variable is stripped
	}
	list := []string{
		filepath.Join(programFiles, "nodejs", "node.exe"),
		filepath.Join(home, "AppData", "Roaming", "nvm", "current", "node.exe"),
		filepath.Join(home, "scoop", "apps", "nodejs-lts", "current", "node.exe"),
		filepath.Join(home, "scoop", "apps", "nodejs", "current", "node.exe"),
	}
	// nvm-windows keeps every version in its own directory (v20.x, v22.x…).
	if matches, _ := filepath.Glob(filepath.Join(home, "AppData", "Roaming", "nvm", "v*", "node.exe")); len(matches) > 0 {
		list = append(list, matches...)
	}
	return list
```

nvm-windows's `current` is a symlink that occasionally goes missing, hence the extra glob over `v*` directories. macOS checks `/opt/homebrew/bin/node` (Apple Silicon Homebrew), `/usr/local/bin/node` (Intel Homebrew) and Volta; Linux checks `/usr/bin`, `/usr/local/bin` and Volta.

### 2. FindNpm: run npm-cli.js with node

```go
// Running npm-cli.js with the node binary keeps working even when npm is not
// on PATH (e.g. right after installing Node).
func FindNpm(node string) (Npm, error) {
	if node == "" {
		node, _ = FindNode()
	}
	if node != "" {
		dir := filepath.Dir(node)
		for _, cli := range []string{
			filepath.Join(dir, "node_modules", "npm", "bin", "npm-cli.js"),          // Windows layout
			filepath.Join(dir, "..", "lib", "node_modules", "npm", "bin", "npm-cli.js"), // Unix layout
		} {
			if info, err := os.Stat(cli); err == nil && !info.IsDir() {
				return Npm{Exe: node, Prefix: []string{cli}}, nil
			}
		}
	}
	// Fallback: npm / npm.cmd on PATH, then a few hard-coded Windows locations
	...
}
```

The installation flow itself is the reason: if the machine had no Node, the desktop app has just installed it via winget, and the current process still has the old PATH, so `exec.LookPath("npm")` fails even though `C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js` already exists. Routing every npm call through "node + cli script", together with the `.cmd` handling in `Npm.Command`, makes "works right after install" reliable.

### 3. InstallCLI: capture logs while installing

```go
cmd := npm.Command(ctx, "install", "-g", "--no-audit", "--no-fund", "xfmpress")
HideWindow(cmd)
var buf bytes.Buffer
cmd.Stdout = &buf
cmd.Stderr = &buf
if log != nil {
	log("执行 npm install -g xfmpress")
}
if err := cmd.Run(); err != nil {
	tail := lastLines(buf.String(), 6)   // npm errors are verbose; keep only the last six lines
	if tail != "" {
		return fmt.Errorf("npm install -g xfmpress 失败：%s", tail)
	}
	return fmt.Errorf("npm install -g xfmpress 失败：%v", err)
}
```

`--no-audit --no-fund` removes the audit and funding notices at the end of every install, keeping the log clean and saving two network requests. `lastLines` keeps the last six lines because npm's actual conclusion (EACCES, ETIMEDOUT, a bad registry setting) almost always sits at the tail.

### 4. Version comparison: hand-written three parts

```go
var semverRE = regexp.MustCompile(`(\d+)\.(\d+)\.(\d+)`)

func ParseVersion(text string) ([3]int, bool) {
	var out [3]int
	m := semverRE.FindStringSubmatch(text)
	if len(m) < 4 {
		return out, false
	}
	for i := 0; i < 3; i++ {
		value, err := strconv.Atoi(m[i+1])
		if err != nil {
			return out, false
		}
		out[i] = value
	}
	return out, true
}

func VersionAtLeast(current, minimum string) bool {
	cur, okCur := ParseVersion(current)
	min, okMin := ParseVersion(minimum)
	if !okCur || !okMin {
		return false
	}
	for i := 0; i < 3; i++ {
		if cur[i] != min[i] {
			return cur[i] > min[i]
		}
	}
	return true
}
```

The regex takes only the first `major.minor.patch` group, so `v0.4.25`, `0.4.25` and even `xfmpress 0.4.25` all parse. Prerelease tags are ignored (`0.5.0-beta` counts as `0.5.0`), which is plenty for "minimum required version" and avoids pulling in a semver library.

## Details that are easy to miss

- **`NodeVersion` returns an empty string rather than an error.** Callers check the `ok` flag from `ParseVersion` and skip the "below 18" warning when no version is available; startup is never blocked.
- **`GlobalRoot` asks npm first and then guesses by layout**, duplicating `npmGlobalRoot` in `resolve.go`, but they are separate functions: `GlobalRoot` serves bootstrap, `npmGlobalRoot` is only a fallback during resolution. The duplication is historical; behaviour matches so they were never merged.
- **`Npm.Command` wraps `.cmd` in `cmd.exe` on Windows**, because batch files are not executables and `exec.CommandContext` on them fails with "not a valid Win32 application".
- **`InstallCLI` does not pin a version.** It installs the latest `xfmpress`; the `MinCLIVersion` check happens afterwards in the caller (bootstrap).

## Further reading

- [Source notes D03 | internal/xfm/resolve.go](/en/2026/12/17/src-desktop-xfm-resolve/)
- [Source notes D12 | internal/app/bootstrap.go](/en/2026/12/17/src-desktop-app-bootstrap/)
- [Source notes D13 | internal/app/npm_windows.go](/en/2026/12/17/src-desktop-app-npm/)
