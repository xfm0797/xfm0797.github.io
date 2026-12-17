---
lang: zh-CN
translationKey: src-lib-engine-plugins
title: 源码注释 12｜lib/engine/plugins.js：插件从哪来、钩子怎么调、缓存什么时候失效
date: 2026-12-17 19:00:00
description: PluginSystem 的三件事：发现与加载（四种来源、短名与路径解析、requireFresh）、按语义表调用八类钩子（transform / event / collect）、以及用插件指纹让增量缓存随插件变化失效。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

xfmpress 的内核不带任何插件：`npm i -g xfmpress` 之后一个插件都没有，需要哪个就 `npm i -D xfm-plugin-<name>` 装哪个。这句话背后就是 `plugins.js` 的职责 —— **发现装了哪些、按正确顺序加载、在合适的时机调用钩子**。

## 插件长什么样

文件头给出完整接口，一个插件就是导出一个函数的模块：

```js
module.exports = (site) => ({
  name: 'my-plugin',
  extendContext(ctx) {},        // 1. 扩展站点上下文（模板里可直接用）
  markdown(raw, page) { return raw; },        // 2. 修改单页 front-matter / markdown 源
  transformHtml(html, page) { return html; }, // 3. 页面 HTML 产出后、写入磁盘前
  afterCollect(site) {},        // 4. 所有页面收集完毕、渲染开始前（跨页数据注入 page.data）
  afterBuild(site) { return [{ path: 'sitemap.xml', contents: '...' }]; }, // 5. 全部渲染完毕
  configureServer(server) {},   // 6. 开发服务器钩子
  unconfigureServer(server) {}, // 7. 热重载插件前注销
  cacheKey(page, site) { return ''; }, // 8. 单页缓存的额外贡献
});
```

## 关键代码

### 1. 钩子语义表：把隐式约定写成数据

```js
const HOOKS = {
  extendContext: { kind: 'transform' },
  markdown:     { kind: 'transform' },
  transformHtml:{ kind: 'transform' },
  afterCollect: { kind: 'event' },
  afterBuild:   { kind: 'collect' },
  configureServer:   { kind: 'event' },
  unconfigureServer: { kind: 'event' },
  finish: { kind: 'event' },
};
```

三种 kind 决定调用方式：

- `transform`：`fn(当前值, ...args)`，返回非空即替换当前值 —— 多个插件串成一条链，前一个的输出是后一个的输入；
- `event`：只通知，不看返回值；
- `collect`：`fn(...args)`，把返回的数组汇总起来（用于产出额外文件）。

注释说这么做的原因：避免「某几个钩子参数顺序特殊」的隐式约定。新增钩子只在表里加一行，调用逻辑不用改。

### 2. 四种来源

| 来源 | 写法 | 代码路径 |
| --- | --- | --- |
| a. 自动发现 | `package.json` 里 `xfm-plugin-*` 依赖 | `discover(root)` → `loadAuto` |
| b. 配置短名 | `plugins: ['rss']` | `load('rss')` → `xfm-plugin-rss` |
| c. 站点本地文件 | `plugins: ['./plugins/rss.js']` | `isPathLike` → `requireFresh` |
| d. 内联对象 | 配置里直接写函数/对象 | `load(obj)` → `use(obj)` |

自动发现的顺序是**字母序**，保证每次构建加载顺序一致：

```js
function discover(root) {
  const pkg = readPackage(root);
  if (!pkg) return [];
  const deps = Object.assign({}, pkg.dependencies, pkg.devDependencies);
  return Object.keys(deps).filter(isPluginPackage).sort();
}
```

`isPluginPackage` 同时认 `@scope/xfm-plugin-x` 这种带作用域的包名。

`load()` 的解析顺序是「站点本地文件 → 站点 node_modules → CLI 自己的 node_modules」：

```js
// 1) 显式路径，或站点 plugins/ 下的同名文件
if (isPathLike(spec)) tries.push(path.resolve(root, spec));
else {
  tries.push(path.resolve(root, 'plugins', spec + '.js'));
  tries.push(path.resolve(root, 'plugins', spec));
}
for (const abs of tries) { if (fs.existsSync(abs) && fs.statSync(abs).isFile()) return this.use(requireFresh(abs), abs); }

// 2) node_modules：站点优先，其次 CLI 自己的安装位置
// 全局安装时插件通常跟 CLI 装在同一个前缀下，两种情况都要认
const id = toPackageName(spec);
if (id) {
  for (const from of [root, path.join(__dirname, '..', '..')]) {
    try { return this.use(requireFresh(require.resolve(id, { paths: [from] })), abs); } catch (e) { continue; }
  }
}
```

找不到时抛出的错误带三条信息：包名、安装命令、本地插件写法 —— 又是「`[xfm]` 错误必须自带修法」。

顺手处理了一个迁移场景：0.4.2 之前的内置插件写法是 `'xfm:rss'`，现在遇到会直接报错并给出改法，而不是把 `xfm:rss` 拼成包名 `xfm-plugin-xfm:rss` 然后报「找不到」。

### 3. 去重：`loaded` 记录绝对路径

