---
lang: zh-CN
translationKey: xfmpress-cli
title: 命令行完全指南：create / dev / build / new / deploy / clean / info / doctor
date: 2026-11-21 10:20:00
updated: 2026-12-18 16:50:00
description: xfmpress 全部八个命令的选项、别名、安全边界与典型用法，含 0.4.27 新增的只读体检命令 xfm doctor
category: xfmpress
tags: [xfmpress, 教程]
series: xfmpress使用教程
---

本文覆盖 xfmpress 的全部八个命令，已按 **0.4.27** 更新。`deploy` 是 0.4.19 新增的第七个命令，0.4.20～0.4.23 补上了安全护栏；0.4.27 新增第八个命令 `doctor`，用于只读体检与 CI 诊断。

# 命令行一览

| 命令 | 说明 |
| --- | --- |
| `xfm create [目录]` | 创建站点，别名 `init` |
| `xfm dev [目录]` | 开发服务器，别名 `serve` / `server` / `preview` |
| `xfm build [目录]` | 生产构建，别名 `generate` / `gen` |
| `xfm new [布局] "标题"` | 新建内容：文章 / 页面 / 草稿 |
| `xfm deploy [目录]` | 按配置构建并部署（git 推远程分支 / local 同步本地目录），0.4.19 起 |
| `xfm clean [目录]` | 清理产物与缓存 |
| `xfm info [目录]` | 查看最终生效的配置与部署目标 |
| `xfm doctor [目录]` | 只读体检：Node、配置、主题、插件、模板变量、文案与死链；`--json` / `--no-links`，0.4.27 起 |

除 `new` 必须在站点根目录运行外，其余命令都接受 `[目录]` 参数指定站点路径，不传就是当前目录。全局选项：`-h` / `--help` 帮助，`-v` / `--version` 版本。命令名写错会给最接近的建议（`xfm buils` → "did you mean `xfm build`?"）。

## create：创建站点

```bash
xfm create my-blog --template=blog --title=站点名
```

- `--template=blog|docs`：blog 是博客模板，docs 是侧栏文档模板
- `--title=`：站点标题
- 判断「目录已是站点」的依据是配置文件存在，所以用 `.js` / `.cjs` / `.json` 配置的老站点不会被误覆盖；已存在的 `package.json` 会合并而不是覆盖
- 会写入 `.gitignore`（忽略 `node_modules/`、`dist/`、`.xfm/` 等）和三份默认脚手架，生成后的目录结构见[快速上手](/2026/11/21/xfmpress-quick-start/)

## dev：开发服务器

```bash
xfm dev --port=4173 --host=127.0.0.1
```

- `--port`：端口，默认 4173（也可在配置 `server.port` 里改）
- `--host=0.0.0.0`：让同网段设备访问
- 配置文件本身也在监听范围内，改 `xfm.config.mjs` 保存即重建，不需要重启；0.4.27 起使用 Markdown 解析缓存与变更队列，重建期间到达的编辑不会丢失
- 插件生成的文件（如 `search.json`、`sitemap.xml`）也由 dev 服务器提供，没有对应源路由时会回退到插件输出

## build：生产构建

```bash
xfm build --incremental    # 启用缓存（.xfm/cache.json）
xfm build --dev            # 等价于 --incremental，兼容旧用法
xfm build --drafts         # 包含草稿（覆盖 buildDrafts 配置）
xfm build --no-drafts      # 排除草稿
xfm build --scheduled      # 强制发布 date 在未来的文章
xfm build --no-scheduled   # 排除未来文章（默认行为）
```

注意：`date` 在未来的文章默认会被**暂缓发布**——不进页面、RSS、sitemap 与文章列表计数，到点自动发布；`dev` 模式下依然可见方便预览。构建日志会分别列出「缓存命中 N 页」与「未变化 N 个文件（内容一致，未重写）」，后者是写盘阶段的跳过统计。

## new：新建内容

```bash
xfm new "标题"                  # 文章（默认）
xfm new post "标题"             # 同上，显式写
xfm new page 标题               # 页面，自动写 layout: page.html 与 type: page
xfm new draft "标题"            # 草稿，自动写 draft: true
xfm new "标题" --dir=notes      # 指定子目录
xfm new "标题" --slug=my-post   # 指定 slug
xfm new "标题" --layout=page    # 用选项指定布局，等价于写在标题前
xfm new "标题" --draft          # 生成草稿
xfm new "标题" --force          # 同名覆盖（默认自动追加编号）
```

