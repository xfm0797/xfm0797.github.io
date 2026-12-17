---
lang: en
translationKey: src-desktop-app-sites
title: Source notes D08 | internal/app/sites.go: discovering sites in the workspace
date: 2026-12-17 19:40:00
description: Reading sites.go — how HasConfig recognises four config files plus the xfm field in package.json, why Discover scans only one level and skips dot directories and node_modules, how Inspect pulls title and theme with two regexes, and how post counts and last-build time are computed.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`sites.go` does one job: **recognise a directory as an xfmpress site and build the summary shown on the home page card**. It never reads the full config object or calls the CLI — it runs on every home refresh, so it has to stay light.

## What it depends on

```go
type Site struct {
	Path      string `json:"path"`
	Name      string `json:"name"`      // directory name
	Title     string `json:"title"`     // title from config, defaults to the directory name
	Theme     string `json:"theme"`     // theme from config, defaults to "default"
	Config    string `json:"config"`    // matched config file, e.g. xfm.config.mjs
	Posts     int    `json:"posts"`     // number of .md files under content/
	HasDist   bool   `json:"hasDist"`   // whether dist/index.html exists
	LastBuild string `json:"lastBuild"` // mtime of dist/index.html (RFC3339)
}

var configFiles = []string{"xfm.config.mjs", "xfm.config.js", "xfm.config.cjs", "xfm.config.json"}
```

## Design decisions

1. **Recognition matches the engine.** Four files — `xfm.config.mjs / .js / .cjs / .json` — plus an `xfm` field in `package.json` (which covers the templates produced by `xfm create`). The order of the slice is the priority.
2. **Scan one level only.** The workspace itself plus immediate subdirectories, no recursion. A site is normally a folder directly under the workspace; recursing would waste many `stat` calls inside `node_modules` and `dist` and could pick up nested sites in example projects.
3. **Skip obviously irrelevant directories.** Names starting with `.` (`.git`, `.xfm`, `.vscode`), `node_modules` and `dist`.
4. **Do not parse JS.** Title and theme come from regex matches instead of `import()`-ing the config: the home page does not need to execute user code, and skipping that keeps it fast.

## Key code

### 1. HasConfig: files first, then package.json

```go
func HasConfig(dir string) bool {
	for _, name := range configFiles {
		if _, err := os.Stat(filepath.Join(dir, name)); err == nil {
			return true
		}
	}
	var pkg struct {
		XFM json.RawMessage `json:"xfm"`   // RawMessage: we only care whether it exists and is non-empty
	}
	raw, err := os.ReadFile(filepath.Join(dir, "package.json"))
	if err != nil || json.Unmarshal(raw, &pkg) != nil {
		return false
	}
	return len(pkg.XFM) > 0
}
```

`len(pkg.XFM) > 0` instead of `string(pkg.XFM) != ""`: if `xfm` is `null`, `RawMessage` holds the four bytes `null` and would be treated as present, which is why `Inspect` later double-checks by unmarshalling into `map[string]any`.

### 2. Discover: the workspace plus one level

```go
func Discover(root string) ([]Site, error) {
	sites := []Site{}
	if root == "" {
		return sites, nil
	}
	if info, err := os.Stat(root); err != nil || !info.IsDir() {
		return sites, nil   // a missing workspace is not an error; return an empty list
	}
	if site, ok := Inspect(root); ok {
		sites = append(sites, site)   // the workspace itself can also be a site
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

A wrong workspace path yields an empty list rather than an error and the home page shows the "no sites yet" guidance; only a genuine `os.ReadDir` failure (permissions) propagates to the caller.

### 3. Inspect: where each field comes from

```go
func Inspect(dir string) (Site, bool) {
	if !HasConfig(dir) {
		return Site{}, false
	}
	site := Site{
		Path:  filepath.ToSlash(dir),   // forward slashes outward so Windows paths display directly in the frontend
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
	if site.Config == "" {   // only package.json carries xfm config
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

Note that "has been built" checks for `dist/index.html` rather than the `dist/` directory — an empty folder or a half-finished build containing only assets is not reported as built.

### 4. parseConfig: two regexes are enough

```go
var (
	titleRE = regexp.MustCompile(`(?m)\btitle\s*:\s*['"]([^'"]+)['"]`)
	themeRE = regexp.MustCompile(`(?m)\btheme\s*:\s*['"]([^'"]+)['"]`)
)
```

The `(?m)` flag lets `^` and `$` work per line (unused here but harmless); the `\b` word boundary avoids matching keys with the same suffix such as `siteTitle:`. The limits are obvious: an expression like `title: site.name && site.name`, or nested quotes, will not match and the summary falls back to the directory name and `default`. That is acceptable for a list summary; real field editing uses the expression detection in `manage.go`.

### 5. countMarkdown

```go
func countMarkdown(root string) int {
	count := 0
	filepath.WalkDir(root, func(path string, d os.DirEntry, err error) error {
		if err != nil {
			return nil   // one unreadable directory does not stop counting the rest
		}
		if !d.IsDir() && strings.EqualFold(filepath.Ext(path), ".md") {
			count++
		}
		return nil
	})
	return count
}
```

When `content/` does not exist, WalkDir invokes the callback once with an error, which returns `nil` and is skipped, leaving a count of 0. Unlike `listContent` in `manage.go`, this looks only at the fixed `content/` directory and ignores `config.contentDir` — the home number is an overview and does not justify reading the config file again.

## Details that are easy to miss

- **`Name` and `Title` are stored separately.** The directory name is stable (used for creation and path joining) while the title changes with config; the card headline uses `Title` and the two are equal when no title is found.
- **No sorting.** `os.ReadDir` returns entries sorted by filename, so the site list order is deterministic (by directory name), not by modification time.
- **`HasDist` does not check freshness.** Editing content without rebuilding still shows "built"; detecting staleness would require comparing file mtimes against `dist`, which is not done today.
- **Drive letters and case on Windows.** `filepath.ToSlash` turns `E:\my-work\x` into `E:/my-work/x` without changing case; when the frontend compares paths as strings, the same path must always appear in the same form (always from `Site.Path`, or always as a `content/`-relative path).

## Further reading

- [Source notes D07 | internal/app/server.go](/en/2026/12/17/src-desktop-app-server/)
- [Source notes D09 | internal/app/manage.go](/en/2026/12/17/src-desktop-app-manage/)
- [Source notes 03 | lib/engine/config.js](/en/2026/12/17/src-lib-engine-config/)
