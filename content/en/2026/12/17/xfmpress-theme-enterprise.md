---
lang: en
translationKey: xfmpress-theme-enterprise
title: "The enterprise theme: build a B2B product catalog with xfmpress"
date: 2026-12-17 21:55:00
description: xfmpress-theme-enterprise is an npm theme for B2B product catalogs and corporate showcases. This guide covers installation, categories, product posts, search, inquiry sidebars, archives, SEO, deployment and troubleshooting.
category: themes
tags: [xfmpress, themes, B2B, product catalog]
cover: /assets/theme-enterprise.png
---

`xfmpress-theme-enterprise` is a theme for **B2B product catalogs and corporate showcases**. Its main flow is not “read posts” but “find a product → inspect specifications → make an inquiry”: the top information bar, brand header, dropdown navigation, hero search, product categories, hot products, latest arrivals, news, product inquiry sidebar, category directory and all-products page are built around that journey.

It suits businesses with many SKUs, including test instruments, industrial equipment, laboratory supplies, enterprise services and software products. The repository's [`examples/enterprise/`](https://github.com/xfm0797/xfm/tree/main/examples/enterprise) is a complete buildable test-instrument catalog.

![enterprise theme home page: top bar, brand navigation, hero search, metrics and product categories](/assets/theme-enterprise.png)

## 1. enterprise or company?

| Theme | Primary goal | Home-page focus | Best for |
|---|---|---|---|
| `company` | Brand presentation and lead-generation landing page | Brand message, solutions, cases, demo form | Corporate sites and SaaS product pages |
| `enterprise` | Product catalog and purchasing journey | Categories, search, hot products, latest products, inquiry | B2B catalogs, instrument and equipment sites |

If your site has dozens, hundreds or more products and needs category browsing, keyword search and persistent contact details on product pages, `enterprise` is the better fit. See the [company theme guide](/en/2026/12/17/xfmpress-theme-company/) for the full alternative.

## 2. Installation

### Requirements

- Node.js 18 or newer
- xfmpress 0.4.25 or newer
- Current theme version: `xfmpress-theme-enterprise@0.4.25`

enterprise is also an **npm-only theme** and is not bundled as a fallback inside the xfmpress core package. Install the theme and search plugin:

```bash
npm i -D xfmpress@^0.4.25 xfmpress-theme-enterprise@^0.4.25 xfm-plugin-search
```

For an existing site:

```bash
npm i -D xfmpress-theme-enterprise xfm-plugin-search
```

Enable it in `xfm.config.mjs`:

```js
export default {
  site: {
    title: 'Hengke Instruments',
    description: 'Professional test instruments and laboratory equipment',
  },
  theme: 'enterprise',
  pagination: { enabled: false },
  indexes: {
    categories: { title: 'Product categories' },
    archives: { title: 'All products' },
  },
  defaults: { layout: 'post.html' },
};
```

Do not omit these settings:

- `pagination: { enabled: false }`: the home page is a landing page; this avoids `/page/N/` duplicates.
- `indexes.categories` and `indexes.archives`: the theme includes the layouts, but the engine generates these navigation targets only when the indexes are enabled.
- `defaults.layout`: products and news default to `post.html`; static pages should still declare `page.html`.

The search plugin is discovered automatically after installation. You can also declare it explicitly:

```js
export default {
  plugins: ['search'],
};
```

## 3. Structure for a new site

```bash
xfm create catalog-site --template=blog
cd catalog-site
npm i -D xfmpress@^0.4.25 xfmpress-theme-enterprise@^0.4.25 xfm-plugin-search
```

Recommended structure:

```text
catalog-site/
├── xfm.config.mjs
├── content/
│   ├── index.md
│   ├── about.md
│   ├── contact.md
│   ├── search.md
│   ├── products/
│   │   ├── viscometer.md
│   │   └── thickness-gauge.md
│   └── news/
│       └── 2026-new-catalog.md
└── package.json
```

Home page:

```yaml
---
title: Hengke Instruments
layout: index.html
type: page
---
```

Static page:

```yaml
---
title: About us
description: More than 20 years of experience in test instruments and laboratory equipment.
layout: page.html
type: page
---
```

Search page:

```yaml
---
title: Product search
description: Find products by name, model or keyword.
layout: search.html
type: page
---
```

## 4. Site configuration

enterprise configuration is concentrated under `site.*`. The following is a solid baseline for most B2B catalogs.

