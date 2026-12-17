---
lang: zh-CN
translationKey: src-lib-engine-markdown
title: 源码注释 08｜lib/engine/markdown.js：1194 行的 Markdown 编译器，线性扫描、零依赖
date: 2026-12-17 19:00:00
description: xfmpress 最大的单个文件之一：一条行内正则带 19 个分支按优先级排列、9 个预建正则池避免递归时反复编译、先词法切分再转义的高亮器、定义预收集与「上一行惰性判断」的性能取舍，以及列表解析的 CommonMark 细节。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

`markdown.js` 是内核最长的文件之一（1194 行），实现了 xfmpress 用的全部 Markdown 语法。文件头一句就是设计目标：

```
单文件零依赖、线性扫描、避免回溯正则、输出可直接内联的 HTML。
支持：ATX/Setext 标题(自动锚点+目录采集)、段落、强调/加粗/删除线/行内代码、
      围栏代码块(带语言钩子)、缩进代码块、GFM 表格、引用、
      有序/无序/任务列表(含续行、惰性续行与嵌套)、分隔线、
      行内链接 / 引用式链接([text][ref]、[ref])、图片、自动链接、
      脚注、反斜杠转义、硬换行、原始 HTML 透传、HTML 实体转义。
不支持（刻意保持精简）：数学公式、定义列表（可由插件注入）。
```

## 关键代码

### 1. 行内解析：一条正则，19 个分支

```js
const INLINE = new RegExp(
  [
    '\\\\([\\\\`*_{}\\[\\]()#+\\-.!>~|])',            // 1 反斜杠转义
    '\\[\\^([^\\]\\s]+)\\]',                          // 2 脚注引用
    '(`+)([\\s\\S]*?)\\3',                            // 3,4 行内代码
    '<(https?:\\/\\/[^\\s>]+)>',                      // 5 自动链接
    '(!?)\\[([^\\]]*)\\]\\(([^)\\s]+)(?:\\s+"([^"]*)")?\\)', // 6-9 行内链接/图片
    '(!?)\\[([^\\]]*)\\]\\[([^\\]]*)\\]',             // 10-12 [text][ref]
    '(!?)\\[([^\\]]+)\\](?!\\(|\\[)',                 // 13,14 [ref] 简写
    '\\*\\*([^*\\n]+?)\\*\\*',                        // 15 加粗
    '~~([^~\\n]+?)~~',                                // 16 删除线
    '(?<![*\\w])\\*([^*\\n]+?)\\*(?![*\\w])',          // 17 斜体 *
    '(?<![_\\w])_([^_\\n]+?)_(?![_\\w])',              // 18 斜体 _
    '(https?:\\/\\/[^\\s<>()"\\u4e00-\\u9fa5]+...)',  // 19 裸链接
  ].join('|'),
  'g'
);
```

注释写明「**分支顺序即优先级**」：转义 → 脚注 → 行内代码（内容不再解析）→ 自动链接 → 行内链接 → 完整引用 → 简写引用 → 加粗/删除线/斜体 → 裸链接。引用分支放在行内链接之后，是为了保证 `[a](b)` 不会被 `[a]` 抢先命中。

配套的还有一个**正则池**：

```js
// 预建 9 个正则会话（最大递归深度 8 + 首层），避免递归时反复 new RegExp
const INLINE_POOL = Array.from({ length: 9 }, () => new RegExp(INLINE.source, 'g'));
```

`inline()` 会把加粗内容再递归交给 `inline()` 解析（`depth + 1`），`depth > 8` 直接转义兜底。递归里如果用同一个带 `g` 标志的正则，`lastIndex` 会互相干扰；每次 `new RegExp` 又有开销 —— 用池子按深度取一份，两者都解决。

### 2. 安全：协议过滤与空白剥离

```js
function safeUrl(input, isImg = false) {
  const raw = String(input == null ? '' : input);
  // 剥掉空白与控制字符再检测，免得 java\nscript: 之类绕过
  const probe = raw.replace(/[\u0000-\u0020\u007f]/g, '').toLowerCase();
  if (/^(javascript|vbscript|file):/.test(probe)) return '#';
  if (probe.startsWith('data:')) {
    // 图片允许内联小图，其它一律 #
    return isImg && /^data:image\/(?:png|gif|jpeg|webp|avif|bmp);/i.test(raw.trim()) ? raw : '#';
  }
  return raw;
}
```

`data:` 单独处理是因为内联小图是合法用法，但 `data:text/html` 链接是 XSS 载体。

### 3. 链接与图片输出

```js
function linkTag(href, text, title, env, depth, isImg) {
  const safe = safeUrl(href, isImg);
  const url = env.link ? env.link(safe) : safe;        // 相对 .md 链接交给 site 的解析器重写
  const t = title ? ` title="${escapeHtml(title)}"` : '';
  if (isImg) {
    return `<img src="${escapeHtml(url)}" alt="${escapeHtml(text)}"${t} loading="lazy" decoding="async">`;
  }
  const external = /^https?:\/\//.test(href);
  // 外链自动加 target/rel，站内链接不加
  return `<a href="${escapeHtml(url)}"${t}${external ? ' target="_blank" rel="noopener"' : ''}>${inline(text, env, depth + 1)}</a>`;
}
```

`env.link` 就是 [`render.js` 的 `resolveLink`](/2026/12/17/src-lib-engine-render/) 注入进来的，所以 `[另一篇](./other.md)` 在渲染时就被改写成真实 URL。

### 4. 脚注：按首次引用顺序编号

```js
function footnoteRef(id, env) {
  const raw = `[^${id}]`;
  const state = env.state;
  if (!state) return escapeHtml(raw);
  const def = state.footnotes.get(refKey(id));
  if (!def) return escapeHtml(raw);           // 定义不存在：原样输出，不制造死链
  const n = def.refs.length + 1;
  def.refs.push(n);
  if (def.number === 0) { state.fnOrder.push(def); def.number = state.fnOrder.length; }
  // 第一次引用用 fnref-id，多次引用追加 -2/-3 以便各自有回链锚点
  const anchor = n === 1 ? `fnref-${def.key}` : `fnref-${def.key}-${n}`;
  return `<sup class="footnote-ref"><a href="#fn-${escapeHtml(def.key)}" id="${escapeHtml(anchor)}">${def.number}</a></sup>`;
}
```

编号不是按定义在文中的位置，而是**按首次被引用的顺序** —— 这是学术脚注的惯例，也让「先定义在末尾、正文多处引用」的写法读起来自然。

### 5. 高亮器：先词法切分，再逐段转义

```js
/**
 * 关键修正：字符串匹配在「已转义」的文本上进行，但 `&quot;` 不是定界符，
 * 原实现会把 &quot; 当成 " 配对，导致后续内容被误判成字符串。
 * 这里先对原始代码做词法切分，再逐段转义，彻底避免实体参与配对。
 */
