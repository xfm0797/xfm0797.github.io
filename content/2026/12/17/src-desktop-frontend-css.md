---
lang: zh-CN
translationKey: src-desktop-frontend-css
title: 源码注释 D16｜frontend/style.css：一套变量、深浅两套皮肤、无边框标题栏的拖动声明
date: 2026-12-17 19:40:00
description: 拆解 style.css：:root 设计变量与 prefers-color-scheme 暗色覆盖、--wails-draggable 为什么必须写在 .topbar 自身而不是 JS 加的 body 类上、原生 dialog 与 ::backdrop 的样式、环境横幅的脉冲动画、以及布局栅格与响应式断点。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`frontend/style.css` 是 499 行的手写样式，没有预处理器、没有 Tailwind。它定义了一套以青绿色 `#0e9f8e` 为主色的视觉体系，覆盖首页、五个弹窗、编辑器与命令抽屉。最值得注意的是两条**和 Wails 运行时强相关**的规则：无边框窗口的拖动区域，以及 `[hidden]` 的强制隐藏。

## 它依赖谁

它不依赖任何外部字体或图标库：字体走系统栈（`"Segoe UI", "PingFang SC", "Microsoft YaHei", system-ui`），图标是 HTML 里的字符（⚙ ↻ ×）和一段内联 SVG（官方网站按钮的地球）。这样整个前端零网络请求，离线可用。

## 编写思路

1. **设计令牌集中在 `:root`**：颜色、圆角、阴影都起成 `--bg / --surface / --ink / --muted / --line / --accent / --danger / --radius`，组件只引用变量，暗色主题只需在 `@media (prefers-color-scheme: dark)` 里重新赋值，不用写两遍组件样式。
2. **明暗跟随系统**：没有手动切换开关，直接用 `prefers-color-scheme`；Wails 窗口嵌入 WebView，系统切换深色时窗口会跟着变。
3. **视觉层级靠三档按钮**：`.primary-btn` 渐变实心（主操作）、`.ghost-btn` 描边（次操作）、`.action` / `.mini-btn` 小号（卡片和列表里的频繁操作），危险操作用 `.danger` 只在 hover 时变红，平时不刺眼。
4. **原生弹窗尽量少覆盖**：`<dialog>` 只用 CSS 改圆角、阴影、宽高与 `::backdrop`，不自己实现遮罩与定位。

## 关键代码

### 1. 设计变量与暗色覆盖

```css
:root {
  --bg: #f4f8f7;
  --surface: #ffffff;
  --surface-2: #f8fbfa;
  --ink: #172b2a;
  --muted: #6b827f;
  --line: #dceae7;
  --accent: #0e9f8e;
  --accent-dark: #087d70;
  --accent-soft: #e3f5f1;
  --danger: #d2544f;
  --shadow: 0 10px 30px rgba(19, 74, 68, .08);
  --radius: 16px;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0d1717;
    --surface: #142322;
    --surface-2: #182b29;
    --ink: #e6f2f0;
    --muted: #8aa5a1;
    --line: #25403c;
    --accent: #3dd6bf;
    --accent-dark: #6ee7d3;   /* 暗色下反过来更亮，因为它用在“深色文字”位置 */
    --accent-soft: #173b36;
    --shadow: 0 10px 30px rgba(0, 0, 0, .25);
  }
}
```

暗色只覆盖了 9 个变量，`--danger` 与 `--radius` 不变。`--accent-dark` 在亮色里比 `--accent` 深、在暗色里比 `--accent` 浅，因为它用于文字（芯片、标签、悬停态），要在对应背景上保持对比度。

### 2. 页面背景：两层径向渐变叠底色

```css
body {
  margin: 0;
  min-height: 100vh;
  font-family: "Segoe UI", "PingFang SC", "Microsoft YaHei", system-ui, sans-serif;
  color: var(--ink);
  background:
    radial-gradient(1100px 420px at 12% -8%, rgba(62, 214, 191, .18), transparent 60%),
    radial-gradient(900px 380px at 92% -4%, rgba(88, 158, 239, .12), transparent 60%),
    var(--bg);
}
```

左上青绿、右上淡蓝两团光晕来自 Wails 窗口参数里的 `BackgroundColour`（`#f4f8f7`）加上 CSS 渐变；渐变写在 `body` 上，滚动时保持固定，给白底卡片一点层次。

### 3. 无边框标题栏与 Wails 拖动声明

```css
/* ---- frameless title bar / window controls ---- */
/* Wails scans computed styles for --wails-draggable at load time, so keep it
   on the element itself rather than behind a JS-added body class. */
.topbar { --wails-draggable: drag; user-select: none; }
.topbar button,
.topbar input,
.topbar .version-chip { --wails-draggable: no-drag; }
```

这是整份样式里最容易被改坏的地方：Wails 在页面加载时扫描计算样式，读 `--wails-draggable` 决定哪些区域可以拖动窗口。如果在 JS 里给 `body` 加 `frameless` 类之后再定义拖动变量，Wails 已经扫描完了，窗口就拖不动。所以这两条规则无条件写在 `.topbar` 上——浏览器调试模式下没有影响，Wails 窗口下立刻可拖。按钮、输入框、版本芯片显式设为 `no-drag`，否则点它们会变成拖窗口。

### 4. 原生 dialog 与 ::backdrop