```js
export default {
  site: {
    title: 'Hengke Instruments',
    description: 'Test instruments and laboratory supplies for coatings, rubber, electronics and more.',
    keywords: 'test instruments,laboratory equipment,viscometer,thickness gauge,colorimeter',
    author: 'Hengke Instruments',
    lang: 'zh-CN',
    url: 'https://instruments.example.com',

    brand: {
      name: '衡科仪器',
      logoText: '衡科仪器',
      logoSub: 'HENGKE INSTRUMENTS',
      slogan: '检测仪器 · 实验设备专业供应商',
    },

    company: {
      fullName: '佛山市衡科检测仪器有限公司',
      address: '广东省佛山市顺德区大良环市北路 279 号',
      postcode: '528300',
      phone: '0757-22333012',
      mobile: '13727437137',
      fax: '0757-22333012 转 375',
      email: 'sales@hengke.example.com',
      site: 'https://instruments.example.com',
      contacts: '梁先生 / 覃先生 / 江小姐',
    },

    home: {
      heroTitle: '专业检测仪器一站式采购',
      heroSub: '涂料检测 · 橡塑检测 · 光学仪器 · 实验室通用分析仪器',
      heroDesc: '二十余年行业经验，提供检测仪器、实验设备与耗材整体配套服务。',
      searchPlaceholder: '输入产品名称，如「粘度计」「测厚仪」「色差仪」',
      categoryTitle: '产品分类',
      categoryDesc: '按应用领域快速查找所需检测仪器',
      hotTitle: '热销产品',
      hotDesc: '客户咨询与采购最多的仪器设备',
      latestTitle: '最新上架',
      latestDesc: '持续更新的产品与资讯',
      newsTitle: '新闻资讯',
    },

    hotKeywords: ['粘度计', '测厚仪', '色差仪', '试验箱', '电子天平'],
    stats: [
      { value: '1200+', label: '在售产品' },
      { value: '9', label: '产品分类' },
      { value: '20+', label: '年行业经验' },
      { value: '1000+', label: '服务客户' },
    ],

    productCategories: ['paint-detection', 'general-analysis', 'optical-experiments'],
    newsCategories: ['company-news', 'trade-news'],

    categoryNames: {
      'paint-detection': '涂料检测仪器',
      'general-analysis': '通用分析仪器',
      'optical-experiments': '光学仪器',
      'company-news': '公司新闻',
      'trade-news': '行业动态',
    },
    categoryDescs: {
      'paint-detection': '粘度计、测厚仪、色差仪、光泽度仪、硬度计等',
      'general-analysis': '天平、干燥箱、培养箱、搅拌器等实验通用设备',
      'optical-experiments': '分光光度计、比色箱、反射率仪等光学分析仪器',
      'company-news': '公司动态与公告',
      'trade-news': '行业资讯与动态',
    },
    categoryIcons: {
      'paint-detection': 'paint-detection',
      'general-analysis': 'general-analysis',
      'optical-experiments': 'optical-experiments',
      'company-news': 'company-news',
      'trade-news': 'trade-news',
    },

    hotCount: 8,
    latestCount: 8,
    aboutUrl: '/about/',
    contactUrl: '/contact/',
    searchUrl: '/search/',

    features: { search: true, lightbox: true, backToTop: true },
    footer: {
      copyrightStart: '2001',
      copyright: '版权所有',
      icp: '',
      note: '本站所售仪器均可提供技术选型与售后支持',
    },
    prefooter: {
      title: '需要选型建议或产品报价？',
      desc: '技术销售团队可为您提供仪器选型、参数对比与售后支持。',
    },
    inquiry: {
      title: '仪器选型 · 技术咨询',
      desc: '把检测需求告诉我们，工程师为您推荐合适机型。',
    },
  },

  theme: 'enterprise',
  pagination: { enabled: false },
  indexes: {
    categories: { title: '产品分类', description: '按应用领域浏览全部产品' },
    archives: { title: '全部产品' },
  },
  defaults: { layout: 'post.html' },
};
```

### Brand and company information

- `brand.name`: brand name used in the footer and accessibility labels.
- `brand.logoText` / `brand.logoSub`: navigation wordmark and secondary label.
- `brand.slogan`: hero eyebrow.
- `company.*`: shared by the top bar, footer, product inquiry sidebar and regular-page sidebar.

`company.postcode` exists in the configuration structure, but current templates mainly use it in contact content you write yourself. The top bar, footer and sidebar focus on phone, mobile, fax, email, address and contacts.

### Home-page copy and counts

`home.*` controls the hero, product categories, hot products, latest arrivals and news copy. `hotCount` and `latestCount` control product counts and both default to 8.

If `stats` is omitted, the theme uses product count, category count and default figures. When configured, your array is used directly. Four items fit the 2×2 hero metrics panel.

