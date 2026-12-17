---
lang: zh-CN
translationKey: src-lib-engine-helpers
title: 源码注释 06｜lib/engine/helpers.js：给插件的一份稳定工具集，为什么只有七个函数
date: 2026-12-17 19:00:00
description: 插件是独立发布的 npm 包，不能也不该 require xfmpress 内部路径。helpers.js 把 URL 拼接、纯文本提取、HTML 转义这七件插件最常用的事冻结成 site.helpers，面窄是为了长期兼容。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

整个文件 36 行，有效代码只有 7 行：把别的模块的函数重新导出，再 `Object.freeze`。但它解决的是插件体系里最现实的问题 —— **版本兼容**。

## 为什么需要它

文件头注释把理由写透了：

```
插件是独立发布的 npm 包（xfm-plugin-*），既不能也不该去 require xfmpress 的内部文件路径：

  - 用户可能只装了全局 CLI，站点目录里没有 node_modules/xfmpress；
  - 内部路径一旦调整，所有插件包会集体炸掉。

所以引擎在 site.helpers 上挂一份稳定的工具集，插件只依赖它：

  module.exports = (site) => {
    const { absoluteUrl } = site.helpers;
    return { name: 'my-plugin', afterBuild() {} };
  };
```

这条约束直接决定了插件的写法：插件拿到的是 `site` 对象，要用什么从 `site.helpers` 上取，而不是 `require('xfmpress/lib/engine/url')`。

## 关键代码

```js
// 三个来源：URL 工具、渲染后处理、HTML 转义
const { normalizeBase, withBase, absoluteUrl, applyBase } = require('./url');
const { plainText, markdownPlain } = require('./render');
const { escapeHtml } = require('./markdown');

// Object.freeze：插件不能给这份工具集加字段，
// 否则「插件 A 往 helpers 上挂了个函数，插件 B 恰好同名」就会互相覆盖
module.exports = Object.freeze({
  // URL：site.base 补前缀、site.url 拼绝对地址
  normalizeBase,
  withBase,
  absoluteUrl,
  applyBase,
  // 文本：HTML → 纯文本、Markdown → 纯文本、HTML 转义
  plainText,
  markdownPlain,
  escapeHtml,
});
```

## 七个函数分别给谁用

| 函数 | 来源 | 插件里的典型用途 |
| --- | --- | --- |
| `normalizeBase` | `url.js` | 校验 / 归一 `site.base` |
| `withBase` | `url.js` | 生成站内链接时补子路径前缀 |
| `absoluteUrl` | `url.js` | sitemap / RSS / canonical 里拼完整地址 |
| `applyBase` | `url.js` | 插件生成整页 HTML（如 404 页）时补前缀 |
| `plainText` | `render.js` | HTML 正文 → 纯文本摘要（搜索、llms.txt、描述） |
| `markdownPlain` | `render.js` | Markdown 源 → 纯文本（不渲染直接提字） |
| `escapeHtml` | `markdown.js` | 拼 HTML 字符串时转义 `& < > "` |

看起来 `applyBase` 与 `withBase` 有点像，但用途不同：`withBase` 处理单个 URL；`applyBase` 处理**整段 HTML**，把里面所有 `href="/x"` 补上前缀 —— 插件自己生成一页完整 HTML 时用得上。

## 设计取舍：面越窄越安全

注释最后一句是整个文件的价值观：

> 这里只收「与站点语义强相关、插件普遍需要」的函数，保持面窄：面越窄，越不容易在版本升级时变成破坏性变更。

对照一下就知道边界画在哪：

- **收**：URL 拼接、纯文本提取、HTML 转义 —— 每写一个 sitemap / rss / search / llms / seo 插件都会用到，而且语义必须和内核一致（否则插件生成的链接和页面里的链接对不上）；
- **不收**：`Site` 内部方法、`config` 合并、模板编译、路径安全工具。这些要么插件不该碰（安全边界），要么通过 `site` 对象本身已经能拿到。

另外 `helpers` 是挂在 `Site` 实例上的（`this.helpers = helpers`），所以插件在 `apply(site)` 里拿的是一个现成的字段，而不是模块导入 —— 这让「内核换实现」对插件完全透明。

## 相关阅读

- [源码注释 05｜lib/engine/url.js](/2026/12/17/src-lib-engine-url/)
- [源码注释 12｜lib/engine/plugins.js](/2026/12/17/src-lib-engine-plugins/)
