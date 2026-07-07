# Chapter 27 — Lambdas & the Functional Library

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S6 STL | **Week:** 4 | **Prerequisites:** Ch 06/10 (Classes, `operator()`), Ch 11 (Copy/Move), Ch 14 (References & value categories), Ch 22/26 (Iterators & algorithms — the main consumers of lambdas).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Callables: the big picture
   - 4.2 Function objects (functors)
   - 4.3 Lambda anatomy
   - 4.4 Capture: by value, by reference, `this`, init-capture
   - 4.5 What a lambda *is* (the closure type)
   - 4.6 `mutable`, return types, and `constexpr`/`consteval` lambdas
   - 4.7 Generic lambdas & templated lambdas (C++14/20)
   - 4.8 `std::function` — type erasure
   - 4.9 Function pointers vs lambdas vs `std::function`
   - 4.10 `std::bind`, `std::mem_fn`, and why lambdas usually win
   - 4.11 Standard function objects (`std::less`, `std::plus`, transparent operators)
   - 4.12 Dangling captures & lifetime hazards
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

- Define a **callable** and distinguish function pointers, **functors (function objects)**, **lambdas**, and `std::function`.
- Read and write **lambda expressions**, including the full grammar: captures, parameters, `mutable`, `noexcept`, trailing return type, body.
- Explain each **capture mode** (`[=]`, `[&]`, `[x]`, `[&x]`, `[this]`, `[*this]`, `[x = expr]`) and its lifetime implications.
- Explain that a lambda is **syntactic sugar for a compiler-generated closure class** with `operator()`, and what its members are.
- Use **generic lambdas** (`auto` params, C++14) and **templated lambdas** (C++20).
- Explain **`std::function`** as type erasure, its heap-allocation/overhead trade-offs, and when to use it vs `auto`/templates.
- Contrast **function pointer vs lambda vs `std::function`** on capture, overhead, and inlinability.
- Use standard function objects (`std::less`, `std::plus`, transparent `std::less<>`), and know why lambdas replaced `std::bind`.
- Identify and fix **dangling-capture** bugs (capturing references/`this` that outlive the source).

---

## 2. Prerequisites

