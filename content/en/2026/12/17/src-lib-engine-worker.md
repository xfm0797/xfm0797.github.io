---
lang: en
translationKey: src-lib-engine-worker
title: "Source notes 13 | lib/engine/worker.js: render workers in a thread pool that only batch-render and reply"
date: 2026-12-17 19:00:00
description: An 81-line worker — init loads the theme and precompiles every layout, render batches renderBody + buildContext + theme.render, and results come back together with headings. The protocol has only five message types.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

With many pages, xfmpress renders in parallel using `worker_threads`. `worker.js` is the entry point for those threads — it does not implement any rendering logic itself, only "receive jobs, call shared modules, send results back".

## Header comment: keep the thread boundary as the only difference

```
Shares the Theme / render modules with the main thread; only handles "batch render + reply with results".
Early versions reimplemented MiniTheme and page context assembly inside the worker,
and drifted from the main thread (relative links, date format, prev/next, nested includes).
Now the only difference is the thread boundary.
```

## Message protocol

```
main → worker  { type: 'init', site, themeDir, defaults, links, highlight }
main → worker  { type: 'render', id, jobs }
worker → main  { type: 'ready' }
worker → main  { type: 'done', id, results }
worker → main  { type: 'error', id, message, stack }
```

Only five message types. `id` matches requests to responses — the main-thread side (`renderWithPool` in `site.js`) can dispatch batch after batch to the same worker without mixing responses up.

## Key code

### 1. init: moving main-thread state over

```js
parentPort.on('message', async (msg) => {
  try {
    if (msg.type === 'init') {
      site = msg.site || {};
      defaults = msg.defaults || defaults;
      highlight = msg.highlight;
      // The link index is a Map; across threads it can only travel as an array, rebuilt here into a resolver
      resolveLink = createLinkResolver(new Map(msg.links || []));
      theme = await Theme.load(msg.themeDir, site);

      // Warm-up: compile every layout once so later jobs pay no compilation cost
      const layoutsDir = path.join(msg.themeDir, 'layouts');
      if (fs.existsSync(layoutsDir)) {
        for (const f of fs.readdirSync(layoutsDir)) {
          if (!f.endsWith('.html')) continue;
          try { theme.template(f); } catch (e) { /* per-template errors are reported when actually rendering */ }
        }
      }
      parentPort.postMessage({ type: 'ready' });
      return;
    }
```

Two design points:

- **Rebuilding the index**: `worker_threads` structured cloning does not preserve a Map as a Map (the code actually passes `[...index]`), so the worker receives an array, rebuilds it with `new Map(...)` and hands it to `createLinkResolver`.
- **Warm-up compilation**: without it, the first job needing `post.html` would absorb the compilation cost and skew the parallel distribution. A single template failing to compile during warm-up is swallowed — some layouts may only be used under specific conditions and should not take down the whole pool during init; real errors are reported per page at render time.

### 2. renderJobs: one per-page cache per job

```js
function renderJobs(jobs) {
  const results = [];
  for (const job of jobs) {
    const linkCache = new Map();          // one per page: a repeated link on a page resolves once
    const { bodyHtml, headings } = renderBody(job, job.body, {
      link: (href) => resolveLink(href, job, linkCache),
      highlight,
    });
    const ctx = buildContext({ view: job.view, bodyHtml, headings, site });
    let html;
    try {
      html = theme.render(job.view.layout || defaults.layout, ctx);
    } catch (e) {
      // Same as the main thread: a template error fails immediately rather than emitting a half-built page
      throw new Error(`page render failed ${job.key}: ${e.message}\n${e.stack || ''}`);
    }
    // headings must be returned: the main thread needs it when it runs transformHtml afterwards,
    // otherwise plugins on the worker path would always see an empty ctx.headings array.
    results.push({ key: job.key, html, bodyHtml, headings });
  }
  return results;
}
```

Why return `headings` too? Because a plugin's `transformHtml` hook runs on the main thread after the worker renders, and the plugin can read `ctx.headings`. If the worker only returned `html`, the table of contents a plugin sees on the worker path would always be empty — a concrete case of "both paths must produce identical output".

### 3. Error propagation

```js
  } catch (e) {
    parentPort.postMessage({ type: 'error', id: msg.id, message: e.message, stack: e.stack });
  }
});
```

Any exception inside the worker (including template errors thrown by `renderJobs`) becomes an `error` message, which rejects the main thread's Promise and surfaces as an ordinary build error in the CLI. Threads never swallow errors silently, and the main thread never waits forever for a `done` that will not arrive.

## Why dispatch the whole job list at once

`renderWithPool` slices jobs into batches and hands each one to a worker as `{ type: 'render', id, jobs }`. Within a batch the loop is synchronous (`renderJobs` is a pure synchronous function), which is reasonable in a Node worker: rendering is CPU-bound, and deliberately not yielding to the event loop is faster. The `message` listener is marked `async` only so `await Theme.load` works.

## Further reading

- [Source notes 09 | lib/engine/render.js](/en/2026/12/17/src-lib-engine-render/)
- [Source notes 14 | lib/engine/site.js](/en/2026/12/17/src-lib-engine-site/)
