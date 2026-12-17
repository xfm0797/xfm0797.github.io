---
lang: en
translationKey: src-lib-cli-scaffolds
title: "Source notes 16 | lib/cli/scaffolds.js: content templates for new, and the front-matter safety net"
date: 2026-12-17 19:00:00
description: scaffolds.js defines the post / page / draft layouts and built-in templates, plus two text-level tools — normalizeFrontMatter re-serialises titles so YAML-special characters cannot break the file, and ensureFrontMatter fills gaps and overrides wrong values in custom scaffolds.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

Both `xfm new` and `xfm create` use this file. It is isomorphic to Hexo's `scaffolds/`: a `scaffolds/<layout>.md` in the site root decides what `xfm new <layout> <title>` generates, with three placeholders:

```
{{ title }}   the title
{{ date }}    current time (local timezone)
{{ layout }}  target layout file name, e.g. post.html
```

When the site has no such file, a built-in template is used. `xfm create` writes the built-ins into the new site's `scaffolds/` directory so they can be edited directly.

## Key code

### 1. The three layouts

```js
const NEW_LAYOUTS = {
  //      target dir  layout file     draft?    type
  post:  { dir: 'posts', layout: 'post.html', draft: false },
  page:  { dir: '',      layout: 'page.html', draft: false, type: 'page' },
  draft: { dir: 'posts', layout: 'post.html', draft: true },
};
```

- `post`: `content/posts/<slug>.md`, included in post listings, RSS and search;
- `page`: `content/<slug>.md`, where `type: page` keeps it out of listings (fixed pages such as About or Contact);
- `draft`: same as post, but with `draft: true` in front-matter, so production builds skip it.

`type: page` is the only "extra field" in the whole layout table, written into front-matter by `ensureFrontMatter` at generation time.

### 2. templateFor: read the site template and normalise line endings

```js
function templateFor(siteRoot, layout) {
  const file = scaffoldPath(siteRoot, layout);
  let text = null;
  try { text = fs.readFileSync(file, 'utf8'); } catch (e) { /* no custom scaffold: use the built-in */ }
  if (text && text.trim()) {
    // Normalise to LF: a CRLF scaffold saved on Windows would produce mixed line endings when fields are appended
    const clean = text.replace(/^\ufeff/, '').replace(/\r\n?/g, '\n');
    return { text: clean, from: path.relative(siteRoot, file).replace(/\\/g, '/') };
  }
  return { text: DEFAULT_SCAFFOLDS[layout] || DEFAULT_SCAFFOLDS.post, from: null };
}
```

The `from` field in the return value tells the user during `xfm new` whether "template: scaffolds/post.md" or the built-in was used. BOM and CRLF handling both exist so the later line-based editing gets clean input.

### 3. renderTemplate: replacing only three placeholders

```js
function renderTemplate(text, vars) {
  return text.replace(/\{\{\s*(title|date|layout)\s*\}\}/g, (m, key) =>
    vars[key] == null ? '' : String(vars[key])
  );
}
```

Only the three whitelisted names are recognised, and `\s*` allows both `{{title}}` and `{{ title }}`. Any other `{{ }}` is kept verbatim — a scaffold is plain text substitution, not a template engine.

### 4. normalizeFrontMatter: stop colons in titles from breaking YAML

```js
function normalizeFrontMatter(text) {
  if (!text.startsWith('---')) return text;
  const end = text.indexOf('\n---', 3);
  if (end === -1) return text;

  const head = text.slice(4, end).split('\n').map((line) => {
    const m = /^(title|description)\s*:\s*(.*)$/.exec(line);
    if (!m) return line;
    let v = m[2].trim();
    if (!v) return line;                              // left blank: the title falls back to the file name
    if (/^".*"$|^'.*'$/.test(v)) v = v.slice(1, -1);  // strip existing quotes to avoid doubling them
    return `${m[1]}: ${JSON.stringify(v)}`;          // serialise uniformly as a JSON string
  }).join('\n');
  return '---\n' + head + text.slice(end);
}
```

