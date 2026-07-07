# Chapter 42 — Race Conditions, Deadlocks & Lock-Free Overview

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–35 min | **Importance:** 10/10
>
> **Section:** S9 Concurrency | **Week:** 6 | **Prerequisites:** Ch 38 (threads), Ch 39 (mutex/cv), Ch 41 (atomics/memory model). This chapter ties the week together: recognizing failure modes and choosing the right fix.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Data Race vs Race Condition
   - 4.2 The Four Coffman Conditions for Deadlock
   - 4.3 Livelock, Starvation, and Priority Inversion
   - 4.4 Deadlock Prevention, Avoidance, Detection, Recovery
   - 4.5 Lock Ordering, `std::lock`, `std::scoped_lock`, `try_lock`
   - 4.6 Lock-Free Programming — What It Means
   - 4.7 Lock-Free vs Wait-Free vs Obstruction-Free
   - 4.8 The ABA Problem and Hazard Pointers (overview)
   - 4.9 When to Use Mutexes vs Lock-Free
   - 4.10 Thread-Safe Bounded Queue — Putting It Together
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference](#6-syntax-reference)
7. [Worked Examples](#7-worked-examples-copyable-compilable)
8. [Step-by-Step Walkthrough](#8-step-by-step-walkthrough)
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

- Distinguish a **data race** (UB in C++) from a broader **race condition** (logical bug).
- State the **four Coffman conditions** and explain why breaking **any one** prevents deadlock.
- Apply **consistent lock ordering**, `std::scoped_lock`, and `try_lock` strategies to eliminate deadlocks.
- Recognize **livelock**, **starvation**, and **priority inversion** and name mitigations.
- Explain what **lock-free** means in the C++ sense (`is_lock_free`, progress guarantees).
- Describe the **ABA problem** and why hazard pointers / epoch reclamation exist (overview only).
- Implement a production-quality **thread-safe bounded queue** with shutdown, no busy-wait, and no lost wakeups.
- Choose between **mutex-based** and **lock-free** designs with interview-grade reasoning.

---

## 2. Prerequisites

- **Ch 38–39:** threads, mutexes, condition variables, the predicate-wait pattern.
- **Ch 41:** atomics, memory orderings, `compare_exchange`, happens-before.
- **RAII (Ch 19):** every lock must be released on all paths, including exceptions.

Compile everything with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file && ./file
```

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Ch 38–41 gave you tools. This chapter teaches you to **see when those tools are misused** — and what happens when you skip them entirely.

Two cooks (threads) sharing one cutting board (shared memory) without rules produce chaos: one grabs the board while the other is mid-chop (**data race** → undefined behavior). Two cooks each hold a different ingredient the other needs and both wait forever (**deadlock**). Two cooks keep stepping aside for each other in a hallway and never pass (**livelock**).

### Analogy: a four-way stop with broken rules

- **Race condition (logical):** two cars arrive "at the same time" and both assume they have right-of-way. The intersection's *rules* were ambiguous — even if no crash occurs, the outcome is wrong.
- **Data race (C++):** two cars physically occupy the same lane coordinates without coordination — the laws of physics (the memory model) say the result is **undefined**.
- **Deadlock:** four cars each block the car ahead in a circle; nobody moves until someone backs up (releases a lock).
- **Lock-free:** cars use a smart intersection where at least one car always makes progress without waiting for a central traffic light (mutex), though individual cars may retry.

### Why this chapter exists

Interviewers rarely ask you to *define* a mutex — they ask you to **find the race**, **draw the deadlock cycle**, **fix the ordering**, or **justify lock-free vs locked**. This chapter is the diagnostic and decision layer on top of Ch 39 and Ch 41.

---

## 4. Complete Explanation (Theory)

### 4.1 Data Race vs Race Condition

**Data race (C++ standard term):** two threads access the **same memory location**, at least one access is a **write**, and the accesses are **not synchronized** (not atomic, not protected by a mutex that establishes happens-before). A data race makes the entire program **undefined behavior** — not merely "wrong sometimes," but formally meaningless.

**Race condition (informal / broader):** any bug where the **correctness depends on the interleaving** of threads. Example: check-then-act without atomicity:

```cpp
if (balance >= amount)   // Thread A reads 100
    balance -= amount;   // Thread B also read 100; both withdraw → overdraft
```

This *may* be a data race (if `balance` is an ordinary `int`) or merely a **logical race** (if `balance` is atomic but the check and subtract are separate operations — still wrong, but defined). Interviewers use "race condition" loosely; in C++ interviews, **pin them down**: "Is this a data race under the standard, or a higher-level atomicity bug?"

**Fix hierarchy:**
1. **Don't share** — thread-local data, immutability, message passing.
2. **Synchronize** — mutex for compound invariants; atomics for single-word hot paths.
3. **Serialize** — single-threaded executor / actor model.

### 4.2 The Four Coffman Conditions for Deadlock

Deadlock requires **all four** simultaneously (Coffman, 1971):

| # | Condition | Meaning |
|---|-----------|---------|
| 1 | **Mutual exclusion** | At least one resource is non-sharable (a mutex). |
| 2 | **Hold and wait** | A thread holds one resource while waiting for another. |
| 3 | **No preemption** | Resources can't be forcibly taken; only the holder releases. |
| 4 | **Circular wait** | A cycle: T1 waits for T2, T2 waits for … waits for T1. |

**Break any one → deadlock impossible** (in that scenario):

- (1) Make resources shareable — rarely possible for mutex-guarded data.
- (2) **Acquire all locks at once** (`std::scoped_lock`) — no hold-and-wait.
- (3) **`try_lock` with back-off** — preemption-like behavior at application level.
- (4) **Global lock ordering** — no cycles.

### 4.3 Livelock, Starvation, and Priority Inversion

**Livelock:** threads are **not blocked** but make **no useful progress** because they keep reacting to each other (retry, yield, polite backoff). Classic example: two threads both `try_lock`, fail, yield, retry forever in lockstep.

**Starvation:** a thread never gets a resource because others always win (unfair scheduler, `notify_one` always waking the wrong waiter, low priority). **Mitigation:** fair queues, `notify_all` when appropriate, priority inheritance (OS-level, Ch 43).

**Priority inversion:** a high-priority thread waits on a low-priority thread that holds a lock, while a medium-priority thread runs instead — the high-priority thread is effectively **inverted** below medium. Famous Mars Pathfinder bug. **Fix:** priority inheritance mutexes (OS), or avoid long critical sections.

### 4.4 Deadlock Prevention, Avoidance, Detection, Recovery

| Strategy | Idea | C++ example |
|----------|------|-------------|
| **Prevention** | Break a Coffman condition up front | Fixed lock order; `scoped_lock` |
| **Avoidance** | Only acquire if safe (Banker's algorithm) | Rare in user code; DB transactions |
| **Detection** | Build wait-for graph, find cycles | `gdb`, TSan, lock-order trackers |
| **Recovery** | Break the cycle | `try_lock` timeout → abort transaction |

Application C++ code almost always uses **prevention** (ordering + RAII) and **detection** (ThreadSanitizer in CI).

### 4.5 Lock Ordering, `std::lock`, `std::scoped_lock`, `try_lock`

**Consistent global order:** assign every mutex a rank (by address, member order, or explicit `LockLevel`). Always acquire **low rank before high rank**. Transferring objects? Lock in a fixed order based on object id, not caller order.

```cpp
// Always: accounts_mutex before ledger_mutex
std::scoped_lock lk(accounts_mutex, ledger_mutex);
```

**`std::scoped_lock(m1, m2, ...)`** (C++17): locks all mutexes **deadlock-free** using an internal try-lock/back-off algorithm, releases all in destructor. **Preferred** when you need multiple mutexes.

**`try_lock` pattern:** attempt without blocking; on failure, release what you hold and retry (exponential backoff). Used in lock-free mutex implementations and to avoid blocking in real-time paths.

### 4.6 Lock-Free Programming — What It Means

**Colloquial "lock-free":** no `mutex` in the hot path.

**C++ / formal progress guarantee:** an algorithm is **lock-free** if, after finitely many steps of the system as a whole, **at least one thread** has completed an operation. Equivalently: there is **system-wide progress** even if individual threads starve.

**Typical building blocks:**
- `std::atomic` with `compare_exchange_weak` loops.
- **Release/acquire** hand-off (Ch 41) instead of mutex unlock/lock.
- **Ring buffers** with separate producer/consumer indices (SPSC easiest).

`std::atomic<T>::is_lock_free()` tells you if atomic ops on `T` are implemented without an internal mutex (important for `atomic<large_struct>`).

### 4.7 Lock-Free vs Wait-Free vs Obstruction-Free

| Guarantee | Definition |
|-----------|------------|
| **Obstruction-free** | A thread completes if no other thread interferes. Weakest. |
| **Lock-free** | **Some** thread completes in a finite number of system steps. |
| **Wait-free** | **Every** thread completes in a bounded number of its own steps. Strongest; rare in practice. |

Most production "lock-free" structures are **lock-free** but not **wait-free**. Interview soundbite: *"Lock-free means the system always progresses; wait-free means each thread has a bounded step count."*

### 4.8 The ABA Problem and Hazard Pointers (overview)

**ABA:** Thread A reads pointer `P`, is preempted. B changes `P` to `Q`, then back to `P` (same bit pattern). A's `compare_exchange` succeeds on `P` but the **structure behind P changed** — stale, dangerous.

**Mitigations (overview):**
- **Tagged pointers** — version counter in unused address bits.
- **Hazard pointers / epoch-based reclamation** — defer `delete` until no thread can still see the pointer.
- **Avoid free-and-reuse** in naive lock-free stacks.

Full treatment belongs with advanced lock-free design; for interviews, **name the problem and one fix**.

### 4.9 When to Use Mutexes vs Lock-Free

| Use **mutex** when | Use **lock-free** when |
|--------------------|------------------------|
| Compound invariants (multiple fields) | Single-word or SPSC queue hot path |
| Low contention, clarity matters | Proven contention bottleneck (profiled!) |
| Team maintainability | Latency tail matters (HFT, audio) |
| RAII/exception safety needed | Wait-free progress required |

**Default to mutex.** Lock-free is **harder to write, harder to review, and rarely faster** until you've measured mutex contention.

### 4.10 Thread-Safe Bounded Queue — Putting It Together

The Week-6 milestone composes everything:

- **Mutex** protects `queue` + `closed` invariant.
- **Two condition variables** — `not_full` (producers wait), `not_empty` (consumers wait).
- **Predicate waits** — defeat spurious wakeups (Ch 39).
- **`notify_one`** after state change — wake one waiter of the right kind.
- **`close()`** — wake **all** waiters so consumers drain and producers exit.
- **Lock ordering** — if the queue is embedded in a larger system, document which mutex is acquired first.

This is the **correct default** before considering lock-free rings.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Deadlock cycle (classic lock order inversion)

```text
  Thread A                          Thread B
  ────────                          ────────
  lock(m1) ✓                        lock(m2) ✓
  lock(m2) ⏳ waits B               lock(m1) ⏳ waits A

        m1 ──────► Thread A holds
         ▲              │
         │              ▼
        Thread B ◄──── m2

  Circular wait: A → m2 → B → m1 → A   ⇒ DEADLOCK
```

**Fix:** both threads always `lock(m1)` then `lock(m2)`, or use `std::scoped_lock(m1, m2)`.

### 5.2 Memory ordering in hand-off (why unlock publishes)

```text
  Producer (mutex path)              Consumer
  ─────────────────────              ────────
  [write item to queue]              .
  [update size under lock]           .
  unlock(m)  ─── release ───────────► lock(m)  ─── acquire ───►
                                     [read item — guaranteed visible]

  unlock = release: all prior writes "published"
  lock   = acquire: all prior releases visible after
```

Same pattern with atomics: `store(release)` on index, `load(acquire)` on other side (Ch 41).

### 5.3 Bounded queue state machine

```text
                    push (space available)
         ┌──────────────────────────────────────┐
         │                                      ▼
    ┌─────────┐   push (full)    ┌──────────┐   pop    ┌─────────┐
    │ EMPTY   │◄─────────────────│ PARTIAL  │───────►│  FULL   │
    └─────────┘   pop (last item)  └──────────┘        └─────────┘
         │                              │                  │
         │         close()              │      close()     │
         └──────────────┬───────────────┴──────────────────┘
                        ▼
                  ┌──────────┐
                  │  CLOSED  │  → consumers drain; push fails
                  └──────────┘
```

### 5.4 Lock-free SPSC ring (conceptual)

```text
  buffer[0..N-1]
  head (consumer) ──►  [x][x][·][·][·]  ◄── tail (producer)
                       ▲           ▲
                       acquire     release
                       load head   store tail after write

  Empty: head == tail
  Full:  (tail+1)%N == head
  SPSC: each index owned by one side → minimal atomics
```

---

## 6. Syntax Reference

```cpp
#include <mutex>
#include <scoped_lock>  // C++17: also via <mutex>

std::mutex m1, m2;
std::scoped_lock lk(m1, m2);           // deadlock-free multi-lock

std::unique_lock<std::mutex> u(m1, std::try_to_lock);
if (!u.owns_lock()) { /* back off */ }

// Lock ordering discipline (application pattern)
enum class Rank { Accounts = 0, Ledger = 1 };
template<Rank R> struct RankedMutex { std::mutex m; };

// Lock-free check
std::atomic<int> x;
static_assert(std::atomic<int>::is_lock_free());

// try_lock both, back off (manual 2-lock)
while (true) {
    if (m1.try_lock()) {
        if (m2.try_lock()) break;
        m1.unlock();
    }
    std::this_thread::yield();
}
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Data race demo (UB) vs fixed with mutex

```cpp
// ex1_race_fix.cpp
#include <iostream>
#include <mutex>
#include <thread>

int counter = 0;  // NOT atomic — data race if incremented unsynchronized
std::mutex mtx;

void unsafe_inc() {
    for (int i = 0; i < 100'000; ++i) ++counter;  // UB
}

void safe_inc() {
    for (int i = 0; i < 100'000; ++i) {
        std::lock_guard<std::mutex> lk(mtx);
        ++counter;
    }
}

int main() {
    counter = 0;
    std::thread t1(unsafe_inc), t2(unsafe_inc);
    t1.join(); t2.join();
    std::cout << "unsafe (UB, unpredictable): " << counter << '\n';

    counter = 0;
    std::thread t3(safe_inc), t4(safe_inc);
    t3.join(); t4.join();
    std::cout << "safe (mutex): " << counter << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex1_race_fix.cpp -o ex1 && ./ex1
```

Expected (safe path exact; unsafe path varies):

```text
unsafe (UB, unpredictable): <some value << 200000>
safe (mutex): 200000
```

### Example 2 — Classic deadlock and `scoped_lock` fix

```cpp
// ex2_deadlock_fix.cpp
#include <iostream>
#include <mutex>
#include <thread>

std::mutex m1, m2;

void worker_bad(bool order_m1_first) {
    if (order_m1_first) {
        std::lock_guard lk1(m1);
        std::this_thread::sleep_for(std::chrono::milliseconds(1));
        std::lock_guard lk2(m2);  // can deadlock with opposite order
    } else {
        std::lock_guard lk1(m2);
        std::this_thread::sleep_for(std::chrono::milliseconds(1));
        std::lock_guard lk2(m1);
    }
}

void worker_good() {
    std::scoped_lock lk(m1, m2);  // deadlock-free
}

int main() {
    std::cout << "good (scoped_lock): ";
    std::thread a(worker_good), b(worker_good);
    a.join(); b.join();
    std::cout << "ok\n";
    // Uncomment to hang (demonstration only):
    // std::thread c([&]{ worker_bad(true); }), d([&]{ worker_bad(false); });
    // c.join(); d.join();
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex2_deadlock_fix.cpp -o ex2 && ./ex2
```

Expected:

```text
good (scoped_lock): ok
```

### Example 3 — Thread-safe bounded queue (Week-6 milestone)

```cpp
// ex3_bounded_queue.cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <optional>
#include <queue>
#include <thread>
#include <vector>

template <class T>
class BoundedQueue {
    std::mutex m_;
    std::condition_variable notFull_, notEmpty_;
    std::queue<T> q_;
    std::size_t cap_;
    bool closed_ = false;

public:
    explicit BoundedQueue(std::size_t cap) : cap_(cap) {}

    bool push(T item) {
        std::unique_lock lk(m_);
        notFull_.wait(lk, [&] { return q_.size() < cap_ || closed_; });
        if (closed_) return false;
        q_.push(std::move(item));
        lk.unlock();
        notEmpty_.notify_one();
        return true;
    }

    std::optional<T> pop() {
        std::unique_lock lk(m_);
        notEmpty_.wait(lk, [&] { return !q_.empty() || closed_; });
        if (q_.empty()) return std::nullopt;  // closed and drained
        T v = std::move(q_.front());
        q_.pop();
        lk.unlock();
        notFull_.notify_one();
        return v;
    }

    void close() {
        std::lock_guard lk(m_);
        closed_ = true;
        notFull_.notify_all();
        notEmpty_.notify_all();
    }

    bool is_closed() const {
        std::lock_guard lk(m_);
        return closed_;
    }
};

int main() {
    BoundedQueue<int> q(4);
    std::atomic<long long> sum{0};

    std::thread prod([&] {
        for (int i = 1; i <= 100; ++i) q.push(i);
    });
    std::thread cons([&] {
        while (true) {
            auto v = q.pop();
            if (!v) break;
            sum += *v;
        }
    });

    prod.join();
    q.close();
    cons.join();
    std::cout << "sum=" << sum << " closed=" << q.is_closed() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex3_bounded_queue.cpp -o ex3 && ./ex3
```

Expected:

```text
sum=5050 closed=1
```

### Example 4 — Lock-free counter (atomic, not mutex)

```cpp
// ex4_lockfree_counter.cpp
#include <atomic>
#include <iostream>
#include <thread>
#include <vector>

int main() {
    std::atomic<int> counter{0};
    constexpr int N = 4, ITERS = 250'000;

    std::vector<std::thread> ts;
    for (int t = 0; t < N; ++t)
        ts.emplace_back([&] {
            for (int i = 0; i < ITERS; ++i)
                counter.fetch_add(1, std::memory_order_relaxed);
        });
    for (auto& th : ts) th.join();
    std::cout << counter << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex4_lockfree_counter.cpp -o ex4 && ./ex4
```

Expected:

```text
1000000
```

### Example 5 — `try_lock` back-off (avoid blocking deadlock)

```cpp
// ex5_try_lock.cpp
#include <iostream>
#include <mutex>
#include <thread>

std::mutex m1, m2;

bool try_lock_both() {
    while (true) {
        if (m1.try_lock()) {
            if (m2.try_lock()) return true;
            m1.unlock();
        }
        std::this_thread::yield();
    }
}

void work() {
    struct UnlockBoth {
        ~UnlockBoth() { m2.unlock(); m1.unlock(); }
    };
    if (try_lock_both()) {
        UnlockBoth guard;
        // critical section
    }
}

int main() {
    std::thread a(work), b(work);
    a.join(); b.join();
    std::cout << "done\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex5_try_lock.cpp -o ex5 && ./ex5
```

Expected:

```text
done
```

---

## 8. Step-by-Step Walkthrough

Trace **Example 3** when the queue is **full** (capacity 4, 4 items inside) and a **fifth** `push` arrives.

1. Producer calls `push(5)`. Constructs `unique_lock lk(m_)` → acquires mutex.
2. `notFull_.wait(lk, pred)` evaluates `q_.size() < cap_ || closed_` → `4 < 4` is false, not closed → **false**.
3. `wait` **atomically unlocks** `m_` and sleeps on `notFull_`.
4. Consumer calls `pop()`, locks `m_`, sees non-empty queue, moves front element out, pops, **unlocks**, calls `notFull_.notify_one()`.
5. Producer wakes, **re-acquires** `m_`, re-checks predicate → now `3 < 4` → true, proceeds.
6. Producer pushes item, unlocks, `notEmpty_.notify_one()`.

**No busy-wait:** producer slept in the kernel. **No lost wakeup:** notify happened after state change under lock. **Memory visibility:** unlock/lock pair publishes the queue contents (release/acquire, Ch 41).

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03/11) | Modern (C++17/20) |
|--------|----------------------|-------------------|
| Multi-mutex lock | `std::lock` + `lock_guard(adopt_lock)` | `std::scoped_lock` (one line) |
| Thread handle | `std::thread` (must join) | `std::jthread` + stop_token |
| Atomics | C++11 `std::atomic` | `atomic_ref`, `wait`/`notify` (C++20) |
| Deadlock tools | Manual discipline | TSan, `scoped_lock`, Core Guidelines |
| Lock-free | Hand-rolled CAS | Standard atomics + `is_lock_free` |

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Data race | UB (unless atomic) | UB | Defined (JMM) | UB (unless `Sync`) | GIL serializes bytecode |
| Deadlock detect | TSan, external tools | Same | `jstack`, JVM tools | TSan, borrow checker helps | Rare (GIL) |
| Multi-lock | `std::scoped_lock` | `pthread_mutex` + ordering | `synchronized` nested — risky | Single-owner locks, no deadlock if one lock | `threading.Lock` |
| Lock-free | `std::atomic` | `_Atomic`, GCC intrinsics | `Atomic*` classes | `Atomic*`, crossbeam | Limited (`queue.Queue`) |
| Bounded queue | Manual cv+mutex | pthread cond | `BlockingQueue` | `crossbeam-channel` | `queue.Queue` |

---

## 11. Compiler Behavior & Memory Implications

- **Data races on non-atomics** let the compiler **eliminate "redundant" loads/stores** and reorder freely — "it worked in debug" is meaningless.
- **`mutex` operations** are compiler barriers at the language level; unlock/lock carry release/acquire.
- **Lock-free atomics** may compile to `lock cmpxchg` on x86 for wide types, or LL/SC on ARM — check `is_lock_free()`.
- **False sharing** (Ch 43): adjacent atomics on the same cache line ping-pong between cores — pad to cache line (`alignas(64)`).

---

## 12. Performance Considerations

- **Mutex cost:** uncontended ≈ tens of ns; contended → kernel futex, **μs** and context switches.
- **Lock-free:** avoids blocking but **retries** under contention; can be worse than a mutex for **low** contention.
- **Measure:** `perf`, VTune, or simple timers; look for **lock wait time** in profilers.
- **Bounded queue:** `notify_one` is cheaper than `notify_all`; use `all` only on `close()`.
- **Oversubscription:** more threads than cores + blocking locks → scheduler thrash.

---

## 13. Common Mistakes

- **Calling "race condition" when you mean data race** — be precise in C++ interviews.
- **Fixing races with `volatile`** — wrong tool; use `atomic` or mutex (Ch 41).
- **Inconsistent lock order** when transferring between two accounts/objects.
- **Manual `lock()`/`unlock()`** — exception skips unlock → deadlock.
- **Busy-waiting** on a condition (`while(!ready) {}`) — burns CPU; use cv or `atomic::wait` (C++20).
- **Lock-free without understanding reclamation** — use-after-free (ABA).
- **Premature lock-free** — adds complexity before profiling proves mutex cost.

---

## 14. Best Practices & Coding Standards

- **Core Guidelines CP.2:** avoid data races; CP.3 minimize explicit sharing.
- **Default:** `scoped_lock` for multi-mutex; `lock_guard`/`unique_lock` for single.
- **Document lock order** for types that embed mutexes.
- **Run ThreadSanitizer** (`-fsanitize=thread`) in CI on concurrent tests.
- **Bounded queues:** predicate `wait`, `notify_one` on state change, `notify_all` on shutdown.
- **Prefer message passing** (queue of values) over shared mutable state when design allows.

---

## 15. Interview Expectations & Real Industry Usage

**Expect:** draw a deadlock cycle; fix with ordering; implement bounded queue; explain lock-free progress; ABA one-liner; mutex vs atomic decision.

**Industry:** mutex + queue for 95% of services; lock-free rings in HFT/games/audio; TSan in CI; deadlock dumps via `gdb`/`lldb` on stuck prod (last resort).

**Soundbite:** *"I default to mutexes and condition variables for compound state. I reach for lock-free only with profiling evidence and a clear ownership model — usually SPSC."*

---

## 16. FAQs

**Q: Is a race condition always UB in C++?**
**A:** A **data race** on non-atomics is UB. A logical race on properly synchronized data is defined but still buggy.

**Q: Can `std::scoped_lock` deadlock?**
**A:** No — it uses a deadlock-avoidance algorithm. Deadlock returns if you **also** lock the same mutex elsewhere without going through `scoped_lock`.

**Q: Is `fetch_add` lock-free?**
**A:** On integral atomics, usually yes on mainstream platforms. Check `is_lock_free()`.

**Q: How do I test for deadlocks?**
**A:** Stress tests with inverted orders (should hang in bad code), TSan, timeouts in tests, production watchdogs.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Compile with `-std=c++20 -Wall -Wextra -Wpedantic -pthread`.

### 17.1 Multiple Choice (20)

1. A **data race** in C++ is:
   A) A logical timing bug only B) UB when unsynchronized concurrent access includes a write C) Always fixable with `volatile` D) Impossible with threads

