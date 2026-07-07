# Chapter 37 — Coroutines & Modules Overview

> **Frequency:** ⭐⭐ (Occasionally Asked) | **Difficulty:** Hard (concepts) / Medium (awareness) | **Expected interview time:** 10–20 min | **Importance:** 7/10
>
> **Section:** S8 Modern C++ | **Week:** 5 | **Prerequisites:** Ch 01 (Compilation & Linking), Ch 05 (Preprocessor/Modules intro), Ch 30 (Templates), Ch 34/36 (modern C++). Awareness of threads (Ch 38) helps.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a coroutine is
   - 4.2 The three coroutine keywords: `co_await`, `co_yield`, `co_return`
   - 4.3 The machinery: promise type, coroutine handle, awaitables
   - 4.4 Stackless coroutines & the heap frame
   - 4.5 Generators & async: the two big use cases
   - 4.6 Why coroutines are "library-heavy" in C++20
   - 4.7 What a module is
   - 4.8 Module interface vs implementation units
   - 4.9 `import`, `export`, and the global module fragment
   - 4.10 Modules vs headers: what changes and what doesn't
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

- Explain what a **coroutine** is — a function that can **suspend and resume** — and how it differs from an ordinary function.
- Identify the **three coroutine keywords** (`co_await`, `co_yield`, `co_return`) and what each does.
- Describe the **coroutine machinery** at an overview level: the **promise type**, the **coroutine handle**, **awaitables**, and the **heap-allocated frame**.
- Distinguish the two main uses: **generators** (lazy sequences) and **asynchronous tasks**.
- Explain why C++20 coroutines are a **language mechanism with library types you must supply** (no ready-made `generator`/`task` until C++23).
- Explain what a **module** is and the problems it solves versus textual `#include`.
- Read and write basic **module interface** (`export module`) and **implementation** units, and use `import`.
- Compare **modules vs headers** and know the current toolchain-maturity caveats (as of 2026).

---

## 2. Prerequisites

- **Ch 01 — Compilation & Linking / Ch 05 — Modules intro:** the header/TU model. Modules replace textual inclusion, so understanding `#include` and the ODR is essential.
- **Ch 30 — Templates:** coroutine promise/awaitable types are usually templates.
- **Ch 34/36 — modern C++:** `constexpr`, RAII, vocabulary types appear in coroutine helpers.
- **Ch 38 — Threads** (forward reference): async coroutines relate to concurrency but do **not** themselves create threads.

This is an **overview** chapter: the goal is confident awareness and the ability to read/explain, not to implement a production coroutine library.

---

## 3. Intuition & Real-World Analogy

### The problem coroutines solve

An ordinary function runs top to bottom and returns **once**. But many problems want a function that can **pause in the middle, hand back a value or control, and later continue from exactly where it left off** — with all its local variables intact:

- **Lazy sequences (generators):** produce values one at a time on demand (e.g., "give me the next Fibonacci number") without computing or storing the whole sequence.
- **Asynchronous code:** "start this network read, *suspend* until data arrives, then *resume* here" — written as straight-line code instead of nested callbacks.

A **coroutine** is a function that can **suspend** (freeze its state) and later **resume**. C++20 added the keywords; the *behavior* (what suspending means, what value it yields) is defined by helper types you provide.

### The problem modules solve

`#include` is a **textual paste** (Ch 01): every TU re-parses tens of thousands of lines of headers, macros leak across boundaries, include order matters, and builds are slow. **Modules** replace textual inclusion with a **compiled, importable interface**: the compiler parses a module *once*, stores its interface, and `import`s are fast symbol lookups — no re-parsing, no macro leakage, faster builds, cleaner encapsulation.

### Analogies

- **Coroutine = a bookmark in a book.** An ordinary reader reads a book cover-to-cover in one sitting (function runs to completion). A coroutine reader can **place a bookmark**, put the book down (suspend), do something else, then **open to the bookmark** and continue (resume) — the story's state (which page, what's happened) is preserved.
- **Generator = a vending machine that makes one snack per button press.** It doesn't pre-make 1000 snacks; each `co_yield` dispenses the next on demand.
- **Modules = a pre-assembled furniture kit vs raw lumber.** `#include` ships raw lumber you must cut and assemble every time (re-parse). A module ships a pre-built, sealed component you just plug in (`import`) — faster and no sawdust (macros) spilling into your room.

---

## 4. Complete Explanation (Theory)

### 4.1 What a coroutine is

A **coroutine** is any function whose body uses one of `co_await`, `co_yield`, or `co_return`. The presence of these keywords tells the compiler to transform the function into a **resumable state machine**: instead of a normal stack frame that vanishes on return, the coroutine gets a **coroutine frame** (usually heap-allocated) that stores its state (locals, the suspension point) so it can be **suspended** and **resumed** later.

Key difference from a normal function:

| Ordinary function | Coroutine |
|-------------------|-----------|
| Runs to completion, returns once | Can suspend and resume many times |
| Locals live on the stack, destroyed on return | Locals live in the coroutine frame across suspensions |
| Caller blocks until it returns | Caller gets a handle/return object immediately on first suspension |

### 4.2 The three coroutine keywords

- **`co_await expr`** — *suspend* the coroutine until `expr` (an *awaitable*) is ready; may return a value when resumed. The core of asynchronous code.
- **`co_yield value`** — *produce* a value to the caller and suspend; resumed later to produce the next. The core of generators. (`co_yield x` is defined as `co_await promise.yield_value(x)`.)
- **`co_return value`** — *finish* the coroutine, optionally with a final value (analogous to `return`).

A function using **any** of these is a coroutine. You cannot use plain `return` in a coroutine (use `co_return`), and coroutines can't be `constexpr`, `consteval`, or `main`, nor have plain varargs.

### 4.3 The machinery: promise type, coroutine handle, awaitables

C++20 coroutines are **low-level**: the language defines *transformations*, and you (or a library) provide the types that give them meaning. The pieces:

- **Return object** — what the coroutine "returns" to its caller (e.g., a `Generator<T>` or `Task<T>`). Its type must expose a nested **`promise_type`**.
- **Promise type (`promise_type`)** — controls the coroutine's behavior via required member functions the compiler calls:
  - `get_return_object()` — builds the return object.
  - `initial_suspend()` / `final_suspend()` — return awaitables deciding whether to suspend at start/end (`std::suspend_always` or `std::suspend_never`).
  - `return_value(v)` / `return_void()` — handle `co_return`.
  - `yield_value(v)` — handle `co_yield`.
  - `unhandled_exception()` — handle exceptions escaping the body.
