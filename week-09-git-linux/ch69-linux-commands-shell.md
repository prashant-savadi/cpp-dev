# Chapter 69 — Linux Commands, Shell & C++ Dev Workflow

> **Frequency:** ⭐⭐⭐⭐ (Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S19 Linux & Shell | **Week:** 9 | **Prerequisites:** Ch 68 (Filesystem & Permissions)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference](#6-syntax-reference)
7. [Worked Examples](#7-worked-examples-copyable-compilable)
8. [Step-by-Step Walkthroughs](#8-step-by-step-walkthroughs)
9. [Legacy C++ vs Modern C++](#9-legacy-c-vs-modern-c)
10. [Cross-Language Comparison](#10-cross-language-comparison)
11. [Compiler Behavior & Memory Implications](#11-compiler-behavior--memory-implications)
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

- Use essential **file commands**: `ls`, `cd`, `pwd`, `cp`, `mv`, `rm`, `mkdir`, `touch`, `cat`, `less`, `head`, `tail`.
- Search and locate: **`grep`**, **`find`**, **`which`**.
- Manage **processes**: `ps`, `top`, `kill`, **signals**.
- Compose commands with **pipes** and **redirection**.
- Write basic **bash scripts** with variables, conditionals, and loops.
- Process text with **`sort`**, **`uniq`**, **`wc`**, **`cut`**, **`awk`**, **`sed`** (basics).
- Build C++ on Linux with **`g++`**, **`cmake`**, **`make`**.
- Overview **`gdb`**, **`strace`**, **`valgrind`** for debugging.
- Install packages with **`apt`**; copy files remotely with **`ssh`** / **`scp`**.

---

## 2. Prerequisites

- Ch 68 completed (permissions, PATH, FHS).
- Terminal access (Linux, WSL, or macOS — commands are 99% identical).

```bash
bash --version
g++ --version || echo "install: sudo apt install build-essential"
```

---

## 3. Intuition & Real-World Analogy

### The problem this solves

GUIs hide thousands of small operations. On a remote Linux server (AWS, GCP, CI runner, embedded board) there is **no GUI** — only a shell. C++ engineers pipe compiler output through **`grep`**, **`kill`** stuck test processes, **`ssh`** into production, and **`cmake --build`** in scripts. Fluency here is not optional.

### Analogy: assembly line + walkie-talkies

| Factory floor | Shell equivalent |
|---------------|------------------|
| Conveyor belt connecting stations | **Pipe** `\|` — stdout of A becomes stdin of B |
| Scrap bin vs finished goods pallet | **Redirection** `>`, `>>`, `2>` |
| Shift supervisor's roster board | **`ps`** / **`top`** — who is working |
| Fire alarm code to stop a machine | **Signal** — `kill -15`, `kill -9` |
| Standard toolkit on every belt | **`grep`**, **`find`**, **`awk`** |

---

## 4. Complete Explanation (Theory)

### 4.1 File Operations

| Command | Purpose |
|---------|---------|
| `pwd` | Print working directory |
| `cd dir` | Change directory (`cd -` previous, `cd ..` parent) |
| `ls -la` | List files ( `-l` long, `-a` hidden, `-h` human sizes) |
| `mkdir -p a/b/c` | Create directories (`-p` parents) |
| `touch file` | Create empty file or update timestamp |
| `cp -r src dst` | Copy (`-r` recursive for dirs) |
| `mv old new` | Move/rename |
| `rm -rf dir` | Delete (**dangerous** — no trash) |
| `cat file` | Dump file to stdout |
| `less file` | Paginated view (`q` quit, `/` search) |
| `head -n 20 f` | First 20 lines |
| `tail -n 50 -f log` | Last 50 lines; `-f` follow live log |

**Tab completion** and **`!!`** (repeat last command) save time.

### 4.2 Search: `grep`, `find`, `which`

**`grep`** — search text patterns:

```bash
grep -rn "TODO" src/          # recursive, line numbers
grep -E "error|warning" build.log
g++ main.cpp 2>&1 | grep error
```

Flags: `-i` case-insensitive, `-v` invert, `-c` count, `-w` whole word.

**`find`** — search filesystem by name, type, time:

```bash
find . -name "*.cpp" -type f
find . -mtime -1 -name "*.o"    # modified last 24h
find src/ -exec grep -l "main" {} \;
```

**`which`** — which executable resolves in PATH:

```bash
which gdb valgrind cmake
```

### 4.3 Processes and Signals

Every running program is a **process** with a **PID**.

```bash
ps aux | grep myapp
top                  # interactive; q to quit
htop                 # nicer UI (if installed)
kill 12345           # SIGTERM (15) — polite shutdown
kill -9 12345          # SIGKILL — force (last resort)
killall myapp
```

Common **signals**:

| Signal | Number | Default action |
|--------|--------|----------------|
| SIGHUP | 1 | Hangup |
| SIGINT | 2 | Interrupt (Ctrl+C) |
| SIGTERM | 15 | Terminate |
| SIGKILL | 9 | Kill (cannot catch) |
| SIGSEGV | 11 | Segfault |

Background jobs: `command &`, `jobs`, `fg`, `bg`.

### 4.4 Pipes and Redirection

```text
stdin (0) ──► command ──► stdout (1)
                      └──► stderr (2)
```

| Syntax | Meaning |
|--------|---------|
| `cmd > file` | stdout overwrite |
| `cmd >> file` | stdout append |
| `cmd 2> err.log` | stderr to file |
| `cmd &> all.log` | stdout + stderr |
| `cmd 2>&1 \| tee out` | merge stderr into pipe |
| `cmd1 \| cmd2` | pipe stdout → stdin |
| `cmd < input` | stdin from file |

**Exit status:** `$?` — 0 success, non-zero failure. Use in scripts: `set -e` (exit on error).

### 4.5 Bash Basics and Scripts

First line **shebang**:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

| Construct | Example |
|-----------|---------|
| Variable | `NAME=world` (no spaces!) |
| Use variable | `echo "Hello $NAME"` |
| Command sub | `FILES=$(ls *.cpp)` |
| If | `if [[ -f Makefile ]]; then make; fi` |
| Loop | `for f in *.cpp; do echo "$f"; done` |
| Function | `build(){ cmake --build build; }` |

Make executable: `chmod +x script.sh` then `./script.sh`.

### 4.6 Text Processing: `sort`, `uniq`, `wc`, `cut`, `awk`, `sed`

```bash
sort names.txt
sort -n numbers.txt          # numeric
sort -u file                 # unique while sorting
cat log | cut -d: -f1 /etc/passwd   # field 1, delimiter :
cat log | awk '{print $1, $NF}'     # 1st and last field
sed 's/foo/bar/g' file       # substitute globally
sed -n '10,20p' file         # print lines 10-20
wc -l file                   # line count
sort file | uniq -c          # count duplicates
```

**`awk`** is a mini language — pattern `{ action }`. **`$0`** = whole line, **`$1`** = first field.

### 4.7 C++ Build on Linux: `g++`, `cmake`, `make`

**Direct compile:**

```bash
g++ -std=c++20 -Wall -Wextra -O2 main.cpp util.cpp -o app
./app
```

**CMake workflow:**

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
./build/app
ctest --test-dir build    # if tests defined
```

**Make** (generated by CMake or hand-written):

```bash
make -C build -j8
make clean
```

### 4.8 Debug Tools Overview

**`gdb`** — debugger:

```bash
g++ -g -O0 main.cpp -o app
gdb ./app
# (gdb) run
# (gdb) bt        # backtrace after crash
# (gdb) break main
# (gdb) print x
```

**`strace`** — trace system calls:

```bash
strace -f ./app 2>&1 | grep open
# shows open(), read(), mmap(), ...
```

**`valgrind`** — memory errors (Linux):

```bash
valgrind --leak-check=full ./app
# reports leaks, invalid reads/writes
```

### 4.9 `apt` Package Management (Debian/Ubuntu)

```bash
sudo apt update                 # refresh package index
sudo apt install build-essential gdb valgrind cmake git
apt search libboost
apt show libfmt-dev
sudo apt remove package
dpkg -L libfmt-dev              # list files from package
```

Build deps often named `lib<name>-dev`.

### 4.10 `ssh` and `scp`

**Remote shell:**

```bash
ssh user@host.example.com
ssh -i ~/.ssh/id_ed25519 user@host
```

**Copy files:**

```bash
scp file.cpp user@host:~/project/
scp -r build/ user@host:~/project/build/
scp user@host:~/logs/app.log ./local.log
```

**`rsync`** (better for large trees): `rsync -avz src/ user@host:dest/`

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Pipe Flow

```text
  g++ main.cpp 2>&1  |  grep -i error  |  tee errors.log  |  wc -l
        │                      │                  │              │
        │    stderr merged     │                  │              │
        └──────────stdout──────►                  │              │
                               filter matches      │              │
                               ──────────────────► copy to file   │
                                                  ───────────────► count
```

### 5.2 Process Tree

```text
  systemd (PID 1)
    ├── sshd
    │     └── sshd ──► bash (your session)
    │                    ├── g++ (compile)
    │                    ├── make -j8
    │                    │     ├── cc1plus (worker)
    │                    │     ├── cc1plus (worker)
    │                    │     └── ld
    │                    └── ./myapp
    └── cron
```

View with: `pstree -p` or `ps -ef --forest`

### 5.3 Redirection File Descriptors

```text
         ┌─────────────┐
  0 ────►│   command   │────► 1 ──► stdout ──► file (>)
  stdin  │             │────► 2 ──► stderr ──► err.log (2>)
         └─────────────┘
                │
         2>&1 merges 2 into 1 before pipe
```

---

## 6. Syntax Reference

```bash
# Files
ls -lah    cd ..    pwd    cp -a src dst    mv a b    rm -i f    mkdir -p d
cat f      less f   head -n5 f   tail -f f   touch f

# Search
grep -rn "pat" dir/     find . -name "*.h"     which cmd

# Processes
ps aux | grep name      top / htop             kill -15 PID

# Redirection & pipes
cmd > out    cmd >> out    cmd 2> err    cmd &> all    cmd1 | cmd2

# Text
sort -n f    uniq -c    wc -l    cut -d, -f2    awk '{print $1}'    sed 's/a/b/g'

# Build
g++ -std=c++20 -Wall -Wextra -g src.cpp -o app
cmake -S . -B build && cmake --build build -j$(nproc)

# Debug
gdb ./app    strace ./app    valgrind --leak-check=full ./app

# Packages & remote
sudo apt update && sudo apt install pkg
ssh user@host    scp file user@host:path
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — File ops and listing

```bash
mkdir -p ~/shell-lab/project/src
cd ~/shell-lab/project
echo '#include <iostream>' > src/main.cpp
echo 'int main(){ std::cout << "hi\n"; }' >> src/main.cpp
ls -la src/
# -rw-r--r-- 1 alice alice ... main.cpp
wc -l src/main.cpp
# 2 main.cpp
head -1 src/main.cpp
# #include <iostream>
```

### Example 2 — grep and find

```bash
grep -n "main" src/main.cpp
# 2:int main(){ std::cout << "hi\n"; }

find . -name "*.cpp"
# ./src/main.cpp

g++ -std=c++20 src/main.cpp -o app 2>&1 | tee build.log
grep -i error build.log || echo "No errors"
# No errors
```

### Example 3 — Pipes and word count

```bash
echo -e "apple\nbanana\napple\ncherry" > fruits.txt
sort fruits.txt | uniq -c
#       1 apple
#       1 banana
#       1 cherry
# (if duplicate apple: count 2)

cat fruits.txt | wc -l
# 4
```

### Example 4 — awk and cut on build log

```bash
cat > build.log << 'EOF'
main.cpp:10:5: warning: unused variable 'x'
util.cpp:3:1: error: expected ';'
EOF

grep error build.log | cut -d: -f1
# util.cpp

awk '/error/{print $1}' build.log
# util.cpp:3:1:
```

### Example 5 — Process and signals

```bash
sleep 300 &
SLEEP_PID=$!
ps -p $SLEEP_PID -o pid,cmd
#   PID CMD
#  5678 sleep 300
kill $SLEEP_PID
wait $SLEEP_PID 2>/dev/null
echo "Exit: $?"
# Exit: 0 (or 143 = 128+15 SIGTERM)
```

### Example 6 — Full CMake C++ build script

```bash
mkdir -p ~/shell-lab/calc/{src,build}
cat > ~/shell-lab/calc/CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.16)
project(calc CXX)
set(CMAKE_CXX_STANDARD 20)
add_executable(calc src/main.cpp src/add.cpp)
EOF

cat > ~/shell-lab/calc/src/add.cpp << 'EOF'
int add(int a, int b) { return a + b; }
EOF

cat > ~/shell-lab/calc/src/main.cpp << 'EOF'
#include <iostream>
int add(int, int);
int main() {
    std::cout << "2+3=" << add(2, 3) << '\n';
    return 0;
}
EOF

cat > ~/shell-lab/calc/build.sh << 'EOF'
#!/usr/bin/env bash
set -euo pipefail
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j"$(nproc)"
./build/calc
EOF
chmod +x ~/shell-lab/calc/build.sh
cd ~/shell-lab/calc && ./build.sh
# 2+3=5
```

### Example 7 — gdb backtrace on segfault

```bash
cat > ~/shell-lab/crash.cpp << 'EOF'
#include <iostream>
int* p = nullptr;
int main() { std::cout << *p; return 0; }
EOF
g++ -g -O0 ~/shell-lab/crash.cpp -o ~/shell-lab/crash
gdb -batch -ex run -ex bt ~/shell-lab/crash 2>&1 | head -15
# Program received signal SIGSEGV
# #0  main () at crash.cpp:3
```

### Example 8 — apt install toolchain

```bash
sudo apt update
sudo apt install -y build-essential cmake gdb
which g++ gdb cmake
# /usr/bin/g++
# /usr/bin/gdb
# /usr/bin/cmake
```

---

## 8. Step-by-Step Walkthroughs

### Walkthrough — `./build.sh` execution

1. Kernel reads shebang `#!/usr/bin/env bash` → exec `/usr/bin/env` with arg `bash`.
2. Bash parses script; `set -euo pipefail` enables strict mode.
3. `cmake -S . -B build` configures — writes `build/Makefile` or `build.ninja`.
4. `cmake --build build -j$(nproc)` spawns **`make`** jobs — each **`g++`** is a child process.
5. Linker **`ld`** produces `build/calc` ELF.
6. `./build/calc` → new process; `write()` syscall prints to stdout.

If step 3 fails, `-e` stops script — no partial run of broken binary.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy | Modern |
|--------|--------|--------|
| Build | Hand Makefile, `./configure && make` | **CMake** + Ninja generator |
| Parallel | `make -j` manual | `cmake --build . -j$(nproc)` |
| Compiler | `g++ -std=c++98` | `g++ -std=c++20 -Wall -Wextra -Wpedantic` |
| Debug | gdb only, print debugging | gdb + sanitizers (`-fsanitize=address`) |
| Memory check | valgrind (slow) | ASan/LSan in debug builds |
| Dependencies | `/usr/lib` hunt | `apt install libfoo-dev`, vcpkg, Conan |
| CI | custom shell | reproducible docker + cmake preset |

---

## 10. Cross-Language Comparison

**Platform dev workflow (Linux vs Windows vs macOS):**

| Task | Linux | Windows | macOS |
|------|-------|---------|-------|
| Shell scripting | bash | PowerShell | bash/zsh |
| Find files | `find`, `fd` | `dir /s`, PowerShell | `find`, `mdfind` |
| Search text | `grep`, `ripgrep` | `findstr`, Select-String | `grep`, `rg` |
| Process list | `ps`, `top` | Task Manager, `Get-Process` | `ps`, Activity Monitor |
| Kill process | `kill`, `killall` | Task Manager, `Stop-Process` | `kill` |
| Package install | `apt install` | `winget`, VS Installer | `brew install` |
| Remote access | `ssh`, `scp` | OpenSSH (optional), PuTTY | `ssh`, `scp` |
| Debugger | gdb, lldb | Visual Studio | lldb |
| Memory tool | valgrind, ASan | ASan, UMD | ASan, leaks instrument |

| Aspect | bash pipeline | Python script | Makefile |
|--------|---------------|---------------|----------|
| Glue build steps | Excellent | Good | Domain-specific |
| Text processing | grep/awk/sed | re, pandas | limited |
| Portability | Unix-like OS | cross-platform | needs make |
| Learning curve | low for basics | medium | medium-high |

---

## 11. Compiler Behavior & Memory Implications

- **`g++ -O2`** inlines aggressively — gdb stack traces may skip frames; use `-O0` when debugging.
- **`-g`** adds DWARF debug info — larger binary, no runtime cost for unused symbols.
- **Sanitizers** (`-fsanitize=address`) instrument memory — 2–3× slower, catches UB at runtime.
- **`valgrind`** runs binary in virtual CPU — very slow but no recompile needed.
- **`strace`** shows **`mmap`** for loading shared libs, **`brk`** for heap — ties to Ch 68 VFS view.

Core dump on crash (if enabled):

```bash
ulimit -c unlimited
./crash
# core file → gdb ./crash core
```

---

## 12. Performance Considerations

- **`make -j$(nproc)`** — match parallel jobs to CPU cores.
- **Pipe buffers** — long pipelines hold data in kernel buffers; `stdbuf -oL` for line buffering.
- **`find /` from root** — slow; always scope to project dir.
- **`grep -r` on `build/`** — search source only: `grep -r --include='*.cpp' pattern src/`
- **valgrind** — use on tests, not full benchmark suite.
- **`apt`** — combine installs in one command to reduce layer size in Docker.

---

## 13. Common Mistakes

- **`rm -rf `$SOMETHING``** with empty variable → disaster. Use `"$SOMETHING"` and avoid `-rf` on variables.
- **Forgetting `chmod +x`** on scripts → Permission denied.
- **Windows CRLF** in shebang → `bad interpreter`. Fix: `dos2unix script.sh`.
- **Piping only stdout** — compiler errors on stderr; use **`2>&1 |`**.
- **`kill -9` first** — prevents graceful cleanup; try **`kill -15`** first.
- **Running valgrind on ASan binary** — conflicting tools.
- **`sudo apt` without `update`** — stale package index errors.
- **Not quoting `"$var"`** — word splitting breaks paths with spaces.

---

## 14. Best Practices & Coding Standards

- Start scripts with **`#!/usr/bin/env bash`** and **`set -euo pipefail`**.
- Quote variables: **`"$file"`**, **`"${array[@]}"`**.
- Use **`shellcheck`** on scripts before commit.
- Log builds: **`cmake --build build 2>&1 | tee build.log`**.
- CI: same commands as local **`build.sh`** — no hidden steps.
- Prefer **`cmake --build`** over raw **`make`** in docs (generator-agnostic).
- Document **`apt`** packages in README: `build-essential`, `cmake`, `libxxx-dev`.

---

## 15. Interview Expectations & Real Industry Usage

**Common questions:**

- "Explain pipes and redirection."
- "Difference between SIGTERM and SIGKILL?"
- "How do you find all `.cpp` files containing `TODO`?"
- "Walk through debugging a segfault on Linux."
- "What does `set -e` do in bash?"

**Industry:**

- CI pipelines are bash + cmake + ctest.
- On-call uses **`ssh`**, **`tail -f /var/log/...`**, **`kill`**, **`gdb` attach**.
- Log analysis: **`grep`**, **`awk`**, ELK/Grafana downstream.

---

## 16. FAQs

**Q: `grep` vs `ripgrep` (`rg`)?**  
**A:** `rg` is faster, respects `.gitignore` by default. Know `grep` for universal availability.

**Q: Why does `cmake` generate Makefiles?**  
**A:** CMake is a **meta-build** generator; it can also emit Ninja, Visual Studio projects.

**Q: Can I use `lldb` instead of `gdb` on Linux?**  
**A:** Yes if installed; commands differ slightly (`breakpoint set` vs `break`).

**Q: `scp` vs `rsync`?**  
**A:** `rsync` incremental sync, resumes, preserves more; `scp` simpler one-shot copy.

**Q: What is `nproc`?**  
**A:** Prints number of processing units — use for parallel `-j` flag.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `cmd1 | cmd2` connects:
   A) stderr to stdin B) stdout of cmd1 to stdin of cmd2 C) files D) PIDs
2. `grep -r` searches:
   A) Running processes B) Recursively in directories C) Package database D) Kernel only
