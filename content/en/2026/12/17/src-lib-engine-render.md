---
lang: en
translationKey: src-lib-engine-render
title: "Source notes 09 | lib/engine/render.js: one render pipeline shared by the main thread and workers"
date: 2026-12-17 19:00:00
description: render.js is only 168 lines, yet it is the single guarantee that the same source file produces identical HTML with or without workers. A tour of plain-text conversion, excerpts and reading time, the relative link resolver, body rendering and template context assembly.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

xfmpress has one performance switch: when the page count is ≥ `workerThreshold` (40 by default) rendering goes to a worker pool; otherwise the main thread renders. If both paths had their own "parse → render → build context" code, they would drift. `render.js` is the extracted **shared implementation**.

## The header comment tells a real story

```
Previously the main thread and workers each implemented "parse front-matter → render Markdown →
build template context". The two implementations drifted, so the same source file produced different
output when "page count < workerThreshold" versus ">= workerThreshold":
  - relative .md links were only rewritten on the main thread
  - date formatting used UTC in one place and string slicing in the other
  - page.data.prev/next existed only on the main thread
  - reading time was 0, so listings never showed it

Now there is a single implementation here that both sides call, guaranteeing byte-identical output.
```

That comment is worth more than any design document: it records why things are the way they are, and explains why `worker.js` does nothing beyond messaging and calling these functions.

## Key code

### 1. Two kinds of plain-text conversion

```js
/** HTML / arbitrary input → plain text (strip tags, collapse whitespace) */
function plainText(input) {
  return String(input == null ? '' : input)
    .replace(/<[^>]*>/g, ' ')
    .replace(/\s+/g, ' ')
    .trim();
}
```

`markdownPlain` is more careful: **it does not render HTML, it only strips Markdown syntax**. The comment explains why — excerpts and word counts do not need full parsing and can be computed during `collect`, which is why listing pages can show reading time.

```js
function markdownPlain(src) {
  return String(src == null ? '' : src)
    .replace(/```[\s\S]*?```/g, ' ')            // drop fenced code blocks entirely
    .replace(/~~~[\s\S]*?~~~/g, ' ')
    .replace(/!\[[^\]]*\]\([^)]*\)/g, ' ')      // images: drop the link too
    // Drop reference link / footnote definitions on their own lines, otherwise excerpts show "[home]: https://..."
    .replace(/^ {0,3}\[[^\]]+\]:[ \t]*\S.*$/gm, ' ')
    .replace(/\[\^[^\]]+\]/g, ' ')              // footnote references
    .replace(/!?\[([^\]]*)\]\[[^\]]*\]/g, '$1') // reference links keep their text
    .replace(/\[([^\]]*)\]\([^)]*\)/g, '$1')    // inline links keep their text
    .replace(/^\s{0,3}(?:#{1,6}|>)\s?/gm, '')   // heading / blockquote markers
    .replace(/^\s{0,3}(?:[-*+]|\d{1,9}[.)])\s+/gm, '')  // list markers
    .replace(/^\s{0,3}(?:=+|-{2,}|\*{3,})\s*$/gm, ' ')  // setext underlines / horizontal rules
    .replace(/^\s*:{3,}\s*\w*/gm, ' ')          // callout containers ::: tip
    .replace(/[`*_~#>|]/g, ' ')                  // leftover inline symbols and table pipes
    .replace(/\s+/g, ' ')
    .trim();
}
```

The order matters: code blocks and images go first, then links (otherwise the `[` `]` inside links get mangled by later passes), and symbols are cleaned up last.

### 2. Excerpts and reading time

```js
const EXCERPT_MAX = 140;
const READ_CHARS_PER_MIN = 350;

