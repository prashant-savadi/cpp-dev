# Chapter 67 — Git Commands, Branching & Team Workflows

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 20–30 min | **Importance:** 9/10
>
> **Section:** S18 Git & Version Control | **Week:** 9 | **Prerequisites:** [Chapter 66 — Git Overview & Fundamentals](ch66-git-overview-fundamentals.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Branches — Parallel Lines of Work
   - 4.2 Switching Branches: switch vs checkout
   - 4.3 Merging — Fast-Forward vs Merge Commit
   - 4.4 Merge Conflicts — Detection and Resolution
   - 4.5 Remotes — fetch, pull, push
   - 4.6 Stash — Parking Uncommitted Work
   - 4.7 Undo Operations — reset, revert, reflog
   - 4.8 Rebase vs Merge
   - 4.9 Cherry-Pick Overview
   - 4.10 Pull Requests & Code Review
   - 4.11 Git Flow vs Trunk-Based Development
   - 4.12 Git in C++ CI Pipelines
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference](#6-syntax-reference)
7. [Worked Examples (Copyable Shell Commands)](#7-worked-examples-copyable-shell-commands)
8. [Step-by-Step Walkthrough](#8-step-by-step-walkthrough)
9. [Legacy Git vs Modern Git](#9-legacy-git-vs-modern-git)
10. [Cross-Tool Comparison](#10-cross-tool-comparison)
11. [Git Internals & Storage Implications](#11-git-internals--storage-implications)
12. [Performance Considerations](#12-performance-considerations)
13. [Common Mistakes](#13-common-mistakes)
14. [Best Practices & Coding Standards](#14-best-practices--coding-standards)
15. [Interview Expectations & Real Industry Usage](#15-interview-expectations--real-industry-usage)
16. [FAQs](#16-faqs)
17. [Exercises](#17-exercises)
18. [Memory Tricks](#18-memory-tricks)
19. [Summary + Pointer-Based Recap](#19-summary--pointer-based-recap)
20. [Revision Notes + Cheat Sheet](#20-revision-notes--cheat-sheet)

---

## 1. Learning Objectives

By the end of this chapter you will be able to:

- Create, list, switch, and delete **branches** with `branch` / `switch`.
- **Merge** branches and explain **fast-forward** vs **three-way merge commit**.
- Detect, read, and **resolve merge conflicts** in C++ source files.
- Configure and use **remotes** with `fetch`, `pull`, and `push`.
- **Stash** uncommitted work and restore it later.
- Undo mistakes safely with **`reset`**, **`revert`**, and **`reflog`**.
- Compare **rebase vs merge** and choose appropriately for team policy.
- Apply a single commit elsewhere with **`cherry-pick`**.
- Participate in **pull request / code review** workflows.
- Contrast **Git Flow** vs **trunk-based development**.
- Explain how **Git integrates with C++ CI** (CMake builds, tests, clang-tidy).

---

## 2. Prerequisites

- **Chapter 66** completed — object model, init/clone, add/commit/log/diff, `.gitignore`.
- A test repository (create one locally or clone a throwaway repo).
- Git 2.23+ recommended (for `switch` / `restore`).

```bash
git --version
# git version 2.43.0
```

Optional: GitHub/GitLab account for remote exercises.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

You're fixing a crash in `engine.cpp` while your teammate adds a feature in the same file. If you both edited on one line of history, you'd block each other. You need **parallel timelines** that can **rejoin** safely — and a **shared server** so the team stays synchronized.

### Analogy: parallel train tracks

| Railways | Git equivalent |
|----------|----------------|
| Main line to production city | **`main`** branch — always deployable |
| Side track for construction | **Feature branch** — isolated experiments |
| Switching tracks | **`git switch`** |
| Merging tracks back | **`git merge`** |
| Re-laying side track from a newer main point | **`git rebase`** |
| Dispatch log of every switch movement | **`reflog`** — safety net |
| Central station timetable | **Remote** (`origin`) — team's shared schedule |
| Holding freight in a siding temporarily | **`git stash`** |

**Key insight:** A branch is just a **movable name tag** on a commit — not a copy of your entire project. Creating a branch is instant because Git only moves a pointer.

---

## 4. Complete Explanation (Theory)

### 4.1 Branches — Parallel Lines of Work

A **branch** is a named ref (`refs/heads/<name>`) pointing to a commit. The default branch is usually **`main`** (formerly `master`).

```bash
git branch                    # list local branches
git branch feature-sphere     # create branch (does NOT switch)
git switch feature-sphere     # switch to it (modern)
git switch -c hotfix          # create + switch
git branch -d feature-sphere  # delete merged branch
git branch -D feature-sphere  # force delete
```

When you commit on a branch, the branch ref **advances** to the new commit. Other branches stay put.

```text
Before branch:

  main ──► C1 ──► C2

After `git switch -c feature` and one commit:

  main ──► C1 ──► C2
                      \
  feature ────────────► C3
```

### 4.2 Switching Branches: switch vs checkout

**`git switch <branch>`** (Git 2.23+) — switch branches only.

**Legacy:** `git checkout <branch>` — same effect but also overloaded for file restore.

Git refuses to switch if uncommitted changes would be **overwritten**. Options:

- Commit the changes.
- **`git stash`** them.
- **`git restore`** / discard them (if intentional).

**Detached HEAD:** checking out a raw commit hash puts you in **detached HEAD** state — commits made here aren't on any branch until you create one (`git switch -c rescue-branch`).

### 4.3 Merging — Fast-Forward vs Merge Commit

**Merge** combines two branch histories.

```bash
git switch main
git merge feature-sphere
```

**Fast-forward (FF):** If `main` hasn't moved since `feature` branched, Git just **moves `main` forward** — no merge commit.

```text
FF merge:

  Before:  main ──► C1 ──► C2
                              \
           feature ───────────► C3

  After:   main ──► C1 ──► C2 ──► C3   (feature ref may be deleted)
```

**Three-way merge (merge commit):** If both branches have new commits, Git finds the **merge base** (common ancestor) and combines changes into a new **merge commit** with two parents.

```text
Three-way merge:

  main ──► C1 ──► C2 ──► C4 ──► M (merge commit)
                \              /
  feature ───────► C3 ────────/

  M has parents C4 and C3
```

Flags:

- `--ff-only` — fail if FF not possible (safe for updating feature branches).
- `--no-ff` — always create merge commit (preserves branch topology in history).

### 4.4 Merge Conflicts — Detection and Resolution

A **conflict** occurs when Git cannot auto-merge the same region of a file — e.g., both branches changed the same lines.

```text
MERGE CONFLICT FLOW

  git merge feature
        │
        ▼
  Auto-merge files
        │
   ┌────┴────┐
   │         │
  OK      CONFLICT
   │         │
   │         ▼
   │    Mark file with <<<<<<< ======= >>>>>>>
   │         │
   │         ▼
   │    Human edits → git add resolved files
   │         │
   └────┬────┘
        ▼
  git commit (merge completes)
```

Conflict markers in a C++ file:

```cpp
int compute(int x) {
<<<<<<< HEAD
    return x * 2;       // main's version
=======
    return x + 10;      // feature's version
>>>>>>> feature-sphere
}
```

**Resolution steps:**

1. Open conflicted files; choose/combine correct code; remove markers.
2. `git add <resolved-files>`
3. `git commit` (or `git merge --continue`)

Abort if needed: `git merge --abort`

Tools: `git mergetool`, VS Code merge editor, `git diff --name-only --diff-filter=U`

### 4.5 Remotes — fetch, pull, push

A **remote** is a named URL to another repository (default: **`origin`**).

```bash
git remote -v
git remote add upstream https://github.com/original/lib.git
git fetch origin              # download objects + update remote-tracking refs
git fetch origin main         # fetch specific branch
git pull origin main          # fetch + merge (or rebase if configured)
git push origin feature-sphere  # upload commits + update remote branch
git push -u origin feature-sphere  # first push sets upstream tracking
```

**Remote-tracking branches** live under `refs/remotes/origin/*`. They mirror the remote's state *as of your last fetch* — not live.

| Command | Network? | Updates working tree? | Updates remote-tracking? |
|---------|----------|----------------------|--------------------------|
| `fetch` | Yes | No | Yes |
| `pull` | Yes | Yes (merge/rebase) | Yes |
| `push` | Yes | No | Yes (remote side) |

**Upstream tracking:** after `-u`, `git pull` / `git push` with no args use the tracked branch.

### 4.6 Stash — Parking Uncommitted Work

**Stash** saves working tree + index changes temporarily, giving you a clean tree.

```bash
git stash                     # stash tracked changes
git stash push -m "WIP engine refactor"
git stash list
git stash pop                 # apply latest + remove from stash list
git stash apply stash@{0}     # apply without removing
git stash drop stash@{0}
git stash -u                  # include untracked files
```

Use when: urgent context switch, need to pull, not ready to commit.

Stashes are **reflog-like** — not on any branch until applied and committed.

### 4.7 Undo Operations — reset, revert, reflog

Three different "undo" tools — **do not confuse them:**

| Command | What it does | Rewrites history? | Safe on shared branch? |
|---------|--------------|-------------------|------------------------|
| **`git reset`** | Moves branch pointer; optional index/working tree changes | Yes (local) | **No** if already pushed |
| **`git revert`** | Creates new commit inverse of target | No (adds commit) | **Yes** |
| **`reflog`** | Log of where HEAD/refs were | Recovery tool | N/A |

**`git reset` modes:**

```bash
git reset --soft HEAD~1    # undo commit, keep staged + working
git reset --mixed HEAD~1   # undo commit, unstage (default)
git reset --hard HEAD~1    # undo commit, discard all changes ⚠️
```

**`git revert`:**

```bash
git revert abc1234         # new commit that undoes abc1234
git revert -m 1 MERGE_SHA  # revert a merge commit (pick mainline parent)
```

**Reflog** — your safety net for 30–90 days:

```bash
git reflog
# abc1234 HEAD@{0}: commit: Add feature
# def5678 HEAD@{1}: checkout: moving from main to feature
git reset --hard HEAD@{1}   # recover "lost" commits
```

Reflog is **local only** — not pushed to remote.

### 4.8 Rebase vs Merge

**Rebase** replays your commits on top of another branch — **rewrites commit hashes**.

```bash
git switch feature
git rebase main
# feature's commits recreated on top of latest main
```

```text
Before rebase:

  main ──► C1 ──► C2 ──► C4
                \
  feature ──────► C3

After `git rebase main` (on feature):

  main ──► C1 ──► C2 ──► C4
                          \
  feature ─────────────────► C3'  (new hash, same changes)
```

| | Merge | Rebase |
|---|-------|--------|
| History | Preserves branch topology | Linear history |
| Commit hashes | Unchanged | Rewritten on rebased commits |
| Shared branches | Safe | **Never rebase pushed public history** |
| Conflicts | Once at merge | Possibly each replayed commit |
| Interview soundbite | "Records what happened" | "Pretends work happened in order" |

**Golden rule:** Rebase **local** feature branches before PR; **never rebase `main`** after others pulled it.

**Interactive rebase** (overview): `git rebase -i HEAD~3` — squash, reword, drop commits. Powerful; use before opening PR.

### 4.9 Cherry-Pick Overview

**Cherry-pick** applies **one commit's changes** onto your current branch:

```bash
git cherry-pick abc1234
git cherry-pick -x abc1234   # append "(cherry picked from commit ...)" to message
```

Use cases: backport a bugfix from `main` to a release branch; rescue a single commit from an abandoned branch.

Conflicts possible — resolve like merge, then `git cherry-pick --continue`.

### 4.10 Pull Requests & Code Review

A **Pull Request (PR)** / **Merge Request (MR)** is a platform feature (GitHub/GitLab) — not built into Git itself:

1. Push feature branch to remote.
2. Open PR: feature → `main`.
3. CI runs (build, tests).
4. Teammates **review** diff, leave comments.
5. Approve → **merge** via platform (merge commit, squash, or rebase — team policy).
6. Delete feature branch.

For C++ PRs, reviewers check: correctness, tests, API breaks, memory safety, `#include` hygiene, CMake changes, sanitizer-clean builds.

**Squash merge:** all feature commits → one commit on `main`. Clean history; loses granular commits.

### 4.11 Git Flow vs Trunk-Based Development

**Git Flow** (branching model):

- `main` — production releases
- `develop` — integration branch
- `feature/*` — branch from develop, merge back
- `release/*` — stabilize before production
- `hotfix/*` — emergency fixes from main

Heavy process; suited to scheduled releases.

**Trunk-based development (TBD):**

- Short-lived feature branches (hours–days) or commit directly to `main` behind feature flags.
- Continuous integration — `main` always green.
- Dominant at Google, Meta, many startups.

| | Git Flow | Trunk-Based |
|---|----------|-------------|
| Branch lifetime | Long | Short |
| Integration | `develop` branch | `main` directly |
| Release cadence | Scheduled | Continuous / frequent |
| Complexity | High | Low |
| C++ fit | Enterprise, embedded releases | Most modern teams |

Most C++ teams today: **trunk-based + feature branches + PR + CI**.

### 4.12 Git in C++ CI Pipelines

Typical CI triggered on `push` / PR to `main`:

```yaml
# Example GitHub Actions (.github/workflows/ci.yml) — illustrative
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Configure
        run: cmake -S . -B build -DCMAKE_CXX_STANDARD=20
      - name: Build
        run: cmake --build build -- -j$(nproc)
      - name: Test
        run: ctest --test-dir build --output-on-failure
      - name: Lint
        run: clang-tidy src/*.cpp -- -I include
```

Git's role in CI:

- **`checkout`** clones/fetches the exact commit under test.
- **Shallow clone** (`fetch-depth: 1`) speeds large repos.
- **Merge commit** on PR tests the combined result before landing.
- **Protected branches** block direct push to `main`; require green CI + review.
- **Tags** (`v1.2.0`) trigger release builds and artifact publishing.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Branch Timeline — Diverge and Merge

```text
time ───────────────────────────────────────────────────────►

main:     ●───●───●───────────────●─── M (merge)
               \                 /
feature:        ●───●───●───●───/

● = commit    M = merge commit (two parents)
```

### 5.2 Fast-Forward vs No-FF

```text
FAST-FORWARD                    NO-FF (--no-ff)

  main: A──B                      main: A──B───────M
           \                               \     /
  feat:     C──D                            C──D

  main moves to D                 M preserves "feature existed"
```

### 5.3 Remote Sync Flow

```text
  LOCAL                              REMOTE (origin)
  ┌─────────────┐                   ┌─────────────┐
  │ main        │  git push ──────► │ main        │
  │ feature     │  ───────────────► │ feature     │
  │             │ ◄──── git fetch ─ │             │
  │ origin/main │  (remote-tracking)│             │
  └─────────────┘                   └─────────────┘

  git pull = git fetch + git merge origin/main (by default)
```

### 5.4 Rebase vs Merge — Same Result, Different History

```text
MERGE on main:                 REBASE feature onto main:

      D───M                         D───C'───D'
     /   /                         /
A───B───C                       A───B───C

M merges C into D              C' D' replayed on D; linear
```

### 5.5 Reflog Safety Net

```text
  You: git reset --hard HEAD~3  (oops!)
         │
         ▼
  Commits "gone" from branch view
         │
         ▼
  git reflog  →  find old HEAD@{n}
         │
         ▼
  git reset --hard HEAD@{n}  →  recovered
```

---

## 6. Syntax Reference

| Command | Purpose |
|---------|---------|
| `git branch` | List/create/delete branches |
| `git switch <br>` | Switch branch |
| `git switch -c <br>` | Create + switch |
| `git merge <br>` | Merge branch into current |
| `git merge --abort` | Cancel conflicted merge |
| `git fetch [<remote>]` | Download remote objects |
| `git pull` | Fetch + integrate |
| `git push [<remote> [<branch>]]` | Upload commits |
| `git stash` | Save WIP |
| `git reset [--soft\|--mixed\|--hard]` | Move branch ref |
| `git revert <commit>` | Inverse commit |
| `git reflog` | Reference history |
| `git rebase <base>` | Replay commits |
| `git rebase -i` | Interactive rebase |
| `git cherry-pick <commit>` | Apply one commit |
| `git log --graph --oneline --all` | Visual history |

---

## 7. Worked Examples (Copyable Shell Commands)

### Example 1 — Branch, commit, FF merge

```bash
mkdir merge-demo && cd merge-demo
git init
echo "v1" > app.cpp && git add app.cpp && git commit -m "Initial"
git switch -c feature
echo "v2" >> app.cpp && git add app.cpp && git commit -m "Feature work"
git switch main
git merge feature
git log --oneline --graph
```

Expected:

```text
* def5678 Feature work
* abc1234 Initial
```

(Fast-forward — no merge commit.)

### Example 2 — Three-way merge with `--no-ff`

```bash
# Continue from Example 1, reset for clarity:
git init
echo "base" > lib.cpp && git add lib.cpp && git commit -m "Base"
git switch -c feature
echo "feature" >> lib.cpp && git commit -am "On feature"
git switch main
echo "main" >> lib.cpp && git commit -am "On main"
git merge --no-ff feature -m "Merge feature into main"
git log --oneline --graph
```

Expected graph shows a merge commit with two parents.

### Example 3 — Induce and resolve conflict

```bash
git init
echo "int x = 1;" > calc.cpp && git add calc.cpp && git commit -m "Init"
git switch -c branch-a
echo "int x = 10;" > calc.cpp && git commit -am "A sets 10"
git switch main
git switch -c branch-b
echo "int x = 99;" > calc.cpp && git commit -am "B sets 99"
git switch main
git merge branch-a
git merge branch-b   # CONFLICT
```

Expected:

```text
Auto-merging calc.cpp
CONFLICT (content): Merge conflict in calc.cpp
Automatic merge failed; fix conflicts and then commit the result.
```

Edit `calc.cpp`, resolve, then:

```bash
git add calc.cpp
git commit -m "Resolve conflict: keep 99"
```

### Example 4 — Stash workflow

```bash
echo "wip" >> calc.cpp
git stash push -m "unfinished calc work"
git status   # clean
git stash list
git stash pop
git status   # modified calc.cpp again
```

### Example 5 — Reflog recovery

```bash
git commit -am "Important work"
BEFORE=$(git rev-parse HEAD)
git reset --hard HEAD~1
git log --oneline   # commit gone
git reflog | head -3
git reset --hard $BEFORE   # or HEAD@{1}
git log --oneline   # recovered
```

### Example 6 — Rebase feature onto updated main

```bash
git init
echo "1" > f.cpp && git add f.cpp && git commit -m "C1"
git switch -c feat
echo "2" >> f.cpp && git commit -am "C2 feat"
git switch main
echo "m" >> f.cpp && git commit -am "C3 main"
git switch feat
git rebase main
git log --oneline --graph --all
```

Feature commits now sit on top of main's latest.

### Example 7 — Cherry-pick a fix

```bash
# On main, make fix commit FIX_SHA
git switch -c release-1.0
git cherry-pick FIX_SHA
git log --oneline -2
```

---

## 8. Step-by-Step Walkthrough

**Scenario:** Team workflow — feature branch, push, conflict with main, resolve, continue.

**Setup:**

```bash
mkdir team-demo && cd team-demo
git init
echo "int main(){return 0;}" > main.cpp
git add main.cpp && git commit -m "Initial main"
git remote add origin git@github.com:YOU/team-demo.git  # or skip push if no remote
```

**Step 1 — Create feature branch:**

```bash
git switch -c add-greeting
echo '#include <iostream>' > main.cpp
echo 'int main(){ std::cout << "Hi\n"; }' > main.cpp
git commit -am "Add greeting to main"
```

**Step 2 — Simulate teammate updating main:**

```bash
git switch main
echo '// logging hook' >> main.cpp
git commit -am "Add logging hook on main"
```

**Step 3 — Merge main into feature (update before PR):**

```bash
git switch add-greeting
git merge main
```

If conflict in `main.cpp`:

```bash
git status   # both modified
# Edit main.cpp — keep BOTH greeting and logging hook
git add main.cpp
git commit -m "Merge main into add-greeting"
```

**Step 4 — Push and open PR (if remote exists):**

```bash
git push -u origin add-greeting
# Open PR: add-greeting → main on GitHub
```

**Step 5 — After review, merge on platform (or locally):**

```bash
git switch main
git merge add-greeting
git branch -d add-greeting
git log --oneline --graph -5
```

You have practiced: branch → parallel work → merge → conflict resolution → integration.

---

## 9. Legacy Git vs Modern Git

| Task | Legacy | Modern |
|------|--------|--------|
| Switch branch | `git checkout feature` | `git switch feature` |
| Create + switch | `git checkout -b feature` | `git switch -c feature` |
| Restore file | `git checkout -- file.cpp` | `git restore file.cpp` |
| Pull rebase | manual `fetch` + `rebase` | `git pull --rebase` |
| Default merge on PR | merge commit only | squash/rebase options on GitHub |
| Remote default branch | `master` | `main` |
| Credential helper | wincred/store | Git Credential Manager |
| `git branch -r` | list remote-tracking | still valid; also `git branch -a` |

**`git pull` defaults:** out of box, `pull` = fetch + merge. Many teams configure:

```bash
git config pull.rebase true   # fetch + rebase instead
```

---

## 10. Cross-Tool Comparison

| Aspect | Git | SVN | Mercurial |
|--------|-----|-----|-----------|
| Branch creation | Instant (ref) | Copy directory URL | Instant |
| Merge tracking | Commit graph | Mergeinfo metadata | Similar to Git |
| Rebase | First-class | No native rebase | `rebase` extension |
| Stash | Built-in | `svn shelve` (1.10+) | Similar |
| Cherry-pick | Built-in | `svn merge -c REV` | Built-in |
| PR workflow | GitHub/GitLab native | External tools | Phabricator (historical) |
| Conflict markers | `<<<<<<<` | Similar | Similar |
| Reflog | Yes (local) | Limited | Similar |

---

## 11. Git Internals & Storage Implications

### Merge commits store two parents

```bash
git cat-file -p HEAD   # after merge
# parent <hash1>
# parent <hash2>
```

### Rebase creates new commits

Old commits become unreachable but survive in reflog until garbage-collected.

### Push transfers objects

`git push` sends commits (and their trees/blobs) the remote lacks. It updates remote refs atomically — push rejected if non-FF and you lack permission to force.

### Force push danger

`git push --force` overwrites remote history. Destroys teammates' work if they've based on old commits. Use `--force-with-lease` (checks remote hasn't moved unexpectedly).

---

## 12. Performance Considerations

| Operation | Cost | Tip |
|-----------|------|-----|
| `git fetch` | Network-bound | Fetch often; push when ready |
| `git merge` | Proportional to diff size | Merge main into feature frequently |
| `git rebase` | Replays N commits | Conflicts repeat — prefer merge for long branches |
| `git stash` | Fast | Don't stash binary build artifacts |
| Shallow CI clone | Faster | `fetch-depth: 1` in Actions |
| Large file merge | Slow | Git LFS; don't commit binaries |

**C++ monorepo tip:** merge `main` into your branch daily to reduce conflict size in `CMakeLists.txt` and generated headers.

---

## 13. Common Mistakes

- **Merging without updating feature branch first** — huge conflicts at PR time. Fix: `git merge main` or `git rebase main` regularly.
- **`git reset --hard` on shared branch after push** — orphans teammates. Fix: `git revert` for public history.
- **Rebasing pushed branches** — duplicates commits for everyone. Fix: rebase only local/unshared commits.
- **Force push to `main`** — catastrophic. Fix: branch protection; use `--force-with-lease` only on your feature branch.
- **Ignoring merge conflicts** — committing markers `<<<<<<<` into source. Fix: CI + careful review; compile before commit.
- **`git pull` without understanding merge vs rebase** — surprise merge commits. Fix: configure `pull.rebase` or use explicit `fetch` + `merge`.
- **Stashing too long** — forgotten stashes cause confusion. Fix: `git stash list`; pop when resuming.
- **Deleting branch before merge** — lost work unless reflog/cherry-pick. Fix: confirm merged with `git branch --merged`.
- **Cherry-pick without `-x`** on release branches — unclear provenance. Fix: `-x` flag or reference ticket in message.
- **Not setting upstream** — `git push` fails or pushes wrong branch. Fix: `git push -u origin feature` first time.

---

## 14. Best Practices & Coding Standards

- **Short-lived feature branches** — days, not months.
- **Merge or rebase `main` into feature before PR** — minimize conflicts.
- **One PR = one logical change** — easier review for C++ diffs.
- **Require green CI** before merge — build + tests + sanitizers.
- **Protected `main`** — no direct push; PR + approval required.
- **Delete merged branches** — reduce clutter (`git branch -d`).
- **Use `--force-with-lease`**, never bare `--force` on shared remotes.
- **Prefer `revert` over `reset`** on shared branches.
- **Write PR descriptions** — what, why, how tested (`ctest`, manual scenario).
- **Sign tags for releases** — `git tag -s v1.0.0`.

---

## 15. Interview Expectations & Real Industry Usage

**Common interview questions:**

- "Rebase vs merge?" — linear history vs preserved topology; never rebase shared.
- "How do you resolve a merge conflict?" — edit markers, add, commit; tools.
- "Difference between reset and revert?" — reset moves ref (local); revert adds inverse commit (safe public).
- "What is reflog?" — local recovery journal for HEAD movements.
- "Walk me through your daily Git workflow." — pull/fetch, branch, commit, push, PR, review, merge.
- "What happens during `git push`?" — upload objects, update remote ref, reject if non-FF.
- "Git Flow vs trunk-based?" — trade-offs; most modern C++ shops trunk-based.
- "How does CI use Git?" — checkout commit, shallow clone, PR merge test, protected branches.

**Industry reality:**

- PR-based review is mandatory at virtually all serious C++ shops.
- Squash-merge to `main` is common for clean history.
- Release branches still exist for long-support products (games, embedded).
- Monorepos use sparse checkout + CI path filters.

---

## 16. FAQs

**Q: Should I merge or rebase my feature onto main?**
A: Team policy. Rebase → cleaner log; merge → safer/easier for beginners. Never rebase commits others have pulled.

**Q: What is `--force-with-lease`?**
A: Force push only if remote ref matches your last fetch — prevents overwriting unseen teammate pushes.

**Q: Can I undo a merge?**
A: Before push: `git reset --hard HEAD~1`. After push: `git revert -m 1 <merge-commit>`.

**Q: Why does `git pull` create a merge commit I didn't want?**
A: Default pull merges. Use `git pull --rebase` or fetch + rebase explicitly.

**Q: What's the difference between `origin/main` and `main`?**
A: `main` is your local branch. `origin/main` is your last-fetched snapshot of the remote's `main`. They diverge until you fetch/merge/push.

**Q: How long does reflog keep entries?**
A: Default ~90 days for unreachable commits; longer for reachable. Local only.

**Q: Squash merge vs rebase?**
A: Both yield linear history on main. Squash happens at merge time on platform; rebase happens locally before merge. Squash loses intermediate commit messages unless edited.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A Git branch is:
   A) A copy of all files B) A pointer to a commit C) A remote server D) A stash entry
2. Fast-forward merge happens when:
   A) There are conflicts B) Target branch hasn't diverged C) Always D) Never on main
3. `git fetch` updates:
   A) Working tree immediately B) Remote-tracking refs C) Nothing locally D) Only tags
4. `git pull` is equivalent to:
   A) push + fetch B) fetch + merge (by default) C) clone D) stash pop
5. Merge conflicts are marked with:
   A) `[[[[[` B) `<<<<<<<` / `=======` / `>>>>>>>` C) `/* conflict */` D) `@merge@`
