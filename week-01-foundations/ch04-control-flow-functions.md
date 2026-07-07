# Chapter 04 — Control Flow, Loops & Functions

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S1 Programming Fundamentals | **Week:** 1 | **Prerequisites:** [Ch 02 — Variables & Types](ch02-variables-types.md), [Ch 03 — Operators & Expressions](ch03-operators-expressions.md).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Selection: `if`/`else`, init-if, `switch`
   - 4.2 Iteration: `while`, `do-while`, `for`, range-`for`
   - 4.3 Jump: `break`, `continue`, `return`, `goto`
   - 4.4 What a Function Is (call, stack frame, return)
   - 4.5 Parameter Passing: value, reference, const-reference, pointer
   - 4.6 Return Values & (N)RVO
   - 4.7 Function Overloading
   - 4.8 Default Arguments
   - 4.9 `inline` Functions
   - 4.10 Recursion & the Call Stack
   - 4.11 Lambdas (introduction)
   - 4.12 `constexpr`/`consteval` Functions (preview)
   - 4.13 Trailing Return Types, `auto` return, Abbreviated Templates
   - 4.14 Namespaces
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

- Use every control-flow construct: `if`/`else`, init-`if`, `switch` (with fall-through and `[[fallthrough]]`), `while`, `do-while`, `for`, and range-`for`.
- Explain why range-`for` is preferred and how to iterate by value vs `const auto&`.
- Correctly use `break`, `continue`, `return`; explain why `goto` is discouraged.
- Explain what happens when a **function is called**: argument passing, stack frame, return.
- Choose the right **parameter-passing** style (by value, `&`, `const&`, pointer, `&&`) and justify it.
- Explain **RVO/NRVO** and why returning by value is cheap in modern C++.
- Use **function overloading**, **default arguments**, and know their interaction pitfalls.
- Explain `inline` (its true modern meaning) and its relationship to the ODR (Ch 01).
- Write and reason about **recursion**, including base cases and stack depth.
- Write basic **lambdas** with captures, and know when to use them.
- Understand **trailing return types**, `auto` return deduction, and C++20 abbreviated function templates.
- Organize names with **namespaces** and understand ADL at a basic level.

---

## 2. Prerequisites

