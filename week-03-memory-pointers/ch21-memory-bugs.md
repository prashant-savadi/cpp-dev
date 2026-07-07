# Chapter 21 — Memory Bugs: Leaks, Double-Delete, Dangling, Use-After-Free

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 10/10
>
> **Section:** S3 Memory Management | **Week:** 3 | **Prerequisites:** Ch 15 (Memory Model), Ch 17 (`new`/`delete`), Ch 18 (Smart Pointers), Ch 19 (RAII), Ch 20 (Pointers).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Undefined behavior: why memory bugs are dangerous
   - 4.2 Memory leaks
   - 4.3 Dangling pointers
   - 4.4 Use-after-free (UAF)
   - 4.5 Double-delete / double-free
   - 4.6 Buffer overflow / out-of-bounds
   - 4.7 Uninitialized reads (wild pointers)
   - 4.8 Mismatched allocation/deallocation
   - 4.9 Iterator/reference invalidation
   - 4.10 Tools: sanitizers, Valgrind, static analysis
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

- Define **undefined behavior** and explain why memory bugs are so dangerous (silent corruption, security holes).
- Identify and fix the four canonical bugs: **memory leak**, **dangling pointer**, **use-after-free**, and **double-delete**.
- Recognize related bugs: **buffer overflow**, **uninitialized/wild pointers**, **mismatched new/delete**, and **iterator/reference invalidation**.
- Draw heap/stack diagrams showing exactly *what goes wrong* in each bug.
- Prevent all of them using **RAII and smart pointers**.
- Use **AddressSanitizer**, **LeakSanitizer**, **Valgrind**, and static analysis to detect them.

---

## 2. Prerequisites

- **Ch 15/17:** heap/stack, `new`/`delete`, object lifetime.
- **Ch 18/19:** smart pointers and RAII — the primary *cures* for these bugs.
- **Ch 20:** pointers, dangling, null.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Manual memory management gives you power and speed but zero guardrails. The compiler will happily let you use freed memory, free the same block twice, or leak memory forever. These bugs are especially nasty because they often **don't crash immediately** — they silently corrupt memory or leak slowly, then blow up much later somewhere unrelated, or become **security vulnerabilities** (the majority of critical CVEs in C/C++ software are memory-safety bugs). This chapter catalogs each bug, shows exactly what happens in memory, and teaches the modern defenses.

### Analogy: hotel rooms and key cards

Reuse the hotel analogy from RAII, now for the *bugs*:

- **Memory leak** = you check into a room, keep the key forever, and never check out. The room is occupied but unused — nobody else can use it. Do this repeatedly and the hotel fills up (out of memory).
- **Dangling pointer** = you have a key card for a room you already checked out of. The card still names a room, but it's not *yours* anymore.
- **Use-after-free** = you use that old key card to enter the room — which may now belong to a new guest. You might read their belongings (data leak) or trash the room (corruption).
- **Double-delete** = you check out of the same room twice. The front desk's bookkeeping gets corrupted ("this room was already returned!").
- **Buffer overflow** = your luggage spills out of your room into the hallway and the neighbor's room, overwriting their things.

### Why this matters

For a 3-year-experienced engineer, being able to *spot*, *explain*, and *fix* these bugs on sight — and to name the tools that catch them — is table stakes in interviews and code review. Modern C++ (RAII, smart pointers, containers, sanitizers) makes nearly all of them avoidable.

---

## 4. Complete Explanation (Theory)

### 4.1 Undefined behavior: why memory bugs are dangerous

> **Term — undefined behavior (UB):** a program construct for which the C++ standard imposes **no requirements**. Anything may happen: it may work, crash, corrupt data, or open a security hole — and the behavior can change with optimization level, compiler, or the phase of the moon.

Most memory bugs are UB. The insidious part: UB often **doesn't fail where the bug is**. Using freed memory might "work" in testing (the bytes haven't been reused yet) and corrupt data in production. This is why *tools* and *disciplined RAII* — not "just be careful" — are the real defenses.

### 4.2 Memory leaks

A **leak** is heap memory that is never freed and is no longer reachable — you've lost the last pointer to it, so you *can't* free it even if you wanted to.

```cpp
void leak() {
    int* p = new int[1000];   // allocated
    // ... no delete[] ...
}                             // p (the only handle) is gone → 4000 bytes leaked forever
```

Consequences: memory grows over time; long-running processes (servers) eventually exhaust RAM and crash or get OOM-killed. Leaks also arise from:
- Early return / exception before `delete` (Ch 19).
- Overwriting the only pointer (`p = new T; p = new T;` leaks the first).
- **Reference cycles** of `shared_ptr` (Ch 18).

**Cure:** RAII/smart pointers/containers — memory is freed automatically. `weak_ptr` breaks cycles.

### 4.3 Dangling pointers

A **dangling pointer** points to memory whose lifetime has ended: a freed heap block, or a stack object whose scope exited.

```cpp
int* danglingHeap() {
    int* p = new int(5);
    delete p;          // memory freed
    return p;          // p still holds the old address → DANGLING
}

int* danglingStack() {
    int local = 5;
    return &local;     // local dies at return → DANGLING (Ch 15)
}
```

A dangling pointer is not itself an error until you **use** it (dereference, delete). The fix: set pointers to `nullptr` after freeing, don't return addresses of locals, and use RAII so lifetimes are clear.

### 4.4 Use-after-free (UAF)

**Use-after-free** is *dereferencing* (reading/writing/calling through) a dangling pointer — using memory after it was freed.

```cpp
int* p = new int(42);
delete p;              // freed
std::cout << *p;       // USE-AFTER-FREE: reads freed memory (UB)
*p = 7;                // UAF write: may corrupt whatever now lives there
```

