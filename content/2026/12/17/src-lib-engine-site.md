---
lang: zh-CN
translationKey: src-lib-engine-site
title: 源码注释 14｜lib/engine/site.js：1730 行的构建核心，一条流水线串起全部模块
date: 2026-12-17 19:00:00
description: Site 类是全站构建的总调度：collect 扫描内容、prepare 算哈希指纹、renderAll 决定走 worker 还是主线程（并附实测并发标定）、collectExtras 触发插件、writeOutput 只写变化的文件并检测路径冲突。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

前面十三篇讲的都是零件：`config` 读配置、`frontmatter` 拆头部、`markdown` 出 HTML、`template` + `theme` 套模板、`render` 是两边共用的管线、`worker` 是线程池、`plugins` 管钩子。`site.js` 是**把这些零件装起来的那一个文件**，也是内核最大的文件（1730 行）。

## 头部写明的五步流程

```
1. 扫描 content/ → 解析 front-matter → 生成 Page 元数据（含摘要与阅读时长）
2. 汇总标签/系列/分类等聚合数据（模板可直接用）
3. 生产模式：worker_threads 并行渲染；开发模式：主线程 + 增量缓存
   两条路径共用 lib/engine/render.js，产物必须逐字节一致
4. 触发插件钩子，收集附加产物（sitemap/rss 等）
5. 写盘 + 复制主题资源
```

对应到 `Site` 的方法，整条流水线是：

```
init()          加载主题、插件、（可选）读增量缓存
  └ collect()   扫 content/：草稿/定时过滤、URL 规范化、摘要、阅读时长、资源摘要
  └ prepare()   建链接索引与聚合数据、生成索引页/分页页/多语言页/集合页，算每页 hash
  └ renderAll() 缓存命中的直接复用；其余走 worker 池或主线程逐页渲染
  └ writeOutput()
        ├ collectExtras()  跑 afterBuild，拿到插件产物（内存）
        ├ 登记全部落盘路径 + 冲突检测
        ├ pruneStale()     删掉本次不会再生成的旧产物
        └ 只写内容有变化的页面 / 只复制更新的资源
```

`build()` 就是按这个顺序串起来：`collect → prepare → renderAll → writeOutput`，再把结果写进增量缓存、触发 `finish` 钩子。

## 构造函数：所有状态都在明面上

```js
constructor(config, root, opts = {}) {
  this.config = config;
  this.config.site = this.config.site || {};
  this.root = root;
  this.mode = opts.mode || 'production';
  // 开发模式默认使用缓存；生产构建必须显式开启，且两种模式共用文件时按 hash 隔离。
  this.incremental = typeof opts.incremental === 'boolean' ? opts.incremental : this.mode !== 'production';
  this.pages = [];          // 所有页面元数据
  this.documents = [];      // 供插件读取的完整文档（含正文 HTML）
  this.theme = null;
  this.plugins = new PluginSystem(this);
  this.helpers = helpers;   // 插件工具集：插件包不 require 核心内部文件，只用 site.helpers
  this.cacheFile = path.join(root, '.xfm', 'cache.json');
  this.cache = null;
  this.contentAssets = [];  // content/ 下的 Page Bundle 附件
  this.scheduledCount = 0;  // 因未来日期被跳过的文章数（定时发布）
  this.siteData = {};       // data/ 目录加载结果
  ...
  this.stats = { pages: 0, assets: 0, cached: 0, workers: 0, written: 0, unchanged: 0 };
  this.highlight = this.config.markdown && this.config.markdown.highlight === false ? false : undefined;
}
```

`incremental` 的默认值规则值得记：**dev 默认开，production 默认关**，且两种模式共用同一个 `cache.json` 时靠哈希区分 —— 因为开发模式下模板产物与生产可能不同（例如插件按 `mode` 决定是否注入统计脚本，`prepare` 里的 `mode` 指纹就是为此加的）。

## collect：扫描内容

```js
const raws = await Promise.all(files.map((f) => fsp.readFile(f, 'utf8')));   // 并行读，不再逐文件串行
```

