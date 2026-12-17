---
lang: en
translationKey: src-lib-engine-frontmatter
title: "Source notes 07 | lib/engine/frontmatter.js: a dependency-free YAML subset parser"
date: 2026-12-17 19:00:00
description: No js-yaml — 154 lines of hand-written front-matter parsing. parseScalar handles quotes, numbers and inline lists; parseYaml does indentation recursion and lists of objects; block scalars | and > have a baseline-indentation trap; and a UTF-8 BOM used to disable the whole block.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

The `--- ... ---` block at the top of every Markdown file is front-matter. xfmpress does not depend on js-yaml; it ships its own YAML subset parser — good enough, zero dependencies, and forgiving when an author makes a mistake.

## What it supports

One line at the top of the file states the scope:

```
Supported: key: value, nested indentation, - lists, inline [a, b], "quotes", and raw booleans/numbers/dates
```

Anchors, multi-document streams and complex flow syntax are not supported — site front-matter never needs them.

## Key code

### 1. parseScalar: typing a single value

```js
function parseScalar(raw) {
  const v = raw.trim();
  if (v === '' || v === '~' || v === 'null') return null;
  if (v === 'true') return true;
  if (v === 'false') return false;
  if (/^-?\d+(\.\d+)?$/.test(v)) return Number(v);      // integer / decimal
  if (v.startsWith('"') && v.endsWith('"') && v.length >= 2) {
    // Double quotes allow \" and \n; JSON semantics restore them (fallback to naive slicing on failure)
    try { return JSON.parse(v); } catch { return v.slice(1, -1).replace(/\\n/g, '\n'); }
  }
  if (v.startsWith("'") && v.endsWith("'") && v.length >= 2) {
    return v.slice(1, -1).replace(/''/g, "'");        // in YAML single quotes, '' means one single quote
  }
  if (v.startsWith('[') && v.endsWith(']')) {
    return v.slice(1, -1).split(',').map((x) => parseScalar(x)).filter((x) => x !== null);
  }
  if (v.startsWith('{') && v.endsWith('}')) { /* inline object a: 1, b: 2 */ }
  return v;                                             // everything else stays a string, e.g. the date 2026-12-17
}
```

A few details:

- **Dates stay strings**: `2026-12-17 19:00:00` does not match the number regex and is returned unchanged. Date formatting happens later in `formatDate` in `site.js`, avoiding the timezone shift caused by `new Date('2026-12-17')` being treated as UTC midnight.
- **Double quotes go through `JSON.parse`**: that restores `"a \"b\""` and `\n` correctly; if parsing fails (for example an invalid escape inside quotes) it falls back to naive slicing instead of throwing.
- **Inline list `.filter((x) => x !== null)`**: empty entries in `tags: [a, , b]` are dropped so the tag list never contains a `null`.

### 2. parseYaml: two recursive branches

The top-level `parseBlock(minIndent)` decides from the current line whether it is parsing a list or an object:

```js
if (/^\s*-\s|^\s*-$/.test(first)) {
  // list branch
  while (i < lines.length) {
    const l = lines[i];
    if (!l.trim() || l.trim().startsWith('#')) { i++; continue; }   // skip blank lines and comments
    if (indent(l) < minIndent || !/^\s*-(\s|$)/.test(l)) break;     // indentation dropped = list ended
    const rest = l.trim().slice(1).trim();
    i++;
    if (!rest) {
      arr.push(parseBlock(indent(l) + 1));         // "-" followed by a newline: recurse into the child block
    } else if (/^[^:]+:(\s|$)/.test(rest)) {
      // list item is an object: - title: Home
      const obj = {};
      const objIndent = indent(l) + 2;
      ...
      // Following keys at the same indentation (url: /about/) go into the same object
      while (i < lines.length && lines[i].trim() && indent(lines[i]) >= objIndent && !/^\s*-(\s|$)/.test(lines[i])) { ... }
      arr.push(obj);
    } else {
      arr.push(parseScalar(rest));                 // plain list item
    }
  }
  return arr;
}
```

The "list item is an object" branch is essential: `site.nav` and `discover` config both look like this:

```yaml
nav:
  - title: Home
    url: /
  - title: About
    url: /about/
```

`objIndent = indent(l) + 2` assumes `-` is followed by one space; the second `while` keeps pulling lines with indentation ≥ that value into the same object until the next `-`.

### 3. Block scalars `|` and `>`: baseline indentation must come from the first non-empty line

This has the longest comment in the file because it caused a real bug:

```js
} else if (val === '|' || val === '>') {
  // The baseline indentation of a block scalar must come from the first non-empty line.
  // If that line happens to be blank, taking lines[i] gives 0 and following sibling keys
  // (date / tags) would be swallowed as block content.
  const parentIndent = indent(l);
  let j = i;
  while (j < lines.length && !lines[j].trim()) j++;      // skip blank lines to find the first non-empty one
  const nextIndent = j < lines.length ? indent(lines[j]) : -1;
  if (nextIndent <= parentIndent) {
    // no genuinely indented content: treat as an empty block, do not consume following sibling keys
    obj[key] = '';
    continue;
  }
  const baseIndent = nextIndent;
  const body = [];
  while (i < lines.length && (!lines[i].trim() || indent(lines[i]) >= baseIndent)) {
    body.push(lines[i].slice(baseIndent));               // strip the baseline indentation
    i++;
  }
  obj[key] = val === '|' ? body.join('\n').replace(/\n+$/, '') : body.join(' ').trim();
}
```

The scenario: `description: |` followed by a blank line. Measuring indentation on `lines[i]` directly yields 0, so every following sibling key is consumed as block content — `date` and `tags` vanish, and authors have a hard time seeing why. The fix scans forward for the first non-empty line, and adds the "no indented content means empty block" guard.

`|` keeps newlines (trimming trailing blank lines) and `>` folds to spaces — matching YAML's literal / folded semantics.

### 4. parseFrontMatter: BOM and boundaries

```js
function parseFrontMatter(raw) {
  // Windows editors often save files as UTF-8 with BOM; the BOM makes startsWith('---') fail,
  // turning the entire front-matter block into body text (title falls back to the filename, date/layout lost)
  const src = typeof raw === 'string' && raw.charCodeAt(0) === 0xfeff ? raw.slice(1) : raw;
  if (!src.startsWith('---')) return { data: {}, content: src, raw: src };
  const end = src.indexOf('\n---', 3);
  if (end === -1) return { data: {}, content: src, raw: src };
  const head = src.slice(4, end);            // skip the leading "---\n"
  let content = src.slice(end + 4);          // skip the four characters "\n---"
  if (content.startsWith('\n')) content = content.slice(1);
  let data;
  try { data = parseYaml(head) || {}; } catch (e) { data = {}; }   // parse failure falls back to {}, never breaks the build
  return { data: data || {}, content, raw: src };
}
```

Three robustness decisions:

1. **BOM handling**: `0xfeff` is far too common on Windows, so strip it before checking;
2. **Parse failures do not throw**: return an empty object, and the page degrades to a plain content page without front-matter — at least the build still succeeds;
3. **`raw` is returned untouched**: tools that modify front-matter (such as write-back operations) need the original text.

## Exports

```js
module.exports = { parseFrontMatter, parseYaml, parseScalar };
```

`parseYaml` and `parseScalar` are exported additionally because `.yaml` data files under `data/` and the JSON in `config.js` reuse the same parsing logic.

## Further reading

- [Source notes 16 | lib/cli/scaffolds.js](/en/2026/12/17/src-lib-cli-scaffolds/)
- [Source notes 14 | lib/engine/site.js](/en/2026/12/17/src-lib-engine-site/)
