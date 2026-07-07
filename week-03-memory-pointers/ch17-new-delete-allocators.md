# Chapter 17 — `new`/`delete`, `malloc`/`free`, Placement New & Allocators

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S3 Memory Management | **Week:** 3 | **Prerequisites:** Ch 15 (Memory Model), Ch 16 (Alignment). Basic classes/constructors.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Two jobs: get memory + build the object
   - 4.2 `new` and `delete` in depth
   - 4.3 `new[]` and `delete[]` (and why they differ)
   - 4.4 `malloc`/`free` — the C way
   - 4.5 `new` vs `malloc`: the full comparison
   - 4.6 `operator new`/`operator delete` (the allocation functions)
   - 4.7 Placement `new`
   - 4.8 `nothrow` new and failure handling
   - 4.9 How a heap allocator works internally
   - 4.10 Custom allocators & the Allocator concept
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

- Explain that `new` does **two** things (allocate + construct) and `delete` does two (destruct + deallocate).
- Contrast `new`/`delete` with `malloc`/`free` precisely, including constructors, type safety, and failure modes.
- Use and explain **`new[]`/`delete[]`**, and say why mixing forms is undefined behavior.
- Distinguish the **operator `new`** (raw allocation function) from the **new-expression** (the language construct).
- Use **placement `new`** to construct an object in pre-allocated memory, and pair it with an explicit destructor call.
- Handle allocation failure (`std::bad_alloc`, `nothrow`, `new_handler`).
- Describe how a general-purpose heap allocator works (free lists, size classes, `sbrk`/`mmap`).
- Write a simple **custom allocator** and a **memory pool/arena**, and know when they pay off.

---

## 2. Prerequisites

- **Ch 15 — Memory Model:** heap vs stack, storage durations, virtual memory.
- **Ch 16 — Alignment:** `alignof`, padding, over-alignment — allocators must return suitably aligned memory.
- You can write a class with a constructor and destructor and know that constructors run initialization code, destructors run cleanup.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Getting a live object on the heap requires **two separate things**:

1. **Raw memory** of the right size and alignment (bytes).
2. **A constructed object** in those bytes (the constructor turns raw bytes into a valid object).

`malloc` only does step 1 — it hands you uninitialized bytes. `new` does *both*: it grabs raw memory *and* runs the constructor, giving you a ready-to-use, correctly typed object. `delete` reverses both: it runs the destructor, then returns the memory. Understanding this split (memory vs object lifetime) is the key to placement `new`, allocators, and every smart pointer.

### Analogy: building a house on a plot of land

- **`malloc`/`operator new`** = *buying an empty plot of land* (raw memory). You own dirt; nobody can live there yet.
- **The constructor** = *building the house* on that plot (turning bytes into a usable object).
- **`new`** = *buy the plot AND build the house* in one deal.
- **Placement `new`** = *you already own a plot; just build a house on it* (construct into memory you allocated separately).
- **Destructor** = *demolish the house* (clean up members: close files, free owned pointers).
- **`delete`** = *demolish the house AND sell the plot back* (destruct + deallocate).
- Mixing forms (`free` on land where a house still stands, or `delete` on land you never officially bought via `new`) = chaos.

### Why this feature exists

C only had `malloc`/`free`, which know nothing about constructors/destructors — fine for `int`s, disastrous for objects that must initialize and clean up. C++ introduced `new`/`delete` to make heap objects obey the same construction/destruction guarantees as stack objects, and **allocators** to let libraries customize *where* and *how* memory comes from without changing the code that uses it.

---

## 4. Complete Explanation (Theory)

### 4.1 Two jobs: get memory + build the object

Every dynamic object has **two lifetimes to manage**:

- **Storage** (the bytes): obtained and released by *allocation functions*.
- **Object lifetime** (constructed→destroyed): begun by a *constructor*, ended by a *destructor*.

| Operation | Step 1 (memory) | Step 2 (object) |
|-----------|-----------------|-----------------|
| `new T(args)` | `operator new(sizeof(T))` | construct `T(args)` |
| `delete p` | (after) `operator delete(p)` | destruct `*p` |
| `malloc(n)` | get `n` raw bytes | — (none) |
| `free(p)` | release bytes | — (none) |
| placement `new(buf) T` | — (you supplied `buf`) | construct `T` |
| `p->~T()` | — | destruct only |

Keeping these two axes separate is the single most clarifying idea in this chapter.

### 4.2 `new` and `delete` in depth

A **new-expression** `new T(args)`:

1. Calls the **allocation function** `operator new(std::size_t)` (or the aligned/`nothrow` variant) to get raw storage of `sizeof(T)` bytes, correctly aligned.
2. **Constructs** a `T` in that storage with `args`.
3. Yields a `T*` to the constructed object.

If the constructor **throws**, the language automatically calls the matching `operator delete` to release the storage (no leak) and propagates the exception.

`delete p`:

1. Calls `p->~T()` (the destructor).
2. Calls `operator delete(p)` to release the storage.

`delete nullptr` is **safe** (a no-op). Deleting a pointer twice, or deleting a non-`new` pointer, is **undefined behavior**.

### 4.3 `new[]` and `delete[]` (and why they differ)

`new T[n]` allocates storage for `n` objects and default-/value-constructs each; `delete[] p` destructs each (in reverse) and frees. **You must match:** `new`↔`delete`, `new[]`↔`delete[]`. Mixing is UB.

Why two forms? For `delete[]` to call `n` destructors, the runtime must know `n`. Implementations typically store the count in a small **cookie** just before the returned pointer (for element types with non-trivial destructors). `delete` (scalar) doesn't read that cookie, so using it on array memory corrupts the heap.