每个文件解析后做几件事：

```js
// 草稿与定时发布：生产构建默认都不输出，dev 仍可见以便预览
const pubDate = formatDate(data.date) || formatDate(data.published) || null;
const isDraft = data.draft === true;
const isScheduled = pubDate ? pubDate.getTime() > Date.now() : false;
if (this.mode === 'production') {
  if (isDraft && !this.config.buildDrafts) continue;
  if (isScheduled && !this.config.buildScheduled) { this.scheduledCount++; continue; }
}

// 用户手写的 url / permalink / slug 可能省略前导斜杠，统一规范化
const customUrl = data.url || data.permalink || (data.slug ? normalizePath(data.slug) : null);
if (customUrl && hasParentTraversal(customUrl)) {
  throw new Error(`[xfm] ${rel} 的 url / permalink / slug 含 .. 路径段，会写到输出目录之外：${customUrl}`);
}
```

`content/` 下非 `.md/.html` 的文件不会被当成页面，而是作为 **Page Bundle 附件**收进 `contentAssets`，按目录算一份摘要（路径 + mtime + size）存进 `_assetDirDigest` —— 这样改了文章目录里的图片，引用它的页面缓存也会失效。`collect()` 还确定语言列表：`site.languages` 未声明时退化为单语 `[site.lang]`，此时不输出 hreflang、不生成翻译切换，保证单语站产物零变化。

## prepare：哈希是一座「指纹塔」

增量构建的正确性几乎全压在这里：每页的 `hash` 由一串指纹拼成。

```js
this.themeFingerprint = await fingerprint(path.join(this.theme.dir, 'layouts'), path.join(this.theme.dir, 'partials'));
const cfgFingerprint = hash(JSON.stringify({
  mode: this.mode,                       // 插件可按 mode 注入不同内容
  theme: this.theme.dir,
  site: this.config.site,                // 标题/导航改了所有页面都要重渲
  defaults: this.config.defaults,
  markdown: this.config.markdown,
  plugins: this.plugins.fingerprint(this.config),   // 插件升级/改代码/改配置
  data: this.siteData,                   // data/ 文件变化
  collections: this.config.collections,  // 集合配置变化
}));

// 列表页的正文没变，但"列表内容"会随文章增删改变 → 额外掺入文章清单摘要
const postsDigest = hash((this.siteContext.posts || []).map((p) => `${p.url}|${p.title}|${p.date}|${p.excerpt}`).join('\n'));

for (const p of this.pages) {
  const listing = p.listing ? `|${postsDigest}` : '';
  const pluginKey = hasPluginKey ? this.plugins.pageCacheKey(p) : '';
  p.hash = hash(`${p.layout}|${this.themeFingerprint}|${cfgFingerprint}|${p.raw}${listing}${pluginKey}${assetDigest(p)}`);
}
```

每一项都对应一次「如果不加就会出旧页面」的故障：

| 指纹 | 漏掉会怎样 |
| --- | --- |
| `p.raw` | 改了文章内容不重渲 |
| 主题模板指纹 | 改 `base.html` 所有页面还是旧版 |
| `site` / `defaults` / `markdown` | 改站名、导航、高亮开关没反应 |
| 插件指纹 | 升级插件或改插件配置后产物不变 |
| `siteData` | 改了 `data/authors.json`，模板里 `site.data` 还是旧的 |
| `postsDigest`（仅列表页） | 新增文章后首页列表不更新 |
| `pageCacheKey` | `related` 推荐还指向旧文章 |
| `assetDigest` | 换了文章配图但页面 HTML 里的尺寸信息是旧的 |

## renderAll：缓存命中判断与 worker 门槛

```js
// 生产模式下插件若不参与单页渲染，才能安全地交给 worker。
// transformHtml 不算：worker 只做 Markdown + 模板渲染，这类钩子（SEO meta、HTML 压缩）
// 在主线程结果回来后补跑一次。
const workerSafe =
  this.mode === 'production' &&
  pages.length >= this.config.workerThreshold &&
  !this.plugins.has('markdown');
```

