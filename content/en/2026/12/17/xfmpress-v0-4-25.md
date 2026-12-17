---
lang: en
translationKey: xfmpress-v0-4-25
title: "xfmpress v0.4.25: four official themes are now separate npm packages"
date: 2026-12-17 09:50:00
description: default, docs, butterfly and nav are published as xfmpress-theme-* packages; installed packages take priority over bundled copies, and the dev server watches them for live reload.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.25 decouples theme releases from the core: `default`, `docs`, `butterfly` and `nav` are now independent npm packages, while the core keeps same-named copies as a fallback. This release adds no template syntax or configuration fields — it streamlines how themes are installed, upgraded and developed.

## What changed

### Changed

- **Four official themes are published separately**: `xfmpress-theme-default`, `xfmpress-theme-docs`, `xfmpress-theme-butterfly` and `xfmpress-theme-nav`. Install only what you need and keep using the short name in config, such as `theme: 'butterfly'`.
- **Installed theme packages take priority over bundled copies**: resolution checks a site-local path first, then installed `xfmpress-theme-*` packages, then the copy bundled in the core. Existing sites keep working without installing anything; future new themes will be published on npm only rather than shipped with the core.
- **The dev server watches installed theme packages**: editing templates or CSS inside an `xfmpress-theme-*` package now triggers live reload in `xfm dev`, with no need to copy the theme back into the site directory.

## Should you upgrade

**Existing sites need no configuration changes and do not need to install theme packages.** After upgrading the core, they will continue using the bundled copies.

To upgrade a theme independently, install its package:

```bash
npm i -D xfmpress-theme-default
# or choose docs / butterfly / nav
```

Keep the short name in your config — do not replace it with the package name:

```js
export default {
  theme: 'default',
};
```

Customised themes under the site's `themes/` directory still come first, followed by installed theme packages and then bundled copies. If you want to stay on the core's copy, simply do not install a theme package.
