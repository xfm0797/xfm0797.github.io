---
lang: en
translationKey: xfmpress-v0-4-18
title: "xfmpress v0.4.18: the official share plugin arrives — twelve targets, zero dependencies"
date: 2026-11-22 15:00:00
description: New xfm-plugin-share puts a share bar at the end of every post; outbound links are plain <a> tags, copy buttons use an inline script. The core has no code changes in this release.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.18 changes nothing in the core engine — everything happens in a new plugin: `xfm-plugin-share` (first release) automatically mounts a share bar at the end of every post. It fills a gap in the official plugin lineup: analytics, comments, search and RSS were all there, but "share this after reading" still meant rolling your own.

## What changed

### Added

- **`xfm-plugin-share` 0.4.18** — twelve share targets behind one `share.networks` list: `weibo`, `wechat`, `qq`, `qzone`, `twitter`, `facebook`, `linkedin`, `telegram`, `whatsapp`, `reddit`, `email`, `copy`, with aliases `x` → `twitter` and `mail` → `email`.
- **Zero dependencies, zero external requests.** Outbound share links are plain `<a>` tags — no third-party SDK is ever loaded. Buttons that need the link in a clipboard (`copy`, `wechat`) use a small inline script: Clipboard API with an `execCommand` fallback plus a toast, with the full page URL embedded into `data-share-url` at build time.
- **Mounting rules.** The bar only mounts on posts; listing and standalone pages are skipped. A post can opt out with `share: false` in its front matter.

## Should you upgrade

Install the plugin and add one line:

```js
// xfm.config.mjs
plugins: ['xfm-plugin-share'],
share: { networks: ['twitter', 'facebook', 'reddit', 'copy'] },
```

Two notes: full share URLs require `site.url`; without it the bar still renders, with one reminder per build. Also, the bar's border colour reads the `--border` variable — if your theme doesn't define it, add an alias. See the [share plugin guide](/2026/11/21/xfmpress-plugin-share/) for this site's notes.
