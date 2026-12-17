---
lang: en
translationKey: xfmpress-theme-company
title: "The company theme: build a corporate site with xfmpress"
date: 2026-12-17 20:30:00
description: xfmpress-theme-company is an npm theme for corporate websites and product landing pages. This guide covers installation, minimal setup, home-page data, product and case collections, lead forms, SEO, deployment and troubleshooting.
category: themes
tags: [xfmpress, themes, corporate website]
cover: /assets/theme-company.png
---

`xfmpress-theme-company` is a rare **corporate product showcase theme** in the official xfmpress theme family. Instead of turning posts into a card feed, it splits the home page into a hero, customer trust bar, product matrix, capabilities, metrics, solutions, case studies, news and a final call to action. It suits company websites, SaaS product pages, solution pages and campaign landing pages.

The theme uses a deep-blue gradient, generous whitespace, fine borders and restrained shadows. Its styles and interactions are handwritten, with no external fonts, CDNs or runtime frameworks. The repository's [`examples/company/`](https://github.com/xfm0797/xfm/tree/main/examples/company) is a complete buildable sample.

![company theme home page: deep-blue hero, product entry points and customer bar](/assets/theme-company.png)

## 1. Installation

### Requirements

- Node.js 18 or newer
- xfmpress 0.4.25 or newer
- Current theme version: `xfmpress-theme-company@0.4.25`

company is the **first npm-only theme**. It is not bundled as a fallback inside the xfmpress core package, so production sites must install it separately.

```bash
npm i -D xfmpress@^0.4.25 xfmpress-theme-company@^0.4.25
```

For an existing xfmpress site, install only the theme:

```bash
npm i -D xfmpress-theme-company
```

Then enable it in `xfm.config.mjs`:

```js
export default {
  site: {
    title: 'Lantu Technology',
    description: 'An intelligent data platform for enterprise workloads',
  },
  theme: 'company',
  pagination: { enabled: false },
};
```

Two details matter here:

1. Use the short name `company`; the engine resolves it to `xfmpress-theme-company`.
2. The corporate home page is a landing page, not a post feed, so disable `pagination`. Otherwise the engine may generate `/page/2/` and repeat the entire home page.

Theme resolution follows this order: **site-local directory → npm theme package → bundled fallback theme**. Inside the repository, `theme: 'company'` resolves directly to `themes/company/`; `theme: 'themes/company'` explicitly points to that copy as well. Use the npm package for production.

## 2. Minimal structure for a new site

Skip this section if you already have a site. Create a project and install the theme:

```bash
xfm create company-site --template=blog
cd company-site
npm i -D xfmpress@^0.4.25 xfmpress-theme-company@^0.4.25
```

A recommended content structure looks like this:

```text
company-site/
├── xfm.config.mjs
├── content/
│   ├── index.md                 # Home page; must use index.html
│   ├── about.md                 # About page
│   ├── contact.md               # Contact / demo request
│   ├── products/
│   │   ├── cloud.md
│   │   └── analytics.md
│   ├── cases/
│   │   └── manufacturing.md
│   └── news/
│       └── 2026-product-release.md
├── data/
│   └── products.json            # Optional: move the product matrix to JSON
└── package.json
```

Home-page front matter:

```yaml
---
title: Lantu Technology
layout: index.html
type: page
---
```

Regular page:

```yaml
---
title: About us
description: Reliable and controllable data infrastructure for every enterprise.
layout: page.html
type: page
eyebrow: About Lantu
---
```

Contact page:

```yaml
---
title: Contact us
description: Book a product demo or discuss your business requirements.
layout: contact.html
type: page
eyebrow: Contact us
---
```

If most pages use `page.html`, set it as the default layout:

```js
export default {
  defaults: { layout: 'page.html' },
};
```

## 3. A configuration you can adapt

The following configuration suits most corporate sites. Replace the title, domain, navigation, products, cases and contact details with your own.

