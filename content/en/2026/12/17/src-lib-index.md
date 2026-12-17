---
lang: en
translationKey: src-lib-index
title: "Source notes 02 | lib/index.js: a 56-line programmatic API that lends the engine out"
date: 2026-12-17 19:00:00
description: lib/index.js is the public facade of xfmpress — build writes to disk, compileSite compiles in memory only, dev starts a server, plus a few low-level capabilities. Reading it teaches you the Site lifecycle init → collect → prepare → renderAll → writeOutput.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

`main` in `package.json` points at `lib/index.js`, so `require('xfmpress')` gives you these 56 lines. It is the **facade** of the whole program: internal modules can be layered however they like, while the outside only sees a small set of stable functions.

## What it provides

```js
// Three high-level actions plus four low-level capabilities
module.exports = {
  build,          // full build that writes to disk
  compileSite,    // compile in memory only, no writes
  dev,            // start the development server
  // Low-level capabilities: for tests, theme helper scripts and secondary development
  renderMarkdown, // Markdown → HTML
  compileTemplate: compile,  // template compiler
  loadConfig,     // read config (defaults merged in)
  Site,           // the build object itself
};
```

Note the renamed export: `template.js` exports `compile`, which is exposed here as `compileTemplate` so it cannot be confused with "compile a site".

## Design decisions

**Thin glue, no logic.** No `if` branch in this file decides business behaviour; the only decision is "if root was not passed, use `process.cwd()`". Every capability comes from `lib/engine/*`, so the CLI (`bin/xfm.js`) and the programmatic API run on the same engine and cannot drift apart.

The three functions map exactly onto three use cases:

| Function | Use case | Writes to disk |
| --- | --- | --- |
| `build(root, opts)` | equivalent of `xfm build` | writes `dist/` and `.xfm/cache.json` |
| `compileSite(root)` | assert on HTML in tests, or emit output elsewhere | no writes |
| `dev(root, opts)` | equivalent of `xfm dev` | first build writes, then hot reloads |

## Key code

```js
// The shared starting point of all three paths: normalise root to an absolute path, load config, create a Site
async function build(root, opts = {}) {
  const abs = path.resolve(root || process.cwd());
  const config = await loadConfig(abs);
  const site = new Site(config, abs, { mode: opts.mode || 'production', incremental: opts.incremental });
  await site.init();
  await site.build();     // build() already chains collect → prepare → renderAll → writeOutput
  return site;            // returns the Site instance: pages, stats and timings stay readable
}

/** Compile to memory only (no disk writes), for tests or custom output */
async function compileSite(root) {
  const abs = path.resolve(root || process.cwd());
  const config = await loadConfig(abs);
  const site = new Site(config, abs, { mode: 'development' });
  await site.init();
  await site.collect();     // scan content/, produce page metadata
  await site.prepare();     // compute routes, aggregate data, allocate render tasks
  await site.renderAll();   // render; results sit on page.html and never touch disk
  return site;              // the caller decides where to write
}

async function dev(root, opts = {}) {
  const dev = new DevServer(path.resolve(root || process.cwd()), opts);
  return dev.start();       // returns the DevServer instance; the caller is responsible for close()
}
```

### Why `compileSite` splits `build()` into steps

`Site.build()` has a fixed order:

```js
async build() {
  await this.collect();     // 1. scan content → pages
  await this.prepare();     // 2. routes, aggregation, render tasks
  await this.renderAll();   // 3. render (worker threads in production)
  await this.writeOutput(); // 4. write to disk + copy theme assets
  // 5. save incremental cache, fire finish hooks
}
```

`compileSite` reproduces exactly the first three steps and skips step four. The upside is that tests can run a full compile in a temp directory without creating any files. The downside is that without writing to disk, plugin hooks such as `afterBuild` never fire — a deliberate trade-off, and "no disk writes" in the comment is more accurate than "simulated build".

`compileSite` also pins `mode: 'development'`: in development the `Site` constructor defaults `incremental` to on and renders on the main thread instead of a worker pool, which is easier to inspect in-process and avoids the overhead of starting a thread pool in tests.

### The top-level `loadConfig` result is handed straight to `Site`

`build()` does no post-processing on config: whatever `loadConfig` outputs is what `Site` consumes. That implies two things:

- Defaults (`outDir: 'dist'`, `theme: 'default'`, `pagination.perPage`) are owned solely by `config.js`, so every other module always reads a completed object;
- To override config programmatically, you must `loadConfig` yourself, mutate fields and then `new Site(config, root)` — you cannot pass a config object into `build()`.

## Usage

```js
const { build, compileSite } = require('xfmpress');

// Normal: build a directory
const site = await build('./my-site');
console.log(site.pages.length, site.stats.written, site.timings.total);

// Tests: HTML only, no disk access
const s = await compileSite('./fixtures/blog');
const post = s.pages.find((p) => p.url === '/2026/01/01/hello/');
console.log(post.html);
```

## Further reading

- [Source notes 01 | bin/xfm.js](/en/2026/12/17/src-bin-xfm/)
- [Source notes 14 | lib/engine/site.js](/en/2026/12/17/src-lib-engine-site/)