2. All four Coffman conditions are required for:
   A) Livelock B) Deadlock C) Starvation D) ABA

3. Breaking **circular wait** is achieved by:
   A) `volatile` B) Consistent global lock ordering C) More threads D) `detach()`

4. `std::scoped_lock(m1, m2)` primarily prevents:
   A) Data races alone B) Deadlock from lock order inversion C) ABA D) Page faults

5. **Livelock** means:
   A) Threads blocked forever B) Threads run but make no progress C) Single-threaded hang D) Priority inheritance

6. Lock-free (formal) guarantees:
   A) Every thread finishes in bounded steps B) System-wide progress C) No atomics needed D) No retries

7. ABA affects primarily:
   A) Mutex recursion B) `compare_exchange` on pointers C) `join()` D) DNS

8. Default fix for compound invariants (multiple fields):
   A) `relaxed` atomic on each field B) One mutex guarding all fields C) `volatile` D) `detach()`

9. `notify_all` on a bounded queue is most appropriate when:
   A) Every push B) `close()`/shutdown C) Never D) Only empty queue

10. ThreadSanitizer detects:
    A) Memory leaks only B) Data races and some deadlocks C) Syntax errors D) TCP drops

11. **Starvation** is:
    A) A thread never acquiring a resource due to unfairness B) Immediate UB C) Same as deadlock D) Cache miss

