---
lang: zh-CN
translationKey: about
title: 关于
date: 2021-03-30 15:57:51
updated: 2026-12-17 22:00:00
layout: page.html
type: page
---

这是 **XFMpress** 的官方网站——一个零依赖的 Node.js 静态站点生成器。

## 本站内容

- **xfmpress 使用教程**：按知识点拆分的 13 篇教程，从安装、配置一路讲到主题开发、插件系统与部署上线，另有 0.4.19 的 `xfm deploy` 说明与 XFM Desktop 桌面端下载使用教程；可在「分类 → xfmpress」或系列页按顺序阅读
- **更新日志**：从 v0.1.1 到 v0.4.25，每个发布标签一篇，讲清一版解决了什么问题、行为有什么变化、升级要不要动手
- **主题模板**：仓库 `themes/` 下的七套主题各一篇——官方 `default`（博客）、`docs`（文档）、`butterfly`（毛玻璃卡片风）、`nav`（网址导航）、`company`（企业官网）与 `enterprise`（B2B 产品目录），外加本站正在使用的 `xfmpress-theme-anziyu`；另有 anziyu 的安装与配置完全指南
- **官方插件**：仓库 `packages/` 下 18 个官方插件各一篇，从统计、评论、搜索到 RSS、sitemap、PWA、分享，讲清配置项与产物
- **代码注释**：内核核心源码 18 个文件各一篇——`bin/xfm.js`、`lib/index.js`、`lib/cli/*` 与 `lib/engine/*`；另有 XFM Desktop 桌面端源码 18 个文件各一篇——`main.go`、`app.go`、`internal/xfm/*`、`internal/app/*`、`internal/ui/embed.go` 与 `frontend/*`。逐文件讲它解决什么问题、编写时的取舍，并给关键代码加上注释说明；可在「分类 → 代码注释」或对应系列页按顺序读，中英双语

## 关于作者

XFM，喜欢折腾静态站点与工具链。除了 xfmpress，还有同系列的 [hexo-theme-xfm](https://github.com/xfm0797/hexo-theme-xfm) 主题。

## 这个站本身

用 xfmpress 构建，GitHub Actions 自动构建发布到 GitHub Pages，并经 Cloudflare Pages 双线托管。文章永久链接保持 `/YYYY/MM/DD/<slug>/` 格式，从 Hexo 时代一路未变。
