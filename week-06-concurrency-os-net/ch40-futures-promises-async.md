# Chapter 40 — Futures, Promises, `packaged_task` & `async`

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–20 min | **Importance:** 8/10
>
> **Section:** S9 Concurrency | **Week:** 6 | **Prerequisites:** Ch 38 (threads), Ch 39 (mutex/cv), lambdas (Ch 27), exceptions (Ch 04/earlier), move semantics (Ch 11/35).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The Problem: Getting a Result Out of a Thread
   - 4.2 The Shared State
   - 4.3 `std::future<T>`
   - 4.4 `std::promise<T>`
   - 4.5 `std::async` and Launch Policies
   - 4.6 `std::packaged_task<Sig>`
   - 4.7 Exceptions Across Threads
   - 4.8 `wait`, `wait_for`, `wait_until`, `future_status`
   - 4.9 `std::shared_future<T>`
   - 4.10 The `std::async` Destructor Gotcha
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

- Explain what a **future** and a **promise** are, and how they form a **one-shot, thread-safe channel** for a value or an exception.
- Use **`std::async`** to run a task and retrieve its result, and understand the **launch policies** (`async` vs `deferred`) and their consequences.
- Use **`std::promise`/`std::future`** manually to pass a value (or exception) from a producer thread to a consumer thread.
- Use **`std::packaged_task`** to wrap a callable so its result is delivered through a future (the building block of a thread pool that returns values).
- Propagate **exceptions across threads** via futures.
- Use `get()`, `wait()`, `wait_for()`, `wait_until()`, and `future_status`.
- Use **`std::shared_future`** for multiple consumers of one result.
- Avoid the notorious **`std::async` destructor-blocks** gotcha and the **double-`get()`** error.

---

## 2. Prerequisites

- **Ch 38 (threads):** you know a raw thread has no built-in return channel — this chapter *is* the return channel.
- **Ch 39 (mutex/cv):** futures are, conceptually, a mutex + condition variable + storage bundled behind a clean API. Understanding the manual version makes futures click.
- **Exceptions:** how `throw`/`catch` and `std::exception_ptr` work.
- **Move semantics (Ch 11/35):** `std::future`, `std::promise`, and `std::packaged_task` are **move-only**.
- **Lambdas (Ch 27):** tasks are usually lambdas.

Compile everything with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file && ./file
```

---

## 3. Intuition & Real-World Analogy

### The problem this solves

In Ch 38 we saw that `std::thread` **discards** its callable's return value; to get a result out you had to share a variable and `join()`. In Ch 39 we saw how to hand data between threads safely with a mutex + condition variable + a flag — but writing that boilerplate for *every* "compute X on another thread and give it back" is tedious and error-prone.

**Futures and promises** package that pattern into a **one-shot, type-safe, thread-safe channel**:

- One side (the **promise** / the task) eventually **produces** a value (or an exception).
- The other side (the **future**) **waits for and retrieves** it.

### Analogy: the coffee-shop order ticket

You order a coffee. You don't stand frozen at the counter watching the barista — that would be **blocking immediately**. Instead:

- The barista hands you a **ticket with a number** — that's the **`future`**. It's a *claim on a result that isn't ready yet*.
- You go sit down and do other things (your thread keeps working).
- The barista makes your coffee (the task runs, maybe on another thread).
- When you want the coffee, you take your ticket to the counter and **redeem it** — `future.get()`. If it's ready, you get it immediately; if not, you **wait** there until it is.
- The barista's side — the obligation to eventually **fulfill** the order — is the **`promise`**. When the coffee is done, the barista **`set_value`**s it into the shared slot; the ticket now redeems successfully.
- If the espresso machine explodes, the barista puts an **"out of order" note** on your ticket (`set_exception`); when you redeem it, you get the bad news (the exception is re-thrown at `get()`).

Key properties this analogy captures:
- **One-shot:** one ticket, one coffee. You can `get()` a `future` exactly once.
- **Decoupled timing:** producing and consuming happen on their own schedules; the future bridges them.
- **Errors travel with the result:** the same channel carries a value *or* an exception.

### Why these exist

`std::async`/`future`/`promise` (C++11) raise the abstraction level from "manage threads and locks yourself" to "**express a task, get back a handle to its eventual result.**" This is safer (no forgotten join, exceptions propagate) and more composable than raw threads for the common "compute-and-return" case.

---

## 4. Complete Explanation (Theory)

### 4.1 The Problem: Getting a Result Out of a Thread

Three needs when offloading work:
1. **Retrieve the return value** once it's ready.
2. **Wait** for completion (and know *when* it's done).
3. **Receive any exception** the task threw, on the waiting side.

Raw `std::thread` handles none of these directly. The `<future>` facilities handle all three.

### 4.2 The Shared State

Underlying every future/promise pair is a heap-allocated **shared state** object that holds:

- storage for the result value **or** a stored exception (`std::exception_ptr`),
- a **ready** flag,
- synchronization (mutex + condition variable internally) so the consumer can block until ready and see the result safely.

The **promise side** (or the task) writes the result into the shared state and marks it ready. The **future side** reads it. Both refer to the same shared state; ownership is reference-counted so it lives until both sides are done. The synchronization inside the shared state establishes a **happens-before** relationship (Ch 41): whatever the producer computed is safely visible to the consumer after `get()`.

### 4.3 `std::future<T>`

A `std::future<T>` (header `<future>`) is the **consuming** endpoint — a handle to a result that will *eventually* be available.

- **`get()`** — blocks until the result is ready, then **moves it out** and returns it. If the shared state holds an exception, `get()` **re-throws** it. **Can be called only once** — after `get()`, the future is invalid (`valid() == false`). Calling `get()` twice throws `std::future_error` (`future_already_retrieved`).
- **`wait()`** — blocks until ready but does **not** retrieve; you can then `get()`.
- **`valid()`** — is this future associated with a shared state (i.e., can you still `get()`)?
- **`wait_for` / `wait_until`** — timed waits (see 4.8).

A `future` is **move-only** (you can't copy a claim on a single result — see `shared_future` for the multi-consumer case).

You obtain a `future` from `std::async`, `std::promise::get_future()`, or `std::packaged_task::get_future()`.

### 4.4 `std::promise<T>`

A `std::promise<T>` is the **producing** endpoint you control **manually**. You:

1. Create a `promise`.
2. Get its `future` **once** via `get_future()`.
3. Hand the `promise` to a producer thread.
4. The producer calls **`set_value(v)`** (or **`set_exception(eptr)`**) exactly once. This makes the shared state ready and unblocks the consumer's `get()`.

```cpp
std::promise<int> p;
std::future<int> f = p.get_future();
std::thread producer([pr = std::move(p)]() mutable {
    pr.set_value(42);            // fulfill
});
int result = f.get();            // 42 (blocks until set)
producer.join();
```

Rules:
- **Set the value/exception exactly once.** Setting twice throws `promise_already_satisfied`.
- If a `promise` is **destroyed without setting** anything, the shared state is made ready with a `std::future_error` of code `broken_promise`, which `get()` then throws. (So a consumer never hangs forever just because the producer forgot — it gets an exception instead.)
- `promise` is **move-only**; move it into the producer.

`std::promise<void>` is valid — a pure "signal completion" channel (`set_value()` with no argument). `std::promise<T&>` passes a reference.

### 4.5 `std::async` and Launch Policies

`std::async` is the **highest-level** facility: give it a callable (and args), get back a `std::future` for its result. It *may* run the callable on a new thread.

```cpp
std::future<int> f = std::async(std::launch::async, []{ return 6 * 7; });
int r = f.get();   // 42
```

The **launch policy** (first argument) controls *how/when* it runs:

- **`std::launch::async`** — run the task on a **new thread**, starting (conceptually) immediately, asynchronously.
- **`std::launch::deferred`** — do **not** start now. The task runs **lazily, synchronously, on the calling thread, at the moment `get()`/`wait()` is first called**. If you never call `get()`, it never runs.
- **`std::launch::async | std::launch::deferred`** (the **default** when you omit the policy) — the implementation **chooses** either behavior. This is the source of much confusion: with the default policy you don't know whether it ran on another thread or was deferred.

> **Interview-critical:** `std::async(f)` (no policy) uses `async|deferred`, so **it might not run concurrently at all** — the runtime may defer it. If you *need* concurrency, pass `std::launch::async` explicitly. If you *need* laziness, pass `std::launch::deferred`.

### 4.6 `std::packaged_task<Sig>`

A `std::packaged_task<R(Args...)>` **wraps a callable** so that invoking it stores the result in a shared state accessible through a `future`. Unlike `async`, a `packaged_task` **does not run itself** — *you* decide when and on which thread to invoke it. This makes it the natural unit of work for a **thread pool** or a custom scheduler.

```cpp
std::packaged_task<int(int,int)> task([](int a,int b){ return a+b; });
std::future<int> f = task.get_future();
std::thread t(std::move(task), 2, 3);   // invoke it on another thread
t.join();
int r = f.get();                        // 5
```

Think of the relationship:

- `promise` = you set the value by hand.
- `packaged_task` = the value is set automatically by *running the wrapped callable* (which internally uses a promise).
- `async` = a `packaged_task` **plus** the decision to run it (on a thread or deferred), handed to you as just a future.

`packaged_task` is **move-only** and can be **reset** (`reset()`) to reuse with a fresh shared state.

### 4.7 Exceptions Across Threads

This is a headline feature. If a task run via `async`/`packaged_task` **throws**, the exception is captured into the shared state as a `std::exception_ptr`. When the consumer calls `future.get()`, the exception is **re-thrown** in the consumer's thread. No `std::terminate()`, no manual plumbing.

```cpp
auto f = std::async(std::launch::async, []() -> int {
    throw std::runtime_error("boom");
});
try {
    f.get();
} catch (const std::exception& e) {
    // e.what() == "boom"  — thrown here, in the consumer
}
```

With a manual `promise`, you do this yourself:

```cpp
try { /* work */ p.set_value(result); }
catch (...) { p.set_exception(std::current_exception()); }
```

`std::current_exception()` captures the in-flight exception into an `exception_ptr`; `set_exception` stores it; `get()` re-throws it later.

### 4.8 `wait`, `wait_for`, `wait_until`, `future_status`

- **`wait()`** — block until ready.
- **`wait_for(duration)`** / **`wait_until(time_point)`** — block up to a timeout; return a **`std::future_status`**:
  - `future_status::ready` — result is available.
  - `future_status::timeout` — the wait timed out (not ready yet).
  - `future_status::deferred` — the task is `deferred` and hasn't run (it will run when you `get()`).

This lets you **poll** or implement timeouts:

```cpp
if (f.wait_for(std::chrono::milliseconds(100)) == std::future_status::ready)
    use(f.get());
