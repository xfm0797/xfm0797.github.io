---
lang: zh-CN
translationKey: src-lib-engine-paths
title: 源码注释 04｜lib/engine/paths.js：路径安全，别让 front-matter 把文件写到 dist 外面去
date: 2026-12-17 19:00:00
description: 静态站点生成器里两类最危险的操作是删除目录和按 URL 写盘。paths.js 用 70 行给出三道闸门：within、safeJoin、assertOutputDir，以及先解码再查 .. 的 hasParentTraversal。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

这是内核里最短、但最该先看的文件之一。它只做一件事：**所有碰文件系统的路径，先过这里**。

## 它防的是什么

注释开头点了两个场景：

1. **删除目录**（`xfm clean`）：`outDir` 如果配成 `.`、`..` 或 `~`，一条 `rm -rf` 就把源码或父目录端了。
2. **按页面 URL 写盘**：front-matter 里写个 `url: ../../evil`，或者 `%2e%2e` 这类 URL 编码，就可能把文件写到 `dist/` 之外。

这两种操作分布在 `bin/xfm.js`（clean）、`site.js`（写盘）、`deploy.js`（local 同步和 git 临时仓库）里。如果每个调用点各写一份判断，迟早会漏一个 —— 所以统一收在这里。

## 关键代码

### 1. within：base 是否包含 target

```js
const within = (base, target) => {
  const r = path.relative(base, target);
  // r 为空 = 同一个路径；以 .. 开头或仍是绝对路径（Windows 跨盘符）= 不在里面
  return r === '' || (r !== '..' && !r.startsWith('..' + path.sep) && !path.isAbsolute(r));
};
```

这里有两个容易写错的细节：

- 必须比较 `'..' + path.sep` 而不是 `startsWith('..')`，否则名字叫 `..foo` 的兄弟目录会被误判成越界；
- `path.isAbsolute(r)` 覆盖 Windows 上 `C:` 与 `D:` 跨盘符的情况，此时 `path.relative` 返回的仍是绝对路径。

### 2. hasParentTraversal：先解码，再看每一段

```js
function hasParentTraversal(input) {
  let s = String(input == null ? '' : input).replace(/\\/g, '/');   // Windows 反斜杠先归一
  try { s = decodeURIComponent(s); } catch (e) { /* 非法转义按原样检查 */ }
  return s.split('/').includes('..');   // 精确到「段」：文件名 a..b 不算
}
```

和 `within` 同样，用 `split('/').includes('..')` 而不是 `includes('..')`：标题叫 `hello..world` 的合法文件名不该被拦。

### 3. safeJoin：写盘防逃逸

```js
function safeJoin(base, rel, label = '产物') {
  const absBase = path.resolve(base);
  const relStr = String(rel == null ? '' : rel);
  const target = path.resolve(absBase, relStr);
  if (!within(absBase, target)) {
    throw new Error(
      `[xfm] ${label}路径越界，拒绝写入输出目录之外：${relStr}\n` +
        '  检查 front-matter 的 url / permalink / slug，以及插件 extraFiles 的 path'
    );
  }
  return target;
}
```

错误信息里带了 `label`：写页面时的 label 是「页面」，插件产物是「插件产物」，出错时能直接定位是谁写的。并且给出了下一步排查方向（url / permalink / slug / extraFiles），符合全项目「`[xfm]` 错误必须自带修法」的约定。

### 4. assertOutputDir：输出目录白名单式排除

```js
function assertOutputDir(root, outDir) {
  const absRoot = path.resolve(root);
  const abs = path.resolve(root, outDir);
  const fsRoot = path.parse(abs).root;
  const home = path.resolve(os.homedir());
  const xfmDir = path.resolve(absRoot, '.xfm');

  if (
    abs === absRoot ||        // 输出目录就是站点根
    within(abs, absRoot) ||   // 输出目录是站点上级（会把父目录删掉）
    abs === fsRoot ||         // /
    abs === home || within(abs, home) ||   // 用户主目录或其上级
    within(abs, xfmDir) || within(xfmDir, abs)  // 与 .xfm 缓存互相包含
  ) {
    throw new Error(
      `[xfm] outDir 不能指向站点目录、其上级、系统根目录、用户主目录或 .xfm 缓存：${outDir}\n` +
        '  用一个独立的产物目录即可，默认 dist'
    );
  }
  return abs;
}
```

注意它是**允许站点外目录**的：`outDir: '/var/www/dist'` 完全合法，这是真实部署场景。它只排除「绝对不能删」的五类位置。判断方向也要看清楚：

- `within(abs, absRoot)` 表示 abs 包含 absRoot —— 即输出目录是站点的上级（例如 `..`），删它等于删站点；
- `within(abs, home)` 表示输出目录包含用户主目录 —— 例如 `~` 本身，删它就是删家目录。

## 谁在调用

| 调用点 | 用的函数 | 目的 |
| --- | --- | --- |
| `bin/xfm.js` `cmdClean` | `assertOutputDir` | 删除前确认 `outDir` 不是危险目录 |
| `site.js` 写盘 | `safeJoin` | 页面路由、插件 `extraFiles` 落盘不可越界 |
| `site.js` 收集页面 | `hasParentTraversal` | 拒绝带 `..` 的 URL / slug |
| `deploy.js` | `within` | 判断 `deploy.dest` / `deploy.repo` 是否与站点互相包含 |

同一个 `within` 同时服务「写盘」和「部署」两套语义：`deploy.js` 注释里写着「路径边界判断统一放在 paths.js，deploy 与 clean / 写盘共用同一份语义」。

## 一个值得学的写法

所有函数都是**纯函数 + 抛错**，不做 `process.exit`，也不打印。这样它们既能被 CLI 用（错误一路冒泡到 `main()` 统一渲染），也能被测试直接断言 `assert.throws`。副作用留给调用方，是这 70 行能保持零依赖、可复用的原因。

## 相关阅读

- [源码注释 03｜lib/engine/config.js](/2026/12/17/src-lib-engine-config/)
- [源码注释 18｜lib/cli/deploy.js](/2026/12/17/src-lib-cli-deploy/)
