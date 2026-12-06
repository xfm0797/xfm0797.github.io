---
lang: zh-CN
translationKey: xfmpress-v0-4-20
title: xfmpress v0.4.20：xfm deploy 的安全护栏——写错 dest 不再能删掉源码
date: 2026-12-06 16:20:00
description: 本地部署曾会把 dest 里所有不在 dist 中的文件删掉，dest: '.' 手滑一次就能清空 99 个文件；0.4.20 给 deploy 加上目标目录、分支强推与 dry-run 三道护栏，并新增 --force。
category: 更新日志
tags: [xfmpress, 更新日志]
---

0.4.19 把 `xfm deploy` 做了出来，0.4.20 紧接着回答一个问题：「如果有人写错配置，最坏会发生什么？」答案相当严重——官方冒烟测试里，`dest: '.'` 手滑一次就能把站点源码和内容清掉 99 个文件。所以这一版把 deploy 的边界全部钉死。

## 变了什么

### Fixed

- **本地部署的目标目录护栏**：`dest` 指向站点根目录、它的任意祖先或后代、文件系统根、用户家目录时，直接拒绝并说明该指向哪里；`outDir` 也不许指向站点根或钻进 `.xfm/`——后者曾会让 git 部署把自己的临时仓库递归拷进产物里。
- **git 模式不许顺手强推源码分支**：`main` / `master` / `trunk` 需要显式加 `--force` 才允许强推；`repo` 指向站点本身也拒绝。
- **`--dry-run` 真的不写盘了**：之前它嘴上说「没改任何东西」，却仍会重写 `dist` 和增量缓存；现在名副其实。

### Added

- **`--force` 标志**：显式确认推送到源码分支的唯一途径。
- 五个针对上述护栏的回归测试（累计 191 个）。

## 升级要不要动手

用了 `xfm deploy` 的站点检查两件事：`dest` 与 `outDir` 不在站点目录树里；如果之前在推 `main` / `master` / `trunk`，现在需要 `--force`。没用 deploy 的站点这一版零影响。完整配置说明见 [部署教程](/2026/11/21/xfmpress-deploy/) 与 [xfm deploy 功能介绍](/2026/11/29/xfmpress-deploy-command/)。
