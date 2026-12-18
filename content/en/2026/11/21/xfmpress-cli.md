---
lang: en
translationKey: xfmpress-cli
title: Complete CLI Guide: create / dev / build / new / deploy / clean / info / doctor
date: 2026-11-21 10:20:00
updated: 2026-12-18 16:50:00
description: Options, aliases, safety boundaries and typical usage for all eight xfmpress commands, including the read-only xfm doctor introduced in 0.4.27
category: xfmpress
tags: [xfmpress, tutorial]
series: xfmpress guide
---

This guide covers all eight xfmpress commands and is updated through **0.4.27**. `deploy` joined in 0.4.19, 0.4.20–0.4.23 added its safety guards, and 0.4.27 introduced the eighth command, `doctor`, for read-only diagnostics and CI checks.

# CLI overview

| Command | Description |
| --- | --- |
| `xfm create [dir]` | Create a site, alias `init` |
| `xfm dev [dir]` | Dev server, aliases `serve` / `server` / `preview` |
| `xfm build [dir]` | Production build, aliases `generate` / `gen` |
| `xfm new [layout] "title"` | Create content: post / page / draft |
| `xfm deploy [dir]` | Build and publish per config (git push / local sync), since 0.4.19 |
| `xfm clean [dir]` | Remove build output and cache |
| `xfm info [dir]` | Show the final effective config and deploy target |
| `xfm doctor [dir]` | Read-only checks for Node, config, themes, plugins, template variables, dictionaries and dead links; `--json` / `--no-links`, since 0.4.27 |

Every command except `new` accepts a `[dir]` argument to specify the site path; when omitted, the current directory is used. Global flags: `-h` / `--help` and `-v` / `--version`. A mistyped command suggests the closest match (`xfm buils` → "did you mean `xfm build`?").

## create: create a site

```bash
xfm create my-blog --template=blog --title="My Site"
```

- `--template=blog|docs`: `blog` is the blog template, `docs` is the sidebar docs template
- `--title=`: site title
- Whether "the directory is already a site" is determined by the presence of a config file, so older sites using `.js` / `.cjs` / `.json` configs won't be accidentally overwritten; an existing `package.json` is merged, not replaced
- Writes a `.gitignore` (ignoring `node_modules/`, `dist/`, `.xfm/`, …) and three default scaffolds — see [Quick Start](/en/2026/11/21/xfmpress-quick-start/) for the resulting tree

## dev: dev server

```bash
xfm dev --port=4173 --host=127.0.0.1
```

- `--port`: the port, defaults to 4173 (also changeable via `server.port` in the config)
- `--host=0.0.0.0`: make the server reachable from other devices on the same network
- The config file itself is watched too — saving changes to `xfm.config.mjs` triggers a rebuild, no restart needed; since 0.4.27, Markdown parse caching and a change queue prevent edits made during a rebuild from being lost
- Plugin outputs (`search.json`, `sitemap.xml`, …) are served too, falling back to plugin files when no source route matches

## build: production build

```bash
xfm build --incremental    # enable caching (.xfm/cache.json)
xfm build --dev            # alias of --incremental, kept for compatibility
xfm build --drafts         # include drafts (overrides buildDrafts config)
xfm build --no-drafts      # exclude drafts
xfm build --scheduled      # force-publish posts with future dates
xfm build --no-scheduled   # exclude future posts (default behavior)
```

Note: posts with a future `date` are **held back** by default — they don't appear in pages, RSS, the sitemap, or post list counts, and are published automatically when their time comes; in `dev` mode they remain visible for previewing. The build log reports both "cache hits" and "unchanged files (content identical, not rewritten)" from the write phase.

## new: create content

```bash
xfm new "title"                  # post (default)
xfm new post "title"             # same as above, explicit
xfm new page about               # page, automatically writes layout: page.html and type: page
xfm new draft "title"            # draft, automatically writes draft: true
xfm new "title" --dir=notes      # specify a subdirectory
xfm new "title" --slug=my-post   # specify the slug
xfm new "title" --layout=page    # layout via flag, same as writing it before the title
xfm new "title" --draft          # create a draft
xfm new "title" --force          # overwrite an existing file with the same name
```

