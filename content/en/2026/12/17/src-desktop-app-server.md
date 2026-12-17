---
lang: en
translationKey: src-desktop-app-server
title: Source notes D07 | internal/app/server.go: the control room of the desktop app
date: 2026-12-17 19:40:00
description: Reading server.go — what state the Server struct holds, why it has two mutexes (mu and envMu), how NewServer loads settings and resolves the CLI, the copy-then-unlock pattern in withRuntime, preview process lifecycle, the OpenURL whitelist, and how the same operations are also mounted as HTTP routes.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

At 643 lines, `internal/app/server.go` is the largest Go file in the desktop app. It plays three roles at once: **state container** (settings, CLI runtime, preview process table), **operation implementations** (create, build, clean, preview, open folder, open link) and **route table for the local HTTP server**. Almost every method in the Wails binding layer ends up in one of its functions.

## What it depends on

```go
type Server struct {
	mu           sync.Mutex
	settings     Settings      // workspace + CLI path hint
	runtime      *xfm.Runtime  // only set when resolution succeeded; nil means CLI not ready
	launcher     string        // the command line shown in the UI
	version      string        // output of xfm --version
	initErr      string        // why resolution failed, shown to the user
	devs         map[string]*devProc // site path → running preview
	settingsPath string        // settings.json under the user config directory

	envMu sync.Mutex
	env   EnvInfo              // startup check progress and result (see bootstrap.go)
}
```

The two mutexes are deliberate: `mu` guards settings and runtime, `envMu` guards the environment check. The check runs in a background goroutine for tens of seconds or even minutes, and the frontend keeps polling `GetState()` throughout; a shared lock would let one `npm install` freeze the whole interface.

## Design decisions

1. **One `Server` serves two frontends.** Wails bindings reach it through `app.go`; for debugging it can also be mounted as an HTTP server (`Server.Handler()`) and opened in an ordinary browser with the same `index.html`. That is why every method takes and returns JSON-serialisable types.
2. **Every operation returns `OpResult`**: `OK / Message / Output / Error / URL / File`. `failed(msg)` is the shortcut for error results, so every error carries a Chinese message.
3. **Copy the runtime, then unlock.** `withRuntime` copies `*xfm.Runtime` into a local variable under the lock and runs the command after unlocking. A build can take ten seconds; it must not hold the lock.
4. **Preview processes live in a map** keyed by site path, which naturally enforces "one preview per site"; stopping and shutdown share the same kill logic.
5. **HTTP routes are a thin shell.** Each handler only decodes JSON, calls a method and writes JSON back — no business logic.

## Key code

### 1. NewServer: three things at startup

```go
func NewServer() *Server {
	s := &Server{devs: map[string]*devProc{}}
	home, _ := os.UserConfigDir()                 // Windows: %AppData%, macOS: ~/Library/Application Support
	s.settingsPath = filepath.Join(home, "xfm-desktop", "settings.json")
	if raw, err := os.ReadFile(s.settingsPath); err == nil {
		_ = json.Unmarshal(raw, &s.settings)      // a corrupt file is treated as absent; startup continues
	}
	if s.settings.Workspace == "" {
		if cwd, err := os.Getwd(); err == nil {
			s.settings.Workspace = filepath.ToSlash(cwd)
		}
	}
	s.reconfigure()   // resolve the CLI
	s.Bootstrap()     // background check for Node / xfmpress
	return s
}
```

`reconfigure` feeds `s.settings.CliHint` and `s.settings.Workspace` into `Resolve`. It runs `xfm --version` synchronously (15-second timeout); if that produces nothing the version becomes `"unknown"`, but the runtime is still considered usable.

### 2. withRuntime: never run a child process under the lock

```go
func (s *Server) withRuntime(fn func(*xfm.Runtime) OpResult) OpResult {
	s.mu.Lock()
	runtimeRef, errText := s.runtime, s.initErr
	s.mu.Unlock()
	if runtimeRef == nil {
		return failed(errText)
	}
	return fn(runtimeRef)
}
```

This is the pattern most worth copying from this file: under the lock, only take the pointer and the error text; the actual `exec` happens outside. `ApplySettings` or `Bootstrap` can re-resolve the CLI and swap `s.runtime` at any moment without disturbing a command already in flight.

### 3. GetState: one snapshot feeds the whole home screen

```go
func (s *Server) GetState() StateResponse {
	s.mu.Lock()
	defer s.mu.Unlock()
	sites, err := Discover(s.settings.Workspace)   // rescan on every refresh
	st := StateResponse{
		Settings: s.settings,
		Sites:    sites,
		Version:  s.version,
		Launcher: s.launcher,
		Env:      s.envSnapshot(),                 // takes envMu itself
		Error:    s.initErr,
		Devs:     []DevInfo{},
	}
	...
	for _, dev := range s.devs {
		st.Devs = append(st.Devs, dev.snapshot())
	}
	return st
}
```

Each poll returns "site list + CLI status + environment check + running previews", so the frontend does not need four or five requests. `Discover` only scans the workspace and its immediate subdirectories, cheap enough that no cache is needed and filesystem changes appear immediately.

### 4. StartDev / StopDev: the life of one process