## 5. Categories are the backbone

enterprise categories are not merely post tags. They drive navigation, the home page, footer, category directory, product pages and search results.

### What the arrays control

- `productCategories`: categories and ordering used by the product dropdown, home-page category cards, footer product links and “More products” section.
- `newsCategories`: categories used by the news dropdown, home-page news panel and news section of the category directory.
- Category names themselves come from front-matter `category`; the engine generates term pages and counts from them.

Use English slugs for categories and map Chinese display names through `categoryNames`:

```js
productCategories: ['paint-detection', 'general-analysis'],
newsCategories: ['company-news', 'trade-news'],
categoryNames: {
  'paint-detection': '涂料检测仪器',
  'general-analysis': '通用分析仪器',
  'company-news': '公司新闻',
  'trade-news': '行业动态',
},
```

The engine generates category URLs such as `/categories/paint-detection/`. Templates use `site.categories[].url`; do not hand-write Chinese paths.

### Category icons

`categoryIcons` supports these keys:

```text
paint-detection      general-analysis      optical-experiments
climate-experiment   oil-detection         electronic-balance
rubber-testing       consumable-supplies   product
hot-product          company-news          trade-news
news
```

Missing or unknown keys fall back to the `product` grid icon. Icons are injected by `ICON_PATHS` in `assets/main.js`; no icon package is required.

## 6. Writing products and news

### Product entries

Products are posts with a `date`, so they enter `site.posts`, category pages and archives:

```yaml
---
title: NDJ-1 Rotary Viscometer
date: 2026-12-12
category: paint-detection
tags: [viscometer, coatings testing]
description: A rotary viscometer for coatings, inks, adhesives and daily chemical systems.
layout: post.html
hot: true
cover: /assets/products/ndj-1.png
---
```

Example body:

```md
## Overview

The NDJ-1 uses a synchronous motor to rotate the spindle and converts torsion through a spring into apparent viscosity. It is suitable for routine quality control of coatings, inks, adhesives and daily chemical systems.

## Specifications

| Item | Value |
| --- | --- |
| Viscosity range | 10–1×10⁵ mPa·s |
| Spindles | No. 1 / 2 / 3 / 4 |
| Speeds | 6 / 12 / 30 / 60 rpm |
| Measurement error | ±5% for Newtonian fluids |
```

Common front-matter fields:

| Field | Purpose |
|---|---|
| `date` | Adds the item to the post stream, sorting, categories and archives |
| `category` | Product category; should match a slug in `productCategories` |
| `tags` | Detail-page tags and tag term pages |
| `description` | Product-card summary and page description |
| `cover` | Product image; falls back to the category icon |
| `hot: true` | Adds the hot badge and includes the item in the home-page hot section |
| `subheading` | Subtitle below the breadcrumb title on regular pages |
| `showSidebar: true` | Shows the contact sidebar on a regular page |

If no product has `hot: true`, the hot section falls back to the latest N products.

### News entries

```yaml
---
title: 2026 test-instrument selection guide released
date: 2026-12-15
category: company-news
tags: [company news, selection guide]
description: The new guide covers nine product categories and applicable standards.
layout: post.html
---
```

A news category must appear in `newsCategories` to enter the home-page news panel and news dropdown.

### Keep static pages out of the product stream

`about.md`, `contact.md` and `search.md` should all declare `type: page`. Otherwise they may enter `site.posts` and be treated as products or news.

## 7. Search

enterprise search has three parts:

1. `xfm-plugin-search` generates `search.json` during the build.
2. `content/search.md` uses `layout: search.html`.
3. The theme script loads the index and filters it in the browser.

After installing the plugin and rebuilding, these entry points share `/search/?q=keyword`:

- Header search box
- Hero search box
- Hot keywords
- Search page

Search supports multi-word AND matching and displays up to 60 results. If the index is missing or fails to load, the search page asks the user to install `xfm-plugin-search` and rebuild instead of failing silently.

The theme also supports the original Hexo `{ posts: [...] }` index format, so migrated sites can keep using a custom index.

## 8. Pages and routes

| Page | Source | Purpose |
|---|---|---|
| `/` | `content/index.md` + `index.html` | Landing-page home |
| `/archives/` | `indexes.archives` + `archives.html` | All products |
| `/categories/` | `indexes.categories` + `categories.html` | Category directory |
| `/categories/<slug>/` | Category term + `taxonomy.html` | Products in one category |
| `/tags/<tag>/` | Tag term + `taxonomy.html` | Content with one tag |
| `/search/` | `content/search.md` + `search.html` | Product search |
| `/about/` | `content/about.md` + `page.html` | Company introduction |
| `/contact/` | `content/contact.md` + `page.html` | Contact details |

