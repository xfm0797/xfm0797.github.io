---
lang: en
translationKey: src-desktop-ui-embed
title: Source notes D14 | internal/ui/embed.go: an embedded frontend for the debugging HTTP mode
date: 2026-12-17 19:40:00
description: Reading the 20-line embed.go — why main.go's frontend/dist and this web/* directory are two separate embeds, how fs.Sub strips the directory prefix before http.FileServer, why panic is acceptable here, and how ui/web stays in sync with frontend/.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`internal/ui/embed.go` is only 20 lines, and its job is to let the last line of `Server.Handler()` — `mux.Handle("/", ui.Handler())` — return the frontend page. It serves **debugging and tests**: opening the desktop UI in a browser, or driving a full front end and back end from Go tests with `httptest`, without starting a Wails window.

## What it depends on

```go
// Package ui embeds the desktop application's web frontend.
package ui

import (
	"embed"
	"io/fs"
	"net/http"
)

//go:embed web/*
var assets embed.FS

// Handler serves the embedded UI at the site root.
func Handler() http.Handler {
	sub, err := fs.Sub(assets, "web")
	if err != nil {
		panic(err)
	}
	return http.FileServer(http.FS(sub))
}
```

## Design decisions

1. **Two assets, two entry points.** At runtime Wails uses `//go:embed all:frontend/dist` in `main.go`; this `web/*` copy serves `Handler()`. Why not unify? Wails's `AssetServer` only needs `dist`, and `ui` cannot embed `frontend/dist` because `go:embed` does not allow `..` paths, so the three files are copied into `internal/ui/web/`.
2. **Strip the `web` prefix.** `//go:embed web/*` stores paths like `web/index.html` and `web/app.js`; handing that straight to `http.FileServer` would serve `/web/index.html`. `fs.Sub(assets, "web")` re-roots it, so URLs match the Wails mode (`/`, `/style.css`, `/app.js`).
3. **`http.FileServer` is enough.** This is just a local static file server for debugging: no routing, no templates, no gzip. One standard-library line suffices.

## Key code

### 1. `web/*` versus `web/`

```go
//go:embed web/*
var assets embed.FS
```

Writing `web/*` rather than `web` embeds the files under `web` without nesting an extra `web` layer at the root of the `embed.FS` — though `fs.Sub` would handle either. The choice mirrors `all:frontend/dist` in `main.go`: be specific about the directory so `embed.go` itself or other sibling files are not pulled in.

### 2. fs.Sub and panic

```go
sub, err := fs.Sub(assets, "web")
if err != nil {
	panic(err)
}
```

`fs.Sub` only errors when the subdirectory does not exist, and `web` is guaranteed to exist at compile time (`go:embed` fails the build when nothing matches), so `err` is effectively always nil. `panic` rather than returning an error is because `Handler()`'s signature (`http.Handler`) slots straight into `mux.Handle("/", ui.Handler())`; changing it to `(http.Handler, error)` would force two extra error-handling lines at every call site for no runtime benefit. This is a fair case for "unreachable errors may panic".

### 3. Keeping in sync: three files maintained by hand

`internal/ui/web/` holds `index.html`, `style.css` and `app.js`, copies of the same-named files in `frontend/`:

```bash
# how they are synced during development (equivalent to the copy in frontend/build.js plus wails build packing)
cp frontend/index.html frontend/style.css frontend/app.js internal/ui/web/
```

`frontend/build.js` only copies those three files into `frontend/dist` for Wails; it does not update `internal/ui/web`. So after changing the frontend, sync both, or the Wails window shows the new UI while HTTP debugging mode still serves the old page — an easy way to conclude "my change did nothing".

## Details that are easy to miss

- **No custom 404.** `http.FileServer` returns plain-text `404 page not found` rather than `index.html`; this mode is not an SPA, the frontend is a single page and needs no history fallback.
- **`ui.Handler()` builds a new `http.FileServer` on each call**, but it is only called once from `Server.Handler()`, so there is no performance concern.
- **`go:embed web/*` matches every file under `web`**, future `.map` or image files included, with no code change; files starting with `.` or `_` would need `all:web`.
- **Both `internal/ui/web` and `frontend/dist` are tracked in git.** The root `.gitignore` ignores `dist/`, yet `frontend/dist` is a compile-time input to `go:embed` and has to ship with the repo or `go build` fails outright; same for `ui/web`. After changing the frontend, update three places: the `frontend/` sources, `frontend/dist` and `internal/ui/web`.

## Further reading

- [Source notes D01 | main.go](/en/2026/12/17/src-desktop-main/)
- [Source notes D07 | internal/app/server.go](/en/2026/12/17/src-desktop-app-server/)
- [Source notes D18 | frontend/build.js and dev-server.js](/en/2026/12/17/src-desktop-frontend-build/)