```js
export default {
  site: {
    title: 'Lantu Technology',
    description: 'Reliable and controllable data infrastructure for every enterprise.',
    slogan: 'Enterprise data platform',
    lang: 'en',
    url: 'https://company.example.com', // No trailing slash
    brandTag: 'Enterprise services',
    copyright: '© Lantu Technology Co., Ltd.',

    nav: [
      { title: 'Home', url: '/' },
      { title: 'Products', url: '/products/' },
      { title: 'Case studies', url: '/cases/' },
      { title: 'About', url: '/about/' },
      { title: 'Contact', url: '/contact/' },
    ],
    footerLinks: [
      { title: 'Company', url: '/about/' },
      { title: 'Case studies', url: '/cases/' },
      { title: 'Contact', url: '/contact/' },
    ],

    hero: {
      eyebrow: 'Enterprise products and services',
      title: 'Turn complex data into predictable growth',
      description: 'One platform covering ingestion, governance, analytics and application delivery.',
      primary: { text: 'Book a demo', url: '/contact/' },
      secondary: { text: 'Explore products', url: '/products/' },
      note: 'Private deployment · 7×24 technical support',
    },

    productsTitle: 'Built for every stage of your business',
    productsDesc: 'A modular product portfolio covering the entire data lifecycle.',
    featuresTitle: 'Stable, controlled and sustainable',
    casesTitle: 'Creating value with the platform',
    newsTitle: 'Latest product and company news',
    trustLabel: 'Trusted by 1,200+ enterprises',

    cta: {
      eyebrow: 'Next step',
      title: 'Tell us about your business and get a practical plan',
      description: 'Leave your requirements and a product consultant will contact you within one business day.',
      buttonText: 'Book a demo',
      url: '/contact/',
    },

    contact: {
      phone: '400-800-1234',
      email: 'hello@example.com',
      address: '88 Keyuan Road, Pudong, Shanghai',
      hours: 'Weekdays 09:00–18:00',
      formTitle: 'Book a product demo',
      formDesc: 'Fill in the form and we will get back to you shortly.',
      submitText: 'Send request',
    },
  },

  theme: 'company',
  pagination: { enabled: false },
  indexes: {
    categories: { enabled: false },
    archives: { enabled: false },
  },
  collections: {
    products: {
      title: 'Products',
      description: 'A modular portfolio covering the data lifecycle',
      dir: 'products',
      perPage: 9,
    },
    cases: {
      title: 'Case studies',
      description: 'Real practices from different industries',
      dir: 'cases',
      perPage: 9,
    },
  },
  defaults: { layout: 'page.html' },
};
```

### Why navigation should point to real pages

company does not provide `categories.html` or `archives.html`, so the sample disables category and archive indexes. It does provide `taxonomy.html` for category, tag and series term pages. As soon as a news post uses `category`, `tags` or `series`, that layout is required; otherwise the build fails because the layout is missing.

## 4. Filling the home-page data

Every home-page section can be driven by site configuration or `data/*.json`. The priority is:

```text
site.<field> → data/<field>.json
```

Product data supports one additional common format:

```text
site.products → items in data/products.json → data/products.json array
```

Unconfigured sections hide automatically instead of leaving empty headings. News is the exception: it reads the latest three posts from the default post stream.

### Hero

```js
site: {
  title: 'Lantu Technology',
  description: 'Default description',
  hero: {
    eyebrow: 'Enterprise products and services',
    title: 'Turn complex data into predictable growth',
    description: 'Overrides site.description for the hero.',
    primary: { text: 'Book a demo', url: '/contact/' },
    secondary: { text: 'Explore products', url: '/products/' },
    note: 'Level 3 protection · Private deployment',
  },
}
```

Without `hero.title`, the theme uses `site.title`. Without `hero.description`, it uses `site.description`.

### Product matrix

```js
site: {
  products: [
    {
      name: 'Lantu Cloud',
      tagline: 'Unified data foundation',
      icon: '▦',
      badge: 'Flagship',
      desc: 'A unified foundation for data ingestion, storage and compute.',
      url: '/products/lantu-cloud/',
      features: ['Real-time ingestion', 'Elastic compute', 'Fine-grained access'],
    },
  ],
}
```

Three or six products work best with the three-column desktop layout. You can also use `data/products.json`:

```json
{
  "items": [
    {
      "name": "Lantu Cloud",
      "tagline": "Unified data foundation",
      "icon": "▦",
      "desc": "A unified foundation for data ingestion, storage and compute.",
      "url": "/products/lantu-cloud/",
      "features": ["Real-time ingestion", "Elastic compute"]
    }
  ]
}
```

Each product URL should point to a matching detail page under `content/products/`.

### Capabilities and metrics

