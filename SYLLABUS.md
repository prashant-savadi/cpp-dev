# Complete Syllabus

This is the full syllabus for the book, covering everything expected of a 3-year-experienced C++ engineer interviewing for SDE-II / SE-II roles. The 17 official sections are mapped onto the 8-week plan by **cognitive dependency** (prerequisites are always taught before dependents), not by section number.

> **Legend:** ⭐⭐⭐⭐ Very Frequent · ⭐⭐⭐ Frequent · ⭐⭐ Occasional · ⭐ Rare

---

## Section → Week Mapping (Overview)

| Section | Title | Week(s) | Chapters |
|--------:|-------|:-------:|----------|
| 1 | Programming Fundamentals | 1 | 01–05 |
| 2 | Object-Oriented Programming | 2 | 06–13 |
| 5 | References | 2 | 14 |
| 3 | Memory Management | 3 | 15–19, 21 |
| 4 | Pointers | 3 | 20 |
| 6 | STL | 4 | 22–29 |
| 7 | Templates | 5 | 30–34 |
| 8 | Modern C++ | 5 | 35–37 |
| 9 | Concurrency | 6 | 38–42 |
| 10 | Operating System Concepts | 6 | 43 |
| 11 | Networking Basics | 6 | 44 |
| 12 | Data Structures | 7 | 45–53 |
| 13 | Algorithms | 7 | 54–59 |
| 14 | System Design Fundamentals | 8 | 60–62 |
| 16 | Coding Interview Preparation | 8 | 63 |
| 15 | Behavioral Interviews | 8 | 64 |
| 17 | Company-Specific Preparation | 8 | 65 |
| 18 | Git & Version Control | 9 | 66–67 |
| 19 | Linux & Shell | 9 | 68–69 |

---

## Section 1 — Programming Fundamentals  (Week 1)

- Variables, data types, literals
- Operators, expressions, statements
- Input/output (`iostream`, formatting)
- Control flow, loops
- Functions (overloading, default args, `inline`)
- Namespaces
- **Compilation, linking, the build process**
- Memory layout of a program, execution flow
- Header files, translation units, object files, libraries (static vs dynamic)
- Preprocessor & macros
- `constexpr`, `consteval`, `constinit`
- `inline` (functions and variables)
- Templates (introduction — full treatment in Week 5)
- `auto`, type deduction, structured bindings
- Attributes (`[[nodiscard]]`, `[[maybe_unused]]`, …)
- Modules overview (C++20)

## Section 2 — Object-Oriented Programming  (Week 2)

- Classes, objects, encapsulation, access specifiers
- Constructors, destructors, initialization order
- Inheritance, composition, aggregation, dependency
- Polymorphism (compile-time & runtime)
- **Virtual tables & object memory layout**
- RTTI, `typeid`, `dynamic_cast`
- `static_cast`, `const_cast`, `reinterpret_cast`
- `friend` functions & classes
- Operator overloading (all categories)
- Copy semantics, move semantics
- Rule of Three, Rule of Five, Rule of Zero
- CRTP (Curiously Recurring Template Pattern)
- Multiple inheritance, diamond problem, virtual inheritance
- Object slicing
- SOLID principles

## Section 5 — References  (Week 2)

- lvalue references, rvalue references, forwarding references
- Reference binding rules, lifetime extension
- References vs pointers
- Dangling references, reference collapsing

## Section 3 — Memory Management  (Week 3)

- Stack vs heap
- Memory alignment & padding
- Fragmentation (internal/external)
- Allocators, placement `new`
- `malloc`/`free` vs `new`/`delete`
- `unique_ptr`, `shared_ptr`, `weak_ptr`
- Smart-pointer internals, reference counting, control blocks
- Memory leaks, double delete, dangling pointers, use-after-free
- RAII, resource management

## Section 4 — Pointers  (Week 3)

- Pointer basics, pointer arithmetic
- Pointer to pointer, `void*`
- `const` pointer vs pointer to `const`
- Function pointers, pointer-to-member
- Smart pointers (cross-reference to Ch 18)
- Pointer interview questions, memory diagrams

## Section 6 — STL  (Week 4)

- Container taxonomy; sequence, associative, unordered, adaptors
- Iterators & iterator categories
- Allocators
- Algorithms (`<algorithm>`, `<numeric>`)
- Lambdas, `std::function`, functional utilities
- Ranges & views (C++20)
- Time/space complexities of every operation
- Implementation intuition for each container

## Section 7 — Templates  (Week 5)

- Function & class templates, instantiation model
- Template specialization (full & partial)
- Variadic templates & parameter packs
- Template metaprogramming
- SFINAE, `std::enable_if`
- Concepts (C++20)
- Type traits (`<type_traits>`)
- Fold expressions
- Compile-time programming

## Section 8 — Modern C++  (Week 5)

- Move semantics, rvalue references, `std::move`, `std::forward`
- Perfect forwarding
- `constexpr`/`consteval`, `noexcept`
- Lambdas (advanced), concepts, ranges (cross-referenced)
- Modules overview, coroutines overview