12. `try_lock` with back-off breaks which Coffman condition?
    A) Mutual exclusion B) Hold-and-wait (effectively) C) CPU scheduling D) Virtual memory

13. `unlock()` on `mutex` has memory semantics equivalent to:
    A) `memory_order_acquire` B) `memory_order_release` C) `seq_cst` only D) None

14. Wait-free is:
    A) Weaker than lock-free B) Stronger than lock-free C) Same as mutex D) Python GIL

15. Priority inversion is mitigated by:
    A) `volatile` B) Priority inheritance mutex C) More `notify_one` D) UDP

16. Bounded queue consumers should wait on:
    A) `notFull_` when empty B) `notEmpty_` when empty C) No cv D) `async`

17. Premature lock-free code often introduces:
    A) Simpler reviews B) Reclamation/ABA bugs C) Fewer atomics D) GIL

18. Checking `balance` then debiting without holding a lock is:
    A) Always safe B) Check-then-act race C) Deadlock D) Wait-free

19. `is_lock_free()` false on `atomic<LargeStruct>` implies:
    A) Faster than mutex B) Internal lock possible C) UB D) Stack only

20. Best first response to suspected mutex contention:
    A) Rewrite lock-free immediately B) Profile and measure C) Add `volatile` D) `detach` all threads