```css
dialog {
  border: 1px solid var(--line);
  border-radius: 18px;
  padding: 26px;
  width: min(480px, calc(100vw - 40px));
  background: var(--surface);
  color: var(--ink);
  box-shadow: 0 24px 70px rgba(0, 0, 0, .3);
}
dialog::backdrop { background: rgba(8, 24, 22, .45); backdrop-filter: blur(3px); }
```

`width: min(480px, calc(100vw - 40px))` 保证窄窗口下两侧仍有 20px 边距。宽弹窗在后面的规则里覆盖：

```css
dialog.wide-dialog, dialog.editor-dialog { width: min(940px, calc(100vw - 40px)); max-width: none; padding: 0; overflow: hidden; }
dialog.editor-dialog { width: min(1100px, calc(100vw - 40px)); }
```

`padding: 0` 是因为站点管理和编辑器弹窗自己负责头部与内容的留白，表格/列表需要贴边滚动。

### 5. `[hidden]` 的强制隐藏

```css
[hidden] { display: none !important; }
```

HTML 的 `hidden` 属性默认只是 `display: none`，但任何作者样式里的 `display: flex`（比如 `.env-banner { display: flex }`、`.panel-actions`）优先级都高于浏览器默认样式，元素就会「hidden 了却还显示」。全局 `[hidden] { display: none !important; }` 让 JS 里所有 `el.hidden = true / false` 都生效，不需要为每个组件写 `.xxx[hidden]` 规则。

### 6. 环境横幅的三种状态

```css
.env-banner { display: flex; align-items: center; gap: 12px; ... }
.env-banner.busy .env-dot { animation: env-pulse 1s ease-in-out infinite; }
.env-banner.warn { border-color: #e0b04a; }
.env-banner.warn .env-dot { background: #e0b04a; }
.env-banner.error { border-color: var(--danger); }
.env-banner.error .env-dot { background: var(--danger); }
.env-banner.error .env-text span { color: var(--danger); }
@keyframes env-pulse { 0%, 100% { opacity: 1; transform: scale(1); } 50% { opacity: .35; transform: scale(.8); } }
```

警告用固定的琥珀色 `#e0b04a` 而不是变量，是因为它在深浅两套主题下都清晰；错误用 `--danger`；检测中用圆点脉冲动画表示「正在进行」。动画只改 `opacity` 和 `transform`，不触发重排。

### 7. 布局与响应式

```css
.stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; }
.site-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(330px, 1fr)); gap: 18px; }

@media (max-width: 760px) {
  .topbar { padding: 0 16px; }
  .shell { padding: 24px 16px 60px; }
  .stats { grid-template-columns: repeat(2, 1fr); }
  .hero { align-items: flex-start; flex-direction: column; }
}
```

统计卡固定四列（最小窗口 960px 下仍放得下），站点卡片用 `auto-fill + minmax(330px, 1fr)` 自动换行。760px 以下的规则主要服务浏览器调试模式把窗口拉窄的场景，桌面窗口 `MinWidth: 960` 不会触发，但聊胜于无。

### 8. 编辑器

```css
#editorArea {
  display: block; width: 100%; height: min(70vh, 640px);
  border: 0; outline: none; resize: none;
  padding: 20px 22px 28px;
  background: var(--surface-2); color: var(--ink);
  font: 13px/1.7 "Cascadia Code", "Consolas", "SFMono-Regular", "Microsoft YaHei", monospace;
  tab-size: 2;
}
```

字体栈先英文等宽（Cascadia Code 是 Windows Terminal 自带、Consolas 兜底），最后落回 `Microsoft YaHei` 保证中文等宽对齐；`tab-size: 2` 让 Tab 缩进和 Markdown 常见写法一致。`outline: none` 能去掉是因为 textarea 处于焦点时唯一可交互元素，没有键盘焦点的可见性损失。

## 几个容易忽略的细节

- **`color-mix(in srgb, var(--surface) 88%, transparent)`** 用在 `.topbar` 背景和 hover 边框上，需要较新的 WebView（Chromium 111+ / Safari 16.2+）；旧系统 WebView 会忽略该声明，回退到无背景或默认边框，不影响可用性。
- **`.ghost-btn.deploy-btn` 特意写成复合选择器**：`.ghost-btn` 定义在 `.deploy-btn` 之后，若只写 `.deploy-btn` 就会被 `.ghost-btn` 的 `background: transparent` 覆盖。
- **抽屉 `.drawer` 的 `max-height: 46vh` 与 `position: fixed`**：输出很长时内部 `<pre>` 滚动，不挤压首页内容；它不在 flex 流里，所以页面不会因为抽屉出现而跳动。
- **`.toast` 固定右下、`z-index: 30` 高于 dialog**：弹窗里保存成功也能看到提示。
- **`dialog` 的 `label { display: block }`** 是全局规则，所以站点管理里那些 `<label class="setting-row">` 会被覆盖成 `display: flex`（规则更靠后、更具体）；如果新加弹窗内表单忘了这一点，控件会竖直堆叠。

## 相关阅读

- [源码注释 D15｜frontend/index.html](/2026/12/17/src-desktop-frontend-html/)
- [源码注释 D17｜frontend/app.js](/2026/12/17/src-desktop-frontend-js/)
- [源码注释 D01｜main.go](/2026/12/17/src-desktop-main/)