6. `git stash` saves:
   A) Commits B) Uncommitted changes C) Remote URLs D) Tags only
7. `git reset --hard` affects:
   A) Remote branch B) Working tree, index, and branch ref C) Only log messages D) Nothing destructive
8. Safe undo on pushed shared `main`:
   A) `git reset --hard` B) `git revert` C) `git push --force` D) Delete `.git`
9. Reflog is stored:
   A) On GitHub B) Locally C) In every clone automatically synced D) Only on tags
10. Rebase on a shared pushed branch is bad because:
    A) It's slower B) It rewrites history others may depend on C) It deletes `.gitignore` D) It's impossible
11. `git cherry-pick` applies:
    A) Entire branch B) One commit's changes C) Stash entries D) Remote config
12. `--force-with-lease` is safer than `--force` because:
    A) It's faster B) It checks remote hasn't changed unexpectedly C) It merges first D) It stashes automatically
13. `origin/main` is:
    A) Your local main B) Remote-tracking branch C) A tag D) The staging area
14. Git Flow's long-lived integration branch is typically:
    A) `hotfix` B) `develop` C) `stash` D) `reflog`
15. Trunk-based development favors:
    A) Long feature branches B) Short branches + frequent integration to main C) No CI D) No code review
16. First push of a branch should use:
    A) `git push --force` B) `git push -u origin branch` C) `git fetch` D) `git clone`
