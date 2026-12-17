---
lang: en
translationKey: src-lib-engine-markdown
title: "Source notes 08 | lib/engine/markdown.js: a 1194-line Markdown compiler, linear scan, zero dependencies"
date: 2026-12-17 19:00:00
description: One of xfmpress's largest files — a single inline regex with 19 ordered branches, a pool of 9 prebuilt regexes so recursion never recompiles, a highlighter that tokenises before escaping, definition pre-collection and the "check the previous line lazily" performance trade-off, plus CommonMark details in list parsing.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

`markdown.js` is one of the longest files in the engine (1194 lines) and implements every Markdown construct xfmpress supports. The first line states the design goal:

```
Single file, zero dependencies, linear scan, avoid backtracking regexes, output HTML that can be inlined directly.
Supports: ATX/Setext headings (auto anchors + TOC collection), paragraphs, emphasis/bold/strikethrough/inline code,
          fenced code blocks (with a language hook), indented code blocks, GFM tables, blockquotes,
          ordered/unordered/task lists (with continuation lines, lazy continuation and nesting), horizontal rules,
          inline links / reference links ([text][ref], [ref]), images, autolinks,
          footnotes, backslash escapes, hard line breaks, raw HTML passthrough, HTML entity escaping.
Does not support (deliberately kept lean): math, definition lists (can be injected by plugins).
```

## Key code

### 1. Inline parsing: one regex, 19 branches

```js
const INLINE = new RegExp(
  [
    '\\\\([\\\\`*_{}\\[\\]()#+\\-.!>~|])',            // 1 backslash escape
    '\\[\\^([^\\]\\s]+)\\]',                          // 2 footnote reference
    '(`+)([\\s\\S]*?)\\3',                            // 3,4 inline code
    '<(https?:\\/\\/[^\\s>]+)>',                      // 5 autolink
    '(!?)\\[([^\\]]*)\\]\\(([^)\\s]+)(?:\\s+"([^"]*)")?\\)', // 6-9 inline link/image
    '(!?)\\[([^\\]]*)\\]\\[([^\\]]*)\\]',             // 10-12 [text][ref]
    '(!?)\\[([^\\]]+)\\](?!\\(|\\[)',                 // 13,14 [ref] shorthand
    '\\*\\*([^*\\n]+?)\\*\\*',                        // 15 bold
    '~~([^~\\n]+?)~~',                                // 16 strikethrough
    '(?<![*\\w])\\*([^*\\n]+?)\\*(?![*\\w])',          // 17 italic *
    '(?<![_\\w])_([^_\\n]+?)_(?![_\\w])',              // 18 italic _
    '(https?:\\/\\/[^\\s<>()"\\u4e00-\\u9fa5]+...)',  // 19 bare link
  ].join('|'),
  'g'
);
```

The comment states that **branch order is priority**: escape → footnote → inline code (whose content is not parsed further) → autolink → inline link → full reference → shorthand reference → bold/strikethrough/italic → bare link. The reference branches come after inline links so `[a](b)` is never claimed by `[a]` first.

There is also a **regex pool**:

```js
// Prebuild 9 regex instances (max recursion depth 8 + top level) so recursion never calls new RegExp
const INLINE_POOL = Array.from({ length: 9 }, () => new RegExp(INLINE.source, 'g'));
```

`inline()` recursively hands bold content back to `inline()` (`depth + 1`), and `depth > 8` falls back to escaping. Reusing one `g`-flagged regex across recursion would make `lastIndex` interfere, while `new RegExp` each time has a cost — taking one instance from the pool per depth solves both.

### 2. Safety: protocol filtering and whitespace stripping

```js
function safeUrl(input, isImg = false) {
  const raw = String(input == null ? '' : input);
  // Strip whitespace and control characters before testing so java\nscript: cannot sneak through
  const probe = raw.replace(/[\u0000-\u0020\u007f]/g, '').toLowerCase();
  if (/^(javascript|vbscript|file):/.test(probe)) return '#';
  if (probe.startsWith('data:')) {
    // Images may be inlined if small; everything else becomes #
    return isImg && /^data:image\/(?:png|gif|jpeg|webp|avif|bmp);/i.test(raw.trim()) ? raw : '#';
  }
  return raw;
}
```

`data:` is handled separately because inline small images are legitimate, while `data:text/html` links are an XSS vector.

### 3. Link and image output

```js
function linkTag(href, text, title, env, depth, isImg) {
  const safe = safeUrl(href, isImg);
  const url = env.link ? env.link(safe) : safe;        // relative .md links are rewritten by the site resolver
  const t = title ? ` title="${escapeHtml(title)}"` : '';
  if (isImg) {
    return `<img src="${escapeHtml(url)}" alt="${escapeHtml(text)}"${t} loading="lazy" decoding="async">`;
  }
  const external = /^https?:\/\//.test(href);
  // External links get target/rel automatically; internal links do not
  return `<a href="${escapeHtml(url)}"${t}${external ? ' target="_blank" rel="noopener"' : ''}>${inline(text, env, depth + 1)}</a>`;
}
```

`env.link` is `resolveLink` from [`render.js`](/en/2026/12/17/src-lib-engine-render/), injected at render time, so `[another post](./other.md)` is rewritten to its real URL during rendering.

### 4. Footnotes: numbered by order of first reference

```js
function footnoteRef(id, env) {
  const raw = `[^${id}]`;
  const state = env.state;
  if (!state) return escapeHtml(raw);
  const def = state.footnotes.get(refKey(id));
  if (!def) return escapeHtml(raw);           // no definition: output as-is, never create a dead link
  const n = def.refs.length + 1;
  def.refs.push(n);
  if (def.number === 0) { state.fnOrder.push(def); def.number = state.fnOrder.length; }
  // First reference uses fnref-id; repeats append -2/-3 so each has its own backlink anchor
  const anchor = n === 1 ? `fnref-${def.key}` : `fnref-${def.key}-${n}`;
  return `<sup class="footnote-ref"><a href="#fn-${escapeHtml(def.key)}" id="${escapeHtml(anchor)}">${def.number}</a></sup>`;
}
```

Numbers follow **the order of first reference**, not the order of definition — the academic convention, and it makes "define everything at the end, cite it throughout" read naturally.

### 5. Highlighter: tokenise first, then escape piece by piece

```js
/**
 * Key fix: string matching used to run on already-escaped text, but `&quot;` is not a delimiter —
 * the old implementation paired &quot; as if it were ", misreading everything after it as a string.
 * Here the raw code is tokenised first and each piece is escaped afterwards, so entities never take part in pairing.
 */
