---
lang: zh-CN
translationKey: src-desktop-xfm-toolchain
title: 源码注释 D05｜internal/xfm/toolchain.go：找 Node、找 npm、装 xfmpress、比版本
date: 2026-12-17 19:40:00
description: 拆解 toolchain.go：FindNode 为什么在 PATH 之外还要查 nvm / scoop / Homebrew 目录、FindNpm 为什么优先用 node 跑 npm-cli.js 而不是 npm.cmd、InstallCLI 怎样把失败原因压缩成最后 6 行，以及手写的三段式版本比较。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`toolchain.go` 是启动自检的底层工具箱：不依赖图形界面、不依赖 `Server`，只回答四个问题——**node 在哪、npm 怎么调、怎么全局装 xfmpress、版本够不够**。它被 `resolve.go`、`bootstrap.go`、`npm_windows.go` 共用。

## 它依赖谁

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

全部是标准库。整个桌面端没有第三方 Go 依赖（除了 Wails 本身），这也是安装包只有 5 MB 左右的原因之一。

## 编写思路

### 1. FindNode：PATH 找不到不等于没装

桌面应用从开始菜单或 Finder 启动时，继承的 PATH 往往比终端里的短（macOS 上尤其明显：`/opt/homebrew/bin` 经常不在里面）。所以 `FindNode` 先 `exec.LookPath("node")`，失败后按平台枚举常见安装位置：

```go
case "windows":
	programFiles := os.Getenv("ProgramFiles")
	if programFiles == "" {
		programFiles = `C:\Program Files`   // 环境变量被精简时兜底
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

nvm-windows 的 `current` 是符号链接，有时被清理掉，所以额外 glob 了 `v*` 目录；macOS 查 `/opt/homebrew/bin/node`（Apple Silicon Homebrew）、`/usr/local/bin/node`（Intel Homebrew）和 Volta；Linux 查 `/usr/bin`、`/usr/local/bin` 与 Volta。

### 2. FindNpm：用 node 直接跑 npm-cli.js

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
			filepath.Join(dir, "node_modules", "npm", "bin", "npm-cli.js"),          // Windows 布局
			filepath.Join(dir, "..", "lib", "node_modules", "npm", "bin", "npm-cli.js"), // Unix 布局
		} {
			if info, err := os.Stat(cli); err == nil && !info.IsDir() {
				return Npm{Exe: node, Prefix: []string{cli}}, nil
			}
		}
	}
	// 退路：PATH 里的 npm / npm.cmd，再不行硬编码几个 Windows 常见位置
	...
}
```

这件事的起因是安装流程本身：如果用户机器上没有 Node，桌面端刚用 winget 装完，当前进程的 PATH 还是旧的，`exec.LookPath("npm")` 仍会失败，但 `C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js` 已经存在。于是所有 npm 调用都走「node + cli 脚本」这个组合，和 `Npm.Command` 里的 Windows `.cmd` 特殊处理一起，把「刚装完就能用」做扎实。

### 3. InstallCLI：装的同时收集日志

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
	tail := lastLines(buf.String(), 6)   // npm 报错常常一大段，只留最后 6 行
	if tail != "" {
		return fmt.Errorf("npm install -g xfmpress 失败：%s", tail)
	}
	return fmt.Errorf("npm install -g xfmpress 失败：%v", err)
}
```

`--no-audit --no-fund` 去掉每次安装末尾的审计与赞助提示，日志更干净，也少两次网络请求。`lastLines` 取最后 6 行：npm 的错误结论（EACCES、ETIMEDOUT、registry 配置错误）几乎都在尾部。

### 4. 版本比较：手写三段式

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

正则只取第一组 `major.minor.patch`，所以 `v0.4.25`、`0.4.25`、甚至 `xfmpress 0.4.25` 都能解析。预发布标签被忽略（`0.5.0-beta` 按 `0.5.0` 算），对「最低要求版本」这种用途足够了，没必要为此引入 semver 库。

## 几个容易忽略的细节

- **`NodeVersion` 返回空字符串而不是报错**：调用方用 `ParseVersion` 的 `ok` 判断，拿不到版本就跳过「低于 18」的警告，不阻断启动。
- **`GlobalRoot` 先问 npm 再按布局猜**：和 `resolve.go` 的 `npmGlobalRoot` 逻辑重复但不是同一份代码——`GlobalRoot` 返回给 bootstrap 用，`npmGlobalRoot` 只在解析阶段兜底。这种重复是历史迭代留下的，行为一致所以没有合并。
- **`Npm.Command` 在 Windows 上遇到 `.cmd` 会套一层 `cmd.exe`**：批处理文件不是可执行文件，`exec.CommandContext` 直接跑会得到「不是有效的 Win32 应用」错误。
- **`InstallCLI` 不带版本号**：固定装最新版 `xfmpress`，不锁定版本；`MinCLIVersion` 的校验放在调用方（bootstrap）之后。

## 相关阅读

- [源码注释 D03｜internal/xfm/resolve.go](/2026/12/17/src-desktop-xfm-resolve/)
- [源码注释 D12｜internal/app/bootstrap.go](/2026/12/17/src-desktop-app-bootstrap/)
- [源码注释 D13｜internal/app/npm_windows.go](/2026/12/17/src-desktop-app-npm/)
