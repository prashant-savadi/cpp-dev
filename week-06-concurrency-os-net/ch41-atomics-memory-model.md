# Chapter 41 — Atomics & the C++ Memory Model

> **Frequency:** ⭐⭐⭐ (Frequently Asked; ⭐⭐⭐⭐ at systems/HFT firms) | **Difficulty:** Hard | **Expected interview time:** 20–35 min | **Importance:** 9/10
>
> **Section:** S9 Concurrency | **Week:** 6 | **Prerequisites:** Ch 38 (threads), Ch 39 (mutex/cv), memory layout (Ch 15), integers/bit basics. This is the deepest chapter of the week — take it slowly.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Why We Need a Memory Model
   - 4.2 Atomicity, Tearing, and `std::atomic`
   - 4.3 The Three Kinds of Reordering
   - 4.4 Sequential Consistency (`seq_cst`)
   - 4.5 The `happens-before` Relation
   - 4.6 Acquire / Release Semantics
   - 4.7 Release / Acquire Message Passing
   - 4.8 `memory_order_relaxed`
   - 4.9 `acq_rel` and Read-Modify-Write
   - 4.10 `memory_order_consume` (and why to avoid it)
   - 4.11 Atomic Operations: load/store/exchange/CAS/fetch_*
   - 4.12 `compare_exchange_weak` vs `strong` (and the ABA problem)
   - 4.13 `atomic_flag`, `is_lock_free`, and `atomic<T>` for structs
   - 4.14 Fences, `volatile` ≠ atomic, and C++20 additions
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

- Explain **why** a memory model is necessary: compilers and CPUs **reorder** memory operations, and multicore caches make writes visible at different times.
- Define **atomicity** and word **tearing**, and use `std::atomic<T>` to make an operation indivisible.
- State the C++ **memory orderings** (`relaxed`, `acquire`, `release`, `acq_rel`, `seq_cst`) and when to use each.
- Define **happens-before**, **synchronizes-with**, and **sequenced-before**, and use them to reason about visibility.
- Implement the **release/acquire message-passing** pattern (the core of lock-free hand-offs, and the reason `mutex.unlock()`/`lock()` publishes data).
- Use atomic operations: `load`, `store`, `exchange`, `fetch_add`, and **compare-and-swap** (`compare_exchange_weak`/`strong`).
- Explain the **ABA problem** and why `compare_exchange_weak` can fail spuriously.
- Distinguish `std::atomic` from `volatile` (they are **not** the same thing).
- Know the C++20 additions: `atomic_ref`, `atomic<shared_ptr>`, `wait`/`notify`, and `atomic<floating>` fetch ops.

---

## 2. Prerequisites

- **Ch 38–39:** threads and mutexes. This chapter explains the ordering guarantees those rely on.
- **Ch 15 (memory layout)** and a mental model of **CPU caches** (a small preview is here; full detail in Ch 43).
- **Integer/bit fundamentals** — atomics are usually on integral/pointer types.
- Comfort with the idea that **the code you write is not the machine code that runs** (Ch 01 optimization) — reordering follows from that.

> **Honesty up front:** the memory model is the single hardest topic in the standard. The good news: **99% of application code should use mutexes or `seq_cst` atomics and never touch relaxed orderings.** This chapter teaches the full model so you can *reason* and *answer interviews*, but the practical advice is "default to `seq_cst`, reach for `acquire/release` only with a concrete pattern, and avoid `relaxed`/`consume` unless you're an expert with benchmarks."

Compile everything with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file && ./file
```

---

## 3. Intuition & Real-World Analogy

### The problem this solves

You'd like to believe that if thread A does `data = 42; ready = true;`, then a thread B that sees `ready == true` will also see `data == 42`. **On modern hardware, without synchronization, this is false.** Two forces conspire:

1. **Reordering.** The compiler and the CPU are allowed to **reorder** independent memory operations for speed. From a *single thread's* point of view the result is identical (this is the "as-if" rule), but *another thread* watching can see the writes in a different order. So B might see `ready == true` **before** it sees `data == 42`.
2. **Caches & store buffers.** Each core has its own caches and a **store buffer**. A write by A may sit in A's store buffer, invisible to B for a while. Different cores can observe different "current" values momentarily.

The **memory model** is the contract that says: *if you use synchronization (mutexes or atomics with the right ordering), here are the visibility and ordering guarantees you can rely on.* Without synchronization, concurrent access with a write is a **data race** = undefined behavior (Ch 39), so the model gives you *no* guarantees at all.

### Analogy: writers, an editor, and distant newspaper offices

Imagine a reporter (thread A) writing two facts on a shared whiteboard: first the *story* (`data`), then a *"story ready"* checkmark (`ready`). A second office (thread B) keeps glancing at a **photocopy** of the whiteboard that updates on its own schedule (the cache).

- The **editor (compiler/CPU) may reorder** the reporter's two writes if it thinks they're independent — the checkmark could appear on the copy *before* the story.
- The **photocopy lags** — office B might see the checkmark but an old, blank story area.

To make it safe, the reporter and office agree on a **protocol**: the reporter writes the story, then "publishes" the checkmark with a **release** stamp meaning *"everything I wrote before this is now official."* Office B, before trusting the checkmark, performs an **acquire** read meaning *"once I see this checkmark, I must also see everything stamped before it."* That release-stamp/acquire-read handshake is exactly `memory_order_release` / `memory_order_acquire`, and it's what makes the story guaranteed-visible once the checkmark is seen.

### Why atomics exist

`std::atomic<T>` provides two things at once:
1. **Atomicity** — operations happen all-or-nothing (no torn half-written values), and read-modify-write (like `++`) is indivisible.
2. **Ordering** — a memory-order tag on each operation controls how surrounding non-atomic memory becomes visible to other threads.

Atomics let you build synchronization (even lock-free data structures) **without a mutex**, and they're the primitive underneath mutexes, `std::future`, and `std::thread::join` themselves.

---

## 4. Complete Explanation (Theory)

### 4.1 Why We Need a Memory Model

Compilers optimize assuming **single-threaded** semantics (the "as-if" rule): they may reorder, combine, or eliminate memory accesses as long as a single thread can't tell. CPUs additionally execute out of order and buffer stores. Before C++11, the language said *nothing* about threads, so multithreaded C++ was technically undefined; people relied on compiler/platform specifics. **C++11 introduced a standard memory model**: a precise set of rules defining when one thread's writes become visible to another, built around **atomics** and the **happens-before** relation. This made portable, well-defined multithreaded C++ possible.

### 4.2 Atomicity, Tearing, and `std::atomic`

An operation is **atomic** if it is **indivisible**: another thread can never observe it "half done." Two problems atomics solve:

- **Torn reads/writes (tearing).** A plain write to a wide type (or a misaligned/large object) may be done in multiple store instructions; a concurrent reader can see a mix of old and new bytes. `std::atomic<T>` guarantees loads and stores are not torn.
- **Non-atomic read-modify-write.** `++x` is *load, add, store* — three steps. Two threads interleave and lose updates (Ch 39's classic race). `std::atomic<int>::fetch_add(1)` performs the whole read-modify-write as **one indivisible step**.

```cpp
std::atomic<int> counter{0};
counter.fetch_add(1);          // indivisible increment; ++counter also works
int v = counter.load();        // atomic read
counter.store(5);              // atomic write
```

Any access to a properly-synchronized `std::atomic` is **not** a data race, even from many threads.

### 4.3 The Three Kinds of Reordering

1. **Compiler reordering** — the optimizer moves instructions (e.g., hoists a load out of a loop, reorders independent stores).
2. **CPU (out-of-order) execution** — the processor executes and retires instructions in an order that respects single-thread data dependencies but not necessarily program order as seen by other cores.
3. **Memory-system reordering** — store buffers and cache coherence delays mean the *order writes become visible* to other cores can differ from the order they were issued (e.g., x86 allows store→load reordering; ARM/POWER are far weaker and reorder much more).

A memory-order tag on an atomic operation constrains **all three** so that the guarantees below hold portably.

### 4.4 Sequential Consistency (`seq_cst`)

**Sequential consistency** is the strongest, most intuitive model, and the **default** for `std::atomic` operations. It guarantees:

1. Each thread's operations appear in **program order**, and
2. there exists a **single total order** of *all* `seq_cst` operations that all threads agree on.

In other words, it behaves as if all threads' atomic operations were interleaved into one global sequence. This is the easiest to reason about — "no surprises" — and is what you should use by default.

```cpp
std::atomic<bool> x{false}, y{false};
// with seq_cst, classic litmus tests behave intuitively
x.store(true);                  // defaults to memory_order_seq_cst
bool b = y.load();              // seq_cst
```

Cost: `seq_cst` may require the strongest memory fences (e.g., an `mfence` or `dmb ish`), which are the most expensive. On x86 loads/stores are cheap but the `seq_cst` store often compiles to an atomic exchange or a fence; on ARM it inserts full barriers.

### 4.5 The `happens-before` Relation

The whole model reduces to one question: *does write W happen-before read R?* If yes, R sees W (or a later write); if there's no happens-before between a write and a conflicting access, it's a **data race → UB**.

Three building blocks:

- **Sequenced-before**: within a single thread, the ordering of evaluations by program order (mostly). `a; b;` → `a` is sequenced-before `b`.
- **Synchronizes-with**: a cross-thread relation created by matching atomic operations — e.g., a `release` store **synchronizes-with** an `acquire` load that reads the stored value. Also: `mutex.unlock()` synchronizes-with a later `mutex.lock()`; `thread` completion synchronizes-with `join()`; `promise::set_value` synchronizes-with `future::get`.
- **Happens-before**: the transitive closure. If A is sequenced-before B, or A synchronizes-with B, then A happens-before B; and it chains (A hb B, B hb C ⇒ A hb C).

**Rule:** if a write happens-before a read of the same location (through any chain), the read is guaranteed to see that write (or a later one). This is *the* tool for reasoning about all synchronization in C++.

### 4.6 Acquire / Release Semantics

These are the workhorse orderings for building efficient synchronization:

- **`memory_order_release`** (on a **store**): acts as a one-way barrier — **no memory operation *before* it (in program order) can be reordered *after* it.** It "publishes" all prior writes.
- **`memory_order_acquire`** (on a **load**): a one-way barrier the other direction — **no memory operation *after* it can be reordered *before* it.** Once it reads a released value, all writes that happened-before the release are visible.

Together they form a **synchronizes-with** edge: *a release store to an atomic, read by an acquire load that observes that value, means everything before the store is visible after the load.* This is strictly cheaper than `seq_cst` (no global total order required) but only orders memory relative to *that* atomic variable.

```text
 release: [ ...prior writes... ][ store-release ]   → nothing above sinks below
 acquire: [ load-acquire ][ ...later reads... ]     → nothing below rises above
