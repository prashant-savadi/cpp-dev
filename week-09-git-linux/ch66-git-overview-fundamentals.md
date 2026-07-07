# Chapter 66 — Git Overview & Fundamentals

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S18 Git & Version Control | **Week:** 9 | **Prerequisites:** Basic command-line comfort. No prior Git knowledge assumed.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Why Version Control Exists
   - 4.2 Centralized vs Distributed VCS
   - 4.3 Git's Object Model (Blob, Tree, Commit, Ref)
   - 4.4 Repository Anatomy — The `.git` Directory
   - 4.5 Creating a Repository: `init` and `clone`
   - 4.6 Working Tree, Staging Area, and HEAD
   - 4.7 Essential Commands: status, add, commit, log, diff, show
   - 4.8 `.gitignore` — Keeping Noise Out
   - 4.9 Your First Commits — End-to-End Workflow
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

- Explain **why version control exists** and what problems it solves for C++ teams.
- Contrast **centralized** (SVN, Perforce) and **distributed** (Git, Mercurial) VCS architectures.
- Describe Git's **object model**: blobs, trees, commits, and refs — and how they connect.
- Navigate the **`.git` directory** and explain what `HEAD`, the index, and refs mean.
- Create a repo with **`git init`** or copy one with **`git clone`**.
- Distinguish the **working tree**, **staging area (index)**, and **commit history**.
- Use **`status`**, **`add`**, **`commit`**, **`log`**, **`diff`**, and **`show`** confidently.
- Write a practical **`.gitignore`** for C++/CMake projects.
- Execute a complete **first-commits workflow** from empty directory to meaningful history.

---

## 2. Prerequisites

- A terminal: **Git Bash** (Windows), **WSL**, macOS Terminal, or native Linux.
- Git installed. Verify with:

```bash
git --version
# git version 2.43.0   (any 2.x is fine)
```

- Basic file operations (`cd`, `mkdir`, `ls`/`dir`, a text editor).
- **No prior Git experience required.** Every term is defined here the first time it appears.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

You edit `engine.cpp`. It compiles. You refactor `engine.cpp`. It breaks. You wish you could go back to yesterday's version — but you overwrote the file. Your teammate also edited `engine.cpp` on their machine. Who has the "real" version? How do you merge both changes without losing work?

**Version control** answers: *save every meaningful snapshot of your project, label them, compare them, merge them, and share them safely.*

### Analogy: a photographer's contact sheet

| Photography | Git equivalent |
|-------------|----------------|
| Raw photo files on disk | **Working tree** — files you edit right now |
| Selecting shots to print | **Staging** (`git add`) — choosing what goes in the next snapshot |
| A printed contact sheet with a date stamp | **Commit** — a permanent, labeled snapshot |
| A binder of contact sheets in chronological order | **Commit history** — the chain of snapshots |
| A sticky note saying "current roll is #7" | **HEAD** — pointer to where you are now |
| A locked archive room with every negative ever taken | **`.git/objects`** — Git's content-addressed storage |

Two insights fall out immediately:

1. **Git stores snapshots of content, not diffs.** Each commit is a full picture of your project at one moment (implemented efficiently via object sharing — see §4.3).
2. **You choose what goes into each snapshot.** Unstaged edits stay in your working tree until you explicitly `git add` them. This two-step commit is deliberate, not a bug.

Hold onto insight #2 — it explains why `git status` always shows two lists: "Changes to be committed" vs "Changes not staged."

---

## 4. Complete Explanation (Theory)

### 4.1 Why Version Control Exists

Without VCS, teams rely on ad-hoc backups (`engine.cpp.bak`, `engine_final_v3.cpp`). Problems multiply:

| Problem | Without VCS | With Git |
|---------|-------------|----------|
| Accidental overwrite | Lost forever | `git checkout` / `git restore` |
| "Who changed this line?" | Email archaeology | `git blame`, `git log -p` |
| Parallel feature work | Copy entire folder | Branches (Ch 67) |
| Code review | Paste diffs in chat | Pull requests with structured diffs |
| Reproducible builds | "Works on my machine" | Tag a commit → CI builds exact source |

For C++ engineers specifically, VCS integrates with **CI pipelines** that compile with `-Wall -Wextra`, run tests, and block merges on failure. The commit hash becomes a reproducible artifact identifier.

### 4.2 Centralized vs Distributed VCS

**Centralized VCS (CVCS)** — e.g., **Subversion (SVN)**, CVS, older Perforce workflows:

- One **central server** holds the authoritative history.
- Your checkout is mostly a **working copy**; many operations (log, diff against old versions, branch creation) require network access.
- If the server dies, history may be lost unless backups exist.

**Distributed VCS (DVCS)** — e.g., **Git**, **Mercurial**:

- Every clone is a **full copy** of the repository (all branches, all history, all objects).
- Most operations are **local**: commit, log, diff, branch, merge — no network needed.
- Remotes (GitHub, GitLab, Bitbucket) are **peers** you synchronize with via `fetch`/`push`.
- Offline work is first-class: commit on a plane, push when you land.