- **`operator()` (Ch 10):** a lambda is an object with an overloaded call operator; functors are the manual version.
- **Copy/Move (Ch 11):** captures are stored as members; by-value captures copy (or move via init-capture).
- **References & value categories (Ch 14):** by-reference capture stores references — the source of dangling bugs; init-capture can move.
- **Algorithms & iterators (Ch 22/26):** lambdas are overwhelmingly used as predicates/comparators there. We reference those but keep examples self-contained.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Algorithms like `sort`, `find_if`, and `for_each` need you to supply **behavior** — "how to compare," "what counts as a match," "what to do with each element." Before C++11 you had to write a separate named **functor struct** (verbose, far from the call site) or a free function (can't capture local state). **Lambdas** let you write a small, anonymous function **inline, right where it's used**, and **capture** surrounding local variables. They make "pass behavior as an argument" ergonomic.

### Analogy: sticky notes vs formal memos

- A **free function** is like a **company-wide policy document** — formal, defined somewhere central, reusable, but heavy to create for a one-off.
- A **functor struct** is like a **custom form** you design, fill in, and file — powerful (can hold state) but bureaucratic.
- A **lambda** is a **sticky note** you jot right on the task: "for each of these, do *this*." It's local, disposable, and can reference things on your desk (**capture**). If you write "use the value on my desk *right now*" (by value) it copies the number down; if you write "use whatever is on my desk *when you get to it*" (by reference) and your desk gets cleared first, the note points at nothing (**dangling**).

### `std::function` = a universal envelope

Different callables have different types (each lambda is its own unique type!). Sometimes you need a **single type** that can hold *any* callable with a given signature — to store in a container, return from a function, or use as a callback member. **`std::function<int(int)>`** is that universal envelope: it hides ("erases") the concrete callable type behind a uniform interface, at the cost of some overhead.

---

## 4. Complete Explanation (Theory)

### 4.1 Callables: the big picture

A **callable** is anything you can invoke with `f(args...)`. C++ has several kinds:

| Callable | Holds state? | Own type | Inlinable? | Overhead |
|----------|:-----------:|:--------:|:----------:|----------|
| **Function pointer** | no | `R(*)(Args)` | usually not (indirect) | pointer-size, indirect call |
| **Functor (struct with `operator()`)** | yes (members) | named class | yes | zero (if inlined) |
| **Lambda** | yes (captures) | unique unnamed class | yes | zero (if inlined) |
| **`std::function<R(Args)>`** | yes (wraps any) | fixed wrapper type | no (type-erased) | possible heap alloc + indirect call |

A lambda is essentially a **compiler-written functor**. `std::function` is a **wrapper** that can hold any of the above sharing a signature.

### 4.2 Function objects (functors)

A **functor** is a class that overloads `operator()`, so its instances behave like functions but can carry state:

```cpp
struct MultiplyBy {
    int factor;                                   // state
    int operator()(int x) const { return x * factor; }
};

MultiplyBy times3{3};
int y = times3(10);                               // 30 — called like a function
```

Functors were the pre-C++11 way to pass stateful behavior to algorithms. Lambdas generate exactly this kind of class for you.

### 4.3 Lambda anatomy

Full grammar:

```cpp
[capture](params) specifiers -> ReturnType { body }
```

```cpp
auto add = [](int a, int b) { return a + b; };            // minimal
auto f   = [factor](int x) mutable noexcept -> long {      // full
    factor *= 2;                                           // mutable allows this
    return static_cast<long>(x) * factor;
};
```

Parts:
- **`[capture]`** — which surrounding variables the lambda can use, and how (by value/reference). Required (may be empty `[]`).
- **`(params)`** — parameters (optional if none; `()` can be omitted when empty and no specifiers).
- **specifiers** — `mutable`, `constexpr`, `consteval`, `noexcept`, attributes.
- **`-> ReturnType`** — optional trailing return type (usually deduced).
- **`{ body }`** — the code.

### 4.4 Capture: by value, by reference, `this`, init-capture

Captures bring outer local variables into the lambda:

| Capture | Meaning |
|---------|---------|
| `[]` | capture nothing |
| `[x]` | capture `x` **by value** (a copy stored in the closure) |
| `[&x]` | capture `x` **by reference** (a reference stored — beware lifetime) |
| `[=]` | capture all used variables **by value** (default-copy) |
| `[&]` | capture all used variables **by reference** |
| `[=, &x]` | all by value **except** `x` by reference |
| `[&, x]` | all by reference **except** `x` by value |
| `[this]` | capture the enclosing object's `this` **pointer** (access members; by reference to the object) |
| `[*this]` | capture a **copy of the enclosing object** (C++17) |
| `[x = expr]` | **init-capture** (C++14): create a new closure member `x` initialized from `expr` (enables **move** capture) |

**By value** copies at the point the lambda is *created* (frozen snapshot). **By reference** binds to the variable — reflects later changes but **dangles** if the variable dies before the lambda is called. **Init-capture** lets you move (`[p = std::move(ptr)]`) or compute a captured value.

> **Danger:** `[&]` and `[this]` are the most common source of dangling-callable bugs — especially when the lambda outlives the current scope (stored in a container, returned, or run on another thread later). Prefer `[=]`/`[*this]` or explicit by-value captures for lambdas that escape.

### 4.5 What a lambda *is* (the closure type)

A lambda expression creates a **unique, unnamed class type** (the **closure type**) and an object of it (the **closure object**). Conceptually:

```cpp
int factor = 3;
auto f = [factor](int x){ return x * factor; };

// The compiler generates approximately:
class __lambda_42 {
    int factor;                                   // captured by value → member
public:
    __lambda_42(int f) : factor(f) {}
    int operator()(int x) const { return x * factor; }  // const because not mutable
};
auto f = __lambda_42{factor};
```

Key facts:
- **Each lambda has a distinct type** — even two identical lambdas have different types. That's why you store them with `auto` (you can't spell the type) and why `std::function` exists (to unify types).
- **Captures become data members.** By-value → value members; by-reference → reference members.
- **`operator()` is `const` by default** (hence you can't modify by-value captures unless `mutable`).
- A **capture-less lambda** is convertible to a plain **function pointer** (since it has no state).

### 4.6 `mutable`, return types, and `constexpr`/`consteval` lambdas

- **`mutable`** removes the `const` from `operator()`, letting the lambda modify its **by-value captures** (a per-closure mutable copy). It does **not** affect by-reference captures (those modify the original). Rarely needed.
- **Return type** is deduced from `return` statements (like `auto`). Use a **trailing return type** `-> T` when deduction is ambiguous or you want a specific type (e.g., to force `double`).
- **`constexpr` lambdas** (C++17) can run at compile time if their body is a constant expression (implicitly `constexpr` when possible). **`consteval` lambdas** (C++20) must run at compile time.

```cpp
auto square = [](int x) constexpr { return x * x; };
static_assert(square(5) == 25);
```

### 4.7 Generic lambdas & templated lambdas (C++14/20)

- **Generic lambda (C++14):** use `auto` for parameters → the closure's `operator()` becomes a **template**:

```cpp
auto add = [](auto a, auto b){ return a + b; };
add(1, 2);        // ints
add(1.5, 2.5);    // doubles
add(std::string("a"), std::string("b"));  // strings
```

- **Templated lambda (C++20):** explicit template parameters for precise control:

```cpp
auto first = []<class T>(const std::vector<T>& v){ return v.front(); };
```

Generic lambdas are how you write reusable, type-agnostic behavior inline (very common with ranges/algorithms).

### 4.8 `std::function` — type erasure

`std::function<R(Args...)>` is a **polymorphic wrapper** that can store, copy, and invoke **any** callable matching the signature `R(Args...)` — function pointers, lambdas (with any captures), functors, bound expressions:

```cpp
#include <functional>
std::function<int(int)> f;
f = [](int x){ return x + 1; };        // holds a lambda
f = std::negate<int>{};                 // holds a functor
int (*fp)(int) = /*...*/;               // holds a function pointer
```

This is **type erasure**: the concrete type is hidden behind a uniform interface (like an abstract base). Costs:
- **Possible heap allocation** for the stored callable if it's larger than the internal small-object buffer (small captures often fit inline).
- **Indirect call** (through a vtable-like mechanism) → not inlinable → slower than a raw lambda.
- **Copyable** (unlike a move-only lambda) requires the stored callable be copyable.

Use `std::function` when you need a **named, uniform type**: storing heterogeneous callbacks in a container, a class member callback, a plugin interface, or a function returning "some callable." Otherwise prefer `auto` (for locals) or a template parameter (for parameters) to keep it inlinable and allocation-free.

### 4.9 Function pointers vs lambdas vs `std::function`

| Aspect | Function pointer | Lambda (via `auto`/template) | `std::function` |
|--------|------------------|------------------------------|-----------------|
| Can capture state? | **No** | **Yes** | Yes (wraps anything) |
| Type | fixed `R(*)(Args)` | unique per lambda (unspellable) | fixed `std::function<R(Args)>` |
| Inlinable? | rarely | **yes** (compiler sees concrete type) | no (type-erased) |
| Overhead | indirect call | **zero** (if inlined) | heap alloc (maybe) + indirect call |
| Store in a container of one type? | yes | no (each type differs) → use `std::function` | **yes** |
| Convert from capture-less lambda? | yes | — | yes |

Rule: **template parameter or `auto` for maximum speed; `std::function` only when you truly need a single concrete type.**

### 4.10 `std::bind`, `std::mem_fn`, and why lambdas usually win

- **`std::bind`** (C++11) creates a callable by binding arguments/placeholders to a function: `auto g = std::bind(f, 42, std::placeholders::_1);`. It predates good lambda support.
- **`std::mem_fn`** wraps a member function as a callable: `auto m = std::mem_fn(&Widget::area);` then `m(widget)`.
- **Modern guidance:** prefer **lambdas** over `std::bind` — they're clearer, easier for the compiler to inline, avoid `bind`'s confusing placeholder/nested-bind semantics, and support move-capture (`[p=std::move(ptr)]`). `std::bind` is largely legacy. `std::mem_fn` is still handy occasionally, but `[](Widget& w){ return w.area(); }` is usually just as clear.

### 4.11 Standard function objects

`<functional>` provides ready-made functors:

| Category | Objects |
|----------|---------|
| Arithmetic | `plus`, `minus`, `multiplies`, `divides`, `modulus`, `negate` |
| Comparison | `equal_to`, `not_equal_to`, `less`, `greater`, `less_equal`, `greater_equal` |
| Logical | `logical_and`, `logical_or`, `logical_not` |
| Bitwise | `bit_and`, `bit_or`, `bit_xor` |

Used as comparators/operations: `std::sort(v.begin(), v.end(), std::greater<int>{});`, `std::accumulate(..., std::multiplies<int>{})`.

**Transparent operators (C++14):** `std::less<>` (empty angle brackets) is a **transparent comparator** — it deduces argument types and enables **heterogeneous lookup** (e.g., searching a `std::set<std::string, std::less<>>` with a `string_view` key without constructing a `std::string`). Prefer `std::less<>` over `std::less<T>` in generic contexts.

### 4.12 Dangling captures & lifetime hazards

The #1 lambda bug: a lambda that **outlives** what it captured by reference.

```cpp
std::function<int()> make_counter_BAD() {
    int count = 0;
    return [&]() { return ++count; };   // BUG: count dies when function returns
}                                        // returned lambda references dead 'count'
```

The returned lambda holds a reference to `count`, which is destroyed when `make_counter_BAD` returns → **dangling** → UB. Fixes: capture by value `[count]` (or better, init-capture `[count]() mutable { return ++count; }`).

Same hazard with **`[this]`**: if the lambda (e.g., a callback or async task) outlives the object, `this` dangles. Use `[*this]` (C++17, copies the object) or capture the specific members by value, or manage lifetime with `shared_ptr` + `weak_ptr`.

**Rule of thumb:** for lambdas that **escape the current scope** (stored, returned, deferred, threaded), capture **by value**; for immediate use within the same scope (passing to `sort`/`for_each` that run right now), by reference `[&]` is fine and cheap.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Lambda → closure class

```text
   int factor = 3;
   auto f = [factor](int x){ return x*factor; };

   compiler generates:
   ┌──────────────── closure type __lambdaN ───────────────┐
   │ data member:  int factor;   // captured BY VALUE       │
   │ int operator()(int x) const { return x * factor; }     │
   └────────────────────────────────────────────────────────┘
   f = __lambdaN{ .factor = 3 };   // a real object with state
   f(10) → operator()(10) → 30
```

### 5.2 Capture modes (snapshot vs live link)

```text
   int a = 1;
   auto byVal = [a]{ return a; };   // stores COPY of a (frozen = 1)
   auto byRef = [&a]{ return a; };  // stores REFERENCE to a (live)
   a = 99;
   byVal();  // 1   (snapshot at capture time)
   byRef();  // 99  (reads current a)   ← dangles if a dies first!
```

### 5.3 Three callables' memory & call model

```text
   FUNCTION POINTER:   [ addr ] ──indirect call──► code   (no state)
   LAMBDA (auto):      [ captures inline ] ──direct/inlined call──► code (zero overhead)
   std::function:      ┌─────────────────────────────┐
                       │ small-buffer OR heap ptr ───────► [ stored callable ]
                       │ vtable-like invoker ────────────► indirect call (not inlined)
                       └─────────────────────────────┘
```

### 5.4 Dangling capture by reference

```text
   std::function<int()> f;
   {
       int local = 5;
       f = [&local]{ return local; };   // f stores &local
   }  // local DESTROYED here
   f();  // reads freed memory → UB  (dangling reference capture)
```

### 5.5 `std::function` type erasure vs template

```text
   template<class F> void run(F f){ f(); }   // F = exact type → INLINED, no alloc
   void run(std::function<void()> f){ f(); } // erased → maybe heap + indirect call
```

---

## 6. Syntax Reference

```cpp
#include <functional>
#include <vector>
#include <algorithm>
#include <memory>
#include <iostream>

// --- basic lambdas ---
auto id     = [](int x){ return x; };
auto add    = [](int a, int b){ return a + b; };
auto noArgs = []{ return 42; };                     // () optional when empty

// --- captures ---
int a = 1, b = 2;
auto byVal   = [a]{ return a; };            // copy
auto byRef   = [&b]{ return b; };           // reference
auto allVal  = [=]{ return a + b; };        // all by value
auto allRef  = [&]{ return a + b; };        // all by reference
auto mixed   = [=, &b]{ return a + b; };    // a by value, b by reference
auto initCap = [x = a + 10]{ return x; };   // init-capture (C++14)
auto moveCap = [p = std::make_unique<int>(7)]{ return *p; }; // move-capture

// --- specifiers ---
auto m  = [n = 0]() mutable { return ++n; };        // mutable: modify by-value capture
auto ne = [](int x) noexcept { return x; };
auto rt = [](int x) -> double { return x / 2.0; };  // explicit return type
auto ce = [](int x) constexpr { return x * x; };    // constexpr lambda (C++17)

// --- generic & templated ---
auto gadd = [](auto x, auto y){ return x + y; };                 // C++14
auto gfront = []<class T>(const std::vector<T>& v){ return v.front(); }; // C++20

// --- capturing this ---
struct Widget {
    int value = 10;
    auto getReader()       { return [this]{ return value; }; }   // shares object
    auto getReaderSafe()   { return [*this]{ return value; }; }  // copies object (C++17)
};

// --- std::function ---
std::function<int(int)> f = [](int x){ return x + 1; };
f = std::negate<int>{};                     // reassign to a functor
std::vector<std::function<void()>> callbacks;   // heterogeneous callables

// --- standard function objects ---
std::vector<int> v{3,1,2};
std::sort(v.begin(), v.end(), std::greater<int>{});   // descending
std::sort(v.begin(), v.end(), std::greater<>{});      // transparent (C++14)

// --- mem_fn / bind (legacy; prefer lambdas) ---
auto area = std::mem_fn(&Widget::value);              // returns value member (here)
using namespace std::placeholders;
auto add10 = std::bind(add, 10, _1);                 // add10(x) == add(10, x)
auto add10_lambda = [](int x){ return add(10, x); }; // preferred
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Lambdas as predicates/comparators (the main use)

```cpp
// ex1_predicates.cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v{5, 2, 8, 1, 9, 3};

    // comparator: sort descending
    std::sort(v.begin(), v.end(), [](int a, int b){ return a > b; });
    std::cout << "sorted desc:"; for(int x:v) std::cout<<' '<<x; std::cout<<'\n';

    // predicate: count elements > 4
    auto big = std::count_if(v.begin(), v.end(), [](int x){ return x > 4; });
    std::cout << "count > 4: " << big << '\n';

    // predicate with captured threshold
    int threshold = 3;
    auto small = std::count_if(v.begin(), v.end(),
                               [threshold](int x){ return x < threshold; });
    std::cout << "count < " << threshold << ": " << small << '\n';
}
```

```text
sorted desc: 9 8 5 3 2 1
count > 4: 3
count < 3: 2
```

### Example 2 — Capture by value vs by reference (snapshot vs live)

```cpp
// ex2_capture.cpp
#include <iostream>

