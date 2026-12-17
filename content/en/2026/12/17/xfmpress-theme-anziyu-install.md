---
lang: en
translationKey: xfmpress-theme-anziyu-install
title: "xfmpress-theme-anziyu: installation and configuration guide"
date: 2026-12-17 10:19:00
description: Install and configure the Anzhiyu-flavoured xfmpress theme step by step, including covers, bilingual sites, comments, search, RSS, local customisation and troubleshooting.
category: themes
tags: [xfmpress, theme, installation, configuration]
cover: /assets/theme-anziyu.png
---

`xfmpress-theme-anziyu` is now available on [npm](https://www.npmjs.com/package/xfmpress-theme-anziyu), currently at **0.4.26**. This guide covers installation, common configuration, plugins, local customisation and troubleshooting. The same documentation ships with the package as `INSTALL.md`.

The theme includes glass navigation, a hero banner, cover cards, sidebar widgets, light/dark mode and a mobile drawer, styled after [hexo-theme-anzhiyu](https://github.com/anzhiyu-c/hexo-theme-anzhiyu).

## Requirements

- Node.js 18 or newer
- xfmpress 0.4.25 or newer
- An existing site, or one created with `xfm create`

```bash
node -v
npx xfm --version
```

If xfmpress is not installed yet:

```bash
npm i -D xfmpress@latest
```

## Install the theme

Run this in your site root:

```bash
npm i -D xfmpress-theme-anziyu
```

xfmpress automatically discovers `xfmpress-theme-*` dependencies in `package.json`; you do not need to declare the theme under `plugins`.

## Minimal configuration

Update `xfm.config.mjs`:

```js
export default {
  site: {
    title: 'My Blog',
    description: 'A blog built with xfmpress',
    url: 'https://example.com',
    author: 'Your Name',
    lang: 'zh-CN',
    languages: ['zh-CN'],
    favicon: '/assets/favicon.svg',
    nav: [
      { title: '首页', url: '/' },
      { title: '分类', url: '/categories/' },
      { title: '归档', url: '/archives/' },
      { title: '关于', url: '/about/' },
    ],
  },
  theme: 'anziyu',
  defaults: { layout: 'post.html' },
  pagination: { perPage: 10 },
};
```

Start the preview server:

```bash
npx xfm dev
```

Build the site:

```bash
npx xfm build
```

You can also use the full package name, `xfmpress-theme-anziyu`. Theme resolution checks:

1. A site-local directory such as `themes/anziyu`
2. Installed npm theme packages
3. The fallback copy bundled in xfmpress

Use the npm package until you need customisation. To edit templates or styles, copy the package to `themes/anziyu`; the local directory then takes priority.

## Home, about and 404 pages

### Home

`content/index.md`:

```markdown
---
title: 首页
layout: index.html
---
```

### About

`content/about.md`:

```markdown
---
title: 关于
layout: page.html
type: page
---

Write a short site introduction.
```

### 404

`content/404.md`:

```markdown
---
title: 页面走丢了
layout: 404.html
type: page
url: /404.html
nav: false
search: false
sitemap: false
rss: false
---
```

GitHub Pages serves the root `404.html` automatically. Other servers should be configured to use it for missing paths.

## Full configuration example

This configuration is for a Chinese blog with English metadata, search and Waline comments:

```js
export default {
  site: {
    title: 'My Blog',
    description: '一个使用 xfmpress 搭建的博客',
    url: 'https://example.com',
    author: 'Your Name',
    lang: 'zh-CN',
    languages: ['zh-CN', 'en'],
    favicon: '/assets/favicon.svg',
    announcement: '欢迎来到我的博客',
    i18n: {
      en: {
        description: 'A blog built with xfmpress',
      },
    },
    nav: [
      {
        title: '首页',
        url: '/',
        translations: { en: { title: 'Home', url: '/en/' } },
      },
      {
        title: '分类',
        url: '/categories/',
        translations: { en: { title: 'Categories', url: '/en/categories/' } },
      },
      {
        title: '归档',
        url: '/archives/',
        translations: { en: { title: 'Archives', url: '/en/archives/' } },
      },
      {
        title: '关于',
        url: '/about/',
        translations: { en: { title: 'About', url: '/en/about/' } },
      },
    ],
  },
  theme: 'anziyu',
  defaults: { layout: 'post.html' },
  pagination: { perPage: 10 },
  search: {
    path: '/search.json',
    maxChars: 1500,
    hint: '搜索文章…',
  },
  comments: {
    provider: 'waline',
    serverURL: 'https://your-waline-server.example.com',
    lang: 'zh-CN',
    login: 'enable',
    requiredMeta: ['nick', 'mail'],
  },
};
```

Install the matching plugins:

```bash
npm i -D xfm-plugin-search xfm-plugin-comments xfm-plugin-rss
```

Plugins load automatically after installation. Do not add a trailing slash to Waline's `serverURL`, or request paths may contain a double slash.

## Post covers

Set `cover` in front-matter:

```markdown
---
title: My Post
date: 2026-12-17 10:00:00
cover: /assets/my-cover.png
---
```

Put the image at `public/assets/my-cover.png`; it will be built to `dist/assets/my-cover.png`.

Use a 1200×630 or 16:9 landscape image. Posts without a `cover` automatically use the bundled `assets/cover-default.png`.

## Bilingual sites

Enable two languages with `site.languages` and `site.i18n`:

```js
site: {
  lang: 'zh-CN',
  languages: ['zh-CN', 'en'],
  i18n: {
    en: {
      description: 'A blog built with xfmpress',
    },
  },
},
```

Place English posts under `content/en/` and pair them with Chinese posts using the same `translationKey`:

```markdown
---
lang: en
translationKey: my-post
title: My Post
date: 2026-12-17 10:00:00
layout: post.html
---
```

The theme switches navigation, hero, sidebar, post metadata and footer labels based on `page.lang`. English meta descriptions use this priority: the page's own `description`, then `site.i18n.en.description`, then `site.description`.

## Optional plugins

### Search

```bash
npm i -D xfm-plugin-search
```

```js
search: {
  path: '/search.json',
  maxChars: 1500,
  hint: 'Search posts…',
},
```

The navigation search button appears after installation, with `Ctrl+K` / `⌘+K` support.

### Comments

```bash
npm i -D xfm-plugin-comments
```

The post template already provides a `#waline` mount. Waline configuration:

```js
comments: {
  provider: 'waline',
  serverURL: 'https://your-waline-server.example.com',
  lang: 'zh-CN',
},
```

Other providers include giscus, twikoo and artalk. Refer to the plugin README for their fields.

### Related posts

```bash
npm i -D xfm-plugin-related
```

The theme renders related posts when `page.data.related` contains data.

### RSS

```bash
npm i -D xfm-plugin-rss
```

The default output is `/feed.xml`, and the footer already links to it.

## Local customisation

Copy the theme first:

```bash
cp -R node_modules/xfmpress-theme-anziyu themes/anziyu
```

Windows PowerShell:

```powershell
Copy-Item -Recurse node_modules/xfmpress-theme-anziyu themes/anziyu
```

Keep the configuration unchanged:

```js
theme: 'anziyu',
```

Common files to edit:

| Goal | File |
| --- | --- |
| Accent colour, gradients, light/dark variables | `assets/style.css` |
| Navigation | `partials/navbar.html` |
| Home hero and post stream | `layouts/index.html` |
| Post page | `layouts/post.html` |
| Sidebar widgets | `partials/sidebar.html` |
| Post cards | `partials/post-card.html` |
| Footer | `partials/footer.html` |
| Client-side interactions | `assets/main.js` |
| Fallback cover | `assets/cover-default.png` |

Run `npx xfm dev` to preview changes.

## Upgrade

Upgrade the npm package:

```bash
npm i -D xfmpress-theme-anziyu@latest
```

If you use a local customised directory, npm upgrades will not overwrite `themes/anziyu`. Compare upstream changes and merge them manually.

## Troubleshooting

### Theme not found

Make sure xfmpress is at least 0.4.25:

```bash
npx xfm --version
npm ls xfmpress-theme-anziyu
```

If you configure `themes/xfmpress-theme-anziyu`, the resolver treats it as a local path. With the npm package, use `anziyu` or the full package name.

### No posts on the home page

Make sure posts use `layout: post.html`, or configure `defaults: { layout: 'post.html' }`. Also check that dates are not in the future and posts are not marked `draft: true`.

### Search button is missing

Install `xfm-plugin-search`, confirm that `search.json` exists in the build output, and restart `xfm dev`.

### Comments are missing

Install `xfm-plugin-comments`, check the `comments` configuration, verify the Waline server URL, and remove any trailing slash.

### Subpath deployment

Category, archive, about and RSS links in the theme use root paths. For a subpath such as `/blog/`, update the hard-coded links in the templates or deploy at the domain root.

## License

MIT © xfm0797
