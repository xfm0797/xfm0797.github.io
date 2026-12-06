---
lang: en
translationKey: xfmpress-v0-4-19
title: "xfmpress v0.4.19: xfm deploy — build and publish in one command"
date: 2026-11-29 21:00:00
description: A new deploy config block plus the xfm deploy command: git mode orphan-commits and force-pushes to a remote branch, local mode mirrors dist into a directory; butterfly now ships in the npm package.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.19 adds exactly one feature, but it is the piece missing since the Hexo days: **`xfm deploy`** — build and publish in one command, zero dependencies, no hand-written push scripts, no CI requirement. The full walkthrough lives in [xfm deploy: build and publish in one command](/en/2026/11/29/xfmpress-deploy-command/); this entry records the release itself.

## What changed

### Added

- **A `deploy` config block plus the `xfm deploy` command**, with two target types:
  - `type: 'git'` (`repo` + optional `branch`, default `gh-pages`): copies `dist` into a temp repo under `.xfm/deploy`, makes an orphan commit containing only the built files, and force-pushes to the remote branch — the classic GitHub Pages project-site flow; a fallback commit identity kicks in automatically when `git user.name/email` is not configured.
  - `type: 'local'` (`dest`): mirrors `dist` into a local directory — changed files are rewritten, extraneous files deleted, empty directories pruned.
- **Four shared flags**: `--dry-run` prints the plan without touching anything; `--no-build` deploys the existing `dist` as-is; `--message=` overrides the commit message; `--keep` preserves extraneous files in local mode.
- **Errors point at the exact config to add**: missing fields produce copy-paste-ready snippets; a `dest` inside `outDir` is rejected.
- **butterfly ships in the package**: the npm bundle now carries all three themes (`default`, `docs`, `butterfly`), so the shorthand `theme: 'butterfly'` works out of the box — see the [butterfly theme](/en/2026/11/22/xfmpress-theme-butterfly/).

## Should you upgrade

Without a `deploy` block, 0.4.19 behaves identically to 0.4.18 — upgrading costs nothing. To use the command, add a config block and run `xfm deploy`; try `xfm deploy --dry-run` first. Tests grew from 180 to 187.
