---
lang: en
translationKey: src-desktop-app-manage
title: Source notes D09 | internal/app/manage.go: the safe boundary for reading and writing site config and content
date: 2026-12-17 19:40:00
description: Reading manage.go — how siteFile blocks path traversal, why contentTarget restricts edits to .md files under content/, how parseFields separates plain string fields from expression fields, how replaceFields rewrites only the matching quoted literal, and how the content list and deletion work.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`manage.go` is the backend of the site management dialog: it packs a site's config text, editable fields, expression fields, content file list, installed themes/plugins and deploy settings into one `SiteDetail`, and provides the four write operations — **edit config, edit fields, read/write/delete posts**. What matters here is not the number of features but the fact that **every write validates paths and characters first**.

## What it depends on

```go
// GetSiteDetail returns everything the management dialog needs in one call
type SiteDetail struct {
	Path        string            `json:"path"`
	ConfigFile  string            `json:"configFile"`
	Config      string            `json:"config"`
	Fields      map[string]string `json:"fields"`      // plain string fields editable from the form
	Expressions []string          `json:"expressions"` // fields whose value is an expression; full-text editing only
	Files       []ContentFile     `json:"files"`
	Themes      []string          `json:"themes"`
	Plugins     []string          `json:"plugins"`
	Deploy      DeploySettings    `json:"deploy"`
	Error       string            `json:"error"`
}

// editableFields is the whitelist the panel is allowed to edit; nothing outside it is touched
var editableFields = []string{"title", "description", "author", "lang", "url", "base", "theme"}
```

## Design decisions

1. **No AST for the config.** The desktop app has no JS parser, and a config file is arbitrary valid JS (possibly with comments, computed keys, function calls). The strategy is **targeted replacement that leaves every other byte untouched**: `SaveSiteFields` uses regex to find `key: 'old'` and replace it with `key: 'new'`; `SaveDeploySettings` replaces only the `deploy: { ... }` block (see deploy.go). Hand-written formatting, comments and line breaks survive and the diff stays clean.
2. **Anything unrecognised goes to full-text editing.** When a field value is an expression (`process.env.X`, `a || b`, parentheses), `parseFields` records it in `expressions`; the panel only shows a hint and sends the user to "edit config file".
3. **Key whitelist plus character whitelist.** Only seven keys can be edited, and values may not contain single quotes, double quotes or newlines — because the value is written back as a single-quoted string literal.
4. **One validation chain for all three content operations.** `ReadContent` / `WriteContent` / `DeleteContent` all start with `contentTarget`, guaranteeing the target exists, lies inside the site, is a `.md` file, and sits under the content directory.

## Key code

### 1. siteFile: three gates for a path

```go
func siteFile(root, rel string) (string, error) {
	if strings.TrimSpace(rel) == "" || strings.ContainsRune(rel, '\x00') {
		return "", fmt.Errorf("路径不能为空")
	}
	rel = strings.ReplaceAll(rel, "\\", "/")                 // normalise backslashes so prefix checks cannot be bypassed on Windows
	if strings.HasPrefix(rel, "/") || filepath.IsAbs(rel) {
		return "", fmt.Errorf("不允许绝对路径")
	}
	clean := filepath.Clean(filepath.FromSlash(rel))
	if clean == ".." || strings.HasPrefix(clean, ".."+string(filepath.Separator)) {
		return "", fmt.Errorf("路径越界：%s", rel)
	}
	full := filepath.Join(root, clean)
	check, err := filepath.Rel(root, full)                   // compute the relative path again after joining
	if err != nil || check == ".." || strings.HasPrefix(check, ".."+string(filepath.Separator)) {
		return "", fmt.Errorf("路径越界：%s", rel)
	}
	return full, nil
}
```

Checking for `..` before cleaning and re-checking with `filepath.Rel` after joining covers shapes like `a/../../b`; the `\x00` check guards against low-level syscalls truncating the path.

### 2. contentTarget: only .md files under content/

```go
func contentTarget(root, rel string) (string, error) {
	if !strings.HasSuffix(strings.ToLower(rel), ".md") {
		return "", fmt.Errorf("只允许编辑 .md 文件")
	}
	full, err := siteFile(root, rel)
	if err != nil {
		return "", err
	}
	dir := contentDirOf(readConfigText(root))   // read contentDir from config; invalid values fall back to "content"
	prefix := filepath.Clean(filepath.Join(root, filepath.FromSlash(dir))) + string(filepath.Separator)
	if !strings.HasPrefix(full, prefix) {
		return "", fmt.Errorf("只能编辑 %s/ 目录下的内容", dir)
	}
	return full, nil
}
```

