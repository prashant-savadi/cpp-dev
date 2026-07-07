# The 8-Week Study Plan (144 Hours)

**Cadence:** 18 hours/week for 8 weeks = **144 hours**.

A sustainable weekly split (adjust to your life, keep the totals):

```text
Mon  Tue  Wed  Thu  Fri  Sat  Sun     Weekly Total
2.5h 2.5h 2.5h 2.5h 2.5h 3.0h 2.5h  =  18.0 hours
└──────── learn ────────┘ └ revise ┘
```

- **Weekdays (Mon–Fri):** new material + practice (12.5h)
- **Saturday:** consolidation, mock interview, hardest problems (3h)
- **Sunday:** weekend revision, flashcards, cheat-sheet review, checkpoint (2.5h)

Each week's folder `README.md` contains the detailed daily milestones, reading schedule, assignments, and mock. This file is the high-level plan and the progress-checkpoint definitions.

---

## Weekly Hour Budgets

| Week | Theme | Learn | Practice | Revise | Mock | Total |
|------|-------|:-----:|:--------:|:------:|:----:|:-----:|
| 1 | Foundations & Build | 9 | 5 | 2.5 | 1.5 | 18 |
| 2 | OOP & References | 9 | 5 | 2.5 | 1.5 | 18 |
| 3 | Memory & Pointers | 9 | 5 | 2.5 | 1.5 | 18 |
| 4 | STL | 8 | 6 | 2.5 | 1.5 | 18 |
| 5 | Templates & Modern C++ | 9 | 5 | 2.5 | 1.5 | 18 |
| 6 | Concurrency / OS / Net | 9 | 5 | 2.5 | 1.5 | 18 |
| 7 | DSA | 5 | 9 | 2 | 2 | 18 |
| 8 | Design & Behavioral | 6 | 6 | 2 | 4 | 18 |
| 9 | Git & Linux *(optional)* | 8 | 6 | 2 | 2 | 18 |
| — | **Core total (Weeks 1–8)** | **64** | **46** | **18.5** | **15.5** | **144** |

---

## Generic Weekly Rhythm

| Day | Block | Activity |
|-----|-------|----------|
| **Mon** | Learn | Read chapters, run every code sample yourself |
| **Tue** | Learn | Continue chapters + do MCQs and output-prediction |
| **Wed** | Learn | Finish chapters + debugging exercises |
| **Thu** | Practice | Coding questions (easy → medium) |
| **Fri** | Practice | Advanced coding + scenario questions |
| **Sat** | Mock + Hard | Timed mock interview, then review answers |
| **Sun** | Revise | Flashcards, cheat sheet, common mistakes, checkpoint self-test |

---

## Progress Checkpoints (Pass/Fail Self-Tests)

Do these at the end of each week. If you cannot pass, repeat the weakest chapters before advancing.

| Week | Checkpoint (must be able to do all) |
|------|--------------------------------------|
| 1 | Explain preprocessor→compile→assemble→link from memory; predict output of 20 tricky snippets; describe the program memory layout. |
| 2 | Draw a vtable for a 2-level hierarchy; implement Rule of 5 correctly; explain object slicing and the diamond problem. |
| 3 | Implement `unique_ptr` and a ref-counted `shared_ptr`; explain UAF/dangling/double-delete with diagrams; predict `sizeof` of padded structs. |
| 4 | Choose the correct container for 10 scenarios with justification; state complexity of any STL operation; write 3 non-trivial algorithm pipelines with ranges. |
| 5 | Write a variadic template; use SFINAE and a concept for the same constraint; explain perfect forwarding and reference collapsing. |
| 6 | Write a thread-safe bounded queue; explain a deadlock and 3 fixes; explain acquire/release ordering. |
| 7 | Solve 2 mediums in 45 minutes with clean code and correct complexity; implement BFS/DFS/Dijkstra/DP from scratch. |
| 8 | Deliver a full LLD (e.g., parking lot) with patterns; answer 5 STAR stories; complete a 45-min mock loop end to end. |
| 9 | Explain Git commit/branch/merge from memory; resolve a merge conflict; navigate Linux FHS; build a C++ project with cmake on Linux; use grep/find/ps/gdb at a basic level. |

---

## Assignments (Cumulative)

- **Weekly:** finish all chapter exercises (20 MCQ, 10 output, 10 debug, 10 coding, 5 advanced) — answers included.
- **Milestone builds:**
  - Week 3: a mini smart-pointer library (`unique_ptr`, `shared_ptr`, `weak_ptr`).
  - Week 4: a generic algorithm pipeline using STL + ranges.
  - Week 6: a thread-safe task queue with a thread pool.
  - Week 7: an LRU cache with O(1) get/put.
  - Week 8: one complete LLD design doc + 6 polished STAR stories.
  - Week 9: Git repo with 3 branches + conflict resolution doc; Linux build script for a small C++ project.

---

## Last-Mile Plans

The final-stretch plans live in [`appendix/F-last-week-last-day-plan.md`](appendix/F-last-week-last-day-plan.md):
- Last-week revision plan
- Last-day revision
- Morning-of interview checklist
- Common mistakes to avoid right before the interview
