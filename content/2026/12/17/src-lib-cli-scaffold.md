---
lang: zh-CN
translationKey: src-lib-cli-scaffold
title: 源码注释 17｜lib/cli/scaffold.js：xfm create 生成一个能直接跑的站点
date: 2026-12-17 19:00:00
description: create 脚手架把整套新站文件攒在一个 Map 里再统一落盘：blog / docs 两套模板、hasConfig 防覆盖、已有 .gitignore 保持原样、package.json 合并而非重写，最后把下一步命令打成一张清单。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

`xfm create my-blog` 的目标很朴素：**生成一个敲下 `xfm dev` 就能看到页面的目录**。实现全在 `scaffold()` 这一个函数里，265 行。

## 编写思路

1. **先在内存里把文件攒齐，再一次性落盘**。用 `Map<相对路径, 内容>` 收集所有文件，最后统一 `mkdir` + `writeFile`。好处是生成过程可以随时调整（比如 `.gitignore` 存在时跳过），也便于将来加 `--dry-run` 预览。
2. **只有两个模板**：`blog` 与 `docs`，用三元表达式在几处切换（导航、默认布局、示例内容）。
3. **不覆盖已有站点**：靠 `hasConfig()` 判断，`--force` 才允许继续。
4. **合并而不是重写 `package.json`**：目录里可能已经 `npm i` 过插件。

## 关键代码

### 1. 参数与防覆盖检查

```js
const TEMPLATES = ['blog', 'docs'];

async function scaffold(args) {
  const target = path.resolve(args._[1] || args._[0] || '.');
  const template = args.template || 'blog';
  if (!TEMPLATES.includes(template)) {
    console.error(`未知模板：${template}（可选：${TEMPLATES.join(' / ')}`);
    process.exit(1);
  }
  // 只认 xfm.config.mjs 会漏掉用 .js / .cjs / .json 或 package.json "xfm" 字段
  // 配的站点，接着往下走就会把人家已有的 content/ 整个覆盖掉
  if (hasConfig(target) && !args.force) {
    console.error(`目录已是一个 xfm 站点：${target}\n  确实要重新生成（会覆盖 content/ 里的同名文件）就加 --force`);
    process.exit(1);
  }
```

`target` 取 `args._[1] || args._[0] || '.'`：因为 `xfm create my-blog` 里 `create` 是命令名，剩余位置参数从 `args._[0]` 开始；但别名 `xfm init my-blog` 走同一条路径，所以这个写法两种都兼容。

`hasConfig` 来自 `config.js`，和 `loadConfig` 用同一套文件清单（`xfm.config.mjs / .js / .cjs / .json / config.js` + `package.json` 的 `xfm` 字段）—— 判断「是不是站点」和「读不读得到配置」必须是同一套规则，否则就会出现「create 以为目录是空的，其实是个用 .json 配的老站点」。

### 2. 用 Map 攒文件

```js
const files = new Map();

// 两份 fxm.config.mjs 只在导航、主题名、默认布局三处不同
const layout = template === 'docs' ? 'page.html' : 'post.html';
const nav = template === 'docs'
  ? `[ { title: '首页', url: '/' }, { title: '关于', url: '/about/' } ]`
  : `[ { title: '首页', url: '/' }, { title: '分类', url: '/categories/' }, { title: '归档', url: '/archives/' }, { title: '关于', url: '/about/' } ]`;
files.set('xfm.config.mjs', `export default { ... }`);
files.set('content/index.md', `---\ntitle: 首页\nlayout: index.html\n---\n`);
files.set('content/about.md', `...`);
if (template === 'blog') files.set('content/posts/hello-world.md', `...`);
else { files.set('content/docs/getting-started.md', `...`); files.set('content/docs/configuration.md', `...`); }

// 两个占位目录：空目录不进 git，放 .gitkeep 保住结构
files.set('plugins/.gitkeep', '');
files.set('public/.gitkeep', '');
// 产物与缓存不该进版本库：没有这份文件，第一次 build 后 git status 会一片红
files.set('.gitignore', ['node_modules/', 'dist/', '.xfm/', '.DS_Store', 'Thumbs.db', ''].join('\n'));
// 把内置脚手架写进站点，改完立刻生效
for (const [layout, text] of Object.entries(DEFAULT_SCAFFOLDS)) {
  files.set(`scaffolds/${layout}.md`, text);
}
```

