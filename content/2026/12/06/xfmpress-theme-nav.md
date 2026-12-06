---
lang: zh-CN
translationKey: xfmpress-theme-nav
title: nav 主题：把 xfmpress 变成一页网址导航站
date: 2026-12-06 18:40:00
description: 官方 0.4.24 新增的内置主题——渐变首页、即时搜索、分类筛选、随机逛逛、深浅色切换、完整 favicon 家族与 OG 图，并带一个表单+留言的「提交网址」页。
category: 主题模板
tags: [xfmpress, 主题]
cover: /assets/theme-nav.png
---

官方仓库今天又多了一套主题：`themes/nav`。前四套主题做的是博客（default）、文档（docs）、毛玻璃博客（butterfly）和本站私有皮肤（anziyu），nav 走的是完全不同的路子——它把 xfmpress 变成一页**网址导航站**：精选站点按分类陈列，打开就搜，随手提交。

0.4.24 起它随 npm 包一起分发，写 `theme: 'nav'` 即可启用；仓库里的 `examples/nav/` 是一份完整可跑的示例。

![nav 主题首页：渐变横幅、即时搜索框、分类筛选与链接卡片](/assets/theme-nav.png)

## 数据从哪来

导航链接有四种写法，按优先级依次回退：

1. 站点配置 `site.links`（数组）
2. `data/nav.json`（数组）
3. `data/links.json` 的 `groups` 字段
4. `data/links.json`（数组）

分组和链接的字段如下，`icon` 可以是 emoji、短文字或以 `http` 开头的图片地址，不填就取名称首字母并自动按 hue 配色：

```js
site: {
  links: [
    {
      name: '设计灵感',
      icon: '✿',
      description: '找配色、找参考、找灵感的地方',
      links: [
        { name: 'Dribbble', url: 'https://dribbble.com/', desc: '设计师作品社区' },
      ],
    },
  ],
},
```

默认**零外部请求**。想要真实站点图标，配置 `site.faviconService`（模板里的 `{domain}` 会替换为链接域名），加载失败自动回退到字母图标：

```js
site: {
  faviconService: 'https://www.google.com/s2/favicons?domain={domain}&sz=64',
},
```

## 品牌资源与分享元信息

主题自带一整套品牌资产，构建时复制到 `assets/`：矢量与多尺寸 favicon（`favicon.svg` / `.ico` / 16/32/48 PNG）、`apple-touch-icon.png`（180×180），以及 1200×630 的默认分享图 `og-default.png`（另有 SVG 源文件）。

- `site.favicon` 可整体覆盖 favicon（此时只输出一个 `<link rel="icon">`）；`site.ogImage` 覆盖默认分享图。
- 页面 front-matter 的 `ogTitle` / `ogDescription` / `ogImage` / `ogType` 可逐页覆盖。
- 每页输出 `og:title` / `og:description` / `og:image` / `og:type` / `og:site_name` / `og:url`、Twitter Card 系列标签和 canonical；只有配了 `site.url` 才输出绝对地址相关标签。注意 `site.url` 填不带结尾斜杠的域名。

这些逻辑集中在 `partials/meta.html`，用主题自带的 `site.assets` 路径引用，不需要额外插件。

## 提交网址页

顶部导航、首页 CTA 和页脚都有「提交网址」入口，默认指向 `/submit/`（可用 `site.submit.url` 改地址）。页面由站点自己的 `content/submit.md` 提供：

```yaml
---
title: 提交网址
layout: submit.html
type: page
comments: true
---
```

表单支持两种后端，二选一：配 `site.submit.action` 走第三方表单服务（Formspree / FormSubmit / 自建接口）；不配 action 但配了 `site.submit.email` 时，提交会打开邮件客户端发到该地址。两者都没配，表单会拦下提交并提示先配置，不会静默丢数据。页面还列出「怎样的站点更容易通过」的审核提示。

## 留言板与评论插件

提交页和普通页面都留了评论挂载点，装 `xfm-plugin-comments` 即可启用。评论插件原本只挂文章页，0.4.24 起支持独立页面：front-matter 写 `comments: true` 就会把留言板挂到 `type: page` 的页面上——这正是提交页当留言板用的关键。未装插件时主题显示一行友好提示，不会留下一块空白。版本细节见 [v0.4.24 更新日志](/2026/12/06/xfmpress-v0-4-24/)。

## 交互与布局

脚本 `assets/main.js` 是原生 JS，零依赖：

- 搜索框支持 `/` 聚焦、`Esc` 清空，按名称 / 描述 / 分类匹配，并与分类筛选叠加；没有结果时显示空状态，引导访客推荐站点。
- 「随机逛逛」从当前可见卡片里随机打开一个。
- 深浅色跟随系统，可手动切换并写入 `localStorage`（键 `xfm-theme-nav`）。
- 窄屏下导航折叠为汉堡菜单，卡片单列自适应；滚动后导航加状态、回到顶部按钮浮现。

四套布局：

| 布局 | 用途 |
|---|---|
| `index.html` | 导航首页：hero + 搜索 + 分类分组卡片 |
| `submit.html` | 提交页：表单 + 留言区 |
| `page.html` | 普通页面（关于、说明等） |
| `post.html` | 文章页（可选，供站点写公告） |

主题不提供归档 / 分类索引布局，引擎不会生成这些空页面，也就没有死链。

## 和其他主题怎么选

| 主题 | 定位 | 首页形态 | 适合 |
|---|---|---|---|
| `default` | 博客 | Hero + 文章卡片流 | 个人博客、写作站 |
| `docs` | 文档 | 三栏 + 左侧分组目录 | 产品手册、知识库 |
| `butterfly` | 博客 | 毛玻璃 + 横向封面卡片 | 偏视觉的中文博客 |
| `nav` | 导航 | 搜索 + 分类链接卡 | 网址收藏、资源站 |
| `anziyu` | 博客 | 玻璃导航 + 封面卡片 | 本站这类展示型博客 |

配置教程见 [配置](/2026/11/21/xfmpress-config/)，主题开发见 [模板](/2026/11/21/xfmpress-templates/)。