The `HasPrefix` check **must** include the trailing separator: otherwise `/site/content2/a.md` also starts with `/site/content` and would pass. `contentDirOf` reads `contentDir: 'xxx'` with a regex and rejects empty values, `.` and anything containing `..`, so a config change cannot widen the editable area to the whole site.

### 3. parseFields: separating plain fields from expressions

```go
var fieldRE = regexp.MustCompile(`(?m)(^|[^\w])([a-zA-Z][\w]*)\s*:\s*(?:'([^'\n]*)'|"([^"\n]*)")`)
var fieldLooseRE = regexp.MustCompile(`(?m)(^|[^\w])([a-zA-Z][\w]*)\s*:\s*([^,\n\}\]]+)`)

for _, m := range fieldRE.FindAllStringSubmatch(src, -1) {
	key := m[2]
	if !contains(editableFields, key) || seen[key] {   // whitelist + first occurrence only
		continue
	}
	seen[key] = true
	fields[key] = m[3] + m[4]   // single- and double-quote capture groups; exactly one is non-empty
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

Two passes: the first grabs quoted string literals; the second grabs unquoted values and flags any containing brackets, `process.` or `||` as expressions. The first pass deduplicates with `seen` and the second checks `seen` too, because a key like `title` can appear both in descriptive text and in config, and the first occurrence in config wins.

### 4. replaceFields: keep the original quotes, replace only the body

```go
re := regexp.MustCompile(`(?m)([^\w])(` + regexp.QuoteMeta(key) + `\s*:\s*)(['"])([^'"\n]*)(['"])`)
found := false
src = re.ReplaceAllStringFunc(src, func(match string) string {
	if found {
		return match   // change only the first occurrence
	}
	sub := re.FindStringSubmatch(match)
	if sub[3] != sub[5] {   // opening and closing quotes must match; 'abc" is not a literal
		return match
	}
	found = true
	return sub[1] + sub[2] + sub[3] + value + sub[5]
})
```

`ReplaceAllStringFunc` rather than `ReplaceAllString` for two reasons: it reveals whether a match happened (`found`), which drives the "saved X; not found Y" message; and `ReplaceAllString` treats `$1` in the replacement as a group reference, so a user value containing `$` would be swallowed, whereas the function form is safe.

### 5. listContent: one scan produces the file list

```go
file := ContentFile{Rel: filepath.ToSlash(rel), Name: d.Name(), Title: d.Name(), Modified: info.ModTime(), Size: info.Size()}
if raw, err := os.ReadFile(full); err == nil {
	text := string(raw)
	if m := frontTitleRE.FindStringSubmatch(text); len(m) > 1 {
		file.Title = strings.TrimSpace(m[1])   // title from front-matter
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
		file.Layout = "post"   // inferred from the path, matching the engine default
	} else {
		file.Layout = "page"
	}
}
...
sort.Slice(files, func(i, j int) bool { return files[i].Modified.After(files[j].Modified) })
```

Most recently modified first matches the "which post am I writing" habit. Reading each file just to pull three front-matter lines is done with anchored `(?m)^...$` regexes rather than one block parser; separate checks are clearer and faster.

### 6. DeleteContent: reusing the same validation chain

```go
func (s *Server) DeleteContent(path, rel string) OpResult {
	full, err := contentTarget(path, rel)   // same as Read / Write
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

Deletion does not use the recycle bin: the Go standard library has no cross-platform trash API and it would need platform-specific calls. The choice here is **a frontend confirmation plus deletion restricted to .md under content/**, shrinking the blast radius of a mistake.

## Details that are easy to miss

- **`SaveSiteConfig` writes the full text without validation.** The content comes straight from the editor and is not parsed before writing; a broken config is the user's responsibility to fix (with Ctrl+Z, or git). It still relies on `configFileOf` returning only known filenames.
- **`SaveSiteFields` rejects JSON configs outright** and points to full-text editing: JSON has no comments and fixed quoting, so reformatting creates a huge diff; JSON gets its own branch in `SaveDeploySettings` instead.
- **A field value containing `'` is skipped** and reported as "not found": that is the consequence of `strings.ContainsAny(value, "'\n\r")` in `replaceFields`. The wording is imprecise — it was refused, not missing.
- **`deploy` in `GetSiteDetail`** comes from `parseDeploy` (deploy.go); the deploy settings tab is populated from it.
- **`contentDirOf` compiles its regex on every call** rather than caching it as a package variable; it is called rarely enough not to matter.

## Further reading

- [Source notes D11 | internal/app/deploy.go](/en/2026/12/17/src-desktop-app-deploy/)
- [Source notes D08 | internal/app/sites.go](/en/2026/12/17/src-desktop-app-sites/)
- [Source notes 04 | lib/engine/paths.js](/en/2026/12/17/src-lib-engine-paths/)