- **Ch 02** (types, `auto`, references intro) and **Ch 03** (expressions, value categories, short-circuiting).
- **Ch 01** (ODR, translation units) — needed to understand `inline` functions.
- Compile with: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`.
- References are used here for parameter passing; the full reference treatment (lvalue/rvalue/forwarding, lifetime) is **Ch 14**.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Straight-line code runs top to bottom once. Real programs must **decide** (do X only if a condition holds), **repeat** (process every element), and **reuse** logic (call the same routine from many places). **Control flow** provides decisions and repetition; **functions** provide reusable, named, parameterized blocks of behavior.

### Analogy: a kitchen with recipes

- A **function** is a **recipe**: it has a name ("make sauce"), takes **ingredients** (parameters), performs steps, and **returns** a result (the sauce). You can follow it from anywhere without rewriting the steps.
- **`if`/`else`** is "taste it — *if* too bland, add salt; *else* serve."
- **Loops** are "*for each* plate, add a garnish" or "*while* the timer hasn't gone off, keep stirring."
- **Parameters by value vs by reference:** handing the chef a *photocopy* of your shopping list (by value — they can scribble on it, your original is safe) vs handing them *the original* list (by reference — their edits change yours). `const&` = handing them the original but under glass: they can read it, not change it, and you avoid making a copy.
- **Recursion** is a recipe that says "to peel a pile of potatoes, peel one, then *use this same recipe* on the smaller pile" — with a base case "if the pile is empty, stop."

### Why functions exist

Functions give **abstraction** (name a concept), **reuse** (write once), **testability** (test in isolation), and **a stack discipline** (each call gets its own scratch space that is automatically cleaned up). They are the fundamental unit of decomposition.

---

## 4. Complete Explanation (Theory)

### 4.1 Selection: `if`/`else`, init-`if`, `switch`

**`if`/`else`** branches on a `bool` condition (any scalar converts to `bool`; nonzero → `true`):

```cpp
if (score >= 90) grade = 'A';
else if (score >= 80) grade = 'B';
else grade = 'C';
```

**Init-statement `if` (C++17):** declare a variable scoped to the `if`/`else` — great for keeping names tight:

```cpp
if (auto it = m.find(key); it != m.end()) {
    use(it->second);          // it is visible in both branches
}                             // it goes out of scope here
```

**`switch`** compares an **integral/enum** expression against `case` constants — often faster and clearer than an `if`-chain:

```cpp
switch (cmd) {
    case 'a': doA(); break;         // MUST break, or control falls through
    case 'b':
    case 'c': doBorC(); break;      // stacked cases share code
    case 'd': doD(); [[fallthrough]]; // intentional fall-through (silences warning)
    case 'e': doE(); break;
    default:  doDefault();          // optional catch-all
}
```

Key `switch` facts:
- **Fall-through** is the default: without `break`, execution continues into the next case. Missing `break` is a classic bug (`-Wimplicit-fallthrough` + `[[fallthrough]]`).
- `case` labels must be **compile-time constants** and unique.
- You **cannot jump over an initialization** with a non-trivial type; wrap a case body in `{ }` if you declare variables in it.
- C++17 also allows an init-statement: `switch (auto x = f(); x) { ... }`.

### 4.2 Iteration: `while`, `do-while`, `for`, range-`for`

**`while`** — test *then* body; may run zero times:

```cpp
while (n > 1) { n = step(n); }
```

**`do-while`** — body *then* test; runs **at least once**:

```cpp
do { line = read(); } while (!line.empty());
```

**`for`** — init; condition; iteration-expression, all in the header:

```cpp
for (int i = 0; i < n; ++i) { /* i scoped to the loop */ }
```

**Range-based `for` (C++11)** — iterate a container/array/anything with `begin()`/`end()`:

```cpp
for (const auto& x : container) use(x);   // read-only, no copy
for (auto& x : container) x *= 2;          // modify in place
for (auto x : container) use(x);           // copy each element
```

Range-`for` is preferred because it's clear, avoids off-by-one and iterator mistakes, and can't get the bounds wrong. Under the hood it expands to a classic iterator loop (see §11). C++20 adds an **init-statement** to range-`for` too: `for (int i=0; auto& x : v) {...}`.

Choosing the element type: `const auto&` (read large elements without copying), `auto&` (mutate), `auto` (cheap copies like `int`). Copying a `std::string` each iteration by writing `for (auto s : strings)` is a common performance bug.

### 4.3 Jump: `break`, `continue`, `return`, `goto`

- **`break`** — exit the nearest enclosing loop or `switch`.
- **`continue`** — skip to the next iteration (for `for`, the iteration-expression still runs).
- **`return`** — exit the function, optionally yielding a value.
- **`goto`** — unconditional jump to a label within the same function. **Discouraged**: it defeats structured control flow and can skip initializations. Legitimate niche use: breaking out of deeply nested loops (though a helper function or a flag is usually cleaner).

There is no labeled `break`/`continue` in C++ (unlike Java). To exit nested loops, use a flag, refactor into a function and `return`, or (rarely) `goto`.

### 4.4 What a Function Is (call, stack frame, return)

A **function** is a named, reusable block that takes **parameters** and optionally **returns** a value. A **function call** does the following at runtime:

1. **Evaluate arguments** (order among arguments is unspecified — Ch 03).
2. **Push a stack frame** (also "activation record") for the callee — space for parameters, local variables, the return address, and saved registers.
3. **Transfer control** to the function body.
4. On **`return`**, place the result in the agreed location (a register per the ABI), **pop the frame**, and resume the caller after the call site.

The **call stack** is a LIFO stack of these frames — each active call has one. When `main` calls `f` which calls `g`, three frames are stacked; returning pops them in reverse.

**Declaration vs definition** (Ch 01) applies: a function **declaration** (prototype) `int add(int, int);` lets callers compile; the **definition** provides the body. A function must be *declared* before use in a TU.

### 4.5 Parameter Passing: value, reference, const-reference, pointer

How you declare parameters determines cost and mutability:

| Style | Signature | Copies? | Callee can modify caller's object? | Use when |
|-------|-----------|:-------:|:----------------------------------:|----------|
| By value | `void f(T x)` | yes | no | small/cheap types (`int`, `double`), or you need your own copy |
| By reference | `void f(T& x)` | no | **yes** | you must modify the caller's object ("out"/"in-out" param) |
| By const-reference | `void f(const T& x)` | no | no | large read-only objects (strings, vectors) — avoids the copy |
| By pointer | `void f(T* x)` | no (copies the pointer) | yes (if non-null) | optional argument (can be `nullptr`), or C-style APIs |
| By rvalue-ref | `void f(T&& x)` | no | takes ownership (move) | sink parameters (Week 5) |

Rules of thumb (modern C++):
- **Cheap-to-copy types → by value.** `int`, `double`, small structs, `std::string_view`, `std::span`.
- **Large read-only → `const T&`.** Avoids copying big objects.
- **Need to modify caller's object → `T&`** (or `T*` if it can be absent).

```cpp
void inc(int& x)          { ++x; }          // modifies caller's variable
long sum(const std::vector<int>& v);        // read big vector, no copy
void maybe(int* p)        { if (p) *p = 0; } // optional out-param
```

### 4.6 Return Values & (N)RVO

Returning **by value** used to be feared ("it copies!"). Modern C++ makes it cheap through **copy elision**:

- **RVO (Return Value Optimization):** returning a temporary constructs it *directly* in the caller's storage — no copy/move. In C++17 this is **guaranteed** for prvalues (`return T{...};`).
- **NRVO (Named RVO):** returning a *named* local can also elide the copy (allowed, not guaranteed).
- Even when elision doesn't apply, the value is **moved** (Week 5), not deep-copied, if the type is movable.

```cpp
std::vector<int> makeData() {
    std::vector<int> v(1000);
    // ... fill ...
    return v;               // NRVO or move — NOT a deep copy
}
auto data = makeData();      // cheap
```

So: **return by value for clarity**; the compiler makes it efficient. Return a reference only when returning something that outlives the call (a member, a container element) — and **never return a reference/pointer to a local** (dangling — Ch 14).

### 4.7 Function Overloading

Multiple functions may share a name if their **parameter lists differ** (number or types). The compiler picks the best match via **overload resolution**. The **return type alone cannot distinguish overloads.**

```cpp
int    area(int side)              { return side * side; }
double area(double r)              { return 3.14159 * r * r; }
double area(double w, double h)    { return w * h; }
// int area();  // ok to add; differs by arity
// double area(int side);  // ERROR: differs only by return type
```

Overload resolution roughly: gather candidates → keep viable ones (arg count/convertible) → pick the one needing the *fewest/cheapest conversions*; if there's a tie, it's an **ambiguous call** error. Name mangling (Ch 01) encodes the parameter types so the linker keeps overloads distinct.

### 4.8 Default Arguments

A parameter may have a **default** used when the caller omits it. Defaults must be the **trailing** parameters and are specified in a **declaration** (typically the header), not repeated in the definition.

```cpp
void log(const std::string& msg, int level = 1, bool flush = false);
log("hi");            // level=1, flush=false
log("warn", 3);       // flush=false
log("crit", 5, true);
```

Pitfalls:
- **Default + overloading can be ambiguous:** `f(int)` and `f(int, int = 0)` make `f(5)` ambiguous.
- Defaults are evaluated at the **call site** and bound to the **static** type — beware with virtual functions (a default arg uses the static type's default, not the dynamic one — Ch 08 caveat).
- Don't put a mutable default like a container that could surprise (unlike Python, C++ re-evaluates the default expression each call, so this specific Python gotcha doesn't apply — but keep defaults simple).

### 4.9 `inline` Functions

Historically `inline` *hinted* "expand this at the call site to avoid call overhead." **Today the compiler decides inlining on its own** based on optimization; the `inline` keyword's *guaranteed* meaning is an **ODR** one (Ch 01):

> `inline` permits a function (or variable, C++17) to be **defined in multiple translation units** (identically); the linker merges them into one. That's why `inline`/`constexpr`/template functions can live in headers.

So use `inline` to place a small function *definition* in a header without a "multiple definition" linker error — not primarily to force inlining. Members defined inside a class body are implicitly `inline`.

```cpp
// util.h
#pragma once
inline int twice(int x) { return x + x; }   // safe to include from many TUs
```

### 4.10 Recursion & the Call Stack

A **recursive** function calls itself, solving a problem in terms of smaller subproblems. It needs:
1. A **base case** that stops the recursion.
2. A **recursive case** that makes progress toward the base case.

```cpp
long long factorial(int n) {
    if (n <= 1) return 1;              // base case
    return n * factorial(n - 1);       // recursive case (progress: n-1)
}
```

Each call gets its own **stack frame**; recursion depth = number of simultaneously active frames. Too deep → **stack overflow** (crash). Alternatives: convert to iteration, or rely on **tail-call optimization** (not guaranteed in C++). Recursion is natural for trees, divide-and-conquer, and backtracking (Week 7).

### 4.11 Lambdas (introduction)

A **lambda** is an anonymous function object you can define inline, optionally **capturing** variables from the surrounding scope:

```cpp
int threshold = 10;
auto isBig = [threshold](int x) { return x > threshold; };  // capture by value
auto addTo = [&threshold](int d){ threshold += d; };        // capture by reference
bool b = isBig(15);   // true
```

- **Capture list `[...]`:** `[x]` by value, `[&x]` by reference, `[=]` all-by-value, `[&]` all-by-reference, `[this]` capture the enclosing object.
- **Parameters `(...)`, optional `mutable`, optional `-> ReturnType`, body `{...}`.**
- Lambdas are the idiomatic way to pass behavior to STL algorithms (`std::sort(v.begin(), v.end(), [](auto a, auto b){ return a > b; })`). Full treatment: Ch 27.

### 4.12 `constexpr`/`consteval` Functions (preview)

A **`constexpr` function** *may* run at compile time if called with constant arguments (and at runtime otherwise). A **`consteval` function** (C++20) *must* run at compile time. This lets you compute constants, tables, and validation at build time with zero runtime cost.

```cpp
constexpr int square(int x) { return x * x; }
int arr[square(4)];           // computed at compile time → arr[16]
int y = square(runtimeValue); // same function, runs at runtime
```

Full rules (what's allowed in a `constexpr` function, `constinit`, `if constexpr`) are in [Ch 05](ch05-preprocessor-macros-constexpr.md).

### 4.13 Trailing Return Types, `auto` return, Abbreviated Templates

- **Trailing return type** — put the return type after `->`, useful when it depends on the parameters:
  ```cpp
  auto add(int a, int b) -> int { return a + b; }
  ```
- **`auto` return deduction (C++14)** — let the compiler deduce the return type from `return` statements (they must agree):
  ```cpp
  auto square(int x) { return x * x; }   // returns int
  ```
  Use `decltype(auto)` to preserve reference-ness (Ch 02).
- **Abbreviated function templates (C++20)** — an `auto` **parameter** makes the function a template:
  ```cpp
  auto max3(auto a, auto b, auto c) { return std::max({a, b, c}); }
  ```
  This is shorthand for a `template <class T>`; full templates are Week 5.

### 4.14 Namespaces

A **namespace** groups related names to avoid collisions across libraries:

```cpp
namespace geo {
    double area(double r);           // geo::area
    inline namespace v2 { /* ... */ } // inline namespace: names visible in geo directly
}
geo::area(2.0);                       // qualified access
namespace fs = std::filesystem;       // namespace alias
using geo::area;                      // bring one name in
// using namespace geo;               // brings ALL — avoid in headers/global scope
```

**Argument-Dependent Lookup (ADL)**: when you call `f(x)` unqualified, the compiler also searches the namespaces of `x`'s type. This is why `std::cout << x;` finds `operator<<` and why `swap(a, b)` can find a type's custom `swap`. Avoid `using namespace std;` in headers/global scope (leaks names — Ch 01 pitfall).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 `if`/`else` and loop flow charts

```text
      if/else                        while                       do-while
    ┌─────────┐                  ┌──► test ─false─┐          ┌──► body
    │  test?  │                  │     │true      │          │     │
    ├────┬────┤                  │     ▼          ▼          │     ▼
   true false                    │   body       (exit)       │   test? ─true─┘
    │      │                     └──────┘                     │  │false
    ▼      ▼                                                  │  ▼
  then    else                                                └(exit)  (body runs ≥1)
