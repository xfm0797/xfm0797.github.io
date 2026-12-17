---
lang: zh-CN
translationKey: src-desktop-app-manage
title: 源码注释 D09｜internal/app/manage.go：读写站点配置与内容文件的安全边界
date: 2026-12-17 19:40:00
description: 拆解 manage.go：siteFile 如何挡住路径穿越、contentTarget 为什么限定在 content/ 下的 .md、parseFields 怎样把「普通字符串字段」和「表达式字段」分开、replaceFields 如何只替换引号配对的那一处、以及内容列表与删除的实现。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`manage.go` 是「站点管理」弹窗的后端：把一个站点的配置文本、可编辑字段、表达式字段、内容文件列表、已装主题插件和部署设置打包成 `SiteDetail`；同时提供**改配置、改字段、读写删文章**这四类写操作。它的核心不是功能多，而是**每一条写入都先过路径与字符校验**。

## 它依赖谁

```go
// GetSiteDetail 一次返回管理弹窗需要的全部东西
type SiteDetail struct {
	Path        string            `json:"path"`
	ConfigFile  string            `json:"configFile"`
	Config      string            `json:"config"`
	Fields      map[string]string `json:"fields"`      // 可直接表单编辑的普通字符串字段
	Expressions []string          `json:"expressions"` // 值是表达式的字段名，只能改全文
	Files       []ContentFile     `json:"files"`
	Themes      []string          `json:"themes"`
	Plugins     []string          `json:"plugins"`
	Deploy      DeploySettings    `json:"deploy"`
	Error       string            `json:"error"`
}

// editableFields 是面板敢让用户直接改的字段，白名单之外一律不碰
var editableFields = []string{"title", "description", "author", "lang", "url", "base", "theme"}
```

## 编写思路

1. **配置不做 AST 解析**：桌面端没有 JS 解析器，配置文件是任意合法 JS（可能含注释、计算属性、函数调用）。策略是「**只做定点替换，其余字节不动**」：`SaveSiteFields` 用正则找 `key: '旧值'` 换成 `key: '新值'`；`SaveDeploySettings` 只替换 `deploy: { ... }` 块（见 deploy.go）。这样用户手写的格式、注释、换行全都保留，diff 也干净。
2. **认不出的交给全文编辑**：字段值是表达式（`process.env.X`、`a || b`、含括号）时，`parseFields` 把它记进 `expressions`，面板只显示提示，让用户走「编辑配置文件」。
3. **白名单字段 + 字符白名单**：能改的键只有 7 个；能写入的值不允许含单引号、双引号、换行——因为写回去的是单引号字符串字面量。
4. **内容的三个操作共用一条校验链**：`ReadContent` / `WriteContent` / `DeleteContent` 都先调 `contentTarget`，保证「存在、在站点内、是 .md、位于 content 目录中」。

## 关键代码

### 1. siteFile：三道判定的路径闸门

```go
func siteFile(root, rel string) (string, error) {
	if strings.TrimSpace(rel) == "" || strings.ContainsRune(rel, '\x00') {
		return "", fmt.Errorf("路径不能为空")
	}
	rel = strings.ReplaceAll(rel, "\\", "/")                 // 反斜杠统一成正斜杠，防止 Windows 下绕过前缀检查
	if strings.HasPrefix(rel, "/") || filepath.IsAbs(rel) {
		return "", fmt.Errorf("不允许绝对路径")
	}
	clean := filepath.Clean(filepath.FromSlash(rel))
	if clean == ".." || strings.HasPrefix(clean, ".."+string(filepath.Separator)) {
		return "", fmt.Errorf("路径越界：%s", rel)
	}
	full := filepath.Join(root, clean)
	check, err := filepath.Rel(root, full)                   // 拼完再反算一次相对路径
	if err != nil || check == ".." || strings.HasPrefix(check, ".."+string(filepath.Separator)) {
		return "", fmt.Errorf("路径越界：%s", rel)
	}
	return full, nil
}
```

清理前查一次 `..`、拼接后再用 `filepath.Rel` 反查一次，是为了堵住 `a/../../b` 以及符号链接之外的各种边界形态；`\x00` 检查防的是底层系统调用截断路径。

### 2. contentTarget：只能碰 content/ 下的 .md

```go
func contentTarget(root, rel string) (string, error) {
	if !strings.HasSuffix(strings.ToLower(rel), ".md") {
		return "", fmt.Errorf("只允许编辑 .md 文件")
	}
	full, err := siteFile(root, rel)
	if err != nil {
		return "", err
	}
	dir := contentDirOf(readConfigText(root))   // 读配置里的 contentDir，非法值退回 "content"
	prefix := filepath.Clean(filepath.Join(root, filepath.FromSlash(dir))) + string(filepath.Separator)
	if !strings.HasPrefix(full, prefix) {
		return "", fmt.Errorf("只能编辑 %s/ 目录下的内容", dir)
	}
	return full, nil
}
```

`HasPrefix` 判断目录时**必须**带上末尾分隔符：否则 `/site/content2/a.md` 也会以 `/site/content` 开头而被放行。`contentDirOf` 用正则读取 `contentDir: 'xxx'`，并且拒绝空值、`.` 和含 `..` 的值，免得配置一改就把可编辑范围放大到整个站点。

### 3. parseFields：区分普通字段与表达式

```go
var fieldRE = regexp.MustCompile(`(?m)(^|[^\w])([a-zA-Z][\w]*)\s*:\s*(?:'([^'\n]*)'|"([^"\n]*)")`)
var fieldLooseRE = regexp.MustCompile(`(?m)(^|[^\w])([a-zA-Z][\w]*)\s*:\s*([^,\n\}\]]+)`)