17. `git merge --abort`:
    A) Deletes the repo B) Cancels in-progress conflicted merge C) Pushes to remote D) Creates a tag
18. Interactive rebase uses flag:
    A) `-i` B) `-f` C) `--graph` D) `--no-ff`
19. Protected branch rules typically:
    A) Allow force push to main B) Require PR + passing CI C) Disable fetch D) Delete reflog
20. In C++ CI, `actions/checkout` provides:
    A) Compiler B) Repository at specific commit C) CMake D) Docker only

### 17.2 Output Prediction (10)

Repo: `main` has commits A→B. Branch `feat` created at B, commits C→D. `main` also got commit E. Predict `git log --oneline --graph` after each:

1. On `feat` before any merge/rebase:
2. `git switch main && git merge feat` (FF not possible):
3. After merge completes (merge commit M):
4. `git switch feat && git rebase main` (instead of merge):
5. `git stash` with dirty `file.txt`, then `git status`:
6. `git reset --soft HEAD~1` after one commit (file was staged):
7. `git revert HEAD` on commit that added `bad.cpp`:
8. `git fetch origin` only — local `main` behind `origin/main`:
9. `git branch --merged main` includes `feat` after FF merge of feat into main:
10. Failed merge with conflict — `git status` (before resolution):

### 17.3 Debugging (10)

