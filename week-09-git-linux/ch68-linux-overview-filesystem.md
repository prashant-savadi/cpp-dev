# Chapter 68 — Linux Overview, Filesystem & Permissions

> **Frequency:** ⭐⭐⭐⭐ (Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 10–20 min | **Importance:** 9/10
>
> **Section:** S19 Linux & Shell | **Week:** 9 | **Prerequisites:** Ch 66–67 (Git basics). No prior Linux experience assumed.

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

- Explain what **Linux** is, how the **kernel** differs from **userspace**, and why C++ engineers use it daily.
- Name major **distributions** (Ubuntu, Debian, Fedora, RHEL) and pick one for development.
- Navigate the **Filesystem Hierarchy Standard (FHS)**: `/`, `/home`, `/etc`, `/var`, `/usr`, `/tmp`.
- Describe how Linux stores files using **inodes**, and distinguish **hard links** from **symbolic (soft) links**.
- Read and set **permissions** (`rwx`), use **`chmod`**, **`chown`**, and understand **`umask`**.
- Explain **users**, **groups**, and **`sudo`** privilege escalation.
- Configure and inspect **`PATH`** and other **environment variables** for C++ builds.

---

## 2. Prerequisites

- You can open a terminal (native Linux, WSL on Windows, or macOS Terminal).
- You have completed Git basics (Ch 66–67) or can clone a repo.
- Check your environment:

```bash
uname -a          # kernel info
whoami            # current username
echo $SHELL       # default shell (bash, zsh, ...)
```

- **No prior Linux administration experience is assumed.** Every term is defined here the first time it appears.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Most production C++ runs on **Linux servers** — cloud VMs, containers, CI runners, embedded boards. Even if you develop on Windows or macOS, you will eventually SSH into a Linux box to build, debug, deploy, or investigate a crash. You need a mental map of *where things live* and *who is allowed to touch them*.

### Analogy: a secured office building

| Office building | Linux equivalent |
|-----------------|------------------|
| Building foundation & utilities (electricity, plumbing) | **Kernel** — schedules CPU, manages memory, talks to hardware |
| Tenants, desks, filing cabinets | **Userspace** — programs, files, shells |
| Floor directory ("3rd floor = Engineering") | **FHS** — `/home` = people, `/etc` = config, `/var` = changing data |
| Name tag on a drawer vs the drawer itself | **Filename** (directory entry) vs **inode** (actual file metadata + data blocks) |
| Key card access levels | **Permissions** (`rwx`) + **groups** |
| Building manager who can unlock any door | **`root`** user + **`sudo`** |

Two insights fall out immediately:

1. **Everything is a file** (or file-like) in Linux — regular files, directories, devices, sockets. Permissions and paths work uniformly.
2. **The kernel enforces rules; userspace plays inside them.** Your shell cannot bypass `chmod` — only root (via `sudo`) can override ownership in most cases.

---

## 4. Complete Explanation (Theory)

### 4.1 Linux, the Kernel, and Userspace

**Linux** properly refers to the **kernel** — the core program that boots the machine, schedules processes, manages virtual memory, handles interrupts, and mediates all hardware access.

Everything else — your shell, `g++`, `git`, desktop apps — runs in **userspace** (also called **user mode**). Userspace programs request services from the kernel through **system calls** (`open`, `read`, `write`, `fork`, `exec`, `mmap`, ...).

```text
┌─────────────────────────────────────────────────────────┐
│  USERSPACE (your programs)                              │
│  bash, g++, cmake, gdb, your C++ binary, git            │
└───────────────────────────┬─────────────────────────────┘
                            │ system calls (API boundary)
┌───────────────────────────▼─────────────────────────────┐
│  LINUX KERNEL                                           │
│  scheduler, VM, VFS (filesystem), network stack, drivers│
└───────────────────────────┬─────────────────────────────┘
                            │
                     hardware (CPU, RAM, disk, NIC)
```

When an interviewer asks "What is Linux?", a strong answer: *"The kernel; distributions bundle it with userspace tools."*

### 4.2 Distributions (Distros)

A **distribution** packages the Linux kernel with:

- A **package manager** (`apt`, `dnf`, `pacman`, ...)
- Core utilities (GNU coreutils, OpenSSH, systemd)
- Default configurations

| Distro | Package mgr | Typical use |
|--------|-------------|-------------|
| **Ubuntu** | `apt` | Beginner-friendly dev, cloud, WSL default |
| **Debian** | `apt` | Stable servers |
| **Fedora** | `dnf` | Bleeding-edge desktop, Red Hat upstream |
| **RHEL / Rocky / Alma** | `dnf`/`yum` | Enterprise servers |
| **Arch** | `pacman` | Rolling release, DIY |

For this book, examples assume **Ubuntu/Debian** with `apt`. Commands translate with minor changes on other distros.

### 4.3 Filesystem Hierarchy Standard (FHS)

The **FHS** defines where files *should* live so admins and tools find them predictably.

| Path | Purpose | C++ dev examples |
|------|---------|------------------|
| `/` | Root of the tree | Never store personal projects here |
| `/home/<user>` | User home directories | `~/projects/myapp`, `.bashrc`, `.gitconfig` |
| `/etc` | System-wide configuration | `/etc/ssh/sshd_config`, `/etc/environment` |
| `/var` | Variable data (logs, caches, databases) | `/var/log/syslog`, package caches |
| `/usr` | User programs & read-only data | `/usr/bin/g++`, `/usr/include`, `/usr/lib` |
| `/tmp` | Temporary files (often cleared on reboot) | scratch builds, test outputs |
| `/bin`, `/sbin` | Essential binaries (often symlinked to `/usr/bin`) | `ls`, `cp`, `mount` |
| `/dev` | Device files | `/dev/null`, `/dev/sda` |
| `/proc` | Virtual filesystem exposing kernel/process info | `/proc/cpuinfo`, `/proc/<pid>/` |

**`~`** is shorthand for your home directory. **`$HOME`** is the environment variable with the same value.

### 4.4 Files, Inodes, and Links

Linux separates **names** from **file identity**:

- A **directory entry** maps a filename → **inode number**.
- An **inode** stores metadata: permissions, owner, size, timestamps, pointers to data blocks.
- Multiple directory entries can point to the **same inode** → **hard links**.

```bash
ls -li report.txt backup.txt
# 1234567 -rw-r--r-- 2 alice dev 4096 Jul  8 10:00 report.txt
# 1234567 -rw-r--r-- 2 alice dev 4096 Jul  8 10:00 backup.txt
#         ^ link count = 2 (two names, one inode)
```

**Hard link rules:**

- Same filesystem only (cannot cross partitions).
- Cannot hard-link directories (usually).
- Deleting one name decrements link count; data removed when count hits 0.

**Symbolic link (symlink):** a special file containing a **path string** to another file.

```bash
ln -s /home/alice/project/build/app ./run-app
ls -l run-app
# lrwxrwxrwx 1 alice dev 28 Jul  8 10:05 run-app -> /home/alice/project/build/app
```

Symlinks can cross filesystems and can dangle if the target is deleted.

### 4.5 Permissions: `rwx`, Owner, Group, Others

Each inode has **9 permission bits** in three triads:

```text
  owner (u)   group (g)   others (o)
    r w x       r w x       r w x
```

| Letter | On file | On directory |
|--------|---------|----------------|
| **r** (4) | Read contents | List directory entries (`ls`) |
| **w** (2) | Write/modify | Create/delete/rename entries inside |
| **x** (1) | Execute as program | **Enter** (`cd`) the directory |

Example: `-rw-r--r--` → owner read+write; group read; others read.

**Special bits (know for interviews):**

- **`setuid`** on executable: runs with owner's privileges (e.g., `passwd`).
- **`setgid`** on directory: new files inherit group.
- **Sticky bit** on `/tmp`: only owner can delete their own files.

### 4.6 `chmod`, `chown`, and `umask`

**`chmod`** changes permission bits:

```bash
chmod u+x build.sh          # add execute for owner
chmod 755 myapp             # rwxr-xr-x  (octal)
chmod go-w secrets.txt      # remove write from group/others
```

**Octal notation:** r=4, w=2, x=1; sum per triad. `755` = `111 101 101`.

**`chown`** changes owner and/or group (usually requires `sudo`):

```bash
sudo chown alice:dev team.log
sudo chown -R www-data:www-data /var/www/html
```

**`umask`** subtracts default permissions from new files. Common `umask 022`:

```text
Default file: 666 - 022 = 644  (-rw-r--r--)
Default dir:  777 - 022 = 755  (drwxr-xr-x)
```

Check with `umask` (prints `0022`; leading zero is special-bit mask).

### 4.7 Users, Groups, and `sudo`

Every process runs as a **user**. Users belong to one **primary group** and optionally **supplementary groups**.

```bash
id
# uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),999(docker)
```

**`root`** (uid 0) bypasses most permission checks — use sparingly.

**`sudo`** runs a command with elevated privileges, logging the action:

```bash
sudo apt update
sudo -u bob cat /home/bob/private.log   # run as another user
```

`/etc/sudoers` (edit with `visudo`) defines who may `sudo`.

### 4.8 `PATH` and Environment Variables

**Environment variables** are key=value strings inherited by child processes.

**`PATH`** is a colon-separated list of directories searched for executables:

```bash
echo $PATH
# /usr/local/bin:/usr/bin:/bin:/usr/games

which g++
# /usr/bin/g++

./myapp          # must use ./ if not in PATH
export PATH="$HOME/.local/bin:$PATH"   # prepend custom tools
```

Other variables C++ devs use daily:

| Variable | Purpose |
|----------|---------|
| `HOME` | Home directory |
| `USER` | Username |
| `SHELL` | Default shell |
| `LANG` | Locale (affects sorting, messages) |
| `CC`, `CXX` | Override default compiler |
| `LD_LIBRARY_PATH` | Extra shared-library search path (use carefully) |
| `CMAKE_PREFIX_PATH` | Hint CMake where to find dependencies |

Set persistently in `~/.bashrc` or `~/.profile` (login shells).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 FHS Tree (simplified)

```text
/
├── bin/  ──► (symlink) essential user binaries
├── boot/     kernel images, initramfs
├── dev/      device files (/dev/null, /dev/sda)
├── etc/      ★ system configuration
│   ├── passwd, group, sudoers
│   └── ssh/sshd_config
├── home/     ★ user home directories
│   └── alice/
│       ├── projects/cpp-app/
│       ├── .bashrc
│       └── .gitconfig
├── proc/     virtual: process & kernel info
├── root/     root's home (not /)
├── tmp/      ★ temporary scratch (world-writable + sticky)
├── usr/      ★ programs, headers, libraries
│   ├── bin/      g++, git, cmake
│   ├── include/  C/C++ headers
│   └── lib/      .so shared libraries
└── var/      ★ logs, caches, spool
    └── log/
        └── syslog
```

### 5.2 Permission Bits on a File

```text
  ls -l output:  - r w x  r w x  r w x   1  alice  dev  1024  Jul 8  app
                 │ └─┬─┘  └─┬─┘  └─┬─┘
                 │  u      g      o
                 │
                 file type (- = regular, d = directory, l = symlink)

  Octal 755 =  rwx r-x r-x
               4+2+1 4+1 4+1
               7     5   5
```

### 5.3 Inode and Hard Links

```text
  Directory "docs/"          Inode 12345              Data blocks
  ┌─────────────────┐       ┌──────────────┐         ┌──────────┐
  │ report.txt ────────►    │ mode, owner  │ ──────► │ "Hello"  │
  │ backup.txt  ────────►   │ size, links=2│         └──────────┘
  └─────────────────┘       └──────────────┘

  Symlink (separate inode):
  run-app (inode 99999) ──contains path string──► /usr/local/bin/myapp
```

---

## 6. Syntax Reference

```bash
# Navigation & inspection
pwd                          # print working directory
cd /path/to/dir              # change directory
cd ~                         # go home
ls -la                       # long listing, include hidden

# Permissions
chmod [ugoa][+-=][rwxXst] file...
chmod 644 file               # octal
chown user:group file
umask                        # show; umask 027 to set

# Links
ln target hardlink           # hard link
ln -s target symlink         # symbolic link
readlink -f symlink          # resolve to absolute path

# Users & privilege
whoami
id
groups
sudo command

# Environment
export VAR=value
echo $VAR
env                          # print all
printenv PATH

# File metadata
stat filename
file filename                # guess file type
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Explore FHS and permissions

```bash
cd ~
mkdir -p linux-lab/docs
cd linux-lab
echo "Build artifact v1" > docs/readme.txt
ls -la docs/
# expected:
# total 12
# drwxr-xr-x 2 alice alice 4096 Jul  8 12:00 .
# drwxr-xr-x 3 alice alice 4096 Jul  8 12:00 ..
# -rw-r--r-- 1 alice alice   18 Jul  8 12:00 readme.txt

chmod 640 docs/readme.txt
ls -l docs/readme.txt
# -rw-r----- 1 alice alice 18 Jul  8 12:00 readme.txt
```

### Example 2 — Hard link vs symlink

```bash
cd ~/linux-lab
echo "shared data" > original.txt
ln original.txt hardlink.txt
ln -s original.txt softlink.txt
ls -li original.txt hardlink.txt softlink.txt
# same inode number for original and hardlink; different for softlink

rm original.txt
cat hardlink.txt
# shared data          ← still works (inode alive)
cat softlink.txt
# cat: softlink.txt: No such file or directory   ← dangling symlink
```

### Example 3 — `umask` and new file permissions

```bash
umask
# 0022
touch newfile.txt
mkdir newdir
ls -ld newfile.txt newdir
# -rw-r--r-- 1 alice alice 0 ... newfile.txt
# drwxr-xr-x 2 alice alice 4096 ... newdir

umask 077
touch secret.txt
ls -l secret.txt
# -rw------- 1 alice alice 0 ... secret.txt
umask 022    # restore common default
```

### Example 4 — `PATH` and finding tools

```bash
echo $PATH
which g++ cmake make git
# /usr/bin/g++
# /usr/bin/cmake
# /usr/bin/make
# /usr/bin/git

mkdir -p ~/.local/bin
echo '#!/bin/bash
echo "Hello from custom tool"' > ~/.local/bin/hello-dev
chmod +x ~/.local/bin/hello-dev
export PATH="$HOME/.local/bin:$PATH"
hello-dev
# Hello from custom tool
```

### Example 5 — Small C++ project with CMake on Linux

Create a minimal project and build it:

```bash
mkdir -p ~/linux-lab/greet/{src,build}
cat > ~/linux-lab/greet/CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.16)
project(greet CXX)
set(CMAKE_CXX_STANDARD 20)
add_executable(greet src/main.cpp)
EOF

