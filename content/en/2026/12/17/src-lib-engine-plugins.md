---
lang: en
translationKey: src-lib-engine-plugins
title: "Source notes 12 | lib/engine/plugins.js: where plugins come from, how hooks are called, when the cache expires"
date: 2026-12-17 19:00:00
description: "Three jobs for PluginSystem: discovery and loading (four sources, short names and paths, requireFresh), calling eight hooks according to a semantics table (transform / event / collect), and invalidating the incremental cache when plugins change via a plugin fingerprint."
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

The xfmpress engine ships with no plugins: after `npm i -g xfmpress` there are none, and you install `npm i -D xfm-plugin-<name>` for whatever you need. Behind that sentence sits `plugins.js` — **discover which ones are installed, load them in the right order, and call their hooks at the right time**.

## What a plugin looks like

The header gives the complete interface; a plugin is a module exporting one function:

```js
module.exports = (site) => ({
  name: 'my-plugin',
  extendContext(ctx) {},        // 1. extend site context (usable directly in templates)
  markdown(raw, page) { return raw; },        // 2. modify a page's front-matter / markdown source
  transformHtml(html, page) { return html; }, // 3. after page HTML is produced, before writing to disk
  afterCollect(site) {},        // 4. after all pages are collected, before rendering (cross-page data into page.data)
  afterBuild(site) { return [{ path: 'sitemap.xml', contents: '...' }]; }, // 5. after all rendering
  configureServer(server) {},   // 6. dev server hook
  unconfigureServer(server) {}, // 7. unregister before hot-reloading plugins
  cacheKey(page, site) { return ''; }, // 8. extra contribution to per-page cache
});
```

## Key code

### 1. The hook semantics table: implicit conventions turned into data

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

Three kinds decide how a hook is invoked:

- `transform`: `fn(currentValue, ...args)`; if it returns non-empty, the current value is replaced — multiple plugins form a chain where one output is the next input;
- `event`: notification only, return value ignored;
- `collect`: `fn(...args)`, and returned arrays are pooled (used to produce extra files).

The comment explains why: to avoid implicit conventions like "these particular hooks take arguments in a special order". Adding a hook means adding one row to the table; the calling logic stays untouched.

### 2. Four sources

| Source | How it is written | Code path |
| --- | --- | --- |
| a. Auto-discovery | `xfm-plugin-*` dependencies in `package.json` | `discover(root)` → `loadAuto` |
| b. Short name in config | `plugins: ['rss']` | `load('rss')` → `xfm-plugin-rss` |
| c. Site-local file | `plugins: ['./plugins/rss.js']` | `isPathLike` → `requireFresh` |
| d. Inline object | a function/object written directly in config | `load(obj)` → `use(obj)` |

Auto-discovery is **alphabetical**, guaranteeing the same load order on every build:

```js
function discover(root) {
  const pkg = readPackage(root);
  if (!pkg) return [];
  const deps = Object.assign({}, pkg.dependencies, pkg.devDependencies);
  return Object.keys(deps).filter(isPluginPackage).sort();
}
```

`isPluginPackage` also recognises scoped names such as `@scope/xfm-plugin-x`.

`load()` resolves in the order "site-local file → site node_modules → the CLI's own node_modules":

```js
// 1) An explicit path, or a same-named file under the site's plugins/ directory
if (isPathLike(spec)) tries.push(path.resolve(root, spec));
else {
  tries.push(path.resolve(root, 'plugins', spec + '.js'));
  tries.push(path.resolve(root, 'plugins', spec));
}
for (const abs of tries) { if (fs.existsSync(abs) && fs.statSync(abs).isFile()) return this.use(requireFresh(abs), abs); }

// 2) node_modules: the site first, then the CLI's own install location
// With a global install, plugins usually sit in the same prefix as the CLI, so both must be checked
const id = toPackageName(spec);
if (id) {
  for (const from of [root, path.join(__dirname, '..', '..')]) {
    try { return this.use(requireFresh(require.resolve(id, { paths: [from] })), abs); } catch (e) { continue; }
  }
}
```

When nothing is found, the error carries three pieces of information: package name, install command and how to write a local plugin — again the "[xfm] errors must include their fix" rule.