### 17.2 Output Prediction (10)

1.
```cpp
std::atomic<int> x{0};
std::thread t1([&]{ for(int i=0;i<100000;++i) x.fetch_add(1, std::memory_order_relaxed); });
std::thread t2([&]{ for(int i=0;i<100000;++i) x.fetch_add(1, std::memory_order_relaxed); });
t1.join(); t2.join();
std::cout << x << '\n';
```
A) 200000 always B) ≤200000 C) UB D) 0

2. Two threads increment plain `int c` 100k each without sync → print `c`:
   A) Always 200000 B) Unpredictable, UB C) Always 0 D) Compiler error

3. `std::scoped_lock lk(m1,m2);` twice from two threads with same mutex pair →
   A) Deadlock B) Runs ok C) UB D) Compile error

4. Queue `close()` then `pop()` on empty closed queue returns `nullopt`?
   A) Yes B) Blocks forever C) Throws D) UB

5. `try_lock` loop with yield on two mutexes — can livelock?
   A) Yes, theoretically B) Never C) Only on Windows D) Only with atomics

6. `fetch_add(1, relaxed)` 1M times on one atomic from 4 threads, each 250k → total?
   A) 1000000 B) ≤1000000 C) UB D) 0

7. Deadlock from `lock(m1); lock(m2)` vs opposite order — TSan may report?
   A) Yes B) Never C) Only with atomics D) Only in Java