cat > ~/linux-lab/greet/src/main.cpp << 'EOF'
#include <iostream>
int main() {
    std::cout << "Hello from Linux build\n";
    return 0;
}
EOF

cd ~/linux-lab/greet/build
cmake ..
cmake --build .
./greet
# Hello from Linux build

ls -l greet
# -rwxr-xr-x 1 alice alice ... greet   ← executable bit set automatically
```

Compile directly with g++ (no CMake):

```bash
g++ -std=c++20 -Wall -Wextra ~/linux-lab/greet/src/main.cpp -o ~/linux-lab/greet/greet-direct
~/linux-lab/greet/greet-direct
# Hello from Linux build
```

---

## 8. Step-by-Step Walkthroughs

### Walkthrough — What happens when you run `./greet`?

1. Shell parses `./greet` → path relative to current directory.
2. Kernel checks **execute permission** on `greet` and **execute+read** on each directory in the path (`build/`).
3. Kernel loads the **ELF executable** via `execve` system call.
4. Dynamic linker (`/lib64/ld-linux-x86-64.so.2`) loads shared libs (`libc.so.6`).
5. CRT runs static initializers, then **`main()`**.
6. Process runs as your **uid/gid** — it cannot read files you cannot read.

If permissions are wrong:

```bash
chmod 644 greet        # remove execute
./greet
# bash: ./greet: Permission denied
```

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy workflow | Modern workflow |
|--------|-----------------|-----------------|
| Build location | `/usr/local` manual `make install` | Project-local `build/` dir, never install to system paths |
| Headers | `/usr/include` global | vcpkg, Conan, system packages via `apt` |
| Compiler default | GCC 4.x / C++98 | GCC 11+ / Clang 16+ with `-std=c++20` |
| Config files | `/etc/profile` only | `~/.bashrc`, direnv, `.env` files, CI env |
| Permissions model | loose shared dev boxes | containers (run as non-root), minimal `sudo` |

---

## 10. Cross-Language Comparison

**Platform comparison for C++ development** (the cross-cutting concern for this chapter):

| Aspect | Linux | Windows | macOS |
|--------|-------|---------|-------|
| Shell default | bash | PowerShell / cmd | zsh |
| Path separator | `/` | `\` | `/` |
| Executable suffix | none | `.exe` | none (`.app` bundle) |
| Library extension | `.so` | `.dll` | `.dylib` |
| Package mgr | `apt`, `dnf`, ... | vcpkg, Chocolatey, VS Installer | Homebrew |
| Typical compiler | g++, clang++ | MSVC, clang-cl | clang++ (Xcode) |
| Debug tools | gdb, lldb, valgrind | Visual Studio debugger | lldb |
| Root/admin | `root` / `sudo` | Administrator / UAC | root / `sudo` |
| Config location | `/etc`, `~/.bashrc` | `%AppData%`, Registry | `/etc`, `~/.zshrc` |
| CI default | Ubuntu runners | Windows runners | macOS runners |
| Line endings | LF | CRLF (Git may convert) | LF |

| Aspect | C++ on Linux | Python on Linux | Rust on Linux |
|--------|--------------|-----------------|---------------|
| Build tool | cmake, make, ninja | pip, venv | cargo |
| Install deps | `apt install libfoo-dev` | `pip install` | crates.io automatic |
| Binary output | ELF executable | interpreted / venv | ELF via cargo |
| Debug | gdb + core dumps | pdb / print | rust-gdb, lldb |

---

## 11. Compiler Behavior & Memory Implications

Linux **executables** are **ELF** files. The kernel maps segments into virtual memory:

- **`.text`** — read-only executable code.
- **`.data`/`.bss`** — global/static data.
- **heap** — grows via `brk`/`mmap` (`new`, `malloc`).
- **stack** — function frames, grows downward.

File permissions affect **build artifacts**:

- Object files (`.o`) need only read/write — not execute.
- Final binaries need **execute** (`chmod +x` or linker sets mode).

**`/proc/<pid>/maps`** shows memory layout at runtime:

```bash
./greet &
PID=$!
head -5 /proc/$PID/maps
kill $PID
```

The **Virtual File System (VFS)** layer lets the kernel treat ext4, tmpfs, `/proc`, and `/dev` uniformly through the same `open/read/write` API — the same API your C++ `std::fstream` ultimately uses.

---

## 12. Performance Considerations

- Put **build trees on local SSD**, not network mounts — linker I/O heavy.
- `/tmp` may be **tmpfs** (RAM) — fast scratch, but limited size and may not persist.
- Avoid building as **root** — root-owned `build/` files break CI scripts.
- **`/usr`** on read-only root filesystems (containers) — install tools in image build stage, not at runtime.
- Large projects: use **`ccache`** to cache compilation (stored under `/var` or `~/.ccache`).

---

## 13. Common Mistakes

- **`chmod 777`** on everything "to fix permissions" — security disaster; fix owner/group instead.
- **Running build scripts with `sudo`** — creates root-owned files in your project tree.
- **Storing projects in `/tmp`** — may be wiped on reboot; not backed up.
- **Confusing `./app` with `app`** — current directory is usually **not** in `PATH` (by design).
- **Dangling symlinks** after moving directories — use relative symlinks carefully or document paths.
- **Hard-linking across filesystems** — fails silently with error; use symlinks instead.
- **Forgetting execute on directories** — cannot `cd` into dir without `x` for your user.
- **Editing `/etc/sudoers` with a normal editor** — syntax error can lock you out; use `visudo`.

---

## 14. Best Practices & Coding Standards

- Keep source in **`~/projects`** or `/home/<user>/work` — never in `/`.
- Use **`build/` or `out/`** directories listed in `.gitignore`.
- Project scripts: **`chmod +x scripts/build.sh`** and shebang `#!/usr/bin/env bash`.
- Set **`umask 022`** (or stricter `027` on shared servers) in shell profile.
- Prefer **`sudo` for one command**, not `sudo -i` / root shell habit.
- Document required **`apt`** packages in README for reproducible Linux setup.
- Use **`install -d -m 755`** in Makefiles instead of `mkdir; chmod` sequences.

