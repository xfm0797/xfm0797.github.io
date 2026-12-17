---
lang: zh-CN
translationKey: src-lib-engine-frontmatter
title: 源码注释 07｜lib/engine/frontmatter.js：零依赖的 YAML 子集解析器
date: 2026-12-17 19:00:00
description: 不引 js-yaml，154 行手写 front-matter 解析：parseScalar 的引号/数字/行内列表、parseYaml 的缩进递归与列表对象、块标量 | 与 > 的基准缩进坑，以及 UTF-8 BOM 让整块 front-matter 失效的修复。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

每个 Markdown 文件开头那段 `--- ... ---` 就是 front-matter。xfmpress 不依赖 js-yaml，自己写了一个 YAML 子集解析器：够用、零依赖，并且对「作者写错了」保持宽容。

## 它支持什么

文件头一句说清范围：

```
支持：key: value、嵌套缩进、- 列表、行内 [a, b]、"引号" 与布尔/数字/日期原值
```

不支持锚点、多文档、复杂流式语法 —— 站点的 front-matter 用不到。

## 关键代码

### 1. parseScalar：一行值的类型判定

```js
function parseScalar(raw) {
  const v = raw.trim();
  if (v === '' || v === '~' || v === 'null') return null;
  if (v === 'true') return true;
  if (v === 'false') return false;
  if (/^-?\d+(\.\d+)?$/.test(v)) return Number(v);      // 整数 / 小数
  if (v.startsWith('"') && v.endsWith('"') && v.length >= 2) {
    // 双引号内允许 \" 与 \n，用 JSON 语义还原（失败时退回朴素截取）
    try { return JSON.parse(v); } catch { return v.slice(1, -1).replace(/\\n/g, '\n'); }
  }
  if (v.startsWith("'") && v.endsWith("'") && v.length >= 2) {
    return v.slice(1, -1).replace(/''/g, "'");        // YAML 单引号里用 '' 表示一个单引号
  }
  if (v.startsWith('[') && v.endsWith(']')) {
    return v.slice(1, -1).split(',').map((x) => parseScalar(x)).filter((x) => x !== null);
  }
  if (v.startsWith('{') && v.endsWith('}')) { /* 行内对象 a: 1, b: 2 */ }
  return v;                                             // 其余原样当字符串，如日期 2026-12-17
}
```

几个细节：

- **日期保持字符串**：`2026-12-17 19:00:00` 不匹配数字正则，原样返回。后面的日期格式化交给 `site.js` 的 `formatDate`，避免 `new Date('2026-12-17')` 被当成 UTC 午夜导致的时区偏移。
- **双引号走 `JSON.parse`**：这样 `"a \"b\""` 与 `\n` 都能正确还原；解析失败（例如引号里写了非法转义）退到朴素截取，不抛错。
- **行内列表 `.filter((x) => x !== null)`**：`tags: [a, , b]` 里的空项被吞掉，不会在标签列表里留一个 `null`。

### 2. parseYaml：两个递归分支

顶层 `parseBlock(minIndent)` 根据当前行决定走「列表」还是「对象」：

```js
if (/^\s*-\s|^\s*-$/.test(first)) {
  // 列表分支
  while (i < lines.length) {
    const l = lines[i];
    if (!l.trim() || l.trim().startsWith('#')) { i++; continue; }   // 空行与注释跳过
    if (indent(l) < minIndent || !/^\s*-(\s|$)/.test(l)) break;     // 缩进回退 = 列表结束
    const rest = l.trim().slice(1).trim();
    i++;
    if (!rest) {
      arr.push(parseBlock(indent(l) + 1));         // "-" 后面换行，递归读子块
    } else if (/^[^:]+:(\s|$)/.test(rest)) {
      // 列表项是对象：- title: 首页
      const obj = {};
      const objIndent = indent(l) + 2;
      ...
      // 后续同缩进的键（url: /about/）继续塞进同一个对象
      while (i < lines.length && lines[i].trim() && indent(lines[i]) >= objIndent && !/^\s*-(\s|$)/.test(lines[i])) { ... }
      arr.push(obj);
    } else {
      arr.push(parseScalar(rest));                 // 普通列表项
    }
  }
  return arr;
}
```

