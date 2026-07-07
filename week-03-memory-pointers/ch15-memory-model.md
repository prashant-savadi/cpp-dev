# Chapter 15 — Memory Model: Stack, Heap & Program Layout

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 10/10
>
> **Section:** S3 Memory Management | **Week:** 3 | **Prerequisites:** Ch 01 (Compilation & Linking Model). Basic C++ syntax (functions, `int main`).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What "memory" means to a program
   - 4.2 The five segments of a process
   - 4.3 The stack in depth
   - 4.4 The heap (free store) in depth
   - 4.5 Static/global storage & the data/BSS segments
   - 4.6 Text (code) & read-only data
   - 4.7 Storage duration & the four kinds
   - 4.8 Virtual memory: what the addresses really are
   - 4.9 Stack vs heap — the full comparison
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

- Name the **five memory segments** of a running C++ process (text, rodata, data, BSS, heap, stack) and say exactly what lives in each.
- Explain what a **stack frame** is, how it is created and destroyed, and why stack allocation is nearly free.
- Explain what the **heap** (free store) is, why it is slower, and who is responsible for freeing it.
- Distinguish the four **storage durations**: automatic, static, dynamic, and thread-local.
- Explain **virtual memory** at the level an interviewer expects: why two programs can both "use address `0x400000`", and what pages are.
- Predict *where* any given variable lives (stack, heap, static, or code) just by reading its declaration.
- Explain and avoid **stack overflow**, **dangling stack pointers**, and **heap exhaustion**.
- Read a memory-layout diagram and reason about which way the stack and heap grow.

---

## 2. Prerequisites

- **Chapter 01 — The Compilation & Linking Model.** You should know that a program becomes an executable containing sections like `.text`, `.data`, `.bss`, and that the OS *loads* this file into memory before running it. This chapter picks up exactly where "loading & execution" left off.
- You can read a function with local variables and a call to another function.
- **No prior OS knowledge is assumed.** Virtual memory, pages, and address spaces are all defined here the first time they appear.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Every value your program manipulates — an `int`, a string, an object — must live *somewhere* in the computer's memory (RAM) while the program runs. But different values have very different lifetimes:

- A loop counter `i` is needed for a few microseconds and then never again.
- A configuration object might need to live for the entire duration of the program.
- A large buffer whose size is only known at runtime must be created on demand and destroyed when you are done.

C++ gives you **different regions of memory with different rules** so that each kind of value can be stored in the cheapest, safest place. Understanding these regions is the foundation for *everything* else in this week: pointers, `new`/`delete`, smart pointers, RAII, and every memory bug.

### Analogy: a restaurant kitchen

Think of a busy restaurant:

| Kitchen concept | Memory concept |
|-----------------|----------------|
| The **prep counter** where a chef lays out ingredients for the current dish, then sweeps clean when the dish is plated | The **stack** — scratch space for the current function; automatically cleaned up when the function returns |
| The **walk-in storeroom** where you request "10 kg of flour" and must remember to put unused stock back yourself | The **heap** — you request memory explicitly and must return it explicitly |
| The **printed recipe cards** on the wall — read-only, never change | The **text/rodata** segment — your compiled code and constants |
| The **standing pantry staples** (salt, oil) that are always there from open to close | **Static/global** storage — created at startup, destroyed at shutdown |

Two insights fall out immediately:

1. **The prep counter (stack) is fast because there is no bookkeeping** — the chef just uses the next free bit of counter and wipes it after. The storeroom (heap) is slower because someone has to track what is checked out and what is returned.
2. **If you hand a customer a note that says "your food is on prep counter spot #3", that note is worthless the moment the counter is wiped.** That is *exactly* a dangling pointer to a local variable — the #1 beginner memory bug.

### Why this feature exists

Languages *could* put everything on the heap (like naïve interpreters do), but that is slow and needs a garbage collector. C++ gives you the stack for the common, short-lived case (fast, automatic) and the heap for the flexible case (manual, powerful). This split is the source of both C++'s speed and its famous footguns.

---

## 4. Complete Explanation (Theory)

### 4.1 What "memory" means to a program

**Memory** is a giant array of bytes, each with a numeric **address** (like an index). A pointer is just such an address. When a program runs, the operating system gives it an **address space**: a range of addresses it is allowed to use. On a 64-bit machine that range is astronomically large (theoretically 2⁶⁴ addresses), but only tiny portions are actually backed by physical RAM at any moment (see §4.8).

The loader (from Ch 01) carves this address space into **segments**, each with its own purpose and access rules.

### 4.2 The five segments of a process

A typical C++ process is laid out like this (addresses increase downward here for readability; the classic textbook picture with high addresses on top is in §5):

| Segment | Contents | Lifetime | Writable? | Grows? |
|---------|----------|----------|-----------|--------|
| **Text (code)** | Machine instructions of your program | Whole run | No (read-only + executable) | No |
| **Rodata** | String literals, `const` globals, vtables | Whole run | No | No |
| **Data** | Initialized globals/statics (`int g = 5;`) | Whole run | Yes | No |
| **BSS** | Zero-initialized globals/statics (`int g;`) | Whole run | Yes | No |
| **Heap** | Objects from `new`/`malloc` | Until you free them | Yes | **Grows up** (toward high addresses) |
| **Stack** | Local variables, function bookkeeping | Per function call | Yes | **Grows down** (toward low addresses) |

> **Term — segment:** a contiguous region of the address space with uniform purpose and protection (read/write/execute). "Segment" here is a loose, portable term; the ELF file format (Ch 01) calls the file-level pieces **sections** (`.text`, `.data`, `.bss`, `.rodata`), which the loader maps into these run-time segments.

**BSS** ("Block Started by Symbol", a historical name) is a clever optimization: globals that start at zero don't need to store thousands of zero bytes in the executable file. The file just records *"reserve N zeroed bytes"*, and the loader zero-fills them. That is why `int big[1'000'000];` (uninitialized global) adds almost nothing to your file size, but `int big[1'000'000] = {1, ...};` (initialized) would.

### 4.3 The stack in depth

The **call stack** (or just "the stack") is a region that grows and shrinks as functions are called and return. Each function call pushes a **stack frame** (also called an **activation record**).

> **Term — stack frame:** the block of stack memory belonging to one function call. It holds that call's local variables, saved registers, the return address (where to jump back to when the function finishes), and space for arguments.

