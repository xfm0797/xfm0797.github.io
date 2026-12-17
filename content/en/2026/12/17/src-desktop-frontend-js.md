---
lang: en
translationKey: src-desktop-frontend-js
title: Source notes D17 | frontend/app.js: one frontend, two transports, all the interactions of five dialogs
date: 2026-12-17 19:40:00
description: Reading app.js — how api() supports both Wails bindings and an HTTP fallback, environment polling and banner states, site cards and event delegation, rendering and actions for the four management tabs, stale-response guards in the deploy dialog, editor dirty tracking and Ctrl+S, and idempotent setup of the frameless window controls.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

At 772 lines, `frontend/app.js` is the largest frontend file and the only place with logic. In the plainest style (IIFE + `var` + HTML string templates + `async/await`) it stitches together the home screen, site management, content editing, deploy settings, one-click deploy, the editor, the environment check and the frameless window. **No framework and no bundler**: Wails and the browser debug mode load the very same file.

## What it depends on

```js
(function () {
  'use strict';

  var state = null;          // latest /api/state snapshot
  var detail = null;         // SiteDetail of the current site
  var managePath = '';       // path of the site being managed
  var editorState = null;    // { mode, path, rel, original, dirty }
  var pendingPrompt = null;  // callback after promptDialog confirms
  var envPollTimer = null;
  var lastEnvBusy = false;   // detects "the check just finished" to fire a toast once
  var envWarnDismissed = false;
  var deployTargetDetail = null;

  var OFFICIAL_SITE = 'https://xfm.loc.cc';
  var $ = function (id) { return document.getElementById(id); };
  var esc = function (value) {
    return String(value == null ? '' : value).replace(/[&<>"']/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];
    });
  };
```

All module state lives in these few variables: no store, no event bus. Every state change is "mutate state/detail → call the matching render function".

## Design decisions

1. **One `api(path, body)` covers two transports.** Inside the Wails window `window.go.main.App` exists and calls go through bound methods; in a browser there is no binding and it falls back to `fetch(path)`. Business code only knows URL paths, matching the HTTP routes in `server.go` one to one.
2. **Render functions are plain.** `renderStats`, `renderSites`, `renderPackages`, `renderFiles` and `renderDeploy` read `state` / `detail` and rewrite a container's `innerHTML` wholesale; after any interaction the fixed pattern is `await refreshDetail(); await load();` — the first refreshes the dialog, the second the home cards.
3. **Event delegation.** Buttons inside lists are not bound individually; a single `click` listener on `document` finds `[data-action]` and dispatches on `dataset`. Re-rendering needs no rebinding.
4. **Only changed fields are submitted.** `saveFields` compares against `detail.fields` and sends only what changed, so the message can name exactly which fields were saved.
5. **Confirmations use `window.confirm`.** Deleting a post, uninstalling a package, cleaning a site, closing an editor with unsaved changes — all native confirms, no extra dialog component.

## Key code

### 1. api: mapping paths to bound methods

```js
function bindings() {
  return (window.go && window.go.main && window.go.main.App) || null;
}

async function api(path, body) {
  var b = bindings();
  if (b) {
    switch (path) {
      case '/api/state':
      case '/api/refresh': return b.GetState();
      case '/api/settings': return b.SaveSettings(body.workspace, body.cliHint);
      case '/api/build': return b.BuildSite(body.path, body.flags || '');
      ...
      case '/api/content/delete': return b.DeleteContent(body.path, body.rel);
      case '/api/site/deploy': return b.SaveDeploySettings(body.path, JSON.stringify(body.deploy || {}));
      case '/api/deploy': return b.DeploySite(body.path, JSON.stringify(body.options || {}));
      case '/api/env/repair': return b.RepairEnv();
    }
  }
  // HTTP fallback for browser debugging.
  var options = body === undefined
    ? { method: 'GET' }
    : { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) };
  var response = await fetch(path, options);
  return response.json();
}
```

If a path is missing from the `switch`, Wails falls through to `fetch` — and when `window.go` exists Wails does not serve real HTTP, so the request fails. **Adding one backend method therefore touches three places**: `app.go`, the `wailsjs` binding files, and this `switch`, plus the route in `server.go` if browser debugging should support it.

### 2. Startup: bind the UI, then wait for Wails bindings

```js
bind();
waitForBindings().then(function () { setupWindowControls(); return load(); });
```

`bind()` only attaches event listeners and calls no backend method, so it can run before bindings exist. `waitForBindings()` polls for `window.go.main.App` every 50ms for up to 3 seconds (60 tries); once available it calls `setupWindowControls()` (deciding whether to show the custom title-bar buttons) and `load()` for the first state fetch.

### 3. Environment check: polling and the three-state banner