3. SIGKILL number:
   A) 2 B) 9 C) 15 D) 11
4. `tail -f log` is used to:
   A) Delete log B) Follow log as it grows C) Sort log D) Compress log
5. `which cmake` fails — likely:
   A) cmake not in PATH B) Permission on /etc C) Inode full D) SIGKILL
6. `set -e` in bash:
   A) Ignores errors B) Exits on first failing command C) Enables debug D) Sets PATH
7. `awk '{print $1}'` prints:
   A) Last field B) First field C) Filename only D) Line number
8. `find . -name "*.o"` finds:
   A) Object files B) Source only C) Directories named o D) Processes
9. Merge stderr into stdout before pipe:
   A) `2>&1 |` B) `| 2>` C) `&>` only D) `<<`
10. Debug symbols added with g++ flag:
    A) `-O3` B) `-g` C) `-s` D) `-shared`
11. `valgrind` primarily detects:
    A) Syntax errors B) Memory leaks and invalid access C) Network latency D) Git conflicts
12. `strace` shows:
    A) Assembly code B) System calls C) Git history D) CPU temperature
13. `sudo apt update`:
    A) Upgrades all packages B) Refreshes package index C) Removes cache D) Installs build-essential
14. `scp file user@host:` copies:
    A) host to local only B) local file to remote C) Only directories D) Processes
