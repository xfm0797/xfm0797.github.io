---
lang: zh-CN
translationKey: src-lib-cli-deploy
title: 源码注释 18｜lib/cli/deploy.js：两种部署目标的实现，以及为什么有一条并发锁
date: 2026-12-17 19:00:00
description: deploy.js 用零依赖实现 git 孤儿提交强推与 local 目录同步：流式比对大文件、只在身份错误时重试兜底身份、PID 判活的部署锁，以及防强推源码分支、防 dest 指向站点等安全闸门。
category: 代码注释
tags: [xfmpress, 源码, 代码注释]
series: xfmpress 源码注释
---

`xfm deploy` 要把 `dist/` 发布出去，支持两种目标（配置在 `xfm.config.mjs` 的 `deploy` 字段）：

```js
// git：把 dist 内容做成一个孤儿提交，强推到远程分支（GitHub Pages 经典玩法）
deploy: { type: 'git', repo: 'git@github.com:user/repo.git', branch: 'gh-pages', message: '可选提交信息' }

// local：把 dist 同步到本地目录：变化的文件覆盖写入，目标里多余的文件删掉
deploy: { type: 'local', dest: '/var/www/site' }
```

两者都支持 `--dry-run`（只计划不动手）、`--no-build`（跳过构建直接部署现有 dist）。整个文件 406 行，没有第三方依赖 —— 调 git 用 `execFile`，同步文件用 `fs.promises`。

## 编写思路

1. **先校验，再动手**。配置是否合法（`normalizeDeploy`）、路径是否危险（各种 `within` 判断）、产物是否为空，全部在真正执行前完成，避免「删了一半才发现配置错了」。
2. **子进程只调 `git`，不调 shell**。`execFile` 不经过 shell，参数里的空格、引号不需要转义，也不会被注入。
3. **错误要能区分类型**。`run()` 把 `stdout` / `stderr` / `exitCode` 挂在 Error 上，调用方才能判断是哪类失败（后面「身份错误才重试」就靠它）。
4. **一个站点同一时刻只允许一个 deploy**。靠 `.xfm/deploy.lock` 独占锁。

## 关键代码

### 1. run：给子进程失败附上原文

```js
const run = (cmd, args, cwd) =>
  new Promise((resolve, reject) => {
    execFile(cmd, args, { cwd, windowsHide: true, maxBuffer: 16 * 1024 * 1024 }, (err, stdout, stderr) => {
      if (err) {
        // 只取最后 5 行：git 的报错通常最有用的信息在末尾，前面的进度输出没用
        const tail = String(stderr || stdout || err.message).trim().split('\n').slice(-5).join('\n');
        const e = new Error(`[xfm] ${cmd} ${args[0]} 失败：\n${tail}`);
        e.stdout = String(stdout || '');       // 保留原文供调用方判断错误类型
        e.stderr = String(stderr || '');
        e.exitCode = err.code;
        reject(e);
      } else {
        resolve(String(stdout || ''));
      }
    });
  });
```

`maxBuffer` 调到 16MB：`git push` 的输出可能很长，默认 1MB 会触发 `ERR_CHILD_PROCESS_STDIO_MAXBUFFER`。

### 2. local 同步：内容比对而不是 mtime

```js
const STREAM_THRESHOLD = 1024 * 1024; // 超过 1MB 用流式比对
const STREAM_CHUNK = 64 * 1024;

async function fileChanged(a, b) {
  const [sa, sb] = await Promise.all([fs.promises.stat(a), fs.promises.stat(b)]);
  if (sa.size !== sb.size) return true;               // 大小不同必然变了
  // mtime 在复制链路上不可靠，一律比内容；大文件走流式，内存恒定
  if (sa.size > STREAM_THRESHOLD) return !(await streamSame(a, b));
  const [ca, cb] = await Promise.all([fs.promises.readFile(a), fs.promises.readFile(b)]);
  return !ca.equals(cb);
}
```

为什么不用 mtime？`git checkout`、Docker 构建、某些拷贝工具都会把 mtime 设为检出时间，mtime 看起来变了但内容没变；或者反过来，内容变了 mtime 没变（同秒写入）。所以这里以**内容**为准。

大文件用流式（分块读、只读固定大小缓冲）：

```js
async function streamSame(a, b) {
  const fa = await fs.promises.open(a, 'r');
  const fb = await fs.promises.open(b, 'r');
  try {
    const ba = Buffer.allocUnsafe(STREAM_CHUNK);
    const bb = Buffer.allocUnsafe(STREAM_CHUNK);
    while (true) {
      const [ra, rb] = await Promise.all([fa.read(ba, 0, STREAM_CHUNK, null), fb.read(bb, 0, STREAM_CHUNK, null)]);
      if (ra.bytesRead !== rb.bytesRead) return false;   // 有一边读完了
      if (!ra.bytesRead) return true;                    // 两边同时读完 → 相同
      if (!ba.subarray(0, ra.bytesRead).equals(bb.subarray(0, rb.bytesRead))) return false; // 任一块不同立即返回
    }
  } finally { await fa.close(); await fb.close(); }
}
```

