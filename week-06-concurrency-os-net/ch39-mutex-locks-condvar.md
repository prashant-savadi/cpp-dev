# Chapter 39 — Mutexes, Locks & Condition Variables

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–30 min | **Importance:** 10/10
>
> **Section:** S9 Concurrency | **Week:** 6 | **Prerequisites:** Ch 38 (threads), RAII (Ch 19), lambdas (Ch 27). Atomics (Ch 41) and full memory model come later — here we reason at the "critical section" level.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The Data Race, Precisely
   - 4.2 Critical Sections & Mutual Exclusion
   - 4.3 `std::mutex` — the Basic Lock
   - 4.4 RAII Lock Wrappers: `lock_guard`, `unique_lock`, `scoped_lock`
   - 4.5 `recursive_mutex`, `timed_mutex`
   - 4.6 Reader/Writer Locks: `shared_mutex`
   - 4.7 `std::call_once` / `once_flag`
   - 4.8 Condition Variables — Waiting for a Condition
   - 4.9 Spurious & Lost Wakeups (and the predicate rule)
   - 4.10 `notify_one` vs `notify_all`
   - 4.11 Deadlock Preview & `std::lock`/`scoped_lock`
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

- Define a **data race** precisely and explain why it is **undefined behavior** in C++.
- Identify a **critical section** and enforce **mutual exclusion** with `std::mutex`.
- Choose the right **RAII lock wrapper**: `std::lock_guard`, `std::unique_lock`, `std::scoped_lock`, and know why you almost never call `mutex.lock()` directly.
- Use `std::shared_mutex` for reader/writer scenarios and `std::recursive_mutex`/`std::timed_mutex` when appropriate.
- Perform thread-safe one-time initialization with `std::call_once`.
- Use a **condition variable** correctly: the mutex + predicate + `wait` pattern, and why the predicate loop defeats **spurious and lost wakeups**.
- Decide between `notify_one` and `notify_all`.
- Build a **thread-safe bounded queue** (the Week-6 milestone) with no busy-waiting and no lost wakeups.
- Avoid the classic bugs: forgetting to lock, locking the wrong mutex, deadlock from lock ordering, and holding a lock too long.

---

## 2. Prerequisites

- **Ch 38 — Threads.** You must know how to launch/join threads and that threads *share memory*.
- **RAII (Ch 19).** Every good locking API here is an RAII wrapper — acquire in the constructor, release in the destructor.
- **Lambdas (Ch 27).** Condition-variable predicates are typically lambdas.
- **Templates/`std::function` (Ch 30/27)** — used lightly in the thread-pool sketch.
- You do **not** need the full C++ memory model yet (Ch 41). For this chapter, treat "a mutex protects the data it guards, and unlocking/locking publishes changes safely" as a black box; Ch 41 explains the acquire/release ordering that makes it true.

Compile everything with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file && ./file
```

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Ch 38 gave threads **shared memory**. The moment two threads touch the *same* mutable data and at least one **writes**, without coordination, you have a **data race** — which in C++ is **undefined behavior**: the program may print wrong numbers, crash, or appear to work until it doesn't. We need a way to say *"only one thread at a time may touch this data."* That mechanism is a **mutex** (from **mut**ual **ex**clusion).

### Analogy: the single-key bathroom

Picture an office with one bathroom and **one physical key** hanging by the door:

- To use the bathroom (the **shared resource / critical section**), you must **take the key** (`lock`).
- While you hold the key, **no one else can enter** — mutual exclusion.
- When done, you **hang the key back** (`unlock`), and the next person can take it.
- If you take the key and then **wander off with it** (forget to unlock), everyone else waits forever — a **deadlock**-ish stall.
- The **RAII lock wrapper** is a courteous rule: *"the key is automatically returned the instant you leave the room"* — even if you leave by tripping and falling (an exception). You physically cannot forget to return it.

Now the **condition variable**: imagine the bathroom is being cleaned and you must wait until it's *available*. Busy-checking the door every second ("is it free? is it free?") wastes energy — that's **busy-waiting/spinning**. Instead you put your name on a list and **sit down (sleep)**; when the cleaner finishes they **ring a bell** (`notify`) and you wake, re-check the door, and proceed. That "sleep until notified, then re-check the condition" is exactly a condition variable.

### Why these exist

- **Mutex**: the minimal primitive to make a critical section atomic with respect to other threads — turning a race into safe, serialized access.
- **RAII wrappers**: because manually pairing `lock()`/`unlock()` across every return path and exception is error-prone; RAII makes correct usage the *easy* usage.
- **Condition variable**: to **wait efficiently** for a state change (queue non-empty, work available) without burning CPU spinning, and without missing the notification.

---

## 4. Complete Explanation (Theory)

### 4.1 The Data Race, Precisely

A **data race** occurs when:

1. Two or more threads access the **same memory location**,
2. at least one access is a **write**, and
3. the accesses are **not ordered** by any synchronization (no mutex, no atomic, no happens-before relation), and
4. at least one is **not** an atomic operation.

If all four hold, the program has **undefined behavior** — the standard grants no guarantees at all. This is stronger than "you get a wrong number sometimes." The compiler, having assumed race-freedom, may optimize in ways that make the outcome bizarre.

Classic example: `++counter` on a shared `int` from two threads. `++counter` is really **read → add 1 → write back**. Two threads can both read the same old value, both add 1, both write back the same new value — one increment is **lost**.

```text
counter = 0
T1: read 0 ─────┐                 T2: read 0 ───┐
T1: add  → 1    │                 T2: add  → 1  │
T1: write 1 ────┘                 T2: write 1 ──┘
Result: 1  (expected 2 — one update lost!)
```

The fix: make the read-modify-write **indivisible** — either via a mutex (this chapter) or `std::atomic` (Ch 41).

### 4.2 Critical Sections & Mutual Exclusion

A **critical section** is a region of code that accesses shared mutable state and must not be executed by more than one thread at a time. **Mutual exclusion** is the property that guarantees this. A mutex is the tool: **lock** at the start of the critical section, **unlock** at the end.

Key discipline: **a mutex protects *data*, not *code*.** Decide, for each piece of shared data, *which mutex guards it*, and never touch that data without holding that mutex. The mutex and the data it guards should ideally live together (e.g., as private members of a class).

### 4.3 `std::mutex` — the Basic Lock

`std::mutex` (header `<mutex>`) offers three operations:

- **`lock()`** — block until the mutex is acquired, then own it.
- **`unlock()`** — release it (only the owning thread may unlock).
- **`try_lock()`** — attempt to acquire without blocking; returns `true` if acquired, `false` if already held.

You **rarely** call these directly, because you must guarantee `unlock()` on *every* exit path, including exceptions. Instead you use an RAII wrapper (next section). Also: a `std::mutex` is **not recursive** — the same thread locking it twice is undefined behavior (deadlock). It is **not copyable or movable**.

### 4.4 RAII Lock Wrappers: `lock_guard`, `unique_lock`, `scoped_lock`

These wrap a mutex and guarantee release via RAII:

| Wrapper | Locks on construct? | Can unlock/relock early? | Movable? | Multiple mutexes? | Use with condvar? | Overhead |
|---------|--------------------|--------------------------|----------|-------------------|--------------------|----------|
| `std::lock_guard` | Yes | **No** | No | No | No | Minimal |
| `std::scoped_lock` (C++17) | Yes (**deadlock-free** for many) | No | No | **Yes (variadic)** | No | Minimal |
| `std::unique_lock` | Yes (or deferred) | **Yes** | Yes | One | **Yes** | Slightly more (tracks state) |

- **`std::lock_guard<std::mutex> g(m);`** — the simplest: locks `m` in the constructor, unlocks in the destructor at end of scope. Use it for a plain critical section.
- **`std::scoped_lock lk(m1, m2, ...);`** (C++17) — locks one *or more* mutexes using a deadlock-avoidance algorithm (equivalent to `std::lock`). **Prefer this as your default** — it's `lock_guard` plus multi-lock safety.
- **`std::unique_lock<std::mutex> lk(m);`** — flexible: can be constructed **deferred** (`std::defer_lock`), unlocked and relocked, moved, and — crucially — **used with condition variables** (which need to unlock/relock the mutex while waiting). Slightly more overhead because it stores whether it currently owns the lock.

```cpp
{
    std::lock_guard<std::mutex> g(m);   // locked here
    // critical section
}                                        // unlocked here (destructor), even on exception
```

> **Class template argument deduction (CTAD, C++17):** you can write `std::lock_guard g(m);` and `std::unique_lock lk(m);` without the `<std::mutex>` — the type is deduced.

### 4.5 `recursive_mutex`, `timed_mutex`

- **`std::recursive_mutex`** — the *same* thread may lock it multiple times (it counts); it's released when unlocked the same number of times. Needed when a locked function calls another function that locks the same mutex. **Usually a design smell** — prefer restructuring so you lock once. But it's the correct tool for genuinely reentrant designs.
- **`std::timed_mutex` / `std::recursive_timed_mutex`** — add `try_lock_for(duration)` and `try_lock_until(time_point)`: attempt to acquire but give up after a timeout. Useful to avoid indefinite blocking and to detect contention.

### 4.6 Reader/Writer Locks: `std::shared_mutex`

Many workloads are **read-mostly**: lots of readers, occasional writer. A plain mutex serializes *everything*, so readers needlessly block each other. `std::shared_mutex` (C++17; `std::shared_timed_mutex` since C++14) allows:

- **Shared (read) ownership**: many threads at once, via `std::shared_lock<std::shared_mutex>`.
- **Exclusive (write) ownership**: one thread, no readers, via `std::unique_lock`/`std::lock_guard`.

```cpp
std::shared_mutex sm;
// reader:
{ std::shared_lock lk(sm); /* read shared data */ }
// writer:
{ std::unique_lock lk(sm); /* modify shared data */ }
```

Trade-off: shared mutexes have **more overhead** than plain mutexes, so they only pay off when reads greatly outnumber writes **and** critical sections are non-trivial. For tiny critical sections a plain mutex or an atomic is often faster.

### 4.7 `std::call_once` / `std::once_flag`

To run some initialization **exactly once** across all threads (e.g., lazy singleton setup), use:

```cpp
std::once_flag flag;
std::call_once(flag, []{ /* runs exactly once, even if many threads race here */ });
```

Threads that arrive while another is running the initializer **block** until it completes; if the initializer throws, the flag is *not* set and another thread may retry. This is cleaner and safer than hand-rolled double-checked locking. (Function-local `static` initialization, since C++11, is *also* guaranteed thread-safe — "magic statics" — and is the idiomatic Meyers singleton.)

### 4.8 Condition Variables — Waiting for a Condition

A **condition variable** (`std::condition_variable`, header `<condition_variable>`) lets a thread **sleep until some condition becomes true**, without busy-waiting. It always works **with a mutex** and a **predicate** (the condition you're waiting for).

The canonical pattern:

```cpp
std::mutex m;
std::condition_variable cv;
bool ready = false;                 // the shared condition, guarded by m