---

## 15. Interview Expectations & Real Industry Usage

**Interviewers probe:**

- "Explain `/etc`, `/var`, `/usr`, `/home`."
- "What does `chmod 755` mean?"
- "Difference between hard and soft link?"
- "What is an inode?"
- "Why can't you run `./myprogram` even when it exists?"
- "What does `umask` do?"

**Industry usage:**

- Docker images follow FHS inside containers.
- CI scripts assume **`$HOME`**, **`$PATH`**, non-root user.
- Deployment configs live in **`/etc`** or orchestrator secrets.
- Logs aggregated from **`/var/log`**.

---

## 16. FAQs

**Q: Is WSL "real Linux"?**  
**A:** WSL2 runs a real Linux kernel in a lightweight VM. Paths and permissions behave like Linux; interop with Windows paths needs care (`/mnt/c/...`).

**Q: Why is `root` dangerous for daily dev?**  
**A:** One typo can destroy the system (`rm -rf /`). Build files owned by root break normal workflows.

**Q: Can two files have the same inode?**  
**A:** Yes — hard links are multiple names for one inode.

**Q: What's the difference between `~/.bashrc` and `~/.profile`?**  
**A:** `.profile` runs for login shells; `.bashrc` for interactive non-login bash. Put `PATH` exports in the file your shell actually sources.

