---
lang: en
translationKey: xfmpress-theme-anziyu
title: "xfmpress-theme-anziyu: the Anzhiyu-flavoured theme this site runs on"
date: 2026-11-21 13:20:00
description: An Anzhiyu-flavoured xfmpress blog theme, now on npm: glass navigation, hero banner, cover cards, sidebar widgets and dark mode, enabled with one line of config.
category: themes
tags: [xfmpress, theme]
cover: /assets/theme-anziyu.png
updated: 2026-12-17 10:05:00
---

The site you are reading does not run on the official `default` theme. It runs on `xfmpress-theme-anziyu`, which started as a site-private skin under `themes/` and is now published on [npm](https://www.npmjs.com/package/xfmpress-theme-anziyu), currently at **0.4.26**. The reason was simple: when migrating off Hexo, the thing worth keeping was the look of [hexo-theme-anzhiyu](https://github.com/anzhiyu-c/hexo-theme-anzhiyu) — sticky glass navigation, a hero banner, cover cards, a right-hand widget column — so it was rewritten in xfmpress template syntax, with everything unnecessary dropped.

![The xfmpress-theme-anziyu home page: glass nav, hero banner, category chips, cover cards](/assets/theme-anziyu.png)

The picture above is an actual screenshot of this site's home page at 1200×630: post stream on the left, site intro and stats, recent posts, categories and other widgets on the right. When a post has no cover, the card falls back to a shared default image, so the grid never looks ragged.

## Install

You need **xfmpress 0.4.25 or newer**, because npm theme-package resolution was introduced in 0.4.25.

```bash
npm i -D xfmpress-theme-anziyu
```

Use the short name in your config:

```js
export default {
  theme: 'anziyu',
};
```

The full package name, `theme: 'xfmpress-theme-anziyu'`, works too. Resolution checks a site-local directory under `themes/` first, then installed npm theme packages, then the copy bundled in the core. This site keeps using its local directory for ongoing customisation. Upgrade the npm package to update the theme independently; to edit templates or styles, copy the package to `themes/anziyu` in your site first.

The npm package contains only the eight layouts, six partials and seven runtime assets needed by the theme, plus its README, INSTALL guide, LICENSE and homepage screenshot. Preview images for other site articles are not included. See the [complete installation and configuration guide](/en/2026/12/17/xfmpress-theme-anziyu-install/) for every step.

## Eight layouts, six partials

```
themes/xfmpress-theme-anziyu/
├── layouts/
│   ├── base.html        # shell: progress bar, nav, main, footer, back-to-top, image mask
│   ├── index.html       # home: hero + category chips + card grid + sidebar
│   ├── post.html        # post: cover banner, body card, TOC, comments, related
│   ├── page.html        # standalone page (about)
│   ├── taxonomy.html    # tag / category / series listings
│   ├── categories.html  # category index
│   ├── archives.html    # archive
│   └── 404.html         # bilingual 404 page
├── partials/            # navbar / footer / post-card / pager / sidebar / toc
├── assets/              # style.css (~31KB) / main.js / search.js / covers and icons
├── package.json         # npm metadata
├── README.md            # installation, config and optional plugins
├── LICENSE              # MIT
└── screenshot.png       # homepage preview shipped with the package
```

There is no `collection.html` — this site has no custom collections; it can be added when needed.

## Four visual signatures

**Glass navigation.** `backdrop-filter: blur()` over a translucent background, with the surface becoming more opaque and picking up a shadow on scroll; on narrow screens it collapses into a drawer.

**Hero banner.** On the left a small "hi, I am" line, then the site title and description, plus two buttons (all posts, about). On the right, decorative shapes and a post count from `site.langCounts` — on `/en/` that number is the English post count automatically.

**Category chips.** A row of rounded chips under the banner, walking `site.categoriesZh` / `site.categoriesEn`, one tap to the category page.

**Cover cards.** Each card opens with a 16:9 cover; posts without a `cover` fall back to `assets/cover-default.png` (1200×630, the same image used for OG tags), so the list never shows an empty block. Card text uses `post.desc`, whose length the engine controls.

## The post page: the cover becomes the background

The header is not a white title block. The cover fills it, a gradient mask sits on top, and the title floats there together with breadcrumbs (category + publish date), reading time and tags. Body text lives in a white card, with `toc.html` on the right — `main.js` uses an `IntersectionObserver` to highlight the section currently on screen.

Below the body: the Waline comment section (`#waline` mount, posts only), related posts from the `related` plugin, and prev/next links.

## Sidebar and footer

Four widget groups: post stats (total plus per-language split), categories (per language), a tag cloud, and recent posts. Every label switches on `page.lang === 'en'`, so English pages never show Chinese strings.

The footer has a copyright line and a "Powered by xfmpress" line. The version is not hard-coded: this site's `plugins/engine-version.js` reads `node_modules/xfmpress/package.json` on every build and exposes it as `site.engine.version`. The theme shows the number only when that field exists, so the footer still works when the package is installed on another site without the plugin.

## All interactions live in 4KB

At roughly 4KB, `main.js` does eight things: light/dark toggle, reading progress bar, navigation shadow on scroll, back-to-top, mobile menu drawer, TOC scroll highlight, copy buttons on code blocks, and click-to-zoom images via an `#img-mask` overlay. No framework, loaded with `defer`, never blocking first paint.

## Where to start editing

- **Recolour** — `--ac` (the Anzhiyu blue, `#425aef`) and `--grad` at the top of `style.css`, once for light and once for dark; two lines change the whole site.
- **Add a widget** — append a `section.widget` block in `partials/sidebar.html` and reuse the existing classes.
- **Change the card** — `partials/post-card.html` is the only place a list item is rendered; home, category, tag and archive all share it.
- **Swap the fallback cover** — replace `assets/cover-default.png`, keeping it 1200×630.

One trap is worth recording: a `{% include %}` partial cannot see variables from the parent template's `for` loop, nor anything set with `set`. So `post-card.html` cannot be handed a `post`; it resolves the list itself (`page.data.pagination.posts` or `posts`), which works on both kinds of listing pages.

## What it is

It is now a formally published npm theme rather than just a private skin. Install it with `npm i -D xfmpress-theme-anziyu`, or copy the directory into your own `themes/` to keep customising it. The template syntax is identical to the official themes; to recolour this look, start with `--ac` and `--grad` at the top of `style.css`.