```

### 4.7 Release / Acquire Message Passing

The canonical pattern — a producer publishes data, a consumer reads it — **without a mutex**:

```cpp
std::atomic<bool> ready{false};
int data = 0;                                  // plain (non-atomic) data

// Producer:
data = 42;                                     // (1) ordinary write
ready.store(true, std::memory_order_release);  // (2) publish

// Consumer:
while (!ready.load(std::memory_order_acquire)) // (3) wait to see the flag
    ;                                          //     spin (demo only)
assert(data == 42);                            // (4) GUARANTEED to see 42
```

Why (4) is guaranteed: (1) is sequenced-before (2); (2) release **synchronizes-with** (3) acquire (once (3) reads `true`); (3) is sequenced-before (4). By transitivity, (1) **happens-before** (4), so the consumer must see `data == 42`. Note `data` is a *plain* `int` — the atomic flag's ordering "carries" the non-atomic write across. **This is the beating heart of lock-free programming and of how mutexes work** (`unlock` = release, `lock` = acquire).

### 4.8 `memory_order_relaxed`

`relaxed` provides **atomicity but no ordering** — the operation won't tear and won't lose updates, but it creates **no happens-before** with other variables. Other threads may see relaxed operations in a different order relative to other memory.

Correct use cases are narrow:
- **Counters/statistics** where you only need the final total to be correct and don't use the value to gate access to other data (e.g., `fetch_add(1, relaxed)` for a hit counter).
- Reference counting *increment* (the decrement typically needs `acq_rel` to order destruction).

```cpp
std::atomic<long> hits{0};
hits.fetch_add(1, std::memory_order_relaxed);   // fine: just counting
```

**Do not** use `relaxed` to publish data (the message-passing pattern needs release/acquire). Getting relaxed right is subtle; when unsure, don't use it.

### 4.9 `acq_rel` and Read-Modify-Write

`memory_order_acq_rel` combines acquire + release and is used on **read-modify-write** operations (`fetch_add`, `exchange`, `compare_exchange`) that must both *observe* prior publishes (acquire) and *publish* their own effect (release). Example: releasing a lock-free node, or a reference-count decrement that must see all prior uses before deciding to delete:

```cpp
if (refcount.fetch_sub(1, std::memory_order_acq_rel) == 1) {
    // we were the last owner; safe to delete (acquire ensures we see all prior uses)
    delete ptr;
}
```

### 4.10 `memory_order_consume` (and why to avoid it)

`consume` was intended as a cheaper `acquire` that orders only operations **data-dependent** on the loaded value (relevant on weakly-ordered CPUs like POWER/ARM to exploit dependency ordering). In practice **no mainstream compiler implements it as designed** — they all promote it to `acquire`. The standard even discourages its use. **Treat `consume` as "don't use"; use `acquire`.**

### 4.11 Atomic Operations: load/store/exchange/CAS/fetch_*

`std::atomic<T>` (header `<atomic>`) member operations (each takes an optional `memory_order`):

- **`load(order)`** — atomic read.
- **`store(v, order)`** — atomic write.
- **`exchange(v, order)`** — atomically set to `v`, return the old value.
- **`fetch_add` / `fetch_sub` / `fetch_and` / `fetch_or` / `fetch_xor`** — atomic RMW on integral/pointer types, return the **previous** value. `+= / -= / ++ / --` are shorthands (default `seq_cst`).
- **`compare_exchange_weak(expected, desired, order)`** and **`compare_exchange_strong(...)`** — **CAS** (compare-and-swap): *atomically*, if the current value equals `expected`, replace it with `desired` and return `true`; otherwise load the actual value into `expected` and return `false`. This is the universal primitive for lock-free algorithms.

```cpp
std::atomic<int> a{10};
int expected = 10;
if (a.compare_exchange_strong(expected, 20)) { /* a was 10, now 20 */ }
else { /* a != 10; expected now holds the actual value */ }
```

### 4.12 `compare_exchange_weak` vs `strong` (and the ABA problem)

- **`compare_exchange_strong`** — fails **only** if the value truly differs from `expected`.
- **`compare_exchange_weak`** — may fail **spuriously** (return `false` even when the value equals `expected`), because on some architectures (LL/SC — load-linked/store-conditional, e.g., ARM/POWER) the store-conditional can fail for unrelated reasons. In exchange, `weak` can be **cheaper** and is meant to be used **inside a loop** where you'd retry anyway:

```cpp
int expected = a.load();
while (!a.compare_exchange_weak(expected, expected + 1)) { /* expected updated; retry */ }
```

Use `weak` in a CAS retry loop (the common case); use `strong` when a single, non-looping check must be reliable.

**The ABA problem.** CAS only checks that the value *equals* `expected` — not that it *never changed*. If a location goes A → B → A between your read and your CAS, the CAS **succeeds** even though the world changed underneath you (e.g., a node was freed and a new one reused the same address). This corrupts naive lock-free stacks/queues. Mitigations: **tagged pointers** (pack a version counter with the pointer so ABA changes the tag), **hazard pointers**, or **RCU**/epoch-based reclamation. (Deeper in Ch 42.)

### 4.13 `atomic_flag`, `is_lock_free`, and `atomic<T>` for structs

- **`std::atomic_flag`** — the only type **guaranteed lock-free** by the standard; a boolean-ish flag with `test_and_set()` and `clear()`. It's the primitive for spinlocks. (C++20 added `test()` and `wait`/`notify`.)
- **`is_lock_free()` / `is_always_lock_free`** — whether operations on this atomic use a real lock-free CPU instruction or fall back to an internal mutex. Small types (≤ pointer/word size, properly aligned) are usually lock-free; large structs are **not** (the library uses a hidden lock), so `std::atomic<BigStruct>` is atomic but not lock-free — usually a design smell.
- **`std::atomic<T>` for trivially-copyable `T`** — allowed; if `T` is bigger than the CPU's atomic width, it's implemented with a lock internally.

### 4.14 Fences, `volatile` ≠ atomic, and C++20 additions

- **Fences:** `std::atomic_thread_fence(order)` imposes ordering without an associated variable (a standalone barrier). Rarely needed in application code; acquire/release on the atomic itself is clearer.
- **`volatile` is NOT for threading.** `volatile` prevents the compiler from optimizing away accesses (for memory-mapped I/O / signal handlers) but provides **no atomicity and no cross-thread ordering**. Using `volatile` for inter-thread communication is a classic bug — use `std::atomic`. (Java's `volatile` *does* mean atomic+ordered; C++'s does not — a common cross-language trap.)
- **C++20 additions:**
  - **`std::atomic_ref<T>`** — apply atomic operations to an existing non-atomic object (e.g., an element of an array) for a scope.
  - **`atomic<shared_ptr<T>>` / `atomic<weak_ptr<T>>`** — proper atomic smart pointers (replacing the deprecated free-function `atomic_load(&sp)` overloads).
  - **`wait(old)` / `notify_one()` / `notify_all()`** on atomics — efficient blocking wait for an atomic to change (futex-based), enabling lock-free-ish waiting without a condition variable.
  - **Atomic floating-point `fetch_add`/`fetch_sub`**.
  - **`std::atomic<T>::is_always_lock_free`** (compile-time constant).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Reordering breaks naive publishing

```text
 Program order (Thread A):     What Thread B might observe (no sync):
   data = 42;                    ready == true   ... but data still 0 !!
   ready = true;                 (writes reordered / cache lag)
