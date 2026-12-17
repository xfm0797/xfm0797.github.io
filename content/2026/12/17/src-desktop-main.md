---
lang: zh-CN
translationKey: src-desktop-main
title: 源码注释 D01｜main.go：Wails 窗口怎么把前端和 Go 后端绑在一起
date: 2026-12-17 19:40:00
description: 逐行拆解 XFM Desktop 的 main.go：go:embed 把 frontend/dist 打进二进制、wails.Run 的窗口参数、无边框模式为什么关掉了系统标题栏、OnStartup/OnShutdown 与 Bind 各绑定了什么。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`desktop/main.go` 是整个桌面端唯一的 `package main` 入口，只有 37 行，但它是 Go 侧和 WebView 侧唯一的交汇点：**编译期把 `frontend/dist` 塞进二进制，运行期启动一个 Wails 窗口，再把 `App` 对象的方法暴露给前端 JavaScript**。其余 5000 多行代码分别住在 `internal/xfm`（调 CLI）、`internal/app`（业务）和 `frontend/`（界面）里。

## 它依赖谁

```go
import (
	"embed"   // 把前端产物编进可执行文件，发布时不用再带一个资源目录
	"log"

	"github.com/wailsapp/wails/v2"
	"github.com/wailsapp/wails/v2/pkg/options"
	"github.com/wailsapp/wails/v2/pkg/options/assetserver"
)
```

Wails v2 负责创建原生窗口、嵌入系统 WebView、在 Go 和 JS 之间架一条 JSON-RPC 通道。`go.mod` 里锁定的版本与 `.github/workflows/desktop-release.yml` 的 `WAILS_VERSION` 保持一致，避免 CLI 与库版本错配。

## 编写思路

1. **一个文件只做启动**：搭窗口、给尺寸、注册生命周期钩子，业务一概不写在这里。所有操作都在 `app.go` 里转一道手交给 `internal/app.Server`。
2. **前端产物用 `embed` 而不是路径**：用户下载的是一个可执行文件，双击就能跑。若运行时去读 `frontend/dist`，解压后目录一动就白屏。
3. **无边框窗口**：`Frameless: true` 关掉系统标题栏，由前端顶部 `.topbar` 自绘一条 72px 的标题栏（最小化 / 最大化 / 关闭按钮在 `index.html` 的 `#windowControls`），视觉上和网页版一致。
4. **钩子只挂两个**：`OnStartup` 存下 Wails 注入的 context，供后续 `runtime.WindowMinimise` 之类的调用使用；`OnShutdown` 负责把还在跑的预览进程全部杀掉。

## 关键代码

### 1. 把前端目录编进二进制

```go
//go:embed all:frontend/dist
var assets embed.FS
```

`all:` 前缀很关键：没有它，`go:embed` 会跳过以 `.` 或 `_` 开头的文件；加了 `all:` 才是「整棵树都要」。这个变量必须声明在包级别，且类型只能是 `embed.FS` / `string` / `[]byte` 三者之一。`frontend/dist` 由 `frontend/build.js` 生成，里面只有 `index.html`、`style.css`、`app.js` 三个文件。

### 2. wails.Run：一次把窗口参数说清

```go
err := wails.Run(&options.App{
	Title:            "XFM Desktop",
	Width:            1280,   // 默认窗口大小
	Height:           860,
	MinWidth:         960,    // 再小的话四列统计卡和站点卡片会挤成一团
	MinHeight:        640,
	Frameless:        true,   // 关掉系统标题栏，用前端自绘顶栏
	AssetServer:      &assetserver.Options{Assets: assets},
	BackgroundColour: &options.RGBA{R: 244, G: 248, B: 247, A: 1}, // 与 style.css 的 --bg 同色，避免启动瞬间闪白/闪黑
	OnStartup:        application.startup,
	OnShutdown:       application.shutdown,
	Bind:             []interface{}{application},
})
if err != nil {
	log.Fatal(err)
}
```

`Bind` 把 `application` 指针交给 Wails 反射：所有导出方法（首字母大写）都会出现在前端的 `window.go.main.App` 上，返回的结构体自动转成 JSON。`BackgroundColour` 不是随便填的，它同时决定窗口首帧的底色；如果和页面背景不一致，应用启动时会看到一下明显的闪烁。

### 3. 生命周期：startup 与 shutdown

`main.go` 只引用了两个方法名，实现放在 `app.go`：

```go
func (a *App) startup(ctx context.Context) {
	a.ctx = ctx   // 之后弹窗、最小化、打开浏览器都要靠这个 context
}

func (a *App) shutdown(_ context.Context) {
	a.srv.Shutdown()   // 杀掉所有 xfm dev 子进程，不留下孤儿端口
}
```

## 几个容易忽略的细节

- **`main.go` 和 `app.go` 在 `desktop/` 根目录，而不是 `cmd/` 下**：Wails 的默认约定就是「模块根目录即 window 入口」，`wails build` 会直接在这个目录找 `main` 包；`wails.json` 里只配置了前端目录和构建命令。
- **改前端不需要重新 `wails build`**：`frontend/build.js` 把源文件复制到 `frontend/dist`，`go:embed` 是编译期指令，所以改完样式后至少 `go build` 一次才能进二进制。开发时用 `frontend/dev-server.js` 省掉这一步。
- **`log.Fatal` 是兜底**：窗口起不来（缺 WebView2、Wayland 下缺 WebKitGTK）时 Wails 返回错误，这里直接退出并写日志；Linux 上常见原因就是缺 `libwebkit2gtk-4.1`。
- **为什么不用 `//go:embed frontend`**：把整个 `frontend/` 目录（含 `build.js`、`node_modules` 如果有的话）打进产物会白白膨胀几 MB，只嵌 `dist` 是最小集合。

## 相关阅读

- [XFM Desktop 桌面端教程](/2026/12/17/xfmpress-desktop/)
- [源码注释 D02｜app.go：暴露给前端的 25 个方法](/2026/12/17/src-desktop-app/)
- [源码注释 01｜bin/xfm.js](/2026/12/17/src-bin-xfm/)
