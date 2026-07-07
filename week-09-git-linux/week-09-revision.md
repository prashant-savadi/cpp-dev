# Week 9 — Revision Sheet · Formula Sheet · Cheat Sheet · Flash Cards · Common Mistakes · Top 50 Q&A · Top Hands-On Questions · Mock Interview

> **Covers:** Ch 66–69 (Git & Linux) · Sections S18 (Git) + S19 (Linux & Shell)
>
> **How to use:** Run every command in a terminal (WSL, Linux VM, or Git Bash). Drill flash cards the morning of an interview. Do the mock aloud with a timer.

---

## Table of Contents
1. [Revision Sheet (chapter-by-chapter)](#1-revision-sheet-chapter-by-chapter)
2. [Formula Sheet (rules & mechanics)](#2-formula-sheet-rules--mechanics)
3. [One-Page Cheat Sheet](#3-one-page-cheat-sheet)
4. [Flash Cards (Q → A)](#4-flash-cards-q--a)
5. [Common Mistakes (whole week)](#5-common-mistakes-whole-week)
6. [Top 50 Interview Questions (with brief answers)](#6-top-50-interview-questions-with-brief-answers)
7. [Top Hands-On Questions (with solutions)](#7-top-hands-on-questions-with-solutions)
8. [Mock Interview — Week 9](#8-mock-interview--week-9)
9. [Self-Assessment Checklist](#9-self-assessment-checklist)

---

## 1. Revision Sheet (chapter-by-chapter)

### Ch 66 — Git Overview & Fundamentals
- **VCS** tracks history of files; **distributed** (Git) = every clone is a full repo with history.
- Git stores **snapshots**, not diffs — each commit points to a **tree** of **blobs**.
- **Object types:** blob (file content), tree (directory listing), commit (metadata + tree + parent), tag (optional).
- **Three trees:** **working tree** (files you edit) → **staging/index** (`git add`) → **repository** (`git commit`).
- **HEAD** = current commit (usually a branch ref); **ref** = pointer to a commit (branch, tag).
- **`.git/`** holds objects, refs, config, index — the repo database.
- Daily loop: `status` → `add` → `commit` → `log` / `diff`.
- **`.gitignore`** excludes untracked paths from `status`/`add` (build dirs, `*.o`, `.vscode` — but not secrets you already committed).
- **Commit message:** imperative subject (~50 chars), blank line, body explaining *why*.

### Ch 67 — Git Commands, Branching & Team Workflows
- **Branch** = movable ref to a commit; cheap in Git (just a pointer).
- **Fast-forward merge:** target branch simply moves forward — no merge commit.
- **Merge commit:** two parents when histories diverged; may need **conflict resolution** in files.
- **`git switch -c feature`** (modern) vs `git checkout -b feature` (legacy).
- **Remote:** `origin` is default name; **`fetch`** downloads objects; **`pull`** = fetch + merge/rebase; **`push`** uploads commits.
- **Stash:** save dirty working tree temporarily (`stash push/pop/list`).
- **Undo:** `restore` (working/staging), `reset` (move branch — `--soft/--mixed/--hard`), `revert` (new commit that undoes).
- **`reflog`:** safety net — records where HEAD was; recover "lost" commits.
- **Rebase** = replay commits on new base (linear history); **never rebase public/shared commits** others may have pulled.
- **Cherry-pick:** apply one commit onto current branch.
- **PR/MR:** propose merge + code review; CI runs on branch before merge.
- **Trunk-based:** short-lived branches, frequent merge to main; **Git Flow:** long-lived develop/release/hotfix branches.

### Ch 68 — Linux Overview, Filesystem & Permissions
- **Kernel** manages hardware; **userspace** runs your programs (shell, g++, gdb).
- **FHS:** `/` root; `/home` users; `/etc` config; `/var` logs/data; `/usr` programs; `/tmp` temp.
- **Inode** = metadata (permissions, size, block pointers); filename is in directory entry pointing to inode.
- **Hard link** = another name, same inode; **symlink** = path to another file (can cross filesystems).
- **Permissions:** `rwx` for owner, group, other; **`chmod 755`**, **`chown user:group`**.
- **`umask`** subtracts default permissions on new files (often `022` → files `644`, dirs `755`).
- **`sudo`** runs command as root; **`PATH`** lists directories searched for executables.

### Ch 69 — Linux Commands, Shell & C++ Dev Workflow
- Navigation: `pwd`, `cd`, `ls -la` (`.` hidden, `..` parent, `@` symlink).
- Files: `cp -r`, `mv`, `rm -rf` (dangerous), `mkdir -p`, `touch`, `cat`, `less`, `head`, `tail -f`.
- Search: `grep -rn pattern .`, `find . -name '*.cpp'`, `which g++`.
- Processes: `ps aux`, `top`/`htop`, `kill -9 PID` (last resort), signals SIGTERM(15) vs SIGKILL(9).
- **Pipes:** `cmd1 | cmd2`; **redirect:** `> file`, `2>&1`, append `>>`.
- **Bash script:** `#!/bin/bash`, `$?` exit code, `$1` args, `set -euo pipefail` for safety.
- **C++ build:** `cmake -B build && cmake --build build`; run `./build/app`.
- **Debug:** `gdb ./app`, `run`, `bt` backtrace; **`valgrind ./app`** for leaks; **`strace -e trace=open,read ./app`** syscalls.
- **Remote:** `ssh user@host`, `scp file user@host:path`.

---

## 2. Formula Sheet (rules & mechanics)

### Git state transitions
```text
untracked --git add--> staged --git commit--> committed (in repo)
     ^                      |
     |--- git restore ------|  (unstage: restore --staged)
working tree modified <-- git restore (discard changes)
```

### Permission octal digits
| Digit | Meaning |
|:-----:|---------|
| 4 | read (r) |
| 2 | write (w) |
| 1 | execute (x) |
| 7 = 4+2+1 = rwx | 5 = 4+1 = r-x | 6 = 4+2 = rw- |

### Common exit codes
| Code | Meaning |
|:----:|---------|
| 0 | success |
| 1 | general error |
| 2 | misuse of shell command |
| 130 | terminated by Ctrl+C (128+2) |
| 137 | killed SIGKILL (128+9) |

### Merge vs rebase (when to use)
| Situation | Prefer |
|-----------|--------|
| Integrate feature into main, preserve exact history | merge |
| Clean linear history on private branch before PR | rebase onto main |
| Already pushed and others pulled your branch | merge (avoid rebase) |

---

## 3. One-Page Cheat Sheet

### Git — daily commands
| Command | Purpose |
|---------|---------|
| `git status` | See branch, staged/unstaged/untracked |
| `git add -p` | Stage hunks interactively |
| `git commit -m "msg"` | Snapshot staged changes |
| `git log --oneline --graph --all` | Visual history |
| `git diff` / `git diff --staged` | Unstaged / staged diff |
| `git switch -c branch` | Create and switch branch |
| `git merge other` | Merge other into current |
| `git fetch origin` | Download remote refs |
| `git pull --rebase origin main` | Update with rebase |
| `git push -u origin branch` | Publish branch |
| `git stash push -m "wip"` | Save WIP |
| `git reset --hard HEAD~1` | Drop last commit (destructive) |
| `git revert HEAD` | Undo via new commit (safe on shared) |

### Linux — daily commands
| Command | Purpose |
|---------|---------|
| `ls -lah` | List all, human sizes |
| `cd -` | Previous directory |
| `grep -rn "pattern" .` | Recursive search |
| `find . -name '*.cpp'` | Find by name |
| `chmod u+x script.sh` | Add execute for owner |
| `ps aux \| grep myapp` | Find process |
| `kill $(pgrep myapp)` | Kill by name |
| `export VAR=value` | Set env var (session) |
| `cmake -B build -DCMAKE_BUILD_TYPE=Debug` | Configure |
| `gdb -ex run -ex bt --args ./app` | Run + backtrace on crash |

---

## 4. Flash Cards (Q → A)

1. **What problem does Git solve?** → Track every version of code, collaborate without overwriting, revert mistakes.
2. **Distributed vs centralized VCS?** → Distributed: full history on every clone; no single server required for most ops.
3. **What is a commit?** → Snapshot with author, message, tree, parent pointer(s), SHA-1 hash.
4. **Staging area purpose?** → Select exactly what goes into the next commit.
5. **Difference `git diff` vs `git diff --staged`?** → Unstaged vs staged changes.
6. **What is HEAD?** → Ref to current commit (usually tip of current branch).
7. **Fast-forward merge?** → Branch pointer moves forward; no merge commit when linear.
8. **`git fetch` vs `git pull`?** → Fetch downloads only; pull also integrates (merge/rebase).
9. **When use `git revert` vs `git reset`?** → Revert on shared/pushed history; reset on local unpushed work.
10. **What is reflog?** → Log of HEAD movements; recover lost commits.
11. **Rebase golden rule?** → Don't rebase commits others have based work on.
12. **Purpose of `.gitignore`?** → Ignore untracked build artifacts and local files.
13. **What is `/etc`?** → System-wide configuration files.
14. **Inode vs filename?** → Inode is file identity; directory maps names → inode numbers.
15. **What does `chmod 755` mean?** → Owner rwx, group r-x, other r-x.
16. **Hard link vs symlink?** → Hard: same inode; symlink: separate file pointing to path.
17. **What is `umask 022` effect?** → New files ~644, dirs ~755 (subtract from 666/777).
18. **Pipe vs redirect?** → Pipe connects stdout→stdin of next cmd; redirect sends to file.
19. **SIGTERM vs SIGKILL?** → SIGTERM graceful; SIGKILL immediate, uncatchable.
20. **What does `$?` hold?** → Exit status of last command.
21. **Why `set -e` in scripts?** → Exit on first command failure.
22. **`grep -r` vs `find -exec grep`?** → Both search; find useful with complex file filters.
23. **Purpose of `ldd`?** → List shared libraries a binary needs.
24. **First gdb commands on segfault?** → `run`, then `bt` (backtrace).
25. **What valgrind detects?** → Memory leaks, invalid reads/writes (Memcheck).

*(Continue drilling Ch 66–69 exercise MCQs for deeper coverage.)*

---

## 5. Common Mistakes (whole week)

| Mistake | Fix |
|---------|-----|
| Commit secrets (`.env`, keys) | `.gitignore` + `git filter-repo` if already pushed; never commit secrets |
| `git add .` without reviewing | Use `git status` and `git diff` first; `git add -p` for precision |
| Force push to shared branch | Avoid `--force`; use `--force-with-lease` only when sure |
| Rebase after others pulled your branch | Merge instead; communicate before rewriting history |
| `git reset --hard` loses work | Use `stash` or `reflog` to recover |
| `rm -rf /` or wrong path | Double-check path; use `rm -i` when learning |
| Run build as root | Use normal user + `sudo` only when needed |
| `chmod 777` everything | Minimum permissions needed (usually 755 dirs, 644 files) |
| Forget `-pthread` on Linux | Add to compile/link flags for `std::thread` |
| Debug optimized `-O2` binary | Build Debug (`-g`, `-O0`) for meaningful gdb lines |

---

## 6. Top 50 Interview Questions (with brief answers)

### Git (1–25)
1. **What is Git?** — Distributed VCS tracking snapshots of a project.
2. **Git vs SVN?** — Git distributed, branching cheap, offline commits; SVN centralized, linear branches costly.
3. **Three areas of Git?** — Working tree, staging/index, repository.
4. **What happens on `git commit`?** — Creates commit object, updates branch ref, clears staged snapshot for that commit.
5. **SHA-1 of commit?** — Hash of commit object content (Git is moving to SHA-256).
6. **Merge conflict?** — Same lines edited differently; Git marks `<<<<<<<` blocks; human resolves.
7. **Cherry-pick?** — Apply specific commit's patch to current branch.
8. **Interactive rebase?** — Reorder/squash/edit commits before sharing.
9. **Git Flow vs trunk-based?** — Git Flow: long-lived branches; trunk: short branches, frequent integration to main.
10. **What is `origin`?** — Default remote name after clone.
11. **Detached HEAD?** — HEAD points to commit not a branch; commits may become unreachable.
12. **`.gitattributes`?** — Line endings, merge strategies per path.
13. **Submodules?** — Pin another repo inside yours (use sparingly; consider monorepo).
14. **Git hooks?** — Scripts on events (pre-commit lint, pre-push tests).
15. **Bisect?** — Binary search commits to find regression.
16. **Blame?** — Line-by-line last modifier (`git blame`).
17. **Stash vs commit?** — Stash for temporary WIP without committing to branch history.
18. **Signed commits?** — GPG sign for authenticity (some teams require).
19. **Shallow clone?** — `--depth 1` for CI speed; limited history.
20. **Merge vs squash merge on PR?** — Squash: one commit on main; merge: preserves branch commits.
21. **What is index?** — Same as staging area.
22. **`git clean`?** — Remove untracked files (`-fd` dangerous).
23. **Tag annotated vs lightweight?** — Annotated: release object with message/signer; lightweight: ref only.
24. **How recover deleted branch?** — `git reflog`, find commit, `git branch name SHA`.
25. **Git in CI for C++?** — Checkout, submodule init, cmake configure, build, test on push/PR.

### Linux (26–50)
26. **Linux vs kernel?** — Kernel is core; "Linux" often means kernel + GNU userspace (distro).
27. **What is a process?** — Running program instance with PID, own virtual address space.
28. **Explain FHS `/usr` vs `/usr/local`.** — `/usr` distro packages; `/usr/local` admin-installed software.
29. **What is inode exhaustion?** — Disk full of small files can run out of inodes before space.
30. **SUID bit?** — File runs as owner (e.g. `passwd`); security sensitive.
31. **Sticky bit on `/tmp`?** — Only owner can delete own files in world-writable dir.
32. **Environment variable vs shell variable?** — `export` puts var in child process environment.
33. **Shebang?** — `#!` line tells kernel which interpreter runs script.
34. **stdout vs stderr?** — fd 1 vs 2; redirect separately for logs/errors.
35. **Background job?** — `cmd &`; `jobs`, `fg`, `bg`.
36. **`nohup` purpose?** — Keep process running after terminal closes.
37. **Core dump?** — Memory snapshot on crash; enable with `ulimit -c unlimited`.
38. **`strace` use?** — Trace system calls — "where does it hang/open files?"
39. **Package manager role?** — Install deps (`apt install build-essential cmake gdb valgrind`).
40. **SSH key auth?** — Public key on server `authorized_keys`; private key local.
41. **Why most servers Linux for C++?** — Tooling, perf, containers, CI standard.
42. **`top` vs `htop`?** — Interactive process viewer; CPU/mem per process.
43. **Load average?** — Runnable + uninterruptible tasks; > cores means contention.
44. **Namespace (containers)?** — Isolate PID/network/mount — Docker builds on this.
45. **Static vs dynamic linking on Linux?** — Static: binary self-contained; dynamic: needs `.so` at runtime (`ldd`).
46. **`nm` / `objdump`?** — Inspect symbols/disassembly — link/debug issues.
47. **Journal vs `/var/log`?** — systemd `journalctl` vs traditional log files.
48. **Cron?** — Scheduled jobs (`crontab -e`).
49. **File descriptor?** — Integer handle for open file/socket/pipe.
50. **Debug segfault workflow?** — Reproduce, core or gdb, `bt`, inspect locals, fix, rebuild Debug.

---

## 7. Top Hands-On Questions (with solutions)

### H1 — First repo from scratch
```bash
mkdir hello-git && cd hello-git
git init
echo "int main(){}" > main.cpp
echo "build/" > .gitignore
git add main.cpp .gitignore
git commit -m "Initial commit"
git log --oneline
```
**Expected:** One commit on `main`.

### H2 — Create branch and merge with conflict
```bash
git switch -c feature
echo "v2" >> README.md && git add README.md && git commit -m "feature change"
git switch main
echo "main change" >> README.md && git add README.md && git commit -m "main change"
git merge feature   # conflict in README.md
# Edit file, remove conflict markers, then:
git add README.md && git commit -m "Merge feature"
```

### H3 — Recover "lost" commit with reflog
```bash
git reset --hard HEAD~1        # "oops"
git reflog                     # find SHA before reset
git reset --hard abc1234       # restore
```

### H4 — Linux permissions lab
```bash
touch secret.txt
chmod 600 secret.txt
ls -l secret.txt               # -rw------- 
chmod u+x secret.txt           # add execute for owner
```

### H5 — Build tiny C++ project on Linux
```bash
mkdir calc && cd calc
cat > main.cpp <<'EOF'
#include <iostream>
int main() { std::cout << "42\n"; }
EOF
g++ -std=c++20 -Wall -Wextra -pedantic main.cpp -o calc && ./calc
```

### H6 — grep + find pipeline
```bash
find . -name '*.cpp' -print0 | xargs -0 grep -n "main"
```

### H7 — Debug segfault with gdb
```bash
g++ -g -O0 crash.cpp -o crash
gdb -batch -ex run -ex bt ./crash
```

---

## 8. Mock Interview — Week 9

**Duration:** 50 minutes · **Format:** 25 min Git + 25 min Linux

### Part A — Git (25 min)
1. (5 min) "Explain the three trees in Git and walk through add → commit."
2. (5 min) "You pushed a bad commit to a shared branch. How do you fix it safely?"
3. (10 min) **Live:** Clone a repo, create branch, make 2 commits, open a PR description (explain what you'd write).
4. (5 min) "Merge vs rebase — when would you use each on a C++ team?"

**Scoring:** Clear object model (+2), safe undo strategy (+2), no "force push main" (+2), mentions CI/hooks (+1).

### Part B — Linux (25 min)
1. (5 min) "Explain `ls -la` output — permissions, links, owner."
2. (5 min) "How do you find which process is using port 8080?" → `ss -tlnp` / `lsof -i :8080`
3. (10 min) **Live:** Build a one-file C++ program, run under valgrind or gdb on intentional leak/segfault.
4. (5 min) "Describe your workflow SSH-ing into a build machine."

**Pass threshold:** 35/50 with no critical safety mistakes (`rm -rf /`, force push shared main).

---

## 9. Self-Assessment Checklist

- [ ] I can draw Git's three trees and object graph from memory.
- [ ] I can create branch, merge, resolve conflict, push without notes.
- [ ] I know when revert beats reset on a team repo.
- [ ] I can explain FHS top-level directories.
- [ ] I can read `ls -la` and set permissions with `chmod`.
- [ ] I can pipe grep/find to locate code and errors in logs.
- [ ] I can configure/build a CMake C++ project on Linux.
- [ ] I can get a backtrace from gdb on a crash.
- [ ] I completed all Ch 66–69 exercises.
- [ ] I passed the Week 9 mock interview aloud.

---

**Next:** Return to [`appendix/F-last-week-last-day-plan.md`](../appendix/F-last-week-last-day-plan.md) for final interview prep, or revisit weak C++ weeks via [`PROGRESS.md`](../PROGRESS.md).