for _, m := range fieldRE.FindAllStringSubmatch(src, -1) {
	key := m[2]
	if !contains(editableFields, key) || seen[key] {   // 白名单 + 只取第一次出现
		continue
	}
	seen[key] = true
	fields[key] = m[3] + m[4]   // 单引号和双引号两个捕获组，总有一个非空
}
for _, m := range fieldLooseRE.FindAllStringSubmatch(src, -1) {
	...
	if value == "" || strings.HasPrefix(value, "'") || strings.HasPrefix(value, "\"") {
		continue
	}
	if strings.ContainsAny(value, "{}[]()") || strings.Contains(value, "process.") || strings.Contains(value, "||") {
		expressions = append(expressions, key)
	}
}
```

两轮扫描：第一轮抓引号字符串字面量；第二轮抓「没被引号包住的值」，只要里面出现括号、`process.` 或 `||`，就认定为表达式。为什么第一轮要 `seen` 去重而第二轮也要检查 `seen`：像 `title` 可能同时出现在描述文案和配置里，取配置里第一次出现的那个。

### 4. replaceFields：保留原引号，只替换内容

```go
re := regexp.MustCompile(`(?m)([^\w])(` + regexp.QuoteMeta(key) + `\s*:\s*)(['"])([^'"\n]*)(['"])`)
found := false
src = re.ReplaceAllStringFunc(src, func(match string) string {
	if found {
		return match   // 只改第一处
	}
	sub := re.FindStringSubmatch(match)
	if sub[3] != sub[5] {   // 开引号和闭引号必须一致：'abc" 这种不算合法字面量
		return match
	}
	found = true
	return sub[1] + sub[2] + sub[3] + value + sub[5]
})
```

用 `ReplaceAllStringFunc` 而不是 `ReplaceAllString` 有两个原因：一是需要知道是否真的匹配到了（`found`），用来返回「已保存 X；未找到 Y」；二是 Go 的 `ReplaceAllString` 会把替换串里的 `$1` 当分组引用，用户填的值含 `$` 时会被吞掉，改成函数式替换就安全了。

### 5. listContent：一次扫描给出文件列表

```go
file := ContentFile{Rel: filepath.ToSlash(rel), Name: d.Name(), Title: d.Name(), Modified: info.ModTime(), Size: info.Size()}
if raw, err := os.ReadFile(full); err == nil {
	text := string(raw)
	if m := frontTitleRE.FindStringSubmatch(text); len(m) > 1 {
		file.Title = strings.TrimSpace(m[1])   // 取 front-matter 里的 title
	}
	if m := frontTypeRE.FindStringSubmatch(text); len(m) > 1 {
		file.Layout = strings.TrimSpace(m[1])
	}
	if m := frontDraftRE.FindStringSubmatch(text); len(m) > 1 {
		file.Draft = m[1] == "true"
	}
}
if file.Layout == "" {
	if strings.Contains(filepath.ToSlash(rel), "/posts/") {
		file.Layout = "post"   // 由路径推断，和引擎的默认布局一致
	} else {
		file.Layout = "page"
	}
}
...
sort.Slice(files, func(i, j int) bool { return files[i].Modified.After(files[j].Modified) })
```

最近修改的排在前面，正合「正在写哪篇」的使用习惯。读取每个文件只为抽三行 front-matter，没有用正则一次匹配整块，是因为这些正则都带 `(?m)^...$` 锚点，逐条查更直观也更快。

### 6. DeleteContent：复用同一条校验链

```go
func (s *Server) DeleteContent(path, rel string) OpResult {
	full, err := contentTarget(path, rel)   // 同 Read / Write
	if err != nil {
		return failed(err.Error())
	}
	if info, err := os.Stat(full); err != nil || info.IsDir() {
		return failed("文件不存在，请刷新内容列表")
	}
	if err := os.Remove(full); err != nil {
		return failed("删除失败: " + err.Error())
	}
	return OpResult{OK: true, Message: "已删除 " + filepath.Base(full), File: filepath.ToSlash(rel)}
}
```

删除不做回收站：Go 标准库没有跨平台回收站接口，实现需要平台相关调用；这里的选择是**前端二次确认 + 只能删 content 下的 .md**，把误删面压到最小。

## 几个容易忽略的细节

- **`SaveSiteConfig` 是不加校验的全文写入**：内容完全来自编辑器，写之前不解析语法；写坏了由用户自己负责（编辑器支持 Ctrl+Z 之外还能从 git 恢复）。它会拒绝 `package.json` 之外的相对路径，但仍依赖 `configFileOf` 只返回已知文件名。
- **`SaveSiteFields` 遇到 JSON 配置直接拒绝**，提示去全文编辑：JSON 没有注释、引号规则固定，重排会造成大 diff，交给 `SaveDeploySettings` 的 JSON 分支单独处理更稳。
- **字段值含 `'` 会被跳过**，消息里会说「未找到」：这是 `replaceFields` 里 `strings.ContainsAny(value, "'\n\r")` 的后果，措辞上不精确——其实是「拒绝写入」而不是没找到。
- **`GetSiteDetail` 的 `deploy` 字段**来自 `parseDeploy`（deploy.go），管理弹窗的「部署设置」标签页就是靠它回填表单的。
- **`contentDirOf` 每次调用都编译一次正则**，没有做成包级变量；调用频率很低，不影响性能。

## 相关阅读

- [源码注释 D11｜internal/app/deploy.go](/2026/12/17/src-desktop-app-deploy/)
- [源码注释 D08｜internal/app/sites.go](/2026/12/17/src-desktop-app-sites/)
- [源码注释 04｜lib/engine/paths.js](/2026/12/17/src-lib-engine-paths/)