- **Coroutine handle (`std::coroutine_handle<Promise>`)** — a lightweight handle to resume (`.resume()`/`operator()`), query (`.done()`), or destroy (`.destroy()`) the coroutine, and access its promise (`.promise()`).
- **Awaitable / awaiter** — a type with `await_ready()`, `await_suspend(handle)`, `await_resume()` that defines what `co_await` does. `std::suspend_always` (always suspend) and `std::suspend_never` (never suspend) are the built-in trivial ones.

You rarely write all this by hand in application code; libraries (cppcoro, Boost.Asio, folly, and C++23's `std::generator`) provide the return/promise types.

### 4.4 Stackless coroutines & the heap frame

C++20 coroutines are **stackless**: they do **not** have their own runtime stack. When suspended, only the coroutine's own frame (its locals and bookkeeping) is preserved — not the whole call stack. The **coroutine frame** holds:

- the promise object,
- the (copied) parameters,
- the local variables that live across suspension points,
- the current suspend point (a resume index).

This frame is usually **heap-allocated** (via `operator new`), though the compiler may **elide** the allocation (HALO — Heap Allocation eLision Optimization) when the coroutine's lifetime is provably bounded (e.g., a generator fully consumed in a loop). Because it's stackless, a coroutine can only suspend itself, not arbitrary functions it calls.

### 4.5 Generators & async: the two big use cases

**Generator (lazy sequence)** — uses `co_yield`:
```cpp
Generator<int> fib() {                  // Generator<T> is a user/library type
    int a = 0, b = 1;
    while (true) { co_yield a; auto t = a + b; a = b; b = t; }
}
```
Each `co_yield` hands the next value to the consumer and suspends; the infinite loop is fine because it only advances on demand. In C++23 this is standardized as **`std::generator<T>`**.

**Asynchronous task** — uses `co_await`:
```cpp
Task<std::string> read_file(std::string path) {
    auto handle = co_await open_async(path);   // suspend until open completes
    auto data   = co_await read_async(handle); // suspend until read completes
    co_return data;                            // finish with the result
}
```
This reads like synchronous code but suspends without blocking a thread — the runtime resumes it when I/O completes. Coroutines themselves don't create threads; an executor/event loop drives resumption.

### 4.6 Why coroutines are "library-heavy" in C++20

C++20 shipped the **language mechanism** (keywords + the promise/awaitable protocol) but **almost no ready-to-use types** (only `std::coroutine_handle`, `std::suspend_always/never`, `std::coroutine_traits`). There was **no standard `generator` or `task`** in C++20 — you had to write the boilerplate or use a third-party library (cppcoro). **C++23 adds `std::generator`.** This is why coroutines feel harder than other C++20 features: the "hello world" requires defining a promise type. In interviews, *awareness* of the mechanism and use cases is usually enough at SDE-II level.

### 4.7 What a module is

A **module** is a named unit of code whose interface the compiler compiles **once** into a binary artifact (a **BMI** — Binary Module Interface), which other TUs `import` without re-parsing. A module explicitly **exports** the names that form its public interface; everything else is private to the module, even if physically in the same file. This replaces the header's "paste all declarations, hope macros/guards behave" model.

```cpp
// math.ixx (or math.cppm) — a module interface unit
export module math;             // declares this file as the interface of module 'math'
export int add(int a, int b);   // exported (public)
int helper();                   // NOT exported (module-private)
```

```cpp
// main.cpp
import math;                    // no textual paste; fast interface import
int main() { return add(2, 3); }
```

### 4.8 Module interface vs implementation units

- **Module interface unit** — begins with `export module name;`. Declares (and may define) the exported entities. There is exactly one **primary** interface unit per module.
- **Module implementation unit** — begins with `module name;` (no `export`). Contains definitions of things declared in the interface; not directly importable.
- **Module partitions** — split a large module into pieces (`export module math:trig;`) for organization.

```cpp
// math.ixx  (interface)
export module math;
export int add(int, int);       // declaration exported

// math.cpp  (implementation)
module math;                    // implementation unit of 'math'
int add(int a, int b){ return a + b; }   // definition (no re-export needed)
```

Templates and `inline` functions typically must be **defined in the interface** (like headers) because instantiation needs the definition — modules don't change that requirement.

### 4.9 `import`, `export`, and the global module fragment

- **`import name;`** — bring in another module's exported names. `import <vector>;` / `import std;` (C++23) import standard-library modules where supported.
- **`export`** — mark a declaration (or a block/namespace) as part of the module's public interface. `export namespace ns { ... }` exports everything in the block.
- **Global module fragment** — a leading section starting with `module;` before `export module`, used to `#include` legacy headers the module needs:
```cpp
module;                 // global module fragment
#include <cstdio>       // legacy header usable here
export module logger;
export void log(const char* s){ std::printf("%s\n", s); }
```
- **`export import name;`** — re-export an imported module (transitive interface).

### 4.10 Modules vs headers: what changes and what doesn't

| Aspect | Headers (`#include`) | Modules (`import`) |
|--------|----------------------|--------------------|
| Mechanism | Textual paste (preprocessor) | Compiled interface (BMI) |
| Parsed per TU | Yes (slow) | Once (fast) |
| Macros | Leak across includes | **Do not** leak through `import` |
| Include order | Can matter | Irrelevant |
| Encapsulation | All declarations visible | Only `export`ed names visible |
| Include guards | Needed | Not needed |
| ODR for templates/inline | Define in header | Define in interface unit |
| Build system support | Universal | Improving; needs module-aware build (as of 2026) |

**What doesn't change:** templates/`inline` still need their definitions visible where instantiated (now in the interface unit); the ODR still applies; linking still happens. Modules mainly fix *how declarations are shared and parsed*, not the fundamental compile/link model. **Toolchain maturity (2026):** GCC, Clang, and MSVC all support modules to varying degrees, and `import std;` works on recent toolchains, but build-system integration (CMake, etc.) is still stabilizing — headers remain the pragmatic default in many projects.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Ordinary function vs coroutine

```text
   ORDINARY:  call ─► [run top→bottom] ─► return once ─► frame destroyed

   COROUTINE: call ─► [run] ─┬─ co_yield/co_await ─► SUSPEND (frame kept on heap)
                             │                            │ caller does other work
                             └───────── resume() ◄────────┘
                             ... may suspend/resume many times ...
                             co_return ─► final_suspend ─► frame destroyed
```

### 5.2 The coroutine frame

```text
   coroutine frame (heap, unless elided):
   ┌───────────────────────────────┐
   │ promise object                │  ← controls behavior (yield/return/exception)
   │ copied parameters             │
   │ locals living across suspends │
   │ resume point (state index)    │
   └───────────────────────────────┘
        ▲
   std::coroutine_handle ──► resume() / done() / destroy() / promise()
```

### 5.3 Generator flow (`co_yield`)

```text
   auto g = fib();          // nothing computed yet (initial_suspend)
   g.next() ─► resume ─► co_yield 0 ─► SUSPEND, value=0
   g.next() ─► resume ─► co_yield 1 ─► SUSPEND, value=1
   g.next() ─► resume ─► co_yield 1 ─► SUSPEND, value=1
   ... lazy: each value produced ON DEMAND ...
```

### 5.4 Async flow (`co_await`)

```text
   Task<T> f(){
       co_await A;   ── suspend ──► (I/O in flight, thread FREE) ──► resume ──►
       co_await B;   ── suspend ──► ...                          ──► resume ──►
       co_return r;  ── done
   }
   (no thread blocked while suspended; executor resumes on completion)
```

### 5.5 Headers vs modules build

```text
   HEADERS:  each .cpp  ─► paste 30k lines of <header> ─► parse AGAIN ─► slow
   MODULES:  math.ixx ─► compile ONCE ─► [BMI]
             each .cpp ─► import math ─► fast symbol lookup (no re-parse)
                              macros do NOT leak through import
```

---

## 6. Syntax Reference

```cpp
#include <coroutine>   // std::coroutine_handle, suspend_always/never

// ---- Coroutine keywords (make a function a coroutine) ----
// co_await <awaitable>;    // suspend until ready
// co_yield <value>;        // produce a value and suspend (generators)
// co_return <value>;       // finish (with optional value)

// ---- Minimal generator scaffolding (C++20; C++23 has std::generator) ----
template <class T>
struct Generator {
    struct promise_type {
        T current;
        Generator get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(T v) { current = v; return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
    std::coroutine_handle<promise_type> h;
    explicit Generator(std::coroutine_handle<promise_type> hh) : h(hh) {}
    ~Generator() { if (h) h.destroy(); }
    Generator(const Generator&) = delete;
    Generator(Generator&& o) noexcept : h(o.h) { o.h = {}; }
    bool next() { h.resume(); return !h.done(); }
    T value() const { return h.promise().current; }
};

// ---- Modules ----
// interface unit (e.g. math.ixx / math.cppm):
//   export module math;
//   export int add(int, int);
// implementation unit (math.cpp):
//   module math;
//   int add(int a,int b){ return a+b; }
// consumer:
//   import math;
// global module fragment for legacy headers:
//   module;
//   #include <cstdio>
//   export module logger;
```

---

## 7. Worked Examples (Copyable, Compilable)

> Coroutine programs need the `<coroutine>` header and C++20. The generator scaffolding below is self-contained.

### Example 1 — A finite generator

```cpp
// ex1_gen.cpp
#include <coroutine>
#include <iostream>
#include <exception>
#include <utility>

template <class T>
struct Generator {
    struct promise_type {
        T current;
        Generator get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(T v) { current = v; return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
    std::coroutine_handle<promise_type> h;
    explicit Generator(std::coroutine_handle<promise_type> hh) : h(hh) {}
    ~Generator() { if (h) h.destroy(); }
    Generator(const Generator&) = delete;
    Generator(Generator&& o) noexcept : h(o.h) { o.h = {}; }
    bool next() { h.resume(); return !h.done(); }
    T value() const { return h.promise().current; }
};

Generator<int> range(int begin, int end) {
    for (int i = begin; i < end; ++i) co_yield i;
}

int main() {
    auto g = range(1, 5);
    while (g.next()) std::cout << g.value() << ' ';
    std::cout << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_gen.cpp -o ex1 && ./ex1
```

Expected output:

```text
1 2 3 4 
```

### Example 2 — Lazy infinite Fibonacci (only compute what you take)

```cpp
// ex2_fib.cpp
#include <coroutine>
#include <iostream>
#include <exception>

template <class T>
struct Generator {
    struct promise_type {
        T current;
        Generator get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(T v) { current = v; return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
    std::coroutine_handle<promise_type> h;
    explicit Generator(std::coroutine_handle<promise_type> hh) : h(hh) {}
    ~Generator() { if (h) h.destroy(); }
    Generator(const Generator&) = delete;
    Generator(Generator&& o) noexcept : h(o.h) { o.h = {}; }
    bool next() { h.resume(); return !h.done(); }
    T value() const { return h.promise().current; }
};

Generator<long long> fib() {
    long long a = 0, b = 1;
    while (true) { co_yield a; long long t = a + b; a = b; b = t; }  // infinite is fine — lazy
}

int main() {
    auto g = fib();
    for (int i = 0; i < 10; ++i) { g.next(); std::cout << g.value() << ' '; }
    std::cout << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_fib.cpp -o ex2 && ./ex2
```

Expected output:

```text
0 1 1 2 3 5 8 13 21 34 
```

### Example 3 — A trivial `co_await` task that runs to completion synchronously

```cpp
// ex3_task.cpp
#include <coroutine>
#include <iostream>
#include <exception>

struct Task {
    struct promise_type {
        Task get_return_object() { return {}; }
        std::suspend_never initial_suspend() { return {}; }   // start eagerly
        std::suspend_never final_suspend() noexcept { return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
};

Task run() {
    std::cout << "step 1\n";
    co_await std::suspend_never{};   // does not actually suspend
    std::cout << "step 2\n";
    co_return;
}

int main() {
    run();   // runs to completion because we never truly suspend
    std::cout << "done\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_task.cpp -o ex3 && ./ex3
```

Expected output:

```text
step 1
step 2
done
```

### Example 4 — Suspend/resume by hand via the coroutine handle

```cpp
// ex4_resume.cpp
#include <coroutine>
#include <iostream>
#include <exception>

struct Stepper {
    struct promise_type {
        Stepper get_return_object() {
            return Stepper{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
    std::coroutine_handle<promise_type> h;
    explicit Stepper(std::coroutine_handle<promise_type> hh) : h(hh) {}
    ~Stepper() { if (h) h.destroy(); }
    Stepper(const Stepper&) = delete;
    Stepper(Stepper&& o) noexcept : h(o.h) { o.h = {}; }
    bool step() { if (!h.done()) h.resume(); return !h.done(); }
};

Stepper counter() {
    std::cout << "A\n"; co_await std::suspend_always{};
    std::cout << "B\n"; co_await std::suspend_always{};
    std::cout << "C\n";
}

int main() {
    auto s = counter();       // suspended at start (initial_suspend = suspend_always)
    std::cout << "-- resume 1 --\n"; s.step();   // prints A, suspends
    std::cout << "-- resume 2 --\n"; s.step();   // prints B, suspends
    std::cout << "-- resume 3 --\n"; s.step();   // prints C, finishes
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_resume.cpp -o ex4 && ./ex4
```

Expected output:

```text
-- resume 1 --
A
-- resume 2 --
B
-- resume 3 --
C
```

### Example 5 — Modules (illustrative; requires a module-aware build)

```cpp
// math.ixx  — module interface unit
export module math;

export int add(int a, int b) { return a + b; }
export int mul(int a, int b) { return a * b; }
int internal_helper() { return 42; }   // NOT exported → invisible to importers
```

```cpp
// main.cpp — consumer
import math;
#include <iostream>

int main() {
    std::cout << add(2, 3) << ' ' << mul(4, 5) << '\n';
    // internal_helper();   // ERROR: not exported
    return 0;
}
```

Build (GCC 14+ example; exact flags vary by toolchain and version):

```bash
g++ -std=c++20 -fmodules-ts -c math.ixx -o math.o
g++ -std=c++20 -fmodules-ts main.cpp math.o -o app && ./app
```

Expected output:

```text
5 20
```

> Module build commands and flags differ across GCC/Clang/MSVC and CMake versions (as of 2026). The *concept* — compile the interface once, `import` it — is what matters for interviews. Treat this example as illustrative rather than a fixed recipe.

---

## 8. Step-by-Step Walkthrough

Trace `range(1, 5)` from Example 1 to see suspension/resumption.

**Step 1 — Call `range(1, 5)`.** Because the body contains `co_yield`, the compiler treats `range` as a coroutine. It:
- allocates the **coroutine frame** (heap), copying parameters `begin=1, end=5`;
- constructs the **promise object**;
- calls `promise.get_return_object()` → builds the `Generator<int>` (holding the coroutine handle) returned to `main`;
- calls `promise.initial_suspend()` → returns `std::suspend_always` → the coroutine **suspends immediately**, *before* running any body code.

So after `auto g = range(1,5);`, **nothing has been computed yet** — `g` holds a suspended coroutine.

**Step 2 — First `g.next()`.** `next()` calls `h.resume()`. The coroutine resumes at the top of the body: enters the loop, `i=1`, hits `co_yield i`. `co_yield 1` = `co_await promise.yield_value(1)`:
- `yield_value(1)` stores `current = 1` and returns `std::suspend_always` → the coroutine **suspends** again, right after producing `1`.
- `resume()` returns; `h.done()` is false → `next()` returns `true`. `main` prints `g.value()` = `1`.

**Step 3 — Subsequent `next()` calls.** Each resume continues the loop from just after the `co_yield`: `i` becomes 2, 3, 4, each `co_yield`ing and suspending. `main` prints `2 3 4`.

**Step 4 — Loop ends.** When `i` reaches `5`, the `for` condition `i < end` fails; the loop exits; the coroutine reaches the end of the body → `promise.return_void()` runs, then `final_suspend()` returns `std::suspend_always` → the coroutine **suspends at the end** (so the frame isn't destroyed yet), and `h.done()` becomes true. The next `next()` sees `done()` → returns `false` → the `while` loop in `main` stops.

**Step 5 — Destruction.** When `g` goes out of scope, `~Generator()` calls `h.destroy()`, which runs any remaining cleanup and frees the coroutine frame.

**Interview takeaway:** the coroutine's **locals (`i`, `begin`, `end`) survive across suspensions** because they live in the heap frame, not a transient stack frame. `initial_suspend`/`final_suspend`/`yield_value` are the customization points the compiler calls; `co_yield x` desugars to `co_await promise.yield_value(x)`. This "lazy, resumable" behavior is what makes generators produce values on demand.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (pre-C++20) | Modern (C++20/23) |
|--------|--------------------|--------------------|
| Lazy sequences | Hand-written iterator classes / callbacks | Coroutine **generators** (`co_yield`); `std::generator` (C++23) |
| Async code | Callbacks, state machines, `std::future`+threads | Coroutine **tasks** (`co_await`) |
| Suspendable functions | Not possible in the language | Coroutines (C++20) |
| Sharing declarations | Headers + `#include` | **Modules** (`import`/`export`) |
| Compile speed from headers | Re-parse per TU | Interface compiled once (BMI) |
| Macro hygiene | Leak across includes | Don't leak through `import` |
| Standard library modules | N/A | `import std;` (C++23, toolchain-dependent) |

Legacy note: before coroutines, "generators" were emulated with stateful iterator classes or Boost.Coroutine (stackful). Async was callback-hell or manual state machines. Modules were prototyped as "Modules TS" for years before C++20 standardized them; adoption is still ongoing in 2026.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Coroutines / generators | `co_yield`/`co_await` (stackless) | none | Loom/virtual threads; `Stream`/`Iterator` | `async`/`.await`; `Iterator`+generators (nightly) | `yield` generators; `async`/`await` |
| Suspend mechanism | Stackless, heap frame | N/A | Virtual threads (stackful) | Stackless futures (`Future`) | Stackless (frame objects) |
| Ready-made types | Minimal (C++20); `std::generator` (C++23) | N/A | Rich stdlib | `Future`, ecosystem (tokio) | `generator`, `asyncio` |
| Module system | Modules (C++20) | headers only | `module` (Java 9+) / packages | `mod`/crates (built-in) | packages/`import` |
| Macro leakage | Fixed by modules | Yes (headers) | N/A | N/A (hygienic macros) | N/A |

**Big picture:** C++ coroutines are **stackless** (like Rust `async` and Python generators) — closest in spirit to Python's `yield`/`await` and Rust's `async`/`.await`, but C++ exposes the raw machinery (promise/awaitable) rather than shipping batteries-included types until C++23. Java's virtual threads (Project Loom) take a *stackful* approach instead. For modules, Rust's crate/`mod` system is the gold standard of "built-in, fast, hygienic"; C++ modules aim to bring similar benefits to a language historically dominated by textual `#include`.

---

## 11. Compiler Behavior & Memory Implications

- **Coroutine transformation:** the compiler rewrites the coroutine body into a state machine with a resume/destroy function pair, storing state in the **coroutine frame**.
- **Heap allocation of the frame:** the frame is allocated via `operator new` (a custom `operator new` in the promise can override this). Size depends on locals crossing suspend points. **HALO** (Heap Allocation eLision Optimization) can remove the allocation when the compiler proves the coroutine's frame doesn't outlive the caller (common for consumed-in-place generators) — turning it into stack storage.
- **`coroutine_handle` is a thin pointer** to the frame; copying it is cheap (it's non-owning — you must `destroy()` exactly once via the owning wrapper).
- **Dangling risk:** a `coroutine_handle` outliving its frame, or capturing references to caller locals that die, is UB. The owning return type (RAII) must manage `destroy()`.
- **Modules → BMI:** the interface compiles to a **Binary Module Interface** file the compiler reuses; this is *not* a header and *not* an object file. `import` reads the BMI (fast) instead of re-parsing source. Macros are **not** part of the exported interface (they don't cross `import`).
- **Linking unchanged:** modules still produce object code that links normally; the ODR still governs definitions.

## 12. Performance Considerations

- **Coroutines: cheap suspend/resume, one-time frame cost.** Suspending/resuming is a jump plus state save/restore — far cheaper than an OS thread context switch. The main cost is the **frame allocation** (mitigated by HALO). Prefer patterns where the compiler can elide the allocation (consume generators locally).
- **Async without threads:** `co_await` lets one thread juggle thousands of in-flight operations (like an event loop), avoiding thread-per-connection overhead — a big win for I/O-bound servers.
- **Generators avoid materializing whole sequences:** compute-on-demand saves memory and time when consumers stop early (e.g., `take(10)` of an infinite range).
- **Watch frame size:** many/large locals across suspends inflate the frame; keep coroutine locals lean.
- **Modules speed up builds:** parsing an interface once instead of per-TU can cut compile times substantially on large codebases; they also reduce accidental recompilation from header churn (importers don't recompile unless the interface changes).
- **Measure:** coroutine allocations with heap profilers; whether HALO fired via assembly/`-O2`. Build-time gains from modules with `-ftime-report` and clean/incremental build comparisons.

---

## 13. Common Mistakes

- **Using `return` instead of `co_return`** in a coroutine → compile error. Coroutines must use `co_return`.
- **Dangling coroutine frame / handle:** destroying the owning object while a handle is still used, or resuming a `done()`/destroyed coroutine → UB. Manage lifetime with RAII; check `done()` before `resume()`.
- **Capturing references to caller locals** in a coroutine that outlives them → dangling. Prefer capturing by value into the frame (parameters are copied into the frame).
- **Expecting coroutines to create threads** — they don't. `co_await` suspends; something else (executor/event loop) must resume. Without a driver, an async coroutine just... suspends.
- **Forgetting `final_suspend() noexcept`** — it must be `noexcept`.
- **Assuming C++20 ships `generator`/`task`** — it does not (C++23 adds `std::generator`); in C++20 you write or import the types.
- **Modules: putting template/`inline` definitions only in the implementation unit** — like headers, their definitions must be in the interface where importers can instantiate them.
- **Expecting macros to cross `import`** — they don't; macros are not exported. Use the global module fragment for legacy header macros the module itself needs.
- **Mixing modules and headers carelessly** — ordering and the global module fragment rules matter; toolchain quirks abound (2026).
- **Overusing coroutines** for trivial synchronous logic where a plain function or loop is clearer.

---

## 14. Best Practices & Coding Standards

- **Prefer a library** (C++23 `std::generator`, cppcoro, Asio, folly) over hand-rolling promise types in application code.
- **Wrap coroutine handles in RAII** owning types that `destroy()` exactly once; make them move-only.
- **Keep coroutine locals small**; avoid large objects living across suspend points to limit frame size.
- **Pass data into coroutines by value** (copied into the frame) rather than by reference to short-lived caller locals.
- **Make `final_suspend()` `noexcept`** and handle exceptions in `unhandled_exception()`.
- **Use coroutines for the right jobs:** lazy sequences and async I/O; not as a substitute for simple loops.
- **Modules:** put the public interface (including templates/`inline`) in the interface unit; keep private helpers unexported; use the global module fragment only for necessary legacy `#include`s.
- **Adopt modules incrementally** given 2026 toolchain/build-system maturity; keep headers where the ecosystem requires them.
- **Document the driver/executor** an async coroutine requires so callers know how it gets resumed.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (usually awareness-level at SDE-II):**

- *"What is a coroutine and how does it differ from a normal function?"* — Suspends/resumes; state kept in a heap frame.
- *"What are `co_await`, `co_yield`, `co_return`?"* — await/suspend, yield a value, finish.
- *"What are coroutines used for?"* — Generators (lazy sequences) and async I/O without blocking threads.
- *"Do coroutines create threads?"* — No; they suspend/resume; an executor drives them.
- *"Why are C++20 coroutines considered hard?"* — Low-level; you supply promise/awaitable types (no `generator`/`task` until C++23).
- *"What problem do modules solve?"* — Slow header re-parsing, macro leakage, weak encapsulation.
- *"Modules vs headers?"* — Compiled interface vs textual paste; faster builds, no macro leak.

**Real industry usage:**

- **Async I/O frameworks**: Boost.Asio, folly, cppcoro, and game/networking engines use coroutines to write non-blocking I/O as straight-line code (replacing callback hell).
- **Generators**: lazy data pipelines, parsers, and range producers; C++23 `std::generator` standardizes this.
- **High-throughput servers**: coroutine-per-request scales far beyond thread-per-request for I/O-bound workloads.
- **Modules**: large organizations (and the standard library itself) are gradually adopting modules to cut build times; `import std;` is emerging on modern toolchains.
- **Awareness matters**: at SDE-II you're expected to *explain* these features and their trade-offs even if you don't implement coroutine libraries daily.

---

## 16. FAQs

**Q: What makes a function a coroutine?**
A: Using any of `co_await`, `co_yield`, or `co_return` in its body. The compiler then transforms it into a resumable state machine with a heap-allocated frame.

**Q: What do the three keywords do?**
A: `co_await` suspends until an awaitable is ready (async); `co_yield` produces a value and suspends (generators); `co_return` finishes the coroutine, optionally with a value.

**Q: Do coroutines run on their own thread?**
A: No. They suspend and resume on whatever thread calls `resume()`. Asynchronous behavior comes from an executor/event loop that resumes them when work completes — not from the coroutine itself.

**Q: Why do C++20 coroutines need so much boilerplate?**
A: C++20 provides the *mechanism* (keywords + promise/awaitable protocol) but few ready types. You define a `promise_type` (or use a library). C++23 adds `std::generator` to reduce this.

**Q: Where does a coroutine's state live?**
A: In a **coroutine frame**, usually heap-allocated, holding the promise, copied parameters, and locals that cross suspend points. The compiler may elide the allocation (HALO).

**Q: What is a module?**
A: A named unit whose interface the compiler compiles once into a Binary Module Interface (BMI) that others `import` — replacing textual `#include`. Only `export`ed names are visible; macros don't leak.

**Q: Are modules faster than headers?**
A: Generally yes — the interface is parsed once instead of per translation unit, and importers don't recompile unless the interface changes. Real gains depend on toolchain/build-system support (still maturing in 2026).

**Q: Do modules replace headers everywhere today?**
A: Not yet in practice. They're standardized and increasingly supported, but ecosystem/build-system maturity means headers remain common; adopt modules incrementally.

**Q: Can templates go in modules?**
A: Yes, but like headers, template/`inline` definitions must be in the **interface unit** so importers can instantiate them.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A coroutine is a function that can:
   A) Only return once B) Suspend and resume C) Run on many threads D) Not have locals
2. Which keyword yields a value from a generator?
   A) `co_await` B) `co_yield` C) `co_return` D) `yield`
