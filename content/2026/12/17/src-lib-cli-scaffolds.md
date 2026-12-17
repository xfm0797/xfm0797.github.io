---
lang: zh-CN
translationKey: src-lib-cli-scaffolds
title: 源码注释 16｜lib/cli/scaffolds.js：new 命令的内容模板与 front-matter 兜底
date: 2026-12-17 19:00:00
description: scaffolds.js 定义 post / page / draft 三种布局与内置模板，并给出两个文本级工具：normalizeFrontMatter 重新序列化标题避免 YAML 特殊字符炸文件，ensureFrontMatter 在自定义脚手架漏字段时补齐、写反时强制改写。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

`xfm new` 和 `xfm create` 都会用到这个文件。它与 Hexo 的 `scaffolds/` 同构：站点根目录下的 `scaffolds/<layout>.md` 决定 `xfm new <layout> <title>` 生成什么初始内容，支持三个占位符：

```
{{ title }}   标题
{{ date }}    当前时间（本地时区）
{{ layout }}  目标布局文件名，如 post.html
```

站点里没有对应文件时用内置模板。`xfm create` 会把内置模板写进新站点的 `scaffolds/` 目录，方便直接改。

## 关键代码

### 1. 三种布局

```js
const NEW_LAYOUTS = {
  //      落地目录  布局文件      是否草稿  类型
  post:  { dir: 'posts', layout: 'post.html', draft: false },
  page:  { dir: '',      layout: 'page.html', draft: false, type: 'page' },
  draft: { dir: 'posts', layout: 'post.html', draft: true },
};
```

- `post`：`content/posts/<slug>.md`，进文章列表、RSS、搜索；
- `page`：`content/<slug>.md`，`type: page` 让它留在列表之外（关于、联系这类固定页）；
- `draft`：同 post，但 front-matter 带 `draft: true`，生产构建不输出。

`type: page` 这个设计值是整个布局表里唯一的「额外字段」，由 `ensureFrontMatter` 在生成时写入 front-matter。

### 2. templateFor：读站点模板，统一换行

```js
function templateFor(siteRoot, layout) {
  const file = scaffoldPath(siteRoot, layout);
  let text = null;
  try { text = fs.readFileSync(file, 'utf8'); } catch (e) { /* 没有自定义脚手架：用内置 */ }
  if (text && text.trim()) {
    // 统一成 LF：Windows 上存成 CRLF 的脚手架会让补字段那步拼出混合换行
    const clean = text.replace(/^\ufeff/, '').replace(/\r\n?/g, '\n');
    return { text: clean, from: path.relative(siteRoot, file).replace(/\\/g, '/') };
  }
  return { text: DEFAULT_SCAFFOLDS[layout] || DEFAULT_SCAFFOLDS.post, from: null };
}
```

返回值里的 `from` 用来在 `xfm new` 输出里告诉用户「模板：scaffolds/post.md」还是用了内置模板。BOM 与 CRLF 的处理都是为了让后面按行拼接的逻辑拿到干净输入。

### 3. renderTemplate：只替换三个占位符

```js
function renderTemplate(text, vars) {
  return text.replace(/\{\{\s*(title|date|layout)\s*\}\}/g, (m, key) =>
    vars[key] == null ? '' : String(vars[key])
  );
}
```

只认白名单里的三个名字，`\s*` 允许 `{{title}}` 与 `{{ title }}` 两种写法。其它 `{{ }}` 原样保留 —— 脚手架是纯文本替换，不是模板引擎。

### 4. normalizeFrontMatter：别让标题里的冒号炸掉 YAML

```js
function normalizeFrontMatter(text) {
  if (!text.startsWith('---')) return text;
  const end = text.indexOf('\n---', 3);
  if (end === -1) return text;

  const head = text.slice(4, end).split('\n').map((line) => {
    const m = /^(title|description)\s*:\s*(.*)$/.exec(line);
    if (!m) return line;
    let v = m[2].trim();
    if (!v) return line;                              // 留空：标题回退到文件名
    if (/^".*"$|^'.*'$/.test(v)) v = v.slice(1, -1);  // 去掉已有引号，避免双重引号
    return `${m[1]}: ${JSON.stringify(v)}`;          // 统一用 JSON 字符串序列化
  }).join('\n');
  return '---\n' + head + text.slice(end);
}
```