```

### 5.2 Release/acquire barrier shape (one-way)

```text
   RELEASE store (publish):        ACQUIRE load (subscribe):
    ┌─────────────────┐             ┌─────────────────┐
    │ writes...        │            │  (load-acquire) │
    │ writes...        │            ├─────────────────┤ ← nothing below
    ├─────────────────┤ ← nothing   │  reads...        │   rises above
    │ store-release   │   above     │  reads...        │
    └─────────────────┘   sinks     └─────────────────┘
                          below
```

### 5.3 Message passing: the happens-before chain

```text
 Thread A                         Thread B
  (1) data = 42        sequenced-before
  (2) ready.store(true, release) ─────────── synchronizes-with ─────────┐
                                                                        │
                              (3) ready.load(acquire) == true  ◄────────┘
                                      sequenced-before
                              (4) read data  →  sees 42  (guaranteed)

   (1) hb (2) hb (3) hb (4)   ⇒   (1) hb (4)   ⇒   data==42 visible
```

### 5.4 The ordering strength ladder

```text
 relaxed   : atomic only, NO cross-variable ordering    (cheapest, expert-only)
 consume   : (avoid) → treated as acquire everywhere
 acquire   : loads; nothing after moves before          } the message-passing
 release   : stores; nothing before moves after          } pair
 acq_rel   : for RMW (both acquire + release)
 seq_cst   : global total order, most intuitive (DEFAULT, strongest, costliest)
```

### 5.5 CAS loop (compare-exchange-weak)

```text
   expected = a.load();
   ┌───────────────────────────────┐
   │ desired = f(expected);         │
   │ if a.CAS_weak(expected,desired)│──yes──► done (a updated atomically)
   │        succeeds?               │
   └───────────────┬───────────────┘
                   │ no (someone changed a, or spurious)
                   ▼  expected now holds the current value → retry
```

### 5.6 The ABA trap

```text
 T1: read A ......................... CAS(expect A → C)  ✅ succeeds!
 T2:        A→B→A (freed & reused)                       but the "A" is a
                                                         DIFFERENT object → bug
 Fix: tagged pointer (A,tag1) vs (A,tag2); or hazard pointers / RCU.
```

---

## 6. Syntax Reference

```cpp
#include <atomic>

// --- declaring atomics ---
std::atomic<int>  a{0};
std::atomic<bool> flag{false};
std::atomic<T*>   ptr{nullptr};        // atomic pointer
std::atomic_flag  af = ATOMIC_FLAG_INIT; // guaranteed lock-free (pre-C++20 init)

// --- basic ops (default order = seq_cst) ---
int v = a.load();                      a.store(5);
int old = a.exchange(9);               // set 9, return previous
a.fetch_add(1); a.fetch_sub(2);        ++a; --a; a += 3;   // RMW
bool lf = a.is_lock_free();
constexpr bool alf = std::atomic<int>::is_always_lock_free;

// --- explicit memory orders ---
a.store(1, std::memory_order_release);
int x = a.load(std::memory_order_acquire);
a.fetch_add(1, std::memory_order_relaxed);
a.fetch_sub(1, std::memory_order_acq_rel);
a.store(1, std::memory_order_seq_cst); // (default)

// --- compare-and-swap (CAS) ---
int expected = a.load();
while (!a.compare_exchange_weak(expected, expected + 1)) { /* retry */ }
bool ok = a.compare_exchange_strong(expected, 42,
              std::memory_order_acq_rel,   // on success
              std::memory_order_acquire);  // on failure

// --- atomic_flag (spinlock primitive) ---
while (af.test_and_set(std::memory_order_acquire)) { /* spin */ }
/* critical section */
af.clear(std::memory_order_release);

// --- fences (rarely needed) ---
std::atomic_thread_fence(std::memory_order_acquire);

// --- C++20 ---
int plain = 0;
std::atomic_ref<int> ar(plain);        // atomic ops on an existing object
ar.fetch_add(1);
std::atomic<int> w{0};
w.wait(0);                             // block until w != 0
w.store(1); w.notify_one();            // wake a waiter
std::atomic<std::shared_ptr<Node>> asp;// atomic shared_ptr (C++20)
```

---

## 7. Worked Examples (Copyable, Compilable)

> All compile with `g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread <file>.cpp -o out`.

### Example 1 — Atomic counter (no mutex, no race)

```cpp
// ex1_counter.cpp
#include <iostream>
#include <atomic>
#include <thread>
#include <vector>

