---
lang: zh-CN
translationKey: xfmpress-v0-4-24
title: xfmpress v0.4.24：内置 nav 导航主题，评论插件支持独立页面留言
date: 2026-12-06 18:45:00
description: 新增内置 nav 主题——渐变首页、即时搜索、分类筛选、提交页表单与留言；评论插件支持 type: page 页面 comments: true 挂载，xfm-plugin-comments 同步 0.4.18。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.24 在 0.4.23 发布后不到三小时就跟上，带来一套全新内置主题和一处评论插件的能力扩展。nav 主题的完整介绍见 [nav 主题](/2026/12/06/xfmpress-theme-nav/)，这里记录版本层面的变化。

## 变了什么

### Added

- **新增内置 `nav` 主题**：清新的网址导航主题，包含渐变首页、即时搜索、分类筛选、随机逛逛、深浅色切换、完整 favicon 家族（SVG / ICO / PNG / apple-touch-icon）、1200×630 默认 OG 图、完整 OG 与 Twitter Card 标签，以及一个 `/submit/` 页——表单（表单服务或邮件回退）加基于评论的留言板。细节见 `themes/nav/README.md` 与 `examples/nav/`。
- **评论插件支持独立页面**：front-matter 写 `comments: true`，即可在 `type: page` 页面上显式挂载留言板——nav 主题的提交页正是靠它在独立页面当留言区用。
- **`xfm-plugin-comments` 0.4.18**：随上述独立页面留言能力同步发布。

## 升级要不要动手

无需配置改动。想用新主题，加一行 `theme: 'nav'` 并准备链接数据（`site.links` 或 `data/nav.json`）；想让独立页面出现留言区，装评论插件并在该页面写 `comments: true`。不配的站点行为与 0.4.23 一致。