注释说的问题是具体的：标题里可能有 `:`、`#`、`-` 开头等 YAML 特殊字符，而模板里的 `{{ title }}` 是裸插入的。比如标题 `Rust: 所有权`，裸插进 `title: Rust: 所有权` 就会让 YAML 解析成奇怪的嵌套。重新用 `JSON.stringify` 包一层引号，同时处理了「用户自己已经写成 `title: "{{ title }}"`」的情况 —— 先剥引号再序列化，不会变成 `""Rust: 所有权""`。

### 5. ensureFrontMatter：补字段，而且该覆盖时必须覆盖

这是文件里最长的函数（约 35 行），因为它要处理三种情况：

```js
function ensureFrontMatter(text, fields, forceKeys = []) {
  const force = new Set(forceKeys);
  const defined = ([, v]) => v !== undefined && v !== null && v !== false && v !== '';
  const entries = Object.entries(fields).filter(defined);

  // 情况 A：完全没有 front-matter —— 把字段补在最前面
  if (!text.startsWith('---')) {
    return `---\n${entries.map(([k, v]) => `${k}: ${v}`).join('\n')}\n---\n\n${text}`;
  }
  const end = text.indexOf('\n---', 3);
  if (end === -1) return text;

  const out = [];
  const seen = new Set();
  for (const line of text.slice(3, end).split('\n')) {
    const m = /^([A-Za-z0-9_-]+)\s*:/.exec(line);
    const key = m && m[1];
    if (!key || !Object.prototype.hasOwnProperty.call(fields, key)) { out.push(line); continue; }
    seen.add(key);
    const v = fields[key];
    // 情况 B：期望值是空/未定义时不动原行（脚手架自己写的值就是它想要的值）
    // 情况 C：forceKeys 里的键按期望值强行改写
    out.push(force.has(key) && defined([key, v]) ? `${key}: ${v}` : line);
  }

  // 缺失的键统一插在尾部空行之前
  const missing = entries.filter(([k]) => !seen.has(k)).map(([k, v]) => `${k}: ${v}`);
  if (missing.length) {
    let at = out.length;
    while (at > 0 && !out[at - 1].trim()) at--;
    out.splice(at, 0, ...missing);
  }
  return '---' + out.join('\n') + text.slice(end);
}
```

为什么要 `forceKeys`？`bin/xfm.js` 里是这么调的：

```js
text = ensureFrontMatter(text, {
  title: JSON.stringify(String(title)),
  date, layout: spec.layout, type: spec.type,
  draft: draft ? 'true' : scaffoldDraft ? 'false' : undefined,
}, ['layout', 'type', 'draft']);   // 第三个参数：这些键不允许脚手架里的旧值赢
```

围绕的是两类真实故障：

- **「页面变成文章」**：自定义脚手架忘了写 `type: page`，生成的「关于」页进了文章列表；
- **「草稿被发布」**：脚手架里写着 `draft: false`，哪怕用户用的是 `xfm new draft`，或者反过来 `post` 模板里残留 `draft: true` 导致发布不出去。所以 `layout / type / draft` 三个键由命令行布局决定，脚手架写反了也不能赢。

函数内部用 `force.has(key) && defined([key, v])` 判断：只有指定强制、且期望值确实有值时才覆盖 —— `draft: false` 的布局（post）不会去覆盖脚手架里的 true，而是由调用方传 `undefined` 表示「不改」或 `'false'` 表示「必须写 false」。这个区别在调用处看得很清楚：`draft ? 'true' : scaffoldDraft ? 'false' : undefined`。

## 导出

```js
module.exports = { NEW_LAYOUTS, DEFAULT_SCAFFOLDS, scaffoldPath, templateFor, renderTemplate, ensureFrontMatter, normalizeFrontMatter };
```

`scaffold.js` 用 `DEFAULT_SCAFFOLDS` 把内置模板写进新站点；`bin/xfm.js` 用其余全部。所有函数都是纯字符串操作、无 IO 副作用（除 `templateFor` 读一个文件），很容易单测。

## 相关阅读

- [源码注释 17｜lib/cli/scaffold.js](/2026/12/17/src-lib-cli-scaffold/)
- [源码注释 07｜lib/engine/frontmatter.js](/2026/12/17/src-lib-engine-frontmatter/)