The theme also includes `collection.html` for custom collections. Most corporate catalogs do not need extra collections because products and news are already organized through the post stream, categories and archives.

## 9. Lightbox and interactions

The theme includes three switchable interactions:

```js
site: {
  features: {
    search: true,
    lightbox: true,
    backToTop: true,
  },
}
```

- `search`: search page and search script.
- `lightbox`: click content images to enlarge; supports previous/next, Esc and arrow keys.
- `backToTop`: shows a back-to-top button after scrolling.

The theme also provides a sticky header, mobile drawer navigation, dropdown submenus and responsive layouts. Use consistently proportioned landscape product images. Missing covers fall back to category icons without breaking card height.

## 10. Favicons, Open Graph and SEO

The theme includes a favicon family, a 1200×630 `og-default.png` and `cover-default.svg`. Override them with:

```js
site: {
  url: 'https://instruments.example.com',
  favicon: '/assets/favicon.svg',
  ogImage: '/assets/og.png',
  author: 'Hengke Instruments',
  keywords: 'test instruments,laboratory equipment,viscometer',
}
```

Override the sharing image for one page:

```yaml
---
title: CS-220 Precision Colorimeter
ogImage: /assets/products/cs-220-og.png
---
```

With `site.url` configured, the theme outputs canonical and `og:url` tags and converts root-relative `ogImage` paths to absolute URLs. Do not add a trailing slash to `site.url`.

## 11. Local customization

### Colors and styles

Start with `assets/style.css`. CSS variables control the brand blue, orange accent, borders, shadows and container width, making site-wide overrides straightforward.

Do not edit files inside `node_modules`; installation and upgrades will overwrite them. For long-term customization, copy the theme into your site:

```bash
cp -R node_modules/xfmpress-theme-enterprise themes/enterprise
```

Then enable the local copy:

```js
export default {
  theme: 'themes/enterprise',
};
```

### Navigation copy

The current theme hard-codes Chinese navigation labels, buttons and several notices for Chinese B2B sites. For an English site or custom section names, edit the local copy:

- `partials/header.html`: top bar and main navigation
- `partials/footer.html`: footer CTA and column titles
- `layouts/index.html`: home-page section copy
- `layouts/search.html`: search-page notices
- `assets/main.js`: search status and error messages

## 12. Build, deployment and troubleshooting

```bash
xfm dev
```

The development server watches content and installed theme packages. Build for production:

```bash
xfm build
```

Output goes to `dist/` by default. Continue using GitHub Actions, Cloudflare Pages or xfmpress deployment:

```bash
xfm deploy
```

Related guides:

- [XFMpress installation guide](/en/2026/11/21/xfmpress-install/)
- [Complete configuration guide](/en/2026/11/21/xfmpress-config/)
- [Templates and theme development](/en/2026/11/21/xfmpress-templates/)
- [XFMpress deployment guide](/en/2026/11/21/xfmpress-deploy/)

### Theme enterprise not found

Confirm xfmpress is at least 0.4.25 and run this inside the site directory:

```bash
npm i -D xfmpress-theme-enterprise
```

Restart `xfm dev` after installation.

### `/page/2/` appears on the home page

Check for `pagination: { enabled: false }`.

### “All products” or “Category directory” returns 404

Enable both indexes:

```js
indexes: {
  categories: { title: 'Product categories' },
  archives: { title: 'All products' },
}
```

### Products do not appear on the home page

Check that each product has a `date`, uses `layout: post.html` and has the correct category. The hot section prefers products marked `hot: true`; otherwise it falls back to the latest products.

### Search has no results or fails to load

Confirm `xfm-plugin-search` is installed, `content/search.md` exists and you ran `xfm build` again. Restart development mode after installing the plugin.

### Chinese category names do not appear

The category slug and display name must match. For example:

```yaml
category: paint-detection
```

requires:

```js
categoryNames: {
  'paint-detection': '涂料检测仪器',
}
```

## 13. Which sites is it for?

enterprise is especially suitable for:

- Test instruments, laboratory equipment and industrial supplies
- Components, hardware, materials and equipment suppliers
- B2B sites with large SKU catalogs
- Product showcases focused on search and inquiry conversion

If brand storytelling, solutions and lead forms matter more than the catalog, use the [company theme](/en/2026/12/17/xfmpress-theme-company/). For personal blogs or documentation, `default` and `docs` are lighter choices.
