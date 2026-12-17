---
lang: zh-CN
translationKey: src-desktop-frontend-js
title: 源码注释 D17｜frontend/app.js：一份前端，两种传输，五个弹窗的全部交互
date: 2026-12-17 19:40:00
description: 拆解 app.js：api() 怎样同时支持 Wails 绑定与 HTTP 回退、环境自检的轮询与横幅状态、站点卡片与事件委托、站点管理四个标签页的渲染与操作、一键部署弹窗的过期响应防护、编辑器的脏标记与 Ctrl+S，以及无边框窗口控制的幂等初始化。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`frontend/app.js` 有 772 行，是桌面端最大的前端文件，也是唯一有逻辑的地方。它用最朴素的写法（IIFE + `var` + 字符串拼 HTML + `async/await`）把首页、站点管理、内容编辑、部署设置、一键部署、编辑器、环境自检、无边框窗口串在一起。**没有框架，也没有打包**，Wails 与浏览器调试模式加载的是同一份文件。

## 它依赖谁

```js
(function () {
  'use strict';

  var state = null;          // /api/state 的最新快照
  var detail = null;         // 当前站点的 SiteDetail
  var managePath = '';       // 正在管理的站点路径
  var editorState = null;    // { mode, path, rel, original, dirty }
  var pendingPrompt = null;  // promptDialog 确认后的回调
  var envPollTimer = null;
  var lastEnvBusy = false;   // 用于检测“刚刚结束检查”并弹 toast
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

所有模块级状态都集中在这几个变量里，没有 store、没有事件总线；每次状态变化都是「改 state/detail → 调对应 render 函数」。

## 编写思路

1. **一个 `api(path, body)` 统一两种传输**：Wails 窗口里 `window.go.main.App` 存在，走绑定方法调用；浏览器里没有绑定，走 `fetch(path)`。业务代码只认 URL 路径——和 `server.go` 的 HTTP 路由一一对应。
2. **渲染函数是纯函数式**：`renderStats`、`renderSites`、`renderPackages`、`renderFiles`、`renderDeploy` 都读 `state` / `detail` 然后整体重写某个容器的 `innerHTML`；交互后的固定套路是 `await refreshDetail(); await load();` 双刷新——前者更新弹窗，后者更新首页卡片。
3. **事件委托**：列表里的按钮不逐个绑事件，统一在 `document` 的 `click` 上找 `[data-action]`，按 `dataset` 分发。重渲染后不需要重新绑。
4. **保存只提交改动项**：`saveFields` 对比 `detail.fields` 只把变化了的字段发给后端，消息里能明确列出改了哪几个。
5. **确认用 `window.confirm`**：删除文章、卸载包、清理站点、关闭未保存的编辑器，都是原生确认框，不额外做弹窗组件。

## 关键代码

### 1. api：路径到绑定方法的映射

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

`switch` 漏写某个路径时，Wails 下会掉到 `fetch` 分支——而 `window.go` 存在时 Wails 并不提供真实的 HTTP 服务，请求会失败。所以**新增一个后端方法要同时改三处**：`app.go`、`wailsjs` 绑定文件、这里的 `switch`，再加 `server.go` 的路由（如果希望浏览器调试也能用）。

### 2. 启动：先绑定 UI，再等 Wails 绑定就绪

```js
bind();
waitForBindings().then(function () { setupWindowControls(); return load(); });
```

`bind()` 里只挂事件监听，不调用任何后端方法，所以可以在绑定就绪前执行。`waitForBindings()` 每 50ms 查一次 `window.go.main.App`，最多 3 秒（60 次）；拿到后才 `setupWindowControls()`（决定是否显示自绘标题栏按钮）并 `load()` 首次拉状态。

### 3. 环境自检：轮询与三态横幅

```js
function scheduleEnvPoll() {
  if (envPollTimer) return;
  envPollTimer = setTimeout(async function () {
    envPollTimer = null;
    try {
      state = await api('/api/state');
      render();
      renderEnv();
      if (state.env && state.env.busy) scheduleEnvPoll();   // 仍在进行则继续排下一次
    } catch (e) {
      scheduleEnvPoll();                                     // 单次失败不中断轮询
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
    if (wasBusy) toast(env.error, true);   // 只在“刚刚从 busy 变为失败”时弹一次
    return;
  }
  if (env.warning && !envWarnDismissed) { ... if (wasBusy) toast(env.warning, false); return; }
  banner.hidden = true;
  if (wasBusy && env.ready) toast('运行环境已就绪：xfmpress ' + (env.cliVersion || ''));
}
```

`lastEnvBusy` 是「沿」检测：轮询每秒都在跑，如果每次状态为就绪都弹 toast，就会每秒弹一次；只在 `busy → 非 busy` 的跳变时提示。`envWarnDismissed` 是 `envAction()` 点「知道了」后置位的本地标记，关掉后即使下次轮询仍有 warning 也不再显示。

### 4. 站点卡片与事件委托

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

两处 `data-action` 的分流：`manageAction` 那四个动作都发生在站点管理弹窗内部，依赖 `managePath`；其余动作针对某个站点卡片，路径从按钮自身的 `data-path` 取。`closest` 保证点击按钮里的文字或子元素也能命中。

### 5. 站点管理：一次加载四块内容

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

`/api/site/detail` 一次返回四块数据，四个 `renderXxx` 函数各管一块，互不依赖；这种「大对象 + 多个小渲染器」的结构让新增一个标签页只需加一个 `renderDeploy` 这样的函数和一个 `case`。

### 6. 内容列表上的删除按钮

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

删除成功后会调 `refreshDetail()` 刷新弹窗里的列表与 `load()` 刷新首页的「内容文件」统计；`data-title` 只是给确认框显示标题用，真正的参数是 `rel`。

### 7. 一键部署：读取配置、防止过期响应

```js
async function refreshDeployTarget() {
  var path = $('deploySite').value;
  deployTargetDetail = null;
  $('deployConfirm').disabled = true;
  if (!path) { $('deployTargetNote').textContent = '—'; return; }
  $('deployTargetNote').textContent = '正在读取部署配置…';
  var d = await api('/api/site/detail', { path: path });
  if (path !== $('deploySite').value) return;   // 期间用户又切了站点，丢弃旧响应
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

`if (path !== $('deploySite').value) return;` 防的是快速切换下拉时先后两个请求乱序返回，旧站点的详情把新站点的提示覆盖掉。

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
    btn.disabled = false;      // 无论成功、失败还是抛异常都恢复按钮
    btn.textContent = label;
  }
  if (!result) { toast('部署失败', true); return; }
  report(result, result.message || '部署完成');
  await load();
}
```

`finally` 里恢复按钮是必要的：部署可能耗时数十秒，期间 `btn.disabled` 防止重复点击；请求若抛异常（例如 Wails 运行时错误），不恢复的话按钮会永远停在「部署中…」。

### 8. 编辑器：脏标记、保存与关闭确认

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

`input` 事件里比较 `value !== original` 而不是直接 `setDirty(true)`：用户改回原样后状态能正确回到「已保存」。`cancel` 事件是 `dialog` 按 Esc 触发的，`preventDefault()` 阻止关闭；点「关闭」按钮走的是 `closeEditor(false)`，同样有确认。保存成功后 `editorState.original = text` 并 `setDirty(false)`，不需要重新读文件。

### 9. 无边框窗口控制：幂等初始化

```js
function setupWindowControls() {
  if (document.body.classList.contains('frameless')) return;   // 已初始化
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

`setupWindowControls()` 在 `bind()` 里调一次、`waitForBindings()` 后再调一次，靠 `body.frameless` 类保证只初始化一次。`window.runtime` 是 Wails 注入的全局对象，某些情况下脚本加载顺序会让它晚于 `app.js`，所以准备了绑定对象作为等价替代；两者都没有（浏览器调试）就什么也不做。

## 几个容易忽略的细节

- **所有动态 HTML 都经过 `esc()`**：站点标题、文件名、包名、错误信息都可能含 `<`、`&`；唯独纯数字（统计、篇数）和受控枚举（`action[2]` 的 `danger`）直接拼接。这是没有框架时的 XSS 防线。
- **`askPrompt` 的回调只消费一次**：`promptDialog` 的 `close` 监听里先取出 `pendingPrompt` 并置 `null`，再 `await callback(...)`；如果回调里又弹一次 `askPrompt`（理论上），不会串。
- **`report(result, successMessage)`** 同时做两件事：把输出写进底部命令抽屉，把结果 toast 出来；错误时 toast 红色并带 `result.error`。
- **`state.env` 可能不存在**：早期后端没有这个字段，所以代码里到处写 `state.env && state.env.busy` 而不是 `state.env.busy`。
- **没有路由与 URL 状态**：刷新窗口回到首页，弹窗不会自动恢复；这对桌面应用是合理取舍，但浏览器调试模式下刷新会丢失当前管理的站点。

## 相关阅读

- [源码注释 D15｜frontend/index.html](/2026/12/17/src-desktop-frontend-html/)
- [源码注释 D07｜internal/app/server.go](/2026/12/17/src-desktop-app-server/)
- [源码注释 D11｜internal/app/deploy.go](/2026/12/17/src-desktop-app-deploy/)