15. `sort -n` sorts:
    A) Alphabetically only B) Numerically C) By inode D) By PID
16. `uniq -c` requires:
    A) Sorted input typically B) Root C) Binary files D) GUI
17. `kill -15` sends:
    A) SIGKILL B) SIGTERM C) SIGINT D) SIGHUP
18. CMake out-of-source build dir convention:
    A) `/etc/build` B) `build/` separate from sources C) `/tmp` only D) source root
19. `wc -l` counts:
    A) Words B) Characters C) Lines D) Files
20. `sed 's/old/new/'` without `g` flag:
    A) Replaces all on each line B) First match per line only C) Deletes lines D) Sorts

### 17.2 Output Prediction (10)

1. `echo hello | wc -c` → ?
2. `echo -e "a\na\nb" | sort | uniq -c` → (three lines with counts)?
3. `false; echo $?` → ?
4. `echo test > f; cat f` → ?
5. `grep NOTFOUND file.txt` when no match; echo exit `$?` → ?
6. `head -c 5 <<< "hello world"` → ?
7. `awk '{print NF}' <<< "one two three"` → ?
8. `cut -d: -f1 <<< "foo:bar:baz"` → ?
9. `yes | head -n 3` → ?
10. `cmake --version 2>/dev/null | head -1` → (starts with)?

