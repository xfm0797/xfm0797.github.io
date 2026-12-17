---
lang: zh-CN
translationKey: src-desktop-frontend-html
title: 源码注释 D15｜frontend/index.html：五个 dialog 撑起整个桌面界面
date: 2026-12-17 19:40:00
description: 拆解 index.html：无边框标题栏与自绘窗口按钮、环境横幅的三个隐藏/显示分支、站点管理弹窗的四个标签页与内容编辑删除按钮、一键部署弹窗与两种部署表单、编辑器 dialog，以及 id 命名如何成为 Go 与 JS 之外的第三种契约。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`frontend/index.html` 是桌面端唯一的页面，224 行，零框架、零构建。它把整个界面分成六块：**自绘标题栏 + 首页（hero / 环境横幅 / 统计 / 站点卡片）+ 底部命令输出抽屉 + 五个 `<dialog>`（设置、输入框、站点管理、一键部署、编辑器）**。

## 它依赖谁

```html
<link rel="stylesheet" href="/style.css">
...
<script src="/app.js"></script>
```

只有两个外部资源，都是绝对路径——Wails 的 `AssetServer` 与 `ui.Handler()` 都把前端挂在根路径，用 `/style.css` 而不是相对路径，可以避免在 `/foo/` 这类路径下解析错位。

## 编写思路

1. **用原生 `<dialog>` 而不是自写遮罩**：焦点陷阱、Esc 关闭、`::backdrop`、`showModal()` 置顶层，浏览器全包了。五个弹窗统一用 `<form method="dialog">`，按钮的 `value` 就是 `dialog.returnValue`，JS 只监听 `close` 事件按 `returnValue === 'ok'` / `'save'` 决定是否执行。
2. **一个页面 + 显示开关**：站点管理里的四个标签页不是路由，是四个 `<section class="tab-panel" data-panel="...">`，JS 的 `switchTab` 切换 `hidden` 属性。
3. **模板由 JS 渲染**：站点卡片、文件列表、已装列表、统计数字都是空容器（`#siteGrid`、`#fileList`、`#themeList`、`#stats`），由 `app.js` 用字符串拼 HTML 写入 `innerHTML`。HTML 文件只提供**骨架与固定表单**。
4. **id 是唯一契约**：`app.js` 里大量 `$('xxx')` 直接取元素，没有 `data-*` 抽象层；改 id 等于改接口，必须两边一起动。

## 关键代码

### 1. 自绘标题栏与窗口按钮

```html
<header class="topbar" id="topbar">
  <div class="brand">
    <div class="brand-mark">xfm</div>
    ...
  </div>
  <div class="topbar-right">
    <span class="version-chip" id="versionChip">检测中…</span>
    <button class="icon-btn" id="settingsBtn" title="设置">⚙</button>
    <button class="icon-btn" id="refreshBtn" title="刷新">↻</button>
    <button class="icon-btn website-btn" id="websiteBtn" title="官方网站 · xfm.loc.cc" ...>...</button>
    <div class="window-controls" id="windowControls" hidden>
      <button class="win-btn" id="winMin" title="最小化">─</button>
      <button class="win-btn" id="winMax" title="最大化 / 还原">□</button>
      <button class="win-btn close" id="winClose" title="关闭">×</button>
    </div>
  </div>
</header>
```

`#windowControls` 初始 `hidden`，`app.js` 的 `setupWindowControls()` 在检测到 Wails 运行时（`window.runtime` 或绑定对象）后加上 `body.frameless` 类并取消隐藏。用浏览器打开 HTTP 调试模式时没有窗口控制，三个按钮不出现——同一个文件同时服务两种运行方式。

### 2. 首页 hero：新建站点右侧的「一键部署」

```html
<section class="hero">
  <div>
    <h1>我的站点</h1>
    <p id="workspaceLabel">工作区：—</p>
  </div>
  <div class="hero-actions">
    <button class="primary-btn" id="createBtn">＋ 新建站点</button>
    <button class="ghost-btn deploy-btn" id="quickDeployBtn"
      title="按站点管理里保存的部署配置，一键构建并发布站点">一键部署</button>
  </div>
</section>
```

`hero-actions` 是 v1.1.0 为放下两个按钮加的包裹层；`.deploy-btn` 在 `style.css` 里用描边 + 浅阴影做成次级主按钮，视觉上不抢「新建站点」但仍是明显的可点入口。

### 3. 环境横幅：三态一个容器

```html
<section class="env-banner" id="envBanner" hidden>
  <span class="env-dot"></span>
  <div class="env-text">
    <strong id="envTitle">运行环境</strong>
    <span id="envDetail"></span>
  </div>
  <button class="ghost-btn small" id="envAction" hidden>重新检测</button>
</section>
```

这一个元素承担「检测中（busy）/ 警告（warn）/ 错误（error）」三种状态，由 `renderEnv()` 切换 `className` 和 `#envTitle` / `#envDetail` 文案；`#envAction` 在警告时是「知道了」，在错误时是「重新检测」，由 JS 改文字，HTML 里只是占位。

### 4. 站点管理：四个标签页

