---
lang: en
translationKey: src-lib-engine-server
title: "Source notes 15 | lib/engine/server.js: the dev server, in-memory builds and SSE hot reload"
date: 2026-12-17 19:00:00
description: Four parts of DevServer — rebuild reusing one Site instance, an in-memory router indexed by URL, request dispatch handling base sub-paths and the SSE event stream, and fs.watch with debouncing, a CSS fast path and config/plugin hot reload.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

Four lines at the top summarise the module:

```
- On-demand in-memory build: when a request arrives and the page hash is unchanged, return the cached HTML
- fs.watch monitors content/ themes/ plugins/ config and npm-installed xfmpress-theme-* packages
- After a change, incrementally rebuild affected pages and notify the browser via SSE for partial refresh
- No disk writes, millisecond feedback
```

## Key code

### 1. rebuild: reusing the Site instance

```js
/**
 * Rebuild the site (reusing the same Site instance)
 * Fixes two defects:
 *  1. The old implementation did new Site() on every change, re-requiring plugin modules so listeners and memory kept growing
 *  2. theme.invalidate() was called after the rebuild, which meant the cache was never cleared
 */
async rebuild() {
  if (this.pending) return this.pending;          // concurrent rebuilds collapse into one
  this.pending = (async () => {
    // First time: create and initialise (dev init loads the incremental cache); afterwards: only invalidate the template cache
    if (!this.site) {
      this.site = new Site(this.config, this.root, { mode: 'development' });
      await this.site.init();
    } else {
      this.site.theme.invalidate();
    }
    const site = this.site;
    await site.collect();
    await site.prepare();
    await site.renderAll();      // incremental: pages whose hash is unchanged reuse cached HTML
    await site.collectExtras();  // plugin artifacts (search.json / sitemap.xml …) stay in memory
    this.indexPages();
    return site;
  })();
  try { return await this.pending; } finally { this.pending = null; }
}
```

`theme.invalidate()` must be called before `collect` (otherwise the old compiled template functions are still used). `this.pending` coalesces concurrent rebuilds: after the 40ms debounce several file events may arrive together, and without it the rebuild would run twice.

### 2. indexPages: both pages and artifacts become Maps

```js
indexPages() {
  const index = new Map();
  for (const p of this.site.pages) {
    index.set(p.url, p);
    if (p.url.endsWith('/')) index.set(p.url + 'index.html', p);   // both /post/ and /post/index.html must hit
  }
  this.pageIndex = index;

  // Plugin artifacts live in memory only (dev does not write to disk); index them by /path.
  // Directory artifacts (redirect pages old/index.html) must also be registered under "/old/",
  // otherwise the browser's request for the directory path 404s in dev while a build works fine.
  const extras = new Map();
  for (const it of this.site.extraFiles || []) {
    const p = '/' + it.path;
    const entry = { contents: it.contents, path: p };
    extras.set(p, entry);
    if (p.endsWith('/index.html')) extras.set(p.slice(0, -'index.html'.length), entry);
  }
  this.extraIndex = extras;

  // Page Bundle attachments: dev does not write them to disk, so index /path → source file directly and stream on hit
  const contentAssets = new Map();
  for (const a of this.site.contentAssets || []) {
    contentAssets.set('/' + a.dest.replace(/\\/g, '/'), a.src);
  }
  this.contentAssetIndex = contentAssets;
}
```

The `redirect` plugin example in the comment is typical: it generates `old/index.html`. In production, requesting `/old/` is served by the static server appending `index.html`, but the dev server's `extraIndex` looks up exact paths — without registering `/old/` too, you get "works online, 404 locally".

### 3. handle: separating the event stream from normal requests

```js
handle(req, res) {
  let pathname;
  try { pathname = decodeURIComponent(new URL(req.url, 'http://localhost').pathname); }
  catch { res.writeHead(400, ...); return res.end('400 Bad Request'); }

  // With sub-path deployment the event stream also lives under base (/blog/__xfm/events):
  // matching only the root path would silently break hot reload when site.base is not /
  const base = normalizeBase(this.config && this.config.site && this.config.site.base);
  const eventsPath = base !== '/' && pathname.startsWith(base) ? '/' + pathname.slice(base.length) : pathname;

  if (eventsPath === '/__xfm/events') {
    res.writeHead(200, { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache, no-transform', Connection: 'keep-alive', 'X-Accel-Buffering': 'no' });
    res.write('retry: 1000\n\n');
    this.clients.add(res);
    req.on('close', () => this.clients.delete(res));
    return;
  }
  this.serve(pathname, res).catch((e) => { res.writeHead(500, ...); res.end('500 ' + e.message); });
}
```