```js
site: {
  features: [
    { icon: '◈', title: 'Reliable', desc: 'Multi-zone disaster recovery with 99.99% availability.' },
    { icon: '◇', title: 'Secure', desc: 'Full audit trails and row/column-level access control.' },
    { icon: '↗', title: 'Elastic', desc: 'Scale from pilot to group-wide deployment without redesign.' },
    { icon: '☷', title: 'Open', desc: 'Standard APIs and integrations with your existing ecosystem.' },
  ],
  stats: [
    { value: '1200', suffix: '+', label: 'Enterprise customers', desc: 'Across 60+ industries' },
    { value: '99.99', suffix: '%', label: 'Availability', desc: 'Multi-zone disaster recovery' },
    { value: '30', suffix: 'PB', label: 'Data processed daily', desc: 'Streaming and batch in one' },
    { value: '42', suffix: '%', label: 'Lower operating cost', desc: 'Measured across customers' },
  ],
}
```

Use strings for `stats.value`; the template renders them directly. Browsers with `IntersectionObserver` animate the numbers when the metrics enter the viewport. Other browsers show the final values immediately.

### Customers, solutions and cases

```js
site: {
  clients: ['Huachen Group', 'Farsea Logistics', 'Qiming Finance'],
  solutions: [
    { title: 'Group data platform', desc: 'Connect business systems and establish unified metrics.' },
    { title: 'Real-time analytics', desc: 'Keep decisions in sync with second-level data freshness.' },
  ],
  cases: [
    {
      tag: 'Manufacturing',
      metric: '42%',
      metricLabel: 'lower operating cost',
      title: 'Data integration for a large manufacturing group',
      desc: 'Unified data definitions across 17 systems and reduced reports from days to minutes.',
      client: 'Huachen Group',
      url: '/cases/manufacturing/',
    },
  ],
}
```

`clients` accepts either an array of strings or an array of `{ name: 'Customer name' }` objects. A case URL is optional; without it, the card displays only the summary and no detail link.

### Section labels and copy

Each section supports separate copy overrides:

```js
site: {
  productsLabel: 'Product matrix',
  productsTitle: 'Built for every stage of your business',
  productsDesc: 'A modular portfolio for every growth stage.',
  featuresLabel: 'Capabilities',
  featuresTitle: 'Stable, controlled and sustainable',
  solutionsTitle: 'Designed for real business scenarios',
  casesTitle: 'Creating value with the platform',
  newsTitle: 'Latest product and company news',
}
```

## 5. Product, case and news collections

The theme provides `collection.html`, but the engine generates collection pages only after you declare them:

```js
collections: {
  products: {
    title: 'Products',
    description: 'A modular product portfolio',
    dir: 'products',
    perPage: 9,
  },
  cases: {
    title: 'Case studies',
    description: 'Real practices from different industries',
    dir: 'cases',
    perPage: 9,
  },
  news: {
    title: 'News',
    dir: 'news',
    perPage: 9,
  },
}
```

`dir` maps to a subdirectory under `content/`. This configuration generates:

- `/products/`
- `/cases/`
- `/news/`

Product detail pages use the regular page layout:

```yaml
---
title: Lantu Cloud
description: A unified foundation for data ingestion, storage and compute.
layout: page.html
type: page
eyebrow: Products
---

## Overview

Describe the product, core capabilities, deployment options and use cases here.
```

News posts use `post.html`:

```yaml
---
title: Lantu Cloud 3.0 is now available
description: A new resource pool shared by batch and streaming workloads.
date: 2026-12-08
category: Product release
layout: post.html
---

Write the news content here.
```

The home-page news section automatically shows the latest three posts. Set `site.newsUrl` for the “All news” link:

```js
site: {
  newsUrl: '/news/',
}
```

## 6. Demo request form

`contact.html` includes a form with name, company, email, phone and message fields. It supports two backends.

### Option 1: third-party form service

```js
site: {
  contact: {
    action: 'https://formspree.io/f/your-id',
    email: 'hello@example.com',
  },
}
```

When `action` is configured, the form submits to that URL with POST. You can use Formspree, FormSubmit or your own endpoint. For production, add rate limiting, CAPTCHA or spam filtering on the receiving service.

### Option 2: email-client fallback

Leave `action` unset and configure an email address:

```js
site: {
  contact: {
    email: 'hello@example.com',
  },
}
```

Submitting opens the visitor's default email client with a generated subject and message body.

### Neither option configured

