---
lang: en
translationKey: xfmpress-v0-4-21
title: "xfmpress v0.4.21: deploy locking, xfm info shows the target, streaming file sync"
date: 2026-12-06 16:40:00
description: A .xfm/deploy.lock ensures one deploy per site at a time; the commit fallback only triggers on missing identity; syncLocal streams 64 KB chunks for files over 1 MB; xfm info prints the effective deploy target.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.21 keeps polishing deploy reliability, focusing on three edges that bite: concurrency, swallowed errors, and large-file memory use.

## What changed

### Fixed

- **Concurrent deploys are blocked.** A `.xfm/deploy.lock` file lock (with stale-pid cleanup) ensures only one deploy runs per site at a time — two simultaneous runs can no longer delete each other's temp repo or clobber the same destination.
- **The git commit fallback no longer swallows real errors.** Previously *every* commit failure retried with a fallback identity, hiding pre-commit hook failures, disk-full errors and other genuine problems behind a second (also failing) commit. It now retries only when git's stderr actually reports a missing `user.name` / `user.email`.
- **Large files sync via streaming.** `syncLocal` compares files above 1 MB in 64 KB chunks, short-circuiting on the first difference — memory use stays constant regardless of file size, instead of loading both sides whole.

### Added

- **`xfm info` shows the effective deploy target** — `git → repo#branch`, `local → /absolute/path` (with a keep-files marker), or "未配置" when unset. Diagnosing a config mistake no longer requires opening `xfm.config.mjs`.
- Four regression tests (195 tests total).

## Should you upgrade

No configuration changes needed — just upgrade. If you have ever hit "two deploys ran at once and overwrote each other" or "the commit failed but the error made no sense", this release is for exactly those scenarios.