**Q: Why `644` for source files and `755` for directories?**  
**A:** Default `umask 022` subtracts group/other write from 666/777. Directories need `x` so you can traverse them.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Try first.

### 17.1 Multiple Choice (20)

1. The Linux **kernel** is responsible for:
   A) Running bash only B) Scheduling CPU and managing memory C) Compiling C++ D) Git hosting
2. `/etc` typically contains:
   A) User home folders B) System configuration C) Temporary files D) User downloads
3. `/var/log` is found under:
   A) `/usr` B) `/home` C) `/var` D) `/tmp`
4. An **inode** stores:
   A) Only the filename B) File metadata and data block pointers C) Environment variables D) PATH
5. **Hard links** share:
   A) Only the filename B) The same inode number C) Always the same directory D) Symlink target path
6. `chmod 600` means:
   A) rwx for all B) rw- for owner only C) r-x for group D) rwxr-xr-x
7. `umask 022` on a new file (default 666) yields:
   A) 644 B) 600 C) 755 D) 777
8. To add execute for the owner: `chmod ___ file`
   A) `o+x` B) `u+x` C) `g-x` D) `a-r`
9. **`sudo`** is used to:
   A) Switch shells B) Run a command as another user (often root) C) Change PATH D) Create symlinks
10. Which path is a user's home?
    A) `/root` for everyone B) `/home/username` C) `/usr/alice` D) `/etc/home`
