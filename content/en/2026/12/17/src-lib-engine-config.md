---
lang: en
translationKey: src-lib-engine-config
title: "Source notes 03 | lib/engine/config.js: where config comes from and how defaults are merged"
date: 2026-12-17 19:00:00
description: Inside the config loader — the precedence of five config files, the ESM dynamic import cache trap and the incrementing sequence counter, deepMerge array semantics, what the __source/__root markers are for, and how hasConfig protects existing sites from being overwritten.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

Every behaviour of a site is driven by configuration, and `config.js` is the only place that knows what configuration should look like. It merges the scattered fields a user writes with built-in defaults into one complete object and hands it to `Site`.

## What it provides

1. Find the config file in a fixed order: `xfm.config.mjs` → `xfm.config.js` → `xfm.config.cjs` → `xfm.config.json` → `config.js`, **stopping at the first hit**; if none exists, fall back to the `"xfm"` field in `package.json`.
2. Deep-merge user config with `DEFAULTS`.
3. Attach two internal markers: `__source` (config file path, `null` when nothing was found) and `__root` (site root).
4. Export `hasConfig(root)` for `xfm create`.

## Design decisions

**Defaults live in one place.** `DEFAULTS` is over 80 lines and looks long, but it is the single source of defaults: themes, plugins and the CLI all read the merged object instead of writing `config.xxx || fallback` everywhere. The comments spell out which fields only take effect once a plugin is enabled (`seo` / `minify` / `llms` / `feedJson` / `related`) — a config key existing is not the same as behaviour being active, which is clearer in source than in docs.

**Merging means "the user wins, but structure is preserved".** `deepMerge(base, extra)` recurses into plain objects and replaces arrays and other values outright:

```js
function deepMerge(base, extra) {
  // extra is not an object (or undefined): undefined keeps base, everything else (arrays, scalars) replaces it
  if (!extra || typeof extra !== 'object' || Array.isArray(extra)) return extra === undefined ? base : extra;
  const out = Array.isArray(base) ? [...base] : { ...base };
  for (const k of Object.keys(extra)) {
    const b = out[k];
    const e = extra[k];
    if (b && typeof b === 'object' && !Array.isArray(b) && e && typeof e === 'object' && !Array.isArray(e)) {
      out[k] = deepMerge(b, e);       // both sides are plain objects: recurse
    } else if (e !== undefined) {
      out[k] = e;                     // arrays / scalars: the user value replaces the default wholesale
    }
  }
  return out;
}
```

Arrays are intentionally not merged: if you write an array for `site.nav`, you want yours, not "default entries plus your entries".

## Key code

### 1. Finding and evaluating the config file

```js
const CONFIG_FILES = ['xfm.config.mjs', 'xfm.config.js', 'xfm.config.cjs', 'xfm.config.json', 'config.js'];

// ESM import() caches modules by URL, so a changed config needs a new URL to be re-evaluated.
// Date.now() is not good enough: two config writes can land in the same millisecond (easy in CI),
// and the second import would hit the cache and return the old config, so dev reload looks broken.
let importSeq = 0;

async function loadConfig(root) {
  let user = null;
  let source = null;
  for (const f of CONFIG_FILES) {
    const abs = path.join(root, f);
    if (!fs.existsSync(abs)) continue;
    source = abs;
    if (f.endsWith('.mjs')) {
      // A monotonically increasing query string guarantees a fresh module instance
      const mod = await import(require('url').pathToFileURL(abs).href + '?v=' + ++importSeq);
      user = mod.default || mod;
    } else if (f.endsWith('.json')) {
      user = JSON.parse(fs.readFileSync(abs, 'utf8'));
    } else {
      delete require.cache[require.resolve(abs)];   // CJS: clear the cache by hand
      const mod = require(abs);
      user = mod.default || mod;                    // supports module.exports and export default
    }
    break;
  }
  // …… package.json "xfm" fallback
}
```

Two real pitfalls are recorded in the comments here:

- **ESM cache**: `import()` caches by URL, so hot reload must change the URL. `Date.now()` collides within the same millisecond in CI, hence the incrementing `importSeq`.
- **A broken package.json**: `try { JSON.parse } catch { pkg = null }`. The comment is blunt — a trailing comma should not blow up the build during "config loading"; fall back to defaults and let the error surface where it belongs.

### 2. The two internal markers

```js
const config = deepMerge(DEFAULTS, user || {});
config.__source = source;   // config file path; null when no config was found
config.__root = root;       // absolute path of the site root
```

They are not user-facing settings but internal conventions:

- `xfm new` uses `config.__source` to decide whether the current directory is a site (no config source and no `content/` means an error), so it cannot silently create `content/posts/x.md` anywhere;
- `xfm info` prints it as the "config file" line;
- the dev server uses it to decide which config file to watch.

### 3. base normalisation is only half done

```js
// Only ensures a trailing slash; full normalisation (leading slash, duplicate slashes) lives in normalizeBase in url.js
if (!config.site.base.endsWith('/')) config.site.base += '/';
```

Why not call `normalizeBase` directly? Because config loading keeps things as "pure data"; the joining rules belong to `url.js`. Adding the trailing slash here only makes `site.base` directly readable in templates.

### 4. hasConfig: protecting existing sites

```js
function hasConfig(root) {
  if (CONFIG_FILES.some((f) => fs.existsSync(path.join(root, f)))) return true;
  try {
    const pkg = JSON.parse(fs.readFileSync(path.join(root, 'package.json'), 'utf8'));
    return !!(pkg && pkg.xfm);
  } catch (e) {
    return false;
  }
}
```

The comment states why it exists: if `xfm create` only recognised `xfm.config.mjs`, older sites configured through `.js` / `.json` / `package.json` would look like empty directories and their `content/` would be overwritten. So "is this a site" must use the same rules as `loadConfig` — both read `CONFIG_FILES`.

## Config field quick reference (notable entries in `DEFAULTS`)

| Field | Default | Notes |
| --- | --- | --- |
| `workerThreshold` | `40` | Page count at which the worker pool kicks in; small sites are faster on the main thread |
| `workers` | `0` | 0 means auto: `min(cores, 16)` |
| `buildDrafts` | `false` | Whether drafts are included |
| `buildScheduled` | `false` | Whether future-dated posts are included (always visible in dev) |
| `pagination.url` | `'/page/'` | Pagination emitted as real static pages at `/page/2/`, `/page/3/` |
| `indexes` | categories / archives | Only generated when the theme provides the layout; custom themes can set `enabled: false` |
| `search.maxChars` | `1500` | Truncation length per entry in search.json |

## Further reading

- [Source notes 04 | lib/engine/paths.js](/en/2026/12/17/src-lib-engine-paths/)
- [Source notes 05 | lib/engine/url.js](/en/2026/12/17/src-lib-engine-url/)