3. `co_await` is primarily for:
   A) Generators B) Suspending until an awaitable is ready (async) C) Returning D) Loops
4. A coroutine's state is stored in:
   A) The caller's stack B) A coroutine frame (often heap) C) A register D) Static memory
5. Coroutines in C++ are:
   A) Stackful B) Stackless C) Thread-based D) Process-based
6. C++20 coroutines create threads:
   A) Always B) Never (need an executor to resume) C) One per await D) Two
7. `co_yield x` desugars to:
   A) `co_return x` B) `co_await promise.yield_value(x)` C) `return x` D) `x++`
8. C++20 ships a standard generator type:
   A) Yes B) No (C++23 adds `std::generator`) C) Only for int D) In `<vector>`
9. `final_suspend()` must be:
   A) `const` B) `noexcept` C) `virtual` D) `constexpr`
10. `std::coroutine_handle` is:
    A) A thread B) A lightweight handle to resume/destroy a coroutine C) A mutex D) A future
11. A module interface unit begins with:
    A) `module name;` B) `export module name;` C) `#include` D) `import name;`
12. `import` differs from `#include` because it:
    A) Pastes text B) Uses a compiled interface (no re-parse) C) Is slower D) Needs guards
13. Macros defined in a module:
    A) Leak to importers B) Do NOT cross `import` C) Are errors D) Become exports