```

The flow: `specialCharsRe(cfg)` builds a character-class regex of "first characters of comments or strings", and `lastIndex` jumps straight to the next candidate (avoiding a per-character `startsWith`). On a hit it tries block comments → line comments → strings in order, splitting the code into `{ type: 'code' | 'comment' | 'string', text }` segments. Finally each segment is escaped, comments and strings get `<span>` wrappers, and `code` segments go through `paintCode` for keywords and numbers.

The language table `LANGS` covers 20 common languages, with `ALIAS` normalising aliases (`javascript → js`, `shell → bash`, `vue → html`, `md → markdown`…). HTML and CSS each have a dedicated scanner: `highlightMarkup` splits tag by tag (colouring tag names, attribute names and attribute values separately), and `highlightCss` parses block structure recursively (selectors outside blocks / declarations inside / nested blocks).

A bug is also recorded in the comments:

> Previously an empty string such as `html: ''` was used as a marker, which made `!KEYWORDS[id]` truthy and returned unhighlighted text (html/css/jsx all stopped working). Now it is explicit configuration.

That is why `html: { markup: true }`, `css: { css: true }` and `markdown: { plain: true }` are explicit flags.

### 6. Pre-collecting definitions: a one-line look-back trade-off

Definitions for reference links `[text][ref]` and footnotes `[^1]: ...` may appear anywhere in the document, so a pass before rendering collects them into `state` and marks which lines to skip:

```js
function collectDefinitions(lines, state) {
  const skip = new Uint8Array(lines.length);   // a byte array for skipped lines is cheaper than a Set
  let fence = null;                            // never collect definitions inside code blocks
  let prev = '', prevDef = false;
  // "Are we inside a paragraph" is decided lazily from the previous line, only when a definition line is actually seen
  const atParagraphStart = () => !prev.trim() || prevDef || startsBlock(prev);
  ...
  // Definitions cannot interrupt a paragraph (CommonMark): a [a]: /x mid-paragraph is just text
  if (rd && rd[1][0] !== '^' && atParagraphStart()) { ... skip[i] = 1; ... }
}
```

The comment explains why:

> "Are we inside a paragraph" is decided lazily from the **previous line**: the look-back only happens when a definition line is actually encountered. Otherwise every line would run the block-start regex, which costs about 5% of render time on long documents.

The same section explains the indentation rule for footnote continuation lines:

```
A following line belongs to the same footnote when:
  1. it is indented 4 spaces (or a tab) → block content inside the footnote (lists, code, new paragraphs all rely on this)
  2. it is less indented but does not start a new block → lazy continuation of the same paragraph