```text
CENTRALIZED (SVN)                    DISTRIBUTED (Git)

   [ Server ]                           [ GitHub remote ]
   full history                         full history
       │                                    ▲   ▲
       │ checkout                           │   │ push/fetch
       ▼                                    │   │
   [ Client A ]                      [ Clone A ] [ Clone B ]
   working copy only                 full history  full history
                                     local commits local commits
```

**Why Git won in industry:** speed on local operations, cheap branching, strong merging, and hosting platforms (GitHub) built on it. C++ open-source projects (LLVM, Boost, Qt) and virtually all tech companies standardize on Git.

### 4.3 Git's Object Model (Blob, Tree, Commit, Ref)

Git is **not** a simple "folder of numbered backups." Under the hood it is a **content-addressed object database**. Every piece of stored data gets a **SHA-1 hash** (40 hex chars; Git is migrating to SHA-256) computed from its *content*. Change one byte → different hash → new object.

Four fundamental object types:

| Type | Stores | Analogy |
|------|--------|---------|
| **Blob** | Raw file content (no filename) | The text inside `main.cpp` |
| **Tree** | Directory listing: names → blob/tree hashes | A folder's contents table |
| **Commit** | Snapshot metadata: tree hash, parent(s), author, message | A labeled snapshot with a timestamp |
| **Tag** | Named pointer to a commit (optional GPG signature) | A release label like `v1.0.0` |

**Refs** (references) are **human-readable names** that point to commits:

- **`HEAD`** — where you are *right now* (usually points to a branch name, which points to a commit).
- **Branches** — movable refs like `refs/heads/main`.
- **Remotes** — refs like `refs/remotes/origin/main` tracking a remote branch.

```text
OBJECT GRAPH (simplified)

  ref: main ──► commit C3  "Add CMakeLists.txt"
                    │
                    │ tree
                    ▼
                 tree T3
                /        \
         blob(main.cpp)  tree(src/)
                              │
                         blob(engine.cpp)

  commit C3 ──parent──► commit C2 ──parent──► commit C1 (root)
```

**Key properties:**

- Objects are **immutable**. "Changing" a file creates a new blob; "amending" a commit creates a new commit object.
- Identical content → **identical hash** → stored once (deduplication).
- A commit points to a **tree** representing the entire project root at that moment.

Inspect objects yourself:

```bash
git cat-file -t <hash>    # type: blob, tree, commit, tag
git cat-file -p <hash>    # pretty-print contents
```

### 4.4 Repository Anatomy — The `.git` Directory

When you `git init`, Git creates a hidden **`.git`** directory. This *is* the repository; everything else is your **working tree**.

```text
my-project/
├── .git/                  ← THE repository
│   ├── HEAD               ← "ref: refs/heads/main" (symbolic ref)
│   ├── config             ← repo settings, remotes
│   ├── objects/           ← all blobs, trees, commits (compressed)
│   │   ├── pack/          ← packed objects for efficiency
│   │   └── info/
│   ├── refs/
│   │   ├── heads/         ← local branch tips (main, feature-x)
│   │   ├── tags/          ← tag refs
│   │   └── remotes/       ← remote-tracking branches
│   ├── index              ← staging area (binary)
│   ├── logs/              ← reflog of ref movements
│   └── hooks/             ← scripts run on events (pre-commit, etc.)
├── src/
│   └── main.cpp           ← working tree files
├── CMakeLists.txt
└── .gitignore
```

| Path | Purpose |
|------|---------|
| `objects/` | Content store — the heart of Git |
| `index` | Staging area — what the *next* commit will contain |
| `HEAD` | Current checkout position |
| `refs/heads/*` | Branch pointers |
| `config` | `[remote "origin"]`, user settings for this repo |

The working tree files are **not** special to Git — they are normal files on disk. Git tracks them by comparing working tree ↔ index ↔ last commit.

### 4.5 Creating a Repository: `init` and `clone`

**`git init`** — create a new, empty repository:

```bash
mkdir my-cpp-app && cd my-cpp-app
git init
# Initialized empty Git repository in .../my-cpp-app/.git/
```

Use this when starting a project from scratch.

**`git clone <url>`** — copy an existing repository (full history):

```bash
git clone https://github.com/example/cpp-lib.git
cd cpp-lib
```

Clone creates the working tree *and* `.git`, sets up a remote named **`origin`**, and checks out the default branch (usually `main`).

| Command | Creates `.git`? | Gets history? | Sets remote? |
|---------|-----------------|---------------|--------------|
| `git init` | Yes (empty) | No | No |
| `git clone URL` | Yes (full) | Yes | Yes (`origin`) |

### 4.6 Working Tree, Staging Area, and HEAD

Three trees Git compares on every operation:

```text
┌─────────────┐    git add     ┌─────────────┐   git commit   ┌─────────────┐
│  WORKING    │ ────────────► │   STAGING   │ ─────────────► │   REPO      │
│  TREE       │               │   (INDEX)   │                │  (commits)  │
│             │ ◄──────────── │             │                │             │
│ Files you   │  git restore  │ Next commit │                │ Permanent   │
│ edit in IDE │  --staged     │ snapshot    │                │ history     │
└─────────────┘               └─────────────┘                └─────────────┘
       ▲                                                            │
       │                       HEAD points here ────────────────────┘
       │                       (usually via a branch ref)
       └──────── git restore / git checkout ────────────────────────┘
```

