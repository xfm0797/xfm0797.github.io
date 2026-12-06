---
lang: en
translationKey: xfmpress-plugin-comments
title: "Comments: ten providers behind one switch, with guestbooks on standalone pages"
date: 2026-11-21 14:03:00
updated: 2026-12-06 19:25:00
description: xfm-plugin-comments 0.4.18 unifies ten comment providers behind one comments.provider key, validates required fields, and enables guestbooks on standalone pages with comments: true (updated through 0.4.18)
category: plugins
tags: [xfmpress, plugin]
---

Adding comments to a static site used to mean one plugin per service. As of 0.4.16, `xfm-plugin-giscus` was renamed to `xfm-plugin-comments`, putting ten comment services behind a single `comments.provider` switch — swap providers without swapping plugins or touching templates. This very site runs it with Waline. This page is updated through **0.4.18**, whose headline addition is guestbook support on standalone pages.

## What it solves

Each of the ten providers brings its own backend and sign-in, so pick by scenario:

| provider | Backend | Sign-in | Notes |
| --- | --- | --- | --- |
| `giscus` (default) | none, GitHub Discussions | GitHub | Threads follow the site's theme toggle |
| `beaudar` | none, GitHub Discussions | GitHub | giscus-compatible fork, reachable from mainland China |
| `utterances` | none, GitHub Issues | GitHub | Lightest GitHub option, no reactions |
| `disqus` | hosted | many | Long-standing, ad-supported free tier |
| `waline` | self-host (Vercel/… + DB) | email or socials | Markdown, emoji, page views |
| `twikoo` | Tencent CloudBase / Vercel | email or socials | Popular in China, one-click deploy |
| `valine` | LeanCloud | email or socials | Lightweight, older but stable |
| `gitalk` | GitHub Issues + OAuth app | GitHub | Issues stored in your repo |
| `artalk` | self-host (Docker/binary) | email or socials | Built-in admin dashboard |
| `cusdis` | self-host or cusdis.com | email | Minimal, tiny script |

Writing `github` is treated as `giscus` (`comments` is an older alias too). Required fields are validated per provider: giscus and beaudar need `repo` and `repoId`; disqus needs `shortname`; waline needs `serverURL`; twikoo needs `envId`; valine needs `appId` and `appKey`; gitalk needs `clientID`, `clientSecret`, `repo`, `owner`, and `admin`; artalk needs `server`; cusdis needs `appId`. Unknown providers or missing fields fail loudly in the build log and leave the page untouched — a typo in `repoId` never ships a broken widget silently.

## Install and configure

```bash
npm i -D xfm-plugin-comments
```

Installing is enough: the generator auto-loads every `xfm-plugin-*` dependency in `package.json` (like Hexo), so restart `xfm dev` if it is already running. You can also declare it explicitly with `plugins: ['comments']`.

Coming from `xfm-plugin-giscus`? Drop the old package, install this one, and your existing `comments: { provider: 'giscus', … }` block keeps working unchanged.

Common options:

| Option | Default | Meaning |
| --- | --- | --- |
| `provider` | `giscus` | Choose one of the ten above |
| `title` | `评论` | Section heading; `''` hides it |
| `identifier` | `path` | What binds a thread: `path` (site-relative), `url` (absolute), `title` |
| `dev` | `false` | Also render in `xfm dev` (third-party scripts stay out of local previews by default) |

```js
// xfm.config.mjs
export default {
  comments: {
    provider: 'waline',      // one of ten, default giscus
    serverURL: 'https://waline.example.com',
    title: 'Comments',       // section heading, '' hides it
    identifier: 'path',      // path (default) | url | title
    dev: false,
  },
};
```

Provider-specific fields also live directly under `comments`; a few common ones:

```js
{ provider: 'giscus', repo, repoId, category: 'General', categoryId,
  mapping: 'pathname', theme: 'preferred_color_scheme', lang: 'zh-CN' }

{ provider: 'waline', serverURL: 'https://comments.example.com', lang: 'zh-CN',
  emoji: ['https://…/emoji/'], requiredMeta: ['nick', 'mail'], commentSorting: 'newest' }

{ provider: 'twikoo', envId: 'https://xxx.vercel.app', region: 'ap-shanghai', lang: 'zh-CN' }

{ provider: 'artalk', server: 'https://artalk.example.com', site: 'My Blog', dark: true }
```

See the package README for the full field list of every provider.

## Runtime behavior

In production builds the plugin inserts a `.comments` section just before `</article>` (falling back to `</main>`, then `</body>`), containing the heading, the mount point and the provider script. Providers that need stylesheets (Waline, Gitalk, Artalk) get their CSS added to `<head>` once, on pages that actually mount a widget. giscus and beaudar follow the site's light/dark toggle via `postMessage`; Waline switches by CSS selector, Cusdis uses `auto`.

**Mount rules** (the complete 0.4.18 semantics):

- **Post pages by default** — a page needs a `date` and must not be `type: page` or `type: index`; home, archives, tag pages and standalone pages get no widget by default
- `comments: false` in front-matter disables it for one page
- **`comments: true` explicitly enables a guestbook on a standalone page** — new in 0.4.18, letting a `type: page` page serve as a message board. The official nav directory theme uses exactly this to turn its submit page into a guestbook; see the [nav theme](/en/2026/12/06/xfmpress-theme-nav/) and the [v0.4.24 changelog](/en/2026/12/06/xfmpress-v0-4-24/)
- Put `<div data-xfm-comments></div>` in your template to choose the position yourself; the plugin then injects only the scripts

Templates can also read `site.comments` (its `provider` and `title`).

## Notes

- A real-world example: this site's Waline `serverURL: 'https://waline.xfm.qzz.io'` has no trailing slash — the Waline client builds API paths itself, and a trailing slash produces `//api/...` requests that get 308-redirected.
- With the default `identifier: 'path'`, threads bind to the site-relative URL, so changing domains keeps existing comments; switch to `url` to bind the absolute URL instead.
- Comments do not render in `xfm dev` by default; set `comments.dev: true` to change that.
- Comment UI language on English pages: the plugin's `lang` is a site-wide constant, so this site uses a local `plugins/comments-lang.js` to rewrite it from `page.lang` — Chinese and English posts each show their own interface language.