The theme blocks submission and displays “No form service or contact email has been configured yet” below the form. Data is never silently discarded. The contact page body appears below the contact details on the left, which is useful for demo flow, service hours or contact notes.

## 7. Favicons, sharing images and SEO

The theme includes brand assets copied to the site's `assets/` directory during the build:

- `favicon.svg` / `favicon.ico`
- `favicon-16.png` / `favicon-32.png` / `favicon-48.png`
- `apple-touch-icon.png`
- `og-default.png` (1200×630)
- `cover-default.svg` (default cover placeholder for posts and cases)

Override the default icon and sharing image:

```js
site: {
  url: 'https://company.example.com',
  favicon: '/assets/my-favicon.svg',
  ogImage: '/assets/my-og.png',
  twitter: '@yourcompany',
}
```

Individual pages can override sharing metadata:

```yaml
---
title: Lantu Cloud 3.0 is now available
description: A new data foundation combining streaming and batch processing.
ogTitle: Lantu Cloud 3.0: streaming and batch in one
ogDescription: One resource pool, field-level lineage and finer access control.
ogImage: /assets/news/lantu-cloud-3.png
ogType: article
---
```

The theme outputs Open Graph, Twitter Card and canonical tags. Absolute-URL tags appear only when `site.url` is configured. Use a domain without a trailing slash.

## 8. Local preview and deployment

```bash
xfm dev
```

The development server watches `content/`, `themes/`, `plugins/` and installed `xfmpress-theme-*` packages. Changes to theme templates, styles or scripts trigger a rebuild and browser refresh.

Build for production:

```bash
xfm build
```

Output goes to `dist/` by default. Use xfmpress deployment support or your existing GitHub Actions and Cloudflare Pages workflow:

```bash
xfm deploy
```

Read more:

- [XFMpress installation guide](/en/2026/11/21/xfmpress-install/)
- [Complete configuration guide](/en/2026/11/21/xfmpress-config/)
- [Templates and theme development](/en/2026/11/21/xfmpress-templates/)
- [xfm deploy: build and publish in one command](/en/2026/11/29/xfmpress-deploy-command/)
- [XFMpress deployment guide](/en/2026/11/21/xfmpress-deploy/)

## 9. Customization and troubleshooting

### Changing colors and fonts

Start with the theme's `assets/style.css`. CSS variables centralize colors, radii, shadows and container widths, making them suitable for site-wide overrides in a local copy. Do not edit `node_modules` directly: installation or upgrades will overwrite your changes.

For deeper customization, copy the theme into your site:

```bash
cp -R node_modules/xfmpress-theme-company themes/company
```

Then enable the local copy:

```js
export default {
  theme: 'themes/company',
};
```

### “Theme company not found”

Check the following:

1. xfmpress is at least version 0.4.25.
2. `npm i -D xfmpress-theme-company` completed successfully.
3. You ran the install inside the site directory, not its parent.
4. You restarted `xfm dev` after installation.

Confirm the package explicitly:

```bash
npm ls xfmpress-theme-company
```

### `/page/2/` appears on the home page

Make sure this is present:

```js
pagination: { enabled: false }
```

company's home page is a landing page and does not use pagination.

### Product or case index is missing

Confirm that:

- `collections.products` or `collections.cases` is configured.
- `dir` matches the directory name under `content/`.
- The directory contains Markdown pages.

### Build fails after adding a news category

company needs `taxonomy.html` to render category, tag and series pages. A complete theme package includes it; if you copied the theme, confirm that `layouts/taxonomy.html` still exists.

### Form submission does nothing

Configure at least one of `site.contact.action` and `site.contact.email`. When both are empty, the theme shows a notice and blocks submission.

### Sharing image remains a relative URL

Social platforms usually require absolute URLs. Configure the real `site.url` and make sure `site.ogImage` or the page-level `ogImage` points to a publicly accessible static asset.

## 10. Which sites is it for?

company is a good fit for:

- Corporate and brand websites
- SaaS, API and cloud-service landing pages
- Industry solution and case-study sites
- Product sites that need demo requests and lead collection

For long-form blogs, documentation sidebars or link directories, `default`, `docs`, `butterfly` and `nav` are better choices. See the [nav theme guide](/en/2026/12/06/xfmpress-theme-nav/) for a comparison and the [complete configuration guide](/en/2026/11/21/xfmpress-config/) for the underlying configuration mechanism.