int main() {
    int x = 10;
    auto byValue = [x]{ return x; };   // snapshot: 10
    auto byRef   = [&x]{ return x; };  // live link to x

    x = 99;                            // change AFTER creating both

    std::cout << "byValue() = " << byValue() << '\n';  // 10 (frozen)
    std::cout << "byRef()   = " << byRef()   << '\n';  // 99 (current)
}
```

```text
byValue() = 10
byRef()   = 99
```

### Example 3 — `mutable` and a stateful counter lambda

```cpp
// ex3_mutable.cpp
#include <iostream>

int main() {
    auto counter = [count = 0]() mutable { return ++count; };  // init-capture + mutable
    std::cout << counter() << counter() << counter() << '\n';   // 123

    // A copy has its OWN independent state:
    auto c2 = counter;   // copies current count (3)
    std::cout << "counter: " << counter() << " c2: " << c2() << '\n'; // 4  4
}
```

```text
123
counter: 4 c2: 4
```

Each closure object owns its captured state; copying the closure copies the state.

### Example 4 — Generic lambda + `std::function` storage

```cpp
// ex4_generic_function.cpp
#include <functional>
#include <vector>
#include <string>
#include <iostream>

int main() {
    auto add = [](auto a, auto b){ return a + b; };   // generic (C++14)
    std::cout << add(1, 2) << ' ' << add(1.5, 2.5) << ' '
              << add(std::string("foo"), std::string("bar")) << '\n';

    // Heterogeneous callbacks unified by std::function:
    std::vector<std::function<int(int)>> ops{
        [](int x){ return x + 1; },
        [](int x){ return x * 2; },
        [](int x){ return x * x; },
    };
    int val = 5;
    for (auto& op : ops) std::cout << op(val) << ' ';
    std::cout << '\n';
}
```

```text
3 4 foobar
6 10 25
```

`std::function<int(int)>` lets three differently-typed lambdas live in one vector.

### Example 5 — The dangling-capture bug and its fix

```cpp
// ex5_dangling.cpp
#include <functional>
#include <iostream>