```js
function scheduleEnvPoll() {
  if (envPollTimer) return;
  envPollTimer = setTimeout(async function () {
    envPollTimer = null;
    try {
      state = await api('/api/state');
      render();
      renderEnv();
      if (state.env && state.env.busy) scheduleEnvPoll();   // still running: queue the next poll
    } catch (e) {
      scheduleEnvPoll();                                     // one failed poll does not stop polling
    }
  }, 900);
}

function renderEnv() {
  var env = (state && state.env) || {};
  var banner = $('envBanner');
  var wasBusy = lastEnvBusy;
  if (env.busy) {
    lastEnvBusy = true;
    banner.hidden = false;
    banner.className = 'env-banner busy';
    $('envTitle').textContent = '正在准备运行环境';
    $('envDetail').textContent = env.message || '正在检测 Node.js 与 xfmpress…';
    $('envAction').hidden = true;
    return;
  }
  lastEnvBusy = false;
  if (env.error) {
    ...
    if (wasBusy) toast(env.error, true);   // toast only on the busy → failed edge
    return;
  }
  if (env.warning && !envWarnDismissed) { ... if (wasBusy) toast(env.warning, false); return; }
  banner.hidden = true;
  if (wasBusy && env.ready) toast('运行环境已就绪：xfmpress ' + (env.cliVersion || ''));
}
```

`lastEnvBusy` is edge detection: polling runs every second, and toasting on every ready state would fire repeatedly; the toast only appears on the `busy → not busy` transition. `envWarnDismissed` is a local flag set when "知道了" is clicked, so a dismissed warning stays hidden on later polls.

### 4. Site cards and event delegation

```js
var actions = [
  ['manage', '站点管理', ''], ['build', '构建', ''], [dev ? 'stop' : 'dev', dev ? '停止预览' : '预览', ''],
  ['new', '新建内容', ''], ['info', '信息', ''], ['open', '打开目录', ''], ['clean', '清理', 'danger']
].map(function (action) {
  return '<button class="action ' + action[2] + '" data-action="' + action[0] +
    '" data-path="' + esc(site.path) + '">' + action[1] + '</button>';
}).join('');
```

```js
document.addEventListener('click', function (event) {
  var button = event.target.closest('[data-action]');
  if (!button) return;
  var action = button.dataset.action;
  if (action === 'pkg-uninstall' || action === 'theme-use' || action === 'file-edit' || action === 'file-delete') {
    manageAction(button);
    return;
  }
  if (action === 'clean' && !window.confirm('确定清理该站点的输出目录？')) return;
  perform(action, button.dataset.path, button.dataset.url);
});
```

The split on `data-action`: those four go to `manageAction` because they happen inside the site-management dialog and depend on `managePath`; everything else targets a site card and takes the path from the button's own `data-path`. `closest` makes clicks on nested text or child elements still match.

### 5. Site management: four sections loaded at once

```js
async function openManage(path) {
  managePath = path;
  detail = await api('/api/site/detail', { path: path });
  renderDetail();
  manageLog('');
  switchTab('packages');
  $('manageDialog').showModal();
}

function renderDetail() {
  if (!detail) return;
  $('manageTitle').textContent = '站点管理 · ' + (detail.path || '').split('/').pop();
  $('managePath').textContent = detail.path + (detail.configFile ? ' · ' + detail.configFile : '');
  renderPackages();
  renderSettings();
  renderFiles();
  renderDeploy();
  if (detail.error) manageLog(detail.error);
}
```

`/api/site/detail` returns all four sections in one call and the four `renderXxx` functions each own one; this "one big object, several small renderers" shape means a new tab only needs a new renderer like `renderDeploy` and a `case`.

### 6. The delete button on the content list

```js
return '<div class="file-item"><div><div class="file-name">' + esc(file.title || file.name) + '</div>' +
  ... +
  '<div class="file-actions"><span class="badge">' + esc(badge) + '</span>' +
  '<button class="mini-btn" data-action="file-edit" data-rel="' + esc(file.rel) + '">编辑</button>' +
  '<button class="mini-btn danger" data-action="file-delete" data-rel="' + esc(file.rel) + '" data-title="' +
  esc(file.title || file.name) + '">删除</button></div></div>';
```

```js
} else if (action === 'file-delete') {
  var name = button.dataset.title || button.dataset.rel;
  if (!window.confirm('确定删除「' + name + '」？\n文件会从磁盘移除，无法在应用内撤销。')) return;
  var res = await api('/api/content/delete', { path: managePath, rel: button.dataset.rel });
  manageLog((res.output || '') + (res.error ? '\n[错误] ' + res.error : ''));
  toast(res.error ? res.error : (res.message || '已删除'), !!res.error);
  if (res.ok) { await refreshDetail(); await load(); }
}
```

After a successful delete it calls `refreshDetail()` to refresh the list in the dialog and `load()` to refresh the "content files" count on the home screen; `data-title` is only for the confirmation text, the real parameter is `rel`.

### 7. One-click deploy: reading config, guarding against stale responses

```js
async function refreshDeployTarget() {
  var path = $('deploySite').value;
  deployTargetDetail = null;
  $('deployConfirm').disabled = true;
  if (!path) { $('deployTargetNote').textContent = '—'; return; }
  $('deployTargetNote').textContent = '正在读取部署配置…';
  var d = await api('/api/site/detail', { path: path });
  if (path !== $('deploySite').value) return;   // the user switched sites meanwhile; drop the old response
  deployTargetDetail = d;
  var dep = (d && d.deploy) || {};
  if (dep.type === 'git' || dep.type === 'local') {
    $('deployTargetNote').textContent = '部署目标：' + deploySummary(dep) + '...';
    $('deployConfirm').disabled = false;
  } else {
    $('deployTargetNote').textContent = '该站点还没有部署配置：...';
  }
}
```

