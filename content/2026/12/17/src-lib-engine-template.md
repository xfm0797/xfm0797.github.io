---
lang: zh-CN
translationKey: src-lib-engine-template
title: 源码注释 10｜lib/engine/template.js：把模板编译成 JS 函数，渲染就是拼字符串
date: 2026-12-17 19:00:00
description: 450 行手写模板引擎：jsExpr 把 and/or/not 与成员访问改写成可选链、splitFilters 区分 | 与 ||、把模板一次性编译成 new Function、作用域用 Proxy + with 兜住未定义变量，以及 for-else、loop 变量、raw 等语法的编译细节。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

主题模板的语法和 Nunjucks / Liquid 很接近，但实现不是「每次解析 AST 再遍历」—— **模板在第一次使用时被编译成一个 JS 函数，之后每次渲染只做字符串拼接**。这是主题文档里「零运行时依赖、渲染接近原生拼接」的来源。

## 支持什么语法

```
{{ expr }}                     输出，默认 HTML 转义；{{ expr | safe }} 关闭转义
{{ name | upper | trim }}      过滤器：safe / length / upper / lower / trim / json / default
{% if a > 1 and b %} … {% elif %} … {% else %} … {% endif %}
{% for post in posts %} … {{ loop.index }} … {% else %}空态 … {% endfor %}
{% set x = expr %}
{% include "partials/head.html" %}
{% extend "base.html" %} + {% block main %}…{% endblock %}
{% raw %} 原样输出 {% endraw %}
{# 注释 #}
```

## 关键代码

### 1. jsExpr：模板表达式 → JS 表达式

模板里写 `{% if page.toc | length and a.b.c %}`，不能直接塞进 `new Function`，原因有两个：

- `and` / `or` / `not` 不是 JS 运算符；
- `a.b.c` 在 `a` 为 `undefined` 时抛 `TypeError`，而模板语义希望得到 `undefined`（条件为假即可）。

`jsExpr` 逐字符扫描，跳过字符串字面量，同时做两件事：

```js
// 关键字翻译成 JS 运算符（只在字符串字面量外替换）
out += LOGIC[word] || word;        // LOGIC = { not: '!', and: '&&', or: '||' }

// 成员访问改写成可选链：a.b → a?.b，a[0] → a?.[0]
if (c === '.' && isMemberDot(expr, i)) { out += '?.'; continue; }
if (c === '[' && isIndexAccess(expr, i)) { out += '?.['; continue; }
```

注释说得很清楚为什么选可选链而不是 try/catch：

> 未定义变量的属性访问得到 undefined 而不是 TypeError，且没有运行时开销（可选链是原生语法，不需要 try/catch 或代理包装）。

难点在于「哪些 `.` 和 `[` 该改」。为此有两个判定函数：