function summarize(source, isMd, description) {
  const text = isMd ? markdownPlain(source) : plainText(source);
  // description wins: use it if the author wrote one, otherwise slice the body
  const excerpt = description || (text.length > EXCERPT_MAX ? text.slice(0, EXCERPT_MAX) + '…' : text);
  return { excerpt, readTime: Math.max(1, Math.round(text.length / READ_CHARS_PER_MIN)) };
}
```

Chinese is counted at 350 characters per minute, minimum 1 minute. Both constants sit at the top of the file so changing the formula happens in one place.

### 3. The relative link resolver

When Markdown contains `[another post](./other.md)`, the browser has no idea which page URL `.md` maps to. This resolver turns relative paths into real URLs:

```js
const ABSOLUTE_LINK = /^(?:[a-z][a-z0-9+.-]*:|\/\/|\/|#)/i;

function createLinkResolver(index) {
  return function resolveLink(href, page, cache) {
    if (!href) return href;
    // With a scheme, protocol-relative, root-relative or pure anchor: leave it to the browser
    if (ABSOLUTE_LINK.test(href)) return href;

    const hit = cache && cache.get(href);
    if (hit !== undefined) return hit;

    const hashAt = href.indexOf('#');
    const anchor = hashAt === -1 ? '' : href.slice(hashAt);      // split off the #anchor
    const clean = (hashAt === -1 ? href : href.slice(0, hashAt)).replace(/^\.\//, '').split('?')[0];
    // Normalise relative to the directory of the current page's rel: ./a/../b.md → b.md
    const target = path.posix.normalize(path.posix.join(path.posix.dirname(page.rel), clean));

    let found = index.get(target);
    if (!found) {
      // Omitted extension: ./a → a.md
      for (const ext of ['.md', '.markdown', '.html']) {
        found = index.get(target + ext);
        if (found) break;
      }
    }
    if (!found) found = index.get(path.posix.join(target, 'index.md')); // points at a directory

    const result = found ? found + anchor : href;   // not found: return as-is, never guess
    if (cache) cache.set(href, result);
    return result;
  };
}
```

`index` is a `Map<rel path, page URL>` built by `site.js` during `prepare` and passed to workers (the `links` field in the message). `cache` is per page, so the same link is not resolved repeatedly on one page.

### 4. renderBody and buildContext

```js
function renderBody(page, source, opts = {}) {
  const headings = [];                       // the Markdown renderer pushes headings here; this feeds the TOC
  const src = source == null ? '' : String(source);
  if (!page.isMd) return { bodyHtml: src, headings };   // .html files pass through untouched
  const bodyHtml = renderMarkdown(src, { headings, link: opts.link, highlight: opts.highlight });
  return { bodyHtml, headings };
}
```

`buildContext` turns the page view into a context templates can use directly. Three parts are worth noting:

```js
const toc = (headings || []).filter((h) => h.level >= 2 && h.level <= 3);  // only h2 / h3
view.toc = toc;

// Navigation localisation: nav entries may carry translations: { <lang>: { title, url } }
const nav = (site.nav || []).map((item) => {
  const t = item && item.translations && view.lang && item.translations[view.lang];
  if (!t) return item;                     // untranslated entries pass through; single-language sites are unchanged
  return Object.assign({}, item, { title: t.title != null ? t.title : item.title, url: t.url != null ? t.url : item.url });
});

// Paginated pages use their own total; otherwise fall back to the site's default post stream
const postsTotal = pagination ? pagination.total : (site.posts || []).length;

return {
  page: view,
  title: view.title,
  content: stripDuplicateH1(bodyHtml, view.title),  // drop a body H1 that duplicates the page title
  data: view.data || {},
  headings: toc,
  excerpt: view.excerpt || '',
  readTime: view.readTime || 0,
  posts: pagination ? pagination.posts : site.posts,
  postsTotal, pagination, nav, site,
};
```

`stripDuplicateH1` is a very practical detail: posts migrated from Hexo often start with `# Title` in the body, and the theme renders the title again, producing two H1s. Rather than asking authors to edit their posts, the duplicate H1 is removed while assembling the context.

## Further reading

- [Source notes 08 | lib/engine/markdown.js](/en/2026/12/17/src-lib-engine-markdown/)
- [Source notes 13 | lib/engine/worker.js](/en/2026/12/17/src-lib-engine-worker/)
