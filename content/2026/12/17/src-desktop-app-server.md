---
lang: zh-CN
translationKey: src-desktop-app-server
title: 源码注释 D07｜internal/app/server.go：整个桌面端的「总控室」
date: 2026-12-17 19:40:00
description: 拆解 server.go：Server 结构体持有哪些状态、双锁（mu / envMu）为什么分开、NewServer 如何读设置并解析 CLI、withRuntime 的拷贝-解锁模式、预览进程的启动与回收、OpenURL 白名单，以及同一套能力如何再挂一份 HTTP 路由。
category: 代码注释
tags: [xfm desktop, 源码, 代码注释]
series: xfm desktop 源码注释
---

`internal/app/server.go` 有 643 行，是 Go 侧最大的文件。它同时扮演三个角色：**状态容器**（设置、CLI 运行时、预览进程表）、**操作实现**（建站、构建、清理、预览、打开目录、打开链接）和**本地 HTTP 服务的路由表**。Wails 绑定层中的绝大多数方法，最终都落在它的某个函数上。

## 它依赖谁

```go
type Server struct {
	mu           sync.Mutex
	settings     Settings      // 工作目录 + CLI 路径提示
	runtime      *xfm.Runtime  // 解析成功才有；nil 代表 CLI 未就绪
	launcher     string        // 展示用的启动命令
	version      string        // xfm --version 的输出
	initErr      string        // 解析失败时给用户看的原因
	devs         map[string]*devProc // 站点路径 → 运行中的预览
	settingsPath string        // 用户配置目录下的 settings.json

	envMu sync.Mutex
	env   EnvInfo              // 启动自检的进度与结果（见 bootstrap.go）
}
```

两个互斥锁分开是有意的：`mu` 保护配置与运行时，`envMu` 保护环境自检状态。自检是在后台 goroutine 里跑几十秒甚至几分钟的，期间前端会不断轮询 `GetState()`；如果共用一把锁，一次 `npm install` 就能把整个界面卡住不动。

## 编写思路

1. **一个 `Server` 给两种前端用**：Wails 绑定通过 `app.go` 调它；调试时也可以把它挂成 HTTP 服务（`Server.Handler()`），用普通浏览器打开同一套 `index.html`。这就是为什么所有方法只接收和返回可 JSON 序列化的类型。
2. **操作统一返回 `OpResult`**：`OK / Message / Output / Error / URL / File`。`failed(msg)` 是构造错误结果的快捷函数，保证每个错误都有中文提示。
3. **拿运行时先拷贝再解锁**：`withRuntime` 先在锁内把 `*xfm.Runtime` 复制到局部变量，解锁后再执行命令。构建一次可能要十几秒，不能攥着锁不放。
4. **预览进程用 map 管理**：按站点路径做键，天然实现「同一站点只能有一个预览」；停止与退出都走同一套 kill 逻辑。
5. **HTTP 路由只是薄壳**：每个路由 handler 的职责只有解码 JSON、调方法、写回 JSON，没有任何业务。

## 关键代码

### 1. NewServer：启动时做的三件事

```go
func NewServer() *Server {
	s := &Server{devs: map[string]*devProc{}}
	home, _ := os.UserConfigDir()                 // Windows: %AppData%，macOS: ~/Library/Application Support
	s.settingsPath = filepath.Join(home, "xfm-desktop", "settings.json")
	if raw, err := os.ReadFile(s.settingsPath); err == nil {
		_ = json.Unmarshal(raw, &s.settings)      // 文件损坏就当没有，不阻断启动
	}
	if s.settings.Workspace == "" {
		if cwd, err := os.Getwd(); err == nil {
			s.settings.Workspace = filepath.ToSlash(cwd)
		}
	}
	s.reconfigure()   // 解析 CLI
	s.Bootstrap()     // 后台自检 Node / xfmpress
	return s
}
```

`reconfigure` 读的是 `s.settings.CliHint` 和 `s.settings.Workspace` 作为 `Resolve` 的两个来源。它同步执行一次 `xfm --version`（15 秒超时），拿不到就记为 `"unknown"`，但依然认为运行时可用。

### 2. withRuntime：不在锁里跑子进程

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

这是这份代码里最值得抄的模式：锁内只做「取指针 + 取错误文本」，真正的 `exec` 在锁外。`ApplySettings` 或 `Bootstrap` 随时可以重新解析 CLI 并替换 `s.runtime`，正在跑的旧命令不受影响。

### 3. GetState：一次快照喂饱整个首页