// BAD: returns a lambda capturing a local by reference (dangles).
std::function<int()> makeBad() {
    int count = 0;
    return [&count]{ return ++count; };   // count dies at return → UB if called
}

// GOOD: capture by value (init-capture keeps its own state).
std::function<int()> makeGood() {
    return [count = 0]() mutable { return ++count; };
}

int main() {
    auto good = makeGood();
    std::cout << good() << good() << good() << '\n';  // 123 (safe)

    // auto bad = makeBad(); bad();  // would be UB — don't do this
    std::cout << "good is safe because it owns its state\n";
}
```

```text
123
good is safe because it owns its state
```

`makeGood` owns `count` inside the closure; `makeBad` would reference a destroyed local.

### Example 6 — Functor vs lambda equivalence + `std::function` overhead intuition

```cpp
// ex6_functor_vs_lambda.cpp
#include <functional>
#include <iostream>

struct MultiplyBy {                 // hand-written functor
    int factor;
    int operator()(int x) const { return x * factor; }
};

int main() {
    MultiplyBy times3{3};
    auto times3_lambda = [factor = 3](int x){ return x * factor; };

    std::cout << times3(10) << ' ' << times3_lambda(10) << '\n';  // 30 30

    // Both fit in a std::function<int(int)>:
    std::function<int(int)> f1 = times3;
    std::function<int(int)> f2 = times3_lambda;
    std::cout << f1(5) << ' ' << f2(5) << '\n';                   // 15 15

    // sizeof shows lambda ~ its captures; std::function is larger (SBO + invoker)
    std::cout << "sizeof lambda=" << sizeof(times3_lambda)
              << " sizeof function=" << sizeof(f2) << '\n';
}
```

```text
30 30
15 15
sizeof lambda=4 sizeof function=32
```

The lambda is just its captured `int` (4 bytes); `std::function` is much larger (small-object buffer + type-erasure machinery), illustrating the overhead trade-off.

### Example 7 — Capturing `this` safely with `[*this]` (C++17)

```cpp
// ex7_this.cpp
#include <functional>
#include <iostream>

struct Config {
    int level = 7;
    // returns a callable that reads a COPY of the object → safe even if Config dies
    std::function<int()> reader() const { return [*this]{ return level; }; }
};

int main() {
    std::function<int()> r;
    {
        Config c{42};
        r = c.reader();     // [*this] copied the Config into the closure
    }                       // c destroyed here
    std::cout << "level = " << r() << '\n';   // 42 — safe (copy survives)
}
```

```text
level = 42
```

`[*this]` copies the whole object into the closure, so the callback is safe after the original is gone — contrast with `[this]`, which would dangle.

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 3's** `auto counter = [count = 0]() mutable { return ++count; };` and its calls.

**Step 1 — Lambda creation (compile time → object at runtime).** The compiler generates a closure class roughly:

```cpp
class __counter {
    int count;                                  // from init-capture [count = 0]
public:
    __counter() : count(0) {}
    int operator()() { return ++count; }        // NON-const because 'mutable'
};
```

`auto counter = __counter{};` creates one closure object with `count == 0`. Because of `mutable`, `operator()` is **non-const**, so it may modify the member `count`.

**Step 2 — `counter()` first call.** Invokes `operator()`: `++count` makes `count == 1`, returns `1`.

**Step 3 — `counter()` second call.** Same object, `count` is now `1` → `++count` → `2`, returns `2`.

**Step 4 — `counter()` third call.** `count` `2 → 3`, returns `3`. So the printed line is `123`.

**Step 5 — `auto c2 = counter;`.** This **copies the closure object**, including its current `count == 3`. Now `counter.count == 3` and `c2.count == 3`, independent.

**Step 6 — `counter()`** → `3 → 4`, returns `4`. **`c2()`** → its own `3 → 4`, returns `4`. Printed: `counter: 4 c2: 4`.

**Key observations:**
- The lambda is a genuine **object with a data member**, not magic. `mutable` merely removed `const` so it can mutate its own copy of `count`.
- **Copying the closure copies its state** — `c2` didn't share `counter`'s counter; it forked it.
- Had we written `[&count]` capturing an outer `count`, both closures would share and modify the *same* external variable (and dangle if it died). The init-capture `[count = 0]` gave the closure **ownership** of its state — safe to return and copy.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/14/17/20) |
|--------|-------------------|--------------------------|
| Passing behavior | functor structs / free functions | **lambdas** (C++11) — inline, capturing |
| Binding arguments | `std::bind1st`/`bind2nd` / `std::bind` (C++11) | lambdas (clearer, inlinable, move-capture) |
| Move into a callable | not possible | **init-capture** `[p = std::move(x)]` (C++14) |
| Generic behavior | template functors | **generic lambdas** `auto` params (C++14); templated lambdas (C++20) |
| Capturing the object | `this` only (pointer) | `[*this]` copies the object (C++17) |
| Compile-time callables | none | `constexpr` (C++17) / `consteval` (C++20) lambdas |
| Transparent comparators | `std::less<T>` only | `std::less<>` heterogeneous lookup (C++14) |
| Storing any callable | custom type erasure | `std::function` (C++11) |

```cpp
// Legacy: sort descending needed a functor or std::greater
std::sort(v.begin(), v.end(), std::greater<int>());

