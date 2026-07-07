# Chapter 35 — Move Semantics & Perfect Forwarding (deep dive)

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Hard | **Expected interview time:** 25–40 min | **Importance:** 10/10
>
> **Section:** S8 Modern C++ | **Week:** 5 | **Prerequisites:** Ch 11 (Copy/Move & Rule of 5), Ch 14 (References), Ch 30 (Templates & deduction), Ch 31 (Variadics).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Value categories (lvalue, rvalue, xvalue, prvalue)
   - 4.2 lvalue vs rvalue references
   - 4.3 What move semantics actually *is*
   - 4.4 `std::move` — it does NOT move
   - 4.5 Move constructors / assignment & the moved-from state
   - 4.6 Forwarding (universal) references & the `T&&` ambiguity
   - 4.7 Reference collapsing rules
   - 4.8 `std::forward` — conditional cast
   - 4.9 Perfect forwarding: the full picture
   - 4.10 Copy elision, RVO/NRVO, and when *not* to move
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

- Classify any expression as an **lvalue**, **prvalue**, or **xvalue**, and explain the glvalue/rvalue grouping.
- Distinguish **lvalue references** (`T&`) from **rvalue references** (`T&&`) and state their binding rules.
- Explain **move semantics** — transferring resources instead of copying — and write correct move constructors/assignment.
- Explain precisely why **`std::move` does not move** (it's a cast to rvalue) and why **`std::forward` conditionally casts**.
- Recognize **forwarding references** (`T&&` in a deduced context) and apply **reference collapsing** rules.
- Implement **perfect forwarding** (`make`, `emplace`) and explain why `std::forward<T>` is required, not `std::move`.
- Describe the **moved-from state** and its guarantees ("valid but unspecified").
- Explain **copy elision / RVO / NRVO** and when moving is unnecessary or even harmful.

---

## 2. Prerequisites

- **Ch 11 — Copy & Move Semantics, Rule of 0/3/5:** the special member functions. This chapter deepens *how* move works and *why*.
- **Ch 14 — References:** lvalue/rvalue reference basics, dangling, lifetime extension.
- **Ch 30 — Templates & deduction:** forwarding references *only* arise in deduced `T&&` contexts.
- **Ch 31 — Variadics:** perfect forwarding is usually done over a pack (`Args&&...`).

---

## 3. Intuition & Real-World Analogy

### The problem move semantics solves

Consider returning or passing a big `std::vector<int>` with a million elements:

```cpp
std::vector<int> makeData();          // returns a huge vector
std::vector<int> v = makeData();      // pre-C++11: COPY a million ints?!
```

Before C++11, assigning from a temporary could **copy** every element — expensive and pointless, since the temporary is about to be destroyed anyway. The temporary *owns* a heap buffer of a million ints; instead of duplicating that buffer, we could just **steal the pointer** and leave the temporary empty. That theft is **move semantics**: transfer ownership of the internal resources instead of copying them. For a `vector`, a move is O(1) (swap a few pointers) versus O(n) for a copy.

### The problem perfect forwarding solves

A generic wrapper (like `make_unique`, `emplace_back`) receives arguments and must pass them to a constructor **exactly as it received them** — an lvalue should stay an lvalue (copy), an rvalue should stay an rvalue (move). If the wrapper accidentally turns rvalues into lvalues, you lose the move optimization. **Perfect forwarding** preserves each argument's *value category* through the wrapper.

### Analogies

- **Copy vs move = photocopying vs handing over the original.** Copying a 500-page document means running the photocopier 500 times. Moving means sliding the original folder across the desk — instant. You do this only when you no longer need your own copy (the source is expendable).
- **`std::move` = a sticky note saying "you can gut this."** It doesn't move anything; it *marks* an object as "I'm done with it, feel free to steal its guts." Whoever picks it up decides whether to actually steal.
- **Perfect forwarding = a relay runner passing the baton without changing hands' grip.** The receiver gets the baton in the exact state (lvalue/rvalue) the sender held it, so no momentum (move-ability) is lost in the handoff.

---

## 4. Complete Explanation (Theory)

### 4.1 Value categories (lvalue, rvalue, xvalue, prvalue)

Every C++ expression has a **type** *and* a **value category**. The categories (since C++11):

```text
                 expressions
                /           \
           glvalue          rvalue
          /       \         /     \
      lvalue     xvalue         prvalue
```

- **lvalue** ("locator value"): has an identity/name, refers to an object with a stable address. `x`, `arr[0]`, `*ptr`, a named variable. You can take its address.
- **prvalue** ("pure rvalue"): a temporary with no name — the result of most expressions. `42`, `a + b`, `foo()` returning by value.
- **xvalue** ("eXpiring value"): a glvalue whose resources can be reused — typically the result of `std::move(x)` or a function returning `T&&`. It has identity *and* is movable-from.
- **glvalue** = lvalue ∪ xvalue (has identity). **rvalue** = prvalue ∪ xvalue (can be moved from).

**The practical rule:** if you can take its address / it has a name → **lvalue**. If it's a nameless temporary or explicitly `std::move`d → **rvalue** (movable). Moving is allowed from **rvalues**.

### 4.2 lvalue vs rvalue references

- **`T&`** (lvalue reference) binds to **lvalues**. `const T&` binds to *both* lvalues and rvalues (it promises not to modify, so binding a temporary is safe and extends its lifetime).
- **`T&&`** (rvalue reference) binds to **rvalues** (temporaries, `std::move`d objects). It's how a function says "give me something I'm allowed to gut."

```cpp
void f(int&  x);   // lvalue ref: f(a) OK,  f(42) ERROR
void g(int&& x);   // rvalue ref: g(42) OK, g(a) ERROR (a is lvalue)
void h(const int& x); // binds anything (a and 42)
```

Overloading on `T&` vs `T&&` lets a class provide a **copy** path (for lvalues) and a **move** path (for rvalues):

```cpp
void store(const T& x);  // lvalue → copy
void store(T&& x);       // rvalue → move
```

### 4.3 What move semantics actually *is*

Move semantics = a class provides special members that **transfer** internal resources from a source to a destination, leaving the source in a valid-but-empty state, instead of duplicating. The two members:

```cpp
struct Buffer {
    int* data; std::size_t n;
    // MOVE constructor: steal, don't copy
    Buffer(Buffer&& other) noexcept
        : data(other.data), n(other.n) {
        other.data = nullptr;   // leave source valid & empty
        other.n = 0;
    }
    // MOVE assignment
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data;              // release own
            data = other.data; n = other.n;  // steal
            other.data = nullptr; other.n = 0;
        }
        return *this;
    }
};
```

The move constructor takes a `Buffer&&` (an rvalue reference) — it's chosen when the source is an rvalue. It copies the *pointer* (cheap) and nulls out the source so the source's destructor doesn't free the stolen buffer.

### 4.4 `std::move` — it does NOT move

This is the #1 misunderstanding. **`std::move(x)` performs no moving.** It is simply a **`static_cast` to an rvalue reference**:

```cpp
template <class T>
constexpr std::remove_reference_t<T>&& move(T&& x) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(x);
}
```

All `std::move` does is *change the value category* of its argument from lvalue to (x)rvalue — telling the compiler "this may be treated as movable." The **actual moving** happens later, when that rvalue is passed to a **move constructor/assignment**. If the type has no move constructor, `std::move` falls back to a **copy** silently. So:

- `std::move` = **cast** ("mark as movable").
- The **move constructor** = the code that actually steals resources.

```cpp
std::string a = "hello";
std::string b = std::move(a);   // std::move casts a to rvalue → string's MOVE ctor runs → a is emptied
```

After this, `a` is in a *valid but unspecified* state (typically empty). Using its value is legal but you shouldn't rely on it.

### 4.5 Move constructors / assignment & the moved-from state

- A **moved-from object** must be left in a **valid but unspecified state**: you may destroy it or assign to it, but you shouldn't assume its value. Standard library types leave moved-from objects in a valid state (e.g., a moved-from `std::string` is empty, though not guaranteed).
- Declare move operations **`noexcept`** whenever possible — containers like `std::vector` only use your move constructor during reallocation *if it is `noexcept`*; otherwise they copy (to preserve the strong exception guarantee). This is a real performance cliff (see §12).
- The **Rule of 5** (Ch 11): if you define any of destructor, copy ctor, copy assign, move ctor, move assign, consider all five. Prefer the **Rule of 0** (let members manage themselves) when possible.

### 4.6 Forwarding (universal) references & the `T&&` ambiguity

`T&&` means **two completely different things** depending on context:

1. **Rvalue reference** — when `T` is a *concrete, non-deduced* type: `void f(std::string&&)`. Binds only to rvalues.
2. **Forwarding reference** (a.k.a. universal reference) — when `T` is a **template parameter being deduced** in a `T&&` position, *or* `auto&&`: it binds to **both** lvalues and rvalues, deducing `T` differently for each.

```cpp
template <class T>
void f(T&& x);       // FORWARDING reference: T is deduced

void g(std::string&& x);   // RVALUE reference: fixed type, not deduced

auto&& r = expr;     // FORWARDING reference (auto&&)
```

The distinction is *deduction*. `std::vector<T>&&` is **not** a forwarding reference (T is deduced but the parameter isn't exactly `T&&`). Only the exact form `T&&` (or `auto&&`) with deduction is a forwarding reference.

### 4.7 Reference collapsing rules

When references-to-references arise (only via templates/`typedef`/`auto`), they **collapse** by this rule: **`&` wins** ("if any reference is lvalue, the result is lvalue").

| You form | Collapses to |
|----------|--------------|
| `T& &`   | `T&` |
| `T& &&`  | `T&` |
| `T&& &`  | `T&` |
| `T&& &&` | `T&&` |

**Only `&& &&` gives `&&`.** This is the engine of forwarding references. When you call `f(lvalue)` with `template<class T> void f(T&&)`:
- `T` deduces to `U&` (an lvalue reference).
- The parameter type is `T&& = U& && = U&` (collapsed) → an lvalue reference. So `x` is an lvalue reference.

When you call `f(rvalue)`:
- `T` deduces to `U` (no reference).
- Parameter type is `U&&` → rvalue reference.

Thus a single `T&&` parameter *remembers* whether the caller passed an lvalue (`T = U&`) or rvalue (`T = U`).

### 4.8 `std::forward` — conditional cast

`std::forward<T>(x)` **conditionally** casts `x` back to its original value category, using the `T` that deduction recorded:

```cpp
template <class T>
constexpr T&& forward(std::remove_reference_t<T>& x) noexcept {
    return static_cast<T&&>(x);
}
```

- If `T = U&` (caller passed an lvalue): `T&& = U& && = U&` → forwards as an **lvalue** (copy path).
- If `T = U` (caller passed an rvalue): `T&& = U&&` → forwards as an **rvalue** (move path).

So `std::forward<T>` = "cast to rvalue **only if** the original was an rvalue." Contrast:
- **`std::move`** = *unconditional* cast to rvalue (always movable).
- **`std::forward`** = *conditional* cast (preserve original category).

You use `std::move` on things you *know* you're done with; you use `std::forward` inside forwarding-reference templates to *preserve* the caller's intent.

### 4.9 Perfect forwarding: the full picture

Putting it together — the canonical forwarding factory:

```cpp
template <class T, class... Args>
std::unique_ptr<T> make(Args&&... args) {          // Args&&... = forwarding refs (pack)
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));  // preserve each category
}
```

- `Args&&... args` — each argument is a forwarding reference; `Args` records lvalue vs rvalue per argument.
- `std::forward<Args>(args)...` — expands to forward *each* argument, preserving its category, into `T`'s constructor.
- Result: an lvalue argument is copied into `T`; an rvalue argument is moved into `T`. **No unnecessary copies.**

If you used `std::move(args)...` instead, you'd wrongly move even lvalues the caller wanted to keep — a bug. If you used plain `args...`, everything becomes an lvalue (names are lvalues!) and you'd lose all moves.

### 4.10 Copy elision, RVO/NRVO, and when *not* to move

The compiler can **elide** (skip) copies/moves entirely:

- **RVO (Return Value Optimization):** returning a *prvalue* temporary constructs it directly in the caller's storage — **guaranteed** since C++17 (`return T(...)`; no copy/move at all).
- **NRVO (Named RVO):** returning a *named* local (`return v;`) — the compiler *may* elide (not guaranteed), constructing `v` in the caller's slot.

Because of this, **do not write `return std::move(local);`** — it *pessimizes*: it forces a move and **disables NRVO** (the compiler can no longer elide because `std::move(local)` is an xvalue, not the named object). Just `return local;` — the compiler moves or elides as appropriate.

```cpp
std::vector<int> good() { std::vector<int> v; /*...*/ return v; }              // NRVO or move
std::vector<int> bad()  { std::vector<int> v; /*...*/ return std::move(v); }   // WORSE: no NRVO
```

Exception: `return std::move(x)` is correct when `x` is a *parameter* or a member that isn't eligible for NRVO and you genuinely want a move.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Value category taxonomy

```text
                    expression
                   /          \
              glvalue          rvalue
             (has identity)   (movable-from)
             /       \        /        \
        lvalue      xvalue          prvalue
        (named)   (std::move(x),   (42, a+b, foo())
                   T&& return)
   RULE: has a name/address → lvalue ; nameless temp or moved → rvalue
```

### 5.2 Copy vs move for a vector

```text
   COPY (O(n)):                        MOVE (O(1)):
   src ─► [ptr]──►[1,2,...,1e6]        src ─► [ptr]──►[1,2,...,1e6]
   dst ─► [ptr]──►[1,2,...,1e6]        dst ─► [ptr]──┘  (steal pointer)
          (new buffer, copy all)       src ─► [nullptr] (emptied)
```

### 5.3 `std::move` vs `std::forward`

```text
   std::move(x)      = static_cast<T&&>(x)          ALWAYS rvalue  ("gut it")
   std::forward<T>(x)= static_cast<T&&>(x) w/ T:
        T=U&  (lvalue was passed)  → U&  → stays LVALUE  (copy)
        T=U   (rvalue was passed)  → U&& → becomes RVALUE (move)
   move   = unconditional cast ; forward = conditional cast
```

### 5.4 Reference collapsing

```text
        inner
   outer   &         &&
     &    T&  (&)   T&  (&)
     &&   T&  (&)   T&& (&&)      ← only && && → &&
   "if any & is present, result is &"
```

### 5.5 Forwarding reference deduction

```text
   template<class T> void f(T&& x);   // forwarding ref

   f(lvalue)  : T = U&   → param T&& = U& && = U&   (lvalue ref)
   f(rvalue)  : T = U    → param T&& = U&&          (rvalue ref)
                     │
        std::forward<T>(x) restores original category → perfect forwarding
```

### 5.6 RVO / NRVO

```text
   return T(...);        // C++17: GUARANTEED elision (constructed in caller slot)
   return named_local;   // NRVO: MAY elide, else move
   return std::move(v);  // BAD: disables NRVO, forces a move
```

---

## 6. Syntax Reference

```cpp
#include <utility>   // std::move, std::forward

// ---- References ----
void f(T& lref);          // lvalue ref (binds lvalues)
void f(const T& clref);   // const lvalue ref (binds anything)
void f(T&& rref);         // rvalue ref (binds rvalues) — NOT deduced context

// ---- Move members (Rule of 5) ----
struct S {
    S(S&& o) noexcept;              // move ctor
    S& operator=(S&& o) noexcept;   // move assign
    S(const S&);                    // copy ctor
    S& operator=(const S&);         // copy assign
    ~S();                           // dtor
};

// ---- std::move (unconditional cast to rvalue) ----
T b = std::move(a);                 // enables move ctor of T; a now moved-from

// ---- Forwarding reference + std::forward ----
template <class T> void wrap(T&& x) {      // T&& deduced = forwarding ref
    inner(std::forward<T>(x));             // preserve lvalue/rvalue
}
template <class... A> void wrapN(A&&... a) {
    inner(std::forward<A>(a)...);          // pack forward
}

// ---- auto&& is a forwarding reference ----
auto&& r = make_something();

// ---- return: let the compiler elide ----
T make() { T t; return t; }   // NRVO/move — do NOT write return std::move(t);
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Observe copy vs move being selected

```cpp
// ex1_copymove.cpp
#include <iostream>
#include <utility>

struct Widget {
    Widget() { std::cout << "ctor\n"; }
    Widget(const Widget&) { std::cout << "COPY\n"; }
    Widget(Widget&&) noexcept { std::cout << "MOVE\n"; }
};

void consume(Widget w) { (void)w; }

int main() {
    Widget a;                 // ctor
    consume(a);               // COPY (a is an lvalue)
    consume(Widget{});        // MOVE... actually elided-construct; then MOVE into param? see note
    consume(std::move(a));    // MOVE (std::move casts a to rvalue)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_copymove.cpp -o ex1 && ./ex1
```

Expected output:

```text
ctor
COPY
ctor
MOVE
MOVE
```

Note: `consume(Widget{})` first constructs the temporary (`ctor`) then moves it into the by-value parameter (`MOVE`); `consume(std::move(a))` moves `a` into the parameter (`MOVE`).

### Example 2 — A move-enabled resource class

```cpp
// ex2_buffer.cpp
#include <iostream>
#include <utility>
#include <cstddef>

class Buffer {
    int* data_;
    std::size_t n_;
public:
    explicit Buffer(std::size_t n) : data_(new int[n]{}), n_(n) {
        std::cout << "alloc " << n_ << '\n';
    }
    ~Buffer() { delete[] data_; }

    Buffer(const Buffer& o) : data_(new int[o.n_]), n_(o.n_) {   // deep COPY
        for (std::size_t i = 0; i < n_; ++i) data_[i] = o.data_[i];
        std::cout << "copy\n";
    }
    Buffer(Buffer&& o) noexcept : data_(o.data_), n_(o.n_) {     // MOVE (steal)
        o.data_ = nullptr; o.n_ = 0;
        std::cout << "move\n";
    }
    Buffer& operator=(Buffer&& o) noexcept {
        if (this != &o) { delete[] data_; data_ = o.data_; n_ = o.n_; o.data_ = nullptr; o.n_ = 0; }
        std::cout << "move=\n";
        return *this;
    }
    Buffer& operator=(const Buffer&) = delete;                  // keep example short
    std::size_t size() const { return n_; }
};

int main() {
    Buffer a(5);
    Buffer b = a;               // copy
    Buffer c = std::move(a);    // move (a is now empty)
    std::cout << "a.size=" << a.size() << " c.size=" << c.size() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_buffer.cpp -o ex2 && ./ex2
```

Expected output:

```text
alloc 5
copy
move
a.size=0 c.size=5
```

### Example 3 — Reference collapsing & forwarding reference in action

```cpp
// ex3_forwardref.cpp
#include <iostream>
#include <utility>

void inner(int&)       { std::cout << "lvalue\n"; }
void inner(int&&)      { std::cout << "rvalue\n"; }

template <class T>
void wrap(T&& x) {                  // forwarding reference
    inner(std::forward<T>(x));      // preserve category
}

template <class T>
void wrap_bad(T&& x) {
    inner(x);                       // x is a NAMED variable → always lvalue!
}

int main() {
    int a = 5;
    wrap(a);              // lvalue
    wrap(10);             // rvalue
    wrap(std::move(a));   // rvalue
    std::cout << "-- bad --\n";
    wrap_bad(a);          // lvalue
    wrap_bad(10);         // lvalue (!) — forwarding lost
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_forwardref.cpp -o ex3 && ./ex3
```

Expected output:

```text
lvalue
rvalue
rvalue
-- bad --
lvalue
lvalue
```

Notice `wrap_bad(10)` prints `lvalue` — inside the function, `x` has a *name*, so it's an lvalue; only `std::forward<T>(x)` restores its rvalue-ness.

### Example 4 — Perfect-forwarding factory

```cpp
// ex4_make.cpp
#include <iostream>
#include <memory>
#include <string>
#include <utility>

struct Person {
    std::string name;
    Person(const std::string& n) : name(n) { std::cout << "copy-ctor from lvalue\n"; }
    Person(std::string&& n) : name(std::move(n)) { std::cout << "move-ctor from rvalue\n"; }
};

template <class T, class... Args>
std::unique_ptr<T> make(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

int main() {
    std::string s = "Ada";
    auto p1 = make<Person>(s);              // lvalue → copy-ctor
    auto p2 = make<Person>(std::string{"Bo"}); // rvalue → move-ctor
    std::cout << p1->name << ' ' << p2->name << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_make.cpp -o ex4 && ./ex4
```

Expected output:

```text
copy-ctor from lvalue
move-ctor from rvalue
Ada Bo
```

### Example 5 — `noexcept` move and `std::vector` growth

```cpp
// ex5_noexcept.cpp
#include <iostream>
#include <vector>
#include <utility>

struct Loud {
    int id;
    Loud(int i) : id(i) {}
    Loud(const Loud& o) : id(o.id) { std::cout << "copy " << id << '\n'; }
    Loud(Loud&& o) noexcept : id(o.id) { std::cout << "move " << id << '\n'; }
};

int main() {
    std::vector<Loud> v;
    v.reserve(2);
    v.emplace_back(1);
    v.emplace_back(2);
    std::cout << "-- growing --\n";
    v.emplace_back(3);   // triggers reallocation; noexcept move → elements MOVED (not copied)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex5_noexcept.cpp -o ex5 && ./ex5
```

Expected output:

```text
-- growing --
move 1
move 2
```

Because the move constructor is `noexcept`, `vector` **moves** existing elements during reallocation. Remove `noexcept` and it would **copy** them instead (to keep the strong exception guarantee) — a silent performance loss.

### Example 6 — RVO: don't `std::move` a return

```cpp
// ex6_rvo.cpp
#include <iostream>
#include <vector>

struct Tracer {
    Tracer() { std::cout << "ctor\n"; }
    Tracer(const Tracer&) { std::cout << "copy\n"; }
    Tracer(Tracer&&) noexcept { std::cout << "move\n"; }
};

Tracer make_good() { Tracer t; return t; }         // NRVO: likely elided (no move printed)
Tracer make_prvalue() { return Tracer{}; }         // guaranteed elision (C++17)

int main() {
    std::cout << "make_good:\n";
    Tracer a = make_good();
    std::cout << "make_prvalue:\n";
    Tracer b = make_prvalue();
    (void)a; (void)b;
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex6_rvo.cpp -o ex6 && ./ex6
```

Expected output (with elision, typical on GCC/Clang):

```text
make_good:
ctor
make_prvalue:
ctor
```

No `move`/`copy` printed — the objects are constructed directly in the caller. Had you written `return std::move(t);`, you'd see a `move` *and* lose NRVO.

---

## 8. Step-by-Step Walkthrough

Trace the perfect-forwarding call `make<Person>(s)` and `make<Person>(std::string{"Bo"})` from Example 4.

**Case A — `make<Person>(s)` where `s` is a named `std::string` (lvalue):**

1. **Deduce `Args`.** The parameter is `Args&&... args`. The argument `s` is an **lvalue** of type `std::string`. For a forwarding reference, an lvalue makes `Args` deduce to `std::string&`.
2. **Reference collapsing.** Parameter type = `Args&& = std::string& && = std::string&` (collapsed to lvalue reference). So `args` is an lvalue reference bound to `s`.
3. **Forward.** `std::forward<Args>(args)` = `std::forward<std::string&>(args)` = `static_cast<std::string& &&>(args)` = `static_cast<std::string&>(args)` → an **lvalue**.
4. **Overload resolution in `Person`.** An lvalue `std::string` → binds `Person(const std::string&)` → **copy** constructor. Output: `copy-ctor from lvalue`. `s` is untouched.

**Case B — `make<Person>(std::string{"Bo"})` (rvalue temporary):**

1. **Deduce `Args`.** Argument is a **prvalue** `std::string`. For a forwarding reference, an rvalue makes `Args` deduce to `std::string` (no reference).
2. **Parameter type** = `std::string&&` → rvalue reference bound to the temporary. But note: *inside* the function, `args` has a name, so `args` itself is an lvalue!
3. **Forward.** `std::forward<Args>(args)` = `std::forward<std::string>(args)` = `static_cast<std::string&&>(args)` → restores it to an **rvalue**.
4. **Overload resolution.** An rvalue `std::string` → binds `Person(std::string&&)` → **move** constructor. Output: `move-ctor from rvalue`.

**The crux:** `Args` records the caller's value category via deduction (`T&` for lvalue, `T` for rvalue); reference collapsing turns `Args&&` into the right reference type; and `std::forward<Args>` casts back to that exact category. Remove `std::forward` (use plain `args`) and **both** cases would call the copy constructor, because `args` is a named lvalue inside the function — you'd lose the move in Case B. Use `std::move(args)` and you'd wrongly move in Case A, corrupting the caller's `s`.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/14/17/20) |
|--------|-------------------|--------------------------|
| Returning big objects | Copy (or NRVO if lucky) | Move / guaranteed RVO (C++17) |
| Transferring ownership | `swap` tricks, `auto_ptr` (broken) | Move semantics, `unique_ptr` |
| Rvalue references | Didn't exist | `T&&`, move ctor/assign |
| Generic forwarding | Impossible cleanly (copy everything) | Perfect forwarding (`T&&` + `std::forward`) |
| `std::move`/`std::forward` | N/A | `<utility>` (C++11) |
| Container growth | Copies elements | Moves if `noexcept` (C++11) |
| Return optimization | NRVO (optional) | Guaranteed copy elision for prvalues (C++17) |

Legacy note: `std::auto_ptr` tried to express ownership transfer via copy and was so error-prone it was deprecated then removed. Move semantics (C++11) solved the problem properly with `std::unique_ptr`.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Ownership transfer | Explicit **move** (`std::move`) | manual pointer copy | references (GC) | **move by default** (affine types) | references (GC) |
| After "move", source is | valid-but-unspecified | unchanged (just copied ptr) | still usable (shared) | **invalidated** (compile error to use) | still usable (shared) |
| Copy vs move choice | value category / overloads | manual | always reference copy | move unless `Clone`/`Copy` | reference |
| Perfect forwarding | `T&&` + `std::forward` | N/A | N/A (erased generics) | not needed (move default) | N/A |
| Enforced by compiler | Partially (you can misuse) | No | GC-managed | **Yes** (borrow checker) | No |

**Big picture:** Rust makes **move the default** and *statically forbids* using a moved-from value — the borrow checker enforces what C++ leaves as a convention ("valid but unspecified"). C++ gives you explicit control (`std::move`) and the copy/move choice via value categories and overloads, which is powerful but easy to misuse. Java/Python pass references under a garbage collector, so "move" isn't a concept — objects are shared, not transferred. C copies pointers manually with no language support for ownership.

---

## 11. Compiler Behavior & Memory Implications

- **`std::move`/`std::forward` compile to nothing.** They are casts; at `-O1`+ they generate zero instructions — only the *value category* changes, which influences *which constructor* is called.
- **Move ≈ pointer copy for resource types.** A `vector`/`string` move copies a few pointers/size fields (O(1)) and nulls the source; no heap traffic. A copy allocates and duplicates (O(n)).
- **Moved-from objects still get destructed.** That's why the move ctor must leave the source in a destructible state (e.g., `nullptr` data), or the destructor would double-free.
- **`noexcept` move is ABI/behavior-relevant:** `std::vector`, `std::string` (SSO), and other containers check `std::is_nothrow_move_constructible` to decide move-vs-copy on reallocation. Non-`noexcept` moves force copies.
- **Copy elision changes object identity/count:** with guaranteed elision (C++17), a returned prvalue is *the same object* as the caller's variable — no move ctor runs, so side effects in the move ctor won't happen. Don't rely on move-ctor side effects for correctness.
- **Small-object/SSO interaction:** moving a short `std::string` (in SSO) may still copy bytes (no heap buffer to steal) — move isn't always O(1) for every type, but never worse than copy.

---

## 12. Performance Considerations

- **Move turns O(n) into O(1)** for resource-owning types — the headline win. Passing/returning big vectors, strings, maps becomes nearly free.
- **`noexcept` your moves** — otherwise `std::vector` reallocation *copies* instead of moves, silently costing O(n) per growth. This is one of the most impactful one-word optimizations in C++.
- **Prefer pass-by-value + move for "sink" parameters** you'll store: `void set(std::string s) { member_ = std::move(s); }` — one move for rvalues, one copy+move for lvalues, and it's simpler than `const&`/`&&` overload pairs.
- **Don't `std::move` a return of a local** — it disables NRVO and may *add* a move. `return local;` is optimal.
- **Don't `std::move` a `const` object** — `std::move` on `const T` yields `const T&&`, which binds to the *copy* constructor (can't steal from const), so it silently copies. Don't mark movable things `const`.
- **Reserve capacity** to avoid reallocations entirely when the size is known.
- **Perfect forwarding avoids intermediate copies** in generic factories (`emplace_back`, `make_unique`).
- **Measure**: use a counting allocator or move/copy-tracing (as in the examples) to confirm moves happen where expected; check assembly to confirm `std::move`/`forward` vanish.

---

## 13. Common Mistakes

- **Thinking `std::move` moves.** It only casts to rvalue; the *move ctor* does the work. No move ctor → silent copy.
- **`return std::move(local);`** — pessimizes: disables NRVO, forces a move. *Fix:* `return local;`.
- **`std::move` on a `const` object** — binds to the copy constructor (can't move from const) → silent copy. *Fix:* don't make movable objects `const`.
- **Using a moved-from object's value** — it's valid but *unspecified*; don't rely on it (you may assign to it or destroy it).
- **Forgetting `std::forward` in a forwarding template** — `args` is a named lvalue inside the function, so everything becomes a copy. *Fix:* `std::forward<T>(x)`.
- **Using `std::move` instead of `std::forward` in a forwarding template** — wrongly moves lvalues the caller wanted to keep. *Fix:* `std::forward`.
- **Treating `T&&` as always an rvalue reference** — in a *deduced* context it's a forwarding reference (binds lvalues too).
- **Forgetting `noexcept` on move operations** — kills `vector` move optimization; may also break `move_if_noexcept` guarantees.
- **Double-free from a broken move ctor** that doesn't null the source's pointer → source destructor frees the stolen buffer.
- **Forwarding the same argument twice** (`f(std::forward<T>(x), std::forward<T>(x))`) — the first forward may move it, leaving the second with a moved-from value. Forward each argument exactly once.
- **`const T&&` parameters** — almost never useful; they bind rvalues but forbid stealing.

---

## 14. Best Practices & Coding Standards

- **Declare move constructor/assignment `noexcept`** (Core Guidelines **C.66**, **F.19**). It's essential for container performance.
- **Follow the Rule of 5 / prefer Rule of 0** — let members (smart pointers, containers) manage resources so you need no manual move ops (Ch 11).
- **Use `std::move` only when you're done with the source**; use **`std::forward<T>` only in forwarding-reference templates**, once per argument.
- **`return local;`, never `return std::move(local);`** — trust RVO/NRVO.
- **Sink parameters: pass by value and `std::move` into place** (`F.15`/`F.16` guidance) when you'll store the argument.
- **Don't `const`-qualify objects you intend to move from.**
- **Leave moved-from objects valid** (assignable, destructible).
- **Prefer forwarding references + `std::forward`** for generic factories/wrappers; constrain them with concepts (Ch 33) to avoid greedily matching everything.
- **Use `auto&&` in generic loops** (`for (auto&& x : range)`) to bind without copying and forward if needed.
- **Beware forwarding-reference constructors** hijacking copy/move — constrain them so `T&&` doesn't out-compete the copy ctor for non-const lvalues.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (this is a top-5 modern-C++ topic):**

- *"Does `std::move` move anything?"* — No; it's a cast to rvalue. The move ctor does the work.
- *"What's a forwarding/universal reference and how does it differ from an rvalue reference?"* — Deduced `T&&` binds both; reference collapsing.
- *"Explain reference collapsing."* — The `& &&`→`&` table; only `&& &&`→`&&`.
- *"Implement `make_unique`/perfect forwarding and justify `std::forward`."* — The canonical exercise.
- *"Why must move ctors be `noexcept`?"* — `vector` growth moves only if `noexcept`.
- *"Why not `return std::move(x)`?"* — Disables NRVO.
- *"What state is a moved-from object in?"* — Valid but unspecified.
- *"lvalue vs rvalue vs xvalue vs prvalue."* — Value category taxonomy.

**Real industry usage:**

- **Every performance-sensitive C++ codebase** relies on move semantics to pass/return large objects cheaply (databases, game engines, trading systems).
- **`emplace_back`, `make_unique`, `make_shared`, `std::thread`, `std::function`** all use perfect forwarding internally.
- **`noexcept` move** is a standard code-review checkpoint; missing it is a known perf bug.
- **Sink-parameter idiom** (`set(std::string s){ m_=std::move(s); }`) is pervasive in modern APIs.
- **Container reallocation, `std::sort`, `std::swap`** all leverage moves for speed.
- **RVO/NRVO** shape how factory functions are written across the industry (`return t;`).

---

## 16. FAQs

**Q: Does `std::move` actually move data?**
A: No. `std::move(x)` is a `static_cast<T&&>(x)` — it only changes `x`'s value category to rvalue. The actual moving is done later by a **move constructor/assignment**. If none exists, it silently copies.

**Q: What is a forwarding (universal) reference?**
A: A `T&&` parameter where `T` is *deduced* (or `auto&&`). It binds to both lvalues and rvalues, deducing `T = U&` for lvalues and `T = U` for rvalues. A plain `T&&` with a concrete type (e.g., `std::string&&`) is a *rvalue reference*, not forwarding.

**Q: Explain reference collapsing.**
A: When references stack (via templates/typedefs/auto), they collapse: `T& &`, `T& &&`, `T&& &` all become `T&`; only `T&& &&` becomes `T&&`. "Any lvalue reference wins."

**Q: `std::move` vs `std::forward`?**
A: `std::move` is an **unconditional** cast to rvalue (always). `std::forward<T>` is a **conditional** cast: rvalue if the original was an rvalue (`T=U`), lvalue if it was an lvalue (`T=U&`). Use `move` when you're done with a value; `forward` inside forwarding templates.

**Q: Why must move operations be `noexcept`?**
A: Containers like `std::vector` use your move constructor during reallocation *only if it's `noexcept`* (`move_if_noexcept`); otherwise they copy to preserve the strong exception guarantee. Non-`noexcept` moves silently become copies.

**Q: Why not `return std::move(local)`?**
A: It turns the returned named object into an xvalue, disabling NRVO (the compiler can no longer construct it directly in the caller) and forcing a move. Just `return local;`.

**Q: What state is a moved-from object in?**
A: Valid but unspecified. You may destroy it or assign a new value; don't rely on its contents. Standard types usually leave it empty/default.

**Q: Can I move from a `const` object?**
A: No effective move — `std::move(constObj)` yields `const T&&`, which binds to the copy constructor. It silently copies. Don't `const`-qualify movable sources.

**Q: Is a move always faster than a copy?**
A: Never slower, but for types with no heap resource (or SSO strings) a "move" may just copy bytes. The big wins are for heap-owning types.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `std::move(x)` does:
   A) Moves x's data B) Casts x to an rvalue reference C) Deletes x D) Copies x
2. A forwarding reference is:
   A) Any `T&&` B) A deduced `T&&` (or `auto&&`) C) `const T&` D) `T&`
3. Reference collapsing: `T& &&` becomes:
   A) `T&&` B) `T&` C) `T` D) error
4. Only which collapses to `&&`?
   A) `& &` B) `& &&` C) `&& &` D) `&& &&`
5. `std::forward<T>(x)` with `T = U&` yields:
   A) rvalue B) lvalue C) const D) prvalue
6. A moved-from standard object is:
   A) Invalid B) Valid but unspecified C) Null D) Deleted
7. Move constructors should be:
   A) `virtual` B) `noexcept` C) `explicit` D) `const`
8. `return std::move(local);`:
   A) Optimal B) Disables NRVO C) Required D) Faster than return local
9. `std::move` on a `const std::string`:
   A) Moves it B) Binds to copy ctor (copies) C) Error D) UB
10. `void f(int&&)` can be called with:
    A) An lvalue B) `f(42)` C) `int a; f(a);` D) `const int`
11. In `template<class T> void f(T&& x)`, `f(a)` (a is `int` lvalue) deduces `T` =:
    A) `int` B) `int&` C) `int&&` D) `const int`
12. `const T&` binds to:
    A) Only lvalues B) Only rvalues C) Both D) Neither
13. Which enables `vector` to move (not copy) on growth?
    A) `const` B) `noexcept` move C) `explicit` D) `virtual`
14. An xvalue is produced by:
    A) `42` B) `a + b` C) `std::move(x)` D) A named variable
15. Inside `void f(T&& x)`, the expression `x` is:
    A) Always an rvalue B) An lvalue (it has a name) C) A prvalue D) const
16. Perfect forwarding requires:
    A) `std::move` B) `std::forward<T>` C) `const&` D) copies
17. Guaranteed copy elision (C++17) applies to:
    A) Named locals B) Returned prvalues C) All returns D) Parameters
18. Forwarding a value twice in one call:
    A) Is fine B) May use a moved-from value the second time C) Copies D) Is faster
19. A prvalue is:
    A) Named B) A nameless temporary C) Always const D) An lvalue
20. `auto&& r = expr;` is a:
    A) Copy B) Forwarding reference C) rvalue only D) const ref

### 17.2 Output Prediction (10)

Assume the tracing `Widget` prints `ctor`/`COPY`/`MOVE` as in Example 1.

1.
```cpp
Widget a; Widget b = a;
```
2.
```cpp
Widget a; Widget b = std::move(a);
```
3.
```cpp
Widget make(){ Widget w; return w; } int main(){ Widget x = make(); }
```
4.
```cpp
void take(Widget){} int main(){ Widget a; take(std::move(a)); }
```
5.
```cpp
#include <iostream>
void f(int&){std::cout<<"L";} void f(int&&){std::cout<<"R";}
template<class T> void w(T&&x){ f(std::forward<T>(x)); }
int main(){ int a=0; w(a); w(1); }
```
6.
```cpp
#include <iostream>
void f(int&){std::cout<<"L";} void f(int&&){std::cout<<"R";}
template<class T> void w(T&&x){ f(x); }   // no forward
int main(){ w(1); }
```
7.
```cpp
#include <string>
#include <iostream>
int main(){ std::string a="hi"; std::string b=std::move(a); std::cout<<a.size()<<b; }
```
8.
```cpp
#include <iostream>
struct S{ S(){} S(const S&){std::cout<<"c";} S(S&&)noexcept{std::cout<<"m";} };
int main(){ S a; S b=std::move(a); const S c; S d=std::move(c); }
```
9.
```cpp
#include <vector>
#include <iostream>
struct T{ T(int){} T(const T&){std::cout<<"c";} T(T&&)noexcept{std::cout<<"m";} };
int main(){ std::vector<T> v; v.reserve(1); v.emplace_back(1); v.emplace_back(2); }
```
10.
```cpp
#include <iostream>
template<class T> void g(T&&){ std::cout<<std::is_lvalue_reference_v<T>; }
int main(){ int a=0; std::cout<<std::boolalpha; g(a); g(0); }
```

### 17.3 Debugging (10)

1. A class steals a pointer in its move ctor but doesn't null the source → crash on destruction. Fix?
2. `return std::move(v);` in a factory is slower than expected. Fix?
3. A forwarding template calls `inner(x)` and always copies. Fix?
4. `std::move(constObj)` silently copies. Why, fix?
5. `void f(std::string&& s)` won't accept `f(name)` where `name` is a `std::string` variable. Why, and how to accept both?
6. Move ctor isn't `noexcept`; `vector` growth copies. Fix and explain.
7. `f(std::forward<T>(x), std::forward<T>(x))` corrupts data. Why?
8. A forwarding-reference constructor `template<class T> Widget(T&&)` breaks copy construction of `Widget`. Why, fix?
9. Using a `std::unique_ptr` after `std::move`ing it → null deref. Explain the state.
10. `auto x = std::move(v);` where you still need `v` afterward → bug. What's the moved-from guarantee?

### 17.4 Coding (10)

1. Write a `String` class with deep-copy copy ctor and O(1) `noexcept` move ctor; trace both.
2. Implement `swap(a,b)` using `std::move` (three moves) generically.
3. Implement `my_move(x)` from scratch (the `static_cast`).
4. Implement `my_forward<T>(x)` from scratch.
5. Write `make<T>(args...)` perfect-forwarding factory returning `T` by value.
6. Write a sink setter `set_name(std::string s)` that moves into a member.
7. Write a function template `wrap` that forwards a single argument to two *different* functions correctly (hint: you can only move once).
8. Demonstrate NRVO by returning a named local and showing no move/copy prints.
9. Write `emplace`-style `add(Args&&...)` for a small vector wrapper.
10. Write a move-only type (deleted copy) and show it can be returned and stored but not copied.

### 17.5 Advanced Coding (5)

1. Implement `std::vector`-like `push_back(const T&)` and `push_back(T&&)` overloads plus an `emplace_back(Args&&...)`; show which constructor each triggers.
2. Implement a `FunctionWrapper` that stores any callable via perfect forwarding and invokes it forwarding call arguments.
3. Implement `move_if_noexcept`-style logic: choose move vs copy based on `std::is_nothrow_move_constructible`.
4. Write a `ScopedResource` (RAII) that is move-only, `noexcept`-movable, and correctly transfers ownership; prove no double-free with a counter.
5. Implement `tuple`-style `forward_as_tuple(args...)` returning a tuple of references that forward categories, and explain the dangling-reference caveat.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Implement `make_unique` and explain every `&&` and `forward`." 
2. **(Bloomberg/HFT-style)** "Our `vector<Order>` reallocation is copying, not moving. Diagnose." *Expected: missing `noexcept` on move ctor.*
3. **(Meta-style)** "Explain why `return std::move(x)` in our factory hurt performance." *Expected: NRVO disabled.*
4. **(Systems-style)** "Design a move-only file-handle wrapper; what invariants must the move ctor preserve?" *Expected: null source, no double-close, noexcept.*
5. **(NVIDIA-style)** "A generic dispatcher forwards args to a kernel launcher; a subtle double-move corrupts data. Find it." *Expected: forwarding the same arg twice.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑D, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑C, 13‑B, 14‑C, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `ctor` then `COPY`.
2. `ctor` then `MOVE`.
3. `ctor` only (NRVO elides the move).
4. `ctor` then `MOVE`.
5. `LR` — `w(a)` lvalue→L, `w(1)` rvalue→R.
6. `L` — no `forward`, `x` is a named lvalue → L.
7. `0hi` — moved-from `a` is empty (size 0), `b` is `hi`.
8. `mc` — `S b=std::move(a)` → move (`m`); `S d=std::move(c)` where `c` is const → copy (`c`). Output `mc`.
9. (nothing printed) — `reserve(1)` then two `emplace_back`; the second triggers reallocation. With `noexcept` move, the existing 1 element is **moved** → prints `m`. Actually: first `emplace_back(1)` constructs in place (no c/m print from copy/move of existing), second reallocates and moves the 1 existing element → prints `m`. Output: `m`.
10. `truefalse` — `g(a)`: lvalue → `T=int&` → `is_lvalue_reference_v<T>`=true; `g(0)`: rvalue → `T=int` → false. Output `truefalse`.

**Debugging:**
1. Null the source's pointer (and reset size) in the move ctor so its destructor doesn't free the stolen buffer.
2. `return v;` — let NRVO elide; `std::move` disables it.
3. Inside the template `x` is a named lvalue; use `inner(std::forward<T>(x))`.
4. `std::move(const T)` → `const T&&`, which can't bind the (non-const) move ctor, so the copy ctor is chosen. Don't make the source `const` if you want to move.
5. `f(std::string&&)` only accepts rvalues; `name` is an lvalue. Provide a `const std::string&` overload (copy) too, or take by value + move, or use a forwarding template.
6. Add `noexcept` to the move ctor; `vector` uses `move_if_noexcept` and only moves when the move is `noexcept`.
7. The first `std::forward` may move `x`, leaving it moved-from for the second use. Forward each distinct argument once; don't forward the same one twice.
8. `template<class T> Widget(T&&)` is a *better match* than the copy ctor for non-const lvalue `Widget` arguments. Constrain it (e.g., `requires !std::is_same_v<std::decay_t<T>, Widget>`) so copies use the copy ctor.
9. A moved-from `unique_ptr` holds `nullptr`; dereferencing it is a null deref. It's valid to reassign/reset it.
10. Moved-from objects are valid but *unspecified*; you can't rely on `v`'s contents. If you need `v`, don't move it (copy, or move a different object).

**Coding (reference solutions):**

1.
```cpp
#include <cstring>
#include <iostream>
class String {
    char* p_; std::size_t n_;
public:
    String(const char* s){ n_=std::strlen(s); p_=new char[n_+1]; std::strcpy(p_,s); }
    ~String(){ delete[] p_; }
    String(const String& o): n_(o.n_){ p_=new char[n_+1]; std::strcpy(p_,o.p_); std::cout<<"copy\n"; }
    String(String&& o) noexcept: p_(o.p_), n_(o.n_){ o.p_=nullptr; o.n_=0; std::cout<<"move\n"; }
    const char* c_str() const { return p_ ? p_ : ""; }
};
int main(){ String a("hi"); String b=a; String c=std::move(a); std::cout<<c.c_str()<<'\n'; }
```
2.
```cpp
#include <utility>
template<class T> void my_swap(T& a, T& b){ T t=std::move(a); a=std::move(b); b=std::move(t); }
int main(){ int x=1,y=2; my_swap(x,y); }
```
3.
```cpp
#include <type_traits>
template<class T> constexpr std::remove_reference_t<T>&& my_move(T&& x) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(x);
}
int main(){ int a=5; int&& r=my_move(a); (void)r; }
```
4.
```cpp
#include <type_traits>
template<class T> constexpr T&& my_forward(std::remove_reference_t<T>& x) noexcept {
    return static_cast<T&&>(x);
}
int main(){}
```
5.
```cpp
#include <utility>
template<class T, class...A> T make(A&&... a){ return T(std::forward<A>(a)...); }
#include <string>
#include <iostream>
int main(){ auto s = make<std::string>(3,'x'); std::cout<<s<<'\n'; } // xxx
```
6.
```cpp
#include <string>
#include <utility>
struct Person{ std::string name; void set_name(std::string s){ name = std::move(s); } };
int main(){ Person p; p.set_name("Ada"); }
```
7.
```cpp
#include <utility>
#include <iostream>
void a(const std::string&){ std::cout<<"a\n"; }
void b(const std::string&){ std::cout<<"b\n"; }
template<class T> void wrap(T&& x){ a(x); b(std::forward<T>(x)); } // move only on the LAST use
int main(){ wrap(std::string("hi")); }
```
8.
```cpp
#include <vector>
#include <iostream>
struct Tr{ Tr(){} Tr(const Tr&){std::cout<<"c";} Tr(Tr&&)noexcept{std::cout<<"m";} };
Tr make(){ Tr t; return t; }   // NRVO
int main(){ Tr x=make(); (void)x; std::cout<<"done\n"; } // likely just "done"
```
9.
```cpp
#include <vector>
#include <utility>
template<class T> struct SmallVec{
    std::vector<T> d;
    template<class...A> void add(A&&... a){ d.emplace_back(std::forward<A>(a)...); }
};
int main(){ SmallVec<std::pair<int,int>> v; v.add(1,2); }
```
10.
```cpp
#include <memory>
#include <iostream>
struct MoveOnly{
    std::unique_ptr<int> p;
    MoveOnly(int v): p(std::make_unique<int>(v)) {}
    MoveOnly(MoveOnly&&) noexcept = default;
    MoveOnly(const MoveOnly&) = delete;
};
MoveOnly make(){ return MoveOnly(42); }
int main(){ MoveOnly m = make(); std::cout<<*m.p<<'\n'; /* MoveOnly c = m; // ERROR */ }
```

**Advanced (reference sketches):**

1.
```cpp
#include <vector>
#include <utility>
#include <iostream>
template<class T> struct Vec {
    std::vector<T> d;
    void push_back(const T& x){ std::cout<<"copy pb\n"; d.push_back(x); }
    void push_back(T&& x){ std::cout<<"move pb\n"; d.push_back(std::move(x)); }
    template<class...A> void emplace_back(A&&... a){ d.emplace_back(std::forward<A>(a)...); }
};
int main(){ Vec<std::string> v; std::string s="hi"; v.push_back(s); v.push_back(std::string("x")); v.emplace_back(3,'z'); }
```
2.
```cpp
#include <utility>
#include <iostream>
template<class F> struct FunctionWrapper {
    F f;
    template<class G> explicit FunctionWrapper(G&& g): f(std::forward<G>(g)) {}
    template<class...A> decltype(auto) operator()(A&&... a){ return f(std::forward<A>(a)...); }
};
template<class G> FunctionWrapper(G) -> FunctionWrapper<G>;
int main(){ FunctionWrapper w{[](int x,int y){ return x+y; }}; std::cout<<w(2,3)<<'\n'; }
```
3.
```cpp
#include <type_traits>
#include <utility>
template<class T> decltype(auto) transfer(T& x){
    if constexpr(std::is_nothrow_move_constructible_v<T>) return std::move(x);
    else return x;   // copy
}
int main(){}
```
4.
```cpp
#include <iostream>
struct ScopedResource {
    int id; static int live;
    explicit ScopedResource(int i): id(i){ ++live; }
    ~ScopedResource(){ if(id!=-1) --live; }
    ScopedResource(ScopedResource&& o) noexcept: id(o.id){ o.id=-1; }
    ScopedResource(const ScopedResource&) = delete;
};
int ScopedResource::live = 0;
ScopedResource make(){ return ScopedResource(1); }
int main(){ { auto r = make(); std::cout<<ScopedResource::live<<'\n'; } std::cout<<ScopedResource::live<<'\n'; }
// prints 1 then 0 — no double-decrement
```
5.
```cpp
#include <tuple>
#include <utility>
template<class...A> auto fwd_as_tuple(A&&... a){ return std::forward_as_tuple(std::forward<A>(a)...); }
// Caveat: the returned tuple holds references; if the arguments are temporaries,
// those references DANGLE once the full expression ends. Use only within the same expression.
int main(){ int x=1; auto t = fwd_as_tuple(x, 2); (void)t; }
```

---

## 18. Memory Tricks

- **"`move` doesn't move — it marks."** It's a cast; the move ctor does the work.
- **"`forward` = conditional cast; `move` = unconditional cast."**
- **"Deduced `T&&` = forwarding; concrete `T&&` = rvalue ref."**
- **"Any `&` wins" — reference collapsing.** Only `&& &&` → `&&`.
- **"Named things are lvalues"** — even an `x` of type `T&&` is an lvalue inside the function.
- **"`noexcept` your moves or `vector` copies."**
- **"`return local;` not `return std::move(local);`"** — trust RVO.
- **"Moved-from = valid but unspecified."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Every expression has a **value category**: **lvalues** have a name/address, **prvalues** are nameless temporaries, **xvalues** are expiring glvalues (e.g., `std::move(x)`); rvalues (prvalue ∪ xvalue) are *movable-from*. **Move semantics** transfer a type's internal resources instead of copying them — O(1) pointer-stealing vs O(n) duplication — implemented in the **move constructor/assignment** (`T&&` parameters) that leave the source **valid but unspecified**. **`std::move` does not move**; it's a `static_cast` to rvalue that *marks* an object movable — the move constructor does the actual work (and silently copies if no move ctor exists). **Forwarding references** are the deduced `T&&` (or `auto&&`) form; via **reference collapsing** (`& &`, `& &&`, `&& &` → `&`; only `&& &&` → `&&`), a single `T&&` parameter records whether the caller passed an lvalue (`T=U&`) or rvalue (`T=U`). **`std::forward<T>`** is a *conditional* cast that restores that original category, enabling **perfect forwarding** (`make`, `emplace`): forward each argument exactly once with `std::forward<Args>(args)...`. Declare move ops **`noexcept`** (containers move only then); **don't `std::move` a return** (it disables NRVO); and don't `std::move` a `const` object (it copies). Copy elision (guaranteed RVO for prvalues in C++17) can skip moves entirely.

**Pointer-based recap:**
- → **Value categories**: lvalue (named), prvalue (temp), xvalue (`std::move`d); rvalue = movable-from.
- → **`T&`** binds lvalues; **`const T&`** binds anything; **`T&&`** binds rvalues.
- → **Move** = steal resources (O(1)), leave source valid-but-unspecified; write move ctor/assign `noexcept`.
- → **`std::move`** = *unconditional* cast to rvalue (marks movable; doesn't move).
- → **Forwarding reference** = deduced `T&&`/`auto&&`; binds both; `T=U&` (lvalue) or `T=U` (rvalue).
- → **Reference collapsing**: any `&` → `&`; only `&& &&` → `&&`.
- → **`std::forward<T>`** = *conditional* cast; restores caller's category → perfect forwarding.
- → **Factory**: `template<class T,class...A> ... T(std::forward<A>(a)...)`.
- → **`noexcept` moves** or `vector` copies on growth; **`return local;`** (not `std::move`); don't move `const`.
- → **Named things are lvalues**; forward each argument once; moved-from = valid but unspecified.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────── MOVE & PERFECT FORWARDING CHEAT SHEET ────────────┐
│ VALUE CATEGORIES:                                              │
│   lvalue  = has name/address       (a, arr[i], *p)            │
│   prvalue = nameless temporary     (42, a+b, foo())           │
│   xvalue  = expiring glvalue       (std::move(x), T&& return) │
│   glvalue = lvalue|xvalue ; rvalue = prvalue|xvalue (movable) │
│                                                                │
│ REFERENCES:  T& (lvalues) | const T& (anything) | T&& (rvalues)│
│                                                                │
│ std::move(x)     = static_cast<T&&>(x)  → ALWAYS rvalue        │
│ std::forward<T>(x)= static_cast<T&&>(x) → CONDITIONAL:         │
│    T=U&  (lvalue passed) → lvalue (copy)                       │
│    T=U   (rvalue passed) → rvalue (move)                       │
│                                                                │
│ FORWARDING REF: deduced T&& (or auto&&) — binds lvalue&rvalue  │
│   f(lvalue): T=U&  → T&&=U&   ;  f(rvalue): T=U → T&&=U&&      │
│ REFERENCE COLLAPSING: & & , & && , && & → & ; only && && → && │
│                                                                │
│ PERFECT FORWARDING FACTORY:                                    │
│   template<class T,class...A>                                  │
│   T make(A&&...a){ return T(std::forward<A>(a)...); }          │
│                                                                │
│ RULES:                                                         │
│  • move ctor/assign → noexcept (else vector COPIES on grow)    │
│  • return local;  NOT  return std::move(local);  (NRVO)        │
│  • don't std::move a const object (copies)                     │
│  • forward each arg ONCE; named vars are lvalues               │
│  • moved-from = valid but unspecified                          │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp -o f      │
└──────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- `std::move` **casts** to rvalue (marks movable); the **move ctor** moves.
- **Forwarding reference** = deduced `T&&`; binds lvalues and rvalues.
- **Reference collapsing**: only `&& &&` → `&&`; everything else → `&`.
- `std::forward<T>` = conditional cast that preserves the caller's value category.
- Make moves **`noexcept`**; `vector` moves on growth only then.
- `return local;` (never `return std::move(local);`) — trust RVO/NRVO.

---

*End of Chapter 35. Next: [Chapter 36 — `noexcept`, `constexpr`, and Modern Idioms](ch36-noexcept-constexpr-idioms.md).*