A migration case is handled along the way: before 0.4.2 built-in plugins were written `'xfm:rss'`. Such a spec now fails immediately with the correction, instead of being turned into the package name `xfm-plugin-xfm:rss` and reporting "not found".

### 3. De-duplication: `loaded` records absolute paths

```js
use(plugin, from) {
  let p = plugin;
  if (typeof p === 'function') p = p(this.site);     // plugin factory: receives the site instance
  if (!p || typeof p !== 'object') return this;
  if (from) {
    const key = path.resolve(from);
    if (this.loaded.has(key)) return this;           // the same file registers only once
    this.loaded.add(key);
  }
  p.name = p.name || (from ? path.basename(from, '.js') : 'anonymous');
  p.__file = from;                                    // needed for fingerprinting
  this.plugins.push(p);
  return this;
}
```

Why de-duplication matters: after `npm i -D xfm-plugin-rss` the plugin is loaded by `loadAuto`; if config also lists `plugins: ['rss']`, without this set the plugin would register twice and `transformHtml` would run twice.

`requireFresh` deletes `require.cache` before requiring — so editing a local plugin file in dev mode takes effect after restarting the dev server.

### 4. call: one loop for three semantics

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
      // Later plugins must see earlier plugins' output: deadlinks needs to know the asset paths
      // generated by math/mermaid, otherwise it would report /assets/katex/katex.min.css as a dead link.
      // Only paths are exposed (content is a Buffer; no need to share it).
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
      if (r !== undefined && r !== null) value = r;    // null/undefined means "no change"
    }
  }
  return spec.kind === 'collect' ? collected : value;
}
```

The `site.extraFiles.push` inside `afterBuild` deserves a closer look: plugins run in sequence. An earlier `math` / `mermaid` plugin adds `assets/katex/...` to the output, and a later `deadlinks` plugin checks for dead links — without knowing those paths exist, it would report legitimate assets as 404s. So each plugin product immediately registers its **path** in `site.extraFiles`, which `deadlinks` can read. Registering paths without content (content may be a multi-megabyte Buffer) is a deliberate memory trade-off.

`callSync` is the synchronous version for hooks that cannot await a Promise, currently used only for `configureServer`.

### 5. Cache invalidation: plugin fingerprint plus per-page contribution

The incremental cache key mixes two layers of plugin information into the page content hash:

```js
// Per-page contribution: a plugin can declare "this page also depends on ...", e.g. related depends on other posts' titles/tags
pageCacheKey(page) {
  let out = '';
  for (const p of this.plugins) {
    if (typeof p.cacheKey !== 'function') continue;
    try {
      const r = p.cacheKey(page, this.site);
      if (r != null && r !== '') out += '|' + r;
    } catch (e) { /* a failing cache key must not break the build: worst case this page misses the cache */ }
  }
  return out;
}

// Global fingerprint: plugin name + version or file content hash + that plugin's config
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

A comment in `pluginVersionOrHash` records an easy mistake:

> Only look at the directory next to the plugin file; never walk upwards — otherwise the site root's package.json could be mistaken for the plugin package (a site name might legitimately start with xfm-plugin-), giving a stable version so code edits would not invalidate the cache.

In other words: npm-installed plugins use the `version` from the adjacent `package.json`; site-local bare plugins have no package.json and fall back to a hash of the file contents, ensuring edits invalidate the cache.

The fingerprint's job is to void the whole site cache when "a plugin is upgraded / edited / reconfigured". The comment notes this replaced an earlier hard-coded special case for the `related` plugin.

### 6. hasCacheKey: a short circuit on the hot path

```js
hasCacheKey() { return this.plugins.some((p) => typeof p.cacheKey === 'function'); }
```

`site.js` asks this before hashing each page: when no plugin declares `cacheKey`, the entire `pageCacheKey` loop is skipped. It is a small optimisation on the build hot path — one `plugins.some` traversal saved per page, 180 times over 180 pages.

## Further reading

- [Source notes 06 | lib/engine/helpers.js](/en/2026/12/17/src-lib-engine-helpers/)
- [Source notes 14 | lib/engine/site.js](/en/2026/12/17/src-lib-engine-site/)