// Modern: inline lambda, or generic std::greater<>
std::sort(v.begin(), v.end(), [](int a, int b){ return a > b; });
```

`std::bind` is effectively **superseded by lambdas**; init-capture (C++14) and `[*this]` (C++17) closed lambdas' remaining gaps.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Anonymous functions | lambdas (closures) | function pointers only | lambda expressions (SAM interfaces) | closures (`|x| ...`) | `lambda`/`def` closures |
| Capture model | explicit `[=]`/`[&]`/init | none | captures effectively-final locals (by value) | `move`/borrow (checked) | by reference (late binding) |
| Each lambda's type | **unique unnamed class** | `R(*)(Args)` | functional interface type | unique anonymous type | function object |
| Type-erased holder | `std::function` | function pointer | `Function<T,R>` interface | `Box<dyn Fn>` | any callable (`Callable`) |
| Inlinable / zero-cost | **yes** (via templates/auto) | yes | JIT-dependent | yes (static dispatch) | no (interpreted) |
| Dangling capture risk | **yes** (`[&]`, `this`) | N/A | prevented (effectively-final, GC) | prevented (borrow checker) | closes over variable, not value (late-binding gotcha) |
| Move capture | `[p = std::move(x)]` | N/A | no | `move` closures | N/A (GC) |

**Big picture:** C++ gives the most **explicit, zero-cost** closures — you control capture mode and pay nothing when inlined — but you also own the **lifetime footgun** that Java's GC + effectively-final rule and Rust's borrow checker eliminate. `std::function` ≈ Java's `Function`/Rust's `Box<dyn Fn>`/Python's generic callable, all trading inlining for a uniform type. Python's famous late-binding closure bug (capturing the variable, not its value) is the mirror image of C++'s reference-capture hazard.

---

## 11. Compiler Behavior & Memory Implications

- **A lambda is a class; its `sizeof` equals the total size of its captures** (plus padding). `[]{}` is an empty type (size 1); `[x]` where `x` is `int` is ~4 bytes; `[&x]` stores a reference (pointer-size). No captures → often optimized to a function pointer's worth of nothing.
- **Capture-less lambdas convert to function pointers** (`+lambda` or implicit) because they're stateless — useful for C APIs expecting a callback pointer.
- **`operator()` is `const` unless `mutable`.** By-value captures are `const` members inside a non-mutable lambda; by-reference captures let you modify the referent regardless of `mutable` (you're modifying *through* the reference).
- **Inlining:** when you pass a lambda to a **template** (like all STL algorithms) or call it directly, the compiler knows the exact closure type and typically **inlines `operator()`** completely → the comparator/predicate disappears into the loop, matching hand-written performance. This is why STL algorithms with lambdas are as fast as raw loops.
- **`std::function` breaks inlining.** It stores the callable behind **type erasure** (an internal invoker pointer, like a vtable). Invocation is **indirect** (not inlined). If the callable exceeds the internal **small-object buffer** (typically ~16 bytes), it **heap-allocates**. So `std::function` costs: possible allocation, an indirect call, and larger `sizeof` (often 32 bytes).
- **Generic lambdas** generate a **template `operator()`**, instantiated per argument-type combination — same code-bloat/inlining trade-offs as templates.
- **ABI:** each lambda's type is local and unnamable, so you can't declare it across TUs; that's precisely why `std::function` (a stable, named type) is used at interface boundaries.

---

## 12. Performance Considerations

- **Prefer `auto`/templates over `std::function` in hot paths.** A lambda passed to a template is inlined (zero overhead); the same lambda in a `std::function` incurs an indirect call and possibly a heap allocation. Benchmarks routinely show `std::function` several times slower for tiny callables in tight loops.
- **Capture by value for small data, by reference for large or for in-place mutation** — but weigh copy cost vs lifetime safety. Capturing a big object by value copies it into the closure; by reference avoids the copy but risks dangling.
- **`std::function`'s small-object optimization** avoids allocation for small captures; large captures allocate. If you must use `std::function`, keep captures tiny.
- **Avoid `std::bind`** — it's typically harder to inline and heavier than an equivalent lambda.
- **Generic lambdas** are as fast as templates but can increase code size (one instantiation per type set).
- **`constexpr` lambdas** move work to compile time when inputs are constant — free runtime.
- **Standard function objects** (`std::less<>`, `std::plus<>`) are empty types and inline perfectly — no reason to fear them for performance.
- **Measure `std::function` before assuming it's fine** in latency-critical code (callbacks fired millions of times).

---

## 13. Common Mistakes

- **Dangling reference capture:** `[&]`/`[&x]` in a lambda that outlives the captured variable (returned, stored, deferred, threaded) → UB. Capture by value or use init-capture.
- **Dangling `this`:** `[this]` in a callback that outlives the object. Use `[*this]` (C++17) or capture needed members by value, or manage lifetime.
- **Expecting to modify a by-value capture without `mutable`:** `operator()` is `const` by default → compile error. Add `mutable` (and remember it modifies the closure's *copy*).
- **Assuming `[=]` captures member variables by value:** inside a member function, `[=]` captures **`this`** (by reference to the object), so member accesses go through the (possibly dangling) `this`, not copies. Capture members explicitly or use `[*this]`.
- **Storing different lambdas in a container without `std::function`:** each lambda is a distinct type → won't fit one container element type.
- **Overusing `std::function` in hot loops:** unnecessary indirection/allocation. Use templates/`auto`.
- **Using `std::bind` with confusing placeholders/nested binds** — prefer lambdas.
- **Capturing by reference into a `std::thread`/async task** whose source scope ends first → data race + dangling.
- **Returning `auto` lambda type from a function expecting a named type** — you can't spell the type; use `auto` return or `std::function`.
- **Forgetting that copying a closure copies its captured state** (Example 3) — each copy forks the state.

---

## 14. Best Practices & Coding Standards

- **Default to lambdas** for predicates/comparators/callbacks; they're clearer and inlinable (Core Guidelines F.50, ES.28).
- **Capture explicitly** what you need (`[x, &y]`) rather than blanket `[=]`/`[&]` — it documents intent and reduces accidental dangling (Core Guidelines F.53: don't capture by reference in lambdas that escape).
- **For escaping lambdas** (stored, returned, async), **capture by value** or use `[*this]`/`shared_ptr`; never dangling `[&]`/`[this]`.
- **Use init-capture** (`[x = std::move(obj)]`) to move resources into a closure.
- **Prefer `auto` for local lambdas** and **template parameters** for passing them — reserve `std::function` for genuine type erasure (containers of callbacks, member callbacks, plugin boundaries).
- **Prefer lambdas over `std::bind`** (Core Guidelines).
- **Use transparent comparators `std::less<>`** for heterogeneous lookup in associative containers.
- **Make comparator lambdas model a strict weak ordering** (return `<`, not `<=`).
- **Keep closures small and pure** for algorithm predicates, especially under parallel execution policies.
- **Add `noexcept`/`constexpr`** to lambdas where applicable for optimization and API contracts.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"What is a lambda, really?"* — Syntactic sugar for a compiler-generated closure class with `operator()`; captures become members.
- *"Difference between capture by value and by reference? When does each dangle?"* — Snapshot vs live link; reference/`this` dangles if the lambda outlives the source.
- *"What is `std::function` and its cost?"* — Type erasure; possible heap alloc + indirect call (not inlinable); use only when you need one concrete type.
- *"Function pointer vs lambda vs `std::function`?"* — Capture ability, type, inlinability, overhead (the table in 4.9).
- *"Why can't two lambdas share a type / why `auto`?"* — Each lambda has a unique unnamed type.
- *"What does `mutable` do?"* — Lets `operator()` modify by-value captures (removes `const`).
- *"Fix this dangling lambda."* — Capture by value / init-capture / `[*this]`.
- *"`std::bind` vs lambda?"* — Prefer lambdas (clarity, inlining, move-capture).

**Real industry usage:**

- Lambdas are **ubiquitous** as STL predicates/comparators, callbacks (UI, networking, async), custom deleters for smart pointers (`unique_ptr<T, D>`), thread task bodies, and ranges pipeline stages.
- **`std::function`** stores callbacks in event systems, signal/slot frameworks, command patterns, task queues, and dependency-injected behavior — anywhere a uniform callable type crosses an interface.
- **Dangling captures** are a real production-crash and security category (use-after-free), especially with async/threaded callbacks capturing `this` — a frequent code-review focus.
- High-performance code **avoids `std::function` in hot loops**, preferring templates/`auto` for zero-overhead dispatch; knowing this trade-off signals senior judgment.

---

## 16. FAQs

**Q: What exactly is a lambda under the hood?**
A: A **closure**: the compiler generates an unnamed class with `operator()` and one data member per capture, then creates an object of it. There's no runtime magic — it's a functor you didn't have to write.

**Q: Capture by value or by reference — which should I use?**
A: By value for a **snapshot** and for lambdas that **escape** the current scope (safe). By reference for **cheap, in-scope** use or when you must mutate the original — but never if the lambda outlives the referent.

**Q: What does `[=]` capture inside a member function?**
A: It captures **`this`** (to access members), *not* copies of the members. So member accesses go through `this` and can dangle. Use `[*this]` (C++17) to copy the object, or capture specific members.

**Q: Why do I need `mutable`?**
A: `operator()` is `const` by default, so you can't modify by-value captures. `mutable` removes the `const`, letting the lambda mutate its own captured copies. It does not affect by-reference captures.

**Q: When should I use `std::function`?**
A: When you need a **single, named type** to hold *any* callable of a signature — storing heterogeneous callbacks in a container, a class callback member, returning "some callable," or crossing an ABI boundary. Otherwise use `auto`/templates to stay inlinable.

**Q: Is `std::function` slow?**
A: It has overhead: an indirect call (not inlined) and possibly a heap allocation for large captures. For tiny callables in tight loops it's noticeably slower than a raw lambda. Fine for occasional callbacks; avoid in hot paths.

**Q: How do I move a `unique_ptr` into a lambda?**
A: Init-capture: `[p = std::move(ptr)]() { use(*p); }` (C++14). Such a lambda is move-only (can't go into a copyable `std::function`).

**Q: Can a lambda be a function pointer?**
A: Only if it's **capture-less** — then it converts to a plain function pointer. Capturing lambdas can't (they carry state).

**Q: `std::bind` or lambda?**
A: Lambda. It's clearer, inlinable, supports move-capture, and avoids `bind`'s placeholder/nested-bind confusion. `bind` is legacy.

**Q: Why are generic lambdas useful?**
A: `[](auto a, auto b){...}` writes type-agnostic behavior inline (its `operator()` is a template). Great with ranges/algorithms over varied types without spelling each.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt first.

### 17.1 Multiple Choice (20)

1. A lambda is essentially:
   A) a macro B) a compiler-generated class with operator() C) a function pointer D) a template alias
2. `[x]` captures `x`:
   A) by reference B) by value C) by pointer D) not at all
3. `[&x]` captures `x`:
   A) by value B) by reference C) by move D) statically
4. `operator()` of a lambda is by default:
   A) virtual B) const C) static D) mutable
5. `mutable` allows a lambda to:
   A) modify by-reference captures B) modify by-value captures C) be virtual D) throw
6. Each distinct lambda expression has:
   A) the same type B) a unique unnamed type C) type `std::function` D) `void`
7. `std::function` provides:
   A) inlining B) type erasure C) capture-less callables only D) compile-time evaluation
8. A capture-less lambda converts to:
   A) std::function only B) a function pointer C) nothing D) a functor base
9. Which can capture local state?
   A) function pointer B) lambda C) neither D) only functors
10. Init-capture `[p = std::move(x)]` enables:
    A) reference capture B) move capture C) static capture D) nothing
11. `[*this]` (C++17) captures:
    A) the this pointer B) a copy of the object C) nothing D) by reference
12. Inside a member function `[=]` captures members:
    A) by value copies B) via captured `this` C) by move D) not at all
13. `std::function<int(int)>` invocation is:
    A) always inlined B) indirect (not inlined) C) compile-time D) free
14. Generic lambda uses:
    A) `template` keyword only B) `auto` parameters C) `std::function` D) macros
15. Which is preferred over `std::bind` in modern C++?
    A) functors B) lambdas C) macros D) function pointers
16. `sizeof` of `[]{}`:
    A) 0 B) 1 C) 8 D) depends on captures (here none → 1)
17. Capturing a local by reference and returning the lambda causes:
    A) a copy B) dangling reference (UB if called later) C) compile error D) nothing
18. `std::less<>` (transparent) enables:
    A) faster sorting only B) heterogeneous lookup C) parallel exec D) hashing
19. A lambda with captures can be stored in a function pointer:
    A) yes B) no C) only if mutable D) only if constexpr
20. `std::function` may allocate on the heap when:
    A) always B) the stored callable exceeds the small-object buffer C) never D) only for lambdas

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
int main(){ int x=5; auto f=[x]{return x;}; x=9; std::cout<<f(); }
```
2.
```cpp
#include <iostream>
int main(){ int x=5; auto f=[&x]{return x;}; x=9; std::cout<<f(); }
```
3.
```cpp
#include <iostream>
int main(){ auto c=[n=0]()mutable{return ++n;}; std::cout<<c()<<c()<<c(); }
```
4.
```cpp
#include <iostream>
int main(){ auto add=[](auto a,auto b){return a+b;};
  std::cout<<add(1,2)<<add(1.5,2.5); }
```
5.
```cpp
#include <iostream>
int main(){ int s=0; auto acc=[&](int x){s+=x;};
  acc(1);acc(2);acc(3); std::cout<<s; }
```
6.
```cpp
#include <functional>
#include <iostream>
int main(){ std::function<int(int)> f=[](int x){return x*x;};
  std::cout<<f(4); }
```
7.
```cpp
#include <iostream>
int main(){ auto c=[n=0]()mutable{return ++n;};
  auto d=c; c(); c(); std::cout<<c()<<d(); }
```
8.
```cpp
#include <iostream>
int main(){ auto f=[](int x)->double{return x/2;};
  std::cout<<f(5); }
```
9.
```cpp
#include <iostream>
int main(){ auto f=[](int x){return x/2;};
  std::cout<<f(5); }
```
10.
```cpp
#include <iostream>
int main(){ int a=1,b=2; auto f=[=]{return a+b;}; a=10;b=20;
  std::cout<<f(); }
```