else
    /* still working; do something else or give up */;
```

> **Note:** for a `deferred` task, `wait_for` returns `deferred` immediately (it doesn't run the task); the task only runs on `get()` or `wait()`.

### 4.9 `std::shared_future<T>`

A `std::future` gives its result to **one** consumer (`get()` moves it out, once). If **multiple** threads need the *same* result, convert to a **`std::shared_future<T>`** via `f.share()` (or construct from a `future`). A `shared_future` is **copyable**, and its `get()` returns a `const&` (or copy) and can be called **many times, from many threads**.

```cpp
std::shared_future<int> sf = std::async(std::launch::async, []{ return 42; }).share();
auto a = std::async(std::launch::async, [sf]{ return sf.get() + 1; });  // 43
auto b = std::async(std::launch::async, [sf]{ return sf.get() + 2; });  // 44
```

Use it for "compute once, broadcast to many waiters" (config load, one-time expensive result consumed by several workers).

### 4.10 The `std::async` Destructor Gotcha

A `std::future` returned by **`std::async`** has a special, surprising rule: **its destructor *blocks* until the async task completes** (it "joins"). This is unlike futures from `promise`/`packaged_task`, whose destructors do **not** block.

Consequence — this loop is **not** concurrent:

```cpp
for (int i = 0; i < 4; ++i)
    std::async(std::launch::async, work);   // temporary future destroyed at ';'
    // each iteration BLOCKS here until `work` finishes → fully sequential!
```

Because each temporary `future` is destroyed at the end of the full expression, and that destructor waits, the four tasks run **one after another**. To get concurrency you must **keep the futures alive** in a container:

```cpp
std::vector<std::future<void>> fs;
for (int i = 0; i < 4; ++i)
    fs.push_back(std::async(std::launch::async, work));   // now all run concurrently
// destructors (which block) run when `fs` is destroyed — after all launched
```

This is one of the most common `std::async` interview "gotchas."

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The future/promise channel

```text
      producer thread                         consumer thread
   ┌───────────────────┐                   ┌───────────────────┐
   │ promise<int> p    │                   │ future<int> f     │
   │  p.set_value(42) ─┼───► SHARED STATE ◄─┼── f.get()  (waits)│
   │  (or set_exception)│    [ value | exc ]│    returns 42     │
   └───────────────────┘    [ ready flag  ] └───────────────────┘
                            [ mutex + cv   ]
        one-shot: set once, get once (future). get() re-throws stored exc.
```

### 5.2 The three tools compared

```text
  promise        : YOU set the value by hand.           p.set_value(x)
  packaged_task  : value set by RUNNING the callable.   task(args) → future ready
  async          : packaged_task + runs it for you.     std::async(f) → future
```

### 5.3 Launch policies

```text
 std::launch::async     → new thread, runs concurrently now
 std::launch::deferred  → runs LAZILY on the caller's thread at get()/wait()
 default (async|deferred)→ implementation CHOOSES (may defer!) ← beware
```

### 5.4 Exception flow

```text
 task: throw ──► captured as exception_ptr in shared state
                          │
 consumer: f.get() ───────┘──► exception RE-THROWN here (catch it)
```

### 5.5 The `async` destructor trap

```text
 BAD (sequential):                    GOOD (concurrent):
   async(work);  // temp future        vector<future> fs;
   // ~future BLOCKS until work done    fs.push_back(async(work));
   async(work);  // next, only after    fs.push_back(async(work));
   ...                                  // all launched; block later at fs' end
```

### 5.6 future vs shared_future

```text
 future<T>        : move-only, get() ONCE, one consumer.
 shared_future<T> : copyable, get() MANY times, many consumers (broadcast).
   f.share() ──► shared_future usable from multiple threads.
```

---

## 6. Syntax Reference

```cpp
#include <future>
#include <chrono>

// --- async (highest level) ---
std::future<int> f1 = std::async(std::launch::async,    fn, args...);  // concurrent
std::future<int> f2 = std::async(std::launch::deferred, fn, args...);  // lazy on get()
std::future<int> f3 = std::async(fn, args...);   // default = async|deferred (may defer!)