```js
use(plugin, from) {
  let p = plugin;
  if (typeof p === 'function') p = p(this.site);     // 插件工厂：传 site 实例
  if (!p || typeof p !== 'object') return this;
  if (from) {
    const key = path.resolve(from);
    if (this.loaded.has(key)) return this;           // 同一文件只注册一次
    this.loaded.add(key);
  }
  p.name = p.name || (from ? path.basename(from, '.js') : 'anonymous');
  p.__file = from;                                    // 指纹计算要用
  this.plugins.push(p);
  return this;
}
```

为什么需要去重：`npm i -D xfm-plugin-rss` 之后它会被 `loadAuto` 加载；如果配置里又写了 `plugins: ['rss']`，没有这个集合就会注册两次，`transformHtml` 会被执行两遍。

`requireFresh` 先删 `require.cache` 再 require —— dev 模式下改了本地插件文件，重启开发服务器就能生效。

### 4. call：三种语义的调用循环

```js
async call(hook, value, ...args) {
  const spec = HOOKS[hook] || { kind: 'transform' };
  const collected = [];

  for (const p of this.plugins) {
    const fn = p[hook];
    if (typeof fn !== 'function') continue;

    if (spec.kind === 'collect') {
      const r = await fn.apply(p, args);
      const items = Array.isArray(r) ? r : r ? [r] : [];
      collected.push(...items);
      // 后面的插件要能看到前面插件的产物：deadlinks 需要知道 math/mermaid 生成的
      // 资源路径，否则会把 /assets/katex/katex.min.css 误报成死链。
      // 只暴露路径（内容是 Buffer，没必要共享）。
      const site = args[0];
      if (hook === 'afterBuild' && site && Array.isArray(site.extraFiles)) {
        for (const it of items) {
          if (it && it.path) site.extraFiles.push({ path: String(it.path).replace(/^\/+/, '') });
        }
      }
    } else if (spec.kind === 'event') {
      await fn.apply(p, args);
    } else {
      const r = await fn.call(p, value, ...args);
      if (r !== undefined && r !== null) value = r;    // null/undefined 视为「不修改」
    }
  }
  return spec.kind === 'collect' ? collected : value;
}
```

`afterBuild` 里那段 `site.extraFiles.push` 值得单独看：插件是串行执行的，排在前面的 `math` / `mermaid` 往产物里塞了 `assets/katex/...`，排在后面的 `deadlinks` 要检查死链，如果不知道这些路径存在，就会把合法资源报成 404。所以每个插件产物生成后立刻把**路径**登记到 `site.extraFiles`，`deadlinks` 读它即可。只登记路径不登记内容（内容可能是几 MB 的 Buffer），是权衡内存后的决定。

`callSync` 是给不能等 Promise 的钩子的同步版本，目前只用于 `configureServer`。

### 5. 缓存失效：插件指纹 + 单页贡献

增量构建的缓存键除了页面内容哈希，还会混入两层插件相关的信息：

```js
// 单页贡献：插件可以声明「这一页还依赖什么」，比如 related 依赖其它文章的标题/标签
pageCacheKey(page) {
  let out = '';
  for (const p of this.plugins) {
    if (typeof p.cacheKey !== 'function') continue;
    try {
      const r = p.cacheKey(page, this.site);
      if (r != null && r !== '') out += '|' + r;
    } catch (e) { /* 算缓存键出错不应中断构建：最坏情况是这一页缓存不命中 */ }
  }
  return out;
}

// 全局指纹：插件名 + 版本/文件内容哈希 + 该插件的配置
fingerprint(siteConfig = {}) {
  const parts = [];
  for (const p of this.plugins) {
    let ver = p.version || '';
    if (!ver && p.__file) ver = pluginVersionOrHash(p.__file);
    parts.push(`${p.name}@${ver}|${JSON.stringify(siteConfig[p.name] == null ? null : siteConfig[p.name])}`);
  }
  return hash(parts.join('\n'));
}
```

`pluginVersionOrHash` 的注释记录了一个很容易想错的点：

> 只能看插件文件的同级目录，不能向上遍历 —— 否则会把站点根 package.json 误判成插件包（站点名可能恰好以 xfm-plugin- 开头），导致版本号稳定、改代码不失效。

即：npm 安装的插件靠相邻 `package.json` 的 `version`；站点本地裸插件没有 package.json，退回文件内容哈希 —— 保证改了代码缓存就失效。

指纹的用途是让「插件升级 / 改代码 / 改配置」时整站缓存作废。注释里说这取代了早期对 `related` 插件的硬编码特判。

### 6. hasCacheKey：热路径上的短路

```js
hasCacheKey() { return this.plugins.some((p) => typeof p.cacheKey === 'function'); }
```

`site.js` 在逐页算哈希时会先问这个：一个插件都没声明 `cacheKey` 时，直接跳过整轮 `pageCacheKey` 循环。这是构建热路径上的小优化 —— 每页省一次 `plugins.some` 遍历，180 页就是 180 次。

## 相关阅读

- [源码注释 06｜lib/engine/helpers.js](/2026/12/17/src-lib-engine-helpers/)
- [源码注释 14｜lib/engine/site.js](/2026/12/17/src-lib-engine-site/)
