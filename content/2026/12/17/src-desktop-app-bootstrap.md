---
lang: zh-CN
translationKey: src-desktop-app-bootstrap
title: 源码注释 D12｜internal/app/bootstrap.go：启动时自动把 Node.js 和 xfmpress 装好
date: 2026-12-17 19:40:00
description: 拆解 bootstrap.go：EnvInfo 状态机如何驱动首页横幅、后台 goroutine 如何先找 Node 再找 CLI、winget / choco / brew 三种安装方式、MinCLIVersion 0.4.19 为什么是硬门槛、以及安装完为什么要 reconfigure 重新解析。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`bootstrap.go` 是 v1.1.0 新增的文件，实现「用户什么都不装，双击就能用」的最后一块拼图。它由 `NewServer()` 启动时触发，在后台 goroutine 里完成：**找 Node.js → 没有就装 → 找 xfmpress CLI → 没有或太旧就 `npm install -g` → 重新解析 CLI → 把状态写进 `EnvInfo` 供前端轮询**。

## 它依赖谁

```go
// MinCLIVersion is the oldest xfmpress CLI the desktop app is built against.
// `xfm deploy` and npm-packaged themes landed in 0.4.19.
const MinCLIVersion = "0.4.19"

// EnvInfo reports the Node.js / xfmpress toolchain state shown in the UI.
type EnvInfo struct {
	Ready       bool     `json:"ready"`       // 检查完成且 CLI 可用
	Busy        bool     `json:"busy"`        // 正在检查 / 安装
	Message     string   `json:"message"`     // 当前步骤的一句话（最新一行日志）
	Warning     string   `json:"warning,omitempty"`
	Node        string   `json:"node"`
	NodeVersion string   `json:"nodeVersion"`
	CLI         string   `json:"cli"`         // 解析出的启动命令
	CLIVersion  string   `json:"cliVersion"`
	Log         []string `json:"log"`         // 最多 40 行，前端排错用
	Error       string   `json:"error"`
}
```

## 编写思路

1. **不阻塞窗口**：`Bootstrap()` 立刻把 `Busy=true` 返回，真正的检查放在 goroutine。前端拿到 `busy` 后每 900ms 轮询一次 `/api/state`，横幅上实时显示 `env.message`。
2. **先 Node 后 CLI**：xfmpress 是 Node 程序，没有 node 就算 `npm install -g` 也跑不起来。所以顺序不能反，且 Node 安装失败直接 `envFail` 结束，不会继续尝试 CLI。
3. **安装靠系统包管理器**：Windows 优先 `winget install --id OpenJS.NodeJS.LTS -e --silent`，没有 winget 退 `choco install nodejs-lts -y`；macOS 用 Homebrew；Linux 没有统一的包管理器策略，直接提示用户手动安装。
4. **装完必须重新解析**：新装的 node / npm 不一定立刻出现在当前进程的 PATH 里，`bootstrap` 装完后调用 `s.reconfigure()`，让 `resolve.go` 用「node 同级 node_modules」那条路把刚装好的包找出来。
5. **版本过低给警告而不是阻断**：低于 0.4.19 会尝试升级；升级后如果依然过低（比如设置里手动指定了旧版 `bin/xfm.js`，它优先于全局包），保留可用但写入 `Warning` 提示用户清理设置。

## 关键代码

### 1. Bootstrap：只负责起跑

```go
func (s *Server) Bootstrap() {
	s.envMu.Lock()
	if s.env.Busy {
		s.envMu.Unlock()
		return   // 防止重复触发（启动 + 用户点「重新检测」）
	}
	s.env = EnvInfo{Busy: true, Message: "正在检测 Node.js 与 xfmpress…"}
	s.envMu.Unlock()
	go s.bootstrap()
}
```

整个 `s.env` 被整体替换，清掉上一次的错误与日志；`RepairEnv()` 只是调 `Bootstrap()` 并返回「正在重新检测运行环境」。

### 2. 日志与状态的写入

```go
func (s *Server) envLogf(format string, args ...any) {
	line := fmt.Sprintf(format, args...)
	s.envMu.Lock()
	s.env.Log = append(s.env.Log, line)
	if len(s.env.Log) > 40 {
		s.env.Log = s.env.Log[len(s.env.Log)-40:]   // 只保留最近 40 行
	}
	s.env.Message = line
	s.envMu.Unlock()
}

func (s *Server) envFail(err error) {
	message := err.Error()
	s.envMu.Lock()
	s.env.Busy = false
	s.env.Ready = false
	s.env.Error = message
	s.env.Message = message
	s.envMu.Unlock()
}
```

`Log` 限制 40 行避免轮询响应越来越大；`Message` 永远等于最新一行，前端只显示它和错误。

### 3. bootstrap 主流程