### 17.3 Debugging (10)

1. Lambda captures a local by reference and is returned from a function — crash. Fix?
2. `auto f=[x]{ x++; return x; };` — compile error. Fix?
3. Inside a member function, `[=]` lambda stored in a member callback dangles after object dies. Why/fix?
4. Two different lambdas stored in `std::vector<???>` — what element type is needed?
5. `std::function` used in a million-iteration hot loop is slow. Better?
6. Capturing a `unique_ptr` by value fails to compile. Fix?
7. `[&]` lambda passed to `std::thread` running later; the captured locals are gone. Fix?
8. Comparator lambda `[](int a,int b){return a<=b;}` in `sort` — crash. Why?
9. Expected `[=]` to copy a member `m_` but it captured `this` — stale value after `m_` changes. Fix?
10. Returning a capturing lambda where a function pointer is expected — compile error. Why?

### 17.4 Coding (10)

1. Sort a vector of strings by length using a lambda comparator.
2. Use `for_each` with a capturing lambda to sum a vector into an external variable.
3. Write a generic lambda that prints any streamable value.
4. Create a stateful counter lambda (init-capture + mutable) and call it 5 times.
5. Store 3 different arithmetic lambdas in a `vector<std::function<int(int,int)>>` and apply them.
6. Use init-capture to move a `unique_ptr<int>` into a lambda and print its value.
7. Write a `unique_ptr` with a custom deleter lambda (capture-less) that logs on delete.
8. Filter a vector by a runtime threshold captured in a lambda predicate.
9. Implement a `make_multiplier(int f)` returning a lambda that multiplies by `f` (safe capture).
10. Use `[*this]` to return a callback reading a member safely.

