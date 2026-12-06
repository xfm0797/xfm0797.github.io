---
lang: zh-CN
translationKey: xfmpress-v0-4-18
title: xfmpress v0.4.18：官方分享插件首发，文章末尾的分享栏零依赖零外链
date: 2026-11-22 15:00:00
description: 新增 xfm-plugin-share——十二个分享目标收在一个 networks 列表里，站外链接是纯 <a> 标签、复制按钮用内联脚本，核心引擎这一版没有代码改动。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.18 的核心引擎没有任何代码改动，变化全部在插件侧：`xfm-plugin-share` 首发，在每篇文章末尾自动挂一条分享栏。这是官方插件序列里补上的一块常用拼图——此前的统计、评论、搜索、RSS 都有了，唯独「读完想转出去」这件事要自己写。

## 变了什么

### Added

- **`xfm-plugin-share` 0.4.18 首发**：十二个分享目标收在一个 `share.networks` 列表里——`weibo`、`wechat`、`qq`、`qzone`、`twitter`、`facebook`、`linkedin`、`telegram`、`whatsapp`、`reddit`、`email`、`copy`，另有别名 `x` → `twitter`、`mail` → `email`。
- **零依赖、零外部请求**：分享到站外就是普通 `<a>` 标签，不加载任何第三方 SDK；`copy` 与 `wechat` 这类需要把链接放进剪贴板的按钮，用一小段内联脚本完成（Clipboard API，失败回退 `execCommand`，配 toast 提示），页面完整地址在构建时写进 `data-share-url`。
- **挂载规则**：只挂在文章页，聚合页与独立页跳过；某篇文章不想显示分享栏，front-matter 写 `share: false` 即可。

## 升级要不要动手

装插件、配一行即可：

```js
// xfm.config.mjs
plugins: ['xfm-plugin-share'],
share: { networks: ['weibo', 'wechat', 'qq', 'twitter', 'copy'] },
```

两点提醒：分享链接要拼完整地址需要配置 `site.url`，没配也能渲染，只是每次构建提醒一句；主题的分享按钮配色读 `--border` 变量，如果你的主题变量表里没有它，补一行别名即可。本站的使用笔记与配置细节见 [分享插件介绍](/2026/11/21/xfmpress-plugin-share/)。