## Section 9 — Concurrency  (Week 6)

- `std::thread`, thread lifecycle, `jthread`
- Mutexes, locks (`lock_guard`, `unique_lock`, `scoped_lock`, `shared_mutex`)
- Condition variables
- Futures, promises, `packaged_task`, `async`
- Atomics, `std::atomic`, memory ordering
- Race conditions, data races, deadlocks, livelocks
- Lock-free programming overview

## Section 10 — Operating System Concepts  (Week 6)

- Process vs thread
- CPU scheduling, context switching
- Synchronization primitives
- Virtual memory, paging, segmentation
- Caches, cache coherence
- NUMA overview

## Section 11 — Networking Basics  (Week 6)

- TCP, UDP
- HTTP, HTTPS
- Socket programming
- DNS
- TLS overview
- REST basics

## Section 12 — Data Structures  (Week 7)

- Arrays, strings, linked lists
- Stacks, queues, deques
- Hash tables
- Heaps
- Tries
- BST, AVL, red-black trees
- Segment trees, Fenwick (BIT) trees
- Graphs
- Union-Find (Disjoint Set Union)
- LRU / LFU cache

## Section 13 — Algorithms  (Week 7)

- Sorting, searching
- Recursion, backtracking
- Greedy
- Dynamic programming
- Sliding window, two pointers
- Binary search (and on-answer)
- Graph algorithms (BFS, DFS, Dijkstra, Bellman-Ford, Floyd-Warshall, MST, topological sort)
- Tree algorithms (traversals, LCA, diameter)
- Bit manipulation

## Section 14 — System Design Fundamentals  (Week 8)

- Object design, low-level design (LLD)
- Design patterns (creational, structural, behavioral, concurrency)
- Multithreading design
- Caching strategies
- Scalability basics
- API design

## Section 15 — Behavioral Interviews  (Week 8)

- STAR method
- Leadership, ownership
- Conflict resolution
- Failures & achievements
- Communication, mentoring

## Section 16 — Coding Interview Preparation  (Week 8)

- Problem-solving methodology
- Brute force → optimization
- Complexity analysis
- Interview communication, whiteboard coding
- Debugging, edge cases

## Section 17 — Company-Specific Preparation  (Week 8)

- Google, Meta, Amazon, Microsoft, Apple
- NVIDIA, Bloomberg, Adobe, Oracle
- Qualcomm, Intel, AMD, Samsung
- VMware, Cisco, Uber, LinkedIn
- Service vs product vs startup interviews

## Section 18 — Git & Version Control  (Week 9)

- Why version control exists; distributed vs centralized VCS
- Git object model (blob, tree, commit, tag, ref) — conceptual overview
- Repository basics: `init`, `clone`, `.git` directory
- Daily commands: `status`, `add`, `commit`, `log`, `diff`, `show`
- `.gitignore`, staging area, working tree, HEAD
- Branching: `branch`, `checkout`/`switch`, `merge`, fast-forward vs merge commit
- Remote workflows: `remote`, `fetch`, `pull`, `push`
- Undo & recovery: `restore`, `reset`, `revert`, `stash`, `reflog`
- Merge conflicts — detection and resolution
- Rebase vs merge (when to use which); interactive rebase overview
- Pull requests / code review workflow; GitHub/GitLab basics
- Git in C++ teams: branching strategies (Git Flow, trunk-based), CI hooks

## Section 19 — Linux & Shell  (Week 9)

- Linux overview: kernel, userspace, distributions (Ubuntu, RHEL, etc.)
- Filesystem Hierarchy Standard (FHS): `/`, `/home`, `/etc`, `/var`, `/usr`, `/tmp`
- Files, directories, inodes, hard vs soft links
- Permissions: `rwx`, owner/group/other, `chmod`, `chown`, `umask`
- Users, groups, `sudo`, environment variables, `PATH`
- Essential commands: `ls`, `cd`, `pwd`, `cp`, `mv`, `rm`, `mkdir`, `touch`, `cat`, `less`, `head`, `tail`
- Search: `grep`, `find`, `locate`, `which`, `whereis`
- Processes: `ps`, `top`/`htop`, `kill`, signals, `nohup`, `jobs`, `fg`/`bg`
- Pipes, redirection, stdin/stdout/stderr, command chaining
- Shell basics: Bash, scripts, shebang, variables, `$?`, exit codes
- Text tools: `sort`, `uniq`, `wc`, `cut`, `awk`, `sed` (basics)
- C++ dev on Linux: `g++`/`clang++`, `cmake`, `make`, `ldd`, `nm`, `objdump`
- Debugging: `gdb` overview, core dumps, `strace`, `valgrind` overview
- Package managers: `apt`, `yum`/`dnf` (overview)
- SSH, `scp`, remote development basics

---

## Coverage Guarantee

Every bullet above maps to at least one chapter. When a chapter is written, its file link is added in [`README.md`](README.md) and its status is checked in [`PROGRESS.md`](PROGRESS.md). If you ever find a syllabus item without a home chapter, it is a bug — flag it.