Fix the broken Git state.

1. User on `main` runs `git merge feature`, gets conflicts, runs `git switch main` — Git says "you have unmerged paths."
2. After bad merge, user ran `git push --force` to `main`; team furious. What should they have done?
3. `git pull` creates endless merge commits on a feature branch tracking `origin/feature`.
4. User rebased `feature` that was already pushed; now `git push` rejected. Safe fix?
5. Merge conflict markers committed to `engine.cpp`; build fails with syntax errors.
6. `git stash pop` causes conflicts; stash entry disappeared but work half-applied.
7. User deleted local `feature` branch before merging; commits only on that branch, unpushed.
8. `git cherry-pick` stopped with conflict; user ran `git cherry-pick --abort` but expected changes to remain.
9. CI builds PR but tests old code — checkout step missing or wrong ref.
10. Two developers push same branch simultaneously — second push rejected non-FF.

### 17.4 Hands-On / Coding Scenarios (10)

1. Create repo with 3 branches; FF-merge one; `--no-ff` merge another; draw graphs.
2. Induce conflict in a `.cpp` file; resolve preserving both sides' intent; complete merge.
3. Stash changes, switch branch, pop stash, commit.
4. Use reflog to recover after accidental `git reset --hard HEAD~2`.
5. Rebase feature onto main with 3 commits; resolve one conflict mid-rebase.
6. Cherry-pick a bugfix commit from `main` onto a `release-1.0` branch.
7. Configure `git pull --rebase` globally; demonstrate difference from merge pull.
8. Simulate PR workflow locally with two clones (bare remote optional) or `git worktree`.
9. Write a minimal GitHub Actions YAML that builds a C++ CMake project on PR.
10. Run `git log --graph --oneline --all` on a repo with merge + rebase; explain every line.

