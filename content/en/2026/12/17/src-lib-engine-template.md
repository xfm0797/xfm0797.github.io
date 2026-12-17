---
lang: en
translationKey: src-lib-engine-template
title: "Source notes 10 | lib/engine/template.js: compiling templates into JS functions, so rendering is string building"
date: 2026-12-17 19:00:00
description: A 450-line hand-written template engine — jsExpr rewrites and/or/not and member access into optional chaining, splitFilters distinguishes | from ||, templates are compiled once into a new Function, scope is wrapped in Proxy + with to absorb undefined variables, plus for-else, loop variables and raw.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

The syntax of theme templates is close to Nunjucks / Liquid, but the implementation is not "parse an AST and walk it every time" — **a template is compiled into a JS function on first use, and every render afterwards is just string concatenation**. That is where "zero runtime dependencies, rendering close to native concatenation" in the theme docs comes from.

## Supported syntax

```
{{ expr }}                     output, HTML-escaped by default; {{ expr | safe }} disables escaping
{{ name | upper | trim }}      filters: safe / length / upper / lower / trim / json / default
{% if a > 1 and b %} … {% elif %} … {% else %} … {% endif %}
{% for post in posts %} … {{ loop.index }} … {% else %}empty state … {% endfor %}
{% set x = expr %}
{% include "partials/head.html" %}
{% extend "base.html" %} + {% block main %}…{% endblock %}
{% raw %} output verbatim {% endraw %}
{# comment #}
```

## Key code

### 1. jsExpr: template expression → JS expression

A template may write `{% if page.toc | length and a.b.c %}`, which cannot be dropped straight into `new Function` for two reasons:

- `and` / `or` / `not` are not JS operators;
- `a.b.c` throws `TypeError` when `a` is `undefined`, while template semantics want `undefined` (which is falsy).

`jsExpr` scans character by character, skipping string literals, and does two things:

```js
// Translate keywords into JS operators (only outside string literals)
out += LOGIC[word] || word;        // LOGIC = { not: '!', and: '&&', or: '||' }

// Rewrite member access into optional chaining: a.b → a?.b, a[0] → a?.[0]
if (c === '.' && isMemberDot(expr, i)) { out += '?.'; continue; }
if (c === '[' && isIndexAccess(expr, i)) { out += '?.['; continue; }
```

The comment is clear about why optional chaining rather than try/catch:

> Property access on an undefined variable yields undefined instead of a TypeError, with no runtime cost (optional chaining is native syntax; no try/catch or proxy wrapping needed).

The hard part is "which `.` and `[` should change", handled by two predicates:

