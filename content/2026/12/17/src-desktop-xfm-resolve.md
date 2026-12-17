---
lang: zh-CN
translationKey: src-desktop-xfm-resolve
title: 源码注释 D03｜internal/xfm/resolve.go：去哪里找 xfmpress 命令行
date: 2026-12-17 19:40:00
description: 拆解 resolve.go 的 Launcher 抽象与五级查找顺序：手动路径、站点 bin、node_modules、PATH 中的 xfm、npm 全局目录；以及 launcherFor 如何按扩展名决定「node 跑脚本」还是「直接执行」。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`internal/xfm` 包是桌面端和 xfmpress 引擎之间的适配层。`resolve.go` 负责第一件事：**决定用哪个可执行文件、带什么前缀参数去调用 xfmpress**。解析结果是一个 `Launcher`，后面所有命令都从它派生。

## 它依赖谁

```go
// Launcher 把「怎么调」和「调的是什么」分开：
// 可能是 `node /path/to/bin/xfm.js`，也可能是 PATH 里的原生 xfm 二进制
type Launcher struct {
	Exe    string   // node 可执行文件，或者 xfm 二进制本身
	Prefix []string // 前置参数，例如 bin/xfm.js 的路径
	Origin string   // 人类可读的所在位置，显示在 UI 和报错里
}

func (l Launcher) String() string {
	return strings.Join(append([]string{l.Exe}, l.Prefix...), " ")
}

func (l Launcher) Command(ctx context.Context, args ...string) *exec.Cmd {
	all := make([]string, 0, len(l.Prefix)+len(args))
	all = append(all, l.Prefix...)
	all = append(all, args...)
	return exec.CommandContext(ctx, l.Exe, all...)
}
```

把「解释器 + 脚本」拍平成 `Exe + Prefix` 的好处是：上层不需要知道当前用的是 npm 全局安装的 JS 脚本，还是某个平台的原生二进制，`Command(ctx, "build", dir)` 一种写法吃遍。

## 编写思路

`Resolve(hint, roots...)` 的查找顺序按「越具体越优先」排列：

1. **用户手动填的 `cliHint`**：设置里指定的 `bin/xfm.js`、目录或可执行文件。
2. **`roots` 里逐个探测**：每个 root 下找 `bin/xfm.js`（源码仓库）和 `node_modules/xfmpress/bin/xfm.js`（项目本地依赖）。
3. **PATH 里的 `xfm`**：`exec.LookPath("xfm")`，兼容 npm 全局安装后生成的命令垫片。
4. **npm 全局目录**：先问 `npm root -g`，再猜 node 同级的 `node_modules`。
5. 全找不到时，把「试过的每个路径」原样列进错误信息。

第 4 步的两个来源各有用处：`npm root -g` 依赖 npm 在 PATH 里且能跑起来（8 秒超时）；`globalNodeModules()` 只靠 node 二进制的路径猜目录，**不需要启动 npm**，对应「刚装完 Node、PATH 还没刷新，但 `npm install -g` 已经把包放进去了」的场景。

## 关键代码

### 1. 候选路径的收集与逐个验证

```go
var candidates []string
if hint != "" {
	candidates = append(candidates, hint)
}
for _, root := range roots {
	if root == "" {
		continue
	}
	candidates = append(candidates,
		filepath.Join(root, "bin", "xfm.js"),
		filepath.Join(root, "node_modules", "xfmpress", "bin", "xfm.js"),
	)
}

var tried []string
for _, candidate := range candidates {
	abs, err := filepath.Abs(candidate)
	if err != nil {
		abs = candidate
	}
	tried = append(tried, abs)   // 无论成败都记下，失败时给用户看
	if launcher, ok := launcherFor(abs); ok {
		return launcher, nil
	}
}
```

`tried` 是这份代码里最实用的细节：报错时用户看到的不是「找不到」，而是「我找过这 7 个地方」，通常一眼就能发现是 `cliHint` 指错了目录。

