---
lang: zh-CN
translationKey: xfmpress-plugin-comments
title: 评论系统：十家评论服务一个开关，独立页面也能开留言板
date: 2026-11-21 14:03:00
updated: 2026-12-06 19:25:00
description: xfm-plugin-comments 0.4.18 把十家评论服务收进一个 comments.provider 开关，按 provider 校验必填项，并支持用 comments: true 在独立页面开留言板（已更新至 0.4.18）
category: 官方插件
tags: [xfmpress, 插件]
---

给静态站加评论，过去要按服务各装一个插件。0.4.16 起，原来的 `xfm-plugin-giscus` 改名为 `xfm-plugin-comments`，十家评论服务收进一个 `comments.provider` 开关——换服务不用换插件、不用动模板。本站自己就在用它挂 Waline。本文已按 **0.4.18** 更新，新增的是独立页面留言板能力。

## 它解决什么

十种 provider 各有后端与登录方式，按场景选：

| provider | 后端 | 登录 | 说明 |
| --- | --- | --- | --- |
| `giscus`（默认） | 无需自建，GitHub Discussions | GitHub | 评论跟随站点明暗主题 |
| `beaudar` | 无需自建，GitHub Discussions | GitHub | giscus 兼容分支，国内可访问 |
| `utterances` | 无需自建，GitHub Issues | GitHub | 最轻的 GitHub 方案，无表情回应 |
| `disqus` | 托管服务 | 多种 | 老牌，免费档带广告 |
| `waline` | 自建（Vercel 等 + 数据库） | 邮箱或社交 | 支持 Markdown、表情、阅读量 |
| `twikoo` | 腾讯云开发 / Vercel | 邮箱或社交 | 国内流行，一键部署 |
| `valine` | LeanCloud | 邮箱或社交 | 轻量，老牌稳定 |
| `gitalk` | GitHub Issues + OAuth 应用 | GitHub | 评论存进仓库 Issues |
| `artalk` | 自建（Docker / 二进制） | 邮箱或社交 | 自带管理后台 |
| `cusdis` | 自建或 cusdis.com | 邮箱 | 极简，脚本很小 |

写 `github` 会被当作 `giscus` 处理（`comments` 也是旧别名）。必填项按 provider 校验：giscus / beaudar 要 `repo`、`repoId`；disqus 要 `shortname`；waline 要 `serverURL`；twikoo 要 `envId`；valine 要 `appId`、`appKey`；gitalk 要 `clientID`、`clientSecret`、`repo`、`owner`、`admin`；artalk 要 `server`；cusdis 要 `appId`。缺了或写错 provider，构建日志会警告且页面保持原样——拼错 `repoId` 不会悄悄上线一个坏掉的小组件。

## 安装与配置

```bash
npm i -D xfm-plugin-comments
```

装了就生效：生成器会自动加载 `package.json` 里所有 `xfm-plugin-*` 依赖（和 Hexo 一样），已在跑 `xfm dev` 的话重启一下。也可以显式写在 `plugins: ['comments']`。

如果你在用旧的 `xfm-plugin-giscus`：卸掉旧包装新包即可，配置键仍是 `comments`，`provider: 'giscus'` 的行为完全不变。

通用配置：

| 字段 | 默认 | 含义 |
| --- | --- | --- |
| `provider` | `giscus` | 上表十选一 |
| `title` | `评论` | 区块标题，`''` 隐藏 |
| `identifier` | `path` | 评论绑定的标识：`path`（站内路径）/ `url`（完整地址）/ `title`（标题） |
| `dev` | `false` | 是否也在 `xfm dev` 渲染（默认本地预览不加载第三方脚本） |

```js
// xfm.config.mjs
export default {
  comments: {
    provider: 'waline',      // 十选一，默认 giscus
    serverURL: 'https://waline.example.com',
    title: '评论',            // 区块标题，设 '' 隐藏
    identifier: 'path',      // path（默认）| url | title
    dev: false,
  },
};
```

各 provider 的专属字段也直接写在 `comments` 下，几个常见例子：

```js
{ provider: 'giscus', repo, repoId, category: 'General', categoryId,
  mapping: 'pathname', theme: 'preferred_color_scheme', lang: 'zh-CN' }

{ provider: 'waline', serverURL: 'https://comments.example.com', lang: 'zh-CN',
  emoji: ['https://…/emoji/'], requiredMeta: ['nick', 'mail'], commentSorting: 'newest' }

{ provider: 'twikoo', envId: 'https://xxx.vercel.app', region: 'ap-shanghai', lang: 'zh-CN' }

{ provider: 'artalk', server: 'https://artalk.example.com', site: 'My Blog', dark: true }
```

其余 provider 的完整字段见包内 README。

## 运行时行为

生产构建时，插件在每篇文章的 `</article>` 之前（没有就找 `</main>`，最后退到 `</body>`）插入评论区：标题、挂载点和 provider 脚本都在里面。需要样式表的 provider（Waline、Gitalk、Artalk）会在用到它的页面 `<head>` 里注入一次 CSS。giscus 和 beaudar 通过 `postMessage` 跟随站点明暗主题切换，Waline 按 CSS 选择器切换，Cusdis 走 `auto`。

**挂载规则**（0.4.18 的完整语义）：

- **默认只挂文章页**：页面要有 `date`，且不是 `type: page` / `type: index`——首页、归档、标签页、独立页面默认没有
- `comments: false` 关闭单页评论
- **`comments: true` 在独立页面显式开启留言板**——这是 0.4.18 新增的能力，让 `type: page` 的页面当留言板用。官方新增的 nav 导航主题正是靠它把「提交网址」页变成留言区，详见 [nav 主题](/2026/12/06/xfmpress-theme-nav/) 与 [v0.4.24 更新日志](/2026/12/06/xfmpress-v0-4-24/)
- 想在模板里自定位置就放 `<div data-xfm-comments></div>`，插件此时只补脚本不重复建容器

模板里还能拿到 `site.comments`（含 `provider`、`title`）。

## 注意事项

- 本站实例：Waline 的 `serverURL: 'https://waline.xfm.qzz.io'`。末尾不要带斜杠——Waline 客户端会自己拼路径，尾斜杠会拼出 `//api/...` 被 308 重定向。
- `identifier` 默认 `path`，评论绑定站点内路径，换域名不影响已有评论；改成 `url` 绑定完整 URL，改成 `title` 则跟标题走。
- 本地 `xfm dev` 默认不渲染评论区，`comments.dev: true` 可打开。
- 英文页面的评论界面语言：插件的 `lang` 是站点级常量，本站用本地 `plugins/comments-lang.js` 按 `page.lang` 把它改写成当前页语言，中英文章各自显示对应界面。