### 17.5 Advanced (5)

1. Revert a merge commit with `git revert -m 1`; explain parent numbering.
2. Use `git rebase -i` to squash 5 WIP commits into one before PR.
3. Demonstrate `--force-with-lease` failing when remote moves unexpectedly.
4. Set up `pre-push` hook that runs `ctest` before allowing push.
5. Explain `git worktree` for building `main` while developing on feature simultaneously.

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Rebase vs merge — when and why?" *Expected: linear vs topology; golden rule on shared branches.*
2. **(Meta)** "Your PR has conflicts with main. Steps?" *Expected: fetch/merge or rebase main into branch, resolve, push, CI.*
3. **(Game studio)** "We maintain `release-1.x` for 2 years. How does Git support backports?" *Expected: cherry-pick, release branches, tags.*
4. **(HFT/Finance)** "Someone force-pushed main. Recovery?" *Expected: reflog on pusher's machine, remote backup, revert commits, branch protection prevention.*
5. **(Embedded)** "Git Flow vs trunk for firmware with quarterly releases?" *Expected: trade-offs; hotfix branches; tag releases.*

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-B, 4-B, 5-B, 6-B, 7-B, 8-B, 9-B, 10-B, 11-B, 12-B, 13-B, 14-B, 15-B, 16-B, 17-B, 18-A, 19-B, 20-B.

