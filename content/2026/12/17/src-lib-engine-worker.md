---
lang: zh-CN
translationKey: src-lib-engine-worker
title: 源码注释 13｜lib/engine/worker.js：线程池里的渲染工人，只做批量渲染与回传
date: 2026-12-17 19:00:00
description: 81 行的 worker：init 阶段加载主题并预编译所有 layout，render 阶段批量跑 renderBody + buildContext + theme.render，结果连同 headings 一起回传。通信协议只有五种消息。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

页面多的时候，xfmpress 用 `worker_threads` 并行渲染。`worker.js` 就是工作线程的入口 —— 它不自己实现渲染逻辑，只负责「收任务、调共用模块、回结果」。

## 头部注释：只保留线程边界这一处差异

```
与主线程共用 Theme / render 模块，只负责"批量渲染 + 结果回传"。
早期版本在 worker 里重写了一遍 MiniTheme 与页面上下文组装，
结果与主线程逐渐漂移（相对链接、date 格式、prev/next、嵌套 include）。
现在唯一差异只是线程边界。
```

## 消息协议

```
主 → worker  { type: 'init', site, themeDir, defaults, links, highlight }
主 → worker  { type: 'render', id, jobs }
worker → 主  { type: 'ready' }
worker → 主  { type: 'done', id, results }
worker → 主  { type: 'error', id, message, stack }
```

只有五种消息。`id` 用来匹配请求与响应 —— 主线程侧（`site.js` 的 `renderWithPool`）可以往同一个 worker 连续派多个批次，不用担心串包。

## 关键代码

### 1. init：把主线程的状态搬过来

```js
parentPort.on('message', async (msg) => {
  try {
    if (msg.type === 'init') {
      site = msg.site || {};
      defaults = msg.defaults || defaults;
      highlight = msg.highlight;
      // 链接索引是 Map，跨线程只能传数组再重建 —— worker 自己造一个 resolver
      resolveLink = createLinkResolver(new Map(msg.links || []));
      theme = await Theme.load(msg.themeDir, site);

      // 预热：把所有 layout 编译一次，后续任务零编译开销
      const layoutsDir = path.join(msg.themeDir, 'layouts');
      if (fs.existsSync(layoutsDir)) {
        for (const f of fs.readdirSync(layoutsDir)) {
          if (!f.endsWith('.html')) continue;
          try { theme.template(f); } catch (e) { /* 单个模板错误交给实际渲染时报出 */ }
        }
      }
      parentPort.postMessage({ type: 'ready' });
      return;
    }
```

两个设计点：

- **索引重建**：`worker_threads` 的结构化克隆不会让 Map 保持 Map（实际是传了 `[...index]` 数组），所以 worker 收到的是数组，`new Map(...)` 重建后交给 `createLinkResolver`。
- **预热编译**：不预热的话，第一个用到 `post.html` 的任务会承担编译开销，并发分布不均；预热时单个模板编译失败被吞掉 —— 因为有些 layout 可能只在特定条件下使用，不该在 init 阶段让整个池挂掉，真正的错误留给渲染时按页报出。

### 2. renderJobs：每个 job 一份按页缓存

```js
function renderJobs(jobs) {
  const results = [];
  for (const job of jobs) {
    const linkCache = new Map();          // 按页一份，页面内同一链接只解析一次
    const { bodyHtml, headings } = renderBody(job, job.body, {
      link: (href) => resolveLink(href, job, linkCache),
      highlight,
    });
    const ctx = buildContext({ view: job.view, bodyHtml, headings, site });
    let html;
    try {
      html = theme.render(job.view.layout || defaults.layout, ctx);
    } catch (e) {
      // 与主线程一致：模板错误直接失败，不产出半成品页面
      throw new Error(`页面渲染失败 ${job.key}：${e.message}\n${e.stack || ''}`);
    }
    // headings 必须回传：主线程补跑 transformHtml 时需要它，
    // 否则 worker 路径下插件拿到的 ctx.headings 永远是空数组。
    results.push({ key: job.key, html, bodyHtml, headings });
  }
  return results;
}
```

为什么 `headings` 也要回传？因为插件的 `transformHtml` 钩子是在主线程、worker 渲染完之后跑的，插件能拿到 `ctx.headings`。如果 worker 只回传 `html`，插件在 worker 路径下看到的目录永远为空 —— 这正是「两条路径产出必须一致」的一个具体体现。

### 3. 错误回传

```js
  } catch (e) {
    parentPort.postMessage({ type: 'error', id: msg.id, message: e.message, stack: e.stack });
  }
});
```

worker 内部任何异常（包括 `renderJobs` 里抛出的模板错误）都会被转成一条 `error` 消息，由主线程的 Promise 拒绝，最终以普通构建错误的形式冒到 CLI。线程不会静默吞错，也不会让主线程永远等一个不会来的 `done`。

## 为什么整个任务列表一次派发

`renderWithPool` 把任务切成若干批，每批 `{ type: 'render', id, jobs }` 一次性交给 worker。批内是同步循环（`renderJobs` 是纯同步函数），这在 Node 的 worker 里是合理的：渲染本身是 CPU 密集，刻意不让出事件循环反而更快；`message` 监听器标了 `async` 只是为了让 `Theme.load` 的 `await` 能用。

## 相关阅读

- [源码注释 09｜lib/engine/render.js](/2026/12/17/src-lib-engine-render/)
- [源码注释 14｜lib/engine/site.js](/2026/12/17/src-lib-engine-site/)