`syncLocal` 本身就是两个 Map 的差集：

```js
const srcFiles = await walkFiles(src);    // rel 一律正斜杠，跨平台可比
const srcMap = new Map(srcFiles.map((f) => [f.rel, f.abs]));
...
for (const [rel, sAbs] of srcMap) {
  if (!destMap.has(rel)) { copy; copied++; }
  else if (await fileChanged(sAbs, dAbs)) { copy; updated++; }
  else unchanged++;
}
if (!keep) {
  for (const [rel, dAbs] of destMap) if (!srcMap.has(rel)) { rm; deleted++; }
  // 清掉因删除而变空的目录（自底向上，只碰 dest 内部的空目录）
  ...
  for (const d of dirs.reverse()) { try { await fs.promises.rmdir(d); } catch { /* 非空，保留 */ } }
}
```

`dryRun` 只是跳过所有写操作但照常计数 —— 所以 `--dry-run` 打印出的「新增 / 更新 / 未变 / 删除」是准确的，而不是瞎猜。

### 3. git 部署：临时仓库 + 孤儿提交 + 强推

```js
async function deployGit({ root, dist, repo, branch, message, dryRun = false }) {
  const absTmp = path.resolve(root, '.xfm', 'deploy');
  await fs.promises.rm(absTmp, { recursive: true, force: true });   // 清掉上次可能残留的
  await fs.promises.mkdir(absTmp, { recursive: true });

  // 先确认 git 可用，给出比 execFile 原始报错友好得多的提示
  try { await run('git', ['--version']); }
  catch { throw new Error('[xfm] git 类型部署需要本机安装 git（命令行能直接运行 git 即可）'); }

  await copyDir(dist, absTmp);      // 产物复制进临时仓库

  // 独立历史：目标分支只保留产物，不带站点源码历史
  let initialized = false;
  try { await run('git', ['init', '-b', branch], absTmp); initialized = true; }
  catch { await run('git', ['init'], absTmp); }    // 老 git 不支持 -b，改用 checkout -b
  if (!initialized) await run('git', ['checkout', '-b', branch], absTmp);

  await run('git', ['add', '-A'], absTmp);

  const msg = message || `xfm deploy ${nowStamp()}`;
  try {
    await run('git', ['commit', '-m', msg], absTmp);
  } catch (e) {
    // 只在「没配 user.name/email」时用兜底身份重试；hook 失败、磁盘满等
    // 其它错误直接抛出，否则会被第二次提交掩盖成更难查的失败。
    if (!isIdentityError(e)) throw e;
    await run('git', ['-c', 'user.name=xfm', '-c', 'user.email=xfm@localhost', 'commit', '-m', msg], absTmp);
  }

  const sha = (await run('git', ['rev-parse', '--short', 'HEAD'], absTmp)).trim();
  if (dryRun) { await fs.promises.rm(absTmp, { recursive: true, force: true }); return { sha, message: msg, pushed: false }; }

  await run('git', ['remote', 'add', 'origin', repo], absTmp);
  await run('git', ['push', '--force', 'origin', `HEAD:refs/heads/${branch}`], absTmp);
  await fs.promises.rm(absTmp, { recursive: true, force: true });
  return { sha, message: msg, pushed: true };
}
```

几个关键决定：

- **为什么不直接 `git worktree` / 在站点仓库里建分支？** 因为站点仓库的 `.git` 可能有一堆远程和 hooks，而且孤儿提交会污染源码历史。在 `.xfm/deploy` 里新建一个空仓库，历史只有产物，最干净。
- **为什么 push 用 `--force`？** 孤儿历史每次都是全新的根提交，与远程分支没有共同祖先，不快进，只能强推。这也正是下面安全闸门存在的原因。
- **身份兜底为什么只在身份错误时重试？** `isIdentityError()` 用 8 条正则（中英文）匹配 `author identity unknown` / `Please tell me who you are` / `无法自动识别电子邮件地址` 等。其它错误（hook 失败、磁盘满）重试也用同样配置，只会把真实错误盖掉。
- **老 git 兼容**：`git init -b` 是 2.28 才有的，失败后退回 `init` + `checkout -b`。

### 4. 部署锁：独占创建 + PID 判活

