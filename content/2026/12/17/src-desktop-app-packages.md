---
lang: zh-CN
translationKey: src-desktop-app-packages
title: 源码注释 D10｜internal/app/packages.go：主题与插件的安装、识别和卸载
date: 2026-12-17 19:40:00
description: 拆解 packages.go：normalizePackage 怎样把 butterfly / rss 这样的短名补全成官方包名并拒绝非法输入、installedPackages 为何读 package.json 而不是 node_modules、runNpm 的超时与错误格式，以及卸载前为什么要先确认已安装。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`packages.go` 对应「站点管理 → 主题 / 插件」标签页。xfmpress 0.4.19 起主题和插件都以独立 npm 包分发（`xfmpress-theme-*`、`xfm-plugin-*`），所以这里的实现思路很直接：**短名补全成包名 → 在站点目录里跑 npm → 从 `package.json` 读回已装清单**。

## 它依赖谁

```go
// 官方包名格式：可选 scope（@org/），前缀必须是 xfmpress-theme- 或 xfm-plugin-，后面跟小写字母数字
var packageRE = regexp.MustCompile(`^(@[a-z0-9][a-z0-9._-]*/)?(xfmpress-theme|xfm-plugin)-[a-z0-9][a-z0-9._-]*$`)

func normalizePackage(kind, name string) (string, error) {
	name = strings.TrimSpace(name)
	if name == "" {
		return "", fmt.Errorf("请填写包名或短名")
	}
	if packageRE.MatchString(name) {
		return name, nil   // 已经是完整官方包名
	}
	if strings.HasPrefix(name, "@") {
		return "", fmt.Errorf("不支持的包名：%s（仅支持 xfmpress-theme-* / xfm-plugin-*）", name)
	}
	if strings.ContainsAny(name, `/\\:@ `) || strings.Contains(name, "..") {
		return "", fmt.Errorf("包名不合法：%s", name)
	}
	prefix := "xfmpress-theme-"
	if kind == "plugin" {
		prefix = "xfm-plugin-"
	} else if kind != "theme" {
		return "", fmt.Errorf("未知类型：%s", kind)
	}
	if strings.HasPrefix(name, "xfmpress-theme-") || strings.HasPrefix(name, "xfm-plugin-") {
		// Full package name wins over the selected kind.
	} else {
		name = prefix + name
	}
	if !packageRE.MatchString(name) {
		return "", fmt.Errorf("包名不合法：%s", name)
	}
	return name, nil
}
```

## 编写思路

1. **包名必须收敛到官方两种前缀**：界面只允许装 xfmpress 自己的主题和插件，不做任意 npm 包的通用安装器（那会变成「在站点里执行任意包脚本」的入口）。正则同时限定了字符集，小写字母、数字、`._-` 之外一律拒绝。
2. **类型参数只是提示**：用户在下拉里选了「插件」但输入 `xfmpress-theme-anziyu`，按完整包名走，不会强行加前缀变成 `xfm-plugin-xfmpress-theme-anziyu`。
3. **已装清单读 `package.json`**：不扫 `node_modules`。理由是 `package.json` 是 npm 自己的事实来源，读一次 JSON 就能同时拿到 `dependencies` 和 `devDependencies`，也不受扁平化/嵌套安装布局影响。
4. **每次 npm 操作都带 3 分钟超时**：网络差时 npm 可能挂很久，不能让界面按钮永远转圈。

## 关键代码

### 1. 输入规整的三条拒绝线

```go
if packageRE.MatchString(name) {
	return name, nil
}
if strings.HasPrefix(name, "@") {
	return "", fmt.Errorf("不支持的包名：%s（仅支持 xfmpress-theme-* / xfm-plugin-*）", name)
}
if strings.ContainsAny(name, `/\\:@ `) || strings.Contains(name, "..") {
	return "", fmt.Errorf("包名不合法：%s", name)
}
```

