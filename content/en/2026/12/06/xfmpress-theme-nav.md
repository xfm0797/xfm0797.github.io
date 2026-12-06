---
lang: en
translationKey: xfmpress-theme-nav
title: "The nav theme: turn xfmpress into a one-page link directory"
date: 2026-12-06 18:40:00
description: A built-in theme added in 0.4.24 — gradient hero, instant search, category filters, random pick, light/dark mode, a full favicon family and OG image, plus a submit page with a form and guestbook.
category: themes
tags: [xfmpress, themes]
cover: /assets/theme-nav.png
---

The official repository gained another theme today: `themes/nav`. The first four covered a blog (`default`), a documentation site (`docs`), a frosted-glass blog (`butterfly`) and this site's private skin (`anziyu`). nav goes somewhere else entirely — it turns xfmpress into a **link directory**: curated sites grouped by category, searchable the moment you open the page, with a submission form built in.

Since 0.4.24 it ships in the npm package, so `theme: 'nav'` is all you need; `examples/nav/` in the repo is a complete runnable sample.

![nav theme home page: gradient hero, instant search, category filters and link cards](/assets/theme-nav.png)

## Where the data comes from

There are four ways to feed links, resolved in this order:

1. Site config `site.links` (an array)
2. `data/nav.json` (an array)
3. The `groups` field of `data/links.json`
4. `data/links.json` (an array)

Group and link fields look like this. `icon` can be an emoji, a short string or an image URL starting with `http`; leave it out and the first letter of the name is used with an automatically generated hue:

```js
site: {
  links: [
    {
      name: 'Design inspiration',
      icon: '✿',
      description: 'Colours, references and ideas',
      links: [
        { name: 'Dribbble', url: 'https://dribbble.com/', desc: 'Designers community' },
      ],
    },
  ],
},
```

By default there are **no external requests**. For real site icons, set `site.faviconService` — `{domain}` is replaced with each link's hostname — and failures fall back to the letter icon:

```js
site: {
  faviconService: 'https://www.google.com/s2/favicons?domain={domain}&sz=64',
},
```

## Brand assets and sharing metadata

The theme bundles a complete brand kit copied to `assets/` at build time: vector and multi-size favicons (`favicon.svg` / `.ico` / 16/32/48 PNG), `apple-touch-icon.png` (180×180), and a 1200×630 default share image `og-default.png` (with an SVG source).

- `site.favicon` overrides the whole favicon set (only one `<link rel="icon">` is emitted); `site.ogImage` overrides the default share image.
- Per-page front matter `ogTitle` / `ogDescription` / `ogImage` / `ogType` overrides each field.
- Every page emits `og:title` / `og:description` / `og:image` / `og:type` / `og:site_name` / `og:url`, the Twitter Card family and a canonical URL; absolute-URL tags only appear when `site.url` is set. Set `site.url` without a trailing slash.

This logic lives in `partials/meta.html` and uses the theme's own `site.assets` path — no plugin needed.

## The submit page

The header nav, home-page CTA and footer all link to "Submit a site", which points at `/submit/` by default (change it with `site.submit.url`). The page comes from your own `content/submit.md`:

```yaml
---
title: Submit a site
layout: submit.html
type: page
comments: true
---
```

The form supports two backends, pick one: set `site.submit.action` for a third-party form service (Formspree, FormSubmit or your own endpoint); with no action but a `site.submit.email`, submitting opens the visitor's mail client addressed to that inbox. With neither configured, the form blocks submission and explains what to configure instead of silently dropping data. The page also lists what makes a site likely to be accepted.

## Guestbook and the comments plugin

Both the submit page and regular pages reserve a comments slot, enabled by installing `xfm-plugin-comments`. The plugin used to mount only on posts; since 0.4.24 it supports standalone pages too: front matter `comments: true` mounts the guestbook on a `type: page` page — exactly what turns the submit page into a guestbook. Without the plugin the theme shows a friendly hint instead of an empty block. See the [v0.4.24 changelog](/en/2026/12/06/xfmpress-v0-4-24/).

## Interactions and layouts

`assets/main.js` is plain, dependency-free JavaScript:

- The search box supports `/` to focus, `Esc` to clear, matches name / description / category and combines with the category filter; an empty state invites visitors to recommend a site when nothing matches.
- "Random pick" opens one of the currently visible cards at random.
- Light/dark mode follows the system, can be toggled manually and is stored in `localStorage` (key `xfm-theme-nav`).
- On narrow screens the nav collapses into a hamburger menu and cards go single-column; the header gains a scrolled state and a back-to-top button appears.

Four layouts:

| Layout | Purpose |
|---|---|
| `index.html` | Directory home: hero + search + grouped link cards |
| `submit.html` | Submit page: form + guestbook |
| `page.html` | Regular pages (about, notes) |
| `post.html` | Post page (optional, for announcements) |

The theme has no archive / category-index layouts, so the engine generates no empty pages and no dead links.

## How it compares

| Theme | Purpose | Home page | Best for |
|---|---|---|---|
| `default` | Blog | Hero + post cards | Personal blog, writing |
| `docs` | Docs | Three columns + grouped sidebar | Manuals, knowledge base |
| `butterfly` | Blog | Frosted glass + horizontal cover cards | Visually driven Chinese blogs |
| `nav` | Directory | Search + category link cards | Link collections, resource sites |
| `anziyu` | Blog | Glass nav + cover cards | Showcase blogs like this one |

See the [configuration guide](/en/2026/11/21/xfmpress-config/) and the [templates guide](/en/2026/11/21/xfmpress-templates/).
