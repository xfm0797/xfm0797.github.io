---
lang: en
translationKey: src-bin-xfm
title: Source notes 01 | bin/xfm.js: the CLI entry point and how seven commands reach the engine
date: 2026-12-17 19:00:00
description: A close reading of bin/xfm.js — hand-written argument parsing, the command table and Hexo-style aliases, edit-distance spelling hints, the build output panel, layout inference for new, and why [xfm] errors skip stack traces.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

`bin/xfm.js` is the file `bin.xfm` in `package.json` points to, and the first module that runs when you type `xfm`. It does exactly three things: **turn command-line arguments into an options object, dispatch the command name to its handler, and print results and errors to the terminal in plain language**. All real build logic lives under `lib/` — the CLI never touches templates or Markdown.

## What it depends on

```js
// Pull the engine entry points in at the top: loadConfig reads config, Site is the build object,
// discover counts plugins, and assertOutputDir is the safety gate for clean
const { loadConfig } = require('../lib/engine/config');
const { Site } = require('../lib/engine/site');
const { discover } = require('../lib/engine/plugins');
const { assertOutputDir } = require('../lib/engine/paths');
// scaffolds provides the content templates for new (title/date/layout placeholders)
const { NEW_LAYOUTS, templateFor, renderTemplate, ensureFrontMatter, normalizeFrontMatter } = require('../lib/cli/scaffolds');
```

The dependency direction is strictly one-way: `bin` requires `lib`, and `lib` never requires `bin`. That lets `bin/xfm.js` export `parseArgs` and `cmdBuild` at the bottom for tests (`module.exports = { parseArgs, cmdBuild }`) without affecting CLI behaviour.

## Design decisions

1. **Zero dependencies**: no commander, yargs or chalk. The argument grammar only covers what the tool itself uses, and colours are a handful of ANSI constants.
2. **The command table is a plain object**: `COMMANDS` is one table, so adding a command means adding one line. Aliases live in a separate `ALIASES` table, borrowed from Hexo habits (`hexo init` / `hexo generate`).
3. **Each command reads its own options**: `parseArgs` performs only the coarsest parsing; whether an option is boolean or string is decided inside the command, so commands cannot pollute each other's options.
4. **Errors are thrown once**: command functions `throw`, and `main()` prints the error and calls `process.exit(1)`. By convention, an error starting with `[xfm]` is a user-facing message that already includes the fix, so no stack trace is printed.

## Key code

### 1. Terminal colouring: automatic fallback when not a TTY

```js
const tty = process.stdout.isTTY;
// When output is piped or running in CI, isTTY is undefined — return the raw string
// so escape codes like \x1b[32m never end up in a log file
const paint = (color, s) => (tty ? color + s + C.reset : s);
const logo = `${paint(C.cyan, '⚡')} ${paint(C.bold, 'xfm')}`;
```

### 2. parseArgs: three forms

```js
function parseArgs(argv) {
  const args = { _: [] };                      // positional arguments go into args._
  for (let i = 0; i < argv.length; i++) {
    const a = argv[i];
    if (a.startsWith('--')) {
      const [k, v] = a.slice(2).split('=');    // split on the first =: --slug=a=b gives v = "a"
      if (v !== undefined) args[k] = v;        // --port=4173 → "4173"
      else if (argv[i + 1] && !argv[i + 1].startsWith('-')) args[k] = argv[++i]; // --port 4173
      else args[k] = true;                     // no value, or the next token is another option → boolean true
    } else if (a.startsWith('-') && a.length > 1) {
      args[a.slice(1)] = true;                 // short flags only: -h / -v, never with a value
    } else {
      args._.push(a);
    }
  }
  return args;
}
```

Because the value of a `--` option may be the string `"true"` or the boolean `true`, a small helper is used everywhere afterwards:

```js
const truthy = (v) => v === true || v === 'true' || v === '1' || v === 'yes';
```

### 3. build: make "what happened" visible

`cmdBuild` itself is only a few lines: `loadConfig → new Site → init → build`. The interesting part is the output. xfmpress plugins are external npm packages, so whether they are installed and whether they took effect has to be visible:

```js
// Draft / scheduled toggles come only from config and explicit flags; they are never mixed with --incremental
if (args.drafts !== undefined) config.buildDrafts = truthy(args.drafts);
if (truthy(args['no-drafts'])) config.buildDrafts = false;

// Plugins are external packages: list the names actually loaded, or print the install hint when none
const loaded = site.plugins.names();
console.log(`  plugins   ${loaded.length ? loaded.join(', ') : 'none (npm i -D xfm-plugin-xxx as needed)'}`);

// Extra files are what plugins push into site.extraFiles after render (sitemap, rss, search.json…)
const extras = (site.extraFiles || []).map((f) => f.path);

// Only show the incremental hit count when > 0, so a normal build adds no noise
if (site.stats.cached) console.log(`  cache     ${site.stats.cached} pages (incremental build)`);
```

Note that `--dev` is only a compatibility alias for `--incremental` inside build (`incremental: truthy(args.incremental) || truthy(args.dev)`). Build is always production semantics; drafts are controlled by `buildDrafts`. That distinction caused a real bug in 0.4.x, which is why the comment is so blunt.

### 4. new: layout inference and slug generation