**Output Prediction:**
1. Graph shows `main` at B→E (or E off B) and `feat` at B→C→D.
2. Merge in progress or conflict if same files changed; else merge commit starting.
3. Graph: E and D converge at merge commit M with two parents.
4. Linear: E then C' then D' on feat; no merge commit on main.
5. `working tree clean`; `git stash list` shows stash entry.
6. Commit gone; changes still staged; `git status` shows "Changes to be committed."
7. New revert commit; `bad.cpp` removed; history preserved.
8. Local `main` unchanged; `origin/main` updated in refs/remotes.
9. `feat` listed (if merged into main and not deleted).
10. `You have unmerged paths` / both modified with conflict markers.

**Debugging:**
1. Cannot switch during merge. Fix: `git merge --continue` after resolve, or `git merge --abort`.
2. Should use `git revert` or revert the force-pushed commits; restore from reflog/backup; enable branch protection.
3. Configure `pull.rebase true` or use `fetch` + `rebase`; avoid merging origin into feature repeatedly without need.
4. `git push --force-with-lease` to update remote feature **only if** team agrees; or create new branch from rebased commits; never force main.
5. Revert the bad commit or amend if unpushed; fix conflict markers; add pre-commit hook to grep for `<<<<<<<`.
6. Resolve conflicts manually; stash may be gone — use `git fsck` / reflog if needed; `git stash apply` keeps stash if pop failed mid-way in older Git — check `stash list`.
7. `git reflog` or `git fsck --lost-found` to find commits; `git branch recovery <sha>`.
8. `--abort` cancels cherry-pick entirely — expected. Re-run cherry-pick and resolve, or merge instead.
9. Fix checkout action to use PR merge ref or `ref: ${{ github.sha }}`.
10. Second developer: `git pull --rebase` then push; coordinate to avoid race.