Key mechanics:

- The CPU has a **stack pointer** register (`rsp` on x86-64) that points to the current top of the stack.
- **Calling** a function pushes a new frame: the stack pointer moves (on most systems, *downward* to a lower address). Allocating locals is just "move the stack pointer by N bytes" — essentially free.
- **Returning** pops the frame: the stack pointer moves back, instantly reclaiming all locals. Their destructors run first (for objects), in **reverse order of construction**.
- Frames are strictly **LIFO** (Last-In, First-Out): the most recently called function is always the one on top and the first to return.

Because allocation is "adjust one register" and deallocation is automatic, **stack allocation is one of the fastest operations a computer does**. The trade-offs: the stack is **small** (typically 1–8 MB per thread) and its objects **die when their function returns**.

```cpp
void g() { int z = 3; }   // frame for g pushed, then popped
void f() {
    int y = 2;            // lives in f's frame
    g();                  // g's frame sits on top of f's, then vanishes
}                         // f's frame popped here; y gone
```

### 4.4 The heap (free store) in depth

The **heap** (the C++ standard calls it the **free store**) is memory you allocate **explicitly** and must free **explicitly**. You ask for a block of a chosen size at runtime; you get back a **pointer** to it; the block stays alive until you `delete`/`free` it (or the program ends).

> **Term — free store vs heap:** In strict standardese, `new`/`delete` use the *free store* and `malloc`/`free` use the *heap*. In practice they usually share the same underlying allocator, and interviewers use the words interchangeably. This book says "heap" for the general region and notes the distinction where it matters (Ch 17).

Why the heap exists — the stack can't do these:
- **Runtime-determined size:** a buffer whose length you only learn while running.
- **Lifetime beyond one function:** an object created in `f()` that must outlive `f()`'s return.
- **Large objects:** things too big for the small stack.

The cost: the allocator must **search** for a free block of the right size, **record** that it is in use, and later **reclaim** it — real work, often hundreds of times slower than a stack bump (see Ch 17 for how allocators work internally). And if you forget to free, you get a **memory leak** (Ch 21).

```cpp
int* p = new int(42);   // 4 bytes on the heap, p (on the stack) points to them
// ... use *p ...
delete p;               // you must do this, or leak
```

### 4.5 Static/global storage & the data/BSS segments

Variables with **static storage duration** live for the entire program: from before `main` starts until after it ends. Three ways to get them:

```cpp
int g_initialized = 7;       // global with a value  -> DATA segment
int g_zero;                  // global, no value      -> BSS (zero-initialized)
void f() {
    static int calls = 0;    // local but STATIC       -> DATA/BSS, persists across calls
    ++calls;
}
```

- A `static` local is initialized **once**, the first time control reaches its definition (thread-safe since C++11 — the compiler inserts a guard), and retains its value between calls.
- Global/`namespace`-scope objects are constructed at program startup and destroyed at shutdown in reverse order (within a TU; cross-TU order is unspecified — the infamous **static initialization order fiasco**).

### 4.6 Text (code) & read-only data

- The **text segment** holds the machine code of your functions. It is marked read-only and executable, which is why you cannot (portably) modify code at runtime, and why writing through a bad pointer into code space faults.
- **Rodata** holds constants that never change: string literals (`"hello"`), `const` global data, and compiler-generated tables like **vtables** (Ch 08). This is why modifying a string literal is undefined behavior:

```cpp
char* s = (char*)"hi";   // points into rodata (and is ill-formed in C++ without the cast)
s[0] = 'H';              // UB: writing to read-only memory -> likely crash
```

### 4.7 Storage duration & the four kinds

The C++ standard classifies every object by **storage duration** — *how long its storage lasts*. This is the precise, standard vocabulary; "stack/heap" are the common implementations.

| Storage duration | Created | Destroyed | Typical location | How you get it |
|------------------|---------|-----------|------------------|----------------|
| **Automatic** | When declaration is reached | When enclosing block exits | Stack | ordinary local variable |
| **Static** | Before first use / at startup | At program end | Data/BSS | `static`, global, `namespace`-scope |
| **Dynamic** | When you call `new`/`malloc` | When you `delete`/`free` | Heap | `new`, `make_unique`, etc. |
| **Thread** (C++11) | When the thread starts | When the thread ends | Per-thread storage | `thread_local` |

Memorize this table — interviewers love "what's the storage duration of X?" and "which of these outlives its function?"

### 4.8 Virtual memory: what the addresses really are

Modern OSes do **not** give programs raw physical RAM addresses. Instead each process sees a private **virtual address space**, and the CPU's **MMU** (Memory Management Unit) translates virtual addresses to physical ones using **page tables**.

> **Term — page:** a fixed-size chunk of memory (commonly 4 KB) that is the unit of mapping between virtual and physical memory. Virtual pages map to physical **frames**; some pages may not be in RAM at all (swapped to disk).

Consequences an interviewer expects you to know:

- **Isolation:** two processes can both use virtual address `0x400000` — they map to *different* physical frames. One process cannot see another's memory. This is why C++ addresses you print are virtual, and differ from run to run (with ASLR).
- **Lazy backing:** allocating memory (even a huge `new`) often just reserves virtual addresses; physical frames are attached lazily on first touch (**demand paging**). This is why `malloc` of 1 GB can "succeed" instantly.
- **Protection per page:** each page has read/write/execute bits — the mechanism behind read-only text/rodata and non-executable stacks (a security feature).
- **Page fault:** touching a page not currently backed triggers a trap; the OS brings it in (from disk or zero-fills) and resumes you. A fault to an *invalid* page is the classic **segmentation fault**.

You do not manage pages directly in normal C++, but this model explains segfaults, why the stack has a hard size limit (a **guard page** below it faults on overflow), and why heap addresses look nothing like "byte 0".

### 4.9 Stack vs heap — the full comparison

| Aspect | Stack | Heap |
|--------|-------|------|
| Allocation | Move stack pointer (≈1 instruction) | Search free list / call allocator |
| Speed | Extremely fast | Much slower (10×–1000×) |
| Deallocation | Automatic on scope exit | Manual (`delete`/`free`) or via RAII/smart ptr |
| Size | Small (1–8 MB/thread), fixed | Large (limited by RAM+swap) |
| Size known when | Compile time (mostly) | Runtime OK |
| Lifetime | Tied to scope | Arbitrary; you decide |
| Fragmentation | None (LIFO) | Yes (Ch 16) |
| Typical failure | **Stack overflow** (crash) | `std::bad_alloc` / `nullptr`; **leaks** |
| Cache behavior | Excellent (hot, contiguous) | Variable (scattered) |
| Thread safety | Each thread has its own stack | Shared; allocator must synchronize |

