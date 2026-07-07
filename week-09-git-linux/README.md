# Week 9 — Git & Linux Essentials for C++ Engineers

> **Sections covered:** S18 (Git & Version Control), S19 (Linux & Shell) · **Chapters:** 66–69 · **Budget:** 18 hours
>
> **Exit milestone:** *"I can navigate a Linux dev environment and use Git confidently in a team workflow."*

---

## Learning Goals
- Explain what Git is, why it exists, and how it differs from centralized VCS.
- Use essential Git commands: init, clone, status, add, commit, log, diff, branch, merge, rebase, stash, remote, push, pull.
- Resolve common Git scenarios: merge conflicts, undo mistakes, cherry-pick, interactive rebase (overview).
- Navigate the Linux filesystem, understand permissions, and use pipes/redirection.
- Run essential Linux commands for daily C++ development: file ops, search, processes, build/debug tooling, environment variables.
- Connect Git + Linux to real C++ workflows (CMake builds, gdb, valgrind, CI).

## Topics & Chapters
| Ch | Title | Frequency | Est. hrs |
|---:|-------|:---------:|:--------:|
| [66](ch66-git-overview-fundamentals.md) | Git Overview & Fundamentals | ⭐⭐⭐⭐ | 2.5 |
| [67](ch67-git-commands-workflows.md) | Git Commands, Branching & Team Workflows | ⭐⭐⭐⭐ | 2.5 |
| [68](ch68-linux-overview-filesystem.md) | Linux Overview, Filesystem & Permissions | ⭐⭐⭐⭐ | 2.5 |
| [69](ch69-linux-commands-shell.md) | Linux Commands, Shell & C++ Dev Workflow | ⭐⭐⭐⭐ | 2.5 |

## Daily Milestones
| Day | Hours | Plan |
|-----|:-----:|------|
| Mon | 2.5 | Ch 66 — concepts + hands-on in a test repo |
| Tue | 2.5 | Ch 67 — branching, merge, remote workflow |
| Wed | 2.5 | Ch 68 — filesystem, permissions, users |
| Thu | 2.5 | Ch 69 — commands, pipes, build/debug on Linux |
| Fri | 2.5 | Exercises across all chapters + scenario drills |
| Sat | 3.0 | **Mock:** Git + Linux troubleshooting scenarios |
| Sun | 2.5 | Revision: flashcards, cheat sheet, checkpoint |

## Reading Schedule
- Read chapters in order; run **every command** in a terminal (Git Bash, WSL, or native Linux).
- Create a throwaway repo for Ch 66–67; use a Linux VM or WSL for Ch 68–69.

## Practice
- All chapter exercises (20 MCQ + 10 output + 10 debug + 10 hands-on + 5 advanced per chapter).
- Extra: clone an open-source C++ project, build it on Linux, make a branch, commit, and open a PR (even to your own fork).

## Assignments
1. **Git:** Create a repo with 3 branches, merge one with a conflict, resolve it, and document the steps.
2. **Linux:** Write a shell script that builds a small C++ project (`cmake` + `make`), runs tests, and greps errors from the log.

## Mock Interview (Saturday)
- 30 min Git: "Walk me through your daily Git workflow on a team." + conflict resolution + rebase vs merge.
- 30 min Linux: "How do you debug a segfault on Linux?" + explain `chmod`, `grep`, `find`, `ps`, `top`, `strace`/`gdb` at a high level.

## Weekend Revision (Sunday)
- See [`week-09-revision.md`](week-09-revision.md).

## Progress Checkpoint (must pass to advance)
- [ ] Explain Git's object model (commit, tree, blob, ref) at a high level.
- [ ] Perform add/commit/branch/merge/push/pull without a cheat sheet.
- [ ] Navigate `/`, explain FHS, read `ls -la` output, and fix permissions with `chmod`.
- [ ] Pipe `grep`/`find`/`awk` basics; build and run a C++ binary from the command line on Linux.
