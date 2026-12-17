---
lang: zh-CN
translationKey: xfmpress-theme-enterprise
title: enterprise 主题安装与配置：搭建 B2B 产品目录站
date: 2026-12-17 21:55:00
description: xfmpress-theme-enterprise 是面向 B2B 产品目录与企业展示的 npm 主题。本文介绍安装、分类体系、产品文章、搜索、咨询侧栏、分类归档、SEO、部署与排错。
category: 主题模板
tags: [xfmpress, 主题, B2B, 产品目录]
cover: /assets/theme-enterprise.png
---

`xfmpress-theme-enterprise` 是一套面向 **B2B 产品目录与企业展示**的主题。它的主线不是“读文章”，而是“找产品 → 看参数 → 发起咨询”：顶部信息条、品牌栏、下拉导航、Hero 搜索、产品分类、热销产品、最新上架、新闻资讯、产品详情咨询侧栏、分类目录和全部产品页，都是围绕这条链路设计的。

它适合检测仪器、工业设备、实验耗材、企业服务、软件产品等需要展示大量 SKU 的站点。仓库里的 [`examples/enterprise/`](https://github.com/xfm0797/xfm/tree/main/examples/enterprise) 是一份完整可构建的检测仪器产品目录示例。

![enterprise 主题首页：顶部信息条、品牌导航、Hero 搜索、数据面板与产品分类](/assets/theme-enterprise.png)

## 1. 与 company 主题怎么选

| 主题 | 核心目标 | 首页重点 | 适合 |
|---|---|---|---|
| `company` | 品牌展示与获客落地页 | 品牌主张、解决方案、案例、预约表单 | 企业官网、SaaS 产品页 |
| `enterprise` | 产品目录与选购 | 分类、搜索、热销、最新产品、咨询 | B2B 产品站、仪器设备站、耗材商城式目录 |

如果你的站点有几十、几百甚至更多产品，需要按分类浏览、按关键词搜索，并在详情页持续展示联系方式，`enterprise` 更合适。company 的完整指南见 [company 主题安装与配置](/2026/12/17/xfmpress-theme-company/)。

## 2. 安装

### 版本要求

- Node.js 18 或更高版本
- xfmpress 0.4.25 或更高版本
- 主题当前版本：`xfmpress-theme-enterprise@0.4.25`

enterprise 同样是 **npm-only 主题**，不会作为副本打进 xfmpress 内核包。安装主题和搜索插件：

```bash
npm i -D xfmpress@^0.4.25 xfmpress-theme-enterprise@^0.4.25 xfm-plugin-search
```

已有站点只需安装主题和插件：

```bash
npm i -D xfmpress-theme-enterprise xfm-plugin-search
```

然后在 `xfm.config.mjs` 中启用：

```js
export default {
  site: {
    title: '衡科仪器',
    description: '专业检测仪器与实验设备供应商',
  },
  theme: 'enterprise',
  pagination: { enabled: false },
  indexes: {
    categories: { title: '产品分类' },
    archives: { title: '全部产品' },
  },
  defaults: { layout: 'post.html' },
};
```

三个设置不要漏：

- `pagination: { enabled: false }`：首页是落地页，避免生成重复首页的 `/page/N/`。
- `indexes.categories` 与 `indexes.archives`：主题自带对应布局，启用后才会生成导航中使用的分类目录和全部产品页。
- `defaults.layout`：产品和新闻默认使用 `post.html`；静态页仍应显式写 `page.html`。

搜索插件安装后会被自动发现；如需显式指定，也可以写：

```js
export default {
  plugins: ['search'],
};
```

## 3. 从零建站的目录结构

```bash
xfm create catalog-site --template=blog
cd catalog-site
npm i -D xfmpress@^0.4.25 xfmpress-theme-enterprise@^0.4.25 xfm-plugin-search
```

推荐结构：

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

首页：

```yaml
---
title: 衡科仪器
layout: index.html
type: page
---
```

静态页：

```yaml
---
title: 企业介绍
description: 二十余年专注检测仪器与实验设备。
layout: page.html
type: page
---
```

搜索页：

```yaml
---
title: 产品搜索
description: 输入产品名称、型号或关键词快速定位产品。
layout: search.html
type: page
---
```

## 4. 站点配置

enterprise 的配置集中在 `site.*` 下。下面是一份适合大多数 B2B 目录站的基础配置。

```js
export default {
  site: {
    title: '衡科仪器',
    description: '为涂料、橡塑、电子等行业提供检测仪器与实验耗材。',
    keywords: '检测仪器,实验设备,粘度计,测厚仪,色差仪',
    author: '衡科仪器',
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

### 品牌与公司信息

- `brand.name`：品牌名称，用于页脚与无障碍标签。
- `brand.logoText` / `brand.logoSub`：导航字标与英文副标。
- `brand.slogan`：Hero 眉标。
- `company.*`：顶部信息条、页脚、产品详情咨询侧栏和普通页侧栏共用。

`company.postcode` 已进入配置结构，但当前模板主要展示在联系正文或自行编写的内容中；顶部、页脚与侧栏重点使用电话、手机、传真、邮箱、地址和联系人。

### 首页文案与数量

`home.*` 控制 Hero、产品分类、热销产品、最新上架和新闻资讯的标题与描述。`hotCount` 与 `latestCount` 控制首页产品数量，默认均为 8。

`stats` 不配置时，主题会使用产品数、分类数和默认统计数据；配置后则完全使用你的数组。建议放 4 项，对应首页 2×2 数据面板。

## 5. 分类体系是核心

enterprise 的分类不是简单的文章标签，而是导航、首页、页脚、分类目录、产品详情和搜索结果的骨架。

### 三个数组各管什么

- `productCategories`：决定产品中心下拉菜单、首页分类卡、页脚产品分类和“更多产品”区域显示哪些分类，以及显示顺序。
- `newsCategories`：决定新闻资讯下拉菜单、首页新闻面板和分类目录的新闻区。
- 分类名本身来自 front-matter 的 `category`，引擎据此生成词条页与计数。

建议分类名使用英文 slug，中文显示名交给 `categoryNames`：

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

分类页 URL 由引擎生成，例如 `/categories/paint-detection/`。模板会使用 `site.categories[].url`，不要手写中文路径。

### 分类图标

`categoryIcons` 支持以下 key：

```text
paint-detection      general-analysis      optical-experiments
climate-experiment   oil-detection         electronic-balance
rubber-testing       consumable-supplies   product
hot-product          company-news          trade-news
news
```

未配置或未知 key 会回退到 `product` 网格图标。图标由 `assets/main.js` 中的 `ICON_PATHS` 注入，不需要额外安装图标库。

## 6. 产品与新闻内容怎么写

### 产品条目

产品本质上是带 `date` 的文章，会进入 `site.posts`、分类页和归档页：

```yaml
---
title: 旋转粘度计 NDJ-1
date: 2026-12-12
category: paint-detection
tags: [粘度计, 涂料检测]
description: 测量涂料、油墨、胶黏剂表观粘度的旋转式粘度计。
layout: post.html
hot: true
cover: /assets/products/ndj-1.png
---
```

正文示例：

```md
## 产品概述

NDJ-1 采用同步电机带动转子旋转，通过游丝扭矩换算表观粘度，适合涂料、油墨、胶黏剂与日用化工体系的日常质检。

## 技术参数

| 项目 | 参数 |
| --- | --- |
| 测量范围 | 10 ～ 1×10⁵ mPa·s |
| 转子规格 | 1 / 2 / 3 / 4 号 |
| 转速 | 6 / 12 / 30 / 60 r/min |
| 测量误差 | ±5%（牛顿流体） |
```

常用 front-matter：

| 字段 | 作用 |
|---|---|
| `date` | 进入文章流、排序、分类与归档 |
| `category` | 产品分类，建议与 `productCategories` 中的 slug 一致 |
| `tags` | 详情页标签与标签词条页 |
| `description` | 产品卡片摘要与页面描述 |
| `cover` | 产品封面；不填时显示分类图标占位 |
| `hot: true` | 显示热销徽标，并进入首页热销区 |
| `subheading` | 普通页面面包屑标题下的副标 |
| `showSidebar: true` | 让普通页也显示联系方式侧栏 |

热销区有一个回退规则：如果没有任何产品标记 `hot: true`，首页会取最新 N 个产品作为热销产品。

### 新闻条目

```yaml
---
title: 2026 版检测仪器选型手册正式发布
date: 2026-12-15
category: company-news
tags: [公司动态, 选型手册]
description: 新版手册汇总九大类常备机型与依据标准。
layout: post.html
---
```

`category` 必须出现在 `newsCategories` 中，才会进入首页新闻面板和新闻分类下拉菜单。

### 静态页不要混进产品流

`about.md`、`contact.md`、`search.md` 都要写 `type: page`。否则它们可能进入 `site.posts`，被当成产品或新闻展示。

## 7. 搜索

enterprise 的搜索由三部分组成：

1. `xfm-plugin-search` 在构建时生成 `search.json`。
2. `content/search.md` 使用 `layout: search.html`。
3. 主题脚本读取索引，在浏览器端完成筛选。

安装插件并重新构建后，以下入口会共用 `/search/?q=关键词`：

- 顶部导航搜索框
- Hero 大搜索框
- 热门关键词
- 搜索页

搜索支持多词 AND 匹配，最多显示 60 条结果。索引不存在或加载失败时，搜索页会提示安装 `xfm-plugin-search` 并重新构建，不会静默失败。

主题还兼容原 Hexo 搜索索引的 `{ posts: [...] }` 格式，因此迁移旧站点时可以继续使用自建索引。

## 8. 页面与路由

| 页面 | 来源 | 用途 |
|---|---|---|
| `/` | `content/index.md` + `index.html` | 落地页首页 |
| `/archives/` | `indexes.archives` + `archives.html` | 全部产品 |
| `/categories/` | `indexes.categories` + `categories.html` | 分类目录 |
| `/categories/<slug>/` | 分类词条 + `taxonomy.html` | 某分类产品列表 |
| `/tags/<tag>/` | 标签词条 + `taxonomy.html` | 某标签内容列表 |
| `/search/` | `content/search.md` + `search.html` | 产品搜索 |
| `/about/` | `content/about.md` + `page.html` | 企业介绍 |
| `/contact/` | `content/contact.md` + `page.html` | 联系方式 |

主题也提供 `collection.html`，可用于自定义集合。普通企业目录站通常不需要额外集合，因为产品和新闻已经通过文章流、分类和归档组织。

## 9. 图片灯箱与交互

主题内置三项可关闭的交互：

```js
site: {
  features: {
    search: true,
    lightbox: true,
    backToTop: true,
  },
}
```

- `search`：搜索页与搜索脚本。
- `lightbox`：点击正文图片放大，支持左右切换、Esc 和方向键。
- `backToTop`：滚动一定距离后显示返回顶部按钮。

此外还有 sticky 头部、移动端抽屉导航、下拉子菜单和响应式布局。产品封面建议使用统一比例的横向图片；没有封面时会使用分类图标占位，不会破坏卡片高度。

## 10. Favicon、OG 与 SEO

主题自带 favicon 家族、1200×630 的 `og-default.png` 和 `cover-default.svg`。覆盖方式：

```js
site: {
  url: 'https://instruments.example.com',
  favicon: '/assets/favicon.svg',
  ogImage: '/assets/og.png',
  author: '衡科仪器',
  keywords: '检测仪器,实验设备,粘度计',
}
```

单页覆盖分享图：

```yaml
---
title: 精密色差仪 CS-220
ogImage: /assets/products/cs-220-og.png
---
```

配置 `site.url` 后，主题会输出 canonical、`og:url`，并把根相对的 `ogImage` 补成绝对地址。`site.url` 不要带结尾斜杠。

## 11. 本地定制

### 修改颜色与样式

先查看 `assets/style.css`。主题使用 CSS 变量管理品牌蓝、橙色强调、边框、阴影和容器宽度，适合统一覆盖。

不要直接修改 `node_modules` 中的文件，安装或升级会覆盖。需要长期定制时复制到站点目录：

```bash
cp -R node_modules/xfmpress-theme-enterprise themes/enterprise
```

然后启用本地副本：

```js
export default {
  theme: 'themes/enterprise',
};
```

### 修改导航文案

当前主题的导航、按钮和部分提示是中文硬编码，面向中文 B2B 站点设计。如果要做英文站或调整栏目名称，建议在本地副本中修改：

- `partials/header.html`：顶部信息条与主导航
- `partials/footer.html`：页脚 CTA 与栏目标题
- `layouts/index.html`：首页区块文案
- `layouts/search.html`：搜索页提示
- `assets/main.js`：搜索状态与错误提示

## 12. 构建、部署与排错

```bash
xfm dev
```

开发服务器会监听内容和已安装的主题包。正式构建：

```bash
xfm build
```

产物默认输出到 `dist/`，可继续使用 GitHub Actions、Cloudflare Pages 或 xfmpress 自带的部署命令：

```bash
xfm deploy
```

相关指南：

- [XFMpress 安装教程](/2026/11/21/xfmpress-install/)
- [配置文件完全指南](/2026/11/21/xfmpress-config/)
- [模板与主题开发](/2026/11/21/xfmpress-templates/)
- [XFMpress 部署教程](/2026/11/21/xfmpress-deploy/)

### 找不到 enterprise 主题

确认 xfmpress 至少为 0.4.25，并且已经在站点目录执行：

```bash
npm i -D xfmpress-theme-enterprise
```

安装后重启 `xfm dev`。

### 首页出现 `/page/2/`

检查 `pagination: { enabled: false }`。

### 导航里的“全部产品”或“分类目录”打开 404

确认已经启用：

```js
indexes: {
  categories: { title: '产品分类' },
  archives: { title: '全部产品' },
}
```

### 产品没有出现在首页

检查产品是否带 `date`、是否使用 `layout: post.html`，以及分类是否写对。热销区优先显示 `hot: true` 的产品；没有热销标记时才回退到最新产品。

### 搜索没有结果或提示加载失败

确认已安装 `xfm-plugin-search`、存在 `content/search.md`，并且重新执行过 `xfm build`。开发模式下安装插件后也需要重启。

### 分类中文名没有显示

分类名与显示名必须对应。例如 front-matter 写 `category: paint-detection`，配置里就要有：

```js
categoryNames: {
  'paint-detection': '涂料检测仪器',
}
```

## 13. 适合哪些站点

enterprise 特别适合：

- 检测仪器、实验设备、工业耗材目录
- 零部件、五金、材料与设备供应商
- 需要大量 SKU 分类展示的 B2B 企业站
- 以产品搜索和咨询转化为核心的展示站

如果你更看重品牌故事、解决方案和销售线索表单，而不是产品目录，可以继续使用 [company 主题](/2026/12/17/xfmpress-theme-company/)；如果只是个人博客或文档，`default` 与 `docs` 会更轻量。