// --- retrieve / wait ---
int r = f1.get();                 // blocks, moves result out, RE-THROWS stored exception
f1.wait();                        // blocks, doesn't retrieve
bool ok = f1.valid();             // still associated with a shared state?
auto s = f1.wait_for(std::chrono::milliseconds(50));   // future_status
// s == std::future_status::ready | timeout | deferred
auto s2 = f1.wait_until(deadline);

// --- promise (manual producer) ---
std::promise<int> p;
std::future<int>  f = p.get_future();     // get the future ONCE
p.set_value(42);                           // fulfill (once)
p.set_exception(std::current_exception()); // or deliver an exception
std::promise<void> psig;                   // pure signal; psig.set_value();

// --- packaged_task (wrap a callable; you run it) ---
std::packaged_task<int(int,int)> task(fn);
std::future<int> tf = task.get_future();
task(2, 3);                        // run in-place ...
std::thread t(std::move(task), 2, 3);   // ... or on another thread (move it)
task.reset();                      // reuse with a fresh shared state

// --- shared_future (many consumers) ---
std::shared_future<int> sf = f1.share();   // f1 now invalid; sf copyable
int a = sf.get();                          // can call get() repeatedly/from many threads
```

---

## 7. Worked Examples (Copyable, Compilable)

> All compile with `g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread <file>.cpp -o out`.

### Example 1 — `std::async` for a result

```cpp
// ex1_async.cpp
#include <iostream>
#include <future>

long long fib(int n) {              // intentionally naive to be "work"
    return n < 2 ? n : fib(n-1) + fib(n-2);
}

