---
lang: en
translationKey: xfmpress-v0-4-22
title: "xfmpress v0.4.22: xfm clean can no longer touch source, output paths stay inside dist"
date: 2026-12-06 17:00:00
description: outDir pointing at the site root, ancestors, home or .xfm/ is rejected before anything is deleted; url/permalink/slug with .. are refused and every write target passes a shared safeJoin() check — plus two parsing fixes.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.22 completes the safety boundaries for "clean" and "write" operations — the previous two releases sealed deploy; this one covers `xfm clean`, `build` and front-matter paths, plus two parsing fixes unrelated to security.

## What changed

### Fixed

- **`xfm clean` can no longer delete source files.** An `outDir` pointing at the site root, any of its ancestors, the filesystem root, the home directory or `.xfm/` is rejected before anything is removed; the same check guards `build` output.
- **Output paths cannot escape `dist/`.** Front-matter `url` / `permalink` / `slug` containing `..` (including the `%2e%2e` variant) is rejected during collection, and every write target — pages, assets and plugin `extraFiles` — goes through a shared `safeJoin()` boundary check. Path traversal is closed off at the build layer.
- **Front-matter block scalars no longer swallow following keys.** `description: |` with a leading blank line used to pick indent 0 and absorb the next `date:` / `tags:` key; the base indent now comes from the first non-empty line.
- **Template inheritance no longer mangles dollar-sign tokens.** `{% block %}` overrides are applied with a replacement callback, so `$&`, `$1` and backtick sequences inside content are no longer expanded by the regex engine.

## Should you upgrade

No configuration changes needed. The first two items are pure protection — behaviour is unchanged unless you deliberately pointed `outDir` somewhere unusual. The last two may suddenly make previously-misrendered pages correct: if a post's description mysteriously ate its `date:` field, or a template block contains text starting with `$`, it is worth a glance after upgrading.
