---
lang: zh-CN
translationKey: src-lib-engine-server
title: 源码注释 15｜lib/engine/server.js：开发服务器，不写盘的内存构建与 SSE 热刷新
date: 2026-12-17 19:00:00
description: DevServer 的四块内容：复用同一个 Site 实例的 rebuild、按 URL 建索引的内存路由、处理 base 子路径与 SSE 事件流的请求分发、以及 fs.watch 的防抖、CSS 快速通道、配置与插件热重载。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

文件头四行概述了整个模块：

```
- 内存中按需构建：请求到达时若该页 hash 未变直接返回缓存 HTML
- fs.watch 监听 content/ themes/ plugins/ config 与 npm 安装的 xfmpress-theme-* 包
- 变更后立即增量重建受影响页面，通过 SSE 通知浏览器局部刷新
- 无需写盘，毫秒级反馈
```

## 关键代码

### 1. rebuild：复用 Site 实例

```js
/**
 * 重建站点（复用同一 Site 实例）
 * 修正两处缺陷：
 *  1. 原实现每次变更都 new Site()，插件模块被反复 require，事件监听与内存持续增长
 *  2. theme.invalidate() 在重建之后才调用，等于没清缓存
 */
async rebuild() {
  if (this.pending) return this.pending;          // 并发重建合并成一次
  this.pending = (async () => {
    // 首次：创建并初始化（dev 模式 init 内部会加载增量缓存）；之后：只失效模板缓存
    if (!this.site) {
      this.site = new Site(this.config, this.root, { mode: 'development' });
      await this.site.init();
    } else {
      this.site.theme.invalidate();
    }
    const site = this.site;
    await site.collect();
    await site.prepare();
    await site.renderAll();      // 增量：hash 没变的页直接复用缓存 HTML
    await site.collectExtras();  // 插件产物（search.json / sitemap.xml …）留在内存
    this.indexPages();
    return site;
  })();
  try { return await this.pending; } finally { this.pending = null; }
}
```

`theme.invalidate()` 必须在 `collect` 之前调用（否则还是用旧模板编译出来的函数）。`this.pending` 用来合并并发重建：文件监听 40ms 防抖后可能同时来多个事件，没有它就会同时跑两遍。

### 2. indexPages：把页面与产物都做成 Map

```js
indexPages() {
  const index = new Map();
  for (const p of this.site.pages) {
    index.set(p.url, p);
    if (p.url.endsWith('/')) index.set(p.url + 'index.html', p);   // /post/ 与 /post/index.html 都要命中
  }
  this.pageIndex = index;

  // 插件产物只在内存里（dev 不落盘），按 /path 建索引
  // 目录形式的产物（跳转页 old/index.html）要同时挂上 "/old/"，
  // 否则浏览器请求目录路径会在 dev 下 404，构建出来却是好的
  const extras = new Map();
  for (const it of this.site.extraFiles || []) {
    const p = '/' + it.path;
    const entry = { contents: it.contents, path: p };
    extras.set(p, entry);
    if (p.endsWith('/index.html')) extras.set(p.slice(0, -'index.html'.length), entry);
  }
  this.extraIndex = extras;

  // Page Bundle 附件：dev 不落盘，直接按 /path → 源文件建索引，命中即流式返回
  const contentAssets = new Map();
  for (const a of this.site.contentAssets || []) {
    contentAssets.set('/' + a.dest.replace(/\\/g, '/'), a.src);
  }
  this.contentAssetIndex = contentAssets;
}
```

注释里的 `redirect` 插件例子很典型：它生成 `old/index.html`，生产构建时访问 `/old/` 由静态服务器补 `index.html`，但 dev 服务器的 `extraIndex` 是按精确路径查的 —— 不补挂 `/old/` 就会「线上好好的、本地 404」。

### 3. handle：区分事件流与普通请求