### 17.5 Advanced Coding (5)

1. Implement a tiny `Signal` class holding `std::vector<std::function<void(int)>>` subscribers and an `emit(int)`.
2. Benchmark calling a lambda directly vs through `std::function` 10M times; report the ratio.
3. Write a `compose(f, g)` that returns a lambda computing `f(g(x))` for generic callables.
4. Implement memoization: a lambda wrapping a function with an internal `unordered_map` cache (init-capture the map).
5. Show the dangling-`this` bug with a deferred callback, then fix it three ways (`[*this]`, capture members, `shared_ptr`+`weak_ptr`).

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain what a lambda compiles to and why each has a unique type. How do you store many in one container?" *Expected: closure class + operator(); unique types → std::function.*
2. **(Meta-style)** "A callback stored in an event system crashes after the owning widget is destroyed. Diagnose and fix." *Expected: dangling this/reference capture; [*this], copy members, or weak_ptr.*
3. **(Bloomberg/HFT-style)** "Our order-matching hot loop uses std::function comparators. Latency spikes. Why and fix?" *Expected: type erasure = indirect call/alloc; use templates/auto for inlining.*
4. **(Systems-style)** "Pass a capturing lambda to a C API expecting a function pointer. How?" *Expected: capture-less lambda converts to pointer; or use a static trampoline + void* user-data.*
5. **(Design-style)** "When would you choose `std::function` despite its overhead?" *Expected: heterogeneous callbacks in a container, class member callback, plugin/ABI boundary, returning 'some callable'.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑D, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `5` — by-value snapshot at capture.
2. `9` — by-reference reads current value.
3. `123` — mutable counter.
4. `34` — `add(1,2)=3`, `add(1.5,2.5)=4` → `3` then `4`.
5. `6` — accumulates 1+2+3.
6. `16` — 4².
7. `d` copied when c's count was 0; then c()→1, c()→2, then `c()` prints 3, `d()` prints 1 → `31`.
8. `2.5` — explicit `double` return, `5/2` as... careful: `x/2` with int x is integer division = 2, then converted to double 2.0 → prints `2`. Actually returns `double(2)` → `2`.
9. `2` — integer division.
10. `3` — `[=]` snapshotted a=1,b=2 at creation → 1+2=3.