`xfm new [layout] <title>` is ambiguous about whether the first word is a layout or part of the title. The rule implemented here is: **only treat the first positional argument as a layout when there are at least two positionals and the first one is a known layout**.

```js
const positional = (args._ || []).map(String);
let layout = args.layout ? String(args.layout).toLowerCase() : '';
let title = positional[0] || '';
let typo = '';
if (!layout && positional.length > 1 && NEW_LAYOUTS[positional[0].toLowerCase()]) {
  layout = positional[0].toLowerCase();          // xfm new page about → page / about
  title = positional.slice(1).join(' ');
} else if (!layout && positional.length > 1) {
  // First word is not a layout: check for a typo (pge / pgae) and remember it for a hint,
  // but keep the whole string as the title
  const guess = Object.keys(NEW_LAYOUTS).find((k) => editDistance(positional[0].toLowerCase(), k) <= 2);
  if (guess) typo = guess;
  title = positional.join(' ');
}
```

Slug generation uses Unicode property classes, so Chinese titles survive:

```js
// Collapse every non letter/digit run to -, trim leading/trailing -, fall back to post for symbol-only titles
const slug = String(args.slug || title)
  .toLowerCase()
  .replace(/[^\p{L}\p{N}]+/gu, '-')
  .replace(/^-+|-+$/g, '') || 'post';
```

A name collision is not an error; the file is numbered `-2`, `-3`, and only `--force` overwrites:

```js
if (!args.force) {
  let n = 2;
  while (fs.existsSync(file)) file = path.join(dirPath, `${slug}-${n++}.md`);
}
```

The generated text ends with two safety passes: `normalizeFrontMatter` re-serialises the raw title into a quoted YAML string (so a title with `:` or `#` cannot corrupt the file), and `ensureFrontMatter` force-writes `layout / type / draft`. Even if a user's custom scaffold has them wrong, a draft cannot accidentally be published:

```js
text = ensureFrontMatter(text, {
  title: JSON.stringify(String(title)),
  date, layout: spec.layout, type: spec.type,
  draft: draft ? 'true' : scaffoldDraft ? 'false' : undefined,
}, ['layout', 'type', 'draft']);   // third argument: these keys cannot be overridden by old scaffold values
```

### 5. clean: validate first, then delete

```js
async function cmdClean(args) {
  const root = path.resolve(args._[0] || process.cwd());
  const config = await loadConfig(root);
  // Critical: if outDir is . / .. / ~, a recursive rm would wipe the source or the parent directory
  const out = assertOutputDir(root, config.outDir);
  for (const t of [out, path.join(root, '.xfm')]) {
    await fs.promises.rm(t, { recursive: true, force: true });
  }
}
```

`assertOutputDir` lives in `lib/engine/paths.js` and refuses the site root, parent directories, the filesystem root, the user's home directory and the `.xfm` cache directory.

### 6. Dispatch: own-property checks

```js
const own = (obj, k) => Object.prototype.hasOwnProperty.call(obj, k);
// own is mandatory: otherwise `xfm constructor` or `xfm toString` would hit functions on the prototype chain
const resolved = own(COMMANDS, cmd) ? cmd : own(ALIASES, cmd) ? ALIASES[cmd] : null;
```

Suggestions for an unknown command happen in two tiers: prefix first (`bu` → `build`), then edit distance with a threshold of 2:

```js
function suggestCommand(name) {
  const pool = [...Object.keys(COMMANDS).filter((k) => k !== 'help'), ...Object.keys(ALIASES)];
  const lower = name.toLowerCase();
  const prefix = pool.filter((k) => k.startsWith(lower) && k !== lower).sort((a, b) => a.length - b.length)[0];
  if (prefix) return prefix;
  let best = null, bestD = Infinity;
  for (const k of pool) {
    const d = editDistance(lower, k);          // plain Levenshtein, two rolling rows
    if (d < bestD) { best = k; bestD = d; }
  }
  return bestD <= 2 ? best : null;
}
```

### 7. main: the error backstop

```js
try {
  await fn(args);
} catch (e) {
  const msg = String((e && e.message) || e);
  // [xfm] errors thrown by the engine already explain the fix; dumping a stack trace would bury it
  const detail = msg.startsWith('[xfm]') ? msg : e.stack || msg;
  console.error(`\n✗ something went wrong\n${detail}\n`);
  process.exit(1);
}
```

## Details that are easy to miss

- Only `new` insists the current directory is a site (it checks for `content/` or the config source `config.__source`). Every other command accepts an optional `[dir]` argument and falls back to `process.cwd()`.
- `dev` attaches `shutdown` to both `SIGINT` and `SIGTERM`, calling `dev.close()` before exiting so ports and file watchers are not left behind.
- `deploy` runs `cmdBuild` and then `runDeploy`. `shouldBuild(args)` lets `--no-build` and `--dry-run` skip the build — dry-run promises "change nothing", and a build itself would rewrite `dist/` and the cache.
- `info` merges and de-duplicates plugins from config and from automatic `package.json` discovery, marking the automatic ones, and prints the deployment target so you can confirm effective values while debugging.

## Further reading

- [Complete CLI guide](/en/2026/11/21/xfmpress-cli/)
- [Source notes 02 | lib/index.js](/en/2026/12/17/src-lib-index/)