- **Working tree:** files on disk you see in your editor.
- **Staging area (index):** a intermediate snapshot — *what will go into the next commit*.
- **HEAD:** pointer to the current commit (via branch). "Where am I in history?"

Why staging exists: you can edit five files but commit only two, with a focused message. Essential for clean, reviewable history.

### 4.7 Essential Commands: status, add, commit, log, diff, show

**`git status`** — shows the state of working tree vs index vs HEAD:

```bash
git status
# On branch main
# Changes not staged for commit:
#   modified:   src/engine.cpp
# Untracked files:
#   build/
```

Three file states: **untracked**, **modified** (tracked but changed), **staged** (in index, ready to commit).

**`git add`** — stage changes:

```bash
git add src/engine.cpp    # one file
git add src/              # directory
git add -p src/engine.cpp # interactive hunks
git add -A                # all changes (careful)
```

**`git commit`** — snapshot staged content:

```bash
git commit -m "Fix off-by-one in engine loop"
# [main abc1234] Fix off-by-one in engine loop
#  1 file changed, 2 insertions(+), 1 deletion(-)
```

**`git log`** — view history:

```bash
git log --oneline --graph --decorate -10
# * abc1234 (HEAD -> main) Fix off-by-one in engine loop
# * def5678 Initial commit
```

**`git diff`** — show differences:

```bash
git diff              # working tree vs staging
git diff --staged     # staging vs last commit
git diff HEAD         # working tree vs last commit
git diff abc1234 def5678  # between two commits
```

**`git show`** — display a commit (metadata + patch):

```bash
git show HEAD
git show abc1234 --stat
```

### 4.8 `.gitignore` — Keeping Noise Out

`.gitignore` tells Git which paths to **never track**. Place it in the repo root (and optionally subdirectories).

Example for a C++/CMake project:

```gitignore
# Build artifacts
build/
cmake-build-*/
out/
*.o
*.obj
*.exe
*.dll
*.so
*.dylib
*.a
*.lib

# IDE
.vs/
.vscode/
*.user
.idea/

# Generated
compile_commands.json
CMakeCache.txt
CMakeFiles/

# OS junk
.DS_Store
Thumbs.db
```

Rules:

- Patterns are relative to the `.gitignore` file location.
- `*.o` ignores all `.o` files in that directory and below.
- `!important.o` negates ignore (re-include).
- Already-tracked files are **not** untracked by adding to `.gitignore` — you must `git rm --cached <file>` first.

### 4.9 Your First Commits — End-to-End Workflow

Standard workflow for a new C++ project:

```bash
# 1. Create and enter project directory
mkdir raytracer && cd raytracer
git init

# 2. Create .gitignore BEFORE first add
cat > .gitignore << 'EOF'
build/
*.o
*.exe
EOF

# 3. Write source
mkdir src
cat > src/main.cpp << 'EOF'
#include <iostream>
int main() { std::cout << "Hello\n"; }
EOF

cat > CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.16)
project(raytracer CXX)
add_executable(raytracer src/main.cpp)
EOF

# 4. Stage and commit
git add .gitignore CMakeLists.txt src/main.cpp
git status    # verify ONLY intended files staged
git commit -m "Initial commit: minimal raytracer skeleton"

# 5. Continue development
echo '// TODO: add sphere intersection' >> src/main.cpp
git diff                          # see unstaged change
git add src/main.cpp
git commit -m "Add TODO for sphere intersection"
git log --oneline
```

**Golden rule:** `git status` before every `git commit`. Never commit build artifacts.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Git Workflow — Three Trees

```text
                    FIRST COMMITS WORKFLOW

  [Create files] ──► Working Tree ──► git add ──► Staging ──► git commit ──► History
       │                  │                            │                          │
       │                  │                            │                          │
   main.cpp           edit in IDE                  index updated              commit object
   CMakeLists.txt     save file                    (binary blob)              + tree + ref
```

### 5.2 Object Graph After Two Commits

```text
  refs/heads/main
         │
         ▼
      commit2  "Add CMakeLists"
         │  \
         │   tree2 ──► blob(CMakeLists.txt)
         │            blob(main.cpp) [v2]
         │
         └──► commit1  "Initial commit"
                  │
                  tree1 ──► blob(main.cpp) [v1]
```

Both commits share nothing if `main.cpp` changed (new blob). If you added a new file, old blobs are reused unchanged.

### 5.3 Distributed Clone Model

```text
  Developer A                         GitHub (origin)
  ┌──────────────┐                    ┌──────────────┐
  │ .git/        │  git push ───────► │ bare repo    │
  │ full history │ ◄───── git fetch ─ │ full history │
  │ + working    │                    └──────────────┘
  └──────────────┘                           ▲
                                             │ git clone
  Developer B                                │
  ┌──────────────┐                           │
  │ .git/        │ ◄─────────────────────────┘
  │ full history │
  └──────────────┘
```

### 5.4 File Lifecycle States