11. A **symlink** is:
    A) A duplicate inode B) A file containing a path to another file C) Always a directory D) Same as hard link
12. Missing **`x`** on a directory prevents:
    A) Listing with `ls` B) `cd` into it C) Reading files inside if you know names D) Both B and sometimes C
13. `which g++` searches directories in:
    A) `/etc` B) `$PATH` C) `$HOME` only D) `/tmp`
14. Primary group shown by:
    A) `chmod` B) `id` C) `umask` D) `stat` only
15. Sticky bit on `/tmp` ensures:
    A) Only root writes B) Users delete only their own files C) Files never deleted D) World read-only
16. `/usr/bin` typically holds:
    A) Kernel source B) User-installed programs from packages C) Personal projects D) Swap files
17. Deleting the last hard link to an inode:
    A) Always keeps data B) Frees data when link count hits 0 C) Breaks kernel D) Creates symlink
18. `export VAR=1` affects:
    A) Only current command B) Current shell and child processes C) All users system-wide D) Kernel only
19. Building in `/tmp` risk:
    A) Faster always B) May be cleared on reboot C) Requires root D) Cannot compile C++
20. `chown alice:dev file` requires:
    A) Nothing special B) Usually root/sudo unless you own file and rules allow C) Only read permission D) Symlink target