```

### 5.2 The call stack growing and shrinking

```text
  main() calls f(); f() calls g();          then returns unwind:

  higher addresses
        ┌───────────────┐                 ┌───────────────┐
        │ main frame     │                │ main frame     │
        ├───────────────┤                 ├───────────────┤
        │ f frame        │                │ f frame        │  ◄─ g popped
        ├───────────────┤                 └───────────────┘
  SP ─► │ g frame        │  ◄─ top         SP ─► (f resumes)
        └───────────────┘
  lower addresses (stack grows downward on most platforms)
```

### 5.3 Parameter passing — what gets copied

```text
   int a = 5;                 by value f(int x):   x is a COPY of a
                              ┌───┐   ┌───┐        edits to x don't touch a
                              │ a=5│  │ x=5│
                              └───┘   └───┘

   by ref f(int& x):          x is an ALIAS of a   edits to x change a
                              ┌───┐
                              │ a=5│◄── x ───┐  (x and a name the same box)
                              └───┘

   const T& :                 alias, but read-only; no copy of big object
```

### 5.4 Recursion trace for `factorial(3)`

```text
   factorial(3)
     └─ 3 * factorial(2)
              └─ 2 * factorial(1)
                       └─ 1            (base case)
              └─ 2 * 1 = 2
     └─ 3 * 2 = 6
   result = 6
   (max 3 frames alive at the deepest point)
```

### 5.5 `switch` fall-through

```text
   switch(x){
     case 1: A();          // no break  ┐
     case 2: B(); break;   //           ├─ x==1 runs A() THEN B()
     case 3: C(); break;   //           ┘  (fall-through!)
   }
   x==1 → A,B    x==2 → B    x==3 → C
```

---

## 6. Syntax Reference

```cpp
// Selection
if (cond) { } else if (cond2) { } else { }
if (auto v = init(); v.ok()) { }          // init-if (C++17)
switch (n) { case 1: f(); break; default: g(); }

// Iteration
while (cond) { }
do { } while (cond);
for (int i = 0; i < n; ++i) { }
for (const auto& x : container) { }        // range-for
for (int i = 0; auto& x : v) { ++i; }      // range-for with init (C++20)