int main() {
    std::future<long long> f = std::async(std::launch::async, fib, 30);
    std::cout << "computing on another thread...\n";
    std::cout << "fib(30) = " << f.get() << '\n';    // blocks until ready
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex1_async.cpp -o ex1 && ./ex1
```

Expected output (deterministic values; the first line prints while `fib` may still be computing):

```text
computing on another thread...
fib(30) = 832040
```

### Example 2 — `promise`/`future` handoff

```cpp
// ex2_promise.cpp
#include <iostream>
#include <future>
#include <thread>

int main() {
    std::promise<int> p;
    std::future<int> f = p.get_future();

    std::thread producer([pr = std::move(p)]() mutable {
        // ... compute ...
        pr.set_value(7 * 6);        // fulfill the promise
    });

    std::cout << "result = " << f.get() << '\n';   // blocks until set_value
    producer.join();
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex2_promise.cpp -o ex2 && ./ex2
```

Expected output:

```text
result = 42
```

### Example 3 — Exception across threads

```cpp
// ex3_exception.cpp
#include <iostream>
#include <future>
#include <stdexcept>

int mightFail(bool fail) {
    if (fail) throw std::runtime_error("computation failed");
    return 100;
}

int main() {
    auto f = std::async(std::launch::async, mightFail, true);
    try {
        int r = f.get();            // re-throws the exception here
        std::cout << "got " << r << '\n';
    } catch (const std::exception& e) {
        std::cout << "caught: " << e.what() << '\n';
    }
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex3_exception.cpp -o ex3 && ./ex3
```

Expected output:

```text
caught: computation failed
```

### Example 4 — `packaged_task` run on a chosen thread

```cpp
// ex4_packaged.cpp
#include <iostream>
#include <future>
#include <thread>

int main() {
    std::packaged_task<int(int,int)> task([](int a, int b){ return a * b; });
    std::future<int> f = task.get_future();

    std::thread worker(std::move(task), 6, 7);   // WE decide where it runs
    worker.join();

    std::cout << "6 * 7 = " << f.get() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex4_packaged.cpp -o ex4 && ./ex4
```

Expected output:

```text
6 * 7 = 42
```

### Example 5 — `wait_for` with a timeout / polling

```cpp
// ex5_timeout.cpp
#include <iostream>
#include <future>
#include <thread>
#include <chrono>

int main() {
    auto f = std::async(std::launch::async, []{
        std::this_thread::sleep_for(std::chrono::milliseconds(120));
        return 42;
    });

    while (f.wait_for(std::chrono::milliseconds(50)) != std::future_status::ready)
        std::cout << "still working...\n";

    std::cout << "done: " << f.get() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex5_timeout.cpp -o ex5 && ./ex5
```

Expected output (the number of "still working..." lines is timing-dependent — roughly 2, since 120 ms / 50 ms ≈ 2 checks before ready):

```text
still working...
still working...
done: 42
```

### Example 6 — Launch policy difference (async vs deferred)

```cpp
// ex6_policy.cpp
#include <iostream>
#include <future>
#include <thread>

int main() {
    auto tidTask = []{ return std::this_thread::get_id(); };

    auto fa = std::async(std::launch::async,    tidTask);   // runs on a new thread
    auto fd = std::async(std::launch::deferred, tidTask);   // runs on THIS thread at get()

    std::cout << "main   : " << std::this_thread::get_id() << '\n';
    std::cout << "async  : " << fa.get() << " (differs from main)\n";
    std::cout << "deferred: " << fd.get() << " (equals main)\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex6_policy.cpp -o ex6 && ./ex6
```

Expected output (ids are platform-specific; the *relationship* is guaranteed: `async` id differs from main, `deferred` id equals main):

```text
main   : 140111...
async  : 140110... (differs from main)
deferred: 140111... (equals main)
```

### Example 7 — `shared_future` broadcast to many

```cpp
// ex7_shared.cpp
#include <iostream>
#include <future>
#include <vector>

int main() {
    std::promise<int> p;
    std::shared_future<int> sf = p.get_future().share();

    std::vector<std::future<int>> results;
    for (int i = 0; i < 3; ++i)
        results.push_back(std::async(std::launch::async, [sf, i]{
            return sf.get() + i;          // all three read the SAME result
        }));

    p.set_value(100);                     // broadcast to all waiters

    for (auto& r : results) std::cout << r.get() << ' ';
    std::cout << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex7_shared.cpp -o ex7 && ./ex7
```

Expected output (the three values are 100+0, 100+1, 100+2; **order may vary** because the three `results` futures complete independently, but with `results` iterated in order the printed order is 100, 101, 102):

```text
100 101 102
```

### Example 8 — The `async` destructor trap (and the fix)

```cpp
// ex8_trap.cpp
#include <iostream>
#include <future>
#include <thread>
#include <chrono>
#include <vector>

int main() {
    using clk = std::chrono::steady_clock;
    auto work = []{ std::this_thread::sleep_for(std::chrono::milliseconds(100)); };

    // FIX: keep futures alive → concurrent
    auto t0 = clk::now();
    {
        std::vector<std::future<void>> fs;
        for (int i = 0; i < 4; ++i)
            fs.push_back(std::async(std::launch::async, work));
    }   // ~4 futures block here, but all 4 already ran concurrently
    auto t1 = clk::now();
    std::cout << "concurrent 4x100ms took ~"
              << std::chrono::duration_cast<std::chrono::milliseconds>(t1 - t0).count()
              << " ms (expect ~100)\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex8_trap.cpp -o ex8 && ./ex8
```

Expected output (≈100 ms because the four sleeps overlap; the *buggy* version — destroying each temporary future immediately — would take ≈400 ms):

```text
concurrent 4x100ms took ~10x ms (expect ~100)
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 2** (`promise`/`future`).

1. `std::promise<int> p;` — allocates a **shared state** (heap object with: empty value slot, not-ready flag, internal mutex+cv). `p` refers to it as the *producer* side.
2. `std::future<int> f = p.get_future();` — `f` now refers to the **same** shared state as the *consumer* side. (Calling `get_future()` again would throw `future_already_retrieved`.)
3. `std::thread producer([pr = std::move(p)]() mutable { ... });` — we **move** the promise into the lambda (promises are move-only). The original `p` is now empty; the thread owns the producer end. A new OS thread starts.
4. `f.get();` runs on `main`. The shared state isn't ready yet → `main` **blocks** on the shared state's internal condition variable.
5. Inside the producer thread: `pr.set_value(42)` writes `42` into the shared state's value slot, sets the **ready** flag under the internal mutex, and notifies the cv.
6. `main`'s blocked `get()` wakes, sees ready, **moves out** the value `42`, and returns it. The internal synchronization guarantees the write is visible (happens-before). `f` is now invalid (`valid()==false`).
7. `producer.join();` — reap the thread. (The set already happened; join just cleans up the thread handle.)

**What if the producer had thrown instead of setting?** If it did `pr.set_exception(std::current_exception())`, then step 6's `get()` would **re-throw** that exception in `main` instead of returning `42`. **What if the producer thread ended without calling either?** The `promise`'s destructor makes the shared state ready with a `broken_promise` error, so `get()` throws `std::future_error` rather than hanging forever.

**Why is this data-race-free?** The shared state's internal mutex/cv order the producer's write **before** the consumer's read (`set_value` happens-before `get()` returns). This is the same guarantee a hand-written mutex+cv+flag gives (Ch 39) — futures just package it.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (pre-C++11) | Modern (C++11 → C++20) |
|--------|--------------------|--------------------------|
| Return value from a thread | Shared variable + manual mutex/cv + join | `std::future` via `async`/`promise`/`packaged_task` |
| Cross-thread exception | Manual: store an error code/flag, check it | `set_exception` / captured and re-thrown at `get()` |
| Task abstraction | Function pointer + `void*` | `packaged_task<Sig>`, any callable |
| Launch decision | Manual thread creation | `std::async` launch policies |
| Waiting with timeout | `pthread_cond_timedwait` by hand | `future::wait_for` / `wait_until` |
| Broadcast one result to many | Roll your own | `std::shared_future` |
| Composing async work | Ad hoc | Still limited in C++20; **`std::future` has no `.then`** — full continuations/`when_all` await **executors** (proposed, not in C++20). Coroutines (Ch 37) + libraries fill the gap. |

Modern note: the C++ committee has long planned richer async composition (continuations `.then()`, `when_all`, `when_any`) via the **Networking/Executors** work; as of C++20 these are **not** standard. For real async pipelines today, people use coroutines (Ch 37), or libraries like Folly, Boost.Asio, HPX, or Seastar. Interviewers may ask "what's missing from `std::future`?" — the answer is **continuations / composition**.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Future type | `std::future`/`shared_future` | none (roll your own) | `Future`, `CompletableFuture` | `std::future::Future` (trait, lazy) | `concurrent.futures.Future`, `asyncio.Future` |
| Producer | `std::promise` / task | — | `CompletableFuture.complete()` | executor/`async fn` | `Executor.submit`, `loop.create_future` |
| Run helper | `std::async` | — | `ExecutorService.submit` | `tokio::spawn` / runtime | `ThreadPoolExecutor.submit`, `asyncio.create_task` |
| Continuations (`.then`) | **No** (until executors) | — | **Yes** (`thenApply`, `thenCompose`) | **Yes** (`.await`, combinators) | **Yes** (`await`, `add_done_callback`) |
| Exception delivery | re-thrown at `get()` | — | thrown at `get()` (`ExecutionException`) | `Result`/panic propagation | raised at `result()` |
| Eager vs lazy | `async` eager; `deferred` lazy | — | eager (submitted) | **lazy** (poll-driven) | task eager; coroutine lazy until awaited |
| Multiple consumers | `shared_future` | — | `CompletableFuture` (shareable) | `Shared` futures | shareable Future |

**Big picture:** C++ `std::future` is a solid *one-shot value channel* but lacks built-in composition — a notable gap versus Java's `CompletableFuture`, JavaScript's Promises, or Rust's `async`/`.await`. Rust futures are notably **lazy** (do nothing until polled/awaited), unlike C++ `async`'s eager thread. Python splits into thread-pool futures and `asyncio` coroutine futures.

---

## 11. Compiler Behavior & Memory Implications

- **Heap allocation.** The **shared state** is dynamically allocated (typically one heap allocation per `async`/`promise`/`packaged_task`). This is why futures aren't free: creating thousands of tiny async tasks incurs thousands of allocations plus the synchronization objects.
- **Move-only types.** `future`, `promise`, `packaged_task` all delete their copy operations and define moves — they *own* a reference to the shared state. Moving transfers that ownership; the moved-from object becomes empty (`valid()==false` for a future). `shared_future` is copyable (shares ownership, ref-counted).
- **Internal synchronization.** The shared state contains a mutex + condition variable (or equivalent) — the same primitives from Ch 39. `set_value`/`set_exception` acquire the internal lock, store, set ready, and notify; `get()`/`wait()` block on the cv. The store→load ordering gives the **happens-before** guarantee (Ch 41).
- **`std::async` thread management.** With `launch::async`, the implementation creates a thread (or, in some implementations, may use an internal pool — the standard permits either, but most just create a thread). The special **blocking destructor** of an `async`-produced future is mandated by the standard (`[futures.async]`).
- **`sizeof`.** These objects are small (a pointer/handful of bytes to the shared state); the weight is in the heap-allocated shared state, not the handle.

---

## 12. Performance Considerations

- **`std::async` per-task overhead.** Each `launch::async` call may spawn a thread **and** allocate a shared state — expensive for fine-grained tasks. For many small tasks, a **thread pool** with `packaged_task` (submit once, reuse threads) is far cheaper than `async`-per-task.
- **The default policy pitfall is also a perf pitfall.** With the default `async|deferred`, the runtime *might defer*, so your "parallel" work silently runs serially on `get()`. Always specify `launch::async` when you need parallelism.
- **The destructor-blocks trap** (4.10) can accidentally serialize a loop of `async` calls, turning intended parallelism into sequential execution — a correctness *and* performance bug. Keep futures alive.
- **`get()` moves the result** — for large results this is a move (cheap for movable types), not a copy. Prefer movable result types.
- **`shared_future`** adds reference counting and returns by const-ref; fine for broadcast, slightly heavier than `future`.
- **When to prefer raw threads / pools:** if you're launching a bounded, known set of long-running workers, a pool (Ch 39/42) with your own queue gives more control and less per-task overhead than `async`.
- **Measure** with `std::chrono::steady_clock`; watch out that a "parallel" section that's really deferred will look suspiciously like the serial time.

---

## 13. Common Mistakes

- **Calling `get()` twice** on a `std::future` → `std::future_error(future_already_retrieved)`. *Fix:* store the result in a variable, or use `shared_future` for multiple reads.
- **Relying on the default launch policy for parallelism** → the task may be **deferred** and run serially at `get()`. *Fix:* pass `std::launch::async` explicitly.
- **The `async` destructor trap** → `std::async(...)` as a discarded temporary blocks immediately; loops become sequential. *Fix:* keep the futures in a container.
- **Forgetting the producer might not set** → with a manual `promise`, if the producer path exits without `set_value`/`set_exception`, `get()` throws `broken_promise`. *Fix:* ensure exactly one set on all paths (RAII/try-catch).
- **Setting a promise twice** → `promise_already_satisfied`. *Fix:* set exactly once.
- **Ignoring exceptions** → an exception stored in the future is only observed at `get()`; if you never `get()`, you never learn it failed (though the destructor of an `async` future still waits). *Fix:* always `get()` (in a try/catch) results you care about.
- **Not catching at `get()`** → the re-thrown exception propagates and can terminate. *Fix:* wrap `get()` in try/catch when the task can throw.
- **Moving a `future`/`promise` then using the moved-from object** → it's invalid. *Fix:* only use the destination.
- **Assuming `wait_for` runs a deferred task** → it returns `future_status::deferred` without running it. *Fix:* call `get()`/`wait()` to run a deferred task.
- **Using `std::async` when you need a persistent worker pool** → overhead and lifetime surprises. *Fix:* build/reuse a pool with `packaged_task`.

---

## 14. Best Practices & Coding Standards

- **Prefer `std::async` (with an explicit `std::launch::async`) for one-off "compute and return" tasks** — it handles threading, results, and exceptions cleanly. *(Core Guidelines CP.61 flavor: prefer higher-level tools.)*
- **Always specify the launch policy** unless you *want* the implementation to choose; if you need concurrency, `std::launch::async`; if you need laziness, `std::launch::deferred`.
- **Keep `async` futures alive** for the duration you want the work to run; don't discard the temporary.
- **Use `packaged_task` as the task unit inside a thread pool** (submit → run on a worker → deliver via future).
- **Use `promise` when you control the producer manually** (e.g., a callback-based API, an event that fulfills the value).
- **Always `get()` results in a try/catch** if the task can throw; the exception surfaces at `get()`.
- **Use `shared_future` for one-to-many** result distribution; use `future` for one-to-one.
- **Don't build async pipelines on `std::future` alone** (no `.then` in C++20) — use coroutines (Ch 37) or a library for composition.
- **Ensure exactly one `set_value`/`set_exception` per promise**, on every control-flow path.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"How do you get a return value (and exceptions) out of a thread?"* — `future`/`promise`/`async`; exceptions re-thrown at `get()`.
- *"What's the difference between `future`, `promise`, `packaged_task`, and `async`?"* — consumer end / manual producer / wrapped-callable-that-sets / run-it-for-you. (The 4.6 relationship diagram.)
- *"What launch policies does `async` have, and what's the default?"* — `async`, `deferred`, and default `async|deferred` (may defer!). Very common trap question.
- *"Why might `std::async` in a loop not run in parallel?"* — the blocking destructor of the temporary future.
- *"How do you wait with a timeout?"* — `wait_for`/`wait_until` + `future_status`.
- *"Difference between `future` and `shared_future`?"* — one-shot single consumer vs copyable multi-consumer.
- *"What's missing from `std::future`?"* — continuations/composition (`.then`, `when_all`) — deferred to executors; use coroutines/libraries.

**Real industry usage:**

- **Task-based parallelism:** offload a computation and continue; collect results later (`async` + `get`).
- **Thread pools / job systems** (game engines, render farms, servers): `packaged_task` queued to workers, callers hold futures.
- **Async I/O and RPC:** a `promise` fulfilled by a completion callback when a network/disk operation finishes (common in Asio-style code).
- **One-time expensive results** shared across workers via `shared_future` (config, compiled artifacts).
- Many large systems eventually outgrow `std::future` and adopt **coroutines** or dedicated executor libraries for composition — but futures remain the vocabulary type for "a value that isn't ready yet."

---

## 16. FAQs

**Q: `future` vs `promise` — which end is which?**
A: `promise` is the **producer** end (you set the value/exception). `future` is the **consumer** end (you wait for and get it). One shared state links them.

**Q: When would I use `promise` directly instead of `async`?**
A: When *you* control when/how the value is produced — e.g., a value that arrives via a callback, an event, or a different subsystem — rather than a self-contained callable you can hand to `async`.

**Q: What's `packaged_task` for, if `async` exists?**
A: `packaged_task` separates *"wrap a callable so it delivers via a future"* from *"decide when/where to run it."* That separation is exactly what a **thread pool** needs.

**Q: Why did my `std::async` calls run one at a time?**
A: Either you used the default policy and the runtime deferred them, or you discarded the futures as temporaries whose blocking destructors serialized the loop. Use `launch::async` and keep the futures alive.

**Q: Can I call `get()` more than once?**
A: On a `std::future`, no (it throws after the first). Use `std::shared_future` if multiple reads/consumers are needed.

**Q: What happens if the promise is destroyed without setting a value?**
A: The future's shared state becomes ready with a `broken_promise` error; `get()` throws `std::future_error` instead of hanging.

**Q: Does `wait_for` run a `deferred` task?**
A: No. It returns `future_status::deferred`. A deferred task runs only when you call `get()` or `wait()`.

**Q: Can futures be composed (`.then`)?**
A: Not in standard C++20. Use coroutines (Ch 37) or libraries (Asio, Folly, HPX). Executors/continuations are proposed for a later standard.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Compile with `-std=c++20 -Wall -Wextra -Wpedantic -pthread`.

### 17.1 Multiple Choice (20)

1. A `std::future<T>::get()` can be called:
   A) Any number of times B) Exactly once (on `future`) C) Only before `wait()` D) Never
2. Which end **produces** the value?
   A) `future` B) `promise` C) `shared_future` D) `future_status`
