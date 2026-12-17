---
lang: en
translationKey: src-desktop-app-bootstrap
title: Source notes D12 | internal/app/bootstrap.go: installing Node.js and xfmpress automatically at startup
date: 2026-12-17 19:40:00
description: Reading bootstrap.go — how the EnvInfo state machine drives the home banner, how the background goroutine finds Node and then the CLI, the three install routes (winget / choco / brew), why MinCLIVersion 0.4.19 is a hard floor, and why reconfigure is needed after installing.
category: code-notes
tags: [xfm desktop, source, code-notes]
series: xfm desktop source notes
---

`bootstrap.go` is new in v1.1.0 and completes the "install nothing, double-click and go" story. `NewServer()` starts it at launch and a background goroutine does the rest: **find Node.js → install if missing → find the xfmpress CLI → `npm install -g` if missing or too old → re-resolve the CLI → publish state in `EnvInfo` for the frontend to poll**.

## What it depends on

```go
// MinCLIVersion is the oldest xfmpress CLI the desktop app is built against.
// `xfm deploy` and npm-packaged themes landed in 0.4.19.
const MinCLIVersion = "0.4.19"

// EnvInfo reports the Node.js / xfmpress toolchain state shown in the UI.
type EnvInfo struct {
	Ready       bool     `json:"ready"`       // check finished and CLI usable
	Busy        bool     `json:"busy"`        // checking / installing
	Message     string   `json:"message"`     // one line for the current step (latest log line)
	Warning     string   `json:"warning,omitempty"`
	Node        string   `json:"node"`
	NodeVersion string   `json:"nodeVersion"`
	CLI         string   `json:"cli"`         // resolved launch command
	CLIVersion  string   `json:"cliVersion"`
	Log         []string `json:"log"`         // at most 40 lines, for troubleshooting
	Error       string   `json:"error"`
}
```

## Design decisions

1. **Never block the window.** `Bootstrap()` sets `Busy=true` and returns immediately; the check runs in a goroutine. Seeing `busy`, the frontend polls `/api/state` every 900ms and shows `env.message` live in the banner.
2. **Node first, CLI second.** xfmpress is a Node program; without node even `npm install -g` cannot run. So the order cannot be reversed, and a failed Node install ends with `envFail` without trying the CLI.
3. **Install through system package managers.** Windows prefers `winget install --id OpenJS.NodeJS.LTS -e --silent`, falling back to `choco install nodejs-lts -y`; macOS uses Homebrew; Linux has no single package manager policy, so it asks the user to install manually.
4. **Re-resolve after installing.** A freshly installed node / npm is not necessarily on the current process's PATH yet; after installing, `bootstrap` calls `s.reconfigure()` so `resolve.go` can pick the package up via the "node_modules next to node" route.
5. **Old versions warn instead of blocking.** Below 0.4.19 it attempts an upgrade; if the CLI is still too old afterwards (for example a custom `bin/xfm.js` hint takes precedence over the global package), the app stays usable but records a `Warning` telling the user to clear the setting.

## Key code

### 1. Bootstrap: just sets things in motion

```go
func (s *Server) Bootstrap() {
	s.envMu.Lock()
	if s.env.Busy {
		s.envMu.Unlock()
		return   // prevents duplicate runs (startup + the user's "check again")
	}
	s.env = EnvInfo{Busy: true, Message: "正在检测 Node.js 与 xfmpress…"}
	s.envMu.Unlock()
	go s.bootstrap()
}
```

The whole `s.env` is replaced, clearing the previous error and log; `RepairEnv()` simply calls `Bootstrap()` and returns "正在重新检测运行环境".

### 2. Writing logs and state

```go
func (s *Server) envLogf(format string, args ...any) {
	line := fmt.Sprintf(format, args...)
	s.envMu.Lock()
	s.env.Log = append(s.env.Log, line)
	if len(s.env.Log) > 40 {
		s.env.Log = s.env.Log[len(s.env.Log)-40:]   // keep only the last 40 lines
	}
	s.env.Message = line
	s.envMu.Unlock()
}

func (s *Server) envFail(err error) {
	message := err.Error()
	s.envMu.Lock()
	s.env.Busy = false
	s.env.Ready = false
	s.env.Error = message
	s.env.Message = message
	s.envMu.Unlock()
}
```

Capping `Log` at 40 lines keeps the polling response small; `Message` always equals the latest line, and the frontend displays just that plus any error.

### 3. The main bootstrap flow

