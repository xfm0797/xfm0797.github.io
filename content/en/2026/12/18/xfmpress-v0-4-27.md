---
lang: en
translationKey: xfmpress-v0-4-27
title: "xfmpress v0.4.27: read-only doctor checks, strict templates, theme i18n and incremental dev editing"
date: 2026-12-18 14:06:00
description: Adds xfm doctor with JSON output, theme capability manifests, template strict mode and static linting, versioned plugin APIs, theme text dictionaries and sharded search; dev mode caches Markdown parsing and the SEO share-image base prefix is fixed.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.27 focuses on finding problems earlier. The new read-only `xfm doctor` command checks Node, configuration, the output directory, themes, plugins, template variables, theme copy and internal links in one pass. The release also introduces template strict mode, theme capability manifests, theme text i18n, plugin API versions and search sharding, while dev mode moves to incremental editing.

## New command: xfm doctor

```bash
xfm doctor                 # check the current site
xfm doctor ./my-site       # check a specific site
xfm doctor --json          # structured output for CI
xfm doctor --no-links      # skip rendering and link checks
```

The check covers:

- the Node.js version and site configuration;
- the output directory and the `site.base` / `site.url` pairing;
- theme resolution and the `theme.json` capability manifest;
- plugin loading, API versions and `peerDependencies`;
- the content directory and static template-variable checks;
- theme text dictionaries;
- internal dead links.

The command is **read-only**: it writes nothing to `dist/` or `.xfm/`. Its exit code is 1 when any check is an error; warnings do not fail. `runDoctor` and `satisfies` are exported from the programmatic API. The dead-link scanner shares the plugin's rules and honors `deadlinks.ignore`.

Run it locally before an upgrade and in CI before publishing to turn “the build succeeded but assets are missing” into an earlier diagnosis.

## Template strict mode and variable linting

Undefined variables still render as empty strings by default for compatibility. With strict mode enabled, reading a root variable missing from the context immediately raises a `TemplateError` naming the template and variable. Main-thread and worker rendering behave the same way.

```js
export default {
  templates: { strict: true }
}
```

Static linting reports undefined root variables without executing the template:

```js
const { lintTemplate } = require('xfmpress')

lintTemplate(source, 'index.html', { known: knownVariables })
```

`Theme#lint(known)` checks an entire theme. The scanner ignores property accesses, object-literal keys, function parameters and `set` / `for` / `loop` bindings, and supports comments and `{% raw %}` blocks. Even without strict mode, `xfm doctor` reports lint results as warnings.

**Recommendation:** fix doctor warnings on an existing site before enabling strict mode. New sites can enable it during development.

## Theme capabilities and text i18n

### The theme.json capability manifest

Themes can declare `capabilities` and `layouts` instead of making the engine inspect template sources:

```json
{
  "capabilities": {
    "listing": true,
    "taxonomy": true,
    "archives": true,
    "toc": true,
    "search": true,
    "darkMode": true,
    "i18n": ["zh-CN", "en"]
  },
  "layouts": {
    "index": "index.html",
    "post": "post.html"
  }
}
```

`Theme#capability(name)` and `Theme#has(name)` expose the manifest to the engine and plugins. Themes without one keep the old probing behavior. All six built-in themes now ship `theme.json`.

### Theme text dictionaries

A theme can provide `i18n/<lang>.json` files and read them from templates with `t('key', vars)`:

```json
{
  "ui": {
    "previous": "Previous",
    "next": "Next"
  }
}
```

```html
{{ t('ui.previous') }}
```

Nested JSON, flattened dotted keys, `{n}` placeholders and prefix groups are supported. Missing keys fall back through exact match → case/underscore normalization → primary-language prefix → `zh-CN` → `en` → the key itself.

default, docs and butterfly now include Chinese and English dictionaries. Pager, TOC, footer, empty-state, search-panel and copy-button strings have moved to `t()`, and base layouts inject `window.__XFM_I18N__` for client scripts. doctor checks that keys referenced by templates exist in every declared dictionary.

## Plugin APIs and shared helpers

Plugins now declare `apiVersion`, and the core exports `API_VERSION = 1`. Incompatible or non-integer versions are rejected at load time with a clear error; every official plugin declares `apiVersion: 1`.

`site.helpers` gains:

- `slugify(text, fallback)`;
- `html`, a tagged template that escapes interpolations, plus `html.safe()` and `html.escape()`;
- `localDay(date)`.

Official plugins reuse these helpers instead of copying their own escaping and slug logic. Plugin authors should use the public helpers rather than depending on `xfm/lib/...` internals.

## Search index sharding

`xfm-plugin-search` adds `search.shardSize`, defaulting to 200 entries:

```js
search: { shardSize: 200 }
```

Above the threshold, `search.json` becomes a v2 manifest and entries move into `search-0.json`, `search-1.json` and so on. The theme search panel loads shards in order and displays progress. Smaller sites keep the existing v1 single-file format, so older panels remain compatible. Set the option to `0` or `false` to disable sharding. This capability ships in **xfm-plugin-search 0.4.4**.

## Faster dev editing

`xfm dev` caches parsed Markdown by content hash and coalesces rebuilds through a change queue. On the 300-page example site, a single-file save completes in roughly **30–40 ms**, with 308 of 309 pages served from the parse cache. The production build path is unchanged; the cache is only used in dev mode.

Theme templates now write root-absolute URLs without a base prefix, and the render exit applies `applyBase()` uniformly. The default, docs and butterfly npm packages are at 0.4.27, include their `i18n/` dictionaries and require `xfmpress >= 0.4.27`. nav, company and enterprise do not declare an i18n capability yet.

## Fixes

**xfm-plugin-seo no longer double-prefixes the default share image.** `site.helpers.imageUrl` is now idempotent with respect to `site.base`, and the SEO plugin computes the fallback image URL in one pass.

## Upgrade notes

```bash
npm i -D xfmpress@latest xfm-plugin-search@latest xfm-plugin-seo@latest
npx xfm doctor
npx xfm build
```

If you use the standalone default, docs or butterfly theme packages, upgrade them to 0.4.27 as well. Resolve doctor findings first, then enable `templates.strict` as needed. Search sharding and plugin API checks are automatic.
