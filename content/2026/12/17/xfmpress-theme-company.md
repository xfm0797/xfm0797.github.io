---
lang: zh-CN
translationKey: xfmpress-theme-company
title: company 主题安装与配置：用 xfmpress 做企业官网
date: 2026-12-17 20:30:00
description: xfmpress-theme-company 是面向企业官网与产品落地页的 npm 主题。本文从安装、最小配置、首页数据、产品与案例集合、预约表单一直讲到 SEO、部署和常见问题。
category: 主题模板
tags: [xfmpress, 主题, 企业官网]
cover: /assets/theme-company.png
---

`xfmpress-theme-company` 是 xfmpress 官方主题中少见的**企业产品展示主题**。它不是把文章铺成卡片流，而是把首页拆成 Hero、客户信任栏、产品矩阵、核心能力、数据指标、解决方案、客户案例、新闻动态和行动号召，适合公司官网、SaaS 产品页、解决方案页和业务落地页。

主题采用深蓝渐变、大留白、细边框与克制阴影，所有样式和交互均为手写，零外部字体、零 CDN、零运行时框架。仓库里的 [`examples/company/`](https://github.com/xfm0797/xfm/tree/main/examples/company) 是一份完整可构建的示例。

![company 主题首页：深蓝 Hero、产品矩阵入口与企业客户栏](/assets/theme-company.png)

## 1. 安装

### 版本要求

- Node.js 18 或更高版本
- xfmpress 0.4.25 或更高版本
- 主题当前版本：`xfmpress-theme-company@0.4.25`

company 是**首个 npm-only 主题**：它没有作为副本打进 xfmpress 内核包，正式站点必须单独安装。

```bash
npm i -D xfmpress@^0.4.25 xfmpress-theme-company@^0.4.25
```

如果站点已经使用 xfmpress，只装主题即可：

```bash
npm i -D xfmpress-theme-company
```

然后在 `xfm.config.mjs` 中启用：

```js
export default {
  site: {
    title: '澜图科技',
    description: '面向企业级业务的智能数据平台',
  },
  theme: 'company',
  pagination: { enabled: false },
};
```

这里有两个关键点：

1. `theme` 写短名 `company`，引擎会解析为 `xfmpress-theme-company`。
2. 企业站首页是落地页，不是文章流，必须关闭 `pagination`。否则引擎可能生成 `/page/2/`，并重复渲染整个首页。

主题解析顺序是：**站点本地目录 → npm 主题包 → 内核内置主题**。因此在仓库内开发时，`theme: 'company'` 会直接找到 `themes/company/`；`theme: 'themes/company'` 也可以显式指向仓库副本。正式发布请使用 npm 包方式。

## 2. 从零建站的最小结构

已有站点可以跳过这一步。新站点先创建项目，再安装主题：

```bash
xfm create company-site --template=blog
cd company-site
npm i -D xfmpress@^0.4.25 xfmpress-theme-company@^0.4.25
```

建议的内容目录如下：

```text
company-site/
├── xfm.config.mjs
├── content/
│   ├── index.md                 # 首页，必须使用 index.html
│   ├── about.md                 # 关于我们
│   ├── contact.md               # 联系 / 预约演示
│   ├── products/
│   │   ├── cloud.md
│   │   └── analytics.md
│   ├── cases/
│   │   └── manufacturing.md
│   └── news/
│       └── 2026-product-release.md
├── data/
│   └── products.json            # 可选：把产品矩阵移到 JSON
└── package.json
```

首页 front-matter：

```yaml
---
title: 澜图科技
layout: index.html
type: page
---
```

普通页面：

```yaml
---
title: 关于我们
description: 我们让每一家企业都能用上可靠、可控的数据基础设施。
layout: page.html
type: page
eyebrow: 关于澜图
---
```

联系页：

```yaml
---
title: 联系我们
description: 预约一次产品演示，或与我们讨论业务方案。
layout: contact.html
type: page
eyebrow: 联系我们
---
```

如果大部分页面都使用 `page.html`，也可以在配置里设置默认布局：

```js
export default {
  defaults: { layout: 'page.html' },
};
```

## 3. 一份可直接改的配置

下面是一份适合大多数企业站点的配置。把标题、域名、导航、产品、案例和联系方式替换成自己的信息即可。

```js
export default {
  site: {
    title: '澜图科技',
    description: '让每一家企业都能用上可靠、可控的数据基础设施。',
    slogan: '企业级数据平台',
    lang: 'zh-CN',
    url: 'https://company.example.com', // 结尾不要加斜杠
    brandTag: '企业服务',
    copyright: '© 澜图科技有限公司',

    nav: [
      { title: '首页', url: '/' },
      { title: '产品中心', url: '/products/' },
      { title: '客户案例', url: '/cases/' },
      { title: '关于我们', url: '/about/' },
      { title: '联系我们', url: '/contact/' },
    ],
    footerLinks: [
      { title: '公司简介', url: '/about/' },
      { title: '客户案例', url: '/cases/' },
      { title: '联系我们', url: '/contact/' },
    ],

    hero: {
      eyebrow: '企业级产品与服务',
      title: '把复杂的数据，变成确定的增长',
      description: '一体化数据平台，覆盖采集、治理、分析与应用的完整链路。',
      primary: { text: '预约演示', url: '/contact/' },
      secondary: { text: '查看产品', url: '/products/' },
      note: '支持私有化部署 · 7×24 技术支持',
    },

    productsTitle: '为不同规模的业务而构建',
    productsDesc: '模块化产品组合覆盖数据生命周期的每一环。',
    featuresTitle: '稳定、可控、可持续',
    casesTitle: '他们正在用它创造价值',
    newsTitle: '产品与公司的近期进展',
    trustLabel: '已服务 1200+ 企业客户',

    cta: {
      eyebrow: '下一步',
      title: '聊聊你的业务，我们给出可落地的方案',
      description: '留下需求，产品顾问将在一个工作日内与你联系。',
      buttonText: '预约演示',
      url: '/contact/',
    },

    contact: {
      phone: '400-800-1234',
      email: 'hello@example.com',
      address: '上海市浦东新区科苑路 88 号',
      hours: '工作日 09:00–18:00',
      formTitle: '预约产品演示',
      formDesc: '填写以下信息，我们会尽快与你取得联系。',
      submitText: '提交需求',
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
      title: '产品中心',
      description: '模块化产品组合，覆盖数据生命周期的每一环',
      dir: 'products',
      perPage: 9,
    },
    cases: {
      title: '客户案例',
      description: '来自不同行业的真实实践',
      dir: 'cases',
      perPage: 9,
    },
  },
  defaults: { layout: 'page.html' },
};
```

### 导航为什么建议只指向真实页面

company 没有 `categories.html` 和 `archives.html` 布局，因此示例关闭了分类索引与归档索引。它提供了 `taxonomy.html`，用于渲染分类、标签和系列词条页；只要新闻写了 `category`、`tags` 或 `series`，就需要这个布局，否则构建会因缺少布局而失败。

## 4. 首页数据怎么填

首页所有区块都可以由站点配置或 `data/*.json` 驱动。优先级是：

```text
site.<字段> → data/<字段>.json
```

产品数据还多支持一种常见格式：

```text
site.products → data/products.json 的 items 字段 → data/products.json 数组
```

没有配置的区块会自动隐藏，不会留下空标题。新闻区块例外：它自动读取默认文章流的最新 3 篇文章。

### Hero

```js
site: {
  title: '澜图科技',
  description: '默认描述',
  hero: {
    eyebrow: '企业级产品与服务',
    title: '把复杂的数据，变成确定的增长',
    description: '这里会覆盖 site.description 作为 Hero 描述。',
    primary: { text: '预约演示', url: '/contact/' },
    secondary: { text: '查看产品', url: '/products/' },
    note: '已通过等保三级 · 支持私有化部署',
  },
}
```

不写 `hero.title` 时使用 `site.title`，不写 `hero.description` 时使用 `site.description`。

### 产品矩阵

```js
site: {
  products: [
    {
      name: '澜图云',
      tagline: '一体化数据底座',
      icon: '▦',
      badge: '旗舰',
      desc: '统一的数据接入、存储与计算底座。',
      url: '/products/lantu-cloud/',
      features: ['多源实时接入', '弹性算力调度', '细粒度权限'],
    },
  ],
}
```

建议放 3 个或 6 个产品，桌面端三列布局最整齐。也可以使用 `data/products.json`：

```json
{
  "items": [
    {
      "name": "澜图云",
      "tagline": "一体化数据底座",
      "icon": "▦",
      "desc": "统一的数据接入、存储与计算底座。",
      "url": "/products/lantu-cloud/",
      "features": ["多源实时接入", "弹性算力调度"]
    }
  ]
}
```

产品卡片的 `url` 建议指向 `content/products/` 下对应的详情页。

### 核心能力与数据指标

```js
site: {
  features: [
    { icon: '◈', title: '稳定可靠', desc: '多可用区容灾，服务可用性 99.99%。' },
    { icon: '◇', title: '安全合规', desc: '全链路审计与行列级权限控制。' },
    { icon: '↗', title: '弹性扩展', desc: '从试点到集团级规模，无需重构。' },
    { icon: '☷', title: '开放集成', desc: '标准 API 与主流生态无缝对接。' },
  ],
  stats: [
    { value: '1200', suffix: '+', label: '企业客户', desc: '覆盖 60+ 细分行业' },
    { value: '99.99', suffix: '%', label: '服务可用性', desc: '多可用区容灾' },
    { value: '30', suffix: 'PB', label: '日均处理数据量', desc: '实时与离线一体' },
    { value: '42', suffix: '%', label: '平均运维成本下降', desc: '来自客户实测' },
  ],
}
```

`stats.value` 使用字符串即可，模板会输出原值；支持 `IntersectionObserver` 的浏览器会在指标进入视口时播放递增动画，不支持时直接显示最终数字。

### 客户、解决方案与案例

```js
site: {
  clients: ['华辰集团', '远海物流', '启明金融'],
  solutions: [
    { title: '集团数据中台', desc: '打通多业务系统，建立统一指标与资产目录。' },
    { title: '实时经营分析', desc: '秒级数据新鲜度，让决策跟上业务变化。' },
  ],
  cases: [
    {
      tag: '制造',
      metric: '42%',
      metricLabel: '运维成本下降',
      title: '某大型制造集团的数据整合',
      desc: '统一 17 套业务系统的数据口径，报表产出从天级缩短到分钟级。',
      client: '华辰集团',
      url: '/cases/manufacturing/',
    },
  ],
}
```

`clients` 既可以是字符串数组，也可以是 `{ name: '客户名称' }` 数组。案例卡片的 `url` 可省略；省略后只展示摘要，不出现详情入口。

### 区块标题与描述

每个区块都支持单独覆盖文案：

```js
site: {
  productsLabel: '产品矩阵',
  productsTitle: '为不同规模的业务而构建',
  productsDesc: '从启动到规模化，模块化产品组合覆盖每一个阶段。',
  featuresLabel: '核心能力',
  featuresTitle: '稳定、可控、可持续',
  solutionsTitle: '贴合真实业务场景',
  casesTitle: '他们正在用它创造价值',
  newsTitle: '产品与公司的近期进展',
}
```

## 5. 产品中心、案例中心与新闻集合

主题提供 `collection.html`，但引擎只有在配置中声明集合后才会生成对应列表页：

```js
collections: {
  products: {
    title: '产品中心',
    description: '模块化产品组合',
    dir: 'products',
    perPage: 9,
  },
  cases: {
    title: '客户案例',
    description: '来自不同行业的真实实践',
    dir: 'cases',
    perPage: 9,
  },
  news: {
    title: '新闻动态',
    dir: 'news',
    perPage: 9,
  },
}
```

`dir` 对应 `content/` 下的子目录。以上配置会生成：

- `/products/`
- `/cases/`
- `/news/`

产品详情页使用普通页面布局：

```yaml
---
title: 澜图云
description: 统一的数据接入、存储与计算底座。
layout: page.html
type: page
eyebrow: 产品中心
---

## 产品概述

这里写产品介绍、核心能力、部署方式或适用场景。
```

新闻文章使用 `post.html`：

```yaml
---
title: 澜图云 3.0 正式发布
description: 新版统一批处理与实时任务的资源池。
date: 2026-12-08
category: 产品发布
layout: post.html
---

这里写新闻正文。
```

首页的「新闻动态」会自动取最新 3 篇文章。`site.newsUrl` 用来配置「全部动态」入口：

```js
site: {
  newsUrl: '/news/',
}
```

## 6. 预约演示表单

`contact.html` 自带姓名、公司、邮箱、电话和需求描述表单，支持两种后端。

### 方式一：第三方表单服务

```js
site: {
  contact: {
    action: 'https://formspree.io/f/your-id',
    email: 'hello@example.com',
  },
}
```

配置 `action` 后，表单会以 POST 方式提交到该地址。可以使用 Formspree、FormSubmit 或你自己的接口。生产环境建议在表单服务端增加限流、验证码或垃圾信息过滤。

### 方式二：邮件客户端回退

不配置 `action`，但配置邮箱：

```js
site: {
  contact: {
    email: 'hello@example.com',
  },
}
```

提交时会打开访客默认的邮件客户端，并自动生成邮件主题与正文。

### 两种都不配置

主题会阻止提交，并在表单下方提示“尚未配置表单服务或联系邮箱”，不会静默丢弃数据。contact 页正文会显示在左侧联系方式下方，适合写演示流程、服务时间或联系说明。

## 7. Favicon、分享图与 SEO

主题内置一套品牌资源，构建时会复制到站点 `assets/`：

- `favicon.svg` / `favicon.ico`
- `favicon-16.png` / `favicon-32.png` / `favicon-48.png`
- `apple-touch-icon.png`
- `og-default.png`（1200×630）
- `cover-default.svg`（文章与案例默认封面占位）

覆盖默认图标和分享图：

```js
site: {
  url: 'https://company.example.com',
  favicon: '/assets/my-favicon.svg',
  ogImage: '/assets/my-og.png',
  twitter: '@yourcompany',
}
```

单页可以覆盖分享信息：

```yaml
---
title: 澜图云 3.0 正式发布
description: 实时与离线一体的新一代数据底座。
ogTitle: 澜图云 3.0：实时与离线一体
ogDescription: 统一资源池、字段级血缘与更细的权限控制。
ogImage: /assets/news/lantu-cloud-3.png
ogType: article
---
```

主题会输出 Open Graph、Twitter Card 和 canonical。只有配置了 `site.url` 才会输出绝对地址相关标签；`site.url` 应为不带结尾斜杠的域名。

## 8. 本地预览与部署

```bash
xfm dev
```

开发服务器会监听 `content/`、`themes/`、`plugins/` 以及已安装的 `xfmpress-theme-*` 包。修改主题模板、样式或脚本后会自动重建并刷新浏览器。

正式构建：

```bash
xfm build
```

产物默认在 `dist/`。可以使用 xfmpress 自带的部署能力，也可以接入 GitHub Actions、Cloudflare Pages 等现有流程：

```bash
xfm deploy
```

完整说明见：

- [XFMpress 安装教程](/2026/11/21/xfmpress-install/)
- [配置文件完全指南](/2026/11/21/xfmpress-config/)
- [模板与主题开发](/2026/11/21/xfmpress-templates/)
- [xfm deploy：一条命令完成构建与部署](/2026/11/29/xfmpress-deploy-command/)
- [XFMpress 部署教程](/2026/11/21/xfmpress-deploy/)

## 9. 自定义与常见问题

### 想改颜色和字体

先阅读主题的 `assets/style.css`。它使用 CSS 变量集中管理颜色、圆角、阴影和容器宽度，适合在副本中统一调整。不要把修改直接写进 `node_modules`：下次安装或升级主题就会被覆盖。

需要深度自定义时，可以把主题复制到站点自己的目录：

```bash
cp -R node_modules/xfmpress-theme-company themes/company
```

然后启用本地副本：

```js
export default {
  theme: 'themes/company',
};
```

### 提示找不到主题 company

按顺序检查：

1. `xfmpress` 版本是否至少为 0.4.25。
2. 是否执行了 `npm i -D xfmpress-theme-company`。
3. 是否在站点自己的目录执行安装，而不是装到了上一级目录。
4. 安装后是否重启了 `xfm dev`。

也可以先手动确认包是否存在：

```bash
npm ls xfmpress-theme-company
```

### 首页出现了 `/page/2/`

检查是否设置了：

```js
pagination: { enabled: false }
```

company 的首页是落地页，分页没有意义。

### 产品中心或案例中心没有生成

确认三件事：

- 配置了 `collections.products` 或 `collections.cases`。
- `dir` 与 `content/` 下的目录名一致。
- 目录里确实有 Markdown 页面。

### 新闻写了分类后构建失败

company 需要 `taxonomy.html` 来渲染分类、标签和系列页。使用完整主题包通常不会缺少该文件；如果你复制过主题，请确认 `layouts/taxonomy.html` 仍然存在。

### 表单提交没有反应

检查 `site.contact.action` 和 `site.contact.email` 至少配置了一个。两者都为空时，主题会显示提示并阻止提交。

### 分享图显示为相对路径

社交平台通常要求绝对 URL。请配置真实的 `site.url`，并确保 `site.ogImage` 或页面 `ogImage` 指向可公开访问的静态资源。

## 10. 适合哪些站点

company 适合：

- 企业官网与品牌展示站
- SaaS、API、云服务等产品落地页
- 行业解决方案与客户案例站
- 需要预约演示、收集销售线索的产品站

如果你需要的是长文章博客、文档侧栏或网址导航，`default`、`docs`、`butterfly` 和 `nav` 会更合适。主题选择可以参考 [nav 主题指南](/2026/12/06/xfmpress-theme-nav/)，完整配置机制见 [配置文件完全指南](/2026/11/21/xfmpress-config/)。