### 17.2 Output Prediction (10)

For each command sequence, predict key output or error (assume `umask 022`, user `alice`).

1. `touch f; ls -l f` → permissions line?
2. `mkdir d; ls -ld d` → permissions line?
3. `echo hi > a; ln a b; ls -l a b` → link count in first column?
4. `ln -s a c; ls -l c` → first character of mode?
5. `chmod 000 f; cat f` as owner → error?
6. `umask 077; touch s; ls -l s` → mode?
7. `PATH=/bin; g++ --version` when g++ is in `/usr/bin` → ?
8. `./script.sh` when mode is `-rw-r--r--` → ?
9. `readlink -f /proc/self/exe` → type of path returned?
10. `sudo ls /root` as user in group `sudo` → generally?

### 17.3 Debugging (10)

1. `cd /home/otheruser/project` → Permission denied. Why and fix?
2. `./app` → Permission denied but `ls -l app` shows `-rwxr-xr-x`. One directory in path lacks `x`. How to find?
3. Script runs on your machine, fails on CI with `command not found: cmake`. Cause?
4. After `sudo make install`, files in `build/` owned by root. Fix?
5. Symlink `build/current -> ../release-v2` broken after rename. Fix?
6. New files group-readable on shared server; want private files. `umask`?
7. `g++` not found but `apt install g++` done. Still missing — PATH issue. Check?
8. Hard link `ln file /otherdisk/file` fails. Why?
9. Cannot delete file in `/tmp` owned by another user. Expected? Why?
10. `export PATH=$PATH:/new/bin` not persisted next login. Fix?

