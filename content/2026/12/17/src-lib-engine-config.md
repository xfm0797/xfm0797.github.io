---
lang: zh-CN
translationKey: src-lib-engine-config
title: 源码注释 03｜lib/engine/config.js：配置从哪来，默认值怎么合并
date: 2026-12-17 19:00:00
description: 拆解配置加载模块：五种配置文件的优先级、ESM 动态 import 的缓存坑与递增序列号、deepMerge 的数组语义、__source/__root 标记的用途，以及 hasConfig 如何保护已有站点不被覆盖。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

站点的一切行为都由配置驱动，而 `config.js` 是唯一知道「配置应该长什么样」的地方。它把用户写的零散字段和内置默认值合成一个完整对象，交给 `Site`。

## 它负责什么

1. 按固定顺序找配置文件：`xfm.config.mjs` → `xfm.config.js` → `xfm.config.cjs` → `xfm.config.json` → `config.js`，**命中即停**；都没找到再退到 `package.json` 的 `"xfm"` 字段。
2. 把用户配置与 `DEFAULTS` 深合并。
3. 打上两个内部标记：`__source`（配置文件路径，没找到为 `null`）和 `__root`（站点根）。
4. 导出 `hasConfig(root)` 给 `xfm create` 用。

## 编写思路

**默认值集中一处。** `DEFAULTS` 有 80 多行，看起来多，但它是唯一的默认值来源：主题、插件、CLI 读到的都是合并后的对象，不用各自写 `config.xxx || fallback`。注释里直接写清了哪些字段是「启用某插件后才生效」的（`seo` / `minify` / `llms` / `feedJson` / `related`）—— 配置项存在 ≠ 行为生效，这一点在源码里比文档还清楚。

**合并是「用户赢，但结构保留」。** `deepMerge(base, extra)` 对普通对象递归，对数组和其它值直接替换：

```js
function deepMerge(base, extra) {
  // extra 不是对象（或 undefined）：undefined 保留 base，其余（数组、标量）整个替换
  if (!extra || typeof extra !== 'object' || Array.isArray(extra)) return extra === undefined ? base : extra;
  const out = Array.isArray(base) ? [...base] : { ...base };
  for (const k of Object.keys(extra)) {
    const b = out[k];
    const e = extra[k];
    if (b && typeof b === 'object' && !Array.isArray(b) && e && typeof e === 'object' && !Array.isArray(e)) {
      out[k] = deepMerge(b, e);       // 两边都是纯对象：递归
    } else if (e !== undefined) {
      out[k] = e;                     // 数组 / 标量：用户值整体替换默认值
    }
  }
  return out;
}
```

数组不合并是有意的：`site.nav` 写了一个数组，就应该是用户那一个，而不是「默认元素 + 用户元素」。

## 关键代码

### 1. 配置文件查找与求值

```js
const CONFIG_FILES = ['xfm.config.mjs', 'xfm.config.js', 'xfm.config.cjs', 'xfm.config.json', 'config.js'];

// ESM 的 import() 按 URL 缓存模块，配置改一次就要换一个 URL 才能重新求值。
// 不能用 Date.now()：连续两次写配置可能落在同一毫秒（CI 上很容易发生），
// 那样第二次 import 会命中缓存拿到旧配置，dev 热重载看起来"没生效"。
let importSeq = 0;

async function loadConfig(root) {
  let user = null;
  let source = null;
  for (const f of CONFIG_FILES) {
    const abs = path.join(root, f);
    if (!fs.existsSync(abs)) continue;
    source = abs;
    if (f.endsWith('.mjs')) {
      // 单调递增的查询串，保证每次都是新的模块实例
      const mod = await import(require('url').pathToFileURL(abs).href + '?v=' + ++importSeq);
      user = mod.default || mod;
    } else if (f.endsWith('.json')) {
      user = JSON.parse(fs.readFileSync(abs, 'utf8'));
    } else {
      delete require.cache[require.resolve(abs)];   // CJS：手动清缓存
      const mod = require(abs);
      user = mod.default || mod;                    // 兼容 module.exports 与 export default
    }
    break;
  }
  // …… package.json "xfm" 兜底
}
```

这一段有两个真实踩过的坑，都写进了注释：

- **ESM 缓存**：`import()` 按 URL 缓存，热重载必须换 URL。用 `Date.now()` 在 CI 上同毫秒会撞车，所以改用自增 `importSeq`。
- **写坏的 package.json**：`try { JSON.parse } catch { pkg = null }`。注释说得很直白 —— 尾逗号之类不该让整个构建炸在「配置加载」阶段，应该退到默认值继续跑，让错误在更该出现的地方暴露。

### 2. 两个内部标记

```js
const config = deepMerge(DEFAULTS, user || {});
config.__source = source;   // 配置文件路径；没找到任何配置时为 null
config.__root = root;       // 站点根目录绝对路径
```

它们不是给用户写的配置项，而是内部约定：

- `xfm new` 用 `config.__source` 判断当前目录是不是站点（没配置来源、也没有 `content/` 就报错），避免在任意目录静默生成 `content/posts/x.md`；
- `xfm info` 用它打印「配置文件」一行；
- dev 服务器用它决定要监听哪个配置文件。

### 3. base 规范化只做一半

```js
// 只补结尾斜杠；更完整的规范化（开头斜杠、去重斜杠）在 url.js 的 normalizeBase 里
if (!config.site.base.endsWith('/')) config.site.base += '/';
```

为什么这里不直接调 `normalizeBase`？因为配置加载要保持「纯数据」，具体拼接规则归 `url.js`。这里补斜杠只是为了让 `site.base` 在模板里直接可读。

### 4. hasConfig：保护已有站点

```js
function hasConfig(root) {
  if (CONFIG_FILES.some((f) => fs.existsSync(path.join(root, f)))) return true;
  try {
    const pkg = JSON.parse(fs.readFileSync(path.join(root, 'package.json'), 'utf8'));
    return !!(pkg && pkg.xfm);
  } catch (e) {
    return false;
  }
}
```

注释点明了它存在的理由：`xfm create` 如果只认 `xfm.config.mjs`，用 `.js` / `.json` / `package.json` 配的老站点会被当成空目录，`content/` 直接被覆盖。所以判断「是不是站点」必须和 `loadConfig` 用同一套规则 —— 两者都读 `CONFIG_FILES`。

## 配置字段速查（`DEFAULTS` 里值得注意的几项）

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `workerThreshold` | `40` | 页面数达到该值才启用 worker 池，小站点主线程更快 |
| `workers` | `0` | 0 表示自动：`min(核数, 16)` |
| `buildDrafts` | `false` | 是否包含草稿 |
| `buildScheduled` | `false` | 是否纳入未来日期文章（dev 始终可见） |
| `pagination.url` | `'/page/'` | 分页落在 `/page/2/`、`/page/3/` 真实静态页 |
| `indexes` | categories / archives | 主题提供对应布局时才生成，自定义主题可 `enabled: false` 关闭 |
| `search.maxChars` | `1500` | search.json 每条摘要截断长度 |

## 相关阅读

- [源码注释 04｜lib/engine/paths.js](/2026/12/17/src-lib-engine-paths/)
- [源码注释 05｜lib/engine/url.js](/2026/12/17/src-lib-engine-url/)