Rules:

- **With a single argument, it is always the title** — `xfm new page` creates a post titled "page", not a page
- Multiple arguments are not truncated: `xfm new my article` gives the title "my article"
- Initial content comes from `scaffolds/<layout>.md` in the site; edit it once and every later `xfm new` follows it. Placeholders are `{{ title }}`, `{{ date }}`, `{{ layout }}`, and missing front-matter fields (title, layout, `type: page`, `draft`) are filled in automatically
- Must run from the site root — in an empty directory it errors out instead of creating a file that cannot be built

## deploy: build and publish

Since 0.4.19, a `deploy` config block plus `xfm deploy` builds and publishes in one step — zero dependencies, no CI or push script needed:

```js
// xfm.config.mjs
export default {
  deploy: { type: 'git', repo: 'git@github.com:user/repo.git', branch: 'gh-pages' },
  // deploy: { type: 'local', dest: '/var/www/site' },
};
```

- `type: 'git'`: copies `dist` into a temp repo under `.xfm/deploy`, makes an orphan commit with only the built files, and force-pushes to the remote branch (default `gh-pages`); a fallback commit identity is used automatically when git has no `user.name/email` configured
- `type: 'local'`: mirrors `dist` into a directory **outside the site** — changed files rewritten, extraneous files deleted, empty directories pruned

```bash
xfm deploy                       # build first, then publish per config
xfm deploy --dry-run             # print the plan only: no build, no writes, no push
xfm deploy --no-build            # skip the build, deploy the existing dist
xfm deploy --message="release"   # custom git commit message
xfm deploy --force               # confirm a force-push to main / master / trunk
xfm deploy --keep                # local mode: preserve extraneous destination files
```

**Safety boundaries** (since 0.4.20, so a typo cannot hurt you):

- A `dest` pointing at the site root, its ancestors or descendants, the filesystem root, or the home directory is rejected — the old behaviour let a stray `dest: '.'` wipe 99 source files in the smoke test
- `outDir` may not be the site root or inside `.xfm/` (the latter would make git deployment recursively copy its own temp repo)
- Force-pushing `main` / `master` / `trunk` requires an explicit `--force`; a `repo` pointing at the site itself is rejected
- `--dry-run` is truly dry: it skips the build and no longer secretly rewrites `dist` or the cache
- Only one deploy runs per site at a time (`.xfm/deploy.lock` file lock with stale-pid cleanup), so concurrent runs cannot delete each other's temp repo

For the full walkthrough, see [xfm deploy: build and publish in one command](/en/2026/11/29/xfmpress-deploy-command/) and the [deploy guide](/en/2026/11/21/xfmpress-deploy/).

## doctor: read-only site checks

```bash
xfm doctor                 # check the current site
xfm doctor ./my-site       # check a specific site
xfm doctor --json          # structured output for CI
xfm doctor --no-links      # skip rendering and internal dead-link checks
```

Checks cover the Node version, configuration, output directory, `site.base` / `site.url` pairing, theme capabilities, plugin API and peer versions, content, template-variable lint, theme dictionaries and internal dead links. Nothing is written to `dist/` or `.xfm/`. Any error produces exit code 1; warnings do not fail the command.

## clean and info

```bash
xfm clean    # remove dist/ and the .xfm/ cache (dangerous outDir rejected first)
xfm info     # show the config file found, theme, content/output dirs, plugins and deploy target
```

- `xfm info` lists both plugins declared in the config and those auto-discovered from `package.json` (auto ones are labelled), and since 0.4.21 also prints the effective deploy target: `git → repo#branch`, `local → /absolute/path` (with a keep-files marker), or "未配置". When troubleshooting "the config didn't take effect", "the plugin didn't load" or "the deploy target is wrong", `xfm info` is always the first step
- Since 0.4.22 `xfm clean` validates before deleting: an `outDir` pointing at the site root, an ancestor, the filesystem root, the home directory or `.xfm/` is rejected; the same check guards `build` output

Next: [Configuration in Depth](/en/2026/11/21/xfmpress-config/).