`X-Accel-Buffering: no` is for nginx reverse proxies: without it nginx buffers the SSE stream and the browser never receives `reload`. `retry: 1000` makes EventSource reconnect one second after a disconnect.

### 4. serve: five destinations for a request

The order is fixed; later entries never pre-empt earlier ones:

```js
async serve(pathname, res) {
  const site = this.site;
  if (!site) { res.writeHead(503); return res.end('building…'); }

  // site.base sub-path deployment: the browser requests /blog/posts/x/, internal routing is still /posts/x/
  const base = normalizeBase(this.config.site && this.config.site.base);
  if (base !== '/') {
    const prefix = base.slice(0, -1);
    if (pathname === prefix) pathname = '/';
    else if (pathname.startsWith(prefix + '/')) pathname = pathname.slice(prefix.length);
  }

  // 1) /assets/*: theme assets first, then the site's public directory
  const assetName = pathname.startsWith('/assets/') ? pathname.slice(8) : null;
  if (assetName) {
    const p1 = safeJoin(path.join(site.theme.dir, 'assets'), assetName);
    const p2 = safeJoin(path.join(this.root, this.config.publicDir), assetName);
    for (const f of [p1, p2]) if (f && (await isFile(f))) return this.sendFile(f, res);
  }
  // 2) Any path under public/ (favicon, robots.txt…)
  const pub = safeJoin(path.join(this.root, this.config.publicDir), pathname);
  if (pub && (await isFile(pub))) return this.sendFile(pub, res);
  // 3) Page Bundle attachments under content/
  const ca = this.contentAssetIndex && this.contentAssetIndex.get(pathname);
  if (ca && (await isFile(ca))) return this.sendFile(ca, res);
  // 4) Plugin artifacts (in memory)
  const extra = this.extraIndex && this.extraIndex.get(pathname);
  if (extra != null) {
    // A directory path (/old/) has no extension of its own, so the MIME type comes from the real file (/old/index.html)
    const real = typeof extra === 'string' ? pathname : extra.path;
    res.writeHead(200, { 'Content-Type': MIME[path.extname(real).toLowerCase()] || 'application/octet-stream', 'Cache-Control': 'no-store' });
    return res.end(typeof extra === 'string' ? extra : extra.contents);
  }
  // 5) Pages
  const norm = pathname.endsWith('/') ? pathname + 'index.html' : pathname;
  const page = this.pageIndex.get(pathname) || this.pageIndex.get(norm) || this.pageIndex.get(pathname + '/');
  if (!page) { res.writeHead(404, ...); return res.end(this.notFound(pathname, site)); }
  ...
}
```

`/assets/*` lookups use this file's own `safeJoin` (not the one in `paths.js`):

```js
function safeJoin(base, rel) {
  const abs = path.resolve(base, '.' + path.posix.normalize('/' + rel));
  const baseAbs = path.resolve(base);
  if (abs !== baseAbs && !abs.startsWith(baseAbs + path.sep)) return null;   // out of bounds returns null
  return abs;
}
```

It normalises `rel` into a root-anchored path before joining, so `../../etc/passwd` is absorbed below the root by `normalize`; escaping returns `null` instead of throwing, because for an HTTP server "out of bounds = file not found" and a 404 (or falling through) is the right response.

Once the page is found:

```js
if (!page.html) {
  await site.renderPage(page).then((r) => { page.html = r.html; page.bodyHtml = r.bodyHtml; });
}
let html = page.html;
// The event stream URL follows base: root-absolute paths in template output are already prefixed by applyBase,
// but this snippet is injected by the server, so it must add the prefix itself
html = html.replace('</body>', RELOAD_SNIPPET.replace('__XFM_EVENTS__', withBase(base, '/__xfm/events')) + '</body>');
res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8', 'Cache-Control': 'no-store' });
res.end(html);
```

`Cache-Control: no-store` guarantees every refresh gets the newest HTML; static assets use `no-cache` (ETag/Last-Modified would be nicer, but dev does not care).

### 5. RELOAD_SNIPPET: three reload strategies

```js
es.addEventListener('reload', function(e){
  var d = JSON.parse(e.data || '{}');
  if (d.kind === 'css') {
    // Only CSS changed: add a ?t= timestamp to every stylesheet to force reload, no full page refresh
    document.querySelectorAll('link[rel=stylesheet]').forEach(function(l){
      l.href = l.href.split('?')[0] + '?t=' + Date.now();
    });
    return;
  }
  if (d.kind === 'page' && d.url && d.url !== cur) {
    console.log('[xfm] another page was updated: ' + d.url);
    return;    // a different page changed, the current one does not need to move
  }
  // Refresh while keeping the scroll position
  var y = window.scrollY;
  sessionStorage.setItem('__xfm_scroll', String(y));
  location.reload();
});
window.addEventListener('load', function(){
  var y = sessionStorage.getItem('__xfm_scroll');
  if (y !== null) { sessionStorage.removeItem('__xfm_scroll'); window.scrollTo(0, +y); }
});
```