Interview soundbite: *"Prefer the stack; reach for the heap only when you need runtime size, a lifetime beyond the current scope, or an object too large for the stack — and then wrap it in a smart pointer."*

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The classic process address-space map

```text
        HIGH ADDRESSES  (e.g. 0x7fff_ffff_ffff)
   ┌───────────────────────────────────────────┐
   │              command-line args / env       │
   ├───────────────────────────────────────────┤
   │                  STACK                      │
   │   grows DOWNWARD  ↓  (toward low addresses) │
   │   [main frame][f frame][g frame] ...        │
   │                                             │
   │                  ↓                          │
   │        ~~~~~~~ (large gap) ~~~~~~~          │
   │                  ↑                          │
   │                                             │
   │   grows UPWARD  ↑  (toward high addresses)  │
   │                  HEAP  (free store)         │
   ├───────────────────────────────────────────┤
   │   BSS   — zero-init globals/statics         │
   ├───────────────────────────────────────────┤
   │   DATA  — initialized globals/statics       │
   ├───────────────────────────────────────────┤
   │   RODATA — string literals, const, vtables  │
   ├───────────────────────────────────────────┤
   │   TEXT  — machine code (read-only, exec)    │
   └───────────────────────────────────────────┘
        LOW ADDRESSES  (e.g. 0x0000_0000_0000)

  Stack and heap grow TOWARD each other. If they meet:
  stack overflow / allocation failure.
```

### 5.2 Stack frames during nested calls

```text
Program: main() calls f(), f() calls g().

 time ──►      after main       after call f      after call g       after g returns
              ┌──────────┐     ┌──────────┐      ┌──────────┐        ┌──────────┐
 high addr    │ main:    │     │ main:    │      │ main:    │        │ main:    │
              │  a, b    │     │  a, b    │      │  a, b    │        │  a, b    │
              └──────────┘     ├──────────┤      ├──────────┤        └──────────┘
                               │ f:       │      │ f:       │         (f,g frames
                               │  y       │      │  y       │          popped)
                               │ ret→main │      │ ret→main │
                               └──────────┘      ├──────────┤
                                                 │ g:       │
                                                 │  z       │
                                                 │ ret→f    │
 low addr                                        └──────────┘  ◄─ stack pointer (top)

 LIFO: g (last in) is first out. Its locals vanish the instant it returns.
```

### 5.3 Where does each variable live? (decode by declaration)

```text
   int   g = 1;                 // DATA  (global, initialized)
   int   h;                     // BSS   (global, zero-init)
   const char* msg = "hello";   // msg -> DATA/stack; "hello" bytes -> RODATA

   void f() {
       int      x;              // STACK (automatic)
       static   int s = 0;      // DATA/BSS (persists across calls)
       int*     p = new int(5); // p -> STACK ; the int(5) -> HEAP
       int      arr[100];       // STACK (400 bytes in f's frame)
   }                            // x, p, arr gone; *p (heap) LEAKS if not deleted
```

### 5.4 A dangling pointer to a dead stack frame

```text
   int* bad() {
       int local = 42;      ┌────────────┐  bad's frame
       return &local;       │ local = 42 │◄─ &local
   }                        └────────────┘
        │                        ✗ frame popped on return
        ▼
   int* p = bad();   // p now points at reclaimed stack memory  → DANGLING
   *p;               // UB: reads memory that may be reused by the next call
```

---

## 6. Syntax Reference

```cpp
// ---- Automatic (stack) ----
int x = 5;                 // local variable, dies at end of scope
int arr[64];               // fixed-size array on the stack

// ---- Static / global ----
int g = 1;                 // global, static storage duration
static int fileLocal = 2;  // internal linkage + static duration (Ch 01)
void f() {
    static int counter = 0;    // one instance, persists across calls
    thread_local int perThread = 0;  // one instance PER THREAD (C++11)
}

// ---- Dynamic (heap) ----
int*  p   = new int(42);       // single object
int*  arr = new int[100];      // array form
delete p;                      // free single
delete[] arr;                  // free array  (must match new[] with delete[])

// ---- Prefer these (RAII, Ch 18/19) ----
#include <memory>
auto up = std::make_unique<int>(42);        // owns a heap int, auto-frees
auto vec = std::vector<int>(100);           // heap buffer, auto-managed

// ---- Inspecting sizes / addresses ----
sizeof(x);                 // size in bytes of the type/object
&x;                        // address-of (a pointer)
```

Compile everything in this book with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Print the address of each kind of storage

```cpp
// where.cpp — observe that different storage lives at very different addresses
#include <iostream>
#include <memory>

int g_data = 7;      // DATA
int g_bss;           // BSS

void report() {
    static int s = 0;            // static local
    int local = 0;               // automatic (stack)
    auto heap = std::make_unique<int>(0);  // dynamic (heap)

    std::cout << std::hex << std::showbase;
    std::cout << "text (function) : " << reinterpret_cast<const void*>(&report) << '\n';
    std::cout << "data  (g_data)  : " << static_cast<const void*>(&g_data)      << '\n';
    std::cout << "bss   (g_bss)   : " << static_cast<const void*>(&g_bss)       << '\n';
    std::cout << "static(s)       : " << static_cast<const void*>(&s)           << '\n';
    std::cout << "stack (local)   : " << static_cast<const void*>(&local)       << '\n';
    std::cout << "heap  (*heap)   : " << static_cast<const void*>(heap.get())   << '\n';
}

int main() { report(); }
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic where.cpp -o where && ./where
```

Expected output (exact addresses vary per run due to ASLR, but the *ordering pattern* is stable — code/data low, heap higher, stack very high):

```text
text (function) : 0x55e2a1b3c169
data  (g_data)  : 0x55e2a1b40010
bss   (g_bss)   : 0x55e2a1b40018
static(s)       : 0x55e2a1b40014
stack (local)   : 0x7ffd3c2f8abc
heap  (*heap)   : 0x55e2a3d1feb0
```

