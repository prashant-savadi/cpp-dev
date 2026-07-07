# Chapter 05 — Preprocessor, Macros, `constexpr`/`consteval`/`constinit`, `inline`, Modules Overview

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 8/10
>
> **Section:** S1 Programming Fundamentals | **Week:** 1 | **Prerequisites:** [Ch 01 — Compilation & Linking](ch01-compilation-model.md), [Ch 02 — Variables & Types](ch02-variables-types.md), [Ch 04 — Functions](ch04-control-flow-functions.md).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The Preprocessor Recap & Directives
   - 4.2 Object-like & Function-like Macros
   - 4.3 Macro Operators: `#`, `##`, and Variadic Macros
   - 4.4 Conditional Compilation & Predefined Macros
   - 4.5 Why Macros Are Dangerous (and the Modern Replacements)
   - 4.6 `const` vs `constexpr` (deep dive)
   - 4.7 `constexpr` Functions & Variables
   - 4.8 `consteval` (Immediate Functions, C++20)
   - 4.9 `constinit` (C++20) & the Static-Init-Order Fiasco
   - 4.10 `if constexpr` (C++17)
   - 4.11 `inline` Functions & `inline` Variables (C++17)
   - 4.12 Modules Overview (C++20)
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

- Explain what the **preprocessor** does (text substitution before compilation) and list its directives.
- Write object-like and function-like **macros**, and use `#` (stringize), `##` (token paste), and `__VA_ARGS__`.
- Use **conditional compilation** (`#ifdef`, `#if`, `#ifndef`) and common **predefined macros**.
- Enumerate the **dangers of macros** (no scope, no types, double-evaluation, debugging pain) and their **modern replacements**.
- Precisely distinguish **`const`** vs **`constexpr`**, and know when each applies.
- Write **`constexpr` functions/variables** and explain compile-time vs runtime evaluation.
- Use **`consteval`** to force compile-time evaluation and **`constinit`** to guarantee constant initialization (and avoid the static-init-order fiasco).
- Use **`if constexpr`** to select code at compile time.
- Explain **`inline` functions and `inline` variables** and their relationship to the ODR (Ch 01).
- Describe **C++20 modules** at an overview level and how they improve on headers.

---

## 2. Prerequisites

- **Ch 01** — preprocessing stage, translation units, ODR, `#include`/include guards. This chapter goes deeper into the same machinery.
- **Ch 02** — `const`, `constexpr` variables, literals, type deduction.
- **Ch 04** — functions and `inline` (we complete the `inline` story here).
- Compile with: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Two very different needs live in this chapter:

1. **Before compilation**, you sometimes need to transform the source *as text* — pull in a header, compile a block only on Windows, define a constant once. That is the **preprocessor**: a blunt, powerful, dangerous text tool that runs *before* the compiler understands any C++.
2. **During compilation**, you want the compiler to *compute* values and validate things at build time — array sizes, lookup tables, configuration — with **zero runtime cost** and full type safety. That is **`constexpr`/`consteval`/`constinit`**: the modern, type-aware replacement for most of what macros used to do.

### Analogy: two kinds of "before the show"

Think of staging a play:

- The **preprocessor** is the **stagehand with scissors and tape** working from a script *before rehearsal*: "paste in the crowd-scene pages (`#include`), cut the deleted scenes (`#if 0`), and everywhere it says `HERO`, write `Alice` (`#define`)." The stagehand doesn't understand the *meaning* of the play — they just cut and paste text. If you tell them "replace `HALF` with `1/2`" and the script says `HALF * 4`, they blindly produce `1/2 * 4` — which a literal reader computes as `2`, but the naive expansion `1/2*4` is `0` in integer math. That blind literalism is the root of every macro bug.
- **`constexpr`** is the **director computing things during rehearsal**: they *understand* the play (types, functions) and can precompute "how many chairs do we need?" so the live performance (runtime) has nothing to calculate. It's type-checked, scoped, and debuggable.

### Why modern C++ pushes you away from macros

Macros are invisible to the type system, the debugger, and scoping. `constexpr` gives you the same "compute early / define constants" power **with** types, scope, and tooling. The interview-relevant mantra: *"Prefer `constexpr`/`enum`/`inline` functions to `#define`; reserve the preprocessor for include guards and conditional compilation."*

---

## 4. Complete Explanation (Theory)

### 4.1 The Preprocessor Recap & Directives

From Ch 01: the **preprocessor** runs first and does pure **text manipulation** on lines starting with `#` (**directives**). It knows nothing about C++ types or scope. The directives:

| Directive | Purpose |
|-----------|---------|
| `#include` | paste a file's contents here |
| `#define` / `#undef` | define / remove a macro |
| `#if` / `#elif` / `#else` / `#endif` | conditional compilation on constant expressions |
| `#ifdef` / `#ifndef` | conditional on whether a macro is defined |
| `#pragma` | compiler-specific instruction (e.g., `#pragma once`) |
| `#error` / `#warning` | emit a diagnostic and (for `#error`) stop |
| `#line` | override reported line number/file |

The output is a **translation unit** with no `#` directives left (Ch 01, §4.6).

### 4.2 Object-like & Function-like Macros

An **object-like macro** replaces a name with text:

```cpp
#define PI 3.14159
#define BUFFER_SIZE 1024
double c = 2 * PI * r;   // → 2 * 3.14159 * r
```

A **function-like macro** takes arguments (still pure text substitution — *not* a function call):

```cpp
#define SQUARE(x) ((x) * (x))
int y = SQUARE(3 + 1);   // → ((3 + 1) * (3 + 1)) == 16
```

**Always fully parenthesize** each parameter *and* the whole body. Without it:

```cpp
#define BAD(x) x * x
int z = BAD(3 + 1);      // → 3 + 1 * 3 + 1 == 7  (not 16!)
```

Macros have **no scope** (they apply from `#define` to end of TU or `#undef`) and **no type checking**.

### 4.3 Macro Operators: `#`, `##`, and Variadic Macros

- **`#` (stringize):** turns a macro argument into a string literal.
  ```cpp
  #define STR(x) #x
  STR(hello world)   // → "hello world"
  #define SHOW(expr) std::cout << #expr " = " << (expr) << '\n'
  SHOW(2 + 3);        // prints:  2 + 3 = 5
  ```
- **`##` (token paste):** concatenates two tokens into one.
  ```cpp
  #define CONCAT(a, b) a##b
  int CONCAT(foo, 42) = 5;   // → int foo42 = 5;
  ```