14. Non-`export`ed names in a module are:
    A) Public B) Module-private (invisible to importers) C) Deprecated D) Inline
15. The global module fragment (`module;`) is used to:
    A) Export everything B) `#include` legacy headers C) End a module D) Import std
16. Coroutine locals that cross a suspend point:
    A) Are lost B) Live in the coroutine frame C) Go to registers D) Become static
17. HALO refers to:
    A) A thread pool B) Heap Allocation eLision Optimization C) A header D) A module
18. Which is a valid coroutine keyword misuse?
    A) `co_return` in a coroutine B) plain `return` value in a coroutine C) `co_yield` D) `co_await`
19. Async coroutines are resumed by:
    A) The coroutine itself B) An executor/event loop C) The linker D) The preprocessor
20. Modules mainly improve:
    A) Runtime speed B) Build speed & encapsulation C) Binary size always D) Threading

### 17.2 Output Prediction (10)

Use the `Generator<T>`/`Stepper` scaffolding from the examples.

1. `range(1,4)` consumed fully with `next()`/`value()` — output?
2. `fib()` taking 5 values — output?
3. In Example 4's `counter()`, output of three `step()` calls (with the `-- resume --` lines)?
4. `range(3,3)` (begin==end) — how many values produced?
5. A generator `once()` that does `co_yield 99; ` then ends — values produced?
6. Example 3's `run()` — output order?
7. A generator with `initial_suspend()` = `suspend_always` — is any value computed before the first `next()`?
8. `Generator<char> letters(){ co_yield 'a'; co_yield 'b'; }` consumed — output?
9. Given infinite `fib()`, does taking 3 values loop forever? (yes/no + why)
10. After a generator is fully consumed, does calling `next()` again return true or false?