**What to notice:** the stack address (`0x7ffd...`) is enormously higher than everything else, and the heap sits above the static data — matching the map in §5.1.

### Example 2 — Stack lifetime vs heap lifetime

```cpp
// lifetime.cpp
#include <iostream>

int* makeOnStack() {
    int x = 99;
    return &x;          // BUG (for teaching): returns address of a dead local
}                       // x destroyed here

int* makeOnHeap() {
    int* p = new int(99);
    return p;           // OK: heap object outlives the function
}

int main() {
    int* heap = makeOnHeap();
    std::cout << "heap value: " << *heap << '\n';   // safe: 99
    delete heap;                                    // we own it -> we free it

    // The stack version is intentionally NOT dereferenced here — see §13.
    (void)makeOnStack;   // silence -Wunused for the teaching function
    std::cout << "done\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic lifetime.cpp -o lifetime && ./lifetime
```

Expected output:

```text
heap value: 99
done
```

> `makeOnStack` compiles but is deliberately unused because dereferencing its result is undefined behavior. GCC/Clang will warn `-Wreturn-local-addr` — a warning you should *never* ignore.

### Example 3 — `static` local persists across calls

```cpp
// static_local.cpp
#include <iostream>

int nextId() {
    static int id = 0;   // initialized ONCE, kept between calls
    return ++id;
}

int main() {
    std::cout << nextId() << ' ' << nextId() << ' ' << nextId() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic static_local.cpp -o static_local && ./static_local
```

Expected output:

```text
1 2 3
```

### Example 4 — Provoke a stack overflow (deep recursion)

```cpp
// stackoverflow.cpp — demonstrates the small, fixed size of the stack
#include <iostream>

int depth = 0;
void recurse() {
    char big[64 * 1024];   // 64 KB per frame; eats the stack quickly
    big[0] = 1;            // touch it so it isn't optimized away
    ++depth;
    if (depth % 100 == 0) std::cout << "depth = " << depth << '\n';
    recurse();             // no base case -> unbounded recursion
}

int main() {
    recurse();             // will crash with a stack overflow
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic stackoverflow.cpp -o stackoverflow
./stackoverflow
```

Expected behavior (prints increasing depths, then the OS kills it):

```text
depth = 100
depth = 200
...
Segmentation fault (core dumped)
```

**Lesson:** the stack is a small, bounded resource. Large or unbounded allocations belong on the heap (or must be bounded).

### Example 5 — Heap array with runtime size (and correct cleanup)

```cpp
// heap_array.cpp
#include <iostream>
#include <vector>

int main() {
    int n;
    std::cout << "how many? ";
    if (!(std::cin >> n) || n <= 0) { std::cout << "bad input\n"; return 1; }

    // Manual way (for teaching); prefer std::vector in real code:
    int* raw = new int[n];
    for (int i = 0; i < n; ++i) raw[i] = i * i;
    std::cout << "raw last = " << raw[n - 1] << '\n';
    delete[] raw;                 // MUST use delete[] for new[]

    // Idiomatic way:
    std::vector<int> v(n);
    for (int i = 0; i < n; ++i) v[i] = i * i;
    std::cout << "vec last = " << v.back() << '\n';   // frees itself
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic heap_array.cpp -o heap_array
echo 5 | ./heap_array
```

Expected output:

```text
how many? raw last = 16
vec last = 16
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 3-style** nested calls to cement how frames move. Consider:

```cpp
int add(int a, int b) { int s = a + b; return s; }
int main() { int r = add(2, 3); return r; }
```

**Step 1 — program loads.** Text/rodata/data/bss are mapped. `main`'s frame is about to be created; the stack pointer is near the top of the address space.

**Step 2 — enter `main`.** A frame for `main` is pushed. It reserves space for `r` (uninitialized so far) and the return address back into the C++ runtime.

```text
[ main frame: r=?, retaddr→runtime ]   ← stack top
```

**Step 3 — call `add(2, 3)`.** Arguments `2` and `3` are passed (in registers on x86-64, or on the stack per the ABI). A new frame for `add` is pushed *below* main's (lower address). It holds `a`, `b`, local `s`, and the return address back into `main`.

```text
[ main frame: r=?, retaddr→runtime ]
[ add  frame: a=2, b=3, s=?, retaddr→main ]   ← stack top now
```

**Step 4 — execute `add`.** `s = a + b = 5`. The return value `5` is placed in the return register (`eax`/`rax`).

**Step 5 — return from `add`.** `add`'s frame is popped: the stack pointer moves back up, instantly discarding `a`, `b`, `s`. Control jumps to the return address in `main`.

```text
[ main frame: r=?, retaddr→runtime ]   ← stack top again
```

**Step 6 — back in `main`.** `r` is assigned the return value `5`. Then `main` returns; its frame is popped; static/global destructors run; the process exits with code `5`.

**Key observations for interviews:**
- Locals are created by *reserving* frame space and destroyed by *un-reserving* it — no heap manager involved.
- The **return address** is what makes "go back to the caller" work; corrupting it (buffer overflow) is the basis of classic security exploits.
- Objects with destructors have those destructors called at the moment their frame/scope unwinds — the foundation of **RAII** (Ch 19).

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Runtime-sized local buffer | Raw `new[]`/`delete[]` (leak-prone) | `std::vector`, `std::make_unique<T[]>` |
| Heap object ownership | Raw pointer + manual `delete` | `unique_ptr`/`shared_ptr` (Ch 18) |
| `static` local thread safety | **Not** guaranteed thread-safe init | **Guaranteed** thread-safe init (C++11 "magic statics") |
| Per-thread storage | Platform-specific (`__thread`, TLS APIs) | Standard `thread_local` |
| Stack arrays of runtime size | Non-standard VLAs (a C99 GCC extension) | Not in standard C++ — use heap/`vector` |
| Zeroing globals | Same (BSS) | Same, plus `constinit` (C++20) to force static init |

Note: **Variable-Length Arrays** (`int a[n];` with runtime `n`) are **not standard C++** even though GCC accepts them as an extension. `-Wpedantic` flags them. Use `std::vector` instead.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Stack for locals | Yes | Yes | Yes (primitives + refs) | Yes | Frames exist, but objects are heap |
| Heap allocation | `new`/`delete`, smart ptrs | `malloc`/`free` | `new` (all objects) | `Box`, `Vec`, ownership | implicit (everything is an object) |
| Who frees heap | You (or RAII) | You | **GC** | Compiler via ownership/`Drop` | **GC** (refcount + cycle collector) |
| Manual free needed | Yes (or smart ptr) | Yes | No | No (ownership) | No |
| Dangling pointers possible | Yes | Yes | No (GC) | No (borrow checker) | No |
| Value types on stack | Yes (objects can be values) | Yes | Only primitives; objects are refs | Yes | No (all heap, `int` boxed) |
| Typical leak cause | forgot `delete` / cycles | forgot `free` | lingering references | rare (cycles via `Rc`) | reference cycles (mostly handled) |

**Big picture:** C++ and C expose the stack/heap split and make *you* responsible for the heap (C++ automates it via RAII/smart pointers). Java and Python put nearly everything on a GC-managed heap — safer but with GC pauses and less control. Rust keeps the split but uses compile-time **ownership** to free heap memory automatically *without* a GC — getting C++'s speed with Java's safety.

---

## 11. Compiler Behavior & Memory Implications

- **Frame layout is the compiler's choice**, guided by the platform **ABI** (Application Binary Interface). Locals may be reordered, kept in registers, or elided entirely by optimization. `-O2` can make a local never touch memory at all.
- **Return-value optimization (RVO/NRVO)** lets a function construct its return object directly in the caller's frame, avoiding a copy — so "return by value" of a big object is often free.
- **Stack size** is set at thread creation (main thread's limit comes from the OS, e.g. `ulimit -s` on Linux, often 8 MB; other threads default to ~1–2 MB). Exceeding it hits a **guard page** and faults.
- **Alignment:** the stack pointer is kept aligned (16 bytes on x86-64 SysV ABI) so that SIMD loads work; the compiler pads frames accordingly (more in Ch 16).
- **`.bss` costs no file space**; `.data` does. Huge zero-initialized globals are "free" on disk but still consume RAM once touched (demand-paged).
- **`static` local init guard:** the compiler emits a hidden atomic flag + lock so the initializer runs exactly once even under concurrent first calls (C++11+). This adds a tiny branch on each call.

---

## 12. Performance Considerations

- **Stack allocation ≈ free.** Prefer automatic storage; it is cache-hot (the top of the stack is almost always in L1) and needs no allocator lock.
- **Heap allocation is expensive**: it may lock, search free lists, and cause cache misses. In hot loops, *hoist allocations out* or reuse buffers. Measure with a profiler; `new`/`malloc` frequently show up in flame graphs of slow code.
- **Locality matters more than raw op count.** A `std::vector<int>` (one contiguous heap block) usually crushes a `std::list<int>` (many scattered nodes) because of cache behavior, even for the "same" algorithm.
- **Avoid huge stack objects** (`char buf[10*1024*1024];`) — they risk overflow and blow the cache; put big buffers on the heap.
- **`thread_local`** access can be slightly slower than a plain global (an extra indirection), but avoids cross-thread contention.
- **Reserve** capacity (`vector::reserve`) to turn many small heap growths into one.

How to measure: `valgrind --tool=massif` (heap profile), `perf`/`Instruments` (cache misses), `time` + `ulimit -s` experiments for stack limits.

---

## 13. Common Mistakes

- **Returning the address of a local** (`return &local;`) → dangling pointer to a dead frame. Fix: return by value, or allocate on the heap / use a smart pointer. (GCC: `-Wreturn-local-addr`.)
- **Storing a pointer/reference to a local that outlives the scope** (e.g., a lambda capturing a local by reference and escaping). Fix: capture by value or extend lifetime.
- **Forgetting to `delete`** heap memory → leak (Ch 21). Fix: RAII/smart pointers.
- **Mismatched `new`/`delete` forms:** `new[]` must pair with `delete[]`; `new` with `delete`. Mixing is UB. Fix: prefer containers/`make_unique`.
- **Assuming globals are initialized in a defined cross-file order** → static init order fiasco. Fix: function-local `static` (initialized on first use).
- **Putting a giant array on the stack** → stack overflow. Fix: heap/`vector`.
- **Believing "the address is the same each run"** — ASLR randomizes it. Never hardcode addresses.
- **Writing through a pointer into a string literal / rodata** → UB/crash. Fix: use a modifiable `char buf[] = "...";` or `std::string`.
- **Confusing "declared" with "allocated at that instant"** — a `static` local isn't initialized until control first reaches it.

---

## 14. Best Practices & Coding Standards

- **Prefer automatic (stack) storage** for anything whose lifetime fits a scope. It is the fastest and safest.
- **Never own raw heap memory directly.** Use `std::vector`, `std::string`, `std::unique_ptr`, `std::shared_ptr`. (C++ Core Guidelines **R.11**: avoid explicit `new`/`delete`; **R.20/R.21**: use smart pointers to express ownership.)
- **Return by value**; trust RVO and move semantics instead of returning heap pointers.
- **Bound recursion** or convert deep recursion to iteration to avoid stack overflow.
- **Keep large buffers off the stack.**
- **Prefer function-local statics** over global objects to sidestep init-order problems (Core Guidelines **I.22**).
- **Use `constexpr`/`constinit`** for compile-time constants so they land in rodata with no runtime init.
- **Turn on warnings**: `-Wall -Wextra -Wpedantic` catches `-Wreturn-local-addr`, VLAs, and more.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"Explain the memory layout of a C++ program."* — Name text/rodata/data/bss/heap/stack and what lives in each; mention which way each grows.
- *"Stack vs heap — differences and when to use each?"* — Speed, size, lifetime, who frees, failure modes; "prefer stack, heap for runtime size/lifetime."
- *"What happens, step by step, when a function is called?"* — Frame push, args, locals, return address, frame pop, destructors.
- *"What is a dangling pointer? Show one."* — Returning `&local`; use-after-free.
- *"What is virtual memory / why do two runs show different addresses?"* — Per-process address space, pages, ASLR.
- *"Where does a `static` local live and when is it initialized?"* — Data/BSS, on first use, thread-safe since C++11.
- *"How does a stack overflow happen?"* — Deep recursion / huge frames vs the fixed stack limit + guard page.

**Real industry usage:**
- **Low-latency/HFT and game engines** aggressively favor stack and preallocated pools to avoid unpredictable heap latency and GC-like pauses.
- **Embedded/kernel** code often forbids heap allocation entirely after startup; everything is static or stack.
- **Server code** relies on RAII and smart pointers so that memory is reclaimed deterministically even under exceptions.
- Understanding the layout is essential for reading **crash dumps** (a stack trace *is* the frame chain) and diagnosing **segfaults**.

---

## 16. FAQs

**Q: Is the "stack" the same as the `std::stack` container?**
A: No. The **call stack** is the region of memory for function frames. `std::stack` is a container adaptor (Ch 25). They share only the LIFO idea.

**Q: Is "heap" the same as the heap data structure (priority queue)?**
A: No. The **memory heap** (free store) is unrelated to the binary-heap data structure used for priority queues (Ch 49). Same word, different meaning.

**Q: Does `new` always go to the heap and `int x;` always to the stack?**
A: `new` yields dynamic storage (free store). A local `int x;` has automatic storage (stack). A *global* `int x;` has static storage (data/bss). Location follows storage duration, which follows *how/where* you declared it.

**Q: Why are my printed addresses different every time I run?**
A: **ASLR** (Address Space Layout Randomization) randomizes segment base addresses for security. The *relative* layout is stable; the absolute numbers are not.

**Q: How big is the stack? Can I change it?**
A: Typically 1–8 MB. On Linux, `ulimit -s` shows/sets the main-thread limit; per-thread stacks are set at thread creation (`pthread_attr_setstacksize` / `std::thread` implementation-defined default).

**Q: Do heap allocations touch physical RAM immediately?**
A: Often not. The OS may just reserve virtual pages and back them with physical frames lazily on first write (demand paging). That is why a large allocation can be instant.

**Q: What's the difference between "free store" and "heap"?**
A: Pedantically, `new`/`delete` use the *free store*, `malloc`/`free` the *heap*; usually the same underlying allocator. Interviewers use them interchangeably.

**Q: Where do function parameters live?**
A: In the callee's stack frame (or registers, per the ABI). They have automatic storage duration, like locals.

**Q: Where does a `std::vector`'s data live — stack or heap?**
A: The `vector` *object* (3 pointers/size fields) lives wherever you declared it (often the stack); its *element buffer* is on the heap. Same for `std::string` (except small-string optimization, Ch 23).

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt them before peeking.

### 17.1 Multiple Choice (20)

1. Local (automatic) variables live in the:
   A) Heap B) Stack C) BSS D) Text
2. Memory from `new` lives in the:
   A) Stack B) Data C) Heap/free store D) Rodata
3. A zero-initialized global lives in:
   A) Data B) BSS C) Heap D) Stack
4. String literals typically live in:
   A) Stack B) Heap C) Rodata D) BSS
5. The stack on x86-64 typically grows toward:
   A) Higher addresses B) Lower addresses C) Random D) It doesn't move
6. Who frees heap memory in C++?
   A) The GC B) The OS at each return C) You (or RAII) D) The compiler automatically
7. Storage duration of a `static` local is:
   A) Automatic B) Static C) Dynamic D) Thread
8. A `thread_local` variable has one instance per:
   A) Process B) Function C) Thread D) Object
9. Returning `&local` from a function yields:
   A) A valid heap pointer B) A dangling pointer C) A null pointer D) A reference
10. `new int[10]` must be freed with:
    A) `delete` B) `free` C) `delete[]` D) nothing
11. Virtual memory lets two processes:
    A) Share all memory B) Use the same virtual address for different physical memory C) Never crash D) Skip the MMU
12. A page is typically:
    A) 4 bytes B) 64 bytes C) 4 KB D) 4 MB always
13. Stack allocation is fast because it:
    A) Uses the GPU B) Just moves the stack pointer C) Calls `malloc` D) Uses rodata
14. A stack overflow is usually caused by:
    A) Too many globals B) Unbounded recursion / huge frames C) A memory leak D) `delete` twice
15. `int big[1'000'000];` as an *uninitialized global* mainly consumes:
    A) File space in .data B) Almost no file space (.bss) C) Stack D) Rodata
16. Which has the **shortest** typical lifetime?
    A) Global B) `static` local C) Automatic local D) `thread_local`
17. Addresses differ between runs mainly because of:
    A) Compiler bugs B) ASLR C) The heap D) Endianness
18. The `.text` segment is:
    A) Writable data B) Read-only executable code C) The stack D) The heap
19. A `std::vector<int> v(100);` keeps its elements in:
    A) The stack B) The heap C) BSS D) Rodata
20. The static initialization order across TUs is:
    A) Alphabetical B) Declaration order C) Unspecified D) Reverse of main

### 17.2 Output Prediction (10)

State the output (or the error/UB, and why).

1.
```cpp
#include <iostream>
int f(){ static int n=0; return ++n; }
int main(){ std::cout << f() << f() << f(); }
```
2.
```cpp
#include <iostream>
int main(){ int a[3]={1,2,3}; std::cout << sizeof(a) << ' ' << sizeof(a)/sizeof(a[0]); }
```
3.
```cpp
#include <iostream>
int g;                 // global
int main(){ std::cout << g; }
```
4.
```cpp
#include <iostream>
int main(){ int x; std::cout << x; }   // uninitialized local
```
5.
```cpp
#include <iostream>
int* p(){ int x=5; return &x; }
int main(){ int* q=p(); std::cout << "ok"; (void)q; }
```
6.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> v(3,7); std::cout << v.size() << v[2]; }
```
7.
```cpp
#include <iostream>
int main(){ const char* s="abc"; std::cout << sizeof(s) << ' ' << *s; }
```
8.
```cpp
#include <iostream>
int main(){ int* p=new int(9); std::cout << *p; delete p; }
```
9.
```cpp
#include <iostream>
void f(int n){ if(n) f(n-1); std::cout << n; }
int main(){ f(3); }
```
10.
```cpp
#include <iostream>
int main(){ char buf[]="hi"; buf[0]='H'; std::cout << buf; }
```