The scroll position travels across `location.reload()` through `sessionStorage` — after a refresh you return to where you were reading, the most practical comfort detail during long writing sessions.

### 6. watch: debouncing, the fast path and three reload routes

```js
// npm-installed theme packages: editing templates/CSS inside the package also hot-reloads in development
const themePackages = [];
try {
  for (const name of fs.readdirSync(path.join(this.root, 'node_modules'))) {
    if (name.startsWith('xfmpress-theme-')) themePackages.push(path.join(this.root, 'node_modules', name));
  }
} catch (e) { /* the site has no theme packages */ }

const dirs = [
  path.join(this.root, this.config.contentDir),
  path.join(this.root, 'themes'),
  path.join(this.root, 'plugins'),
  path.join(this.root, this.config.publicDir),
  ...themePackages,
].filter((d) => fs.existsSync(d));

let timer = null;
const onChange = (file) => {
  clearTimeout(timer);
  timer = setTimeout(async () => {            // 40ms debounce: editors usually fire several events on save
    const rel = file ? path.relative(this.root, String(file)) : '';
    const isCss = /\.css$/.test(rel);
    if (isCss) { this.broadcast({ kind: 'css' }); return; }    // CSS fast path: no rebuild, no full refresh

    const isConfig = CONFIG_FILES.includes(path.basename(rel));
    const isPlugin = file ? this._isPluginFile(file) : false;
    const t0 = performance.now();
    try {
      // Config file changed: re-read config and rebuild the site instance (listening parameters such as port still need a restart)
      if (isConfig) await this.reloadConfig();
      // Plugin code changed: genuinely reload plugin modules, not just rebuild pages on the old instance
      else if (isPlugin) await this.reloadPlugins();
      await this.rebuild();
      this.broadcast({ kind: 'reload', ms: Math.round(performance.now() - t0), file: rel });
      console.log(`  ↻ ${rel || 'changed'}  rebuilt in ${(performance.now() - t0).toFixed(0)}ms`);
    } catch (e) {
      console.error('  build failed:', e.message);
      this.broadcast({ kind: 'error', message: e.message });   // push errors to the browser console
    }
  }, 40);
};
```

Three kinds of change, three responses:

| Change | Response | Why |
| --- | --- | --- |
| `.css` | Broadcast `kind: 'css'`, **no rebuild** | A style change needs no page re-render; the browser only swaps stylesheets |
| Config file | `reloadConfig()` then rebuild | The config object changed, so a new `Site` instance is required |
| Files under `plugins/` | `reloadPlugins()` then rebuild | Plugin module code changed; `requireFresh` must re-require it and `configureServer` must run again |

`reloadConfig` also records a pitfall in its comments: it used to replace only `this.config`, but the `Site` instance still held the old config object, so changing the title or theme had no effect — now it sets `this.site = null` so the next `rebuild` recreates the instance from the new config.

Watching uses two approaches: directories via `fs.watch(d, { recursive: true })` (falling back to single-level watching on platforms that do not support recursion), and config files via `fs.watchFile(abs, { interval: 300 })` — because config files sit in the site root, and watching the root directory directly would receive a flood of irrelevant events from `dist/` and `node_modules/`.

`_isPluginFile` checks whether a changed file falls under `plugins/`:

```js
_isPluginFile(file) {
  const pluginsDir = path.join(this.root, 'plugins');
  const abs = path.resolve(String(file));
  return abs === pluginsDir || abs.startsWith(pluginsDir + path.sep);
}
```

The `=== pluginsDir` branch handles platforms where `file` is empty when the directory itself changes and the callback receives the directory path instead.

### 7. Order of plugin hot reload

```js
async reloadPlugins() {
  if (!this.site) return;
  if (this.site.plugins.has('unconfigureServer') && this.server) {
    await this.site.plugins.call('unconfigureServer', this.server);
  }
  this.site.reloadPlugins();          // after reset, reload in the same order as init (requireFresh)
  await this.applyConfigureServer();  // new plugins register middleware/routes again
}
```

Old plugins first unregister middleware and listeners from the server, then new plugins load and register — without unregistering, every plugin edit would add another middleware layer and each request would be handled N times.

## Further reading

- [Source notes 14 | lib/engine/site.js](/en/2026/12/17/src-lib-engine-site/)
- [Source notes 05 | lib/engine/url.js](/en/2026/12/17/src-lib-engine-url/)
