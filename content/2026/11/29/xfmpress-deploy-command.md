---
lang: zh-CN
translationKey: xfmpress-deploy-command
title: xfm deploy：一条命令完成构建与部署（xfmpress 0.4.19）
date: 2026-11-29 20:30:00
updated: 2026-12-18 16:50:00
description: 0.4.19 新增 deploy 命令——git 模式孤儿提交强推远程分支、local 模式同步本地目录，--dry-run 先看计划再动手；npm 包也首次带上 butterfly 主题
category: xfmpress
tags: [xfmpress, 部署]
---

本文介绍 0.4.19 引入的 **`xfm deploy`**，并已按 xfmpress 0.4.27 核对当前用法。它把构建和发布合成一条命令，零依赖，不需要手写推送脚本，也不依赖 GitHub Actions。0.4.20～0.4.23 补充的目标目录、分支、dry-run 与并发锁护栏至今仍然适用；0.4.27 新增的 `xfm doctor` 可在部署前做只读体检。

```bash
xfm deploy          # 构建 + 按 deploy 配置发布
xfm deploy --dry-run   # 只打印计划，不动任何东西
```

## 两种部署目标

配置写在 `xfm.config.mjs` 顶层新的 `deploy` 字段里，两种类型：

**`type: 'git'`——推到远程分支**（GitHub Pages 项目站的经典玩法）：

```js
export default {
  deploy: {
    type: 'git',
    repo: 'git@github.com:user/repo.git',
    branch: 'gh-pages',        // 缺省就是 gh-pages
  },
};
```

执行时把 `dist/` 拷进 `.xfm/deploy` 下的临时仓库，做成一个**孤儿提交**——提交里只有构建产物，不带源码历史，所以远程分支始终干净；然后强推到远程分支。没配 `git user.name/email` 的机器（比如 CI 容器）会自动用兜底身份提交，不会再因为缺身份而失败。

**`type: 'local'`——同步到本地目录**（自有服务器、Nginx 静态目录）：

```js
export default {
  deploy: {
    type: 'local',
    dest: '/var/www/site',
  },
};
```

同步语义是「镜像」：有变化的文件覆盖写入，目标目录里多出来的文件删除，空目录清理。适合配一条 shell 别名，`xfm deploy && systemctl reload nginx` 一气呵成。

## 四个共用选项

| 选项 | 作用 |
| --- | --- |
| `--dry-run` | 只打印将要做的事（会写哪些文件、删哪些、推到哪），不实际执行 |
| `--no-build` | 跳过构建，直接部署现有 `dist/`——刚构建完想换个目标再发一次时用 |
| `--message=` | 自定义 git 模式的提交信息 |
| `--keep` | local 模式保留目标目录里的多余文件，不做镜像删除 |

`--dry-run` 值得养成习惯：git 模式是**强推**，先看一眼计划再动手总是对的。

## 防呆与报错

两处值得点名的细节：

- **`dest` 在 `outDir` 内部直接拒绝**——把产物同步进产物自己，这种配置错误会在校验阶段拦下，而不是同步到一半把源文件删了；
- **配置缺失或字段写错时，报错信息直接给出可照抄的配置示例**。不配 `deploy` 就跑 `xfm deploy`，看到的是两行现成的示例（git 一行、local 一行），复制进配置改两个值就能跑。

## 这个包里还悄悄多了 butterfly

0.4.19 的 npm 包第一次把三套主题全带上了：`themes/` 下现在是 `default`、`docs`、`butterfly`。也就是说之前[介绍 butterfly 主题](/2026/11/22/xfmpress-theme-butterfly/)时提到的「要从仓库手动拷目录」这步可以删了——直接 `theme: 'butterfly'` 简写就能用，主题解析的简写补齐逻辑终于有了用武之地。

## 升级

```bash
npm i -D xfmpress@latest
```

不配 `deploy` 字段则行为与 0.4.18 完全一致，现有配置和 CI 不用动。测试从 180 个涨到 187 个：normalize 校验、syncLocal 的计数/dry-run/keep、deployGit 对本地裸仓库的端到端推送、dry-run 不推送、runDeploy 端到端与错误分支，都是围绕 deploy 补的。

部署方式的完整对比（GitHub Actions、Netlify、Vercel、Nginx、对象存储）还是看[构建与部署](/2026/11/21/xfmpress-deploy/)那篇教程；`xfm deploy` 是其中「推分支」和「同步目录」两条路的一键化版本。