注意 `markdown` 钩子会让整个站点退回主线程 —— 它需要在每页渲染**之前**改写 Markdown 源，worker 里没有插件实例。而 `transformHtml` 可以延后到主线程补跑：

```js
// 与 renderPage 的 p.tocData 保持同一语义（只留 h2/h3）
p.tocData = (r.headings || []).filter((h) => h.level >= 2 && h.level <= 3);
...
// transformHtml 在主线程补跑（worker 不做这一步，否则无法并行）
if (this.plugins.has('transformHtml')) {
  for (const p of jobs) {
    const ctx = buildContext({ view: this.serializePage(p), bodyHtml: p.bodyHtml || '', headings: p.tocData || [], site: this.siteContext });
    p.html = await this.plugins.call('transformHtml', p.html, ctx);
  }
}
```

## renderWithPool：实测标定的并发度

```js
/**
 * 并发度决策（实测标定，非拍脑袋）
 * 1000 页 / 32 核实测端到端：1w=504ms  2w=435ms  3w=438ms  4w=471ms  6w=438ms  8w=476ms
 * 结论：worker 的启动成本（线程创建 + 上下文结构化克隆 ≈ 30–60ms/个）
 *       在小任务量下无法被并行收益抵消，最佳区间是 2–4 个。
 * 策略：按"每线程最小工作量"决定并发，而不是按 CPU 核数堆线程。
 */
pickConcurrency(jobCount, totalChars = 0) {
  if (this.config.workers) return Math.max(1, Math.min(jobCount, this.config.workers, 32));
  const MIN_PER_WORKER = 300_000; // 每个 worker 至少承担的源文本字节数
  const byVolume = totalChars > 0 ? Math.ceil(totalChars / MIN_PER_WORKER) : jobCount;
  const byCores = Math.min(os.cpus().length || 1, 4);
  return Math.max(1, Math.min(jobCount, byCores, byVolume));
}
```

分片用 **LPT 贪心装箱**（按源文本体积降序，逐个放进当前负担最轻的桶）：

```js
const sorted = [...jobs].sort((a, b) => b.raw.length - a.raw.length);
const buckets = Array.from({ length: size }, () => ({ weight: 0, jobs: [] }));
for (const p of sorted) {
  let min = buckets[0];
  for (const b of buckets) if (b.weight < min.weight) min = b;
  min.jobs.push(p);
  min.weight += p.raw.length;
}
```

长文先分配、短文填缝，避免某个 worker 分到一堆长文拖尾。worker 的句柄 `{ result, dispose }` 在 `finally` 里全部 `terminate`，无论成功失败都不留线程。

## writeOutput：为什么不是 rm -rf

```js
/**
 * 写输出目录：清陈旧产物 → 写页面 → 复制资源 → 生成插件产物
 * 不再整体 rm -rf，只删除"本次不会再生成"的旧文件：
 * Windows 上全删 500 个页面目录约 1.8s，是构建的主要开销。
 *
 * 内容没变的文件不重写，顺带连目录都不建：NTFS 上 1000 次 mkdir 约 1.1s、
 * 重写 1000 个 8KB 页面约 1.3s，而 stat + 读回来比一下只要 0.6s。
 */
```

具体分四步：

**① 登记全部落盘路径并检测冲突**（同一路径被两个页面/资源/插件产物同时声明就中止）：

```js
const planned = new Set();
const owners = new Map();
const plan = (dest, owner) => {
  planned.add(dest);
  const key = process.platform === 'win32' ? dest.toLowerCase() : dest;   // Windows 大小写不敏感
  const previous = owners.get(key);
  if (previous) collisions.push({ dest, first: previous, second: owner });
  else owners.set(key, owner);
};
```

冲突报错会把两边的来源都打出来（`页面 content/a.md` 与 `插件产物 sitemap.xml`），而不是让后写的静默覆盖先写的。

**② pruneStale 只删陈旧文件**：

