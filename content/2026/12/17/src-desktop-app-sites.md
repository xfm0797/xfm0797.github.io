---
lang: zh-CN
translationKey: src-desktop-app-sites
title: 源码注释 D08｜internal/app/sites.go：在工作区里发现站点
date: 2026-12-17 19:40:00
description: 拆解 sites.go：HasConfig 如何识别四种配置文件加 package.json 的 xfm 字段、Discover 为什么只扫一级子目录并跳过点目录与 node_modules、Inspect 如何用两条正则取出标题和主题、以及「内容数」与「最近构建时间」的统计方式。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`sites.go` 只干一件事：**把一个目录认成 xfmpress 站点，并生成首页卡片要展示的摘要**。它不读完整的配置对象，也不调 CLI——首页每次刷新都会调用它，所以必须足够轻。

## 它依赖谁

```go
type Site struct {
	Path      string `json:"path"`
	Name      string `json:"name"`      // 目录名
	Title     string `json:"title"`     // 配置里的 title，缺省为目录名
	Theme     string `json:"theme"`     // 配置里的 theme，缺省 "default"
	Config    string `json:"config"`    // 命中的配置文件名，如 xfm.config.mjs
	Posts     int    `json:"posts"`     // content/ 下 .md 数量
	HasDist   bool   `json:"hasDist"`   // dist/index.html 是否存在
	LastBuild string `json:"lastBuild"` // dist/index.html 的修改时间（RFC3339）
}

var configFiles = []string{"xfm.config.mjs", "xfm.config.js", "xfm.config.cjs", "xfm.config.json"}
```

## 编写思路

1. **识别规则和引擎保持一致**：`xfm.config.mjs / .js / .cjs / .json` 四个文件，外加 `package.json` 里的 `xfm` 字段（对应 `xfm create` 的几种模板）。这个列表的顺序就是优先级。
2. **只扫一层**：工作区本身 + 一级子目录，不递归。站点通常就是工作区下的一个文件夹；递归会在 `node_modules`、`dist` 这类目录里浪费大量 `stat`，还可能误识别出示例工程里嵌套的站点。
3. **跳过明显不相关的目录**：`.` 开头（`.git`、`.xfm`、`.vscode`）、`node_modules`、`dist`。
4. **不解析 JS**：标题和主题用正则取值，不 `import()` 配置文件——首页展示不需要执行用户代码，也避免慢。

## 关键代码

### 1. HasConfig：先看文件，再看 package.json

```go
func HasConfig(dir string) bool {
	for _, name := range configFiles {
		if _, err := os.Stat(filepath.Join(dir, name)); err == nil {
			return true
		}
	}
	var pkg struct {
		XFM json.RawMessage `json:"xfm"`   // 用 RawMessage：只关心有没有、是不是非空
	}
	raw, err := os.ReadFile(filepath.Join(dir, "package.json"))
	if err != nil || json.Unmarshal(raw, &pkg) != nil {
		return false
	}
	return len(pkg.XFM) > 0
}
```

`len(pkg.XFM) > 0` 而不是 `string(pkg.XFM) != ""`：如果 `xfm` 是 `null`，`RawMessage` 是 4 个字节的 `null`，会被误判为有配置，所以后面还配了 `Inspect` 里 `json.Unmarshal` 到 `map[string]any` 的二次确认。

### 2. Discover：工作区 + 一级子目录

```go
func Discover(root string) ([]Site, error) {
	sites := []Site{}
	if root == "" {
		return sites, nil
	}
	if info, err := os.Stat(root); err != nil || !info.IsDir() {
		return sites, nil   // 工作区不存在不算错误，返回空列表
	}
	if site, ok := Inspect(root); ok {
		sites = append(sites, site)   // 工作区本身就是站点也支持
	}
	entries, err := os.ReadDir(root)
	if err != nil {
		return sites, err
	}
	for _, entry := range entries {
		if !entry.IsDir() {
			continue
		}
		name := entry.Name()
		if strings.HasPrefix(name, ".") || name == "node_modules" || name == "dist" {
			continue
		}
		if site, ok := Inspect(filepath.Join(root, name)); ok {
			sites = append(sites, site)
		}
	}
	return sites, nil
}
```

工作区路径填错时返回空列表而不是报错，首页显示「还没有站点」的引导文案；只有在 `os.ReadDir` 真出错（权限不足）时才把错误抛给调用方。

