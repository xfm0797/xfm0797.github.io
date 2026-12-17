---
lang: zh-CN
translationKey: src-lib-engine-theme
title: 源码注释 11｜lib/engine/theme.js：主题加载、模板继承与 mtime 缓存
date: 2026-12-17 19:00:00
description: Theme 类只做五件事：读 theme.config.js、resolve 模板路径、read 拆 extend/block、flatten 合并继承链、render 渲染并在出口补 site.base。里面藏着 mtime 缓存、$& 元字符修复与递归 include 三个细节。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

主题目录长这样：

```
theme.config.js   可选，暴露 layout 映射与 hooks
layouts/          页面骨架（可 extend base.html）
partials/         局部片段
assets/           静态资源（复制到站点 assets/）
```

`theme.js` 就是把这套目录结构变成可渲染的对象，核心是一个 `Theme` 类，141 行。

## 关键代码

### 1. load：读主题配置

```js
static async load(dir, site) {
  const theme = new Theme(dir, site);
  const cfgFile = path.join(dir, 'theme.config.js');
  if (fs.existsSync(cfgFile)) {
    delete require.cache[require.resolve(cfgFile)];   // dev 热重载要能读到新配置
    const mod = require(cfgFile);
    // 支持两种写法：导出一个对象，或导出一个函数 (site) => config
    theme.config = typeof mod === 'function' ? mod(site) : mod;
  }
  return theme;
}
```

### 2. 三个缓存：fileCache / tplCache / includeIndex

构造函数里声明了三个 Map，各自解决一个性能问题：

| 缓存 | 键 → 值 | 作用 |
| --- | --- | --- |
| `fileCache` | 绝对路径 → `{ mtime, source, parent, blocks }` | 避免每页都 `readFileSync` + 正则拆 block |
| `tplCache` | 绝对路径 → `{ mtime, fn }` | 编译结果复用，模板只编译一次 |
| `includeIndex` | include 名 → 绝对路径 | 避免每次 include 都做三次 `existsSync` |

两个缓存都带 `mtime` 校验：dev 热更新改了模板文件，mtime 变化后自动重新读取、重新编译，不需要手动调 `invalidate()`（`invalidate()` 是给整目录切换之类场景用的兜底）。

### 3. resolve：layouts 与 partials 都能直接引用

```js
resolve(name) {
  const cached = this.includeIndex.get(name);
  if (cached) return cached;
  const candidates = [
    path.join(this.dir, 'layouts', name),
    path.join(this.dir, 'partials', name),
    path.join(this.dir, name),
  ];
  for (const c of candidates) {
    if (fs.existsSync(c)) { this.includeIndex.set(name, c); return c; }
  }
  throw new Error(`[xfm] 模板不存在：${name}（主题：${this.dir}）`);
}
```

所以模板里写 `{% include "sidebar.html" %}` 时不用关心它在 `layouts/` 还是 `partials/`。

### 4. read：拆出 extend 与 block

```js
read(absPath) {
  const st = fs.statSync(absPath);
  const cached = this.fileCache.get(absPath);
  if (cached && cached.mtime === st.mtimeMs) return cached;    // mtime 没变直接返回
  let source = fs.readFileSync(absPath, 'utf8');
  let parent = null;

  // extend 允许出现 extend / extends 两种拼写
  const ext = /^\s*{%\s*extend[s]?\s+["'](.+?)["']\s*%}/.exec(source);
  if (ext) parent = ext[1];

  const blocks = new Map();
  // 非贪婪匹配 block 内容，支持 {% block main %} 与 {% block main %}{% endblock %}
  const blockRe = /{%\s*block\s+([\w-]+)\s*%}([\s\S]*?){%\s*endblock\s*%}/g;
  let m;
  while ((m = blockRe.exec(source))) blocks.set(m[1], m[2]);

  const entry = { mtime: st.mtimeMs, source, parent, blocks };
  this.fileCache.set(absPath, entry);
  return entry;
}
```

### 5. flatten：编译期合并继承链

`{% extend "base.html" %}` 不是运行期特性 —— 在编译前，把父模板源码取出来，用子模板的 block 内容替换父模板同名 block，得到一份完整源码。

```js
flatten(absPath, depth = 0) {
  if (depth > 10) throw new Error('[xfm] 模板继承层级过深');   // 防循环继承
  const tpl = this.read(absPath);
  if (!tpl.parent) return tpl.source;
  const parentAbs = this.resolve(tpl.parent);
  let parentSrc = this.flatten(parentAbs, depth + 1);          // 先递归合父链
  for (const [name, content] of tpl.blocks) {
    const re = new RegExp(`{%\\s*block\\s+${name.replace(/[-/\\^$*+?.()|[\]{}]/g, '\\$&')}\\s*%}([\\s\\S]*?){%\\s*endblock\\s*%}`, 'g');
    re.lastIndex = 0;
    const hasBlock = re.test(parentSrc);
    // 必须用函数式替换：block 内容里出现 $& / $1 / $` 时，
    // 字符串替换会把它们当元字符展开，产物直接错乱。
    if (hasBlock) {
      re.lastIndex = 0;
      parentSrc = parentSrc.replace(re, () => content);
    } else parentSrc += content;   // 父模板没有该 block：追加到末尾
  }
  return parentSrc;
}
```

两个容易踩的点，注释都写了：

- **函数式替换**：`String.prototype.replace` 的替换串里 `$&`、`$1`、`` $` `` 有特殊含义。模板内容里出现 `$&`（比如代码示例）时用字符串替换会被展开成别的东西。传 `() => content` 就避免了元字符解析。
- **block 名转义**：block 名允许 `-`（`main-content`），拼进正则前要转义，否则正则语法会把它当量词。

### 6. render：递归 include 与出口补 base

```js
render(layout, ctx) {
  const fn = this.template(layout);
  // include 递归复用同一个 env：局部片段里再 include 也能正常展开
  const env = {
    globals: { site: this.site },
    include: (name) => this.templateAbs(this.resolve(name))(ctx, env),
  };
  // 出口统一补 site.base 前缀：模板里的根绝对路径、Markdown 链接、
  // 用户原始 HTML 三类来源都在这一处归一，模板层不必关心部署子路径。
  return applyBase(fn(ctx, env), this.site && this.site.base);
}
```

`include` 闭包直接捕获 `env` 自己，所以 `partials/sidebar.html` 里再 `{% include "tag-list.html" %}` 也能拿到同一个上下文与站点全局。最后一行 `applyBase` 是全站子路径部署的统一出口 —— 见 [url.js 那篇](/2026/12/17/src-lib-engine-url/)。

## 为什么编译期合并而不是运行期

若在运行期做继承，每个页面渲染时都要走一遍 block 递归查找；编译期合并之后，`render` 拿到的是一条已展开的函数，`include` 也有模板函数缓存。代价是模板缓存要跟 mtime 绑定 —— 这正是 `tplCache` 存 `{ mtime, fn }` 的原因。

## 相关阅读

- [源码注释 10｜lib/engine/template.js](/2026/12/17/src-lib-engine-template/)
- [源码注释 05｜lib/engine/url.js](/2026/12/17/src-lib-engine-url/)