Why it's dangerous: after `delete`, the allocator may hand that block to a *different* allocation. A UAF read leaks another object's data; a UAF write corrupts it. UAF is one of the most **exploited** vulnerability classes (attackers arrange for their own object to occupy the freed slot).

**Cure:** smart pointers (the object can't be freed while a `shared_ptr` owns it; `weak_ptr::lock()` checks liveness), and never keep raw pointers past the owner's lifetime.

### 4.5 Double-delete / double-free

**Double-delete** frees the same block twice, corrupting the allocator's bookkeeping.

```cpp
int* p = new int(1);
delete p;
delete p;              // DOUBLE DELETE → heap corruption (UB)
```

Common causes: two raw owners of one pointer, copying a class that deletes in its destructor without proper copy/move (Rule of Five, Ch 19), or building two `shared_ptr`s from one raw pointer (two control blocks, Ch 18).

**Cure:** single clear ownership via `unique_ptr`; set pointer to `nullptr` after delete (`delete nullptr` is safe); Rule of Zero.

### 4.6 Buffer overflow / out-of-bounds

Writing (or reading) outside an array's bounds:

```cpp
int a[5];
a[5] = 1;              // OUT OF BOUNDS (valid indices are 0..4) → UB
char buf[8];
std::strcpy(buf, "this is way too long");   // OVERFLOW → corrupts adjacent memory
```

Overflows corrupt neighboring variables, the stack's return address (classic exploit), or heap metadata. **Cure:** use `std::vector`/`std::array`/`std::string` with `.at()` for checked access, `std::span`, and bounded string APIs; never write past `size()`.

### 4.7 Uninitialized reads (wild pointers)

A pointer (or value) that was never initialized holds garbage; dereferencing it is UB.

```cpp
int* p;                // indeterminate value (points anywhere)
*p = 5;                // WILD pointer write → UB/crash/corruption

int x;                 // uninitialized
std::cout << x;        // UB: reads indeterminate value
```

**Cure:** always initialize (`int* p = nullptr;`, `int x = 0;`); enable `-Wall -Wextra` (warns on many cases); prefer RAII objects that self-initialize.

### 4.8 Mismatched allocation/deallocation

Freeing with the wrong function/form (Ch 17):

```cpp
int* a = new int[10];
delete a;              // WRONG: new[] must pair with delete[] → UB
int* b = static_cast<int*>(std::malloc(4));
delete b;              // WRONG: malloc pairs with free → UB
```

**Cure:** match families (`new`↔`delete`, `new[]`↔`delete[]`, `malloc`↔`free`); better, use containers/smart pointers so you never write these.

### 4.9 Iterator/reference invalidation

Containers may **move** their internal storage, invalidating pointers/references/iterators into them:

```cpp
std::vector<int> v = {1, 2, 3};
int* p = &v[0];        // or auto it = v.begin();
v.push_back(4);        // may REALLOCATE → p/it now DANGLING
std::cout << *p;       // UAF-like: reads freed buffer (UB)
```

This is a dangling/UAF bug specific to containers. Rules vary by container (Ch 23): `vector` invalidates on reallocation/erase; `list`/`map` are more stable. **Cure:** re-fetch pointers/iterators after mutation, `reserve()` up front, or use indices.

### 4.10 Tools: sanitizers, Valgrind, static analysis

Don't rely on eyeballs. Use runtime and static tools:

| Tool | Catches | How |
|------|---------|-----|
| **AddressSanitizer (ASan)** | UAF, heap/stack overflow, double-free, some leaks | `g++ -fsanitize=address -g` then run |
| **LeakSanitizer (LSan)** | memory leaks | bundled with ASan, or `-fsanitize=leak` |
| **UndefinedBehaviorSanitizer (UBSan)** | UB (null deref, OOB, bad shifts) | `g++ -fsanitize=undefined -g` |
| **MemorySanitizer (MSan)** | uninitialized reads | Clang `-fsanitize=memory` |
| **Valgrind (memcheck)** | leaks, UAF, uninitialized, invalid free | `valgrind ./prog` (no recompile) |
| **Static analyzers** | many bugs at compile time | `clang-tidy`, `cppcheck`, `-fanalyzer` (GCC) |

Sanitizers add runtime overhead (2–20×) but are the single best way to find these bugs; run your tests under ASan+UBSan in CI.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Memory leak

```cpp
void f(){ int* p = new int[3]; }   // no delete[]
```

```text
   before f:   heap: [ ................ ]
   during f:   heap: [ ███ (3 ints) .. ]   p → ███
   after  f:   heap: [ ███ (3 ints) .. ]   p is GONE (scope ended)
                        ▲ still allocated, but NO pointer to it → LEAK (unreclaimable)
```

### 5.2 Dangling vs use-after-free

```text
   int* p = new int(42);      p ──► [ 42 ]   (heap block B alive)
   delete p;                  p ──► [ ?? ]   B freed; p DANGLES (points to freed B)
                                    ▲ block may be reused by another allocation
   *p;                        USE-AFTER-FREE: read/write freed (maybe reused) memory
```

### 5.3 Double-delete corrupts allocator bookkeeping

```text
   delete p;   → allocator marks block B "free", links it into free list
   delete p;   → allocator tries to free B AGAIN
                 → free list now contains B twice → corrupted → future
                   allocations return the SAME block to two owners → chaos
```

### 5.4 Buffer overflow smashing a neighbor / return address

```text
   stack frame:   [ buf[8] ][ other locals ][ saved return address ]
   strcpy(buf,"way too long...")
                   ██████████ ▀▀▀▀▀▀▀▀▀▀▀▀▀▀ ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀
                   writes past buf → overwrites locals and RETURN ADDRESS
                   → crash, or attacker redirects execution (exploit)
```

### 5.5 Iterator invalidation on `vector` growth

```text
   v = [1,2,3] at heap block H1;   p = &v[0] → into H1
   v.push_back(4): capacity full → allocate H2, copy, free H1
   now v's data is in H2;   p still points into freed H1 → DANGLING
```

---

## 6. Syntax Reference

```bash
# Build with sanitizers (best first line of defense)
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g prog.cpp -o prog
./prog                       # ASan/UBSan report bugs with stack traces

# Leak check (Linux/mac)
g++ -std=c++20 -fsanitize=address -g prog.cpp -o prog && ./prog   # LSan reports leaks at exit

# Valgrind (no recompilation needed; slower)
valgrind --leak-check=full --track-origins=yes ./prog

# Static analysis
clang-tidy prog.cpp -- -std=c++20
cppcheck --enable=all prog.cpp
g++ -std=c++20 -fanalyzer prog.cpp        # GCC static analyzer
```

```cpp
// Defensive patterns
int* p = nullptr;                 // always initialize
delete p; p = nullptr;            // null after delete (delete nullptr is safe)
auto up = std::make_unique<T>();  // RAII: no manual delete
std::vector<int> v(n);            // bounds-safe with .at(); auto-frees
v.reserve(expected);              // avoid reallocation → fewer invalidations
```

---

## 7. Worked Examples (Copyable, Compilable)

> These examples are written so the **correct** versions compile cleanly and run; the buggy versions are shown in comments or isolated so the program stays well-defined. Use the sanitizer build command to *see* the bugs when you enable them.

### Example 1 — A leak and its fix

```cpp
// leak.cpp
#include <iostream>
#include <memory>
#include <vector>

void leaky() {
    int* p = new int[1000];   // BUG (if left): never freed
    p[0] = 1;
    delete[] p;               // FIX: free it (matched delete[])
}

void raiiSafe() {
    std::vector<int> v(1000); // no manual delete; freed automatically
    v[0] = 1;
}

int main() {
    leaky();
    raiiSafe();
    std::cout << "done (build with -fsanitize=address to verify no leaks)\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g leak.cpp -o leak && ./leak
```

Expected output:

```text
done (build with -fsanitize=address to verify no leaks)
```

> If you delete the `delete[] p;` line, ASan/LSan prints a "detected memory leaks" report with the allocation stack trace.

### Example 2 — Dangling pointer after delete (fixed with null-out)

```cpp
// dangling.cpp
#include <iostream>

int main() {
    int* p = new int(42);
    std::cout << "*p = " << *p << '\n';
    delete p;
    p = nullptr;                   // FIX: no longer dangling; guard use

    if (p) std::cout << *p << '\n'; // safely skipped
    else   std::cout << "p is null; not dereferenced\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g dangling.cpp -o dangling && ./dangling
```

Expected output:

```text
*p = 42
p is null; not dereferenced
```

### Example 3 — Use-after-free (demonstrated safely via a smart-pointer cure)

```cpp
// uaf_cure.cpp — shows how shared_ptr/weak_ptr prevent UAF
#include <iostream>
#include <memory>

int main() {
    auto owner = std::make_shared<int>(42);
    std::weak_ptr<int> observer = owner;   // does not own

    if (auto sp = observer.lock())         // check liveness BEFORE use
        std::cout << "alive: " << *sp << '\n';

    owner.reset();                         // object freed here

    if (auto sp = observer.lock())
        std::cout << "still alive: " << *sp << '\n';
    else
        std::cout << "expired: not dereferenced (UAF prevented)\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g uaf_cure.cpp -o uaf_cure && ./uaf_cure
```

Expected output:

```text
alive: 42
expired: not dereferenced (UAF prevented)
```

> The raw-pointer UAF (`delete p; std::cout << *p;`) is UB; run it under ASan to see a `heap-use-after-free` report. We keep the program well-defined here.

### Example 4 — Double-delete avoided by single ownership

```cpp
// double_delete.cpp
#include <iostream>
#include <memory>

struct Res { ~Res() { std::cout << "freed\n"; } };

int main() {
    // Raw double-delete (DON'T): Res* r = new Res; delete r; delete r; // UB

    // Correct: unique ownership — freed exactly once, automatically.
    auto a = std::make_unique<Res>();
    auto b = std::move(a);          // ownership transferred, not duplicated
    std::cout << "a is " << (a ? "set" : "null") << '\n';
}                                   // b frees Res once
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g double_delete.cpp -o double_delete && ./double_delete
```

Expected output:

```text
a is null
freed
```

### Example 5 — Iterator/pointer invalidation and the fix

```cpp
// invalidation.cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v = {1, 2, 3};

    // BUG pattern (commented): int* p = &v[0]; v.push_back(4); use *p; // dangling if realloc

    // FIX 1: reserve so no reallocation happens while we hold the pointer
    v.reserve(10);
    int* p = &v[0];
    v.push_back(4);                 // no realloc (capacity >= size) → p stays valid
    std::cout << "*p = " << *p << " size=" << v.size() << '\n';

    // FIX 2: use an index instead of a pointer (index survives reallocation)
    std::size_t idx = 1;
    v.push_back(5);
    std::cout << "v[idx] = " << v[idx] << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g invalidation.cpp -o invalidation && ./invalidation
```

Expected output:

```text
*p = 1 size=4
v[idx] = 2
```

### Example 6 — Out-of-bounds caught by `.at()`

```cpp
// bounds.cpp
#include <iostream>
#include <vector>
#include <stdexcept>

int main() {
    std::vector<int> v = {10, 20, 30};
    try {
        std::cout << v.at(1) << '\n';    // 20 (checked)
        std::cout << v.at(5) << '\n';    // throws std::out_of_range
    } catch (const std::out_of_range& e) {
        std::cout << "caught out_of_range: " << e.what() << '\n';
    }
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g bounds.cpp -o bounds && ./bounds
```

Expected output (the `what()` text may vary slightly by library):

```text
20
caught out_of_range: vector::_M_range_check: __n (which is 5) >= this->size() (which is 3)
```

---

## 8. Step-by-Step Walkthrough

Let's trace a classic **use-after-free** and see *why* it's so dangerous and unpredictable.

```cpp
struct User { char name[16]; int balance; };

int main() {
    User* u = new User{"alice", 100};
    delete u;                       // (1) freed
    User* v = new User{"mallory", 0}; // (2) may reuse u's freed block
    std::cout << u->name;           // (3) UAF read
    u->balance = 999999;            // (4) UAF write
}
```

**Step (1) — `delete u`.** The `User` object is destroyed and its heap block returned to the allocator's free list. `u` still holds the old address — it now **dangles**.

**Step (2) — `new User{"mallory",0}`.** The allocator, looking for a block of the right size, is very likely to hand back the **exact block** just freed. So `v` and `u` may point to the **same memory**, now holding Mallory's data.

**Step (3) — `u->name`.** Reading through the dangling `u` reads whatever is there now — possibly `"mallory"`. In a real system this is an **information leak**: code holding a stale pointer reads another object's data.

**Step (4) — `u->balance = 999999`.** Writing through `u` corrupts `v`'s object — Mallory's balance becomes 999999. This is how UAF becomes a **security exploit**: an attacker arranges for their controlled object to land in the freed slot, then a stale pointer write hands them control.

**Why testing misses it:** if step (2) doesn't happen (block not reused yet), step (3)/(4) might read/write the old, still-intact bytes and "work" — passing tests, failing in production. That non-determinism is the hallmark of UB.

**The cure, concretely:**
- Use `std::unique_ptr<User>` so the object is freed exactly once at a well-defined point and you don't keep a raw owner.
- If others must observe it, give them a `std::weak_ptr` and require `lock()` before use — a freed object reports `expired()` instead of handing back reused memory.
- Build tests with `-fsanitize=address`: ASan poisons freed memory and reports `heap-use-after-free` with both the free and the use stack traces — turning a Heisenbug into a one-line diagnosis.

---

## 9. Legacy C++ vs Modern C++

| Bug | Legacy exposure (C++98/03) | Modern mitigation (C++11/17/20) |
|-----|----------------------------|----------------------------------|
| Leak | manual `delete` everywhere | `unique_ptr`/`shared_ptr`/containers (RAII) |
| Dangling / UAF | raw owning pointers | smart pointers; `weak_ptr::lock()`; views with care |
| Double-delete | manual + Rule of Three | Rule of Zero; single ownership |
| Buffer overflow | C arrays, `strcpy` | `std::vector`/`array`/`string`, `.at()`, `std::span`, `std::format` |
| Uninitialized | `int* p;` | in-class initializers, `{}` init, `-Wall`; `constinit` |
| Null literal issues | `NULL`/`0` | `nullptr` |
| Detection | printf debugging | ASan/UBSan/LSan/MSan, Valgrind, `clang-tidy`, `-fanalyzer` |

Modern C++'s core promise: *write idiomatic RAII + containers and you avoid essentially all of these.* Raw `new`/`delete` and C arrays are where the bugs live.

---

## 10. Cross-Language Comparison

| Bug class | C++ | C | Java | Rust | Python |
|-----------|-----|---|------|------|--------|
| Memory leak | possible (mitigated by RAII) | common | rare (GC) but possible via lingering refs | rare (possible via `Rc` cycles) | rare (refcount) but cycles handled |
| Dangling/UAF | possible (raw ptrs) | common | impossible (GC) | impossible in safe code (borrow checker) | impossible (GC) |
| Double-free | possible | common | N/A | impossible in safe code | N/A |
| Buffer overflow | possible (raw arrays) | common | impossible (bounds-checked) | impossible in safe code | impossible |
| Uninitialized read | possible | common | fields default-init | must initialize (compiler-enforced) | names must be bound |
| Primary defense | RAII + smart ptrs + sanitizers | discipline + tools | GC + bounds checks | ownership/borrow checker | GC + no raw memory |

**Big picture:** C is the most exposed; C++ *can* be as safe as Rust **if** you use RAII/containers and avoid raw ownership, but the language still *allows* the bugs. Java/Python eliminate most via GC and bounds checking at the cost of control/performance. Rust eliminates them at compile time via ownership without a GC. This is exactly why "memory safety" drives language choice in security-critical domains.

---

## 11. Compiler Behavior & Memory Implications

- **The compiler won't stop most of these** — they're runtime UB, not ill-formed code. Warnings (`-Wall -Wextra`) catch *some* (uninitialized, return-local-address, mismatched free in simple cases).
- **UB enables aggressive optimization**: the optimizer assumes UB never happens, so buggy code can be transformed in surprising ways (e.g., a null-check removed after a prior deref). This is why UB "sometimes works" and sometimes vanishes under `-O2`.
- **ASan** instruments allocations with **redzones** (poisoned guard bytes) and a **quarantine** for freed memory, so overflows and UAF are caught with precise reports.
- **Freed memory isn't zeroed** by default — its old contents linger (why UAF reads sometimes "work") until reused.
- **`delete`** calls the destructor then `operator delete`; double-delete runs the destructor twice and corrupts the free list.

---

## 12. Performance Considerations

- **Leaks degrade performance over time** (paging, cache pressure) before they crash — a slow "memory creep" in servers.
- **Sanitizers cost runtime** (ASan ~2×, Valgrind ~10–50×); use them in **testing/CI**, not production hot paths. Ship with them off but tested with them on.
- **Defensive `nullptr`-after-delete and `.at()`** have negligible cost; bounds-checked access (`.at()`) is slightly slower than `operator[]` but worth it at trust boundaries.
- **`reserve()`** avoids repeated reallocations (which both cost time *and* cause invalidation bugs) — a two-for-one win.
- **RAII/smart pointers** are near-zero overhead (Ch 18/19); `unique_ptr` is free, `shared_ptr` costs atomic counts — a fair price for safety when sharing.

---

## 13. Common Mistakes

- **Forgetting `delete`** (or an early-return/exception path skipping it) → leak. Fix: RAII.
- **Returning `&local` or a pointer to a freed object** → dangling → UAF on use. Fix: return by value / smart pointer.
- **Using a pointer after `delete`** → UAF. Fix: null it, or don't keep raw owners.
- **`delete` twice** (two owners, bad copy/move) → double-free. Fix: single ownership / Rule of Zero.
- **`new[]` freed with `delete`** (or `malloc`/`delete`) → mismatch UB. Fix: match families / use containers.
- **Indexing out of bounds** → overflow/corruption. Fix: `.at()`, `size()` checks, `std::span`.
- **Holding a pointer/iterator across a container mutation** → invalidation. Fix: re-fetch, `reserve`, indices.
- **Uninitialized pointer/value** → wild deref. Fix: initialize always.
- **`shared_ptr` cycles** → leak. Fix: `weak_ptr` back-edges.
- **Two `shared_ptr`s from one raw pointer** → double-free. Fix: copy the `shared_ptr` / `make_shared`.
- **Assuming a crash means the bug is *here*** — UB corrupts elsewhere; use sanitizers to find the real site.

---

## 14. Best Practices & Coding Standards

- **RAII everything; no naked `new`/`delete`** (Core Guidelines **R.11**). Ownership via `unique_ptr`/`shared_ptr`; buffers via `vector`/`string`/`array`.
- **Single, clear ownership** — encode it in types (Rule of Zero, **C.20**).
- **Initialize every variable/pointer** at declaration (**ES.20**); use `nullptr` (**ES.47**).
- **Prefer bounds-safe access** (`.at()`, `std::span`, range-for) over raw indexing/arithmetic.
- **`reserve()`** before bulk `push_back`; be mindful of invalidation rules per container (Ch 23).
- **Break `shared_ptr` cycles with `weak_ptr`.**
- **Run tests under ASan + UBSan (and LSan)** in CI; run Valgrind on releases; use `clang-tidy`/`cppcheck`/`-fanalyzer`.
- **Treat every compiler warning as a bug** (`-Werror` in CI).
- After freeing a raw pointer you must keep, **set it to `nullptr`**.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"Name the common memory bugs and explain each."* — Leak, dangling, UAF, double-free (+ overflow, uninitialized, mismatch, invalidation).
- *"What's the difference between a dangling pointer and use-after-free?"* — Dangling = points to dead memory; UAF = *using* it.
- *"Why is use-after-free a security risk?"* — Freed block reused; stale pointer reads/writes another object; exploitable.
- *"How do you prevent these bugs?"* — RAII, smart pointers, containers, single ownership, `weak_ptr` for cycles.
- *"How do you *find* them?"* — ASan/UBSan/LSan, Valgrind, static analysis; run tests under sanitizers.
- *"Spot the bug in this snippet."* — Very common; practice the debugging exercises below.
- *"What is undefined behavior and why is it dangerous?"* — No guarantees; silent corruption; optimizer assumptions.
- *"Iterator invalidation — when does `vector` invalidate pointers?"*

**Real industry usage:**
- Memory-safety bugs are the **majority of critical CVEs** in C/C++ software (browsers, OS kernels, network stacks). Companies invest heavily in sanitizers, fuzzing, and static analysis.
- **CI pipelines** at top companies run tests under ASan/UBSan; releases go through Valgrind/fuzzing.
- The industry push toward **memory-safe languages** (Rust) and safer C++ (Core Guidelines, `std::span`, lifetime analysis) is driven precisely by these bug classes.
- Being fluent in *spotting* and *fixing* these on the whiteboard signals senior-level competence.

---

## 16. FAQs

**Q: What's the difference between a memory leak and a dangling pointer?**
A: A leak is allocated memory you can no longer reach or free (wasted). A dangling pointer is a *pointer* that refers to memory whose lifetime already ended.

**Q: Dangling pointer vs use-after-free?**
A: A dangling pointer *exists* but isn't a bug until you **use** it. Use-after-free is the act of dereferencing/using a dangling pointer.

**Q: Why does use-after-free sometimes "work"?**
A: If the freed block hasn't been reused, its old bytes may still be intact, so the read/write appears fine. It's still UB — it breaks unpredictably once the block is reused or under optimization.

**Q: Is `delete nullptr` safe?**
A: Yes — it's a guaranteed no-op. That's why "set the pointer to `nullptr` after delete" prevents double-delete.

**Q: Does `shared_ptr` prevent all memory bugs?**
A: No. It prevents leaks/UAF for the objects it owns, but **cycles** still leak (use `weak_ptr`), and it doesn't stop overflows or misuse of raw pointers.

**Q: What's the single best tool to catch these?**
A: **AddressSanitizer** (`-fsanitize=address`) plus **UBSan** — cheap, precise, with stack traces. Run your test suite under them.

**Q: How do I avoid iterator invalidation?**
A: Know each container's rules; `reserve()` for `vector`; re-fetch iterators/pointers after mutation; or use indices.

**Q: Are these bugs possible in modern C++ if I use RAII?**
A: Idiomatic RAII + containers eliminates nearly all of them. The remaining risks are cycles, dangling views/references, and raw-pointer/C-interop code — cover those with `weak_ptr`, care with lifetimes, and sanitizers.

**Q: Why doesn't the compiler just reject these?**
A: They're runtime conditions (which pointer is used when), generally undecidable at compile time in C++. Rust shifts much of this into the type system (borrow checker); C++ relies on discipline + tools.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A memory leak is: A)freeing twice B)unreachable un-freed memory C)using freed memory D)null deref
2. A dangling pointer: A)is null B)points to memory whose lifetime ended C)is uninitialized only D)always crashes
3. Use-after-free is: A)freeing twice B)using memory after it's freed C)a leak D)an overflow
4. Double-delete corrupts: A)the stack B)the allocator's bookkeeping C)the code D)nothing
5. `delete nullptr` is: A)UB B)a no-op C)a crash D)a leak
6. `new[]` must be freed with: A)`delete` B)`free` C)`delete[]` D)nothing
7. Which tool catches UAF with stack traces? A)`grep` B)AddressSanitizer C)`make` D)`nm`
8. Reading `int x;` uninitialized is: A)0 B)UB C)a warning only D)safe
9. `a[5]` on `int a[5]` is: A)the last element B)out of bounds (UB) C)a[4] D)safe
10. `shared_ptr` cycles cause: A)double-free B)leak C)UAF D)overflow
11. Best cure for leaks: A)careful coding B)RAII/smart pointers C)more RAM D)restart
12. Dangling vs UAF: UAF adds: A)nothing B)using the dangling pointer C)nulling it D)a leak
13. `v.push_back` may invalidate: A)nothing B)pointers/iterators into v C)other vectors D)the stack
14. `.at()` vs `operator[]`: `.at()` is: A)faster B)bounds-checked (throws) C)unchecked D)for maps only
15. Freed memory is: A)zeroed B)left with old contents (until reused) C)deleted from RAM D)encrypted
16. `malloc` memory must be freed with: A)`delete` B)`delete[]` C)`free` D)RAII only
17. UB means: A)a warning B)no guarantees; anything can happen C)a crash always D)a leak
18. `weak_ptr::lock()` helps prevent: A)overflow B)UAF (checks liveness) C)double-free D)leak of cycles
19. Which is NOT primarily a memory bug? A)UAF B)double-free C)integer overflow in pure arithmetic D)buffer overflow
20. Setting a pointer to `nullptr` after `delete` prevents: A)leaks B)double-delete/UAF via that pointer C)overflow D)invalidation

