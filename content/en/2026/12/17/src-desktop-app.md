---
lang: en
translationKey: src-desktop-app
title: Source notes D02 | app.go: the 25 methods exposed to the frontend, and why they only forward
date: 2026-12-17 19:40:00
description: Reading desktop/app.go — how the App struct forwards thinly to internal/app.Server, why complex arguments travel as JSON strings, why OpenURL checks the whitelist again at the binding layer, and how the three frameless window controls call the Wails runtime.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`desktop/app.go` is the Wails binding layer. It wraps the 22 business methods of `internal/app.Server` plus 3 window controls as exported methods on `App` — Wails only recognises exported methods on a bound object, so there has to be a shell dedicated to reflection.

## What it depends on

```go
import (
	"context"
	"strings"

	"github.com/wailsapp/wails/v2/pkg/runtime"   // minimise, maximise, quit, open the system browser

	"github.com/xfm0797/xfm/desktop/internal/app"
)

type App struct {
	ctx context.Context   // injected by Wails in OnStartup; window calls need it
	srv *app.Server       // all real work lives here
}

func NewApp() *App {
	return &App{srv: app.NewServer()}
}
```

`app.NewServer()` reads settings, resolves the CLI and starts a background environment check on construction (see [bootstrap.go](/en/2026/12/17/src-desktop-app-bootstrap/)), so by the time the window opens there is state to pull.

## Design decisions

1. **No business logic in the binding layer.** Almost every method is one line of `return a.srv.Xxx(...)`. That keeps the same logic mountable on the local HTTP routes (`Server.Handler()`), so browser debugging and automated tests never need to start Wails.
2. **Complex arguments arrive as JSON strings.** `SaveSiteFields(path, fieldsJSON)`, `SaveDeploySettings(path, settingsJSON)` and `DeploySite(path, optionsJSON)` do not take maps or structs directly. Wails code generation has limited support for generic containers; strings keep `wailsjs/go/models.ts` simple and stop a tampered frontend from injecting extra fields.
3. **Only two return shapes.** Operations return `app.OpResult` (`ok / message / output / error / url / file`), file reads return `app.FileResult`, and site details return `app.SiteDetail`. The frontend only needs three render paths.
4. **Window controls are grouped separately.** `WindowMinimise` / `WindowToggleMaximise` / `Quit` return nothing; they exist purely for the custom title bar.

## Key code

### 1. Method list: 22 business methods + 3 window controls

| Group | Methods | Panel |
|---|---|---|
| State and environment | `GetState`, `RepairEnv` | Home, environment banner |
| Settings | `SaveSettings` (workspace, CLI path) | Settings dialog |
| Site actions | `CreateSite`, `BuildSite`, `CleanSite`, `GetInfo`, `OpenFolder` | Site card buttons |
| Preview | `StartDev`, `StopDev` | Preview / stop on the site card |
| Content | `NewContent`, `ReadContent`, `WriteContent`, `DeleteContent` | New content, content editor |
| Site management | `GetSiteDetail`, `SaveSiteConfig`, `SaveSiteFields` | Themes/plugins and site settings tabs |
| Packages | `InstallPackage`, `UninstallPackage` | Themes / plugins tab |
| Deployment | `SaveDeploySettings`, `DeploySite` | Deploy settings tab, one-click deploy dialog |
| External links | `OpenURL` | Open preview, official site button |
| Window | `WindowMinimise`, `WindowToggleMaximise`, `Quit` | Custom title bar |

### 2. Reading and deleting content: different return types

```go
// Reading returns the file body, so it uses FileResult (which carries content)
func (a *App) ReadContent(path, rel string) app.FileResult {
	return a.srv.ReadContent(path, rel)
}

// Writing and deleting only care about success, so both return OpResult
func (a *App) WriteContent(path, rel, content string) app.OpResult {
	return a.srv.WriteContent(path, rel, content)
}

func (a *App) DeleteContent(path, rel string) app.OpResult {
	return a.srv.DeleteContent(path, rel)
}
```

### 3. OpenURL: a second gate at the binding layer

```go
func (a *App) OpenURL(url string) app.OpResult {
	// Even though the frontend only passes preview URLs or the official site,
	// Go validates again: injected script in the WebView can call this binding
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

`AllowedURL` only allows `http://127.0.0.1:*`, `http://localhost:*` and `https://xfm.loc.cc` (and its subpaths). This layer shares the whitelist with `/api/openurl` in `Server.Handler()`; it does not trust the frontend.

### 4. Window controls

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

They call the Wails `runtime` package directly. `a.ctx` only has a value after `startup`, which is why the frontend waits for bindings (`waitForBindings`) before revealing the buttons — otherwise a click during startup would hit an empty context.

## Details that are easy to miss

- **Adding a bound method means updating three places**: the exported method in `app.go`, `frontend/wailsjs/go/main/App.js` and `App.d.ts` (normally generated by `wails generate module`; maintained by hand in this repo), and the `switch` in `api()` in `frontend/app.js`. Miss the middle one and the frontend throws `b.Xxx is not a function`.
- **`Build(path, flags)` takes `flags` as a string.** The frontend does not send any yet; the parameter exists for a future "custom build flags" option. The server splits it with `strings.Fields` and never involves a shell.
- **`OpenFolder` is not `OpenDirectory`.** The naming difference is historical; it maps to `Server.Open` and reveals the site directory in the system file manager.
- **The `Output` returned by `SaveSettings` is the resolved CLI command.** The frontend shows it in `#launcherNote` inside the settings dialog, so when debugging you can see exactly which `node` and which `xfm.js` were picked.

## Further reading

- [Source notes D01 | main.go](/en/2026/12/17/src-desktop-main/)
- [Source notes D07 | internal/app/server.go](/en/2026/12/17/src-desktop-app-server/)
- [Source notes D17 | frontend/app.js](/en/2026/12/17/src-desktop-frontend-js/)