### 17.3 Debugging (10)

Find the bug, name the memory issue, and give the fix.

1. `int* make(){ int v=10; return &v; } // caller dereferences result`
2. `int* p=new int[5]; delete p;`
3. `char* s="text"; s[0]='T';`
4. A function allocates `new int[n]` on every call in a hot loop and never frees it.
5. `void f(){ int big[5000000]; big[0]=1; }` crashes on call.
6. Two `.cpp` files each define `Config global;` and rely on a specific construction order.
7. `int& r(){ int x=3; return x; } // used as int y=r();`
8. `std::vector<int> v; int* p=&v[0]; v.push_back(1); /* use p */`
9. `int* p=new int(1); p=new int(2); delete p;`
10. `void f(){ static std::string s = getenv_or_default(); } // called from many threads in C++03`

### 17.4 Coding (10)

1. Write a program that prints the addresses of a global, a static local, an automatic local, and a heap allocation, and label which segment each is in.
2. Write `int sumStack(int n)` using a fixed stack array of size 100 (assert `n<=100`) and `int sumHeap(int n)` using `new[]`/`delete[]`; compare outputs.
3. Convert a recursive `factorial` into an iterative one and explain the stack impact.
4. Write a `Counter` using a function-local `static` that returns increasing IDs; show it is shared across calls.
5. Demonstrate RVO: return a large `std::array<int,1000>` by value and show it works (print first/last).
6. Show a `thread_local` counter incremented from two `std::thread`s; print each thread's independent value.
7. Replace a `new int[n]` buffer with `std::vector<int>` and show identical behavior with no manual `delete`.
8. Write a function that safely returns a heap object via `std::unique_ptr` and use it in `main`.
9. Measure (with `<chrono>`) the time to allocate 1,000,000 ints one-by-one on the heap vs filling one `std::vector`.
10. Trigger a controlled stack overflow with deep recursion and a counter; report the depth reached.