// Waiting thread:
{
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk, []{ return ready; });   // sleeps; re-checks `ready` on wakeup
    // here: ready == true, and we hold the lock
}

// Signaling thread:
{
    std::lock_guard<std::mutex> g(m);
    ready = true;
}
cv.notify_one();                    // wake a waiter
```

What `cv.wait(lk, pred)` does, atomically and correctly:

1. Checks `pred()`. If true, returns immediately (still holding the lock).
2. If false, **atomically unlocks** `lk` and puts the thread to sleep.
3. On a notification (or spurious wakeup), **re-locks** `lk`, re-checks `pred()`. If still false, sleeps again. If true, returns.

The `unique_lock` is required (not `lock_guard`) because `wait` must **unlock while sleeping and re-lock on waking** — it needs a lock it can manipulate.

### 4.9 Spurious & Lost Wakeups (and the predicate rule)

Two hazards make the **predicate** mandatory:

- **Spurious wakeup:** a waiting thread can wake up **without any `notify`** (an artifact of how OS condition primitives work). If you wait *without* re-checking a condition, you'll proceed as if notified when you weren't.
- **Lost wakeup:** if a thread checks the condition (false), and *then* — before it sleeps — another thread sets the condition and calls `notify`, the notification is **missed** (nobody was asleep yet), and the waiter sleeps forever.

The **predicate form** `cv.wait(lk, pred)` fixes **both**:

- It re-checks `pred()` after every wakeup → **spurious wakeups are harmless** (it just goes back to sleep).
- Because the condition is set **while holding the mutex**, and the waiter checks it **while holding the mutex**, the "check then sleep" is atomic w.r.t. the "set then notify" — so the **lost wakeup can't happen** (either the waiter sees the condition true and never sleeps, or it's asleep in time to be notified).

> **Golden rule:** *Always* wait on a condition variable with a predicate, *always* modify the shared condition while holding the same mutex, and it's fine (often preferable) to notify *after* unlocking.

The equivalent hand-written loop (what the predicate form does under the hood):

```cpp
while (!pred()) cv.wait(lk);   // NEVER: if(!pred()) cv.wait(lk);
```

### 4.10 `notify_one` vs `notify_all`

- **`notify_one()`** wakes (at least) one waiting thread. Use when **any single** waiter can handle the event and they're interchangeable (e.g., one item added to a queue → wake one consumer).
- **`notify_all()`** wakes **all** waiters. Use when the state change might satisfy **multiple** waiters, or when different waiters wait on different predicates over the same cv (they must all re-check). Example: "the queue is now closed/shutting down — everyone wake up and exit."

`notify_one` is cheaper (avoids a **thundering herd** where all threads wake, contend for the lock, and all but one go back to sleep). Prefer `notify_one` when correct; use `notify_all` when in doubt about which/how many waiters can proceed.

### 4.11 Deadlock Preview & `std::lock` / `scoped_lock`

If thread A locks mutex 1 then waits for mutex 2, while thread B locks mutex 2 then waits for mutex 1, **neither can proceed** — a **deadlock**. (Full treatment: Ch 42.) Two standard defenses:

1. **Always acquire multiple mutexes in the same global order.**
2. **Acquire them together atomically** with `std::scoped_lock lk(m1, m2);` (or `std::lock(m1, m2)` + adopting guards), which uses a deadlock-avoidance algorithm so ordering doesn't matter.

```cpp
// Safe transfer between two accounts, no deadlock regardless of order:
void transfer(Account& a, Account& b, int amt) {
    std::scoped_lock lk(a.m, b.m);   // locks both without deadlock
    a.balance -= amt;
    b.balance += amt;
}
```

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Mutex serializes the critical section

```text
 shared: counter
 T1: ...--[lock]==CRITICAL(++counter)==[unlock]--...
 T2: ...------------[lock BLOCKED......]==CRITICAL==[unlock]--...
                     ^ waits until T1 unlocks
 Only ONE thread inside the critical section at a time.
```

### 5.2 RAII lock lifetime

```text
 {
    std::lock_guard g(m);   // ── constructor: m.lock()
    // ... critical section ...
    // (even if an exception is thrown here)
 }                          // ── destructor: m.unlock()  (ALWAYS runs)
```

### 5.3 Condition variable: wait / notify

```text
 Consumer:                              Producer:
   lock(m)                                lock(m)
   while(queue empty)                     queue.push(item)
       cv.wait(lk)  ── unlock+sleep ──┐   unlock(m)
                                      │   cv.notify_one() ─┐
       (wake) ◄───────────────────────────────────────────┘
       re-lock, re-check predicate
   pop item
   unlock(m)
```

### 5.4 Why the predicate loop beats spurious/lost wakeups

```text
 wait(lk, pred)  ≡   while(!pred()) cv.wait(lk);

  spurious wake ─► pred() false ─► go back to sleep  (harmless)
  real notify   ─► pred() true  ─► proceed
  lost-wakeup avoided: condition is set & checked UNDER THE SAME MUTEX,
  so "check-then-sleep" can't interleave with "set-then-notify".
```

### 5.5 Reader/Writer (`shared_mutex`)

```text
 shared_lock (readers):  R1 ─┐
                          R2 ─┤  many at once (all reading)
                          R3 ─┘
 unique_lock (writer):   W ─── exclusive: blocks until all readers leave,
                                and blocks new readers while writing.
```

### 5.6 Deadlock (two mutexes, opposite order)

```text
 T1: lock(A) ......... wait(B)      A held by T1, B held by T2
 T2: lock(B) ......... wait(A)      each waits for the other → STUCK
 Fix: same order everywhere, or std::scoped_lock(A,B).
```

---

## 6. Syntax Reference

```cpp
#include <mutex>
#include <shared_mutex>
#include <condition_variable>