```go
ctx, cancel := context.WithCancel(context.Background())
cmd, err := s.runtime.StartDev(ctx, path, port)
...
dev := &devProc{Path: path, Port: port, URL: "http://127.0.0.1:" + port + "/", Started: time.Now(), cancel: cancel, cmd: cmd}
cmd.Stdout = &dev.buf
cmd.Stderr = &dev.buf
if err := cmd.Start(); err != nil {
	cancel()
	return failed("启动预览失败: " + err.Error())
}
s.devs[path] = dev
go func() {
	_ = cmd.Wait()
	s.mu.Lock()
	if s.devs[path] == dev {   // pointer comparison: StopDev may have removed it and a new process may have replaced it
		delete(s.devs, path)
	}
	s.mu.Unlock()
}()
```

The `if s.devs[path] == dev` pointer check is not redundant: if the user stops and immediately restarts, the map holds a new process, and the old process's `Wait` must not delete the new entry.

Port selection uses `freePort(4173)`, trying the `xfm dev` default and walking upward with `net.Listen` until a bind succeeds, giving up after 20 attempts. This is only a probe — the child binds the port tens of milliseconds later, so a race is theoretically possible, but on a single-machine desktop it is good enough.

### 5. OpenURL: platform differences and a whitelist

```go
func AllowedURL(url string) bool {
	if strings.HasPrefix(url, "http://127.0.0.1:") || strings.HasPrefix(url, "http://localhost:") {
		return true
	}
	return url == OfficialSite || strings.HasPrefix(url, OfficialSite+"/")
}

switch runtime.GOOS {
case "windows":
	cmd = exec.Command("rundll32", "url.dll,FileProtocolHandler", url)
case "darwin":
	cmd = exec.Command("open", url)
default:
	cmd = exec.Command("xdg-open", url)
}
```

Windows has no `open` command; `rundll32 url.dll,FileProtocolHandler` is the usual substitute. `AllowedURL` rejects `javascript:`, `file://` and arbitrary external sites, so injected WebView content cannot turn this into "launch any program".

### 6. NewContent: fishing the file path out of CLI output

```go
var createdFileRE = regexp.MustCompile(`已创建\s+([^\s]+\.md)`)

clean := ansiRE.ReplaceAllString(result.Output, "")   // strip colour codes first
if m := createdFileRE.FindStringSubmatch(clean); len(m) > 1 {
	rel := filepath.ToSlash(m[1])
	if _, err := os.Stat(filepath.Join(path, filepath.FromSlash(rel))); err == nil {
		result.File = rel    // confirm the file exists; the frontend opens it in the editor
	}
}
```

The `xfm` CLI prints coloured output on a terminal (`\x1b[...m`) and downgrades in a pipe, but ANSI is stripped before matching anyway as a belt-and-braces measure.

### 7. Handler: mounting methods over HTTP

```go
func (s *Server) Handler() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /api/state", func(w http.ResponseWriter, _ *http.Request) { writeJSON(w, s.GetState()) })
	mux.HandleFunc("POST /api/site/deploy", func(w http.ResponseWriter, r *http.Request) {
		var body struct {
			Path   string         `json:"path"`
			Deploy DeploySettings `json:"deploy"`
		}
		if err := decode(r, &body); err != nil {
			writeJSON(w, failed("请求格式错误: "+err.Error()))
			return
		}
		raw, _ := json.Marshal(body.Deploy)
		writeJSON(w, s.SaveDeploySettings(body.Path, string(raw)))
	})
	...
	mux.Handle("/", ui.Handler())   // fallback: serve the embedded frontend assets
	return mux
}

func decode(r *http.Request, target any) error {
	return json.NewDecoder(io.LimitReader(r.Body, 1<<20)).Decode(target)  // request body capped at 1 MiB
}
```

Patterns such as `"GET /api/state"` have been supported by `ServeMux` since Go 1.22. `decode` limits the body to 1 MiB with `io.LimitReader`, so nobody can push an enormous file into the editor endpoint through the local HTTP mode.

## Details that are easy to miss

- **Concurrency on `devProc.buf`.** The child's stdout is written by `os/exec`'s copy goroutine, and `snapshot()` only locks `devProc.mu` on the reading side; the writer is unlocked. `go test -race` may flag a data race; in practice the only effect is a possibly truncated log line, an accepted trade-off.
- **`Shutdown` does not call `cmd.Wait()`.** It cancels and kills directly; each `StartDev` goroutine still waits on the process, so no zombies are left behind.
- **`ApplySettings` overwrites the whole `Settings` struct.** Omitted fields become empty, so the frontend must submit both `workspace` and `cliHint` (which `app.js` does in the `settingsDialog` close handler).
- **`Build` splits `flags` with `strings.Fields`.** Multiple spaces and tabs work, quoted arguments containing spaces do not — this entry point is reserved for internal use, not user input.
- **Path separators in copies.** Outward-facing fields such as `Site.Path` and `ContentFile.Rel` always go through `filepath.ToSlash`, so the frontend only ever sees `/` paths and needs no platform conditionals for display or comparison.

## Further reading

- [Source notes D08 | internal/app/sites.go](/en/2026/12/17/src-desktop-app-sites/)
- [Source notes D12 | internal/app/bootstrap.go](/en/2026/12/17/src-desktop-app-bootstrap/)
- [Source notes D17 | frontend/app.js](/en/2026/12/17/src-desktop-frontend-js/)
