---
lang: zh-CN
translationKey: xfmpress-v0-4-25
title: xfmpress v0.4.25：四套官方主题拆分为独立 npm 包
date: 2026-12-17 09:50:00
description: default、docs、butterfly、nav 四套主题独立发布为 xfmpress-theme-* 包；安装后优先于内核副本，开发服务器也会监听主题包并触发热更新。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.25 把主题的发布与内核解耦：`default`、`docs`、`butterfly`、`nav` 四套官方主题现在都是独立 npm 包，内核仍保留同名副本作为回退。本次没有引入新的模板语法或配置字段，重点是把主题的安装、升级与开发体验理顺。

## 变了什么

### Changed

- **四套主题独立发布 npm 包**：`xfmpress-theme-default`、`xfmpress-theme-docs`、`xfmpress-theme-butterfly`、`xfmpress-theme-nav`。按需安装后，配置继续使用短名，例如 `theme: 'butterfly'`。
- **已安装的主题包优先于内核副本**：主题解析先看站点内路径，再看已安装的 `xfmpress-theme-*` 包，最后才回退到内核自带副本。已有站点不安装这些包也能照常构建，行为不变；今后新增主题将只通过 npm 发布，不再随内核一起分发。
- **开发服务器监听已安装的主题包**：编辑 `xfmpress-theme-*` 包里的模板或 CSS 时，`xfm dev` 同样能触发热更新，不必为了实时预览把主题复制回站点目录。

## 升级要不要动手

**现有站点无需改配置，也不用额外安装主题包。** 升级内核后仍会使用内置副本。

如果你希望独立升级某一套主题，安装对应包即可：

```bash
npm i -D xfmpress-theme-default
# 或按需选择 docs / butterfly / nav
```

配置不用改成包名，继续写短名：

```js
export default {
  theme: 'default',
};
```

站点 `themes/` 目录里的定制主题仍然优先；已安装的主题包则优先于内核副本。若要固定内核行为，不安装主题包就是最省心的方式。
