---
lang: en
translationKey: xfmpress-v0-4-23
title: "xfmpress v0.4.23: cached/worker TOC data matches the main thread, dangerous link protocols blocked"
date: 2026-12-06 17:20:00
description: Worker results now carry headings and the incremental cache stores tocData, so page.toc and transformHtml plugins no longer see empty heading lists; javascript:/data:/vbscript:/file: links are replaced with #.
category: changelog
tags: [xfmpress, changelog]
---

v0.4.23 closes out today's patch run with two fixes: one about build-architecture consistency, one a content-safety backstop.

## What changed

### Fixed

- **Worker and cached renders now expose the same TOC data as the main thread.** Worker results carry `headings` and the incremental cache stores `tocData`. Previously, on large or cache-hit builds, `page.toc` and `transformHtml`-dependent plugins received an empty heading list — the "table of contents sometimes appears, sometimes not" oddity is gone.
- **Markdown links reject dangerous protocols.** `javascript:`, `data:`, `vbscript:` and `file:` URLs (including reference-style links and images) are replaced with `#`. Inline raster images via `data:image/...` remain supported — screenshots and embedded bitmaps are untouched; only executable payloads are blocked.

## Should you upgrade

No configuration changes needed. Two review suggestions: if a custom template or plugin branched on "the TOC is empty on cached builds" (which was never intended), switch it to use the real data; if your content legitimately uses `file:`-style local links, they now render as `#` — replace them with page-relative paths.

That closes the four-release run since 0.4.20: deploy guards, a concurrency lock, clean/path boundaries, and content safety — four doors on one chain. Test baseline stands at 195.
