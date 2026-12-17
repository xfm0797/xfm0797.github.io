---
lang: en
translationKey: src-desktop-xfm-platform
title: Source notes D06 | internal/xfm/platform_*.go: 20 lines that stop child processes flashing a console
date: 2026-12-17 19:40:00
description: Reading platform_windows.go and platform_other.go — how go:build constraints compile two implementations, why the CREATE_NO_WINDOW value must be written by hand, why SysProcAttr is initialised when nil, and which calls flash a console if HideWindow is forgotten.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

Together these two files are under 30 lines, yet they decide how good Windows feels: **every time the desktop app calls `xfm`, `npm`, `winget` or `git`, without `CREATE_NO_WINDOW` in `SysProcAttr` a black console window flashes on screen (or stays for seconds)**.

## What it depends on

```go
//go:build windows
package xfm

import (
	"os/exec"
	"syscall"
)

// CREATE_NO_WINDOW is a Win32 process-creation flag; the standard syscall
// package does not export it, so keep the documented value here.
const createNoWindow = 0x08000000

// HideWindow keeps CLI child processes from flashing a console window.
func HideWindow(cmd *exec.Cmd) {
	if cmd.SysProcAttr == nil {
		cmd.SysProcAttr = &syscall.SysProcAttr{}
	}
	cmd.SysProcAttr.CreationFlags |= createNoWindow
}
```

```go
//go:build !windows
package xfm

import "os/exec"

// HideWindow is a no-op on platforms without a console window.
func HideWindow(_ *exec.Cmd) {}
```

## Design decisions

1. **Build tags instead of a runtime `if runtime.GOOS == "windows"`.** `syscall.SysProcAttr` differs per platform and `CreationFlags` exists only on Windows; a single file would fail to compile elsewhere. Splitting into `platform_windows.go` and `platform_other.go` gives both the same exported `HideWindow(*exec.Cmd)` signature, invisible to callers.
2. **The constant is written by hand.** The `syscall` package does not export `CREATE_NO_WINDOW` (`0x08000000`), so it is hard-coded with a comment referencing the Win32 docs — cheaper than pulling in `golang.org/x/sys/windows`.
3. **Bitwise `|=` rather than `=`.** If a future caller already set another `CreationFlags` bit (say `CREATE_NEW_PROCESS_GROUP`), OR-ing keeps it.
4. **Nil check on `SysProcAttr`.** On the `Cmd` returned by `exec.Command` it is `nil`; writing a field without initialising panics.

## Key code

### 1. Call sites: set before Start/Run

```go
// runner.go
cmd := rt.Launcher.Command(ctx, args...)
if dir != "" {
	cmd.Dir = dir
}
HideWindow(cmd)   // must happen before cmd.Run() / cmd.Start()

// toolchain.go
cmd := npm.Command(ctx, "install", "-g", "--no-audit", "--no-fund", "xfmpress")
HideWindow(cmd)

// bootstrap.go: installing Node
cmd := exec.CommandContext(ctx, path, "install", "--id", "OpenJS.NodeJS.LTS", "-e",
	"--silent", "--accept-package-agreements", "--accept-source-agreements")
xfm.HideWindow(cmd)
```

`HideWindow` mutates fields on `cmd`; `Run` / `Start` read them when creating the process, so it has to happen first.

### 2. Where it is easy to forget

| Location | Calls `HideWindow` | Notes |
|---|---|---|
| `Runtime.Run` | ✅ | covers build / clean / info / new / deploy / version |
| `Runtime.StartDev` | ✅ | the long-running `xfm dev` stays hidden too |
| `toolchain.InstallCLI` | ✅ | global npm install |
| `toolchain.Npm.Command` for `root -g` | ✅ | called inside `GlobalRoot` |
| `resolve.npmGlobalRoot` | ✅ | same |
| `bootstrap.installNode` | ✅ | winget / choco / brew |
| `packages.runNpm` | ✅ | installing / removing themes and plugins in a site |
| `app.Server.Open` | ✅ | `explorer.exe` / `open` / `xdg-open` |

When adding a child process call, add a line to this table in your head — especially where `exec.Command` is called directly in `server.go` or `packages.go`.

### 3. Why the non-Windows implementation is empty

macOS and Linux have no concept of a "console window": a child inherits the parent's terminal, or has none at all when launched from the Dock or desktop. Keeping an empty function means call sites need no platform conditionals and cross-platform code keeps one shape.

## Details that are easy to miss

- **`HideWindow` does not hide the outer `cmd.exe /c` window.** On Windows `npm` is a `.cmd` batch file and `Npm.Command` wraps it in `cmd.exe`; if the flag applied only to the node process running `npm-cli.js` and not the wrapper, it could still flash. That is another reason `FindNpm` prefers `node + npm-cli.js`.
- **`cmd.Stdout = nil` is not a substitute.** Redirecting output to `nil` only discards content; the process type is unchanged and a console is still created.
- **GUI subsystem.** Wails links the Windows build with `-H=windowsgui`, so the main process has no console; `CREATE_NO_WINDOW` governs console programs it spawns, which is a different matter.
- **`createNoWindow` is defined only in the Windows file.** Moving the constant to a shared file would trigger an unused warning on other platforms; keeping it in each implementation is cleanest.

## Further reading

- [Source notes D04 | internal/xfm/runner.go](/en/2026/12/17/src-desktop-xfm-runner/)
- [Source notes D05 | internal/xfm/toolchain.go](/en/2026/12/17/src-desktop-xfm-toolchain/)
- [Source notes D13 | internal/app/npm_windows.go](/en/2026/12/17/src-desktop-app-npm/)
