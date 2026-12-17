---
lang: en
translationKey: src-desktop-frontend-build
title: Source notes D18 | frontend/build.js and dev-server.js: zero-dependency "build" and live sync
date: 2026-12-17 19:40:00
description: Reading two scripts under 50 lines each — why build.js merely copies three files into dist, how dev-server.js syncs dist on change and masquerades as Vite so Wails dev mode recognises it, the incomplete path-traversal guard, and how wails.json splits the two scripts.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

The desktop frontend has no React, no Vite, no bundler, so "building" needs just two zero-dependency Node scripts: `build.js` copies three source files into `frontend/dist` for `go:embed`; `dev-server.js` serves them during `wails dev` and syncs `dist` whenever a file changes.

## What it depends on

```js
// build.js
const fs = require('fs');
const path = require('path');

const src = __dirname;
const dst = path.join(src, 'dist');
fs.mkdirSync(dst, { recursive: true });

for (const name of ['index.html', 'style.css', 'app.js']) {
  fs.copyFileSync(path.join(src, name), path.join(dst, name));
  console.log('copied ' + name);
}
```

```js
// dev-server.js
const http = require('http');
const fs = require('fs');
const path = require('path');

const PORT = Number(process.env.XFM_DEV_PORT || 5173);
const SRC = __dirname;
const FILES = ['index.html', 'style.css', 'app.js'];
const TYPES = { '.html': 'text/html; charset=utf-8', '.css': 'text/css; charset=utf-8', '.js': 'text/javascript; charset=utf-8' };
```

Node built-ins only. `desktop/frontend/package.json` declares `"build": "node build.js"`, there are no npm dependencies and no `node_modules` is needed.

## Design decisions

1. **Building is copying.** There is no compile step (no TS, JSX or Sass); the sources are HTML/CSS/JS the browser runs directly. The sole purpose of `dist` is giving `go:embed` a stable directory as compile-time input.
2. **`frontend/dev-server.js` imitates Vite's interface.** `wails.json` sets `"frontend:dev:watcher": "node dev-server.js"` and `"frontend:dev:serverUrl": "http://localhost:5173"`. Wails dev mode expects the watcher to print a local URL on start and to trigger rebuilds when `dist` changes; the script syncs `dist` once at startup and again on every change via `fs.watch`.
3. **Why pretend to be Vite.** The lines `console.log('  VITE v7.0.0  ready in 100 ms')` and `->  Local: http://localhost:5173/` match the format Wails's output parser looks for; custom wording might leave Wails unaware the dev server is ready.

## Key code

### 1. build.js: a fixed list of three files

```js
for (const name of ['index.html', 'style.css', 'app.js']) {
  fs.copyFileSync(path.join(src, name), path.join(dst, name));
  console.log('copied ' + name);
}
```

The list is hard-coded rather than iterating the directory: `dist/` lives inside `frontend/`, so iterating would copy `dist` and `node_modules` into themselves. New assets must be added here, to `FILES` in `dev-server.js`, and as a copy under `internal/ui/web/`.

### 2. dev-server.js: sync at startup

```js
function syncDist() {
  const dst = path.join(SRC, 'dist');
  fs.mkdirSync(dst, { recursive: true });
  for (const name of FILES) fs.copyFileSync(path.join(SRC, name), path.join(dst, name));
}

syncDist();
```

`syncDist()` runs once before the server starts: Wails runs `go build` to embed `dist` immediately after the watcher starts, and waiting for the first file change would embed a stale or empty `dist` in the first window.

### 3. Static serving and the traversal check

```js
http.createServer((req, res) => {
  let name = decodeURIComponent(req.url.split('?')[0]);
  if (name === '/') name = '/index.html';
  const file = path.resolve(SRC, '.' + name);
  if (!file.startsWith(SRC)) {
    res.writeHead(403).end('Forbidden');
    return;
  }
  fs.readFile(file, (err, data) => {
    if (err) {
      res.writeHead(404).end('Not found');
      return;
    }
    res.writeHead(200, { 'Content-Type': TYPES[path.extname(file)] || 'application/octet-stream' });
    res.end(data);
  });
}).listen(PORT, '127.0.0.1', () => { ... });
```

Details:

- `path.resolve(SRC, '.' + name)` resolves the URL path and requires the result to stay under `SRC`, blocking `../../etc/passwd` and friends. Note `startsWith(SRC)` is a string prefix check, so `/path/frontend-evil` would theoretically pass — acceptable for a dev tool bound to `127.0.0.1`.
- `decodeURIComponent` runs before the comparison, so `%2e%2e` is decoded first.
- It listens only on `127.0.0.1`, never on the LAN.
- No cache headers: every browser request reads from disk, so development never sees a stale file.

### 4. File watching

```js
for (const name of FILES) {
  fs.watch(path.join(SRC, name), () => syncDist());
}
```

Each file gets its own `fs.watch` rather than watching the whole directory: a change to any of the three triggers `syncDist()` to copy all three, simple and direct. Duplicate events on some platforms (a single save firing twice) are harmless here because copying is idempotent.

## Details that are easy to miss

- **The `XFM_DEV_PORT` environment variable** is used only by `dev-server.js`, defaulting to 5173, matching `frontend:dev:serverUrl` in `wails.json`; changing the port means changing both.
- **Browser debug mode does not need these scripts.** A plain `go build` and visiting `http://127.0.0.1:5199` serves the copies under `internal/ui/web`; `dev-server.js` only serves the WebView in `wails dev`.
- **No CommonJS/ESM mixing.** Both scripts use `require` and `frontend/package.json` has no `"type": "module"`; switching to ESM would not require changes to `wails.json` or the `node` invocations, only `import` inside the scripts.
- **`build.js`'s log lines** (`copied index.html` etc.) show up in the CI `npm run build` step and confirm the three files really landed in `dist`.

## Further reading

- [Source notes D14 | internal/ui/embed.go](/en/2026/12/17/src-desktop-ui-embed/)
- [Source notes D01 | main.go](/en/2026/12/17/src-desktop-main/)
- [Source notes D17 | frontend/app.js](/en/2026/12/17/src-desktop-frontend-js/)