8. `notify_one` after push without holding lock (bug pattern) — lost wakeup possible?
   A) Yes B) Never C) Only UDP D) Only C++98

9. `volatile int flag` spin-wait — guarantees visibility to other threads?
   A) Yes B) No C) Same as `atomic` D) Only x86

10. Lock ordering by mutex address (always lower address first) prevents?
    A) Data races B) Circular wait C) Page faults D) TLS errors

### 17.3 Debugging (10)

1. Program hangs with two threads and two mutexes. How diagnose? What fix?
2. Counter sometimes wrong with `++c` on plain `int`. Fix?
3. Producer-consumer busy-waits `while(q.empty())`. Fix?
4. Exception between `m.lock()` and `m.unlock()` → hang. Fix?
5. `push` notifies before releasing mutex. Symptom? Fix?
6. Lock-free stack use-after-free after pop. Likely cause? One mitigation?
7. High CPU, low throughput, threads spinning on `try_lock`. Diagnosis?
8. `close()` never called; consumer blocks forever after producers exit. Fix?
9. Inverted lock order only under rare transfer path. Prevention?
10. `volatile` flag for ready signal; consumer sees stale data. Fix?

### 17.4 Coding (10)

1. Implement `SafeCounter` with mutex `inc()`/`get()`.
2. Implement `transfer(Account& from, Account& to, int amt)` deadlock-free with two internal mutexes.
3. Implement bounded queue `try_push`/`try_pop` (non-blocking).
4. Two threads, two mutexes — demonstrate fix with `scoped_lock`.
5. Atomic `fetch_add` counter from N threads; verify total.
6. Add `size()` to bounded queue (thread-safe).
7. Implement global lock rank checker (debug assert on order violation).
8. Producer-consumer with bounded queue capacity 8, 2 producers, 2 consumers, sum verification.
9. `try_lock` both mutexes with RAII guard struct.
10. Rewrite racey `if(!done) done=true` with `atomic` CAS once-flag.