```text
                    git add                 git commit
  UNTRACKED ─────────────────► STAGED ───────────────► COMMITTED
      │                            ▲                      │
      │         git add            │                      │
      └──── MODIFIED (unstaged) ───┘                      │
            ▲                                             │
            └────────────── edit file ────────────────────┘
```

---

## 6. Syntax Reference

| Command | Purpose | Common flags |
|---------|---------|--------------|
| `git init` | Create empty repo | `--bare` (no working tree) |
| `git clone <url>` | Copy remote repo | `--depth 1` (shallow) |
| `git status` | Show state | `-s` (short), `-u` (untracked) |
| `git add <path>` | Stage changes | `-A`, `-p`, `-u` |
| `git commit` | Create snapshot | `-m "msg"`, `--amend`, `-a` |
| `git log` | Show history | `--oneline`, `--graph`, `-p`, `-n 5` |
| `git diff` | Show diffs | `--staged`, `HEAD~1`, `branch1..branch2` |
| `git show` | Show commit/tag | `--stat`, `--name-only` |
| `git restore` | Discard/revert working/staged | `--staged`, `--source=HEAD` |
| `git rm` | Remove and stage deletion | `--cached` |
| `git mv` | Rename (stage move) | |
| `cat-file -t/-p` | Inspect objects | |

---

## 7. Worked Examples (Copyable Shell Commands)

### Example 1 — Init, first commit, inspect log

```bash
mkdir git-demo && cd git-demo
git init
echo "int main(){return 0;}" > main.cpp
git add main.cpp
git commit -m "Add main.cpp"
git log --oneline
```

Expected output:

```text
abc1234 (HEAD -> main) Add main.cpp
```

