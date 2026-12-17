---
lang: zh-CN
translationKey: src-desktop-xfm-runner
title: 源码注释 D04｜internal/xfm/runner.go：把一次 CLI 调用装进 Result
date: 2026-12-17 19:40:00
description: 拆解 runner.go：stdout 与 stderr 合流进同一个 buffer、退出码如何从 *exec.ExitError 取出、各高层方法为什么有的传 dir 有的传空、StartDev 为什么把进程所有权交回调用方。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`runner.go` 建立在 `Launcher` 之上，对外只暴露两个概念：**`Result`（一次调用的完整记录）和 `Runtime`（拿着 Launcher 发号施令）**。所有页面上的「构建 / 清理 / 信息 / 新建 / 部署」最终都落到 `Runtime.Run`。

## 它依赖谁

```go
type Result struct {
	Args     []string
	Output   string        // 合并后的标准输出 + 标准错误
	ExitCode int
	Err      error
	Duration time.Duration // 计时只用于观察，UI 目前没展示
}

func (r Result) OK() bool { return r.Err == nil && r.ExitCode == 0 }
```

`OK()` 同时看 `Err` 和 `ExitCode`：理论上正常退出时两者总是一致，但显式写两个条件可以避免未来某处只填了一个字段时误判成功。

## 编写思路

1. **一次调用一个 `Result`**：上层不需要 `exec.Cmd`，也不用自己拼 exit code 和输出。`resultToResponse`（在 `server.go`）只消费这个结构。
2. **输出合流**：`cmd.Stdout = &buf`、`cmd.Stderr = &buf` 共用同一个 `bytes.Buffer`。xfmpress CLI 把进度、警告、错误都打印到 stderr 或 stdout（比如构建耗时在最后一行），合并后才能保持它们在终端里原本的顺序；拆成两个 buffer 再拼，日志会错位。
3. **不把命令行交出去**：`Runtime` 的每个方法只会生成固定的子命令，没有「任意参数」入口（`Deploy` 的 flags 也在 `deploy.go` 里用结构体白名单拼出来）。
4. **长驻进程特殊处理**：`StartDev` 不走 `Run`，只返回 `*exec.Cmd`，由调用方启动、持有并负责结束。

## 关键代码

### 1. Run：统一入口

```go
func (rt *Runtime) Run(ctx context.Context, dir string, args ...string) Result {
	started := time.Now()
	cmd := rt.Launcher.Command(ctx, args...)
	if dir != "" {
		cmd.Dir = dir
	}
	HideWindow(cmd)   // Windows 下不弹出黑框

	var buf bytes.Buffer
	cmd.Stdout = &buf
	cmd.Stderr = &buf
	err := cmd.Run()

	code := 0
	if err != nil {
		if exitErr, ok := err.(*exec.ExitError); ok {
			code = exitErr.ExitCode()   // CLI 自己以非 0 退出，拿到真实退出码
		} else {
			code = -1                   // 进程压根没起来（node 找不到等）
		}
	}
	return Result{
		Args:     args,
		Output:   strings.TrimRight(buf.String(), "\r\n"),
		ExitCode: code,
		Err:      err,
		Duration: time.Since(started),
	}
}
```

`TrimRight(..., "\r\n")` 去的是尾部换行，Windows 上输出是 `\r\n`，两边一起去掉，前端 `<pre>` 里才不会有难看的空白行。

### 2. 参数顺序：为什么 flags 在前、目录在后

```go
func (rt *Runtime) Build(ctx context.Context, dir string, flags ...string) Result {
	args := append([]string{"build"}, flags...)
	if dir != "" {
		args = append(args, dir)
	}
	return rt.Run(ctx, "", args...)
}
```

生成的命令是 `xfm build --flags... <dir>`。`dir` 放在最后，是因为它走的是 CLI 的「位置参数」通道，而选项解析对布尔和字符串的判断依赖后面有没有值；把选项放前面，`parseArgs` 看到 `--incremental <dir>` 时可能把目录误当成 `--incremental` 的值。

### 3. 两类工作目录

| 方法 | `cmd.Dir` | 原因 |
|---|---|---|
| `Build` / `Clean` / `Info` / `Deploy` | 空（继承桌面端进程的 cwd） | 目标目录作为位置参数显式传入 |
| `Create` | `parent`（工作区） | `xfm create <name>` 的目录由 cwd 决定，`name` 只是子目录名 |
| `New` | 站点根目录 | `xfm new` 要求当前目录就是站点 |
| `Version` | 空 | 不需要目录 |

这个差异很关键：桌面端自己的进程 cwd 可能是任意位置（从快捷方式启动时甚至是系统目录），所以尽量用参数传目录，只有 CLI 本身依赖 cwd 的两个命令才设置 `cmd.Dir`。

### 4. StartDev：所有权移交

```go
// StartDev 不等待进程结束，也不捕获输出：
// 调用方（Server）要拿 cmd 去管生命周期，把 stdout 接到 devProc.buf 里
func (rt *Runtime) StartDev(ctx context.Context, dir string, port string) (*exec.Cmd, error) {
	args := []string{"dev"}
	if dir != "" {
		args = append(args, dir)
	}
	if port != "" {
		args = append(args, "--port="+port)
	}
	cmd := rt.Launcher.Command(ctx, args...)
	HideWindow(cmd)
	return cmd, nil
}
```

`xfm dev` 是长驻进程，`Run` 会一直阻塞。这里把 `*exec.Cmd` 原样返回：`server.go` 的 `StartDev` 给它接上 `bytes.Buffer`、`Start()`，并在 goroutine 里 `Wait()` 以便进程意外退出时清理 `devs` 表。传入的 `ctx` 带 `cancel`，停止预览时先 cancel 再 `Process.Kill()`，双保险。

## 几个容易忽略的细节

- **`New` 的 `args` 拼接会多一个空参数吗**：不会。`if layout != ""` 和 `if title != ""` 各自判断，只有真正传了才 append；`xfm new` 不带参数时显示用法。
- **`Result.Args` 存的是传给 `xfm` 的参数，不含解释器前缀**：展示时更简洁；真正要复现命令时用 `Launcher.String()` 拼上。
- **没有超时**：超时控制由调用方给 `ctx`，`Runner` 自己不加 deadline。`Deploy` 给 6 分钟、`Build` 目前没有（走 `context.Background()`），大型站点构建久一点也不会被中途掐掉。
- **`HideWindow` 在 `Run` 和 `StartDev` 里都调用了**，但 `Version` 等间接调用也会经过 `Run`，不会有遗漏的窗口闪烁。

## 相关阅读

- [源码注释 D03｜internal/xfm/resolve.go](/2026/12/17/src-desktop-xfm-resolve/)
- [源码注释 D07｜internal/app/server.go](/2026/12/17/src-desktop-app-server/)
- [源码注释 D18｜lib/cli/deploy.js](/2026/12/17/src-lib-cli-deploy/)