// --- Mutex types ---
std::mutex m;
std::recursive_mutex rm;
std::timed_mutex tm;
std::shared_mutex sm;                 // C++17 (reader/writer)

// --- Raw ops (prefer RAII instead) ---
m.lock(); m.unlock(); bool got = m.try_lock();

// --- RAII wrappers ---
{ std::lock_guard<std::mutex> g(m); }             // lock now, unlock at scope end
{ std::lock_guard g(m); }                          // CTAD (C++17)
{ std::scoped_lock lk(m); }                        // default choice (C++17)
{ std::scoped_lock lk(m1, m2, m3); }               // multi-lock, deadlock-free
{ std::unique_lock<std::mutex> lk(m); }            // flexible (needed for condvar)
{ std::unique_lock lk(m, std::defer_lock); lk.lock(); lk.unlock(); }
{ std::unique_lock lk(m, std::try_to_lock); if(lk.owns_lock()){/*...*/} }

// --- shared_mutex ---
{ std::shared_lock lk(sm); /* concurrent readers */ }
{ std::unique_lock lk(sm); /* exclusive writer   */ }

// --- timed ---
if (tm.try_lock_for(std::chrono::milliseconds(50))) { /* got it */ tm.unlock(); }

// --- one-time init ---
std::once_flag flag;
std::call_once(flag, []{ /* runs once across all threads */ });

// --- condition variable ---
std::condition_variable cv;
std::unique_lock<std::mutex> lk(m);
cv.wait(lk, []{ return conditionTrue; });                 // predicate form (USE THIS)
cv.wait_for(lk, std::chrono::seconds(1), []{ return conditionTrue; });   // with timeout
cv.wait_until(lk, deadline, pred);
cv.notify_one();
cv.notify_all();

// condition_variable_any works with any lockable (e.g. shared_lock); slightly costlier.
```

---

## 7. Worked Examples (Copyable, Compilable)

> All compile with `g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread <file>.cpp -o out`.

### Example 1 — The race, then the fix

```cpp
// ex1_race_fix.cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <vector>

