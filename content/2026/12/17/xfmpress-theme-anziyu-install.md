---
lang: zh-CN
translationKey: xfmpress-theme-anziyu-install
title: xfmpress-theme-anziyu 安装与配置完全指南
date: 2026-12-17 10:19:00
description: 从安装、最小配置到封面、双语、评论、搜索、RSS、本地定制与排错，一步步把安知鱼风格的 xfmpress 主题用到自己的站点。
category: 主题模板
tags: [xfmpress, 主题, 安装, 配置]
cover: /assets/theme-anziyu.png
---

`xfmpress-theme-anziyu` 已经发布到 [npm](https://www.npmjs.com/package/xfmpress-theme-anziyu)，当前版本为 **0.4.26**。这篇指南覆盖从零启用、常用配置、插件搭配、本地定制与升级排错；同样的内容也随包提供在 `INSTALL.md` 中。

主题包含玻璃导航、Hero 横幅、封面卡片、右侧挂件、深浅色模式和移动端抽屉菜单，风格来自 [hexo-theme-anzhiyu](https://github.com/anzhiyu-c/hexo-theme-anzhiyu)。

## 环境要求

- Node.js 18 或更高版本
- xfmpress 0.4.25 或更高版本
- 一个已有站点，或通过 `xfm create` 新建的站点

```bash
node -v
npx xfm --version
```

如果还没有安装 xfmpress：

```bash
npm i -D xfmpress@latest
```

## 安装主题

在站点根目录执行：

```bash
npm i -D xfmpress-theme-anziyu
```

xfmpress 会自动发现 `package.json` 中的 `xfmpress-theme-*` 依赖，不需要把主题写进 `plugins`。

## 最小配置

修改 `xfm.config.mjs`：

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

启动预览：

```bash
npx xfm dev
```

构建：

```bash
npx xfm build
```

`theme` 也可以写完整包名 `xfmpress-theme-anziyu`。主题解析顺序是：

1. 站点本地目录，例如 `themes/anziyu`
2. 已安装的 npm 主题包
3. xfmpress 内核内置副本

因此，未定制时用 npm 包最方便；要改模板或样式时，把包复制到站点 `themes/anziyu`，本地目录会优先生效。

## 准备首页、关于页和 404 页

### 首页

`content/index.md`：

```markdown
---
title: 首页
layout: index.html
---
```

### 关于页

`content/about.md`：

```markdown
---
title: 关于
layout: page.html
type: page
---

写一段站点介绍。
```

### 404 页

`content/404.md`：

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

GitHub Pages 会自动使用根目录的 `404.html`；其他服务器需要配置将不存在的路径交给它。

## 完整配置示例

下面是一份中文博客配置，包含中英文描述、搜索、Waline 评论：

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

安装对应插件：

```bash
npm i -D xfm-plugin-search xfm-plugin-comments xfm-plugin-rss
```

插件安装后会自动加载。Waline 的 `serverURL` 不要带末尾斜杠，否则请求路径可能出现双斜杠。

## 文章封面

在 front-matter 中设置 `cover`：

```markdown
---
title: 我的文章
date: 2026-12-17 10:00:00
cover: /assets/my-cover.png
---
```

把图片放到 `public/assets/my-cover.png`，构建后会出现在 `dist/assets/my-cover.png`。

建议使用 1200×630 或 16:9 横向图片。没有设置 `cover` 时，主题自动使用自带的 `assets/cover-default.png`。

## 中英文站点

开启双语需要 `site.languages` 和 `site.i18n`：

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

英文文章放在 `content/en/` 下，并用相同的 `translationKey` 与中文文章配对：

```markdown
---
lang: en
translationKey: my-post
title: My Post
date: 2026-12-17 10:00:00
layout: post.html
---
```

主题会根据 `page.lang` 切换导航、Hero、侧栏、文章元信息和页脚文案。英文页面的 meta description 优先级是：页面自己的 `description` → `site.i18n.en.description` → `site.description`。

## 可选插件

### 搜索

```bash
npm i -D xfm-plugin-search
```

```js
search: {
  path: '/search.json',
  maxChars: 1500,
  hint: '搜索文章…',
},
```

安装后导航栏显示搜索按钮，支持 `Ctrl+K` / `⌘+K`。

### 评论

```bash
npm i -D xfm-plugin-comments
```

主题文章页已提供 `#waline` 挂载点。Waline 配置：

```js
comments: {
  provider: 'waline',
  serverURL: 'https://your-waline-server.example.com',
  lang: 'zh-CN',
},
```

也支持 giscus、twikoo、artalk 等 provider，字段以插件 README 为准。

### 相关文章

```bash
npm i -D xfm-plugin-related
```

主题会在 `page.data.related` 有数据时渲染相关推荐。

### RSS

```bash
npm i -D xfm-plugin-rss
```

默认生成 `/feed.xml`，页脚已提供订阅入口。

## 本地定制

先复制主题：

```bash
cp -R node_modules/xfmpress-theme-anziyu themes/anziyu
```

Windows PowerShell：

```powershell
Copy-Item -Recurse node_modules/xfmpress-theme-anziyu themes/anziyu
```

配置保持不变：

```js
theme: 'anziyu',
```

常用修改位置：

| 需求 | 文件 |
| --- | --- |
| 主色、渐变、深浅色变量 | `assets/style.css` |
| 导航栏 | `partials/navbar.html` |
| 首页 Hero 与文章流 | `layouts/index.html` |
| 文章页 | `layouts/post.html` |
| 侧栏挂件 | `partials/sidebar.html` |
| 文章卡片 | `partials/post-card.html` |
| 页脚 | `partials/footer.html` |
| 交互脚本 | `assets/main.js` |
| 默认封面 | `assets/cover-default.png` |

修改后运行 `npx xfm dev` 预览。

## 升级

直接升级 npm 包：

```bash
npm i -D xfmpress-theme-anziyu@latest
```

如果使用本地定制目录，npm 包升级不会覆盖 `themes/anziyu`。需要手动对比上游变化，再合并到本地副本。

## 常见问题

### 找不到主题

确认 xfmpress 至少为 0.4.25，并检查：

```bash
npx xfm --version
npm ls xfmpress-theme-anziyu
```

如果配置写 `themes/xfmpress-theme-anziyu`，解析器会把它当成本地路径。使用 npm 包时应写 `anziyu` 或完整包名。

### 首页没有文章

确认文章设置了 `layout: post.html`，或配置了 `defaults: { layout: 'post.html' }`；同时检查日期不是未来时间，且没有 `draft: true`。

### 搜索按钮不显示

安装 `xfm-plugin-search`，确认构建产物存在 `search.json`，并重启 `xfm dev`。

### 评论不显示

安装 `xfm-plugin-comments`，检查 `comments` 配置、Waline 服务地址和末尾斜杠。

### 子路径部署

主题内部分类、归档、关于和 RSS 链接使用根路径。若部署到 `/blog/` 这类子路径，需要同步修改模板中的硬编码链接，或继续使用根域名部署。

## 许可

MIT © xfm0797
