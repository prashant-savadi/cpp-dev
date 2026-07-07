# Chapter 11 — Copy & Move Semantics, Rule of 0/3/5

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–35 min | **Importance:** 10/10
>
> **Section:** S2 Object-Oriented Programming | **Week:** 2 | **Prerequisites:** [Ch 06 — Classes](ch06-classes-objects.md), [Ch 10 — Operator Overloading](ch10-operator-overloading.md); tightly linked to [Ch 14 — References](ch14-references.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Value semantics & the six special members
   - 4.2 Copy semantics (deep vs shallow)
   - 4.3 lvalues, rvalues & `std::move`
   - 4.4 Move semantics
   - 4.5 The copy/move constructors & assignment operators
   - 4.6 Rule of Three
   - 4.7 Rule of Five
   - 4.8 Rule of Zero
   - 4.9 `= default` and `= delete`
   - 4.10 Copy elision, RVO, NRVO
   - 4.11 `noexcept` moves & why they matter
   - 4.12 copy-and-swap idiom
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

- Explain **value semantics** and the **six special member functions**.
- Distinguish **shallow** vs **deep** copies and diagnose the classic double-free bug.
- Explain **lvalues vs rvalues** and what **`std::move`** actually does (and doesn't).
- Implement correct **copy** and **move** constructors and assignment operators.
- State and apply the **Rule of Three, Rule of Five, and Rule of Zero**.
- Use **`= default`** and **`= delete`**, and know the rules for when the compiler auto-generates or suppresses special members.
- Explain **copy elision / RVO / NRVO** and why returning by value is cheap.
- Explain why move operations should be **`noexcept`** (and the `std::vector` reallocation connection).
- Implement the **copy-and-swap** idiom for exception-safe, self-assignment-safe assignment.

---

## 2. Prerequisites

- [Ch 06](ch06-classes-objects.md): constructors, destructors, initializer lists, `this`.
- [Ch 10](ch10-operator-overloading.md): `operator=` is an overloaded operator; return `*this` by reference.
- [Ch 14 — References](ch14-references.md): lvalue references (`T&`), rvalue references (`T&&`), reference collapsing — we introduce the essentials inline but the full treatment is there.
- Heap allocation (`new`/`delete`) basics; smart pointers ([Ch 18](../week-03-memory-pointers/ch18-smart-pointers.md)) are referenced for Rule of Zero.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

When you write `B = A;` or pass an object to a function by value, C++ must decide **what "copy" means** for your type. For simple value types (a `Point`) a member-wise copy is fine. But for a type that **owns a resource** (heap memory, a file handle, a socket), a naive member-wise copy duplicates the *pointer*, not the *resource* — so two objects think they own the same buffer, and both free it → crash (**double free**). Worse, copying a huge buffer just to hand it off is wasteful when the source is about to be destroyed anyway. **Copy semantics** (make an independent duplicate) and **move semantics** (transfer ownership cheaply) let you express both intents precisely, and the **Rule of 0/3/5** tells you which special functions you must define to keep this correct.

### Analogy: photocopying vs handing over a document

- **Copy** = **photocopy** the document: now there are two independent documents; editing one doesn't affect the other. Costs paper and time (deep copy of the contents).
- **Move** = **hand the original folder to someone else**: no copying — you just transfer possession. Afterwards *you* no longer have it (the source is left empty but valid — you can put new papers in it). Nearly free.
- **Shallow copy** = handing someone a **sticky note with the folder's shelf location** instead of the folder: now two people think they own the same physical folder. When both try to "shred it" (destructor), the second shred hits nothing → disaster (**double free**).

### Key insight

> If your class **owns a resource** via a raw handle, the compiler's default member-wise copy is a **shallow copy** (a bug). You must either (a) implement deep copy + move (**Rule of Five**) or (b) **stop owning raw resources** and let members like `std::vector`/`std::unique_ptr` handle it (**Rule of Zero** — the preferred modern default). **`std::move` doesn't move anything**; it just *casts* an lvalue to an rvalue so a move operation is *chosen*.

---

## 4. Complete Explanation (Theory)

### 4.1 Value semantics & the six special members

C++ objects have **value semantics** by default: assigning or passing them copies (or moves) the value, giving independent objects (unlike Java/Python references). The compiler can generate **six special member functions**:

| # | Special member | Signature | Purpose |
|---|----------------|-----------|---------|
| 1 | Default constructor | `T()` | build with no args |
| 2 | Destructor | `~T()` | release resources |
| 3 | Copy constructor | `T(const T&)` | build a **copy** of another |
| 4 | Copy assignment | `T& operator=(const T&)` | **overwrite** with a copy of another |
| 5 | Move constructor | `T(T&&)` | build by **stealing** from a temporary |
| 6 | Move assignment | `T& operator=(T&&)` | overwrite by **stealing** from a temporary |

This chapter is about #3–#6 and the rules governing when you must write them.

### 4.2 Copy semantics (deep vs shallow)

A **copy** produces a second, independent object with the same value.

- **Shallow copy** (the compiler default): copies each member **as-is**. For a raw pointer member, it copies the *pointer value* — both objects now point to the **same** heap block. This is wrong for owners: destructors double-free; a write through one is seen by the other.
- **Deep copy**: allocates a **new** resource and copies the *contents*, so the two objects are truly independent.

```cpp
class Buffer {                    // owns a heap array
    int*  data_;
    std::size_t size_;
public:
    explicit Buffer(std::size_t n) : data_(new int[n]{}), size_(n) {}
    ~Buffer() { delete[] data_; }

    // DEEP copy constructor (the default shallow one would double-free)
    Buffer(const Buffer& o) : data_(new int[o.size_]), size_(o.size_) {
        std::copy(o.data_, o.data_ + size_, data_);
    }
};
```

### 4.3 lvalues, rvalues & `std::move`

(Full treatment in [Ch 14](ch14-references.md); the essentials you need here:)

- An **lvalue** is an expression with a name/identity you can take the address of (a variable `x`, `obj.member`). It generally persists.
- An **rvalue** (more precisely a **prvalue**/**xvalue**) is a temporary without a persistent identity (`x + y`, `Buffer(10)`, the result of a function returning by value). It's about to be destroyed.
- **`T&`** is an **lvalue reference**; **`T&&`** is an **rvalue reference** — it binds to rvalues (temporaries), signaling "this object is expiring, you may steal from it."
- **`std::move(x)`** is simply `static_cast<T&&>(x)` — it **casts** an lvalue to an rvalue reference so the compiler selects the **move** overload. **It performs no moving itself.** After `std::move(x)`, `x` still exists but should be treated as "moved-from" (valid but unspecified state).

```cpp
Buffer a(10);
Buffer b = a;             // a is an lvalue → COPY constructor
Buffer c = Buffer(10);    // Buffer(10) is an rvalue → MOVE (or elided)
Buffer d = std::move(a);  // std::move(a) casts a to rvalue → MOVE constructor
                          // a is now "moved-from": valid but unspecified
```

### 4.4 Move semantics

A **move** transfers ownership of a resource from a source (an expiring rvalue) to a new object, leaving the source in a valid but empty state — **no deep copy**. This is the big performance win of modern C++: returning/inserting large objects becomes O(1) pointer swaps instead of O(n) copies.

```cpp
Buffer(Buffer&& o) noexcept                 // MOVE constructor
    : data_(o.data_), size_(o.size_) {      // STEAL the pointer
    o.data_ = nullptr;                      // leave source empty but destructible
    o.size_ = 0;
}
```

The moved-from object must remain **destructible and assignable** (its destructor must not double-free — hence `o.data_ = nullptr`). The C++ standard requires moved-from standard-library objects to be in a "valid but unspecified state."

### 4.5 The copy/move constructors & assignment operators

The four relevant special members, canonical shapes:

```cpp
T(const T& o);                 // copy ctor: deep-copy from o
T& operator=(const T& o);      // copy assign: release own, deep-copy from o, handle self-assign
T(T&& o) noexcept;             // move ctor: steal from o, null out o
T& operator=(T&& o) noexcept;  // move assign: release own, steal from o, null out o
```

- **Constructors** build a brand-new object (no existing resource to release).
- **Assignment operators** overwrite an **existing** object, so they must **release the current resource first**, handle **self-assignment** (`a = a`), and provide **exception safety**. The **copy-and-swap** idiom (§4.12) handles all three elegantly.
- All assignment operators **return `T&`** (usually `*this`) to allow chaining.

### 4.6 Rule of Three

**Rule of Three (C++98):** if a class needs a **user-defined destructor**, **copy constructor**, or **copy assignment operator**, it almost certainly needs **all three**. Reason: needing one implies the class **manages a resource**, and the compiler-generated versions of the other two will be wrong (shallow).

```text
   need ~T()?  →  you probably also need  T(const T&)  and  operator=(const T&)
```

### 4.7 Rule of Five

**Rule of Five (C++11):** once move semantics exist, resource-managing classes should define **all five**: destructor, copy constructor, copy assignment, **move constructor**, **move assignment**. Omitting the move operations doesn't break correctness (copies are used as a fallback) but loses performance.

```cpp
class Buffer {
    int* data_; std::size_t size_;
public:
    explicit Buffer(std::size_t n) : data_(new int[n]{}), size_(n) {}
    ~Buffer()                              { delete[] data_; }                     // 1
    Buffer(const Buffer& o)                : data_(new int[o.size_]), size_(o.size_) { std::copy(o.data_, o.data_+size_, data_); } // 2
    Buffer& operator=(const Buffer& o)     { Buffer tmp(o); swap(tmp); return *this; } // 3 (copy-and-swap)
    Buffer(Buffer&& o) noexcept            : data_(o.data_), size_(o.size_) { o.data_=nullptr; o.size_=0; } // 4
    Buffer& operator=(Buffer&& o) noexcept { swap(o); return *this; }              // 5 (or copy-and-swap)
    void swap(Buffer& o) noexcept { std::swap(data_, o.data_); std::swap(size_, o.size_); }
};
```

**Critical auto-generation rules:**
- Declaring a **destructor** (or any copy/move op) **suppresses** the compiler's implicit generation of the **move** operations. So a class with a user destructor but no move ops will **copy** where it could move — a silent perf loss. Rule of Five makes intent explicit.
- Declaring a **copy** operation makes the implicitly-defaulted copy of the other **deprecated**; declaring a **move** operation **deletes** the implicit copies unless you also default them.

### 4.8 Rule of Zero

**Rule of Zero (the modern default):** design classes so they **don't manage raw resources at all** — use RAII members (`std::string`, `std::vector`, `std::unique_ptr`, `std::shared_ptr`) that already implement correct copy/move. Then you write **none** of the five; the compiler-generated defaults are correct and optimal.

```cpp
class Widget {                 // Rule of Zero: no user dtor/copy/move needed
    std::string name_;
    std::vector<int> data_;
    std::unique_ptr<Engine> engine_;   // move-only member → Widget is move-only automatically
};   // copy/move/destroy all correct and generated by the compiler
```

> **Prefer Rule of Zero.** Reach for Rule of Five only when you genuinely wrap a raw handle (a C API, custom allocator, etc.) — and even then, consider a small RAII wrapper so the rest of your code stays Rule-of-Zero.

### 4.9 `= default` and `= delete`

- **`= default`** asks the compiler to generate the standard implementation explicitly (documents intent; re-enables a move that a user destructor would have suppressed).
- **`= delete`** removes a function, making its use a **compile error**. Common uses: make a type **non-copyable** (`T(const T&) = delete;`), or forbid dangerous conversions.

```cpp
struct MoveOnly {
    MoveOnly() = default;
    MoveOnly(const MoveOnly&)            = delete;   // no copy
    MoveOnly& operator=(const MoveOnly&) = delete;
    MoveOnly(MoveOnly&&)                 = default;  // move OK
    MoveOnly& operator=(MoveOnly&&)      = default;
};
```

### 4.10 Copy elision, RVO, NRVO

**Copy elision** is the compiler's right (and since C++17, *obligation* for prvalues) to **construct an object directly in its destination**, skipping copy/move constructors entirely — even if they have side effects.

- **RVO (Return Value Optimization):** returning a **temporary** by value constructs it directly in the caller's storage. **Guaranteed** in C++17 for prvalues.
- **NRVO (Named RVO):** returning a **named local** by value may also be elided (allowed, not guaranteed).

```cpp
Buffer make() { return Buffer(100); }   // C++17: guaranteed elision, no copy/move at all
Buffer b = make();                      // constructed directly into b
```

Consequence: **returning by value is cheap** — don't return by pointer/reference to "avoid a copy." Also don't `return std::move(local);` — it *inhibits* NRVO (pessimization).

### 4.11 `noexcept` moves & why they matter

Move constructors/assignment should be marked **`noexcept`** (they steal pointers — they shouldn't throw). This is not just style:

- **`std::vector` reallocation:** when a vector grows, it must move its elements to new storage. It uses the move constructor **only if it is `noexcept`**; otherwise it **copies** (to preserve the strong exception guarantee — if a move threw mid-way, elements would be lost). So a non-`noexcept` move can make your `vector<T>` silently **copy** on every reallocation.

```cpp
Buffer(Buffer&& o) noexcept;              // noexcept → vector will MOVE on reallocation
Buffer& operator=(Buffer&& o) noexcept;   // (huge perf difference for containers)
```

### 4.12 copy-and-swap idiom

A single, elegant assignment implementation that is **self-assignment-safe** and **exception-safe** (strong guarantee):

```cpp
T& operator=(T o) {      // take the argument BY VALUE (copy or move happens here)
    swap(o);             // swap our guts with the (already-constructed) copy
    return *this;
}   // o's destructor releases OUR old resource
```

Taking the parameter **by value** means the caller's copy/move is done *before* we touch `*this`; if it throws, `*this` is untouched. `swap` is `noexcept`. One function handles **both** copy and move assignment (the by-value parameter is copy-constructed from lvalues, move-constructed from rvalues). Trade-off: it may do one extra move vs a hand-written move-assignment, but its correctness is bulletproof.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Shallow vs deep copy (the double-free bug)

```text
   SHALLOW (default for raw pointers) — BUG
     a: [ data_ ]──┐
                   ▼
                [ heap buffer ]        both point to SAME buffer
                   ▲
     b=a:[ data_ ]─┘
     ~a frees buffer;  ~b frees it AGAIN → DOUBLE FREE / crash

   DEEP (correct copy ctor)
     a: [ data_ ]──►[ buffer A ]
     b: [ data_ ]──►[ buffer B ]   (independent copy of contents)
     ~a frees A;  ~b frees B → OK
```

### 5.2 Move: steal the pointer, null the source

```text
   BEFORE move:  src:[ data_ ]──►[ buffer ]      dst:[ data_=?  ]

   MOVE (dst = std::move(src)):
       dst:[ data_ ]──►[ buffer ]     (stolen)
       src:[ data_=nullptr ]          (emptied, still destructible)

   Cost: copy one pointer + null one pointer  →  O(1)  (no buffer copy!)
```

### 5.3 lvalue vs rvalue → which overload

```text
   Buffer b = a;              a is lvalue      → T(const T&)   COPY
   Buffer b = Buffer(10);     Buffer(10) rvalue→ T(T&&)  MOVE   (or elided)
   Buffer b = std::move(a);   move(a) = rvalue → T(T&&)  MOVE
   return localBuffer;        (elided / move)  → RVO/NRVO or MOVE
```

### 5.4 The Rules ladder

```text
   Rule of ZERO   → own NO raw resource; use vector/string/unique_ptr
                    → write NONE of the 5 (defaults are correct)   ★ PREFER
        │  (but I must wrap a raw handle...)
        ▼
   Rule of FIVE   → dtor + copy ctor + copy= + move ctor + move=
        │  (legacy / C++98)
        ▼
   Rule of THREE  → dtor + copy ctor + copy=   (no moves)
```

### 5.5 Special-member auto-generation (simplified)

```text
   You declare...           Compiler still generates?
   ─────────────────────    ───────────────────────────────────────────
   nothing                  all 6 (as needed)
   destructor               copies (deprecated), MOVES = NOT generated  ← perf trap
   copy ctor OR copy=       the other copy (deprecated); moves NOT generated
   any move op              copies = DELETED; other move NOT generated
   → State intent with = default / = delete to avoid surprises
```

---

## 6. Syntax Reference

```cpp
#include <algorithm>   // std::copy, std::swap
#include <cstddef>
#include <utility>     // std::move, std::swap

class Buffer {
    int*  data_ = nullptr;
    std::size_t size_ = 0;
public:
    Buffer() = default;
    explicit Buffer(std::size_t n) : data_(new int[n]{}), size_(n) {}

    ~Buffer() { delete[] data_; }                                  // (1) destructor

    Buffer(const Buffer& o)                                        // (2) copy ctor (deep)
        : data_(o.size_ ? new int[o.size_] : nullptr), size_(o.size_) {
        std::copy(o.data_, o.data_ + size_, data_);
    }

    Buffer(Buffer&& o) noexcept                                    // (4) move ctor
        : data_(o.data_), size_(o.size_) { o.data_ = nullptr; o.size_ = 0; }

    // (3)+(5) copy-and-swap handles BOTH copy and move assignment:
    Buffer& operator=(Buffer o) noexcept { swap(o); return *this; }  // by-value param

    void swap(Buffer& o) noexcept {
        std::swap(data_, o.data_);
        std::swap(size_, o.size_);
    }
    std::size_t size() const { return size_; }
};

// non-member swap (found by ADL; std::swap will use it)
inline void swap(Buffer& a, Buffer& b) noexcept { a.swap(b); }

// = default / = delete
struct Value { Value(const Value&) = default; Value& operator=(const Value&) = default; };
struct NoCopy { NoCopy(const NoCopy&) = delete; NoCopy& operator=(const NoCopy&) = delete; };

// selecting move vs copy
Buffer a(10);
Buffer b = a;             // copy
Buffer c = std::move(a);  // move (a becomes moved-from)
```

> Note: the single `operator=(Buffer o)` (copy-and-swap) replaces both copy-assign and move-assign. Some codebases prefer separate `operator=(const Buffer&)` and `operator=(Buffer&&) noexcept` for a marginal perf edge; both are shown across this chapter.

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — The double-free bug, then the fix

```cpp
// deep_copy.cpp
#include <algorithm>
#include <cstddef>
#include <iostream>

class Buffer {
    int* data_;
    std::size_t size_;
public:
    explicit Buffer(std::size_t n) : data_(new int[n]{}), size_(n) {}
    ~Buffer() { delete[] data_; }

    Buffer(const Buffer& o) : data_(new int[o.size_]), size_(o.size_) {   // DEEP copy
        std::copy(o.data_, o.data_ + size_, data_);
        std::cout << "deep copy of " << size_ << " ints\n";
    }
    int& operator[](std::size_t i) { return data_[i]; }
    int  operator[](std::size_t i) const { return data_[i]; }
};

int main() {
    Buffer a(3);
    a[0] = 42;
    Buffer b = a;      // deep copy → independent buffer
    b[0] = 99;
    std::cout << "a[0]=" << a[0] << " b[0]=" << b[0] << '\n';  // 42 and 99 (independent)
}   // ~b frees b's buffer, ~a frees a's buffer → NO double free
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic deep_copy.cpp -o deep_copy && ./deep_copy
```

Expected output:

```text
deep copy of 3 ints
a[0]=42 b[0]=99
```

> With the **default** (shallow) copy constructor (delete the user-defined one), both objects would share the buffer and the program would double-free on exit (crash / ASan error). That is the Rule-of-Three motivation.

### Example 2 — Copy vs move selection

```cpp
// move_select.cpp
#include <cstddef>
#include <iostream>
#include <utility>

class Res {
    int* p_;
public:
    explicit Res(int v) : p_(new int(v)) {}
    ~Res() { delete p_; }
    Res(const Res& o) : p_(new int(*o.p_)) { std::cout << "COPY\n"; }
    Res(Res&& o) noexcept : p_(o.p_) { o.p_ = nullptr; std::cout << "MOVE\n"; }
    int value() const { return p_ ? *p_ : -1; }
};

int main() {
    Res a(1);
    Res b = a;              // lvalue → COPY
    Res c = std::move(a);   // rvalue → MOVE; a is moved-from
    std::cout << "b=" << b.value() << " c=" << c.value() << " a=" << a.value() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic move_select.cpp -o move_select && ./move_select
```

Expected output:

```text
COPY
MOVE
b=1 c=1 a=-1
```

### Example 3 — Rule of Zero (preferred)

```cpp
// rule_of_zero.cpp
#include <iostream>
#include <string>
#include <vector>

class Person {                 // Rule of Zero: NO user dtor/copy/move
    std::string name_;
    std::vector<int> scores_;
public:
    Person(std::string n, std::vector<int> s) : name_(std::move(n)), scores_(std::move(s)) {}
    const std::string& name() const { return name_; }
    std::size_t count() const { return scores_.size(); }
};

int main() {
    Person a("Ada", {90, 85, 100});
    Person b = a;              // compiler-generated copy: deep-copies string+vector correctly
    Person c = std::move(a);   // compiler-generated move: steals string+vector (cheap)
    std::cout << b.name() << ' ' << b.count() << " | " << c.name() << ' ' << c.count() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic rule_of_zero.cpp -o rule_of_zero && ./rule_of_zero
```

Expected output:

```text
Ada 3 | Ada 3
```

### Example 4 — Copy elision / RVO

```cpp
// rvo.cpp
#include <iostream>

struct Tracer {
    Tracer() { std::cout << "ctor\n"; }
    Tracer(const Tracer&) { std::cout << "COPY\n"; }
    Tracer(Tracer&&) noexcept { std::cout << "MOVE\n"; }
    ~Tracer() { std::cout << "dtor\n"; }
};

Tracer makePrvalue() { return Tracer{}; }        // returns a prvalue → guaranteed elision (C++17)

int main() {
    std::cout << "-- create --\n";
    Tracer t = makePrvalue();     // NO copy/move printed: constructed directly into t
    std::cout << "-- end --\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic rvo.cpp -o rvo && ./rvo
```

Expected output:

```text
-- create --
ctor
-- end --
dtor
```

> Only one `ctor`/`dtor` pair — no `COPY`/`MOVE`. C++17 guarantees elision for prvalue returns.

### Example 5 — `noexcept` move and `std::vector` growth

```cpp
// noexcept_move.cpp
#include <iostream>
#include <vector>
#include <utility>

struct Loud {
    int id;
    explicit Loud(int i) : id(i) {}
    Loud(const Loud& o) : id(o.id) { std::cout << "copy " << id << '\n'; }
    Loud(Loud&& o) noexcept : id(o.id) { std::cout << "move " << id << '\n'; }  // noexcept!
};

int main() {
    std::vector<Loud> v;
    v.reserve(1);                 // force a reallocation on the 2nd push
    v.emplace_back(1);
    std::cout << "-- growing --\n";
    v.emplace_back(2);            // reallocation: existing element(s) MOVED (because noexcept)
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic noexcept_move.cpp -o noexcept_move && ./noexcept_move
```

Expected output:

```text
-- growing --
move 1
```

> Make the move constructor **non-`noexcept`** and the vector prints `copy 1` instead — the concrete cost of forgetting `noexcept`.

### Example 6 — copy-and-swap assignment (self-assignment & exception safe)

```cpp
// copy_and_swap.cpp
#include <algorithm>
#include <cstddef>
#include <iostream>
#include <utility>

class Str {
    char* p_ = nullptr;
    std::size_t n_ = 0;
public:
    Str() = default;
    Str(const char* s) : n_(std::char_traits<char>::length(s)), p_(new char[n_ + 1]) {
        std::copy(s, s + n_ + 1, p_);
    }
    ~Str() { delete[] p_; }
    Str(const Str& o) : n_(o.n_), p_(new char[o.n_ + 1]) { std::copy(o.p_, o.p_ + n_ + 1, p_); }
    Str(Str&& o) noexcept : p_(o.p_), n_(o.n_) { o.p_ = nullptr; o.n_ = 0; }

    Str& operator=(Str o) noexcept {   // by value: copy OR move happens in the parameter
        swap(o);
        return *this;
    }
    void swap(Str& o) noexcept { std::swap(p_, o.p_); std::swap(n_, o.n_); }
    const char* c_str() const { return p_ ? p_ : ""; }
};

int main() {
    Str a = "hello";
    Str b = "world";
    a = b;                 // copy assignment (b is lvalue → parameter copy-constructed)
    a = a;                 // self-assignment: safe (works via the temporary)
    a = Str("moved");      // move assignment (rvalue → parameter move-constructed)
    std::cout << a.c_str() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic copy_and_swap.cpp -o copy_and_swap && ./copy_and_swap
```

Expected output:

```text
moved
```

---

## 8. Step-by-Step Walkthrough

Trace **Example 6**'s three assignments on `Str a = "hello";`.

**`a = b;` (b holds "world", an lvalue):**
1. `operator=(Str o)` takes its parameter **by value**. Because `b` is an **lvalue**, `o` is **copy-constructed** from `b` → `o` deep-copies "world" into a fresh buffer. (`a` and `b` are still untouched at this point — if the copy threw, `a` would be unchanged: strong exception safety.)
2. `swap(o)` exchanges `a`'s internals with `o`'s: now `a` holds "world" (the fresh buffer) and `o` holds `a`'s old "hello" buffer.
3. `return *this;` returns `a` (now "world").
4. `o` goes out of scope → `~Str()` frees `o`'s buffer, which is the **old "hello"** — `a`'s previous resource is released exactly once. No leak, no double free.

**`a = a;` (self-assignment):**
1. Parameter `o` is copy-constructed from `a` → `o` is an independent copy of "world".
2. `swap(o)` swaps `a` with its own copy — `a` still holds "world" (now via a different buffer), `o` holds the old one.
3. `o` destructs, freeing the old buffer. **Self-assignment is safe** because we copied *before* touching `a`. (A naive `operator=` that did `delete p_; p_ = new...(o.p_)` would free `a`'s buffer then read from the freed buffer → UB. copy-and-swap avoids this entirely.)

**`a = Str("moved");` (rvalue):**
1. `Str("moved")` is a **prvalue** temporary. The by-value parameter `o` is **move-constructed** from it (the constructor of `o` steals the temporary's buffer) — cheap, no deep copy.
2. `swap(o)` gives `a` the "moved" buffer and `o` the old "world" buffer.
3. `o` destructs, freeing "world".

**Why one function handles both copy and move:** the by-value parameter is **copy-constructed from lvalues** and **move-constructed from rvalues** automatically — overload resolution on the *initialization of the parameter* does the selection. So `operator=(Str o)` is simultaneously copy-assign (for lvalues) and move-assign (for rvalues), always self-assignment-safe and exception-safe. The only cost is potentially one extra move compared to a bespoke move-assignment.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Special members | 4 (default ctor, dtor, copy ctor, copy=) | **6** (+ move ctor, move=) |
| Transfer without copy | not possible (copy or swap tricks) | **move semantics** (rvalue refs, `std::move`) |
| The rule | Rule of **Three** | Rule of **Five** / **Zero** |
| Disable copy | private undefined copy ctor (link error) | `= delete` (clear compile error) |
| Explicit defaults | not available | `= default` |
| Return-by-value cost | often a copy (or NRVO) | **guaranteed elision** for prvalues (C++17) |
| Container growth | always copies elements | **moves** elements if move is `noexcept` |
| Preferred design | manual Rule of Three | **Rule of Zero** with RAII members |

Legacy non-copyable idiom vs modern:

```cpp
// C++98: private, undefined
class NoCopy98 { private: NoCopy98(const NoCopy98&); NoCopy98& operator=(const NoCopy98&); };
// C++11+: explicit and clear
struct NoCopy11 { NoCopy11(const NoCopy11&) = delete; NoCopy11& operator=(const NoCopy11&) = delete; };
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Default assignment | value copy (member-wise) | value copy (`struct` = memcpy) | reference copy (both point to same object) | **move** by default (ownership transfer) | reference copy (name binding) |
| Deep vs shallow | you control (copy ctor) | shallow (memcpy); deep by hand | `clone()` for deep (opt-in) | `Clone` trait for deep; move otherwise | `copy`/`deepcopy` module |
| Move semantics | explicit (`&&`, `std::move`) | n/a | n/a (GC refs) | **built-in & default**; move is the norm | n/a (refs) |
| Ownership after "move" | source is moved-from (valid) | n/a | n/a | source is **invalidated** (compile error to use) | n/a |
| Resource cleanup | RAII (dtor); Rule of 0/3/5 | manual free | GC + `try-with-resources` | `Drop` trait (like dtor) | GC + context managers |
| Copy elision | RVO/NRVO (guaranteed prvalue) | n/a | JIT optimizations | move elision | n/a |

**Big picture:** Rust took C++'s move idea and made it the **default and compiler-enforced** (using a moved-from value is a compile error, unlike C++'s "valid but unspecified"). Java and Python use reference semantics with GC, so "copy" copies a reference and deep copy is opt-in (`clone`/`deepcopy`). C has only shallow struct copies. C++ is unique in offering **both** deep value copies and cheap moves, with RAII for deterministic cleanup — but it puts the correctness burden on you (Rule of 0/3/5).

---

## 11. Compiler Behavior & Memory Implications

- **Implicit generation rules** (the exam favorite):
  - No user-declared special members → all six generated as needed.
  - User-declared **destructor** or **any copy op** → move operations are **not** generated (you silently fall back to copies).
  - User-declared **any move op** → copy operations are **deleted** (unless you `= default` them).
  - A member/base that is non-copyable/non-movable makes the class's corresponding operation deleted.
- **A defaulted move** performs a **member-wise move** (each member is moved); a defaulted copy is member-wise copy. For pointer members these are shallow — which is exactly why raw-owning classes must not use the defaults.
- **`std::move`** compiles to **nothing** — it's a cast (`static_cast<T&&>`); the "move" work is in the move constructor/assignment.
- **Copy elision** removes constructor calls entirely; the object is built in-place at the destination. C++17 mandates it for prvalue initialization/returns.
- **`noexcept` on moves** is part of the type's contract and is inspected by `std::vector`, `std::move_if_noexcept`, and other library code to decide move-vs-copy.
- **Moved-from state:** the object is still alive; its destructor will run. You must leave it destructible (e.g., null the pointer). Standard types leave themselves "valid but unspecified" (often empty).
- **Object size** is unaffected by adding copy/move functions (they're code, not data).

## 12. Performance Considerations

- **Moves turn O(n) into O(1)** for resource-owning types (steal a pointer vs deep-copy a buffer). This is the single biggest modern-C++ performance idea.
- **Mark moves `noexcept`** or containers will **copy** on reallocation — a massive, silent regression for `vector<YourType>`.
- **Return by value** and rely on **RVO** — it's as fast as (or faster than) out-parameters and avoids pointer/reference lifetime hazards. **Do not** `return std::move(local)` (kills NRVO).
- **Pass by value + move** for "sink" parameters you'll store: `void set(std::string s) { s_ = std::move(s); }` — one copy for lvalues, one move for rvalues, and it's simpler than overloading.
- **Prefer Rule of Zero**: RAII members give correct, already-optimized copy/move for free.
- **`std::move` in the right places**: move when you're done with a local (`push_back(std::move(local))`); don't move a value you still need (it's left empty), and don't move return values.
- **Small objects** may not benefit from moves (a `Point` moves the same as it copies); moves help types owning heap/handles.
- **Measure** reallocation-heavy code; check that your move is chosen (add a print or use `std::is_nothrow_move_constructible`).

---

## 13. Common Mistakes

- **Relying on the default (shallow) copy for a raw-owning class** → double free / aliasing. Fix: Rule of Five or (better) Rule of Zero.
- **Writing a destructor but no move operations** → the compiler stops generating moves; you silently copy everywhere. Fix: `= default` or implement the moves (Rule of Five).
- **Forgetting `noexcept` on move operations** → `std::vector` copies on growth. Fix: add `noexcept`.
- **Not handling self-assignment** in a hand-written `operator=` (`delete p_; p_ = new ...(o.p_)` when `&o == this`) → UB. Fix: copy-and-swap or a self-assignment check.
- **`return std::move(local);`** → inhibits NRVO (pessimization). Fix: `return local;`.
- **Using a moved-from object as if it still holds its value** → it's empty/unspecified. Fix: reassign before use, or don't move it.
- **`std::move` on a `const` object** → silently **copies** (can't bind `const` to `T&&` move). Fix: don't `const`-qualify things you intend to move from.
- **Not returning `*this` (by reference) from assignment** → breaks chaining. Fix: `return *this;` with `T&`.
- **Shallow move that doesn't null the source** → source's destructor double-frees the stolen resource. Fix: null out the source's handle.
- **Deep-copying when a move suffices** (e.g., building a temporary then copying it) → perf loss. Fix: move or emplace.
- **Adding all five when RAII members would do** → needless code and bug surface. Fix: Rule of Zero.

---

## 14. Best Practices & Coding Standards

- **Prefer Rule of Zero**: manage resources with RAII members; write none of the five (C.20 — "avoid defining default operations").
- **If you must manage a raw resource, follow the Rule of Five**; state each with `= default`/custom (C.21 — define all or none).
- **Make move operations `noexcept`** (C.66, C.85) — critical for container performance.
- **Implement assignment via copy-and-swap** for exception safety and self-assignment correctness (C.83, C.86).
- **Return by value; don't `std::move` a return** (F.48 — don't `return std::move(local)`).
- **Use pass-by-value-and-move for sink parameters** (F.15/F.16 spirit).
- **Use `= delete` to forbid copying** for move-only/unique-ownership types (C.81).
- **`swap` should be `noexcept`** and provide a non-member `swap` (C.83, C.84).
- **Leave moved-from objects valid and destructible** (C.64).
- **Don't `std::move` `const` objects** (they copy); don't move values you still need.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "What is the Rule of Three/Five/Zero?" — Definitions + *why* (resource ownership; defaults are shallow); prefer Zero.
- "What does `std::move` do?" — It's a cast to rvalue; it enables (doesn't perform) a move.
- "Difference between shallow and deep copy? Show the double-free bug." — Core pointer-ownership question.
- "Implement a move constructor / assignment for a resource class." — Steal + null; `noexcept`; return `*this`.
- "Why must moves be `noexcept`?" — `std::vector` reallocation move-vs-copy.
- "What is copy elision / RVO?" — Construct in place; guaranteed for prvalues in C++17; don't `return std::move`.
- "What's the state of a moved-from object?" — Valid but unspecified; destructible.
- "Implement copy-and-swap and explain its guarantees." — Self-assignment + strong exception safety.

**Real industry usage:**

- **Every performance-sensitive C++ codebase** relies on move semantics: returning large objects, `vector`/`string` growth, transferring `unique_ptr` ownership across APIs.
- **Rule of Zero** dominates modern code; raw Rule-of-Five classes are usually thin RAII wrappers around C handles (file descriptors, GPU buffers, DB connections).
- **`noexcept` moves** are a standard code-review checklist item because of the silent container-copy trap.
- **copy-and-swap** and **pass-by-value-and-move** are common idioms in library and application code (e.g., setters, builders).
- **Debugging double-frees / use-after-move** via AddressSanitizer is a routine real-world task.

---

## 16. FAQs

**Q: What exactly does `std::move` do?**
A: Nothing at runtime — it's `static_cast<T&&>`, turning an lvalue into an rvalue so the **move** constructor/assignment is selected. The actual resource transfer happens inside those functions.

**Q: Rule of Three vs Five vs Zero?**
A: **Three** (C++98): if you need a custom destructor/copy-ctor/copy-assign, you need all three. **Five** (C++11): add move-ctor/move-assign. **Zero**: own no raw resources (use RAII members) and write none — the preferred default.

**Q: What's the difference between shallow and deep copy?**
A: Shallow copies members bit-for-bit (a pointer is duplicated → shared resource → double free). Deep copy allocates a new resource and copies contents → independent objects.

**Q: Why do move operations need to be `noexcept`?**
A: `std::vector` (and others) will only **move** elements during reallocation if the move is `noexcept`; otherwise it **copies** to preserve the strong exception guarantee. A non-`noexcept` move silently degrades container performance.

**Q: What is the state of a moved-from object?**
A: Valid but unspecified. You can destroy or reassign it, but shouldn't rely on its value. For your own types, leave it empty/destructible (null the pointer).

**Q: What is copy elision / RVO / NRVO?**
A: The compiler constructs the return value directly in the caller's storage, skipping copy/move. RVO (for temporaries) is **guaranteed** in C++17; NRVO (named locals) is allowed but not guaranteed. Don't `return std::move(local)` — it prevents NRVO.

**Q: When are special members auto-generated or suppressed?**
A: A user destructor or copy op suppresses implicit **moves**; a user move op **deletes** implicit copies. Declaring one of the five is a signal you likely need to consider all five (Rule of Five).

**Q: Why copy-and-swap?**
A: It handles self-assignment and gives the strong exception guarantee with one function (by-value param + `noexcept` swap), covering both copy and move assignment.

**Q: Does `std::move` on a `const` object move it?**
A: No — a `const T` can't bind to `T&&`, so it silently uses the copy constructor. Don't `const`-qualify objects you intend to move from.

**Q: Should I return a big object by value or by out-parameter?**
A: By value — RVO makes it cheap and it's safer/cleaner. Out-parameters are a legacy workaround.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `std::move(x)` is essentially:
   A) a deep copy B) `static_cast<T&&>(x)` C) a swap D) a delete
2. The Rule of Five adds to the Rule of Three:
   A) default ctor + dtor B) move ctor + move assign C) two copy ctors D) operator==
3. A shallow copy of a raw-pointer-owning class causes:
   A) a leak only B) double free / aliasing C) slower code D) nothing
4. The preferred modern default is the Rule of:
   A) Three B) Five C) Zero D) One
5. Move operations should be marked:
   A) const B) noexcept C) virtual D) explicit
6. After `T b = std::move(a);`, `a` is:
   A) destroyed B) valid but unspecified (moved-from) C) a dangling pointer D) unchanged
7. Copy elision for a returned prvalue in C++17 is:
   A) forbidden B) optional C) guaranteed D) only with -O2
8. Declaring a destructor causes the compiler to:
   A) generate moves B) NOT generate move operations C) delete copies D) delete the dtor
9. `= delete` on the copy constructor makes the type:
   A) move-only-ish (non-copyable) B) abstract C) trivial D) final
10. Copy assignment should return:
    A) void B) T by value C) T& D) bool
11. A move constructor typically:
    A) deep copies B) steals the resource and nulls the source C) throws D) does nothing
12. `return std::move(local);` is:
    A) required B) a pessimization (inhibits NRVO) C) faster D) illegal
13. `std::move` on a `const` object results in:
    A) a move B) a copy C) a compile error D) UB
14. copy-and-swap provides:
    A) no guarantees B) self-assignment safety + strong exception safety C) faster moves only D) shallow copy
15. If move is NOT noexcept, `std::vector` on reallocation will:
    A) move B) copy C) throw D) leak
16. Which is generated by default if you declare nothing?
    A) none B) all six as needed C) only the dtor D) only copies
17. A `unique_ptr` member makes the enclosing class:
    A) copyable B) move-only (copies deleted) C) non-movable D) trivial
18. Rule of Zero means you write:
    A) all five B) three C) none of the special members D) only the dtor
19. Deep copy requires:
    A) copying the pointer B) allocating new storage and copying contents C) std::move D) noexcept
20. Which enables the move overload to be selected?
    A) passing an lvalue B) passing an rvalue (temporary or std::move) C) const& D) a pointer

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
struct R{ R(){} R(const R&){std::cout<<"C";} R(R&&)noexcept{std::cout<<"M";} };
int main(){ R a; R b=a; R c=std::move(a); }
```
2.
```cpp
#include <iostream>
struct R{ R(){std::cout<<"c";} R(const R&){std::cout<<"C";} R(R&&)noexcept{std::cout<<"M";} ~R(){std::cout<<"d";} };
R make(){ return R{}; }
int main(){ R x=make(); }
```
3.
```cpp
#include <iostream>
#include <utility>
struct R{ int* p; R(int v):p(new int(v)){} ~R(){delete p;} R(R&&o)noexcept:p(o.p){o.p=nullptr;} };
int main(){ R a(5); R b=std::move(a); std::cout<<(a.p==nullptr)<<*b.p; }
```
4.
```cpp
#include <iostream>
#include <vector>
struct L{ L(int){} L(const L&){std::cout<<"C";} L(L&&)noexcept{std::cout<<"M";} };
int main(){ std::vector<L> v; v.reserve(1); v.emplace_back(1); v.emplace_back(2); }
```
5.
```cpp
#include <iostream>
#include <vector>
struct L{ L(int){} L(const L&){std::cout<<"C";} L(L&&){std::cout<<"M";} }; // move NOT noexcept
int main(){ std::vector<L> v; v.reserve(1); v.emplace_back(1); v.emplace_back(2); }
```
6.
```cpp
#include <iostream>
#include <string>
#include <utility>
int main(){ std::string a="hi"; std::string b=std::move(a); std::cout<<b<<"|"<<a.size(); }
```
7.
```cpp
#include <iostream>
struct S{ S&operator=(S){std::cout<<"=";return *this;} };
int main(){ S a,b; a=b; a=S{}; }
```
8.
```cpp
#include <iostream>
#include <utility>
struct R{ R(){} R(const R&){std::cout<<"C";} R(R&&)noexcept{std::cout<<"M";} };
int main(){ const R a; R b=std::move(a); }
```
9.
```cpp
#include <iostream>
struct R{ R(){} R(const R&)=delete; };
int main(){ R a; /* R b=a; */ std::cout<<"ok"; }
```
10.
```cpp
#include <iostream>
struct R{ int v=0; };   // Rule of Zero
int main(){ R a{5}; R b=a; b.v=9; std::cout<<a.v<<b.v; }
```

### 17.3 Debugging (10)

1. A class owns `int* p_` with a destructor but no copy ctor; copying crashes on exit. Diagnose and fix (two ways).
2. A move constructor steals `o.p_` but doesn't null it; destructing both double-frees. Fix.
3. A resource class has a user destructor; `vector<T>` copies on growth even though a move exists conceptually. Why (auto-gen rule) and fix?
4. A move constructor isn't `noexcept`; container growth is slow. Fix and explain.
5. `operator=` does `delete p_; p_=new T(*o.p_);` and crashes on `a=a;`. Fix.
6. `return std::move(local);` — reviewer flags it. Why, and the fix?
7. Using an object after `std::move` yields empty data unexpectedly. Explain.
8. `std::move` on a `const std::string` still copies. Why?
9. A class declares a move ctor but no copy ctor and then `T b=a;` (lvalue) fails to compile. Explain.
10. A class has `unique_ptr` member; `T b=a;` fails to compile. Why, and options?

### 17.4 Coding (10)

1. Implement a `DynArray` (owns `int*`) with full Rule of Five (deep copy, noexcept move, copy-and-swap).
2. Rewrite #1 using `std::vector<int>` to follow the Rule of Zero (no special members).
3. Implement a move-only `FileHandle` wrapping an `int fd` (`= delete` copies, `noexcept` moves, close in dtor).
4. Demonstrate the double-free bug (default shallow copy) then fix it with a deep copy ctor.
5. Implement copy-and-swap `operator=` and prove self-assignment safety with `a = a;`.
6. Show RVO: return a tracer by value and confirm no copy/move prints.
7. Show the `noexcept` difference: run `vector` growth with and without `noexcept` move.
8. Implement a `String` with Rule of Five and an `operator+` (uses move for the result).
9. Write pass-by-value-and-move setters (`set_name(std::string)`); show one copy for lvalue, one move for rvalue.
10. Implement `swap` (member + non-member) for a resource class and use `std::sort` on a `vector` of it.

### 17.5 Advanced Coding (5)

1. Implement `std::move_if_noexcept`-style logic manually: choose move vs copy based on `std::is_nothrow_move_constructible`.
2. Implement a small `SmallVector<T, N>` with inline storage that correctly moves/copies elements (Rule of Five with placement new).
3. Implement a `COWString` (copy-on-write) using `shared_ptr` and explain thread-safety caveats.
4. Show NRVO vs move: a function with two `return` paths of different named locals; explain when elision applies.
5. Implement a `unique_resource<Handle, Deleter>` generic RAII wrapper (move-only) parameterized by a custom deleter.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Implement a `String` class with correct copy/move and a swap-based assignment." *Expected: Rule of Five, deep copy, noexcept move, copy-and-swap.*
2. **(Bloomberg/HFT-style)** "Why did our `vector<Order>` get slow after someone edited `Order`? Moves are defined." *Expected: move lost `noexcept` → vector copies on reallocation.*
3. **(Amazon-style)** "A class leaks / double-frees after a refactor added a raw pointer. Diagnose." *Expected: Rule of Three/Five violation; prefer RAII (Rule of Zero).*
4. **(Meta-style)** "Explain `std::move` and a use-after-move bug you'd flag in review." *Expected: cast to rvalue; using moved-from value.*
5. **(Microsoft-style)** "When is returning by value cheaper than an out-parameter?" *Expected: guaranteed RVO in C++17; don't `return std::move`.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑C, 5‑B, 6‑B, 7‑C, 8‑B, 9‑A, 10‑C, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑C, 19‑B, 20‑B.

**Output Prediction:**
1. `CM` — `b=a` copy, `c=std::move(a)` move.
2. `cd` — prvalue return is elided (C++17): one `c`onstruct, one `d`estruct; no `C`/`M`.
3. `15` — `a.p==nullptr` is true (1), `*b.p` is 5.
4. `M` — noexcept move → vector moves the existing element on reallocation.
5. `C` — non-noexcept move → vector copies on reallocation.
6. `hi|0` — `b` holds "hi"; moved-from `a` typically empty → size 0 (unspecified but for libstdc++ it's 0).
7. `==` — both `a=b` (lvalue) and `a=S{}` (rvalue) call `operator=(S)` once each.
8. `C` — `std::move` on a `const R` yields `const R&&`, which binds to the **copy** ctor (`const R&`).
9. `ok` — copying is not attempted (commented out); compiles fine.
10. `59` — Rule of Zero deep-copies the value; independent.

**Debugging:**
1. Default shallow copy shares `p_` → double free. Fix (a): add a deep copy ctor + copy-assign + move (Rule of Five). Fix (b): use `std::vector`/`unique_ptr` (Rule of Zero).
2. Null the source in the move ctor: `o.p_ = nullptr;`.
3. A user-declared destructor suppresses implicit move generation → vector copies. Fix: `= default` (or implement) the move ctor/assign.
4. Add `noexcept` to the move ctor/assign; `std::vector` then moves on reallocation (strong-guarantee requirement).
5. Self-assignment frees `p_` then reads freed memory. Fix: copy-and-swap, or `if (this != &o)` guard.
6. `std::move` on the returned local disables NRVO (the compiler can't elide a moved expression). Fix: `return local;`.
7. `std::move` left the object in a moved-from (empty/unspecified) state; using its value afterward is a logic bug. Reassign before use.
8. `const` can't bind to `T&&`, so the copy ctor is selected. Don't make it `const` if you intend to move.
9. Declaring a move ctor **deletes** the implicit copy ctor; copying an lvalue then fails. Fix: `= default`/define the copy ctor if copying is needed.
10. `unique_ptr` is non-copyable → the class's copy is deleted. Options: make the class move-only (use `std::move`), use `shared_ptr` if shared ownership is intended, or implement a deep-copying copy ctor.

**Coding (sketches):**
1. See §6 `Buffer`/§7 Example 6 `Str` (deep copy, noexcept move, copy-and-swap).
2. `class DynArray { std::vector<int> v_; public: /* nothing special */ };`
3.
```cpp
class FileHandle {
    int fd_ = -1;
public:
    explicit FileHandle(int fd):fd_(fd){}
    ~FileHandle(){ if(fd_!=-1) /*close(fd_)*/; }
    FileHandle(const FileHandle&)=delete;
    FileHandle& operator=(const FileHandle&)=delete;
    FileHandle(FileHandle&&o)noexcept:fd_(o.fd_){o.fd_=-1;}
    FileHandle& operator=(FileHandle&&o)noexcept{ if(this!=&o){ /*close*/ fd_=o.fd_; o.fd_=-1;} return *this; }
};
```
4. See Example 1 (remove/restore the deep copy ctor).
5. See Example 6.
6. See Example 4.
7. See Example 5 (toggle `noexcept`).
8. Str with Rule of Five; `String operator+(String a, const String& b){ a.append(b); return a; }` (a by value → moved out).
9. `void set_name(std::string n){ name_ = std::move(n); }` — lvalue arg: 1 copy into param + 1 move; rvalue arg: 1 move + 1 move.
10. Provide member `swap` + non-member `swap`; `std::sort` uses `swap`/move on the elements.

**Advanced (sketches):**
1. `using T = ...; if constexpr(std::is_nothrow_move_constructible_v<T>) move; else copy;`
2. Store `alignas(T) std::byte buf[N*sizeof(T)]` + heap fallback; construct with placement `new`, move elements individually in the move ctor.
3. `shared_ptr<Buffer>` shared until a write; on write, if `use_count()>1`, deep-copy then modify. Caveat: races on the refcount check-then-copy under concurrency.
4. Two different named returns can't both be NRVO'd into one slot in all cases; the compiler may fall back to an implicit move (returning a local by value moves if copy is unavailable).
5. Template on `Handle`/`Deleter`; store handle + call `Deleter{}(handle)` in dtor; delete copies, default noexcept moves.

---

## 18. Memory Tricks

- **"`std::move` moves nothing — it just says 'you may steal from me.'"** (It's a cast.)
- **"Rule of Zero > Five > Three."** Prefer owning nothing raw.
- **"Own a raw resource? Write all five (or wrap it and write zero)."**
- **"Steal, then null."** Move = copy the pointer, null the source.
- **"noexcept or copy."** Non-`noexcept` moves make `vector` copy on growth.
- **"Copy-and-swap: copy in the parameter, swap the guts, let the temp free the old."**
- **"Don't `return std::move(local)`."** It muzzles RVO.
- **"Moved-from = empty but alive."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** C++ has **value semantics** and up to **six special member functions**. A class that owns a raw resource needs a correct **copy** (deep, not shallow — else double-free) and, since C++11, a **move** (steal the resource, null the source; nearly free). **`std::move`** is just a cast to an rvalue that lets the compiler pick the move overload; it performs no work itself. The **Rule of Three** (dtor + copy ctor + copy assign) generalizes to the **Rule of Five** (add move ctor + move assign) — and the modern default is the **Rule of Zero**: own no raw resources (use `string`/`vector`/`unique_ptr`) so the compiler-generated operations are correct and optimal. Use **`= default`/`= delete`** to state intent (and to re-enable moves a destructor would suppress). **Copy elision / RVO** makes returning by value cheap (guaranteed for prvalues in C++17) — never `return std::move(local)`. Mark moves **`noexcept`** so containers move (not copy) on reallocation. The **copy-and-swap** idiom gives self-assignment-safe, strongly exception-safe assignment in one function.

**Pointer-based recap:**
- → **6 special members**: default ctor, dtor, copy ctor, copy=, move ctor, move=.
- → **Shallow copy** of a raw pointer = shared resource = **double free**; **deep copy** = new storage + copy contents.
- → **Move** = steal the resource + null the source → **O(1)**; leaves source valid-but-unspecified.
- → **`std::move`** = `static_cast<T&&>` — enables, doesn't perform, the move.
- → **Rule of Three** (own resource → dtor+copyctor+copy=); **Rule of Five** (+move ops); **Rule of Zero** (own nothing raw → write none). **Prefer Zero.**
- → User **destructor** suppresses implicit **moves**; user **move** deletes implicit **copies**.
- → **`= default`/`= delete`** state intent; `= delete` copies → non-copyable.
- → **RVO/NRVO**: build in place; guaranteed for prvalues (C++17); don't `return std::move(local)`.
- → **`noexcept` moves** → `std::vector` moves on growth (else copies).
- → **copy-and-swap**: by-value param + `noexcept` swap → self-assignment + strong exception safety.
- → **Don't `std::move` a `const`** (it copies); don't use a moved-from value.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── COPY / MOVE / RULE OF 0-3-5 CHEAT SHEET ────────────────┐
│ 6 SPECIAL MEMBERS: default-ctor, dtor, copy-ctor, copy=, move-ctor, move=│
│                                                                          │
│ SHALLOW copy = duplicate the pointer → DOUBLE FREE (bug)                 │
│ DEEP copy    = new storage + copy contents → independent                 │
│ MOVE         = steal pointer + null source → O(1)  (source: valid/empty) │
│ std::move(x) = static_cast<T&&>(x)  → picks move overload (no work)      │
│                                                                          │
│ RULE OF ZERO  ★ own no raw resource (vector/string/unique_ptr) → write 0 │
│ RULE OF FIVE   dtor + copy-ctor + copy= + move-ctor + move=              │
│ RULE OF THREE  dtor + copy-ctor + copy=   (C++98, no moves)              │
│                                                                          │
│ MOVE CTOR:  T(T&& o) noexcept : p_(o.p_){ o.p_=nullptr; }                │
│ COPY-AND-SWAP:  T& operator=(T o) noexcept { swap(o); return *this; }    │
│   → self-assignment safe + strong exception safety; handles copy & move  │
│                                                                          │
│ AUTO-GEN: user dtor/copy ⇒ NO implicit moves;  user move ⇒ copies DELETED│
│   → use = default to re-enable; = delete to forbid                       │
│                                                                          │
│ RVO/NRVO: return by value is cheap; C++17 guarantees prvalue elision     │
│   NEVER  return std::move(local);   (kills NRVO)                         │
│ noexcept MOVES → std::vector MOVES on growth (else COPIES)               │
│ moved-from = valid but unspecified; std::move on const → COPY            │
│                                                                          │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file         │
└────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *std::move* → a cast to rvalue; enables move.
- *Rule of 0/3/5* → own nothing (0) / own resource pre-C++11 (3) / with moves (5); prefer 0.
- *shallow vs deep* → shared pointer (double free) vs independent copy.
- *noexcept move* → lets `vector` move on reallocation.
- *RVO* → return by value is elided; never `return std::move(local)`.

---

*End of Chapter 11. Next: [Chapter 12 — CRTP, Multiple Inheritance, Diamond Problem & Object Slicing](ch12-crtp-multiple-inheritance.md).*