### 17.5 Advanced Coding (5)

1. SPSC lock-free ring buffer (atomics, acquire/release) — Ch 41 pattern.
2. Thread pool using bounded queue + graceful shutdown.
3. `HazardPointer` stub (comment-only reclamation policy) for interview discussion.
4. Bank transfer with ordered `scoped_lock` on account ids.
5. Benchmark mutex counter vs `atomic` counter under contention (threads = 2× cores).

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Two threads update a map. Mutex or RW lock?" *Expected: `shared_mutex` if read-heavy; else `mutex`; iterator invalidation rules.*
2. **(Amazon)** "Design order processing queue between services." *Expected: bounded queue, back-pressure, close semantics.*
3. **(HFT)** "When lock-free queue over mutex queue?" *Expected: profiled latency tail, SPSC, reclamation.*
4. **(Meta)** "Explain deadlock you caused and fixed." *Expected: STAR + ordering/`scoped_lock`.*
5. **(Microsoft)** "TSan reports race in legacy code — your process?" *Expected: reproduce, minimal fix, CI gate.*

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-B, 4-B, 5-B, 6-B, 7-B, 8-B, 9-B, 10-B, 11-A, 12-B, 13-B, 14-B, 15-B, 16-B, 17-B, 18-B, 19-B, 20-B.

