---
lang: zh-CN
translationKey: xfmpress-v0-4-19
title: xfmpress v0.4.19：xfm deploy 一条命令完成构建与部署
date: 2026-11-29 21:00:00
description: 新增 deploy 配置块与 xfm deploy 命令——git 模式孤儿提交强推远程分支、local 模式镜像同步本地目录，四个共用选项；butterfly 主题从此随 npm 包分发。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.19 只加一样东西，但补的是从 Hexo 迁移过来最想念的拼图：**`xfm deploy`**——构建和发布合成一条命令，零依赖，不用手写推送脚本，也不必依赖 CI。完整用法教程见 [xfm deploy：一条命令完成构建与部署](/2026/11/29/xfmpress-deploy-command/)，这里记录版本本身的要点。

## 变了什么

### Added

- **`deploy` 配置块 + `xfm deploy` 命令**，两种目标：
  - `type: 'git'`（`repo` + 可选 `branch`，默认 `gh-pages`）：把 `dist` 拷进 `.xfm/deploy` 临时仓库，做一次只含构建产物的孤儿提交，强推到远程分支——经典 GitHub Pages 项目站流程；机器上没配 `git user.name/email` 时自动用兜底身份。
  - `type: 'local'`（`dest`）：把 `dist` 镜像同步到本地目录——有变化的文件重写、多余的文件删除、空目录清掉。
- **四个共用选项**：`--dry-run` 只打印计划不动任何东西；`--no-build` 直接发布已有 `dist`；`--message=` 自定义 git 提交信息；`--keep` 在 local 模式保留目标目录里的多余文件。
- **报错即示例**：配置缺字段时，错误信息直接给出可照抄的配置；`dest` 落在 `outDir` 内会被拒绝。
- **butterfly 主题随包分发**：npm 包首次带上 `default` / `docs` / `butterfly` 三套主题，`theme: 'butterfly'` 简写从此可用，见 [butterfly 主题](/2026/11/22/xfmpress-theme-butterfly/)。

## 升级要不要动手

不配 `deploy` 的话，0.4.19 的行为与 0.4.18 完全一致，升级零成本。想用新命令，加一段配置后跑 `xfm deploy` 即可；建议先 `xfm deploy --dry-run` 看一眼计划再动手。测试从 180 个增至 187 个。