### 17.3 Debugging (10)

1. A coroutine uses `return 5;` and won't compile. Fix?
2. `final_suspend()` isn't `noexcept` → compile error. Fix?
3. A generator captures a reference to a caller local that dies; resuming reads garbage. Fix?
4. An async coroutine "does nothing" — no output after the first `co_await`. Why?
5. Calling `h.resume()` on a `done()` coroutine crashes. Fix?
6. `Generator` copies its `coroutine_handle` in a copy ctor → double `destroy()`. Fix?
7. A programmer expects `import math;` to bring in a macro defined in `math`. Why doesn't it?
8. Templates defined only in a module *implementation* unit cause importers to fail instantiation. Fix?
9. A coroutine frame is huge; suspend/resume is slow to set up. Likely cause and mitigation?
10. `main()` is written as a coroutine (uses `co_return`) → error. Why?

### 17.4 Coding (10)

1. Write a `Generator<int>` `range(begin, end, step)` and consume it.
2. Write a generator that yields the first N squares.
3. Write a generator that yields characters of a `std::string` one at a time.
4. Add a range-for interface (`begin()`/`end()` with an iterator) to the `Generator` type.
5. Write a `take(gen, n)` helper that collects the first `n` values into a `std::vector`.
6. Write a generator `count_down(n)` yielding `n, n-1, ..., 1`.
7. Write a `Stepper`-style coroutine that prints three messages across manual `resume()`s.
8. Sketch a module `mathmod` exporting `add`/`sub` with a private helper; write the consumer.
9. Sketch a module with a **global module fragment** including `<cstdio>` and exporting a `log` function.
10. Write a generator producing an infinite stream of a repeated value and take 5.