```cpp
int*  a = new int[5];     // array new
delete[] a;               // array delete — correct
// delete a;              // UB!
```

Modern advice: avoid `new[]`/`delete[]` entirely — use `std::vector` or `std::make_unique<T[]>(n)`.

### 4.4 `malloc`/`free` — the C way

```cpp
#include <cstdlib>
void* raw = std::malloc(sizeof(T));   // uninitialized bytes, or nullptr on failure
if (!raw) { /* handle */ }
std::free(raw);                       // release; free(nullptr) is safe
```

- `malloc` returns `void*` (needs a cast in C++), does **not** call constructors, and returns memory aligned for any scalar (`max_align_t`) — but **not** necessarily for over-aligned types (use `std::aligned_alloc`).
- `free` does **not** call destructors.
- On failure `malloc` returns `nullptr` (it does **not** throw).
- `calloc` zero-initializes; `realloc` resizes (may move).

Using `malloc`/`free` on non-trivial C++ objects skips construction/destruction → broken invariants, leaks of members, UB.

### 4.5 `new` vs `malloc`: the full comparison

| Aspect | `new`/`delete` | `malloc`/`free` |
|--------|----------------|-----------------|
| Calls constructor/destructor | **Yes** | No |
| Return type | typed `T*` | `void*` (cast needed) |
| Size argument | computed from type | you pass bytes (`sizeof`) |
| Failure behavior | throws `std::bad_alloc` | returns `nullptr` |
| Overridable | Yes (`operator new`) | Only by replacing libc `malloc` |
| Alignment | correct for `T` (incl. over-aligned, C++17) | `max_align_t` only |
| Array form | `new[]`/`delete[]` | manual size arithmetic |
| Resizable | No | `realloc` |
| Language | C++ | C (and C++) |

Interview soundbite: *"`new` = `malloc` + constructor (and throws on failure, returns a typed pointer); `delete` = destructor + `free`. Never mix them."*

### 4.6 `operator new`/`operator delete` (the allocation functions)

The **new-expression** is the language construct; it *calls* an ordinary function named `operator new` to get bytes. You can **replace** these globally or **overload** them per class to customize allocation (logging, pools, tracking):

```cpp
void* operator new(std::size_t n);                 // throwing
void* operator new(std::size_t n, std::nothrow_t) noexcept;  // nothrow
void  operator delete(void* p) noexcept;
void  operator delete(void* p, std::size_t n) noexcept;      // sized (C++14)
// array + aligned variants also exist
```

A class-specific overload lets that class (and derived) allocate from a pool:

```cpp
struct Widget {
    static void* operator new(std::size_t n);
    static void  operator delete(void* p) noexcept;
};
```

### 4.7 Placement `new`

**Placement `new`** constructs an object in memory **you already have** — it does *not* allocate. Signature: `new (address) T(args)`. It requires `<new>`.

```cpp
#include <new>
alignas(T) unsigned char buf[sizeof(T)];   // raw storage
T* p = new (buf) T(args);                   // construct in buf, no allocation
// ... use *p ...
p->~T();                                    // MUST destruct explicitly; no delete!
```

Rules:
- The buffer must be large enough and **suitably aligned** for `T`.
- **Never `delete`** a placement-constructed object — call its destructor explicitly and free the buffer separately (if it was heap-allocated).
- Placement `new` is how `std::vector`, `std::optional`, allocators, and small-buffer optimizations build objects in raw storage. It cleanly separates "get memory" from "construct object" (§4.1).

### 4.8 `nothrow` new and failure handling

By default `new` throws `std::bad_alloc` when memory is exhausted. Alternatives:

```cpp
#include <new>
int* p = new (std::nothrow) int[HUGE];   // returns nullptr instead of throwing
if (!p) { /* handle */ }
```

You can also install a **new-handler** — a callback invoked when allocation fails, which may free memory and retry, or `throw`/`abort`:

```cpp
std::set_new_handler([]{ std::cerr << "out of memory\n"; std::abort(); });
```

### 4.9 How a heap allocator works internally

The C++ heap sits on top of OS memory obtained via `sbrk` (grow the data segment) or `mmap` (map pages). A general-purpose allocator (glibc `malloc`/ptmalloc, tcmalloc, jemalloc) manages this with structures like:

- **Free lists / bins by size class:** requests are rounded up to a size class; freed blocks go into a per-class list for fast reuse (reduces external fragmentation).
- **Block headers:** each block records its size (and often flags), so `free` knows how much to reclaim — overhead per allocation.
- **Coalescing:** adjacent free blocks are merged to satisfy larger future requests.
- **Arenas / per-thread caches:** multiple arenas (or thread-local caches) reduce lock contention in multithreaded programs.
- **Large allocations** often go directly to `mmap` and are returned to the OS on free.

Takeaways: allocation is **not** free — it may lock, search, and split/coalesce; small-object churn causes fragmentation; and this is exactly why pools/arenas help (§4.10, §12).

### 4.10 Custom allocators & the Allocator concept

The STL parameterizes containers on an **Allocator** so you can control where their memory comes from. A minimal C++17 allocator needs `value_type`, `allocate`, `deallocate`, and equality:

```cpp
template <class T>
struct MyAlloc {
    using value_type = T;
    MyAlloc() = default;
    template <class U> MyAlloc(const MyAlloc<U>&) noexcept {}
    T* allocate(std::size_t n) { return static_cast<T*>(::operator new(n * sizeof(T))); }
    void deallocate(T* p, std::size_t) noexcept { ::operator delete(p); }
    template <class U> bool operator==(const MyAlloc<U>&) const noexcept { return true; }
};
```

Two heavyweight patterns:

- **Arena / bump allocator:** hand out chunks by advancing an offset into a big buffer; free everything at once by resetting. O(1) allocate, no per-object free — perfect for per-frame or per-request memory.
- **Pool (free-list) allocator:** pre-allocate many fixed-size slots; allocate/free by pushing/popping a free list. Ideal for many same-sized objects (nodes), avoids fragmentation, very fast.

C++17 also offers **polymorphic memory resources** (`<memory_resource>`, `std::pmr`) — runtime-selectable allocators (e.g., `monotonic_buffer_resource`, `unsynchronized_pool_resource`) without templating your container type.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 What `new` and `delete` really do

```text
   new T(args)                          delete p
   ┌──────────────────────────┐         ┌──────────────────────────┐
   │ 1. operator new(sizeof T) │         │ 1. p->~T()   (destruct)   │
   │    → raw bytes  ██████████ │         │ 2. operator delete(p)     │
   │ 2. construct T(args)       │        │    → bytes returned        │
   │    → live object ▓▓▓▓▓▓▓▓▓ │         └──────────────────────────┘
   │ 3. return T*               │
   └──────────────────────────┘
        malloc = step 1 only.  free = step "return bytes" only.
```

### 5.2 `new[]` array cookie

```text
   p = new T[3];   (T has a non-trivial destructor)

   heap block:
   ┌────────┬──────┬──────┬──────┐
   │ count=3│ T[0] │ T[1] │ T[2] │
   └────────┴──────┴──────┴──────┘
     cookie   ▲ p points here
   delete[] p → reads cookie(3) → ~T() ×3 (reverse) → frees whole block.
   delete p (scalar) → ignores cookie → heap corruption (UB).
```

### 5.3 Placement new into a buffer

```text
   alignas(Widget) unsigned char buf[sizeof(Widget)];
   ┌───────────────────────────┐  raw, uninitialized
   │  buf (bytes)               │
   └───────────────────────────┘
   Widget* w = new (buf) Widget{...};   // construct IN buf, no allocation
   ┌───────────────────────────┐
   │  live Widget               │
   └───────────────────────────┘
   w->~Widget();   // destruct explicitly. Do NOT delete w.
```

### 5.4 A bump (arena) allocator

```text
   arena: [■■■■□□□□□□□□□□□□□□□□□□□]  offset →
           used   free
   allocate(k): return arena+offset; offset += alignUp(k);   // O(1)
   reset(): offset = 0;   // frees EVERYTHING at once (no per-object dtor unless you call them)
```

---

## 6. Syntax Reference

```cpp
#include <new>       // placement new, std::nothrow, std::bad_alloc, set_new_handler
#include <cstdlib>   // malloc/free/calloc/realloc/aligned_alloc
#include <memory>    // make_unique, allocator, uninitialized_* algorithms
#include <memory_resource>  // std::pmr (C++17)

// --- new / delete ---
T*  p = new T(args);        delete p;
T*  a = new T[n];           delete[] a;
T*  q = new (std::nothrow) T;   if (!q) {/*...*/}

// --- malloc / free ---
void* r = std::malloc(sizeof(T)); std::free(r);
void* z = std::calloc(n, sizeof(T));            // zeroed
void* g = std::aligned_alloc(64, 64 * k);       // over-aligned (size multiple of align)

// --- placement new (construct in existing storage) ---
alignas(T) unsigned char buf[sizeof(T)];
T* pp = new (buf) T(args);
pp->~T();                                        // explicit destruction

// --- class-specific allocation ---
struct S {
    static void* operator new(std::size_t);
    static void  operator delete(void*) noexcept;
};

// --- failure handling ---
std::set_new_handler([]{ /* free/retry or abort */ });

// --- pmr (runtime allocator) ---
std::pmr::monotonic_buffer_resource pool{1<<20};
std::pmr::vector<int> v{&pool};
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `new`/`delete` call ctor/dtor; `malloc`/`free` do not

```cpp
// new_vs_malloc.cpp
#include <iostream>
#include <cstdlib>

struct Noisy {
    Noisy()  { std::cout << "ctor\n"; }
    ~Noisy() { std::cout << "dtor\n"; }
    int value = 42;
};