```html
<div class="tabs" id="manageTabs">
  <button class="tab active" data-tab="packages">主题 / 插件</button>
  <button class="tab" data-tab="settings">站点设置</button>
  <button class="tab" data-tab="content">内容编辑</button>
  <button class="tab" data-tab="deploy">部署设置</button>
</div>

<section class="tab-panel" data-panel="content" hidden>
  <div class="panel-actions">
    <button class="primary-btn" id="newFromManage">＋ 新建文章 / 页面</button>
    <button class="ghost-btn" id="reloadFiles">刷新列表</button>
  </div>
  <div class="file-list" id="fileList"></div>
</section>

<section class="tab-panel" data-panel="deploy" hidden>
  <div class="deploy-form">
    <label class="setting-row">部署方式
      <select id="deployType">
        <option value="">未配置（关闭部署）</option>
        <option value="git">git · 推送到远程分支（GitHub Pages 等）</option>
        <option value="local">local · 同步到本地目录</option>
      </select>
    </label>
    <div id="deployGitFields" class="deploy-fields"> ... repo / branch / message ... </div>
    <div id="deployLocalFields" class="deploy-fields" hidden> ... dest / keep ... </div>
  </div>
  <p class="hint" id="deployHint"></p>
  <div class="panel-actions">
    <button class="primary-btn" id="saveDeploy">保存部署设置</button>
    <button class="ghost-btn" id="deployNowBtn">保存并立即部署</button>
  </div>
</section>
```

部署标签页把 git 和 local 两组输入都写在页面里，用 `#deployGitFields` / `#deployLocalFields` 的 `hidden` 切换，切换由 `deployType` 的 `change` 事件触发 `toggleDeployFields()`——不动态创建 DOM，回填表单时直接按 id 赋值即可。

内容编辑标签页里列表本身由 JS 生成，**每个条目右侧有两个按钮**：`data-action="file-edit"` 的「编辑」和 v1.1.0 新增的 `data-action="file-delete"` 的「删除」，删除按钮还带 `data-title` 用于确认弹窗里显示文章标题。

### 5. 一键部署弹窗

```html
<dialog id="deployDialog">
  <form method="dialog" id="deployForm">
    <h2>一键部署</h2>
    <label>选择站点<select id="deploySite"></select></label>
    <p class="dialog-note" id="deployTargetNote">—</p>
    <label class="check dialog-check"><input type="checkbox" id="deployDryRun"> 试运行（--dry-run）：只打印计划，不推送、不改动</label>
    <label class="check dialog-check"><input type="checkbox" id="deployForce"> 强制推送（--force）：部署分支为 main / master / trunk 时必须勾选</label>
    <div class="dialog-actions">
      <button value="cancel" class="ghost-btn">取消</button>
      <button value="ok" class="primary-btn" id="deployConfirm">开始部署</button>
    </div>
  </form>
</dialog>
```

`<select id="deploySite">` 的选项由 `openDeployDialog()` 用 `state.sites` 填充；`#deployTargetNote` 显示该站点已保存的部署目标，没有配置时 `#deployConfirm` 被禁用——「一键部署」不是绕过站点管理，而是读取它的配置。

### 6. 编辑器与输入框弹窗

```html
<dialog id="promptDialog">
  <form method="dialog" id="promptForm">
    <h2 id="promptTitle">新建</h2>
    <label id="promptLabel">名称<input id="promptInput" autocomplete="off"></label>
    <label id="promptSelectWrap" hidden>类型
      <select id="promptSelect">
        <option value="post">文章（post）</option>
        <option value="page">页面（page）</option>
        <option value="draft">草稿（draft）</option>
      </select>
    </label>
    ...
  </form>
</dialog>

<dialog id="editorDialog" class="editor-dialog">
  <div class="editor-head">
    <div class="editor-name"><strong id="editorName"></strong><span id="editorStatus"></span></div>
    <div class="editor-actions">
      <button class="ghost-btn" id="editorClose">关闭</button>
      <button class="primary-btn" id="editorSave">保存 (Ctrl+S)</button>
    </div>
  </div>
  <textarea id="editorArea" spellcheck="false" wrap="off"></textarea>
</dialog>
```

`promptDialog` 一个弹窗复用于「新建站点」「新建文章 / 页面」两种输入：「新建站点」隐藏 `#promptSelectWrap` 只填名称；「新建内容」显示类型下拉。`promptLabel` 的写法有点特殊——`<label>名称<input></label>` 里第一个子节点是文本节点，JS 用 `$('promptLabel').firstChild.textContent = label` 改标签文字，这就是为什么 `label` 文字必须直接写在标签里而不是包 `<span>`。

## 几个容易忽略的细节

- **`autocomplete="off"` 几乎挂在所有输入框上**：桌面 WebView 会记住历史输入并弹出下拉，对路径和标题输入是干扰。
- **`editorArea` 用 `wrap="off"`**：Markdown 长行不折行，配合 CSS 的等宽字体形成横向滚动的编辑器；`spellcheck="false"` 避免中文段落满是红色波浪线。
- **`<form method="dialog">` 里的取消按钮必须写 `value="cancel"`**：不写的话默认 `returnValue` 为空字符串，JS 里 `this.returnValue !== 'ok'` 也能兜住，但 `settingsDialog` 判断的是 `!== 'save'`，省略 value 会让取消按钮意外触发保存。
- **`#logDrawer` 不在 dialog 里**，是固定在底部的 `<div class="drawer">`：命令输出需要「弹窗打开时也能看到」，`z-index: 20` 高于 dialog 的顶层（顶层在文档流之后，但 `position: fixed` + z-index 仍可覆盖）。
- **没有 CSP meta**：Wails 生产模式下相对路径资源即可；`style.css` 里有 `color-mix()` 与 `backdrop-filter`，依赖系统 WebView 版本（WebView2 与 WKWebView 都已支持）。

## 相关阅读

- [源码注释 D16｜frontend/style.css](/2026/12/17/src-desktop-frontend-css/)
- [源码注释 D17｜frontend/app.js](/2026/12/17/src-desktop-frontend-js/)
- [XFM Desktop 桌面端教程](/2026/12/17/xfmpress-desktop/)
