---
lang: en
translationKey: src-lib-engine-paths
title: "Source notes 04 | lib/engine/paths.js: path safety, so front-matter cannot write outside dist"
date: 2026-12-17 19:00:00
description: The two most dangerous operations in a static site generator are deleting directories and writing files from URLs. In 70 lines paths.js provides three gates — within, safeJoin and assertOutputDir — plus hasParentTraversal, which decodes a path before checking its segments for parent traversal.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

This is one of the shortest files in the engine and one of the first you should read. It does one thing: **every filesystem path goes through here first**.

## What it guards against

The opening comment names two scenarios:

1. **Deleting directories** (`xfm clean`): if `outDir` is set to `.`, `..` or `~`, one `rm -rf` takes out the source or the parent directory.
2. **Writing files from page URLs**: a front-matter `url: ../../evil`, or URL-encoded forms like `%2e%2e`, could write files outside `dist/`.

These operations are spread across `bin/xfm.js` (clean), `site.js` (writing output) and `deploy.js` (local sync and the temporary git repository). If every call site implemented its own check, one would eventually be missed — so they are centralised here.

## Key code

### 1. within: does base contain target

```js
const within = (base, target) => {
  const r = path.relative(base, target);
  // empty r = the same path; starting with .. or still absolute (Windows cross-drive) = not inside
  return r === '' || (r !== '..' && !r.startsWith('..' + path.sep) && !path.isAbsolute(r));
};
```

Two details are easy to get wrong:

- compare against `'..' + path.sep`, not `startsWith('..')`, otherwise a sibling directory literally named `..foo` would be misjudged as escaping;
- `path.isAbsolute(r)` covers cross-drive cases on Windows (`C:` vs `D:`), where `path.relative` still returns an absolute path.

### 2. hasParentTraversal: decode first, then inspect each segment

```js
function hasParentTraversal(input) {
  let s = String(input == null ? '' : input).replace(/\\/g, '/');   // normalise Windows backslashes first
  try { s = decodeURIComponent(s); } catch (e) { /* invalid escapes are checked as-is */ }
  return s.split('/').includes('..');   // exact segment match: a file named a..b is fine
}
```

As with `within`, `split('/').includes('..')` is used rather than `includes('..')`: a legitimate filename like `hello..world` must not be blocked.

### 3. safeJoin: write-time escape prevention

```js
function safeJoin(base, rel, label = 'output') {
  const absBase = path.resolve(base);
  const relStr = String(rel == null ? '' : rel);
  const target = path.resolve(absBase, relStr);
  if (!within(absBase, target)) {
    throw new Error(
      `[xfm] ${label} path escapes the output directory, refusing to write: ${relStr}\n` +
        '  Check front-matter url / permalink / slug, and the path of plugin extraFiles'
    );
  }
  return target;
}
```

The error carries a `label`: writing a page uses "page", a plugin artifact uses "plugin output", so you can tell who wrote the offending path. It also points at the next place to look (url / permalink / slug / extraFiles), following the project-wide rule that `[xfm]` errors must include their fix.

### 4. assertOutputDir: a blocklist for output directories

```js
function assertOutputDir(root, outDir) {
  const absRoot = path.resolve(root);
  const abs = path.resolve(root, outDir);
  const fsRoot = path.parse(abs).root;
  const home = path.resolve(os.homedir());
  const xfmDir = path.resolve(absRoot, '.xfm');

  if (
    abs === absRoot ||        // the output directory is the site root
    within(abs, absRoot) ||   // the output directory contains the site root (would delete the parent)
    abs === fsRoot ||         // /
    abs === home || within(abs, home) ||   // the home directory or something containing it
    within(abs, xfmDir) || within(xfmDir, abs)  // overlaps the .xfm cache either way
  ) {
    throw new Error(
      `[xfm] outDir cannot point at the site directory, its parent, the filesystem root, the home directory or .xfm: ${outDir}\n` +
        '  Use a dedicated output directory; the default is dist'
    );
  }
  return abs;
}
```

Note that it **allows directories outside the site**: `outDir: '/var/www/dist'` is perfectly valid and a real deployment case. It only excludes the five locations that must never be deleted. Read the direction of each check carefully:

- `within(abs, absRoot)` means abs contains absRoot — i.e. the output directory is a parent of the site (such as `..`), and deleting it deletes the site;
- `within(abs, home)` means the output directory contains the home directory — such as `~` itself.

## Who calls it

| Call site | Function | Purpose |
| --- | --- | --- |
| `bin/xfm.js` `cmdClean` | `assertOutputDir` | Confirm `outDir` is not dangerous before deleting |
| `site.js` writing output | `safeJoin` | Page routes and plugin `extraFiles` cannot escape the output directory |
| `site.js` collecting pages | `hasParentTraversal` | Reject URLs / slugs containing `..` |
| `deploy.js` | `within` | Check whether `deploy.dest` / `deploy.repo` overlap the site |

The same `within` serves both "writing" and "deploying" semantics: the comment in `deploy.js` says path boundary checks live in `paths.js`, so deploy, clean and output writing share one definition.

## A pattern worth copying

Every function is a **pure function that throws** — no `process.exit`, no printing. That way the CLI can use them (errors bubble up to `main()` for uniform rendering) and tests can assert with `assert.throws`. Leaving side effects to the caller is why these 70 lines stay dependency-free and reusable.

## Further reading

- [Source notes 03 | lib/engine/config.js](/en/2026/12/17/src-lib-engine-config/)
- [Source notes 18 | lib/cli/deploy.js](/en/2026/12/17/src-lib-cli-deploy/)