int main() {
    std::atomic<long long> counter{0};
    auto work = [&]{
        for (int i = 0; i < 100000; ++i)
            counter.fetch_add(1, std::memory_order_relaxed);   // just counting → relaxed ok
    };
    std::vector<std::thread> ts;
    for (int i = 0; i < 8; ++i) ts.emplace_back(work);
    for (auto& t : ts) t.join();
    std::cout << "counter = " << counter.load() << '\n';       // exactly 800000
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex1_counter.cpp -o ex1 && ./ex1
```

Expected output (deterministic — atomic RMW loses no updates; `relaxed` is fine because we never use `counter` to gate other memory):

```text
counter = 800000
```

### Example 2 — Release/acquire message passing

```cpp
// ex2_message.cpp
#include <iostream>
#include <atomic>
#include <thread>
#include <cassert>

int data = 0;                       // plain int
std::atomic<bool> ready{false};

int main() {
    std::thread producer([]{
        data = 42;                                        // (1)
        ready.store(true, std::memory_order_release);     // (2) publish
    });
    std::thread consumer([]{
        while (!ready.load(std::memory_order_acquire))    // (3) subscribe
            std::this_thread::yield();
        assert(data == 42);                               // (4) guaranteed
        std::cout << "consumer saw data = " << data << '\n';
    });
    producer.join();
    consumer.join();
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex2_message.cpp -o ex2 && ./ex2
```

Expected output (guaranteed by the happens-before chain — the consumer can never see `ready==true` with `data==0`):

```text
consumer saw data = 42
```

### Example 3 — Spinlock from `atomic_flag`

```cpp
// ex3_spinlock.cpp
#include <iostream>
#include <atomic>
#include <thread>
#include <vector>

class SpinLock {
    std::atomic_flag flag_ = ATOMIC_FLAG_INIT;
public:
    void lock()   { while (flag_.test_and_set(std::memory_order_acquire)) { /* spin */ } }
    void unlock() { flag_.clear(std::memory_order_release); }
};

int main() {
    SpinLock sl;
    long long counter = 0;
    auto work = [&]{
        for (int i = 0; i < 50000; ++i) {
            sl.lock();
            ++counter;              // protected by the spinlock
            sl.unlock();
        }
    };
    std::vector<std::thread> ts;
    for (int i = 0; i < 4; ++i) ts.emplace_back(work);
    for (auto& t : ts) t.join();
    std::cout << "counter = " << counter << '\n';   // 200000
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex3_spinlock.cpp -o ex3 && ./ex3
```

Expected output (deterministic; `acquire` on lock + `release` on unlock give the same publish/subscribe guarantee a mutex does):

```text
counter = 200000
```

> **Caveat:** spinlocks burn CPU while waiting; they only make sense for *very short* critical sections and when threads run on different cores. A `std::mutex` (which parks the thread) is the right default. This example is to show the primitive, not to recommend spinning.

### Example 4 — Compare-and-swap loop (atomic max)

```cpp
// ex4_cas_max.cpp
#include <iostream>
#include <atomic>
#include <thread>
#include <vector>

void update_max(std::atomic<int>& m, int candidate) {
    int prev = m.load(std::memory_order_relaxed);
    while (candidate > prev &&
           !m.compare_exchange_weak(prev, candidate,
                                    std::memory_order_release,
                                    std::memory_order_relaxed)) {
        // prev is reloaded with the current value on failure; loop re-checks
    }
}

int main() {
    std::atomic<int> maxVal{0};
    std::vector<std::thread> ts;
    for (int i = 1; i <= 8; ++i)
        ts.emplace_back(update_max, std::ref(maxVal), i * 10);
    for (auto& t : ts) t.join();
    std::cout << "max = " << maxVal.load() << '\n';   // 80
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex4_cas_max.cpp -o ex4 && ./ex4
```

Expected output (deterministic — the CAS loop guarantees `maxVal` ends as the largest candidate, 8*10):

```text
max = 80
```

### Example 5 — `is_lock_free` / `is_always_lock_free`

```cpp
// ex5_lockfree.cpp
#include <iostream>
#include <atomic>

struct Big { long long a, b, c, d; };   // 32 bytes — likely NOT lock-free

int main() {
    std::cout << std::boolalpha;
    std::cout << "atomic<int>  always lock-free: "
              << std::atomic<int>::is_always_lock_free << '\n';
    std::cout << "atomic<Big>  always lock-free: "
              << std::atomic<Big>::is_always_lock_free << '\n';
    std::atomic<Big> b{};
    std::cout << "atomic<Big>  is_lock_free()   : " << b.is_lock_free() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex5_lockfree.cpp -o ex5 && ./ex5
```

Expected output (platform-dependent; typical on x86-64 — `int` is lock-free, a 32-byte struct is not, so the library uses an internal lock):

```text
atomic<int>  always lock-free: true
atomic<Big>  always lock-free: false
atomic<Big>  is_lock_free()   : false
```

### Example 6 — C++20 `atomic::wait`/`notify` (lock-free-style signaling)

```cpp
// ex6_wait_notify.cpp
#include <iostream>
#include <atomic>
#include <thread>

int main() {
    std::atomic<int> state{0};
    std::thread waiter([&]{
        state.wait(0);                       // block efficiently until state != 0
        std::cout << "woke: state = " << state.load() << '\n';
    });
    std::this_thread::sleep_for(std::chrono::milliseconds(20));
    state.store(1);
    state.notify_one();                      // wake the waiter
    waiter.join();
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex6_wait_notify.cpp -o ex6 && ./ex6
```

Expected output:

```text
woke: state = 1
```

### Example 7 — Why `volatile` is NOT a substitute (conceptual, compiles)

```cpp
// ex7_volatile.cpp  — demonstrates volatile gives atomicity/ordering... it does NOT.
#include <iostream>
#include <atomic>
#include <thread>

int main() {
    // volatile int bad = 0;  // WRONG for threading: no atomicity, no ordering
    std::atomic<int> good{0}; // RIGHT

    std::thread t([&]{ for (int i=0;i<100000;++i) good.fetch_add(1); });
    for (int i=0;i<100000;++i) good.fetch_add(1);
    t.join();
    std::cout << good.load() << '\n';   // 200000 (with atomic). A volatile int would race.
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex7_volatile.cpp -o ex7 && ./ex7
```

Expected output:

```text
200000
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 2** (release/acquire message passing) and prove the guarantee.

Setup: `int data = 0;` (plain), `std::atomic<bool> ready{false};`.

**Producer thread runs:**
1. `data = 42;` — an ordinary store. Because the next operation is a **release** store, the compiler/CPU may **not** move this write *after* it. So `data = 42` is fixed to occur before the publish.
2. `ready.store(true, release);` — the release store. It publishes: at the moment another thread's acquire load reads `true`, all writes sequenced-before this store (i.e., `data = 42`) are visible.

**Consumer thread runs:**
3. `while(!ready.load(acquire)) yield();` — spins doing acquire loads. Eventually one of them reads `true` (the value written by the producer's release store). **That specific load synchronizes-with the producer's release store.** An acquire load also forbids later operations from moving before it.
4. `assert(data == 42);` — sequenced-after the acquire load.

**The chain:** (1) sequenced-before (2); (2) release **synchronizes-with** (3) acquire (because (3) read the value (2) stored); (3) sequenced-before (4). Transitively, **(1) happens-before (4)**. The rule "a read sees any write that happens-before it" forces the consumer to observe `data == 42`. There is **no** legal execution where the consumer sees `ready == true` but `data == 0`.

**Contrast with relaxed:** if the producer had used `ready.store(true, relaxed)` and the consumer `ready.load(relaxed)`, there would be **no synchronizes-with edge**, hence **no happens-before** between `data = 42` and the assert. The consumer could legally read `ready == true` while still seeing `data == 0`, and the concurrent access to the plain `data` (write in producer, read in consumer with no ordering) would be a **data race → UB**. This is precisely why the message-passing pattern *requires* release/acquire (or stronger).

**Where does the mutex fit?** `mutex.unlock()` is a release operation and `mutex.lock()` is an acquire operation on the mutex's internal atomic. So the same chain explains why "everything a thread did before unlocking is visible to the next thread that locks" — Ch 39's black box, now opened.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (pre-C++11) | Modern (C++11 → C++20) |
|--------|--------------------|--------------------------|
| Memory model | **None** in the language; relied on compiler/CPU docs, inline asm, or platform barriers | Standardized memory model with `happens-before` |
| Atomic ops | Compiler intrinsics (`__sync_*`, `_InterlockedIncrement`), inline assembly | `std::atomic<T>` with portable `fetch_*`/CAS |
| Ordering control | Manual memory barriers per platform | `std::memory_order_*` tags |
| Inter-thread flag | Misused `volatile` (non-portable, wrong) | `std::atomic<bool>` |
| Lock-free primitives | Platform-specific CAS | `compare_exchange_weak/strong` |
| Waiting on a value | Condition variable only | C++20 `atomic::wait/notify` |
| Atomic smart pointers | Free functions `std::atomic_load(&sp)` (C++11, now deprecated) | `std::atomic<std::shared_ptr<T>>` (C++20) |
| Atomic on existing object | Not possible portably | `std::atomic_ref` (C++20) |

Legacy note: pre-C++11, `volatile` was widely (and wrongly) used for threading in C/C++. Since C++11, **`volatile` is only for `sig_atomic_t`/hardware registers/`setjmp`-visible state** — never for thread communication. Java and C# `volatile` mean something different (acquire/release-ish), which is a frequent source of confusion for engineers switching languages.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C (C11) | Java | Rust | Python |
|--------|-----|---------|------|------|--------|
| Atomic type | `std::atomic<T>` | `_Atomic T` / `<stdatomic.h>` | `AtomicInteger`, `VarHandle` | `std::sync::atomic::*` | limited (GIL); no fine-grained atomics |
| Memory orders | `memory_order_*` (same as C) | `memory_order_*` | `volatile` (SC-ish), `VarHandle` modes | `Ordering::{Relaxed,Acquire,Release,AcqRel,SeqCst}` | n/a (GIL serializes) |
| `volatile` means | **No** thread semantics (I/O only) | Same as C++ | **Acquire/release** semantics (SC for volatiles) | no `volatile` for threading | n/a |
| CAS | `compare_exchange_*` | `atomic_compare_exchange_*` | `compareAndSet` | `compare_exchange`/`_weak` | n/a |
| Default order | `seq_cst` | `seq_cst` | volatile ~ SC | must specify explicitly | n/a |
| Lock-free structures | Yes (hard, UB-prone) | Yes | Yes (`java.util.concurrent`) | Yes (`crossbeam`) | rarely (GIL) |

**Big picture:** C and C++ share essentially the **same** memory model and `memory_order` names (deliberately harmonized). Java's `volatile` is roughly sequentially consistent for that variable (unlike C++'s `volatile`, which is *not* for threads). Rust exposes the same orderings and forces you to choose (no default), pairing them with its ownership system for safer lock-free code. Python's GIL makes low-level atomics largely moot for pure-Python code.

---

## 11. Compiler Behavior & Memory Implications

- **What orderings compile to (x86-64):** x86 has a relatively strong model (TSO — total store order). Plain atomic **loads/stores are already ordered** except store→load; so `acquire` loads and `release` stores often need **no extra fence** (just prevent compiler reordering). A **`seq_cst` store**, however, typically compiles to an `xchg` (which is a full barrier) or a `mov` + `mfence`. RMW ops use `lock`-prefixed instructions (`lock xadd`, `lock cmpxchg`).
- **On ARM/POWER (weak models):** far more reordering is allowed by hardware, so `acquire`/`release` insert real barriers (`ldar`/`stlr` on ARMv8, `dmb`), and `seq_cst` inserts the strongest. This is why choosing the *minimal correct* ordering matters more on ARM than on x86 — and why code that "works on x86" with wrong orderings can break on ARM (Apple Silicon, AWS Graviton, phones).
- **`std::atomic<T>` size/alignment:** matches `T` when lock-free; the compiler ensures natural alignment (misaligned atomics would not be lock-free). `is_always_lock_free` is a compile-time constant you can `static_assert` on.
- **Non-lock-free atomics use a hidden lock table** in the runtime (a pool of mutexes keyed by address) — correct but slow, and `atomic<BigStruct>` should usually be redesigned.
- **`lock`-prefixed instructions & cache coherence (MESI):** an atomic RMW acquires exclusive ownership of the cache line (the "M" in MESI), so it's expensive under contention — every RMW on a hot atomic bounces the line between cores. This ties directly into **false sharing** (Ch 43): keep independent atomics on separate cache lines (`alignas(64)`).

---

## 12. Performance Considerations

- **Ordering strength = cost.** `relaxed` ≤ `acquire`/`release` ≤ `seq_cst` in fence cost (especially on ARM/POWER). Use the **weakest ordering that is correct**, but only if you can prove correctness — otherwise default to `seq_cst`.
- **Atomics are not free.** An uncontended atomic RMW is ~tens of cycles (a `lock`-prefixed op); under contention it can be far worse due to cache-line bouncing. A single shared atomic counter hammered by many cores can be a **scalability bottleneck** — consider **per-thread counters** summed at the end (sharding) instead.
- **False sharing on atomics.** Two atomics on the same cache line contend even if logically unrelated. `alignas(64)` each hot atomic.
- **Lock-free ≠ faster.** Lock-free algorithms avoid blocking but often do more work (retry loops, memory reclamation). Under low contention a plain mutex frequently wins and is far simpler. Benchmark before going lock-free.
- **CAS retry loops** can livelock-ish under heavy contention (lots of wasted retries). Back-off strategies or a different design may help.
- **`seq_cst` fences** on the store side are the priciest common op on x86; if a hot path uses `seq_cst` and you can prove `release`/`acquire` suffices, that's a real win — but this is exactly the expert territory to benchmark and review carefully.

---

## 13. Common Mistakes

- **Using `volatile` for thread communication** → no atomicity, no ordering → data race/UB. *Fix:* `std::atomic`.
- **Assuming plain writes are visible across threads** without synchronization → data race. *Fix:* atomics with release/acquire, or a mutex.
- **Using `relaxed` to publish data** (message passing) → consumer may see the flag but stale data. *Fix:* `release`/`acquire`.
- **`if` instead of a CAS loop** with `compare_exchange_weak` → weak can fail spuriously; a single `if` may wrongly conclude failure. *Fix:* loop, or use `strong` for one-shot checks.
- **Ignoring the ABA problem** in lock-free stacks/queues → subtle corruption. *Fix:* tagged pointers/hazard pointers/RCU.
- **`atomic<BigStruct>` and expecting lock-free** → it uses a hidden lock. *Fix:* redesign; keep atomics word-sized.
- **Forgetting `compare_exchange` writes to `expected` on failure** → infinite/incorrect loops. *Fix:* re-read `expected` is done for you; use it in the retry.
- **Mixing atomic and non-atomic access to the same object** → UB. *Fix:* if it's shared+mutated, make it atomic (or guard it).
- **Over-using `relaxed` for "speed"** without proving correctness → non-portable bugs that appear only on ARM. *Fix:* default `seq_cst`; justify any weakening.
- **Spinlocks on oversubscribed cores** → threads spin instead of yielding the core → terrible performance. *Fix:* use a mutex (it parks the thread).
- **Assuming `seq_cst` fixes a logic-level race** (e.g., check-then-act across two atomics) — atomicity of each op doesn't make a *compound* operation atomic. *Fix:* CAS the whole transition, or use a lock.

---

## 14. Best Practices & Coding Standards

- **Default to `std::mutex`/`seq_cst` atomics.** Reach for weaker orderings only with a concrete, benchmarked, reviewed reason. *(Core Guidelines CP.100–CP.111: "Don't use lock-free programming unless you absolutely have to," and get it reviewed by experts.)*
- **Never use `volatile` for inter-thread synchronization.** *(CP.200.)*
- **Prefer the message-passing (`release`/`acquire`) idiom** over ad-hoc fences when you do go lower-level.
- **Use `compare_exchange_weak` in loops, `strong` for single checks.**
- **`static_assert(std::atomic<T>::is_always_lock_free)`** if you require lock-free behavior on your target.
- **Shard hot counters** (per-thread, sum later) instead of hammering one shared atomic; `alignas(64)` atomics that different threads touch.
- **Be aware of ABA** in any lock-free reclamation; use vetted libraries (e.g., `folly`, `boost::lockfree`, `libcds`) rather than rolling your own.
- **Comment the intended happens-before** relationships in lock-free code — the ordering is invisible in the syntax.
- **Test on your weakest target** (ARM) and with tools: Thread Sanitizer (`-fsanitize=thread`) catches races; model checkers (CppMem, `relacy`) help verify lock-free algorithms.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"Why do we even need a memory model / why isn't `data=42; ready=true;` enough?"* — reordering + caches; happens-before.
- *"What does `std::atomic` give you beyond `volatile`?"* — atomicity + ordering; `volatile` gives neither for threads.
- *"Explain acquire/release with the message-passing example."* — the canonical whiteboard question; be able to draw the happens-before chain (5.3/§8).
- *"What's `memory_order_seq_cst` and why is it the default?"* — single total order, most intuitive, costlier.
- *"When is `relaxed` OK?"* — pure counters/stats with no cross-variable ordering.
- *"What is compare-and-swap? weak vs strong?"* — CAS semantics; spurious failure; retry loops.
- *"What is the ABA problem?"* — classic follow-up for lock-free stacks; tagged pointers/hazard pointers.
- *"Is `std::atomic<T>` always lock-free?"* — no; depends on size/platform; `is_lock_free`.
- *HFT/systems deep-dives:* build a lock-free SPSC queue, reason about ordering on ARM, discuss false sharing.

**Real industry usage:**

- **Lock-free queues/ring buffers** in low-latency messaging, audio, and networking (SPSC/MPSC).
- **Reference counting** (`shared_ptr`'s control block uses atomic increments/decrements — `relaxed` inc, `acq_rel` dec).
- **Statistics counters, sequence numbers, flags** across threads.
- **Spinlocks and seqlocks** in kernels and drivers for very short critical sections.
- **HFT/trading, databases, game engines, and OS kernels** are where the *full* memory model actually gets used; most application code stays with mutexes and `seq_cst`.

---

## 16. FAQs

**Q: Is `volatile` the same as `std::atomic`?**
A: No. `volatile` stops the compiler from optimizing away accesses (for hardware/signals) but gives **no atomicity and no cross-thread ordering**. Use `std::atomic` for threads. (Java's `volatile` is different — it *does* mean acquire/release.)

**Q: What's the default memory order?**
A: `memory_order_seq_cst` — the strongest and most intuitive. Prefer it unless you have a measured reason to weaken.

**Q: What does release/acquire actually guarantee?**
A: If an acquire load reads a value written by a release store, then **everything the releasing thread did before the store is visible** to the acquiring thread after the load. It creates a happens-before edge across threads.

**Q: When is `relaxed` safe?**
A: When you only need atomicity, not ordering relative to other data — e.g., incrementing a statistics counter you read only after all threads join.

**Q: `compare_exchange_weak` vs `strong`?**
A: `weak` may fail spuriously (cheaper on LL/SC hardware) — use it in a retry loop. `strong` only fails on a real mismatch — use it for a single, non-looping check.

**Q: What is the ABA problem?**
A: CAS sees the value returned to its original (A→B→A) and succeeds, missing the intervening change — dangerous in lock-free reclamation. Fix with version tags, hazard pointers, or RCU.

**Q: Is `std::atomic<T>` always lock-free?**
A: No. Word-sized, aligned types usually are; larger types fall back to an internal lock. Check `is_lock_free()`/`is_always_lock_free`.

**Q: Why does my mutex-free flag work on x86 but break on ARM?**
A: x86 is strongly ordered (TSO), so missing acquire/release often "works by accident"; ARM/POWER reorder aggressively and expose the bug. Use correct orderings and test on ARM.

**Q: Should I write my own lock-free stack for an interview?**
A: Be able to sketch a Treiber stack with CAS and explain ABA, but in production prefer vetted libraries. The point is understanding, not shipping hand-rolled lock-free code.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Compile with `-std=c++20 -Wall -Wextra -Wpedantic -pthread`.

### 17.1 Multiple Choice (20)

1. A data race in C++ is:
   A) Slow but defined B) Undefined behavior C) Impossible with threads D) A deadlock
2. The default memory order for `std::atomic` ops is:
   A) relaxed B) acquire C) release D) seq_cst
3. `memory_order_relaxed` provides:
   A) Atomicity only, no ordering B) Full ordering C) Deadlock freedom D) Nothing