列表项是对象这个分支是必需的：`site.nav`、`discover` 的配置都长这样：

```yaml
nav:
  - title: 首页
    url: /
  - title: 关于
    url: /about/
```

`objIndent = indent(l) + 2` 的假设是 `-` 后跟一个空格；第二个 `while` 不断把缩进 ≥ 该值的行收进同一个对象，直到遇到下一条 `-`。

### 3. 块标量 `|` 与 `>`：基准缩进必须取第一个非空行

这是文件里注释最长的一处，因为踩过坑：

```js
} else if (val === '|' || val === '>') {
  // 块标量的基准缩进必须取「第一个非空行」。若首行恰好是空行，
  // 直接取 lines[i] 会得到 0，后续同级键（date / tags）会被当成块内容吞掉。
  const parentIndent = indent(l);
  let j = i;
  while (j < lines.length && !lines[j].trim()) j++;      // 跳过空行找第一个非空行
  const nextIndent = j < lines.length ? indent(lines[j]) : -1;
  if (nextIndent <= parentIndent) {
    // 没有真正缩进的内容：当作空块，别消费后面的同级键
    obj[key] = '';
    continue;
  }
  const baseIndent = nextIndent;
  const body = [];
  while (i < lines.length && (!lines[i].trim() || indent(lines[i]) >= baseIndent)) {
    body.push(lines[i].slice(baseIndent));               // 去掉基准缩进
    i++;
  }
  obj[key] = val === '|' ? body.join('\n').replace(/\n+$/, '') : body.join(' ').trim();
}
```

场景：`description: |` 下一行正好是空行，如果直接拿 `lines[i]` 算缩进会得到 0，于是后面所有同级键都被当作块内容，`date`、`tags` 全丢，作者还很难看出哪里错了。修复方式是往后找到第一个非空行再算基准缩进，并加了「没有缩进内容就当空块」的保护。

`|` 保留换行（去尾部空行），`>` 折叠成空格 —— 和 YAML 的 literal / folded 语义一致。

### 4. parseFrontMatter：BOM 与边界

```js
function parseFrontMatter(raw) {
  // Windows 编辑器常把文件存成 UTF-8 with BOM；BOM 会让 startsWith('---') 落空，
  // 结果整块 front-matter 被当成正文（标题退回文件名、date/layout 全丢）
  const src = typeof raw === 'string' && raw.charCodeAt(0) === 0xfeff ? raw.slice(1) : raw;
  if (!src.startsWith('---')) return { data: {}, content: src, raw: src };
  const end = src.indexOf('\n---', 3);
  if (end === -1) return { data: {}, content: src, raw: src };
  const head = src.slice(4, end);            // 跳过头部的 "---\n"
  let content = src.slice(end + 4);          // 跳过 "\n---" 四个字符
  if (content.startsWith('\n')) content = content.slice(1);
  let data;
  try { data = parseYaml(head) || {}; } catch (e) { data = {}; }   // 解析失败退到空对象，不让构建挂掉
  return { data: data || {}, content, raw: src };
}
```

三个健壮性设计：

1. **BOM 处理**：`0xfeff` 在 Windows 上太常见，剥掉再判断；
2. **解析失败不抛错**：返回空对象，页面退化为「无 front-matter」的普通内容页，至少还能构建；
3. **`raw` 原样带回**：修改 front-matter 的工具（比如「写回配置」类操作）需要原文。

## 导出

```js
module.exports = { parseFrontMatter, parseYaml, parseScalar };
```

`parseYaml` 与 `parseScalar` 额外导出，是因为 `data/` 目录里的 `.yaml` 数据文件和 `config.js` 的 JSON 也复用同一套解析逻辑。

## 相关阅读

- [源码注释 16｜lib/cli/scaffolds.js](/2026/12/17/src-lib-cli-scaffolds/)
- [源码注释 14｜lib/engine/site.js](/2026/12/17/src-lib-engine-site/)
