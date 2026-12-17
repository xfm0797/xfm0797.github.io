---
lang: en
translationKey: src-desktop-app-deploy
title: Source notes D11 | internal/app/deploy.go: reading and writing the deploy config without reformatting, then calling xfm deploy safely
date: 2026-12-17 19:40:00
description: Reading deploy.go — how deployBlock scans braces with quote state to locate the deploy block, why normalizeDeploy validates branch names and bans quotes, how applyDeploy inserts the missing comma, how removeDeployBlock takes the comma and newline with it, and how DeploySite builds flags from a struct whitelist.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`deploy.go` is new in v1.1.0 and does two things: **write the "Deploy settings" form in site management back into the `deploy` field of `xfm.config.*`**, and **run `xfm deploy` from the home screen's "One-click deploy" using that config**. It does not reimplement deployment; building, pushing and syncing all belong to the CLI's [lib/cli/deploy.js](/en/2026/12/17/src-lib-cli-deploy/).

## What it depends on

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

The two structs have clear roles: `DeploySettings` is "what goes into the config file", `DeployOptions` is "behaviour switches for this run".

## Design decisions

1. **The config is JS, not JSON.** In `xfm.config.mjs`, `deploy` is an object literal. The desktop app uses **locate the block + regex-extract fields + replace the whole block**, leaving every other byte untouched — the same strategy `manage.go` uses for plain fields.
2. **Brace counting, not regex, finds the block.** `deploy: { type: 'git', repo: '...' }` may nest objects or contain `}` inside strings, so the scanner walks characters and tracks quote state.
3. **Validate before serialising.** `normalizeDeploy` fills defaults, checks required fields, rejects values with quotes or newlines and validates git branch names; `deployLiteral` only ever sees validated values, so the emitted JS is always valid.
4. **No arbitrary arguments at run time.** `DeployOptions` from the UI is translated field by field into fixed flags such as `--dry-run` and `--force`; `message` is checked separately for newlines, so no arbitrary command line can be assembled.

## Key code

### 1. deployBlock: a scanner with quote state