### 17.5 Advanced Coding (5)

1. Write a tiny bump allocator: given a fixed `char arena[N]`, hand out aligned chunks by moving an offset (no free). Explain how this mirrors the stack.
2. Using `sbrk`/`mmap` knowledge conceptually, explain (in code comments + a small demo) why allocating and *touching* 100 MB differs from just allocating it. Use `std::vector<char>` and measure resident growth qualitatively.
3. Implement `make_unique`-like `heapMake<T>(args...)` returning a `unique_ptr<T>` and prove no leak with a destructor print.
4. Show the static-init-order fiasco with two TUs, then fix it using the "construct on first use" idiom (function-local static returning a reference).
5. Write a program that detects (heuristically) whether a given pointer is "probably on the stack" vs "probably on the heap" by comparing to the address of a local, and discuss why this is not portable/reliable.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Draw the memory layout of a running C++ program and place these five declarations in it." *Expected: correct segments + growth directions.*
2. **(Bloomberg/HFT-style)** "Our latency spikes correlate with `malloc`. How would you reduce heap usage on the hot path?" *Expected: stack/preallocation/object pools/reserve; measure first.*
3. **(Meta-style)** "A service crashes with a segfault only under deep input nesting. Diagnose." *Expected: stack overflow from recursion depth; bound it or go iterative.*
4. **(Embedded/Qualcomm-style)** "Why might a firmware codebase ban `new` after init?" *Expected: determinism, no fragmentation, fixed memory budget; use static/stack pools.*
5. **(Systems-style)** "Explain why the same address prints differently across runs and how you'd debug a crash that only reproduces sometimes." *Expected: ASLR; use symbolized core dumps / sanitizers.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑C, 5‑B, 6‑C, 7‑B, 8‑C, 9‑B, 10‑C, 11‑B, 12‑C, 13‑B, 14‑B, 15‑B, 16‑C, 17‑B, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. **`123`** — the `static n` persists; note: argument evaluation order of `<<` operands is well-defined left-to-right for `operator<<` chaining here, so `1`,`2`,`3`.
2. **`12 3`** — `sizeof(a)` is `3*4=12` bytes (assuming 4-byte `int`); `12/4=3`.
3. **`0`** — a global has static storage and is zero-initialized.
4. **Undefined** — reading an uninitialized *automatic* variable is UB; it may print garbage. (Compilers warn with `-Wall`/`-Wuninitialized` in many cases.)
5. Prints **`ok`**, but `q` is a **dangling** pointer; the program is only safe because it never dereferences `q` (and even taking the address is fine; using `*q` would be UB).
6. **`37`** — size `3`, and `v[2]==7`.
7. **`8 a`** — `sizeof(const char*)` is 8 on 64-bit; `*s=='a'`.
8. **`9`** — heap int, printed, then freed. No leak.
9. **`0123`** — recursion unwinds printing on the way *out*: n reaches 0 first (prints 0), then 1,2,3.
10. **`Hi`** — `buf` is a modifiable array copy of the literal, so `buf[0]='H'` is legal.

**Debugging:**
1. Dangling pointer to dead local. Fix: return by value or heap-allocate.
2. Mismatched `new[]`/`delete` → UB. Fix: `delete[] p;` (or use `std::vector`).
3. Writing to a string literal (rodata) → UB. Fix: `char s[]="text";`.
4. Memory leak on the hot path. Fix: allocate once and reuse, or `std::vector`.
5. ~20 MB array on the stack → overflow. Fix: heap/`std::vector`.
6. Static init order fiasco (cross-TU order unspecified). Fix: construct-on-first-use function-local static.
7. Returning a reference to a dead local → dangling reference/UB. Fix: return by value.
8. `push_back` may reallocate, invalidating `p` → dangling. Fix: re-fetch `&v[0]` after, or `reserve` first, or use index.
9. Leak: the first `new int(1)` is lost when `p` is reassigned. Fix: `delete p;` before reassigning, or use a smart pointer.
10. In C++03 the `static` local init is **not** thread-safe → possible race/double init. Fix: C++11+ makes it safe, or guard manually.

