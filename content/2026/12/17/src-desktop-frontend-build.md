---
lang: zh-CN
translationKey: src-desktop-frontend-build
title: 源码注释 D18｜frontend/build.js 与 dev-server.js：零依赖的前端「构建」和热同步
date: 2026-12-17 19:40:00
description: 拆解两个不到 50 行的小脚本：build.js 为什么只是复制三个文件到 dist、dev-server.js 如何在改动时同步 dist 并伪装成 Vite 让 Wails 开发模式识别、路径越界的不完整防护，以及 wails.json 里两个脚本的分工。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

桌面端前端没有 React、没有 Vite、没有打包器，所以「构建」只需要两个零依赖的 Node 脚本：`build.js` 把三份源文件复制到 `frontend/dist` 供 `go:embed` 使用；`dev-server.js` 在 `wails dev` 时起一个静态服务器并在文件变化时自动同步 `dist`。

## 它依赖谁

```js
// build.js
const fs = require('fs');
const path = require('path');

const src = __dirname;
const dst = path.join(src, 'dist');
fs.mkdirSync(dst, { recursive: true });

for (const name of ['index.html', 'style.css', 'app.js']) {
  fs.copyFileSync(path.join(src, name), path.join(dst, name));
  console.log('copied ' + name);
}
```

```js
// dev-server.js
const http = require('http');
const fs = require('fs');
const path = require('path');

const PORT = Number(process.env.XFM_DEV_PORT || 5173);
const SRC = __dirname;
const FILES = ['index.html', 'style.css', 'app.js'];
const TYPES = { '.html': 'text/html; charset=utf-8', '.css': 'text/css; charset=utf-8', '.js': 'text/javascript; charset=utf-8' };
```

只用 Node 内置模块，`desktop/frontend/package.json` 里 `"build": "node build.js"`，没有任何 npm 依赖，也不需要 `node_modules`。

## 编写思路

1. **构建 = 复制**：没有编译步骤（没有 TS、JSX、Sass），源文件就是浏览器能直接跑的 HTML/CSS/JS；`dist` 的唯一意义是给 `go:embed` 一个稳定的目录做编译期输入。
2. **`frontend/dev-server.js` 模拟 Vite 的接口**：`wails.json` 里配置的是 `"frontend:dev:watcher": "node dev-server.js"` 与 `"frontend:dev:serverUrl": "http://localhost:5173"`。Wails 开发模式期待 watcher 启动后打印一个本地 URL、并在 `dist` 变化时触发重建；脚本启动时同步一次 `dist`，之后用 `fs.watch` 每次改动再同步。
3. **为什么还要假装 Vite**：脚本里的 `console.log('  VITE v7.0.0  ready in 100 ms')` 与 `->  Local: http://localhost:5173/` 是给 Wails 的输出解析器看的格式，换成自定义文案 Wails 可能识别不到 dev server 已就绪。

## 关键代码

### 1. build.js：固定三文件列表

```js
for (const name of ['index.html', 'style.css', 'app.js']) {
  fs.copyFileSync(path.join(src, name), path.join(dst, name));
  console.log('copied ' + name);
}
```

列表写死而不是遍历目录：`dist/` 本身在 `frontend/` 下，遍历会把 `dist` 和 `node_modules` 也复制进去；显式列出三个文件，新增资源时记得加到这里、`dev-server.js` 的 `FILES` 以及 `internal/ui/web/` 副本。

### 2. dev-server.js：启动即同步

```js
function syncDist() {
  const dst = path.join(SRC, 'dist');
  fs.mkdirSync(dst, { recursive: true });
  for (const name of FILES) fs.copyFileSync(path.join(SRC, name), path.join(dst, name));
}

syncDist();
```

先调用一次 `syncDist()` 再起服务器：Wails 在 watcher 启动后马上执行 `go build` 嵌入 `dist`，如果等第一次文件改动才同步，第一次打开的窗口将嵌入旧的或空的 `dist`。

### 3. 静态服务与路径越界检查

```js
http.createServer((req, res) => {
  let name = decodeURIComponent(req.url.split('?')[0]);
  if (name === '/') name = '/index.html';
  const file = path.resolve(SRC, '.' + name);
  if (!file.startsWith(SRC)) {
    res.writeHead(403).end('Forbidden');
    return;
  }
  fs.readFile(file, (err, data) => {
    if (err) {
      res.writeHead(404).end('Not found');
      return;
    }
    res.writeHead(200, { 'Content-Type': TYPES[path.extname(file)] || 'application/octet-stream' });
    res.end(data);
  });
}).listen(PORT, '127.0.0.1', () => { ... });
```

几点细节：

- `path.resolve(SRC, '.' + name)`：把 URL 路径当相对路径解析后必须仍在 `SRC` 目录内，挡住 `../../etc/passwd` 这类请求；不过 `startsWith(SRC)` 是字符串前缀比较，理论上 `/path/frontend-evil` 也能通过，作为只监听 `127.0.0.1` 的开发工具可以接受。
- `decodeURIComponent` 在比较前执行，`%2e%2e` 也会被解码后再参与解析。
- 只监听 `127.0.0.1`，不暴露到局域网。
- 没有缓存头，浏览器每次请求都读盘，开发时不会拿到旧文件。

### 4. 文件监听

```js
for (const name of FILES) {
  fs.watch(path.join(SRC, name), () => syncDist());
}
```

每个文件单独 `fs.watch` 而不是监听整个目录：三个文件的改动都会触发一次 `syncDist()` 复制全部三个，简单直接；`fs.watch` 在不同平台上的重复触发（保存一次可能触发两次）在这里没有副作用，复制是幂等的。

## 几个容易忽略的细节

- **`XFM_DEV_PORT` 环境变量**只在 `dev-server.js` 里使用，默认 5173，与 `wails.json` 的 `frontend:dev:serverUrl` 对应；改端口要两处一起改。
- **浏览器调试模式不需要这两个脚本**：直接 `go build` 之后访问 `http://127.0.0.1:5199` 用的是 `internal/ui/web` 里的副本；`dev-server.js` 只服务 `wails dev` 的 WebView。
- **没有 CommonJS/ESM 混用问题**：两个脚本都是 `require`，而 `frontend/package.json` 没有 `"type": "module"`；如果将来改成 ESM，`wails.json` 的 `frontend:dev:watcher` 和 `build` 命令里的 `node` 都不需要改，只要脚本内部换 `import`。
- **`build.js` 的日志输出**（`copied index.html` 等）在 CI 的 `npm run build` 步骤里会显示，用于确认三份文件确实复制到了。

## 相关阅读

- [源码注释 D14｜internal/ui/embed.go](/2026/12/17/src-desktop-ui-embed/)
- [源码注释 D01｜main.go](/2026/12/17/src-desktop-main/)
- [源码注释 D17｜frontend/app.js](/2026/12/17/src-desktop-frontend-js/)