```

流程：用 `specialCharsRe(cfg)` 生成「注释或字符串首字符」的字符类正则，`lastIndex` 直接跳到下一个候选位置（避免逐字符 `startsWith`）；命中后依次试块注释 → 行注释 → 字符串，把代码切成 `{ type: 'code' | 'comment' | 'string', text }` 段；最后逐段转义、给注释/字符串包 `<span>`，`code` 段再交给 `paintCode` 着色关键字与数字。

语言表 `LANGS` 覆盖 20 种常见语言，`ALIAS` 做别名归一（`javascript → js`、`shell → bash`、`vue → html`、`md → markdown`…）。HTML 与 CSS 各有一个专用扫描器：`highlightMarkup` 逐标签切分（标签名、属性名、属性值分别着色），`highlightCss` 用递归解析块结构（块外选择器 / 块内声明 / 嵌套块）。

注释里还记了一个 bug：

> 以前用 `html: ''` 这样的空字符串占位，导致 `!KEYWORDS[id]` 判断为真、直接返回未高亮文本 (html/css/jsx 全都失效)。现在改为显式配置。

所以 `html: { markup: true }`、`css: { css: true }`、`markdown: { plain: true }` 都是显式标志位。

### 6. 定义预收集：只回看一眼的性能取舍

引用式链接 `[text][ref]` 和脚注 `[^1]: ...` 的定义可能出现在正文任何位置，所以渲染前要扫一遍把定义收进 `state`，并标出哪些行应当跳过：

```js
function collectDefinitions(lines, state) {
  const skip = new Uint8Array(lines.length);   // 用字节数组标跳过行，比 Set 省
  let fence = null;                            // 代码块内不收集定义
  let prev = '', prevDef = false;
  // "是否在段落里"用上一行惰性判断：只有真遇到定义行时才回看一眼
  const atParagraphStart = () => !prev.trim() || prevDef || startsBlock(prev);
  ...
  // 定义不能打断段落（CommonMark）：一段话中间的 [a]: /x 只是普通文字
  if (rd && rd[1][0] !== '^' && atParagraphStart()) { ... skip[i] = 1; ... }
}
```

注释明确写了为什么这样设计：

> "是否在段落里"用**上一行**惰性判断：只有真遇到定义行时才回看一眼，否则每行都要跑一遍块起始的正则，长文档上能差出 5% 的渲染时间。

同一段还解释了脚注续行的缩进规则：

```
后续行属于同一个脚注的条件：
  1. 缩进 4 空格（或 tab）→ 脚注里的块内容（列表、代码、新段落都靠它）
  2. 缩进不足但不是新块起始 → 同一段落的惰性续行