(Your hash will differ — that's normal.)

### Example 2 — Staging partial workflow

```bash
echo "v1" > a.txt
echo "v1" > b.txt
git add a.txt b.txt && git commit -m "Add a and b"

echo "v2" > a.txt
echo "v2" > b.txt
git add a.txt
git status
```

Expected:

```text
Changes to be committed:
  modified:   a.txt
Changes not staged for commit:
  modified:   b.txt
```

### Example 3 — diff variants

```bash
git diff              # shows b.txt changes only (unstaged)
git diff --staged     # shows a.txt changes only (staged)
git diff HEAD         # shows BOTH a.txt and b.txt vs last commit
```

### Example 4 — clone and inspect remote

```bash
cd /tmp
git clone https://github.com/git/git-reference.git ref-demo
cd ref-demo
git remote -v
git log --oneline -3
```

Expected (approximate):

```text
origin  https://github.com/git/git-reference.git (fetch)
origin  https://github.com/git/git-reference.git (push)
9f65696 Update README.md
...
```

### Example 5 — cat-file object inspection

```bash
# After Example 1:
HASH=$(git rev-parse HEAD)
git cat-file -t $HASH
# commit

git cat-file -p $HASH
# tree ...
# parent ... (if not first commit)
# author ...
# committer ...
# Add main.cpp

TREE=$(git cat-file -p $HASH | head -1 | awk '{print $2}')
git cat-file -t $TREE
# tree
```

### Example 6 — .gitignore in action

```bash
mkdir build && echo "fake binary" > build/app.exe
echo "build/" > .gitignore
git add .gitignore && git commit -m "Ignore build directory"
git status
# build/ should NOT appear as untracked
```

---

## 8. Step-by-Step Walkthrough

**Scenario:** You create a small C++ library, make two commits, and inspect what Git stored.

```bash
mkdir mathlib && cd mathlib
git init
```

**Step 1 — `.gitignore` and first file:**

```bash
printf 'build/\n*.o\n' > .gitignore
mkdir src include
echo 'int add(int a,int b);' > include/mathlib.h
echo '#include "mathlib.h"' > src/add.cpp
echo 'int add(int a,int b){ return a+b; }' >> src/add.cpp
git add .gitignore include/mathlib.h src/add.cpp
git commit -m "Add add() function"
```

Git creates:
- 3 blobs (file contents)
- 2 trees (root + `src/` or `include/`)
- 1 commit object
- `refs/heads/main` → commit hash

**Step 2 — Modify and second commit:**

```bash
echo 'int sub(int a,int b);' >> include/mathlib.h
git add include/mathlib.h
git commit -m "Declare sub()"
git log --oneline --stat
```

Expected:

```text
def5678 Declare sub()
 include/mathlib.h | 1 +
 1 file changed, 1 insertion(+)
abc1234 Add add() function
 ...
```

**Step 3 — Trace HEAD:**

```bash
cat .git/HEAD
# ref: refs/heads/main

cat .git/refs/heads/main
# def5678...   (full hash)

git rev-parse HEAD
# same hash as above
```

**Step 4 — See what changed:**

```bash
git show HEAD --name-only
git diff abc1234 def5678
```

You have traced: working tree → `git add` → index → `git commit` → objects → refs → HEAD.

---

## 9. Legacy Git vs Modern Git

Git 2.23 (2019) introduced commands that **separate concerns** previously bundled in `git checkout`:

| Task | Legacy (still works) | Modern (preferred) | Introduced |
|------|----------------------|--------------------|------------|
| Switch branch | `git checkout feature` | `git switch feature` | 2.23 |
| Create branch + switch | `git checkout -b feature` | `git switch -c feature` | 2.23 |
| Restore file in working tree | `git checkout -- file.cpp` | `git restore file.cpp` | 2.23 |
| Unstage file | `git reset HEAD file.cpp` | `git restore --staged file.cpp` | 2.23 |
| Default branch name | `master` (historical) | `main` (GitHub default since 2020) | config |
| Clone default branch | `-b master` explicit | `-b main` or remote default | |
| Credential storage | `git credential-store` | `git credential-manager` / OS keychain | platform |
| SHA hash | SHA-1 only | SHA-256 optional (`--object-format=sha256`) | 2.42+ |

**Interview tip:** Know both forms. Older tutorials and colleagues still say `git checkout -- file`; modern docs prefer `git restore`.

---

## 10. Cross-Tool Comparison

| Aspect | Git | SVN | Mercurial (Hg) |
|--------|-----|-----|----------------|
| Architecture | Distributed | Centralized | Distributed |
| Offline commits | Yes | No | Yes |
| Branching cost | Cheap (pointer move) | Directory copy (`/branches/`) | Cheap |
| Merge model | Snapshot + 3-way merge | Line-based tracking | Similar to Git |
| Storage | Content-addressed objects | Delta against central rev | Similar to Git |
| Partial clone | `--depth`, sparse checkout | Checkout subdirs | Limited |
| Industry adoption (2020s) | Dominant | Legacy enterprise | Niche |
| C++ ecosystem | GitHub, GitLab, CI native | Some older corps | Rare |
| Learning curve | Steep (staging, rebase) | Moderate | Gentler UI |
| Command naming | Infamous (`checkout` overload) | Simpler | Simpler |

**When interviewers mention SVN:** emphasize that SVN tracks **paths** (file moves are painful) while Git tracks **content** (renames detected by similarity).

---

## 11. Git Internals & Storage Implications

### Content-addressed storage

Every object name *is* its integrity checksum. Corruption is detectable. Objects live in `.git/objects/xx/yyyy...` where `xx` is the first two hex digits of the hash.

### The index (staging area) on disk

The index is a **binary file** (not human-readable text). It caches stat info for performance. `git update-index --refresh` reconciles it with the working tree.

### Packfiles

After many commits, loose objects are **packed** into `.git/objects/pack/*.pack` with delta compression. Same content stored once; similar blobs stored as deltas. Run `git gc` to optimize manually.

### Implications for C++ repos

- **Large binaries** (`.exe`, test data) bloat history permanently — use Git LFS or don't commit them.
- **`build/` in history** — even if later `.gitignore`d, old commits still contain those blobs. Use `git filter-repo` to purge (advanced).
- **Line endings:** Windows CRLF vs Linux LF — configure `core.autocrlf` to avoid spurious diffs.

---

## 12. Performance Considerations

| Operation | Typical speed | Notes |
|-----------|---------------|-------|
| `git status` | Fast (ms) | Scans working tree vs index |
| `git add` | Fast | Hashes file content |
| `git commit` | Fast | Writes few objects locally |
| `git log` | Fast | Local read |
| `git clone` (full) | Slow on huge repos | LLVM ~2GB+ — use partial clone |
| `git clone --depth 1` | Much faster | Shallow — limited history |
| `git gc` | Periodic maintenance | Repacks objects |

**Tips for large C++ codebases:**

- Shallow clone in CI: `git fetch --depth 1 origin main`
- Sparse checkout for monorepos (Git 2.25+)
- Never commit `build/` — saves space and `git status` time
- `git update-index --assume-unchanged` for generated files (advanced, use carefully)

---

## 13. Common Mistakes

- **Committing build artifacts** (`build/`, `*.o`) — bloats repo forever. Fix: `.gitignore` *before* first `git add`, remove with `git rm -r --cached build/`.
- **Skipping `git status`** — accidentally commit wrong files. Fix: always status before commit.
- **`git add -A` blindly** — stages deletions and new secrets. Fix: stage intentionally; use `git add -p`.
- **Confusing `git diff` vs `git diff --staged`** — they compare different tree pairs. Fix: memorize §4.6 diagram.
- **Editing `.gitignore` but files already tracked** — ignore has no effect. Fix: `git rm --cached <file>`.
- **Thinking `git commit` saves to GitHub** — commit is **local** until `git push` (Ch 67).
- **Deleting `.git` to "fix" problems** — destroys all history. Fix: learn `git restore`, `git reset`, reflog (Ch 67).
- **Commit messages like "fix"** — useless for `git log` archaeology. Fix: imperative mood, explain *why*.
- **Initializing inside an existing `.git` parent** — nested repos cause confusion. Fix: one `.git` per project root.
- **Storing secrets in Git** — API keys in committed `.env`. Fix: `.gitignore` + secret scanning; rotate keys if leaked.

---

## 14. Best Practices & Coding Standards

- **Commit early, commit often** — small, logical commits beat monolithic dumps.
- **One logical change per commit** — easier to revert and review.
- **Write imperative commit messages:** "Add sphere intersection" not "Added" or "WIP".
- **First line ≤ 50 chars; blank line; body** for non-trivial changes.
- **`.gitignore` on day zero** — before any `git add`.
- **Never force-push shared branches** without team agreement (Ch 67).
- **Sign commits** (`-S`) for security-sensitive projects.
- **Use `.gitattributes`** for consistent line endings:

```gitattributes
* text=auto
*.cpp text
*.h text
*.bat text eol=crlf
```

- **Conventional Commits** (optional but popular): `feat:`, `fix:`, `docs:`, `refactor:` — helps automated changelogs.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- "What is Git?" — DVCS, snapshots, local commits, content-addressed storage.
- "Explain the Git object model." — blob/tree/commit/ref; draw the graph.
- "What's the difference between `git add` and `git commit`?" — staging vs permanent snapshot.
- "Working tree vs staging vs repository?" — three trees diagram.
- "Git vs SVN?" — distributed vs centralized; branching; offline.
- "What goes in `.gitignore` for a C++ project?" — build dirs, objects, IDE files.
- "How do you undo an uncommitted change?" — `git restore <file>`.

**Real industry usage:**

- Every C++ team uses Git + GitHub/GitLab + CI.
- Commit hash pins exact source for reproducible builds and bug reports ("fails at `abc1234`").
- Code review is mandatory via pull requests before merge to `main`.
- Release tags (`v2.1.0`) mark commits shipped to production.

---

## 16. FAQs

**Q: Is Git the same as GitHub?**
A: No. **Git** is the VCS tool. **GitHub** is a hosting service for Git repos plus PRs, issues, CI. You can use Git entirely offline with no GitHub.

**Q: Why two steps (add + commit)? Why not just commit?**
A: Staging lets you craft precise commits — commit the bugfix separately from the formatting change sitting in the same file.

**Q: Where are my commits stored before push?**
A: Locally in `.git/objects/`. Push uploads objects the remote doesn't have.

**Q: Can I rename the default branch?**
A: Yes. `git branch -m master main` locally; update remote default on GitHub/GitLab.

**Q: What happens if I delete a file and `git add` it?**
A: The deletion is staged. Next commit removes the file from the tree (history still has old versions).

**Q: How does Git detect renames?**
A: Heuristic during diff/merge — if a deleted and added file are similar enough (>50% by default), Git treats it as rename. No explicit rename object exists.

**Q: Is Git's hash really SHA-1?**
A: Default repos use SHA-1. Git 2.42+ supports `--object-format=sha256` for new repos. Interview answer: content-addressed; SHA-1 today, SHA-256 migrating.

**Q: What's `HEAD` when detached?**
A: `HEAD` points directly to a commit hash instead of `ref: refs/heads/branch`. Happens after `git checkout <commit>`. Commits made detached can become orphaned (reflog saves you — Ch 67).

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Try them in a throwaway directory.

### 17.1 Multiple Choice (20)

1. Git is primarily a:
   A) Centralized VCS B) Distributed VCS C) Backup tool D) Diff-only utility