```go
func (s *Server) bootstrap() {
	s.envLogf("检查 Node.js 与 xfmpress 运行环境")
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()

	// 1. Node.js
	node, err := xfm.FindNode()
	if err != nil {
		s.envLogf("未检测到 Node.js，尝试自动安装 Node.js LTS…")
		if err := installNode(ctx, func(msg string) { s.envLogf("%s", msg) }); err != nil {
			s.envFail(err)
			return
		}
		node, err = xfm.FindNode()
		if err != nil {
			s.envFail(fmt.Errorf("Node.js 安装后仍未找到，请手动安装 Node.js 18+ 后重启软件"))
			return
		}
	}
	nodeVersion := xfm.NodeVersion(ctx, node)
	warning := ""
	if major, ok := xfm.ParseVersion(nodeVersion); ok && major[0] < 18 {
		warning = fmt.Sprintf("当前 Node.js %s 低于 18，xfmpress 可能无法运行，建议升级 Node.js LTS", nodeVersion)
	}
	...
	// 2. xfmpress CLI
	s.mu.Lock()
	cliReady := s.runtime != nil
	cliVersion := s.version
	s.mu.Unlock()

	upgrade := false
	if !cliReady {
		s.envLogf("未检测到 xfmpress 命令行，执行 npm install -g xfmpress…")
	} else if !xfm.VersionAtLeast(cliVersion, MinCLIVersion) {
		upgrade = true
		s.envLogf("xfmpress %s 低于桌面端所需的 %s，执行 npm install -g xfmpress 升级…", cliVersion, MinCLIVersion)
	}
	if !cliReady || upgrade {
		if err := xfm.InstallCLI(ctx, node, func(msg string) { s.envLogf("%s", msg) }); err != nil {
			s.envFail(err)
			return
		}
		s.mu.Lock()
		s.reconfigure()   // 重新解析，让刚装好的 CLI 被找到
		cliReady = s.runtime != nil
		cliVersion = s.version
		initErr := s.initErr
		s.mu.Unlock()
		...
	}
	...
}
```

15 分钟的总超时覆盖「下载安装 Node（几分钟）+ npm 安装 xfmpress」的全部耗时；`installNode` 和 `InstallCLI` 都接受同一个 `ctx`，任何一步卡死都会被取消。

### 4. installNode：三种平台，三种策略

```go
func installNode(ctx context.Context, log func(string)) error {
	switch runtime.GOOS {
	case "windows":
		if path, err := exec.LookPath("winget"); err == nil {
			log("使用 winget 安装 Node.js LTS，可能需要几分钟…")
			cmd := exec.CommandContext(ctx, path, "install", "--id", "OpenJS.NodeJS.LTS", "-e",
				"--silent", "--accept-package-agreements", "--accept-source-agreements")
			xfm.HideWindow(cmd)
			out, err := cmd.CombinedOutput()
			if err != nil {
				return fmt.Errorf("winget 安装 Node.js 失败：%s", briefOutput(out, err))
			}
			return nil
		}
		if path, err := exec.LookPath("choco"); err == nil {
			... // choco install nodejs-lts -y --no-progress
		}
		return fmt.Errorf("未检测到 Node.js，且找不到 winget / choco；请手动安装 Node.js 18+（https://nodejs.org）后重启软件")
	case "darwin":
		if path, err := exec.LookPath("brew"); err == nil {
			... // brew install node
		}
		return fmt.Errorf("未检测到 Node.js，且找不到 Homebrew；请手动安装 Node.js 18+（https://nodejs.org）后重启软件")
	default:
		return fmt.Errorf("未检测到 Node.js，请用系统包管理器安装 Node.js 18+ 后重启软件")
	}
}
```

`winget` 的两个 `--accept-*` 参数必须带：不带的话在无人值守环境会卡在交互式协议确认上，15 分钟后超时。`--silent` 则避免弹出安装向导。`briefOutput` 只留输出最后 4 行拼进错误，完整的 winget 日志在 UI 里没人会看完。

### 5. 收尾：写就绪状态

```go
s.envMu.Lock()
s.env.Ready = true
s.env.Busy = false
s.env.Error = ""
s.env.CLI = launcher
s.env.CLIVersion = cliVersion
s.envMu.Unlock()
s.envLogf("xfmpress %s 已就绪，运行环境检查完成", cliVersion)
```

注意 `envLogf` 在解锁后调用，它自己会再加锁；`envLogf` 改 `Message` 但不碰 `Busy`，所以顺序上先置 `Busy=false` 再写最后一行日志是安全的。

## 几个容易忽略的细节

- **自检结果不会覆盖设置里的 `launcher`**：`s.launcher` 由 `reconfigure` 维护，`env.cli` 是同一份字符串的副本，`app.js` 顶部的 `versionChip` 用的是 `state.version`，环境横幅显示的是 `env`。
- **`MinCLIVersion` 与桌面端功能强耦合**：0.4.19 才引入 `xfm deploy` 与 npm 主题包，如果这里不改，把最低版本调低会让「部署设置」按钮点了没反应，所以注释特意写明了来源。
- **安装中用户关闭窗口**：进程退出 `Bootstrap` 的 goroutine 随之结束，`npm install` 子进程由 `exec.CommandContext` 的 `ctx` 取消（15 分钟超时未到但父进程退出时不会主动 cancel，子进程可能残留到 npm 自己结束）。
- **`Warning` 不阻断**：Node < 18 或升级后 CLI 仍过旧时，`Ready` 仍为 true，首页照常可用，只是横幅多一行黄色提示。

## 相关阅读

- [源码注释 D05｜internal/xfm/toolchain.go](/2026/12/17/src-desktop-xfm-toolchain/)
- [源码注释 D07｜internal/app/server.go](/2026/12/17/src-desktop-app-server/)
- [源码注释 D17｜frontend/app.js](/2026/12/17/src-desktop-frontend-js/)