### 17.3 Debugging (10)

1. Script prints `$'\r': command not found`. Cause?
2. Pipeline `g++ main.cpp | grep error` never shows errors. Fix?
3. `kill $PID` says "No such process". Causes?
4. `./build.sh: permission denied`. Fixes?
5. `find . -name *.cpp` returns unexpected files. Bug in command?
6. valgrind reports "Invalid read" — next debugging step?
7. `ssh host` hangs at connection. Checks?
8. `make: command not found` after cmake. Missing?
9. `awk` prints blank — forgot to set FS for CSV. Fix for `a,b,c`?
10. Binary runs locally, `scp` to server, `./app` fails "cannot execute". Cause?

### 17.4 Coding (10)

1. Write `build.sh`: cmake configure + build + run tests if present.
2. One-liner: count `.cpp` files under `src/`.
3. Pipeline: top 5 words in `README.md` (hint: tr, sort, uniq, head).
4. Script: kill all processes named `sleep` owned by you (safely check first).
5. `grep -rn "FIXME" src/` saved to `fixme.txt`.
6. Compile with `-fsanitize=address` and run — trigger leak, read report.
7. `strace -e openat ./app 2>&1 | grep '\.so'` — list loaded libs.
8. `sed` script: comment out line containing `DEBUG` in config.
9. `scp` project to remote and SSH run `./build.sh`.
10. Full mini CMake project + `apt` package list file `packages.txt`.