### 17.4 Coding (10)

1. Create `~/fhs-demo/{etc,var,home}` mimicking roles; place sample files; document in README.txt.
2. Write `setup-perms.sh` that sets `755` on dirs and `644` on `.cpp`/`.h` under a tree.
3. Create hard link and symlink pair; demonstrate inode sameness with `ls -li`.
4. Build the greet CMake project from §7; capture `ls -l` of binary.
5. Add `~/.local/bin` to PATH in `~/.bashrc` idempotently.
6. Write a one-liner: find all `.sh` files without execute bit and `chmod u+x` them.
7. Use `stat` to print inode of a file and explain one field.
8. Create file with `umask 037`; record resulting mode.
9. `install -m 750 -d secure_dir` and verify.
10. Write minimal `CMakeLists.txt` + `main.cpp`; build out-of-source in `build/`.

### 17.5 Advanced Coding (5)

1. Script: given a path, walk up to root and print each directory's permissions; stop at first missing `x`.
2. Demonstrate `setgid` on directory: create shared group dir, show new files inherit group.
3. Compare disk usage of hard link vs two copies with `du` and `ls -li`.
4. Parse `/etc/passwd` field 6 (home dir) with `cut` — list users' homes.
5. Container-style: create read-only bind mount simulation discussion + script using `chmod a-w`.

### 17.6 Scenario-Based & Company Questions

1. **(Google/SRE)** "A service can't write logs. Walk through diagnosis." → permissions, disk full in `/var`, SELinux/AppArmor, user mismatch.
2. **(Bloomberg)** "Why do we build as non-root in CI?" → security, reproducible artifacts, no root-owned files.
3. **(Embedded)** "Root filesystem read-only — where do logs go?" → `/var` tmpfs overlay, remote logging.
4. **(Startup)** "New dev can't run `./build.sh`." → execute bit, shebang, line endings (CRLF), PATH.
5. **(Security)** "Explain why `chmod 777` on a binary is bad." → any user can replace/trojan the binary.

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-C, 4-B, 5-B, 6-B, 7-A, 8-B, 9-B, 10-B, 11-B, 12-D, 13-B, 14-B, 15-B, 16-B, 17-B, 18-B, 19-B, 20-B.

**Output Prediction:**
1. `-rw-r--r--`
2. `drwxr-xr-x`
3. Link count **2** on both lines
4. **`l`** (symlink)
5. **Permission denied** (no read bit)
6. `-rw-------`
7. **`command not found`** or similar (g++ not in `/bin`)
8. **`Permission denied`** (not executable)
9. Absolute path to current shell binary
10. **Lists /root contents** (if sudo authorized)