```js
async function acquireLock(root) {
  const file = path.resolve(root, '.xfm', LOCK_FILE);
  await fs.promises.mkdir(path.dirname(file), { recursive: true });
  const write = async () => {
    const fh = await fs.promises.open(file, 'wx');     // wx = 不存在才创建，原子操作
    try { await fh.writeFile(String(process.pid)); } finally { await fh.close(); }
  };
  try {
    await write();
  } catch (e) {
    if (e.code !== 'EEXIST') throw e;
    // 锁已存在：读 PID 判断持有者是否还活着
    let pid = 0;
    try { pid = Number((await fs.promises.readFile(file, 'utf8')).trim()) || 0; } catch { /* 读不到当陈旧锁 */ }
    let alive = false;
    if (pid) { try { process.kill(pid, 0); alive = true; } catch { /* ESRCH = 进程已退出 */ } }
    if (alive) {
      throw new Error(`[xfm] 另一个 deploy 正在运行（PID ${pid}）。\n  等它结束再试；若它已异常退出，删除 .xfm/deploy.lock 即可解锁`);
    }
    await fs.promises.rm(file, { force: true });       // 陈旧锁：清掉重拿
    await write();
  }
  let released = false;
  return async () => { if (released) return; released = true; try { await fs.promises.rm(file, { force: true }); } catch { /* 忽略 */ } };
}
```

`open(file, 'wx')` 的原子性保证两个并发进程只有一个能创建成功。`process.kill(pid, 0)` 不发信号、只检查进程是否存在 —— 这是 POSIX 的经典技巧，Node 在 Windows 上也实现了（对不存在的 PID 抛 `ESRCH`）。返回的 `release` 是幂等的，由 `runDeploy` 的 `finally` 调用。

### 5. 安全闸门：每一条都对应一次可能的事故

```js
async function _runDeployUnlocked({ root, config, args = {} }) {
  const target = normalizeDeploy(config.deploy);
  ...
  // outDir 是站点根或 .xfm 缓存目录时，git 部署的 copyDir 会把临时仓库复制进自己
  if (dist === root || within(dist, xfmDir) || within(xfmDir, dist)) throw new Error(...);

  if (!fs.existsSync(dist) || !fs.readdirSync(dist).length) throw new Error('[xfm] 输出目录为空：...');

  if (target.type === 'git') {
    // 本地 repo 指向站点自身（或其内部）时，强推会直接覆盖源码仓库
    if (isLocalRepo(target.repo)) {
      const repoAbs = path.resolve(root, target.repo);
      if (within(root, repoAbs) || within(repoAbs, root)) throw new Error(...);
    }
    // main/master/trunk 是常见源码分支：强推会把源码替换成静态产物，必须显式确认
    if (['main', 'master', 'trunk'].includes(String(target.branch).toLowerCase()) && !truthyArg(args.force)) {
      throw new Error(`[xfm] 部署分支 ${target.branch} 通常是源码分支，强推会覆盖源码。\n  确认要部署到该分支请加 --force；建议改用 gh-pages 之类的专用分支`);
    }
    ...
  }

  // local：syncLocal 会删除 dest 里所有不属于 dist 的文件，目标必须是站点之外的专用目录
  const dest = path.resolve(root, target.dest);
  if (within(dist, dest)) throw new Error(`[xfm] deploy.dest 不能在输出目录内部：${target.dest}`);
  const home = path.resolve(os.homedir());
  if (within(root, dest) || within(dest, root) || dest === fsRoot || dest === home || within(dest, home)) {
    throw new Error(`[xfm] deploy.dest 不能指向站点目录、其上下级、系统根目录或用户主目录：${target.dest}\n  本地部署会删除目标目录里不属于 dist 的文件，请指向站点之外的专用目录`);
  }
  ...
}
```

四条闸门一句话总结：

| 风险 | 判断 | 后果如果不拦 |
| --- | --- | --- |
| `outDir` 是 `.` 或 `.xfm` | `dist === root` 或互相包含 | 临时仓库复制进自己 / 产物与缓存混在一起 |
| 远程 repo 其实是本地站点仓库 | `isLocalRepo(repo)` 且与 root 互相包含 | 强推把源码仓库覆盖成静态文件 |
| 分支是 `main` / `master` / `trunk` | 需要 `--force` | 强推把源码分支替换成产物 |
| `dest` 在站点内或指向家目录 | 多层 `within` 判断 | `syncLocal` 删掉源码或用户文件 |

`isLocalRepo` 的判定是「不含 `://` 且不匹配 `user@host:`」—— 剩下的就当本地路径处理，正是需要额外检查的那一类。

## 导出了什么

```js
module.exports = {
  runDeploy, normalizeDeploy, syncLocal, deployGit, copyDir, walkFiles, fileChanged,
  shouldBuild, within, isLocalRepo, isIdentityError, streamSame, acquireLock, STREAM_THRESHOLD,
};
```

除了入口 `runDeploy` 和 `normalizeDeploy`，内部函数几乎全部导出 —— 一是单测要直接测 `syncLocal` / `deployGit` / `acquireLock`，二是这些行为（默认分支 `gh-pages`、身份错误重试、空目录判定）在文档与桌面端的 Go 实现里都有对应台账，导出后测试能直接钉住口径。

## 相关阅读

- [xfm deploy：一条命令完成构建与部署](/2026/11/29/xfmpress-deploy-command/)
- [源码注释 04｜lib/engine/paths.js](/2026/12/17/src-lib-engine-paths/)