Previously rule 1 tested for 2 spaces, so a following 2-space sub-list was swallowed into the footnote.
```

### 7. List parsing: CommonMark details inside one function

`parseList()` is about 160 lines and handles:

```js
// Indentation of the list item's content (`- ` = 2, `1. ` = 3): block content inside the item is relative to this
const contentIndent = ind + m[2].length + 1;
// CommonMark: 1–4 spaces after the marker counts as indentation; 5 or more counts as 1 and the rest belongs to content.
// So `-     code` (5 spaces after -) is "an indented code block at the start of the item", not the text "code"
const gap = m[3].length;
let content = gap >= 5 ? ' '.repeat(gap - 1) + m[4] : m[4];

// Task list: [ ] / [x] only at the start of the first line
const tk = /^\[([ xX])\]\s+/.exec(content);
if (tk) { task = tk[1] !== ' '; content = content.slice(tk[0].length); }
```

And the tight/loose determination:

```js
// Plain paragraphs in a tight list get no <p>; items containing standalone blocks (code/quote/container) do,
// and loose lists (blank lines between items or inside an item) always get <p>
const wrapP = loose || it.parts.some((p) => p.t === 'block');
```

The function header holds the most complete summary of the rules and is worth reading verbatim:

```
- A list item indented deeper than the current item → sub-list (recursive; 2 or 4 spaces both recognised)
- A block start indented deeper than the current item (`>` / ``` / `:::` / `---`) → a block inside the item, passed to the block parser
- A plain line indented deeper than the current item → continuation of the item, merged into the same paragraph
- A line that is less indented but does not start a new block → lazy continuation (CommonMark), still part of the current item
- Blank line: following lines belong to this item if indented enough (new paragraph/list inside), otherwise check for the next sibling item;
  as soon as "a blank line between items" or "a blank line splitting an item" appears, the whole list renders as loose
  (every paragraph gets <p>, matching CommonMark tight / loose)
```

The fact that list items can contain quotes, fenced code and `:::` containers comes from two helpers, `collectItemBlock` and `collectItemRest`: strip leading spaces according to content indentation, then hand the whole block back to `renderMarkdown` for recursive parsing.

### 8. renderMarkdown: the main loop is an ordered pipeline

```js
const top = !opts.__state;
const state = opts.__state || createState(opts);   // nested renders share one state
...
const lines = src.replace(/\r\n?/g, '\n').split('\n');
const skip = collectDefinitions(lines, state);
```

Every branch in the main loop catches one kind of block, in a fixed order: skipped definition lines → blank lines → fenced code → ATX heading → Setext heading → horizontal rule → `:::` container → blockquote → table → list → indented code → raw HTML → paragraph buffer.

`state` is shared across nested renders (`const sub = (text) => renderMarkdown(text, { ...opts, headings, __state: state })`), so heading anchors inside blockquotes, footnote numbers inside containers and code blocks inside lists all share one counter with the top level and never produce duplicate ids.

### 9. stripDuplicateH1

```js
function stripDuplicateH1(html, title) {
  if (!html || !title) return html;
  const m = /^<h1[^>]*>([\s\S]*?)<\/h1>\s*/.exec(html);
  if (!m) return html;
  const text = m[1].replace(/<[^>]+>/g, '').replace(/&amp;/g, '&').trim();
  if (text === String(title).trim()) return html.slice(m[0].length);   // only when the text is an exact match
  return html;
}
```

It only strips when "the plain text of the first H1 in the body is exactly the page title" — not every H1 blindly; using H1 for section headings in the body is perfectly fine.

## Further reading

- [Source notes 09 | lib/engine/render.js](/en/2026/12/17/src-lib-engine-render/)
- [Source notes 07 | lib/engine/frontmatter.js](/en/2026/12/17/src-lib-engine-frontmatter/)
