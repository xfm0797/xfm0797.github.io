---
lang: zh-CN
translationKey: src-lib-engine-render
title: 源码注释 09｜lib/engine/render.js：主线程与 worker 共用的一条渲染管线
date: 2026-12-17 19:00:00
description: render.js 只有 168 行，却是「同一份源文件无论走不走 worker 都产出同样 HTML」的唯一保证。拆解纯文本化、摘要与阅读时长、相对链接解析器、正文渲染与模板上下文组装。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

xfmpress 有一个性能开关：页面数 ≥ `workerThreshold`（默认 40）时，渲染交给 worker 线程池；否则主线程自己渲染。两条路径如果各写一套「解析 → 渲染 → 组装上下文」，迟早会漂移。`render.js` 就是被抽出来的那一份**共用实现**。

## 文件头注释讲了一个真实的故事

```
之前主线程和 worker 各自实现了一遍"解析 front-matter → 渲染 Markdown →
组装模板上下文"，两份实现逐渐漂移，导致同一份源文件在
"页面数 < workerThreshold" 与 ">= workerThreshold" 时产出不同：
  - 相对 .md 链接只在主线程被重写
  - date 格式一个走 UTC、一个走字符串截断
  - page.data.prev/next 只有主线程有
  - 阅读时长为 0，列表页永远不显示

现在这里只保留一份实现，两边都调用，保证产物逐字节一致。
```

这段注释比任何设计文档都值钱：它记录了「为什么会这样」，也解释了为什么 worker.js 里除了通信就是调用这里的函数。

## 关键代码

### 1. 两种纯文本化

```js
/** HTML / 任意输入 → 纯文本（去标签、折叠空白） */
function plainText(input) {
  return String(input == null ? '' : input)
    .replace(/<[^>]*>/g, ' ')
    .replace(/\s+/g, ' ')
    .trim();
}
```

`markdownPlain` 更讲究：**不渲染 HTML，只剥离 Markdown 符号**。原因写在注释里 —— 摘要与字数统计不需要完整解析，在 `collect` 阶段就能拿到，列表页因此也能显示阅读时长。

```js
function markdownPlain(src) {
  return String(src == null ? '' : src)
    .replace(/```[\s\S]*?```/g, ' ')            // 围栏代码块整块丢弃
    .replace(/~~~[\s\S]*?~~~/g, ' ')
    .replace(/!\[[^\]]*\]\([^)]*\)/g, ' ')      // 图片：链接也不留
    // 引用式链接定义 / 脚注定义整行丢弃，否则摘要里会冒出 "[home]: https://..."
    .replace(/^ {0,3}\[[^\]]+\]:[ \t]*\S.*$/gm, ' ')
    .replace(/\[\^[^\]]+\]/g, ' ')              // 脚注引用
    .replace(/!?\[([^\]]*)\]\[[^\]]*\]/g, '$1') // 引用式链接保留文字
    .replace(/\[([^\]]*)\]\([^)]*\)/g, '$1')    // 行内链接保留文字
    .replace(/^\s{0,3}(?:#{1,6}|>)\s?/gm, '')   // 标题 / 引用标记
    .replace(/^\s{0,3}(?:[-*+]|\d{1,9}[.)])\s+/gm, '')  // 列表序号
    .replace(/^\s{0,3}(?:=+|-{2,}|\*{3,})\s*$/gm, ' ')  // setext 标题下划线 / 分隔线
    .replace(/^\s*:{3,}\s*\w*/gm, ' ')          // 提示容器 ::: tip
    .replace(/[`*_~#>|]/g, ' ')                  // 残留的行内符号与表格竖线
    .replace(/\s+/g, ' ')
    .trim();
}
```

顺序有讲究：先整块丢代码和图片，再处理链接（否则链接里的 `[` `]` 会被后面误伤），最后收尾清符号。

### 2. 摘要与阅读时长

```js
const EXCERPT_MAX = 140;
const READ_CHARS_PER_MIN = 350;