// Jumps
break; continue; return; return value;

// Functions
ReturnType name(Params);                    // declaration
ReturnType name(Params) { /* body */ }      // definition
auto add(int a, int b) -> int { return a+b; } // trailing return
auto square(int x) { return x*x; }          // auto return (C++14)

// Parameter passing
void f(T x);          // by value
void f(T& x);         // by reference
void f(const T& x);   // by const-reference
void f(T* x);         // by pointer
void f(T&& x);        // by rvalue reference (Week 5)

// Overloading + defaults
void log(const std::string& m, int level = 1);

// inline (ODR: definition allowed in multiple TUs)
inline int twice(int x){ return x + x; }

// Lambdas
auto f = [capture](Params) mutable -> Ret { body };
auto g = [](int x){ return x*x; };

// Namespaces
namespace app { int x; }
namespace fs = std::filesystem;   // alias
using app::x;                     // bring one name
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `switch`, fall-through, and `[[fallthrough]]`

```cpp
// switchdemo.cpp
#include <iostream>

int main() {
    for (int cmd = 1; cmd <= 4; ++cmd) {
        std::cout << "cmd " << cmd << ": ";
        switch (cmd) {
            case 1: std::cout << "one ";  [[fallthrough]];   // intentional
            case 2: std::cout << "two\n"; break;
            case 3: std::cout << "three\n"; break;
            default: std::cout << "other\n"; break;
        }
    }
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic switchdemo.cpp -o switchdemo && ./switchdemo
```

Expected output:

```text
cmd 1: one two
cmd 2: two
cmd 3: three
cmd 4: other
```

`cmd 1` prints `one ` then falls through into `case 2` printing `two`.

### Example 2 — Range-`for` element types (copy vs reference)

```cpp
// rangefor.cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{1, 2, 3, 4};

    for (auto& x : v) x *= 10;              // modify in place
    for (const auto& x : v) std::cout << x << ' ';  // read-only
    std::cout << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic rangefor.cpp -o rangefor && ./rangefor
```

Expected output:

```text
10 20 30 40
```

### Example 3 — Pass by value vs reference vs const-reference

```cpp
// passing.cpp
#include <iostream>
#include <string>

void byValue(int x)        { x += 100; }          // no effect outside
void byRef(int& x)         { x += 100; }          // changes caller's var
std::size_t len(const std::string& s) { return s.size(); }  // no copy

int main() {
    int a = 1;
    byValue(a);  std::cout << "after byValue: " << a << '\n'; // 1
    byRef(a);    std::cout << "after byRef:   " << a << '\n'; // 101

    std::string big(1000, 'x');
    std::cout << "len = " << len(big) << " (no copy made)\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic passing.cpp -o passing && ./passing
```

Expected output:

```text
after byValue: 1
after byRef:   101
len = 1000 (no copy made)
```

### Example 4 — Overloading and default arguments

```cpp
// overload.cpp
#include <iostream>

int    volume(int s)                 { return s * s * s; }        // cube
int    volume(int l, int w, int h)   { return l * w * h; }        // box

void greet(const char* who, int times = 1) {
    for (int i = 0; i < times; ++i) std::cout << "Hi " << who << '\n';
}

int main() {
    std::cout << volume(3) << '\n';        // 27 (cube overload)
    std::cout << volume(2, 3, 4) << '\n';  // 24 (box overload)
    greet("Sam");                          // times defaults to 1
    greet("Ann", 2);
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic overload.cpp -o overload && ./overload
```

Expected output:

```text
27
24
Hi Sam
Hi Ann
Hi Ann
```

### Example 5 — Recursion vs iteration (factorial)

```cpp
// factorial.cpp
#include <iostream>

long long factRec(int n) {
    if (n <= 1) return 1;
    return n * factRec(n - 1);
}

long long factIter(int n) {
    long long r = 1;
    for (int i = 2; i <= n; ++i) r *= i;
    return r;
}

int main() {
    for (int n : {0, 1, 5, 10}) {
        std::cout << n << "! = " << factRec(n)
                  << " (iter " << factIter(n) << ")\n";
    }
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic factorial.cpp -o factorial && ./factorial
```

Expected output:

```text
0! = 1 (iter 1)
1! = 1 (iter 1)
5! = 120 (iter 120)
10! = 3628800 (iter 3628800)
```

### Example 6 — Lambda with STL algorithm + return by value (NRVO)

```cpp
// lambda.cpp
#include <iostream>
#include <vector>
#include <algorithm>

std::vector<int> evensOf(const std::vector<int>& in) {
    std::vector<int> out;                       // NRVO: no deep copy on return
    std::copy_if(in.begin(), in.end(), std::back_inserter(out),
                 [](int x){ return x % 2 == 0; });
    return out;
}

int main() {
    std::vector<int> v{1, 2, 3, 4, 5, 6};
    auto evens = evensOf(v);
    for (int x : evens) std::cout << x << ' ';
    std::cout << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic lambda.cpp -o lambda && ./lambda
```

Expected output:

```text
2 4 6
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 5's `factRec(3)`** through the call stack, frame by frame.

**Step 1 — `main` calls `factRec(3)`.** A frame for `factRec` is pushed with `n = 3`. `n <= 1`? No. It must compute `3 * factRec(2)`, so it *pauses* and calls `factRec(2)`.

**Step 2 — `factRec(2)`** frame pushed, `n = 2`. `n <= 1`? No. Computes `2 * factRec(1)`; pauses, calls `factRec(1)`.

**Step 3 — `factRec(1)`** frame pushed, `n = 1`. `n <= 1`? **Yes** → base case → `return 1`. Its frame is popped; control returns to `factRec(2)`'s paused multiplication.

**Step 4 — back in `factRec(2)`:** `2 * 1 = 2`, `return 2`. Frame popped; back to `factRec(3)`.

**Step 5 — back in `factRec(3)`:** `3 * 2 = 6`, `return 6`. Frame popped; `main` receives `6`.

**Stack depth:** at the deepest point (Step 3) there were **three** `factRec` frames plus `main`. For `factRec(100000)` you'd have 100k frames → **stack overflow**. That is precisely why deep/unbounded recursion is dangerous and why the iterative `factIter` (one frame, a loop) is safer for large `n`. Interviewers love the follow-up: *"How would you make this safe for huge inputs?"* → convert to iteration, or ensure tail-recursion + rely on TCO (not guaranteed in C++), or use an explicit stack.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/14/17/20) |
|--------|-------------------|--------------------------|
| Iterating a container | index or explicit iterator loop | **range-`for`** `for (const auto& x : v)` |
| Passing behavior | function pointers / functors | **lambdas** |
| Return type | must state it | `auto` return (C++14), trailing return |
| Scoping a temp to an `if` | declare before, in outer scope | **init-`if`/`switch`** (C++17) |
| Compile-time functions | template metaprogramming tricks | **`constexpr`/`consteval` functions** |
| Multiple return values | out-params / `pair` | return a struct/tuple + structured bindings |
| Fall-through intent | comment `// fallthrough` | **`[[fallthrough]]`** attribute |
| Generic function | `template<class T>` boilerplate | **`auto` parameters** (C++20 abbreviated templates) |

