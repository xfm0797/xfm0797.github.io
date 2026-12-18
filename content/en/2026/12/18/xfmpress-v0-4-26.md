---
lang: en
translationKey: xfmpress-v0-4-26
title: "xfmpress v0.4.26: company and enterprise themes, tighter template and output safety"
date: 2026-12-18 11:40:00
description: Two new independently packaged business themes, plus fixes for template access to the Node.js runtime, Markdown fence injection, non-reproducible RSS/search output, base-prefixed responsive assets and edits lost during dev rebuilds.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.26 updates two fronts: company and enterprise bring two new themes for business sites, while a set of fixes closes security and deployment reliability gaps. If you use third-party themes or deploy under a subpath such as `/blog/`, this release deserves priority.

## Two new business themes

Both themes ship as independent npm packages. They are not bundled with the xfmpress core and are not overwritten when you upgrade the engine.

### xfmpress-theme-company

Built for corporate sites, product introductions and business showcases: a deep-blue hero, CSS-only product preview, product matrix, capability cards, animated metrics, solutions, customer cases, news, calls to action and a lead form.

```bash
npm i -D xfmpress-theme-company
```

Content is driven by `site.*` configuration or `data/*.json`. The package includes a favicon family, OG card, cover and screenshot. See the [company installation and configuration guide](/en/2026/12/17/xfmpress-theme-company/).

### xfmpress-theme-enterprise

A B2B product catalog theme ported from the Hexo theme `hexo-theme-xongyi`: topbar and dropdown navigation, hero search, category and product cards, news and inquiry sidebar, trust strip, calls to action and a dark four-column footer.

```bash
npm i -D xfmpress-theme-enterprise
```

Category names, descriptions and icons are configured through `site.*`; the search page consumes `search.json` from `xfm-plugin-search`. See the [enterprise installation and configuration guide](/en/2026/12/17/xfmpress-theme-enterprise/).

Both themes include buildable examples at `examples/company/` and `examples/enterprise/`. The core package excludes them through its `files` list, so install them separately.

## Security fixes

### Template expressions can no longer reach the Node.js runtime

The template global allow-list previously included `process`, `require`, `Function`, `globalThis`, `Buffer`, `eval`, timers and `fetch`. A malicious npm-installed theme could use these to read environment variables or execute arbitrary code during a build.

These entries are now rejected at template compilation with a `TemplateError`. `constructor`, `__proto__` and `prototype` are also blocked in expressions and string literals, closing the prototype-chain escape route.

**Impact:** ordinary data iteration, string handling and conditionals are unaffected. Custom templates that rely on Node.js objects must be rewritten. Templates should only consume site data; compute anything else ahead of time in configuration, data files or plugins.

### Markdown fence language names cannot break out of class attributes

A fence language name is written into `<pre class="language-…">`. Only `[a-z0-9_+#.-]` is now preserved, preventing malicious or malformed names from injecting HTML attributes.

## Reliability fixes

### Reproducible RSS and search output

- `feed.xml` no longer reads the current time for `<lastBuildDate>`. It uses `SOURCE_DATE_EPOCH` when available, otherwise the latest `updated` / `date` across the site.
- The `generated` field in `search.json` follows the same rule.
- Repeated builds with unchanged content leave both files untouched, making caching, checksums and deployment comparisons predictable.

These changes ship in **xfm-plugin-rss 0.4.4** and **xfm-plugin-search 0.4.3**. The RSS plugin also accepts a top-level `rss: { limit }`, matching the other plugins, while the existing `site.rss.limit` remains supported.

### applyBase covers more resource attributes

Under a `site.base` other than `/`, prefixes are now applied to:

- `srcset`, `data-src` and `data-srcset`;
- `data-bg`;
- `url(/…)` inside inline styles.

Previously only `href`, `src`, `poster` and `action` were handled, so responsive images, lazy-loaded images and backgrounds could break. Prefixing is idempotent: an already-prefixed path is left alone, and protocol-relative URLs such as `//cdn` are still skipped.

### The dev server no longer drops edits made during a rebuild

`xfm dev` now tracks a dirty flag and queues a follow-up build when a change arrives while a build is in flight. The old logic could ignore edits that arrived after the debounce window but before a longer build completed. The returned promise now resolves after the pass containing the caller's change.

## Upgrade notes

```bash
npm i -D xfmpress@latest xfm-plugin-rss@latest xfm-plugin-search@latest
```

Install either new theme as needed, then verify:

```bash
npx xfm build
npx xfm dev
```

Custom theme authors should check for direct use of Node.js globals. Sites deployed under a subpath should verify responsive images and backgrounds. All other fixes are automatic and require no configuration changes.