4. A release store synchronizes-with:
   A) Any load B) An acquire load that reads its value C) A relaxed load D) A store
5. `volatile` in C++ provides, for threads:
   A) Atomicity B) Ordering C) Neither D) Both
6. `compare_exchange_weak` may:
   A) Never fail B) Fail spuriously C) Block D) Deadlock
7. The ABA problem is about:
   A) Alignment B) A value returning to its original, fooling CAS C) Deadlock D) Tearing
8. Which order is used on a RMW that both observes and publishes?
   A) relaxed B) acquire C) release D) acq_rel
9. `std::atomic_flag` is:
   A) Never lock-free B) Guaranteed lock-free C) A mutex D) Deprecated
10. Which is the strongest ordering?
    A) relaxed B) acquire C) release D) seq_cst
11. Acquire ordering prevents:
    A) Prior ops moving after B) Later ops moving before the load C) Any reorder D) Tearing only
12. Release ordering prevents:
    A) Later ops moving before B) Prior ops moving after the store C) Nothing D) Tearing only
13. `memory_order_consume` in practice:
    A) Is faster than acquire B) Is promoted to acquire by compilers C) Is required D) Prevents ABA
14. `std::atomic<BigStruct>` where sizeof=64:
    A) Is always lock-free B) May use an internal lock C) Won't compile D) Is UB