```cpp
// Legacy
for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it) use(*it);
// Modern
for (const auto& x : v) use(x);
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| `for-each` | `for (x : c)` | none (C) | `for (T x : c)` | `for x in c` | `for x in c` |
| `switch` fall-through | yes (need `break`) | yes | yes | `match` (no fall-through) | `match` (3.10+, no fall) |
| Pass semantics | value / ref / ptr | value + pointers | objects by ref-value, primitives by value | move/borrow (`&`,`&mut`) | object references |
| Default args | yes | no | no (overloads) | no (builder/Option) | yes |
| Overloading | yes | no | yes | no (traits) | no (single dispatch) |
| Lambdas/closures | `[capture](){}` | function ptrs only | `(x) -> x*x` | `|x| x*x` | `lambda x: x*x` |
| Labeled break | **no** | no | yes (`break label`) | yes (`'label: loop`) | no |
| Tail-call optimization | not guaranteed | not guaranteed | no | not guaranteed | no |
| Recursion depth limit | stack size (crash) | stack | stack (`StackOverflowError`) | stack | `RecursionError` (~1000) |

**Big picture:** C++ combines C's flow constructs (including C-style fall-through) with modern conveniences — range-`for`, lambdas, default args, overloading. Rust/Python replace `switch` with exhaustive `match` (no fall-through) and lack overloading/default-args (Rust uses traits/`Option`; Python uses default args but not overloading). Java has labeled `break` (C++ doesn't) but no default arguments.

---

## 11. Compiler Behavior & Memory Implications

- **Range-`for` desugars** to (roughly):
  ```cpp
  { auto&& __r = container; auto __b = begin(__r); auto __e = end(__r);
    for (; __b != __e; ++__b) { auto& x = *__b; /*body*/ } }
  ```
  Knowing this explains why modifying the container's size inside a range-`for` is UB (iterators invalidate).
- **Stack frames:** locals live in the current frame; their addresses are valid only during the call. Returning a pointer/reference to a local is a **dangling** bug (Ch 14).
- **`inline` and the ODR:** an `inline` function may be emitted in every TU that uses it; the linker merges the copies (Ch 01). Non-`inline` definitions in a header → multiple-definition linker error.
- **Overloading → name mangling:** each overload gets a distinct mangled symbol encoding its parameter types, so the linker keeps them separate.
- **`switch`** may compile to a **jump table** (O(1)) for dense integer cases, or a series of comparisons for sparse ones — often faster than an `if`-chain.
- **RVO/copy elision** constructs the return value directly in the caller's slot; C++17 guarantees it for prvalues, removing even the move.
- **Default arguments** are inserted at the call site by the compiler; they are *not* part of the function's type/signature.

---

## 12. Performance Considerations

- **Prefer `const auto&` in range-`for`** for non-trivial element types to avoid per-iteration copies; use `auto` (copy) only for cheap types.
- **Pass big objects by `const&`; small ones by value.** A rule: pass by value if `sizeof(T)` is small (≤ 2 pointers) and cheap to copy; otherwise `const&`.
- **Return by value + rely on RVO** — don't add out-parameters for "performance"; modern elision makes value returns free and out-params hurt readability.
- **Recursion vs iteration:** recursion has call overhead and stack-depth risk; hot, deep computations often benefit from an iterative or explicit-stack version. But don't prematurely de-recursivize clear tree code.
- **`inline` small hot functions** live in headers so the optimizer can actually inline across TU boundaries (or use LTO — Ch 01).
- **`switch` jump tables** beat long `if`-chains for many dense cases.
- **Lambdas are zero-overhead**: a non-capturing lambda is as fast as a function pointer (and convertible to one); capturing lambdas are like a small struct — no virtual dispatch. Passing a lambda to `std::sort` inlines the comparison, unlike a `std::function` (which has indirection).

---

## 13. Common Mistakes

- **Missing `break` in `switch`** → unintended fall-through. Use `break` or `[[fallthrough]]`.
- **`=` instead of `==` in conditions** → `if (x = 0)` assigns. Enable `-Wall`.
- **Off-by-one in `for`** (`<=` vs `<`) → out-of-bounds. Prefer range-`for`.
- **Copying in range-`for`** — `for (auto s : bigStrings)` copies each string. Use `const auto&`.
- **Returning a reference/pointer to a local** → dangling. `int& f(){ int x; return x; }` is a bug.
- **Modifying a container while range-`for`-ing over it** → invalidated iterators, UB.
- **Infinite loops** — forgetting to update the loop variable / wrong condition (e.g., unsigned `>= 0`, Ch 02/03).
- **Deep/unbounded recursion** → stack overflow; ensure a base case and bounded depth.
- **Ambiguous overload/default combos** — `f(int)` vs `f(int,int=0)` makes `f(1)` ambiguous.
- **Declaring variables in a `case` without braces** → "jump to case label crosses initialization" error; wrap in `{}`.
- **`using namespace std;` in headers** → name leakage (Ch 01).
- **Assuming default args bind dynamically for virtuals** — they use the static type.

---

## 14. Best Practices & Coding Standards

