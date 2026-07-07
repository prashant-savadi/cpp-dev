# The Complete C++ Senior Software Engineer Interview Preparation Handbook

> **Complete · Self-contained · Interview-ready** — structured for senior engineer interviews at Tier-1 product companies.

```text
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║         THE COMPLETE C++ SENIOR SOFTWARE ENGINEER                            ║
║              INTERVIEW PREPARATION HANDBOOK                                  ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

> **From 3 Years of C++ Experience to Senior Engineer Offers**

| Tier-1 Product & Tech Companies |
|:--|
| Google · Microsoft · Amazon · Meta · Apple · NVIDIA · Qualcomm · Intel · Adobe · Oracle |
| Bloomberg · Atlassian · VMware · Cisco · Samsung · Uber · Airbnb · LinkedIn · Flipkart · Razorpay |

> **An 8-Week, 144-Hour Structured Program**

---

## At a glance

| | |
|:--|:--|
| **Chapters** | 69 |
| **Weeks** | 9 (8 core + 1 optional Git/Linux) |
| **Study hours** | 144 core + 18 optional |
| **Interview Q&A** | 500+ |
| **Coding problems** | 300 |
| **Exercises per chapter** | 55+ with full answer keys |

---

## Quick start

| Start here | Purpose |
|------------|---------|
| [**Study Plan →**](STUDY_PLAN.md) | 8-week schedule, daily milestones, checkpoints |
| [**Progress Tracker →**](PROGRESS.md) | Check off chapters as you complete them |
| [**Syllabus →**](SYLLABUS.md) | Full topic coverage map |
| [**Week 1 →**](week-01-foundations/README.md) | Begin: Compilation & the build process |

```cpp
// Your journey starts here
#include <iostream>
int main() {
    std::cout << "Ready for Google, Meta, Amazon, Microsoft...\n";
    return 0;
}
```

---

## 9-week curriculum

| Week | Topic | Start |
|:----:|-------|-------|
| **1** | Language foundations & build process | [Enter →](week-01-foundations/README.md) |
| **2** | OOP & references | [Enter →](week-02-oop/README.md) |
| **3** | Memory & pointers | [Enter →](week-03-memory-pointers/README.md) |
| **4** | STL | [Enter →](week-04-stl/README.md) |
| **5** | Templates & modern C++ | [Enter →](week-05-templates-modern/README.md) |
| **6** | Concurrency, OS & networking | [Enter →](week-06-concurrency-os-net/README.md) |
| **7** | Data structures & algorithms | [Enter →](week-07-dsa/README.md) |
| **8** | System design & behavioral | [Enter →](week-08-design-behavioral/README.md) |
| **9** | Git & Linux *(optional)* | [Enter →](week-09-git-linux/README.md) |

---

## What you get

| Feature | Details |
|---------|---------|
| **Depth** | Full theory — not summaries or outlines |
| **Diagrams** | ASCII memory layouts, flowcharts, vtables, pipelines |
| **Code** | Modern C++17/20 — compilable examples with expected output |
| **Exercises** | MCQ, output prediction, debugging, coding — all answered |
| **Interviews** | Frequency tags, company prep, mock scripts per week |
| **Appendices** | 500 Q&A, 300 problems, cheat sheets, last-day checklist |

---

> **Audience:** Software engineers with ~3 years of experience who have basic C++ knowledge and want to switch to product companies (Google, Meta, Amazon, Microsoft, Apple, NVIDIA, Bloomberg, Adobe, Oracle, Qualcomm, Intel, AMD, Samsung, HFT firms).
>
> **Promise:** If a topic depends on another concept, the prerequisite is explained first. You should never need another reference.

---
## How to Use This Book

1. **Follow the study plan.** The core path is 8 weeks × 18 hours (144 hours). **Week 9 (Git & Linux)** is an optional but recommended add-on — see [`STUDY_PLAN.md`](STUDY_PLAN.md).
2. **Read chapters in order the first time.** Later, use the Table of Contents below as a random-access reference.
3. **Do every exercise.** Answers are at the end of each chapter. No exercise is ever "left to the reader."
4. **Track your progress** in [`PROGRESS.md`](PROGRESS.md) — it is the single source of truth for what you have completed.
5. **Every code snippet compiles.** Unless stated otherwise, compile with:
   ```bash
   g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
   # or
   clang++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
   ```

---

## Book Conventions

Every chapter follows the same structure defined in [`CHAPTER_TEMPLATE.md`](CHAPTER_TEMPLATE.md). Every topic is annotated with the following metadata so you can prioritize under time pressure.

### Interview Frequency Legend

| Symbol | Meaning |
|--------|---------|
| ⭐⭐⭐⭐ | **Very Frequently Asked** — expect it in almost every interview |
| ⭐⭐⭐ | **Frequently Asked** — common, prepare thoroughly |
| ⭐⭐ | **Occasionally Asked** — know it, don't over-invest |
| ⭐ | **Rarely Asked** — awareness level is enough |

### Difficulty & Scoring

| Field | Values |
|-------|--------|
| **Difficulty** | Easy · Medium · Hard |
| **Expected Interview Time** | Typical minutes an interviewer spends on the topic |
| **Importance Score** | 1–10 (10 = do not skip under any circumstances) |

### Cross-Language Callouts

Where it aids understanding, concepts are compared with **C**, **Java**, **Rust**, and **Python** in a dedicated comparison table.

---

## Master Study Roadmap

```text
WEEK  FOCUS                          HRS  EXIT MILESTONE
 1    Language foundations + build    18  "I understand exactly what the compiler does"
 2    OOP + References                18  "I design class hierarchies + apply Rule of 5"
 3    Memory + Pointers + RAII        18  "I reason about every byte and every pointer"
 4    STL (containers/algos/ranges)   18  "I pick the right container instantly"
 5    Templates + Modern C++          18  "I read and write generic + C++20 code"
 6    Concurrency + OS + Networking   18  "I reason about threads and the machine"
 7    Data Structures + Algorithms    18  "I solve mediums cleanly under time pressure"
 8    System Design + Behavioral      18  "I pass LLD + STAR + company-specific rounds"
 9    Git + Linux (optional)          18  "I use Git and Linux confidently on the job"
 ─────────────────────────────────────────────────────────────────────────────────────
                     CORE TOTAL       144  hours  (+18 optional Week 9)
