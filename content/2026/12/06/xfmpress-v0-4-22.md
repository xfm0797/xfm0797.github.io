---
lang: zh-CN
translationKey: xfmpress-v0-4-22
title: xfmpress v0.4.22：xfm clean 不再可能删到源码，输出路径不许逃出 dist
date: 2026-12-06 17:00:00
description: outDir 指向站点根、祖先、家目录或 .xfm/ 时在删除前拒绝；front-matter 的 url/permalink/slug 含 .. 被拒收，所有写目标过统一的 safeJoin 边界检查；另修块标量与模板继承两处解析。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.22 把「清理」和「写文件」两类操作的安全边界补齐——前两版堵住了 deploy 的口子，这一版轮到 `xfm clean`、`build` 和 front-matter 路径。另外还有两个与安全无关的解析修复。

## 变了什么

### Fixed

- **`xfm clean` 不能删源码**：`outDir` 指向站点根、它的任意祖先、文件系统根、家目录或 `.xfm/` 时，在删除任何东西之前直接拒绝；同一检查也保护 `build` 的输出环节。
- **输出路径不能逃出 `dist/`**：front-matter 的 `url` / `permalink` / `slug` 含 `..`（包括 `%2e%2e` 这种编码变体）在收集阶段就被拒收；页面、静态资源和插件 `extraFiles` 的所有写目标统一走 `safeJoin()` 边界检查——路径穿越在构建层就被关死。
- **front-matter 块标量不再吞掉后面的键**：`description: |` 开头带空行时，缩进曾按 0 计算并把下一行 `date:` / `tags:` 一起吞进描述里；现在基准缩进取自第一个非空行。
- **模板继承不再破坏 `$` 替换标记**：`{% block %}` 覆盖改用替换回调执行，内容里的 `$&`、`$1` 和反引号序列不会再被正则引擎当作反向引用展开。

## 升级要不要动手

无需配置改动。前两条是纯防护——除非你曾刻意把 `outDir` 指到非常规位置，行为不变；后两条可能让「曾经渲染错了但没在意」的页面突然变正确：如果你的文章描述里莫名丢了 `date:` 字段，或模板块里有以 `$` 开头的文字，升级后值得看一眼输出。