### 17.2 Output Prediction / Behavior (10)

State the output OR the bug (and its category) and what a sanitizer would report.

1.
```cpp
#include <iostream>
int main(){ int* p=new int(5); std::cout<<*p; }   // note: no delete
```
2.
```cpp
#include <iostream>
int main(){ int* p=new int(5); delete p; delete p; }
```
3.
```cpp
#include <iostream>
int main(){ int* p=new int(5); delete p; std::cout<<*p; }
```
4.
```cpp
#include <iostream>
int* f(){ int x=7; return &x; }
int main(){ int* p=f(); std::cout<<*p; }
```
5.
```cpp
#include <iostream>
int main(){ int a[3]={1,2,3}; std::cout<<a[3]; }
```
6.
```cpp
#include <iostream>
int main(){ int* p; std::cout<<*p; }
```
7.
```cpp
#include <iostream>
int main(){ int* p=new int[4]; delete p; }
```
8.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> v={1,2,3}; int* p=&v[0]; v.push_back(4); std::cout<<*p; }
```
9.
```cpp
#include <iostream>
#include <memory>
int main(){ auto a=std::make_unique<int>(9); std::cout<<*a; }
```
10.
```cpp
#include <iostream>
int main(){ int* p=new int(1); p=new int(2); delete p; std::cout<<"done"; }
```

### 17.3 Debugging (10)

Identify the bug category and give the fix.

1. `int* p=new int(1); delete p; foo(p);` where `foo` dereferences `p`.
2. A function `char* greet(){ char buf[6]="hello"; return buf; }` used by the caller.
3. `Widget* w=new Widget; if(err) return; delete w;` leaks on error.
4. `int* a=new int[10]; ... delete a;`.
5. A class deletes `p_` in its destructor but has default copy → copying then destroying twice.
6. `std::vector<int> v; auto it=v.begin(); v.push_back(1); *it;`.
7. `char dst[8]; strcpy(dst, userInput);` with long input.
8. `int* p; if(cond) p=&x; std::cout<<*p;` when `cond` is false.
9. Two `std::shared_ptr<T> a(raw), b(raw);` from the same raw pointer.
10. Parent/child `shared_ptr`s referring to each other; memory never freed.

### 17.4 Coding (10)

1. Rewrite a leaky `new int[n]` function to use `std::vector` and show no leak under ASan.
2. Fix a function returning `&local` to return by value; show correct output.
3. Convert a raw-owning class (Rule of Three) to Rule of Zero with `unique_ptr`.
4. Demonstrate `weak_ptr` preventing UAF: observe an object, free it, and show `lock()` returns null.
5. Replace `strcpy` into a fixed buffer with `std::string` and show no overflow.
6. Show `reserve()` preventing pointer invalidation across `push_back`.
7. Write a function that null-checks before dereferencing and returns a default if null.
8. Break a `shared_ptr` cycle with `weak_ptr`; prove destructors run.
9. Build a program with a deliberate leak, then show the ASan/LSan report format (describe expected output).
10. Use `.at()` to convert an out-of-bounds crash into a caught exception.

### 17.5 Advanced Coding (5)

1. Write a small `SafePtr<T>` wrapper that stores a `weak_ptr`-like generation counter to detect UAF at runtime (a "handle" pattern), and demonstrate it flagging a stale handle.
2. Implement a debugging allocator (override global `operator new`/`delete`) that tracks outstanding allocations and prints a leak report with sizes at exit.
3. Reproduce a heap-buffer-overflow, run under ASan, and paste/describe the exact report (allocation site + overflow offset).
4. Demonstrate iterator invalidation deterministically: force a `vector` reallocation by exceeding capacity and show a stale iterator via ASan.
5. Show how the strict-aliasing rule can cause a "spooky" bug under `-O2` and fix it with `std::memcpy`/`bit_cast`.

### 17.6 Scenario-Based & Company Questions

1. **(Security-style)** "Explain why use-after-free is exploitable and how you'd prevent it in a large C++ codebase." *Expected: reuse of freed slot; smart pointers/weak_ptr; ASan+fuzzing in CI.*
2. **(Server/reliability-style)** "Our long-running service's memory grows until it's OOM-killed. Diagnose." *Expected: leak (or shared_ptr cycle); heap profiling (massif/heaptrack), LSan, fix ownership/cycles.*
3. **(Debugging-style)** "A crash reproduces 1 in 100 runs and never in the debugger. What kind of bug and how to find it?" *Expected: UB (UAF/uninitialized/race); ASan/UBSan/TSan, Valgrind.*
4. **(Code-review-style)** "Spot the memory bug in this PR." *Expected: identify leak/dangling/UAF/mismatch and propose RAII fix.*
5. **(Design-style)** "How would you make a legacy raw-pointer module memory-safe incrementally?" *Expected: wrap ownership in smart pointers, replace arrays with containers/span, add ASan CI, static analysis.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑C, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑C, 17‑B, 18‑B, 19‑C, 20‑B.

**Output Prediction / Behavior:**
1. Prints `5` but **leaks** the int (no `delete`). LSan: "detected memory leaks" with the `new` stack trace.
2. **Double-free** (UB). ASan: `attempting double-free` with both `delete` traces.
3. **Use-after-free** (UB). May print `5` or garbage. ASan: `heap-use-after-free` (read).
4. Returns address of a dead local → **dangling** → UAF on `*p` (UB). Compiler warns `-Wreturn-local-addr`; ASan: `stack-use-after-return` (with detection enabled).
5. `a[3]` is **out of bounds** (UB). Prints garbage. ASan: `stack-buffer-overflow` (read).
6. `p` is a **wild/uninitialized** pointer; `*p` is UB (likely crash). MSan/`-Wall` may flag.
7. **Mismatched** `new[]` with `delete` (UB). ASan: `alloc-dealloc-mismatch`.
8. `push_back` may **reallocate**, invalidating `p` → UAF-like (UB). ASan: `heap-use-after-free` if realloc occurred.
9. Prints `9`, no bug — `unique_ptr` frees exactly once.
10. Prints `done` but **leaks** the first `new int(1)` (overwritten pointer). LSan reports the leak.

**Debugging:**
1. UAF — using `p` after `delete`. Fix: don't use after free; smart pointers; null-out + guard.
2. Dangling — returns pointer to a local array. Fix: return `std::string`.
3. Leak on early return. Fix: `std::unique_ptr<Widget>` (RAII frees on all paths).
4. Mismatched `new[]`/`delete`. Fix: `delete[] a;` or `std::vector`.
5. Rule of Three violation → double-free. Fix: delete/define copy, or use `unique_ptr` (Rule of Zero).
6. Iterator invalidation (`begin()` before `push_back`, and vector was empty→realloc). Fix: get iterator after, or use index/`reserve`.
7. Buffer overflow via `strcpy`. Fix: `std::string`/bounded copy/`snprintf`.
8. Possibly-uninitialized `p` when `cond` false → wild deref. Fix: initialize `p=nullptr` and check.
9. Two control blocks → double-free. Fix: `b = a;` or `make_shared`.
10. `shared_ptr` cycle → leak. Fix: make one edge `weak_ptr`.

**Coding & Advanced (sketches):**
1. `std::vector<int> v(n);` — ASan clean.
2. Return `std::string`/value; RVO; correct output.
3. Store resource in `std::unique_ptr`; remove destructor/copy.
4. `weak_ptr w=owner; owner.reset(); assert(!w.lock());`.
5. `std::string dst = userInput;` — no fixed buffer.
6. `v.reserve(N); p=&v[0]; push_back...` — `p` stays valid.
7. `return p ? *p : Default;`.
8. Tree with `weak_ptr` parent; dtor prints for all nodes.
9. ASan prints `ERROR: LeakSanitizer: detected memory leaks` + `Direct leak of N byte(s)` + allocation stack.
10. `try { v.at(i);} catch(const std::out_of_range&){...}`.
- Advanced 1: handle = {index, generation}; free bumps generation; deref checks generation matches → stale detected.
- Advanced 2: global counters/map of ptr→size; print outstanding at exit via a static-destructor guard.
- Advanced 3: ASan `heap-buffer-overflow ... WRITE of size k` + `allocated by` trace + redzone offset.
- Advanced 4: `reserve(2); push_back×3` → realloc; stale iterator use flagged by ASan.
- Advanced 5: aliasing `int`↔`float` via cast breaks at `-O2`; `bit_cast`/`memcpy` fixes.

---

## 18. Memory Tricks

- **Four horsemen: "Leak, Dangle, Use-after-free, Double-free."**
- **"Leak = lost it; Dangle = points to dead; UAF = touch the dead; Double = kill it twice."**
- **"After `delete`, null it"** (delete of null is safe → kills double-delete + UAF via that handle).
- **"If it can't be reached, it can't be freed"** (definition of a leak).
- **"UB works in testing, bites in prod."**
- **"Sanitize, don't scrutinize"** — run ASan/UBSan instead of eyeballing.
- **"RAII removes the human; humans forget to free."**
- **"Growing a vector can strand your pointer."** (invalidation)

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Manual memory management admits four canonical bugs, all **undefined behavior**. A **memory leak** is allocated memory you can no longer reach or free — it accumulates and eventually exhausts RAM. A **dangling pointer** refers to memory whose lifetime has ended (freed heap or a dead stack local); it becomes a **use-after-free** the moment you dereference it, which is unpredictable and a leading source of security exploits because the freed block may be reused by another object. A **double-delete** frees the same block twice, corrupting the allocator. Related bugs include **buffer overflows** (out-of-bounds access that smashes neighbors or the return address), **uninitialized/wild pointers**, **mismatched allocation/deallocation** (`new[]` with `delete`, `malloc` with `delete`), and **iterator/reference invalidation** when containers reallocate. These bugs are dangerous precisely because they often *don't* fail at the bug site and can vanish under optimization. The defenses are systematic: **RAII, smart pointers, and containers** with **single, clear ownership**, `weak_ptr` to break cycles, bounds-safe access (`.at()`, `std::span`), initializing everything, and running tests under **AddressSanitizer/UBSan/LeakSanitizer/Valgrind** with static analysis in CI. Modern, idiomatic C++ avoids essentially all of them.

**Pointer-based recap:**
- → **UB** = no guarantees; silent corruption; optimizer assumes it won't happen; fails non-deterministically.
- → **Leak** = unreachable, un-freed memory → grows → OOM. Cure: RAII/containers; `weak_ptr` for cycles.
- → **Dangling** = pointer to memory whose lifetime ended (freed heap / dead local).
- → **Use-after-free** = *using* a dangling pointer; reused block → data leak/corruption/exploit.
- → **Double-delete** = free twice → allocator corruption. Cure: single ownership; null after delete.
- → **Buffer overflow** = out-of-bounds write → smash neighbors/return address. Cure: `vector`/`array`/`.at()`/`span`.
- → **Wild pointer** = uninitialized → deref UB. Cure: always initialize (`nullptr`).
- → **Mismatch** = wrong free form. Cure: match families / use containers.
- → **Invalidation** = container realloc kills pointers/iterators. Cure: `reserve`, re-fetch, indices.
- → **Detection**: ASan, UBSan, LSan, MSan, Valgrind, `clang-tidy`, `-fanalyzer`; run in CI.
- → **Golden rule**: RAII + smart pointers + containers + single ownership ⇒ these bugs disappear.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── MEMORY BUGS CHEAT SHEET ──────────────────────────────┐
│ THE FOUR (all UNDEFINED BEHAVIOR):                                             │
│  • LEAK          : unreachable, un-freed memory → OOM over time.               │
│  • DANGLING PTR  : points to memory whose lifetime ended (freed / dead local). │
│  • USE-AFTER-FREE: dereferencing a dangling ptr (reused block → corrupt/leak). │
│  • DOUBLE-DELETE : free the same block twice → allocator corruption.           │
│ ALSO: buffer overflow (OOB), wild/uninitialized ptr, new/delete mismatch,      │
│       iterator/reference invalidation (vector realloc).                        │
│                                                                               │
│ WHY DANGEROUS: UB "works" in tests, corrupts silently, security-exploitable,   │
│   changes under -O2. Crash site ≠ bug site.                                   │
│                                                                               │
│ CURES (modern C++):                                                            │
│   RAII + unique_ptr/shared_ptr + vector/string/array   → leaks/UAF/double-free │
│   single clear ownership (Rule of Zero)                → double-free           │
│   weak_ptr back-edges                                  → shared_ptr cycles     │
│   .at()/std::span/range-for                            → overflow              │
│   initialize all (= nullptr), use nullptr              → wild ptr / null issues│
│   match new↔delete, new[]↔delete[], malloc↔free         → mismatch             │
│   reserve()/re-fetch/indices                           → invalidation          │
│   delete p; p=nullptr;  (delete nullptr is safe)       → double-delete/UAF     │
│                                                                               │
│ DETECT: g++ -fsanitize=address,undefined -g   |  valgrind --leak-check=full    │
│   ASan=UAF/overflow/double-free · LSan=leaks · UBSan=UB · MSan=uninit ·         │
│   clang-tidy / cppcheck / -fanalyzer.  RUN TESTS UNDER SANITIZERS IN CI.       │
└───────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Leak* = un-freed unreachable memory; *dangling* = ptr to dead memory; *UAF* = using it; *double-free* = freeing twice.
- *UAF is exploitable* because the freed block gets reused by attacker-controlled data.
- *Cure* = RAII + smart pointers + containers + single ownership; `weak_ptr` for cycles.
- *Detect* with AddressSanitizer/UBSan/LeakSanitizer/Valgrind.
- *`delete nullptr`* is safe → null-after-delete kills double-delete/UAF.

---

*End of Chapter 21. Next: [Week 3 Revision — Sheets, Cheat Sheets, Flash Cards, Top 50 Q&A, Mock Interview](week-03-revision.md).*
