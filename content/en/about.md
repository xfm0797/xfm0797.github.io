---
lang: en
translationKey: about
title: About
date: 2021-03-30 15:57:51
updated: 2026-12-17 22:00:00
layout: page.html
type: page
---

This is the official website of **XFMpress** — a zero-dependency static site generator for Node.js.

## What you'll find here

- **xfmpress tutorials**: 13 articles broken down by topic, covering installation, configuration, theming, plugins, and deployment — plus notes on the 0.4.19 `xfm deploy` command and the XFM Desktop download and usage guide. Read them in order via the series page or the Chinese tutorials section
- **Changelog**: one article per release tag from v0.1.1 to v0.4.27 — what the version solved, what changed behaviour, and whether an upgrade needs work
- **Themes**: one article for each of the seven themes under `themes/` — the official `default` (blog), `docs` (documentation), `butterfly` (frosted cards), `nav` (link directory), `company` (corporate website) and `enterprise` (B2B product catalog), plus `xfmpress-theme-anziyu`, the theme this site runs on — and a complete installation and configuration guide for anziyu
- **Official plugins**: one article for each of the 18 packages under `packages/`, from analytics and comments to search, RSS, sitemap, PWA and sharing — configuration keys and generated output included
- **Code notes**: one article for each of the 18 core source files — `bin/xfm.js`, `lib/index.js`, `lib/cli/*` and `lib/engine/*` — plus 18 more for the XFM Desktop sources: `main.go`, `app.go`, `internal/xfm/*`, `internal/app/*`, `internal/ui/embed.go` and `frontend/*`. Each covers what the file is responsible for, the design trade-offs behind it, and annotated key code; available in both Chinese and English, read in order via the `xfmpress source notes` and `xfm desktop source notes` series

## About the author

XFM, who enjoys tinkering with static sites and toolchains. Besides xfmpress, there is also the companion [hexo-theme-xfm](https://github.com/xfm0797/hexo-theme-xfm) theme.

## About this site itself

Built with xfmpress, automatically deployed to GitHub Pages via GitHub Actions, and served redundantly through Cloudflare Pages. Post permalinks keep the `/YYYY/MM/DD/<slug>/` format — unchanged since the Hexo days.

> Most posts on this site are written in Chinese. English content grows over time; start with [Getting Started](/en/2026/11/21/xfmpress-install/).
