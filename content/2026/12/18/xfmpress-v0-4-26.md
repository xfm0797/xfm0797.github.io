---
lang: zh-CN
translationKey: xfmpress-v0-4-26
title: xfmpress v0.4.26：新增 company 与 enterprise 主题，收紧模板和输出目录安全边界
date: 2026-12-18 11:40:00
description: 新增企业官网与 B2B 产品目录两套独立主题；修复模板表达式访问 Node.js 运行时、Markdown 代码块语言名注入，以及 RSS/搜索产物不确定、响应式资源 base 前缀和开发服务器丢编辑等问题。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.26 是一次「主题 + 安全」双线更新：一方面带来 company、enterprise 两套面向企业网站的新主题，另一方面修掉了几个会直接影响站点安全和部署可靠性的问题。若你使用第三方主题，或把站点部署在 `/blog/` 这类子路径下，这一版值得优先升级。

## 两套新的企业主题

两套主题都以独立 npm 包发布，不随 xfmpress 核心包安装，也不会因为升级核心而被覆盖。

### xfmpress-theme-company

适合企业官网、产品介绍和业务展示：深蓝色首屏、纯 CSS 产品预览、产品矩阵、能力卡片、动态指标、解决方案、客户案例、新闻、行动号召与线索表单。

```bash
npm i -D xfmpress-theme-company
```

内容由 `site.*` 配置或 `data/*.json` 驱动，附带 favicon 系列、OG 卡片、封面与预览图。完整配置见 [company 主题安装与设置指南](/2026/12/17/xfmpress-theme-company/)。

### xfmpress-theme-enterprise

适合 B2B 产品目录，设计移植自 Hexo 的 `hexo-theme-xongyi`：顶栏与下拉导航、首屏搜索、分类和产品卡片、新闻与询盘侧栏、信任条、行动号召以及深色四栏页脚。

```bash
npm i -D xfmpress-theme-enterprise
```

分类名称、描述与图标由 `site.*` 配置，搜索页使用 `xfm-plugin-search` 生成的 `search.json`。完整配置见 [enterprise 主题安装与设置指南](/2026/12/17/xfmpress-theme-enterprise/)。

两套主题均提供 `examples/company/`、`examples/enterprise/` 可构建示例。核心包通过 `files` 排除它们，因此必须单独安装。

## 安全修复

### 模板表达式不能再访问 Node.js 运行时

过去模板的全局白名单混入了 `process`、`require`、`Function`、`globalThis`、`Buffer`、`eval`、定时器和 `fetch`。通过 npm 安装的主题若带有恶意表达式，构建时就可能读取环境变量或执行任意代码。

现在这些入口会在模板编译阶段被拒绝并抛出 `TemplateError`；`constructor`、`__proto__`、`prototype` 也在表达式和字符串字面量中一并拦截，堵上了原型链逃逸路径。

**影响：**正常的数据遍历、字符串处理和条件渲染不受影响，但依赖 Node.js 对象的自定义模板需要改写。模板应只消费站点数据；需要计算的数据请提前在配置、数据文件或插件中准备好。

### Markdown 代码块语言名不能再破坏 class 属性

代码围栏的语言名会写入 `<pre class="language-…">`。现在只保留 `[a-z0-9_+#.-]`，其余字符会被移除，避免恶意或拼写错误的语言名注入 HTML 属性。

## 稳定性修复

### RSS 与搜索索引可复现

- `feed.xml` 的 `<lastBuildDate>` 不再直接读取当前时间，而是优先使用 `SOURCE_DATE_EPOCH`，否则取全站最新的 `updated` / `date`。
- `search.json` 的 `generated` 采用相同策略。
- 内容没有变化时，重复构建不再改写这两个文件，便于缓存、校验和部署比对。

这一行为随 **xfm-plugin-rss 0.4.4** 与 **xfm-plugin-search 0.4.3** 发布。RSS 插件也支持顶层 `rss: { limit }`，与其它插件保持一致；原来的 `site.rss.limit` 继续可用。

### applyBase 覆盖更多资源属性

非 `/` 的 `site.base` 下，以下属性现在也会正确添加前缀：

- `srcset`、`data-src`、`data-srcset`
- `data-bg`
- 内联样式中的 `url(/…)`

此前只处理 `href`、`src`、`poster`、`action`，响应式图片、懒加载图片和背景图可能因此失效。前缀处理是幂等的，已经带 base 的路径不会重复添加，`//cdn` 等协议相对地址仍会跳过。

### 开发服务器不再丢掉构建期间的编辑

`xfm dev` 现在用 dirty 标记跟踪重建期间到达的修改，并追加一次构建。旧逻辑里，一次构建耗时超过防抖窗口时，新编辑可能被忽略；现在返回的 promise 会等包含调用方修改的那一轮完成。

## 升级建议

```bash
npm i -D xfmpress@latest xfm-plugin-rss@latest xfm-plugin-search@latest
```

然后按需安装两套新主题，并执行：

```bash
npx xfm build
npx xfm dev
```

如果你维护自定义主题，请重点检查是否在模板中直接使用了 Node.js 全局对象；如果站点使用了子路径部署，请验证响应式图片和背景图。其余修复均自动生效，无需修改配置。