规则：

- **只给一个参数时它一定是标题**——`xfm new page` 建的是一篇标题叫 "page" 的文章，不是页面
- 多个参数不会截断，`xfm new 我的 文章` 标题就是「我的 文章」
- 初始内容取自站点的 `scaffolds/<布局>.md`；改一次之后所有 `xfm new` 都按它来，占位符是 `{{ title }}`、`{{ date }}`、`{{ layout }}`。缺写的 front-matter 字段（标题、布局、`type: page`、`draft`）会自动补齐
- 必须在站点根目录运行——在空目录里执行会直接报错，不会造出一个无法构建的文件

## deploy：构建并部署

0.4.19 起，`deploy` 配置块 + `xfm deploy` 把构建和发布合成一步，零依赖、不需要 CI 或推送脚本：

```js
// xfm.config.mjs
export default {
  deploy: { type: 'git', repo: 'git@github.com:user/repo.git', branch: 'gh-pages' },
  // deploy: { type: 'local', dest: '/var/www/site' },
};
```

- `type: 'git'`：把 `dist` 拷进 `.xfm/deploy` 临时仓库，做一次只含产物的孤儿提交后强推到远程分支（默认 `gh-pages`）；机器上没配 git 身份时自动用兜底身份
- `type: 'local'`：把 `dist` 镜像同步到**站点之外**的本地目录——变化覆盖、多余删除、空目录清理

```bash
xfm deploy                       # 先构建，再按配置发布
xfm deploy --dry-run             # 只打印计划，不构建、不写盘、不推送
xfm deploy --no-build            # 跳过构建，直接发布现有 dist
xfm deploy --message="发布说明"   # 自定义 git 提交信息
xfm deploy --force               # 确认强推 main / master / trunk 等源码分支
xfm deploy --keep                # local 模式保留目标目录里的多余文件
```

**安全边界**（0.4.20 起，写错配置也不出事）：

- `dest` 指向站点根、它的上下级、文件系统根或用户家目录时直接拒绝——旧行为里 `dest: '.'` 的误写曾一次删掉 99 个源文件
- `outDir` 不能是站点根或 `.xfm/`（后者会让 git 部署递归复制自己的临时仓库）
- git 模式强推 `main` / `master` / `trunk` 必须显式 `--force`，`repo` 指向站点自身也拒绝
- `--dry-run` 名副其实：跳过构建，不再偷写 `dist` 和缓存
- 同一站点同时只允许一个部署（`.xfm/deploy.lock` 文件锁，僵死进程自动清理），防止两次并发互删临时仓库

完整用法与排错见 [xfm deploy：一条命令完成构建与部署](/2026/11/29/xfmpress-deploy-command/) 和[部署教程](/2026/11/21/xfmpress-deploy/)。

## doctor：只读站点体检

```bash
xfm doctor                 # 检查当前站点
xfm doctor ./my-site       # 检查指定站点
xfm doctor --json          # 输出结构化结果，适合 CI
xfm doctor --no-links      # 跳过渲染和站内死链检查
```

检查 Node 版本、配置、输出目录、`site.base` / `site.url` 配对、主题能力清单、插件 API 与 peer 版本、内容目录、模板变量 lint、主题文案字典和站内死链。命令**不写 `dist/` 或 `.xfm/`**；任何检查项为 error 时退出码为 1，warning 不导致失败。`--no-links` 适合只需要快速检查配置与兼容性的场景。

## clean 与 info

```bash
xfm clean    # 删除 dist/ 与 .xfm/ 缓存（危险 outDir 会在删除前拒绝）
xfm info     # 显示配置文件命中、主题、内容/输出目录、插件与部署目标
```

- `xfm info` 会列出配置里显式声明的插件和 `package.json` 里自动发现的插件（自动的会标注「自动」）；0.4.21 起还会显示实际生效的部署目标：`git → repo#branch`、`local → /绝对路径`（带保留多余文件标记）或「未配置」。排查「配置没生效」「插件没加载」「deploy 目标写错」时，第一步永远是 `xfm info`
- `xfm clean` 从 0.4.22 起先校验再删除：`outDir` 指向站点根、祖先、文件系统根、家目录或 `.xfm/` 时直接拒绝，同一检查也保护 `build` 的输出环节

下一篇：[配置详解](/2026/11/21/xfmpress-config/)。