**Output:** 1-A, 2-B, 3-B, 4-A, 5-A, 6-A, 7-A, 8-A, 9-B, 10-B.

**Debugging (brief):**
1. `gdb` all threads backtrace; draw wait cycle; `scoped_lock` or fixed order.
2. `std::mutex` or `std::atomic`.
3. `condition_variable` + predicate wait.
4. `lock_guard`/`unique_lock` RAII.
5. Lost wakeup/interleaving bug; notify after unlock while state consistent, or notify under lock (both ok if state set before notify).
6. ABA/reclamation; hazard pointers or epoch GC.
7. Livelock; `scoped_lock` or randomized backoff.
8. Producer(s) call `close()` after last push or join producers then `close()`.
9. Document global order; assert in debug; `scoped_lock`.
10. `atomic` with `acquire`/`release` or mutex.

**Coding (sketches):**
1–2. Standard mutex patterns from Examples 1–2.
3. `unique_lock` + `try_to_lock` + return false if predicate false.
4. Example 2 `worker_good`.
5. Example 4.
6. `lock_guard` + return `q_.size()`.
7. Store last rank per thread; assert new rank > last.
8. Join producers, `close()`, consumers sum matches formula.
9. Example 5 RAII struct.
10. `atomic<bool> done; if(!done.exchange(true))`.

