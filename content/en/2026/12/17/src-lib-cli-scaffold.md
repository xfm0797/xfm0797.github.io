---
lang: en
translationKey: src-lib-cli-scaffold
title: "Source notes 17 | lib/cli/scaffold.js: xfm create builds a site that runs immediately"
date: 2026-12-17 19:00:00
description: The create scaffold collects every new-site file in one Map and writes them at once — blog and docs templates, hasConfig to avoid overwrites, an existing .gitignore kept as-is, package.json merged rather than rewritten, and a checklist of next commands at the end.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

The goal of `xfm create my-blog` is modest: **produce a directory where typing `xfm dev` already shows a page**. The implementation lives entirely in one `scaffold()` function, 265 lines.

## Design decisions

1. **Collect files in memory first, then write once.** A `Map<relative path, content>` gathers everything before a single pass of `mkdir` + `writeFile`. That lets generation adjust on the fly (for example skip `.gitignore` if present) and would make a future `--dry-run` preview easy.
2. **Only two templates**: `blog` and `docs`, switched at a few places with ternaries (navigation, default layout, sample content).
3. **Never overwrite an existing site**: decided by `hasConfig()`, and only `--force` allows continuing.
4. **Merge rather than rewrite `package.json`**: the directory may already have plugins installed with `npm i`.

## Key code

### 1. Arguments and the overwrite guard

```js
const TEMPLATES = ['blog', 'docs'];

async function scaffold(args) {
  const target = path.resolve(args._[1] || args._[0] || '.');
  const template = args.template || 'blog';
  if (!TEMPLATES.includes(template)) {
    console.error(`Unknown template: ${template} (available: ${TEMPLATES.join(' / ')})`);
    process.exit(1);
  }
  // Recognising only xfm.config.mjs would miss sites configured with .js / .cjs / .json or the package.json "xfm" field,
  // and continuing would wipe their existing content/ directory
  if (hasConfig(target) && !args.force) {
    console.error(`Directory is already an xfm site: ${target}\n  Add --force to regenerate anyway (overwrites same-named files in content/)`);
    process.exit(1);
  }
```

`target` uses `args._[1] || args._[0] || '.'`: in `xfm create my-blog` the word `create` is the command name, so remaining positionals start at `args._[0]`; but the alias `xfm init my-blog` takes the same path, and this expression supports both.

`hasConfig` comes from `config.js` and uses the same file list as `loadConfig` (`xfm.config.mjs / .js / .cjs / .json / config.js` plus the `xfm` field in `package.json`) — "is this a site" and "can config be read" must use one set of rules, otherwise `create` would think a directory is empty when it is actually an older site configured with `.json`.

### 2. Collecting files in a Map

```js
const files = new Map();

// The two fxm.config.mjs files differ only in navigation, theme name and default layout
const layout = template === 'docs' ? 'page.html' : 'post.html';
const nav = template === 'docs'
  ? `[ { title: 'Home', url: '/' }, { title: 'About', url: '/about/' } ]`
  : `[ { title: 'Home', url: '/' }, { title: 'Categories', url: '/categories/' }, { title: 'Archives', url: '/archives/' }, { title: 'About', url: '/about/' } ]`;
files.set('xfm.config.mjs', `export default { ... }`);
files.set('content/index.md', `---\ntitle: Home\nlayout: index.html\n---\n`);
files.set('content/about.md', `...`);
if (template === 'blog') files.set('content/posts/hello-world.md', `...`);
else { files.set('content/docs/getting-started.md', `...`); files.set('content/docs/configuration.md', `...`); }

// Two placeholder directories: empty directories are not tracked by git, so .gitkeep preserves the structure
files.set('plugins/.gitkeep', '');
files.set('public/.gitkeep', '');
// Output and cache should not be committed: without this, the first build turns git status red
files.set('.gitignore', ['node_modules/', 'dist/', '.xfm/', '.DS_Store', 'Thumbs.db', ''].join('\n'));
// Write the built-in scaffolds into the site so edits take effect immediately
for (const [layout, text] of Object.entries(DEFAULT_SCAFFOLDS)) {
  files.set(`scaffolds/${layout}.md`, text);
}
```

