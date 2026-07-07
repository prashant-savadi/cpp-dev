# Week 3 — Memory Management & Pointers

> **Sections covered:** S3 (Memory), S4 (Pointers) · **Chapters:** 15–21 · **Budget:** 18 hours
>
> **Exit milestone:** *"I reason about every byte and every pointer."*

---

## Learning Goals
- Explain stack vs heap, allocation costs, and the program layout in depth.
- Compute struct sizes with alignment and padding; explain fragmentation.
- Compare `new`/`delete`, `malloc`/`free`, placement `new`, and custom allocators.
- Explain smart-pointer internals: control block, ref counting, `weak_ptr`.
- Apply RAII to any resource.
- Master every pointer form: arithmetic, `void*`, `const`, function, member.
- Diagnose leaks, double-delete, dangling pointers, and use-after-free.

## Topics & Chapters
| Ch | Title | Frequency | Est. hrs |
|---:|-------|:---------:|:--------:|
| 15 | Memory Model: Stack, Heap, Layout | ⭐⭐⭐⭐ | 2.0 |
| 16 | Alignment, Padding & Fragmentation | ⭐⭐⭐ | 1.5 |
| 17 | new/delete, malloc/free, Allocators | ⭐⭐⭐ | 2.0 |
| 18 | Smart Pointers & Internals | ⭐⭐⭐⭐ | 2.5 |
| 19 | RAII & Resource Management | ⭐⭐⭐⭐ | 1.5 |
| 20 | Every Pointer Concept | ⭐⭐⭐⭐ | 2.0 |
| 21 | Memory Bugs | ⭐⭐⭐⭐ | 1.5 |

## Daily Milestones
| Day | Hours | Plan |
|-----|:-----:|------|
| Mon | 2.5 | Ch 15 + Ch 16 |
| Tue | 2.5 | Ch 17 + exercises |
| Wed | 2.5 | Ch 18 (implement smart pointers) |
| Thu | 2.5 | Ch 19 + Ch 20 |
| Fri | 2.5 | Ch 21 + debugging exercises |
| Sat | 3.0 | **Mock**: implement `shared_ptr`; find the bug |
| Sun | 2.5 | Revision + checkpoint |

## Milestone Build
- A mini smart-pointer library: `unique_ptr`, ref-counted `shared_ptr`, `weak_ptr`.

## Mock Interview (Saturday)
- "Implement `shared_ptr` including the control block and thread-safe ref count."
- Follow-ups: cyclic references, `enable_shared_from_this`, why `weak_ptr`.

## Progress Checkpoint
- [ ] Implement `unique_ptr` and a ref-counted `shared_ptr`.
- [ ] Explain UAF / dangling / double-delete with diagrams.
- [ ] Predict `sizeof` of padded structs and reorder fields to shrink them.
