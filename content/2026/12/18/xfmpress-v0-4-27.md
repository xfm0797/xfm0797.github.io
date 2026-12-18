---
lang: zh-CN
translationKey: xfmpress-v0-4-27
title: xfmpress v0.4.27：新增只读体检、模板严格模式与主题国际化，开发编辑改为增量更新
date: 2026-12-18 14:06:00
description: 新增 xfm doctor 只读体检与 JSON 输出、主题能力清单、模板严格模式和静态变量检查、插件 API 版本、主题文案国际化及搜索索引分片；开发模式缓存 Markdown 解析，并修复默认分享图 base 重复前缀。
category: 更新日志
tags: [xfmpress, 更新日志]
---

v0.4.27 把重点放在「更早发现问题」：新增一条只读的 `xfm doctor` 命令，一次检查 Node、配置、输出目录、主题、插件、模板变量、主题文案和站内死链。与此同时，模板严格模式、主题能力清单、主题文案国际化、插件 API 版本与搜索分片正式落地，开发模式也切换到了增量编辑。

## 新命令：xfm doctor

```bash
xfm doctor                 # 检查当前站点
xfm doctor ./my-site       # 检查指定站点
xfm doctor --json          # 输出结构化结果，适合 CI
xfm doctor --no-links      # 跳过渲染和死链检查
```

体检覆盖：

- Node.js 版本与站点配置；
- 输出目录，以及 `site.base` / `site.url` 的配对；
- 主题解析与 `theme.json` 能力清单；
- 插件加载、API 版本与 `peerDependencies`；
- 内容目录与模板变量静态检查；
- 主题文案字典；
- 站内死链。

命令**只读**：不会写入 `dist/` 或 `.xfm/`。任何检查项为 error 时退出码为 1，warning 不会导致失败。`runDoctor` 与 `satisfies` 也已从编程 API 导出；死链扫描复用插件规则，并尊重 `deadlinks.ignore`。

适合在本地升级前、CI 发布前各跑一次，把“构建成功但页面缺资源”变成可提前发现的诊断。

## 模板严格模式与变量 lint

默认情况下，未定义变量仍渲染为空字符串，保持兼容。开启严格模式后，模板读取上下文中不存在的根变量会立即抛出 `TemplateError`，报错包含模板名和变量名；主线程与 worker 池行为一致。

```js
export default {
  templates: { strict: true }
}
```

静态检查可在不执行模板的情况下报告未定义的根变量：

```js
const { lintTemplate } = require('xfmpress')

lintTemplate(source, 'index.html', { known: knownVariables })
```

`Theme#lint(known)` 则检查整套主题。扫描会忽略属性访问、对象字面量键、函数参数以及 `set` / `for` / `loop` 绑定，也支持注释和 `{% raw %}` 块。即使没有开启 strict，`xfm doctor` 也会把 lint 结果作为 warning 输出。

**建议：**老站点先跑 doctor 处理警告，再开启 strict；新站点可以在开发阶段直接启用。

## 主题能力与文案国际化

### theme.json 能力清单

主题现在可以声明 `capabilities` 与 `layouts`，不必再让引擎读取模板源码猜测能力：

```json
{
  "capabilities": {
    "listing": true,
    "taxonomy": true,
    "archives": true,
    "toc": true,
    "search": true,
    "darkMode": true,
    "i18n": ["zh-CN", "en"]
  },
  "layouts": {
    "index": "index.html",
    "post": "post.html"
  }
}
```

`Theme#capability(name)` 和 `Theme#has(name)` 供引擎与插件查询。没有清单的旧主题继续使用原有探测逻辑。六个内置主题均已提供 `theme.json`。

### 主题文案字典

主题可放置 `i18n/<lang>.json`，模板通过 `t('key', vars)` 读取：

```json
{
  "ui": {
    "previous": "上一页",
    "next": "下一页"
  }
}
```

```html
{{ t('ui.previous') }}
```

支持嵌套 JSON、扁平化点号键、`{n}` 占位符和前缀分组。缺失键按“精确匹配 → 大小写/下划线归一化 → 主语言前缀 → `zh-CN` → `en` → 键名本身”回退。

default、docs、butterfly 已提供中英字典，分页、目录、页脚、空状态、搜索面板和复制按钮等 UI 文案已迁移到 `t()`；基础布局也会向客户端脚本注入 `window.__XFM_I18N__`。doctor 会检查模板引用的键是否存在于所有已声明字典中。

## 插件 API 与共享 helper

插件现在声明 `apiVersion`，核心导出 `API_VERSION = 1`。版本不兼容或不是整数时，插件会在加载阶段被拒绝并给出明确错误；全部官方插件已声明 `apiVersion: 1`。

`site.helpers` 新增：

- `slugify(text, fallback)`：生成 slug；
- `html`：转义插值的标签模板，另有 `html.safe()`、`html.escape()`；
- `localDay(date)`：按本地日历取日期。

官方插件已复用这些 helper，不再各自复制转义和 slug 逻辑。编写插件时建议直接使用公共 helper，不要继续依赖 `xfm/lib/...` 内部路径。

## 搜索索引分片

`xfm-plugin-search` 新增 `search.shardSize`，默认 200 条：

```js
search: { shardSize: 200 }
```

超过阈值后，`search.json` 变成 v2 清单，条目写入 `search-0.json`、`search-1.json` 等分片，主题搜索面板按顺序拉取并显示进度。未超过阈值仍使用原来的 v1 单文件格式，旧面板兼容。设置为 `0` 或 `false` 可关闭分片。本能力随 **xfm-plugin-search 0.4.4** 发布。

## 更快的开发编辑

`xfm dev` 按内容 hash 缓存 Markdown 解析结果， rebuild 通过合并变更队列执行。在 300 页示例站点上，保存单文件的响应约为 **30–40 ms**，309 页中有 308 页命中解析缓存。正式构建路径不变，缓存只用于开发模式。

此外，主题模板现在直接书写不带 base 的根绝对 URL，由渲染出口统一执行一次 `applyBase()`。default、docs、butterfly 的 npm 包为 0.4.27，包含 `i18n/` 字典，并要求 `xfmpress >= 0.4.27`；nav、company、enterprise 暂未声明 i18n 能力。

## 修复

**xfm-plugin-seo 不再重复添加默认分享图的 base 前缀。** `site.helpers.imageUrl` 现在对 `site.base` 幂等，已经带前缀的路径不会再次拼接，SEO 插件也一次完成回退图片地址计算。

## 升级建议

```bash
npm i -D xfmpress@latest xfm-plugin-search@latest xfm-plugin-seo@latest
npx xfm doctor
npx xfm build
```

使用 default、docs 或 butterfly 独立主题包的站点，请同步升级到对应的 0.4.27。升级后先根据 doctor 结果修复模板与文案问题，再按需开启 `templates.strict`；搜索分片和插件 API 检查均自动生效。