**Hands-On (verification):**
1. FF graph is linear; `--no-ff` shows diamond merge.
2. No conflict markers in file; merge commit exists.
3. Stash list empty after pop; commit on correct branch.
4. Reflog shows reset; recovery restores commits.
5. Linear history on feature after rebase.
6. Same patch on release branch; new commit hash.
7. Pull with rebase avoids merge commit on feature update.
8. Two worktrees or clones demonstrate push/pull/merge.
9. Valid YAML with checkout, cmake, build, test steps.
10. Student explains merges (two parents) vs rebase (linear replay).

**Advanced (sketches):**
1. `-m 1` selects first parent (mainline); revert adds inverse merge.
2. `pick` first, `squash` others; edit message in editor.
3. Second push fails if someone else pushed — lease protects remote.
4. Hook script: `#!/bin/sh; ctest --test-dir build || exit 1`.
5. `git worktree add ../build-main main` — second directory, same repo, different branch checked out.

**Scenario answers:** align with §4.8, §4.10, §4.11, §13–15.

---

## 18. Memory Tricks

- **"Fetch First, Fight Later"** — `git fetch` before merging/rebase to see remote state.
- **"Merge = Merge stories; Rebase = Re-stack chapters"**
- **"Public Revert, Private Reset"** — shared vs local undo.
- **"Reflog = Rewind button"** — local only, ~90 days.
- **"Lease before Force"** — `--force-with-lease` not `--force`.
- **"Conflict markers = STOP sign"** — never commit `<<<<<<<`.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Branches are movable refs enabling parallel development. **Merge** joins histories via fast-forward or a merge commit; **conflicts** require manual resolution. **Remotes** synchronize clones via **fetch** (download) and **push** (upload); **pull** combines fetch with integration. **Stash** temporarily shelves WIP. **Reset** moves refs (destructive on shared branches); **revert** adds safe inverse commits; **reflog** recovers lost work locally. **Rebase** replays commits for linear history — never on shared pushed branches. **Cherry-pick** ports single commits. Team workflow centers on **PRs + CI + review**. Most C++ teams prefer **trunk-based** with short feature branches over heavy **Git Flow**.

