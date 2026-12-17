---
lang: en
translationKey: src-lib-cli-deploy
title: "Source notes 18 | lib/cli/deploy.js: two deployment targets and why there is a concurrency lock"
date: 2026-12-17 19:00:00
description: deploy.js implements force-pushed git orphan commits and local directory sync with zero dependencies — streaming comparison for large files, retrying only on identity errors, a PID-based deploy lock, and safety gates against force-pushing source branches or pointing dest at the site.
category: code-notes
tags: [xfmpress, source, code-notes]
series: xfmpress source notes
---

`xfm deploy` publishes `dist/`, supporting two targets (configured in the `deploy` field of `xfm.config.mjs`):

```js
// git: turn dist contents into an orphan commit and force-push to a remote branch (the classic GitHub Pages approach)
deploy: { type: 'git', repo: 'git@github.com:user/repo.git', branch: 'gh-pages', message: 'optional commit message' }

// local: sync dist to a local directory: overwrite changed files, delete files in the target that no longer exist
deploy: { type: 'local', dest: '/var/www/site' }
```

Both support `--dry-run` (plan only) and `--no-build` (skip the build and deploy the existing dist). The file is 406 lines with no third-party dependencies — git is invoked via `execFile`, file syncing via `fs.promises`.

## Design decisions

1. **Validate first, then act.** Whether the config is valid (`normalizeDeploy`), whether paths are dangerous (various `within` checks) and whether the output is empty all happen before anything executes, avoiding "half deleted before noticing the config was wrong".
2. **Subprocesses call only `git`, never a shell.** `execFile` does not go through a shell, so spaces and quotes in arguments need no escaping and nothing can be injected.
3. **Errors must be distinguishable.** `run()` attaches `stdout` / `stderr` / `exitCode` to the Error so callers can tell what kind of failure occurred (the "retry only on identity errors" logic depends on it).
4. **One deploy at a time per site.** Enforced with an exclusive `.xfm/deploy.lock` file.

## Key code

### 1. run: attaching the original output to subprocess failures

```js
const run = (cmd, args, cwd) =>
  new Promise((resolve, reject) => {
    execFile(cmd, args, { cwd, windowsHide: true, maxBuffer: 16 * 1024 * 1024 }, (err, stdout, stderr) => {
      if (err) {
        // Keep only the last 5 lines: the useful part of a git error is usually at the end; earlier progress output is noise
        const tail = String(stderr || stdout || err.message).trim().split('\n').slice(-5).join('\n');
        const e = new Error(`[xfm] ${cmd} ${args[0]} failed:\n${tail}`);
        e.stdout = String(stdout || '');       // keep raw output so callers can classify the error
        e.stderr = String(stderr || '');
        e.exitCode = err.code;
        reject(e);
      } else {
        resolve(String(stdout || ''));
      }
    });
  });
```

`maxBuffer` is raised to 16MB: `git push` output can be long, and the default 1MB triggers `ERR_CHILD_PROCESS_STDIO_MAXBUFFER`.

### 2. local sync: comparing content rather than mtime

```js
const STREAM_THRESHOLD = 1024 * 1024; // files over 1MB are compared as streams
const STREAM_CHUNK = 64 * 1024;

async function fileChanged(a, b) {
  const [sa, sb] = await Promise.all([fs.promises.stat(a), fs.promises.stat(b)]);
  if (sa.size !== sb.size) return true;               // different sizes definitely changed
  // mtime is unreliable across copy chains, so always compare content; large files stream, constant memory
  if (sa.size > STREAM_THRESHOLD) return !(await streamSame(a, b));
  const [ca, cb] = await Promise.all([fs.promises.readFile(a), fs.promises.readFile(b)]);
  return !ca.equals(cb);
}
```

Why not mtime? `git checkout`, Docker builds and some copy tools set mtime to checkout time, so mtime looks changed while content is identical; or the reverse, content changed within the same second and mtime is unchanged. So **content** is authoritative.

Large files stream (chunked reads with fixed-size buffers):

```js
async function streamSame(a, b) {
  const fa = await fs.promises.open(a, 'r');
  const fb = await fs.promises.open(b, 'r');
  try {
    const ba = Buffer.allocUnsafe(STREAM_CHUNK);
    const bb = Buffer.allocUnsafe(STREAM_CHUNK);
    while (true) {
      const [ra, rb] = await Promise.all([fa.read(ba, 0, STREAM_CHUNK, null), fb.read(bb, 0, STREAM_CHUNK, null)]);
      if (ra.bytesRead !== rb.bytesRead) return false;   // one side ended
      if (!ra.bytesRead) return true;                    // both ended together → identical
      if (!ba.subarray(0, ra.bytesRead).equals(bb.subarray(0, rb.bytesRead))) return false; // any differing chunk returns immediately
    }
  } finally { await fa.close(); await fb.close(); }
}
```