### 2. launcherFor：按扩展名分派

```go
func launcherFor(path string) (Launcher, bool) {
	info, err := os.Stat(path)
	if err != nil || info.IsDir() {
		return Launcher{}, false
	}
	switch strings.ToLower(filepath.Ext(path)) {
	case ".js", ".mjs", ".cjs":
		node, err := FindNode()
		if err != nil {
			return Launcher{}, false   // 有脚本没 node，等于不能用
		}
		return Launcher{Exe: node, Prefix: []string{path}, Origin: filepath.Dir(path)}, true
	case ".exe", ".cmd", ".bat":
		return Launcher{Exe: path, Origin: filepath.Dir(path)}, true
	}
	return Launcher{}, false
}
```

注意 `cliHint` 可以直接指向一个目录：如果传入目录，`os.Stat` 返回 `IsDir`，这里直接判否；但实践中用户更常填的是 `bin/xfm.js` 本身，因为设置弹窗的占位符就是这么写的。

### 3. 全局目录：两条路

```go
// npm root -g 可能不可用（PATH 过期、npm 不在 PATH），
// 所以再探测 node 二进制旁边的 node_modules —— 刚执行完 npm i -g 的包就落在那里
seen := map[string]bool{}
for _, dir := range []string{npmGlobalRoot(), globalNodeModules()} {
	if dir == "" || seen[dir] {
		continue
	}
	seen[dir] = true
	cli := filepath.Join(dir, "xfmpress", "bin", "xfm.js")
	tried = append(tried, cli)
	if launcher, ok := launcherFor(cli); ok {
		return launcher, nil
	}
}
```

```go
func globalNodeModules() string {
	node, err := FindNode()
	if err != nil || node == "" {
		return ""
	}
	dir := filepath.Dir(node)
	if runtime.GOOS == "windows" {
		return filepath.Join(dir, "node_modules")                    // Windows: C:\Program Files\nodejs\node_modules
	}
	return filepath.Clean(filepath.Join(dir, "..", "lib", "node_modules")) // Unix: /usr/local/lib/node_modules
}
```

`seen` 去重是必要的：当 `npm root -g` 正常工作时，它和 `globalNodeModules()` 往往返回同一个目录，不去重就白做一次 `os.Stat`。

### 4. 失败信息

```go
return Launcher{}, fmt.Errorf(
	"找不到 xfmpress 命令行。已尝试：\n  %s\n\n请安装：npm i -g xfmpress，或在设置里指定 bin/xfm.js 路径",
	strings.Join(tried, "\n  "),
)
```

## 几个容易忽略的细节

- **`npmGlobalRoot()` 用的是 `FindNpm("")` 而不是直接 `exec.LookPath("npm")`**：前者会优先找 node 同级的 `npm-cli.js`，在 npm 不在 PATH 的新装环境里也能跑。
- **`findNode()` 是小写私有函数，只是 `FindNode()` 的别名**，注释写着「kept for tests and callers inside this package」——早期版本它才是实现，后来抽到 `toolchain.go` 时保留了这层壳，避免测试大面积改签名。
- **`Resolve` 不会因为 `cliHint` 失效而立刻报错**：hint 只是第一个候选，找不到会继续往下走。这很宽容，但也意味着填错路径时用户看到的是「自动检测成功」而不是「你填的路径无效」，排错时要留意。
- **`Origin` 字段目前只用于 `Launcher.String()` 展示**，但它预留了「这个 launcher 来自哪里」的语义，未来要在 UI 上区分「手动指定 / PATH / npm 全局」时不用改结构。

## 相关阅读

- [源码注释 D04｜internal/xfm/runner.go](/2026/12/17/src-desktop-xfm-runner/)
- [源码注释 D05｜internal/xfm/toolchain.go](/2026/12/17/src-desktop-xfm-toolchain/)
- [XFM Desktop 桌面端教程](/2026/12/17/xfmpress-desktop/)
