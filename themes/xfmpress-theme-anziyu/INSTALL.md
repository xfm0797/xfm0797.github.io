# xfmpress-theme-anziyu 安装与配置指南

这份文档带你从零启用 `xfmpress-theme-anziyu`，包括最小配置、完整配置、文章封面、中英文站点、评论/搜索/相关文章/RSS 插件、本地定制、升级与常见问题。

主题风格来自 [hexo-theme-anzhiyu](https://github.com/anzhiyu-c/hexo-theme-anzhiyu)，使用 xfmpress 模板语法重写，包含玻璃导航、Hero 横幅、封面卡片、右侧挂件、深浅色模式与移动端抽屉菜单。

## 1. 环境要求

- Node.js 18 或更高版本
- xfmpress 0.4.25 或更高版本
- 一个已有的 xfmpress 站点，或通过 `xfm create` 新建的站点

检查版本：

```bash
node -v
npx xfm --version
```

如果本机还没有安装 xfmpress：

```bash
npm i -D xfmpress@latest
```

## 2. 安装主题

在站点根目录执行：

```bash
npm i -D xfmpress-theme-anziyu
```

xfmpress 会自动发现 `package.json` 里的 `xfmpress-theme-*` 依赖，不需要在 `plugins` 中声明主题。

## 3. 最小配置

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

启动开发服务器：

```bash
npx xfm dev
```

构建静态站点：

```bash
npx xfm build
```

`theme` 也可以写完整包名：

```js
theme: 'xfmpress-theme-anziyu',
```

### 主题解析顺序

1. 站点本地目录，例如 `themes/anziyu`
2. 已安装的 npm 主题包
3. xfmpress 内核内置副本

因此，未定制时直接使用 npm 包最方便；需要改模板或样式时，把包复制到站点 `themes/anziyu`，本地目录会优先生效。

## 4. 准备首页、关于页和 404 页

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

部署时让服务器把不存在的路径交给 `/404.html`。GitHub Pages 会自动使用根目录的 `404.html`。

## 5. 完整配置示例

下面是一份适合中文博客的完整配置，包含中英文描述、搜索、Waline 评论和 RSS：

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

对应安装插件：

```bash
npm i -D xfm-plugin-search xfm-plugin-comments xfm-plugin-rss
```

插件安装后会自动加载。`serverURL` 不要带末尾斜杠，否则 Waline 请求路径可能出现双斜杠。

## 6. 文章封面

主题会为文章列表和文章页读取 front-matter 中的 `cover`：

```markdown
---
title: 我的文章
date: 2026-12-17 10:00:00
cover: /assets/my-cover.png
---
```

把图片放到站点的 `public/assets/my-cover.png`。构建后它会出现在 `dist/assets/my-cover.png`。

建议尺寸：

- 列表卡片：1200×630 或 16:9 图片
- 文章头图：横向图片，宽度至少 1200px

没有设置 `cover` 时，主题自动使用自带的 `assets/cover-default.png`。

## 7. 中英文站点

开启双语的关键是 `site.languages` 和 `site.i18n`：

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

英文文章放在 `content/en/` 下，并使用相同的 `translationKey` 与中文文章配对：

```markdown
---
lang: en
translationKey: my-post
title: My Post
date: 2026-12-17 10:00:00
layout: post.html
---
```

主题会根据 `page.lang` 切换导航、Hero、侧栏、文章元信息和页脚文案。英文站点的 meta description 优先读取页面自己的 `description`，其次是 `site.i18n.en.description`，最后回落到 `site.description`。

## 8. 可选插件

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

安装后导航栏会出现搜索按钮，支持 `Ctrl+K` / `⌘+K`。

### 评论

```bash
npm i -D xfm-plugin-comments
```

主题文章页已提供 `#waline` 挂载点。使用 Waline 时配置：

```js
comments: {
  provider: 'waline',
  serverURL: 'https://your-waline-server.example.com',
  lang: 'zh-CN',
},
```

也支持 giscus、twikoo、artalk 等 provider，具体字段以 `xfm-plugin-comments` 的 README 为准。

### 相关文章

```bash
npm i -D xfm-plugin-related
```

主题会在 `page.data.related` 有数据时渲染相关推荐。

### RSS

```bash
npm i -D xfm-plugin-rss
```

默认生成 `/feed.xml`，主题页脚已提供订阅入口。

## 9. 本地定制

先复制主题：

```bash
cp -R node_modules/xfmpress-theme-anziyu themes/anziyu
```

Windows PowerShell：

```powershell
Copy-Item -Recurse node_modules/xfmpress-theme-anziyu themes/anziyu
```

保持配置不变：

```js
theme: 'anziyu',
```

因为站点本地目录优先于 npm 包，之后修改 `themes/anziyu` 就会直接生效。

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

修改后运行：

```bash
npx xfm dev
```

## 10. 升级

直接升级 npm 包：

```bash
npm i -D xfmpress-theme-anziyu@latest
```

如果使用本地定制目录，npm 包升级不会覆盖 `themes/anziyu`。需要手动对比上游变化，再合并到本地副本。

## 11. 常见问题

### 找不到主题

确认 xfmpress 至少为 0.4.25：

```bash
npx xfm --version
```

确认主题已安装在当前站点：

```bash
npm ls xfmpress-theme-anziyu
```

如果配置写的是 `themes/xfmpress-theme-anziyu`，主题解析会把它当成本地路径。使用 npm 包时请写 `anziyu` 或完整包名。

### 首页没有文章

确认文章已设置 `layout: post.html`，或配置了：

```js
defaults: { layout: 'post.html' },
```

同时确认文章日期不是未来时间，且没有被标记为 `draft: true`。

### 搜索按钮不显示

安装 `xfm-plugin-search`，确认构建产物中存在 `search.json`，并重启 `xfm dev`。

### 评论不显示

安装 `xfm-plugin-comments`，检查 `comments` 配置是否存在，以及 Waline `serverURL` 是否可访问、是否误带了末尾斜杠。

### 子路径部署

主题内部分类、归档、关于和 RSS 链接使用根路径。若部署到 `/blog/` 这类子路径，需要同步修改主题模板中的硬编码链接，或继续使用根域名部署。

## 12. 许可

MIT © xfm0797
