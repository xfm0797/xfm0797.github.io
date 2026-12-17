---
lang: zh-CN
translationKey: src-desktop-xfm-platform
title: 源码注释 D06｜internal/xfm/platform_*.go：20 行代码让子进程不弹黑框
date: 2026-12-17 19:40:00
description: 拆解 platform_windows.go 与 platform_other.go：go:build 约束如何编译出两套实现、CREATE_NO_WINDOW 的数值为什么必须手写、SysProcAttr 为 nil 时为什么要先初始化，以及哪些调用忘了 HideWindow 会闪黑框。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

这两个文件加起来不到 30 行，却是 Windows 上体验好坏的关键：**桌面端每一次调 `xfm`、`npm`、`winget`、`git`，如果不在 `SysProcAttr` 上加 `CREATE_NO_WINDOW`，屏幕上就会闪一下（或停留几秒）黑色控制台窗口**。

## 它依赖谁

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

## 编写思路

1. **用 build tag 而不是运行时 `if runtime.GOOS == "windows"`**：`syscall.SysProcAttr` 的字段在不同平台不一样，`CreationFlags` 只有 Windows 才有；写在同一个文件里跨平台编译会直接失败。拆成 `platform_windows.go` 和 `platform_other.go`，两边导出同一个 `HideWindow(*exec.Cmd)` 签名，调用方完全无感。
2. **常量手写数值**：`syscall` 包没有导出 `CREATE_NO_WINDOW`（`0x08000000`），照 Win32 文档写死并注明来源，比引 `golang.org/x/sys/windows` 省了一个依赖。
3. **用 `|=` 而不是 `=`**：如果将来某个调用方已经设置了别的 `CreationFlags`（比如 `CREATE_NEW_PROCESS_GROUP`），按位或不会把它冲掉。
4. **`SysProcAttr` 判空**：`exec.Command` 返回的 `Cmd` 里它是 `nil`，不初始化直接写字段会空指针 panic。

## 关键代码

### 1. 调用点：在 Start/Run 之前设置

```go
// runner.go
cmd := rt.Launcher.Command(ctx, args...)
if dir != "" {
	cmd.Dir = dir
}
HideWindow(cmd)   // 必须在 cmd.Run() / cmd.Start() 之前

// toolchain.go
cmd := npm.Command(ctx, "install", "-g", "--no-audit", "--no-fund", "xfmpress")
HideWindow(cmd)

// bootstrap.go：装 Node
cmd := exec.CommandContext(ctx, path, "install", "--id", "OpenJS.NodeJS.LTS", "-e",
	"--silent", "--accept-package-agreements", "--accept-source-agreements")
xfm.HideWindow(cmd)
```

`HideWindow` 改的是 `cmd` 的结构体字段，`Run` / `Start` 读取它来构造进程，所以顺序必须在启动之前。

### 2. 哪些地方容易漏

| 位置 | 是否调用了 `HideWindow` | 说明 |
|---|---|---|
| `Runtime.Run` | ✅ | 覆盖 build / clean / info / new / deploy / version |
| `Runtime.StartDev` | ✅ | 长驻的 `xfm dev` 同样不弹框 |
| `toolchain.InstallCLI` | ✅ | npm 安装全局包 |
| `toolchain.Npm.Command` 的 `root -g` | ✅ | `GlobalRoot` 里调用了 |
| `resolve.npmGlobalRoot` | ✅ | 同上 |
| `bootstrap.installNode` | ✅ | winget / choco / brew |
| `packages.runNpm` | ✅ | 站点内安装 / 卸载主题插件 |
| `app.Server.Open` | ✅ | `explorer.exe` / `open` / `xdg-open` |

新增子进程调用时，记得照着这张表补一行——特别是直接在 `server.go` 或 `packages.go` 里 `exec.Command` 的地方。

### 3. 非 Windows 平台为什么是空实现

macOS 与 Linux 没有「控制台窗口」这个概念，子进程默认继承父进程的终端或完全没有终端（从 Dock / 桌面启动时）。保留一个空函数是为了让调用点不需要写平台判断，跨平台代码保持同一形状。

## 几个容易忽略的细节

- **`HideWindow` 不隐藏 `cmd.exe /c` 的外层窗口**：Windows 上 `npm` 是 `.cmd` 批处理，`Npm.Command` 会套一层 `cmd.exe`，如果只对 `npm-cli.js` 的 node 进程生效而不对 `cmd.exe` 生效，仍可能闪一下。这也是 `FindNpm` 优先走 `node + npm-cli.js` 的另一个理由。
- **不能用 `cmd.Stdout = nil` 代替**：把输出重定向到 `nil` 只是丢弃内容，进程类型不变，控制台照样会创建。
- **GUI 子系统**：Wails 在 Windows 构建时会用 `-H=windowsgui` 链接，主进程本身没有控制台；`CREATE_NO_WINDOW` 管的是它派生出来的控制台程序，两者不是一回事。
- **`createNoWindow` 常量只在 Windows 文件里定义**：如果把常量挪到公共文件，非 Windows 构建会报未使用；放在各自实现里最干净。

## 相关阅读

- [源码注释 D04｜internal/xfm/runner.go](/2026/12/17/src-desktop-xfm-runner/)
- [源码注释 D05｜internal/xfm/toolchain.go](/2026/12/17/src-desktop-xfm-toolchain/)
- [源码注释 D13｜internal/app/npm_windows.go](/2026/12/17/src-desktop-app-npm/)