### 17.5 Advanced Coding (5)

1. Bash function `retry()` — run command up to N times until success.
2. Parse `build.log` with awk: file, line, message for gcc errors.
3. Parallel `grep TODO` across files using `xargs -P`.
4. gdb script batch: run, print variable, quit — for CI regression.
5. Dockerfile: `apt install`, cmake build, run binary — minimal.

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Debug production segfault with only core dump." → gdb, bt, symbols, deploy `-g` separately.
2. **(SRE)** "Disk full on CI runner." → `df -h`, clean `build/`, `/tmp`, docker prune.
3. **(HFT)** "Build must be reproducible." → pinned apt versions, cmake preset, hash artifacts.
4. **(Embedded)** "Cross-compile on x86 for ARM." → toolchain file, `CMAKE_TOOLCHAIN_FILE`.
5. **(Team lead)** "Standardize dev environment." → `build.sh`, `packages.txt`, document WSL/Linux.

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-B, 4-B, 5-A, 6-B, 7-B, 8-A, 9-A, 10-B, 11-B, 12-B, 13-B, 14-B, 15-B, 16-A, 17-B, 18-B, 19-C, 20-B.

**Output Prediction:**
1. **6** (hello + newline = 6 bytes) or 5 if `echo -n` — default echo adds `\n` → **6**
2. `2 a`, `1 b` (order may swap after sort: `1 b`, `2 a`)
3. **1** (false returns 1)
4. **test**
5. **1** (grep no match)
6. **hello**
7. **3**
8. **foo**
9. three lines of **y**
10. **cmake version 3.x.x**