2. A Git **blob** stores:
   A) A commit message B) Raw file content C) Branch name D) Remote URL
3. **`HEAD`** typically points to:
   A) The staging area B) A branch ref, which points to a commit C) Always `origin/main` D) The `.gitignore` file
4. `git add` moves changes from:
   A) Repo to working tree B) Working tree to staging C) Staging to repo D) Remote to local
5. `git commit` moves changes from:
   A) Working tree to staging B) Staging to repository C) Remote to local D) Repo to working tree
6. Which command shows unstaged changes?
   A) `git diff --staged` B) `git diff` C) `git show --staged` D) `git log -p`
7. Objects in Git are identified by:
   A) Filename B) Content hash C) Modification date D) Author name
8. `.gitignore` affects:
   A) Already-tracked files immediately B) Untracked files C) Remote branches D) Commit messages
9. `git init` creates:
   A) A GitHub repository B) A `.git` directory C) A remote named origin D) A default commit
10. `git clone` differs from `git init` because clone:
    A) Creates no `.git` B) Copies existing history and sets remote C) Cannot checkout files D) Deletes the remote
11. A **tree** object represents:
    A) A single line of code B) A directory listing C) A merge conflict D) A remote server
12. The staging area is also called:
    A) Working tree B) Index C) Reflog D) Packfile
13. `git log --oneline` shows:
    A) Only unstaged files B) Compact commit history C) Remote URLs D) `.gitignore` rules
14. To unstage `file.cpp` (modern Git):
    A) `git checkout -- file.cpp` B) `git restore --staged file.cpp` C) `git delete file.cpp` D) `git push --unstage`
15. Commits are stored:
    A) Only on GitHub B) Locally in `.git/objects` C) In the working tree D) In `.gitignore`
16. Which is TRUE about distributed VCS?
    A) Requires network to commit B) Every clone has full history C) Only one branch allowed D) No merging support
17. `git status -s` shows:
    A) Short format status B) Staged commits only C) Server status D) SHA-256 hashes
18. `git diff HEAD` compares:
    A) Staging vs last commit B) Working tree vs last commit C) Two remotes D) Two branches only
19. A commit object contains:
    A) Only a blob B) Tree hash, parent, author, message C) Remote tracking info D) IDE settings
