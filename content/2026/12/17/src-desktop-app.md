---
lang: zh-CN
translationKey: src-desktop-app
title: 源码注释 D02｜app.go：暴露给前端的 25 个方法，为什么只做转发
date: 2026-12-17 19:40:00
description: 拆解 desktop/app.go：App 结构体怎样薄薄地转给 internal/app.Server、复杂参数为什么都传 JSON 字符串、OpenURL 为什么在绑定层再做一次白名单、无边框窗口的三个控制方法怎么调用 Wails runtime。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`desktop/app.go` 是 Wails 的绑定层。它把 `internal/app.Server` 的 22 个业务方法加 3 个窗口控制方法包成 `App` 的导出方法——Wails 只认「绑定的对象上的导出方法」，所以这里必须有一个专门给反射看的壳。

## 它依赖谁

```go
import (
	"context"
	"strings"

	"github.com/wailsapp/wails/v2/pkg/runtime"   // 最小化、最大化、退出、打开系统浏览器

	"github.com/xfm0797/xfm/desktop/internal/app"
)

type App struct {
	ctx context.Context   // Wails 在 OnStartup 里注入，窗口操作都要用
	srv *app.Server       // 真正的业务都在这里
}

func NewApp() *App {
	return &App{srv: app.NewServer()}
}
```

`app.NewServer()` 在构造时就读设置、解析 CLI、并在后台发起一次环境自检（见 [bootstrap.go](/2026/12/17/src-desktop-app-bootstrap/)），所以窗口一打开就已有可用的状态可拉。

## 编写思路

1. **绑定层零业务**：每个方法基本是一行 `return a.srv.Xxx(...)`。这样同一套业务还能挂到本地 HTTP 路由上（`Server.Handler()`），做浏览器调试和自动化测试时不用启动 Wails。
2. **复杂参数用 JSON 字符串传**：`SaveSiteFields(path, fieldsJSON)`、`SaveDeploySettings(path, settingsJSON)`、`DeploySite(path, optionsJSON)` 都不直接收 map / struct。Wails 生成 TypeScript 模型时对泛型容器支持有限，传字符串让 `wailsjs/go/models.ts` 保持简单，也顺便避免前端伪造出带额外字段的对象。
3. **返回值统一成两个类型**：操作类返回 `app.OpResult`（`ok / message / output / error / url / file`），读文件返回 `app.FileResult`，读站点详情返回 `app.SiteDetail`。前端只有这三套渲染逻辑。
4. **窗口操作单独分组**：`WindowMinimise` / `WindowToggleMaximise` / `Quit` 不返回任何值，它们只服务于前端自绘的标题栏。

## 关键代码

### 1. 方法清单：22 个业务 + 3 个窗口

| 分组 | 方法 | 对应面板 |
|---|---|---|
| 状态与环境 | `GetState`、`RepairEnv` | 首页、环境横幅 |
| 设置 | `SaveSettings`（工作目录、CLI 路径） | 设置弹窗 |
| 站点操作 | `CreateSite`、`BuildSite`、`CleanSite`、`GetInfo`、`OpenFolder` | 站点卡片按钮 |
| 预览 | `StartDev`、`StopDev` | 站点卡片的预览 / 停止 |
| 内容 | `NewContent`、`ReadContent`、`WriteContent`、`DeleteContent` | 新建内容、内容编辑 |
| 站点管理 | `GetSiteDetail`、`SaveSiteConfig`、`SaveSiteFields` | 主题/插件、站点设置标签页 |
| 包管理 | `InstallPackage`、`UninstallPackage` | 主题 / 插件标签页 |
| 部署 | `SaveDeploySettings`、`DeploySite` | 部署设置标签页、一键部署弹窗 |
| 外部链接 | `OpenURL` | 打开预览、官方网站按钮 |
| 窗口 | `WindowMinimise`、`WindowToggleMaximise`、`Quit` | 自绘标题栏 |

### 2. 读内容与删内容：返回类型不同

```go
// 读文件要把正文带回来，所以用 FileResult（含 content 字段）
func (a *App) ReadContent(path, rel string) app.FileResult {
	return a.srv.ReadContent(path, rel)
}

// 写 / 删只关心成功与否，统一返回 OpResult
func (a *App) WriteContent(path, rel, content string) app.OpResult {
	return a.srv.WriteContent(path, rel, content)
}

func (a *App) DeleteContent(path, rel string) app.OpResult {
	return a.srv.DeleteContent(path, rel)
}
```

### 3. OpenURL：绑定层再拦一次

```go
func (a *App) OpenURL(url string) app.OpResult {
	// 即使前端只传预览地址或官网，Go 侧也要自己校验：
	// 网页里任何一段被注入的脚本都能调用这个绑定
	if !app.AllowedURL(url) {
		return app.OpResult{Error: "只允许打开本地预览地址或官方网站"}
	}
	runtime.BrowserOpenURL(a.ctx, url)
	if strings.HasPrefix(url, app.OfficialSite) {
		return app.OpResult{OK: true, Message: "已在浏览器打开官方网站"}
	}
	return app.OpResult{OK: true, Message: "已在浏览器打开预览"}
}
```

`AllowedURL` 只放行 `http://127.0.0.1:*`、`http://localhost:*` 和 `https://xfm.loc.cc`（及其子路径）。这一层和 `Server.Handler()` 的 `/api/openurl` 走的是同一个白名单，不依赖前端自觉。

### 4. 窗口控制

```go
func (a *App) WindowMinimise() {
	runtime.WindowMinimise(a.ctx)
}

func (a *App) WindowToggleMaximise() {
	runtime.WindowToggleMaximise(a.ctx)
}

func (a *App) Quit() {
	runtime.Quit(a.ctx)
}
```

这三个方法直接调 Wails 的 `runtime` 包。`a.ctx` 只有在 `startup` 之后才有值，所以前端要等绑定就绪（`waitForBindings`）再显示按钮，避免启动瞬间点击空 context。

## 几个容易忽略的细节

- **改绑定方法必须同步改三处**：`app.go` 的导出方法、`frontend/wailsjs/go/main/App.js` 与 `App.d.ts`（由 `wails generate module` 生成，本仓库里是手工维护的）、以及 `frontend/app.js` 里 `api()` 的 `switch`。漏掉中间那步，前端会报 `b.Xxx is not a function`。
- **`Build(path, flags)` 的 `flags` 是字符串**：前端目前不传，接口留着是给以后「自定义构建参数」用的；服务端用 `strings.Fields` 拆开，不做 shell 解释。
- **`OpenFolder` 不是 `OpenDirectory`**：名字差异只是历史原因，它对应 `Server.Open`，作用是用系统文件管理器打开站点目录。
- **`SaveSettings` 返回的 `Output` 里是解析后的 CLI 启动命令**，前端把它显示在设置弹窗的 `#launcherNote` 里，排错时能直接看到到底用了哪个 `node` 和哪份 `xfm.js`。

## 相关阅读

- [源码注释 D01｜main.go](/2026/12/17/src-desktop-main/)
- [源码注释 D07｜internal/app/server.go](/2026/12/17/src-desktop-app-server/)
- [源码注释 D17｜frontend/app.js](/2026/12/17/src-desktop-frontend-js/)