```go
func (s *Server) GetState() StateResponse {
	s.mu.Lock()
	defer s.mu.Unlock()
	sites, err := Discover(s.settings.Workspace)   // 每次刷新都重新扫目录
	st := StateResponse{
		Settings: s.settings,
		Sites:    sites,
		Version:  s.version,
		Launcher: s.launcher,
		Env:      s.envSnapshot(),                 // 自己加 envMu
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

前端每次轮询都拿到「站点列表 + CLI 状态 + 环境自检 + 运行中的预览」，不需要发四五个请求。`Discover` 只扫工作区一级子目录，成本很低，所以不做缓存，文件系统变化立刻能反映出来。

### 4. StartDev / StopDev：一个进程的生命周期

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
	if s.devs[path] == dev {   // 比较指针：期间可能已被 StopDev 删掉并换成新进程
		delete(s.devs, path)
	}
	s.mu.Unlock()
}()
```

`if s.devs[path] == dev` 这行比较指针不是多余的：用户在 stop 之后立刻又 start，map 里的值已经是新进程，旧进程的 `Wait` 返回时不能把新条目删了。

端口用 `freePort(4173)` 从 `xfm dev` 的默认端口开始试，挨个 `net.Listen` 看能否绑定，最多试 20 个后放弃——这只是一个探测，绑定在几十毫秒后由子进程完成，理论上存在竞态，但单机桌面场景下足够用。

### 5. OpenURL：平台差异与白名单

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

Windows 没有 `open` 命令，`rundll32 url.dll,FileProtocolHandler` 是常见替代；`AllowedURL` 拒绝了 `javascript:`、`file://` 和任意外部站点，避免 WebView 内容被注入后变成「打开任意程序」的入口。

### 6. NewContent：从 CLI 输出里捞文件路径

```go
var createdFileRE = regexp.MustCompile(`已创建\s+([^\s]+\.md)`)

clean := ansiRE.ReplaceAllString(result.Output, "")   // 先去掉颜色控制符
if m := createdFileRE.FindStringSubmatch(clean); len(m) > 1 {
	rel := filepath.ToSlash(m[1])
	if _, err := os.Stat(filepath.Join(path, filepath.FromSlash(rel))); err == nil {
		result.File = rel    // 确认文件真的存在，前端据此自动打开编辑器
	}
}
```

xfm CLI 在终端里带颜色输出（`\x1b[...m`），在管道里会自动降级，但这里仍然先去一遍 ANSI 再匹配，双保险。

### 7. Handler：把方法挂上 HTTP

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
	mux.Handle("/", ui.Handler())   // 兜底：返回内嵌的前端静态文件
	return mux
}

func decode(r *http.Request, target any) error {
	return json.NewDecoder(io.LimitReader(r.Body, 1<<20)).Decode(target)  // 请求体上限 1 MiB
}
```

`"GET /api/state"` 这种带方法的模式是 Go 1.22 起 `ServeMux` 支持的。`decode` 用 `io.LimitReader` 把请求体限制在 1 MiB，防止有人用本地 HTTP 模式往编辑器接口灌超大文件。

## 几个容易忽略的细节

- **`devProc.buf` 的并发**：子进程的 stdout 由 `os/exec` 的拷贝 goroutine 写入，`snapshot()` 读它时只锁了 `devProc.mu`，写端没锁。这在 `go test -race` 下可能被报数据竞争；实际影响只是日志截断不完整，属于已知取舍。
- **`Shutdown` 不调 `cmd.Wait()`**：直接 cancel + Kill，进程退出后由各 `StartDev` 里的 goroutine 负责 `Wait`，避免留下僵尸进程。
- **`ApplySettings` 会重写整个 `Settings` 结构体**：没传的字段会被清空，所以前端必须同时提交 `workspace` 和 `cliHint`（`app.js` 的 `settingsDialog close` 正是这么做的）。
- **`Build` 的 `flags` 用 `strings.Fields` 拆**：多个空格、Tab 都行，但带空格的引号参数不支持——这个入口只给内部预留，不面向用户输入。
- **对外字段的路径分隔符**：`Site.Path`、`ContentFile.Rel` 等对外字段统一 `filepath.ToSlash`，前端拿到的永远是用 `/` 的路径，显示和比较都不必考虑平台差异。

## 相关阅读

- [源码注释 D08｜internal/app/sites.go](/2026/12/17/src-desktop-app-sites/)
- [源码注释 D12｜internal/app/bootstrap.go](/2026/12/17/src-desktop-app-bootstrap/)
- [源码注释 D17｜frontend/app.js](/2026/12/17/src-desktop-frontend-js/)
