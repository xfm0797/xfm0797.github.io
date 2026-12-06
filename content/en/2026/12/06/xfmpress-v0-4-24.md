---
lang: en
translationKey: xfmpress-v0-4-24
title: "xfmpress v0.4.24: the built-in nav theme and guestbook support on standalone pages"
date: 2026-12-06 18:45:00
description: A new built-in nav theme with gradient hero, instant search, category filters and a submit page; the comments plugin can now mount a guestbook on type: page pages via comments: true.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.24 follows 0.4.23 by less than three hours, bringing a brand-new built-in theme and one capability expansion for the comments plugin. The full tour of nav lives in [the nav theme post](/en/2026/12/06/xfmpress-theme-nav/); this entry records the release itself.

## What changed

### Added

- **New built-in `nav` theme**: a fresh link-directory theme with gradient hero, instant search, category filters, random pick, light/dark mode, a full favicon family (SVG / ICO / PNG / apple-touch-icon), a 1200×630 default OG image, complete OG and Twitter Card tags, and a `/submit/` page with a form (form service or mailto fallback) plus a comments-based guestbook. See `themes/nav/README.md` and `examples/nav/`.
- **Comments plugin supports standalone pages**: front-matter `comments: true` explicitly mounts the guestbook on a `type: page` page — this is what lets the nav theme's submit page double as a guestbook.
- **`xfm-plugin-comments` 0.4.18** — ships the standalone-page guestbook support.

## Should you upgrade

No configuration changes needed. To use the new theme, add `theme: 'nav'` and prepare link data (`site.links` or `data/nav.json`); to put a guestbook on a standalone page, install the comments plugin and add `comments: true` to that page. Sites without either behave exactly as on 0.4.23.
