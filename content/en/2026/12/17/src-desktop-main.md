---
lang: en
translationKey: src-desktop-main
title: Source notes D01 | main.go: how the Wails window wires the frontend to Go
date: 2026-12-17 19:40:00
description: A line-by-line reading of XFM Desktop's main.go — go:embed packing frontend/dist into the binary, the wails.Run window options, why frameless mode drops the system title bar, and what OnStartup, OnShutdown and Bind each attach to.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`desktop/main.go` is the only `package main` entry point in the desktop app. It is 37 lines long, yet it is the single meeting point between Go and the WebView: **it packs `frontend/dist` into the binary at compile time, opens a Wails window at runtime, and exposes the methods of `App` to frontend JavaScript**. The other 5,000+ lines live in `internal/xfm` (wrapping the CLI), `internal/app` (business logic) and `frontend/` (the interface).

## What it depends on

```go
import (
	"embed"   // compile the frontend output into the executable; no resource folder at release time
	"log"

	"github.com/wailsapp/wails/v2"
	"github.com/wailsapp/wails/v2/pkg/options"
	"github.com/wailsapp/wails/v2/pkg/options/assetserver"
)
```

Wails v2 creates the native window, embeds the system WebView and builds a JSON-RPC bridge between Go and JS. The version locked in `go.mod` matches `WAILS_VERSION` in `.github/workflows/desktop-release.yml`, so the CLI and the library version never drift apart.

## Design decisions

1. **One file does only startup.** Set up the window, size it, register lifecycle hooks — no business logic here. Every operation goes through `app.go` into `internal/app.Server`.
2. **Embed the frontend instead of reading a path.** Users download a single executable and double-click it. If the app read `frontend/dist` at runtime, moving the extracted folder would produce a blank window.
3. **Frameless window.** `Frameless: true` removes the system title bar, and the frontend draws its own 72px `.topbar` (minimise / maximise / close live in `#windowControls` in `index.html`), matching the web version visually.
4. **Only two hooks.** `OnStartup` stores the context Wails injects, which later calls such as `runtime.WindowMinimise` need; `OnShutdown` kills any preview processes still running.

## Key code

### 1. Packing the frontend directory into the binary

```go
//go:embed all:frontend/dist
var assets embed.FS
```

The `all:` prefix matters: without it `go:embed` skips files whose names start with `.` or `_`; with `all:` the whole tree is included. The variable must be declared at package level and its type can only be `embed.FS`, `string` or `[]byte`. `frontend/dist` is produced by `frontend/build.js` and contains just `index.html`, `style.css` and `app.js`.

### 2. wails.Run: every window option in one place

```go
err := wails.Run(&options.App{
	Title:            "XFM Desktop",
	Width:            1280,   // default window size
	Height:           860,
	MinWidth:         960,    // any smaller and the four stat cards and site cards squeeze together
	MinHeight:        640,
	Frameless:        true,   // drop the system title bar; the frontend draws its own
	AssetServer:      &assetserver.Options{Assets: assets},
	BackgroundColour: &options.RGBA{R: 244, G: 248, B: 247, A: 1}, // same colour as --bg in style.css, so startup does not flash white or black
	OnStartup:        application.startup,
	OnShutdown:       application.shutdown,
	Bind:             []interface{}{application},
})
if err != nil {
	log.Fatal(err)
}
```

`Bind` hands the `application` pointer to Wails reflection: every exported method (capital first letter) appears on `window.go.main.App` in the frontend, and returned structs are serialised to JSON automatically. `BackgroundColour` is deliberate — it also sets the first-frame colour; if it disagrees with the page background, you see a visible flash when the app starts.

### 3. Lifecycle: startup and shutdown

`main.go` only references the two method names; the implementations are in `app.go`:

```go
func (a *App) startup(ctx context.Context) {
	a.ctx = ctx   // dialogs, minimise and opening the browser all need this context later
}

func (a *App) shutdown(_ context.Context) {
	a.srv.Shutdown()   // kill every xfm dev child process so no orphaned ports remain
}
```

## Details that are easy to miss

- **`main.go` and `app.go` sit at the root of `desktop/`, not under `cmd/`.** Wails expects the module root to be the window entry; `wails build` looks for `package main` there, and `wails.json` only configures the frontend directory and build commands.
- **Editing the frontend does not require `wails build`.** `frontend/build.js` copies sources into `frontend/dist`, and `go:embed` is a compile-time directive, so a style change needs at least one `go build` before it enters the binary. During development `frontend/dev-server.js` avoids that step.
- **`log.Fatal` is the backstop.** When the window cannot start (missing WebView2, missing WebKitGTK on Wayland), Wails returns an error and this exits with a log line; on Linux the usual cause is a missing `libwebkit2gtk-4.1`.
- **Why not `//go:embed frontend`?** Embedding the whole `frontend/` directory (including `build.js`, and `node_modules` if present) would add megabytes for nothing. Embedding only `dist` is the minimal set.

## Further reading

- [XFM Desktop guide](/en/2026/12/17/xfmpress-desktop/)
- [Source notes D02 | app.go: the 25 methods exposed to the frontend](/en/2026/12/17/src-desktop-app/)
- [Source notes 01 | bin/xfm.js](/en/2026/12/17/src-bin-xfm/)
