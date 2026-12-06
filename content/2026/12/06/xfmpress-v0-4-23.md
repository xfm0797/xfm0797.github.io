---
lang: zh-CN
translationKey: xfmpress-v0-4-23
title: xfmpress v0.4.23：缓存与 Worker 的目录数据对齐主线程，危险协议链接被拦截
date: 2026-12-06 17:20:00
description: worker 结果带上 headings、增量缓存存 tocData，大站点或缓存构建里 page.toc 与 transformHtml 插件不再拿到空目录；javascript:/data:/vbscript:/file: 链接统一替换为 #。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.23 是今天这批补丁的收尾，两处修复：一处关于构建架构的一致性，一处关于内容安全的兜底。

## 变了什么

### Fixed

- **Worker 与缓存渲染暴露和主线程一致的目录数据**：worker 结果现在携带 `headings`，增量缓存存储 `tocData`。此前在大站点或命中缓存的构建里，`page.toc` 和依赖 `transformHtml` 的插件会拿到空的标题列表——目录渲染时有时无、插件拿不到锚点的怪象就此消失。
- **Markdown 链接拒绝危险协议**：`javascript:`、`data:`、`vbscript:`、`file:` 地址（包括引用式链接和图片语法）统一替换为 `#`。行内位图 `data:image/...` 仍然支持——截图与内嵌小图不受影响，挡住的只是可执行载荷。

## 升级要不要动手

无需配置改动。两点复核建议：如果自定义模板或插件此前依赖「缓存构建时目录为空」这个（错误的）行为做分支，现在要改用真实数据；如果你的内容里合法使用了 `file:` 之类的本地协议链接，它们会显示为 `#`，请改用页面相对路径。

至此 0.4.20 以来的四连发收尾：部署护栏、并发锁、清理与路径边界、内容安全——一条链上的四道门。测试基线 195 个。
