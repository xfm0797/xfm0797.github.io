---
lang: zh-CN
translationKey: src-desktop-app-deploy
title: 源码注释 D11｜internal/app/deploy.go：不改格式地读写 deploy 配置，再安全地调一次 xfm deploy
date: 2026-12-17 19:40:00
description: 拆解 deploy.go：deployBlock 如何带着引号状态扫描花括号定位 deploy 块、normalizeDeploy 为什么要校验分支名和禁止引号、applyDeploy 插入时怎么补逗号、removeDeployBlock 如何连逗号换行一起删，以及 DeploySite 用结构体白名单拼参数。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`deploy.go` 是 v1.1.0 新增的文件，承担两件事：**把站点管理里的「部署设置」表单写回 `xfm.config.*` 的 `deploy` 字段**，以及**首页「一键部署」按这份配置执行 `xfm deploy`**。它不重新实现部署逻辑，所有构建、推送、同步都交给 CLI 的 [lib/cli/deploy.js](/2026/12/17/src-lib-cli-deploy/)。

## 它依赖谁

```go
// DeploySettings mirrors the `deploy` block of xfm.config.*:
//
//	deploy: { type: 'git', repo: 'git@github.com:user/repo.git', branch: 'gh-pages' }
//	deploy: { type: 'local', dest: '/var/www/site', keep: false }
type DeploySettings struct {
	Type    string `json:"type"`              // "" / "git" / "local"
	Repo    string `json:"repo,omitempty"`
	Branch  string `json:"branch,omitempty"`
	Message string `json:"message,omitempty"`
	Dest    string `json:"dest,omitempty"`
	Keep    bool   `json:"keep,omitempty"`
}

// DeployOptions are the switches the UI may pass to `xfm deploy`. Passing a
// struct (not raw flags) keeps arbitrary arguments out of the CLI invocation.
type DeployOptions struct {
	DryRun  bool   `json:"dryRun"`
	NoBuild bool   `json:"noBuild"`
	Force   bool   `json:"force"`
	Keep    bool   `json:"keep"`
	Message string `json:"message"`
}
```

两种结构分工明确：`DeploySettings` 对应「写进配置文件的内容」，`DeployOptions` 对应「这一次执行的行为开关」。

## 编写思路

1. **配置是 JS，不是 JSON**：`xfm.config.mjs` 里 `deploy` 是一个对象字面量。桌面端用「**定位块 + 正则抽字段 + 整块替换**」的方式处理，其余文本一个字节不动——和 `manage.go` 处理普通字段是同一个策略。
2. **找块用括号计数，不用正则**：`deploy: { type: 'git', repo: '...' }` 里可能嵌套对象或字符串里含 `}`，必须扫描字符并跟踪引号状态。
3. **写入前先校验再序列化**：`normalizeDeploy` 负责补默认值、检查必填、拒绝含引号换行的值、校验 git 分支名；`deployLiteral` 只接受校验过的值，拼出来的 JS 一定合法。
4. **执行时不透传任意参数**：UI 传来的 `DeployOptions` 是按布尔字段逐个翻译成 `--dry-run`、`--force` 这样的固定 flag，`message` 单独检查不能含换行，拼不成任意命令行。

## 关键代码

### 1. deployBlock：带引号状态的扫描器