The problem described in the comment is concrete: a title may contain `:` or `#`, or start with `-`, and `{{ title }}` in the template is inserted bare. A title like `Rust: Ownership` inserted raw becomes `title: Rust: Ownership`, which YAML parses as odd nesting. Re-serialising with `JSON.stringify` wraps it in quotes, and also handles the case where the user already wrote `title: "{{ title }}"` — quotes are stripped before serialising, so the result is not `""Rust: Ownership""`.

### 5. ensureFrontMatter: fill gaps, and override when it matters

This is the longest function in the file (about 35 lines) because it handles three cases:

```js
function ensureFrontMatter(text, fields, forceKeys = []) {
  const force = new Set(forceKeys);
  const defined = ([, v]) => v !== undefined && v !== null && v !== false && v !== '';
  const entries = Object.entries(fields).filter(defined);

  // Case A: no front-matter at all — prepend the fields
  if (!text.startsWith('---')) {
    return `---\n${entries.map(([k, v]) => `${k}: ${v}`).join('\n')}\n---\n\n${text}`;
  }
  const end = text.indexOf('\n---', 3);
  if (end === -1) return text;

  const out = [];
  const seen = new Set();
  for (const line of text.slice(3, end).split('\n')) {
    const m = /^([A-Za-z0-9_-]+)\s*:/.exec(line);
    const key = m && m[1];
    if (!key || !Object.prototype.hasOwnProperty.call(fields, key)) { out.push(line); continue; }
    seen.add(key);
    const v = fields[key];
    // Case B: when the expected value is empty/undefined the original line stays (the scaffold value is what it wanted)
    // Case C: keys listed in forceKeys are rewritten to the expected value
    out.push(force.has(key) && defined([key, v]) ? `${key}: ${v}` : line);
  }

  // Missing keys are inserted together before any trailing blank lines
  const missing = entries.filter(([k]) => !seen.has(k)).map(([k, v]) => `${k}: ${v}`);
  if (missing.length) {
    let at = out.length;
    while (at > 0 && !out[at - 1].trim()) at--;
    out.splice(at, 0, ...missing);
  }
  return '---' + out.join('\n') + text.slice(end);
}
```

Why `forceKeys`? This is how `bin/xfm.js` calls it:

```js
text = ensureFrontMatter(text, {
  title: JSON.stringify(String(title)),
  date, layout: spec.layout, type: spec.type,
  draft: draft ? 'true' : scaffoldDraft ? 'false' : undefined,
}, ['layout', 'type', 'draft']);   // third argument: these keys cannot be won by old scaffold values
```

It addresses two real failures:

- **"a page becomes a post"**: a custom scaffold forgot `type: page`, so the generated About page shows up in post listings;
- **"a draft gets published"**: the scaffold says `draft: false` even though the user ran `xfm new draft`, or conversely a leftover `draft: true` in the `post` template stops posts from ever publishing. So `layout / type / draft` are determined by the CLI layout, and a wrong scaffold value cannot win.

Inside the function the check is `force.has(key) && defined([key, v])`: it overrides only when the key is forced and the expected value actually exists. A layout with `draft: false` (post) does not override a scaffold's `true`; instead the caller passes `undefined` for "do not touch" or `'false'` for "must write false". That distinction is visible at the call site: `draft ? 'true' : scaffoldDraft ? 'false' : undefined`.

## Exports

```js
module.exports = { NEW_LAYOUTS, DEFAULT_SCAFFOLDS, scaffoldPath, templateFor, renderTemplate, ensureFrontMatter, normalizeFrontMatter };
```

`scaffold.js` uses `DEFAULT_SCAFFOLDS` to write the built-ins into a new site; `bin/xfm.js` uses everything else. All functions are pure string operations with no IO side effects (except `templateFor` reading one file), which makes them easy to unit test.

## Further reading

- [Source notes 17 | lib/cli/scaffold.js](/en/2026/12/17/src-lib-cli-scaffold/)
- [Source notes 07 | lib/engine/frontmatter.js](/en/2026/12/17/src-lib-engine-frontmatter/)