**Advanced:** See Ch 39 Example 5 + Ch 41 SPSC; thread pool = queue + workers; hazard stub documents retired list; transfer locks lower account id first.

**Scenario:** Rubric answers inline in 17.6.

---

## 18. Memory Tricks

- **Coffman = "MHNC"** — Mutual exclusion, Hold-and-wait, No preemption, Circular wait.
- **Deadlock fix ORDER** — **O**rder locks, **R**elease with RAII, **D**etect with TSan, **E**xponential backoff on `try_lock`.
- **Lock-free ladder:** Obstruction → Lock-free (some progress) → Wait-free (all bounded).
- **ABA** — "Same address, **B**ad history" — tag the pointer.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A **data race** on non-atomic shared mutable state is **undefined behavior** in C++; broader **race conditions** are logical bugs from check-then-act and similar patterns. **Deadlock** needs four Coffman conditions — break **circular wait** with consistent lock ordering or acquire all locks at once via **`std::scoped_lock`**. **Livelock** spins without progress; **starvation** is perpetual denial; **priority inversion** needs OS help. **Lock-free** means system-wide progress, usually via atomics and CAS, not merely "no mutex keyword." Watch **ABA** and reclamation. Default to **mutex + condition variable** for structures like a **bounded queue**; use the predicate-wait pattern, `notify_one` on changes, `notify_all` on `close()`. Profile before going lock-free.

**Pointer-based recap:**
- → **Data race** = same location, ≥1 write, unsynchronized non-atomic → **UB**.
- → **Race condition** = correctness depends on timing; may be defined but wrong.
- → **Deadlock** = Coffman ×4; fix with **ordering** or **`scoped_lock`**.
- → **Livelock** = active retry, no progress; **starvation** = never scheduled.
- → **Lock-free** = some thread always completes; **wait-free** = every thread bounded.
- → **ABA** = CAS succeeds on recycled address; tag or defer free.
- → **Bounded queue** = mutex + two cvs + predicates + `close()` semantics.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── RACES / DEADLOCK / LOCK-FREE CHEAT SHEET ────────────────┐
│ DATA RACE: same mem, ≥1 write, not atomic/mutex → UB                      │
│ RACE CONDITION: logic depends on interleaving (may be defined)            │
│ DEADLOCK (4): Mutual exclusion | Hold-wait | No preempt | Circular wait   │
│ FIX: global lock order | std::scoped_lock(all) | try_lock+backoff         │
│ Livelock: retry without progress | Starvation: unfair forever-wait        │
│ LOCK-FREE: system makes progress; WAIT-FREE: each thread bounded steps    │
│ ABA: CAS ok, structure changed → tagged ptr / hazard ptr / epoch GC       │
│ BOUNDED QUEUE: mutex; notFull/notEmpty; wait(pred); notify_one; close→all │
│ unlock=release, lock=acquire → publishes guarded data (Ch 41 link)        │
│ DEFAULT mutex; lock-free only after profile proves contention cost        │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file  │
└───────────────────────────────────────────────────────────────────────────┘
```
