---
lang: en
translationKey: src-desktop-frontend-css
title: Source notes D16 | frontend/style.css: one set of variables, light and dark skins, and the frameless drag declaration
date: 2026-12-17 19:40:00
description: Reading style.css — design tokens in :root with prefers-color-scheme overrides, why --wails-draggable must sit on .topbar itself instead of a JS-added body class, native dialog and ::backdrop styling, the environment banner's pulse animation, layout grids and responsive breakpoints.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`frontend/style.css` is 499 lines of hand-written CSS, no preprocessor and no Tailwind. It defines a teal-accented visual system (`#0e9f8e`) covering the home screen, five dialogs, the editor and the command drawer. Two rules matter most because they are **tightly coupled to the Wails runtime**: the frameless window's drag region, and the forced hiding of `[hidden]`.

## What it depends on

No external fonts or icon libraries: typography uses the system stack (`"Segoe UI", "PingFang SC", "Microsoft YaHei", system-ui`), icons are characters in the HTML (⚙ ↻ ×) and one inline SVG (the globe on the website button). The frontend makes zero network requests and works offline.

## Design decisions

1. **Design tokens live in `:root`.** Colours, radius and shadow become `--bg / --surface / --ink / --muted / --line / --accent / --danger / --radius`; components reference variables only, so the dark theme just reassigns them inside `@media (prefers-color-scheme: dark)` instead of duplicating every component rule.
2. **Light and dark follow the system.** There is no manual toggle; `prefers-color-scheme` drives it, and the WebView inside the Wails window follows the OS switch.
3. **Hierarchy through three button tiers.** `.primary-btn` is a filled gradient (primary action), `.ghost-btn` an outline (secondary), `.action` / `.mini-btn` small (frequent card and list actions); destructive actions carry `.danger` and only turn red on hover.
4. **Minimal overrides for native dialogs.** `<dialog>` only gets radius, shadow, width and a `::backdrop` override from CSS; the overlay and positioning are not re-implemented.

## Key code

### 1. Design variables and the dark override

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
    --accent-dark: #6ee7d3;   /* lighter in dark mode because it is used where "dark text" would sit */
    --accent-soft: #173b36;
    --shadow: 0 10px 30px rgba(0, 0, 0, .25);
  }
}
```

Only nine variables are overridden; `--danger` and `--radius` stay. `--accent-dark` is darker than `--accent` in light mode and lighter in dark mode because it is used for text (chips, tags, hover states) and needs contrast against the matching background.

### 2. Page background: two radial gradients over a base colour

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

A teal glow top-left and a pale blue one top-right sit over the `BackgroundColour` passed to Wails (`#f4f8f7`); the gradients live on `body`, stay put while scrolling and give the white cards some depth.

### 3. Frameless title bar and the Wails drag declaration

```css
/* ---- frameless title bar / window controls ---- */
/* Wails scans computed styles for --wails-draggable at load time, so keep it
   on the element itself rather than behind a JS-added body class. */
.topbar { --wails-draggable: drag; user-select: none; }
.topbar button,
.topbar input,
.topbar .version-chip { --wails-draggable: no-drag; }
```

This is the easiest thing in the stylesheet to break: Wails scans computed styles at page load and reads `--wails-draggable` to decide which regions drag the window. Defining the drag variable only after JS adds a `frameless` class to `body` means Wails has already scanned and the window cannot be dragged. So these two rules are unconditional on `.topbar` — harmless in browser debug mode, immediately draggable in the Wails window. Buttons, inputs and the version chip are explicitly `no-drag`, otherwise clicking them would start a window drag.

### 4. Native dialog and ::backdrop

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

`width: min(480px, calc(100vw - 40px))` guarantees 20px margins on each side in a narrow window. Wide dialogs override it later:

```css
dialog.wide-dialog, dialog.editor-dialog { width: min(940px, calc(100vw - 40px)); max-width: none; padding: 0; overflow: hidden; }
dialog.editor-dialog { width: min(1100px, calc(100vw - 40px)); }
```

`padding: 0` because the site-management and editor dialogs handle their own header and body spacing, and lists need to scroll edge to edge.

### 5. Forcing `[hidden]`

```css
[hidden] { display: none !important; }
```

HTML's `hidden` attribute is only a browser-default `display: none`, and any author rule with `display: flex` (such as `.env-banner { display: flex }` or `.panel-actions`) outranks the default, so a "hidden" element stays visible. A global `[hidden] { display: none !important; }` makes every `el.hidden = true / false` in JS work without per-component `.xxx[hidden]` rules.

### 6. The three states of the environment banner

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

The warning amber `#e0b04a` is a literal rather than a variable because it reads clearly in both themes; errors use `--danger`; the busy state pulses the dot to say "working". The animation only touches `opacity` and `transform`, so it triggers no layout.

### 7. Layout and responsive rules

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

Stats stay at four columns (they fit at the 960px minimum window width); site cards wrap with `auto-fill + minmax(330px, 1fr)`. The under-760px rules mainly serve narrow browser debugging windows — the desktop window's `MinWidth: 960` never triggers them, but they cost nothing.

### 8. The editor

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

The font stack lists Latin monospace first (Cascadia Code ships with Windows Terminal, Consolas as fallback) and ends on `Microsoft YaHei` so Chinese characters line up; `tab-size: 2` matches common Markdown indentation. `outline: none` is fine because a focused textarea is the only interactive element in that dialog, so keyboard focus visibility is not lost.

## Details that are easy to miss

- **`color-mix(in srgb, var(--surface) 88%, transparent)`** appears in the `.topbar` background and hover borders and needs a fairly recent WebView (Chromium 111+ / Safari 16.2+); older system WebViews ignore the declaration and fall back to no background or the default border, which stays usable.
- **`.ghost-btn.deploy-btn` is deliberately a compound selector.** `.ghost-btn` is defined after `.deploy-btn`, so a bare `.deploy-btn` would lose its background to `.ghost-btn`'s `background: transparent`.
- **The drawer's `max-height: 46vh` with `position: fixed`** lets an internal `<pre>` scroll for long output without squeezing the home screen; being out of the flex flow, it does not shift the page when it appears.
- **`.toast` is fixed bottom-right with `z-index: 30`, above dialogs**, so a save confirmation inside a modal is still visible.
- **`dialog label { display: block }` is a global rule**, which the site-management `<label class="setting-row">` overrides later and more specifically with `display: flex`. Adding a new dialog form without remembering this will stack its controls vertically.

## Further reading

- [Source notes D15 | frontend/index.html](/en/2026/12/17/src-desktop-frontend-html/)
- [Source notes D17 | frontend/app.js](/en/2026/12/17/src-desktop-frontend-js/)
- [Source notes D01 | main.go](/en/2026/12/17/src-desktop-main/)
