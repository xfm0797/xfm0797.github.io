---
lang: zh-CN
translationKey: src-bin-xfm
title: 源码注释 01｜bin/xfm.js：命令行入口，七个命令怎么接到引擎上
date: 2026-12-17 19:00:00
description: 逐段拆解 bin/xfm.js：手写参数解析、命令表与 Hexo 风格别名、编辑距离拼写建议、build 的输出面板、new 的布局推断，以及 [xfm] 错误不打堆栈的约定。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

`bin/xfm.js` 是 `package.json` 里 `bin.xfm` 指向的文件，也是用户敲下 `xfm` 之后第一个跑起来的模块。它只做三件事：**把命令行参数翻译成选项对象、把命令名分发到对应的处理函数、把结果和错误用人话打到终端**。真正的构建逻辑全在 `lib/` 里，CLI 不碰模板、不碰 Markdown。

## 它依赖谁

```js
// 顶部直接把引擎入口引进来：config 负责读配置，Site 是构建对象，
// discover 用来统计插件，assertOutputDir 是 clean 的安全闸门
const { loadConfig } = require('../lib/engine/config');
const { Site } = require('../lib/engine/site');
const { discover } = require('../lib/engine/plugins');
const { assertOutputDir } = require('../lib/engine/paths');
// scaffolds 是 new 命令的内容模板（标题/日期/布局等占位符）
const { NEW_LAYOUTS, templateFor, renderTemplate, ensureFrontMatter, normalizeFrontMatter } = require('../lib/cli/scaffolds');
```

依赖关系很单向：`bin` 依赖 `lib`，`lib` 永远不 require `bin`。所以 `bin/xfm.js` 末尾还能把 `parseArgs` 和 `cmdBuild` 导出去给测试用（`module.exports = { parseArgs, cmdBuild }`），而不影响 CLI 运行。

## 编写思路

1. **零依赖**：不引 commander / yargs / chalk。参数语法只覆盖自己用得到的几种，颜色只是几个 ANSI 常量。
2. **命令表是普通对象**：`COMMANDS` 一张表，加命令等于加一行；别名 `ALIASES` 单独一张表，来自 Hexo 用户习惯（`hexo init` / `hexo generate`）。
3. **每个命令自己读参数**：`parseArgs` 只做最粗的解析，具体某个选项怎么解释（布尔还是字符串）由命令内部决定，避免各命令选项互相污染。
4. **错误只抛一次**：命令函数里出错就 `throw`，由 `main()` 统一打印并 `process.exit(1)`。约定：以 `[xfm]` 开头的错误是「给用户看的、自带修法」的提示，不打调用栈。

## 关键代码

### 1. 终端着色：非 TTY 自动降级

```js
const tty = process.stdout.isTTY;
// 被管道接走或在 CI 运行时，isTTY 为 undefined —— 此时返回原文，
// 避免把 \x1b[32m 这类控制字符写进日志文件
const paint = (color, s) => (tty ? color + s + C.reset : s);
const logo = `${paint(C.cyan, '⚡')} ${paint(C.bold, 'xfm')}`;
```

### 2. parseArgs：三种形态

```js
function parseArgs(argv) {
  const args = { _: [] };                      // 位置参数都丢进 args._
  for (let i = 0; i < argv.length; i++) {
    const a = argv[i];
    if (a.startsWith('--')) {
      const [k, v] = a.slice(2).split('=');    // 按第一个 = 切：--slug=a=b 的 v 是 "a"
      if (v !== undefined) args[k] = v;        // --port=4173 → "4173"
      else if (argv[i + 1] && !argv[i + 1].startsWith('-')) args[k] = argv[++i]; // --port 4173
      else args[k] = true;                     // 后面没值或是另一个选项 → 布尔 true
    } else if (a.startsWith('-') && a.length > 1) {
      args[a.slice(1)] = true;                 // 短选项只认无值的 -h / -v
    } else {
      args._.push(a);
    }
  }
  return args;
}
```

因为 `--` 选项的值可能是字符串 `"true"` 也可能是布尔 `true`，后面统一用一个小函数判定：

```js
const truthy = (v) => v === true || v === 'true' || v === '1' || v === 'yes';
```

### 3. build：把「发生了什么」写清楚

`cmdBuild` 本身只有几行：`loadConfig → new Site → init → build`，重点在后面的输出。xfmpress 的插件是外部 npm 包，装没装、生效没生效必须看得见：

```js
// 草稿 / 定时稿开关只由配置和显式选项决定，不跟 --incremental 混在一起
if (args.drafts !== undefined) config.buildDrafts = truthy(args.drafts);
if (truthy(args['no-drafts'])) config.buildDrafts = false;

// 插件是外部包：列出实际加载到的名字，一个都没有就把安装提示打出来
const loaded = site.plugins.names();
console.log(`  插件      ${loaded.length ? loaded.join(', ') : '无（npm i -D xfm-plugin-xxx 按需安装）'}`);

// 附加产物是插件在 render 之后塞进 site.extraFiles 的东西（sitemap、rss、search.json…）
const extras = (site.extraFiles || []).map((f) => f.path);

// 增量构建命中数只在 >0 时显示，避免普通构建多一行噪音
if (site.stats.cached) console.log(`  缓存命中  ${site.stats.cached} 页（增量构建）`);
```

注意 `--dev` 在 build 里只是 `--incremental` 的兼容别名（`incremental: truthy(args.incremental) || truthy(args.dev)`），build 永远是生产语义，草稿由 `buildDrafts` 控制 —— 这条在 0.4.x 里踩过坑，所以注释写得格外直白。

