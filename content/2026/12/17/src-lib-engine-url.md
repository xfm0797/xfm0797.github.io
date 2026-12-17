---
lang: zh-CN
translationKey: src-lib-engine-url
title: 源码注释 05｜lib/engine/url.js：裸 URL 与 site.base，前缀只补一次
date: 2026-12-17 19:00:00
description: site.base 是部署子路径（比如 GitHub Pages 项目页 /xfm/）。url.js 约定了「内部一律用裸 URL，只在产出给浏览器的字符串上补 base」，靠 applyBase 在渲染出口做一次正则替换。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

把站点部署到 GitHub Pages 项目页时，地址是 `https://user.github.io/repo/` 而不是根路径。这时所有链接都要带上 `/repo` 前缀。`url.js` 就是管理这件事的 60 行。

## 核心约定：裸 URL

文件头注释把规则写得很死：

- **页面内部**（聚合、路由、落盘路径、索引）一律用**裸 URL**，即不带 base 的 `/posts/x/` —— 这样 `urlToFilePath` 和增量缓存都不受 base 影响；
- **只在产出给浏览器 / 爬虫的字符串上补前缀**：HTML 里的 `href` / `src`、sitemap / rss 的 `<loc>` / `<link>`、search.json 里的 url。

这个约定带来的最大好处是：**改 `site.base` 不会让增量缓存失效**。缓存键基于裸 URL，同一份站点从 `/` 搬到 `/repo/`，缓存还能命中。

而 HTML 的前缀由 `Theme.render` 在出口统一做一次（主线程与 worker 共用同一处），所以模板里可以放心写 `href="/tags/x/"`。

## 关键代码

### 1. normalizeBase：四步归一

```js
function normalizeBase(base) {
  let b = String(base == null ? '' : base).trim();
  if (!b || b === '.') return '/';        // 空 / "." 都当根路径
  if (!b.startsWith('/')) b = '/' + b;    // 'repo' → '/repo'
  if (!b.endsWith('/')) b += '/';         // '/repo' → '/repo/'
  return b.replace(/\/{2,}/g, '/');       // '/repo//sub//' → '/repo/sub/'
}
```

输出永远是「以 `/` 开头、以 `/` 结尾、没有重复斜杠」的形式，后面所有拼接都依赖这三条不变量。

### 2. withBase：裸 URL → 带 base 的 URL

```js
function withBase(base, url) {
  const b = normalizeBase(base);
  const u = String(url == null ? '' : url);
  if (b === '/') return u;                // 根路径：原样返回，零开销
  const prefix = b.slice(0, -1);          // '/repo/' → '/repo'（去掉结尾斜杠，保留开头）
  if (u === '/') return b;                // 首页：/ → /repo/
  if (!u.startsWith('/')) return prefix + '/' + u;  // 相对路径 'posts/x/' → '/repo/posts/x/'
  return prefix + u;                      // '/tags/x/' → '/repo/tags/x/'
}
```

`prefix = b.slice(0, -1)` 这个写法保证不会拼出 `/repo//tags/`：去掉 base 的尾斜杠，url 自己带前斜杠。

### 3. absoluteUrl：site.url + withBase

```js
function absoluteUrl(siteConfig, url) {
  const cfg = siteConfig || {};
  const origin = String(cfg.url || '').replace(/\/+$/, '');   // 去掉源站结尾斜杠，避免 //posts
  return origin + withBase(cfg.base, url);
}
```

顺序是「源站 → base → 裸 URL」，结果形如 `https://xfm0797.github.io/repo/posts/x/`。插件写 sitemap、RSS、canonical 时都调它。

### 4. applyBase：在 HTML 出口做一次正则替换

```js
// 只认根绝对路径（/x），跳过协议相对地址（//cdn）与完整 URL
const ATTR_DOUBLE = /(\s(?:href|src|poster|action)=")\/(?!\/)([^"]*)"/g;
const ATTR_SINGLE = /(\s(?:href|src|poster|action)=')\/(?!\/)([^']*)'/g;

function applyBase(html, base) {
  const b = normalizeBase(base);
  if (b === '/' || !html) return html;
  const prefix = b.slice(0, -1);
  const repl = (m, lead, rest) => `${lead}${prefix}/${rest}"`;
  const replSingle = (m, lead, rest) => `${lead}${prefix}/${rest}'`;
  return html.replace(ATTR_DOUBLE, repl).replace(ATTR_SINGLE, replSingle);
}
```

逐条拆解：

- 只匹配 **四个属性** `href` / `src` / `poster` / `action`，不会碰 `data-src` 这类别的属性，也不会碰正文文字里的 `/`；
- `\/(?!\/)` 是关键：`//cdn.example.com/x.js` 是协议相对地址，不能补前缀；
- 双引号与单引号分两条正则，因为两条的闭合引号不同；
- 因为模板、Markdown 渲染结果、用户原始 HTML 三类来源都在这一处被统一处理，所以「作者有没有写 base」这个问题在 xfmpress 里根本不存在 —— 写裸路径就对了。

## 为什么不在模板编译时补

如果改成在模板里把 `href="/x"` 翻译成带 base 的形式，就得同时覆盖：Markdown 渲染出的链接、用户写的原始 HTML、插件注入的字符串、主题资产引用（这些走的是 `url` 过滤器）。四处都改，漏一处就是一个 404。**在最终 HTML 字符串上做一次替换**虽然粗暴，但覆盖面是 100%，这也是注释里「主线程与 worker 共用同一处」想强调的。

## 和 helpers 的关系

`url.js` 的四个函数原样挂到 `site.helpers` 上（见 [helpers.js](/2026/12/17/src-lib-engine-helpers/)），插件写 `absoluteUrl(site.config, '/posts/x/')` 就能拿到绝对地址，不需要自己拼 base。

## 相关阅读

- [源码注释 04｜lib/engine/paths.js](/2026/12/17/src-lib-engine-paths/)
- [源码注释 06｜lib/engine/helpers.js](/2026/12/17/src-lib-engine-helpers/)