- **Variadic macros (`...` / `__VA_ARGS__`):** accept a variable number of arguments — the basis of logging macros.
  ```cpp
  #define LOG(fmt, ...) std::printf(fmt "\n", __VA_ARGS__)
  LOG("x=%d y=%d", x, y);
  // C++20 adds __VA_OPT__ to handle the zero-argument case cleanly.
  #define LOG2(fmt, ...) std::printf(fmt "\n" __VA_OPT__(,) __VA_ARGS__)
  ```

### 4.4 Conditional Compilation & Predefined Macros

Conditional compilation includes/excludes code *before* the compiler sees it — used for platform code, feature flags, debug builds, and header guards.

```cpp
#ifdef _WIN32
    // Windows-only code
#elif defined(__linux__)
    // Linux-only code
#endif

#if __cplusplus >= 202002L
    // C++20 or later
#endif

#ifndef NDEBUG
    // debug-only checks (NDEBUG defined in release turns off assert)
#endif
```

Useful **predefined macros**:

| Macro | Meaning |
|-------|---------|
| `__cplusplus` | language version (`202002L` for C++20) |
| `__FILE__`, `__LINE__` | current file / line (used by `assert`, logging) |
| `__func__` | current function name (technically a predefined identifier) |
| `__DATE__`, `__TIME__` | compile date/time |
| `NDEBUG` | when defined, disables `assert()` |
| `_WIN32`, `__linux__`, `__APPLE__` | platform detection |
| `__GNUC__`, `__clang__`, `_MSC_VER` | compiler detection |

`#if 0 ... #endif` is a clean way to comment out a block (even one containing `/* */` comments).

### 4.5 Why Macros Are Dangerous (and the Modern Replacements)

Macros are pure text substitution, so they suffer problems real functions/constants don't:

1. **No scope / namespace** — a macro `#define max(a,b) ...` clobbers `std::max`, member functions named `max`, etc. everywhere below it.
2. **No type safety** — `SQUARE("hi")` may "compile" into nonsense; no overloading.
3. **Double evaluation of side effects** — `#define MAX(a,b) ((a)>(b)?(a):(b))` then `MAX(i++, j)` may increment `i` twice.
4. **Debugging pain** — the debugger sees the *expanded* text, not the macro; error messages point at expansion sites.
5. **Precedence bugs** — missing parentheses (§4.2).
6. **Invisible in tooling** — no `go to definition`, no type info.

Modern replacements:

| Macro use | Modern replacement |
|-----------|--------------------|
| `#define PI 3.14159` | `constexpr double PI = 3.14159;` (typed, scoped) |
| `#define MAX(a,b) ...` | `std::max(a, b)` / a `constexpr`/template function |
| `#define SQUARE(x) ...` | `constexpr auto square(auto x){ return x*x; }` |
| `#define RED 0` (enums) | `enum class Color { Red, Green };` |
| header include guards | `#pragma once` (still a preprocessor use — that's fine) |
| conditional compilation | still the preprocessor (legit) or `if constexpr` where possible |

The two *legitimate* remaining uses of the preprocessor: **include guards** and **conditional compilation** (platform/feature/debug). Almost everything else should be `constexpr`, `enum class`, `inline` functions, or templates.

### 4.6 `const` vs `constexpr` (deep dive)

Both make something read-only, but they answer different questions:

- **`const`** = "**read-only** after initialization." The value may be computed at **runtime**.
  ```cpp
  int n = readFromUser();
  const int limit = n * 2;   // const, but NOT known at compile time
  ```
- **`constexpr`** = "**usable in a constant expression** (known at **compile time**)." A `constexpr` variable is implicitly `const` *and* must be initialized by a constant expression.
  ```cpp
  constexpr int limit = 10 * 2;   // computed by the compiler; usable as array size
  int arr[limit];                  // OK — compile-time constant
  ```

So: **every `constexpr` is `const`, but not every `const` is `constexpr`.** Use `constexpr` when you need a *true compile-time constant* (array sizes, template arguments, `case` labels, `static_assert`); use `const` for "I won't modify this" when the value can be a runtime value.

### 4.7 `constexpr` Functions & Variables

A **`constexpr` function** *can* be evaluated at compile time when called with constant arguments, and falls back to runtime otherwise:

```cpp
constexpr long long factorial(int n) {
    long long r = 1;
    for (int i = 2; i <= n; ++i) r *= i;   // loops/branches allowed since C++14
    return r;
}

constexpr auto f5 = factorial(5);   // computed at COMPILE time → 120
int x = readInt();
long long fr = factorial(x);        // same function, runs at RUNTIME
static_assert(factorial(5) == 120); // used in a constant expression
```

Rules (progressively relaxed over standards):
- C++11: essentially a single `return`. C++14: loops, local vars, multiple statements. C++20: `constexpr` can use `try`/`catch` (no throwing at compile time), `new`/`delete` (must be freed within the same evaluation → enables `constexpr std::vector`/`std::string`), and virtual calls.
- A `constexpr` function is **implicitly `inline`** (header-safe, Ch 01/§4.11).
- If a `constexpr` function is called in a context requiring a constant (like `static_assert` or array size) but *can't* be constant-evaluated, it's a **compile error** — which is a feature: it validates at build time.

`std::is_constant_evaluated()` (C++20) lets a function detect which mode it's running in.

### 4.8 `consteval` (Immediate Functions, C++20)

A **`consteval` function** ("immediate function") **must** produce a compile-time constant — every call is evaluated at compile time, or it's an error. Use it when runtime evaluation would be a bug.

```cpp
consteval int cube(int x) { return x * x * x; }

constexpr int a = cube(3);   // OK: 27 at compile time
int r = readInt();
// int b = cube(r);          // ERROR: argument not a constant expression
```

`constexpr` = "**may** run at compile time"; `consteval` = "**must** run at compile time." A great fit for compile-time factories, reflection helpers, and validated literals.

### 4.9 `constinit` (C++20) & the Static-Init-Order Fiasco

**`constinit`** guarantees a variable with **static storage duration** is **initialized with a constant** (at compile time), *without* making it `const` — so it can still be mutated at runtime.

```cpp
constinit int counter = 10;   // guaranteed constant-initialized; still mutable
void bump() { ++counter; }    // OK: not const
```

Why it matters — the **static initialization order fiasco**: across different translation units, the order in which non-local `static`/global objects are initialized is **unspecified**. If a global in `a.cpp` uses a global in `b.cpp` during its (dynamic) initialization, it may read an uninitialized value → subtle crashes.

```text
   TU a.cpp:  Global A = f(B);   // needs B initialized first
   TU b.cpp:  Global B = ...;
   Init order across TUs is UNSPECIFIED → A may see B == garbage.
```

`constinit` forces **constant initialization** (which happens at compile time, before any dynamic init), eliminating the ordering hazard for that variable. (Other classic fixes: the *Construct-On-First-Use* idiom — a function-local `static` returned by reference — which we saw in Ch 02/Ch 04.)

Summary of the three `const*`:
- **`constexpr`** — compile-time constant *value* (implies `const`).
- **`consteval`** — a *function* that must run at compile time.
- **`constinit`** — a static *variable* guaranteed constant-initialized, but **not** `const` (still mutable).

### 4.10 `if constexpr` (C++17)

`if constexpr (cond)` chooses a branch **at compile time**; the *discarded* branch is not instantiated (so it need not even be valid for the current types). Essential in templates (Week 5) but useful anywhere the condition is a constant.

```cpp
template <typename T>
auto describe(T v) {
    if constexpr (std::is_integral_v<T>)
        return v * 2;              // only compiled when T is integral
    else
        return v + v;              // only compiled otherwise
}
```

Unlike a normal `if`, the false branch is *discarded at compile time* — so code that would be ill-formed for the other type is never checked.

### 4.11 `inline` Functions & `inline` Variables (C++17)

Completing the `inline` story from Ch 01/Ch 04:

- **`inline` function** — its guaranteed meaning is **ODR relaxation**: the same definition may appear in multiple TUs (typically via a header) and the linker merges them. Actual inlining is the optimizer's choice. `constexpr` functions and in-class member definitions are implicitly `inline`.
- **`inline` variable (C++17)** — the same relaxation for *variables*: you can define a global/`static` data member in a **header** without a "multiple definition" linker error.
  ```cpp
  // config.h
  #pragma once
  inline constexpr double kPi = 3.14159265358979;  // one entity, header-only
  inline int gCallCount = 0;                        // shared global, header-defined
  ```
  This finally makes header-only libraries with global constants/state clean — previously you needed `extern` + one `.cpp` definition (Ch 01, §4.7).

### 4.12 Modules Overview (C++20)

**Modules** are the long-term replacement for the textual `#include` model (Ch 01). Instead of pasting header text into every TU, a module is compiled **once** into a binary interface that other TUs `import`.

```cpp
// math.ixx / math.cppm  — a module interface unit
export module math;              // declares the module

export int add(int a, int b) {   // exported: visible to importers
    return a + b;
}
int helper() { return 0; }       // NOT exported: private to the module
```

```cpp
// main.cpp
import math;                     // no textual paste, no preprocessor
int main() { return add(2, 3); }
```

The standard library itself can be imported (`import std;` in C++23-capable toolchains).

Benefits over headers:

| Aspect | Headers (`#include`) | Modules (`import`) |
|--------|----------------------|--------------------|
| Mechanism | textual paste per TU | compiled interface, imported once |
| Compile speed | slow (re-parse big headers everywhere) | much faster (parse once) |
| Macro leakage | macros bleed across includes | macros **don't** leak across `import` |
| Include order | order-sensitive | order-independent |
| ODR pitfalls | many | far fewer |

**Caveat (2026):** toolchain and build-system support is still maturing across GCC/Clang/MSVC and CMake; many production codebases still use headers. Know modules conceptually and expect the migration to accelerate. Full treatment: **Chapter 37**.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Where each feature acts in the pipeline

```text
  source.cpp
     │
     ▼
 ┌───────────────┐   PREPROCESSOR (text only, no types)
 │  #include      │   • #define / macros expand HERE
 │  #ifdef        │   • #if / #ifdef choose text HERE
 │  #define       │   • #pragma once dedups HERE
 └───────────────┘
     │  translation unit
     ▼
 ┌───────────────┐   COMPILER (types, semantics)
 │ constexpr eval │   • constexpr / consteval computed HERE
 │ if constexpr   │   • if constexpr picks branch HERE
 │ inline merge   │   • inline fn/var definitions marked mergeable
 └───────────────┘
     │
     ▼  ... assemble, LINK (inline defs merged, Ch 01) ...
```

### 5.2 Macro expansion (blind text paste) vs `constexpr` (typed compute)

```text
  MACRO:   #define SQ(x) ((x)*(x))
           SQ(3+1)  ──text──►  ((3+1)*(3+1))  ──compiler──► 16
           (no type check; parentheses YOU must add)

  CONSTEXPR: constexpr int sq(int x){ return x*x; }
           sq(3+1)  ──compiler evaluates──► 16
           (typed, scoped, debuggable, single evaluation of 3+1)
```

### 5.3 `const` vs `constexpr` vs `consteval` vs `constinit`

```text
  const      : read-only ; value may be RUNTIME-computed
  constexpr  : read-only ; value MUST be COMPILE-TIME (implies const)
  consteval  : a FUNCTION that MUST evaluate at compile time
  constinit  : a STATIC variable guaranteed COMPILE-TIME-initialized,
               but NOT const (still mutable at runtime)

               compile-time?   const?      applies to
  const           maybe          yes        var
  constexpr       YES            yes        var / fn
  consteval       YES(always)    n/a        fn only
  constinit       YES(init)      NO         static/global var
```

### 5.4 Static-init-order fiasco

```text
   a.cpp                      b.cpp
   ┌──────────────┐           ┌──────────────┐
   │ Global A =    │  needs   │ Global B = 5; │
   │   compute(B); │ ───────► │               │
   └──────────────┘           └──────────────┘
   Cross-TU init order = UNSPECIFIED.
   If A initializes before B → A reads garbage B.  💥
   FIX: constinit B (constant-init, before any dynamic init),
        or Construct-On-First-Use (function-local static).
```

---

## 6. Syntax Reference

```cpp
// ---- Preprocessor ----
#include <header>            // system header
#include "local.h"          // local header
#define NAME value           // object-like macro
#define F(a,b) ((a)+(b))     // function-like macro (parenthesize!)
#undef NAME
#define STR(x) #x            // stringize
#define CAT(a,b) a##b        // token paste
#define LOG(fmt,...) printf(fmt "\n" __VA_OPT__(,) __VA_ARGS__)  // C++20
#ifdef NAME / #ifndef NAME / #if EXPR / #elif / #else / #endif
#if defined(A) && !defined(B)
#pragma once
#error "message"

// ---- const / constexpr family ----
const int a = runtimeValue;         // read-only, runtime-ok
constexpr int b = 4 * 8;            // compile-time constant (also const)
constexpr int sq(int x){ return x*x; }   // may run at compile time
consteval int cube(int x){ return x*x*x; } // MUST run at compile time
constinit int g = 42;              // static var, constant-initialized, mutable

// ---- if constexpr ----
if constexpr (std::is_integral_v<T>) { /* compiled only if true */ }

// ---- inline ----
inline int twice(int x){ return x+x; }        // function (header-safe)
inline constexpr double kPi = 3.14159;         // variable (C++17, header-safe)

// ---- Modules (C++20) ----
export module mymod;      // interface unit
export int api();         // exported
import mymod;             // consumer
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Macro pitfalls: parentheses & double evaluation

```cpp
// macro_pitfalls.cpp
#include <iostream>

#define BAD_SQ(x)  x * x
#define GOOD_SQ(x) ((x) * (x))
#define BAD_MAX(a,b) ((a) > (b) ? (a) : (b))

int main() {
    std::cout << "BAD_SQ(3+1)  = " << BAD_SQ(3 + 1)  << '\n';  // 3 + 1*3 + 1 = 7
    std::cout << "GOOD_SQ(3+1) = " << GOOD_SQ(3 + 1) << '\n';  // 16

    int i = 5;
    int m = BAD_MAX(i++, 2);     // i++ evaluated TWICE (i becomes 7)
    std::cout << "m=" << m << " i=" << i << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic macro_pitfalls.cpp -o macro_pitfalls && ./macro_pitfalls
```

Expected output:

```text
BAD_SQ(3+1)  = 7
GOOD_SQ(3+1) = 16
m=6 i=7
```

(`m` is `6` because the winning branch evaluates `i++` a second time: first compare `5 > 2` using `i=5→6`, then return `i++` again `6→7`, yielding `6`. The exact value is *unspecified/confusing* — which is the whole point: avoid such macros.)

### Example 2 — `constexpr` replacing a macro (typed, compile-time)

```cpp
// constexpr_fn.cpp
#include <iostream>
#include <array>

constexpr int square(int x) { return x * x; }

int main() {
    constexpr int n = square(4);        // compile-time → 16
    std::array<int, n> a{};             // n usable as a size
    static_assert(square(5) == 25);     // validated at compile time

    int r = 6;
    std::cout << "runtime square(6) = " << square(r) << '\n';  // runs at runtime
    std::cout << "array size = " << a.size() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic constexpr_fn.cpp -o constexpr_fn && ./constexpr_fn
```

Expected output:

```text
runtime square(6) = 36
array size = 16
```

### Example 3 — Compile-time lookup table with a `constexpr` loop

```cpp
// table.cpp
#include <iostream>
#include <array>

constexpr std::array<int, 10> makeSquares() {
    std::array<int, 10> t{};
    for (int i = 0; i < 10; ++i) t[i] = i * i;   // loop allowed in constexpr (C++14+)
    return t;
}

int main() {
    constexpr auto sq = makeSquares();   // built entirely at compile time
    static_assert(sq[9] == 81);
    for (int v : sq) std::cout << v << ' ';
    std::cout << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic table.cpp -o table && ./table
```

Expected output:

```text
0 1 4 9 16 25 36 49 64 81
```

### Example 4 — `consteval` forces compile-time

```cpp
// consteval.cpp
#include <iostream>

consteval int cube(int x) { return x * x * x; }

int main() {
    constexpr int c = cube(3);   // OK, 27 at compile time
    std::cout << c << '\n';
    // int r = 4; int bad = cube(r);  // <-- would be a COMPILE ERROR (r not constant)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic consteval.cpp -o consteval && ./consteval
```

Expected output:

```text
27
```

### Example 5 — `if constexpr` selecting behavior by type

```cpp
// ifconstexpr.cpp
#include <iostream>
#include <type_traits>
#include <string>

template <typename T>
std::string kind(const T&) {
    if constexpr (std::is_integral_v<T>)      return "integer";
    else if constexpr (std::is_floating_point_v<T>) return "floating";
    else                                       return "other";
}

int main() {
    std::cout << kind(42)   << '\n';   // integer
    std::cout << kind(3.14) << '\n';   // floating
    std::cout << kind(std::string{"x"}) << '\n'; // other
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ifconstexpr.cpp -o ifconstexpr && ./ifconstexpr
```

Expected output:

```text
integer
floating
other
```

### Example 6 — Conditional compilation & predefined macros

```cpp
// conditional.cpp
#include <iostream>

int main() {
    std::cout << "C++ version: " << __cplusplus << '\n';
#if defined(_WIN32)
    std::cout << "Platform: Windows\n";
#elif defined(__linux__)
    std::cout << "Platform: Linux\n";
#elif defined(__APPLE__)
    std::cout << "Platform: macOS\n";
#else
    std::cout << "Platform: unknown\n";
#endif
    std::cout << "Compiled from " << __FILE__ << " line " << __LINE__ << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic conditional.cpp -o conditional && ./conditional
```

Expected output (Linux example):

```text
C++ version: 202002
Platform: Linux
Compiled from conditional.cpp line 14
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 1's `BAD_SQ(3 + 1)`** exactly as the preprocessor and then the compiler handle it — this is the canonical macro interview question.

**Step 1 — Preprocessor sees the macro.** `#define BAD_SQ(x) x * x`. The macro body is literally the tokens `x * x`.

**Step 2 — Substitute the argument textually.** The argument token sequence is `3 + 1`. The preprocessor replaces every `x` in the body with *those exact tokens, no parentheses added*:
```text
   BAD_SQ(3 + 1)   →   3 + 1 * 3 + 1
```

**Step 3 — The compiler now parses `3 + 1 * 3 + 1`.** It applies normal precedence (Ch 03): `*` before `+`:
```text
   3 + (1 * 3) + 1  =  3 + 3 + 1  =  7
```
So `BAD_SQ(3+1)` yields **7**, not the intended 16.

**Step 4 — Why `GOOD_SQ` works.** `#define GOOD_SQ(x) ((x) * (x))` expands to `((3 + 1) * (3 + 1))` → `(4 * 4)` → **16**. The parentheses around each `x` protect the argument's internal structure, and the outer parentheses protect against surrounding operators.

**Step 5 — The double-evaluation trap (`BAD_MAX(i++, 2)`).** Expands to `((i++) > (2) ? (i++) : (2))`. If `i++` wins the comparison, `i++` appears **again** in the result — so `i` is incremented up to twice, and the returned value depends on evaluation details. A real `constexpr`/template function (`std::max`) evaluates each argument exactly once.

**Takeaway the interviewer wants:** *"Macros are textual; they don't respect precedence or evaluate arguments once. Parenthesize everything, and prefer `constexpr`/`inline` functions which are typed and evaluate arguments exactly once."*

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/14/17/20) |
|--------|-------------------|--------------------------|
| Named constant | `#define PI 3.14` | `constexpr double PI = 3.14;` |
| Small helper | `#define SQ(x) ((x)*(x))` | `constexpr`/`inline` function |
| Enumerated values | `#define RED 0` | `enum class Color { Red };` |
| Compile-time compute | template metaprogramming | `constexpr`/`consteval` functions |
| Header constant/global | `extern` + one `.cpp` def | `inline constexpr` / `inline` variable (C++17) |
| Type-based branching | tag dispatch / SFINAE | `if constexpr` (C++17) |
| Forced compile-time | not possible | `consteval` (C++20) |
| Safe static init | Construct-On-First-Use idiom | `constinit` (C++20) + idiom |
| Sharing declarations | headers + include guards | **modules** (C++20) |

Modern header-safe constant/global (contrast with legacy `extern`):

```cpp
// legacy: constants.h + constants.cpp
// header:  extern const double PI;
// source:  const double PI = 3.14159;

// modern: constants.h ONLY
#pragma once
inline constexpr double PI = 3.14159;   // one definition, header-only
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Preprocessor/macros | yes (text) | yes (text) | **no** | `macro_rules!` (hygienic AST macros) | no (decorators/metaclasses differ) |
| Compile-time constants | `constexpr`/`consteval` | `#define`, `const`, `enum` | `static final` (limited) | `const`, `const fn` | none (runtime constants by convention) |
| Compile-time functions | `constexpr`/`consteval` | none (macros only) | none | `const fn` | none |
| Conditional compilation | `#if`/`#ifdef` | `#if`/`#ifdef` | none (build tools) | `#[cfg(...)]` attributes | none (runtime `if`) |
| Modules | modules (C++20) | none (headers) | packages/`import` | `mod`/`use` | `import` |
| Constant folding | yes | yes | JIT | yes | limited |
| Macro hygiene | **none** (textual) | none | n/a | **hygienic** (safe) | n/a |

**Big picture:** C++ inherits C's dangerous textual preprocessor but *adds* a type-safe compile-time layer (`constexpr`/`consteval`) that supersedes most macro uses. Rust's macros are hygienic (operate on the AST, respect scope) and it uses `#[cfg]` for conditional compilation and `const fn` for compile-time evaluation — a much safer design. Java and Python have no preprocessor at all; they rely on build tools and runtime constructs. Modules bring C++ closer to the real module systems of Rust/Java/Python.

---

## 11. Compiler Behavior & Memory Implications

- **Macros produce no symbols.** They vanish during preprocessing — nothing for the debugger or linker to see. `constexpr` constants may or may not occupy storage (often folded into instructions; ODR-used ones get storage).
- **`constexpr`/`consteval` results are baked into the binary** as immediate values or `.rodata` — zero runtime computation.
- **`inline` variables** get a single, merged definition across TUs (COMDAT/weak symbols); the linker deduplicates. This is what makes `inline constexpr` header constants ODR-safe (Ch 01).
- **`constinit`** guarantees *constant initialization*, which happens at **compile/link time** (stored in `.data`/`.rodata`), before any dynamic initializer runs — sidestepping the cross-TU init-order problem.
- **`if constexpr`** discards the untaken branch entirely — no code is generated for it, and it isn't even type-checked against the current template arguments.
- **Modules** emit a **Binary Module Interface (BMI/CMI)** consumed by importers; macros defined in a module do **not** leak to importers (unlike header macros), reducing accidental ODR/macro collisions.

---

## 12. Performance Considerations

- **`constexpr`/`consteval` move computation to build time** → zero runtime cost for constants, tables, hashes, and validation. Great for hot paths and embedded (precompute in ROM/`.rodata`).
- **Macros vs `constexpr` functions:** both can produce identical optimized code, but `constexpr` functions are type-safe and single-evaluation; there is **no runtime performance reason to prefer macros** in modern C++.
- **Compile-time cost:** heavy `constexpr` computation (huge loops/tables) increases *build* time and memory; keep compile-time work reasonable.
- **`if constexpr`** eliminates dead branches at compile time, avoiding runtime type checks and enabling specialization without virtual dispatch.
- **Modules dramatically cut compile time** at scale by parsing interfaces once instead of re-parsing giant headers per TU (Ch 01, §12). This is a *build*-performance win, not a runtime one.
- **`inline` functions** let the optimizer inline across TU boundaries (or use LTO), removing call overhead for small hot helpers.

---

## 13. Common Mistakes

- **Unparenthesized macros** — `#define SQ(x) x*x` → precedence bugs. Parenthesize every parameter and the whole body.
- **Macro double-evaluation** — `MAX(i++, j)` evaluates `i++` twice. Use `std::max`/functions.
- **Macros clobbering names** — `#define max ...` breaks `std::max`. Don't `#define` common names; prefer `constexpr`/functions.
- **`#define` for constants** instead of `constexpr` — loses type, scope, and debuggability.
- **Assuming `const` means compile-time** — it doesn't; use `constexpr` for array sizes/`static_assert`.
- **Calling a non-`constexpr` function in a constant context** — compile error; mark it `constexpr`.
- **Expecting `consteval` to accept runtime args** — it won't; that's the point.
- **Ignoring the static-init-order fiasco** for cross-TU globals — use `constinit` or Construct-On-First-Use.
- **Missing include guard / `#pragma once`** — redefinition errors (Ch 01).
- **Header globals without `inline`** — `int g = 0;` in a header → multiple-definition linker error (Ch 01). Use `inline`.
- **Deeply nested `#ifdef`** spaghetti — hard to read; minimize and isolate platform code.
- **Using a regular `if` where `if constexpr` is needed** in templates — the false branch still gets type-checked and may not compile.

---

## 14. Best Practices & Coding Standards

- **Prefer `constexpr`/`inline` functions and `enum class` to `#define`** (Core Guidelines ES.30–ES.31, "Don't use macros for constants or functions").
- **Reserve the preprocessor** for include guards (`#pragma once`) and genuine conditional compilation (platform/feature/debug).
- **Fully parenthesize** any macro you must write; consider a trailing-`do{}while(0)` wrapper for statement macros.
- **Use `constexpr`** for anything that can be a compile-time constant; use `consteval` when runtime evaluation would be a bug.
- **Use `constinit`** for static/global variables that must be constant-initialized (or the Construct-On-First-Use idiom).
- **Put header constants as `inline constexpr`** and header globals as `inline` (C++17) — never bare non-inline definitions in headers.
- **Use `if constexpr`** in templates to branch on `type_traits` instead of SFINAE where possible.
- **UPPER_CASE only for macros**; never name non-macros in all caps (so macro collisions are visible).
- **Prefer `enum class`** over macro constants for related values (scoped, typed).
- **Adopt modules** where your toolchain/build supports them for faster, cleaner builds. Enable `-Wall -Wextra`.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- "What does `SQUARE(3+1)` expand to for `#define SQUARE(x) x*x`?" — `3+1*3+1 = 7`; explain textual substitution + precedence.
- "Difference between `const` and `constexpr`?" — read-only vs compile-time constant.
- "`constexpr` vs `consteval` vs `constinit`?" — may/must run at compile time / must be constant-initialized (mutable).
- "Why are macros dangerous?" — no scope/type, double evaluation, debugging, precedence.
- "How do you make a header-only constant without ODR problems?" — `inline constexpr`.
- "What is the static initialization order fiasco and how do you fix it?" — `constinit` / Construct-On-First-Use.
- "What does `if constexpr` do that a normal `if` can't?" — discards the untaken branch at compile time.
- "What problems do C++20 modules solve?" — textual include cost, macro leakage, ODR, order sensitivity.

**Real industry usage:**

- **`constexpr` lookup tables, hashes, and configuration** are standard in high-performance systems (game engines, HFT, embedded firmware) to eliminate runtime work.
- **Conditional compilation** is unavoidable for cross-platform code (Windows/Linux/macOS), feature flags, and debug/release differences.
- **Logging macros** (using `#`, `__FILE__`, `__LINE__`, `__VA_ARGS__`) remain common because they capture call-site context that functions can't easily get (though `std::source_location` (C++20) is now an alternative).
- **`inline` variables** power modern header-only libraries (a huge slice of the ecosystem: fmt, spdlog, nlohmann/json).
- **Modules** are being adopted incrementally; large orgs track their toolchain's support to cut build times.
- **`constinit`** appears in systems that need deterministic startup and want to avoid init-order bugs.

---

## 16. FAQs

**Q: `const` vs `constexpr`?**
A: `const` = read-only (value can be runtime-computed). `constexpr` = a true compile-time constant (usable as array size, `static_assert`, template arg) and also `const`.

**Q: When do I need `constexpr` on a function?**
A: When you want it usable in constant expressions (compile-time). It still works at runtime for non-constant arguments.

**Q: `constexpr` vs `consteval`?**
A: `constexpr` *may* run at compile time; `consteval` *must* (every call is compile-time or an error).

**Q: What is `constinit` for?**
A: To guarantee a static/global variable is constant-initialized (avoiding the init-order fiasco) while still allowing runtime mutation (it's not `const`).

**Q: Are macros ever OK?**
A: Yes — include guards and conditional compilation. For constants/functions, prefer `constexpr`/`inline`/`enum class`.

**Q: Why does `#define SQUARE(x) x*x` give wrong results?**
A: Textual substitution ignores precedence: `SQUARE(3+1)` → `3+1*3+1 = 7`. Parenthesize: `((x)*(x))`, or use a function.

**Q: How do I define a global constant in a header safely?**
A: `inline constexpr T name = value;` (C++17) — one merged definition, no ODR violation.

**Q: What do modules give me over headers?**
A: Parse-once compilation (faster builds), no macro leakage, order independence, fewer ODR pitfalls.

**Q: Is `if constexpr` just an optimization?**
A: No — it *discards* the untaken branch at compile time, so that branch isn't instantiated/type-checked. This enables code valid for one type but not another in the same template.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. The preprocessor runs: A) after compilation B) before compilation C) at link time D) at runtime
2. `#define SQ(x) x*x` then `SQ(2+3)` yields: A) 25 B) 11 C) 6 D) 10
3. `constexpr` implies: A) `volatile` B) `const` C) `static` D) `inline` only
4. `consteval` functions run: A) at runtime B) at compile time only C) either D) never
5. `constinit` variables are: A) always const B) constant-initialized, still mutable C) runtime-init D) thread-local
6. Which is a legitimate modern use of the preprocessor? A) constants B) small functions C) include guards D) enums
7. `#` in a macro means: A) comment B) stringize C) paste D) include
8. `##` in a macro means: A) stringize B) token paste C) comment D) divide
9. `__cplusplus` for C++20 is: A) 201703L B) 202002L C) 201402L D) 202302L
10. `if constexpr` discards the false branch: A) at runtime B) at compile time (not instantiated) C) never D) only in loops
11. An `inline` variable (C++17) allows: A) faster access B) header definition without ODR error C) threading D) constant folding
12. Which is NOT known at compile time necessarily? A) `constexpr int` B) `const int = runtimeVal` C) `enum` value D) literal
13. Macros have: A) function scope B) no scope (textual) C) class scope D) block scope
14. `#ifdef NDEBUG` typically disables: A) optimization B) `assert()` C) inlining D) linking
15. A `constexpr` function called with runtime args: A) errors B) runs at runtime C) is UB D) is skipped
16. The static-init-order fiasco concerns: A) locals B) cross-TU global init order C) heap D) macros
17. Modules improve compile time by: A) skipping linking B) parsing interfaces once C) removing types D) inlining
18. Which prevents macros from leaking across `import`? A) headers B) modules C) `#pragma once` D) `extern`
19. `#define MAX(a,b) ((a)>(b)?(a):(b))` then `MAX(i++,j)`: A) safe B) evaluates i++ possibly twice C) errors D) always j
20. `static_assert(cond)` requires `cond` to be: A) runtime bool B) a constant expression C) `const` D) `inline`

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#define SQ(x) x*x
int main(){ std::cout << SQ(2+3); }
```
2.
```cpp
#include <iostream>
#define SQ(x) ((x)*(x))
int main(){ std::cout << SQ(2+3); }
```
3.
```cpp
#include <iostream>
#define STR(x) #x
int main(){ std::cout << STR(a b c); }
```
4.
```cpp
#include <iostream>
constexpr int f(int n){ return n<=1?1:n*f(n-1); }
int main(){ std::cout << f(4); }
```
5.
```cpp
#include <iostream>
#define CAT(a,b) a##b
int main(){ int xy=7; std::cout << CAT(x,y); }
```
6.
```cpp
#include <iostream>
int main(){
#if 0
   std::cout << "A";
#else
   std::cout << "B";
#endif
}
```
7.
```cpp
#include <iostream>
constinit int g = 5;
int main(){ ++g; std::cout << g; }
```
8.
```cpp
#include <iostream>
#include <type_traits>
template<class T> auto z(T v){ if constexpr(std::is_integral_v<T>) return 1; else return 2; }
int main(){ std::cout << z(5) << z(2.0); }
```
9.
```cpp
#include <iostream>
#define N 3
#define N 4
int main(){ std::cout << N; }   // what does the compiler do?
```
10.
```cpp
#include <iostream>
consteval int c(int x){ return x+1; }
int main(){ constexpr int a=c(9); std::cout<<a; }
```

### 17.3 Debugging (10)

1. `#define AREA(w,h) w*h` then `AREA(2+1,3)` gives 5 not 9. Fix?
2. `#define MAX(a,b) a>b?a:b` then `int x = MAX(1,2)+1;` is wrong. Fix (two issues)?
3. `const int n = getSize(); int arr[n];` fails to compile. Fix?
4. A header has `double PI = 3.14;`; two TUs include it → multiple definition. Fix?
5. `consteval int f(int x){return x;} int r=5; int y=f(r);` won't compile. Why?
6. Two globals across TUs crash at startup (one reads the other). Diagnosis & fix?
7. `#define TRUE 1` then including a library that has `enum { TRUE }` breaks. Why & fix?
8. In a template, a normal `if (std::is_pointer_v<T>) *p = ...;` fails to compile for non-pointers. Fix?
9. `assert(x > 0)` never fires even on bad input in release. Why?
10. `#define SQUARE(x) ((x)*(x))` used as `SQUARE(++i)` corrupts `i`. Why & fix?

