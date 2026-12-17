---
lang: zh-CN
translationKey: src-lib-index
title: 源码注释 02｜lib/index.js：56 行的编程式 API，把引擎借给外部用
date: 2026-12-17 19:00:00
description: lib/index.js 是 xfmpress 的对外门面：build 写盘、compileSite 只在内存里编译、dev 起服务器，再加上几个底层能力。看懂它就看懂了 Site 的生命周期 init → collect → prepare → renderAll → writeOutput。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

`package.json` 里的 `main` 指向 `lib/index.js`，所以 `require('xfmpress')` 拿到的就是这 56 行。它是整个程序的**门面（facade）**：内部模块怎么分层都行，对外只暴露少量稳定函数。

## 它负责什么

```js
// 三个高层动作 + 四个底层能力
module.exports = {
  build,          // 完整构建并写盘
  compileSite,    // 只在内存里编译，不写盘
  dev,            // 启动开发服务器
  // 底层能力：给测试、主题辅助脚本、二次开发用
  renderMarkdown, // Markdown → HTML
  compileTemplate: compile,  // 模板编译器
  loadConfig,     // 读配置（含默认值合并）
  Site,           // 构建对象本体
};
```

注意导出名做了映射：`template.js` 里导出的是 `compile`，对外改叫 `compileTemplate`，避免和「编译站点」混淆。

## 编写思路

**薄胶水，不做逻辑。** 这个文件里没有任何 if 分支在决定业务行为，唯一做的判断是「root 没传就用 `process.cwd()`」。所有能力都来自 `lib/engine/*`，这样 CLI（`bin/xfm.js`）和编程式 API 用的是同一套引擎，行为不会分叉。

三个函数恰好对应三种使用场景：

| 函数 | 场景 | 是否写盘 |
| --- | --- | --- |
| `build(root, opts)` | 就是 `xfm build` 等价物 | 写 `dist/` 与 `.xfm/cache.json` |
| `compileSite(root)` | 测试断言 HTML、或者想把产物输出到别处 | 不写盘 |
| `dev(root, opts)` | 就是 `xfm dev` | 首次构建写盘，之后热更新 |

## 关键代码

```js
// 三条路径的共同起点：把 root 归一成绝对路径，读配置，实例化 Site
async function build(root, opts = {}) {
  const abs = path.resolve(root || process.cwd());
  const config = await loadConfig(abs);
  const site = new Site(config, abs, { mode: opts.mode || 'production', incremental: opts.incremental });
  await site.init();
  await site.build();     // build() 内部已经串好 collect → prepare → renderAll → writeOutput
  return site;            // 返回 Site 实例：pages、stats、timings 都能继续读
}

/** 仅构建到内存（不写盘），用于测试或自定义输出 */
async function compileSite(root) {
  const abs = path.resolve(root || process.cwd());
  const config = await loadConfig(abs);
  const site = new Site(config, abs, { mode: 'development' });
  await site.init();
  await site.collect();     // 扫描 content/，产出 page 元数据
  await site.prepare();     // 算路由、聚合数据、分配并发任务
  await site.renderAll();   // 渲染，结果挂在 page.html 上，不落盘
  return site;              // 调用方自己决定写哪儿
}

async function dev(root, opts = {}) {
  const dev = new DevServer(path.resolve(root || process.cwd()), opts);
  return dev.start();       // 返回 DevServer 实例，调用方负责 close()
}
```

### 为什么 `compileSite` 要拆开 `build()` 的四步

`Site.build()` 的顺序是固定的：

```js
async build() {
  await this.collect();     // 1. 扫描内容 → pages
  await this.prepare();     // 2. 路由、聚合、渲染任务
  await this.renderAll();   // 3. 渲染（生产走 worker 线程）
  await this.writeOutput(); // 4. 写盘 + 复制主题资源
  // 5. 存增量缓存、触发 finish 钩子
}
```

`compileSite` 精确地复刻前 3 步，跳过第 4 步。好处是测试可以在临时目录里跑完整编译，却不产生任何文件；缺点是不写盘也就不会触发插件的 `afterBuild` 一类钩子 —— 这是取舍，注释里的「不写盘」比「模拟构建」更准确。

另外 `compileSite` 固定用 `mode: 'development'`：开发模式下 `Site` 的构造函数会把 `incremental` 默认打开，渲染走主线程而不是 worker 池，进程内可读性更好，也避免测试里起线程池的开销。

### 顶层 `loadConfig` 的返回值直接塞给 `Site`

`build()` 里没有对 config 做任何二次加工，`loadConfig` 输出什么，`Site` 就吃什么。这意味着两件事：

- 默认值（`outDir: 'dist'`、`theme: 'default'`、`pagination.perPage`）统一由 `config.js` 负责，其它模块读到的永远是补齐后的对象；
- 编程式调用想覆盖配置，只能先自己 `loadConfig`、改字段、再 `new Site(config, root)`，而不是给 `build()` 传 config。

## 怎么用

```js
const { build, compileSite } = require('xfmpress');

// 常规：构建指定目录
const site = await build('./my-site');
console.log(site.pages.length, site.stats.written, site.timings.total);

// 测试：只要 HTML，不碰磁盘
const s = await compileSite('./fixtures/blog');
const post = s.pages.find((p) => p.url === '/2026/01/01/hello/');
console.log(post.html);
```

## 相关阅读

- [源码注释 01｜bin/xfm.js](/2026/12/17/src-bin-xfm/)
- [源码注释 14｜lib/engine/site.js](/2026/12/17/src-lib-engine-site/)