15. Reference count **increment** is often done with:
    A) seq_cst B) acq_rel C) relaxed D) release
16. Reference count **decrement to zero** typically needs:
    A) relaxed B) acquire/acq_rel to order destruction C) nothing D) consume
17. On x86-64, acquire loads / release stores usually need:
    A) A full fence each B) No extra fence (just no compiler reorder) C) A syscall D) A lock
18. `atomic::wait/notify` was added in:
    A) C++11 B) C++14 C) C++17 D) C++20
19. `is_always_lock_free` is:
    A) A runtime call B) A compile-time constant C) A macro D) A fence
20. Best default for most concurrent app code:
    A) relaxed atomics everywhere B) mutex / seq_cst atomics C) inline asm D) volatile

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <atomic>
#include <thread>
int main(){
    std::atomic<int> c{0};
    std::thread a([&]{for(int i=0;i<1000;++i)c.fetch_add(1);});
    std::thread b([&]{for(int i=0;i<1000;++i)c.fetch_add(1);});
    a.join(); b.join();
    std::cout<<c.load();
}
```
2.
```cpp
#include <iostream>
#include <atomic>
int main(){
    std::atomic<int> a{5};
    int old=a.exchange(9);
    std::cout<<old<<" "<<a.load();
}
```
3.
```cpp
#include <iostream>
#include <atomic>
int main(){
    std::atomic<int> a{10}; int expected=10;
    bool ok=a.compare_exchange_strong(expected,20);
    std::cout<<ok<<" "<<a.load()<<" "<<expected;
}
```
4.
```cpp
#include <iostream>
#include <atomic>
int main(){
    std::atomic<int> a{10}; int expected=7;
    bool ok=a.compare_exchange_strong(expected,20);
    std::cout<<ok<<" "<<a.load()<<" "<<expected;
}
```
5.
```cpp
#include <iostream>
#include <atomic>
int main(){
    std::atomic<int> a{0};
    std::cout << a.fetch_add(5) << " " << a.load();
}
```
6.
```cpp
#include <iostream>
#include <atomic>
int main(){
    std::cout<<std::boolalpha<<std::atomic<int>::is_always_lock_free;
}
```
7.
```cpp
#include <iostream>
#include <atomic>
int main(){
    std::atomic<int> a{0};
    a.store(3, std::memory_order_release);
    std::cout<<a.load(std::memory_order_acquire);
}
```
8.
```cpp
#include <iostream>
#include <atomic>
int main(){
    std::atomic_flag f = ATOMIC_FLAG_INIT;
    std::cout << f.test_and_set() << f.test_and_set();
}
```
9.
```cpp
#include <iostream>
#include <atomic>
int main(){
    std::atomic<int> a{1};
    a += 4; --a;
    std::cout<<a.load();
}
```
10.
```cpp
#include <iostream>
#include <atomic>
#include <thread>
int data=0; std::atomic<bool> r{false};
int main(){
    std::thread p([]{ data=7; r.store(true,std::memory_order_release); });
    std::thread c([]{ while(!r.load(std::memory_order_acquire)); std::cout<<data; });
    p.join(); c.join();
}
```

### 17.3 Debugging (10)

1. `volatile bool ready; ... while(!ready){} use(data);` — sometimes sees stale `data`. Why? Fix.
2. A publish uses `ready.store(true, relaxed)` and consume `ready.load(relaxed)`, then reads a plain `data`. Bug? Fix.
3. `if(a.compare_exchange_weak(exp,new))` (no loop) — occasionally the update is skipped even though `a==exp`. Why? Fix.
4. A lock-free stack pops node A, another thread frees & reuses A's address, first thread's CAS succeeds wrongly. Name and fix.
5. `std::atomic<int> counters[8];` all hammered by 8 threads scales terribly. Two improvements.
6. Code uses `seq_cst` everywhere and is slow on ARM. What's the tradeoff and one careful optimization?
7. `std::atomic<BigStruct> s;` and `s.is_lock_free()` is false, hurting a hot loop. Fix.
8. Two atomics `x`, `y`: thread does `if(x.load()) y.store(1);` and another `if(y.load()) x.store(1);` — expects mutual exclusion. Why wrong?
9. A CAS loop with `compare_exchange_strong` on ARM is slower than expected in a tight retry loop. Suggest a change.
10. Increment of a `shared_ptr` refcount uses `seq_cst`; profiling shows it's hot. What ordering is typically sufficient for the increment, and why is decrement different?

### 17.4 Coding (10)

1. Implement a thread-safe counter class using `std::atomic<long long>` with `inc()` and `get()`.
2. Implement `update_max(std::atomic<int>&, int)` with a `compare_exchange_weak` loop.
3. Implement a `SpinLock` using `std::atomic_flag` with proper acquire/release.
4. Implement the release/acquire message-passing example and assert the data is seen.
5. Implement an atomic boolean "run once" gate: first thread to CAS false→true does the init.
6. Implement a lock-free **Treiber stack** `push`/`pop` for `int` using `std::atomic<Node*>` + CAS (note the ABA caveat in a comment).
7. Shard a counter: 8 per-thread `alignas(64)` atomics; sum after join; compare conceptually to one shared atomic.
8. Use `std::atomic_ref` (C++20) to atomically increment elements of a plain `int` array from multiple threads.
9. Use C++20 `atomic::wait`/`notify` to implement a one-shot event (like `promise<void>` but lock-free-ish).
10. Write a `static_assert` that a given atomic type is always lock-free, and explain what happens if it isn't.

### 17.5 Advanced Coding (5)

1. Implement a **single-producer/single-consumer (SPSC) lock-free ring buffer** using two `std::atomic<size_t>` indices with `acquire`/`release` ordering; explain why SPSC avoids ABA and why relaxed is *almost* enough for the indices.
2. Implement a **sequence lock (seqlock)** for a small struct: a writer increments a sequence counter (odd = writing), and readers retry if the sequence changed or is odd. Discuss the memory orderings and why it suits read-mostly data.
3. Demonstrate the **ABA problem** concretely with a small program (or pseudo-run), then fix it with a **tagged pointer** (pack a 16-bit tag with the pointer, or use a `struct{Node*; uint64_t tag;}` with double-width CAS).
4. Implement reference counting like `shared_ptr`'s control block: `relaxed` increment, `acq_rel` (or `release` + `acquire` fence) decrement, delete when it hits zero; explain each order.
5. Benchmark `seq_cst` vs `acquire/release` vs `relaxed` for a producer/consumer flag hand-off; report timings and explain platform differences (x86 vs ARM if available).

### 17.6 Scenario-Based & Company Questions

1. **(Google/systems-style)** "Walk me through acquire/release using the flag+data example, and prove the consumer can't see stale data." *Expected: the happens-before chain of §8.*
2. **(HFT-style)** "Design a lock-free SPSC queue for a market-data feed. What orderings and why?" *Expected: producer release on write index, consumer acquire; discuss cache lines/false sharing; SPSC ⇒ no ABA.*
3. **(Bloomberg-style)** "When would you choose an atomic over a mutex, and when the reverse?" *Expected: single word / hot counter / short op → atomic; compound invariants / larger critical sections / simplicity → mutex.*
4. **(NVIDIA/driver-style)** "Why is `volatile` wrong for a flag shared between an ISR-like thread and worker, and what's right?" *Expected: no atomicity/ordering; use `std::atomic` with proper orders (and `std::atomic_signal_fence` for signal handlers).*
5. **(Design-style)** "Explain the ABA problem and three ways to mitigate it." *Expected: tagged pointers, hazard pointers, RCU/epoch reclamation.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑D, 3‑A, 4‑B, 5‑C, 6‑B, 7‑B, 8‑D, 9‑B, 10‑D, 11‑B, 12‑B, 13‑B, 14‑B, 15‑C, 16‑B, 17‑B, 18‑D, 19‑B, 20‑B.

**Output Prediction:**
1. **`2000`** — atomic RMW loses nothing.
2. **`5 9`** — `exchange` returns the old (5), sets 9.
3. **`1 20 10`** — CAS succeeds (a was 10), a becomes 20; `expected` unchanged (still 10, since success doesn't overwrite it).
4. **`0 10 10`** — CAS fails (a is 10, expected was 7); a unchanged (10); `expected` **updated to the actual value 10**.
5. **`0 5`** — `fetch_add` returns the previous value (0), then a is 5.
6. **`true`** (on all mainstream platforms — `atomic<int>` is lock-free).
7. **`3`**.
8. **`0`** then **`1`** → prints `01` — first `test_and_set` returns previous (false→0) and sets it; second returns previous (now true→1).
9. **`4`** — 1 + 4 = 5, then --a = 4.
10. **`7`** — release/acquire guarantees the consumer sees `data==7` once it sees the flag.

**Debugging:**
1. `volatile` gives no cross-thread ordering, so `data` write can be reordered/invisible relative to `ready`. *Fix:* `std::atomic<bool> ready;` with `release` store / `acquire` load; make the data hand-off follow the pattern.
2. `relaxed` creates no happens-before, so the plain `data` read races the write → UB / stale reads. *Fix:* use `release` on store and `acquire` on load.
3. `compare_exchange_weak` can fail spuriously; a single `if` treats that as "value differed" and skips. *Fix:* loop until it succeeds, or use `compare_exchange_strong` for a one-shot.
4. **ABA problem.** *Fix:* tagged pointer (version counter), hazard pointers, or epoch/RCU reclamation.
5. Likely **false sharing** — the 8 atomics share cache lines. *Fixes:* `alignas(64)` each atomic (or wrap in padded structs); and/or shard per-thread and sum at the end.
6. `seq_cst` inserts the strongest barriers, expensive on ARM. *Careful optimization:* where you can *prove* a hand-off only needs publish/subscribe, switch to `release`/`acquire`; keep it reviewed and tested on ARM.
7. A 64-byte struct atomic uses an internal lock. *Fix:* redesign to make the shared state word-sized (e.g., an atomic pointer to an immutable struct that you swap), so it's lock-free.
8. Each `if/store` is two separate atomic ops; there's no atomicity across the *pair*, so both threads can read the other's old value and both store → no mutual exclusion (this is Dekker/Peterson territory needing fences or a proper lock). *Fix:* use a mutex or a single CAS on a combined state.
9. `compare_exchange_strong` on LL/SC hardware retries internally to hide spurious failures; in a loop you already retry, so **use `compare_exchange_weak`** to avoid the double retry.
10. Increment can be `relaxed` (you only need the count to be correct; no data is published by incrementing). Decrement needs `acq_rel` (or release then an acquire fence before delete) so that all prior uses of the object happen-before its destruction when the count hits zero.

**Coding (reference solutions):**

1.
```cpp
#include <atomic>
class Counter {
    std::atomic<long long> c_{0};
public:
    void inc(){ c_.fetch_add(1, std::memory_order_relaxed); }
    long long get() const { return c_.load(std::memory_order_relaxed); }
};
```
2.
```cpp
void update_max(std::atomic<int>& m, int cand){
    int prev = m.load(std::memory_order_relaxed);
    while(cand>prev && !m.compare_exchange_weak(prev,cand,
              std::memory_order_release, std::memory_order_relaxed)) {}
}
```
3.
```cpp
#include <atomic>
class SpinLock {
    std::atomic_flag f_ = ATOMIC_FLAG_INIT;
public:
    void lock(){ while(f_.test_and_set(std::memory_order_acquire)){} }
    void unlock(){ f_.clear(std::memory_order_release); }
};
```
4. See Example 2 (the message-passing program with the assert).
5.
```cpp
#include <atomic>
std::atomic<bool> done{false};
bool try_init(){
    bool expected=false;
    return done.compare_exchange_strong(expected, true);   // true ⇒ we won, do init
}
```
6.
```cpp
#include <atomic>
struct Node { int v; Node* next; };
class Stack {
    std::atomic<Node*> head_{nullptr};
public:
    void push(int v){
        Node* n = new Node{v, head_.load(std::memory_order_relaxed)};
        while(!head_.compare_exchange_weak(n->next, n,
                  std::memory_order_release, std::memory_order_relaxed)) {}
    }
    bool pop(int& out){
        Node* old = head_.load(std::memory_order_acquire);
        while(old && !head_.compare_exchange_weak(old, old->next,
                  std::memory_order_acquire, std::memory_order_acquire)) {}
        if(!old) return false;
        out = old->v;
        // NOTE: `delete old;` here is UNSAFE without reclamation (ABA / use-after-free).
        // A real impl needs hazard pointers or epoch-based reclamation.
        return true;
    }
};
```
7.
```cpp
#include <atomic>
#include <thread>
#include <vector>
#include <new>
struct alignas(64) Padded { std::atomic<long long> v{0}; };
int main(){
    Padded c[8];
    std::vector<std::thread> ts;
    for(int t=0;t<8;++t) ts.emplace_back([&,t]{
        for(int i=0;i<100000;++i) c[t].v.fetch_add(1, std::memory_order_relaxed);
    });
    for(auto& th:ts) th.join();
    long long total=0; for(auto& x:c) total+=x.v.load();
    // total == 800000, but WITHOUT false sharing (each on its own line);
    // one shared atomic would be correct too but bounce a single line across cores.
}
```
8.
```cpp
#include <atomic>
#include <thread>
#include <vector>
int main(){
    int arr[4]={0,0,0,0};
    std::vector<std::thread> ts;
    for(int t=0;t<4;++t) ts.emplace_back([&,t]{
        std::atomic_ref<int> r(arr[t%4]);
        for(int i=0;i<1000;++i) r.fetch_add(1);
    });
    for(auto& th:ts) th.join();
}
```
9.
```cpp
#include <atomic>
class Event {
    std::atomic<int> s_{0};
public:
    void wait(){ s_.wait(0); }               // block until set
    void set(){ s_.store(1); s_.notify_all(); }
};
```
10.
```cpp
#include <atomic>
static_assert(std::atomic<int>::is_always_lock_free,
              "need lock-free atomic<int> on this platform");