```js
handle(req, res) {
  let pathname;
  try { pathname = decodeURIComponent(new URL(req.url, 'http://localhost').pathname); }
  catch { res.writeHead(400, ...); return res.end('400 Bad Request'); }

  // 子路径部署时事件流也在 base 下面（/blog/__xfm/events）：
  // 只认根路径会让站点 base 非 / 时的热更新静默失效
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

`X-Accel-Buffering: no` 是给 nginx 反代用的：不关的话 nginx 会缓冲 SSE，浏览器一直收不到 `reload`。`retry: 1000` 让 EventSource 断线后 1 秒重连。

### 4. serve：请求的五个去处

顺序是固定的，注册在后面的不会抢前面的：

```js
async serve(pathname, res) {
  const site = this.site;
  if (!site) { res.writeHead(503); return res.end('building…'); }

  // site.base 子路径部署：浏览器请求 /blog/posts/x/，内部路由仍是 /posts/x/
  const base = normalizeBase(this.config.site && this.config.site.base);
  if (base !== '/') {
    const prefix = base.slice(0, -1);
    if (pathname === prefix) pathname = '/';
    else if (pathname.startsWith(prefix + '/')) pathname = pathname.slice(prefix.length);
  }

  // 1) /assets/*：主题 assets 优先，然后站点 public
  const assetName = pathname.startsWith('/assets/') ? pathname.slice(8) : null;
  if (assetName) {
    const p1 = safeJoin(path.join(site.theme.dir, 'assets'), assetName);
    const p2 = safeJoin(path.join(this.root, this.config.publicDir), assetName);
    for (const f of [p1, p2]) if (f && (await isFile(f))) return this.sendFile(f, res);
  }
  // 2) public/ 下的任意路径（favicon、robots.txt…）
  const pub = safeJoin(path.join(this.root, this.config.publicDir), pathname);
  if (pub && (await isFile(pub))) return this.sendFile(pub, res);
  // 3) content/ 的 Page Bundle 附件
  const ca = this.contentAssetIndex && this.contentAssetIndex.get(pathname);
  if (ca && (await isFile(ca))) return this.sendFile(ca, res);
  // 4) 插件产物（内存）
  const extra = this.extraIndex && this.extraIndex.get(pathname);
  if (extra != null) {
    // 目录路径（/old/）本身没有扩展名，MIME 要按真实文件（/old/index.html）判断
    const real = typeof extra === 'string' ? pathname : extra.path;
    res.writeHead(200, { 'Content-Type': MIME[path.extname(real).toLowerCase()] || 'application/octet-stream', 'Cache-Control': 'no-store' });
    return res.end(typeof extra === 'string' ? extra : extra.contents);
  }
  // 5) 页面
  const norm = pathname.endsWith('/') ? pathname + 'index.html' : pathname;
  const page = this.pageIndex.get(pathname) || this.pageIndex.get(norm) || this.pageIndex.get(pathname + '/');
  if (!page) { res.writeHead(404, ...); return res.end(this.notFound(pathname, site)); }
  ...
}
```

`/assets/*` 查找使用本文件自己的 `safeJoin`（不是 `paths.js` 那个）：

```js
function safeJoin(base, rel) {
  const abs = path.resolve(base, '.' + path.posix.normalize('/' + rel));
  const baseAbs = path.resolve(base);
  if (abs !== baseAbs && !abs.startsWith(baseAbs + path.sep)) return null;   // 越界返回 null
  return abs;
}
```

它把 `rel` 规范化成 `/` 开头的绝对路径再拼，`../../etc/passwd` 会被 `normalize` 消化在根以下；越界返回 `null` 而不是抛错，因为对 HTTP 服务器来说「越界 = 找不到文件」返回 404/继续往下匹配更合适。

页面找到之后：

```js
if (!page.html) {
  await site.renderPage(page).then((r) => { page.html = r.html; page.bodyHtml = r.bodyHtml; });
}
let html = page.html;
// 事件流地址跟着 base 走：模板产物里的根绝对路径已由 applyBase 补过前缀，
// 这段是服务端注入的，得自己带上
html = html.replace('</body>', RELOAD_SNIPPET.replace('__XFM_EVENTS__', withBase(base, '/__xfm/events')) + '</body>');
res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8', 'Cache-Control': 'no-store' });
res.end(html);
```

`Cache-Control: no-store` 让每次刷新都拿到最新 HTML；静态资源则是 `no-cache`（带 `ETag`/`Last-Modified` 会更好，但 dev 不在乎）。

### 5. RELOAD_SNIPPET：三种刷新策略

```js
es.addEventListener('reload', function(e){
  var d = JSON.parse(e.data || '{}');
  if (d.kind === 'css') {
    // 只改了 CSS：给所有 stylesheet 加 ?t= 时间戳强制重载，不整页刷新
    document.querySelectorAll('link[rel=stylesheet]').forEach(function(l){
      l.href = l.href.split('?')[0] + '?t=' + Date.now();
    });
    return;
  }
  if (d.kind === 'page' && d.url && d.url !== cur) {
    console.log('[xfm] 其他页面已更新：' + d.url);
    return;    // 改的是别的页，当前页不用动
  }
  // 保持滚动位置刷新
  var y = window.scrollY;
  sessionStorage.setItem('__xfm_scroll', String(y));
  location.reload();
});
window.addEventListener('load', function(){
  var y = sessionStorage.getItem('__xfm_scroll');
  if (y !== null) { sessionStorage.removeItem('__xfm_scroll'); window.scrollTo(0, +y); }
});
```

滚动位置用 `sessionStorage` 跨 `location.reload()` 传递 —— 刷新后回到原来的阅读位置，这是长时间写作时最实际的体验细节。

### 6. watch：防抖、快速通道与三条重载路径

```js
// npm 安装的主题包：开发时直接改包里的模板/CSS 也能热更新
const themePackages = [];
try {
  for (const name of fs.readdirSync(path.join(this.root, 'node_modules'))) {
    if (name.startsWith('xfmpress-theme-')) themePackages.push(path.join(this.root, 'node_modules', name));
  }
} catch (e) { /* 站点没装主题包 */ }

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
  timer = setTimeout(async () => {            // 40ms 防抖：编辑器保存常常连续触发多次事件
    const rel = file ? path.relative(this.root, String(file)) : '';
    const isCss = /\.css$/.test(rel);
    if (isCss) { this.broadcast({ kind: 'css' }); return; }    // CSS 快速通道：不重建、不刷整页

    const isConfig = CONFIG_FILES.includes(path.basename(rel));
    const isPlugin = file ? this._isPluginFile(file) : false;
    const t0 = performance.now();
    try {
      // 配置文件改动：重读配置并重建站点实例（端口等监听参数仍需重启）
      if (isConfig) await this.reloadConfig();
      // 插件代码改动：真正重载插件模块，而不是只在原实例上重建页面
      else if (isPlugin) await this.reloadPlugins();
      await this.rebuild();
      this.broadcast({ kind: 'reload', ms: Math.round(performance.now() - t0), file: rel });
      console.log(`  ↻ ${rel || '变更'}  重建 ${(performance.now() - t0).toFixed(0)}ms`);
    } catch (e) {
      console.error('  构建失败：', e.message);
      this.broadcast({ kind: 'error', message: e.message });   // 报错推给浏览器控制台
    }
  }, 40);
};
```

三种变更三种处置：

| 变更 | 处置 | 为什么 |
| --- | --- | --- |
| `.css` | 广播 `kind: 'css'`，**不重建** | 改样式不需要重新渲染任何页面，浏览器只需换 stylesheet |
| 配置文件 | `reloadConfig()` 后重建 | 配置对象变了，必须新建 `Site` 实例 |
| `plugins/` 下的文件 | `reloadPlugins()` 后重建 | 插件模块代码变了，要让 `requireFresh` 重新 require，并重新跑 `configureServer` |

`reloadConfig` 的注释也记了一个坑：以前只替换 `this.config`，但 `Site` 实例还持有旧配置对象，改标题/主题完全没反应 —— 所以现在把 `this.site = null`，让下次 `rebuild` 按新配置重建实例。

监听方式分两种：目录用 `fs.watch(d, { recursive: true })`（个别平台不支持递归时退回单层监听），配置文件用 `fs.watchFile(abs, { interval: 300 })` —— 因为配置文件在站点根目录，直接监听根目录会收到 `dist/`、`node_modules/` 里的大量无关事件。

`_isPluginFile` 判断变更文件是否落在 `plugins/` 下：

```js
_isPluginFile(file) {
  const pluginsDir = path.join(this.root, 'plugins');
  const abs = path.resolve(String(file));
  return abs === pluginsDir || abs.startsWith(pluginsDir + path.sep);
}
```

`=== pluginsDir` 这一支处理的是某些平台在目录本身变化时 `file` 为空、回调传的是目录路径的情况。

### 7. 插件热重载的顺序

```js
async reloadPlugins() {
  if (!this.site) return;
  if (this.site.plugins.has('unconfigureServer') && this.server) {
    await this.site.plugins.call('unconfigureServer', this.server);
  }
  this.site.reloadPlugins();          // reset 后按 init 的加载序列重新加载（requireFresh）
  await this.applyConfigureServer();  // 新插件重新注册中间件/路由
}
```

先让旧插件注销挂在 server 上的中间件与监听器，再加载新插件重新注册 —— 不注销的话每次改插件都会多挂一层中间件，一个请求被处理 N 次。

## 相关阅读

- [源码注释 14｜lib/engine/site.js](/2026/12/17/src-lib-engine-site/)
- [源码注释 05｜lib/engine/url.js](/2026/12/17/src-lib-engine-url/)