```go
var deployKeyRE = regexp.MustCompile(`["']?deploy["']?\s*:\s*\{`)

func deployBlock(src string) (start, end int, body string, ok bool) {
	loc := deployKeyRE.FindStringIndex(src)   // 先定位到 deploy: {
	if loc == nil {
		return 0, 0, "", false
	}
	open := strings.Index(src[loc[0]:loc[1]], "{") + loc[0]
	depth := 0
	var quote byte
	for i := open; i < len(src); i++ {
		c := src[i]
		if quote != 0 {
			if c == '\\' { i++; continue }     // 跳过转义的下一个字符
			if c == quote { quote = 0 }
			continue                            // 引号里的 { } 不计数
		}
		switch c {
		case '\'', '"', '`':
			quote = c
		case '{':
			depth++
		case '}':
			depth--
			if depth == 0 {
				start = loc[0]
				for start < open && (src[start] == ' ' || src[start] == '\t') { start++ }
				return start, i + 1, src[open+1 : i], true
			}
		}
	}
	return 0, 0, "", false
}
```

几个处理细节：`start` 往回不越过换行，只跳过同一行里 `deploy` 前的缩进空白，这样删块时不会把上一行缩进也削掉；`body` 返回花括号之间的内容给 `parseDeploy` 用；支持三种引号（含模板字符串），`\"` 这类转义靠 `i++` 跳过。

**它的局限**：扫描器不认识注释。如果 `deploy` 块里写了 `// }` 这种注释，括号计数会提前结束；块外的注释里有 `deploy: {` 也可能被误认。真实配置里极少这么写，遇到时错误提示会引导用「编辑配置文件」手动处理。

### 2. parseDeploy：不执行配置模块地读值

```go
var deployFieldRE = regexp.MustCompile(`["']?\b(type|repo|branch|message|dest|keep)\b["']?\s*:\s*(?:'([^'\n]*)'|"([^"\n]*)"|(true|false))`)

func parseDeploy(src string) DeploySettings {
	var d DeploySettings
	_, _, body, ok := deployBlock(src)
	if !ok {
		return d
	}
	for _, m := range deployFieldRE.FindAllStringSubmatch(body, -1) {
		value := m[2] + m[3] + m[4]   // 单引号值、双引号值、布尔值三选一
		switch m[1] {
		case "type":
			d.Type = strings.TrimSpace(value)
		...
		case "keep":
			d.Keep = value == "true"
		}
	}
	if d.Type != "git" && d.Type != "local" {
		d.Type = ""   // 其他值一律视为未配置，防止把别名写法当合法类型
	}
	return d
}
```

不能 `import()` 配置文件：它是 ESM，桌面端进程里执行会带副作用，还可能依赖环境变量。正则足够覆盖 `deploy` 块的常见写法，读不出来的值回退为空字符串。

### 3. normalizeDeploy：写入前的四道校验

```go
case "git":
	if clean.Repo == "" {
		return clean, fmt.Errorf("git 部署需要填写仓库地址 repo，例如 git@github.com:user/repo.git")
	}
	if clean.Branch == "" {
		clean.Branch = "gh-pages"   // 和 CLI 默认分支一致
	}
	for _, pair := range [][2]string{{"仓库地址", clean.Repo}, {"分支", clean.Branch}, {"提交信息", clean.Message}} {
		if strings.ContainsAny(pair[1], "'\"`\n\r") {
			return clean, fmt.Errorf("%s不能包含引号、反引号或换行", pair[0])
		}
	}
	if strings.ContainsAny(clean.Branch, " ~^:?*[\\") || strings.HasPrefix(clean.Branch, "/") ||
		strings.HasSuffix(clean.Branch, "/") || strings.HasSuffix(clean.Branch, ".lock") || strings.Contains(clean.Branch, "..") {
		return clean, fmt.Errorf("分支名不合法：%s", clean.Branch)
	}
	clean.Dest, clean.Keep = "", false   // 切到 git 时清掉 local 的字段
	return clean, nil
```

分支名规则基本照搬 `git check-ref-format` 的禁止字符集（空格、`~^:?*[\`、首尾 `/`、`..`、`.lock` 结尾）。git 类型时把 `Dest/Keep` 清空、local 类型时把 `Repo/Branch/Message` 清空，是为了让「切换部署方式后再保存」不会残留两种类型混在一起的字段。

### 4. applyDeploy：替换、插入、删除三种情况

```go
func applyDeploy(src string, d DeploySettings) (string, error) {
	start, end, _, ok := deployBlock(src)
	if d.Type == "" {
		if !ok {
			return src, nil
		}
		return removeDeployBlock(src, start, end), nil
	}
	literal := deployLiteral(d)
	if ok {
		return src[:start] + literal + src[end:], nil   // 已存在：整块换掉
	}
	closeIdx := strings.LastIndex(src, "}")              // 不存在：插到对象最后一个 } 之前
	if closeIdx < 0 {
		return "", fmt.Errorf("无法在配置文件中找到对象结尾，请用「编辑配置文件」手动添加 deploy 字段")
	}
	head := strings.TrimRight(src[:closeIdx], " \t\r\n")
	comma := ""
	if head != "" {
		switch head[len(head)-1] {
		case '{', ',', '[':   // 前一个字符已经是分隔符或空对象开头，不需要补逗号
		default:
			comma = ","
		}
	}
	return head + comma + "\n  " + literal + ",\n" + src[closeIdx:], nil
}
```

插入时补逗号的判断是这个函数最容易写错的地方：`export default {\n  title: 'x'\n}` 需要补 `,`；空对象 `export default {\n}` 或已经有尾逗号的情况不能补。`strings.LastIndex(src, "}")` 找最后一个右花括号，对单对象导出的常见配置成立；如果配置里 `export default {...}` 之后还有别的含 `}` 的语句，插入位置会错——这也是提示「手动编辑」的兜底原因。

### 5. removeDeployBlock：连逗号带换行一起删

```go
after := end
for after < len(src) && (src[after] == ' ' || src[after] == '\t') {
	after++
}
if after < len(src) && src[after] == ',' {
	after++
}
lineEnd := after
for lineEnd < len(src) && (src[lineEnd] == ' ' || src[lineEnd] == '\t' || src[lineEnd] == '\r') {
	lineEnd++
}
if lineEnd < len(src) && src[lineEnd] == '\n' {
	after = lineEnd + 1
}
head := strings.TrimRight(src[:start], " \t")
return head + src[after:]
```

删除时不处理「前一个属性留下的逗号」：JS 对象字面量允许尾逗号，所以 `title: 'x',` 后直接跟 `}` 仍然合法。这让删除逻辑简单很多，代价是删完后上一行多一个逗号——格式上无害，文件也仍是有效的。

### 6. JSON 配置单独一条分支

```go
if strings.HasSuffix(lower, ".json") {
	next, err = applyDeployJSON(string(raw), deploy)
} else {
	next, err = applyDeploy(string(raw), deploy)
}
```

`xfm.config.json` 走「解码成 `map[string]any` → 改 `deploy` 键 → `MarshalIndent` 两空格」的路径，语义上可靠但会重排整个文件；`package.json` 则直接拒绝，让用户去全文编辑（避免重写 `package.json` 时影响版本号顺序等）。

### 7. DeploySite：把勾选项翻译成固定 flag

```go
flags := []string{}
if opts.DryRun { flags = append(flags, "--dry-run") }
if opts.NoBuild { flags = append(flags, "--no-build") }
if opts.Force { flags = append(flags, "--force") }
if opts.Keep { flags = append(flags, "--keep") }
if msg := strings.TrimSpace(opts.Message); msg != "" {
	if strings.ContainsAny(msg, "\n\r\x00") {
		return failed("提交信息不能包含换行")
	}
	flags = append(flags, "--message="+msg)
}
return s.withRuntime(func(rt *xfm.Runtime) OpResult {
	ctx, cancel := context.WithTimeout(context.Background(), 6*time.Minute)
	defer cancel()
	response := resultToResponse(rt.Deploy(ctx, path, flags...), "部署完成")
	if ctx.Err() == context.DeadlineExceeded {
		return failed("部署超时（6 分钟）")
	}
	if response.OK {
		if opts.DryRun {
			response.Message = "试运行完成（未推送、未改动）"
		} else {
			response.Message = "部署完成：" + deploy.Summary()
		}
	}
	return response
})
```

调用 `rt.Deploy` 之前先用 `parseDeploy(readConfigText(path))` 确认站点配置里有合法的 `type`，没有就提示去「部署设置」保存。`DeploySettings.Summary()` 拼出的「git → repo#branch」「local → dest」既在保存成功的消息里用，也在一键部署完成时显示。

## 几个容易忽略的细节

- **保存后返回的 `Message` 用 `deploy.Summary()`**，前端 toast 直接显示；关闭部署时返回「已关闭部署（移除了 deploy 配置）」。
- **`applyDeploy` 插入的缩进固定两空格**，与原文件缩进风格无关；如果原配置用四空格，这一块会不一致，但不影响执行。
- **6 分钟超时**是给「大站点构建 + git push 首次认证」留的余量；CLI 侧 `deploy` 没有自己的超时。
- **保存与执行是两个独立动作**：「保存并立即部署」在前端是先调 `/api/site/deploy` 成功后再调 `/api/deploy`，后端不提供「保存并部署」的合并接口，方便单独测配置写入。

## 相关阅读

- [源码注释 D18｜lib/cli/deploy.js](/2026/12/17/src-lib-cli-deploy/)
- [源码注释 D09｜internal/app/manage.go](/2026/12/17/src-desktop-app-manage/)
- [源码注释 D17｜frontend/app.js](/2026/12/17/src-desktop-frontend-js/)