**Debugging:**
1. No `x` on `/home/otheruser` or not in ACL — use own home or get access.
2. `namei -l ./app` or check each path component with `ls -ld`.
3. CI PATH missing cmake install dir — install in CI yaml or use full path.
4. `sudo chown -R $USER:$USER build/`
5. Update symlink target: `ln -sf ../newname build/current`
6. `umask 077` or `066`
7. `echo $PATH`, `which g++`, `type g++`, reopen shell after apt.
8. Hard links cannot cross filesystems — use `ln -s`.
9. **Expected** — sticky bit on `/tmp`; only owner/root deletes.
10. Add export line to `~/.bashrc` or `~/.profile`.

**Coding:** Verify with `ls -l`, `ls -li`, `cmake --build`, and `echo $PATH` as appropriate.

**Advanced:** Document findings; `setgid` shown via `chmod g+s` and `ls -ld`; `du` counts once for hard-linked data.

---

## 18. Memory Tricks

- **"ETVTU"** — **E**tc config, **T**mp scratch, **V**ar variable, **U**sr programs (FHS hotspots).
- **"Read Write eXecute"** — letters match order; **X** sounds like execute.
- **Octal 755** — *"Full access for me (7), read-run for team and world (5-5)."*
- **Hard = same inode**; **Soft = shortcut path** (like Windows shortcut).
- **`umask` hides** bits — subtract from 666/777.
- **`./` means "here"** — PATH ignores here on purpose (security).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Linux is a **kernel** plus userspace tools packaged as **distros**. The **FHS** places config in `/etc`, logs and variable data in `/var`, programs in `/usr`, homes in `/home`, and scratch in `/tmp`. Files are **inode**-identified; names are directory entries. **Permissions** (`rwx` × u/g/o) gate read, write, and execute/traverse; **`chmod`**, **`chown`**, and **`umask`** manage them. Processes run as **users** in **groups**; **`sudo`** elevates carefully. **`PATH`** locates executables; export variables in shell profiles. C++ engineers build in local **`build/`** dirs, install deps via **`apt`**, and ship **ELF** binaries respecting permissions.

**Pointer-based recap:**
- → **Kernel** = hardware + syscalls; **userspace** = your tools and apps.
- → **FHS:** `/etc` config, `/var` logs, `/usr` bins/libs, `/home` users, `/tmp` scratch.
- → **Inode** = identity; **hard link** = same inode; **symlink** = path pointer.
- → **`chmod 755`** = `rwxr-xr-x`; **`umask 022`** → files `644`, dirs `755`.
- → **`sudo`** for admin; avoid root for daily builds.
- → **`PATH`** search order; use `./` for local binaries.
- → **CMake + g++** build in separate `build/` directory on Linux.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── LINUX FS & PERMS CHEAT SHEET ────────────────────┐
│ FHS:  /etc=config  /var=logs,cache  /usr=programs  /home=users       │
│       /tmp=scratch (sticky)  ~=$HOME                             │
│                                                                      │
│ PERMS: r=4 w=2 x=1   triads u/g/o   dir x = traverse (cd)          │
│ chmod 755 f   chmod u+x f   chown user:grp f   umask (default perms)│
│                                                                      │
│ LINKS: ln = hard (same inode)   ln -s = symlink (path)             │
│                                                                      │
│ WHO:  whoami  id  groups  sudo cmd                                 │
│ ENV:  export VAR=val  echo $PATH  which g++                         │
│                                                                      │
│ BUILD: mkdir build && cd build && cmake .. && cmake --build .       │
│        g++ -std=c++20 -Wall -Wextra main.cpp -o app && ./app       │
└──────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Inode* = file metadata + data block pointers; name is separate.
- *Hard link* = same inode; *symlink* = file with path text.
- *`umask 022`* → new files 644, dirs 755.
- *Why `./app`?* — current dir not in PATH for security.
- *`/var`* = variable data (logs, spools, caches).

---

*End of Chapter 68. Next: [Chapter 69 — Linux Commands, Shell & C++ Dev Workflow](ch69-linux-commands-shell.md).*