```js
function isMemberDot(expr, i) {
  // Left: identifier, ), ] (skipping whitespace); exclude an existing ?.
  // Right: first character of an identifier; exclude numbers on both sides (1.5 is a decimal, not member access)
  if (/\d/.test(prev) && /\d/.test(next)) return false; // 1.5
  return true;
}

// A `[` after a keyword starts an array literal and must not become index access
const NOT_INDEX = new Set(['in', 'of', 'return', 'typeof', 'void', 'delete', 'case', 'new', 'instanceof']);

function isIndexAccess(expr, i) {
  // The left side must likewise be an identifier / ) / ] / quote; exclude in [, of [
  while (s >= 0 && /[\w$]/.test(expr[s])) s--;
  if (s < p && NOT_INDEX.has(expr.slice(s + 1, p + 1))) return false;
  return true;
}
```

### 2. splitFilters: the difference between `|` and `||`

```js
if (c === '|' && depth === 0) {
  if (raw[i + 1] === '|') { cur += '||'; i++; continue; }   // logical OR, not a filter separator
  parts.push(cur); cur = '';
  continue;
}
```

It also skips string interiors (`default("a|b")`) and parentheses (`replace(/(a|b)/)` and the like). `splitArgs` works the same way: skip quotes, then split on commas, so `default("a,b")` is not split.

### 3. compileOutput: code generation for the filter chain

```js
function compileOutput(raw, name) {
  const parts = splitFilters(raw);
  let code = jsExpr(parts[0] || '');
  let safe = false;

  for (const part of parts.slice(1)) {
    const m = /^([A-Za-z_$][\w$]*)\s*(?:\(([\s\S]*)\))?$/.exec(part);
    if (!m) throw new TemplateError(`${name}: cannot parse filter "${part}"`);
    const fnName = m[1];
    if (fnName === 'safe') { safe = true; continue; }        // safe is a marker, not a function
    if (!Object.prototype.hasOwnProperty.call(FILTERS, fnName)) {
      throw new TemplateError(`${name}: unsupported filter "${fnName}" (available: safe, ${Object.keys(FILTERS).join(', ')})`);
    }
    const args = m[2] ? splitArgs(m[2]).map((s) => jsExpr(s)).join(', ') : '';
    code = `__F.${fnName}(${code}${args ? ', ' + args : ''})`;   // wrap as a chain: f(g(v), arg)
  }
  return { code, safe };
}
```

The generated form is `__F.trim(__F.upper(expr))` — nested calls, no intermediate arrays. There are only six filters in `FILTERS`:

```js
const FILTERS = {
  length: (v) => { if (v == null) return 0; if (typeof v === 'object') return Array.isArray(v) ? v.length : Object.keys(v).length; return String(v).length; },
  upper: (v) => String(v == null ? '' : v).toUpperCase(),
  lower: (v) => String(v == null ? '' : v).toLowerCase(),
  trim: (v) => String(v == null ? '' : v).trim(),
  json: (v) => JSON.stringify(v) || '',
  default: (v, d) => (v == null || v === '' ? d : v),
};
```

`length` returns 0 for null and the key count for objects, so `page.toc | length` in a template never explodes when `toc` is undefined.

### 4. compile: scanning character by character

The main loop finds the next tag with `indexOf('{', pos)` and inspects the next two characters: `{#` comment, `{{` output, `{%` statement. Two boundary cases are worth noting:

```js
// Plain text: because indexOf('{') located the position, on "{{"/"{%"/"{#" we land on the second character;
// step back to the tag start and re-evaluate
const nextCh = source[i - 1];
if (i > pos && (nextCh === '{' || nextCh === '%' || nextCh === '#')) {
  text(source.slice(pos, i - 1));
  pos = i - 1;
  continue;
}
```

And `{% raw %}`: its content is not parsed; it simply finds `{% endraw %}` and emits the slice verbatim.

Statements are a small state machine tracking nesting with `stack`:

```js
case 'if':
  body.push(`if(${jsExpr(rest)}){`);      stack.push({ kind: 'if' }); break;
case 'elif':
  if (stack[stack.length - 1]?.kind !== 'if') throw new TemplateError(`${name}: elif without a matching if`);
  body.push(`}else if(${jsExpr(rest)}){`); break;
case 'else':
  if (stack[stack.length - 1]?.kind === 'for') {          // for-else: empty-state branch
    body.push('}if(!__entered){');
    stack[stack.length - 1].kind = 'for-else';
  } else if (stack[stack.length - 1]?.kind === 'if') {
    body.push('}else{');
  } else throw new TemplateError(`${name}: else without a matching if/for`);
  break;
```

**for-else** is a Liquid / Nunjucks habit: the `{% else %}` branch runs when the list is empty. It is not implemented by checking a length; instead the first statement in the loop body sets `__entered=true` and `if(!__entered){` runs after the loop — which also works for generators, strings and other iterables:

```js
body.push(
  `{const ${s}=__iter(${jsExpr(coll)});let __entered=false;` +
    `for(let __i=0;__i<${s}.length;__i++){__entered=true;` +
    `const ${id}=${s}[__i];` +
    `const loop={index:__i+1,index0:__i,first:__i===0,last:__i===${s}.length-1,length:${s}.length,revindex:${s}.length-__i};`
);
```

Note that the loop variable is declared with `const` (as the comment explains):

> Loop variables are declared with const: block scoping naturally shadows a same-named variable in scope, so references after the loop fall back to scope and yield undefined (rather than a ReferenceError).

`{% set %}` is the opposite: it writes to `__scope`:

```js
// Write to scope instead of using let: allows repeated set, and allows set inside if/for to be read outside
body.push(`__scope[${JSON.stringify(m[1])}]=${jsExpr(m[2])};`);
```

### 5. new Function + with + Proxy

The compiled output is a function body string:

```js
const fnBody = `let __o="";${body.join('\n')}`;
fn = new Function('__scope', '__e', '__s', '__inc', '__iter', '__F', `with(__scope){\n${fnBody}\n}`);
```

`with(__scope)` is the key to "undefined variables do not throw", but `with` first asks the object's `has` trap when resolving a name. With a plain object, `has` may be false for a name that is not on the object or its prototype chain, so lookup falls through to the global scope — and accessing an undefined variable throws `ReferenceError`. Hence the scope is wrapped in a Proxy:

```js
function makeScope(target) {
  return new Proxy(target, {
    // Declare that "apart from JS built-ins and internal variables, every name lives in scope" → with always goes through get
    has: (t, k) => typeof k === 'string' && !GLOBALS.has(k) && !k.startsWith('__'),
    // get returns undefined for missing keys (normal object behaviour already does this)
    get: (t, k) => (k === Symbol.unscopables ? undefined : t[k]),
  });
}
```

`GLOBALS` is a set of 60-odd names (`Math`, `Date`, `JSON`, `Object`, `console`, `require`, `process`…); those must be handed back to the native scope by `with`. Otherwise `{{ page.toc.length }}` would be fine (`.length`), but `Math.max(...)` would be intercepted as undefined. Names prefixed with `__` are internal compile-time variables (`__o`, `__scope`, …) and must also pass through.

### 6. Render entry: scope inherits globals

```js
const render = (ctx, env) => {
  // Object.create(env.globals): site globals (site) sit on the prototype chain,
  // and the page context (ctx) overrides same-named keys
  const scope = Object.create((env && env.globals) || EMPTY);
  if (ctx) for (const k of Object.keys(ctx)) scope[k] = ctx[k];
  return fn(
    makeScope(scope),
    (env && env.escape) || escapeHtml,      // __e: default escaping
    (v) => (v == null ? '' : String(v)),     // __s: safe, no escaping
    (env && env.include) || (() => ''),      // __inc: injected by Theme.render
    iter,                                     // __iter: turns objects into [{key, value}]
    FILTERS
  );
};
```

`iter` handles three kinds of collection: arrays as-is, strings character by character, objects into `[{ key, value }]` — so `{% for pair in site.data %}` can use `pair.key` / `pair.value` directly.

### 7. fnCache: keyed by name, replaced in place when the source changes

```js
const hit = fnCache.get(name);
if (hit && hit.source === source) return hit.fn;
...
fnCache.set(name, { source, fn: render });
```

The comment explains why the key is the template name: in dev mode the same template is edited repeatedly, and keying by source or an incremented id would make the Map grow without bound; keying by name and replacing in place when the source changes keeps memory constant.

## Error messages are part of the design

Every syntax error is a `TemplateError`, and the message format is uniformly `filename: reason`:

- `post.html: unclosed output tag {{`
- `post.html: unsupported filter "foo" (available: safe, length, upper, …)`
- `post.html: for syntax should be {% for item in list %}`
- `post.html: unclosed {% if %}`

When a theme author mistypes a tag, the error names the file and the reason instead of printing a bare `Unexpected token`.

## Further reading

- [Source notes 11 | lib/engine/theme.js](/en/2026/12/17/src-lib-engine-theme/)
- [Source notes 08 | lib/engine/markdown.js](/en/2026/12/17/src-lib-engine-markdown/)