*(Corrections: #7 → `31`; #8 → `2` because `x/2` is integer division before the double conversion.)*

**Debugging:**
1. Capturing local by reference then returning → dangling. Capture by value / init-capture.
2. Modifying by-value capture needs `mutable`: `[x]() mutable { x++; return x; }`.
3. `[=]` captured `this`; the callback outlives the object → dangling. Use `[*this]`, copy members, or manage lifetime.
4. `std::vector<std::function<Signature>>` — the unifying type.
5. Replace `std::function` with a template parameter / `auto` to inline; or a function pointer if capture-less.
6. `unique_ptr` isn't copyable; use init-capture move: `[p = std::move(up)]`.
7. Capture by value (or move) so the thread owns the data; ensure lifetime, or `join` before scope ends.
8. `<=` isn't a strict weak ordering → UB in sort. Use `<`.
9. `[=]` captured `this`, not a copy of `m_`. Capture the member: `[m = m_]` or `[*this]`.
10. Capturing lambdas can't convert to function pointers (they carry state). Make it capture-less or use `std::function`/trampoline.

**Coding (sketches):**
1. `std::sort(v.begin(),v.end(),[](auto&a,auto&b){return a.size()<b.size();});`
2. `int s=0; std::for_each(v.begin(),v.end(),[&](int x){s+=x;});`
3. `auto pr=[](const auto& x){ std::cout<<x<<'\n'; };`
4. `auto c=[n=0]()mutable{return ++n;}; for(int i=0;i<5;++i) std::cout<<c();`
5. `std::vector<std::function<int(int,int)>> ops{ [](int a,int b){return a+b;}, ... };`
6. `auto f=[p=std::make_unique<int>(7)]{ return *p; }; std::cout<<f();`
7. `auto del=[](int* p){ std::cout<<"del\n"; delete p; }; std::unique_ptr<int,decltype(del)> up(new int(1), del);`
8. `int t=10; auto pred=[t](int x){return x>t;};`
9. `auto make_multiplier=[](int f){ return [f](int x){ return x*f; }; };` (capture by value → safe).
10. `struct S{int v=1; auto cb()const{ return [*this]{ return v; }; }};`

**Advanced (sketches):**
1. `class Signal{ std::vector<std::function<void(int)>> subs; public: void connect(std::function<void(int)> f){subs.push_back(std::move(f));} void emit(int x){for(auto&s:subs)s(x);} };`
2. Direct lambda inlines → near-free; `std::function` adds indirect call (and alloc if big) → often 3–10× slower for trivial bodies.
3. `auto compose=[](auto f,auto g){ return [=](auto x){ return f(g(x)); }; };`
4. `auto memo=[cache=std::unordered_map<int,int>{}](int n) mutable { auto it=cache.find(n); if(it!=cache.end())return it->second; int r=slow(n); cache[n]=r; return r; };`
5. Deferred `[this]` callback → dangling after object dies; fix with `[*this]` (copy), capturing members by value, or `weak_ptr` guard (`if(auto sp=wp.lock()) sp->...`).

---

## 18. Memory Tricks

- **"A lambda is a struct in disguise"** — captures = members, body = `operator()`.
- **"`[=]` = snapshot; `[&]` = shortcut (to the original, may dangle)."**
- **"Value = frozen, Reference = live wire (watch the wire's lifetime)."**
- **"`mutable` = 'let me edit my own copy.'"**
- **"Each lambda is a snowflake"** — unique type → store with `auto` or `std::function`.
- **"`std::function` = flexible but fat"** (type erasure = indirect call + maybe heap).
- **"Escaping lambda? Capture by value or `[*this]`."**
- **"bind is behind; lambdas lead."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A **callable** is anything invokable as `f(...)`: function pointers (stateless), **functors** (classes with `operator()`, stateful), **lambdas**, and **`std::function`** (a uniform wrapper). A **lambda** `[capture](params) specifiers -> R { body }` is **syntactic sugar for a compiler-generated closure class** whose captures become data members and whose body becomes `operator()` (which is `const` unless `mutable`). **Captures** may be by value (a frozen snapshot), by reference (a live link that **dangles** if it outlives the source), `[this]` (object pointer — also dangles), `[*this]` (copies the object, C++17), or **init-capture** `[x = expr]` (compute/move into the closure, C++14). Because **each lambda has a unique unnamed type**, you store locals with `auto` and use **`std::function<R(Args)>`** — **type erasure** — when you need a single named type to hold *any* matching callable, at the cost of a possible heap allocation and an indirect (non-inlinable) call. Passing lambdas to **templates/algorithms** keeps them inlined and zero-overhead, so prefer `auto`/templates in hot paths and reserve `std::function` for genuine callback storage/ABI boundaries. Modern C++ made **`std::bind` obsolete** (lambdas are clearer/inlinable/move-capable), added **generic** (`auto` params) and **templated** lambdas, and `constexpr`/`consteval` lambdas. The dominant hazard is the **dangling capture** (`[&]`/`this` outliving the source) — capture by value or `[*this]` for escaping lambdas.

**Pointer-based recap:**
- → **Callables:** function pointer (no state) · functor (state via members) · lambda (compiler-made functor) · `std::function` (wraps any).
- → **Lambda = closure class:** captures → members; body → `operator()` (`const` unless `mutable`).
- → **Captures:** `[x]` value(snapshot) · `[&x]` reference(live/dangles) · `[=]`/`[&]` all · `[this]` object ptr · `[*this]` object copy (C++17) · `[x=expr]` init-capture/move (C++14).
- → **Each lambda has a UNIQUE type** → store with `auto`; unify with `std::function`.
- → **`std::function`** = type erasure: possible heap alloc + indirect call (NOT inlinable); use for callback storage/containers/ABI, not hot loops.
- → **Pass lambdas to templates/algorithms** → inlined, zero overhead.
- → **`mutable`** lets `operator()` modify by-value captures.
- → **Generic lambda** (`auto` params, C++14) → templated `operator()`; **templated lambda** (C++20) for explicit control.
- → **Prefer lambdas over `std::bind`** (clarity, inlining, move-capture).
- → **Standard functors:** `std::less/greater/plus/...`; transparent `std::less<>` → heterogeneous lookup.
- → **#1 bug = dangling capture** (`[&]`/`this` escaping scope) → capture by value / `[*this]` / weak_ptr.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────────── LAMBDAS & FUNCTIONAL CHEAT SHEET ───────────────────────────┐
│ CALLABLES: func ptr (no state) · functor (operator()+state) · lambda · std::function   │
│                                                                                         │
│ LAMBDA GRAMMAR:  [capture](params) mutable/noexcept/constexpr -> Ret { body }           │
│   = compiler-generated CLOSURE CLASS: captures→members, body→operator() (const default) │
│                                                                                         │
│ CAPTURES:                                                                               │
│   [x]    by value (snapshot at creation)      [&x]   by reference (live; can DANGLE)    │
│   [=]    all used by value                     [&]    all used by reference             │
│   [this] object pointer (can DANGLE)           [*this] copy of object (C++17, safe)     │
│   [x=e]  init-capture: compute/MOVE into closure (C++14)  e.g. [p=std::move(ptr)]       │
│   inside a member fn, [=] captures `this` (NOT member copies!) → use [*this] or [m=m_]  │
│                                                                                         │
│ mutable → operator() non-const → can modify BY-VALUE captures (its own copy)            │
│ each lambda has a UNIQUE unnamed type → store with auto ; unify with std::function       │
│ capture-less lambda → converts to a function pointer                                    │
│                                                                                         │
│ std::function<R(Args)> = TYPE ERASURE (holds any matching callable):                    │
│   cost: indirect call (NOT inlined) + maybe HEAP alloc (large captures); sizeof ~32B    │
│   use for: containers of callbacks, class member callback, ABI/plugin, "some callable"  │
│   AVOID in hot loops → prefer template param / auto (inlinable, zero overhead)          │
│                                                                                         │
│ GENERIC lambda: [](auto a, auto b){...} (C++14) · templated: []<class T>(...) (C++20)    │
│ PREFER lambdas over std::bind (clearer, inlinable, move-capture).                        │
│ STD FUNCTORS: less/greater/plus/multiplies... ; std::less<> = transparent (heterog.)    │
│                                                                                         │
│ #1 BUG: DANGLING capture ([&]/this escaping scope) → UB.                                │
│   Escaping lambda ⇒ capture BY VALUE / [*this] / weak_ptr. In-scope ⇒ [&] is fine.      │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *Lambda* = compiler-generated closure class; captures = members.
- *`[=]` vs `[&]`* = value snapshot vs live reference (dangling risk).
- *Each lambda* has a unique type → `auto` / `std::function`.
- *`std::function`* = type erasure; indirect call + maybe heap; not for hot loops.
- *`mutable`* = modify by-value captures.
- *Escaping lambda* → capture by value / `[*this]`.
- *Prefer lambdas over `std::bind`.*

---

*End of Chapter 27. Next: [Chapter 28 — Ranges & Views (C++20)](ch28-ranges.md).*