以前第 1 条按 2 空格判定，紧跟其后的 2 空格子列表会被误吞进脚注。
```

### 7. 列表解析：一个函数里的 CommonMark 细节

`parseList()` 约 160 行，处理的情况：

```js
// 列表项内容的缩进（`- ` = 2，`1. ` = 3）：项内块级内容的额外缩进以此为基准
const contentIndent = ind + m[2].length + 1;
// CommonMark：标记后 1–4 个空格都算缩进，5 个以上只算 1 个、其余属于内容。
// 所以 `-     code`（`-` 后 5 空格）是「项首一个缩进代码块」，不是正文 code
const gap = m[3].length;
let content = gap >= 5 ? ' '.repeat(gap - 1) + m[4] : m[4];

// 任务列表：[ ] / [x] 只出现在第一行开头
const tk = /^\[([ xX])\]\s+/.exec(content);
if (tk) { task = tk[1] !== ' '; content = content.slice(tk[0].length); }
```

以及紧/松列表的判断：

```js
// 紧凑列表里的纯段落不补 <p>；项内有独立块（代码/引用/容器）时补上，
// 松散列表（项与项之间或项内含空行）一律补 <p>
const wrapP = loose || it.parts.some((p) => p.t === 'block');
```

函数头的注释是最完整的规则总结，值得原文读一遍：

```
- 缩进大于当前项的列表项 → 子列表（递归，2/4 空格都能识别）
- 缩进大于当前项的块级起始（`>` / ``` / `:::` / `---`）→ 项内的块，交给块解析器
- 缩进大于当前项的普通行 → 该项的续行，合并进同一段
- 缩进不足但不是新块起始 → 惰性续行（CommonMark），仍属于当前项
- 空行：后续行缩进够就仍属本项（项内新段落/列表），否则看是不是同级下一项；
  一旦出现「项与项之间有空行」或「项内含空行分段」，整个列表按松散列表渲染
  （所有段落补 `<p>`，与 CommonMark 的 tight / loose 一致）
```

列表项里能放引用/围栏代码/`:::` 容器，靠的是两个辅助函数 `collectItemBlock` 与 `collectItemRest`：按内容缩进去掉行首空格，再把整块丢回 `renderMarkdown` 递归解析。

### 8. renderMarkdown：主循环就是一条有序流水线

```js
const top = !opts.__state;
const state = opts.__state || createState(opts);   // 嵌套渲染共用一份 state
...
const lines = src.replace(/\r\n?/g, '\n').split('\n');
const skip = collectDefinitions(lines, state);
```

主循环里每个分支都在「接住」一种块，顺序固定：跳过定义行 → 空行 → 围栏代码 → ATX 标题 → Setext 标题 → 分隔线 → `:::` 容器 → 引用 → 表格 → 列表 → 缩进代码 → 原始 HTML → 段落缓冲。

`state` 跨嵌套共用（`const sub = (text) => renderMarkdown(text, { ...opts, headings, __state: state })`），所以引用块里的标题锚点、容器里的脚注编号、列表里的代码块，全都与顶层同一份计数，不会出现重复 id。

### 9. stripDuplicateH1

```js
function stripDuplicateH1(html, title) {
  if (!html || !title) return html;
  const m = /^<h1[^>]*>([\s\S]*?)<\/h1>\s*/.exec(html);
  if (!m) return html;
  const text = m[1].replace(/<[^>]+>/g, '').replace(/&amp;/g, '&').trim();
  if (text === String(title).trim()) return html.slice(m[0].length);   // 只在文字完全相同时才删
  return html;
}
```

只在「正文第一个 H1 的纯文本与页面标题完全一致」时才删，不是无脑删所有 H1 —— 正文里的小节标题用 H1 是没有问题的。

## 相关阅读

- [源码注释 09｜lib/engine/render.js](/2026/12/17/src-lib-engine-render/)
- [源码注释 07｜lib/engine/frontmatter.js](/2026/12/17/src-lib-engine-frontmatter/)
