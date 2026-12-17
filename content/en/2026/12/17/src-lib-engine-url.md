---
lang: en
translationKey: src-lib-engine-url
title: "Source notes 05 | lib/engine/url.js: bare URLs and site.base, prefixed exactly once"
date: 2026-12-17 19:00:00
description: site.base is the deployment sub-path (for example the /xfm/ project page on GitHub Pages). url.js settles on "bare URLs internally, base added only to strings handed to the browser", with applyBase doing one regex pass at the render exit.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

When a site is deployed to a GitHub Pages project page, its address is `https://user.github.io/repo/` rather than the root. Every link then needs the `/repo` prefix. `url.js` is the 60 lines that manage this.

## The core convention: bare URLs

The header comment is unambiguous:

- **Inside a page** (aggregation, routing, output paths, indexes) always use **bare URLs** — `/posts/x/` without the base — so `urlToFilePath` and the incremental cache are unaffected by base;
- **Only add the prefix to strings handed to browsers or crawlers**: `href` / `src` in HTML, `<loc>` / `<link>` in sitemap / rss, urls in search.json.

The biggest benefit of this convention: **changing `site.base` does not invalidate the incremental cache**. Cache keys use bare URLs, so moving the same site from `/` to `/repo/` still hits the cache.

HTML prefixes are applied once at the exit by `Theme.render` (shared by the main thread and workers), so templates can safely write `href="/tags/x/"`.

## Key code

### 1. normalizeBase: four normalisation steps

```js
function normalizeBase(base) {
  let b = String(base == null ? '' : base).trim();
  if (!b || b === '.') return '/';        // empty or "." both mean the root
  if (!b.startsWith('/')) b = '/' + b;    // 'repo' → '/repo'
  if (!b.endsWith('/')) b += '/';         // '/repo' → '/repo/'
  return b.replace(/\/{2,}/g, '/');       // '/repo//sub//' → '/repo/sub/'
}
```

The output is always "starts with `/`, ends with `/`, no duplicate slashes", and every later concatenation relies on these three invariants.

### 2. withBase: bare URL → base-prefixed URL

```js
function withBase(base, url) {
  const b = normalizeBase(base);
  const u = String(url == null ? '' : url);
  if (b === '/') return u;                // root: return as-is, zero cost
  const prefix = b.slice(0, -1);          // '/repo/' → '/repo' (drop trailing slash, keep leading)
  if (u === '/') return b;                // home page: / → /repo/
  if (!u.startsWith('/')) return prefix + '/' + u;  // relative 'posts/x/' → '/repo/posts/x/'
  return prefix + u;                      // '/tags/x/' → '/repo/tags/x/'
}
```

`prefix = b.slice(0, -1)` guarantees no `/repo//tags/` is ever produced: the base loses its trailing slash and the url carries its own leading slash.

### 3. absoluteUrl: site.url + withBase

```js
function absoluteUrl(siteConfig, url) {
  const cfg = siteConfig || {};
  const origin = String(cfg.url || '').replace(/\/+$/, '');   // strip trailing slashes from origin, avoiding //posts
  return origin + withBase(cfg.base, url);
}
```

The order is "origin → base → bare URL", producing `https://xfm0797.github.io/repo/posts/x/`. Plugins call it when writing sitemaps, RSS and canonical links.

### 4. applyBase: one regex pass at the HTML exit

```js
// Only root-absolute paths (/x); skips protocol-relative (//cdn) and full URLs
const ATTR_DOUBLE = /(\s(?:href|src|poster|action)=")\/(?!\/)([^"]*)"/g;
const ATTR_SINGLE = /(\s(?:href|src|poster|action)=')\/(?!\/)([^']*)'/g;

function applyBase(html, base) {
  const b = normalizeBase(base);
  if (b === '/' || !html) return html;
  const prefix = b.slice(0, -1);
  const repl = (m, lead, rest) => `${lead}${prefix}/${rest}"`;
  const replSingle = (m, lead, rest) => `${lead}${prefix}/${rest}'`;
  return html.replace(ATTR_DOUBLE, repl).replace(ATTR_SINGLE, replSingle);
}
```

Line by line:

- only **four attributes** are matched: `href` / `src` / `poster` / `action`; things like `data-src` and slashes in body text are untouched;
- `\/(?!\/)` is the key: `//cdn.example.com/x.js` is protocol-relative and must not get a prefix;
- double and single quotes need two regexes because their closing quote differs;
- because templates, Markdown output and raw user HTML all pass through this single point, the question "did the author include base?" does not exist in xfmpress — bare paths are always correct.

## Why not add the prefix during template compilation

If `href="/x"` were rewritten when compiling templates, you would also have to cover Markdown links, raw HTML written by authors, strings injected by plugins and theme asset references (which go through the `url` filter). Four places, and missing one means a 404. **One replacement on the final HTML string** is crude, but its coverage is 100% — which is what "shared by the main thread and workers" in the comment is emphasising.

## Relation to helpers

The four functions in `url.js` are exposed verbatim on `site.helpers` (see [helpers.js](/en/2026/12/17/src-lib-engine-helpers/)), so a plugin can call `absoluteUrl(site.config, '/posts/x/')` without assembling base itself.

## Further reading

- [Source notes 04 | lib/engine/paths.js](/en/2026/12/17/src-lib-engine-paths/)
- [Source notes 06 | lib/engine/helpers.js](/en/2026/12/17/src-lib-engine-helpers/)