**Debugging:**
1. CRLF line endings — `dos2unix` or `sed -i 's/\r$//'`.
2. Add **`2>&1`** before pipe: `g++ ... 2>&1 | grep error`.
3. Process already exited or wrong PID.
4. **`chmod +x build.sh`** or run `bash build.sh`.
5. Quote glob: **`-name '*.cpp'`**.
6. Run under **gdb**, get **bt**, fix line.
7. Network, firewall, key, DNS — `ssh -v`.
8. Install **build-essential** / use **`cmake --build`** not raw make.
9. **`awk -F, '{print $1}'`** or `-F','`.
10. Wrong architecture (x86 binary on ARM) or missing **execute** bit / **ld-linux** loader.

**Coding:** Verify scripts run; check exit codes and output files.

**Advanced:** `retry()` loop with sleep; awk `/error:/` pattern; xargs `-P $(nproc)`.

---

## 18. Memory Tricks

- **"2>&1 before |"** — catch **errors** in pipes (compiler stderr).
- **SIGTERM 15 = polite**; **SIGKILL 9 = no appeal** (9 is bigger → harsher).
- **find name quote** — `'*.cpp'` or find eats the glob.
- **uniq needs sort** — *"sort first, uniq second"*.
- **CMake two-step:** *"Configure (`cmake -S -B`), then Build (`cmake --build`)"*.
- **gdb bt** — *"backtrace tells the crash story"*.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Daily C++ work on Linux is shell-driven: **file commands** manage the tree; **`grep`/`find`** locate code and errors; **pipes** chain filters; **redirection** captures logs; **`ps`/`kill`** manage processes; **bash scripts** automate **cmake/g++** builds. **`gdb`** inspects crashes, **`strace`** syscalls, **`valgrind`** memory. **`apt`** installs tools; **`ssh`/`scp`** reach remote machines. Quote variables, merge stderr, build out-of-source, and prefer polite **SIGTERM** before **SIGKILL**.

