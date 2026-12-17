---
lang: en
translationKey: src-lib-engine-theme
title: "Source notes 11 | lib/engine/theme.js: theme loading, template inheritance and mtime caching"
date: 2026-12-17 19:00:00
description: The Theme class does five things — read theme.config.js, resolve template paths, read and split extend/block, flatten the inheritance chain, and render while adding site.base at the exit. Three details hide inside: mtime caching, the $& metacharacter fix and recursive includes.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

A theme directory looks like this:

```
theme.config.js   optional, exposes layout mappings and hooks
layouts/          page skeletons (may extend base.html)
partials/         small fragments
assets/           static assets (copied to the site's assets/)
```

`theme.js` turns that directory structure into a renderable object, centred on a 141-line `Theme` class.

## Key code

### 1. load: reading theme config

```js
static async load(dir, site) {
  const theme = new Theme(dir, site);
  const cfgFile = path.join(dir, 'theme.config.js');
  if (fs.existsSync(cfgFile)) {
    delete require.cache[require.resolve(cfgFile)];   // dev hot reload must pick up new config
    const mod = require(cfgFile);
    // Two styles supported: export an object, or export a function (site) => config
    theme.config = typeof mod === 'function' ? mod(site) : mod;
  }
  return theme;
}
```

### 2. Three caches: fileCache / tplCache / includeIndex

The constructor declares three Maps, each solving one performance problem:

| Cache | Key → value | Purpose |
| --- | --- | --- |
| `fileCache` | absolute path → `{ mtime, source, parent, blocks }` | Avoids `readFileSync` + regex block splitting on every page |
| `tplCache` | absolute path → `{ mtime, fn }` | Reuses compiled functions; each template compiles once |
| `includeIndex` | include name → absolute path | Avoids three `existsSync` calls per include |

Both caches validate with `mtime`: when a template file changes during dev, the new mtime triggers a re-read and re-compile, with no manual `invalidate()` needed (`invalidate()` remains as a fallback for whole-directory switches and similar cases).

### 3. resolve: layouts and partials are both directly addressable

```js
resolve(name) {
  const cached = this.includeIndex.get(name);
  if (cached) return cached;
  const candidates = [
    path.join(this.dir, 'layouts', name),
    path.join(this.dir, 'partials', name),
    path.join(this.dir, name),
  ];
  for (const c of candidates) {
    if (fs.existsSync(c)) { this.includeIndex.set(name, c); return c; }
  }
  throw new Error(`[xfm] template not found: ${name} (theme: ${this.dir})`);
}
```

So `{% include "sidebar.html" %}` in a template does not need to know whether the file is under `layouts/` or `partials/`.

### 4. read: splitting out extend and block

```js
read(absPath) {
  const st = fs.statSync(absPath);
  const cached = this.fileCache.get(absPath);
  if (cached && cached.mtime === st.mtimeMs) return cached;    // unchanged mtime: return immediately
  let source = fs.readFileSync(absPath, 'utf8');
  let parent = null;

  // both spellings, extend and extends, are accepted
  const ext = /^\s*{%\s*extend[s]?\s+["'](.+?)["']\s*%}/.exec(source);
  if (ext) parent = ext[1];

  const blocks = new Map();
  // non-greedy block content; supports {% block main %} and {% block main %}{% endblock %}
  const blockRe = /{%\s*block\s+([\w-]+)\s*%}([\s\S]*?){%\s*endblock\s*%}/g;
  let m;
  while ((m = blockRe.exec(source))) blocks.set(m[1], m[2]);

  const entry = { mtime: st.mtimeMs, source, parent, blocks };
  this.fileCache.set(absPath, entry);
  return entry;
}
```

### 5. flatten: merging the inheritance chain at compile time

`{% extend "base.html" %}` is not a runtime feature — before compiling, the parent source is read and the child's blocks replace same-named blocks in the parent, producing one complete source string.

```js
flatten(absPath, depth = 0) {
  if (depth > 10) throw new Error('[xfm] template inheritance is too deep');   // guards against cycles
  const tpl = this.read(absPath);
  if (!tpl.parent) return tpl.source;
  const parentAbs = this.resolve(tpl.parent);
  let parentSrc = this.flatten(parentAbs, depth + 1);          // flatten the parent chain first
  for (const [name, content] of tpl.blocks) {
    const re = new RegExp(`{%\\s*block\\s+${name.replace(/[-/\\^$*+?.()|[\]{}]/g, '\\$&')}\\s*%}([\\s\\S]*?){%\\s*endblock\\s*%}`, 'g');
    re.lastIndex = 0;
    const hasBlock = re.test(parentSrc);
    // Replacement must use a function: if block content contains $& / $1 / $`, a string replacement
    // would expand them as metacharacters and corrupt the output.
    if (hasBlock) {
      re.lastIndex = 0;
      parentSrc = parentSrc.replace(re, () => content);
    } else parentSrc += content;   // parent has no such block: append to the end
  }
  return parentSrc;
}
```

Two pitfalls, both documented in comments:

- **Function replacement**: in `String.prototype.replace`, `$&`, `$1` and `` $` `` have special meaning in the replacement string. Template content containing `$&` (a code sample, say) would be expanded into something else. Passing `() => content` avoids metacharacter interpretation.
- **Escaping block names**: block names may contain `-` (`main-content`), so they are escaped before being interpolated into a regex, where `-` could otherwise act as a quantifier.

### 6. render: recursive includes and base at the exit

```js
render(layout, ctx) {
  const fn = this.template(layout);
  // include reuses the same env recursively, so a partial that includes another partial expands correctly
  const env = {
    globals: { site: this.site },
    include: (name) => this.templateAbs(this.resolve(name))(ctx, env),
  };
  // One place adds the site.base prefix at the exit: root-absolute paths in templates, Markdown links and
  // raw user HTML are all normalised here, so the template layer never worries about a deployment sub-path.
  return applyBase(fn(ctx, env), this.site && this.site.base);
}
```

The `include` closure captures `env` itself, so a `{% include "tag-list.html" %}` inside `partials/sidebar.html` still sees the same context and site globals. The final `applyBase` is the single exit for sub-path deployment — see [the url.js article](/en/2026/12/17/src-lib-engine-url/).

## Why merge at compile time rather than runtime

With runtime inheritance, every page render would walk the block chain again; after compile-time merging, `render` gets one already-expanded function and includes are backed by a template function cache. The cost is that the template cache has to be tied to mtime — exactly why `tplCache` stores `{ mtime, fn }`.

## Further reading

- [Source notes 10 | lib/engine/template.js](/en/2026/12/17/src-lib-engine-template/)
- [Source notes 05 | lib/engine/url.js](/en/2026/12/17/src-lib-engine-url/)
