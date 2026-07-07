# Week 4 — The Standard Template Library

> **Sections covered:** S6 (STL) · **Chapters:** 22–29 · **Budget:** 18 hours
>
> **Exit milestone:** *"I pick the right container instantly and know every complexity."*

---

## Learning Goals
- Understand STL architecture: containers, iterators, algorithms, allocators.
- Know iterator categories and which algorithms need which category.
- Master every container's API, complexity, and implementation intuition.
- Use `<algorithm>`/`<numeric>` fluently.
- Write lambdas and use `std::function` and functional utilities.
- Use C++20 ranges and views.

## Topics & Chapters
| Ch | Title | Frequency | Est. hrs |
|---:|-------|:---------:|:--------:|
| 22 | STL Architecture & Iterators | ⭐⭐⭐⭐ | 2.0 |
| 23 | Sequence Containers | ⭐⭐⭐⭐ | 2.5 |
| 24 | Associative & Unordered Containers | ⭐⭐⭐⭐ | 2.5 |
| 25 | Container Adaptors | ⭐⭐⭐ | 1.0 |
| 26 | Algorithms | ⭐⭐⭐⭐ | 2.0 |
| 27 | Lambdas & Functional | ⭐⭐⭐⭐ | 1.5 |
| 28 | Ranges | ⭐⭐⭐ | 1.5 |
| 29 | Complexity & Implementation Intuition | ⭐⭐⭐⭐ | 1.0 |

## Daily Milestones
| Day | Hours | Plan |
|-----|:-----:|------|
| Mon | 2.5 | Ch 22 + Ch 23 |
| Tue | 2.5 | Ch 24 + exercises |
| Wed | 2.5 | Ch 25 + Ch 26 |
| Thu | 2.5 | Ch 27 + Ch 28 |
| Fri | 2.5 | Ch 29 + container-selection drills |
| Sat | 3.0 | **Mock**: solve a problem choosing containers aloud |
| Sun | 2.5 | Revision + checkpoint |

## Milestone Build
- A generic data-processing pipeline using STL algorithms + ranges (filter → transform → reduce).

## Mock Interview (Saturday)
- "Given these access patterns, choose containers and justify complexity."
- Follow-ups: `vector` vs `deque` invalidation, `map` vs `unordered_map`, when `list`.

## Progress Checkpoint
- [ ] Choose the correct container for 10 scenarios with justification.
- [ ] State the complexity of any STL operation on demand.
- [ ] Write 3 non-trivial ranges pipelines.
