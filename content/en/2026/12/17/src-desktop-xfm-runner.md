---
lang: en
translationKey: src-desktop-xfm-runner
title: Source notes D04 | internal/xfm/runner.go: wrapping one CLI call in a Result
date: 2026-12-17 19:40:00
description: Reading runner.go — merging stdout and stderr into one buffer, extracting the exit code from *exec.ExitError, why some high-level methods pass dir and others do not, and why StartDev hands process ownership back to the caller.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`runner.go` sits on top of `Launcher` and exposes just two ideas: **`Result` (a full record of one invocation) and `Runtime` (the thing that holds a Launcher and issues commands)**. Every "build / clean / info / new / deploy" button in the UI ends up in `Runtime.Run`.

## What it depends on

```go
type Result struct {
	Args     []string
	Output   string        // merged stdout + stderr
	ExitCode int
	Err      error
	Duration time.Duration // timing is observational; the UI does not show it yet
}

func (r Result) OK() bool { return r.Err == nil && r.ExitCode == 0 }
```

`OK()` checks both `Err` and `ExitCode`. In practice they agree on a clean exit, but writing both guards against a future caller that fills only one field and gets a false success.

## Design decisions

1. **One call, one `Result`.** Upper layers never touch `exec.Cmd` or assemble exit codes and output themselves. `resultToResponse` (in `server.go`) only consumes this struct.
2. **Merged output.** `cmd.Stdout = &buf` and `cmd.Stderr = &buf` share one `bytes.Buffer`. The xfmpress CLI writes progress, warnings and errors across stderr and stdout (the build timing line, for instance), and only a shared buffer preserves their original order; two buffers concatenated afterwards would scramble the log.
3. **No arbitrary command line.** Each `Runtime` method produces a fixed subcommand; there is no "raw args" entry point (`Deploy` flags are assembled from a struct whitelist in `deploy.go`).
4. **Long-running processes are special.** `StartDev` bypasses `Run` and returns `*exec.Cmd`; the caller starts it, owns it and stops it.

## Key code

### 1. Run: the single entry point

```go
func (rt *Runtime) Run(ctx context.Context, dir string, args ...string) Result {
	started := time.Now()
	cmd := rt.Launcher.Command(ctx, args...)
	if dir != "" {
		cmd.Dir = dir
	}
	HideWindow(cmd)   // no console flash on Windows

	var buf bytes.Buffer
	cmd.Stdout = &buf
	cmd.Stderr = &buf
	err := cmd.Run()

	code := 0
	if err != nil {
		if exitErr, ok := err.(*exec.ExitError); ok {
			code = exitErr.ExitCode()   // the CLI exited non-zero: take its real code
		} else {
			code = -1                   // the process never started (node missing, etc.)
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

`TrimRight(..., "\r\n")` strips trailing newlines; on Windows output ends in `\r\n`, and removing both keeps the frontend `<pre>` free of an ugly blank line.

### 2. Argument order: flags first, directory last

```go
func (rt *Runtime) Build(ctx context.Context, dir string, flags ...string) Result {
	args := append([]string{"build"}, flags...)
	if dir != "" {
		args = append(args, dir)
	}
	return rt.Run(ctx, "", args...)
}
```

The resulting command is `xfm build --flags... <dir>`. `dir` goes last because it travels through the CLI's positional channel, while option parsing decides between boolean and string values by looking at what follows; with options first, `parseArgs` seeing `--incremental <dir>` could mistake the directory for the value of `--incremental`.

### 3. Two kinds of working directory

| Method | `cmd.Dir` | Reason |
|---|---|---|
| `Build` / `Clean` / `Info` / `Deploy` | empty (inherit the desktop process cwd) | the target directory is passed explicitly as a positional argument |
| `Create` | `parent` (workspace) | `xfm create <name>` derives the location from cwd; `name` is only the subdirectory |
| `New` | site root | `xfm new` insists the cwd is the site |
| `Version` | empty | no directory needed |

The distinction matters: the desktop process cwd can be anywhere (a shortcut launched from the system directory, say), so directories are passed as arguments wherever possible; only the two commands that genuinely depend on cwd set `cmd.Dir`.

### 4. StartDev: transferring ownership

```go
// StartDev neither waits nor captures output: the caller (Server) needs the
// cmd to manage its lifecycle and wires stdout into devProc.buf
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

`xfm dev` is a long-running process and `Run` would block forever. Returning `*exec.Cmd` lets `StartDev` in `server.go` attach a `bytes.Buffer`, call `Start()`, and `Wait()` in a goroutine so the `devs` map is cleaned up if the process dies unexpectedly. The passed `ctx` carries `cancel`; stopping a preview cancels it and then calls `Process.Kill()` as a belt-and-braces measure.

## Details that are easy to miss

- **Does `New` ever append an empty argument?** No. `if layout != ""` and `if title != ""` each guard their append, so `xfm new` with no arguments prints usage.
- **`Result.Args` holds only the arguments passed to `xfm`, without the interpreter prefix**, which reads better in the UI; to reconstruct the real command, combine it with `Launcher.String()`.
- **There is no built-in timeout.** Callers supply a `ctx` with a deadline; `Runner` adds none. `Deploy` uses 6 minutes, `Build` currently uses `context.Background()`, so a large site is never cut off mid-build.
- **`HideWindow` is called in both `Run` and `StartDev`**, and indirect calls like `Version` go through `Run`, so no console window slips through.

## Further reading

- [Source notes D03 | internal/xfm/resolve.go](/en/2026/12/17/src-desktop-xfm-resolve/)
- [Source notes D07 | internal/app/server.go](/en/2026/12/17/src-desktop-app-server/)
- [Source notes D18 | lib/cli/deploy.js](/en/2026/12/17/src-lib-cli-deploy/)
