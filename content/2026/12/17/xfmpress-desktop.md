---
title: XFM Desktop 桌面端：下载、安装与使用教程
date: 2026-12-17 18:10:00
updated: 2026-12-18 16:50:00
category: xfmpress
tags:
  - xfmpress
  - 桌面端
  - 教程
description: XFM Desktop 桌面工作台使用教程：五平台下载、首次配置、启动自动安装 Node.js 与 xfmpress、建站、写作与删除内容、主题插件、构建预览、部署设置与一键部署。
cover: /assets/xfm-desktop.png
translationKey: xfmpress-desktop
---

如果你不想一直待在终端里敲 `xfm create`、`xfm build`、`xfm new`，现在有了另一种选择：**XFM Desktop**。本文按桌面端 v1.1.0 与 xfmpress 0.4.27 核对；桌面端最低 CLI 要求仍为 0.4.19，新版 CLI 的 `doctor` 等命令可在终端中配合使用。

它是 `xfm` 仓库 [`go-xfmpress` 分支 `desktop/` 目录](https://github.com/xfm0797/xfm/tree/go-xfmpress/desktop) 开发的官方桌面工作台，**v1.1.0 已于 2026-12-17 发布**。相比首版，v1.1.0 在启动时自动检查并全局安装 Node.js 与 xfmpress，新增内容删除、站点管理里的「部署设置」和首页「一键部署」。一句话概括它的定位：

> 用 Go + Wails v2 提供原生窗口，前端直接调用 xfmpress CLI，把建站、写作、构建、预览、部署和包管理搬到桌面上。

它不是另一套静态站点引擎，也不是 Electron 网页壳。底层仍然是你熟悉的 xfmpress，生成结果、配置文件和主题插件都与命令行一致。

![XFM Desktop 官方界面截图：顶部品牌栏、站点统计和站点卡片](/assets/xfm-desktop-full.png)

## 它能做什么

| 模块 | 能力 |
|---|---|
| 环境自检 | 启动时检查 Node.js 与 xfmpress，未安装自动执行全局安装，首页横幅显示进度，可手动重新检测 |
| 站点发现 | 扫描工作目录本身及一级子目录，识别 `xfm.config.*` 或 `package.json` 中的 xfm 配置 |
| 新建站点 | 调用 `xfm create --template=blog`，不用手写初始目录 |
| 内容管理 | 新建文章 / 页面 / 草稿，浏览、直接编辑或删除 `content/` 下的 Markdown |
| 构建清理 | 执行 `xfm build`、`xfm clean`，在底部「命令输出」查看结果 |
| 本地预览 | 启动 `xfm dev`，从 4173 起寻找空闲端口，并用系统浏览器打开 |
| 主题与插件 | 输入短名或完整包名安装官方主题、插件，切换或卸载 |
| 站点设置 | 表单修改标题、描述、作者、语言、URL、base 和主题；也支持全文编辑配置 |
| 部署设置 | 在站点管理里配置 git 远程分支或 local 本地目录两种部署目标，写回配置文件的 `deploy` 字段 |
| 一键部署 | 首页「新建站点」右侧按钮，按站点管理里保存的部署配置构建并发布，支持试运行与强制推送 |
| 站点信息 | 执行 `xfm info`，或用系统文件管理器打开项目目录 |
| 设置持久化 | 工作目录和 CLI 路径保存在用户配置目录的 `xfm-desktop/settings.json` |

界面是原生 HTML/CSS/JS，没有 Vue、React 或前端构建链；Go 负责业务编排，Wails 负责窗口与系统能力。这样做的好处是依赖少、包体积小，Windows x64 发布压缩包约 **5.11 MB**。

## 下载 v1.1.0

官方发布页：[github.com/xfm0797/xfm/releases/tag/desktop-v1.1.0](https://github.com/xfm0797/xfm/releases/tag/desktop-v1.1.0)

桌面端版本号是 `desktop-v1.1.0`，与内核的 `v0.4.x` 是两套标签，不要下载错。

| 系统 | 架构 | 下载 |
|---|---|---|
| Windows | x64 | [xfm-desktop-1.1.0-windows-amd64.zip](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-windows-amd64.zip) |
| macOS | Apple Silicon（M 系列） | [xfm-desktop-1.1.0-darwin-arm64.tar.gz](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-darwin-arm64.tar.gz) |
| macOS | Intel | [xfm-desktop-1.1.0-darwin-amd64.tar.gz](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-darwin-amd64.tar.gz) |
| Linux | x64 | [xfm-desktop-1.1.0-linux-amd64.tar.gz](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-linux-amd64.tar.gz) |
| Linux | ARM64 | [xfm-desktop-1.1.0-linux-arm64.tar.gz](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-linux-arm64.tar.gz) |

每个压缩包都带可执行程序、`README.md`、`screenshot.png` 和 `appicon.png`，并附同名 `.sha256` 文件。下载后建议先校验，再解压运行。

Windows PowerShell 示例：

```powershell
Get-FileHash .\xfm-desktop-1.1.0-windows-amd64.zip -Algorithm SHA256
```

 macOS / Linux 示例：

```bash
shasum -a 256 xfm-desktop-1.1.0-darwin-arm64.tar.gz
# Linux 也可使用：sha256sum 文件名.tar.gz
```

## 运行前准备

XFM Desktop 只负责调用 CLI，**不会内置 Node.js 和 xfmpress 引擎**，但启动时会自动检查并安装配套运行环境：

1. **检查 Node.js**：找不到 `node` 时，Windows 用 `winget`（或 Chocolatey）安装 Node.js LTS，macOS 用 Homebrew 安装；Linux 下只提示用系统包管理器安装。
2. **检查 xfmpress**：找不到命令行、或版本低于桌面端要求的 `0.4.19` 时，自动执行 `npm install -g xfmpress`。
3. 安装期间首页顶部会出现环境横幅显示当前步骤；完成后横幅消失，右上角显示检测到的 xfmpress 版本。失败时横幅保留错误原因，可点 **「重新检测」** 重试。

如果自动安装不可用（例如没有 winget / Homebrew，或公司网络拦截了 npm），再手动准备：

```bash
# 安装 Node.js 18+ 后
npm i -g xfmpress
xfm --version
```

另外还需要 **系统 WebView**：

- Windows 11 自带 WebView2 Runtime；Windows 10 需安装 [Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
- macOS 使用 WKWebView。
- Linux 使用 WebKitGTK；如果运行时报缺少 `libwebkit2gtk-4.1`，安装系统对应的 WebKitGTK 4.1 运行库。

如果你是从源码仓库开发，也可以不全局安装，在桌面端设置里填写仓库中的 `bin/xfm.js` 绝对路径。CLI 定位顺序是：**手动路径 → 工作区 / 站点的 `bin/xfm.js` → `node_modules/xfmpress/bin/xfm.js` → PATH 中的 `xfm` → npm 全局目录**。

## 安装与首次启动

### Windows

1. 下载并解压 `xfm-desktop-1.1.0-windows-amd64.zip`。
2. 双击其中的 `xfm-desktop-1.1.0-windows-amd64.exe`。
3. 这是绿色压缩包，不是 MSI 安装器；可以放到固定目录，再创建桌面快捷方式。

### macOS

1. 根据芯片下载 arm64 或 amd64 包。
2. 解压后得到 `.app`，拖进「应用程序」。
3. 若系统提示无法验证开发者，可在「系统设置 → 隐私与安全性」中允许运行，或自行编译源码。

### Linux

```bash
tar -xzf xfm-desktop-1.1.0-linux-amd64.tar.gz
chmod +x xfm-desktop-1.1.0-linux-amd64
./xfm-desktop-1.1.0-linux-amd64
```

ARM64 设备把文件名中的 `amd64` 换成 `arm64`。

## 第一次使用：先设置工作区和 CLI

打开桌面端后，点击右上角齿轮「设置」：

- **工作目录**：存放站点的目录，例如 `E:/projects/blogs`。桌面端会扫描这个目录本身及其一级子目录。
- **xfm 命令行路径**：留空自动检测；自动检测失败时，填写全局安装对应的 `bin/xfm.js`，或源码仓库里的 `bin/xfm.js` 绝对路径。

保存后，顶部版本标签应显示检测到的 xfm 版本。如果显示「CLI 未就绪」，优先检查：

```bash
node -v
npm -v
xfm --version
```

然后确认桌面端能访问到同一个 PATH，或直接在设置里填写 `xfm.js` 的绝对路径。

## 新建第一个站点

1. 回到首页，点击右上角 **「＋ 新建站点」**。
2. 输入站点名称，例如 `my-blog`。
3. 确认后，桌面端会在工作目录中调用 `xfm create my-blog --template=blog`。
4. 创建完成后，站点卡片会出现在「我的站点」列表中。

如果项目已经存在，不一定要新建：把已有的 xfmpress 项目放进工作目录，点击顶部刷新即可。注意目前**只扫描一级子目录，不递归**，不要把站点藏得很深。

站点卡片会显示主题、内容数量、构建状态和预览状态，并提供这些操作：

- **构建**：生成静态站点。
- **预览 / 停止预览**：启动或关闭开发服务。
- **新建内容**：创建文章、页面或草稿。
- **信息**：在命令输出中显示 `xfm info` 的结果。
- **打开目录**：用系统文件管理器打开项目。
- **清理**：删除构建输出目录，执行前会确认。

## 写第一篇文章

点击站点卡片上的 **「新建内容」**：

1. 输入标题。
2. 类型选择 **文章（post）**、**页面（page）** 或 **草稿（draft）**。
3. 确认后，桌面端调用对应的 `xfm new`，并打开内置编辑器。
4. 写完点击 **「保存 (Ctrl+S)」**，macOS 也可使用 `Cmd+S`。

编辑器是纯文本区域，不是所见即所得编辑器；你可以直接写 Markdown 和 front-matter，例如：

```md
---
title: 我的第一篇文章
date: 2026-12-17 18:00:00
category: 随笔
tags:
  - 生活
---

正文从这里开始。
```

需要修改已有文章时，进入 **站点管理 → 内容编辑**，列表会按修改时间倒序列出 Markdown 文件，点击「编辑」即可修改，未保存时关闭会提示确认。每篇文章 / 页面右侧还有 **「删除」** 按钮：确认后会从磁盘移除该 `.md` 文件（不能撤销，删除前请确认已有备份或版本管理），列表随即刷新。

> 图片管理目前没有桌面端专用面板。正文图片仍按 xfmpress 的常规方式引用站点资源路径；复杂目录结构可以点击「打开目录」，在文件管理器中处理。

## 配置站点

进入 **站点管理 → 站点设置**，可以表单化修改：

| 字段 | 用途 |
|---|---|
| 站点标题 | 首页与页面标题 |
| 站点描述 | SEO 与站点简介 |
| 作者 | 版权与作者信息 |
| 语言 | 如 `zh-CN`、`en` |
| 站点 URL | 正式访问地址 |
| 部署子路径 | 部署到 `/repo/` 等子目录时填写 |
| 当前主题 | 已安装主题的短名 |

普通字符串字段会**原位替换**，尽量保留配置文件里的注释和格式。含表达式的字段不能通过表单安全识别，界面会提示你使用 **「编辑配置文件」**。

例如下面这种值就应使用全文编辑器：

```js
export default {
  site: {
    title: process.env.SITE_TITLE || '我的博客',
    description: '一个由 XFM Desktop 管理的站点',
    url: 'https://example.com',
    lang: 'zh-CN',
    author: 'XFM',
  },
  theme: 'butterfly',
};
```

保存后重新构建即可。若使用 JSON 配置，桌面端也会引导你使用全文编辑，避免破坏 JSON 格式。

## 安装主题与插件

进入 **站点管理 → 主题 / 插件**：

1. 选择类型 **主题** 或 **插件**。
2. 输入短名或完整包名：
   - 主题：`butterfly` → `xfmpress-theme-butterfly`
   - 插件：`rss` → `xfm-plugin-rss`
   - 也可以直接输入完整包名，如 `xfmpress-theme-anziyu`
3. 按需勾选 **开发依赖**。
4. 点击 **安装**。
5. 主题安装完成后，在「已安装主题」列表点击 **启用**；当前主题显示「使用中」。

当前版本只接受官方前缀 `xfmpress-theme-*` 与 `xfm-plugin-*`，这既方便短名补全，也避免了把任意包名交给 npm 执行。安装失败或超时时，展开底部「命令输出」查看具体原因；npm 安装超时时间为 3 分钟。

## 构建与本地预览

点击站点卡片 **「构建」**，桌面端执行 `xfm build`。成功后可以在命令输出中看到产物统计与输出目录。

点击 **「预览」** 后：

1. 桌面端启动 `xfm dev`。
2. 从 4173 起自动寻找空闲端口。
3. 用系统浏览器打开预览地址。
4. 修改内容后重新构建或保存，再刷新浏览器。
5. 不再需要时点击 **「停止预览」**。

预览页面运行在系统浏览器中，**不是嵌入桌面窗口的 iframe**。停止预览只关闭开发服务，不会删除内容或构建产物。

## 部署：部署设置 + 一键部署

桌面端把 `xfm deploy` 做成了两步：先在站点管理里配置一次部署目标，之后在首页一键发布。

### 1. 在站点管理里配置部署设置

打开站点的 **站点管理 → 部署设置**，选择部署方式：

| 方式 | 需要填写 | 说明 |
|---|---|---|
| `git` | 仓库地址 `repo`、分支 `branch`（默认 `gh-pages`）、提交信息 `message`（可选） | 把 `dist/` 做成孤儿提交并强推到远程分支，适合 GitHub Pages 经典玩法 |
| `local` | 目标目录 `dest`、是否保留多余文件 `keep` | 把 `dist/` 同步到本地目录：变化的文件覆盖写入，目标里多余的文件删除 |
| 未配置 | — | 移除配置文件里的 `deploy` 字段，关闭部署 |

点击 **「保存部署设置」** 后，桌面端只改写配置文件里的 `deploy` 块，其余内容保持原样。例如：

```js
deploy: { type: 'git', repo: 'git@github.com:user/repo.git', branch: 'gh-pages' },
```

`xfm.config.json` 会走 JSON 重写；如果站点把配置放在 `package.json` 的 `xfm` 字段里，界面会提示改用「编辑配置文件」全文修改。面板上的 **「保存并立即部署」** 会先保存当前表单再执行一次部署。

### 2. 首页一键部署

点击首页 **「＋ 新建站点」右侧的「一键部署」**：

1. 在弹窗里选择站点，界面会读取它的部署配置并显示部署目标，例如 `git → git@github.com:user/repo.git#gh-pages`。
2. 按需勾选：
   - **试运行（`--dry-run`）**：只打印部署计划，不推送、不改动任何文件；
   - **强制推送（`--force`）**：部署分支是 `main` / `master` / `trunk` 时必须勾选，避免误覆盖源码分支。
3. 点击 **「开始部署」**，桌面端执行 `xfm deploy` —— 默认先自动构建，再推送到部署目标；完成后在底部「命令输出」查看构建统计与部署结果。

如果站点还没有部署配置，弹窗会提示先去「站点管理 → 部署设置」保存。完整部署方式见：

- [xfm deploy：一条命令完成构建与部署](/2026/11/29/xfmpress-deploy-command/)
- [XFMpress 部署教程](/2026/11/21/xfmpress-deploy/)
- [命令行完全指南](/2026/11/21/xfmpress-cli/)

## 常见问题

### 顶部显示「CLI 未就绪」或环境横幅报错

先看首页顶部环境横幅里的错误原因。自动安装失败常见于：没有 winget / Homebrew、Linux 未提供自动安装、网络访问 npm 受限或权限不足。此时手动安装并确认 `node -v`、`npm -v`、`xfm --version` 都能执行，再点横幅上的「重新检测」或在设置里保存一次。仍失败时，在设置中填写 `bin/xfm.js` 的绝对路径，而不是只填 `xfmpress` 包目录。

### 一键部署提示「还没有配置部署目标」

说明该站点的配置文件里没有 `deploy` 块。打开「站点管理 → 部署设置」，选择 git 或 local 并保存，再回到首页点「一键部署」。

### 工作目录里没有站点

确认项目包含 `xfm.config.*`，或 `package.json` 中存在 xfm 配置；同时确认站点就在工作目录本身或一级子目录中。点击右上角刷新重新扫描。

### 设置字段保存失败

字段可能是表达式、JSON 配置，或使用了不被正则识别的写法。改用 **「编辑配置文件」** 全文修改，保存前注意引号、逗号和导出语法。

### 安装主题失败

确认输入的是官方主题短名或 `xfmpress-theme-*` 包名，并检查网络能否访问 npm。命令输出会显示 npm 的具体错误。

### 预览打不开

确认点击「预览」后命令输出中出现了 `http://127.0.0.1:...` 地址，再手动复制到浏览器。如果端口被占用，应用会自动尝试下一个端口。

### 部署失败

- 提示分支为 `main` / `master` / `trunk`：在「一键部署」弹窗里勾选「强制推送（`--force`）」，或把部署分支改成 `gh-pages`。
- `git` 方式报 git 不可用或鉴权失败：确认本机 `git --version` 可执行，且当前用户有仓库推送权限（SSH key 或 HTTPS 凭据）。
- `local` 方式提示目录不合法：`dest` 必须是站点和用户主目录之外的专用目录，因为 local 部署会删除目标目录中不属于 `dist/` 的文件；不想删除可勾选「保留多余文件（`keep`）」。
- 其他错误可在底部「命令输出」查看 `xfm deploy` 的完整日志，或先用「试运行」确认部署计划。

### 清理后文章不见了

「清理」针对的是构建输出目录，不应删除 `content/`。如果源文件丢失，请先停止操作并检查项目备份，不要反复构建覆盖现场。

## 当前限制

v1.1.0 已经覆盖建站、写作、部署的主流程，但还不是全功能 IDE：

- 工作区只扫描一级子目录。
- 站点标题和主题通过正则读取，不执行 JavaScript 配置；复杂表达式可能无法在卡片上正确显示。
- 编辑器是 Markdown 源码编辑器，没有实时预览、图片拖拽和资源管理面板。
- 预览在系统浏览器中打开，不嵌入桌面窗口。
- 删除内容会直接从磁盘移除文件，不进入回收站；需要可恢复请配合 Git 等版本管理。
- Windows x64、Linux x64/ARM64、macOS Intel/Apple Silicon 均有发布包，但没有 Windows ARM64 包。

如果你主要写 Markdown、管理少量站点，它能把日常操作从终端搬到图形界面；如果你需要复杂媒体管理或实时预览，仍应配合文件管理器、编辑器使用。

## 项目与反馈

- 桌面端源码：[xfm/desktop（go-xfmpress 分支）](https://github.com/xfm0797/xfm/tree/go-xfmpress/desktop)
- 完整说明：[desktop/README.md](https://github.com/xfm0797/xfm/blob/go-xfmpress/desktop/README.md)
- 下载发布版：[desktop-v1.1.0](https://github.com/xfm0797/xfm/releases/tag/desktop-v1.1.0)
- xfmpress 内核：[github.com/xfm0797/xfm](https://github.com/xfm0797/xfm)

首次启动会自动检测 Node.js 与 xfmpress，缺失时执行全局安装；也可以提前手动装好。解压对应平台的包即可开始使用。遇到问题时，优先保留桌面端底部「命令输出」的内容，再结合 [命令行完全指南](/2026/11/21/xfmpress-cli/) 定位。