int main() {
    std::cout << "--- new/delete ---\n";
    Noisy* a = new Noisy;      // ctor runs
    std::cout << a->value << '\n';
    delete a;                  // dtor runs

    std::cout << "--- malloc/free ---\n";
    Noisy* b = static_cast<Noisy*>(std::malloc(sizeof(Noisy)));  // NO ctor
    std::cout << "b allocated, value is garbage (no ctor)\n";
    std::free(b);              // NO dtor
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic new_vs_malloc.cpp -o new_vs_malloc && ./new_vs_malloc
```

Expected output:

```text
--- new/delete ---
ctor
42
dtor
--- malloc/free ---
b allocated, value is garbage (no ctor)
```

### Example 2 — Placement new + explicit destructor

```cpp
// placement.cpp
#include <iostream>
#include <new>
#include <string>

int main() {
    alignas(std::string) unsigned char buf[sizeof(std::string)];

    std::string* s = new (buf) std::string("hello placement new");  // construct in buf
    std::cout << *s << " (len " << s->size() << ")\n";

    s->~basic_string();   // MUST destruct explicitly (frees the string's heap buffer)
    // no delete: buf is automatic storage, not from operator new
    std::cout << "destroyed cleanly\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic placement.cpp -o placement && ./placement
```

Expected output:

```text
hello placement new (len 19)
destroyed cleanly
```

### Example 3 — Handling allocation failure with `nothrow` and `bad_alloc`

```cpp
// failure.cpp
#include <iostream>
#include <new>

int main() {
    // nothrow path:
    int* p = new (std::nothrow) int[10];
    std::cout << (p ? "nothrow ok\n" : "nothrow failed\n");
    delete[] p;

    // throwing path:
    try {
        // Intentionally reasonable here; on real OOM this throws.
        int* q = new int[5];
        std::cout << "throwing new ok\n";
        delete[] q;
    } catch (const std::bad_alloc& e) {
        std::cout << "caught bad_alloc: " << e.what() << '\n';
    }
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic failure.cpp -o failure && ./failure
```

Expected output:

```text
nothrow ok
throwing new ok
```

### Example 4 — Per-class `operator new`/`delete` (allocation tracking)

```cpp
// class_new.cpp
#include <iostream>
#include <cstdlib>

struct Tracked {
    int x;
    static void* operator new(std::size_t n) {
        std::cout << "alloc " << n << " bytes\n";
        return std::malloc(n);
    }
    static void operator delete(void* p) noexcept {
        std::cout << "free\n";
        std::free(p);
    }
};

int main() {
    Tracked* t = new Tracked{7};   // uses Tracked::operator new
    std::cout << "x = " << t->x << '\n';
    delete t;                      // uses Tracked::operator delete
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic class_new.cpp -o class_new && ./class_new
```

Expected output (byte count may vary by ABI padding, typically 4):

```text
alloc 4 bytes
x = 7
free
```

### Example 5 — A bump (arena) allocator

```cpp
// arena.cpp
#include <iostream>
#include <cstddef>
#include <cstdint>
#include <new>

class Arena {
    unsigned char* base_;
    std::size_t    cap_;
    std::size_t    off_ = 0;
public:
    explicit Arena(std::size_t cap)
        : base_(static_cast<unsigned char*>(::operator new(cap))), cap_(cap) {}
    ~Arena() { ::operator delete(base_); }

    void* allocate(std::size_t n, std::size_t align = alignof(std::max_align_t)) {
        std::size_t cur = reinterpret_cast<std::uintptr_t>(base_ + off_);
        std::size_t pad = (align - (cur % align)) % align;
        if (off_ + pad + n > cap_) throw std::bad_alloc{};
        void* p = base_ + off_ + pad;
        off_ += pad + n;
        return p;
    }
    void reset() { off_ = 0; }   // frees everything at once
    std::size_t used() const { return off_; }
};

int main() {
    Arena a(1024);
    int* xs = static_cast<int*>(a.allocate(3 * sizeof(int), alignof(int)));
    xs[0] = 10; xs[1] = 20; xs[2] = 30;
    std::cout << xs[0] + xs[1] + xs[2] << " used=" << a.used() << '\n';
    a.reset();
    std::cout << "after reset used=" << a.used() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic arena.cpp -o arena && ./arena
```

Expected output:

```text
60 used=12
after reset used=0
```

---

## 8. Step-by-Step Walkthrough

Trace `Widget* w = new Widget(5); ... delete w;` where `Widget` has a constructor that itself allocates.

```cpp
struct Widget {
    int* data;
    Widget(int n) : data(new int[n]) {}   // allocates internally
    ~Widget() { delete[] data; }
};
```

**`new Widget(5)`:**
1. The new-expression calls `operator new(sizeof(Widget))` → gets raw bytes for the `Widget` (just a pointer's worth, e.g. 8 bytes).
2. It constructs `Widget(5)` in those bytes: the constructor runs `new int[5]`, which itself calls `operator new(5*sizeof(int))` and returns an `int*` stored in `data`.
3. If step 2 threw (say the inner `new int[5]` failed with `bad_alloc`), the language calls `operator delete` on the `Widget` storage automatically — the outer allocation isn't leaked. (Note: any resources acquired *before* the throw inside the ctor must be released by the ctor's own cleanup / member RAII.)
4. Returns `w` pointing at the live `Widget`.

**`delete w`:**
1. Calls `w->~Widget()`: the destructor runs `delete[] data`, which calls `~int()`×5 (trivial) then `operator delete[]` to free the inner array.
2. Calls `operator delete(w)` to free the `Widget`'s own storage.

**Observations:**
- Two levels of allocation, each with its own construct/destruct pairing — exactly the "storage vs object" split from §4.1.
- The destructor is what makes the *inner* array get freed; if you had used `malloc` for the Widget and `free` without a destructor call, the inner array would **leak**.
- This is why RAII (Ch 19) and smart pointers (Ch 18) exist: to guarantee step-for-step cleanup even under exceptions.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Owning heap objects | raw `new`/`delete` | `make_unique`/`make_shared`, containers |
| Arrays | `new[]`/`delete[]` | `std::vector`, `make_unique<T[]>` |
| Over-aligned allocation | `posix_memalign` | aligned `operator new` + `std::aligned_alloc` (C++17) |
| Sized deallocation | `operator delete(void*)` | sized `operator delete(void*, size_t)` (C++14) — faster |
| Custom allocators | verbose `allocate/construct/rebind` | simplified allocator reqs (C++11/17); `std::pmr` (C++17) |
| Failure handling | `set_new_handler`, `nothrow` | same + exceptions integrate with RAII |
| `std::allocator<T>::construct/destroy` | member functions | deprecated → `std::allocator_traits` / `construct_at`/`destroy_at` (C++17/20) |

Rule: **application code should almost never write `new`/`delete` directly** in modern C++. Reserve them for library internals, custom allocators, and interop.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Allocate + construct | `new` (both) | `malloc` (alloc only) | `new` (both, GC-managed) | `Box::new` (both) | implicit on object creation |
| Free | `delete` / RAII | `free` | GC | ownership/`Drop` | GC (refcount+cycles) |
| Failure signal | throws `bad_alloc` | `nullptr` | `OutOfMemoryError` | `handle_alloc_error`/panic | `MemoryError` |
| Placement construction | placement `new` | manual + `memcpy` | N/A | `ptr::write` (unsafe) | N/A |
| Custom allocator | Allocator/`pmr` | replace `malloc` | limited (off-heap libs) | `GlobalAlloc`/`Allocator` | arenas via C ext |
| Manual free needed | yes (or RAII) | yes | no | no | no |

**Big picture:** C separates allocation from initialization and never throws; C++ unifies them via `new` (throwing) while still exposing the split via placement `new` and allocators. GC languages (Java/Python) hide freeing entirely. Rust matches C++'s "construct on allocation" but frees automatically via ownership.

---

## 11. Compiler Behavior & Memory Implications

- A **new-expression is not a function**; it *calls* `operator new`. That's why you overload `operator new`, not `new`.
- The compiler may **elide** allocations in limited cases and can optimize `new`/`delete` pairs; since C++14, the standard even permits merging/eliding certain allocations.
- **Sized delete** (C++14): the compiler passes the size to `operator delete`, letting allocators skip a size lookup — a real speedup for custom allocators.
- **Array cookie**: for `new T[n]` with a non-trivial destructor, the implementation stores `n` (and possibly padding) adjacent to the block; `sizeof` you request and what's allocated differ.
- **Alignment**: since C++17, `new` of an over-aligned type routes to the aligned `operator new(size, align_val_t)` automatically.
- **Exception safety**: if a constructor in a new-expression throws, the matching `operator delete` is auto-called — but only for the storage the new-expression allocated.

---

## 12. Performance Considerations

- **Allocation is expensive** relative to a stack bump: it may lock, search free lists, split/coalesce, and cause cache misses. Profilers frequently show `malloc`/`operator new` hot in slow code.
- **Reduce allocations:** reserve container capacity, reuse buffers, prefer value/stack storage, batch objects.
- **Pools/arenas** turn many small allocations into O(1) offset bumps and eliminate per-object free cost and fragmentation — huge wins for node-heavy structures, per-frame/per-request memory.
- **`make_shared`** combines the control block and object into one allocation (Ch 18) — fewer `new`s.
- **Custom global allocators** (tcmalloc, jemalloc, mimalloc) often beat the default for multithreaded, high-churn workloads (per-thread caches, less contention).
- **Sized delete** and **class-specific `operator new`** can shave real time in allocation-bound code.
- Measure with `massif`, `heaptrack`, `perf`, and allocation counters before optimizing.

---

## 13. Common Mistakes

- **Mixing `new`/`free` or `malloc`/`delete`** → UB (no ctor/dtor pairing, wrong bookkeeping). Always match.
- **Mixing `new`/`delete[]` or `new[]`/`delete`** → UB (array cookie mishandled). Match the forms; better, use containers.
- **Using `malloc` on a non-trivial C++ type** → object never constructed; members uninitialized; destructor never runs → UB/leaks.
- **`delete`-ing a placement-`new` object** → tries to free storage you didn't get from `operator new`. Call the destructor explicitly instead.
- **Forgetting the explicit destructor** after placement `new` → resource leak (members not cleaned).
- **Double delete / use-after-free** (Ch 21) → heap corruption. Null out or use smart pointers.
- **Assuming `new` returns `nullptr` on failure** — it *throws* `bad_alloc` (unless `nothrow`).
- **Insufficiently aligned buffer for placement `new`** → misaligned object, UB. Use `alignas`.
- **Leaking when a constructor throws mid-way** if members aren't RAII — acquire resources via members that clean themselves.
- **Writing custom `operator new` without the matching `operator delete`** (and array/aligned variants) → mismatch.

---

## 14. Best Practices & Coding Standards

- **Prefer `std::make_unique`/`std::make_shared` and containers** over raw `new`/`delete` (Core Guidelines **R.11**, **R.10**: avoid `malloc`/`free` in C++).
- If you must use `new`, **immediately** hand the pointer to a smart pointer.
- **Match allocation/deallocation forms** exactly; never mix families.
- After placement `new`, **always** call the destructor explicitly and manage the buffer separately.
- Provide **all** matching overloads when customizing (`operator new`/`delete`, array, aligned, `nothrow`).
- Use **pools/arenas/`pmr`** for allocation-heavy hot paths, guided by profiling — not prematurely.
- Prefer **sized delete** and stateless allocators where possible.
- Compile with sanitizers (`-fsanitize=address`) to catch mismatch/UAF/double-free during testing.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"Difference between `new` and `malloc`?"* — ctor/dtor, typed vs `void*`, throw vs null, overridable, alignment.
- *"What does `new` actually do under the hood?"* — `operator new` + construct; `delete` = destruct + `operator delete`.
- *"Why `delete[]` vs `delete`?"* — array cookie / running N destructors; mixing is UB.
- *"What is placement `new` and when is it used?"* — construct in existing storage; used by `vector`, `optional`, allocators; pair with explicit `~T()`.
- *"How would you speed up an allocation-heavy loop?"* — reserve, reuse, pool/arena, custom allocator, fewer allocations.
- *"Write a simple pool/arena allocator."* — bump pointer or free list.
- *"How does `malloc` work internally?"* — free lists, size classes, coalescing, arenas, `sbrk`/`mmap`.

**Real industry usage:**
- **Game engines / HFT / real-time:** custom pools and arenas to avoid unpredictable heap latency; per-frame monotonic allocators.
- **Standard library internals:** `std::vector`, `std::string`, `std::optional`, and containers use placement `new` + allocators.
- **Embedded:** override `operator new` or forbid heap after init; static pools.
- **High-scale servers:** swap in jemalloc/tcmalloc for better multithreaded allocation.

---

## 16. FAQs

**Q: Is `new` just `malloc` plus a cast?**
A: No. `new` also runs the constructor, returns a typed pointer, throws on failure, honors type alignment, and is overridable. `malloc` only hands back raw bytes.

**Q: Can I `free` memory from `new`, or `delete` memory from `malloc`?**
A: No — undefined behavior. They use different bookkeeping and skip ctor/dtor. Always pair within a family.

**Q: Why does placement `new` not have a matching placement `delete` I call?**
A: You call the destructor explicitly (`p->~T()`) because placement `new` didn't allocate; the storage is yours to manage separately. (A placement `operator delete` exists only for the auto-cleanup path if the *constructor* throws.)

**Q: Does `delete nullptr` crash?**
A: No, it's a guaranteed no-op. So is `free(nullptr)`.

**Q: What happens if a constructor throws during `new`?**
A: The language automatically calls the matching `operator delete` to free the storage the new-expression allocated, then propagates the exception. Members already constructed are destroyed.

**Q: How is memory laid out for `new T[n]`?**
A: Often a small **cookie** storing `n` precedes the array (for non-trivial destructors), so `delete[]` knows how many destructors to run.

**Q: When should I write a custom allocator?**
A: When profiling shows allocation is a bottleneck, or you need deterministic latency / no fragmentation (pools, arenas), or specialized memory (shared memory, GPU-pinned).

**Q: What is `std::pmr`?**
A: Polymorphic memory resources (C++17): runtime-selectable allocators (monotonic buffer, pool) usable via `std::pmr::vector` etc., without changing the container's type.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `new T` does: A)alloc only B)construct only C)alloc + construct D)nothing
2. `malloc` on failure returns: A)throws B)`nullptr` C)0-sized D)aborts
3. `new` on failure: A)returns null B)throws `bad_alloc` C)aborts D)UB
4. `delete[] p` is needed when `p` came from: A)`new T` B)`malloc` C)`new T[n]` D)placement new
5. Placement `new`: A)allocates + constructs B)constructs in given memory C)frees memory D)calls delete
6. After placement `new`, you should: A)`delete p` B)`free(p)` C)`p->~T()` D)nothing
7. `free` calls destructors: A)yes B)no C)only for arrays D)only for classes
8. You overload allocation via: A)`new` B)`operator new` C)`malloc` D)`construct`
9. `malloc` returns memory aligned for: A)any type incl. over-aligned B)`max_align_t` scalars C)64 bytes D)1 byte
10. Mixing `new`/`free` is: A)fine B)UB C)slow but ok D)a warning only
11. Sized delete (C++14) passes to `operator delete`: A)the type B)the size C)the alignment D)nothing
12. An arena allocator frees objects: A)one by one B)all at once (reset) C)never D)via GC
13. `std::make_shared` vs `new`+`shared_ptr` mainly saves: A)nothing B)one allocation C)the destructor D)alignment
14. `calloc` differs from `malloc` by: A)aligning more B)zero-initializing C)throwing D)calling ctors
15. `operator delete(nullptr)` is: A)UB B)a no-op C)a crash D)a leak
16. The new-expression calls: A)`malloc` B)`operator new` C)the destructor D)`realloc`
17. `std::pmr` provides: A)compile-time allocators only B)runtime-selectable allocators C)GC D)threads
18. A pool allocator is best for: A)one huge object B)many same-size objects C)variable huge sizes D)strings only
19. If a ctor throws during `new`, storage is: A)leaked B)auto-freed via `operator delete` C)corrupted D)zeroed
20. `realloc` may: A)never move B)move the block C)call ctors D)throw

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
struct A{A(){std::cout<<"C";}~A(){std::cout<<"D";}};
int main(){A* p=new A; delete p;}
```
2.
```cpp
#include <iostream>
struct A{A(){std::cout<<"C";}~A(){std::cout<<"D";}};
int main(){A* p=new A[2]; delete[] p;}
```
3.
```cpp
#include <iostream>
#include <cstdlib>
struct A{A(){std::cout<<"C";}};
int main(){A* p=(A*)std::malloc(sizeof(A)); std::free(p); std::cout<<"end";}
```
4.
```cpp
#include <iostream>
#include <new>
int main(){ int* p=new(std::nothrow) int(5); std::cout<<*p; delete p; }
```
5.
```cpp
#include <iostream>
int main(){ int* p=nullptr; delete p; std::cout<<"ok"; }
```
6.
```cpp
#include <iostream>
#include <new>
struct A{int x; A(int v):x(v){}};
int main(){ alignas(A) unsigned char b[sizeof(A)]; A* p=new(b)A(7); std::cout<<p->x; p->~A(); }
```
7.
```cpp
#include <iostream>
#include <cstdlib>
int main(){ int* p=(int*)std::calloc(3,sizeof(int)); std::cout<<p[0]<<p[1]<<p[2]; std::free(p); }
```
8.
```cpp
#include <iostream>
struct A{ static void* operator new(std::size_t n){ std::cout<<"N"; return std::malloc(n);} static void operator delete(void*p)noexcept{std::cout<<"F";std::free(p);} };
int main(){ A* p=new A; delete p; }
```
9.
```cpp
#include <iostream>
int main(){ int* a=new int[3]{1,2,3}; std::cout<<a[0]<<a[2]; delete[] a; }
```
10.
```cpp
#include <iostream>
struct A{~A(){std::cout<<"D";}};
int main(){ A* a=new A[3]; delete[] a; std::cout<<"end"; }
```

### 17.3 Debugging (10)

1. `int* p=new int[10]; delete p;` — bug + fix.
2. `Foo* f=(Foo*)malloc(sizeof(Foo)); f->doStuff(); free(f);` where `Foo` has a constructor. What's wrong?
3. `char buf[sizeof(T)]; T* p=new(buf)T; delete p;` — bug + fix.
4. Placement `new` into `char buf[sizeof(T)]` faults for a type needing 16-byte alignment. Fix?
5. Custom `operator new` provided but no `operator delete`; leaks/mismatch reported. Fix?
6. `T* p=new T; ... free(p);` — why is this UB?
7. A constructor allocates two raw buffers with `new[]`; the second `new[]` throws; the first leaks. Fix approach?
8. `new (std::nothrow) T` result dereferenced without a null check crashes under low memory. Fix?
9. A pool allocator hands out slots but never aligns them; storing `double`s misbehaves on ARM. Fix?
10. Code assumes `new` returns `nullptr` on OOM and checks `if(!p)`; the check never fires and the program terminates via exception. Fix intent?

### 17.4 Coding (10)

1. Show ctor/dtor ordering for `new`/`delete` and `new[]`/`delete[]` with print statements.
2. Rewrite a `malloc`+manual code path to use `new`/`delete` for a class with a constructor.
3. Use placement `new` to construct 3 objects in one aligned buffer; destruct them in reverse.
4. Implement `template<class T,class...A> T* create(void* mem, A&&...a)` using placement new.
5. Write a per-class `operator new`/`delete` that counts live instances.
6. Implement a fixed-size **pool allocator** (free list of nodes) for a `struct Node{int v; Node* next;};`.
7. Implement the bump `Arena` from Example 5 and use it to build a linked list; reset and reuse.
8. Use `std::pmr::monotonic_buffer_resource` with a `std::pmr::vector<int>` and show no heap `new` after the buffer.
9. Demonstrate that `new (std::nothrow)` returns null on an absurd size request; handle gracefully.
10. Wrap raw `new`/`delete` in `std::unique_ptr` with a custom deleter that logs.

### 17.5 Advanced Coding (5)

1. Implement a **stack allocator** that supports `allocate` and LIFO `deallocate` (free must be the most recent allocation); assert misuse.
2. Implement a minimal STL-compatible allocator and use it with `std::vector<int, MyAlloc<int>>`; verify it works and counts allocations.
3. Build a **slab/pool** allocator for fixed-size objects with O(1) allocate/free; benchmark vs `new`/`delete` for 1M allocations.
4. Override **global** `operator new`/`operator delete` to track total bytes allocated/freed and print a leak report at exit.
5. Implement `make_unique`-equivalent and a placement-new-based `vector`-like buffer that grows by allocating raw storage and constructing/destroying elements manually (exception-safe).

### 17.6 Scenario-Based & Company Questions

1. **(HFT/Bloomberg-style)** "`malloc` shows up hot in our profiler on the trading path. Options?" *Expected: pools/arenas, reserve, reuse, custom allocator, fewer/batched allocations.*
2. **(Google-style)** "Explain exactly what `new X()` and `delete p` do." *Expected: operator new + construct; destruct + operator delete; failure/exception behavior.*
3. **(Systems-style)** "Design an allocator for millions of equally-sized graph nodes." *Expected: pool/free-list, cache locality, no fragmentation, O(1) ops.*
4. **(Embedded/NVIDIA-style)** "We can't use the heap after boot. How do objects get created?" *Expected: static storage + placement new into fixed buffers/pools.*
5. **(Library-design-style)** "How does `std::vector` build elements in raw capacity?" *Expected: allocate raw storage via allocator, placement-new elements, destroy + deallocate; strong exception guarantees.*

### 17.7 Answer Key

**MCQ:** 1‑C, 2‑B, 3‑B, 4‑C, 5‑B, 6‑C, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `CD`. 2. `CCDD` (two ctors, then two dtors in reverse). 3. `end` (malloc doesn't call ctor, so no `C`). 4. `5`. 5. `ok` (delete null is safe). 6. `7` (placement construct; explicit dtor; no output from dtor here). 7. `000` (calloc zeroes). 8. `NF`. 9. `13`. 10. `DDDend` (three dtors, then "end").

**Debugging:**
1. `new[]` paired with scalar `delete` → UB. Fix: `delete[] p;` (or `std::vector`).
2. `malloc` skips the constructor; `Foo` is unconstructed → UB calling `doStuff`; `free` skips destructor. Fix: use `new`/`delete`.
3. `delete p` on placement-constructed object (buf is stack) → UB. Fix: `p->~T();` only.
4. `char buf` isn't 16-aligned. Fix: `alignas(16) char buf[sizeof(T)];` or `alignas(T)`.
5. Provide matching `operator delete` (and array/aligned/nothrow variants as needed).
6. `free` on `new` memory: wrong bookkeeping + no destructor → UB. Fix: `delete p;`.
7. Make each buffer a RAII member (e.g., `std::vector`/`unique_ptr`) so a throw unwinds and frees the first. Or acquire in a way that the ctor's cleanup releases partial state.
8. Always null-check `nothrow` results before use.
9. Align each slot to `alignof(std::max_align_t)` (or the stored type). Round the slot base up.
10. `new` throws; wrap in `try/catch(std::bad_alloc)` or use `new(std::nothrow)` and check null.

**Coding (sketches):**
1. `new`→`C`,`delete`→`D`; `new[2]`→`CC`, `delete[]`→`DD` (reverse).
2. Replace `malloc`+manual init with `T* p=new T(args); ... delete p;`.
3. `new(buf) T`, `new(buf+sizeof(T)) T`, ...; destruct highest-index first.
4. `template<class T,class...A> T* create(void* m,A&&...a){return new(m)T(std::forward<A>(a)...);}`.
5. Static counter `++/--` in `operator new`/`delete`.
6. Free list: `head` points to first free node; allocate = pop head; free = push front.
7. Use Example 5 `Arena`; build list nodes from it; `reset()` to reuse.
8. `pmr::monotonic_buffer_resource buf{data,size}; pmr::vector<int> v{&buf};` — grows within buffer.
9. `new(std::nothrow) char[SIZE_MAX]` → nullptr; handle.
10. `std::unique_ptr<T, LoggingDeleter>`.

**Advanced (sketches):**
1. Stack allocator: track top offset; `deallocate` only succeeds if the pointer is the last allocation (LIFO). Assert otherwise.
2. Minimal allocator from §4.10 used with `std::vector`; count `allocate` calls.
3. Slab: preallocate N slots + free list; O(1) push/pop; benchmark shows big speedup vs `new`.
4. Global `operator new`/`delete` tracking totals; print difference at exit (atexit or a static guard).
5. RAII buffer: `operator new` raw storage, placement-new on push, `~T()` + `operator delete` on destroy; use try/catch to maintain strong guarantee.

---

## 18. Memory Tricks

- **"`new` = `malloc` + ctor; `delete` = dtor + `free`."**
- **"Match your families: `new`↔`delete`, `new[]`↔`delete[]`, `malloc`↔`free`."**
- **"Placement new builds; you must call the destructor yourself."**
- **"`new` throws, `malloc` returns null."**
- **"Arena = bump & reset; Pool = free-list of same-size slots."**
- **"Operator new gets bytes; the new-expression gets an object."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Creating a heap object involves two independent concerns: obtaining **storage** and managing the **object lifetime**. `new` unifies them — it calls the allocation function `operator new` for raw, correctly aligned bytes and then runs the constructor, returning a typed pointer and throwing `std::bad_alloc` on failure; `delete` runs the destructor then `operator delete`. C's `malloc`/`free` handle only storage (no ctor/dtor, `void*`, null on failure), so using them on non-trivial C++ objects is broken. Array forms `new[]`/`delete[]` exist because the runtime must know how many destructors to run (an array cookie), and mixing forms is undefined behavior. **Placement `new`** separates the two concerns explicitly: it constructs into memory you already own and must be paired with an explicit destructor call — the mechanism behind `vector`, `optional`, and allocators. You can override `operator new`/`delete` per class or globally, and provide **custom allocators** (arenas, pools, `std::pmr`) to make allocation-heavy code fast and deterministic. In modern C++, prefer smart pointers and containers; reserve raw `new`/`delete` for library internals and interop.

**Pointer-based recap:**
- → **`new T`** = `operator new` (bytes) + **constructor**; returns typed `T*`; throws `bad_alloc`.
- → **`delete p`** = **destructor** + `operator delete`; `delete nullptr` is a no-op.
- → **`malloc`/`free`** = storage only; no ctor/dtor; `void*`; null on failure; C-style.
- → **Never mix** families or scalar/array forms → UB.
- → **`new[]`/`delete[]`** manage N constructions/destructions (array cookie).
- → **Placement `new`** constructs in existing storage; pair with explicit `p->~T()`; never `delete`.
- → **`operator new`/`delete`** are overridable allocation functions (per-class or global); provide all matching variants.
- → **Failure**: throw `bad_alloc` (default) or `new(std::nothrow)`→nullptr; `set_new_handler`.
- → **Allocators**: arena/bump (O(1), reset-all), pool/free-list (same-size, O(1)), `std::pmr` (runtime).
- → **Modern rule**: prefer `make_unique`/`make_shared`/containers; profile before writing custom allocators.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── new / delete / malloc / allocators CHEAT SHEET ───────────────┐
│ TWO JOBS:  storage (bytes)   +   object lifetime (ctor/dtor)                   │
│                                                                               │
│ new T(args)  = operator new(sizeof T)  +  construct  → typed T*  (throws)      │
│ delete p     = p->~T()  +  operator delete(p)          (delete nullptr = ok)   │
│ new T[n] / delete[] p  → N ctors / N dtors (array cookie). NEVER mix w/ scalar.│
│                                                                               │
│ malloc(n)/free(p): raw bytes, NO ctor/dtor, void*, null on fail, max_align_t.  │
│ NEVER mix: new↔delete, new[]↔delete[], malloc↔free.                            │
│                                                                               │
│ PLACEMENT NEW:  new(ptr) T(args)  → construct in YOUR memory (no alloc)         │
│   must: buffer big + ALIGNED; then call  ptr->~T();  do NOT delete.            │
│                                                                               │
│ FAILURE: default throws std::bad_alloc; new(std::nothrow)→nullptr;             │
│          std::set_new_handler(cb).                                            │
│                                                                               │
│ OVERRIDE: operator new/delete (global or per-class); provide array+aligned+    │
│           nothrow variants; sized delete (C++14) is faster.                    │
│                                                                               │
│ ALLOCATOR INTERNALS: free lists, size classes, coalescing, arenas, sbrk/mmap.  │
│ CUSTOM: arena/bump (O(1), reset frees all) · pool/free-list (same-size, O(1))  │
│         · std::pmr (runtime-selectable).                                       │
│                                                                               │
│ MODERN: prefer make_unique / make_shared / vector; raw new/delete = library.   │
└───────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *`new`* = allocate + construct (throws); *`delete`* = destruct + deallocate.
- *`malloc`/`free`* = bytes only, no ctor/dtor, null on failure.
- *Placement `new`* = construct in existing storage; call `~T()` yourself.
- *`new[]` vs `new`* = array cookie for N destructors; never mix.
- *Arena* = bump + reset; *Pool* = free list of fixed-size slots.

---

*End of Chapter 17. Next: [Chapter 18 — Smart Pointers & Their Internals (`unique`/`shared`/`weak`)](ch18-smart-pointers.md).*