### 17.5 Advanced Coding (5)

1. Implement a range-`for`-compatible `Generator<T>` (iterator with `operator++`, `operator*`, `operator!=`) and use it in `for (auto x : gen)`.
2. Implement a `Task<T>` with `co_await`/`co_return` that stores the result in the promise and exposes it; drive it synchronously.
3. Implement a simple awaitable that logs on `await_ready`/`await_suspend`/`await_resume` and use it with `co_await`.
4. Implement `zip(genA, genB)` that yields pairs until either generator ends.
5. Sketch a module partition layout for a `geometry` module (`geometry:point`, `geometry:shapes`) and the primary interface that re-exports them.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain how you'd model a lazy infinite sequence in C++20 and why coroutines beat a hand-written iterator." 
2. **(Bloomberg/HFT-style)** "We have callback-hell async networking. How do coroutines simplify it, and what's the runtime cost?" 
3. **(Meta-style)** "Our build takes 40 minutes due to header re-parsing. Pitch modules — benefits and migration risks (2026)." 
4. **(Systems-style)** "A coroutine reads garbage after resuming. Walk through likely lifetime bugs." *Expected: dangling captured references / destroyed frame.*
5. **(NVIDIA-style)** "Do C++20 coroutines run in parallel on their own? How would you actually get concurrency?" *Expected: no; need an executor/thread pool to resume them.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `1 2 3` (then loop stops).
2. `0 1 1 2 3`.
3. `-- resume 1 --` `A` `-- resume 2 --` `B` `-- resume 3 --` `C` (interleaved as in Example 4).
4. Zero values (`begin==end` → loop body never runs).
5. One value: `99`.
6. `step 1`, `step 2`, `done`.
7. No — `initial_suspend = suspend_always` suspends before any body code; nothing computed until first `next()`.
8. `ab`.
9. No — taking 3 values resumes only 3 times; the infinite loop advances lazily, one value per resume, so it stops after 3.
10. `false` — once `done()`, `next()`/`step()` returns false.