```

```text
        Week1   Week2   Week3   Week4   Week5   Week6   Week7   Week8
        ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
Learn   │█████│ │█████│ │█████│ │█████│ │█████│ │█████│ │█████│ │████ │
Practice│ ███ │ │ ███ │ │ ███ │ │ ███ │ │ ███ │ │ ███ │ │█████│ │█████│
Mock    │   █ │ │   █ │ │   █ │ │   █ │ │   █ │ │   █ │ │  ██ │ │ ████│
        └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘
         Fund.   OOP     Mem     STL     Tmpl    Conc    DSA     Design
```

---

## Weekly Roadmap

| Week | Syllabus Sections | Key Topics | Hours | Checkpoint |
|------|-------------------|-----------|-------|-----------|
| [1](week-01-foundations/README.md) | S1 | Compilation, types, operators, control flow, functions, preprocessor, `constexpr`, modules overview | 18 | Build-model quiz + 20 output questions |
| [2](week-02-oop/README.md) | S2, S5 | Classes, inheritance, polymorphism, vtables, casts, RTTI, operator overloading, copy/move, Rule of 0/3/5, CRTP, references | 18 | Design a class hierarchy + Rule of 5 |
| [3](week-03-memory-pointers/README.md) | S3, S4 | Stack/heap, alignment, padding, allocators, `new`/`delete`, smart-pointer internals, RAII, all pointer types | 18 | Implement `unique_ptr` + `shared_ptr` |
| [4](week-04-stl/README.md) | S6 | Containers, iterators, allocators, algorithms, lambdas, functional, ranges, complexities | 18 | Container-selection drill |
| [5](week-05-templates-modern/README.md) | S7, S8 | Variadics, specialization, SFINAE, concepts, type traits, fold, TMP, move/forwarding, coroutines overview | 18 | Write a generic library component |
| [6](week-06-concurrency-os-net/README.md) | S9, S10, S11 | Threads, mutex, CV, future/promise, atomics, memory ordering, lock-free; OS internals; networking basics | 18 | Thread-safe queue + deadlock analysis |
| [7](week-07-dsa/README.md) | S12, S13 | Arrays, lists, trees, heaps, tries, graphs, union-find, LRU; sorting, searching, DP, greedy, graph/tree algos, bit tricks | 18 | 2 mediums in 45 min |
| [8](week-08-design-behavioral/README.md) | S14, S15, S16, S17 | LLD, design patterns, caching, API design, STAR, coding methodology, company-specific prep | 18 | Full mock loop |
| [9](week-09-git-linux/README.md) | S18, S19 | Git overview & commands, branching/workflows; Linux filesystem, permissions, shell, dev workflow | 18 | Git workflow + Linux troubleshooting |

---

## Table of Contents

> All **69 chapters**, **9 week revisions**, and **6 appendices** are written. Track your study progress in [`PROGRESS.md`](PROGRESS.md).

### Front Matter
- [README (this file)](README.md)
- [Complete Syllabus](SYLLABUS.md)
- [8-Week Study Plan](STUDY_PLAN.md)
- [Chapter Template (quality contract)](CHAPTER_TEMPLATE.md)
- [Progress Tracker](PROGRESS.md)

### Week 1 — Language Foundations & the Build Process
- [Ch 01 — The Compilation & Linking Model](week-01-foundations/ch01-compilation-model.md)
- [Ch 02 — Variables, Data Types & Type Deduction](week-01-foundations/ch02-variables-types.md)
- [Ch 03 — Operators, Expressions & Statements](week-01-foundations/ch03-operators-expressions.md)
- [Ch 04 — Control Flow, Loops & Functions](week-01-foundations/ch04-control-flow-functions.md)
- [Ch 05 — Preprocessor, Macros, `constexpr`/`consteval`/`constinit`, Modules Overview](week-01-foundations/ch05-preprocessor-macros-constexpr.md)
- [Week 1 Revision](week-01-foundations/week-01-revision.md)

### Week 2 — Object-Oriented Programming & References
- [Ch 06 — Classes, Objects & Encapsulation](week-02-oop/ch06-classes-objects.md)
- [Ch 07 — Inheritance, Composition, Aggregation & Dependency](week-02-oop/ch07-inheritance-composition.md)
- [Ch 08 — Polymorphism, Virtual Tables & Memory Layout](week-02-oop/ch08-polymorphism-vtables.md)
- [Ch 09 — Casting (`static`/`dynamic`/`const`/`reinterpret`) & RTTI](week-02-oop/ch09-casting-rtti.md)
- [Ch 10 — Operator Overloading & `friend`](week-02-oop/ch10-operator-overloading.md)
- [Ch 11 — Copy & Move Semantics, Rule of 0/3/5](week-02-oop/ch11-copy-move-rule-of-five.md)
- [Ch 12 — CRTP, Multiple Inheritance, Diamond Problem & Object Slicing](week-02-oop/ch12-crtp-multiple-inheritance.md)
- [Ch 13 — SOLID Principles](week-02-oop/ch13-solid.md)
- [Ch 14 — References (lvalue, rvalue, forwarding, dangling)](week-02-oop/ch14-references.md)
- [Week 2 Revision](week-02-oop/week-02-revision.md)

### Week 3 — Memory Management & Pointers
- [Ch 15 — Memory Model: Stack, Heap & Program Layout](week-03-memory-pointers/ch15-memory-model.md)
- [Ch 16 — Alignment, Padding & Fragmentation](week-03-memory-pointers/ch16-alignment-padding.md)
- [Ch 17 — `new`/`delete`, `malloc`/`free`, Placement New & Allocators](week-03-memory-pointers/ch17-new-delete-allocators.md)
- [Ch 18 — Smart Pointers & Their Internals (`unique`/`shared`/`weak`)](week-03-memory-pointers/ch18-smart-pointers.md)
- [Ch 19 — RAII & Resource Management](week-03-memory-pointers/ch19-raii.md)
- [Ch 20 — Every Pointer Concept (arithmetic, `void*`, function/member pointers)](week-03-memory-pointers/ch20-pointers.md)
- [Ch 21 — Memory Bugs: Leaks, Double-Delete, Dangling, Use-After-Free](week-03-memory-pointers/ch21-memory-bugs.md)
- [Week 3 Revision](week-03-memory-pointers/week-03-revision.md)

### Week 4 — The Standard Template Library
- [Ch 22 — STL Architecture & Iterators](week-04-stl/ch22-stl-architecture-iterators.md)
- [Ch 23 — Sequence Containers (`vector`, `deque`, `list`, `array`, `forward_list`)](week-04-stl/ch23-sequence-containers.md)
- [Ch 24 — Associative & Unordered Containers](week-04-stl/ch24-associative-unordered.md)
- [Ch 25 — Container Adaptors (`stack`, `queue`, `priority_queue`)](week-04-stl/ch25-container-adaptors.md)
- [Ch 26 — Algorithms & the `<algorithm>` Header](week-04-stl/ch26-algorithms.md)
- [Ch 27 — Lambdas & the Functional Library](week-04-stl/ch27-lambdas-functional.md)
- [Ch 28 — Ranges (C++20)](week-04-stl/ch28-ranges.md)
- [Ch 29 — Complexity Reference & Implementation Intuition](week-04-stl/ch29-complexity-intuition.md)
- [Week 4 Revision](week-04-stl/week-04-revision.md)

### Week 5 — Templates & Modern C++
- [Ch 30 — Template Fundamentals & Instantiation](week-05-templates-modern/ch30-template-fundamentals.md)
- [Ch 31 — Template Specialization & Variadic Templates](week-05-templates-modern/ch31-specialization-variadics.md)
- [Ch 32 — SFINAE, `enable_if` & Type Traits](week-05-templates-modern/ch32-sfinae-type-traits.md)
- [Ch 33 — Concepts & Constraints (C++20)](week-05-templates-modern/ch33-concepts.md)
- [Ch 34 — Fold Expressions & Compile-Time Programming](week-05-templates-modern/ch34-fold-compile-time.md)
- [Ch 35 — Move Semantics & Perfect Forwarding (deep dive)](week-05-templates-modern/ch35-move-perfect-forwarding.md)
- [Ch 36 — `noexcept`, `constexpr`, and Modern Idioms](week-05-templates-modern/ch36-noexcept-constexpr-idioms.md)
- [Ch 37 — Coroutines & Modules Overview](week-05-templates-modern/ch37-coroutines-modules.md)
- [Week 5 Revision](week-05-templates-modern/week-05-revision.md)

### Week 6 — Concurrency, OS & Networking
- [Ch 38 — Threads & `std::thread`](week-06-concurrency-os-net/ch38-threads.md)
- [Ch 39 — Mutexes, Locks & Condition Variables](week-06-concurrency-os-net/ch39-mutex-locks-condvar.md)
- [Ch 40 — Futures, Promises & `async`](week-06-concurrency-os-net/ch40-futures-promises-async.md)
- [Ch 41 — Atomics & the C++ Memory Model](week-06-concurrency-os-net/ch41-atomics-memory-model.md)
- [Ch 42 — Race Conditions, Deadlocks & Lock-Free Overview](week-06-concurrency-os-net/ch42-races-deadlocks-lockfree.md)
- [Ch 43 — OS Concepts (process, thread, scheduling, context switch, virtual memory, paging, cache, NUMA)](week-06-concurrency-os-net/ch43-os-concepts.md)
- [Ch 44 — Networking Basics (TCP, UDP, HTTP/HTTPS, sockets, DNS, TLS, REST)](week-06-concurrency-os-net/ch44-networking-basics.md)
- [Week 6 Revision](week-06-concurrency-os-net/week-06-revision.md)

### Week 7 — Data Structures & Algorithms
- [Ch 45 — Arrays, Strings & Linked Lists](week-07-dsa/ch45-arrays-strings-lists.md)
- [Ch 46 — Stacks, Queues & Deques](week-07-dsa/ch46-stacks-queues-deques.md)
- [Ch 47 — Hash Tables](week-07-dsa/ch47-hash-tables.md)
- [Ch 48 — Trees, BST, AVL & Red-Black Trees](week-07-dsa/ch48-trees-bst-avl-rbt.md)
- [Ch 49 — Heaps & Priority Queues](week-07-dsa/ch49-heaps.md)
- [Ch 50 — Tries](week-07-dsa/ch50-tries.md)
- [Ch 51 — Segment Trees & Fenwick Trees](week-07-dsa/ch51-segment-fenwick.md)
- [Ch 52 — Graphs & Union-Find](week-07-dsa/ch52-graphs-union-find.md)
- [Ch 53 — LRU / LFU Cache](week-07-dsa/ch53-lru-lfu-cache.md)
- [Ch 54 — Sorting & Searching](week-07-dsa/ch54-sorting-searching.md)
- [Ch 55 — Recursion, Backtracking & Divide-and-Conquer](week-07-dsa/ch55-recursion-backtracking.md)
- [Ch 56 — Greedy & Dynamic Programming](week-07-dsa/ch56-greedy-dp.md)
- [Ch 57 — Sliding Window, Two Pointers & Binary Search Patterns](week-07-dsa/ch57-sliding-window-two-pointers-binary-search.md)
- [Ch 58 — Graph & Tree Algorithms](week-07-dsa/ch58-graph-tree-algorithms.md)
- [Ch 59 — Bit Manipulation](week-07-dsa/ch59-bit-manipulation.md)
- [Week 7 Revision](week-07-dsa/week-07-revision.md)

### Week 8 — System Design, Behavioral & Company Prep
- [Ch 60 — Low-Level Design & Object Design](week-08-design-behavioral/ch60-lld-object-design.md)
- [Ch 61 — Design Patterns (GoF + concurrency patterns)](week-08-design-behavioral/ch61-design-patterns.md)
- [Ch 62 — Caching, Scalability & API Design](week-08-design-behavioral/ch62-caching-scalability-api.md)
- [Ch 63 — Coding Interview Methodology](week-08-design-behavioral/ch63-coding-methodology.md)
- [Ch 64 — Behavioral Interviews (STAR)](week-08-design-behavioral/ch64-behavioral-star.md)
- [Ch 65 — Company-Specific Preparation](week-08-design-behavioral/ch65-company-specific.md)
- [Week 8 Revision](week-08-design-behavioral/week-08-revision.md)

### Week 9 — Git & Linux Essentials (Optional Add-On)
- [Ch 66 — Git Overview & Fundamentals](week-09-git-linux/ch66-git-overview-fundamentals.md)
- [Ch 67 — Git Commands, Branching & Team Workflows](week-09-git-linux/ch67-git-commands-workflows.md)
- [Ch 68 — Linux Overview, Filesystem & Permissions](week-09-git-linux/ch68-linux-overview-filesystem.md)
- [Ch 69 — Linux Commands, Shell & C++ Dev Workflow](week-09-git-linux/ch69-linux-commands-shell.md)
- [Week 9 Revision](week-09-git-linux/week-09-revision.md)

### Appendices
- [A — 500 Most-Asked C++ Interview Questions](appendix/A-500-interview-questions.md)
- [B — 300 Coding Problems](appendix/B-300-coding-problems.md)
- [C — Topic Question Banks (STL/OOP/Memory/MT/SysDesign/Behavioral, 100 each)](appendix/C-topic-question-banks.md)
- [D — Cheat Sheets (complexity, STL, keywords, memory diagrams)](appendix/D-cheat-sheets.md)
- [E — C++ Timeline & Modern-Feature Timeline](appendix/E-cpp-timeline.md)
- [F — Last-Week / Last-Day Revision & Interview Checklist](appendix/F-last-week-last-day-plan.md)

---

## Status

**The book includes 65 core chapters (Weeks 1–8), an optional Week 9 (Git & Linux, ch66–69), 9 week revisions, and 6 appendices.** Use [`PROGRESS.md`](PROGRESS.md) to track your study.

---

## Author

| | |
|---|---|
| **Name** | Prashant Savadi |
| **Email** | [prsh.jkd@gmail.com](mailto:prsh.jkd@gmail.com) |
| **LinkedIn** | [linkedin.com/in/prashant-savadi](https://www.linkedin.com/in/prashant-savadi) |

---

## Copyright & License

**© 2026 Prashant Savadi. All rights reserved.**

**PERSONAL USE ONLY:** This software and its associated licensing are strictly meant for individual developers and are only for personal use. Commercial distribution, usage, or modification is prohibited without explicit written permission from the author. See the [LICENSE](LICENSE) file for more details.

### ⚖️ License

This project is licensed under the **Individual Developer License** (MIT License with additional Personal Use Only terms). See [LICENSE](LICENSE) for full terms.

> ⚠️ **Not permitted** for commercial products, SaaS platforms, or team/enterprise use without explicit written permission from the author.

> ⚠️ This software must not be used to access files you do not own.

---

**Made with ❤️ by Prashant Savadi**

© 2026 Prashant Savadi · See [LICENSE](LICENSE)