**Pointer-based recap:**
- → **Branch** = ref to commit; `switch -c` to create.
- → **FF merge** = pointer move; **3-way** = merge commit with 2 parents.
- → **Conflicts:** edit → `git add` → commit (or `--abort`).
- → **fetch** / **push** / **pull** = sync with remote.
- → **stash** = temporary WIP storage.
- → **reset** (local undo) vs **revert** (public safe) vs **reflog** (recovery).
- → **Rebase** = linear history; **never** on shared pushed commits.
- → **PR + CI** = modern C++ team standard.
- → **Trunk-based** > Git Flow for most teams today.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── GIT WORKFLOWS CHEAT SHEET ──────────────────────────┐
│ BRANCH:  git switch -c feat │ git merge feat │ git branch -d feat         │
│ MERGE:   FF if linear │ --no-ff preserves branch │ conflicts → edit/add   │
│ REMOTE:  fetch (download) │ push (upload) │ pull = fetch + merge/rebase    │
│ STASH:   git stash │ pop │ list                                           │
│ UNDO:    reset (--soft/mixed/hard) local │ revert public │ reflog recover  │
│ REBASE:  replay on base — LOCAL ONLY before share │ pull --rebase         │
│ CHERRY:  git cherry-pick <sha>                                            │
│ PR FLOW: branch → push -u → PR → CI green → review → merge → delete branch│
│ SAFETY:  --force-with-lease │ protect main │ never rebase shared main     │
│ CI:      checkout @ commit → cmake → build → ctest → clang-tidy           │
│ MODELS:  trunk-based (common) vs Git Flow (scheduled releases)            │
└───────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *FF merge* = target unchanged since branch point.
- *fetch vs pull* = fetch downloads; pull also integrates.
- *reset vs revert* = reset moves ref; revert adds inverse commit.
- *Rebase shared branch* = never.
- *reflog* = local HEAD history for recovery.

---

*End of Chapter 67. Next: [Chapter 68 — Linux Overview, Filesystem & Permissions](ch68-linux-overview-filesystem.md).*