**Debugging:**
1. Use `co_return 5;` (or `co_return;` for void). Coroutines can't use plain `return`.
2. Mark it `std::suspend_always final_suspend() noexcept { return {}; }`.
3. Don't capture references to short-lived caller locals; pass by value (parameters are copied into the frame) or ensure the referent outlives the coroutine.
4. Nothing resumes it. `co_await` suspended the coroutine; an executor/event loop (or manual `resume()`) must drive it. Provide a driver.
5. Check `if (!h.done()) h.resume();` before resuming; never resume a completed/destroyed coroutine.
6. Make `Generator` move-only (delete copy, implement move that nulls the source handle) so `destroy()` runs once.
7. Macros are not part of a module's exported interface; they don't cross `import`. Provide the value via an exported `constexpr`/function instead.
8. Move template/`inline` definitions into the module **interface** unit so importers can instantiate them.
9. Too many/large locals live across suspend points, inflating the frame. Reduce locals crossing suspends; help the compiler elide (HALO) by keeping the coroutine's use local.
10. `main` cannot be a coroutine (the standard forbids it); also constructors, destructors, `constexpr`/`consteval` functions can't be coroutines.

**Coding (reference solutions, using the Example 1 `Generator<T>` scaffolding):**

1.
```cpp
Generator<int> range(int b, int e, int step){ for(int i=b;i<e;i+=step) co_yield i; }
// consume: auto g=range(0,10,2); while(g.next()) std::cout<<g.value()<<' ';  // 0 2 4 6 8
```
2.
```cpp
Generator<int> squares(int n){ for(int i=0;i<n;++i) co_yield i*i; }
```
3.
```cpp
Generator<char> chars(std::string s){ for(char c: s) co_yield c; }  // s copied into frame
```
4. See Advanced #1 for the iterator; then `for (int x : range(1,5)) ...`.
5.
```cpp
#include <vector>
template<class G, class T=long long>
std::vector<T> take(G& g, int n){ std::vector<T> out; while(n-- && g.next()) out.push_back(g.value()); return out; }
```
6.
```cpp
Generator<int> count_down(int n){ for(int i=n;i>=1;--i) co_yield i; }
```
7.
```cpp
// Stepper counter(){ std::cout<<"A\n"; co_await std::suspend_always{};
//                    std::cout<<"B\n"; co_await std::suspend_always{}; std::cout<<"C\n"; }
// drive: auto s=counter(); s.step(); s.step(); s.step();
```
8.
```cpp
// mathmod.ixx
export module mathmod;
export int add(int a,int b){ return a+b; }
export int sub(int a,int b){ return a-b; }
int helper(){ return 0; }        // private
// main.cpp
import mathmod;
#include <iostream>
int main(){ std::cout<<add(2,3)<<sub(9,4); }  // 55
```
9.
```cpp
module;                 // global module fragment
#include <cstdio>
export module logger;
export void log(const char* s){ std::printf("%s\n", s); }
```
10.
```cpp
Generator<int> repeat(int v){ while(true) co_yield v; }
// take 5: auto g=repeat(7); for(int i=0;i<5;++i){ g.next(); std::cout<<g.value(); } // 77777
```

**Advanced (reference sketches):**

1.
```cpp
#include <coroutine>
#include <iostream>
#include <exception>
template<class T>
struct Generator {
    struct promise_type {
        T current;
        Generator get_return_object(){ return Generator{std::coroutine_handle<promise_type>::from_promise(*this)}; }
        std::suspend_always initial_suspend(){ return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(T v){ current=v; return {}; }
        void return_void(){}
        void unhandled_exception(){ std::terminate(); }
    };
    std::coroutine_handle<promise_type> h;
    explicit Generator(std::coroutine_handle<promise_type> hh): h(hh) {}
    ~Generator(){ if(h) h.destroy(); }
    Generator(const Generator&)=delete;
    Generator(Generator&& o) noexcept: h(o.h){ o.h={}; }
    struct iterator {
        std::coroutine_handle<promise_type> h;
        bool operator!=(std::default_sentinel_t) const { return !h.done(); }
        iterator& operator++(){ h.resume(); return *this; }
        T operator*() const { return h.promise().current; }
    };
    iterator begin(){ h.resume(); return iterator{h}; }
    std::default_sentinel_t end(){ return {}; }
};
Generator<int> nums(){ for(int i=1;i<=3;++i) co_yield i; }
int main(){ for(int x: nums()) std::cout<<x<<' '; std::cout<<'\n'; } // 1 2 3
```
2.
```cpp
#include <coroutine>
#include <iostream>
#include <exception>
template<class T>
struct Task {
    struct promise_type {
        T value{};
        Task get_return_object(){ return Task{std::coroutine_handle<promise_type>::from_promise(*this)}; }
        std::suspend_never initial_suspend(){ return {}; }   // eager
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_value(T v){ value=v; }
        void unhandled_exception(){ std::terminate(); }
    };
    std::coroutine_handle<promise_type> h;
    explicit Task(std::coroutine_handle<promise_type> hh): h(hh) {}
    ~Task(){ if(h) h.destroy(); }
    Task(const Task&)=delete;
    Task(Task&& o) noexcept: h(o.h){ o.h={}; }
    T get(){ return h.promise().value; }
};
Task<int> compute(){ co_return 21*2; }
int main(){ auto t=compute(); std::cout<<t.get()<<'\n'; } // 42
```
3.
```cpp
#include <coroutine>
#include <iostream>
struct LoggingAwaitable {
    bool await_ready() const noexcept { std::cout<<"ready\n"; return false; }
    void await_suspend(std::coroutine_handle<> h) const noexcept { std::cout<<"suspend\n"; h.resume(); }
    void await_resume() const noexcept { std::cout<<"resume\n"; }
};
// use inside a coroutine: co_await LoggingAwaitable{};
int main(){}
```
4. `zip` sketch: resume both generators each step; yield `std::pair{a.value(), b.value()}` while both `next()` succeed; stop when either is done. (Requires a `Generator<std::pair<...>>` and careful lifetime handling.)
5.
```cpp
// geometry-point.ixx :  export module geometry:point;   export struct Point{ double x,y; };
// geometry-shapes.ixx:  export module geometry:shapes;  import :point; export struct Circle{ Point c; double r; };
// geometry.ixx       :  export module geometry;  export import :point;  export import :shapes;
// consumer           :  import geometry;  // sees Point and Circle
```

