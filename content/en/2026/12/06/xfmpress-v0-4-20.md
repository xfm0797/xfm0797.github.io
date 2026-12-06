---
lang: en
translationKey: xfmpress-v0-4-20
title: "xfmpress v0.4.20: guard rails for xfm deploy — a mistyped dest can no longer wipe your source"
date: 2026-12-06 16:20:00
description: Local deploy used to delete everything in dest not present in dist — dest: '.' wiped 99 files in the smoke test. 0.4.20 rejects dangerous destinations, gate-keeps force-pushes, and makes --dry-run truly dry.
category: changelog
tags: [xfmpress, changelog]
---

0.4.19 shipped `xfm deploy`; 0.4.20 immediately asks: what is the worst thing that happens if someone mistypes the config? The answer was severe — in the official smoke test, a stray `dest: '.'` wiped 99 source and content files. So this release pins down deploy's boundaries completely.

## What changed

### Fixed

- **Destination guards for local deploy.** A `dest` pointing at the site root, any of its ancestors or descendants, the filesystem root, or the user home directory is rejected, with an explanation of where to point instead. `outDir` may not resolve to the site root or into `.xfm/` — the latter could make git deployment recursively copy its own temp repo into the output.
- **No casual force-pushes to source branches.** Git deployment refuses to force-push `main` / `master` / `trunk` without an explicit `--force`; a `repo` pointing at the site itself is also refused.
- **`--dry-run` is now actually dry.** Previously it claimed "no changes were made" while still rewriting `dist` and the incremental cache; now it means what it says.

### Added

- **A `--force` flag** — the one explicit way to confirm pushing to a source branch.
- Five regression tests covering the guards above (191 tests total).

## Should you upgrade

If you use `xfm deploy`, check two things: `dest` and `outDir` must sit outside the site tree; force-pushing `main` / `master` / `trunk` now requires `--force`. If you don't use deploy, this release changes nothing for you. Full configuration notes in the [deploy guide](/en/2026/11/21/xfmpress-deploy/) and the [xfm deploy feature post](/en/2026/11/29/xfmpress-deploy-command/).