3. The default launch policy of `std::async(f)` is:
   A) `async` B) `deferred` C) `async | deferred` D) none
4. `std::launch::deferred` runs the task:
   A) On a new thread immediately B) Lazily on the caller at `get()`/`wait()` C) Never D) In the destructor
5. An exception thrown by an async task is:
   A) Lost B) Re-thrown at `get()` C) Calls terminate D) Stored in errno
6. `std::packaged_task` differs from `std::async` in that it:
   A) Runs itself B) Does not run itself; you invoke it C) Can't return values D) Ignores exceptions
7. Which is copyable?
   A) `std::future` B) `std::promise` C) `std::packaged_task` D) `std::shared_future`
8. `future::wait_for` returns:
   A) The value B) `future_status` C) `bool` D) `void`
9. Destroying a `future` returned by `std::async` (async policy):
   A) Does nothing B) Blocks until the task completes C) Cancels the task D) Throws
10. Destroying a `future` from a `promise`:
    A) Blocks B) Does not block C) Throws D) Cancels
11. Calling `promise::set_value` twice:
    A) Is fine B) Throws `promise_already_satisfied` C) Overwrites D) Blocks
12. If a promise is destroyed without setting, `get()`:
    A) Hangs forever B) Returns 0 C) Throws `broken_promise` D) Returns garbage
13. To broadcast one result to many threads use:
    A) `future` B) `promise<void>` C) `shared_future` D) `packaged_task`
14. `std::promise<void>` is used for:
    A) Errors only B) A pure completion signal C) Nothing D) Copying
15. `std::async(std::launch::async, f)` guarantees:
    A) Lazy execution B) Execution on a new thread C) No exceptions D) One allocation-free call
16. `future_status::deferred` from `wait_for` means:
    A) Ready B) Timed out C) Task is deferred, not run yet D) Error
17. Which best models a thread-pool work unit that returns a value?
    A) `std::thread` B) `std::promise` C) `std::packaged_task` D) `std::mutex`
18. After `auto sf = f.share();`, `f` is:
    A) Still valid B) Invalid C) A promise D) A packaged_task
19. `std::future` is:
    A) Copyable B) Move-only C) Neither D) Both