### 17.4 Coding (10)

1. Replace `#define PI 3.14159` with a proper `constexpr` and use it.
2. Write a `constexpr` `int gcd(int,int)` and `static_assert` a few values.
3. Write a function-like macro `MIN(a,b)` correctly parenthesized, then rewrite it as a `constexpr` function; note the difference.
4. Write a stringize+show macro `SHOW(expr)` that prints `expr = value`.
5. Build a `constexpr std::array` of the first 10 triangular numbers.
6. Write a `consteval` function that returns the length of a string literal at compile time.
7. Use `if constexpr` to write `to_string`-like behavior differing for integral vs floating types.
8. Define a header-only `inline constexpr` config constant and use it from two functions.
9. Use conditional compilation to print a different message per platform.
10. Write a `constinit` global counter and a function that increments and returns it.

### 17.5 Advanced Coding (5)

1. Implement a `constexpr` compile-time string hash (FNV-1a) and use it in a `switch`-like dispatch (`switch(hash(cmd))`).
2. Write a variadic logging macro using `__VA_OPT__` that works with **zero** extra arguments, and test both cases.
3. Implement a `consteval` function that validates a format string (e.g., counts `%` specifiers) at compile time and rejects malformed literals.
4. Build a `constexpr` sieve of Eratosthenes producing a `std::array<bool, N>` of primality, and `static_assert` a few primes.
5. Demonstrate `std::is_constant_evaluated()` in a `constexpr` function that uses a fast path at compile time and a different path at runtime; verify both.

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "A teammate uses `#define` for all constants. Convince them (with concrete failure cases) to switch to `constexpr`/`enum class`."
2. **(Bloomberg/HFT)** "You need a 1024-entry precomputed table with zero startup cost. How do you build it at compile time?"
3. **(Embedded/Qualcomm)** "How do you compile hardware-specific code paths for two SoCs from one codebase?" (conditional compilation).
4. **(Systems)** "Explain the static-init-order fiasco and two ways to fix it (`constinit`, Construct-On-First-Use)."
5. **(Meta)** "Our build is slow due to giant headers. Explain how C++20 modules would help and the migration risks."

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑C, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. **`11`** — `2+3*2+3` = `2+6+3` = 11.
2. **`25`** — `((2+3)*(2+3))` = 25.
3. **`a b c`** — stringized tokens.
4. **`24`** — 4! via constexpr.
5. **`7`** — `CAT(x,y)` → `xy` (the variable) = 7.
6. **`B`** — `#if 0` discards the A branch.
7. **`6`** — constinit g=5, ++g=6.
8. **`12`** — z(5) integral → 1; z(2.0) floating → 2.
9. **Warning/redefinition** — redefining `N` with a different value is a warning (some compilers error); typically last wins → `4` with a `-Wpedantic`/redefinition warning. (Best answer: it's a macro-redefinition diagnostic.)
10. **`10`** — `c(9)` at compile time = 10.

**Debugging:**
1. `AREA(2+1,3)` → `2+1*3` = 5. Fix: `#define AREA(w,h) ((w)*(h))`.
2. `MAX(1,2)+1` → `1>2?1:2+1` (precedence). Parenthesize whole body: `((a)>(b)?(a):(b))`; and avoid side effects. Better: `std::max`.
3. `n` isn't a compile-time constant; VLAs aren't standard C++. Use `constexpr` (if compile-time) or `std::vector`.
4. Make it `inline constexpr double PI = 3.14;` (or `extern` + one def).
5. `consteval` requires constant arguments; `r` is a runtime variable. Pass a constant or make `r` `constexpr`.
6. Static-init-order fiasco. Fix with `constinit` (if constant-initializable) or Construct-On-First-Use (function-local static).
7. Macro `TRUE` textually replaces the enumerator token → syntax error. Don't `#define` common identifiers; use `constexpr`/`enum class`.
8. Use `if constexpr (std::is_pointer_v<T>)` so the pointer-only body isn't compiled for non-pointers.
9. In release, `NDEBUG` is defined → `assert` compiles to nothing. Use real error handling for runtime validation.
10. `((++i)*(++i))` increments `i` twice (unsequenced/UB). Use a `constexpr` function taking the value once.

**Coding (sketches):**
1. `constexpr double PI = 3.14159; double c = 2*PI*r;`
2. `constexpr int gcd(int a,int b){ return b==0?a:gcd(b,a%b);} static_assert(gcd(12,8)==4);`
3. `#define MIN(a,b) ((a)<(b)?(a):(b))` vs `constexpr auto minc(auto a,auto b){return a<b?a:b;}` — function evaluates args once, is typed.
4. `#define SHOW(e) std::cout << #e " = " << (e) << '\n'`
5.
```cpp
constexpr std::array<int,10> tri = []{ std::array<int,10> a{}; for(int i=0;i<10;++i) a[i]=i*(i+1)/2; return a; }();
```
6. `consteval std::size_t len(const char* s){ std::size_t n=0; while(s[n]) ++n; return n; }`
7. `if constexpr(std::is_integral_v<T>) return std::to_string(v); else return std::to_string(v);` (differ as needed).
8. `inline constexpr int kMax = 100;` in a header; use in two functions.
9. See Example 6.
10. `constinit int cnt=0; int next(){ return ++cnt; }`

**Advanced (sketches):**
1.
```cpp
constexpr unsigned fnv1a(const char* s){ unsigned h=2166136261u; while(*s){ h^=(unsigned char)*s++; h*=16777619u; } return h; }
switch(fnv1a(cmd)){ case fnv1a("GET"): ...; }  // case labels are constexpr
```
2. `#define LOG(fmt,...) std::printf(fmt "\n" __VA_OPT__(,) __VA_ARGS__)` — works for `LOG("hi")` and `LOG("x=%d",x)`.
3. `consteval` counting `%` and comparing to expected arg count; a mismatch triggers a `throw`/failed constant eval → compile error.
4.
```cpp
template<int N> constexpr std::array<bool,N> sieve(){ std::array<bool,N> p{}; for(int i=2;i<N;++i)p[i]=true; for(int i=2;i*i<N;++i) if(p[i]) for(int j=i*i;j<N;j+=i)p[j]=false; return p; }
constexpr auto pr = sieve<50>(); static_assert(pr[7] && !pr[9]);
```
5.
```cpp
constexpr int f(int x){ if(std::is_constant_evaluated()) return x*2; else return x*3; }
static_assert(f(5)==10);   // compile-time path
// runtime: int r=5; f(r)==15;
```

---

## 18. Memory Tricks

- **"Preprocessor = blind scissors"** — it cuts and pastes *text*, ignoring types and precedence. Parenthesize everything.
- **"`const` = can't change; `constexpr` = compiler computes."**
- **The `const*` family:** **"expr = may, eval = must, init = mutable-but-constant-init."** (`constEXPR` *may* at compile time, `constEVAL` *must*, `constINIT` guarantees *init*.)
- **"Macros for guards & `#ifdef`; `constexpr` for everything else."**
- **`#` = quote, `##` = glue.**
- **"`if constexpr` throws away the loser"** — the untaken branch isn't compiled.
- **"`inline` = In-many-files"** (ODR), for functions *and* variables (C++17).
- **"Modules: parse once, import many; macros stay home."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** This chapter unites two "before runtime" tools. The **preprocessor** is a pre-compilation text engine (`#include`, `#define`, `#if`) that is powerful but blind to types, scope, and precedence — making macros error-prone (double evaluation, precedence bugs, name clashes, poor debugging). Its only well-justified modern uses are **include guards** and **conditional compilation**. Everything else macros used to do is better done by the type-aware **compile-time layer**: **`constexpr`** variables/functions (compile-time constants and computation that also work at runtime), **`consteval`** (functions that *must* run at compile time), **`constinit`** (static variables guaranteed constant-initialized — fixing the static-init-order fiasco — yet still mutable), and **`if constexpr`** (compile-time branch selection that discards the untaken branch). The `inline` keyword's real meaning is an **ODR** relaxation: `inline` functions *and* `inline` variables (C++17) may be defined in headers and merged by the linker, which is how header-only libraries and header constants work. Finally, **C++20 modules** replace the textual `#include` model with compiled, imported interfaces — faster builds, no macro leakage, order independence, and fewer ODR pitfalls — though toolchain support is still maturing.

**Pointer-based recap:**
- → **Preprocessor** = pre-compile text substitution; directives `#include #define #undef #if #ifdef #pragma #error`.
- → **Macros**: object-like & function-like; `#` stringize, `##` paste, `__VA_ARGS__`/`__VA_OPT__` variadic. **Parenthesize everything.**
- → **Macro dangers**: no scope/type, double evaluation, precedence bugs, debugging pain → prefer `constexpr`/`enum class`/functions.
- → **Legit preprocessor uses**: include guards (`#pragma once`) + conditional compilation (platform/feature/`NDEBUG`).
- → **`const`** = read-only (maybe runtime). **`constexpr`** = compile-time constant (implies `const`), for variables *and* functions.
- → **`consteval`** = function that **must** evaluate at compile time. **`constinit`** = static var guaranteed constant-init but **mutable** (fixes init-order fiasco).
- → **`if constexpr`** picks a branch at compile time and **discards** (doesn't instantiate) the other — key in templates.
- → **`inline`** = ODR permission to define in many TUs; applies to **functions and variables** (C++17) → header-safe globals via `inline constexpr`.
- → **Static-init-order fiasco**: cross-TU global init order is unspecified → use `constinit` or Construct-On-First-Use.
- → **Modules (C++20)**: `export module` / `import` — parse-once, no macro leakage, order-independent, fewer ODR issues; tooling maturing (full detail Ch 37).

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────── PREPROCESSOR & COMPILE-TIME CHEAT SHEET ─────────────────┐
│ PREPROCESSOR (text, pre-compile):                                       │
│   #include  #define/#undef  #if/#ifdef/#ifndef/#elif/#else/#endif       │
│   #pragma once  #error   predefined: __cplusplus __FILE__ __LINE__ NDEBUG│
│   MACRO OPS:  #x (stringize)  a##b (paste)  __VA_ARGS__ / __VA_OPT__     │
│   ALWAYS parenthesize:  #define SQ(x) ((x)*(x))                         │
│   DANGERS: no scope/type · double-eval · precedence · debug pain        │
│   LEGIT uses only: include guards + conditional compilation             │
│                                                                        │
│ const      : read-only (value may be RUNTIME)                          │
│ constexpr  : COMPILE-TIME constant/fn (implies const); array size, SA  │
│ consteval  : fn MUST run at compile time (else error)                  │
│ constinit  : static var, constant-INIT guaranteed, still MUTABLE       │
│ if constexpr: compile-time branch; untaken branch NOT instantiated     │
│                                                                        │
│ inline     : ODR — define in many TUs (fn AND var, C++17)              │
│   header constant:  inline constexpr double kPi = 3.14159;             │
│   header global:    inline int gCount = 0;                             │
│                                                                        │
│ STATIC-INIT-ORDER FIASCO: cross-TU global init order UNSPECIFIED       │
│   fix: constinit  OR  Construct-On-First-Use (function-local static)   │
│                                                                        │
│ MODULES (C++20): export module m; export ...;   import m;              │
│   + parse once (fast builds), no macro leak, order-independent, ODR-safe│
│ REPLACE:  #define K v → constexpr ;  #define F(x).. → constexpr fn ;    │
│           #define R 0 → enum class                                     │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp                   │
└────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *`SQUARE(3+1)` for `#define SQUARE(x) x*x`* → `3+1*3+1 = 7` (textual, precedence).
- *`const` vs `constexpr`* → read-only vs compile-time constant.
- *`constexpr`/`consteval`/`constinit`* → may / must run at compile time / constant-init but mutable.
- *header constant* → `inline constexpr`.
- *static-init-order fiasco fix* → `constinit` or Construct-On-First-Use.
- *modules* → parse-once, no macro leakage, faster builds.

---

*End of Chapter 05. Next: [Week 1 Revision — Revision Sheet, Cheat Sheet, Flash Cards, Top 50 Q&A, Mock Interview](week-01-revision.md).*