**Coding (sketches):**
1. Same technique as Worked Example 1; label by comparing to §5.1.
2.
```cpp
#include <cassert>
#include <numeric>
int sumStack(int n){ assert(n<=100); int a[100]; for(int i=0;i<n;++i)a[i]=i+1; return std::accumulate(a,a+n,0); }
int sumHeap(int n){ int* a=new int[n]; for(int i=0;i<n;++i)a[i]=i+1; int s=std::accumulate(a,a+n,0); delete[] a; return s; }
```
Both return `n*(n+1)/2`.
3. Iterative `factorial` uses one frame (a loop) instead of `n` frames → no deep-recursion overflow.
4. Worked Example 3 pattern (`nextId`).
5. Return `std::array<int,1000>` by value; RVO constructs it in the caller — prints correctly, no heap.
6.
```cpp
#include <thread>
#include <iostream>
thread_local int c=0;
void work(){ for(int i=0;i<5;++i)++c; std::cout << c << '\n'; }
int main(){ std::thread t1(work), t2(work); t1.join(); t2.join(); } // each prints 5
```
7. Replace with `std::vector<int> v(n);` — same values, no `delete`.
8.
```cpp
#include <memory>
std::unique_ptr<int> make(){ return std::make_unique<int>(42); }
```
9. Expect the per-element loop to be far slower (many allocations) than one `vector` fill.
10. Example 4 pattern with a counter; report depth reached before crash (varies by system/stack size).

**Advanced (sketches):**
1. Bump allocator: keep `size_t off=0;` into `arena`; align `off` up to `alignof(T)`; return `arena+off`; advance. No free = exactly the stack's model (LIFO if you also add a "reset").
2. Reserving virtual space is cheap; **touching** pages forces the OS to map physical frames (demand paging), so resident memory grows only as you write.
3. `template<class T,class...A> std::unique_ptr<T> heapMake(A&&...a){ return std::unique_ptr<T>(new T(std::forward<A>(a)...)); }` — destructor print proves cleanup.
4. Two globals depending on each other across TUs → fix with `T& instance(){ static T x; return x; }`.
5. Compare pointer to `&someLocal`: heap addresses are usually far below the stack. Not portable because layouts, thread stacks, and platforms vary — never rely on it in production.

---

## 18. Memory Tricks

- **"Stack = Scratch, Heap = Hold."** Stack is scratch space wiped on return; heap holds things until you release them.
- **Segment order low→high: "Text, Read-only, Data, BSS, ...Heap↑ ... ↓Stack."** Mnemonic: *"**T**iny **R**abbits **D**ig **B**urrows, **H**eaps **S**ink."*
- **"Automatic dies at `}`; static dies at exit; dynamic dies at `delete`."**
- **"New without delete = leak; delete twice = crash; use after delete = ghost."** (Ch 21 preview.)
- **Stack grows DOWN, heap grows UP — they reach toward each other like two hands.**
- **"If a pointer points at a local, it dies with the local."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A running C++ program divides its virtual address space into segments: read-only **text** (code) and **rodata** (literals, vtables), writable **data** (initialized globals) and **BSS** (zero-init globals), the **heap** (dynamic storage you allocate and must free), and the **stack** (automatic storage for function frames). The stack grows and shrinks with calls — allocating locals is just moving the stack pointer, so it is extremely fast, but the stack is small and its objects die when their scope ends. The heap is large and flexible but slower, and you (or RAII/smart pointers) are responsible for freeing it. Every object has a **storage duration** — automatic, static, dynamic, or thread — that precisely determines when it is created and destroyed. Underneath, **virtual memory** gives each process a private address space mapped in **pages**, which explains isolation, lazy backing, ASLR, and segfaults. Mastering this map is the prerequisite for pointers, allocation, smart pointers, RAII, and diagnosing memory bugs.

**Pointer-based recap:**
- → **Segments:** text (code, RO), rodata (literals/vtables, RO), data (init globals), bss (zero globals), heap (dynamic), stack (locals).
- → **Stack:** LIFO frames; alloc = move stack pointer; auto-freed on scope exit; small (1–8 MB); fast; cache-hot.
- → **Heap/free store:** `new`/`malloc`; you free (`delete`/`free`) or use RAII; large; slower; fragmentable.
- → **Storage durations:** automatic (scope), static (program), dynamic (`new`→`delete`), thread (`thread_local`).
- → **`static` local:** in data/bss; inited once on first use; thread-safe since C++11.
- → **Virtual memory:** per-process space, pages (~4 KB), MMU translation, demand paging, ASLR, guard pages.
- → **Growth:** stack DOWN, heap UP, toward each other.
- → **Danger:** `return &local` (dangling), giant stack arrays (overflow), forgotten `delete` (leak).
- → **Rule:** prefer the stack; use the heap for runtime size / long lifetime / large objects — always via smart pointers/containers.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── MEMORY MODEL CHEAT SHEET ─────────────────────────┐
│ ADDRESS SPACE (low → high):                                                │
│   TEXT(code,RO) | RODATA(literals,vtables,RO) | DATA(init globals) |       │
│   BSS(zero globals) |  HEAP →→→ ......gap...... ←←← STACK                   │
│                                                                            │
│ STACK: locals/params; LIFO frames; alloc=move SP; auto-free on scope;      │
│        small (1–8MB); FAST; grows DOWN; overflow=crash.                    │
│ HEAP : new/malloc; YOU free (or RAII); big; SLOW; grows UP; leaks/frag.    │
│                                                                            │
│ STORAGE DURATION:                                                          │
│   automatic → local var        → dies at end of scope                      │
│   static    → global/static    → dies at program exit                      │
│   dynamic   → new/malloc        → dies at delete/free                       │
│   thread    → thread_local      → dies at thread end                        │
│                                                                            │
│ WHERE DOES IT LIVE?                                                         │
│   int x;(local)=STACK  int g;(global)=BSS  int g=5;=DATA                    │
│   new int=HEAP   "lit"=RODATA   static local=DATA/BSS                       │
│                                                                            │
│ VIRTUAL MEMORY: per-process space; pages ~4KB; MMU maps→frames;            │
│   demand paging; ASLR randomizes addresses; bad page = SIGSEGV.            │
│                                                                            │
│ RULES: prefer stack; heap only for runtime-size/long-life/large;          │
│        never return &local; never own raw heap (use vector/unique_ptr).   │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp -o f && ./f           │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *Stack* = automatic, fast, scope-bound, small, grows down.
- *Heap* = dynamic, you free it, large, grows up, fragmentable.
- *Storage durations* = automatic / static / dynamic / thread.
- *`static` local* = data/bss, inited once on first use, thread-safe (C++11).
- *Virtual memory* = private per-process address space in pages; ASLR explains changing addresses.
- *Dangling* = pointer to memory whose lifetime ended (dead local or freed heap).

---

*End of Chapter 15. Next: [Chapter 16 — Alignment, Padding & Fragmentation](ch16-alignment-padding.md).*