- **Prefer range-`for`** over index/iterator loops; use `const auto&` unless you must mutate/copy.
- **Keep functions small and single-purpose** (one level of abstraction); name them by what they do.
- **Choose parameter passing deliberately:** `const T&` for big read-only, `T&`/`T*` for out-params, value for small/cheap.
- **Return by value**; never return references/pointers to locals.
- **Always `break`** cases (or mark `[[fallthrough]]`); provide a `default`.
- **Prefer overloading + defaults judiciously** — avoid ambiguous combinations.
- **Prefer iteration** when recursion depth is unbounded/large; document recursion invariants.
- **Use lambdas** for local, one-off behavior passed to algorithms; name them if reused.
- **Mark compile-time-capable functions `constexpr`.**
- **Avoid `goto`**; refactor nested-loop exits into helper functions with `return`.
- **Namespaces** for library code; never `using namespace` in headers. Enable `-Wall -Wextra -Wshadow`.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- "What happens, step by step, when a function is called?" — arguments, stack frame, control transfer, return, frame pop.
- "By value vs by reference vs const-reference — when do you use each?" — the parameter-passing table.
- "Is returning a big `vector` by value slow?" — RVO/NRVO/move; expected answer: no.
- "Why must you `break` in a `switch`? What is `[[fallthrough]]`?"
- "Rewrite this recursion iteratively / what's the max depth before overflow?"
- "What does `inline` really mean?" — ODR, not just an inlining hint (ties to Ch 01).
- "Overloading vs default arguments — show an ambiguous case."
- "Write a lambda to sort descending / filter." — everyday STL usage.

**Real industry usage:**

- **Range-`for` + lambdas + algorithms** are the daily idiom of modern C++ codebases.
- **Parameter-passing discipline** (`const&` for big objects) is a reviewer's first check for performance.
- **RVO** lets APIs return containers/values cleanly (factory functions, parsers) without out-params.
- **`switch` jump tables** power state machines, opcode dispatchers, and parsers in performance-critical systems (VMs, network stacks).
- **Recursion** underlies tree/graph traversals, parsers, and divide-and-conquer; senior engineers are expected to know its stack cost and when to convert to iteration.
- **`inline` functions/variables in headers** are how header-only libraries (a huge part of the ecosystem) work.

---

## 16. FAQs

**Q: `while` vs `do-while`?**
A: `while` tests first (may run 0 times); `do-while` runs the body at least once, then tests.

**Q: Is returning a `std::vector` by value expensive?**
A: No. RVO/NRVO usually elides the copy; otherwise it's moved. Return by value for clarity.

**Q: When should a parameter be `const T&` vs `T`?**
A: `const T&` for large/expensive-to-copy read-only objects; `T` (by value) for small, cheap types (`int`, `std::string_view`) or when you need your own copy anyway.

**Q: What does `inline` really do?**
A: Its guaranteed effect is ODR: the function may be defined in multiple TUs and merged. Actual inlining is the optimizer's decision.

**Q: Why do I need `break` in `switch`?**
A: Cases fall through by default. Without `break`, execution continues into the next case. Use `[[fallthrough]]` to mark intentional fall-through.

**Q: Can I overload on return type only?**
A: No. Overloads must differ in parameters. Return type alone is not enough.

**Q: How deep can recursion go?**
A: Until the stack is exhausted (typically ~1 MB → thousands to millions of frames depending on frame size), then it crashes with a stack overflow. Bound your depth or iterate.

**Q: Are lambdas slower than functions?**
A: No. Non-capturing lambdas match function-pointer speed and are usually inlined when passed to templates like `std::sort`. `std::function` adds indirection; a raw lambda does not.

