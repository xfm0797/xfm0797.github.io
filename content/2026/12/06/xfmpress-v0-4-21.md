---
lang: zh-CN
translationKey: xfmpress-v0-4-21
title: xfmpress v0.4.21：部署并发加锁、xfm info 显示目标，大文件同步改流式比较
date: 2026-12-06 16:40:00
description: .xfm/deploy.lock 保证同一站点同时只跑一个部署；commit 兜底只在缺身份时触发；syncLocal 对超过 1 MB 的文件按 64 KB 分块比较；xfm info 直接显示生效的 deploy 目标。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.21 继续打磨 deploy 的可靠性，重点在三个「会咬人」的边角：并发、错误吞噬与大文件内存。

## 变了什么

### Fixed

- **并发部署互斥**：`.xfm/deploy.lock` 文件锁（带僵死进程清理）保证同一站点同时只跑一个部署——两次并发不再互删临时仓库或互相覆盖目标目录。
- **git 提交兜底不再吞真错误**：以前任何 commit 失败都会换兜底身份重试一遍，把 pre-commit hook 失败、磁盘满这类真实问题藏到第二次失败背后；现在只在 git 明确报缺 `user.name` / `user.email` 时才重试。
- **大文件流式比较**：`syncLocal` 对超过 1 MB 的文件改用 64 KB 分块比较，首个不同块即短路——内存占用与文件大小无关，不再是两边整文件读进内存。

### Added

- **`xfm info` 显示生效的部署目标**：git 显示 `repo#branch`，local 显示绝对路径（带保留多余文件标记），没配置就显示「未配置」——排查配置写没写对不用再打开 `xfm.config.mjs`。
- 四个回归测试（累计 195 个）。

## 升级要不要动手

无需任何配置改动，直接升级即可。如果你曾遇到过「两次部署同时跑、结果互相覆盖」或「提交失败但报错看不出原因」，这一版就是为这两个场景准备的。