20. What's NOT part of standard C++20 futures?
    A) `get()` B) `wait_for` C) `.then()` continuations D) `share()`

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <future>
int main(){ auto f=std::async(std::launch::async,[]{return 21*2;}); std::cout<<f.get(); }
```
2.
```cpp
#include <iostream>
#include <future>
int main(){
    auto f=std::async(std::launch::async,[]{return 5;});
    std::cout<<f.get();
    std::cout<<f.get();   // second get()
}
```
3.
```cpp
#include <iostream>
#include <future>
int main(){
    std::promise<int> p; auto f=p.get_future();
    p.set_value(9);
    std::cout<<f.get();
}
```
4.
```cpp
#include <iostream>
#include <future>
int main(){
    auto f=std::async(std::launch::async,[]()->int{ throw 42; });
    try{ f.get(); }catch(int e){ std::cout<<"caught "<<e; }
}
```
5.
```cpp
#include <iostream>
#include <future>
#include <thread>
int main(){
    auto f=std::async(std::launch::deferred,[]{ return std::this_thread::get_id(); });
    std::cout << (f.get()==std::this_thread::get_id());
}
```
6.
```cpp
#include <iostream>
#include <future>
int main(){
    std::packaged_task<int()> t([]{return 7;});
    auto f=t.get_future();
    t();
    std::cout<<f.get();
}
```
7.
```cpp
#include <iostream>
#include <future>
int main(){
    std::promise<int> p; auto f=p.get_future();
    // p never set; p destroyed at end of main BEFORE get? 
    // Actually get() called first:
    p.set_value(3);
    auto sf=f.share();
    std::cout<<sf.get()<<sf.get();
}
```
8.
```cpp
#include <iostream>
#include <future>
#include <chrono>
#include <thread>
int main(){
    auto f=std::async(std::launch::async,[]{ 
        std::this_thread::sleep_for(std::chrono::milliseconds(30)); return 1; });
    auto s=f.wait_for(std::chrono::milliseconds(5));
    std::cout << (s==std::future_status::timeout);
}
```
9.
```cpp
#include <iostream>
#include <future>
int main(){
    std::promise<void> p; auto f=p.get_future();
    p.set_value();
    f.wait();
    std::cout<<"signaled";
}
```
10.
```cpp
#include <iostream>
#include <future>
int main(){
    auto f=std::async(std::launch::deferred,[]{ std::cout<<"ran "; return 0; });
    std::cout<<"before ";
    f.get();
}
```

### 17.3 Debugging (10)

1. A loop `for(...) std::async(std::launch::async, work);` is meant to be parallel but runs serially. Why? Fix.
2. `std::async(f)` (no policy) sometimes runs on another thread, sometimes not. Why unpredictable? Fix.
3. `f.get(); ...; f.get();` throws. What error and how to support multiple reads?
4. A manual `promise` producer returns early on error without setting anything; consumer's `get()` throws unexpectedly. Explain and fix.
5. `std::promise<int> p; auto f1=p.get_future(); auto f2=p.get_future();` throws. Why?
6. Task throws, but the program terminates instead of the caller handling it — the future's result is never `get()`-ed. Fix.
7. `std::packaged_task<int(int)> t(f); t(5);` but `auto fut=t.get_future();` is called *after* `t(5)` — still works? Reorder concern?
8. Copying a `std::future` to pass to two functions fails to compile. Fix.
9. `wait_for` on a deferred future always returns `deferred` and the task "never runs." Why, and how to run it?
10. A `promise` moved into a lambda, but code still uses the original `promise` variable afterward → crash/UB. Fix.

### 17.4 Coding (10)

1. Use `std::async` to compute the sum of a large `vector<int>` in 4 parallel chunks; combine the 4 futures' results.
2. Write a `promise`/`future` handshake where a worker signals "done" using `std::promise<void>`.
3. Wrap a division function in a `packaged_task<int(int,int)>`; run it on a thread; catch divide-by-zero via the future.
4. Implement `template<class F> auto run_async(F f)` returning a `std::future` for `f()` using `packaged_task` + `std::thread`.
5. Use `wait_for` to implement "compute with a 200 ms timeout; if not done, print 'timed out'".
6. Use `shared_future` so 3 worker tasks all read a single computed configuration value.
7. Convert a raw-thread "write result to shared variable + join" pattern (from Ch 38) into a clean `std::async` version.
8. Implement `when_all_get(vector<future<int>>)` that blocks and returns a `vector<int>` of all results in order.
9. Write a function that tries a task with `launch::async`, and if `wait_for(0ms)` shows it's still running, prints a progress message every 50 ms until done.
10. Show, by printing thread ids, that `launch::async` uses a different thread and `launch::deferred` uses the caller's thread.

### 17.5 Advanced Coding (5)

1. Build a **thread pool** whose `submit(callable, args...)` returns a `std::future<ReturnType>`. Internally wrap the call in a `std::packaged_task`, push it onto a blocking queue, and let workers run it. (Combines Ch 39's queue + this chapter.)
2. Implement a minimal `future::then`-like continuation: `template<class T, class F> auto then(std::future<T> f, F cont)` that returns a new `future` computing `cont(f.get())` on another thread. Discuss why this is limited vs real executors.
3. Implement `when_any` for `std::vector<std::future<int>>`: return the index and value of the first future to become ready (poll with `wait_for(0)`), and discuss the busy-poll drawback vs a proper design.
4. Use `std::promise` to adapt a **callback-based API** (a function that calls `cb(result)` later on some thread) into a `std::future<result>`.
5. Demonstrate the `async` destructor-blocks behavior *quantitatively*: time a loop that discards temporaries vs one that stores futures, printing both durations and explaining.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain `std::async` launch policies and why the default is dangerous." *Expected: async/deferred/default; default may defer → no concurrency; also destructor-blocks trap.*
2. **(Amazon-style)** "Design a task system where callers submit work and later collect results, with exceptions propagated." *Expected: thread pool + `packaged_task` returning `future`; exceptions re-thrown at `get()`.*
3. **(Bloomberg-style)** "One expensive value is needed by 10 threads. How do you compute it once and share it?" *Expected: `shared_future` (or `call_once` + cached value).*
4. **(Systems-style)** "You have a callback-based network API; the rest of your code wants futures. Bridge them." *Expected: `promise` fulfilled inside the callback; hand the `future` to callers.*
5. **(Design-style)** "Why doesn't `std::future` have `.then()`, and what do you use instead?" *Expected: continuations deferred to executors; use coroutines/libraries; discuss composition gap.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑C, 4‑B, 5‑B, 6‑B, 7‑D, 8‑B, 9‑B, 10‑B, 11‑B, 12‑C, 13‑C, 14‑B, 15‑B, 16‑C, 17‑C, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. **`42`**.
2. Prints `5` then **throws** `std::future_error` (`future_already_retrieved`) on the second `get()` → program aborts if uncaught (so effective output: `5` then a crash).
3. **`9`**.
4. **`caught 42`** — a thrown `int` is captured and re-thrown at `get()`, caught by `catch(int)`.
5. **`1`** (true) — a `deferred` task runs on the **calling** thread at `get()`, so its id equals `main`'s.
6. **`7`**.
7. **`33`** — value set to 3, shared_future `get()` twice both yield 3. (`share()` allows repeated `get()`.)
8. **`1`** (true) — 5 ms wait times out well before the 30 ms task is ready.
9. **`signaled`** — `promise<void>` used purely to signal; `set_value()` then `wait()` returns.
10. **`before ran `** — the deferred task doesn't run until `f.get()`, which happens after "before " prints.

**Debugging:**
1. Each `std::async(...)` returns a **temporary** `future` whose destructor (async policy) **blocks** until the task finishes → serial. *Fix:* store futures in a `std::vector` so they outlive the loop.
2. No policy → default `async|deferred`; the implementation may defer. *Fix:* pass `std::launch::async` for guaranteed concurrency.
3. Second `get()` on a `future` throws `future_already_retrieved`. *Fix:* store the value once, or use `shared_future` for multiple reads.
4. The producer skipped `set_value`/`set_exception`; the promise's destructor made the state ready with `broken_promise`, so `get()` throws that. *Fix:* set a value or exception on all paths (RAII/try-catch around the producer body).
5. `get_future()` can be called **once** per promise; the second call throws `future_already_retrieved`. *Fix:* call `get_future()` once; share via `shared_future` if needed.
6. The exception sits in the shared state; since you never `get()`, you never observe it (and for a `promise`/`packaged_task` future the destructor doesn't re-throw). Actually with `async` policy the destructor waits but still won't throw. *Fix:* call `get()` in a try/catch to observe/handle the exception.
7. It still works: `get_future()` must be called **before** the shared state is consumed, but it can be called before or after invoking as long as it's before `get()` on the result — however best practice is to call `get_future()` **before** running the task to avoid races on setup. Reorder so `get_future()` precedes `t(5)`.
8. `std::future` is move-only. *Fix:* use `std::shared_future` (`f.share()`) and copy that to both functions.
9. `wait_for`/`wait_until` never execute a deferred task; they report `deferred`. *Fix:* call `get()` or `wait()` to force it to run (or launch with `async`).
10. After `std::move`, the original `promise` is empty; using it (e.g., `set_value`) throws/UB. *Fix:* only use the moved-into copy inside the lambda/thread.

**Coding (reference solutions):**

1.
```cpp
#include <iostream>
#include <future>
#include <vector>
#include <numeric>
int main(){
    std::vector<int> v(1'000'000, 1);
    const int k=4; std::size_t chunk=v.size()/k;
    std::vector<std::future<long long>> fs;
    for(int i=0;i<k;++i){
        auto b=v.begin()+i*chunk;
        auto e=(i==k-1)? v.end() : b+chunk;
        fs.push_back(std::async(std::launch::async,[b,e]{
            return std::accumulate(b,e,0LL);
        }));
    }
    long long total=0; for(auto& f:fs) total+=f.get();
    std::cout<<total<<'\n';    // 1000000
}
```
2.
```cpp
#include <iostream>
#include <future>
#include <thread>
int main(){
    std::promise<void> done; auto f=done.get_future();
    std::thread w([pr=std::move(done)]() mutable {
        /* work */ pr.set_value();
    });
    f.wait();                 // wait for the signal
    std::cout<<"worker done\n";
    w.join();
}
```
3.
```cpp
#include <iostream>
#include <future>
#include <thread>
#include <stdexcept>
int divide(int a,int b){ if(b==0) throw std::runtime_error("div by zero"); return a/b; }
int main(){
    std::packaged_task<int(int,int)> t(divide);
    auto f=t.get_future();
    std::thread th(std::move(t), 10, 0);
    th.join();
    try{ std::cout<<f.get(); }catch(const std::exception& e){ std::cout<<e.what(); }
}
```
4.
```cpp
#include <future>
#include <thread>
template<class F>
auto run_async(F f) -> std::future<decltype(f())> {
    std::packaged_task<decltype(f())()> task(std::move(f));
    auto fut = task.get_future();
    std::thread(std::move(task)).detach();   // or manage the thread
    return fut;
}
```
5.
```cpp
#include <iostream>
#include <future>
#include <thread>
#include <chrono>
int main(){
    auto f=std::async(std::launch::async,[]{
        std::this_thread::sleep_for(std::chrono::milliseconds(500)); return 1; });
    if(f.wait_for(std::chrono::milliseconds(200))==std::future_status::ready)
        std::cout<<"result="<<f.get();
    else
        std::cout<<"timed out";     // prints this (500ms > 200ms)
    // NOTE: f's destructor still blocks until the task finishes.
}
```
6.
```cpp
#include <iostream>
#include <future>
#include <vector>
int main(){
    std::promise<int> p;
    std::shared_future<int> cfg = p.get_future().share();
    std::vector<std::future<int>> ws;
    for(int i=0;i<3;++i) ws.push_back(std::async(std::launch::async,[cfg,i]{
        return cfg.get()*10 + i;
    }));
    p.set_value(5);
    for(auto& w:ws) std::cout<<w.get()<<' ';   // 50 51 52
}
```
7.
```cpp
// Ch 38 pattern:  int r=0; std::thread t([&]{ r=compute(); }); t.join(); use(r);
// async version:
#include <future>
int compute();
int main(){
    auto f=std::async(std::launch::async, compute);
    int r=f.get();      // cleaner; also carries exceptions
    (void)r;
}
```
8.
```cpp
#include <future>
#include <vector>
std::vector<int> when_all_get(std::vector<std::future<int>> fs){
    std::vector<int> out; out.reserve(fs.size());
    for(auto& f:fs) out.push_back(f.get());   // in order
    return out;
}
```
9.
```cpp
#include <iostream>
#include <future>
#include <thread>
#include <chrono>
int main(){
    auto f=std::async(std::launch::async,[]{
        std::this_thread::sleep_for(std::chrono::milliseconds(180)); return 99; });
    while(f.wait_for(std::chrono::milliseconds(50))!=std::future_status::ready)
        std::cout<<"working...\n";
    std::cout<<"result "<<f.get()<<'\n';
}
```
10.
```cpp
#include <iostream>
#include <future>
#include <thread>
int main(){
    auto fa=std::async(std::launch::async,   []{ return std::this_thread::get_id(); });
    auto fd=std::async(std::launch::deferred, []{ return std::this_thread::get_id(); });
    std::cout << "async!=main: " << (fa.get()!=std::this_thread::get_id()) << '\n';
    std::cout << "deferred==main: " << (fd.get()==std::this_thread::get_id()) << '\n';
}
```

**Advanced (reference solutions / sketches):**

1. **Value-returning thread pool:**
```cpp
#include <thread>
#include <vector>
#include <queue>
#include <mutex>
#include <condition_variable>
#include <future>
#include <functional>
#include <memory>
#include <type_traits>
class ThreadPool {
    std::vector<std::thread> workers_;
    std::queue<std::function<void()>> tasks_;
    std::mutex m_; std::condition_variable cv_; bool stop_=false;
public:
    explicit ThreadPool(unsigned n){
        for(unsigned i=0;i<n;++i) workers_.emplace_back([this]{
            for(;;){
                std::function<void()> job;
                { std::unique_lock lk(m_);
                  cv_.wait(lk,[this]{return stop_||!tasks_.empty();});
                  if(stop_&&tasks_.empty()) return;
                  job=std::move(tasks_.front()); tasks_.pop(); }
                job();
            }
        });
    }
    template<class F, class... A>
    auto submit(F&& f, A&&... a) -> std::future<std::invoke_result_t<F,A...>> {
        using R = std::invoke_result_t<F,A...>;
        auto task = std::make_shared<std::packaged_task<R()>>(
            std::bind(std::forward<F>(f), std::forward<A>(a)...));
        std::future<R> fut = task->get_future();
        { std::lock_guard lk(m_); tasks_.emplace([task]{ (*task)(); }); }
        cv_.notify_one();
        return fut;
    }
    ~ThreadPool(){
        { std::lock_guard lk(m_); stop_=true; }
        cv_.notify_all();
        for(auto& w:workers_) w.join();
    }
};
// usage: ThreadPool pool(4); auto f = pool.submit([]{return 2+2;}); f.get()==4;
```
(The `shared_ptr<packaged_task>` trick lets us store the move-only task inside a copyable `std::function`.)

2. **Naive `then`:**
```cpp
template<class T, class F>
auto then(std::future<T> f, F cont) -> std::future<decltype(cont(f.get()))> {
    return std::async(std::launch::async,
        [f=std::move(f), cont=std::move(cont)]() mutable {
            return cont(f.get());     // blocks on f, then runs cont
        });
}
```
Limitation: this **blocks a whole thread** waiting on `f` (no real callback-driven continuation). Real executors/coroutines schedule `cont` only *when* `f` completes, without a blocked thread.

3. **`when_any` (busy-poll):**
```cpp
std::pair<size_t,int> when_any(std::vector<std::future<int>>& fs){
    for(;;)
        for(size_t i=0;i<fs.size();++i)
            if(fs[i].wait_for(std::chrono::milliseconds(0))==std::future_status::ready)
                return {i, fs[i].get()};
}
```
Drawback: busy-polling burns CPU; a proper design registers completion callbacks (needs executors / a shared completion cv).

4. **Callback → future:**
```cpp
std::future<int> adapt(){
    auto p = std::make_shared<std::promise<int>>();
    auto f = p->get_future();
    legacy_async_call([p](int result){ p->set_value(result); });  // fulfilled in callback
    return f;
}
```

5. **Quantify destructor-blocks:** time a loop of `for(i){ std::async(async, sleep100ms); }` (temporaries) → ~400 ms for 4 tasks; then `vector<future> v; for(i) v.push_back(async(async,sleep100ms));` → ~100 ms. The difference proves the temporary's destructor serializes the first version.

**Scenario answers:** 1 — Explain the three policies; default is `async|deferred` so the runtime may defer → work runs at `get()` on the caller (no concurrency), plus the temporary-future destructor-blocks trap; always pass `launch::async` when parallelism is required. 2 — A thread pool whose `submit` wraps the call in a `packaged_task` and returns its `future`; callers `get()` results; exceptions re-thrown at `get()`. 3 — `shared_future` (compute once, many `get()`s) or `call_once` caching a value. 4 — Fulfill a `std::promise` inside the callback and return its `future`. 5 — No `.then` in C++20 (continuations pushed to executors); use coroutines (`co_await`) or libraries (Asio/Folly/HPX); the gap is composition/continuations.

---

## 18. Memory Tricks

- **"Promise makes it, Future takes it."** Producer sets; consumer gets.
- **"Ticket = future"** (coffee-shop): a claim you redeem later with `get()`.
- **"async = packaged_task + a runner."** And `packaged_task = promise + a callable that sets it`.
- **"Default policy is a coin flip"** — `async|deferred` may defer. Say `launch::async` to be sure.
- **"Discarded async blocks"** — a temporary `async` future joins in its destructor → keep it alive for parallelism.
- **"get() once; share() for many."**
- **"Exceptions ride the future"** — thrown again at `get()`.
- **"deferred runs on YOU, async runs elsewhere."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Futures and promises turn "compute something on another thread and get the result (or the error) back" into a clean, one-shot, thread-safe channel built on a shared state. A **`std::promise<T>`** is the producer end (`set_value`/`set_exception`, exactly once); a **`std::future<T>`** is the consumer end (`get()` once — blocks, moves out the result, and **re-throws** any stored exception). **`std::packaged_task`** wraps a callable so running it fulfills the future, but *you* choose when/where to run it — making it the ideal unit for a thread pool. **`std::async`** is the highest-level helper: it runs a callable and hands you a future, governed by a **launch policy** — `async` (new thread), `deferred` (lazy, on the caller at `get()`), or the confusing default `async|deferred` (implementation chooses, may defer). Two famous gotchas: relying on the default policy (may not run concurrently) and discarding an `async` future (its destructor **blocks**, serializing loops). Use **`std::shared_future`** to broadcast one result to many consumers, and `wait_for`/`wait_until` (returning `future_status`) for timeouts. Exceptions propagate for free — captured on the producer side and re-thrown at `get()`. The main limitation is composition: standard C++20 futures have **no `.then`/`when_all`**; use coroutines or libraries for pipelines.

**Pointer-based recap:**
- → **Shared state** = value-or-exception + ready flag + internal mutex/cv (happens-before at `get()`).
- → **`promise`** = producer (`set_value`/`set_exception` once); **`future`** = consumer (`get()` once, re-throws).
- → **`packaged_task`** = wrap a callable; running it sets the future; **you** run it → thread-pool unit.
- → **`async`** = run a callable + get a future. Policies: `async` (new thread) · `deferred` (lazy on caller) · default `async|deferred` (**may defer!**).
- → **Always pass `launch::async`** when you need concurrency.
- → **Discarded `async` future blocks in its destructor** → keep futures alive (vector) for real parallelism.
- → **Exceptions** captured and **re-thrown at `get()`**.
- → **`get()` once** on `future`; **`shared_future`** (copyable) for many consumers / repeated `get()`.
- → **`wait_for`/`wait_until`** → `future_status::ready|timeout|deferred`.
- → `promise` destroyed unset → `get()` throws **`broken_promise`** (no infinite hang).
- → **No `.then`/composition** in C++20 → coroutines (Ch 37) or libraries.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────── FUTURES / PROMISES / ASYNC CHEAT SHEET ─────────────────┐
│ #include <future>                                                      │
│                                                                        │
│ CHANNEL:  promise (produce) ──shared state──► future (consume)         │
│   p.set_value(x) / p.set_exception(eptr)   |   f.get() (once, rethrows)│
│   get_future() ONCE per promise            |   f.valid()               │
│   unset promise destroyed → get() throws broken_promise                │
│                                                                        │
│ ASYNC:  auto f = std::async(POLICY, fn, args...);                      │
│   POLICY = std::launch::async     → new thread (concurrent)            │
│          = std::launch::deferred  → lazy, on caller at get()/wait()    │
│          = (default) async|deferred → impl chooses (MAY DEFER!)        │
│   ⚠ discarded async future's destructor BLOCKS → keep in a vector      │
│                                                                        │
│ PACKAGED_TASK: wrap callable; you run it → future set on invoke        │
│   std::packaged_task<R(Args)> t(fn); auto f=t.get_future(); t(args);   │
│   → the unit of work for a thread pool (submit returns future)         │
│                                                                        │
│ WAIT: f.wait();  f.wait_for(dur)/wait_until(tp) → future_status        │
│        (ready | timeout | deferred)                                    │
│ MANY CONSUMERS: std::shared_future = f.share(); copyable, get() many   │
│ EXCEPTIONS: thrown in task → re-thrown at get()                        │
│ MISSING in C++20: .then()/when_all → use coroutines/libraries          │
│ MOVE-ONLY: future, promise, packaged_task (shared_future is copyable)  │
└────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *promise vs future* = producer vs consumer of one shared result.
- *async default policy* = `async|deferred` (may defer → not guaranteed concurrent).
- *async loop runs serially* = temporary future's blocking destructor; keep them alive.
- *packaged_task* = callable wrapped to deliver via a future; you run it (thread pools).
- *exceptions* = re-thrown at `get()`.
- *many readers* = `shared_future`; *timeouts* = `wait_for` → `future_status`.
- *missing* = continuations (`.then`) — use coroutines/libraries.

---

*End of Chapter 40. Next: [Chapter 41 — Atomics & the C++ Memory Model](ch41-atomics-memory-model.md), where we finally explain the "happens-before" guarantees that make mutexes, joins, and futures actually safe.*