```js
// 只清理被删文件所在目录及其祖先，深的先删（父目录要等子目录删完才空）
const sorted = [...dirs].sort((a, b) => b.length - a.length);
// 必须串行：并行 rmdir 时父目录可能先于子目录执行，ENOTEMPTY 留下空目录
for (const d of sorted) await fsp.rmdir(d).catch(() => {});
```

**③ 内容一致就不重写**：`inspectOutput` 先比大小再读内容（`readFile(dest).equals(buf)`）；资源走 `inspectCopy`，按 make 的规则「大小相同且目标不比源旧就算最新」，不读大图内容。

**④ 两阶段落盘**：

```js
// 建目录 + 落盘：两阶段执行，避免 writeFile 早于 mkdir。
// 目标文件原本就在的，目录必然存在，不用再 mkdir。
const dirSet = new Set();
for (const it of writes.concat(copies)) if (!it.existed) dirSet.add(path.dirname(it.dest));
await Promise.all([...dirSet].map((d) => fsp.mkdir(d, { recursive: true })));
await Promise.all(writes.map((it) => fsp.writeFile(it.dest, it.buf)));
await Promise.all(copies.map((it) => fsp.copyFile(it.src, it.dest)));
```

## 几个藏在文件顶部的工具函数

**日期按本地日历日解析**：

```js
// date-only 一律按本地日历日解析。`new Date('2026-11-10')` 按规范是 UTC 零点，
// 东八区看不出差别，但在 UTC-5 会退到 11 月 9 日 —— 西半球用户的文章日期整体前移一天。
function formatDate(v) { ... return new Date(+m[1], +m[2] - 1, +m[3]); }
```

`formatDay` 同理注释：「之前用 `toISOString().slice(0,10)`，对 UTC+8 的 00:00–07:59 会倒退一天」。

**URL → 落盘路径**：

```js
// 路径里的百分号编码要还原：静态服务器都是先解码 URL 再查文件，
// 落盘用 `%E6%8F%92%E4%BB%B6` 会 404。
// 用 decodeURI 而非 decodeURIComponent：后者会把 %2F 变成真斜杠，可能越出目录。
function urlToFilePath(url) {
  let clean = url;
  try { clean = decodeURI(url); } catch (e) { /* 非法转义：按原样落盘 */ }
  if (clean === '/') return 'index.html';
  if (/\.html?$/.test(clean)) return clean.slice(1);
  return path.posix.join(clean.slice(1), 'index.html');
}
```

**增量缓存版本号**：`const CACHE_VERSION = 3;` —— 字段不兼容时整体丢弃旧缓存，避免读到半旧数据（注释举例：旧版缓存没有 `bodyHtml`，命中后插件会拿到空正文）。

## 它内部还生成了哪些「不存在于 content/ 的页面」

`site.js` 后半部分（约 780–1330 行）是各类自动页面的生成逻辑，方法名就是清单：

| 方法 | 生成什么 |
| --- | --- |
| `_paginationPages` | `/page/2/`、`/page/3/`… 以及多语言下的 `/en/page/2/` |
| `_taxonomyPages` | `/tags/x/`、`/categories/x/`、`/series/x/` 聚合页 |
| `_indexPages` | `/archives/`、`/categories/` 等索引页（主题有对应布局才生成） |
| `_langIndexPages` / `_langHomes` | 多语言站各语言的首页与语言首页 |
| `_resolveCollections` / `_collectionPages` | `collections` 配置的自定义集合列表页 |
| `_linkNeighbors` | 给文章注入 `prev` / `next` 相邻页 |

这些页面同样进入 `this.pages`，参与同样的哈希、渲染、冲突检测与落盘 —— 对流水线来说它们和普通 Markdown 页面没有区别。

## 相关阅读

- [源码注释 12｜lib/engine/plugins.js](/2026/12/17/src-lib-engine-plugins/)
- [源码注释 13｜lib/engine/worker.js](/2026/12/17/src-lib-engine-worker/)
- [源码注释 15｜lib/engine/server.js](/2026/12/17/src-lib-engine-server/)