几个细节：

- **`.gitkeep`**：`plugins/` 与 `public/` 目录是空的，Git 不跟踪空目录，放一个空文件保住结构，用户往里放东西时目录已经在了；
- **`.gitignore`**：不生成的话第一次 `xfm build` 后 `dist/` 和 `.xfm/` 会出现在 `git status` 里；
- **`scaffolds/`**：把 [`scaffolds.js`](/2026/12/17/src-lib-cli-scaffolds/) 的 `DEFAULT_SCAFFOLDS` 写出来，用户改文件就等于改 `xfm new` 的模板；
- **`README.md`**：顺便把命令和插件清单写给用户看。

### 3. 落盘：唯一的例外是 .gitignore

```js
for (const [rel, content] of files) {
  const abs = path.join(target, rel);
  // 已有 .gitignore 保持原样：用户可能加了 dist/ 之外的规则
  if (rel === '.gitignore' && fs.existsSync(abs)) continue;
  await fs.promises.mkdir(path.dirname(abs), { recursive: true });
  await fs.promises.writeFile(abs, content);
}
```

注意 `mkdir` 在循环里每个文件都调一次 —— `{ recursive: true }` 对已存在的目录是幂等的，代价可以忽略，换来的是不用预先算目录树。

### 4. package.json：合并而非重写

```js
async function writePackageJson(target) {
  const file = path.join(target, 'package.json');
  let pkg = null;
  try { pkg = JSON.parse(await fs.promises.readFile(file, 'utf8')); } catch (e) { /* 不存在或不是合法 JSON：新建 */ }

  const out = pkg && typeof pkg === 'object' && !Array.isArray(pkg) ? pkg : {};
  const fallback = path.basename(target).replace(/[^a-zA-Z0-9._-]/g, '-').toLowerCase() || 'xfm-site';
  if (!out.name) out.name = fallback;          // 中文目录名回落到合法包名
  if (!out.version) out.version = '1.0.0';
  if (out.private === undefined) out.private = true;   // 站点不是要发布的包
  out.scripts = Object.assign({}, out.scripts);
  if (!out.scripts.dev) out.scripts.dev = 'xfm dev';
  if (!out.scripts.build) out.scripts.build = 'xfm build';

  await fs.promises.writeFile(file, JSON.stringify(out, null, 2) + '\n');
}
```

每一行都是「只在缺失时补」：目录里已经有了用户的 `name` / `version` / `dependencies` / `scripts`，一个都不能丢 —— 注释里说的场景是「先 `npm i -D xfm-plugin-rss` 再 `create`」，重写会把插件依赖冲掉。`private: true` 则是站点与「要发到 npm 的包」的区别：不加的话 `npm publish` 会误发出去。

### 5. 收尾：说清楚现在有什么、下一步做什么

```js
// 目录里本来就装好插件的话（先 npm i 再 create），直接把结果说出来
const installed = discover(target).map((n) => n.replace(/^(@[^/]+\/)?xfm-plugin-/, ''));
const pluginLine = installed.length ? `${installed.join(', ')}（来自 package.json）` : '内核不带插件，按需安装，装了就生效：';

const cdLine = rel === '.' ? '' : `    cd ${rel}\n`;   // 已经在目标目录里就不用再提示 cd
console.log(`
⚡ 站点已创建：${rel}

  模板        ${template}
  插件        ${pluginLine}...
  下一步

${cdLine}    xfm dev          # 启动开发服务器
    xfm build        # 生产构建
`);
```

`discover(target)` 复用插件系统的自动发现逻辑，把「目录里已经装好的插件」列出来，而不是一律提示「按需安装」。

## 相关阅读

- [源码注释 16｜lib/cli/scaffolds.js](/2026/12/17/src-lib-cli-scaffolds/)
- [快速上手：生成后的目录长什么样](/2026/11/21/xfmpress-quick-start/)
