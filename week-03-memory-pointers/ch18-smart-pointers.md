# Chapter 18 — Smart Pointers & Their Internals (`unique`/`shared`/`weak`)

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–35 min | **Importance:** 10/10
>
> **Section:** S3 Memory Management | **Week:** 3 | **Prerequisites:** Ch 15 (Memory Model), Ch 17 (`new`/`delete`), Ch 11 (Copy & Move) recommended.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Ownership: the core idea
   - 4.2 `unique_ptr` — exclusive ownership
   - 4.3 `shared_ptr` — shared ownership & the control block
   - 4.4 Reference counting (strong & weak counts)
   - 4.5 `make_unique` / `make_shared`
   - 4.6 `weak_ptr` — breaking cycles
   - 4.7 The cyclic reference problem
   - 4.8 `enable_shared_from_this`
   - 4.9 Custom deleters
   - 4.10 Thread safety guarantees
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference](#6-syntax-reference)
7. [Worked Examples](#7-worked-examples-copyable-compilable)
8. [From-Scratch Implementations](#8-from-scratch-implementations)
   - 8.1 A minimal `UniquePtr`
   - 8.2 A ref-counted `SharedPtr` + `WeakPtr`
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

> **Note on section numbering:** the standard template uses "8. Step-by-Step Walkthrough." Because this chapter's key deliverable is *building smart pointers from scratch*, Section 8 hosts the full implementations **with** step-by-step commentary — satisfying the walkthrough requirement while giving you the code the mock interview demands.

---

## 1. Learning Objectives

By the end of this chapter you will be able to:

- Explain **ownership** and why raw owning pointers are error-prone.
- Use `std::unique_ptr`, `std::shared_ptr`, and `std::weak_ptr` correctly, and pick the right one.
- Explain the **control block**, **strong count**, and **weak count**, and draw them.
- Explain why `make_shared` does one allocation and `make_unique` prevents leaks.
- Diagnose and fix **cyclic references** using `weak_ptr`.
- Use `enable_shared_from_this` safely and explain why it exists.
- Attach **custom deleters** and understand their effect on size.
- State the **thread-safety guarantees** of `shared_ptr`'s ref count (and what is *not* guaranteed).
- **Implement** a working `unique_ptr` and a reference-counted `shared_ptr`/`weak_ptr` from scratch.

---

## 2. Prerequisites

- **Ch 15 — Memory Model** and **Ch 17 — `new`/`delete`**: heap objects, construction/destruction, `operator delete`.
- **Ch 11 — Copy & Move Semantics** (Week 2): move-only types, `std::move`, Rule of Five. `unique_ptr` is move-only; `shared_ptr` is copyable.
- Templates at a basic level (a class parameterized on `T`). Deep template topics are Week 5.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

A raw pointer `T* p` tells you an address but **not who is responsible for freeing it**. Given `T* p`, must you `delete` it? Does someone else? Is it even heap memory? This ambiguity causes the four classic bugs (Ch 21): leaks, double-deletes, dangling pointers, use-after-free. **Smart pointers encode ownership in the type system**, so the compiler and RAII (Ch 19) manage the lifetime for you — deterministically, even under exceptions.

### Analogy: library books

- **`unique_ptr`** = *a book checked out to exactly one person.* Only one owner at a time. To give it away you must **hand it over** (move) — you can't photocopy the checkout (no copy). When the owner is done (scope ends), the book is returned (deleted) automatically.
- **`shared_ptr`** = *a shared reference copy tracked by the front desk.* Many people can hold a reference; the desk keeps a **count** of how many. The book is only discarded when the **last** holder returns their copy (count hits zero).
- **`weak_ptr`** = *a call number on a sticky note.* It refers to the book but does **not** count toward keeping it on the shelf. Before using it, you must **ask the desk** (`lock()`) whether the book still exists; if it was discarded, you get nothing.

### Why this feature exists

Manual `new`/`delete` is the #1 source of C++ memory bugs. Smart pointers give you **automatic, deterministic** cleanup (no garbage collector, no pauses) while making ownership explicit in function signatures: `unique_ptr<T>` parameter = "I take ownership"; `shared_ptr<T>` = "I share ownership"; `T*`/`T&` = "I just observe." This is the modern C++ answer to safe memory management.

---

## 4. Complete Explanation (Theory)

### 4.1 Ownership: the core idea

> **Term — ownership:** the responsibility for destroying an object (and releasing its resources) exactly once, at the right time.

Every dynamically allocated object needs exactly one clear answer to "who deletes me?" Smart pointers make the owner explicit:

| Pointer | Ownership | Copyable? | Movable? | Overhead |
|---------|-----------|-----------|----------|----------|
| `unique_ptr<T>` | **Exclusive** (one owner) | No | Yes | ~zero (size of a pointer) |
| `shared_ptr<T>` | **Shared** (N owners, ref-counted) | Yes | Yes | 2 pointers + a heap control block + atomic counts |
| `weak_ptr<T>` | **None** (observes a `shared_ptr`) | Yes | Yes | 2 pointers; touches control block |
| raw `T*` / `T&` | **Non-owning** (observer) | Yes | Yes | zero |

### 4.2 `unique_ptr` — exclusive ownership

`std::unique_ptr<T>` owns a single heap object and deletes it when the `unique_ptr` is destroyed or reassigned. It is **move-only**: copying is deleted (two owners would double-delete), but you can transfer ownership with `std::move`.

```cpp
auto p = std::make_unique<int>(42);   // owns an int
auto q = std::move(p);                // ownership moved; p is now empty (nullptr)
// p is safe to destroy (no-op); q deletes the int at scope end
```

Key operations: `get()` (raw pointer, non-owning), `release()` (give up ownership, return raw pointer — *you* now must delete), `reset()` (delete current, optionally adopt a new pointer), `operator*`/`operator->`. With a **stateless** deleter, `sizeof(unique_ptr<T>) == sizeof(T*)` — zero overhead. It's the default smart pointer.

`unique_ptr<T[]>` supports arrays (`make_unique<T[]>(n)`) with `operator[]` and `delete[]`.

### 4.3 `shared_ptr` — shared ownership & the control block

`std::shared_ptr<T>` allows **multiple owners**. It keeps a **control block** on the heap containing reference counts and (optionally) the deleter. The object is destroyed when the **strong count** reaches zero.

A `shared_ptr` object itself holds **two pointers**:
1. A pointer to the **managed object** (`T*`).
2. A pointer to the **control block**.

> **Term — control block:** a heap-allocated bookkeeping structure shared by all `shared_ptr`/`weak_ptr` referring to the same object. It holds the **strong count**, the **weak count**, and the deleter/allocator (and, for `make_shared`, the object storage itself).

### 4.4 Reference counting (strong & weak counts)

- **Strong count (`use_count`)**: number of `shared_ptr`s owning the object. Each copy `++`s it; each destruction `--`s it. When it hits **0**, the managed **object is destroyed** (destructor + deallocation of the object).
- **Weak count**: number of `weak_ptr`s (plus one implicit reference held while any strong owner exists). When *both* strong and weak counts reach 0, the **control block itself** is freed.

Why two counts? A `weak_ptr` must be able to check "is the object still alive?" *after* the object is gone but *before* the control block is freed. So the object dies at strong==0, but the control block lingers until weak==0.

```text
strong==0  → destroy managed OBJECT
weak==0 (and strong==0) → free CONTROL BLOCK
```

Copying a `shared_ptr` is an **atomic increment**; destroying is an **atomic decrement** (thread-safe count — see §4.10). This makes copies cheap but not free.

### 4.5 `make_unique` / `make_shared`

Prefer these factory functions:

- `std::make_unique<T>(args...)` (C++14): constructs `T` and wraps it. **Exception-safe** — avoids the classic leak of `f(unique_ptr<T>(new T), g())` where evaluation order could leak.
- `std::make_shared<T>(args...)`: allocates the **object and control block in ONE allocation** (fewer `new`s, better locality) and is exception-safe.

Caveat for `make_shared`: because object + control block share one allocation, the object's memory is only released when the **control block** is freed (weak==0). So if you keep long-lived `weak_ptr`s to a huge object, its bytes linger. In that rare case, use `shared_ptr<T>(new T)` (two allocations) so the object frees at strong==0.

### 4.6 `weak_ptr` — breaking cycles

`std::weak_ptr<T>` observes an object owned by `shared_ptr`s **without** contributing to the strong count. It cannot be dereferenced directly; you call `lock()` to get a `shared_ptr` (which is `nullptr` if the object is gone) or `expired()` to test.

```cpp
std::shared_ptr<int> s = std::make_shared<int>(5);
std::weak_ptr<int>   w = s;          // does NOT keep the int alive
if (auto sp = w.lock()) {            // try to promote to shared_ptr
    std::cout << *sp;                // safe: object alive
}                                    // sp released
s.reset();                           // strong count → 0, int destroyed
std::cout << w.expired();            // true
```

Uses: caches, observer/back-pointers (child→parent), and breaking ownership **cycles**.

### 4.7 The cyclic reference problem

If two objects hold `shared_ptr`s to each other, their strong counts never reach zero — a **leak** even with smart pointers (reference counting cannot reclaim cycles).

```cpp
struct Node {
    std::shared_ptr<Node> next;   // A→B and B→A keeps both counts ≥ 1 forever
};
```

**Fix:** make one direction a `weak_ptr` (typically the "back" pointer): child holds a `weak_ptr` to parent; parent holds `shared_ptr` to child. Now destroying the parent's owner drops the child, breaking the cycle.

### 4.8 `enable_shared_from_this`

Sometimes a member function needs a `shared_ptr` to `this` (e.g., to register itself in a callback that shares ownership). You **cannot** write `shared_ptr<T>(this)` — that creates a *second, independent* control block → double delete. Instead derive from `std::enable_shared_from_this<T>` and call `shared_from_this()`, which returns a `shared_ptr` sharing the **existing** control block.

```cpp
struct Widget : std::enable_shared_from_this<Widget> {
    std::shared_ptr<Widget> self() { return shared_from_this(); }
};
auto w = std::make_shared<Widget>();
auto s = w->self();     // shares w's control block (use_count == 2)
```

Precondition: the object must already be owned by a `shared_ptr` before calling `shared_from_this()` (else it throws `std::bad_weak_ptr` in C++17+).

### 4.9 Custom deleters

Both `unique_ptr` and `shared_ptr` accept a **custom deleter** to release non-`new` resources (files, sockets, C API handles):

```cpp
std::unique_ptr<FILE, decltype(&std::fclose)> fp(std::fopen("x","r"), &std::fclose);
auto sp = std::shared_ptr<FILE>(std::fopen("x","r"), &std::fclose);
```

- For `unique_ptr`, the deleter is **part of the type** (`unique_ptr<T, Deleter>`) and may add size (a function-pointer deleter makes it 2 pointers; a stateless lambda/functor stays 1 pointer via EBO).
- For `shared_ptr`, the deleter is stored in the **control block**, so the `shared_ptr` type is unchanged (`shared_ptr<T>`) — type erasure. This is why `shared_ptr<T>` works with any deleter without appearing in the type.

### 4.10 Thread safety guarantees

- The **reference count is atomic**: copying/destroying `shared_ptr`s that refer to the same object from different threads is safe. So multiple threads may each hold their own `shared_ptr` to the same object and copy/destroy freely.
- **The managed object is NOT automatically protected.** Two threads writing the pointed-to object still need synchronization (a mutex/atomic on the data itself).
- **A single `shared_ptr` instance is not thread-safe to mutate from multiple threads** (e.g., `reset()` on the same `shared_ptr` object concurrently). Use `std::atomic<shared_ptr>` (C++20) or the free `std::atomic_*` overloads for that.

Interview soundbite: *"The count is atomic; the object isn't. Copying the pointer across threads is fine; mutating the pointee (or the same shared_ptr object) needs your own synchronization."*

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 `unique_ptr` layout and move

```text
   auto p = make_unique<Widget>();     auto q = std::move(p);

   BEFORE                              AFTER
   p ──► [ Widget on heap ]            p ──► nullptr
   q     (empty)                       q ──► [ Widget on heap ]
                                       (ownership transferred; no copy of Widget)
```

### 5.2 `shared_ptr` and the control block

```text
   auto a = make_shared<Widget>();
   auto b = a;   // copy → strong count 2

   a ─┐                       ┌───────────────────────────┐
      ├──────────────────────►│ CONTROL BLOCK             │
   b ─┘                       │   strong = 2              │
      │                       │   weak   = 0              │
      │  (both point to obj)  │   deleter/allocator       │
      └───────────────────────┤───────────────────────────┤
                              │ Widget (managed object)   │  ◄─ with make_shared,
                              └───────────────────────────┘     object lives INSIDE
                                                                 the same allocation
```

### 5.3 Strong vs weak counts over time

```text
   shared_ptr s = make_shared<T>();   strong=1 weak=0
   weak_ptr   w = s;                  strong=1 weak=1
   shared_ptr s2 = s;                 strong=2 weak=1
   s2.reset();                        strong=1 weak=1
   s.reset();                         strong=0 → OBJECT DESTROYED; weak=1 (block alive)
   w.lock();                          returns nullptr (expired)
   w.reset();                         weak=0 → CONTROL BLOCK FREED
```

### 5.4 The cycle leak and the `weak_ptr` fix

```text
   LEAK (both shared_ptr):                 FIX (back-edge is weak):

   ┌─────┐  next(shared) ┌─────┐           ┌─────┐  next(shared) ┌─────┐
   │  A  │──────────────►│  B  │           │  A  │──────────────►│  B  │
   │     │◄──────────────│     │           │     │◄╌╌╌╌╌╌╌╌╌╌╌╌╌╌│     │
   └─────┘  prev(shared) └─────┘           └─────┘  prev(WEAK)   └─────┘
   strong(A)=1, strong(B)=1 forever        dropping owners frees both:
   → neither hits 0 → LEAK                  weak edge doesn't hold B alive
```

---

## 6. Syntax Reference

```cpp
#include <memory>

// ---- unique_ptr ----
std::unique_ptr<T> u = std::make_unique<T>(args);   // preferred
std::unique_ptr<T[]> arr = std::make_unique<T[]>(n);
T* raw = u.get();          // observe (non-owning)
u.reset();                 // delete + become empty
u.reset(new T);            // delete old, adopt new (avoid raw new though)
T* r = u.release();        // give up ownership (you must delete r)
auto v = std::move(u);     // transfer ownership
if (u) { /* non-empty */ }

// custom deleter (part of the type):
std::unique_ptr<FILE, int(*)(FILE*)> fp(std::fopen("f","r"), &std::fclose);

// ---- shared_ptr ----
std::shared_ptr<T> s = std::make_shared<T>(args);   // one allocation
std::shared_ptr<T> s2 = s;         // copy → ++strong (atomic)
long n = s.use_count();            // strong count
s.reset();                         // --strong; destroy object if it hits 0
auto sd = std::shared_ptr<T>(new T, [](T* p){ delete p; });  // custom deleter in ctrl block

// ---- weak_ptr ----
std::weak_ptr<T> w = s;            // observe, no ownership
if (auto sp = w.lock()) { /* alive */ }   // promote or nullptr
bool dead = w.expired();

// ---- shared_from_this ----
struct W : std::enable_shared_from_this<W> {
    std::shared_ptr<W> self() { return shared_from_this(); }
};
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `unique_ptr` ownership transfer

```cpp
// unique_basic.cpp
#include <iostream>
#include <memory>

struct Res {
    int id;
    explicit Res(int i) : id(i) { std::cout << "make " << id << '\n'; }
    ~Res() { std::cout << "drop " << id << '\n'; }
};

std::unique_ptr<Res> factory(int i) { return std::make_unique<Res>(i); }

int main() {
    auto a = factory(1);
    std::cout << "a->id = " << a->id << '\n';
    auto b = std::move(a);                     // transfer ownership
    std::cout << "a is " << (a ? "set" : "null") << '\n';
    std::cout << "b->id = " << b->id << '\n';
}                                              // b drops Res(1) here
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic unique_basic.cpp -o unique_basic && ./unique_basic
```

Expected output:

```text
make 1
a->id = 1
a is null
b->id = 1
drop 1
```

### Example 2 — `shared_ptr` reference counting

```cpp
// shared_count.cpp
#include <iostream>
#include <memory>

int main() {
    auto a = std::make_shared<int>(99);
    std::cout << "count = " << a.use_count() << '\n';   // 1
    {
        auto b = a;                                     // copy
        std::cout << "count = " << a.use_count() << '\n'; // 2
        std::cout << "*b = " << *b << '\n';
    }                                                   // b gone
    std::cout << "count = " << a.use_count() << '\n';   // 1
}                                                       // a gone → int freed
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic shared_count.cpp -o shared_count && ./shared_count
```

Expected output:

```text
count = 1
count = 2
*b = 99
count = 1
```

### Example 3 — `weak_ptr` and expiration

```cpp
// weak_basic.cpp
#include <iostream>
#include <memory>

int main() {
    std::weak_ptr<int> w;
    {
        auto s = std::make_shared<int>(7);
        w = s;                                  // observe, no ownership
        std::cout << "expired? " << w.expired() << '\n';   // 0 (false)
        if (auto sp = w.lock()) std::cout << "locked: " << *sp << '\n';
    }                                           // s gone → int destroyed
    std::cout << "expired? " << w.expired() << '\n';       // 1 (true)
    std::cout << "lock is " << (w.lock() ? "set" : "null") << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic weak_basic.cpp -o weak_basic && ./weak_basic
```

Expected output:

```text
expired? 0
locked: 7
expired? 1
lock is null
```

### Example 4 — Cycle leak, then fixed with `weak_ptr`

```cpp
// cycle.cpp
#include <iostream>
#include <memory>

struct Node {
    int id;
    std::shared_ptr<Node> next;
    std::weak_ptr<Node>   prev;   // weak back-edge breaks the cycle
    explicit Node(int i) : id(i) { std::cout << "make " << id << '\n'; }
    ~Node() { std::cout << "drop " << id << '\n'; }
};

int main() {
    auto a = std::make_shared<Node>(1);
    auto b = std::make_shared<Node>(2);
    a->next = b;          // a owns b
    b->prev = a;          // b observes a (weak) — no ownership cycle
    std::cout << "a use_count = " << a.use_count() << '\n';   // 1 (b->prev is weak)
    std::cout << "b use_count = " << b.use_count() << '\n';   // 2 (a->next + b)
}                          // both destroyed cleanly
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic cycle.cpp -o cycle && ./cycle
```

Expected output:

```text
make 1
make 2
a use_count = 1
b use_count = 2
drop 1
drop 2
```

> If `prev` were a `shared_ptr`, you would **not** see `drop 1`/`drop 2` — a leak. Try it to see the difference.

### Example 5 — Custom deleter for a C resource

```cpp
// custom_deleter.cpp
#include <iostream>
#include <memory>
#include <cstdio>

int main() {
    // unique_ptr owning a FILE*, closed via fclose automatically:
    std::unique_ptr<std::FILE, int(*)(std::FILE*)>
        fp(std::fopen("cd_demo.txt", "w"), &std::fclose);

    if (!fp) { std::cout << "open failed\n"; return 1; }
    std::fputs("hello via custom deleter\n", fp.get());
    std::cout << "wrote file; fclose runs at scope end\n";
}   // fclose(fp) called automatically
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic custom_deleter.cpp -o custom_deleter && ./custom_deleter
```

Expected output:

```text
wrote file; fclose runs at scope end
```

### Example 6 — `enable_shared_from_this`

```cpp
// sft.cpp
#include <iostream>
#include <memory>

struct Widget : std::enable_shared_from_this<Widget> {
    std::shared_ptr<Widget> self() { return shared_from_this(); }
};

int main() {
    auto w = std::make_shared<Widget>();
    std::cout << "count = " << w.use_count() << '\n';   // 1
    auto s = w->self();                                 // shares SAME control block
    std::cout << "count = " << w.use_count() << '\n';   // 2
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic sft.cpp -o sft && ./sft
```

Expected output:

```text
count = 1
count = 2
```

---

## 8. From-Scratch Implementations

These are the deliverables the Week-3 mock interview asks for: a working `unique_ptr` and a **reference-counted** `shared_ptr` with a `weak_ptr`. Each is followed by a step-by-step explanation.

### 8.1 A minimal `UniquePtr`

```cpp
// my_unique_ptr.cpp — a teaching implementation of unique_ptr (single-object)
#include <iostream>
#include <utility>   // std::exchange, std::move

template <class T>
class UniquePtr {
    T* ptr_ = nullptr;
public:
    UniquePtr() noexcept = default;
    explicit UniquePtr(T* p) noexcept : ptr_(p) {}

    // Move-only: delete copy operations
    UniquePtr(const UniquePtr&)            = delete;
    UniquePtr& operator=(const UniquePtr&) = delete;

    // Move constructor: steal the pointer, leave source empty
    UniquePtr(UniquePtr&& other) noexcept
        : ptr_(std::exchange(other.ptr_, nullptr)) {}

    // Move assignment: release current, steal source's
    UniquePtr& operator=(UniquePtr&& other) noexcept {
        if (this != &other) {
            delete ptr_;                              // free what we currently own
            ptr_ = std::exchange(other.ptr_, nullptr);
        }
        return *this;
    }

    ~UniquePtr() { delete ptr_; }                     // RAII cleanup

    T&   operator*()  const noexcept { return *ptr_; }
    T*   operator->() const noexcept { return ptr_; }
    T*   get()        const noexcept { return ptr_; }
    explicit operator bool() const noexcept { return ptr_ != nullptr; }

    T* release() noexcept { return std::exchange(ptr_, nullptr); }   // give up ownership
    void reset(T* p = nullptr) noexcept {                            // adopt new, free old
        T* old = std::exchange(ptr_, p);
        delete old;
    }
};

template <class T, class... Args>
UniquePtr<T> makeUnique(Args&&... args) {
    return UniquePtr<T>(new T(std::forward<Args>(args)...));
}

// ---- demo ----
struct Res {
    int id;
    explicit Res(int i) : id(i) { std::cout << "make " << id << '\n'; }
    ~Res() { std::cout << "drop " << id << '\n'; }
};

int main() {
    auto a = makeUnique<Res>(1);
    std::cout << "a->id = " << a->id << '\n';
    auto b = std::move(a);                    // transfer
    std::cout << "a is " << (a ? "set" : "null") << '\n';
    b.reset();                                // drop early
    std::cout << "after reset, b is " << (b ? "set" : "null") << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic my_unique_ptr.cpp -o my_unique_ptr && ./my_unique_ptr
```

Expected output:

```text
make 1
a->id = 1
a is null
drop 1
after reset, b is null
```

**Step-by-step of the design:**
1. **Single data member** `T* ptr_` — so `sizeof(UniquePtr<T>) == sizeof(T*)`, matching the real thing's zero overhead.
2. **Copy deleted** — two owners would both `delete` → double free. This is what makes it *unique*.
3. **Move constructor** uses `std::exchange` to take the source's pointer and null it, so the moved-from object destructs harmlessly (`delete nullptr`).
4. **Move assignment** first frees the current object, then steals — with a self-assignment guard.
5. **Destructor** simply `delete ptr_` (safe on null) — the RAII guarantee.
6. `release()` hands the raw pointer out and forgets it (caller now owns). `reset()` swaps in a new pointer and deletes the old — note we delete *after* swapping so it's exception-neutral and self-reset-safe.
7. `makeUnique` centralizes the single `new`, forwarding constructor arguments.

### 8.2 A ref-counted `SharedPtr` + `WeakPtr`

```cpp
// my_shared_ptr.cpp — teaching implementation of shared_ptr/weak_ptr with a control block
#include <iostream>
#include <atomic>
#include <utility>

// The control block: shared bookkeeping for one managed object.
struct ControlBlock {
    std::atomic<long> strong{1};   // number of SharedPtr owners
    std::atomic<long> weak{0};     // number of WeakPtr observers
    virtual void destroyObject() noexcept = 0;   // destroy the managed object
    virtual ~ControlBlock() = default;           // free the control block
};

// A control block that also owns a separately-new'd object of type T.
template <class T>
struct PtrControlBlock : ControlBlock {
    T* obj;
    explicit PtrControlBlock(T* p) : obj(p) {}
    void destroyObject() noexcept override { delete obj; obj = nullptr; }
};

template <class T> class WeakPtr;   // forward declaration

template <class T>
class SharedPtr {
    T*            ptr_ = nullptr;    // pointer to the managed object
    ControlBlock* ctrl_ = nullptr;   // pointer to shared bookkeeping
    friend class WeakPtr<T>;

    void releaseStrong() noexcept {
        if (!ctrl_) return;
        if (ctrl_->strong.fetch_sub(1) == 1) {   // was 1 → now 0: destroy object
            ctrl_->destroyObject();
            // if no weak refs remain, free the control block too
            if (ctrl_->weak.load() == 0) delete ctrl_;
        }
        ptr_ = nullptr; ctrl_ = nullptr;
    }
public:
    SharedPtr() noexcept = default;

    explicit SharedPtr(T* p)
        : ptr_(p), ctrl_(new PtrControlBlock<T>(p)) {}

    // Copy: share the object, bump strong count atomically
    SharedPtr(const SharedPtr& o) noexcept : ptr_(o.ptr_), ctrl_(o.ctrl_) {
        if (ctrl_) ctrl_->strong.fetch_add(1);
    }
    SharedPtr& operator=(const SharedPtr& o) noexcept {
        if (this != &o) {
            releaseStrong();
            ptr_ = o.ptr_; ctrl_ = o.ctrl_;
            if (ctrl_) ctrl_->strong.fetch_add(1);
        }
        return *this;
    }
    // Move: steal, no count change
    SharedPtr(SharedPtr&& o) noexcept
        : ptr_(std::exchange(o.ptr_, nullptr)),
          ctrl_(std::exchange(o.ctrl_, nullptr)) {}
    SharedPtr& operator=(SharedPtr&& o) noexcept {
        if (this != &o) {
            releaseStrong();
            ptr_  = std::exchange(o.ptr_, nullptr);
            ctrl_ = std::exchange(o.ctrl_, nullptr);
        }
        return *this;
    }
    ~SharedPtr() { releaseStrong(); }

    // Construct from a WeakPtr promotion (defined after WeakPtr):
    SharedPtr(const WeakPtr<T>& w);

    T&   operator*()  const noexcept { return *ptr_; }
    T*   operator->() const noexcept { return ptr_; }
    T*   get()        const noexcept { return ptr_; }
    long use_count()  const noexcept { return ctrl_ ? ctrl_->strong.load() : 0; }
    explicit operator bool() const noexcept { return ptr_ != nullptr; }
    void reset() noexcept { releaseStrong(); }
};

template <class T>
class WeakPtr {
    T*            ptr_  = nullptr;
    ControlBlock* ctrl_ = nullptr;
    friend class SharedPtr<T>;

    void releaseWeak() noexcept {
        if (!ctrl_) return;
        if (ctrl_->weak.fetch_sub(1) == 1 && ctrl_->strong.load() == 0)
            delete ctrl_;                 // last weak + no strong → free block
        ptr_ = nullptr; ctrl_ = nullptr;
    }
public:
    WeakPtr() noexcept = default;

    WeakPtr(const SharedPtr<T>& s) noexcept : ptr_(s.ptr_), ctrl_(s.ctrl_) {
        if (ctrl_) ctrl_->weak.fetch_add(1);
    }
    WeakPtr(const WeakPtr& o) noexcept : ptr_(o.ptr_), ctrl_(o.ctrl_) {
        if (ctrl_) ctrl_->weak.fetch_add(1);
    }
    WeakPtr& operator=(const WeakPtr& o) noexcept {
        if (this != &o) {
            releaseWeak();
            ptr_ = o.ptr_; ctrl_ = o.ctrl_;
            if (ctrl_) ctrl_->weak.fetch_add(1);
        }
        return *this;
    }
    ~WeakPtr() { releaseWeak(); }

    bool expired() const noexcept { return !ctrl_ || ctrl_->strong.load() == 0; }

    // Promote to SharedPtr: succeeds only if an owner still exists.
    SharedPtr<T> lock() const noexcept {
        SharedPtr<T> s;
        if (ctrl_) {
            long cur = ctrl_->strong.load();
            while (cur != 0 &&
                   !ctrl_->strong.compare_exchange_weak(cur, cur + 1)) { }
            if (cur != 0) { s.ptr_ = ptr_; s.ctrl_ = ctrl_; }  // acquired a strong ref
        }
        return s;
    }
};

template <class T>
SharedPtr<T>::SharedPtr(const WeakPtr<T>& w) : ptr_(nullptr), ctrl_(nullptr) {
    *this = w.lock();
}

template <class T, class... Args>
SharedPtr<T> makeShared(Args&&... args) {
    return SharedPtr<T>(new T(std::forward<Args>(args)...));
}

// ---- demo ----
struct Res {
    int id;
    explicit Res(int i) : id(i) { std::cout << "make " << id << '\n'; }
    ~Res() { std::cout << "drop " << id << '\n'; }
};

int main() {
    WeakPtr<Res> w;
    {
        auto a = makeShared<Res>(1);
        std::cout << "count = " << a.use_count() << '\n';   // 1
        auto b = a;                                         // copy
        std::cout << "count = " << a.use_count() << '\n';   // 2
        w = a;                                              // weak observe
        std::cout << "expired? " << w.expired() << '\n';    // 0
        if (auto s = w.lock())
            std::cout << "locked id = " << s->id
                      << " count = " << s.use_count() << '\n'; // 3 while locked
    }                                                       // a,b gone → Res dropped
    std::cout << "expired? " << w.expired() << '\n';        // 1
    std::cout << "lock is " << (w.lock() ? "set" : "null") << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic my_shared_ptr.cpp -o my_shared_ptr && ./my_shared_ptr
```

Expected output:

```text
make 1
count = 1
count = 2
expired? 0
locked id = 1 count = 3
drop 1
expired? 1
lock is null
```

**Step-by-step of the design:**
1. **Control block** holds two **atomic** counts. `strong` starts at 1 when the first `SharedPtr` is created; `weak` starts at 0.
2. A `SharedPtr` stores **two pointers** (object + control block) — exactly like the real one.
3. **Copy** bumps `strong` atomically; **move** transfers without touching counts (net ownership unchanged).
4. **`releaseStrong`**: atomic `fetch_sub`. If the previous value was 1 (so it's now 0), destroy the **object**; then if `weak == 0`, free the **control block**. This is the two-count lifetime rule from §4.4.
5. **`WeakPtr`** bumps/decrements `weak`. When the last weak goes away *and* no strong remains, it frees the control block — covering the case where the object died first but weaks outlived it.
6. **`lock()`** must be race-free: it uses a **CAS loop** (`compare_exchange_weak`) to increment `strong` **only if it's not already 0**. If the object already died (`strong==0`), it returns an empty `SharedPtr`. This mirrors the real `weak_ptr::lock()` semantics.
7. **`makeShared`** here still does two allocations (object + block) for clarity; the real `std::make_shared` fuses them into one (an exercise below explores that).

> This implementation is for **learning**: it omits custom deleters, aliasing constructors, arrays, and `enable_shared_from_this`, and its memory-ordering is conservative. It correctly demonstrates the control block, strong/weak counting, cycle-safe `weak_ptr`, and thread-safe count updates — which is exactly what interviewers ask you to reproduce.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/14/17/20) |
|--------|-------------------|--------------------------|
| Exclusive ownership | `std::auto_ptr` (**broken**: copies transfer ownership) | `std::unique_ptr` (move-only, safe) |
| Shared ownership | Boost `shared_ptr` (non-standard) | `std::shared_ptr` (standard, C++11) |
| Weak references | Boost `weak_ptr` | `std::weak_ptr` (C++11) |
| Factory | manual `new` | `make_shared` (C++11), `make_unique` (C++14) |
| Atomic on `shared_ptr` | free `std::atomic_*` overloads | `std::atomic<std::shared_ptr<T>>` (C++20) |
| Array `unique_ptr` | N/A | `unique_ptr<T[]>`, `make_unique<T[]>` |
| `auto_ptr` status | in use | **removed** in C++17 |

`std::auto_ptr` is a classic interview trap: its copy *moves* ownership, which breaks value semantics and containers. It's dead — use `unique_ptr`.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Exclusive owning ptr | `unique_ptr` | manual | (all refs GC'd) | `Box<T>` | (GC) |
| Shared owning ptr | `shared_ptr` (ref count) | manual | references (GC) | `Rc<T>`/`Arc<T>` | all objects (refcount) |
| Non-owning/weak | `weak_ptr` | raw ptr | `WeakReference` | `Weak<T>` | `weakref` |
| Reclaim mechanism | deterministic (RAII) | manual | tracing GC | ownership + `Drop` | refcount + cycle GC |
| Cycles | leak unless `weak_ptr` | leak | collected by GC | leak with `Rc` unless `Weak` | collected by cycle GC |
| Thread-safe count | `shared_ptr` (atomic) | N/A | GC handles | `Arc` (atomic) vs `Rc` (non-atomic) | GIL/atomic |
| Overhead | pay-for-use | none | GC pauses | `Rc`=1 word, `Arc`=atomic | per-object refcount |

**Big picture:** C++ `shared_ptr` ≈ Rust `Arc` (atomic ref count), `unique_ptr` ≈ Rust `Box`, `weak_ptr` ≈ Rust `Weak` / Java `WeakReference`. GC languages avoid manual reclamation but pay with pauses and less determinism; C++/Rust reclaim deterministically but you must break cycles yourself with weak references.

---

## 11. Compiler Behavior & Memory Implications

- **`sizeof`:** `unique_ptr<T>` with a stateless (default) deleter is 1 pointer. With a function-pointer deleter it's 2 pointers. `shared_ptr<T>` and `weak_ptr<T>` are **2 pointers each** (object + control block).
- **`make_shared` fuses allocations:** object + control block in one block → 1 allocation instead of 2, better cache locality. Downside: object memory persists until `weak==0`.
- **Atomic counts:** ref-count updates compile to atomic RMW instructions (`lock xadd` on x86). This is why copying a `shared_ptr` is measurably costlier than copying a `unique_ptr` (a plain pointer move).
- **Control block is polymorphic/type-erased** for the deleter, so `shared_ptr<T>` type is stable regardless of deleter. `unique_ptr` bakes the deleter into the type.
- **EBO** keeps stateless deleters/allocators free of size cost.
- Destruction of the managed object runs **its** destructor; for `make_shared` the storage is reused/freed with the block.

---

## 12. Performance Considerations

- **Prefer `unique_ptr`** — it's as cheap as a raw pointer and expresses ownership. Reach for `shared_ptr` only when ownership is genuinely shared.
- **Copying `shared_ptr` is not free** — each copy/destroy is an atomic increment/decrement, which can contend across cores. In hot loops, pass by `const shared_ptr&` or by raw `T*`/`T&` (observer) instead of copying.
- **`make_shared`** saves an allocation and improves locality vs `shared_ptr<T>(new T)`.
- **Avoid unnecessary `shared_ptr` parameters.** A function that only *uses* an object should take `T*`/`T&`/`const T&`, not `shared_ptr<T>` — copying the shared_ptr just to read the object wastes atomics.
- **`weak_ptr::lock()`** is a bit more expensive (atomic CAS) than a plain deref; cache the result if you use it repeatedly.
- **False sharing/contention** on a hot `shared_ptr`'s count can hurt scalability; sometimes an immutable object passed by raw pointer is better.

Guideline table (Herb Sutter / Core Guidelines flavor):

| Situation | Use |
|-----------|-----|
| Sole owner, most cases | `unique_ptr` |
| Genuinely shared lifetime | `shared_ptr` |
| Observe without owning / break cycle | `weak_ptr` (or raw `T*`) |
| Function just uses the object | `T*` / `T&` / `const T&` |
| Function takes ownership | `unique_ptr<T>` by value |

---

## 13. Common Mistakes

- **Two `shared_ptr`s from one raw pointer:** `shared_ptr<T> a(p); shared_ptr<T> b(p);` → two control blocks → **double delete**. Fix: copy `a`, or use `make_shared`.
- **`shared_ptr<T>(this)`** inside a member → separate control block → double delete. Fix: `enable_shared_from_this` + `shared_from_this()`.
- **Cyclic `shared_ptr`s** → leak. Fix: make back-edges `weak_ptr`.
- **Using `.get()` to build another owner** (`delete p.get()` or a new `shared_ptr`) → double free.
- **`release()` then forgetting to delete** → leak. `release()` transfers responsibility to *you*.
- **Overusing `shared_ptr`** where `unique_ptr`/raw observer suffices → atomic overhead and unclear ownership.
- **Passing `shared_ptr` by value** to functions that only read → needless ref-count churn.
- **Calling `shared_from_this()` before a `shared_ptr` owns the object** → `bad_weak_ptr`/UB.
- **Assuming the pointee is thread-safe** because the count is atomic — it isn't.
- **Custom deleter that doesn't match how the resource was acquired** (e.g., `delete` on `malloc`'d memory).
- **`make_shared` with a huge object + long-lived `weak_ptr`** keeps the big buffer alive until weak==0; use two-allocation form if that matters.

---

## 14. Best Practices & Coding Standards

- **Default to `unique_ptr`; upgrade to `shared_ptr` only when sharing is real.** (Core Guidelines **R.20/R.21/R.23/R.24**.)
- **Always create via `make_unique`/`make_shared`** — exception-safe, fewer allocations, no raw `new` in your code (**R.22/R.23**).
- **Express intent in signatures:** by-value `unique_ptr` = "sink/take ownership"; `shared_ptr` = "share"; `T*`/`T&` = "just use, no ownership" (**F.7**).
- **Break cycles with `weak_ptr`** for back/parent pointers and caches.
- **Use `enable_shared_from_this`** when a method must produce a `shared_ptr` to itself.
- **Don't pass smart pointers where a reference/raw observer works** — reduces coupling and overhead.
- **Custom deleters** for non-`new` resources (files/handles); or better, wrap in a dedicated RAII type (Ch 19).
- Run **`-fsanitize=address`** and leak checks in CI to catch misuse.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (this is a top-tier topic):**

- *"Difference between `unique_ptr`, `shared_ptr`, `weak_ptr`?"* — Ownership model, copyability, overhead, when to use.
- *"How does `shared_ptr` work internally?"* — Two pointers + control block; strong/weak counts; atomic updates; object dies at strong==0, block at weak==0.
- *"Implement `shared_ptr` with a thread-safe ref count."* — The §8.2 sketch: control block, atomic counts, copy/move, `weak_ptr::lock()` CAS. **Practice writing this by hand.**
- *"Why does a reference cycle leak, and how do you fix it?"* — Counts never hit 0; use `weak_ptr`.
- *"Why `make_shared` over `new`?"* — One allocation, exception safety, locality (+ the weak-keeps-memory caveat).
- *"What's `enable_shared_from_this` for?"* — Safe `shared_ptr` to `this` sharing the existing control block.
- *"Is `shared_ptr` thread-safe?"* — Count is; object isn't; a single instance mutated concurrently isn't.
- *"Difference between `auto_ptr` and `unique_ptr`?"* — `auto_ptr` copy = move (broken), removed in C++17.

**Real industry usage:**
- **Everywhere in modern C++:** ownership graphs in engines, servers, tools.
- **Observer/back-pointers and caches** use `weak_ptr` to avoid dangling and cycles.
- **`unique_ptr`** for pImpl idiom, factory returns, resource handles.
- **Careful `shared_ptr` discipline** in concurrent systems (atomic count overhead, contention) — HFT/low-latency shops often minimize `shared_ptr` on hot paths.

---

## 16. FAQs

**Q: When should I use `shared_ptr` vs `unique_ptr`?**
A: Default to `unique_ptr` (single, clear owner, zero overhead). Use `shared_ptr` only when multiple parts genuinely share and independently extend the lifetime.

**Q: What exactly is in the control block?**
A: The strong count, the weak count, the deleter and allocator (type-erased), and — for `make_shared` — the storage for the managed object itself.

**Q: When is the object destroyed vs when is the control block freed?**
A: The **object** is destroyed when the **strong** count reaches 0. The **control block** is freed when **both** strong and weak counts reach 0.

**Q: Why does `make_shared` do one allocation?**
A: It allocates the object and control block together in a single block, saving an allocation and improving cache locality. The trade-off: the object's memory persists until the last `weak_ptr` is gone.

**Q: Why can't I do `shared_ptr<T> p(this)` in a method?**
A: It creates a *new* control block unaware of the existing owners → the object gets deleted twice. Use `enable_shared_from_this` + `shared_from_this()`.

**Q: Does `shared_ptr` prevent all leaks?**
A: No — **cycles** of `shared_ptr` leak because counts never reach 0. Break them with `weak_ptr`.

**Q: Is copying a `shared_ptr` across threads safe?**
A: Yes; the count is atomic. But the pointed-to object needs its own synchronization, and mutating the *same* `shared_ptr` object from multiple threads needs `atomic<shared_ptr>`.

**Q: What's the overhead of `unique_ptr`?**
A: With the default deleter, none — it's the size of a raw pointer and compiles to the same code.

**Q: Can `weak_ptr` be dereferenced?**
A: Not directly. Call `lock()` to get a `shared_ptr` (null if expired) or check `expired()`.

**Q: `unique_ptr` vs `auto_ptr`?**
A: `auto_ptr` (removed in C++17) copies by transferring ownership — broken for containers/values. `unique_ptr` is move-only and correct.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `unique_ptr` is: A)copyable B)move-only C)ref-counted D)an observer
2. `shared_ptr`'s object is destroyed when strong count: A)>0 B)==1 C)==0 D)==weak
3. The control block holds: A)only the object B)strong+weak counts (+deleter) C)the stack D)vtable
4. `weak_ptr` contributes to: A)strong count B)weak count C)both D)neither directly (only weak)
5. To use a `weak_ptr` you must: A)deref it B)`lock()` it C)`delete` it D)`release()` it
6. A cycle of `shared_ptr`s causes: A)crash B)leak C)double free D)nothing
7. Fix a cycle by making one edge: A)raw and delete it B)`weak_ptr` C)`unique_ptr` D)`const`
8. `make_shared` vs `new`+`shared_ptr` saves: A)nothing B)one allocation C)the deleter D)the count
9. `shared_from_this` requires the object be owned by: A)a `unique_ptr` B)a `shared_ptr` first C)raw ptr D)nothing
10. `sizeof(unique_ptr<T>)` with default deleter equals: A)2 ptrs B)1 ptr C)control block D)0
11. `sizeof(shared_ptr<T>)` is typically: A)1 ptr B)2 ptrs C)3 ptrs D)the object
12. The ref count of `shared_ptr` is: A)non-atomic B)atomic C)mutex-based always D)thread-local
13. `shared_ptr` guarantees thread safety for: A)the object B)the count C)both D)neither
14. `auto_ptr` was removed because: A)too fast B)copy transfers ownership (broken) C)no header D)it's atomic
15. `release()` on `unique_ptr`: A)deletes the object B)returns raw ptr and gives up ownership C)copies D)resets to new
16. Passing `shared_ptr` by value to a read-only function: A)is ideal B)adds atomic churn C)is required D)prevents leaks
17. `weak_ptr::expired()` returns true when: A)weak==0 B)strong==0 C)object moved D)block freed
18. A custom deleter on `shared_ptr` is stored in: A)the type B)the control block C)the object D)the stack
19. `unique_ptr<T[]>` uses: A)`delete` B)`delete[]` C)`free` D)nothing
20. Best pointer for a parent back-reference from a child: A)`shared_ptr` B)`weak_ptr` C)`unique_ptr` D)new raw

### 17.2 Output Prediction (10)

1.
```cpp
#include <memory>
#include <iostream>
int main(){ auto a=std::make_shared<int>(1); auto b=a; std::cout<<a.use_count(); }
```
2.
```cpp
#include <memory>
#include <iostream>
int main(){ auto a=std::make_unique<int>(5); auto b=std::move(a); std::cout<<(a?1:0)<<*b; }
```
3.
```cpp
#include <memory>
#include <iostream>
int main(){ std::weak_ptr<int> w; { auto s=std::make_shared<int>(9); w=s; } std::cout<<w.expired(); }
```
4.
```cpp
#include <memory>
#include <iostream>
struct A{~A(){std::cout<<"D";}};
int main(){ auto a=std::make_shared<A>(); { auto b=a; } std::cout<<"E"; }
```
5.
```cpp
#include <memory>
#include <iostream>
int main(){ auto a=std::make_shared<int>(3); std::weak_ptr<int> w=a; std::cout<<a.use_count()<<w.use_count(); }
```
6.
```cpp
#include <memory>
#include <iostream>
int main(){ auto a=std::make_shared<int>(0); a.reset(); std::cout<<(a?1:0)<<a.use_count(); }
```
7.
```cpp
#include <memory>
#include <iostream>
struct N{ std::shared_ptr<N> next; ~N(){std::cout<<"D";} };
int main(){ auto a=std::make_shared<N>(); auto b=std::make_shared<N>(); a->next=b; b->next=a; std::cout<<"E"; }
```
8.
```cpp
#include <memory>
#include <iostream>
int main(){ auto a=std::make_shared<int>(7); if(auto w=std::weak_ptr<int>(a).lock()) std::cout<<*w; }
```
9.
```cpp
#include <memory>
#include <iostream>
int main(){ std::unique_ptr<int> p(new int(4)); int* r=p.release(); std::cout<<*r<<(p?1:0); delete r; }
```
10.
```cpp
#include <memory>
#include <iostream>
struct A{}; 
int main(){ std::shared_ptr<A> a(new A); std::shared_ptr<A> b(a); std::cout<<a.use_count(); }
```

### 17.3 Debugging (10)

1. `A* raw=new A; std::shared_ptr<A> x(raw); std::shared_ptr<A> y(raw);` — bug?
2. In a method: `return std::shared_ptr<Widget>(this);` — bug + fix.
3. Parent and child both hold `shared_ptr` to each other; objects never destroyed. Fix?
4. `auto p=std::make_unique<int>(1); auto q=p;` fails to compile. Why + fix if transfer intended?
5. `std::shared_ptr<int> s; if(*s) ...` crashes. Why?
6. `unique_ptr<FILE> f(fopen(...));` leaks the FILE (only frees memory). Fix?
7. Passing `shared_ptr` by value in a tight loop causes performance regression. Fix?
8. `weak_ptr w=make_shared<int>(1); auto s=w.lock();` — `s` is null unexpectedly. Why?
9. `delete sp.get();` where `sp` is a `shared_ptr`. What happens later?
10. `make_shared<BigBuffer>()` object memory not released though all `shared_ptr`s gone; a `weak_ptr` lingers. Explain.

### 17.4 Coding (10)

1. Convert a function returning `T*` (owning) to return `std::unique_ptr<T>`; update the caller.
2. Show `use_count()` changing across copies and scope exits with prints.
3. Build a `shared_ptr`-based tree where parent→children are `shared_ptr` and child→parent is `weak_ptr`; prove no leak (dtor prints).
4. Use `enable_shared_from_this` to have an object register a `shared_ptr` to itself in a vector.
5. Wrap a C API handle (`fopen`/`fclose`) in both a `unique_ptr` custom deleter and a `shared_ptr` custom deleter.
6. Demonstrate that `unique_ptr` sink parameters express ownership transfer (`void take(unique_ptr<T>)`).
7. Show the difference in observed behavior between `make_shared` (one alloc) and `shared_ptr(new T)` using a per-class `operator new` counter.
8. Implement a simple cache: `map<Key, weak_ptr<Value>>`; on lookup, `lock()` or recreate.
9. Show a data race is *not* prevented by `shared_ptr` (two threads mutating the pointee) — then fix with a mutex. (Describe; keep it deterministic.)
10. Replace a manual `new/delete` ownership chain with smart pointers and run under ASan to show no leaks.

### 17.5 Advanced Coding (5)

1. Extend the §8.1 `UniquePtr` to support a **custom deleter** as a second template parameter with zero overhead for stateless deleters.
2. Extend the §8.2 `SharedPtr` with **`enable_shared_from_this`-like** behavior (store a `weak_ptr` in the object; return `shared_from_this`).
3. Modify §8.2 `makeShared` to allocate the object **inside** the control block (single allocation), constructing with placement `new` and destroying with an explicit destructor call.
4. Add an **aliasing constructor** to your `SharedPtr` (share the control block of one object while pointing at a subobject).
5. Make your `SharedPtr` support **arrays** with a deleter that calls `delete[]`, and index with `operator[]`.

### 17.6 Scenario-Based & Company Questions

1. **(Google/Meta-style)** "Implement `shared_ptr` with a thread-safe reference count and a `weak_ptr` that can `lock()`." *Expected: §8.2 with atomics + CAS in `lock`.*
2. **(Systems-style)** "We have a parent/child graph leaking despite smart pointers. Diagnose and fix." *Expected: cycle; convert back-edges to `weak_ptr`.*
3. **(HFT/low-latency-style)** "Profiling shows `shared_ptr` atomics hot. Reduce overhead." *Expected: use `unique_ptr`/raw observers, pass by const ref, fewer copies, `make_shared`.*
4. **(Library-design-style)** "When would you return `unique_ptr` vs `shared_ptr` from a factory?" *Expected: default `unique_ptr` (caller decides sharing); `shared_ptr` only if the factory retains co-ownership.*
5. **(Follow-ups)** "Why `weak_ptr`? What's `enable_shared_from_this`? Why `make_shared`?" *Expected: cycles/observation; safe self-`shared_ptr`; one allocation + exception safety + caveat.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑D, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `2` — one copy → strong count 2.
2. `05` — `a` is null after move (prints `0`), `*b`==5.
3. `1` — `w` is expired after the shared owner leaves scope.
4. `ED` — inner scope drops count 2→1 (no destruction), `E` prints, then `a` dies at end of `main` → `~A` prints `D`.
5. `11` — `a.use_count()`==1 (only `a` owns; `w` is weak), and `w.use_count()` also reports the strong count, `1`.
6. `00` — after `reset()`, `a` is empty (`0`) and `use_count()`==`0`.
7. `E` only — the `a`⇄`b` cycle keeps both counts ≥1, so `~N` never runs (leak); only `E` prints.
8. `7` — the temporary `shared_ptr a` is still alive during the full expression, so `lock()` succeeds.
9. `40` — `*r`==4; after `release()`, `p` is null so `(p?1:0)` is `0`.
10. `2` — `b(a)` copies the control block → strong count 2.

**Debugging:**
1. Two control blocks from one raw pointer → double delete. Fix: `y = x;` (copy) or `make_shared`.
2. New control block for `this` → double delete. Fix: `enable_shared_from_this` + `shared_from_this()`.
3. Ownership cycle → leak. Fix: child→parent as `weak_ptr`.
4. `unique_ptr` is move-only; copy is deleted. Fix: `auto q = std::move(p);`.
5. `s` is empty (null); dereferencing null → UB/crash. Check `if (s)` first.
6. Default `unique_ptr<FILE>` calls `delete`, not `fclose`. Fix: custom deleter `&fclose` (and correct type).
7. Copying `shared_ptr` per iteration → atomic churn. Fix: pass `const shared_ptr&` or raw `T*`.
8. The temporary `make_shared` result is destroyed at the end of the full expression before `lock()` in some phrasings; here the object has no strong owner kept → expired. Fix: keep a `shared_ptr` alive.
9. `delete sp.get()` frees the object; when `sp` later releases, it deletes again → double free. Never delete `.get()`.
10. `make_shared` fuses object+block; block (hence object storage) freed only at weak==0. The lingering `weak_ptr` keeps the block alive. Use `shared_ptr(new T)` if early object-memory release matters.

**Coding & Advanced (sketches):**
1. Return `std::make_unique<T>(...)`; caller `auto p = f();`.
2. Print `use_count()` before/inside/after a copy scope: 1→2→1.
3. Tree: `vector<shared_ptr<Node>> children; weak_ptr<Node> parent;` — dtors all fire.
4. `registry.push_back(shared_from_this());`.
5. `unique_ptr<FILE,decltype(&fclose)>` and `shared_ptr<FILE>(fopen,&fclose)`.
6. `void take(std::unique_ptr<T> p);` called with `take(std::move(up));`.
7. `make_shared` → 1 `operator new`; `shared_ptr(new T)` → 2.
8. `weak_ptr` cache: `if(auto v=it->second.lock()) return v; else recreate & store weak`.
9. Two threads `++(*sp)` race (UB/torn); fix with `mutex` or `atomic<int>` pointee.
10. Replace chain with `unique_ptr`/`shared_ptr`; ASan reports 0 leaks.
- Advanced 1: `template<class T,class D=std::default_delete<T>>`; store deleter via EBO.
- Advanced 2: object stores `weak_ptr<Self>`; set on creation; `shared_from_this` locks it.
- Advanced 3: control block contains `alignas(T) byte storage[sizeof(T)]`; placement-new object; `destroyObject` calls `~T()`.
- Advanced 4: store separate `ptr_` (subobject) and `ctrl_` (owner's block); count follows owner.
- Advanced 5: deleter does `delete[]`; add `T& operator[](size_t)`.

---

## 18. Memory Tricks

- **"Unique = one owner, no copy, only move."**
- **"Shared = many owners + a control block counting them; object dies at 0."**
- **"Weak = watch, don't own; `lock()` before you look."**
- **"Two counts: strong frees the OBJECT at 0, weak frees the BLOCK at 0."**
- **"Cycle of shared = leak; cut it with a weak."**
- **"`make_shared` = one alloc; `make_unique` = no leak."**
- **"Count is atomic, object is not."**
- **"Never build two smart pointers from one raw pointer."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Smart pointers encode **ownership** in the type system so cleanup is automatic and deterministic. `unique_ptr` models **exclusive** ownership: it's move-only, as cheap as a raw pointer, and the default choice. `shared_ptr` models **shared** ownership using a heap **control block** that holds an atomic **strong count** (owners) and **weak count** (observers plus the block's own lifetime): the managed object is destroyed when the strong count hits zero, and the control block is freed when both counts hit zero. `weak_ptr` observes without owning and must be promoted via `lock()`; it exists to break **reference cycles** (which leak under pure reference counting) and to implement caches and back-pointers. Prefer `make_unique`/`make_shared` (exception-safe; `make_shared` fuses allocations). Use `enable_shared_from_this` to safely obtain a `shared_ptr` to `this`, and custom deleters (stored in the control block for `shared_ptr`) for non-`new` resources. The reference count is thread-safe; the pointed-to object is not. Being able to *implement* `unique_ptr` and a ref-counted `shared_ptr`/`weak_ptr` from scratch (§8) is a staple senior interview task.

**Pointer-based recap:**
- → **`unique_ptr`** = exclusive, move-only, ~zero overhead, default choice; `get/release/reset`.
- → **`shared_ptr`** = shared, 2 pointers + control block; copy = atomic `++strong`.
- → **Control block** = strong count + weak count + deleter/allocator (+ object storage for `make_shared`).
- → **Lifetime rule:** object dies at **strong==0**; control block freed at **strong==0 && weak==0**.
- → **`weak_ptr`** = non-owning; `lock()`/`expired()`; breaks cycles; caches/back-pointers.
- → **Cycle of `shared_ptr` leaks** → make a back-edge `weak_ptr`.
- → **`make_unique`** (exception-safe), **`make_shared`** (one allocation; caveat: memory held until weak==0).
- → **`enable_shared_from_this`** → safe `shared_ptr` to `this` (never `shared_ptr(this)`).
- → **Custom deleters**: `unique_ptr` = in the type; `shared_ptr` = in the control block.
- → **Thread safety:** count atomic; object not; mutating one `shared_ptr` from many threads needs `atomic<shared_ptr>`.
- → **Guideline:** `unique_ptr` by default; `shared_ptr` only when sharing; raw `T*`/`T&` for non-owning use.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── SMART POINTERS CHEAT SHEET ───────────────────────────┐
│ unique_ptr<T> : ONE owner. move-only. ~size of a pointer. DEFAULT.             │
│   make_unique<T>(a...) · get() · release() · reset() · move to transfer.       │
│                                                                               │
│ shared_ptr<T> : N owners. 2 pointers + CONTROL BLOCK. copy = atomic ++strong.  │
│   make_shared<T>(a...)  → ONE allocation (obj+block). use_count(). reset().    │
│                                                                               │
│ CONTROL BLOCK: [ strong | weak | deleter/allocator | (obj if make_shared) ]    │
│   strong==0            → destroy OBJECT                                        │
│   strong==0 && weak==0 → free CONTROL BLOCK                                    │
│                                                                               │
│ weak_ptr<T> : observe, NO ownership. lock()→shared_ptr(or null). expired().    │
│   USE: break shared_ptr CYCLES (else leak!), caches, back/parent pointers.     │
│                                                                               │
│ CYCLE: A⇄B via shared_ptr → counts never 0 → LEAK. Fix: back-edge = weak_ptr.  │
│ enable_shared_from_this → shared_from_this() (NEVER shared_ptr(this)).          │
│ CUSTOM DELETER: unique_ptr → in TYPE; shared_ptr → in control block.           │
│                                                                               │
│ THREAD: ref count is ATOMIC; the OBJECT is NOT; one shared_ptr mutated by      │
│         many threads needs std::atomic<shared_ptr> (C++20).                    │
│                                                                               │
│ CHOOSE: sole owner→unique_ptr · shared lifetime→shared_ptr · observe→weak/raw. │
│ IMPLEMENT (interview): control block + atomic strong/weak; copy=++; dtor=--;   │
│   weak.lock()=CAS increment strong iff !=0.                                    │
└───────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *`unique_ptr`* = exclusive, move-only, zero overhead.
- *`shared_ptr`* = shared, control block, atomic count; object dies at strong==0.
- *`weak_ptr`* = non-owning observer; `lock()` to use; breaks cycles.
- *Cycle* of `shared_ptr` leaks → use `weak_ptr` back-edge.
- *`make_shared`* = one allocation + exception-safe (memory held until weak==0).
- *`enable_shared_from_this`* = safe `shared_ptr` to `this`.
- *Count is atomic; object is not.*

---

*End of Chapter 18. Next: [Chapter 19 — RAII & Resource Management](ch19-raii.md).*
