---
lang: en
translationKey: src-lib-engine-site
title: "Source notes 14 | lib/engine/site.js: the 1730-line build core that threads every module together"
date: 2026-12-17 19:00:00
description: The Site class orchestrates the entire build — collect scans content, prepare computes hash fingerprints, renderAll decides between workers and the main thread (with measured concurrency), collectExtras fires plugin hooks, writeOutput writes only changed files and detects path collisions.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

The previous thirteen articles covered the parts: `config` reads configuration, `frontmatter` splits the header, `markdown` produces HTML, `template` + `theme` apply layouts, `render` is the pipeline shared by both sides, `worker` is the thread pool and `plugins` manages hooks. `site.js` is **the file that assembles those parts**, and the largest file in the engine (1730 lines).

## The five steps stated in the header

```
1. Scan content/ → parse front-matter → produce Page metadata (with excerpt and reading time)
2. Aggregate tags/series/categories etc. (usable directly in templates)
3. Production mode: worker_threads parallel rendering; development: main thread + incremental cache
   Both paths share lib/engine/render.js and must produce byte-identical output
4. Fire plugin hooks, collect extra artifacts (sitemap/rss etc.)
5. Write to disk + copy theme assets
```

Mapped onto `Site` methods, the whole pipeline is:

```
init()          load theme, plugins, (optionally) read the incremental cache
  └ collect()   scan content/: draft/scheduled filtering, URL normalisation, excerpt, reading time, asset digests
  └ prepare()   build link index and aggregates, generate index/pagination/language/collection pages, hash each page
  └ renderAll() cache hits reuse directly; the rest render in the worker pool or on the main thread
  └ writeOutput()
        ├ collectExtras()  run afterBuild, collect plugin artifacts (in memory)
        ├ register all output paths + collision detection
        ├ pruneStale()     delete outputs that will not be generated this time
        └ write only changed pages / copy only newer assets
```

`build()` simply chains them in this order: `collect → prepare → renderAll → writeOutput`, then saves the incremental cache and fires the `finish` hook.

## Constructor: all state out in the open

```js
constructor(config, root, opts = {}) {
  this.config = config;
  this.config.site = this.config.site || {};
  this.root = root;
  this.mode = opts.mode || 'production';
  // Development uses the cache by default; production must opt in, and both share one file isolated by hash.
  this.incremental = typeof opts.incremental === 'boolean' ? opts.incremental : this.mode !== 'production';
  this.pages = [];          // metadata of all pages
  this.documents = [];      // full documents for plugins (including body HTML)
  this.theme = null;
  this.plugins = new PluginSystem(this);
  this.helpers = helpers;   // plugin toolkit: plugin packages never require engine internals, only site.helpers
  this.cacheFile = path.join(root, '.xfm', 'cache.json');
  this.cache = null;
  this.contentAssets = [];  // Page Bundle attachments under content/
  this.scheduledCount = 0;  // posts skipped because of a future date (scheduled publishing)
  this.siteData = {};       // result of loading the data/ directory
  ...
  this.stats = { pages: 0, assets: 0, cached: 0, workers: 0, written: 0, unchanged: 0 };
  this.highlight = this.config.markdown && this.config.markdown.highlight === false ? false : undefined;
}
```

The default for `incremental` is worth remembering: **on by default in dev, off by default in production**, and when both modes share one `cache.json` they are separated by hash — because development output may differ from production (for example a plugin injecting analytics based on `mode`; that is why `prepare` includes a `mode` fingerprint).

## collect: scanning content

```js
const raws = await Promise.all(files.map((f) => fsp.readFile(f, 'utf8')));   // read in parallel instead of one by one
```

After parsing each file, a few things happen:

```js
// Drafts and scheduled posts: neither is emitted in production by default, but dev keeps them visible for preview
const pubDate = formatDate(data.date) || formatDate(data.published) || null;
const isDraft = data.draft === true;
const isScheduled = pubDate ? pubDate.getTime() > Date.now() : false;
if (this.mode === 'production') {
  if (isDraft && !this.config.buildDrafts) continue;
  if (isScheduled && !this.config.buildScheduled) { this.scheduledCount++; continue; }
}

// Hand-written url / permalink / slug may omit the leading slash; normalise uniformly
const customUrl = data.url || data.permalink || (data.slug ? normalizePath(data.slug) : null);
if (customUrl && hasParentTraversal(customUrl)) {
  throw new Error(`[xfm] ${rel}: url / permalink / slug contains a .. segment and would write outside the output directory: ${customUrl}`);
}
```

Non-`.md/.html` files under `content/` are not treated as pages but collected as **Page Bundle attachments** in `contentAssets`, with a per-directory digest (path + mtime + size) stored in `_assetDirDigest` — so changing an image next to a post also invalidates the cache of pages that reference it. `collect()` also resolves the language list: when `site.languages` is not declared it degrades to single-language `[site.lang]`, emitting no hreflang and no language switcher, which keeps single-language output unchanged.

## prepare: the hash is a tower of fingerprints