顺序很重要：带 scope 的合法官方包（如 `@someone/xfm-plugin-foo`，虽然当前官方没有 scope 包，正则预留了）先被第一条接受；剩下的以 `@` 开头的直接拒绝，而不是尝试当短名拼接。`..` 与 `/`、`\` 的检查防的是把路径片段塞进包名参数；空格与 `@`、`:` 则防止 `npm install` 被附加额外参数或改变 registry 语义。

### 2. installedPackages：从依赖表里筛

```go
func installedPackages(root string) ([]string, []string) {
	themes, plugins := []string{}, []string{}
	raw, err := os.ReadFile(filepath.Join(root, "package.json"))
	...
	seen := map[string]bool{}
	names := make([]string, 0, len(pkg.Dependencies)+len(pkg.DevDependencies))
	for name := range pkg.Dependencies {
		names = append(names, name)
	}
	for name := range pkg.DevDependencies {
		names = append(names, name)
	}
	sort.Strings(names)
	for _, name := range names {
		if seen[name] || !packageRE.MatchString(name) {
			continue
		}
		seen[name] = true
		if strings.Contains(name, "xfmpress-theme-") {
			themes = append(themes, name)
		} else {
			plugins = append(plugins, name)
		}
	}
	return themes, plugins
}
```

没有 `package.json`、JSON 解析失败都返回两个空切片而不是 nil，前端 `detail.themes || []` 拿到的永远是数组。分类依据是名字里是否含 `xfmpress-theme-`，与 xfmpress 引擎解析主题包的规则一致。

### 3. runNpm：一次受控的 npm 调用

```go
func runNpm(root string, args ...string) OpResult {
	if !HasConfig(root) {
		return failed("不是有效的 xfmpress 站点")
	}
	npm, err := npmExecutable()          // PATH → npm.cmd → 常见安装目录
	if err != nil {
		return failed(err.Error())
	}
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Minute)
	defer cancel()
	cmd, err := npmCommand(ctx, npm, args)   // Windows 的 .cmd 特殊处理在这个函数里
	...
	cmd.Dir = root
	xfm.HideWindow(cmd)
	out, err := cmd.CombinedOutput()
	text := strings.TrimSpace(string(out))
	if ctx.Err() == context.DeadlineExceeded {
		return failed("npm 超时（3 分钟）")
	}
	if err != nil {
		if text == "" {
			text = err.Error()
		}
		return OpResult{Output: text, Error: "npm 执行失败"}
	}
	return OpResult{OK: true, Output: text}
}
```

注意错误分支同时填了 `Output` 和 `Error`：前端 `manageLog` 会把 npm 的完整输出来出来，`Error` 只作为一行标题级的提示。`ctx.Err()` 放在 `err != nil` 之前判断，是因为超时被杀时 `err` 是 `signal: killed`，直接看 `err` 会显示一条难以理解的报错。

### 4. InstallPackage 与 UninstallPackage

```go
func (s *Server) InstallPackage(path, kind, name string, dev bool) OpResult {
	pkg, err := normalizePackage(kind, name)
	if err != nil {
		return failed(err.Error())
	}
	args := []string{"install", "--no-audit", "--no-fund"}
	if dev {
		args = append(args, "--save-dev")   // 前端默认勾选开发依赖
	}
	args = append(args, pkg)
	result := runNpm(path, args...)
	if result.OK {
		result.Message = "已安装 " + pkg
	}
	return result
}

func (s *Server) UninstallPackage(path, name string) OpResult {
	pkg, err := normalizePackage("plugin", name)   // kind 传 plugin 只为走前缀校验，完整包名不会被改
	if err != nil {
		return failed(err.Error())
	}
	themes, plugins := installedPackages(path)
	if !contains(append(themes, plugins...), pkg) {
		return failed("该站点未安装 " + pkg)
	}
	result := runNpm(path, "uninstall", "--no-audit", "--no-fund", pkg)
	if result.OK {
		result.Message = "已卸载 " + pkg
	}
	return result
}
```

卸载前先对照 `installedPackages`：如果用户误输入一个未安装的官方包名，会在调用 npm 之前就被拒绝，既不浪费时间，也不会让 npm 去请求不存在的包。`normalizePackage("plugin", name)` 这里的 `kind` 参数实际只影响短名补全，而卸载入口拿到的都是完整包名，所以传什么都不会补错。

## 几个容易忽略的细节

- **`npmExecutable()` 与 `xfm.FindNpm` 有重复**：后者优先用 `node + npm-cli.js`，前者先查 PATH 再查硬编码目录。这使得「刚装完 Node、PATH 未刷新」时，全局安装走的是 `toolchain.go` 的路径，而站点内安装可能仍找不到 npm——这是一个已知不一致，若要统一可以让 `npmExecutable` 改调 `xfm.FindNpm` 并拼 `Npm.Command`。
- **`--save-dev` 是默认值**：前端 `#pkgDev` 默认勾选，主题插件会进 `devDependencies`，和官方仓库示例一致；不勾选时它们进 `dependencies`（站点运行时并不需要，构建期才用）。
- **安装后不会自动切换主题**：装完只是出现在「已安装主题」列表，用户需要再点一次「启用」，此时前端调 `SaveSiteFields({theme: 短名})` 写入配置。
- **`packageRE` 只接受小写**：`Butterfly` 会被拒绝而不是被转成小写；前端占位符提示了短名写法（`butterfly / rss`），算是把规范化留给用户的取舍。

## 相关阅读

- [源码注释 D13｜internal/app/npm_windows.go](/2026/12/17/src-desktop-app-npm/)
- [源码注释 D09｜internal/app/manage.go](/2026/12/17/src-desktop-app-manage/)
- [源码注释 11｜lib/engine/theme.js](/2026/12/17/src-lib-engine-theme/)
