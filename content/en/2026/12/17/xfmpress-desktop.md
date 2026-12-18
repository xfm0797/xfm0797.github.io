---
lang: en
title: XFM Desktop: download, installation and usage guide
date: 2026-12-17 18:10:00
updated: 2026-12-18 16:50:00
category: xfmpress
tags:
  - xfmpress
  - desktop
  - guide
description: "XFM Desktop guide: five-platform downloads, setup, automatic Node.js and xfmpress installation on launch, site creation, editing and deleting content, themes, plugins, builds, preview, deploy settings and one-click deploy."
cover: /assets/xfm-desktop.png
translationKey: xfmpress-desktop
---

If you would rather not type `xfm create`, `xfm build` and `xfm new` all day, there is now a graphical alternative: **XFM Desktop**. This guide is verified against Desktop v1.1.0 and xfmpress 0.4.27; the desktop minimum CLI requirement remains 0.4.19, and newer commands such as `doctor` can be used alongside it in a terminal.

It is the official desktop workbench developed in [`desktop/` on the `go-xfmpress` branch](https://github.com/xfm0797/xfm/tree/go-xfmpress/desktop) of the `xfm` repository. **v1.1.0 was released on 2026-12-17**. It adds automatic startup checks that install Node.js and xfmpress globally when missing, content deletion, deploy settings in site management and one-click deploy on the home page. In one sentence:

> Go + Wails v2 provides a native window, while the interface drives the familiar xfmpress CLI for site creation, writing, builds, preview, deployment and package management.

It is not another site generator and not an Electron web wrapper. The engine underneath is still xfmpress, so configuration files, generated output, themes and plugins remain compatible with the command line.

![Official XFM Desktop interface with site statistics and site cards](/assets/xfm-desktop-full.png)

## What it does

| Area | Capabilities |
|---|---|
| Environment check | On launch, checks Node.js and xfmpress, installs missing pieces globally, shows progress in a banner and offers a manual re-check |
| Site discovery | Scans the workspace and its immediate subdirectories for `xfm.config.*` or xfm configuration in `package.json` |
| Site creation | Runs `xfm create --template=blog` |
| Content management | Creates posts, pages and drafts; browses, edits and deletes Markdown under `content/` |
| Build and clean | Runs `xfm build` and `xfm clean`, with output shown in a command drawer |
| Local preview | Starts `xfm dev`, finds a free port from 4173 onward and opens the system browser |
| Themes and plugins | Installs official packages by short or full name; switches or removes them |
| Site settings | Edits title, description, author, language, URL, base and theme; also supports full-file editing |
| Deploy settings | Configures a git branch or local directory target in site management and writes it to the `deploy` block |
| One-click deploy | Button next to New site that builds and publishes using the saved deploy settings, with dry-run and force options |
| Site information | Runs `xfm info` and opens the project in the system file manager |
| Persistent settings | Stores workspace and CLI path in `xfm-desktop/settings.json` under the user config directory |

The interface uses plain HTML/CSS/JS without Vue, React or a frontend build chain. Go handles orchestration and Wails handles window/system integration. The Windows x64 archive is about **5.11 MB**.

## Download v1.1.0

Official release: [github.com/xfm0797/xfm/releases/tag/desktop-v1.1.0](https://github.com/xfm0797/xfm/releases/tag/desktop-v1.1.0)

Desktop releases use `desktop-v1.1.0` tags, separately from engine releases such as `v0.4.x`.

| System | Architecture | Download |
|---|---|---|
| Windows | x64 | [xfm-desktop-1.1.0-windows-amd64.zip](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-windows-amd64.zip) |
| macOS | Apple Silicon (M-series) | [xfm-desktop-1.1.0-darwin-arm64.tar.gz](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-darwin-arm64.tar.gz) |
| macOS | Intel | [xfm-desktop-1.1.0-darwin-amd64.tar.gz](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-darwin-amd64.tar.gz) |
| Linux | x64 | [xfm-desktop-1.1.0-linux-amd64.tar.gz](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-linux-amd64.tar.gz) |
| Linux | ARM64 | [xfm-desktop-1.1.0-linux-arm64.tar.gz](https://github.com/xfm0797/xfm/releases/download/desktop-v1.1.0/xfm-desktop-1.1.0-linux-arm64.tar.gz) |

Every archive contains the executable, `README.md`, `screenshot.png` and `appicon.png`, plus a matching `.sha256` file. Verify the archive before running it.

Windows PowerShell:

```powershell
Get-FileHash .\xfm-desktop-1.1.0-windows-amd64.zip -Algorithm SHA256
```

macOS / Linux:

```bash
shasum -a 256 xfm-desktop-1.1.0-darwin-arm64.tar.gz
# On Linux you can also use: sha256sum archive-name.tar.gz
```

## Requirements

XFM Desktop calls the CLI; it **does not bundle Node.js or the xfmpress engine**, but it checks and installs the toolchain automatically on launch:

1. **Node.js check**: when `node` is missing, Windows installs Node.js LTS via `winget` (or Chocolatey) and macOS uses Homebrew; on Linux the app only explains how to install it with the system package manager.
2. **xfmpress check**: when the CLI is missing, or older than the required `0.4.19`, the app runs `npm install -g xfmpress` automatically.
3. A banner at the top of the home page shows each step while it runs. When finished the banner disappears and the version chip shows the detected xfmpress version. On failure the banner keeps the error and offers a **Re-check** button.

If automatic installation is unavailable (no winget/Homebrew, restricted npm access), install manually:

```bash
# after installing Node.js 18+
npm i -g xfmpress
xfm --version
```

You also need a **system WebView**:
   - Windows 11 includes WebView2 Runtime; Windows 10 needs the [Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
   - macOS uses WKWebView.
   - Linux uses WebKitGTK. If the app reports a missing `libwebkit2gtk-4.1`, install the matching WebKitGTK 4.1 runtime for your distribution.

When developing from the repository, you can skip the global CLI installation and point the desktop settings to the absolute path of `bin/xfm.js`. Detection order is: **manual path → workspace/site `bin/xfm.js` → `node_modules/xfmpress/bin/xfm.js` → `xfm` on PATH → npm global directory**.

## Install and launch

### Windows

1. Download and extract `xfm-desktop-1.1.0-windows-amd64.zip`.
2. Run `xfm-desktop-1.1.0-windows-amd64.exe`.
3. This is a portable ZIP release rather than an MSI installer. Keep it in a permanent folder and create a desktop shortcut if needed.

### macOS

1. Download the arm64 or amd64 archive for your chip.
2. Extract the `.app` bundle and move it to Applications.
3. If macOS blocks an unverified developer, allow it under System Settings → Privacy & Security, or build the application from source yourself.

### Linux

```bash
tar -xzf xfm-desktop-1.1.0-linux-amd64.tar.gz
chmod +x xfm-desktop-1.1.0-linux-amd64
./xfm-desktop-1.1.0-linux-amd64
```

On ARM64, replace `amd64` with `arm64` in the filenames.

## First run: workspace and CLI

Click the gear icon in the top-right corner:

- **Workspace**: the directory that contains your sites, for example `E:/projects/blogs`. The app scans this directory and its immediate subdirectories.
- **xfm CLI path**: leave empty for automatic detection. If detection fails, enter the absolute path to `bin/xfm.js` from the global installation or source repository.

After saving, the version label should show the detected xfm version. If it says the CLI is not ready, check:

```bash
node -v
npm -v
xfm --version
```

Then make sure the desktop app sees the same PATH, or enter the absolute path to `xfm.js` in settings.

## Create your first site

1. Click **New site** in the top-right corner.
2. Enter a name such as `my-blog`.
3. The app runs `xfm create my-blog --template=blog` in the workspace.
4. The new site appears as a card under My sites.

Existing projects do not need to be recreated. Put an xfmpress project in the workspace and click Refresh. Discovery currently scans **only immediate subdirectories, not recursively**.

Each site card shows its theme, content count, build state and preview state, and provides:

- **Build**: generate the static site.
- **Preview / Stop preview**: start or stop the development server.
- **New content**: create a post, page or draft.
- **Info**: show `xfm info` output.
- **Open folder**: open the project in the file manager.
- **Clean**: remove generated output after confirmation.

## Write your first post

Click **New content** on a site card:

1. Enter a title.
2. Choose **Post**, **Page** or **Draft**.
3. The app runs the matching `xfm new` command and opens its editor.
4. Write Markdown, then click **Save (Ctrl+S)**; `Cmd+S` also works on macOS.

The editor is a plain source editor, not a WYSIWYG tool. Write Markdown and front matter directly:

```md
---
title: My first post
date: 2026-12-17 18:00:00
category: Notes
tags:
  - life
---

The body starts here.
```

To edit an existing file, open **Site management → Content editing**. Markdown files are listed by modification time; click **Edit** to open one, and closing with unsaved changes prompts for confirmation. Each post or page also has a **Delete** button: after confirmation the `.md` file is removed from disk (this cannot be undone inside the app, so keep backups or version control), and the list refreshes immediately.

> There is no dedicated desktop media panel yet. Reference images using normal xfmpress asset paths. For complex directory structures, use **Open folder** and manage files in the system file manager.

## Configure the site

Open **Site management → Site settings** to edit:

| Field | Purpose |
|---|---|
| Title | Home and page title |
| Description | SEO and site introduction |
| Author | Copyright and author information |
| Language | For example `zh-CN` or `en` |
| Site URL | Public site address |
| Base path | Used for deployments under a subdirectory such as `/repo/` |
| Theme | Short name of an installed theme |

Plain string values are replaced in place, preserving comments and formatting where possible. Fields containing expressions cannot be parsed safely by the form, so use **Edit configuration file** instead.

For example, edit values like this in the full-file editor:

```js
export default {
  site: {
    title: process.env.SITE_TITLE || 'My blog',
    description: 'A site managed with XFM Desktop',
    url: 'https://example.com',
    lang: 'en',
    author: 'XFM',
  },
  theme: 'butterfly',
};
```

Rebuild after saving. JSON configuration also needs the full-file editor so its formatting remains valid.

## Install themes and plugins

Open **Site management → Themes / plugins**:

1. Select **Theme** or **Plugin**.
2. Enter a short or full package name:
   - Theme: `butterfly` → `xfmpress-theme-butterfly`
   - Plugin: `rss` → `xfm-plugin-rss`
   - Full names such as `xfmpress-theme-anziyu` also work.
3. Optionally mark the package as a development dependency.
4. Click **Install**.
5. After a theme is installed, click **Enable** in the installed-theme list. The active theme is marked **In use**.

This version accepts only the official prefixes `xfmpress-theme-*` and `xfm-plugin-*`. This makes short-name completion reliable and prevents arbitrary package names from being passed to npm. If installation fails or times out, expand **Command output** for details; npm operations time out after three minutes.

## Build and preview

Click **Build** on the site card to run `xfm build`. Output statistics and the destination directory appear in the command drawer.

When you click **Preview**:

1. The app starts `xfm dev`.
2. It finds a free port starting at 4173.
3. The address opens in your system browser.
4. Save or rebuild after changes, then refresh the browser.
5. Click **Stop preview** when finished.

Preview runs in the system browser, **not in an embedded iframe**. Stopping it does not delete content or build output.

## Deployment: deploy settings and one-click deploy

The desktop app wraps `xfm deploy` in two steps: configure a target once in site management, then publish from the home page with one click.

### 1. Configure deploy settings in site management

Open **Site management → Deploy settings** and choose a mode:

| Mode | Fields | Behaviour |
|---|---|---|
| `git` | `repo`, `branch` (defaults to `gh-pages`), optional `message` | Turns `dist/` into an orphan commit and force-pushes it to the remote branch, the classic GitHub Pages workflow |
| `local` | `dest`, optional `keep` | Syncs `dist/` into a local directory: changed files are overwritten and files missing from `dist/` are deleted |
| Not configured | — | Removes the `deploy` block from the config file and disables deployment |

**Save deploy settings** rewrites only the `deploy` block and keeps the rest of the config file intact, for example:

```js
deploy: { type: 'git', repo: 'git@github.com:user/repo.git', branch: 'gh-pages' },
```

`xfm.config.json` is rewritten as JSON; if the site stores its config in the `xfm` field of `package.json`, the panel asks you to edit the config file directly instead. **Save and deploy now** saves the form and runs a deploy immediately.

### 2. One-click deploy on the home page

Click **One-click deploy**, the button to the right of **New site**:

1. Pick a site in the dialog; the app reads its deploy config and shows the target, such as `git → git@github.com:user/repo.git#gh-pages`.
2. Optionally tick:
   - **Dry run (`--dry-run`)**: prints the plan without pushing or changing anything;
   - **Force push (`--force`)**: required when the deploy branch is `main`, `master` or `trunk`.
3. Click **Start deploy**. The app runs `xfm deploy`, which builds first and then publishes to the target; the build summary and deploy result appear in the command drawer.

If the site has no deploy config yet, the dialog points you to **Site management → Deploy settings**. More details:

- [xfm deploy: build and publish in one command](/en/2026/11/29/xfmpress-deploy-command/)
- [XFMpress deployment guide](/en/2026/11/21/xfmpress-deploy/)
- [Complete CLI guide](/en/2026/11/21/xfmpress-cli/)

## Troubleshooting

### CLI not ready

Read the error in the environment banner first. Automatic installation can fail when winget/Homebrew is unavailable, on Linux where no automatic installer is provided, or when npm access is blocked or lacks permissions. Install manually, confirm `node -v`, `npm -v` and `xfm --version` work, then click **Re-check** in the banner or save settings once. If needed, enter the absolute path to `bin/xfm.js`, not just the package directory.

### One-click deploy says no deploy target is configured

The site config has no `deploy` block. Open **Site management → Deploy settings**, choose git or local and save, then use **One-click deploy** again.

### No sites appear

Make sure the project contains `xfm.config.*`, or an xfm configuration in `package.json`. It must be the workspace itself or an immediate child directory. Click Refresh to scan again.

### Settings cannot be saved

The value may be an expression, JSON configuration, or syntax the field parser does not recognise. Use **Edit configuration file**, and check quotes, commas and the export syntax.

### Theme installation fails

Use an official theme short name or an `xfmpress-theme-*` package, and check network access to npm. The command drawer contains the underlying npm error.

### Preview does not open

Check the command output for an address such as `http://127.0.0.1:...`, then open it manually. If a port is occupied, the app tries another one.

### Deployment fails

- The branch is `main`, `master` or `trunk`: tick **Force push (`--force`)** in the dialog, or switch the deploy branch to `gh-pages`.
- `git` mode cannot find git or authentication fails: confirm `git --version` works and the current user can push to the repository (SSH key or HTTPS credentials).
- `local` mode rejects the directory: `dest` must be a dedicated directory outside the site and the user home directory, because local deploy deletes files in the target that are not in `dist/`. Tick **keep extra files** if you do not want deletions.
- For anything else, read the full `xfm deploy` log in the command drawer, or run a dry run first to inspect the plan.

### Posts disappeared after cleaning

**Clean** targets generated output, not `content/`. If source files are missing, stop and inspect project backups before rebuilding repeatedly.

## Current limitations

v1.1.0 covers the main flow of creating, writing and deploying sites, but it is not a full IDE:

- Only immediate workspace subdirectories are scanned.
- Titles and themes are read with regular expressions; JavaScript configuration is not executed, so complex expressions may not display correctly.
- The editor has no live preview, image drag-and-drop or asset-management panel.
- Preview opens in the system browser rather than inside the desktop window.
- Deleting content removes the file from disk without using the trash; use Git or another version control system if you need recovery.
- Packages cover Windows x64, Linux x64/ARM64 and macOS Intel/Apple Silicon; Windows ARM64 is not available.

If you mainly write Markdown and manage a few sites, it moves everyday work from the terminal to a graphical interface. For complex media management or live preview, keep using your file manager and editor alongside it.

## Project and feedback

- Desktop source: [xfm/desktop on go-xfmpress](https://github.com/xfm0797/xfm/tree/go-xfmpress/desktop)
- Full documentation: [desktop/README.md](https://github.com/xfm0797/xfm/blob/go-xfmpress/desktop/README.md)
- Download: [desktop-v1.1.0](https://github.com/xfm0797/xfm/releases/tag/desktop-v1.1.0)
- xfmpress engine: [github.com/xfm0797/xfm](https://github.com/xfm0797/xfm)

On first launch the app checks Node.js and xfmpress and installs them globally when missing; you can also install them ahead of time. Extract the archive for your platform and start. When reporting a problem, include the text from the desktop command drawer and use the [complete CLI guide](/en/2026/11/21/xfmpress-cli/) to narrow it down.