`syncLocal` itself is the difference of two Maps:

```js
const srcFiles = await walkFiles(src);    // rel always uses forward slashes so it is comparable across platforms
const srcMap = new Map(srcFiles.map((f) => [f.rel, f.abs]));
...
for (const [rel, sAbs] of srcMap) {
  if (!destMap.has(rel)) { copy; copied++; }
  else if (await fileChanged(sAbs, dAbs)) { copy; updated++; }
  else unchanged++;
}
if (!keep) {
  for (const [rel, dAbs] of destMap) if (!srcMap.has(rel)) { rm; deleted++; }
  // Remove directories that became empty after deletions (bottom-up, only empty directories inside dest)
  ...
  for (const d of dirs.reverse()) { try { await fs.promises.rmdir(d); } catch { /* not empty, keep */ } }
}
```

`dryRun` only skips all writes while counting as usual — so `--dry-run` reports accurate added / updated / unchanged / deleted counts instead of guessing.

### 3. git deployment: a temporary repo, an orphan commit and a force push

```js
async function deployGit({ root, dist, repo, branch, message, dryRun = false }) {
  const absTmp = path.resolve(root, '.xfm', 'deploy');
  await fs.promises.rm(absTmp, { recursive: true, force: true });   // clear anything left from last time
  await fs.promises.mkdir(absTmp, { recursive: true });

  // Confirm git is available first, with a much friendlier message than execFile's raw error
  try { await run('git', ['--version']); }
  catch { throw new Error('[xfm] git deployment requires git installed locally (runnable from the command line)'); }

  await copyDir(dist, absTmp);      // copy the output into the temporary repository

  // Independent history: the target branch only keeps output, with no source history
  let initialized = false;
  try { await run('git', ['init', '-b', branch], absTmp); initialized = true; }
  catch { await run('git', ['init'], absTmp); }    // older git lacks -b; use checkout -b instead
  if (!initialized) await run('git', ['checkout', '-b', branch], absTmp);

  await run('git', ['add', '-A'], absTmp);

  const msg = message || `xfm deploy ${nowStamp()}`;
  try {
    await run('git', ['commit', '-m', msg], absTmp);
  } catch (e) {
    // Retry with a fallback identity only when user.name/email are unset; hook failures, disk-full and
    // other errors are thrown directly, otherwise a second commit would mask them into something harder to debug.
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

Key decisions:

- **Why not `git worktree` or a branch inside the site repository?** Because the site repository's `.git` may carry remotes and hooks, and an orphan commit would pollute the source history. Creating an empty repository in `.xfm/deploy` keeps history to output only — the cleanest option.
- **Why `--force` on push?** An orphan history is a brand-new root commit every time with no common ancestor to the remote branch, so it cannot fast-forward and must be forced. That is exactly why the safety gates below exist.
- **Why retry only on identity errors?** `isIdentityError()` matches 8 patterns (English and Chinese) for `author identity unknown` / `Please tell me who you are` / `unable to auto-detect email address` and similar. Other errors (hook failure, disk full) would fail again with the same config and only hide the real problem.
- **Older git compatibility**: `git init -b` arrived in 2.28; on failure it falls back to `init` plus `checkout -b`.

### 4. The deploy lock: exclusive creation plus PID liveness

```js
async function acquireLock(root) {
  const file = path.resolve(root, '.xfm', LOCK_FILE);
  await fs.promises.mkdir(path.dirname(file), { recursive: true });
  const write = async () => {
    const fh = await fs.promises.open(file, 'wx');     // wx = create only if absent, atomic
    try { await fh.writeFile(String(process.pid)); } finally { await fh.close(); }
  };
  try {
    await write();
  } catch (e) {
    if (e.code !== 'EEXIST') throw e;
    // Lock exists: read the PID and check whether the holder is still alive
    let pid = 0;
    try { pid = Number((await fs.promises.readFile(file, 'utf8')).trim()) || 0; } catch { /* unreadable counts as stale */ }
    let alive = false;
    if (pid) { try { process.kill(pid, 0); alive = true; } catch { /* ESRCH = process exited */ } }
    if (alive) {
      throw new Error(`[xfm] another deploy is running (PID ${pid}).\n  Wait for it to finish; if it exited abnormally, delete .xfm/deploy.lock to unlock`);
    }
    await fs.promises.rm(file, { force: true });       // stale lock: clear it and take it again
    await write();
  }
  let released = false;
  return async () => { if (released) return; released = true; try { await fs.promises.rm(file, { force: true }); } catch { /* ignore */ } };
}
```

The atomicity of `open(file, 'wx')` guarantees that only one of two concurrent processes can create the file. `process.kill(pid, 0)` sends no signal and only checks whether the process exists — a classic POSIX trick that Node also implements on Windows (it throws `ESRCH` for a missing PID). The returned `release` is idempotent and called from `runDeploy`'s `finally`.

### 5. Safety gates: each one corresponds to a possible accident

```js
async function _runDeployUnlocked({ root, config, args = {} }) {
  const target = normalizeDeploy(config.deploy);
  ...
  // When outDir is the site root or the .xfm cache directory, git deployment's copyDir would copy the temp repo into itself
  if (dist === root || within(dist, xfmDir) || within(xfmDir, dist)) throw new Error(...);

  if (!fs.existsSync(dist) || !fs.readdirSync(dist).length) throw new Error('[xfm] output directory is empty: ...');

  if (target.type === 'git') {
    // When a local repo points at the site itself (or inside it), a force push would overwrite the source repository
    if (isLocalRepo(target.repo)) {
      const repoAbs = path.resolve(root, target.repo);
      if (within(root, repoAbs) || within(repoAbs, root)) throw new Error(...);
    }
    // main/master/trunk are common source branches: a force push would replace source with static output, so require explicit confirmation
    if (['main', 'master', 'trunk'].includes(String(target.branch).toLowerCase()) && !truthyArg(args.force)) {
      throw new Error(`[xfm] deploy branch ${target.branch} is usually a source branch; forcing would overwrite source.\n  Add --force if you really want to deploy there; a dedicated branch such as gh-pages is recommended`);
    }
    ...
  }

  // local: syncLocal deletes every file in dest that is not in dist, so the target must be a dedicated directory outside the site
  const dest = path.resolve(root, target.dest);
  if (within(dist, dest)) throw new Error(`[xfm] deploy.dest cannot be inside the output directory: ${target.dest}`);
  const home = path.resolve(os.homedir());
  if (within(root, dest) || within(dest, root) || dest === fsRoot || dest === home || within(dest, home)) {
    throw new Error(`[xfm] deploy.dest cannot point at the site directory, its parent or child, the filesystem root or the home directory: ${target.dest}\n  Local deployment deletes files in the target that are not part of dist; point it at a dedicated directory outside the site`);
  }
  ...
}
```

The four gates in one sentence each:

| Risk | Check | Consequence if not blocked |
| --- | --- | --- |
| `outDir` is `.` or `.xfm` | `dist === root` or mutual containment | The temp repo is copied into itself / output mixes with cache |
| The remote repo is actually the local site repo | `isLocalRepo(repo)` and mutual containment with root | A force push replaces the source repo with static files |
| Branch is `main` / `master` / `trunk` | Requires `--force` | A force push replaces the source branch with output |
| `dest` is inside the site or points at home | Multiple `within` checks | `syncLocal` deletes source or user files |

`isLocalRepo` decides by "does not contain `://` and does not match `user@host:`" — everything else is treated as a local path, which is exactly the category that needs the extra check.

## What it exports

```js
module.exports = {
  runDeploy, normalizeDeploy, syncLocal, deployGit, copyDir, walkFiles, fileChanged,
  shouldBuild, within, isLocalRepo, isIdentityError, streamSame, acquireLock, STREAM_THRESHOLD,
};
```

Apart from the entry point `runDeploy` and `normalizeDeploy`, almost every internal function is exported — partly because unit tests exercise `syncLocal` / `deployGit` / `acquireLock` directly, and partly because these behaviours (default branch `gh-pages`, identity-error retry, empty-directory detection) have counterparts in the docs and in the desktop app's Go implementation, so exporting them lets tests pin the semantics.

## Further reading

- [xfm deploy: build and publish in one command](/en/2026/11/29/xfmpress-deploy-command/)
- [Source notes 04 | lib/engine/paths.js](/en/2026/12/17/src-lib-engine-paths/)