Incremental correctness depends almost entirely here: each page's `hash` is assembled from a chain of fingerprints.

```js
this.themeFingerprint = await fingerprint(path.join(this.theme.dir, 'layouts'), path.join(this.theme.dir, 'partials'));
const cfgFingerprint = hash(JSON.stringify({
  mode: this.mode,                       // plugins may inject different content per mode
  theme: this.theme.dir,
  site: this.config.site,                // changing title/nav re-renders every page
  defaults: this.config.defaults,
  markdown: this.config.markdown,
  plugins: this.plugins.fingerprint(this.config),   // plugin upgrade / code change / config change
  data: this.siteData,                   // data/ file changes
  collections: this.config.collections,  // collection config changes
}));

// A listing page's own body does not change, but "what is listed" changes when posts are added or removed → mix in a post digest
const postsDigest = hash((this.siteContext.posts || []).map((p) => `${p.url}|${p.title}|${p.date}|${p.excerpt}`).join('\n'));

for (const p of this.pages) {
  const listing = p.listing ? `|${postsDigest}` : '';
  const pluginKey = hasPluginKey ? this.plugins.pageCacheKey(p) : '';
  p.hash = hash(`${p.layout}|${this.themeFingerprint}|${cfgFingerprint}|${p.raw}${listing}${pluginKey}${assetDigest(p)}`);
}
```

Each entry corresponds to a failure that happens if it were omitted:

| Fingerprint | What breaks without it |
| --- | --- |
| `p.raw` | Editing a post's content does not re-render it |
| Theme template fingerprint | Editing `base.html` leaves every page stale |
| `site` / `defaults` / `markdown` | Changing site name, nav or highlight flag has no effect |
| Plugin fingerprint | Upgrading a plugin or changing its config produces identical output |
| `siteData` | Editing `data/authors.json` leaves `site.data` stale in templates |
| `postsDigest` (listing pages only) | New posts do not appear on the home listing |
| `pageCacheKey` | `related` recommendations still point at old posts |
| `assetDigest` | Replacing a post image leaves stale dimensions in the HTML |

## renderAll: cache hits and the worker threshold

```js
// Handing work to workers is only safe when plugins do not take part in per-page rendering.
// transformHtml does not count: workers only render Markdown + templates, and such hooks (SEO meta, HTML minify)
// are run once more on the main thread after results come back.
const workerSafe =
  this.mode === 'production' &&
  pages.length >= this.config.workerThreshold &&
  !this.plugins.has('markdown');
```

Note that a `markdown` hook forces the whole site back to the main thread — it needs to rewrite the Markdown source **before** each page renders, and workers have no plugin instances. `transformHtml` can be deferred to the main thread:

```js
// Same semantics as p.tocData in renderPage (keep only h2/h3)
p.tocData = (r.headings || []).filter((h) => h.level >= 2 && h.level <= 3);
...
// transformHtml runs afterwards on the main thread (workers skip it, otherwise it could not be parallel)
if (this.plugins.has('transformHtml')) {
  for (const p of jobs) {
    const ctx = buildContext({ view: this.serializePage(p), bodyHtml: p.bodyHtml || '', headings: p.tocData || [], site: this.siteContext });
    p.html = await this.plugins.call('transformHtml', p.html, ctx);
  }
}
```

## renderWithPool: concurrency calibrated by measurement

```js
/**
 * Concurrency decision (measured, not guessed)
 * 1000 pages / 32 cores end-to-end: 1w=504ms  2w=435ms  3w=438ms  4w=471ms  6w=438ms  8w=476ms
 * Conclusion: worker start-up cost (thread creation + structured clone of context ≈ 30–60ms each)
 *             cannot be offset by parallelism for small job counts; the sweet spot is 2–4.
 * Strategy: decide concurrency from "minimum work per thread" rather than piling up threads per core.
 */
pickConcurrency(jobCount, totalChars = 0) {
  if (this.config.workers) return Math.max(1, Math.min(jobCount, this.config.workers, 32));
  const MIN_PER_WORKER = 300_000; // minimum source bytes each worker should carry
  const byVolume = totalChars > 0 ? Math.ceil(totalChars / MIN_PER_WORKER) : jobCount;
  const byCores = Math.min(os.cpus().length || 1, 4);
  return Math.max(1, Math.min(jobCount, byCores, byVolume));
}
```

Partitioning uses **LPT greedy bin packing** (sort by source size descending, then place each job in the currently lightest bucket):

```js
const sorted = [...jobs].sort((a, b) => b.raw.length - a.raw.length);
const buckets = Array.from({ length: size }, () => ({ weight: 0, jobs: [] }));
for (const p of sorted) {
  let min = buckets[0];
  for (const b of buckets) if (b.weight < min.weight) min = b;
  min.jobs.push(p);
  min.weight += p.raw.length;
}
```

Long posts are placed first and short ones fill the gaps, avoiding a worker that gets a pile of long posts and trails behind. Worker handles `{ result, dispose }` are all `terminate`d in `finally`, so no threads are left behind on either success or failure.

## writeOutput: why not rm -rf