---

## 18. Memory Tricks

- **"Coroutine = bookmark."** It can pause and resume where it left off.
- **"await / yield / return → suspend-for / produce / finish."** The three `co_` verbs.
- **"Stackless: only the frame is saved, on the heap."**
- **"Coroutines don't spawn threads — an executor resumes them."**
- **"C++20 = engine, C++23 = `std::generator` batteries."**
- **"Module = compile once, import many; macros don't leak."**
- **"`export module` = interface; `module` = implementation."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A **coroutine** is a function that can **suspend and resume**, keeping its state in a (usually heap-allocated, stackless) **coroutine frame**. A function becomes a coroutine by using **`co_await`** (suspend until an awaitable is ready — async), **`co_yield`** (produce a value and suspend — generators), or **`co_return`** (finish). The C++20 design is **low-level**: you (or a library) supply a **`promise_type`** (with `get_return_object`, `initial_suspend`, `final_suspend`, `yield_value`/`return_value`, `unhandled_exception`) and use a **`std::coroutine_handle`** to resume/destroy; **awaitables** (`await_ready`/`await_suspend`/`await_resume`) define `co_await`. C++20 shipped almost no ready types (only handles and `suspend_always/never`); **C++23 adds `std::generator`**. Coroutines **don't create threads** — an executor/event loop resumes them; their power is lazy generators and non-blocking async written as straight-line code. **Modules** replace textual `#include` with a **compiled, importable interface** (BMI): the interface is parsed **once**, only `export`ed names are visible, **macros don't leak through `import`**, and builds get faster with better encapsulation — while the ODR and linking model are unchanged, and templates/`inline` still live in the interface unit. As of 2026, coroutine libraries and module/build-system support are maturing; at SDE-II level, confident *awareness* and the ability to explain use cases and trade-offs is the bar.

**Pointer-based recap:**
- → **Coroutine** = suspendable/resumable function; state in a (heap, stackless) **frame**.
- → **`co_await`** (async suspend), **`co_yield`** (generator value + suspend), **`co_return`** (finish).
- → **Machinery**: `promise_type` + `std::coroutine_handle` + **awaitables** (`await_ready/suspend/resume`).
- → **`co_yield x`** = `co_await promise.yield_value(x)`; `initial_suspend`/`final_suspend`(noexcept) are customization points.
- → **Don't spawn threads**; an **executor/event loop** resumes them.
- → **C++20** = mechanism only (no `generator`/`task`); **C++23** adds `std::generator`.
- → **Uses**: lazy **generators**, non-blocking **async** I/O.
- → **Module** = compile interface **once** → **BMI** → fast `import`; only `export`ed names visible; **macros don't leak**.
- → **`export module m;`** (interface) vs **`module m;`** (implementation); global module fragment (`module;`) for legacy `#include`.
- → **Modules vs headers**: faster builds, encapsulation, no include-order/guards; ODR & linking unchanged; templates in the interface.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── COROUTINES & MODULES CHEAT SHEET ────────────────┐
│ COROUTINE = function that can SUSPEND & RESUME (stackless, heap frame)│
│   co_await x   → suspend until awaitable x ready   (async)         │
│   co_yield  v  → produce v and suspend             (generators)    │
│   co_return v  → finish (optional value)                          │
│   (any co_* keyword makes the function a coroutine; no plain return)│
│                                                                    │
│ MACHINERY (you/library supply):                                    │
│   promise_type: get_return_object, initial_suspend, final_suspend  │
│      (noexcept), yield_value/return_value, unhandled_exception     │
│   std::coroutine_handle<P>: resume() done() destroy() promise()    │
│   awaitable: await_ready / await_suspend / await_resume            │
│   built-ins: std::suspend_always / std::suspend_never              │
│                                                                    │
│ FACTS: no threads spawned (executor resumes) | frame usually heap  │
│   (HALO may elide) | C++20 = mechanism, C++23 adds std::generator  │
│ USES: lazy generators | non-blocking async I/O                     │
│                                                                    │
│ MODULES: compile interface ONCE → BMI → fast import                │
│   export module m;   // interface unit (exports public names)      │
│   module m;          // implementation unit                        │
│   import m;          // consumer (no textual paste)                │
│   module; #include <legacy>  // global module fragment             │
│   export import m2;  // re-export                                  │
│   ✔ macros DON'T leak through import ; only export'd names visible  │
│   ✗ ODR/linking unchanged ; templates/inline in the INTERFACE unit │
│ 2026: features standardized; build-system support still maturing   │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file    │
└────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- Coroutine = a function that can **suspend and resume**; state in a heap **frame**.
- `co_await` (async), `co_yield` (generator), `co_return` (finish).
- Coroutines **don't create threads**; an executor resumes them.
- C++20 = mechanism only; **`std::generator` arrives in C++23**.
- Module = **compile interface once, `import` many**; macros don't leak; only `export`ed names visible.
- `export module` = interface unit; `module` = implementation unit.

---

*End of Chapter 37. Next: [Week 5 Revision Sheet](week-05-revision.md).*