**Q: Difference between `break` and `continue`?**
A: `break` exits the loop entirely; `continue` skips to the next iteration.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `do-while` runs the body at least: A) 0 times B) 1 time C) 2 times D) n times
2. Missing `break` in a `switch` case causes: A) error B) fall-through C) infinite loop D) nothing
3. Which passes without copying a big object and forbids modification? A) `T` B) `T&` C) `const T&` D) `T*`
4. Overloads must differ in: A) return type B) parameter list C) name D) namespace
5. Returning a local by value typically triggers: A) deep copy B) RVO/move C) UB D) leak
6. `for (auto x : v)` where `v` is `vector<string>`: A) references B) copies each string C) moves D) error
7. `inline`'s guaranteed meaning is about: A) speed B) ODR (multi-TU definition) C) threading D) memory
8. Default arguments must be: A) leading B) trailing C) all params D) in the definition only
9. Which cannot be a `switch` condition type? A) int B) enum C) char D) double
10. Range-`for` requires the range to have: A) `size()` B) `begin()`/`end()` C) `[]` D) `data()`
11. `continue` in a `for` loop: A) exits loop B) skips to next iteration (runs increment) C) restarts program D) returns
12. A recursive function needs a: A) loop B) base case C) global D) pointer
13. `auto square(int x){ return x*x; }` returns: A) auto B) int C) double D) error
14. Capturing `threshold` by reference in a lambda uses: A) `[threshold]` B) `[&threshold]` C) `[=]` D) `[threshold&]`
15. init-`if` `if (auto v=f(); v)` scopes `v` to: A) whole function B) if and else C) if only D) global
16. Passing `T*` vs `T&` — pointer additionally allows: A) modification B) nullptr/optional C) copying D) overloading
17. `[[fallthrough]]` is used in: A) loops B) switch C) functions D) lambdas
18. Which is NOT a jump statement? A) break B) continue C) switch D) return
19. `consteval` function must run: A) at runtime B) at compile time C) either D) never
20. A non-capturing lambda is convertible to: A) `std::function` only B) a function pointer C) nothing D) a class only

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
int main(){ int i=0; do{ std::cout<<i; }while(++i<3); }
```
2.
```cpp
#include <iostream>
void f(int x){ x=9; }
int main(){ int a=1; f(a); std::cout<<a; }
```
3.
```cpp
#include <iostream>
void f(int& x){ x=9; }
int main(){ int a=1; f(a); std::cout<<a; }
```
4.
```cpp
#include <iostream>
int main(){ switch(2){ case 1: std::cout<<"a"; case 2: std::cout<<"b"; case 3: std::cout<<"c"; } }
```
5.
```cpp
#include <iostream>
long long fact(int n){ return n<=1?1:n*fact(n-1); }
int main(){ std::cout<<fact(4); }
```
6.
```cpp
#include <iostream>
int g(int n=2, int m=3){ return n*m; }
int main(){ std::cout<<g()<<' '<<g(4)<<' '<<g(4,5); }
```
7.
```cpp
#include <iostream>
int main(){ for(int i=0;i<5;++i){ if(i==2) continue; if(i==4) break; std::cout<<i; } }
```
8.
```cpp
#include <iostream>
int main(){ auto sq=[](int x){return x*x;}; std::cout<<sq(5); }
```
9.
```cpp
#include <iostream>
int add(int a,int b){return a+b;}
double add(double a,double b){return a+b;}
int main(){ std::cout<<add(1,2)<<' '<<add(1.5,2.5); }
```
10.
```cpp
#include <iostream>
int main(){ int t=0; for(int i=1;i<=3;++i) for(int j=1;j<=3;++j) if(i==j) t+=i; std::cout<<t; }
```

### 17.3 Debugging (10)

1. `int& bad(){ int x=5; return x; }` — what's wrong?
2. A `switch` prints extra output; likely cause & fix?
3. `for(auto s : names) total += s.size();` is slow. Fix?
4. `void f(int a=1, int b);` won't compile. Why?
5. `f(1)` is ambiguous with `f(int)` and `f(int,int=0)`. Fix approach?
6. `factorial(-1)` never returns / crashes. Fix?
7. `while (i < n);  { body }` — body runs once regardless. Bug?
8. Modifying `v` (push_back) inside `for(auto& x : v)` crashes. Why?
9. `switch(x){ case 1: int y=0; ... }` — compile error. Fix?
10. `if (n = 5) ...` always true. Fix?

### 17.4 Coding (10)

1. Write `int maxOf(const std::vector<int>&)` using a range-`for`.
2. Write `void swapRef(int&, int&)` and demonstrate.
3. Write overloaded `print(int)`, `print(double)`, `print(const std::string&)`.
4. Write `int sumTo(int n)` recursively and iteratively.
5. Write a function with a default argument `greet(name, punct="!")`.
6. Use a lambda + `std::sort` to sort a vector descending.
7. Write a `switch`-based `const char* dayName(int)` (1..7) with a default.
8. Write `bool isPrime(int)` and a loop that prints primes < 30.
9. Write `auto make_counter()` returning a lambda that increments a captured count each call.
10. Write `power(base, exp)` recursively (exp ≥ 0).

### 17.5 Advanced Coding (5)

1. Implement fast exponentiation `long long power(long long b, long long e)` in O(log e) using iteration and bit tricks (Ch 03).
2. Convert a recursive Fibonacci to an iterative O(n) version; explain the stack/time difference.
3. Write a generic `template`-free `auto maxOf(auto a, auto b)` (C++20 abbreviated template) and test with ints and doubles.
4. Implement `void quicksort(std::vector<int>&, int lo, int hi)` recursively; discuss worst-case stack depth and how to bound it.
5. Write a small state machine with an `enum class State` and a `switch` that transitions on input characters; drive it over a string.

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Trace the call stack for a recursive tree traversal and give its space complexity."
2. **(Meta)** "This function returns a big object by value — is that a performance problem? Explain RVO."
3. **(Amazon)** "Refactor this 60-line `if`-chain into a `switch` / lookup table; discuss trade-offs."
4. **(Bloomberg)** "When would you pass by pointer instead of reference?" (nullable/optional, arrays, C API).
5. **(Systems/embedded)** "Why avoid deep recursion on a device with a 16 KB stack, and what's the alternative?"

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑C, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑D, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑C, 19‑B, 20‑B.

**Output Prediction:**
1. **`012`** — do-while prints 0, then 1, then 2 (post-check `++i<3`).
2. **`1`** — by value; caller unchanged.
3. **`9`** — by reference; caller changed.
4. **`bc`** — starts at case 2, falls through to case 3 (no breaks).
5. **`24`** — 4! = 24.
6. **`6 12 20`** — g()=2*3, g(4)=4*3, g(4,5)=20.
7. **`013`** — skips 2 (continue), breaks at 4 → prints 0,1,3.
8. **`25`**.
9. **`3 4`** — int add → 3; double add → 4 (`4.0`... prints `4`).
10. **`6`** — i==j adds 1+2+3 = 6.

**Debugging:**
1. Returns a reference to a local (`x` destroyed at return) → dangling. Return by value.
2. Missing `break` → fall-through. Add `break;` (or `[[fallthrough]]`).
3. Copies each string. Use `for (const auto& s : names)`.
4. Non-default param `b` follows a default param `a`. Defaults must be trailing.
5. Remove the default or one overload; make signatures unambiguous.
6. No base case for negatives; recurses forever. Guard `if (n < 0) ...` / `if (n <= 1) return 1;` and validate input.
7. The `;` after `while(...)` is the (empty) loop body → infinite loop if condition stays true, and the `{ body }` runs once afterward. Remove the stray `;`.
8. `push_back` may reallocate → invalidates the range-`for` iterators. Don't resize while iterating; collect changes separately.
9. Declaration crosses into other cases. Wrap in braces: `case 1: { int y=0; ... } break;`.
10. Assignment not comparison. Use `if (n == 5)`.

**Coding (sketches):**
1. `int maxOf(const std::vector<int>& v){ int m=v[0]; for(int x:v) if(x>m) m=x; return m; }`
2. `void swapRef(int&a,int&b){ int t=a;a=b;b=t; }`
3. Three overloads differing by parameter type.
4. `int sumTo(int n){ return n<=0?0:n+sumTo(n-1); }` and a `for` loop version.
5. `void greet(const std::string& n,const std::string& p="!" ){ std::cout<<"Hi "<<n<<p; }`
6. `std::sort(v.begin(),v.end(),[](int a,int b){return a>b;});`
7. `switch(d){case 1:return "Mon"; ... default:return "?";}`
8. `bool isPrime(int n){ if(n<2)return false; for(int i=2;i*i<=n;++i) if(n%i==0) return false; return true; }`
9. `auto make_counter(){ int c=0; return [c]() mutable { return ++c; }; }`
10. `long long power(long long b,int e){ return e==0?1:b*power(b,e-1); }`

**Advanced (sketches):**
1.
```cpp
long long power(long long b,long long e){
    long long r=1; while(e){ if(e&1) r*=b; b*=b; e>>=1; } return r;
}
```
2. Iterative Fib keeps two variables in a loop: O(n) time, O(1) space, no stack growth (recursive naive is O(2^n)).
3. `auto maxOf(auto a, auto b){ return a>b?a:b; }` works for `maxOf(3,4)` and `maxOf(2.5,1.5)`.
4. Standard Lomuto/Hoare partition; worst case (sorted input) → O(n) recursion depth; recurse into the smaller side and loop on the larger to bound depth to O(log n).
5.
```cpp
enum class State { Start, InWord };
State s = State::Start; int words=0;
for(char c : text){
    switch(s){
      case State::Start: if(!isspace((unsigned char)c)){ ++words; s=State::InWord; } break;
      case State::InWord: if(isspace((unsigned char)c)) s=State::Start; break;
    }
}
```

---

## 18. Memory Tricks

- **"do-while does at least once"** — the body precedes the test.
- **Parameter passing: "Small by value, Big by `const&`, Change by `&`, Optional by `*`."**
- **"Return by value — the compiler R-V-Os it"** — don't fear returning big objects.
- **`switch` = "Break or Bleed"** — forget `break` and control bleeds into the next case.
- **Recursion = "Base + Progress"** — every recursion needs a base case and progress toward it.
- **Range-`for` element: "Read → `const auto&`, Write → `auto&`, Cheap → `auto`."**
- **`inline` = "In-many-files OK"** (ODR), not "make it fast."
- **Lambda capture: `[=]` copies, `[&]` refers, `[this]` grabs the object.**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Control flow lets a program decide and repeat: `if`/`else` and `switch` select (mind `switch` fall-through and use `[[fallthrough]]`), while `while`/`do-while`/`for`/range-`for` iterate (prefer range-`for` with `const auto&` to avoid copies). `break`/`continue`/`return` redirect flow; `goto` is discouraged. **Functions** are the unit of reuse: each call pushes a **stack frame** (parameters, locals, return address), runs, and pops on `return`. Choosing how to pass parameters — by value (small/cheap), `const&` (large read-only), `&`/`*` (modify/optional) — is a core performance decision. Returning by value is cheap thanks to **RVO/NRVO** and move semantics, so never return references to locals. **Overloading** distinguishes same-named functions by parameters (never by return type); **default arguments** must be trailing and can clash with overloads. **`inline`**'s real meaning is an ODR permission (define in many TUs), tying back to Ch 01. **Recursion** needs a base case and bounded depth or it overflows the stack. **Lambdas** provide inline, capturing callables that power STL algorithms with zero overhead, and modern features (init-`if`, `auto` return, trailing return, `constexpr` functions, abbreviated templates) make functions terser and more powerful. **Namespaces** organize names and drive ADL.

**Pointer-based recap:**
- → **Selection:** `if`/`else`, init-`if` (C++17), `switch` (integral/enum; **fall-through by default** → `break`/`[[fallthrough]]`).
- → **Iteration:** `while` (0+), `do-while` (1+), `for`, **range-`for`** (prefer; `const auto&` to avoid copies).
- → **Jumps:** `break` (exit loop/switch), `continue` (next iteration), `return`; avoid `goto`. No labeled break in C++.
- → **Function call:** eval args → push **stack frame** → run → `return` pops frame. Declaration before use.
- → **Passing:** value (small/cheap) · `const T&` (large read-only) · `T&`/`T*` (modify/optional) · `T&&` (move, Week 5).
- → **Return by value is cheap** (RVO/NRVO/move). **Never return ref/ptr to a local** (dangling).
- → **Overloading:** differ by parameters, not return type; resolved by best conversion. **Defaults** are trailing, in the declaration.
- → **`inline`** = ODR permission to define in multiple TUs (header-safe), not a speed guarantee.
- → **Recursion** = base case + progress; watch stack depth; convert to iteration when deep.
- → **Lambdas** `[capture](args){}` = zero-overhead inline callables for algorithms. **Namespaces** avoid clashes; ADL finds functions via argument types.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── CONTROL FLOW & FUNCTIONS CHEAT SHEET ──────────────────┐
│ SELECT:  if/else · if(init; cond) (C++17) · switch(int/enum){case:..}   │
│   switch: FALL-THROUGH default → break; or [[fallthrough]]; give default│
│ LOOP:  while(0+) · do{}while(1+) · for(i;;) · range-for(prefer)         │
│   range-for element:  const auto&  (read)  auto&  (write)  auto (cheap) │
│ JUMP:  break(exit) continue(next) return; avoid goto; no labeled break  │
│                                                                        │
│ CALL: eval args → push STACK FRAME (params/locals/ret addr) → run →    │
│        return pops frame. Declaration must precede use.                 │
│ PASS:  value(small)  const T&(big read-only)  T&/T*(modify/optional)    │
│        T&&(move,Week5).  NEVER return ref/ptr to a local.               │
│ RETURN by value = cheap (RVO/NRVO/move). Return ref only for outliving. │
│                                                                        │
│ OVERLOAD: differ by PARAMS (not return type). resolve = best conversion.│
│ DEFAULTS: trailing only, in DECLARATION. Beware overload ambiguity.     │
│ inline  : ODR — define in many TUs (header-safe). Not a speed promise.  │
│ RECURSION: base case + progress; deep → stack overflow → iterate.       │
│ LAMBDA: [cap](args) mutable ->R {body}   [=]copy [&]ref [this]object    │
│ MODERN: auto return(C++14), trailing ->T, constexpr/consteval fn,       │
│         auto params (C++20 abbreviated templates)                       │
│ NAMESPACE: ns::name; alias ns=..; never `using namespace` in headers.   │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wshadow f.cpp                      │
└────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *`switch`* → cases fall through; always `break` or `[[fallthrough]]`.
- *Range-`for`* → `const auto&` to avoid copies; don't resize while iterating.
- *Pass* → small by value, big by `const&`, modify by `&`, optional by `*`.
- *Return by value* → RVO/NRVO makes it cheap; never return a ref to a local.
- *Overload* → by parameters, not return type. *Defaults* → trailing.
- *`inline`* → ODR permission (multi-TU), not "go faster."

---

*End of Chapter 04. Next: [Chapter 05 — Preprocessor, Macros, `constexpr`/`consteval`/`constinit`, `inline`, Modules Overview](ch05-preprocessor-macros-constexpr.md).*