```js
function isMemberDot(expr, i) {
  // 左侧：标识符、)、]（跳过空白）；排除已经带 ?. 的情况
  // 右侧：标识符首字符；左右都是数字时排除（1.5 是小数，不是成员访问）
  if (/\d/.test(prev) && /\d/.test(next)) return false; // 1.5
  return true;
}

// 关键字后面跟 `[` 是数组字面量，不能改成下标访问
const NOT_INDEX = new Set(['in', 'of', 'return', 'typeof', 'void', 'delete', 'case', 'new', 'instanceof']);

function isIndexAccess(expr, i) {
  // 左侧同样要求标识符 / ) / ] / 引号；排除 in [、of [ 这类写法
  while (s >= 0 && /[\w$]/.test(expr[s])) s--;
  if (s < p && NOT_INDEX.has(expr.slice(s + 1, p + 1))) return false;
  return true;
}
```

### 2. splitFilters：`|` 与 `||` 的区别

```js
if (c === '|' && depth === 0) {
  if (raw[i + 1] === '|') { cur += '||'; i++; continue; }   // 逻辑或，不是过滤器分隔符
  parts.push(cur); cur = '';
  continue;
}
```

还要跳过字符串内部（`default("a|b")`）与括号内部（`replace(/(a|b)/)` 之类的参数）。`splitArgs` 同理，跳过引号后按逗号切，所以 `default("a,b")` 不会被切开。

### 3. compileOutput：过滤器链的代码生成

```js
function compileOutput(raw, name) {
  const parts = splitFilters(raw);
  let code = jsExpr(parts[0] || '');
  let safe = false;

  for (const part of parts.slice(1)) {
    const m = /^([A-Za-z_$][\w$]*)\s*(?:\(([\s\S]*)\))?$/.exec(part);
    if (!m) throw new TemplateError(`${name}: 无法解析的过滤器 "${part}"`);
    const fnName = m[1];
    if (fnName === 'safe') { safe = true; continue; }        // safe 是标记，不是函数
    if (!Object.prototype.hasOwnProperty.call(FILTERS, fnName)) {
      throw new TemplateError(`${name}: 不支持的过滤器 "${fnName}"（可用：safe, ${Object.keys(FILTERS).join(', ')}）`);
    }
    const args = m[2] ? splitArgs(m[2]).map((s) => jsExpr(s)).join(', ') : '';
    code = `__F.${fnName}(${code}${args ? ', ' + args : ''})`;   // 链式包裹：f(g(v), arg)
  }
  return { code, safe };
}
```

生成的形式是 `__F.trim(__F.upper(expr))` —— 嵌套函数调用，没有中间数组。`FILTERS` 只有六个：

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

`length` 对 null 返回 0、对象返回键数 —— 模板里 `page.toc | length` 不会因为 `toc` 未定义而炸。

### 4. compile：一个字符一个字符地扫

主循环用 `indexOf('{', pos)` 找标签起点，看后两个字符决定类型：`{#` 注释、`{{` 输出、`{%` 语句。两个值得注意的边界处理：

```js
// 普通字符：由于上面用 indexOf('{') 定位，遇到 "{{"/"{%"/"{#" 会命中第二个字符，
// 这里回退到标签起点重新判断
const nextCh = source[i - 1];
if (i > pos && (nextCh === '{' || nextCh === '%' || nextCh === '#')) {
  text(source.slice(pos, i - 1));
  pos = i - 1;
  continue;
}
```

以及 `{% raw %}`：不解析内容，直接找 `{% endraw %}` 的位置整段输出。

语句部分是一个小状态机，用 `stack` 记录嵌套：

```js
case 'if':
  body.push(`if(${jsExpr(rest)}){`);      stack.push({ kind: 'if' }); break;
case 'elif':
  if (stack[stack.length - 1]?.kind !== 'if') throw new TemplateError(`${name}: elif 缺少对应的 if`);
  body.push(`}else if(${jsExpr(rest)}){`); break;
case 'else':
  if (stack[stack.length - 1]?.kind === 'for') {          // for-else：空态分支
    body.push('}if(!__entered){');
    stack[stack.length - 1].kind = 'for-else';
  } else if (stack[stack.length - 1]?.kind === 'if') {
    body.push('}else{');
  } else throw new TemplateError(`${name}: else 缺少对应的 if/for`);
  break;
```

**for-else** 是 Liquid / Nunjucks 的习惯：列表为空时执行 `{% else %}` 里的内容。实现上不是「判断长度」，而是循环体里第一件事就置 `__entered=true`，结束后 `if(!__entered){` 判断有没有进过循环 —— 对生成器、字符串等可迭代对象同样成立：

```js
body.push(
  `{const ${s}=__iter(${jsExpr(coll)});let __entered=false;` +
    `for(let __i=0;__i<${s}.length;__i++){__entered=true;` +
    `const ${id}=${s}[__i];` +
    `const loop={index:__i+1,index0:__i,first:__i===0,last:__i===${s}.length-1,length:${s}.length,revindex:${s}.length-__i};`
);
```

注意循环变量用的是 `const` 声明（注释里专门解释）：

> 循环变量用 const 声明：块级作用域天然遮蔽 scope 上的同名变量，循环结束后引用会落回 scope 得到 undefined（而不是 ReferenceError）。

而 `{% set %}` 相反，往 `__scope` 上写：

```js
// 写入 scope 而不是 let：允许重复 set、允许在 if/for 内 set 后外部读取
body.push(`__scope[${JSON.stringify(m[1])}]=${jsExpr(m[2])};`);
```

### 5. new Function + with + Proxy

编译产物是一个函数体字符串：

```js
const fnBody = `let __o="";${body.join('\n')}`;
fn = new Function('__scope', '__e', '__s', '__inc', '__iter', '__F', `with(__scope){\n${fnBody}\n}`);
```

`with(__scope)` 是「未定义变量不抛错」的关键，但 `with` 查找变量时会先问对象的 `has` 陷阱。如果直接 `with(plainObject)`，那么无论变量有没有，`has` 都可能是 false（原型链上没有），于是落到全局作用域 —— 访问未定义变量就抛 `ReferenceError`。所以 scope 外面包了一层 Proxy：

```js
function makeScope(target) {
  return new Proxy(target, {
    // 声明「除了 JS 内置与内部变量，其它名字都在作用域里」→ with 必然走 get
    has: (t, k) => typeof k === 'string' && !GLOBALS.has(k) && !k.startsWith('__'),
    // get 对不存在的键返回 undefined（普通对象行为本身如此）
    get: (t, k) => (k === Symbol.unscopables ? undefined : t[k]),
  });
}
```

`GLOBALS` 是一个 60 多项的集合（`Math`、`Date`、`JSON`、`Object`、`console`、`require`、`process`…），这些名字必须让 `with` 交回原生作用域，否则模板里 `{{ page.toc.length }}` 的 `.length` 没事，但 `Math.max(...)` 会被拦截成 undefined。`__` 前缀是编译产物内部变量（`__o` / `__scope` 等），也必须漏过去。

### 6. 渲染入口：scope 继承 globals

```js
const render = (ctx, env) => {
  // Object.create(env.globals)：站点全局（site）在原型链上，
  // 页面上下文（ctx）覆盖同名键
  const scope = Object.create((env && env.globals) || EMPTY);
  if (ctx) for (const k of Object.keys(ctx)) scope[k] = ctx[k];
  return fn(
    makeScope(scope),
    (env && env.escape) || escapeHtml,      // __e：默认转义
    (v) => (v == null ? '' : String(v)),     // __s：safe 不转义
    (env && env.include) || (() => ''),      // __inc：由 Theme.render 注入
    iter,                                     // __iter：把对象变成 [{key, value}]
    FILTERS
  );
};
```

`iter` 处理三种集合：数组原样、字符串按字符、对象转成 `[{ key, value }]` —— 所以 `{% for pair in site.data %}` 这种写法可以直接用 `pair.key` / `pair.value`。

### 7. fnCache：按名字缓存，源码变了原地替换

```js
const hit = fnCache.get(name);
if (hit && hit.source === source) return hit.fn;
...
fnCache.set(name, { source, fn: render });
```

注释说明为什么 key 用模板名：dev 模式下反复改同一个模板，如果 key 是源码或自增，Map 会无限增长；以名字为 key、源码变了就地替换，内存恒定。

## 报错也是设计的一部分

所有语法错误都是 `TemplateError`，消息格式统一为 `文件名: 原因`：

- `post.html: 输出标签 {{ 未闭合`
- `post.html: 不支持的过滤器 "foo"（可用：safe, length, upper, …）`
- `post.html: for 语法应为 {% for item in list %}`
- `post.html: 存在未闭合的 {% if %}`

主题作者写错一个标签时，报错直接指出文件和原因，而不是一行 `Unexpected token`。

## 相关阅读

- [源码注释 11｜lib/engine/theme.js](/2026/12/17/src-lib-engine-theme/)
- [源码注释 08｜lib/engine/markdown.js](/2026/12/17/src-lib-engine-markdown/)
