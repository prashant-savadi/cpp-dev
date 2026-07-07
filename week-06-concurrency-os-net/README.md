# Week 6 — Concurrency, OS & Networking

> **Sections covered:** S9 (Concurrency), S10 (OS), S11 (Networking) · **Chapters:** 38–44 · **Budget:** 18 hours
>
> **Exit milestone:** *"I reason about threads and the machine underneath them."*

---

## Learning Goals
- Create and manage threads; understand `std::thread`/`jthread`.
- Use mutexes, all lock types, and condition variables correctly.
- Use futures/promises/`async` and `packaged_task`.
- Understand atomics and the C++ memory model (orderings).
- Recognize and fix race conditions, deadlocks; understand lock-free basics.
- Explain OS internals: process/thread, scheduling, context switch, virtual memory, paging, caches, NUMA.
- Explain networking basics: TCP/UDP, HTTP(S), sockets, DNS, TLS, REST.

## Topics & Chapters
| Ch | Title | Frequency | Est. hrs |
|---:|-------|:---------:|:--------:|
| 38 | Threads & std::thread | ⭐⭐⭐⭐ | 1.5 |
| 39 | Mutexes, Locks & Condition Variables | ⭐⭐⭐⭐ | 2.0 |
| 40 | Futures, Promises & async | ⭐⭐⭐ | 1.5 |
| 41 | Atomics & the C++ Memory Model | ⭐⭐⭐ | 2.5 |
| 42 | Races, Deadlocks & Lock-Free | ⭐⭐⭐⭐ | 2.0 |
| 43 | OS Concepts | ⭐⭐⭐ | 2.5 |
| 44 | Networking Basics | ⭐⭐⭐ | 2.0 |

## Daily Milestones
| Day | Hours | Plan |
|-----|:-----:|------|
| Mon | 2.5 | Ch 38 + Ch 39 |
| Tue | 2.5 | Ch 40 + Ch 41 (theory) |
| Wed | 2.5 | Ch 41 (memory ordering) + Ch 42 |
| Thu | 2.5 | Ch 43 |
| Fri | 2.5 | Ch 44 + exercises |
| Sat | 3.0 | **Mock**: thread-safe queue + deadlock analysis |
| Sun | 2.5 | Revision + checkpoint |

## Milestone Build
- A thread-safe bounded queue and a fixed-size thread pool.

## Mock Interview (Saturday)
- "Implement a producer/consumer queue; then make a thread pool on top."
- Follow-ups: spurious wakeups, lock ordering to avoid deadlock, `memory_order_acquire/release`.

## Progress Checkpoint
- [ ] Write a thread-safe bounded queue (no busy-wait, no lost wakeups).
- [ ] Explain a deadlock and give 3 distinct fixes.
- [ ] Explain acquire/release ordering with a concrete example.