int main() {
    long long counter = 0;
    std::mutex m;
    auto work = [&]{
        for (int i = 0; i < 100000; ++i) {
            std::lock_guard<std::mutex> g(m);   // protect the ++ 
            ++counter;
        }
    };
    std::vector<std::thread> ts;
    for (int i = 0; i < 4; ++i) ts.emplace_back(work);
    for (auto& t : ts) t.join();
    std::cout << "counter = " << counter << '\n';   // exactly 400000
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex1_race_fix.cpp -o ex1 && ./ex1
```

Expected output (deterministic *because* of the mutex; **without** the `lock_guard` the number would be some wrong value < 400000 and would vary run-to-run — that version is UB):

```text
counter = 400000
```

### Example 2 — `scoped_lock` for two mutexes (no deadlock)

```cpp
// ex2_scoped.cpp
#include <iostream>
#include <thread>
#include <mutex>

struct Account { std::mutex m; int balance; };

void transfer(Account& from, Account& to, int amt) {
    std::scoped_lock lk(from.m, to.m);   // both locked atomically, no deadlock
    from.balance -= amt;
    to.balance   += amt;
}

int main() {
    Account a{{}, 100}, b{{}, 100};
    std::thread t1(transfer, std::ref(a), std::ref(b), 10);
    std::thread t2(transfer, std::ref(b), std::ref(a), 20);  // opposite order — still safe
    t1.join(); t2.join();
    std::cout << "a=" << a.balance << " b=" << b.balance << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex2_scoped.cpp -o ex2 && ./ex2
```

Expected output (deterministic total is conserved: a: 100−10+20=110, b: 100+10−20=90):

```text
a=110 b=90
```

### Example 3 — Condition variable: one-shot handshake

```cpp
// ex3_cv_handshake.cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>

int main() {
    std::mutex m;
    std::condition_variable cv;
    bool ready = false;
    int data = 0;

    std::thread producer([&]{
        {
            std::lock_guard<std::mutex> g(m);
            data = 42;
            ready = true;               // set condition under the lock
        }
        cv.notify_one();                // notify (can be after unlock)
    });

    std::thread consumer([&]{
        std::unique_lock<std::mutex> lk(m);
        cv.wait(lk, [&]{ return ready; });   // sleeps until ready==true
        std::cout << "consumer got data = " << data << '\n';
    });

    producer.join();
    consumer.join();
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex3_cv_handshake.cpp -o ex3 && ./ex3
```

Expected output (deterministic — the predicate guarantees the consumer only proceeds once `ready` is true and `data` is set):

```text
consumer got data = 42
```

### Example 4 — `shared_mutex`: many readers, one writer

```cpp
// ex4_shared.cpp
#include <iostream>
#include <thread>
#include <shared_mutex>
#include <vector>

class Config {
    mutable std::shared_mutex sm_;
    int value_ = 0;
public:
    int get() const {                       // readers: shared lock
        std::shared_lock lk(sm_);
        return value_;
    }
    void set(int v) {                        // writer: exclusive lock
        std::unique_lock lk(sm_);
        value_ = v;
    }
};

int main() {
    Config cfg;
    cfg.set(7);
    std::vector<std::thread> readers;
    int sum = 0;
    std::mutex sumM;
    for (int i = 0; i < 4; ++i)
        readers.emplace_back([&]{
            int v = cfg.get();               // concurrent reads allowed
            std::lock_guard<std::mutex> g(sumM);
            sum += v;
        });
    for (auto& t : readers) t.join();
    std::cout << "sum of reads = " << sum << '\n';   // 4 * 7 = 28
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex4_shared.cpp -o ex4 && ./ex4
```

Expected output:

```text
sum of reads = 28
```

### Example 5 — Thread-safe bounded queue (Week-6 milestone)

This is the **centerpiece** producer/consumer structure. It blocks producers when full and consumers when empty, with **no busy-waiting** and **no lost wakeups**, and supports a clean **shutdown**.

```cpp
// ex5_bounded_queue.cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <queue>
#include <optional>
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

    // Returns false if the queue was closed and the push was rejected.
    bool push(T item) {
        std::unique_lock<std::mutex> lk(m_);
        notFull_.wait(lk, [&]{ return q_.size() < cap_ || closed_; });
        if (closed_) return false;
        q_.push(std::move(item));
        lk.unlock();                 // unlock before notify (reduce wakeup contention)
        notEmpty_.notify_one();
        return true;
    }

    // Returns std::nullopt when queue is closed AND drained.
    std::optional<T> pop() {
        std::unique_lock<std::mutex> lk(m_);
        notEmpty_.wait(lk, [&]{ return !q_.empty() || closed_; });
        if (q_.empty()) return std::nullopt;      // closed and empty
        T item = std::move(q_.front());
        q_.pop();
        lk.unlock();
        notFull_.notify_one();
        return item;
    }

    void close() {
        {
            std::lock_guard<std::mutex> g(m_);
            closed_ = true;
        }
        notEmpty_.notify_all();      // wake everyone so they can exit
        notFull_.notify_all();
    }
};

int main() {
    BoundedQueue<int> q(4);
    std::atomic<long long> consumed{0};

    std::vector<std::thread> consumers;
    for (int c = 0; c < 3; ++c)
        consumers.emplace_back([&]{
            while (auto item = q.pop())     // stops when nullopt (closed+empty)
                consumed += *item;
        });

    // one producer pushes 0..999
    std::thread producer([&]{
        for (int i = 0; i < 1000; ++i) q.push(i);
        q.close();                          // signal: no more items
    });

    producer.join();
    for (auto& t : consumers) t.join();

    // sum 0..999 = 999*1000/2 = 499500
    std::cout << "total consumed = " << consumed.load() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex5_bounded_queue.cpp -o ex5 && ./ex5
```

Expected output (deterministic *total* even though which consumer takes which item varies):

```text
total consumed = 499500
```

> **Why two condition variables?** `notFull_` wakes blocked *producers* when space frees up; `notEmpty_` wakes blocked *consumers* when an item arrives. Using one cv for both works but wakes threads that can't proceed (they re-sleep) — two cvs target wakeups precisely. `std::atomic<long long> consumed` (Ch 41) avoids a race on the running total across the three consumers.

### Example 6 — `call_once` for thread-safe lazy init

```cpp
// ex6_callonce.cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <vector>

std::once_flag flag;
int gResource = 0;

void init() {
    gResource = 100;                      // pretend this is expensive
    std::cout << "init ran once\n";
}

int main() {
    std::vector<std::thread> ts;
    for (int i = 0; i < 5; ++i)
        ts.emplace_back([]{
            std::call_once(flag, init);   // only ONE thread runs init()
        });
    for (auto& t : ts) t.join();
    std::cout << "gResource = " << gResource << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex6_callonce.cpp -o ex6 && ./ex6
```

Expected output ("init ran once" appears **exactly once** despite 5 threads racing):

```text
init ran once
gResource = 100
```

---

## 8. Step-by-Step Walkthrough

Let's trace the **consumer side of the bounded queue** (Example 5) when the queue is empty and an item then arrives.

1. Consumer calls `pop()`. It constructs `std::unique_lock lk(m_)` → **locks** `m_`.
2. `notEmpty_.wait(lk, pred)` evaluates `pred = (!q_.empty() || closed_)`. Queue empty, not closed → **false**.
3. Because false, `wait` **atomically unlocks `m_` and puts the consumer to sleep** on `notEmpty_`. Now other threads can lock `m_`.
4. Meanwhile the producer calls `push(item)`: locks `m_`, sees space, `q_.push(item)`, unlocks, then `notEmpty_.notify_one()`.
5. The notification wakes our sleeping consumer. `wait` **re-locks `m_`** and **re-checks the predicate**: now `!q_.empty()` is **true** → `wait` returns, consumer holds `m_`.
6. Consumer does `item = q_.front(); q_.pop();`, unlocks, calls `notFull_.notify_one()` (in case a producer is blocked on full), and returns the item.

**Why no lost wakeup?** The producer sets the state (`q_.push`) **under `m_`**, and the consumer checks the predicate **under `m_`**. If the producer pushed *before* the consumer went to sleep, the consumer's predicate check in step 2 would have been **true** and it never sleeps. If the consumer is already asleep, it released `m_` inside `wait`, so the producer can lock, push, and notify — and the notify reaches the sleeping consumer. There's no window where the consumer has "decided the queue is empty" but hasn't yet released the lock — that decision and the sleep are atomic inside `wait`.

**Why no spurious-wakeup bug?** If the OS wakes the consumer with no notify, step 5's predicate re-check sees the queue still empty → `wait` sleeps again. No harm.

**Shutdown trace:** `close()` sets `closed_ = true` under the lock and calls `notEmpty_.notify_all()`. Sleeping consumers wake, re-check predicate `(!q_.empty() || closed_)` → true (closed). If the queue is empty, `pop()` returns `std::nullopt`, the consumer's `while(auto item = q.pop())` loop ends, and the thread exits cleanly.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (pre-C++11) | Modern (C++11 → C++20) |
|--------|--------------------|--------------------------|
| Mutex | `pthread_mutex_t` + manual init/destroy | `std::mutex` (RAII lifetime) |
| Locking | `pthread_mutex_lock/unlock` by hand | `std::lock_guard` / `scoped_lock` / `unique_lock` (RAII) |
| Multi-lock deadlock avoidance | Manual ordering discipline | `std::scoped_lock` (C++17) / `std::lock` (C++11) |
| Reader/writer lock | `pthread_rwlock_t` | `std::shared_mutex` (C++17), `shared_timed_mutex` (C++14) |
| Condition variable | `pthread_cond_t` + manual mutex pairing | `std::condition_variable` + `unique_lock` + predicate |
| One-time init | Hand-rolled double-checked locking (often buggy) | `std::call_once` / thread-safe function-local `static` |
| Timed lock | Platform-specific | `std::timed_mutex::try_lock_for` |
| Latches/barriers | Roll your own with cv | `std::latch`, `std::barrier` (C++20); `std::counting_semaphore` (C++20) |

Legacy note: pre-C++11 "double-checked locking" for singletons was famously broken without the right memory barriers. Modern C++ makes function-local `static` initialization thread-safe by the standard (the "magic statics" rule), so `static T& instance() { static T t; return t; }` is the correct, lock-free-on-fast-path singleton.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C (pthreads) | Java | Rust | Python |
|--------|-----|--------------|------|------|--------|
| Mutex | `std::mutex` + RAII guards | `pthread_mutex_t` | `synchronized` block / `ReentrantLock` | `std::sync::Mutex<T>` (guards the **data**) | `threading.Lock` |
| RAII unlock | Yes (`lock_guard`, guaranteed) | No (manual) | Yes (`synchronized` scope) / `try-finally` | Yes (guard drops → unlock) | `with lock:` context manager |
| Data + lock coupling | By convention | By convention | By convention | **Enforced**: `Mutex<T>` owns the data | By convention |
| Reader/writer | `std::shared_mutex` | `pthread_rwlock_t` | `ReentrantReadWriteLock` | `RwLock<T>` | no stdlib rwlock (3rd-party) |
| Condition variable | `std::condition_variable` | `pthread_cond_t` | `Object.wait/notify`, `Condition` | `Condvar` | `threading.Condition` |
| Reentrant by default | No (`std::mutex`); yes with `recursive_mutex` | No (default) | **Yes** (`synchronized`/`ReentrantLock`) | No | `threading.RLock` for reentrant |
| Race-freedom guarantee | Programmer's job (UB otherwise) | Programmer's job | Programmer's job (JMM) | **Compiler-enforced** | GIL serializes bytecode |

**Big picture:** Rust's `Mutex<T>` *wraps the data*, so you literally cannot access the data without locking — the coupling this chapter urges by convention is enforced by the type system. Java's `synchronized` is reentrant and tied to every object's monitor. Python has locks but the GIL means locks mostly matter for logical invariants, not low-level races. C++ gives you the primitives and trusts you to pair mutex-with-data and to avoid UB.

---

## 11. Compiler Behavior & Memory Implications

- **What `lock()`/`unlock()` compile to.** On Linux, `std::mutex` typically wraps a **futex** (fast userspace mutex): the *uncontended* path is a couple of atomic instructions in user space (no syscall); only when a thread must **block** does it enter the kernel. This is why an uncontended lock is cheap (~tens of nanoseconds) but a contended one (with a syscall + context switch) can cost microseconds.
- **`sizeof`.** `std::mutex` is small (e.g., 40 bytes on glibc, wrapping a `pthread_mutex_t`). `std::condition_variable` similarly wraps `pthread_cond_t`. These are **not movable/copyable** — their addresses matter to the OS, so you store them as members, never pass by value.
- **Memory ordering (link to Ch 41).** `unlock()` has **release** semantics and `lock()` has **acquire** semantics. This is *why* "everything you wrote before unlocking is visible to whoever locks next." A mutex therefore doesn't just serialize — it **publishes** memory changes across threads. That guarantee is what lets the bounded queue safely hand a fully-constructed object from producer to consumer.
- **RAII wrappers are zero-cost abstractions.** `lock_guard` compiles down to the same `lock`/`unlock` calls you'd write by hand; the safety is free. `unique_lock` adds a bool (owns-lock flag) → marginally larger and does a runtime check in its destructor.
- **`shared_mutex`** is heavier: it tracks reader counts and writer state, often with its own internal mutex/condition, so each shared lock/unlock is more than a plain mutex's.

---

## 12. Performance Considerations

- **Keep critical sections short.** The lock serializes threads; the longer you hold it, the more they wait. Do expensive/independent work (allocation, I/O, computation) **outside** the lock; hold the lock only to touch shared state.
- **Lock granularity.** *Coarse* locking (one big lock for everything) is simple but scales poorly (everyone contends). *Fine-grained* locking (a lock per bucket/shard) scales better but risks deadlock and complexity. Choose based on measured contention.
- **Uncontended vs contended.** An uncontended `std::mutex` is cheap (futex fast path). Heavy contention → syscalls, context switches, and cache-line bouncing on the lock word → throughput collapses. Measure contention (e.g., `perf lock`, Thread Sanitizer, or timing).
- **`shared_mutex` only wins with read-heavy, non-trivial critical sections.** For tiny reads, its bookkeeping overhead can make it *slower* than a plain mutex or an atomic. Benchmark.
- **`notify_one` vs `notify_all`.** `notify_all` can cause a **thundering herd**: many threads wake, all grab for the one lock, all but one re-sleep — wasted context switches. Prefer `notify_one` when a single waiter suffices.
- **Notify outside the lock** (usually). Calling `notify_one` *after* unlocking avoids immediately waking a thread that then blocks on the lock you still hold. (There are subtle cases where notifying under the lock is needed; for the standard producer/consumer, notify-after-unlock is the common optimization.)
- **Avoid locks entirely where possible.** Per-thread data (`thread_local`), immutable shared data (no lock needed), or `std::atomic` for single scalars often beat mutexes.

---

## 13. Common Mistakes

- **Accessing shared data without the lock** ("I'll just read it quickly") → data race / UB. *Fix:* every access to guarded data holds the mutex.
- **Calling `mutex.lock()`/`unlock()` manually** and missing an `unlock()` on an early return or exception → deadlock. *Fix:* always use RAII guards.
- **Using `if` instead of `while`/predicate with `cv.wait`** → spurious/lost wakeup bugs. *Fix:* `cv.wait(lk, pred)` (predicate form).
- **Modifying the condition without holding the mutex** before notifying → lost wakeup / race on the flag. *Fix:* set the shared state under the same mutex.
- **Locking mutexes in inconsistent order** across functions → deadlock. *Fix:* consistent global order or `std::scoped_lock`.
- **Holding a lock during slow work** (I/O, `notify` of a dependent, callbacks) → contention, or deadlock if the callback locks again. *Fix:* shrink the critical section; copy out, unlock, then work.
- **Re-locking a non-recursive `std::mutex`** on the same thread → UB/deadlock. *Fix:* restructure, or (rarely) `recursive_mutex`.
- **Using `lock_guard` with a condition variable** → won't compile / can't wait properly. *Fix:* `unique_lock` for cv waits.
- **Forgetting `notify`** after changing the condition → waiters sleep forever. *Fix:* notify whenever you change a condition someone waits on.
- **Copying/moving a mutex or a locked guard incorrectly** → they're non-copyable; a moved-from `unique_lock` no longer owns the lock. *Fix:* store mutexes as stable members; understand `unique_lock` move semantics.
- **Deadlock via `notify` under a held lock cascading into another lock** — keep notify simple.

---

## 14. Best Practices & Coding Standards

- **Encapsulate the mutex with the data it protects** (private members of a class); expose only thread-safe methods. This makes "always lock before access" enforceable in one place. *(Core Guidelines CP.20, CP.21.)*
- **Prefer `std::scoped_lock` as the default guard** (C++17); use `unique_lock` only when you need flexibility (condvars, deferred/timed locking). Never bare `lock()`/`unlock()`. *(CP.20: "use RAII, never plain `lock()`/`unlock()`".)*
- **Lock multiple mutexes with a single `std::scoped_lock`** (or `std::lock`) to avoid deadlock. *(CP.21.)*
- **Always wait on a condition variable with a predicate.** *(CP.42.)*
- **Modify the shared condition under the same mutex; notify after unlocking.**
- **Keep critical sections minimal;** never do I/O or call unknown/user code while holding a lock. *(CP.22, CP.23.)*
- **Name and document each mutex with the invariant/data it guards.**
- **Prefer higher-level tools** where they fit: `std::atomic` for a single counter, `std::latch`/`std::barrier`/`std::counting_semaphore` (C++20) for coordination, or a well-tested concurrent queue.
- **Test with Thread Sanitizer** (`-fsanitize=thread`) in CI to catch races and lock-order violations.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"What is a data race, and what does the C++ standard say happens?"* — the four conditions + **undefined behavior**.
- *"How do you make `++counter` thread-safe?"* — mutex or `std::atomic`; discuss trade-offs.
- *"Why use `lock_guard`/`scoped_lock` instead of `lock()`/`unlock()`?"* — RAII, exception safety, can't forget to unlock.
- *"Explain condition variables. Why the mutex? Why the predicate? What are spurious/lost wakeups?"* — the canonical pattern; this is a very common deep-dive.
- *"`notify_one` vs `notify_all`?"* — correctness vs thundering herd.
- *"Implement a thread-safe queue / producer-consumer."* — the Week-6 milestone; expect follow-ups on shutdown, bounding, and lost wakeups.
- *"Two mutexes deadlock — how do you fix it?"* — ordering or `scoped_lock`.
- *"When would you use `shared_mutex`?"* — read-heavy; discuss overhead.

**Real industry usage:**

- **Databases / storage engines:** fine-grained locking (page/row/bucket locks), reader-writer locks for indexes, condition variables for buffer-pool and log flushing.
- **Servers:** work queues (producer/consumer) feeding thread pools; condition variables to park idle workers.
- **Caches / config:** `shared_mutex` for read-mostly config; `call_once`/magic statics for lazy init.
- **UI/event loops:** a mutex-guarded queue hands events from worker threads to the main thread.
- **HFT / low-latency:** often *avoid* mutexes on the hot path (lock-free or per-thread data) precisely because of the syscall/contention costs discussed above.

---

## 16. FAQs

**Q: Does a mutex protect code or data?**
A: Conceptually **data**. It's a convention you enforce: pick a mutex for each shared datum and always hold it when touching that datum. `std::mutex` doesn't "know" what it guards.

**Q: Why must `cv.wait` take a `unique_lock`, not a `lock_guard`?**
A: Because `wait` must **unlock the mutex while sleeping and re-lock on waking**. `unique_lock` supports that; `lock_guard` can't be unlocked mid-scope.

**Q: What's a spurious wakeup?**
A: The OS may wake a `cv` waiter with no matching `notify`. The predicate loop makes it harmless (re-check, go back to sleep).

**Q: What's a lost wakeup?**
A: A `notify` that happens between a waiter checking the condition and actually sleeping — missed because no one was asleep yet. Prevented by setting the condition under the same mutex the waiter uses, plus the predicate form.

**Q: `notify_one` or `notify_all`?**
A: `notify_one` when any single, interchangeable waiter can proceed (typical queue). `notify_all` when multiple waiters or different predicates may now be satisfiable, or on shutdown. `notify_all` risks a thundering herd.

**Q: Is `std::mutex` recursive?**
A: No — re-locking on the same thread is UB. Use `std::recursive_mutex` if you truly need reentrancy (usually a design smell).

**Q: Should I notify while holding the lock or after unlocking?**
A: Usually **after** unlocking, to avoid waking a thread that then immediately blocks on the lock you still hold. Set the condition under the lock; notify after.

**Q: How do I make a thread-safe singleton?**
A: Prefer a function-local `static` (thread-safe initialization since C++11 — "magic statics"), or `std::call_once`. Avoid hand-rolled double-checked locking.

**Q: `scoped_lock` vs `lock_guard`?**
A: `scoped_lock` (C++17) is a superset: it can lock **multiple** mutexes deadlock-free and is a fine default even for one mutex. `lock_guard` locks exactly one.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Compile with `-std=c++20 -Wall -Wextra -Wpedantic -pthread`.

### 17.1 Multiple Choice (20)

1. A data race in C++ is:
   A) Always a crash B) Undefined behavior C) A compiler error D) Harmless
2. A mutex primarily provides:
   A) Parallel speedup B) Mutual exclusion C) Memory allocation D) Thread creation
3. Which unlocks automatically on scope exit and can't be relocked?
   A) `lock_guard` B) `unique_lock` C) raw `lock()` D) `shared_mutex`
4. Which is required to `wait` on a `std::condition_variable`?
   A) `lock_guard` B) `unique_lock` C) `scoped_lock` D) no lock
5. `cv.wait(lk, pred)` protects against:
   A) Deadlock only B) Spurious and lost wakeups C) Data races only D) Nothing
6. To lock two mutexes without deadlock, use:
   A) Two `lock_guard`s in any order B) `std::scoped_lock(m1,m2)` C) `recursive_mutex` D) `try_lock` spin
7. `std::shared_lock` on a `shared_mutex` gives:
   A) Exclusive access B) Shared (read) access C) No access D) Recursive access
8. Re-locking a plain `std::mutex` on the same thread is:
   A) Fine B) Reentrant C) Undefined behavior D) A compile error
9. `std::call_once` guarantees the callable runs:
   A) Once per thread B) Exactly once across threads C) Never D) On every call
10. `notify_all` vs `notify_one`: `notify_all` risks:
    A) Lost wakeup B) Thundering herd C) Deadlock always D) Data race
11. `unlock()` on a mutex has which memory-ordering semantics (Ch 41)?
    A) Acquire B) Release C) Relaxed D) None
12. You should modify the shared condition (for a cv) while:
    A) Holding no lock B) Holding the associated mutex C) In the destructor D) Detached
13. `std::recursive_mutex` is appropriate when:
    A) Many readers B) Same thread must lock it multiple times C) Timeouts needed D) Never
14. Which minimizes contention?
    A) Long critical sections B) Short critical sections C) Locking during I/O D) One global lock for all data
15. A `unique_lock` constructed with `std::defer_lock`:
    A) Locks immediately B) Doesn't lock until you call `lock()` C) Can't be locked D) Is recursive
16. Function-local `static` initialization in C++11+ is:
    A) Not thread-safe B) Thread-safe ("magic statics") C) Deprecated D) UB
17. `try_lock_for` belongs to:
    A) `std::mutex` B) `std::timed_mutex` C) `lock_guard` D) `condition_variable`
18. Notifying a cv after unlocking the mutex:
    A) Is always wrong B) Avoids waking a thread that then blocks on the lock C) Causes lost wakeups D) Is impossible
19. `condition_variable_any` differs from `condition_variable` by:
    A) Being faster B) Working with any lockable type C) Not needing a predicate D) Not needing a mutex
20. The best default guard in modern C++ for one mutex is:
    A) raw `lock()` B) `scoped_lock`/`lock_guard` C) `shared_lock` D) `recursive_mutex`

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <thread>
#include <mutex>
int main(){
    int c=0; std::mutex m;
    auto f=[&]{ for(int i=0;i<1000;++i){ std::lock_guard<std::mutex> g(m); ++c; } };
    std::thread a(f),b(f); a.join(); b.join();
    std::cout << c;
}
```
2. Same as #1 but the `std::lock_guard` line is removed. What can you say about the output?
3.
```cpp
#include <iostream>
#include <mutex>
#include <condition_variable>
#include <thread>
int main(){
    std::mutex m; std::condition_variable cv; bool r=false;
    std::thread t([&]{ std::unique_lock lk(m); cv.wait(lk,[&]{return r;}); std::cout<<"go"; });
    { std::lock_guard g(m); r=true; } cv.notify_one();
    t.join();
}
```
4.
```cpp
#include <iostream>
#include <mutex>
int main(){
    std::mutex m; m.lock(); 
    bool ok = m.try_lock();      // same thread tries again
    std::cout << ok;             // careful: what is this? 
}
```
5.
```cpp
#include <iostream>
#include <thread>
#include <mutex>
std::once_flag f;
int main(){
    auto g=[]{ std::call_once(f,[]{ std::cout<<"init "; }); std::cout<<"x"; };
    std::thread a(g),b(g); a.join(); b.join();
}
```
6.
```cpp
#include <iostream>
#include <shared_mutex>
#include <thread>
#include <vector>
int main(){
    std::shared_mutex sm; int v=5; int total=0; std::mutex tm;
    std::vector<std::thread> ts;
    for(int i=0;i<3;++i) ts.emplace_back([&]{
        std::shared_lock lk(sm); int x=v;
        std::lock_guard g(tm); total+=x;
    });
    for(auto&t:ts) t.join();
    std::cout<<total;
}
```
7.
```cpp
#include <iostream>
#include <mutex>
int main(){
    std::recursive_mutex rm;
    rm.lock(); rm.lock();
    std::cout<<"locked twice ";
    rm.unlock(); rm.unlock();
    std::cout<<"ok";
}
```
8.
```cpp
#include <iostream>
#include <mutex>
#include <condition_variable>
#include <thread>
int main(){
    std::mutex m; std::condition_variable cv; int n=0;
    std::thread t([&]{ std::unique_lock lk(m); cv.wait(lk,[&]{return n>=3;}); std::cout<<n; });
    for(int i=0;i<3;++i){ { std::lock_guard g(m); ++n; } cv.notify_one(); }
    t.join();
}
```
9.
```cpp
#include <iostream>
#include <mutex>
int main(){
    std::mutex m;
    { std::lock_guard g(m); std::cout<<"A"; }
    { std::lock_guard g(m); std::cout<<"B"; }
}
```
10.
```cpp
#include <iostream>
#include <thread>
#include <mutex>
int main(){
    std::mutex m1,m2;
    std::thread t1([&]{ std::scoped_lock lk(m1,m2); std::cout<<"1"; });
    std::thread t2([&]{ std::scoped_lock lk(m2,m1); std::cout<<"2"; });
    t1.join(); t2.join();
}
```

### 17.3 Debugging (10)

1. A worker does `m.lock(); if(x) return; process(); m.unlock();`. Sometimes the program deadlocks. Why? Fix.
2. `cv.wait(lk);` (no predicate) — the thread sometimes proceeds when it shouldn't. Fix.
3. Producer sets `ready=true;` (no lock) then `cv.notify_one();`. Consumer sometimes sleeps forever. Why? Fix.
4. Two functions lock `a` then `b`, and `b` then `a` respectively; program hangs. Diagnose and fix.
5. A cv waiter uses `std::lock_guard` and calls `cv.wait(guard,...)` — won't compile. Fix.
6. A read-mostly structure uses a plain `std::mutex` and scales terribly with 32 reader threads. Improve it.
7. `std::mutex m; ... std::mutex m2 = m;` — compile error. Why, and what's the correct pattern?
8. Consumer loop: `while(q.empty()) {} pop();` (no cv) burns 100% CPU. Fix.
9. A function holds a lock and calls a user callback that also tries to lock the same mutex → deadlock. Two fixes.
10. `notify_one()` is called but no thread is waiting yet; later a thread waits and never wakes. Why is this a lost wakeup and how does the predicate fix it?

### 17.4 Coding (10)

1. Make a shared `long long` counter incremented by 8 threads 100k times each, using a mutex; print the total.
2. Rewrite #1 using `std::atomic<long long>` (peek ahead to Ch 41) and note which is simpler/faster.
3. Implement a thread-safe `Stack<T>` with `push`, and `pop` returning `std::optional<T>` (empty → nullopt).
4. Implement `transfer(Account&, Account&, int)` that never deadlocks, using `std::scoped_lock`.
5. Write a one-shot handshake: thread B waits until thread A signals `ready`, using a cv + predicate.
6. Implement a `Semaphore` class with `acquire()`/`release()` using a mutex + condition_variable (then note C++20's `std::counting_semaphore`).
7. Implement thread-safe lazy initialization of a global with `std::call_once`.
8. Implement a reader/writer-protected `Registry` (map) using `std::shared_mutex`: `find` uses shared lock, `insert` uses unique lock.
9. Build the bounded queue from Example 5 and drive it with 2 producers + 4 consumers; verify the total.
10. Add a `try_push`/`try_pop` (non-blocking) pair to a queue using `try_lock`.

### 17.5 Advanced Coding (5)

1. Implement a **fixed-size thread pool**: N worker threads pull `std::function<void()>` tasks from an internal bounded (or unbounded) blocking queue; `submit(task)` enqueues; destructor closes the queue and joins. (This composes Example 5 + Ch 38.)
2. Implement a **read-write lock preferring writers** on top of `std::mutex` + two condition variables (avoid writer starvation) and explain the fairness policy.
3. Implement `std::latch`-like `Latch(n)` with `count_down()` and `wait()` using mutex + cv; then compare with C++20 `std::latch`.
4. Implement a **bounded blocking queue with timeouts**: `push_for(item, dur)` and `pop_for(dur)` returning success/optional, using `wait_for`.
5. Demonstrate a deadlock with two threads and two mutexes (locking in opposite order), then fix it two ways: (a) consistent ordering, (b) `std::scoped_lock`. Show both compile & the fixed one completes.

### 17.6 Scenario-Based & Company Questions

1. **(Amazon/Meta-style)** "Implement a producer/consumer queue, then build a thread pool on top. Handle shutdown and avoid lost wakeups." *Expected: Example 5 + Advanced #1; discuss predicate, two cvs, close().*
2. **(Google-style)** "Explain exactly why we re-check the predicate in a loop when waiting on a condition variable." *Expected: spurious + lost wakeups; check-then-sleep atomicity under the mutex.*
3. **(Bloomberg/HFT-style)** "Our config is read millions of times/sec and written once a minute. What synchronization?" *Expected: `shared_mutex` (or atomic pointer swap / RCU-like); discuss overhead; maybe a `shared_ptr` snapshot.*
4. **(Systems-style)** "A service deadlocks intermittently under load; two locks are involved. How do you find and fix it?" *Expected: consistent lock ordering or `scoped_lock`; use TSan/lock-order tooling; shrink critical sections.*
5. **(Design-style)** "Why do we couple a mutex with the data it guards inside a class rather than exposing both?" *Expected: enforce the "always lock before access" invariant in one place; prevents callers from touching data unlocked.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑A, 4‑B, 5‑B, 6‑B, 7‑B, 8‑C, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. **`2000`** — mutex makes each `++c` atomic; deterministic.
2. **Nondeterministic and UB** — a data race on `c`; typically prints a value < 2000 that varies run-to-run; the standard grants no guarantee.
3. **`go`** — predicate + notify under the correct pattern; deterministic.
4. **Undefined behavior** — `try_lock` on a `std::mutex` already held **by the same thread** is UB (not guaranteed to return false). Do not rely on this; the "answer" is *don't do it*. (A `recursive_mutex` would allow re-locking.)
5. Prints `init ` **once**, then `x` twice — e.g. `init xx` (the two `x`s may be in either order/interleave). `init ` appears exactly once.
6. **`15`** — three readers each read `v==5` under a shared lock, summed under `tm`: 5+5+5.
7. **`locked twice ok`** — `recursive_mutex` allows the same thread to lock twice, unlock twice.
8. **`3`** — waiter proceeds once `n>=3`. (Intermediate notifies wake it, predicate false until n==3.)
9. **`AB`** — sequential locking in `main`; deterministic.
10. Prints `1` and `2` in some order (e.g. `12` or `21`); **no deadlock** because `scoped_lock` orders the two mutexes internally regardless of argument order.

**Debugging:**
1. The early `return` when `x` is true **skips `m.unlock()`** → mutex stays locked → later lockers deadlock. *Fix:* use `std::lock_guard`/`scoped_lock` so unlock is automatic on every path.
2. No predicate → spurious wakeup makes it proceed with the condition false. *Fix:* `cv.wait(lk, [&]{ return cond; });`.
3. `ready` is set **without the mutex**, so a lost wakeup is possible (set+notify can slip between the consumer's check and sleep), and there's a race on `ready` itself. *Fix:* set `ready` under the same mutex; keep the predicate.
4. Classic two-lock deadlock from opposite ordering. *Fix:* lock in one consistent order everywhere, or `std::scoped_lock(a,b)` in both.
5. `cv.wait` needs a `unique_lock`. *Fix:* `std::unique_lock lk(m); cv.wait(lk, pred);`.
6. Plain mutex serializes readers. *Fix:* `std::shared_mutex` with `shared_lock` for readers, `unique_lock` for writers (assuming reads dominate and are non-trivial).
7. `std::mutex` is **non-copyable** (and non-movable). *Fix:* store one mutex as a stable member; never copy it; pass by reference.
8. Busy-wait spin. *Fix:* condition variable — `cv.wait(lk, [&]{ return !q.empty() || closed; });`.
9. Re-entrant deadlock. *Fixes:* (a) release the lock before invoking the callback (copy needed data out first); or (b) document that callbacks must not re-enter, and/or use a `recursive_mutex` if reentrancy is truly required.
10. `notify_one` only wakes threads **currently waiting**; with none waiting, the signal is lost. When a thread later waits *without* re-checking state, it sleeps forever. The predicate form checks the shared state (set under the mutex) **before** sleeping, so it never sleeps if the condition already holds.

**Coding (reference solutions):**

1.
```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <vector>
int main(){
    long long c=0; std::mutex m;
    std::vector<std::thread> ts;
    for(int t=0;t<8;++t) ts.emplace_back([&]{
        for(int i=0;i<100000;++i){ std::lock_guard<std::mutex> g(m); ++c; }
    });
    for(auto& t:ts) t.join();
    std::cout << c << '\n';           // 800000
}
```
2.
```cpp
#include <iostream>
#include <thread>
#include <atomic>
#include <vector>
int main(){
    std::atomic<long long> c{0};
    std::vector<std::thread> ts;
    for(int t=0;t<8;++t) ts.emplace_back([&]{
        for(int i=0;i<100000;++i) c.fetch_add(1, std::memory_order_relaxed);
    });
    for(auto& t:ts) t.join();
    std::cout << c.load() << '\n';    // 800000, no mutex, usually faster for a single counter
}
```
3.
```cpp
#include <mutex>
#include <optional>
#include <stack>
template<class T>
class Stack {
    std::mutex m_; std::stack<T> s_;
public:
    void push(T v){ std::lock_guard<std::mutex> g(m_); s_.push(std::move(v)); }
    std::optional<T> pop(){
        std::lock_guard<std::mutex> g(m_);
        if(s_.empty()) return std::nullopt;
        T v=std::move(s_.top()); s_.pop(); return v;
    }
};
```
4.
```cpp
struct Account { std::mutex m; int balance; };
void transfer(Account& a, Account& b, int amt){
    std::scoped_lock lk(a.m, b.m);
    a.balance -= amt; b.balance += amt;
}
```
5.
```cpp
std::mutex m; std::condition_variable cv; bool ready=false;
// B:
{ std::unique_lock lk(m); cv.wait(lk,[&]{return ready;}); /* proceed */ }
// A:
{ std::lock_guard g(m); ready=true; } cv.notify_one();
```
6.
```cpp
#include <mutex>
#include <condition_variable>
class Semaphore {
    std::mutex m_; std::condition_variable cv_; int count_;
public:
    explicit Semaphore(int n): count_(n) {}
    void acquire(){ std::unique_lock lk(m_); cv_.wait(lk,[&]{return count_>0;}); --count_; }
    void release(){ { std::lock_guard g(m_); ++count_; } cv_.notify_one(); }
};
// C++20: std::counting_semaphore<Max> s{n}; s.acquire(); s.release();
```
7.
```cpp
#include <mutex>
std::once_flag f; int* g=nullptr;
int& get(){ std::call_once(f,[]{ g=new int(42); }); return *g; }
```
8.
```cpp
#include <shared_mutex>
#include <unordered_map>
#include <optional>
#include <string>
class Registry {
    mutable std::shared_mutex sm_; std::unordered_map<std::string,int> map_;
public:
    std::optional<int> find(const std::string& k) const {
        std::shared_lock lk(sm_);
        auto it=map_.find(k);
        return it==map_.end()? std::nullopt : std::optional<int>(it->second);
    }
    void insert(const std::string& k,int v){
        std::unique_lock lk(sm_); map_[k]=v;
    }
};
```
9. Use Example 5's `BoundedQueue<int>` with 2 producers each pushing a range and 4 consumers; after joins the summed total equals the sum of all pushed values. (Producers must coordinate the `close()` — e.g., close only after *both* producers finish; use a `std::latch`/counter or join producers first, then `close()`.)
10.
```cpp
// add to a mutex-guarded queue:
bool try_push(T v){
    std::unique_lock<std::mutex> lk(m_, std::try_to_lock);
    if(!lk.owns_lock()) return false;
    q_.push(std::move(v)); return true;
}
std::optional<T> try_pop(){
    std::unique_lock<std::mutex> lk(m_, std::try_to_lock);
    if(!lk.owns_lock() || q_.empty()) return std::nullopt;
    T v=std::move(q_.front()); q_.pop(); return v;
}
```

**Advanced (reference solutions / sketches):**

1. **Thread pool** (composes with the milestone build; a fuller version appears in Ch 42):
```cpp
#include <thread>
#include <vector>
#include <queue>
#include <mutex>
#include <condition_variable>
#include <functional>
class ThreadPool {
    std::vector<std::thread> workers_;
    std::queue<std::function<void()>> tasks_;
    std::mutex m_; std::condition_variable cv_;
    bool stop_ = false;
public:
    explicit ThreadPool(unsigned n){
        for(unsigned i=0;i<n;++i) workers_.emplace_back([this]{
            for(;;){
                std::function<void()> job;
                {
                    std::unique_lock<std::mutex> lk(m_);
                    cv_.wait(lk, [this]{ return stop_ || !tasks_.empty(); });
                    if(stop_ && tasks_.empty()) return;
                    job = std::move(tasks_.front()); tasks_.pop();
                }
                job();                       // run OUTSIDE the lock
            }
        });
    }
    void submit(std::function<void()> f){
        { std::lock_guard<std::mutex> g(m_); tasks_.push(std::move(f)); }
        cv_.notify_one();
    }
    ~ThreadPool(){
        { std::lock_guard<std::mutex> g(m_); stop_=true; }
        cv_.notify_all();
        for(auto& w: workers_) w.join();
    }
};
```
2. **Writer-preferring RW lock:** keep counters `readers_`, `waitingWriters_`, and a `writerActive_` bool; readers wait while `writerActive_ || waitingWriters_>0` (so queued writers get priority); writers wait while `readers_>0 || writerActive_`. Use two condition variables (`readerCv_`, `writerCv_`) and notify appropriately on release. This prevents writer starvation at the cost of possible reader starvation — a fairness policy choice.
3. **Latch:**
```cpp
class Latch {
    std::mutex m_; std::condition_variable cv_; int n_;
public:
    explicit Latch(int n): n_(n) {}
    void count_down(){ { std::lock_guard g(m_); if(n_>0)--n_; } cv_.notify_all(); }
    void wait(){ std::unique_lock lk(m_); cv_.wait(lk,[&]{return n_==0;}); }
};
// C++20: std::latch l(n); l.count_down(); l.wait();  — single-use, standard, tested.
```
4. **Timeout queue:** replace `wait(lk,pred)` with `wait_for(lk, dur, pred)`; if it returns `false` (timeout), report failure/`nullopt`.
```cpp
bool push_for(T v, std::chrono::milliseconds d){
    std::unique_lock<std::mutex> lk(m_);
    if(!notFull_.wait_for(lk, d, [&]{ return q_.size()<cap_ || closed_; })) return false;
    if(closed_) return false;
    q_.push(std::move(v)); lk.unlock(); notEmpty_.notify_one(); return true;
}
```
5. **Deadlock demo + fixes:**
```cpp
// DEADLOCK (do not ship): t1 locks a then b; t2 locks b then a.
// FIX (a): both lock a then b (consistent order).
// FIX (b): both use std::scoped_lock lk(a,b);  // order-independent, deadlock-free
```
Only the fixed versions reliably complete.

**Scenario answers:** 1 — Build Example 5 then Advanced #1; discuss predicate loops, two cvs, `close()` for graceful shutdown, and joining producers before closing. 2 — Predicate handles spurious wakeups (re-check) and lost wakeups (state set + checked under the same mutex makes check-then-sleep atomic vs set-then-notify). 3 — `shared_mutex` (readers use shared lock) or an atomic `shared_ptr<const Config>` snapshot swapped on write (readers never block); measure overhead. 4 — Enforce a global lock order or use `scoped_lock`; find it with Thread Sanitizer / lock-order analyzers; shrink critical sections. 5 — Coupling puts the "must hold the lock" invariant in one enforceable place so callers can't access data unlocked (the convention this chapter relies on, which Rust enforces in the type system).

---

## 18. Memory Tricks

- **"Mutex = one bathroom key."** One holder at a time; return it when you leave.
- **"RAII guard = the key returns itself"** — even if you trip (exception).
- **"A mutex guards DATA, not CODE."** Pick a mutex per datum.
- **"Wait needs a Wardrobe you can open and close"** → `unique_lock` (not `lock_guard`) for `cv.wait`.
- **"Always Wait in a While"** (predicate loop) — beats **s**purious/**l**ost wakeups. Mnemonic: *"`if` is a lie; `while` is wise."*
- **"Set under the lock, notify after."**
- **"one → one, all → all"**: `notify_one` for one interchangeable waiter; `notify_all` on shutdown / multiple predicates.
- **"scoped_lock for two"** — multi-mutex without deadlock.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Shared mutable state plus concurrent access with at least one writer, unsynchronized, is a **data race** — **undefined behavior** in C++. A **mutex** enforces **mutual exclusion** so a **critical section** runs in one thread at a time. Never call `lock()`/`unlock()` by hand; wrap them in RAII: `std::scoped_lock` (great default, locks one *or many* mutexes deadlock-free), `std::lock_guard` (single mutex, minimal), or `std::unique_lock` (flexible, needed for condition variables and deferred/timed locking). Read-mostly data can use `std::shared_mutex` (many readers via `shared_lock`, one writer via `unique_lock`), and one-time init uses `std::call_once` (or thread-safe function-local statics). To **wait for a condition** without busy-waiting, use a **condition variable** with the canonical pattern: hold a `unique_lock`, wait with a **predicate** (`cv.wait(lk, pred)`), set the shared condition **under the same mutex**, and **notify**. The predicate loop defeats both **spurious** and **lost** wakeups. Choose `notify_one` for a single interchangeable waiter and `notify_all` when several waiters or predicates may now proceed (beware the thundering herd). Keep critical sections short, couple each mutex with the data it guards, lock multiple mutexes atomically to avoid deadlock, and test with Thread Sanitizer. The **thread-safe bounded queue** ties it all together and is the Week-6 milestone.

**Pointer-based recap:**
- → **Data race** = same location, ≥1 write, unsynchronized, non-atomic → **UB**.
- → **Mutex** = mutual exclusion for a **critical section**; guards **data**, not code.
- → **RAII guards**: `scoped_lock` (default, multi-mutex, deadlock-free) · `lock_guard` (single) · `unique_lock` (flexible, for cv/timed/deferred). Never bare `lock()`/`unlock()`.
- → `unlock` = **release**, `lock` = **acquire** → a mutex **publishes** memory changes (Ch 41).
- → **`shared_mutex`**: `shared_lock` (readers, concurrent) vs `unique_lock` (writer, exclusive). Overhead — use for read-heavy.
- → **`call_once`/magic statics** for thread-safe one-time init.
- → **Condition variable**: `unique_lock` + **predicate** `cv.wait(lk,pred)`; set condition **under the mutex**; **notify** after unlock.
- → Predicate loop kills **spurious** (re-check) and **lost** (atomic check-then-sleep) wakeups.
- → `notify_one` (one interchangeable waiter) vs `notify_all` (multiple/shutdown; thundering-herd risk).
- → **Deadlock**: lock multiple mutexes in consistent order or via `scoped_lock`.
- → Keep critical sections short; no I/O/callbacks under a lock; encapsulate mutex+data.
- → **Bounded queue** (two cvs + close) = the milestone; feeds a **thread pool**.

---

## 20. Revision Notes + Cheat Sheet

```text
┌───────────────── MUTEX / LOCKS / CONDVAR CHEAT SHEET ─────────────────┐
│ #include <mutex> <shared_mutex> <condition_variable>                   │
│                                                                        │
│ DATA RACE = same loc + ≥1 write + unsynchronized + non-atomic → UB     │
│                                                                        │
│ GUARDS (RAII; never call lock()/unlock() by hand):                     │
│   std::scoped_lock lk(m);        // DEFAULT; also lk(m1,m2) deadlock-free│
│   std::lock_guard  g(m);         // single mutex, minimal              │
│   std::unique_lock lk(m);        // flexible; REQUIRED for cv.wait      │
│                                                                        │
│ SHARED (reader/writer):                                                │
│   std::shared_lock lk(sm);  // many readers                            │
│   std::unique_lock lk(sm);  // one writer                              │
│                                                                        │
│ ONE-TIME INIT: std::call_once(flag, fn);  // or function-local static  │
│                                                                        │
│ CONDITION VARIABLE (the pattern):                                      │
│   std::unique_lock lk(m);                                              │
│   cv.wait(lk, []{ return COND; });     // ALWAYS predicate (while-loop)│
│   // set COND under the mutex, then:                                   │
│   cv.notify_one();  /* or */  cv.notify_all();                         │
│   → predicate defeats SPURIOUS (recheck) + LOST (atomic check+sleep)   │
│   → notify_one = 1 interchangeable waiter; notify_all = many/shutdown  │
│                                                                        │
│ DEADLOCK: consistent lock order, or std::scoped_lock(m1,m2)            │
│ PERF: short critical sections; no I/O under lock; futex fast path      │
│ TEST: -fsanitize=thread                                                │
└────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Data race* = unsynchronized concurrent access w/ a write = **UB**.
- *Why RAII guards* = can't forget to unlock, exception-safe.
- *cv needs* `unique_lock` (must unlock/relock while waiting).
- *Predicate loop* = defeats spurious + lost wakeups.
- *notify_one vs all* = single waiter vs many/shutdown (herd).
- *Two mutexes* = `scoped_lock` or consistent order.
- *Read-mostly* = `shared_mutex`.
- *One-time init* = `call_once` / magic static.

---

*End of Chapter 39. Next: [Chapter 40 — Futures, Promises, `packaged_task` & `async`](ch40-futures-promises-async.md), where results and exceptions flow cleanly between threads without you hand-rolling condition variables.*
