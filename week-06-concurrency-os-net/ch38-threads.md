# Chapter 38 — Threads & `std::thread` / `std::jthread`

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S9 Concurrency | **Week:** 6 | **Prerequisites:** Basic C++ (functions, lambdas — Ch 04, Ch 27), references (Ch 14), RAII (Ch 19). Nothing about locks yet — that is Ch 39.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Concurrency vs Parallelism
   - 4.2 Process vs Thread (just enough)
   - 4.3 What `std::thread` Is
   - 4.4 Launching a Thread — Callables
   - 4.5 `join()` vs `detach()`
   - 4.6 Passing Arguments (the copy-by-default trap)
   - 4.7 Returning Values from a Thread
   - 4.8 Thread Identity, `hardware_concurrency`, `this_thread`
   - 4.9 `std::jthread` (C++20) and Cooperative Cancellation
   - 4.10 Thread-Local Storage
   - 4.11 Exceptions and Threads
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

- Explain the difference between **concurrency** and **parallelism**, and between a **process** and a **thread**.
- Launch a thread with `std::thread` using a function, a functor, a lambda, or a member function.
- State precisely what `join()` and `detach()` do, and why **every `std::thread` must be joined or detached before it is destroyed**.
- Pass arguments to threads correctly, including how to pass by reference with `std::ref` and why arguments are **copied by default**.
- Retrieve a result computed on another thread (foreshadowing Ch 40's `std::future`).
- Use `std::this_thread::get_id`, `sleep_for`, `yield`, and `std::thread::hardware_concurrency`.
- Use **`std::jthread`** (C++20): automatic joining (RAII) and **cooperative cancellation** via `std::stop_token`.
- Understand thread-local storage (`thread_local`) and how exceptions interact with threads.
- Recognize the classic pitfalls: dangling references, the "vexing" temporary, forgetting to join, and oversubscription.

---

## 2. Prerequisites

- **Functions, function pointers & lambdas** — Ch 04 and Ch 27. A thread runs a *callable*.
- **References (lvalue/rvalue) and `std::ref`** — Ch 14. Argument passing depends on this.
- **RAII** — Ch 19. `std::jthread` and later `std::lock_guard` are RAII wrappers.
- **Move semantics** — Ch 11/Ch 35. `std::thread` is *move-only* (not copyable).
- You do **not** yet need mutexes, condition variables, or atomics — those are Ch 39–41. This chapter deliberately uses examples with **no shared mutable state** so we can focus on the thread mechanics themselves. Where a tiny amount of shared state is unavoidable we call it out explicitly.

All examples compile with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread file.cpp -o file && ./file
```

> **Why `-pthread`?** On Linux, `std::thread` is implemented on top of the POSIX threads (**pthreads**) library. The `-pthread` flag both links that library **and** defines macros that make the standard library thread-safe. Forgetting it typically yields a link error (`undefined reference to pthread_create`) or subtle runtime crashes. On Windows/MSVC you don't need it; with MinGW you sometimes do. When in doubt, include it.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

A single-threaded program does one thing at a time: it is a single worker following one to-do list top to bottom. But modern CPUs have **many cores**, and many programs must **wait** (for disk, network, the user). If your program can only ever do one thing, then:

- On an 8-core machine, 7 cores sit idle while your one core grinds — you leave **7/8 of the machine unused**.
- While you wait 200 ms for a network reply, you could have computed something else — but a single thread just blocks.

**Threads** let one program have **multiple independent flows of execution** that the operating system can run on different cores (true parallelism) or interleave on one core (concurrency).

### Analogy: a kitchen

Think of a restaurant kitchen:

- The **process** is the whole kitchen: it owns the ingredients (memory), the ovens (open files), the recipes (code). It has a boundary — another kitchen (another process) can't reach in and grab your ingredients.
- Each **thread** is a **cook** working inside that one kitchen. All cooks **share the same ingredients and ovens** (the same memory and file handles). That sharing is what makes threads powerful *and* dangerous:
  - **Powerful:** two cooks can prepare two dishes at once, using the same pantry — no need to copy the pantry.
  - **Dangerous:** if two cooks reach for the same knife (the same memory) at the same time without coordinating, someone gets cut — that is a **data race** (Ch 42).

- `join()` is the head chef saying *"I'll wait here until you finish plating before I send the order out."*
- `detach()` is *"go do your thing; I'm not waiting for you"* — the cook keeps working after the chef has moved on. If the kitchen closes (the program ends) while a detached cook is mid-task, chaos results — which is why detaching is risky.

Hold onto the kitchen: **shared memory** is the defining feature of threads (versus processes, which have separate kitchens). Everything hard about concurrency in the next five chapters comes from that sharing.

### Why `std::thread` exists

Before C++11, threading meant calling OS-specific APIs directly: `pthread_create` on POSIX, `CreateThread` on Windows. Your code was non-portable and low-level. C++11 introduced `<thread>` to give a **portable, type-safe, RAII-friendly** abstraction over the OS threads. C++20 refined it with `std::jthread`, which fixes `std::thread`'s most notorious footgun (forgetting to join) and adds cooperative cancellation.

---

## 4. Complete Explanation (Theory)

### 4.1 Concurrency vs Parallelism

These words are used loosely in conversation but interviewers care about the distinction:

- **Concurrency** = *dealing with* many things at once — a **structure** where multiple tasks are *in progress* over overlapping time periods. They may or may not literally run at the same instant. A single core can be *concurrent* by rapidly switching between tasks (time-slicing).
- **Parallelism** = *doing* many things at the same instant — literally executing on multiple cores simultaneously. Parallelism requires multiple hardware execution units.

```text
Concurrency (1 core, time-sliced):     Parallelism (2 cores):
  Core0: A A B B A A B B A B             Core0: A A A A A A
                                         Core1: B B B B B B
  (interleaved; one at a time)           (simultaneous)
```

> **Soundbite:** *"Concurrency is about structure (tasks in progress); parallelism is about execution (tasks running simultaneously). You can have concurrency on one core; you need multiple cores for parallelism."* (Rob Pike's framing.)

C++ threads give you **concurrency**; whether you get **parallelism** depends on the hardware and the OS scheduler.

### 4.2 Process vs Thread (just enough)

Full OS treatment is in **Ch 43**. The minimum you need now:

| | Process | Thread |
|---|---------|--------|
| Address space (memory) | Its own, isolated | **Shared** with other threads in the same process |
| Owns | Code, heap, globals, file handles | A **stack**, registers, a program counter, thread-local storage |
| Creation cost | Heavy (new address space) | Light (share the address space) |
| Communication | IPC (pipes, sockets, shared mem) — explicit | Just read/write shared memory — implicit (and race-prone) |
| Crash isolation | One process crash doesn't kill another | One thread's undefined behavior can corrupt the whole process |

Key fact repeated for emphasis: **threads in a process share the heap, globals, and file descriptors, but each has its own stack.** Local variables live on a thread's own stack, so they are naturally private; anything reachable through a pointer/reference into shared memory (globals, heap) is shared.

### 4.3 What `std::thread` Is

`std::thread` (header `<thread>`) is a **handle** (a small object, typically the size of the OS thread id/handle) that represents **one** OS thread of execution. Creating a `std::thread` object with a callable **starts a new OS thread immediately** that runs that callable.

Crucial properties:

- **Move-only.** A `std::thread` cannot be copied (you can't duplicate a running thread), but it can be **moved** (transfer ownership of the underlying OS thread to another `std::thread` object).
- **Joinable.** A thread object is *joinable* if it represents an active thread that has not yet been joined or detached. `t.joinable()` tells you.
- **Must be resolved before destruction.** If a joinable `std::thread` is destroyed (goes out of scope) without `join()` or `detach()` first, the destructor calls **`std::terminate()`** — your program aborts. This harsh rule prevents silent bugs; C++20's `std::jthread` softens it by auto-joining.

### 4.4 Launching a Thread — Callables

A thread runs any **callable**: a plain function, a function pointer, a lambda, a functor (object with `operator()`), a `std::function`, or a member function bound to an object.

```cpp
#include <thread>

void freeFunc(int x);
struct Functor { void operator()() const; };
struct Widget { void method(int); };

int main() {
    std::thread t1(freeFunc, 42);                 // function + arg
    std::thread t2(Functor{});                    // functor
    std::thread t3([]{ /* work */ });             // lambda
    std::thread t4([](int a){ /* work */ }, 7);   // lambda + arg
    Widget w;
    std::thread t5(&Widget::method, &w, 99);      // member fn: pass object ptr, then args
    // ... must join/detach all of them (omitted here)
}
```

Note the member-function form: `std::thread(&Class::method, objectPtrOrRef, args...)`. The first argument after the member-function pointer is the object (a pointer or reference or value) the method is called on.

> **The "most vexing parse" trap:** `std::thread t(Functor());` is *not* a thread — it's parsed as a function declaration named `t` returning `std::thread`, taking a pointer to a function returning `Functor`. Use braces (`std::thread t{Functor{}};`) or an extra pair of parens (`std::thread t((Functor()));`) or a named variable.

### 4.5 `join()` vs `detach()`

Every joinable thread must end its life in **exactly one** of two ways:

- **`t.join()`** — the calling thread **blocks** until thread `t` finishes. After `join()`, `t` is no longer joinable. This is the way to *wait for a result* and to guarantee the thread finished before you use anything it touched.
- **`t.detach()`** — sever the handle from the OS thread. The OS thread keeps running independently ("daemon"), and the `std::thread` object becomes non-joinable immediately. You **lose the ability to wait for it or know when it finished**. Resources it uses must outlive it — a detached thread that references a local variable that has since been destroyed is **undefined behavior**.

```text
join():                              detach():
 main: --create t-- [BLOCKED] --->    main: --create t-- keep going ------>
 t   :        \----- runs ----/ done   t   :        \----- runs on its own... (?)
```

Rule of thumb: **prefer `join()`**. Use `detach()` only for truly fire-and-forget background work whose lifetime you have carefully reasoned about (and even then, prefer `std::jthread` or a thread pool).

### 4.6 Passing Arguments (the copy-by-default trap)

Arguments to the thread's callable are **copied (moved) into internal storage owned by the `std::thread`**, then passed to the callable. This is a safety feature (the new thread gets its own copy that outlives the caller's stack frame), but it surprises people:

```cpp
void f(int& n) { ++n; }         // wants to modify caller's int

int x = 0;
std::thread t(f, x);            // COMPILE ERROR (pre-C++ hint) or copies x!
```

Because the thread stores a *copy* of `x`, it cannot bind that copy to `int&`. To actually pass by reference you must wrap with `std::ref`:

```cpp
std::thread t(f, std::ref(x));  // now f sees the real x
t.join();                       // MUST join before x is destroyed / read
// x is now 1
```

> **Danger:** `std::ref` reintroduces sharing. Now you *must* ensure `x` outlives the thread (join before it dies) and that access is synchronized if both threads touch it. For read-only large objects, `std::cref` passes a const reference and avoids the copy.

For move-only arguments (e.g., `std::unique_ptr`), pass with `std::move`:

```cpp
auto p = std::make_unique<int>(5);
std::thread t([](std::unique_ptr<int> up){ /* owns it */ }, std::move(p));
t.join();
```

### 4.7 Returning Values from a Thread

`std::thread` itself has **no built-in return-value mechanism** — the callable's return value is discarded. Three ways to get a result out:

1. **Write to a shared location** captured by reference or via `std::ref` (needs synchronization if concurrent — Ch 39/41).
2. **Use `std::promise`/`std::future`** — a clean one-shot channel (Ch 40).
3. **Use `std::async`** — the highest-level option; returns a `std::future` directly (Ch 40).

For now, a simple "write to a captured variable, then join" pattern (safe because `join()` establishes a happens-before ordering — see Ch 41):

```cpp
int result = 0;
std::thread t([&result]{ result = 6 * 7; });
t.join();                 // after join, result is safely visible
// result == 42
```

This is safe **only because** we `join()` before reading `result`, and only one thread writes it. Do not read `result` from `main` *before* the join.

### 4.8 Thread Identity, `hardware_concurrency`, `this_thread`

- **`std::thread::id`** — an opaque, comparable, printable identifier for a thread. Get it via `t.get_id()` (for another thread) or `std::this_thread::get_id()` (for the current one). Useful for logging and for keying per-thread data.
- **`std::thread::hardware_concurrency()`** — a *hint* for the number of concurrent threads the hardware can truly run (often the logical-core count). It may return `0` if unknown. Use it to size thread pools, but treat it as advisory.
- **`std::this_thread` namespace** helpers:
  - `sleep_for(duration)` — block the current thread for a relative time.
  - `sleep_until(time_point)` — block until an absolute time.
  - `yield()` — hint to the scheduler "I have nothing useful to do right now; run someone else." (Used in spin loops; usually a code smell if overused.)
  - `get_id()` — the current thread's id.

### 4.9 `std::jthread` (C++20) and Cooperative Cancellation

`std::jthread` ("**j** for joining") is a strictly better default than `std::thread` for most code. Two features:

1. **RAII auto-join.** Its destructor, if the thread is joinable, first **requests a stop** and then **joins** automatically. You cannot forget to join; no `std::terminate()` surprise.
2. **Cooperative cancellation** via `std::stop_token` / `std::stop_source`. If your callable's *first parameter* is a `std::stop_token`, `jthread` passes one in. Long-running work periodically checks `token.stop_requested()` and bows out gracefully. Calling `jt.request_stop()` (or letting the destructor do it) signals the token.

"Cooperative" is the key word: **there is no safe way to forcibly kill a thread** in standard C++ (or in POSIX/Windows without corruption risk). The thread must *choose* to stop by checking the token. This mirrors Java's deprecation of `Thread.stop()` for the same reason.

```cpp
#include <thread>
#include <stop_token>

std::jthread worker([](std::stop_token st){
    while (!st.stop_requested()) {
        // do a chunk of work...
    }
});
// when `worker` goes out of scope: request_stop() then join() — automatically.
```

### 4.10 Thread-Local Storage

The keyword **`thread_local`** gives each thread its *own independent instance* of a variable. It is like `static` (lives for the thread's duration, one per thread) but per-thread instead of per-program.

```cpp
thread_local int counter = 0;   // each thread has its own `counter`
```

Uses: per-thread caches, random-number-generator state, per-thread scratch buffers — anything you want to avoid sharing (and thus avoid locking). Costs: initialization on first use per thread; access may be slightly slower than a normal global on some platforms.

### 4.11 Exceptions and Threads

An exception thrown inside a thread's callable that is **not caught within that thread** does **not** propagate to the thread that launched it. Instead the runtime calls **`std::terminate()`** and the whole program aborts. Therefore:

- **Catch exceptions inside the thread function**, or
- Transport them across threads using `std::promise::set_exception` / `std::async` (Ch 40), which capture the exception into a `std::exception_ptr` and re-throw it when you call `future.get()`.

```cpp
std::thread t([]{
    try { risky(); }
    catch (const std::exception& e) { /* handle or store */ }
});
```

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 One process, shared memory, private stacks

```text
        ┌──────────────────── PROCESS (one address space) ────────────────────┐
        │                                                                      │
        │   CODE (.text)      GLOBALS/STATIC (.data/.bss)      HEAP            │
        │   [ shared by all threads ]                          [ shared ]      │
        │                                                                      │
        │   Thread 1            Thread 2            Thread 3                    │
        │   ┌─────────┐         ┌─────────┐         ┌─────────┐                │
        │   │ stack 1 │         │ stack 2 │         │ stack 3 │  (PRIVATE each) │
        │   │ regs/PC │         │ regs/PC │         │ regs/PC │                │
        │   └─────────┘         └─────────┘         └─────────┘                │
        └──────────────────────────────────────────────────────────────────────┘
   Locals live on each thread's own stack (private).
   Globals + heap are one copy, shared → must be synchronized (Ch 39/41).
```

### 5.2 `join()` timeline

```text
 time ─────────────────────────────────────────────────►
 main:  create(t) ───┐                       ┌── t.join() returns; continue
                     │  (main blocks here)   │
 t:                  └─ start ── work ── end ─┘
```

### 5.3 `detach()` timeline (the danger)

```text
 time ─────────────────────────────────────────────────►
 main:  create(t) ─ detach ─ ... main ends? ─ EXIT
 t:              └─ start ── work ...........(still running?) ── 💥 UB if it
                                              touches main's freed data
```

### 5.4 State machine of a `std::thread` object

```text
        construct with callable
   ┌─────────────────────────────► [ JOINABLE ] ───────────────┐
   │                                   │      │                 │
 default-construct                 join()   detach()            │
 or moved-from                         │      │                 │
   │                                   ▼      ▼                 │
   └────────────────────────────► [ NOT JOINABLE ]  ◄───────────┘
                (destroying a JOINABLE thread → std::terminate())
```

### 5.5 `jthread` cooperative cancellation

```text
  stop_source ──owns──► shared stop-state ◄──views── stop_token
        │                     ▲                          │
   request_stop() ────────────┘                    stop_requested()? 
        (sets flag)                                 (worker polls flag,
                                                     exits its loop)
```

---

## 6. Syntax Reference

```cpp
#include <thread>
#include <chrono>
#include <stop_token>   // C++20, for jthread cancellation

// --- Construction (starts running immediately) ---
std::thread t1(func, arg1, arg2);          // function + args (args are COPIED)
std::thread t2([]{ /*...*/ });             // lambda
std::thread t3(&Obj::method, &obj, arg);   // member function on obj
std::thread t4;                            // default: not joinable, no thread

// --- Reference / move-only args ---
std::thread t5(func, std::ref(x));         // pass by reference
std::thread t6(func, std::cref(x));        // pass by const reference
std::thread t7(func, std::move(uptr));     // move a move-only argument

// --- Lifecycle ---
bool j = t1.joinable();                    // is there a thread to join?
t1.join();                                 // wait for it (blocks)
t1.detach();                               // let it run independently
std::thread::id id = t1.get_id();          // identity

// --- Moving ownership ---
std::thread t8 = std::move(t1);            // t1 now not joinable

// --- this_thread helpers ---
std::this_thread::get_id();
std::this_thread::sleep_for(std::chrono::milliseconds(50));
std::this_thread::sleep_until(tp);
std::this_thread::yield();

// --- Hardware hint ---
unsigned n = std::thread::hardware_concurrency();   // may be 0

// --- Thread-local storage ---
thread_local int perThread = 0;

// --- C++20 jthread ---
std::jthread jt([](std::stop_token st){
    while (!st.stop_requested()) { /* work */ }
});
jt.request_stop();                         // ask it to stop (optional; dtor does it)
std::stop_token tok = jt.get_stop_token();
// jt's destructor auto-calls request_stop() then join()
```

---

## 7. Worked Examples (Copyable, Compilable)

> All build with `g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread <file>.cpp -o out`. Because threads interleave, **exact ordering of interleaved output can vary between runs**; each example notes what is deterministic.

### Example 1 — Hello from two threads

```cpp
// ex1_hello.cpp
#include <iostream>
#include <thread>

void say(const std::string& who) {
    std::cout << "Hello from " << who << '\n';
}

int main() {
    std::thread t1(say, "thread-1");
    std::thread t2(say, "thread-2");
    t1.join();
    t2.join();
    std::cout << "Both done\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex1_hello.cpp -o ex1 && ./ex1
```

Expected output (the two "Hello" lines may appear in **either order**, and could even interleave character-by-character since `std::cout` is not line-atomic; "Both done" is always **last**):

```text
Hello from thread-1
Hello from thread-2
Both done
```

### Example 2 — Passing by value vs `std::ref`

```cpp
// ex2_ref.cpp
#include <iostream>
#include <thread>

void addByValue(int n)  { n += 100; (void)n; }   // modifies a COPY
void addByRef(int& n)   { n += 100; }            // modifies the real one

int main() {
    int a = 1, b = 1;
    std::thread t1(addByValue, a);          // a is copied
    std::thread t2(addByRef, std::ref(b));  // b passed by reference
    t1.join();
    t2.join();
    std::cout << "a = " << a << "\n";        // unchanged
    std::cout << "b = " << b << "\n";        // changed
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex2_ref.cpp -o ex2 && ./ex2
```

Expected output (fully deterministic — each thread touches a different variable, and we join before reading):

```text
a = 1
b = 101
```

### Example 3 — Getting a result out (join establishes visibility)

```cpp
// ex3_result.cpp
#include <iostream>
#include <thread>

int main() {
    long long sum = 0;
    std::thread t([&sum]{
        for (int i = 1; i <= 1000; ++i) sum += i;   // only this thread writes
    });
    t.join();                                        // MUST join before reading
    std::cout << "sum(1..1000) = " << sum << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex3_result.cpp -o ex3 && ./ex3
```

Expected output (deterministic; `join()` guarantees the write is visible to `main`):

```text
sum(1..1000) = 500500
```

### Example 4 — `hardware_concurrency`, ids, and sleeping

```cpp
// ex4_info.cpp
#include <iostream>
#include <thread>
#include <chrono>

int main() {
    unsigned n = std::thread::hardware_concurrency();
    std::cout << "hardware_concurrency (hint) = " << n << '\n';

    std::thread t([]{
        std::this_thread::sleep_for(std::chrono::milliseconds(50));
        std::cout << "worker id = " << std::this_thread::get_id() << '\n';
    });
    std::cout << "main    id = " << std::this_thread::get_id() << '\n';
    t.join();
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex4_info.cpp -o ex4 && ./ex4
```

Expected output (the *number* and *ids* are platform/run specific; the worker line always prints after main's id line here because the worker sleeps 50 ms first):

```text
hardware_concurrency (hint) = 8
main    id = 140245...
worker id = 140244...
```

### Example 5 — `std::jthread`: auto-join, no manual `join()`

```cpp
// ex5_jthread.cpp
#include <iostream>
#include <thread>

int main() {
    {
        std::jthread jt([]{
            std::cout << "jthread running\n";
        });
        // no explicit join() needed
    }   // <- jt's destructor here auto-joins
    std::cout << "after scope\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex5_jthread.cpp -o ex5 && ./ex5
```

Expected output ("jthread running" always prints before "after scope" because the destructor joins at the end of the inner scope):

```text
jthread running
after scope
```

### Example 6 — Cooperative cancellation with `stop_token`

```cpp
// ex6_stop.cpp
#include <iostream>
#include <thread>
#include <chrono>

int main() {
    std::jthread worker([](std::stop_token st){
        int ticks = 0;
        while (!st.stop_requested()) {
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
            ++ticks;
        }
        std::cout << "worker stopped after ~" << ticks << " ticks\n";
    });

    std::this_thread::sleep_for(std::chrono::milliseconds(55));
    worker.request_stop();      // ask it to stop; dtor would also do this
    // worker joins automatically on destruction
    std::cout << "main asked worker to stop\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex6_stop.cpp -o ex6 && ./ex6
```

Expected output (the tick count is approximate — around 5 or 6 depending on scheduling; both lines appear, order between the two `cout`s may vary):

```text
main asked worker to stop
worker stopped after ~5 ticks
```

### Example 7 — Launching many threads with a vector

```cpp
// ex7_many.cpp
#include <iostream>
#include <thread>
#include <vector>

int main() {
    const int N = 4;
    std::vector<std::jthread> pool;         // jthread => auto-join on clear/destruct
    for (int i = 0; i < N; ++i) {
        pool.emplace_back([i]{              // capture i BY VALUE (each its own copy)
            std::cout << "task " << i << " on thread\n";
        });
    }
    // vector destructor joins all jthreads
    std::cout << "launched " << N << " tasks\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ex7_many.cpp -o ex7 && ./ex7
```

Expected output (the four "task N" lines appear in **any order** and may interleave; "launched 4 tasks" may appear anywhere relative to them because `main` does not wait before printing it — the joins happen at `return`):

```text
task 0 on thread
task 1 on thread
launched 4 tasks
task 2 on thread
task 3 on thread
```

> **Capture-by-value note:** we capture `i` **by value** (`[i]`). Capturing the loop variable by reference (`[&i]`) is a classic bug — by the time the thread runs, `i` may have changed or gone out of scope.

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 2** (`ex2_ref.cpp`) precisely.

**Line: `int a = 1, b = 1;`** — two `int`s on `main`'s stack.

**Line: `std::thread t1(addByValue, a);`**
1. `std::thread`'s constructor takes the callable `addByValue` and the argument `a`.
2. It **copies** `a` (value `1`) into internal storage owned by `t1` (a decayed copy). This is `std::thread`'s copy-by-default behavior.
3. A **new OS thread is created and starts running** `addByValue(copy_of_a)`. Inside, `n` is `1`, `n += 100` makes the *copy* `101`, then the function returns — the copy is discarded. `main`'s `a` is untouched.

**Line: `std::thread t2(addByRef, std::ref(b));`**
1. `std::ref(b)` produces a `std::reference_wrapper<int>` — a small object that *remembers a reference to `b`*, and is itself copyable.
2. `std::thread` copies the wrapper (cheap), and when it invokes `addByRef`, the wrapper decays back to `int&` bound to the **real `b`**.
3. The new thread runs `addByRef(b)`, doing `b += 100` → `b` becomes `101`.

**Line: `t1.join();`** — `main` blocks until `t1`'s thread finishes (already may have). After return, `t1` is not joinable.

**Line: `t2.join();`** — `main` blocks until `t2` finishes. Critically, `join()` creates a **happens-before** relationship (Ch 41): everything the thread did (including `b = 101`) is guaranteed **visible** to `main` after `join()` returns. Without the join, reading `b` concurrently would be a data race.

**Lines: print `a` and `b`** — `a == 1` (only a copy was modified), `b == 101` (real object modified via reference). Deterministic.

**Why no data race on `b`?** Only the worker writes `b`, and `main` reads it *only after* `join()`. The write and read are ordered by the join, so they are not "concurrent." Contrast Ch 42, where concurrent unsynchronized access *is* a race.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (pre-C++11) | Modern (C++11 → C++20) |
|--------|--------------------|--------------------------|
| Thread API | OS-specific: `pthread_create`/`pthread_join` (POSIX), `CreateThread` (Win32) | Portable `std::thread` (C++11), `std::jthread` (C++20) |
| Passing a callable | Function pointer + `void*` argument, manual casts | Any callable + type-safe variadic args |
| Forgetting to join | Resource leak or crash, silent | `std::thread`: `std::terminate()`; `std::jthread`: **auto-joins** |
| Cancellation | Fragile `pthread_cancel` / flags by hand | `std::stop_token`/`stop_source` cooperative model |
| Thread-local | Compiler extensions (`__thread`, `__declspec(thread)`) | Standard `thread_local` keyword |
| Return value / exceptions | Manual, via shared memory + your own signaling | `std::future`/`std::promise`/`std::async` (Ch 40) |
| Timing | `usleep`, `Sleep`, `nanosleep` | `std::this_thread::sleep_for` with `<chrono>` type-safe durations |

Legacy note: you will still meet `pthreads` in older code and in libraries; `std::thread::native_handle()` lets you drop down to the underlying `pthread_t`/`HANDLE` when you must call an OS-specific API (e.g., to set thread affinity or priority, which the standard does not expose).

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Thread type | `std::thread`/`std::jthread` | `pthread_t` (POSIX) / Win32 `HANDLE` | `java.lang.Thread` / `ExecutorService` | `std::thread::spawn` | `threading.Thread` |
| Memory sharing | Shared, manual synchronization | Shared, manual | Shared, `synchronized`/`java.util.concurrent` | Shared but **compiler-enforced** via `Send`/`Sync` + ownership | Shared, but limited by the **GIL** |
| True parallelism (CPU-bound) | Yes | Yes | Yes | Yes | **No** for pure-Python threads (GIL serializes bytecode); use `multiprocessing` |
| Auto-join / RAII | `jthread` (C++20) | No | No (GC-managed; must `join()` for results) | `JoinHandle` warns if unused (must handle) | No |
| Data-race prevention | Programmer's job (UB if wrong) | Programmer's job | Programmer's job (memory model helps) | **Prevented at compile time** (fearless concurrency) | GIL prevents low-level races on Python objects |
| Cancellation | Cooperative `stop_token` | `pthread_cancel` (risky) | Cooperative (interrupt flag); `stop()` deprecated | Cooperative (channels/atomics) | Cooperative (flags); no safe kill |

**Big picture:** C++ gives you raw power and raw danger — you must prevent data races yourself, and the penalty is undefined behavior. Rust moves that check to compile time. Java relies on a strong memory model plus rich libraries. Python's GIL means threads are great for I/O concurrency but not CPU parallelism (use processes for that). Understanding *why* C++ leaves it to you (zero-overhead, no runtime) is a common interview theme.

---

## 11. Compiler Behavior & Memory Implications

- **`sizeof(std::thread)`** is small — typically 8 bytes on Linux (it holds a `pthread_t`, an `unsigned long`). The heavy resource (kernel thread + stack) lives in the OS, not in the object. The object is a *handle*.
- **Default stack size per thread** is an OS setting (commonly 1–8 MB on Linux, e.g. `ulimit -s` default 8 MB; 1 MB default on Windows). Thousands of threads therefore consume gigabytes of address space in stacks alone — one reason to use **thread pools** rather than one-thread-per-task.
- **`-pthread` semantics.** Beyond linking `libpthread`, it defines `_REENTRANT`/`_POSIX_THREADS` so the standard library uses thread-safe code paths (e.g., `errno` becomes thread-local). Omitting it can produce a program that links but misbehaves.
- **`thread_local` storage** lives in a per-thread block set up at thread creation; access typically goes through the thread pointer register (`%fs`/`%gs` segment on x86-64). First-use initialization of a `thread_local` with a non-trivial constructor incurs a guard check (like function-local statics).
- **Moves, not copies.** `std::thread`'s copy constructor is deleted; the move constructor transfers the `pthread_t` and zeroes the source. This is why you store threads in `std::vector<std::thread>` (which moves on reallocation) but can never copy one.
- **`std::terminate` path.** The `std::thread` destructor checks `joinable()`; if true it calls `std::terminate`. This is a deliberate design choice ("no silent detach") from the C++ committee.

---

## 12. Performance Considerations

- **Thread creation is not free.** Spawning an OS thread costs on the order of **tens of microseconds** plus stack allocation. For short tasks, the creation cost can dwarf the work. Amortize by reusing threads (a **thread pool** — see Ch 42/worked example there and the milestone build).
- **Oversubscription.** Creating far more runnable threads than cores forces the scheduler to time-slice and **context-switch** (Ch 43), thrashing caches and adding overhead. Rule of thumb for **CPU-bound** work: threads ≈ `hardware_concurrency()`. For **I/O-bound** work you can exceed core count because threads spend time blocked.
- **False sharing.** If two threads write to two different variables that happen to sit on the **same cache line** (typically 64 bytes), the cache-coherence protocol ping-pongs that line between cores, silently killing performance even though there's no logical sharing. Fix by padding/aligning hot per-thread data to a cache line (`alignas(64)`). Covered more in Ch 41/43.
- **Context-switch cost.** A switch (~1–10 µs) plus the *hidden* cost of cold caches after the switch. Minimize by not oversubscribing and by keeping threads on data-local work.
- **Measuring.** Use `std::chrono::steady_clock` for timing, and tools like `perf stat` (Linux), `perf record`, or thread sanitizer (`-fsanitize=thread`) to find races, and `htop`/`top -H` to watch per-thread CPU.

---

## 13. Common Mistakes

- **Destroying a joinable `std::thread`** (forgetting `join()`/`detach()`) → `std::terminate()`. *Fix:* join/detach on all paths (including exceptions), or use `std::jthread`.
- **Dangling reference via `detach()`** — a detached thread outlives the data it references → use-after-free/UB. *Fix:* don't detach; if you must, ensure referenced data has program lifetime.
- **Capturing loop variables or locals by reference** in a lambda run on another thread → data changes or vanishes. *Fix:* capture by value (`[x]`, `[i]`) or ensure lifetime + synchronization.
- **Assuming arguments are passed by reference** — they are **copied**. *Fix:* `std::ref`/`std::cref` when you truly want a reference.
- **Reading a "result" variable before `join()`** → data race / stale value. *Fix:* read only after join, or use futures.
- **Most vexing parse:** `std::thread t(Functor());` declares a function. *Fix:* `std::thread t{Functor{}};`.
- **Unhandled exception in a thread** → `std::terminate()`. *Fix:* catch inside the thread, or use `std::async`/`promise::set_exception`.
- **Using `hardware_concurrency()` as if it can't be 0.** *Fix:* clamp: `unsigned n = std::max(1u, std::thread::hardware_concurrency());`.
- **Sharing `std::cout` and expecting atomic lines** — output can interleave. *Fix:* build the full line first (`std::string`) and print once, or synchronize.
- **Oversubscribing** with one-thread-per-tiny-task. *Fix:* thread pool sized to cores.
- **Detaching then letting `main` return** — the process may exit and kill the detached thread mid-work with no cleanup. *Fix:* join, or use `jthread`.

---

## 14. Best Practices & Coding Standards

- **Prefer `std::jthread` over `std::thread`** in new C++20 code (RAII join + cancellation). *(C++ Core Guidelines CP.25/CP.26 spirit.)*
- **Prefer higher-level abstractions**: `std::async`/futures (Ch 40) or a thread pool over hand-rolled threads when you just need a result or task execution.
- **Never `detach()` unless you have proven the referenced data outlives the thread** (CP.26: "Don't `detach()` a thread").
- **Pass data to threads by value** (copy) by default; use `std::ref` deliberately and only with a plan for lifetime and synchronization.
- **Capture lambdas by value** for thread callables unless you *need* sharing.
- **Handle exceptions inside the thread**; never let them escape.
- **Size pools to `hardware_concurrency()`** for CPU-bound work (clamped ≥ 1).
- **Keep shared mutable state minimal** — the less sharing, the fewer locks and races. Prefer message-passing or per-thread (`thread_local`) state.
- **Always compile with `-pthread`** on POSIX; enable `-fsanitize=thread` in CI to catch races.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"Difference between a process and a thread?"* — separate vs shared address space; cost; isolation. (Ch 43 goes deeper.)
- *"Concurrency vs parallelism?"* — structure vs simultaneous execution.
- *"What happens if you don't join a `std::thread`?"* — `std::terminate()`; then discuss `jthread`.
- *"How do you pass arguments to a thread? Why is `std::ref` needed?"* — copy-by-default; reference wrapper.
- *"How do you get a return value out of a thread?"* — shared variable + join, or `future`/`promise`/`async` (leads into Ch 40).
- *"Can you kill a thread?"* — No safe forcible kill; cooperative cancellation with `stop_token`; why forcible kill corrupts invariants/locks.
- *"How many threads should you create?"* — around core count for CPU-bound; more for I/O-bound; discuss oversubscription and thread pools.
- *Live coding:* "Sum an array in parallel across N threads," or "implement a thread pool" (the classic Week-6 mock — see Ch 42 and the milestone build).

**Real industry usage:**

- **Servers** (web/DB) use thread pools to handle many requests; one-thread-per-request doesn't scale.
- **Game engines / renderers** split frame work (physics, AI, rendering) across worker threads sized to cores.
- **HFT/low-latency** systems *pin* threads to cores (affinity, via `native_handle`) and obsess over false sharing and context switches.
- **Background work** (autosave, telemetry, prefetch) runs on dedicated worker threads — ideally managed, not detached.

---

## 16. FAQs

**Q: Does creating a `std::thread` guarantee it runs on a different core?**
A: No. You get a new OS thread; whether it runs on another core, and when, is up to the OS scheduler. You get *concurrency*; parallelism depends on hardware and scheduling.

**Q: Why is my program aborting with "terminate called without an active exception"?**
A: Almost certainly a joinable `std::thread` was destroyed without `join()`/`detach()`. Join it, or use `std::jthread`.

**Q: Is `std::cout` thread-safe?**
A: Writes to `std::cout` are data-race-free (the stream is synchronized), but **not atomic per line** — output from multiple threads can interleave. Build the whole line then print once, or use your own mutex.

**Q: What's the difference between `join()` and `detach()` again?**
A: `join()` waits for the thread and reclaims it; `detach()` abandons the handle and lets the thread run independently (you can no longer wait for it). Prefer `join()`.

**Q: Can I copy a `std::thread`?**
A: No — it's move-only. You can move ownership (e.g., into a `std::vector`), but not copy a running thread.

**Q: What does `std::thread::hardware_concurrency()` return on failure?**
A: `0` ("not computable or well-defined"). Always clamp to at least 1.

**Q: Is `std::jthread` always better than `std::thread`?**
A: For most code, yes (safer defaults). `std::thread` remains for cases where you want manual control or must interoperate with APIs expecting it. `jthread` requires C++20.

**Q: How do I stop a running thread?**
A: Cooperatively: give it a `std::stop_token` (or your own atomic flag) that it polls, and call `request_stop()`. There is no safe forcible kill.

**Q: Do I still need `-pthread` if I only use `<thread>`?**
A: On Linux/GCC/Clang, yes — link and enable thread-safe library behavior. On MSVC, no.

---

## 17. Exercises

> Solutions are in [§17.7 Answer Key](#177-answer-key). Try each before peeking. Assume compilation with `-std=c++20 -Wall -Wextra -Wpedantic -pthread`.

### 17.1 Multiple Choice (20)

1. Concurrency differs from parallelism in that concurrency is about:
   A) Simultaneous execution B) Task structure/progress overlap C) Only single-core CPUs D) Only GPUs
2. Threads within one process share:
   A) Stacks B) Registers C) Heap and globals D) Nothing
3. Destroying a joinable `std::thread` without join/detach causes:
   A) A compile error B) `std::terminate()` C) Silent detach D) A memory leak only
4. Arguments passed to a `std::thread` callable are by default:
   A) Passed by reference B) Copied/moved into the thread C) Ignored D) Passed by pointer
5. To pass an lvalue by reference to a thread you use:
   A) `std::move` B) `std::ref` C) `&` in the call D) `std::forward`
6. `std::thread` is:
   A) Copyable and movable B) Copyable only C) **Move-only** D) Neither
7. `t.join()` on the current thread:
   A) Kills `t` B) Blocks until `t` finishes C) Returns `t`'s value D) Detaches `t`
8. `std::jthread`'s destructor, if joinable, will:
   A) Detach B) `std::terminate()` C) request_stop() then join D) Do nothing
9. Cooperative cancellation is implemented with:
   A) `pthread_cancel` B) `std::stop_token`/`std::stop_source` C) `std::kill` D) `terminate()`
10. `std::thread::hardware_concurrency()` may return:
    A) Always the exact core count B) `0` if unknown C) Negative values D) The thread id
11. An uncaught exception in a thread function results in:
    A) Propagation to the launcher B) `std::terminate()` C) A `future` error D) Silent ignore
12. `thread_local` gives:
    A) One shared instance B) One instance per thread C) A const value D) A stack variable
13. The "most vexing parse" issue with `std::thread t(Functor());` is that it declares:
    A) A thread B) A function C) A functor D) A lambda
14. Which is safest for fire-and-forget with correct lifetime?
    A) `detach()` and hope B) `join()` or a managed pool C) global raw pointers D) `pthread_cancel`
15. `std::this_thread::yield()` does what?
    A) Returns a value B) Hints the scheduler to run others C) Joins D) Sleeps 1 s
16. For CPU-bound work, a good default thread count is about:
    A) 1 B) `hardware_concurrency()` C) 1000 D) `INT_MAX`
17. False sharing is caused by:
    A) Two threads on the same cache line B) Too few threads C) Using `join()` D) `thread_local`
18. Moving a `std::thread` leaves the source:
    A) Joinable B) Not joinable C) Copied D) Detached
19. `std::ref(x)` produces a:
    A) Raw pointer B) `std::reference_wrapper` C) Copy of x D) `unique_ptr`
20. To call a member function `obj.foo(3)` on a new thread:
    A) `std::thread(obj.foo, 3)` B) `std::thread(&T::foo, &obj, 3)` C) `std::thread(T::foo, 3)` D) `std::thread(foo, obj, 3)`

### 17.2 Output Prediction (10)

State the output (or that it is nondeterministic / aborts, and why).

1.
```cpp
#include <iostream>
#include <thread>
int main(){ std::thread t([]{ std::cout << "hi\n"; }); }   // no join
```
2.
```cpp
#include <iostream>
#include <thread>
void f(int n){ n += 10; (void)n; }
int main(){ int x=5; std::thread t(f,x); t.join(); std::cout << x; }
```
3.
```cpp
#include <iostream>
#include <thread>
void f(int& n){ n += 10; }
int main(){ int x=5; std::thread t(f,std::ref(x)); t.join(); std::cout << x; }
```
4.
```cpp
#include <iostream>
#include <thread>
int main(){
    int r=0;
    std::thread t([&]{ r = 21*2; });
    t.join();
    std::cout << r;
}
```
5.
```cpp
#include <iostream>
#include <thread>
int main(){
    std::jthread jt([]{ std::cout << "A"; });
    std::cout << "B";
}   // what two chars print, and can order vary?
```
6.
```cpp
#include <iostream>
#include <thread>
int main(){
    std::thread t([]{ throw std::runtime_error("boom"); });
    t.join();
    std::cout << "done";
}
```
7.
```cpp
#include <iostream>
#include <thread>
#include <vector>
int main(){
    std::vector<std::jthread> v;
    for(int i=0;i<3;++i) v.emplace_back([i]{ std::cout << i; });
}
```
8.
```cpp
#include <iostream>
#include <thread>
int main(){
    std::thread t1([]{ std::cout << "x"; });
    std::thread t2 = std::move(t1);
    t2.join();
    std::cout << t1.joinable();
}
```
9.
```cpp
#include <iostream>
#include <thread>
thread_local int c = 0;
void inc(){ ++c; std::cout << c; }
int main(){ std::thread a(inc), b(inc); a.join(); b.join(); }
```
10.
```cpp
#include <iostream>
#include <thread>
int main(){
    std::thread t([]{ std::cout<<"work"; });
    t.detach();
    std::cout << "main";   // may "work" print? explain
}
```

### 17.3 Debugging (10)

Find the bug, name the failure, give the fix.

1. `std::thread t([&]{ use(local); }); return;` where `local` is a stack variable and `t` is detached.
2. `std::thread t(f, x);` where `void f(int&)` — won't compile / doesn't modify `x`. Why?
3. A function creates a `std::thread`, then `throw`s before calling `join()`. What happens and how to make it safe?
4. `for(int i=0;i<n;++i) threads.emplace_back([&]{ g(i); });` — each thread sees wrong `i`.
5. `std::thread t(Worker());` where `Worker` is a functor — `t` "doesn't run." Why?
6. Program prints garbled interleaved characters from many threads using `std::cout <<`. Fix without removing threads.
7. `unsigned n = std::thread::hardware_concurrency(); pool.resize(n);` crashes/does nothing on a machine where it returns 0.
8. A detached background thread references a `std::string` member of an object that is destroyed. Diagnose.
9. `std::thread t(&Obj::run, obj);` (obj is an `Obj` value) — compiles but you wanted it to run on your `obj`, yet your `obj` is unchanged.
10. Two threads both `++counter;` on a shared `int counter;` with no synchronization. Why is the result wrong even though each line "looks atomic"?

### 17.4 Coding (10)

1. Write a program that launches 3 threads, each printing its `std::this_thread::get_id()`, and joins them.
2. Parallelize summing `1..N` across `k` threads (each sums a sub-range into its own slot; main adds the slots after join). No locks.
3. Write a function `run_all(std::vector<std::function<void()>> tasks)` that runs each task on its own `jthread` and returns after all finish.
4. Demonstrate `std::ref` by having a worker increment a caller's counter 1000 times; print it after join.
5. Convert a `std::thread` example to `std::jthread` and remove the manual `join()`.
6. Write a worker that loops until a `std::stop_token` is requested, sleeping 10 ms each iteration; stop it from `main` after 100 ms and print how many iterations it did.
7. Pass a `std::unique_ptr<int>` into a thread by move and have the thread print the value.
8. Launch `hardware_concurrency()` threads (clamped ≥ 1), each printing "hello from N", and join all.
9. Write a `parallel_for(size_t n, F f)` that splits `[0,n)` across threads and calls `f(i)` for each `i` (assume `f` writes only to `out[i]`, so no locking needed).
10. Show the "build the line then print once" technique to avoid interleaved output across 4 threads.

### 17.5 Advanced Coding (5)

1. Implement a `latch`-like helper *without* `std::latch`: main launches N workers, each does work, and main must wait for all — using only `std::thread::join`. Then note how `std::latch`/`std::barrier` (C++20) would simplify it.
2. Implement a minimal `joining_thread` RAII wrapper (pre-C++20 style) that joins in its destructor if joinable and is move-only. Show it prevents the `std::terminate()` footgun.
3. Measure and print the wall-clock time to (a) create+join 10,000 short-lived threads vs (b) run the same 10,000 tasks on a fixed set of `hardware_concurrency()` threads. Explain the difference.
4. Write a program where two `jthread`s both check the *same* `stop_token` (share one `stop_source`) and stop together when `request_stop()` is called once.
5. Use `native_handle()` to set a thread name (POSIX `pthread_setname_np`) and read it back; guard the code with `#ifdef __linux__`.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "You have a function that takes 200 ms of pure CPU work, and 32 of them to do. The machine has 8 cores. How many threads do you spawn and why? What if each task were 200 ms of *network wait* instead?" *Expected: ~8 for CPU-bound (avoid oversubscription); many more for I/O-bound; ideally a pool.*
2. **(Meta-style)** "A junior engineer wrote code that `detach()`es a thread capturing a local `std::vector` by reference. It works in tests but crashes in prod. Explain." *Expected: dangling reference/use-after-free once the local dies; detach loses lifetime control; fix with join/pool/value capture.*
3. **(Bloomberg/HFT-style)** "Two threads increment two separate counters and you see terrible scaling. No lock contention exists. What's happening?" *Expected: false sharing — counters on the same cache line; fix with `alignas(64)` padding.*
4. **(Amazon-style)** "Design the threading for a service that handles 10k concurrent connections, mostly waiting on downstream I/O." *Expected: thread pool or async I/O; don't map 1 OS thread per connection blindly; discuss oversubscription vs blocking.*
5. **(Systems-style)** "Why can't C++ safely provide `thread.kill()`? Java deprecated `Thread.stop()` — same reason?" *Expected: forcibly stopping mid-operation leaves locks held and invariants broken → deadlock/corruption; hence cooperative cancellation.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑B, 5‑B, 6‑C, 7‑B, 8‑C, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑A, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. **Aborts** via `std::terminate()` — the joinable `t` is destroyed at `}` without join/detach. (Whether "hi" prints first is a race with the abort.)
2. Prints **`5`** — `f` gets a *copy*; `x` unchanged.
3. Prints **`15`** — `std::ref` passes the real `x`; join makes the write visible.
4. Prints **`42`** — capture by reference + join is safe (only one writer, read after join).
5. Prints the characters **`A`** and **`B`** in **either order** (possibly interleaved) — the `jthread` runs concurrently with the `std::cout << "B"`, and it auto-joins at `}`. Both always appear.
6. **Aborts** via `std::terminate()` — the exception escapes the thread function; `join()` does not catch it (it already terminated at throw time).
7. Prints some permutation of **`0`,`1`,`2`** (e.g. `012`, `210`, interleaved) — order nondeterministic; all three appear (auto-join at scope end).
8. Prints **`x`** then **`0`** — after moving, `t1` is not joinable (`joinable()` is `false` → prints `0`); `t2` runs the work.
9. Prints **`1`** then **`1`** (i.e., `11`) — each thread has its **own** `thread_local c`, so each sees `1`. (Order of the two `1`s may vary, but both are `1`.)
10. May print `main`, or `mainwork`, or `work` may be **lost** entirely if `main` returns and the process exits before the detached thread runs. Nondeterministic and unsafe — classic detach hazard.

**Debugging:**
1. **Dangling reference / use-after-free**: `local` is destroyed when the function returns, but the detached thread may still run and touch it. *Fix:* don't detach; `join()` before returning, or capture by value, or use a pool with proper lifetime.
2. `std::thread` **copies** `x`, and a copy (an rvalue/decayed value) can't bind to `int&` → compile error. *Fix:* `std::ref(x)`.
3. The `throw` skips `join()`; the `std::thread` destructor runs during stack unwinding, sees joinable → **`std::terminate()`**. *Fix:* use `std::jthread` (auto-joins even during unwinding) or an RAII joining wrapper.
4. Lambda captures `i` **by reference** (`[&]`); by the time threads run, `i` has advanced/ended → all see the wrong value or UB. *Fix:* capture by value `[i]` (or `[=]` carefully).
5. **Most vexing parse**: `std::thread t(Worker());` declares a function. *Fix:* `std::thread t{Worker{}};` or `std::thread t((Worker()));`.
6. `std::cout <<` from many threads isn't line-atomic → interleaving. *Fix:* build a `std::string` line and print it in one `<<`, or protect `std::cout` with a mutex (Ch 39).
7. `hardware_concurrency()` returned `0`; `resize(0)` gives an empty pool that does no work. *Fix:* `unsigned n = std::max(1u, std::thread::hardware_concurrency());`.
8. The detached thread outlives the object; its `std::string` member is freed → **use-after-free**. *Fix:* ensure lifetime (join, or own the data by value/shared_ptr, or a managed pool).
9. `std::thread(&Obj::run, obj)` passes `obj` **by value** → the thread runs on a *copy*; your original is untouched. *Fix:* pass `&obj` (or `std::ref(obj)`), ensuring `obj` outlives the thread.
10. `++counter` is really *load, increment, store* — three steps. Two threads interleave these steps and lose updates → a **data race** (UB) and wrong totals. *Fix:* `std::atomic<int>` or a mutex (Ch 41/39).

**Coding (reference solutions):**

1.
```cpp
#include <iostream>
#include <thread>
#include <vector>
int main(){
    std::vector<std::thread> ts;
    for(int i=0;i<3;++i)
        ts.emplace_back([]{ 
            std::cout << "id=" << std::this_thread::get_id() << '\n'; 
        });
    for(auto& t: ts) t.join();
}
```
2.
```cpp
#include <iostream>
#include <thread>
#include <vector>
int main(){
    const long long N = 1'000'000; const int k = 4;
    std::vector<long long> partial(k, 0);
    std::vector<std::thread> ts;
    for(int t=0;t<k;++t){
        ts.emplace_back([&,t]{
            long long lo = 1 + (N/k)*t;
            long long hi = (t==k-1) ? N : (N/k)*(t+1);
            long long s=0; for(long long i=lo;i<=hi;++i) s+=i;
            partial[t]=s;                     // each writes its OWN slot
        });
    }
    for(auto& th: ts) th.join();
    long long total=0; for(auto v: partial) total+=v;
    std::cout << total << '\n';               // 500000500000
}
```
3.
```cpp
#include <thread>
#include <vector>
#include <functional>
void run_all(std::vector<std::function<void()>> tasks){
    std::vector<std::jthread> ts;
    for(auto& t: tasks) ts.emplace_back(std::move(t));
}   // all jthreads join here
```
4.
```cpp
#include <iostream>
#include <thread>
int main(){
    int counter=0;
    std::thread t([](int& c){ for(int i=0;i<1000;++i) ++c; }, std::ref(counter));
    t.join();
    std::cout << counter << '\n';    // 1000 (only one thread writes)
}
```
5.
```cpp
#include <iostream>
#include <thread>
int main(){
    std::jthread jt([]{ std::cout << "work done\n"; });
}   // auto-join; no explicit join() needed
```
6.
```cpp
#include <iostream>
#include <thread>
#include <chrono>
int main(){
    int iters=0;
    std::jthread w([&](std::stop_token st){
        while(!st.stop_requested()){
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
            ++iters;
        }
    });
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    w.request_stop();
    w.join();                          // ensure done before reading iters
    std::cout << "iters ~ " << iters << '\n';   // ~10
}
```
7.
```cpp
#include <iostream>
#include <thread>
#include <memory>
int main(){
    auto p = std::make_unique<int>(99);
    std::thread t([](std::unique_ptr<int> up){ std::cout << *up << '\n'; },
                  std::move(p));
    t.join();
}
```
8.
```cpp
#include <iostream>
#include <thread>
#include <vector>
#include <algorithm>
int main(){
    unsigned n = std::max(1u, std::thread::hardware_concurrency());
    std::vector<std::thread> ts;
    for(unsigned i=0;i<n;++i)
        ts.emplace_back([i]{ std::cout << "hello from " << i << '\n'; });
    for(auto& t: ts) t.join();
}
```
9.
```cpp
#include <thread>
#include <vector>
#include <algorithm>
template<class F>
void parallel_for(std::size_t n, F f){
    unsigned k = std::max(1u, std::thread::hardware_concurrency());
    std::vector<std::thread> ts;
    std::size_t chunk = (n + k - 1) / k;
    for(unsigned t=0;t<k;++t){
        std::size_t lo = t*chunk, hi = std::min(n, lo+chunk);
        if(lo>=hi) break;
        ts.emplace_back([=]{ for(std::size_t i=lo;i<hi;++i) f(i); });
    }
    for(auto& th: ts) th.join();
}
```
10.
```cpp
#include <iostream>
#include <thread>
#include <vector>
#include <string>
int main(){
    std::vector<std::thread> ts;
    for(int i=0;i<4;++i)
        ts.emplace_back([i]{
            std::string line = "thread " + std::to_string(i) + " done\n";
            std::cout << line;          // single <<: whole line at once
        });
    for(auto& t: ts) t.join();
}
```

**Advanced (reference solutions / sketches):**

1. Launch N threads into a vector, `join()` each; main naturally blocks until all done.
```cpp
std::vector<std::thread> ts;
for(int i=0;i<N;++i) ts.emplace_back(work, i);
for(auto& t: ts) t.join();   // main waits for all — a manual "join-all latch"
```
With C++20, `std::latch latch(N);` lets workers `latch.count_down()` and a waiter `latch.wait()` **without** needing to own/join the threads; `std::barrier` additionally *reuses* across phases.

2.
```cpp
#include <thread>
#include <utility>
class joining_thread {
    std::thread t_;
public:
    joining_thread() noexcept = default;
    template<class... Args>
    explicit joining_thread(Args&&... a): t_(std::forward<Args>(a)...) {}
    joining_thread(joining_thread&&) noexcept = default;
    joining_thread& operator=(joining_thread&& o) noexcept {
        if(t_.joinable()) t_.join();
        t_ = std::move(o.t_); return *this;
    }
    joining_thread(const joining_thread&) = delete;
    joining_thread& operator=(const joining_thread&) = delete;
    ~joining_thread(){ if(t_.joinable()) t_.join(); }   // never terminate()
    std::thread& get(){ return t_; }
};
```
This is essentially the pre-C++20 ancestor of `std::jthread` (Anthony Williams' `scoped_thread`).

3.
```cpp
#include <chrono>
#include <thread>
#include <vector>
#include <iostream>
int main(){
    using clk = std::chrono::steady_clock;
    auto task = []{ volatile int x=0; for(int i=0;i<100;++i) x+=i; };

    auto t0=clk::now();
    for(int i=0;i<10000;++i){ std::thread t(task); t.join(); }  // create+join each
    auto t1=clk::now();

    unsigned k=std::max(1u,std::thread::hardware_concurrency());
    std::vector<std::thread> pool;
    auto per = 10000/k;
    for(unsigned c=0;c<k;++c) pool.emplace_back([&]{ for(unsigned i=0;i<per;++i) task(); });
    for(auto& t:pool) t.join();
    auto t2=clk::now();

    std::cout << "per-task threads: "
              << std::chrono::duration_cast<std::chrono::milliseconds>(t1-t0).count() << " ms\n"
              << "pooled:           "
              << std::chrono::duration_cast<std::chrono::milliseconds>(t2-t1).count() << " ms\n";
}
```
Expect the per-task version to be **much slower** — creation/teardown dominates the tiny work; pooling amortizes it. (Exact numbers vary by machine.)

4.
```cpp
#include <thread>
#include <stop_token>
#include <iostream>
#include <chrono>
int main(){
    std::stop_source src;
    auto body = [](std::stop_token st, int id){
        while(!st.stop_requested())
            std::this_thread::sleep_for(std::chrono::milliseconds(5));
        std::cout << "worker " << id << " stopped\n";
    };
    std::jthread a(body, src.get_token(), 1);
    std::jthread b(body, src.get_token(), 2);
    std::this_thread::sleep_for(std::chrono::milliseconds(30));
    src.request_stop();     // one signal stops BOTH
}
```
5.
```cpp
#include <thread>
#include <iostream>
#ifdef __linux__
#include <pthread.h>
#endif
int main(){
    std::thread t([]{ std::this_thread::sleep_for(std::chrono::milliseconds(50)); });
#ifdef __linux__
    pthread_setname_np(t.native_handle(), "worker");
    char name[16]={};
    pthread_getname_np(t.native_handle(), name, sizeof name);
    std::cout << "name=" << name << '\n';   // name=worker
#endif
    t.join();
}
```

**Scenario answers:** 1 — CPU-bound: ~8 threads (≈ cores) processed as a pool of 32 tasks over 8 workers; more threads just context-switch. I/O-bound: many more (dozens/hundreds) since threads block, or use async I/O. 2 — The detached thread references a local that dies → use-after-free; works in tests by luck (timing) but crashes when scheduling differs; fix by joining/pooling/value-capture. 3 — False sharing: both counters share a 64-byte cache line, so cores fight over it; pad/align each to its own line. 4 — Use a bounded thread pool or async/event-driven I/O; don't blindly spawn 10k OS threads (memory + context switches); for mostly-waiting connections, an async reactor scales best. 5 — Forcible kill can stop a thread while it holds a lock or mid-invariant, permanently deadlocking others or corrupting state; cooperative cancellation lets the thread stop at a safe point — same rationale as Java deprecating `Thread.stop()`.

---

## 18. Memory Tricks

- **"Kitchen = process, Cooks = threads."** Cooks share the pantry (memory); that sharing is the source of all concurrency pain.
- **"J is for Join"** — `std::jthread` **j**oins automatically. Prefer it.
- **"Copy by default, `ref` on purpose."** Thread args are copied unless you say `std::ref`.
- **"Join before you look."** Never read a thread's result before `join()`.
- **"Detach = Danger."** Both start with D. Prefer join.
- **"No kill switch, only a stop request."** Cancellation is cooperative.
- **"Vexing parse → use braces."** `std::thread t{Callable{}};`.
- **Thread-count rule: "CPU-bound = cores, I/O-bound = more."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A thread is an independent flow of execution inside a process; all threads in a process **share memory** (heap, globals, file handles) but each has its **own stack**. `std::thread` is a small, **move-only** handle that starts an OS thread immediately when constructed with a callable. Every joinable `std::thread` must be **`join()`ed or `detach()`ed** before destruction, or the program calls `std::terminate()`. Arguments are **copied** into the thread by default; use `std::ref`/`std::cref` to pass references (and then you own the lifetime/synchronization problem). To get results out, write to a shared location and read after `join()`, or use futures (Ch 40). C++20's **`std::jthread`** is the better default: it auto-joins (RAII) and supports **cooperative cancellation** via `std::stop_token`. There is **no safe forcible kill** of a thread — a thread must choose to stop. Performance-wise, thread creation is costly, so pool threads; size pools near `hardware_concurrency()` for CPU-bound work; and beware oversubscription and false sharing. Everything that makes concurrency *hard* (races, deadlocks) comes from the shared memory introduced here and is tackled in Ch 39–42.

**Pointer-based recap:**
- → **Concurrency** = tasks in progress (structure); **parallelism** = simultaneous execution (needs cores).
- → **Process** = own address space; **thread** = shares address space, owns a stack.
- → `std::thread` = **move-only handle**; constructing it **starts** the thread.
- → **Join or detach** before destruction, else `std::terminate()`.
- → `join()` = wait + makes results visible (happens-before). `detach()` = abandon (danger).
- → Args are **copied**; `std::ref`/`std::cref` to pass references; `std::move` for move-only.
- → No return channel built in → shared var + join, or `future`/`promise`/`async`.
- → `hardware_concurrency()` = hint (may be 0 → clamp ≥ 1); `this_thread::sleep_for/yield/get_id`.
- → **`std::jthread`** (C++20) = auto-join + `stop_token` cooperative cancellation → **preferred**.
- → `thread_local` = one instance per thread (avoids sharing).
- → Uncaught exception in a thread → `std::terminate()`; catch inside or use futures.
- → Perf: creation cost → **pool**; size to cores for CPU-bound; watch **oversubscription** and **false sharing**.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── THREADS CHEAT SHEET ─────────────────────────┐
│ #include <thread>   compile: g++ -std=c++20 -Wall -Wextra -pthread    │
│                                                                       │
│ CREATE (starts now):  std::thread t(callable, args...);   // move-only│
│   member fn:          std::thread t(&C::m, &obj, args...);            │
│   by reference:       std::thread t(f, std::ref(x));                  │
│   move-only arg:      std::thread t(f, std::move(uptr));              │
│                                                                       │
│ END OF LIFE (pick one, mandatory):                                    │
│   t.join();    // wait; makes results visible (happens-before)        │
│   t.detach();  // abandon (DANGER: lifetime!)                         │
│   else destroying joinable → std::terminate()                         │
│                                                                       │
│ jthread (C++20, PREFER):                                              │
│   std::jthread jt([](std::stop_token st){ while(!st.stop_requested())…│
│   dtor = request_stop() + join()   |  jt.request_stop()               │
│                                                                       │
│ this_thread:  get_id()  sleep_for(dur)  sleep_until(tp)  yield()       │
│ info:  std::thread::hardware_concurrency()  // hint, may be 0 → clamp  │
│ per-thread state:  thread_local T v;                                  │
│                                                                       │
│ ARGS ARE COPIED by default. Exceptions escaping a thread → terminate. │
│ No forcible kill → cooperative cancellation only.                     │
│                                                                       │
│ PERF: creation costly → pool; CPU-bound≈cores; beware oversubscription│
│        & false sharing (alignas(64)).                                 │
│ RESULTS: shared var + join, OR future/promise/async (Ch 40).          │
└───────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Process vs thread* = separate vs shared address space (thread owns only its stack).
- *Forgot to join* = `std::terminate()`; use `jthread` to auto-join.
- *Thread args* = copied; `std::ref` for references.
- *Get result* = write shared + join, or future/async.
- *Kill a thread* = you can't safely; use `stop_token` cooperatively.
- *How many threads* = ≈ cores for CPU-bound, more for I/O-bound; pool them.

---

*End of Chapter 38. Next: [Chapter 39 — Mutexes, Locks & Condition Variables](ch39-mutex-locks-condvar.md), where we tame the shared-memory danger this chapter introduced.*