20. Adding `build/` to `.gitignore` after `build/` was committed requires:
    A) Nothing extra B) `git rm --cached` on tracked build files C) `git push --force` D) Re-cloning always

### 17.2 Output Prediction (10)

Assume a fresh repo on branch `main`. Predict `git status` or `git log --oneline` output.

1. After `git init` only (no commits, no files):
2. After creating `a.txt` (untracked), no add:
3. After `git add a.txt` (still no commit):
4. After `git commit -m "Add a"`:
5. Modify `a.txt`, do not stage:
6. After `git add a.txt` (second commit not yet made):
7. After `git commit -m "Update a"`:
8. `echo "b" > b.txt` then `git status -s`:
9. After `git add b.txt && git commit -m "Add b"`, then `git log --oneline`:
10. After `git rm a.txt && git status` (before commit):

### 17.3 Debugging (10)

Describe what's wrong and the fix.

1. `git status` shows `build/app.o` as untracked every time despite `build/` in `.gitignore` — but `build/app.o` was committed last week.
2. Developer runs `git commit` and sees "nothing to commit, working tree clean" but insists they edited `main.cpp`.
3. After `git init`, user runs `git log` and gets `fatal: your current branch 'main' does not have any commits yet`.
4. `.gitignore` contains `*.cpp` and now no source files can be added.
5. User ran `git add .` inside a repo that contains a nested `.git` in `vendor/` — submodule confusion.
6. `git diff` shows nothing but `git diff --staged` shows changes — where are the edits?
7. Cloned repo shows wrong username in `git log` author field.
8. `git status` lists hundreds of `cmake-build-debug/` files — no `.gitignore` exists.
9. User deleted `.git/HEAD` manually — Git commands fail mysteriously.
10. Two copies of the project exist; user edits the wrong folder (no `.git` there) and wonders why Git sees no changes.

### 17.4 Hands-On / Coding Scenarios (10)

1. Create a repo from scratch with `CMakeLists.txt`, one `.cpp`, and `.gitignore`; make two commits with meaningful messages.
2. Stage only one of two modified files; commit; verify the other remains modified via `git status`.
3. Use `git diff`, `git diff --staged`, and `git diff HEAD` on a partially staged state; screenshot or paste all three outputs.
4. Run `git cat-file -p HEAD` and draw the object graph on paper.
5. Clone any public C++ repo; run `git log --oneline -5` and `git remote -v`.
6. Add an overly broad `.gitignore` rule; fix it so sources are trackable again.
7. Accidentally stage a secret `credentials.txt`; unstage it with modern Git before committing.
8. Create a commit, then amend the message with `git commit --amend -m "Better message"`; verify with `git log`.
9. Write a `.gitignore` for a CMake + Visual Studio + GCC project covering at least 10 patterns.
10. Use `git show HEAD --stat` after a multi-file commit; explain each line of output.

### 17.5 Advanced (5)

1. Initialize a repo with `--object-format=sha256` (if Git ≥ 2.42); compare hash length to SHA-1 repo.
2. Create 100 commits with a small change each; run `git count-objects -v` before and after `git gc`.
3. Demonstrate that identical file content in two paths produces identical blob hashes (`git hash-object`).
4. Configure `core.autocrlf` on Windows; show how line endings affect `git diff` without the setting vs with.
5. Explain using `git fsck` what happens when you manually corrupt a loose object in `.git/objects/`.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain Git's object model." *Expected: blob, tree, commit, ref; content-addressed; draw graph.*
2. **(Meta-style)** "Why does Git use a staging area?" *Expected: craft commits, partial file commits, review before snapshot.*
3. **(Startup)** "New C++ project — walk me through your first 30 minutes with Git." *Expected: init, gitignore, small commits, meaningful messages.*
4. **(Bloomberg)** "Git vs SVN for a 500-developer C++ codebase?" *Expected: branching, offline, CI integration, learning curve, migration cost.*
5. **(Security)** "A developer committed AWS keys. What now?" *Expected: rotate keys, remove from history with filter-repo, `.gitignore`, secret scanning — not just revert.*

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-B, 4-B, 5-B, 6-B, 7-B, 8-B, 9-B, 10-B, 11-B, 12-B, 13-B, 14-B, 15-B, 16-B, 17-A, 18-B, 19-B, 20-B.

**Output Prediction:**
1. `On branch main` / `No commits yet` / untracked nothing or hint to commit.
2. `Untracked files: a.txt`
3. `Changes to be committed: new file: a.txt`
4. `nothing to commit, working tree clean` (after commit); `git log --oneline` shows one commit.
5. `Changes not staged for commit: modified: a.txt`
6. `Changes to be committed: modified: a.txt` (and clean unstaged for a if fully staged).
7. Clean working tree; log shows 2 commits.
8. `?? b.txt` (short untracked) or `Untracked files: b.txt`
9. Two lines, newest first: `... Add b` then `... Update a` or similar depending on messages.
10. `Changes to be committed: deleted: a.txt`