### 4. new：布局推断与 slug 生成

`xfm new [布局] <标题>` 的歧义在于「第一个词到底是布局还是标题」。实现给出的规则是：**只有位置参数至少两个、且第一个数恰好是已知布局时，才把它当布局**。

```js
const positional = (args._ || []).map(String);
let layout = args.layout ? String(args.layout).toLowerCase() : '';
let title = positional[0] || '';
let typo = '';
if (!layout && positional.length > 1 && NEW_LAYOUTS[positional[0].toLowerCase()]) {
  layout = positional[0].toLowerCase();          // xfm new page about → page / about
  title = positional.slice(1).join(' ');
} else if (!layout && positional.length > 1) {
  // 第一个词不是布局：查一下是不是拼错了（pge / pgae），是就记下来提示，但标题照旧整串保留
  const guess = Object.keys(NEW_LAYOUTS).find((k) => editDistance(positional[0].toLowerCase(), k) <= 2);
  if (guess) typo = guess;
  title = positional.join(' ');
}
```

slug 的生成用 Unicode 属性类，中文标题也能保住：

```js
// 非字母数字一律折成 -，去掉首尾 -，纯符号标题回落到 post
const slug = String(args.slug || title)
  .toLowerCase()
  .replace(/[^\p{L}\p{N}]+/gu, '-')
  .replace(/^-+|-+$/g, '') || 'post';
```

同名文件不报错，自动编号 `-2`、`-3`；`--force` 才覆盖：

```js
if (!args.force) {
  let n = 2;
  while (fs.existsSync(file)) file = path.join(dirPath, `${slug}-${n++}.md`);
}
```

生成文本的收尾是两次「兜底」：`normalizeFrontMatter` 把裸插的标题重新序列化成带引号的 YAML 字符串（标题里有 `:`、`#` 不会写坏文件）；`ensureFrontMatter` 再强制写回 `layout / type / draft` —— 哪怕用户自定义脚手架写反了，也不能让「草稿」被发布出去：

```js
text = ensureFrontMatter(text, {
  title: JSON.stringify(String(title)),
  date, layout: spec.layout, type: spec.type,
  draft: draft ? 'true' : scaffoldDraft ? 'false' : undefined,
}, ['layout', 'type', 'draft']);   // 第三个参数：这些键不允许脚手架里的旧值赢
```

### 5. clean：先校验再删

```js
async function cmdClean(args) {
  const root = path.resolve(args._[0] || process.cwd());
  const config = await loadConfig(root);
  // 关键：outDir 配成 . / .. / ~ 时，递归 rm 会把源码或父目录端掉
  const out = assertOutputDir(root, config.outDir);
  for (const t of [out, path.join(root, '.xfm')]) {
    await fs.promises.rm(t, { recursive: true, force: true });
  }
}
```

`assertOutputDir` 在 `lib/engine/paths.js` 里，对站点根、上级目录、系统根、用户主目录、`.xfm` 缓存目录一律拒绝。

### 6. 命令分发：Own Property 判定

```js
const own = (obj, k) => Object.prototype.hasOwnProperty.call(obj, k);
// 必须用 own：否则 xfm constructor / xfm toString 会命中原型链上的函数，
// 甚至把内置函数当命令执行
const resolved = own(COMMANDS, cmd) ? cmd : own(ALIASES, cmd) ? ALIASES[cmd] : null;
```

未知命令时的建议分两级：先看前缀（`bu` → `build`），再用编辑距离，阈值 2：

```js
function suggestCommand(name) {
  const pool = [...Object.keys(COMMANDS).filter((k) => k !== 'help'), ...Object.keys(ALIASES)];
  const lower = name.toLowerCase();
  const prefix = pool.filter((k) => k.startsWith(lower) && k !== lower).sort((a, b) => a.length - b.length)[0];
  if (prefix) return prefix;
  let best = null, bestD = Infinity;
  for (const k of pool) {
    const d = editDistance(lower, k);          // 标准 Levenshtein，两行滚动数组
    if (d < bestD) { best = k; bestD = d; }
  }
  return bestD <= 2 ? best : null;
}
```

### 7. main：错误兜底

```js
try {
  await fn(args);
} catch (e) {
  const msg = String((e && e.message) || e);
  // 引擎主动抛的 [xfm] 错误已经写了修法，再糊一屏调用栈只会淹没重点
  const detail = msg.startsWith('[xfm]') ? msg : e.stack || msg;
  console.error(`\n✗ 出错了\n${detail}\n`);
  process.exit(1);
}
```

## 几个容易忽略的细节

- 只有 `new` 强制要求当前目录是站点（检查 `content/` 目录或配置来源 `config.__source`），其余命令都接受 `[目录]` 参数，不传就是 `process.cwd()`。
- `dev` 命令给 `SIGINT` / `SIGTERM` 都挂了 `shutdown`，先 `dev.close()` 再退出，避免端口与监听句柄残留。
- `deploy` 命令先调 `cmdBuild` 再进 `runDeploy`；`shouldBuild(args)` 让 `--no-build` 与 `--dry-run` 跳过构建 —— dry-run 承诺「不做任何改动」，而构建本身就会重写 `dist/` 和缓存。
- `info` 会把配置里的插件和 `package.json` 自动发现的插件合并去重，并标出「（自动）」；部署目标也在这里打印，排错时一眼能确认生效值。

## 相关阅读

- [命令行完全指南](/2026/11/21/xfmpress-cli/)
- [源码注释 02｜lib/index.js](/2026/12/17/src-lib-index/)