function summarize(source, isMd, description) {
  const text = isMd ? markdownPlain(source) : plainText(source);
  // description 优先：作者写了描述就用它，没写才从正文截
  const excerpt = description || (text.length > EXCERPT_MAX ? text.slice(0, EXCERPT_MAX) + '…' : text);
  return { excerpt, readTime: Math.max(1, Math.round(text.length / READ_CHARS_PER_MIN)) };
}
```

中文按 350 字/分钟、最少 1 分钟。两个常数直接写在文件顶部，改口径只改一处。

### 3. 相对链接解析器

Markdown 里写 `[另一篇](./other.md)` 时，浏览器不知道 `.md` 对应哪个页面 URL。这个解析器据此把相对路径映射成真实 URL：

```js
const ABSOLUTE_LINK = /^(?:[a-z][a-z0-9+.-]*:|\/\/|\/|#)/i;

function createLinkResolver(index) {
  return function resolveLink(href, page, cache) {
    if (!href) return href;
    // 带协议、协议相对、根路径、纯锚点：交给浏览器
    if (ABSOLUTE_LINK.test(href)) return href;

    const hit = cache && cache.get(href);
    if (hit !== undefined) return hit;

    const hashAt = href.indexOf('#');
    const anchor = hashAt === -1 ? '' : href.slice(hashAt);      // 拆出 #锚点
    const clean = (hashAt === -1 ? href : href.slice(0, hashAt)).replace(/^\.\//, '').split('?')[0];
    // 相对「当前页面的 rel 目录」做 posix 归一：./a/../b.md → b.md
    const target = path.posix.normalize(path.posix.join(path.posix.dirname(page.rel), clean));

    let found = index.get(target);
    if (!found) {
      // 省略扩展名：./a → a.md
      for (const ext of ['.md', '.markdown', '.html']) {
        found = index.get(target + ext);
        if (found) break;
      }
    }
    if (!found) found = index.get(path.posix.join(target, 'index.md')); // 指向目录

    const result = found ? found + anchor : href;   // 找不到就原样返回，不瞎改
    if (cache) cache.set(href, result);
    return result;
  };
}
```

`index` 是 `Map<rel 路径, 页面 URL>`，由 `site.js` 在 `prepare` 阶段建好并传给 worker（消息里的 `links` 字段）。`cache` 是每个页面一份，避免同一页反复解析同一个链接。

### 4. renderBody 与 buildContext

```js
function renderBody(page, source, opts = {}) {
  const headings = [];                       // 由 markdown 渲染器往里 push 标题，TOC 的来源
  const src = source == null ? '' : String(source);
  if (!page.isMd) return { bodyHtml: src, headings };   // .html 文件原样透传
  const bodyHtml = renderMarkdown(src, { headings, link: opts.link, highlight: opts.highlight });
  return { bodyHtml, headings };
}
```

`buildContext` 把页面视图拼成模板能直接用的上下文，有三处值得注意：

```js
const toc = (headings || []).filter((h) => h.level >= 2 && h.level <= 3);  // 只要 h2 / h3
view.toc = toc;

// 导航本地化：nav 条目可带 translations: { <lang>: { title, url } }
const nav = (site.nav || []).map((item) => {
  const t = item && item.translations && view.lang && item.translations[view.lang];
  if (!t) return item;                     // 没有翻译的条目原样返回，单语站行为不变
  return Object.assign({}, item, { title: t.title != null ? t.title : item.title, url: t.url != null ? t.url : item.url });
});

// 分页页用本页总数，否则回落到站点默认文章流
const postsTotal = pagination ? pagination.total : (site.posts || []).length;

return {
  page: view,
  title: view.title,
  content: stripDuplicateH1(bodyHtml, view.title),  // 正文里的一级标题与页面标题重复时去掉
  data: view.data || {},
  headings: toc,
  excerpt: view.excerpt || '',
  readTime: view.readTime || 0,
  posts: pagination ? pagination.posts : site.posts,
  postsTotal, pagination, nav, site,
};
```

`stripDuplicateH1` 是一个很实用的细节：Hexo 迁过来的文章经常在正文开头再写一遍 `# 标题`，主题又渲染了一次标题，页面上就会出现两个 H1。这里在组装上下文时直接去掉正文里的重复 H1，而不是要求作者改文章。

## 相关阅读

- [源码注释 08｜lib/engine/markdown.js](/2026/12/17/src-lib-engine-markdown/)
- [源码注释 13｜lib/engine/worker.js](/2026/12/17/src-lib-engine-worker/)