**Debugging:**
1. File already tracked — `.gitignore` ignored. Fix: `git rm -r --cached build/` then commit.
2. Changes not saved to disk, or edited file not staged and they expected commit to include unstaged changes. Fix: save file, `git add`, or `git commit -a` (tracked files only).
3. Expected on empty repo — make first commit before log works normally.
4. Overly broad ignore. Fix: remove `*.cpp` from `.gitignore`; use specific patterns.
5. Nested repo — either add as submodule (`git submodule add`) or remove vendor `.git` if vendoring source.
6. Edits are staged. Fix: understand state; `git restore --staged` to unstage if needed.
7. Fix identity: `git config user.name` / `user.email` locally or globally; amend only if unpushed and policy allows.
8. Add `.gitignore` with `cmake-build-*/` and IDE/build patterns.
9. Restore HEAD: `git symbolic-ref HEAD refs/heads/main` or re-clone if badly broken.
10. Work in the directory containing `.git`; or `cd` to correct project root.

**Hands-On (verification points):**
1. Two commits visible in `git log --oneline`; no `build/` tracked.
2. `git status` shows one modified file after partial commit.
3. Three diffs show different scopes — working vs staged vs both.
4. Commit object lists tree hash; tree lists blob hashes.
5. Clone succeeds; remote shows fetch/push URLs.
6. Remove bad pattern; `git add -f` only if temporarily needed.
7. `git restore --staged credentials.txt`; add to `.gitignore`; never commit secrets.
8. `git log -1` shows amended message; hash changed.
9. Covers `build/`, `*.o`, `.vs/`, `CMakeCache.txt`, etc.
10. `--stat` shows files changed, insertions/deletions counts.

**Advanced (sketches):**
1. SHA-256 hashes are 64 hex chars; SHA-1 are 40.
2. `count-objects` shows loose vs packed; `git gc` reduces loose count dramatically.
3. `echo same > a.txt; cp a.txt b.txt; git hash-object -w a.txt` — same hash for both.
4. Without autocrlf, CRLF files show whole-file diffs on Linux CI; with `text=auto`, normalized.
5. `git fsck` reports missing or corrupt object; restore from remote or backup.

**Scenario answers:** covered in §15–16 and debugging key above.

---

## 18. Memory Tricks

- **"Add before Archive"** — `git add` (stage) then `git commit` (archive/snapshot).
- **"WT-S-R"** — **W**orking **T**ree → **S**taging → **R**epo (left to right).
- **"B-T-C-R"** — **B**lob **T**ree **C**ommit **R**ef (inside-out object model).
- **"Status is Truth"** — always run `git status` before commit.
- **"Ignore before Add"** — `.gitignore` first, then `git add`.
- **"Diff needs two things"** — always ask: *compared to what?* (HEAD, staged, other commit).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Git is a **distributed version control system** that stores project history as a chain of **immutable snapshots** (commits). Each commit points to a **tree** describing the full directory structure, which points to **blobs** (file contents). **Refs** like branches and **HEAD** give human-readable names to commit hashes. Your daily workflow moves changes through three layers: **working tree** (files you edit) → **staging area** (selected via `git add`) → **repository** (permanent via `git commit`). The `.git` directory contains the entire history locally. **`.gitignore`** keeps build artifacts and secrets out. Unlike centralized systems, every clone is a full backup; remotes are synchronized separately (Ch 67).

**Pointer-based recap:**
- → **DVCS:** full history on every clone; offline commits.
- → **Objects:** blob (content), tree (directory), commit (snapshot + metadata), tag.
- → **Refs:** branches, HEAD — pointers to commits.
- → **Three trees:** working → staging (`add`) → repo (`commit`).
- → **Essential commands:** status, add, commit, log, diff, show.
- → **`.gitignore`:** untracked files only; `git rm --cached` for tracked mistakes.
- → **Modern:** `git switch`, `git restore` replace overloaded `checkout`.
- → **Never commit:** `build/`, `*.o`, secrets, IDE user settings.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── GIT FUNDAMENTALS CHEAT SHEET ────────────────────┐
│ WHY: snapshots + history + collaboration + revert + blame + CI           │
│ MODEL: Blob → Tree → Commit ← Ref (branch, HEAD)                         │
│ THREE TREES: Working ──add──► Staging ──commit──► Repo                   │
│                                                                            │
│ SETUP:     git init | git clone <url>                                      │
│ DAILY:     git status → git add → git commit -m "msg" → git log            │
│ DIFF:      git diff (work vs stage) | --staged (stage vs HEAD) | HEAD      │
│ INSPECT:   git show HEAD | git cat-file -p <hash>                          │
│ IGNORE:    .gitignore (before first add!) | git rm --cached if tracked     │
│ MODERN:    git switch (branch) | git restore (files) | git restore --staged│
│ VS SVN:    distributed, content-addressed, cheap branches, offline         │
│                                                                            │
│ .git/ KEY: objects/ refs/ HEAD index config                                │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Blob* = file content; *tree* = directory; *commit* = snapshot with parent.
- *Staging* = index = what the next commit contains.
- *HEAD* = current position (usually via branch name).
- *Distributed* = every clone has full history.
- *`.gitignore`* = untracked files only.

---

*End of Chapter 66. Next: [Chapter 67 — Git Commands, Branching & Team Workflows](ch67-git-commands-workflows.md).*