**Pointer-based recap:**
- → **Pipe `|`** = stdout → stdin; **`2>&1`** merges stderr.
- → **`grep -rn`**, **`find -name`**, **`which`** for search/locate.
- → **`ps aux`**, **`top`**, **`kill -15`** then **`-9`** if needed.
- → **`set -euo pipefail`** for safe scripts.
- → **`cmake -S . -B build && cmake --build build -j$(nproc)`**
- → **`-g -O0`** for gdb; **valgrind** for leaks; **strace** for syscalls.
- → **`sudo apt install build-essential cmake gdb`**
- → **`ssh user@host`**, **`scp file user@host:path`**

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────── LINUX SHELL & C++ DEV CHEAT SHEET ──────────────────┐
│ FILES: ls -la  cd  pwd  cp -r  mv  rm  mkdir -p  cat  less  head tail│
│ SEARCH: grep -rn pat dir  find . -name '*.cpp'  which g++            │
│ PROC: ps aux | grep x  top  kill -15 PID  kill -9 PID               │
│ REDIR: > >> 2> &> 2>&1 | tee log                                     │
│ TEXT: sort | uniq -c  wc -l  cut -d: -f1  awk '{print $1}'  sed s/// │
│ BUILD: cmake -S . -B build && cmake --build build -j$(nproc)         │
│        g++ -std=c++20 -Wall -Wextra -g main.cpp -o app               │
│ DEBUG: gdb ./app (run, bt, break, print)  strace ./app               │
│        valgrind --leak-check=full ./app                              │
│ APT: sudo apt update && sudo apt install build-essential cmake gdb   │
│ REMOTE: ssh user@host  scp -r dir user@host:~/path                  │
└──────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Pipe* connects stdout of left command to stdin of right.
- *SIGTERM (15)* = graceful; *SIGKILL (9)* = force, uncatchable.
- *Compiler errors in pipe* — use `2>&1 | grep`.
- *Segfault debug* — compile `-g`, run gdb, `bt`.
- *Out-of-source build* — never pollute source with `.o` files.

---

*End of Chapter 69. Next: [Week 9 Revision](week-09-revision.md).*