### 3. Inspect：摘要的每一格从哪来

```go
func Inspect(dir string) (Site, bool) {
	if !HasConfig(dir) {
		return Site{}, false
	}
	site := Site{
		Path:  filepath.ToSlash(dir),   // 对外统一用斜杠，Windows 路径也能在前端直接展示
		Name:  filepath.Base(dir),
		Title: filepath.Base(dir),
		Theme: "default",
	}
	for _, name := range configFiles {
		full := filepath.Join(dir, name)
		if raw, err := os.ReadFile(full); err == nil {
			site.Config = name
			site.Title, site.Theme = parseConfig(string(raw), site.Title, site.Theme)
			break
		}
	}
	if site.Config == "" {   // 只有 package.json 里有 xfm 字段的情况
		if raw, err := os.ReadFile(filepath.Join(dir, "package.json")); err == nil {
			site.Config = "package.json"
			var pkg struct {
				XFM map[string]any `json:"xfm"`
			}
			if json.Unmarshal(raw, &pkg) == nil {
				if title, ok := pkg.XFM["title"].(string); ok && title != "" {
					site.Title = title
				}
				if theme, ok := pkg.XFM["theme"].(string); ok && theme != "" {
					site.Theme = theme
				}
			}
		}
	}
	site.Posts = countMarkdown(filepath.Join(dir, "content"))
	if info, err := os.Stat(filepath.Join(dir, "dist", "index.html")); err == nil {
		site.HasDist = true
		site.LastBuild = info.ModTime().Format(time.RFC3339)
	}
	return site, true
}
```

注意「是否构建过」看的是 `dist/index.html` 是否存在，而不是 `dist/` 目录——空目录或只有资源文件的半成品构建不会被当成「已构建」。

### 4. parseConfig：两条正则就够

```go
var (
	titleRE = regexp.MustCompile(`(?m)\btitle\s*:\s*['"]([^'"]+)['"]`)
	themeRE = regexp.MustCompile(`(?m)\btheme\s*:\s*['"]([^'"]+)['"]`)
)
```

`(?m)` 多行模式让 `^`、`$` 不必使用，但保留它也无妨；`\b` 词边界是为了避免匹配到 `siteTitle:` 这类后缀相同的键。局限同样明显：如果配置里写的是 `title: site.name && site.name` 这种表达式，或者用双引号里嵌套单引号，就取不到值，退回目录名与 `default`。作为列表摘要这可以接受；真正编辑字段走的是 `manage.go` 的表达式识别。

### 5. countMarkdown

```go
func countMarkdown(root string) int {
	count := 0
	filepath.WalkDir(root, func(path string, d os.DirEntry, err error) error {
		if err != nil {
			return nil   // 单个目录不可读不影响其它目录的计数
		}
		if !d.IsDir() && strings.EqualFold(filepath.Ext(path), ".md") {
			count++
		}
		return nil
	})
	return count
}
```

`content/` 不存在时 WalkDir 的回调会被错误地调用一次，返回 `nil` 后被跳过，最终计数为 0。和后文 `manage.go` 的 `listContent` 不同，这里只看 `content/` 固定目录，不读 `config.contentDir`——首页数字只是概览，不必为此再读一遍配置文件。

## 几个容易忽略的细节

- **`Name` 与 `Title` 分开存**：目录名永远是稳定的（用于创建、路径拼接），标题可以随配置改；卡片主标题用 `Title`，找不到时两者相同。
- **没有排序**：`os.ReadDir` 返回按文件名排序的条目，所以站点列表顺序是确定的（按目录名），不是按修改时间。
- **`HasDist` 不校验是否最新**：改了内容没重新构建，标签依然显示「已构建」；判断「是否过期」需要比对文件 mtime 与 `dist` 时间，当前没做。
- **Windows 盘符与大小写**：`filepath.ToSlash` 把 `E:\my-work\x` 变成 `E:/my-work/x`，但不会改大小写；前端按字符串比较路径时，同一路径必须以同一种形式出现（都来自 `Site.Path` 或都为 `content/` 相对路径）。

## 相关阅读

- [源码注释 D07｜internal/app/server.go](/2026/12/17/src-desktop-app-server/)
- [源码注释 D09｜internal/app/manage.go](/2026/12/17/src-desktop-app-manage/)
- [源码注释 03｜lib/engine/config.js](/2026/12/17/src-lib-engine-config/)