```go
var deployKeyRE = regexp.MustCompile(`["']?deploy["']?\s*:\s*\{`)

func deployBlock(src string) (start, end int, body string, ok bool) {
	loc := deployKeyRE.FindStringIndex(src)   // first locate deploy: {
	if loc == nil {
		return 0, 0, "", false
	}
	open := strings.Index(src[loc[0]:loc[1]], "{") + loc[0]
	depth := 0
	var quote byte
	for i := open; i < len(src); i++ {
		c := src[i]
		if quote != 0 {
			if c == '\\' { i++; continue }     // skip the escaped character
			if c == quote { quote = 0 }
			continue                            // braces inside quotes do not count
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

Notable details: `start` never walks back past a newline, only over indentation before `deploy` on the same line, so deleting a block does not eat the previous line's indentation; `body` returns the text between braces for `parseDeploy`; all three quote styles (including template literals) are handled, and escapes like `\"` are skipped with `i++`.

**Its limits:** the scanner does not understand comments. A `// }` inside the deploy block would end the brace count early, and a `deploy: {` inside a comment elsewhere could be mistaken for the block. Both are rare in real configs, and the error path points users to "edit config file".

### 2. parseDeploy: reading values without executing the config module

```go
var deployFieldRE = regexp.MustCompile(`["']?\b(type|repo|branch|message|dest|keep)\b["']?\s*:\s*(?:'([^'\n]*)'|"([^"\n]*)"|(true|false))`)

func parseDeploy(src string) DeploySettings {
	var d DeploySettings
	_, _, body, ok := deployBlock(src)
	if !ok {
		return d
	}
	for _, m := range deployFieldRE.FindAllStringSubmatch(body, -1) {
		value := m[2] + m[3] + m[4]   // single-quoted, double-quoted or boolean
		switch m[1] {
		case "type":
			d.Type = strings.TrimSpace(value)
		...
		case "keep":
			d.Keep = value == "true"
		}
	}
	if d.Type != "git" && d.Type != "local" {
		d.Type = ""   // anything else counts as unconfigured; aliases are not accepted as valid types
	}
	return d
}
```

`import()`-ing the config is not an option: it is ESM, executing it inside the desktop process has side effects and may depend on environment variables. The regex covers the usual `deploy` block shapes, and anything unreadable falls back to an empty string.

### 3. normalizeDeploy: four gates before writing

```go
case "git":
	if clean.Repo == "" {
		return clean, fmt.Errorf("git 部署需要填写仓库地址 repo，例如 git@github.com:user/repo.git")
	}
	if clean.Branch == "" {
		clean.Branch = "gh-pages"   // same default branch as the CLI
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
	clean.Dest, clean.Keep = "", false   // switching to git clears the local fields
	return clean, nil
```

The branch rules closely follow `git check-ref-format`: no spaces or `~^:?*[\`, no leading or trailing `/`, no `..`, no `.lock` suffix. Clearing `Dest/Keep` for git and `Repo/Branch/Message` for local means switching deployment type and saving never leaves fields from both types mixed together.

### 4. applyDeploy: replace, insert or delete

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
		return src[:start] + literal + src[end:], nil   // already present: swap the whole block
	}
	closeIdx := strings.LastIndex(src, "}")              // absent: insert before the object's closing brace
	if closeIdx < 0 {
		return "", fmt.Errorf("无法在配置文件中找到对象结尾，请用「编辑配置文件」手动添加 deploy 字段")
	}
	head := strings.TrimRight(src[:closeIdx], " \t\r\n")
	comma := ""
	if head != "" {
		switch head[len(head)-1] {
		case '{', ',', '[':   // previous character is already a separator or an empty object start
		default:
			comma = ","
		}
	}
	return head + comma + "\n  " + literal + ",\n" + src[closeIdx:], nil
}
```

The comma decision on insert is the easiest thing to get wrong: `export default {\n  title: 'x'\n}` needs a `,`; an empty object `export default {\n}` or one that already ends with a trailing comma must not get one. `strings.LastIndex(src, "}")` finds the last closing brace, which holds for the usual single-object export; if a config has further statements containing `}` after `export default {...}`, the insertion point is wrong — the "edit manually" fallback exists for that reason.

### 5. removeDeployBlock: take the comma and newline too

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

Deletion deliberately leaves the previous property's comma alone: JS object literals allow trailing commas, so `title: 'x',` followed directly by `}` is still valid. That keeps the logic simple at the cost of one extra comma after the previous line — harmless formatting, still a valid file.

### 6. JSON configs get their own branch

```go
if strings.HasSuffix(lower, ".json") {
	next, err = applyDeployJSON(string(raw), deploy)
} else {
	next, err = applyDeploy(string(raw), deploy)
}
```

`xfm.config.json` goes through decode into `map[string]any`, modify the `deploy` key, `MarshalIndent` with two spaces — semantically reliable but reformats the whole file. `package.json` is rejected outright and the user is sent to full-text editing, so rewriting `package.json` cannot disturb version ordering or other formatting.

### 7. DeploySite: turning checkboxes into fixed flags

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

Before calling `rt.Deploy`, `parseDeploy(readConfigText(path))` confirms the site config has a valid `type`; without one the user is told to save a target under "Deploy settings". `DeploySettings.Summary()` produces "git → repo#branch" and "local → dest", used both in the save confirmation and after a one-click deploy.

## Details that are easy to miss

- **The save response's `Message` uses `deploy.Summary()`** and the frontend toast shows it directly; disabling deployment returns "已关闭部署（移除了 deploy 配置）".
- **`applyDeploy` inserts with a fixed two-space indent**, regardless of the file's style; a four-space config ends up with one differently indented block, which is harmless.
- **The 6-minute timeout** leaves headroom for building a large site plus first-time git authentication; the CLI's `deploy` has no timeout of its own.
- **Saving and running are separate actions.** "Save and deploy now" first calls `/api/site/deploy` and only then `/api/deploy`; there is no combined backend endpoint, which makes config writing independently testable.

## Further reading

- [Source notes D18 | lib/cli/deploy.js](/en/2026/12/17/src-lib-cli-deploy/)
- [Source notes D09 | internal/app/manage.go](/en/2026/12/17/src-desktop-app-manage/)
- [Source notes D17 | frontend/app.js](/en/2026/12/17/src-desktop-frontend-js/)