// If not lock-free, the static_assert fails at compile time, telling you the type
// would use an internal lock (so you'd redesign or accept the lock).
```

**Advanced (sketches):**

1. **SPSC ring:** producer writes `buffer[head % N]` then `head.store(head+1, release)`; consumer reads `tail`, checks `head.load(acquire) != tail`, reads element, then `tail.store(tail+1, release)`. Only one thread writes each index → no CAS, no ABA. `relaxed` almost works for the indices, but you need `release`/`acquire` to order the *data* writes/reads relative to the index updates.
2. **Seqlock:** writer: `seq.fetch_add(1, acquire)` (now odd), write fields, `seq.store(seq+1, release)` (even). Reader: loop `s1=seq.load(acquire); read fields; s2=seq.load(acquire); if(s1==s2 && !(s1&1)) done;`. Great for read-mostly small data; readers never block writers, but readers may retry.
3. **ABA demo/fix:** show a stack where thread 2 does A→B→A; thread 1's CAS(head, A→A.next_old) succeeds with a stale `next`. Fix by CASing a `{Node*, tag}` pair (double-width CAS `cmpxchg16b` on x86-64) so the tag differs.
4. **Refcount:** `inc: count.fetch_add(1, relaxed)`. `dec: if(count.fetch_sub(1, acq_rel)==1){ /* last */ delete p; }`. The `acq_rel` ensures all prior uses happen-before the delete; `relaxed` inc is fine because incrementing publishes nothing.
5. **Benchmark:** time N million flag hand-offs under each ordering; expect little difference on x86 (strong model) but measurable gaps on ARM where `seq_cst` inserts stronger barriers than `release`/`acquire`.

**Scenario answers:** 1 — Present the happens-before chain (write sequenced-before release; release synchronizes-with acquire that reads it; acquire sequenced-before the data read ⇒ write hb read). 2 — SPSC ring: producer `release` on the write index, consumer `acquire` on it; pad indices to separate cache lines; single producer/consumer means no CAS and no ABA. 3 — Atomic when it's a single word / hot short op / lock-free need; mutex for compound invariants, larger sections, or when simplicity/correctness matters more than the last nanosecond. 4 — `volatile` gives neither atomicity nor ordering; use `std::atomic` with `release`/`acquire` (and `atomic_signal_fence` for real signal handlers). 5 — ABA mitigations: tagged/versioned pointers, hazard pointers, epoch/RCU reclamation.

---

## 18. Memory Tricks

- **"Atomic = Atomicity + Ordering."** Two gifts in one type.
- **"Release publishes, Acquire subscribes."** R before A in the alphabet, but *release* happens first on the producer. Mnemonic: *"you **release** a message, then someone **acquires** it."*
- **"Nothing sinks below a release; nothing rises above an acquire."** (One-way barriers.)
- **"seq_cst = Simple, Costly, Safe default."**
- **"relaxed = Really just a counter."** No ordering — only for stats.
- **"weak in a loop, strong for a shot."**
- **"ABA = A, then a different A."** Tag it.
- **"volatile is for hardware, atomic is for threads."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Compilers and CPUs **reorder** memory operations and caches make writes visible at different times, so an unsynchronized `data = 42; ready = true;` gives *no* guarantee that a thread seeing `ready` also sees `data`. The C++ **memory model** fixes this by defining **happens-before**: within a thread, **sequenced-before**; across threads, a **release store synchronizes-with an acquire load** that reads its value; the transitive closure is happens-before, and a read is guaranteed to see any write that happens-before it. `std::atomic<T>` provides both **atomicity** (no tearing, indivisible read-modify-write) and **ordering** (via a `memory_order` tag). The orderings, weakest to strongest, are `relaxed` (atomic only — use for pure counters), `acquire`/`release` (the message-passing pair that powers lock-free hand-offs and explains why `mutex.unlock`/`lock` publishes memory), `acq_rel` (for RMW that both observes and publishes), and `seq_cst` (a single global total order — the intuitive **default**; prefer it). `consume` is defunct (treated as `acquire`). Atomic operations include `load`/`store`/`exchange`/`fetch_*` and **compare-and-swap** (`compare_exchange_weak` for retry loops, `strong` for single checks); CAS underlies lock-free algorithms but suffers the **ABA problem**, mitigated by tagged pointers/hazard pointers/RCU. `std::atomic<T>` is lock-free only for small aligned types (check `is_lock_free`); large ones use a hidden lock. Crucially, **`volatile` is not for threading** — it provides neither atomicity nor ordering. Practically: default to mutexes/`seq_cst`, weaken only with proof and benchmarks, watch false sharing on hot atomics, and test on weakly-ordered ARM.

**Pointer-based recap:**
- → Compilers/CPUs **reorder**; caches lag → need a **memory model**.
- → **`std::atomic`** = atomicity (no tearing / indivisible RMW) + ordering (a `memory_order` tag).
- → **happens-before** = sequenced-before (intra-thread) + synchronizes-with (release↔acquire) transitively; a read sees writes that happen-before it.
- → **release** store: nothing prior moves after (publish). **acquire** load: nothing later moves before (subscribe). Together = **message passing** (also how mutex unlock/lock work).
- → **relaxed** = atomic, no ordering → counters/stats only. **acq_rel** = RMW publish+observe. **seq_cst** = global total order = **default**, safest, costliest.
- → **consume**: avoid (→ acquire).
- → Ops: `load/store/exchange/fetch_add/...` and **CAS** (`compare_exchange_weak` in loops, `strong` for one-shots; failure rewrites `expected`).
- → **ABA**: value returns to A, CAS wrongly succeeds → tagged pointers / hazard pointers / RCU.
- → `std::atomic<T>` lock-free only for small aligned `T` (`is_lock_free`); big ⇒ hidden lock.
- → **`volatile` ≠ atomic** (no threading semantics). Java's volatile is different.
- → C++20: `atomic_ref`, `atomic<shared_ptr>`, `wait`/`notify`, atomic FP.
- → Practical: mutex/`seq_cst` by default; weaken with proof; beware false sharing; test on ARM.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── ATOMICS & MEMORY MODEL CHEAT SHEET ──────────────────┐
│ #include <atomic>                                                     │
│                                                                       │
│ WHY: compiler+CPU reorder; caches lag → no-sync sharing = UB          │
│                                                                       │
│ std::atomic<T> = ATOMICITY (no tearing, indivisible RMW) + ORDERING   │
│   ops: load store exchange fetch_add/sub/and/or/xor  ++ -- +=         │
│   CAS: compare_exchange_weak (loop) / strong (one-shot)               │
│         success ⇒ value=desired; fail ⇒ expected=actual value        │
│                                                                       │
│ ORDERINGS (weak→strong):                                              │
│   relaxed  : atomic only, NO ordering        → counters/stats         │
│   acquire  : load; nothing after moves before                         │
│   release  : store; nothing before moves after   } message passing    │
│   acq_rel  : RMW (observe + publish)                                  │
│   seq_cst  : one global total order = DEFAULT, safest, costliest       │
│   consume  : AVOID (→ acquire)                                        │
│                                                                       │
│ MESSAGE PASSING (lock-free hand-off / = mutex unlock/lock):           │
│   data=42;                    while(!f.load(acquire));                │
│   f.store(true, release);     assert(data==42);  // guaranteed        │
│                                                                       │
│ happens-before = sequenced-before ∪ (release synchronizes-with acquire)│
│                                                                       │
│ CAS pitfalls: weak fails spuriously (loop!); ABA (A→B→A fools CAS)    │
│   ABA fix: tagged pointer / hazard pointers / RCU                     │
│                                                                       │
│ atomic_flag = only guaranteed lock-free (spinlock primitive)          │
│ is_lock_free() / is_always_lock_free  (big types → hidden lock)       │
│ volatile ≠ atomic (NO thread semantics!)                              │
│ C++20: atomic_ref, atomic<shared_ptr>, wait()/notify(), atomic FP     │
│                                                                       │
│ PRACTICE: default mutex/seq_cst; weaken w/ proof; alignas(64) hot     │
│           atomics; TEST ON ARM.                                       │
└────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Why a memory model* = reordering + caches; defines happens-before.
- *atomic vs volatile* = atomic gives atomicity+ordering; volatile gives neither (for threads).
- *release/acquire* = publish/subscribe; makes prior writes visible after the acquire sees the release.
- *seq_cst* = single global order; the default.
- *relaxed* = atomicity only; counters/stats.
- *CAS weak vs strong* = weak loops (spurious fail), strong one-shot.
- *ABA* = value returns to original, fooling CAS; fix with tags/hazard/RCU.

---

*End of Chapter 41. Next: [Chapter 42 — Race Conditions, Deadlocks & Lock-Free Overview](ch42-races-deadlocks-lockfree.md), where we put atomics, mutexes, and threads together to diagnose and prevent the classic concurrency failures — and build the thread pool.*