```go
func (s *Server) bootstrap() {
	s.envLogf("检查 Node.js 与 xfmpress 运行环境")
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()

	// 1. Node.js
	node, err := xfm.FindNode()
	if err != nil {
		s.envLogf("未检测到 Node.js，尝试自动安装 Node.js LTS…")
		if err := installNode(ctx, func(msg string) { s.envLogf("%s", msg) }); err != nil {
			s.envFail(err)
			return
		}
		node, err = xfm.FindNode()
		if err != nil {
			s.envFail(fmt.Errorf("Node.js 安装后仍未找到，请手动安装 Node.js 18+ 后重启软件"))
			return
		}
	}
	nodeVersion := xfm.NodeVersion(ctx, node)
	warning := ""
	if major, ok := xfm.ParseVersion(nodeVersion); ok && major[0] < 18 {
		warning = fmt.Sprintf("当前 Node.js %s 低于 18，xfmpress 可能无法运行，建议升级 Node.js LTS", nodeVersion)
	}
	...
	// 2. xfmpress CLI
	s.mu.Lock()
	cliReady := s.runtime != nil
	cliVersion := s.version
	s.mu.Unlock()

	upgrade := false
	if !cliReady {
		s.envLogf("未检测到 xfmpress 命令行，执行 npm install -g xfmpress…")
	} else if !xfm.VersionAtLeast(cliVersion, MinCLIVersion) {
		upgrade = true
		s.envLogf("xfmpress %s 低于桌面端所需的 %s，执行 npm install -g xfmpress 升级…", cliVersion, MinCLIVersion)
	}
	if !cliReady || upgrade {
		if err := xfm.InstallCLI(ctx, node, func(msg string) { s.envLogf("%s", msg) }); err != nil {
			s.envFail(err)
			return
		}
		s.mu.Lock()
		s.reconfigure()   // re-resolve so a freshly installed CLI is picked up
		cliReady = s.runtime != nil
		cliVersion = s.version
		initErr := s.initErr
		s.mu.Unlock()
		...
	}
	...
}
```

The 15-minute overall timeout covers "downloading and installing Node (several minutes) + npm installing xfmpress"; `installNode` and `InstallCLI` share the same `ctx`, so any stuck step is cancelled.

### 4. installNode: three platforms, three strategies

```go
func installNode(ctx context.Context, log func(string)) error {
	switch runtime.GOOS {
	case "windows":
		if path, err := exec.LookPath("winget"); err == nil {
			log("使用 winget 安装 Node.js LTS，可能需要几分钟…")
			cmd := exec.CommandContext(ctx, path, "install", "--id", "OpenJS.NodeJS.LTS", "-e",
				"--silent", "--accept-package-agreements", "--accept-source-agreements")
			xfm.HideWindow(cmd)
			out, err := cmd.CombinedOutput()
			if err != nil {
				return fmt.Errorf("winget 安装 Node.js 失败：%s", briefOutput(out, err))
			}
			return nil
		}
		if path, err := exec.LookPath("choco"); err == nil {
			... // choco install nodejs-lts -y --no-progress
		}
		return fmt.Errorf("未检测到 Node.js，且找不到 winget / choco；请手动安装 Node.js 18+（https://nodejs.org）后重启软件")
	case "darwin":
		if path, err := exec.LookPath("brew"); err == nil {
			... // brew install node
		}
		return fmt.Errorf("未检测到 Node.js，且找不到 Homebrew；请手动安装 Node.js 18+（https://nodejs.org）后重启软件")
	default:
		return fmt.Errorf("未检测到 Node.js，请用系统包管理器安装 Node.js 18+ 后重启软件")
	}
}
```

Both `--accept-*` flags are mandatory for winget: without them an unattended run stalls on an interactive agreement prompt until the 15-minute timeout. `--silent` avoids an installer wizard. `briefOutput` appends only the last 4 lines of output to the error; nobody would read a full winget log in the UI.

### 5. Wrapping up: publishing ready state

```go
s.envMu.Lock()
s.env.Ready = true
s.env.Busy = false
s.env.Error = ""
s.env.CLI = launcher
s.env.CLIVersion = cliVersion
s.envMu.Unlock()
s.envLogf("xfmpress %s 已就绪，运行环境检查完成", cliVersion)
```

Note that `envLogf` is called after unlocking and takes the lock itself; it updates `Message` but not `Busy`, so setting `Busy=false` before writing the last log line is safe.

## Details that are easy to miss

- **The check never overwrites the configured launcher.** `s.launcher` is maintained by `reconfigure`; `env.cli` is a copy of the same string. The `versionChip` at the top uses `state.version`, while the environment banner shows `env`.
- **`MinCLIVersion` is tightly coupled to desktop features.** `xfm deploy` and npm theme packages only arrived in 0.4.19; lowering this constant would make the "Deploy settings" button silently do nothing, which is why the comment spells out the origin.
- **Closing the window during install.** The process exits and the `Bootstrap` goroutine dies with it; the `npm install` child is tied to `exec.CommandContext`'s `ctx` (the 15-minute timeout does not fire when the parent exits, so the child may linger until npm finishes on its own).
- **`Warning` never blocks.** With Node < 18 or a CLI that stays too old after upgrading, `Ready` is still true and the home screen works; the banner just gains a yellow notice.

## Further reading

- [Source notes D05 | internal/xfm/toolchain.go](/en/2026/12/17/src-desktop-xfm-toolchain/)
- [Source notes D07 | internal/app/server.go](/en/2026/12/17/src-desktop-app-server/)
- [Source notes D17 | frontend/app.js](/en/2026/12/17/src-desktop-frontend-js/)