```js
/**
 * Write the output directory: remove stale artifacts → write pages → copy assets → emit plugin artifacts
 * No longer a wholesale rm -rf; only files "that will not be generated this time" are deleted:
 * on Windows, deleting 500 page directories takes about 1.8s, the main cost of a build.
 *
 * Files whose content is unchanged are not rewritten, and their directories are not even created:
 * on NTFS, 1000 mkdir calls cost about 1.1s and rewriting 1000 8KB pages about 1.3s,
 * while stat + reading back to compare costs only 0.6s.
 */
```

It proceeds in four steps:

**① Register every output path and detect collisions** (abort if one path is claimed by two pages/assets/plugin artifacts):

```js
const planned = new Set();
const owners = new Map();
const plan = (dest, owner) => {
  planned.add(dest);
  const key = process.platform === 'win32' ? dest.toLowerCase() : dest;   // Windows is case-insensitive
  const previous = owners.get(key);
  if (previous) collisions.push({ dest, first: previous, second: owner });
  else owners.set(key, owner);
};
```

The collision error prints both origins (`page content/a.md` and `plugin output sitemap.xml`), instead of letting whichever wrote last silently overwrite the other.

**② pruneStale deletes only stale files**:

```js
// Clean only the directories of deleted files and their ancestors, deepest first (a parent is empty only after its children)
const sorted = [...dirs].sort((a, b) => b.length - a.length);
// Must be sequential: with parallel rmdir a parent may run before its child, leaving an empty directory via ENOTEMPTY
for (const d of sorted) await fsp.rmdir(d).catch(() => {});
```

**③ Identical content is not rewritten**: `inspectOutput` compares size before reading content (`readFile(dest).equals(buf)`); assets go through `inspectCopy`, following make's rule "same size and destination not older than source means up to date", without reading large images.

**④ Two-phase writes**:

```js
// Create directories then write: two phases so writeFile never precedes mkdir.
// If the target file already existed its directory exists too, so no mkdir is needed.
const dirSet = new Set();
for (const it of writes.concat(copies)) if (!it.existed) dirSet.add(path.dirname(it.dest));
await Promise.all([...dirSet].map((d) => fsp.mkdir(d, { recursive: true })));
await Promise.all(writes.map((it) => fsp.writeFile(it.dest, it.buf)));
await Promise.all(copies.map((it) => fsp.copyFile(it.src, it.dest)));
```

## Helper functions hidden at the top of the file

**Dates parsed as local calendar days**:

```js
// Date-only values are always parsed as local calendar days. Per spec, `new Date('2026-11-10')` is UTC midnight:
// unnoticeable in UTC+8, but in UTC-5 it falls back to November 9 — dates shift a day earlier for western users.
function formatDate(v) { ... return new Date(+m[1], +m[2] - 1, +m[3]); }
```

`formatDay` has the same note: "it used to be `toISOString().slice(0,10)`, which goes back a day for 00:00–07:59 in UTC+8".

**URL → output path**:

```js
// Percent-encoding in the path must be decoded: static servers decode the URL before looking up files,
// so writing `%E6%8F%92%E4%BB%B6` to disk would 404.
// Uses decodeURI rather than decodeURIComponent: the latter turns %2F into a real slash, which could escape the directory.
function urlToFilePath(url) {
  let clean = url;
  try { clean = decodeURI(url); } catch (e) { /* invalid escapes: keep as-is on disk */ }
  if (clean === '/') return 'index.html';
  if (/\.html?$/.test(clean)) return clean.slice(1);
  return path.posix.join(clean.slice(1), 'index.html');
}
```

**Incremental cache version**: `const CACHE_VERSION = 3;` — when fields are incompatible the whole old cache is discarded, avoiding half-stale reads (the comment gives an example: old caches had no `bodyHtml`, so a cache hit would give plugins an empty body).

## Which "pages that do not exist in content/" it also generates

The second half of `site.js` (roughly lines 780–1330) generates automatic pages; the method names are the list:

| Method | What it generates |
| --- | --- |
| `_paginationPages` | `/page/2/`, `/page/3/`… and `/en/page/2/` for multilingual sites |
| `_taxonomyPages` | `/tags/x/`, `/categories/x/`, `/series/x/` archive pages |
| `_indexPages` | `/archives/`, `/categories/` and similar index pages (only when the theme has the layout) |
| `_langIndexPages` / `_langHomes` | Per-language home pages and language landing pages |
| `_resolveCollections` / `_collectionPages` | Custom collection listing pages from the `collections` config |
| `_linkNeighbors` | Injects `prev` / `next` neighbours into posts |

These pages also enter `this.pages` and go through the same hashing, rendering, collision detection and writing — to the pipeline they are indistinguishable from ordinary Markdown pages.

## Further reading

- [Source notes 12 | lib/engine/plugins.js](/en/2026/12/17/src-lib-engine-plugins/)
- [Source notes 13 | lib/engine/worker.js](/en/2026/12/17/src-lib-engine-worker/)
- [Source notes 15 | lib/engine/server.js](/en/2026/12/17/src-lib-engine-server/)
