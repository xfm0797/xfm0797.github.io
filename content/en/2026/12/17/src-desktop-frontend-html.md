---
lang: en
translationKey: src-desktop-frontend-html
title: Source notes D15 | frontend/index.html: five dialogs hold the whole desktop interface
date: 2026-12-17 19:40:00
description: Reading index.html — the frameless title bar and custom window buttons, the environment banner's three states, the four tabs in site management including the content delete button, the one-click deploy dialog with its two deploy forms, the editor dialog, and how element ids form a third contract alongside Go and JS.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`frontend/index.html` is the desktop app's only page: 224 lines, zero frameworks, zero build. It splits the interface into six parts: **a custom title bar + home (hero / environment banner / stats / site cards) + a bottom command-output drawer + five `<dialog>` elements (settings, prompt, site management, one-click deploy, editor)**.

## What it depends on

```html
<link rel="stylesheet" href="/style.css">
...
<script src="/app.js"></script>
```

Just two external resources, both absolute paths. Wails's `AssetServer` and `ui.Handler()` both mount the frontend at the root; using `/style.css` rather than a relative path avoids misresolution under `/foo/`-like paths.

## Design decisions

1. **Native `<dialog>` instead of a hand-written overlay.** Focus trapping, Esc to close, `::backdrop`, top-layer `showModal()` — the browser does it all. All five dialogs use `<form method="dialog">`, where each button's `value` becomes `dialog.returnValue`; JS listens for `close` and decides from `returnValue === 'ok'` / `'save'` whether to act.
2. **One page with visibility switches.** The four tabs in site management are not routes but four `<section class="tab-panel" data-panel="...">` elements, and `switchTab` in JS toggles `hidden`.
3. **Templates are rendered by JS.** Site cards, file lists, installed package lists and stats are empty containers (`#siteGrid`, `#fileList`, `#themeList`, `#stats`) filled with HTML strings via `innerHTML`. The HTML file supplies **the skeleton and fixed forms**.
4. **Ids are the only contract.** `app.js` grabs elements with `$('xxx')` everywhere, with no `data-*` abstraction; changing an id changes the interface and both sides must move together.

## Key code

### 1. Custom title bar and window buttons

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

`#windowControls` starts `hidden`; `setupWindowControls()` in `app.js` adds the `body.frameless` class and unhides it once a Wails runtime (`window.runtime` or the binding object) is detected. Opened in a browser through the HTTP debug mode there are no window controls and the three buttons stay hidden — the same file serves both modes.

### 2. Home hero: "One-click deploy" next to "New site"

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

`hero-actions` is the wrapper added in v1.1.0 to hold two buttons; `.deploy-btn` in `style.css` uses an outline plus a soft shadow to read as a secondary primary action — it does not fight "New site" but is still clearly clickable.

### 3. Environment banner: three states, one container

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

This single element covers all three states — busy / warning / error — with `renderEnv()` switching `className` and the `#envTitle` / `#envDetail` text; `#envAction` reads "知道了" for a warning and "重新检测" for an error, rewritten by JS while HTML only holds the placeholder.

### 4. Site management: four tabs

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

The deploy tab puts both git and local input groups in the page and switches them with `hidden` on `#deployGitFields` / `#deployLocalFields`; the change is driven by `toggleDeployFields()` on the `deployType` `change` event. No dynamic DOM creation, so populating the form is just assignment by id.

The file list in the content tab is generated by JS; **each row has two buttons on the right**: `data-action="file-edit"` ("edit") and, new in v1.1.0, `data-action="file-delete"` ("delete"), the latter carrying `data-title` so the confirmation dialog can name the post.

### 5. One-click deploy dialog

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

The options in `<select id="deploySite">` are filled by `openDeployDialog()` from `state.sites`; `#deployTargetNote` shows the site's saved deploy target and `#deployConfirm` is disabled when none is configured — one-click deploy does not bypass site management, it reads its config.

### 6. Prompt and editor dialogs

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

`promptDialog` is reused for both "new site" and "new post / page": the first hides `#promptSelectWrap` and asks only for a name, the second shows the type dropdown. The `promptLabel` markup is slightly unusual — in `<label>名称<input></label>` the first child is a text node, and JS sets its `textContent` via `$('promptLabel').firstChild.textContent = label`; that is why the label text must sit directly inside the label rather than inside a `<span>`.

## Details that are easy to miss

- **`autocomplete="off"` on nearly every input.** A desktop WebView remembers past entries and pops a dropdown, which gets in the way for paths and titles.
- **`editorArea` uses `wrap="off"`.** Long Markdown lines do not wrap, giving a horizontally scrolling editor with the monospace font from CSS; `spellcheck="false"` avoids red squiggles all over Chinese paragraphs.
- **The cancel button inside `<form method="dialog">` must say `value="cancel"`.** Without it `returnValue` is an empty string; `this.returnValue !== 'ok'` still protects the prompt and deploy dialogs, but `settingsDialog` checks `!== 'save'`, so omitting the value would make cancel trigger a save.
- **`#logDrawer` is not inside a dialog** but a fixed `<div class="drawer">` at the bottom: command output must stay visible while a dialog is open, and `z-index: 20` lifts it above.
- **No CSP meta.** Relative assets suffice in Wails production mode; `style.css` uses `color-mix()` and `backdrop-filter`, which rely on the system WebView version (WebView2 and WKWebView both support them).

## Further reading

- [Source notes D16 | frontend/style.css](/en/2026/12/17/src-desktop-frontend-css/)
- [Source notes D17 | frontend/app.js](/en/2026/12/17/src-desktop-frontend-js/)
- [XFM Desktop guide](/en/2026/12/17/xfmpress-desktop/)
