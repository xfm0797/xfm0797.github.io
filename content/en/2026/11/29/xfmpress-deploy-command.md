---
lang: en
translationKey: xfmpress-deploy-command
title: "xfm deploy: build and publish in one command (xfmpress 0.4.19)"
date: 2026-11-29 20:30:00
updated: 2026-12-18 16:50:00
description: "0.4.19 adds the deploy command — git mode force-pushes an orphan commit to a remote branch, local mode mirrors dist into a directory, --dry-run previews everything; the npm package finally ships butterfly"
category: xfmpress
tags: [xfmpress, deployment]
---

This guide introduces **`xfm deploy`** from 0.4.19 and is verified against xfmpress 0.4.27. It builds and publishes in one zero-dependency command, with no hand-written push script or GitHub Actions required. The target-directory, branch, dry-run and locking guards added in 0.4.20–0.4.23 still apply; the new `xfm doctor` can perform read-only pre-deployment checks.

```bash
xfm deploy          # build + publish according to the deploy config
xfm deploy --dry-run   # print the plan, touch nothing
```

## Two targets

The new top-level `deploy` field in `xfm.config.mjs` supports two types.

**`type: 'git'` — push to a remote branch**, the classic GitHub Pages project-site flow:

```js
export default {
  deploy: {
    type: 'git',
    repo: 'git@github.com:user/repo.git',
    branch: 'gh-pages',        // default: gh-pages
  },
};
```

It copies `dist/` into a temporary repo under `.xfm/deploy`, creates an **orphan commit** containing only the built files (no source history, so the target branch stays clean), then force-pushes to the remote branch. On machines without `git user.name/email` — CI containers, for instance — a fallback commit identity kicks in automatically instead of failing.

**`type: 'local'` — sync into a local directory**, for your own server or an Nginx web root:

```js
export default {
  deploy: {
    type: 'local',
    dest: '/var/www/site',
  },
};
```

The semantics are mirroring: changed files are overwritten, extraneous files deleted, empty directories pruned. Pair it with a shell alias — `xfm deploy && systemctl reload nginx` — and you are done.

## Four shared flags

| Flag | Effect |
| --- | --- |
| `--dry-run` | Print what would happen (files written, files deleted, branch pushed) without doing it |
| `--no-build` | Skip the build and deploy the existing `dist/` — handy for republishing to a second target |
| `--message=` | Custom commit message for git mode |
| `--keep` | In local mode, keep extraneous files instead of mirroring |

Get used to `--dry-run`: git mode force-pushes, so looking at the plan first is always worth a second.

## Guardrails and errors

Two details worth calling out:

- A `dest` **inside `outDir` is rejected outright** — syncing a directory into itself is caught during validation rather than halfway through a run after deleting source files;
- Missing or malformed config produces an error with **a copy-pasteable example**. Run `xfm deploy` without a `deploy` block and you get two ready-made lines (git and local) — copy one in, change two values, done.

## butterfly is in the package now, too

The 0.4.19 npm package bundles all three themes for the first time: `themes/` now contains `default`, `docs` and `butterfly`. That means the "copy the directory from the repository" step in the [butterfly theme article](/en/2026/11/22/xfmpress-theme-butterfly/) is obsolete — just write `theme: 'butterfly'`. The shorthand resolution logic finally has something to resolve.

## Upgrading

```bash
npm i -D xfmpress@latest
```

Without a `deploy` field behaviour is identical to 0.4.18 — existing configs and CI need no changes. The suite grew from 180 to 187 tests: normalize validation, syncLocal counts/dry-run/keep, deployGit end-to-end against a local bare repo, dry-run not pushing, and runDeploy end-to-end plus error branches — all around deploy.

For a full comparison of deployment options (GitHub Actions, Netlify, Vercel, Nginx, object storage), see [Build and deploy](/en/2026/11/21/xfmpress-deploy/). `xfm deploy` is the one-command version of the "push a branch" and "sync a directory" paths.