The `if (path !== $('deploySite').value) return;` guard prevents out-of-order responses when switching the dropdown quickly: an older site's details overwriting the newer site's note.

```js
async function runDeploy(path, options) {
  var btn = $('quickDeployBtn');
  if (btn.disabled) return;
  var label = btn.textContent;
  btn.disabled = true;
  btn.textContent = '部署中…';
  toast(options && options.dryRun ? '正在试运行部署…' : '正在构建并部署，完成后会显示结果…', false);
  var result;
  try {
    result = await api('/api/deploy', { path: path, options: options || {} });
  } finally {
    btn.disabled = false;      // restore on success, failure and exception alike
    btn.textContent = label;
  }
  if (!result) { toast('部署失败', true); return; }
  report(result, result.message || '部署完成');
  await load();
}
```

Restoring the button in `finally` is necessary: a deploy may take tens of seconds and `btn.disabled` prevents double clicks; if the request throws (a Wails runtime error, say) and the button were not restored it would stay on "部署中…" forever.

### 8. The editor: dirty tracking, saving and close confirmation

```js
function setDirty(dirty) {
  if (editorState) editorState.dirty = dirty;
  $('editorStatus').textContent = dirty ? '● 未保存' : '已保存';
  $('editorName').parentNode.classList.toggle('dirty', dirty);
}

$('editorArea').addEventListener('input', function () {
  if (editorState) setDirty($('editorArea').value !== editorState.original);
});

$('editorDialog').addEventListener('cancel', function (event) {
  if (editorState && editorState.dirty && !window.confirm('有未保存的修改，确定关闭？')) event.preventDefault();
});
document.addEventListener('keydown', function (event) {
  if ((event.ctrlKey || event.metaKey) && event.key.toLowerCase() === 's' && $('editorDialog').open) {
    event.preventDefault();
    saveEditor();
  }
});
```

In the `input` handler it compares `value !== original` instead of calling `setDirty(true)`, so reverting the edit returns the status to "saved". The `cancel` event fires when Esc is pressed in a `dialog`, and `preventDefault()` stops the close; the "关闭" button goes through `closeEditor(false)`, which confirms the same way. After a successful save `editorState.original = text` and `setDirty(false)`, with no need to re-read the file.

### 9. Frameless window controls: idempotent setup

```js
function setupWindowControls() {
  if (document.body.classList.contains('frameless')) return;   // already initialised
  var b = bindings();
  var rt = window.runtime || (b && {
    WindowMinimise: function () { b.WindowMinimise(); },
    WindowToggleMaximise: function () { b.WindowToggleMaximise(); },
    Quit: function () { b.Quit(); }
  });
  if (!rt) return;
  document.body.classList.add('frameless');
  $('windowControls').hidden = false;
  $('winMin').onclick = function () { rt.WindowMinimise(); };
  $('winMax').onclick = function () { rt.WindowToggleMaximise(); };
  $('winClose').onclick = function () { rt.Quit(); };
  $('topbar').ondblclick = function (event) {
    if (!event.target.closest('button, input, select')) rt.WindowToggleMaximise();
  };
}
```

`setupWindowControls()` is called once inside `bind()` and again after `waitForBindings()`, with the `body.frameless` class ensuring a single initialisation. `window.runtime` is the global Wails injects; script load order can make it arrive after `app.js`, so the bound object is an equivalent fallback; with neither (browser debugging) it does nothing.

## Details that are easy to miss

- **Every dynamic string goes through `esc()`.** Site titles, file names, package names and error messages may contain `<` or `&`; only plain numbers (stats, counts) and controlled enums (`action[2]` being `danger`) are concatenated raw. This is the XSS defence in a framework-less UI.
- **`askPrompt`'s callback is consumed once.** The `promptDialog` close listener takes `pendingPrompt` and nulls it before `await callback(...)`, so even a hypothetical nested `askPrompt` cannot cross wires.
- **`report(result, successMessage)`** does two things at once: writes output to the bottom command drawer and toasts the outcome; on error the toast is red and carries `result.error`.
- **`state.env` may not exist.** Earlier backends lacked the field, hence the ubiquitous `state.env && state.env.busy` rather than `state.env.busy`.
- **No routing or URL state.** Reloading the window returns to the home screen and dialogs do not reopen; a reasonable trade-off for a desktop app, though refreshing in browser debug mode loses the site being managed.

## Further reading

- [Source notes D15 | frontend/index.html](/en/2026/12/17/src-desktop-frontend-html/)
- [Source notes D07 | internal/app/server.go](/en/2026/12/17/src-desktop-app-server/)
- [Source notes D11 | internal/app/deploy.go](/en/2026/12/17/src-desktop-app-deploy/)