A few details:

- **`.gitkeep`**: `plugins/` and `public/` are empty and Git does not track empty directories; an empty file preserves the structure so the directory already exists when users put things in it;
- **`.gitignore`**: without it, `dist/` and `.xfm/` appear in `git status` after the first `xfm build`;
- **`scaffolds/`**: writes out `DEFAULT_SCAFFOLDS` from [`scaffolds.js`](/en/2026/12/17/src-lib-cli-scaffolds/), so editing those files is editing the templates for `xfm new`;
- **`README.md`**: also gives the user the commands and plugin list.

### 3. Writing: the only exception is .gitignore

```js
for (const [rel, content] of files) {
  const abs = path.join(target, rel);
  // Keep an existing .gitignore: the user may have added rules beyond dist/
  if (rel === '.gitignore' && fs.existsSync(abs)) continue;
  await fs.promises.mkdir(path.dirname(abs), { recursive: true });
  await fs.promises.writeFile(abs, content);
}
```

Note that `mkdir` is called once per file inside the loop — `{ recursive: true }` is idempotent for existing directories, so the cost is negligible and there is no need to compute the directory tree upfront.

### 4. package.json: merge, do not rewrite

```js
async function writePackageJson(target) {
  const file = path.join(target, 'package.json');
  let pkg = null;
  try { pkg = JSON.parse(await fs.promises.readFile(file, 'utf8')); } catch (e) { /* missing or invalid JSON: create new */ }

  const out = pkg && typeof pkg === 'object' && !Array.isArray(pkg) ? pkg : {};
  const fallback = path.basename(target).replace(/[^a-zA-Z0-9._-]/g, '-').toLowerCase() || 'xfm-site';
  if (!out.name) out.name = fallback;          // non-ASCII directory names fall back to a valid package name
  if (!out.version) out.version = '1.0.0';
  if (out.private === undefined) out.private = true;   // a site is not a package to publish
  out.scripts = Object.assign({}, out.scripts);
  if (!out.scripts.dev) out.scripts.dev = 'xfm dev';
  if (!out.scripts.build) out.scripts.build = 'xfm build';

  await fs.promises.writeFile(file, JSON.stringify(out, null, 2) + '\n');
}
```

Every line is "fill in only when missing": if the directory already has the user's `name` / `version` / `dependencies` / `scripts`, none may be lost — the comment's scenario is "`npm i -D xfm-plugin-rss` first, then `create`", where rewriting would wipe the plugin dependency. `private: true` distinguishes a site from "a package to publish to npm": without it, `npm publish` could go out by mistake.

### 5. Finishing: say what exists now and what to do next

```js
// If plugins were already installed in the directory (npm i before create), report them directly
const installed = discover(target).map((n) => n.replace(/^(@[^/]+\/)?xfm-plugin-/, ''));
const pluginLine = installed.length ? `${installed.join(', ')} (from package.json)` : 'the engine ships no plugins; install on demand and they take effect:';

const cdLine = rel === '.' ? '' : `    cd ${rel}\n`;   // already in the target directory: no need to suggest cd
console.log(`
⚡ Site created: ${rel}

  template    ${template}
  plugins     ${pluginLine}...
  next steps

${cdLine}    xfm dev          # start the development server
    xfm build        # production build
`);
```

`discover(target)` reuses the plugin system's auto-discovery, listing "plugins already installed in the directory" instead of always saying "install on demand".

## Further reading

- [Source notes 16 | lib/cli/scaffolds.js](/en/2026/12/17/src-lib-cli-scaffolds/)
- [Quick start: what the generated directory looks like](/en/2026/11/21/xfmpress-quick-start/)
