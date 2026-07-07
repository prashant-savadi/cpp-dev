# Chapter 34 — Fold Expressions & Compile-Time Programming

> **Frequency:** ⭐⭐ (Occasionally Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 15–20 min | **Importance:** 7/10
>
> **Section:** S7 Templates | **Week:** 5 | **Prerequisites:** Ch 31 (Variadics & parameter packs), Ch 30 (templates). Helpful: Ch 33 (concepts), Ch 05 (`constexpr`).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Why fold expressions exist
   - 4.2 The four fold forms
   - 4.3 Unary vs binary folds & the identity element
   - 4.4 Empty-pack rules
   - 4.5 Folding over the comma operator ("for each")
   - 4.6 Compile-time programming: `constexpr` functions
   - 4.7 `consteval` and `constinit` (C++20)
   - 4.8 Old-school TMP vs modern `constexpr`
   - 4.9 `std::integral_constant` & compile-time containers
   - 4.10 Putting it together: `constexpr` + folds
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

- Explain what a **fold expression** is and why C++17 added it (to replace variadic recursion).
- Write all **four fold forms**: unary right, unary left, binary right, binary left — and know which to use.
- Reason about **operator associativity** in folds and the **identity elements** required for empty packs.
- Use the **comma-operator fold** `(f(args), ...)` to "do something for each argument."
- Write **`constexpr` functions** that run at compile time, and know the C++11 → C++14 → C++20 relaxations.
- Distinguish **`constexpr`** (may run at compile time), **`consteval`** (must), and **`constinit`** (guaranteed static init).
- Contrast **classic template metaprogramming (TMP)** with modern `constexpr` and know why `constexpr` wins.
- Combine folds + `constexpr` to compute results entirely at compile time.

---

## 2. Prerequisites

- **Ch 31 — Variadic Templates:** parameter packs, `sizeof...`, pack expansion. Folds *operate on* packs.
- **Ch 30 — Templates:** instantiation model (folds/TMP are compile-time).
- **`constexpr` basics (Ch 05):** compile-time constants and functions; this chapter deepens them.
- **Ch 33 — Concepts** (optional) to constrain fold-based utilities.

---

## 3. Intuition & Real-World Analogy

### The problem folds solve

In Ch 31 we summed a parameter pack with **recursion**:

```cpp
template <class T> T sum(T v) { return v; }                 // base case
template <class F, class... R> F sum(F f, R... r) { return f + sum(r...); }
```

This works but is *verbose* (needs a base case), *slow to compile* (one instantiation per suffix), and *easy to get wrong*. What we really mean is simply: **"add all the arguments together."** C++17 **fold expressions** let you write exactly that in one line:

```cpp
template <class... Ts> auto sum(Ts... xs) { return (xs + ...); }   // done. no recursion, no base case.
```

A **fold** takes a pack and an operator and *folds* the operator between all elements: `(xs + ...)` becomes `x0 + x1 + x2 + ... + xn`.

### The problem compile-time programming solves

Some computations have **all inputs known at compile time** — array sizes, lookup tables, configuration constants, hashes of string literals. Computing them at *runtime* wastes cycles and forbids using the result where a *constant* is required (array bounds, template arguments, `switch` labels). **`constexpr`** lets ordinary-looking functions run *during compilation*, producing true compile-time constants with zero runtime cost.

### Analogies

- **Fold = folding a paper strip.** Write numbers on a strip, then repeatedly fold it, combining adjacent numbers with `+` until one number remains. Left fold folds from the left end; right fold from the right end.
- **`constexpr` = pre-computing before the shop opens.** Instead of calculating a recipe's totals when each customer orders (runtime), you compute them the night before (compile time) and just read the answer off a card. The customer waits zero time.

The two combine beautifully: fold a pack of compile-time values inside a `constexpr` function and the whole result is baked into the binary as a literal.

---

## 4. Complete Explanation (Theory)

### 4.1 Why fold expressions exist

Before C++17, "apply a binary operator across a pack" required recursion (a base case + a recursive step) or the `initializer_list` comma trick. Both are boilerplate. Fold expressions are **syntactic sugar** that expand a pack with a binary operator directly — no recursion, no base case (except empty-pack rules), far faster to compile.

A fold expression is **always written inside parentheses** and uses `...`:

```cpp
(pack op ...)          // unary right fold
(... op pack)          // unary left fold
(init op ... op pack)  // binary right fold
(pack op ... op init)  // binary left fold
```

`op` is one of ~32 binary operators (`+ - * / % ^ & | && || , << >> == !=` etc.).

### 4.2 The four fold forms

Let the pack be `E1, E2, E3` (with `...` standing for the pack) and let `I` be an init value.

| Form | Syntax | Expansion | Associativity |
|------|--------|-----------|---------------|
| Unary **right** | `(E op ...)` | `E1 op (E2 op E3)` | right |
| Unary **left** | `(... op E)` | `(E1 op E2) op E3` | left |
| Binary **right** | `(E op ... op I)` | `E1 op (E2 op (E3 op I))` | right |
| Binary **left** | `(I op ... op E)` | `((I op E1) op E2) op E3` | left |

**How to read it:** the `...` sits on the side of the *rest of the pack*. If the pack is on the **left** of `...` → **right** fold (the recursion nests to the right). If the pack is on the **right** of `...` → **left** fold. (Yes, it's the opposite of what the position suggests — memorize: *pack-then-dots = right fold*.)

For associative operators like `+`, left vs right doesn't change the result mathematically (ignoring overflow/float rounding), but for `-`, `/`, `<<`, and function-call chains it matters:

```cpp
(1 - ... - 0)  // right: 1 - (2 - (3 - 0)) with pack {1,2,3}? depends on which is pack
```

### 4.3 Unary vs binary folds & the identity element

- A **unary fold** has *only* the pack: `(xs + ...)`. Problem: what if the pack is **empty**? For most operators an empty unary fold is **ill-formed** (see 4.4).
- A **binary fold** adds an **init value** that also serves as the result for an empty pack: `(0 + ... + xs)` sums to `0` when empty. The init is the **identity element** (`0` for `+`, `1` for `*`, `true` for `&&`, `false` for `||`).

Prefer **binary folds with an explicit identity** when the pack might be empty — it's safer and clearer:

```cpp
template <class... Ts> auto sum(Ts... xs)  { return (0 + ... + xs); }   // 0 if empty
template <class... Ts> auto prod(Ts... xs) { return (1 * ... * xs); }   // 1 if empty
template <class... Ts> bool all(Ts... xs)  { return (true && ... && xs); }  // true if empty
```

### 4.4 Empty-pack rules

If the pack is empty, a **unary** fold is only valid for three operators, with these defined values:

| Operator | Empty unary fold value |
|----------|------------------------|
| `&&` | `true` |
| `\|\|` | `false` |
| `,` (comma) | `void()` (does nothing) |

For **any other operator**, an empty *unary* fold is a **compile error**. That's why `(xs + ...)` fails to compile when called with zero arguments — use the binary form `(0 + ... + xs)` instead. Binary folds are always fine with an empty pack (they yield the init value).

### 4.5 Folding over the comma operator ("for each")

The most useful *non-arithmetic* fold uses the comma operator to perform a **side effect per element**:

```cpp
template <class... Ts>
void print_all(const Ts&... xs) {
    ((std::cout << xs << ' '), ...);   // for each x: (cout << x << ' ')
    std::cout << '\n';
}
```

`((std::cout << xs << ' '), ...)` expands to `(cout<<x0<<' '), (cout<<x1<<' '), (cout<<x2<<' ')` — each element is printed in order. The comma fold is the modern replacement for the old `std::initializer_list<int>{ (f(xs), 0)... }` trick. This is how you "iterate a pack" for effects.

You can also combine with `&&`/`||` for **short-circuiting** checks:

```cpp
template <class... Ts> bool any_negative(Ts... xs) { return ((xs < 0) || ...); }
```

### 4.6 Compile-time programming: `constexpr` functions

A **`constexpr` function** *can* be evaluated at compile time when given constant arguments, and at runtime otherwise. Requirements (progressively relaxed by standard):

- **C++11:** extremely restricted — a single `return`, no loops, no local variables.
- **C++14:** loops, local variables, multiple statements, `if`/`switch` allowed — `constexpr` becomes practical.
- **C++20:** even more — `try`/`catch` (non-throwing), `virtual` `constexpr`, `constexpr` allocation/`std::vector`/`std::string` (with caveats), `constexpr` in more of the standard library.

```cpp
constexpr int factorial(int n) {           // C++14-style: loop + local var
    int r = 1;
    for (int i = 2; i <= n; ++i) r *= i;
    return r;
}

constexpr int f5 = factorial(5);           // computed at COMPILE time → 120
int x = factorial(runtime_n);              // same function, computed at RUNTIME
static_assert(factorial(5) == 120);        // usable in constant expressions
int arr[factorial(4)];                     // 24-element array — size is a constant
```

A variable declared `constexpr` **must** be initialized by a constant expression; a `const` variable may or may not be.

### 4.7 `consteval` and `constinit` (C++20)

- **`consteval`** — an **immediate function**: it *must* produce a compile-time constant; calling it in a runtime-only context is an **error**. Use when you want to *guarantee* compile-time evaluation:
```cpp
consteval int square(int x) { return x * x; }
constexpr int a = square(5);   // OK (compile time)
// int y = square(runtime);    // ERROR: not a constant expression
```
- **`constinit`** — guarantees a static/thread-local variable is **initialized at compile time** (avoiding the "static initialization order fiasco" and any runtime init), *without* making it `const`:
```cpp
constinit int counter = square(10);   // initialized at compile time; still mutable at runtime
```

Summary: `constexpr` = *may* be compile-time; `consteval` = *must* be; `constinit` = *initialized* at compile time (but mutable).

### 4.8 Old-school TMP vs modern `constexpr`

Before `constexpr`, compile-time computation was done with **template metaprogramming (TMP)** — recursive class templates with `enum`/`static const` values:

```cpp
// Classic TMP factorial (C++03)
template <int N> struct Fact { static const int value = N * Fact<N-1>::value; };
template <>      struct Fact<0> { static const int value = 1; };
// Fact<5>::value == 120
```

This is *hard to read*, *slow to compile* (one class instantiation per step), and *debugging is brutal*. Modern `constexpr` functions do the same thing with **normal, readable code** that also works at runtime. **Rule: use `constexpr` functions for values; reserve template metaprogramming for *type* computations** (which `constexpr` can't do — you still need templates/traits/concepts to manipulate *types*).

### 4.9 `std::integral_constant` & compile-time containers

- `std::integral_constant<T, v>` wraps a compile-time value as a type carrying `::value` — the basis of `std::true_type`/`false_type` and many traits (Ch 32).
- `std::array` is a `constexpr`-friendly fixed container; in C++17+ you can build lookup tables at compile time:
```cpp
constexpr std::array<int, 5> squares = [] {
    std::array<int, 5> a{};
    for (int i = 0; i < 5; ++i) a[i] = i * i;
    return a;
}();   // computed at compile time
```
- C++20 allows `constexpr` `std::vector`/`std::string` *during* constant evaluation (transient allocations that don't escape), enabling richer compile-time algorithms.

### 4.10 Putting it together: `constexpr` + folds

Folds inside `constexpr` functions compute pack results at compile time:

```cpp
template <class... Ts>
constexpr auto sum_all(Ts... xs) { return (0 + ... + xs); }

static_assert(sum_all(1, 2, 3, 4) == 10);   // folded AND evaluated at compile time
```

This is the modern idiom: variadic + fold + `constexpr` = concise, fast-compiling, zero-runtime-cost compile-time computation.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The four fold forms (pack = E1,E2,E3)

```text
   UNARY RIGHT   (E op ...)        =  E1 op (E2 op E3)      pack LEFT of ... → RIGHT fold
   UNARY LEFT    (... op E)        =  (E1 op E2) op E3      pack RIGHT of ... → LEFT fold
   BINARY RIGHT  (E op ... op I)   =  E1 op (E2 op (E3 op I))
   BINARY LEFT   (I op ... op E)   =  ((I op E1) op E2) op E3

   MNEMONIC:  "pack then dots" = RIGHT fold ;  "dots then pack" = LEFT fold
```

### 5.2 Left vs right fold nesting

```text
   pack {a,b,c}, operator -

   LEFT  (... - pack)  :  ((a - b) - c)
                            └─┬─┘
                          combine leftmost first

   RIGHT (pack - ...)  :  (a - (b - c))
                                └─┬─┘
                          combine rightmost first
```

### 5.3 Empty-pack behavior

```text
   ( xs + ... )           empty pack → COMPILE ERROR   (no identity)
   ( 0 + ... + xs )       empty pack → 0               (binary, identity given)
   ( xs && ... )          empty pack → true            (special-cased)
   ( xs || ... )          empty pack → false           (special-cased)
   ( (f(xs)), ... )       empty pack → void()          (comma special-cased)
```

### 5.4 constexpr: one function, two worlds

```text
   constexpr int f(int n){...}
        │
        ├── called with constant  → evaluated at COMPILE time → literal in binary
        └── called with variable  → evaluated at RUN time     → normal function call
   consteval : compile-time ONLY (runtime call = error)
   constinit : static var initialized at compile time (still mutable)
```

### 5.5 TMP vs constexpr

```text
   TMP (old):  Fact<5> → Fact<4> → ... → Fact<0>   (5 class instantiations, cryptic)
   constexpr:  int r=1; for(i..) r*=i;             (normal code, readable, also runtime)
   RULE: constexpr for VALUES; templates/traits for TYPES.
```

---

## 6. Syntax Reference

```cpp
// ---- Fold expressions (always parenthesized) ----
(pack op ...)            // unary right   E1 op (E2 op (... En))
(... op pack)            // unary left    ((E1 op E2) ...) op En
(init op ... op pack)    // binary right
(pack op ... op init)    // binary left

// common uses
template<class...T> auto sum (T...x){ return (0 + ... + x); }   // binary left, safe empty
template<class...T> auto prod(T...x){ return (x * ... * 1); }   // binary right
template<class...T> bool all (T...x){ return (... && x); }      // unary left
template<class...T> void each(const T&...x){ ((std::cout<<x<<' '),...); } // comma fold

// ---- constexpr / consteval / constinit ----
constexpr int f(int n){ int r=1; for(int i=2;i<=n;++i) r*=i; return r; }
consteval int g(int x){ return x*x; }         // MUST be compile-time
constinit int global = g(5);                  // compile-time init, mutable

static_assert(f(5) == 120);
int arr[f(4)];                                // constant size

// ---- integral_constant / compile-time array ----
using Two = std::integral_constant<int, 2>;   // Two::value == 2
constexpr std::array<int,3> a{1,2,3};
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `sum` and `product` via binary folds

```cpp
// ex1_sumprod.cpp
#include <iostream>

template <class... Ts>
constexpr auto sum(Ts... xs) { return (0 + ... + xs); }     // binary left; 0 if empty

template <class... Ts>
constexpr auto product(Ts... xs) { return (xs * ... * 1); } // binary right; 1 if empty

int main() {
    std::cout << sum(1, 2, 3, 4, 5) << '\n';       // 15
    std::cout << product(1, 2, 3, 4) << '\n';      // 24
    std::cout << sum() << '\n';                    // 0 (empty pack ok)
    static_assert(sum(1, 2, 3) == 6);              // compile-time
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_sumprod.cpp -o ex1 && ./ex1
```

Expected output:

```text
15
24
0
```

### Example 2 — Comma fold: print each argument

```cpp
// ex2_printall.cpp
#include <iostream>

template <class... Ts>
void print_all(const Ts&... xs) {
    ((std::cout << xs << ' '), ...);   // comma fold: do for each
    std::cout << '\n';
}

int main() {
    print_all(1, 2.5, "three", 'x');
    print_all();          // empty pack → comma fold does nothing, then newline
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_printall.cpp -o ex2 && ./ex2
```

Expected output:

```text
1 2.5 three x 

```

(The second line is just a blank line from the empty call.)

### Example 3 — Logical folds with short-circuit

```cpp
// ex3_logic.cpp
#include <iostream>

template <class... Ts>
bool all_positive(Ts... xs) { return ((xs > 0) && ...); }   // true if empty

template <class... Ts>
bool any_zero(Ts... xs) { return ((xs == 0) || ...); }      // false if empty

int main() {
    std::cout << std::boolalpha;
    std::cout << all_positive(1, 2, 3) << '\n';   // true
    std::cout << all_positive(1, -2, 3) << '\n';  // false
    std::cout << any_zero(1, 2, 0, 4) << '\n';    // true
    std::cout << all_positive() << '\n';          // true (empty && fold)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_logic.cpp -o ex3 && ./ex3
```

Expected output:

```text
true
false
true
true
```

### Example 4 — `constexpr` factorial used as a constant

```cpp
// ex4_factorial.cpp
#include <iostream>
#include <array>

constexpr long long factorial(int n) {
    long long r = 1;
    for (int i = 2; i <= n; ++i) r *= i;
    return r;
}

int main() {
    static_assert(factorial(5) == 120);
    std::array<int, factorial(4)> arr{};   // size = 24, a compile-time constant
    std::cout << "factorial(10) = " << factorial(10) << '\n';
    std::cout << "arr.size()    = " << arr.size() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_factorial.cpp -o ex4 && ./ex4
```

Expected output:

```text
factorial(10) = 3628800
arr.size()    = 24
```

### Example 5 — `consteval` forces compile-time; `constinit` for static init

```cpp
// ex5_consteval.cpp
#include <iostream>

consteval int square(int x) { return x * x; }   // must be compile-time

constinit int g_start = square(6);               // initialized at compile time, mutable

int main() {
    constexpr int a = square(5);   // OK: constant context
    std::cout << a << '\n';        // 25
    std::cout << g_start << '\n';  // 36
    g_start = 100;                 // constinit vars are still mutable
    std::cout << g_start << '\n';  // 100
    // int r = 7; square(r);       // ERROR if uncommented: r is not constant
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex5_consteval.cpp -o ex5 && ./ex5
```

Expected output:

```text
25
36
100
```

### Example 6 — Fold + `constexpr` compile-time table; TMP contrast

```cpp
// ex6_table.cpp
#include <iostream>
#include <array>

// modern: constexpr function computing a table at compile time
constexpr std::array<int, 6> make_squares() {
    std::array<int, 6> a{};
    for (int i = 0; i < 6; ++i) a[i] = i * i;
    return a;
}
constexpr auto kSquares = make_squares();

// modern compile-time sum via fold
template <class... Ts>
constexpr int csum(Ts... xs) { return (0 + ... + xs); }

// classic TMP factorial (for contrast)
template <int N> struct Fact { static const long long value = N * Fact<N - 1>::value; };
template <>      struct Fact<0> { static const long long value = 1; };

int main() {
    static_assert(kSquares[4] == 16);
    static_assert(csum(2, 4, 6) == 12);
    static_assert(Fact<5>::value == 120);
    std::cout << kSquares[5] << ' ' << csum(2, 4, 6) << ' ' << Fact<5>::value << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex6_table.cpp -o ex6 && ./ex6
```

Expected output:

```text
25 12 120
```

---

## 8. Step-by-Step Walkthrough

Trace `sum(1, 2, 3)` where `sum` is `(0 + ... + xs)` (binary left fold).

**Step 1 — Pack contents.** `xs = {1, 2, 3}`, init `I = 0`. The form `(I op ... op pack)` is a **binary left fold**.

**Step 2 — Expand (left-associative).** `((I op E1) op E2) op E3` = `((0 + 1) + 2) + 3`.

**Step 3 — The compiler generates a flat expression.** There is **no recursion** and **no function-per-suffix instantiation** (unlike Ch 31's recursive `sum`). The fold is a single expression node: `((0 + 1) + 2) + 3`.

**Step 4 — Evaluate.** `0+1=1`, `1+2=3`, `3+3=6`. Result `6`.

**Step 5 — Compile-time vs runtime.** Because `sum` is `constexpr` and the arguments are literals, in a `static_assert`/`constexpr` context the compiler evaluates the whole thing at **compile time**, emitting the literal `6`. At `-O2`, even a runtime call `sum(a,b,c)` with variables compiles to plain `a+b+c` (straight-line adds), no calls.

**Step 6 — Contrast with the empty case.** `sum()` → pack empty → binary fold yields the init `0`. Had we written the *unary* fold `(xs + ...)`, `sum()` would be a **compile error** (no identity for empty `+`). This is exactly why the binary form with an explicit identity is preferred.

**Interview takeaway:** a fold expands to a *single, flat* expression at compile time — cheaper to compile than recursion and, when `constexpr`, evaluated to a literal with zero runtime cost.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | C++11/14 | Modern (C++17/20) |
|--------|-------------------|----------|-------------------|
| Combine a pack | N/A (no packs) | Recursion + base case | **Fold expressions** (C++17) |
| "For each argument" | N/A | `initializer_list` comma trick | **Comma fold** `(f(x),...)` |
| Compile-time values | **TMP** (recursive templates) | `constexpr` (restricted, C++11; usable C++14) | `constexpr` (loops, containers), `consteval`, `constinit` (C++20) |
| Guaranteed compile-time eval | Template value tricks | none | **`consteval`** |
| Static init order safety | Manual (Meyers singleton) | `constexpr` init | **`constinit`** |
| Compile-time containers | none | `std::array` (limited) | `constexpr std::array`, transient `std::vector`/`std::string` (C++20) |

Legacy note: pre-C++11 codebases (and Boost.MPL) compute with recursive templates and `enum { value = ... }`. Modern code replaces value-TMP with `constexpr` functions; only *type-level* computation still needs templates/traits.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Reduce a variadic pack | Fold expression | manual `va_list` loop | loop over varargs array | iterator `.fold()`/macros | `sum()`, `functools.reduce` |
| Compile-time evaluation | `constexpr`/`consteval`/TMP | preprocessor / limited | none (JIT at runtime) | `const fn` / `const` eval | none (all runtime) |
| Guaranteed compile-time | `consteval` | macros (textual) | none | `const` context | none |
| Compile-time data tables | `constexpr std::array` | static const arrays (runtime init) | static init (runtime) | `const` arrays | module-level (runtime) |
| Type-level computation | templates/traits/concepts | none | generics (erased) | traits / const generics | none |

**Big picture:** C++'s `constexpr` (and `consteval`) is the strongest mainstream **compile-time evaluation** facility — Rust's `const fn` is comparable and growing; C relies on the preprocessor and constant folding; Java and Python evaluate everything at runtime (Java may JIT, but nothing is a *compile-time constant* the way C++ `constexpr` is). Fold expressions are C++'s concise pack-reduction, akin to `reduce`/`fold` in functional languages but resolved at compile time.

---

## 11. Compiler Behavior & Memory Implications

- **Fold = flat expression, no recursion.** The compiler expands `(0 + ... + xs)` into one expression tree; it does **not** instantiate a chain of functions. This is dramatically cheaper to compile than recursive variadics (linear vs sometimes quadratic instantiation counts).
- **`constexpr` results become literals.** `factorial(5)` in a constant context emits the constant `120` directly into `.rodata` or an immediate operand — **no code runs at runtime**. `constexpr std::array` tables are baked into read-only data.
- **`consteval` guarantees no runtime call exists** — the function is fully evaluated during translation; there may be no runtime symbol at all.
- **`constinit`** removes dynamic initialization for statics: the value is placed in the data segment at compile time, avoiding the static-init-order fiasco and startup cost.
- **Empty-pack folds** are resolved at compile time; illegal ones (e.g., empty unary `+`) are hard errors.
- **Debug builds** may still emit `constexpr` functions as real functions if called with runtime arguments; only *constant* calls are guaranteed folded (except `consteval`, always folded).

---

## 12. Performance Considerations

- **Runtime: zero for compile-time-evaluated work.** A `constexpr`/fold computation done at compile time costs the program *nothing* at runtime — it's just a constant. This is the killer benefit: precompute tables, sizes, hashes, masks.
- **Compile-time: folds beat recursion.** Prefer fold expressions over recursive variadics for both readability and *compile speed* (fewer instantiations). For very large packs, folds are especially favorable.
- **`constexpr` beats TMP** on compile time and clarity for value computation; heavy TMP is a notorious build-time sink.
- **Optimizer synergy:** even when `constexpr` functions run at runtime (variable inputs), being `constexpr`/inline in a header lets the optimizer inline and constant-fold aggressively.
- **Watch compile-time blowups:** enormous `constexpr` loops or deep compile-time recursion can slow *compilation* (and hit the implementation's `constexpr` step limit, tunable via `-fconstexpr-ops-limit`/`-fconstexpr-steps`). Measure with `-ftime-report`.
- **Binary size:** compile-time tables live in `.rodata`; large generated tables increase binary size but eliminate runtime initialization.

---

## 13. Common Mistakes

- **Empty unary fold for a non-special operator** (`(xs + ...)` called with no args) → compile error. *Fix:* use a binary fold with identity `(0 + ... + xs)`.
- **Confusing left vs right fold** — remember *pack-then-dots = right fold*. Matters for `-`, `/`, `<<`, and ordered side effects.
- **Forgetting the outer parentheses** — fold expressions **must** be fully parenthesized: `(xs + ...)`, not `xs + ...`.
- **Wrong identity element** — using `0` for a product fold (gives 0) or `1` for a sum. *Fix:* `+`→`0`, `*`→`1`, `&&`→`true`, `||`→`false`.
- **Side-effect ordering in comma folds** — `((std::cout<<xs),...)` evaluates left-to-right (well defined in a fold), but mixing with other unsequenced expansions can surprise; keep comma folds simple.
- **Assuming `constexpr` guarantees compile-time evaluation** — it only *allows* it. For a guarantee use `consteval` or force a constant context (`constexpr` variable, `static_assert`, template arg).
- **`const` vs `constexpr`** — `const int n = f();` may be runtime-initialized; `constexpr int n = f();` requires a constant expression.
- **Using TMP for value computation** when a `constexpr` function is simpler and faster to compile.
- **Exceeding the `constexpr` evaluation step limit** in huge compile-time loops → compiler error; raise the limit or reduce work.
- **Calling non-`constexpr` functions inside a `constexpr` function** in a constant context → not a constant expression.

---

## 14. Best Practices & Coding Standards

- **Prefer fold expressions over recursion** for pack reduction (clearer, faster to compile).
- **Use binary folds with explicit identity** when the pack may be empty; reserve unary folds for `&&`/`||`/`,` or guaranteed-non-empty packs.
- **Always parenthesize** the whole fold.
- **Prefer `constexpr` functions over TMP** for compile-time *values*; use templates/traits/concepts only for *type* computation (Core Guidelines favor `constexpr` for constant computation).
- **Mark functions `constexpr` when feasible** — it costs nothing and enables compile-time use.
- **Use `consteval`** when you must forbid runtime evaluation (e.g., compile-time-only factories, format-string checks).
- **Use `constinit`** for non-const globals that must avoid dynamic init / the static-init-order fiasco.
- **Keep compile-time computations bounded** to avoid build-time blowups.
- **Combine folds + `constexpr`** for concise compile-time algorithms; verify with `static_assert`.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"Rewrite this recursive variadic `sum` as a fold."* — `(0 + ... + xs)`; explain empty-pack handling.
- *"What are the four fold forms and how do left/right differ?"* — associativity, mnemonic.
- *"What happens with an empty pack?"* — special operators (`&&`,`||`,`,`) vs error; binary identity.
- *"`constexpr` vs `consteval` vs `constinit`?"* — may/must/initialized-at-compile-time.
- *"Compute X at compile time"* (array size, table, hash) — `constexpr` function + `static_assert`.
- *"Why prefer `constexpr` over template metaprogramming?"* — readability, compile speed, dual runtime use.

**Real industry usage:**

- **Compile-time tables/lookup** (CRC tables, sine tables, perfect hashes) built with `constexpr` — common in embedded, graphics, and networking.
- **Fold expressions** are ubiquitous in modern generic libraries for reductions, printing, hashing, and applying operations across `std::tuple` elements.
- **`std::format`/fmt** validate format strings at compile time using `consteval` (C++20/23).
- **Configuration and validation** done at compile time (`static_assert` on `constexpr` results) catches errors before the program ever runs.
- **`constinit`** is used for performance-critical globals in systems code to eliminate startup initialization and ordering bugs.
- **Metaprogramming migration:** teams replace Boost.MPL-style value TMP with `constexpr` for faster builds.

---

## 16. FAQs

**Q: What is a fold expression?**
A: C++17 syntax that applies a binary operator across a parameter pack without recursion: `(pack op ...)` and its variants expand to `E1 op E2 op ... op En`.

**Q: Left fold vs right fold — how do I tell them apart?**
A: Look at where the pack sits relative to `...`. Pack on the **left** of `...` → **right** fold (`E op ...`); pack on the **right** → **left** fold (`... op E`). Left fold is left-associative, right fold right-associative.

**Q: What happens if the pack is empty?**
A: Only `&&` (→`true`), `||` (→`false`), and `,` (→`void()`) are allowed for **unary** empty folds; any other operator is an error. Use a **binary** fold with an identity value to handle empty packs safely.

**Q: How do I "do something for each argument"?**
A: A comma fold: `((do_something(xs)), ...);` — it evaluates the expression once per element, left to right.

**Q: `constexpr` vs `consteval` vs `constinit`?**
A: `constexpr` = *may* be evaluated at compile time (else runtime). `consteval` = *must* be (immediate function; runtime call is an error). `constinit` = a static/thread-local variable *initialized* at compile time (but still mutable).

**Q: Does `constexpr` guarantee compile-time evaluation?**
A: No — only permits it. Force it via a constant context (`constexpr` variable, `static_assert`, array size, template argument) or use `consteval`.

**Q: Should I use template metaprogramming or `constexpr`?**
A: For **values**, use `constexpr` (readable, fast to compile, dual-use). For **types**, you still need templates/traits/concepts — `constexpr` can't compute types.

**Q: Can I allocate memory in a `constexpr` function?**
A: In C++20, yes, *during* constant evaluation, as long as the allocation is released before evaluation ends (transient). This enables `constexpr` `std::vector`/`std::string` in limited ways.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A fold expression must be:
   A) Recursive B) Fully parenthesized C) In a macro D) `constexpr`
2. `(xs + ...)` is a:
   A) Unary left fold B) Unary right fold C) Binary fold D) Comma fold
3. `(... + xs)` is a:
   A) Unary left fold B) Unary right fold C) Binary right D) Error
4. Empty pack with `(xs + ...)`:
   A) Yields 0 B) Compile error C) Yields 1 D) Yields void
5. Empty pack with `(xs && ...)`:
   A) false B) true C) error D) 0
6. To sum a possibly-empty pack safely use:
   A) `(xs + ...)` B) `(0 + ... + xs)` C) `(xs, ...)` D) recursion only
7. `((f(xs)), ...)` is used to:
   A) Sum B) Do a side effect per element C) Multiply D) Compare
8. `consteval` functions:
   A) May run at runtime B) Must be compile-time C) Are macros D) Are types
9. `constinit` guarantees:
   A) Immutability B) Compile-time initialization C) Thread safety D) Inlining
10. `constexpr` function called with a runtime variable:
    A) Errors B) Runs at runtime C) Runs at compile time D) Is deleted
11. Left fold `(... - xs)` for {1,2,3} evaluates as:
    A) `1-(2-3)` B) `(1-2)-3` C) `1-2-3` ambiguous D) error
12. The identity for a `*` fold is:
    A) 0 B) 1 C) true D) -1
13. Classic TMP factorial uses:
    A) Loops B) Recursive class templates C) Folds D) `consteval`
14. `static_assert(f(5)==120)` requires `f` to be:
    A) inline B) constexpr/consteval (usable in constant expr) C) virtual D) noexcept
15. `constexpr std::array` tables live in:
    A) The stack B) `.rodata`/read-only data C) The heap D) registers
16. Which can compute *types* at compile time?
    A) `constexpr` functions B) Templates/traits C) Folds D) `consteval`
17. `(1 * ... * xs)` with empty pack:
    A) 0 B) 1 C) error D) void
18. Comma-fold evaluation order is:
    A) Unspecified B) Left to right C) Right to left D) Parallel
19. Which is NOT a valid empty unary fold?
    A) `&&` B) `||` C) `,` D) `+`
20. Preferred for compile-time value computation in modern C++:
    A) TMP B) `constexpr` functions C) Macros D) `enum` tricks

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
template<class...T> auto s(T...x){ return (0+...+x); }
int main(){ std::cout<<s(1,2,3,4); }
```
2.
```cpp
#include <iostream>
template<class...T> auto p(T...x){ return (x*...*1); }
int main(){ std::cout<<p(2,3,4); }
```
3.
```cpp
#include <iostream>
template<class...T> bool a(T...x){ return ((x>0)&&...); }
int main(){ std::cout<<std::boolalpha<<a(1,2,-1)<<a(); }
```
4.
```cpp
#include <iostream>
template<class...T> void e(T...x){ ((std::cout<<x<<'-'),...); }
int main(){ e(1,2,3); }
```
5.
```cpp
#include <iostream>
constexpr int f(int n){ int r=0; for(int i=1;i<=n;++i) r+=i; return r; }
int main(){ std::cout<<f(5); static_assert(f(5)==15); }
```
6.
```cpp
#include <iostream>
template<class...T> auto sub(T...x){ return (x-...); }  // unary right
int main(){ std::cout<<sub(10,3,2); }  // 10-(3-2)
```
7.
```cpp
#include <iostream>
template<class...T> auto subl(T...x){ return (...-x); } // unary left
int main(){ std::cout<<subl(10,3,2); } // (10-3)-2
```
8.
```cpp
#include <iostream>
consteval int sq(int x){ return x*x; }
int main(){ constexpr int a=sq(7); std::cout<<a; }
```
9.
```cpp
#include <iostream>
#include <cstddef>
template<class...T> std::size_t bytes(T...){ return (0+...+sizeof(T)); }
int main(){ std::cout<<bytes(char{}, int{}, double{}); } // 1+4+8
```
10.
```cpp
#include <iostream>
template<class...T> int cnt(T...x){ return (0+...+(x!=0)); }
int main(){ std::cout<<cnt(0,1,2,0,3); }
```

### 17.3 Debugging (10)

1. `template<class...T> auto s(T...x){ return xs + ...; }` — error. Two problems?
2. `s()` on `(xs + ...)` (unary) — compile error. Fix?
3. `product` uses `(0 * ... * xs)` and always returns 0. Fix?
4. `const int n = compute();` then `int arr[n];` errors "not a constant". Fix?
5. `consteval int f(int x){...}` then `int y=5; f(y);` — error. Why, and when is `consteval` right?
6. A recursive TMP factorial compiles slowly for large N; rewrite for speed.
7. Left/right fold mixed up: `(... - x)` used where `(x - ...)` was intended for `10-(3-2)`. Explain the difference.
8. Comma fold prints nothing: wrote `(std::cout<<x, ...)` without inner parens around the pattern and it doesn't compile as expected. Clarify correct form.
9. `constexpr` function calls a non-constexpr helper and fails in a constant context. Fix?
10. Huge `constexpr` loop hits "constexpr evaluation exceeded step limit". Two options?

### 17.4 Coding (10)

1. Write `sum`, `product`, `all_true`, `any_true` using folds (empty-safe where sensible).
2. Write `print_csv(args...)` that prints comma-separated values with no trailing comma (hint: index or first-flag trick).
3. Write `total_size(args...)` returning the sum of `sizeof` of all arguments via a fold.
4. Write `constexpr bool is_prime(int n)` and `static_assert` a few values.
5. Write `constexpr int gcd(int a,int b)` (Euclid) and use it in a `static_assert`.
6. Write `push_all(vec, args...)` that `push_back`s every argument into a vector using a comma fold.
7. Write `constexpr` `pow10(n)` returning 10^n and build a `constexpr std::array` of powers.
8. Write `min_of(args...)` and `max_of(args...)` using folds over a helper (or `std::min` in a fold).
9. Write `consteval` `checked_index(i)` that (conceptually) validates a compile-time index is < N.
10. Write `count_if_positive(args...)` returning how many args are > 0 (fold of bools).

### 17.5 Advanced Coding (5)

1. Implement `apply_to_tuple(f, tuple)` that calls `f` on each element using `std::apply` + a comma fold (or index sequence).
2. Implement a `constexpr` compile-time string hash (FNV-1a) over a `const char*` and `static_assert` two different strings hash differently.
3. Implement `for_each_arg(f, args...)` and `transform_reduce_args(init, op, transform, args...)` using folds.
4. Build a `constexpr` lookup table of factorials `0..12` as a `std::array<long long,13>` computed by a `constexpr` function, and index it at runtime.
5. Implement compile-time `to_array_of_squares<N>()` returning `std::array<int,N>` filled with `i*i`, generalized over `N` using `std::make_index_sequence` + a fold/pack expansion.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Replace our recursive variadic logging reducer with a fold; justify the compile-time win." 
2. **(Bloomberg-style)** "Precompute a 256-entry CRC table at compile time; show it costs zero runtime init." *Expected: `constexpr` array + function.*
3. **(Meta-style)** "Explain empty-pack fold semantics; which operators are safe and why we prefer binary folds." 
4. **(Embedded/NVIDIA-style)** "We can't afford runtime initialization of a config table. Use `constinit`/`constexpr` — explain the difference." 
5. **(Systems-style)** "Validate a format/enum mapping at compile time so a bad build fails to compile." *Expected: `consteval`/`static_assert`.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑A, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑D, 20‑B.

**Output Prediction:**
1. `10`.
2. `24`.
3. `falsetrue` — `a(1,2,-1)`=false; `a()` empty `&&` fold = true.
4. `1-2-3-` — prints each with `-`.
5. `15` — prints 15; static_assert passes.
6. `9` — unary right `10-(3-2)` = `10-1` = 9.
7. `5` — unary left `(10-3)-2` = 5.
8. `49`.
9. `13` — `1+4+8`.
10. `3` — three non-zero values (1,2,3).

**Debugging:**
1. Missing outer parentheses **and** `xs` typo (parameter is `x`, not `xs`): `return (x + ...);` — plus for empty-safety prefer `(0 + ... + x)`.
2. Empty unary `+` fold is illegal. Use binary: `return (0 + ... + x);`.
3. Identity for `*` is `1`, not `0`. Use `(1 * ... * xs)`.
4. `const` may be runtime-initialized. Use `constexpr int n = compute();` (and make `compute` `constexpr`).
5. `consteval` forbids runtime evaluation; `f(y)` with runtime `y` is an error. `consteval` is right when you *require* compile-time evaluation (e.g., compile-time-only checks). Pass a constant, or make it `constexpr` if runtime use is needed.
6. Replace TMP with a `constexpr` function using a loop — one function, no per-N instantiation.
7. `(... - x)` is left-associative `((a-b)-c)`; `(x - ...)` is right-associative `(a-(b-c))`. They give different results for non-associative `-`.
8. The pattern must be parenthesized so the comma is the fold operator, not part of the pattern: `((std::cout<<x), ...);`.
9. Make the helper `constexpr` too (all functions used in a constant evaluation must be `constexpr`).
10. (a) Raise the limit: `-fconstexpr-ops-limit=` (GCC) / `-fconstexpr-steps=` (Clang). (b) Reduce compile-time work (smaller loop, better algorithm, or compute at runtime).

**Coding (reference solutions):**

1.
```cpp
#include <iostream>
template<class...T> constexpr auto sum(T...x){ return (0+...+x); }
template<class...T> constexpr auto product(T...x){ return (1*...*x); }
template<class...T> constexpr bool all_true(T...x){ return (true&&...&&x); }
template<class...T> constexpr bool any_true(T...x){ return (false||...||x); }
int main(){ std::cout<<sum(1,2,3)<<product(2,3)<<std::boolalpha
    <<all_true(true,false)<<any_true(false,true)<<'\n'; } // 66falsetrue
```
2.
```cpp
#include <iostream>
template<class First, class...Rest>
void print_csv(const First& f, const Rest&... r){
    std::cout << f;
    ((std::cout << ',' << r), ...);
    std::cout << '\n';
}
int main(){ print_csv(1,2,3,4); } // 1,2,3,4
```
3.
```cpp
#include <iostream>
#include <cstddef>
template<class...T> constexpr std::size_t total_size(const T&...){ return (0+...+sizeof(T)); }
int main(){ std::cout<<total_size(char{}, int{}, double{})<<'\n'; } // 13
```
4.
```cpp
constexpr bool is_prime(int n){
    if(n<2) return false;
    for(int i=2;i*i<=n;++i) if(n%i==0) return false;
    return true;
}
static_assert(is_prime(7) && !is_prime(9));
int main(){}
```
5.
```cpp
constexpr int gcd(int a,int b){ while(b){ int t=a%b; a=b; b=t; } return a; }
static_assert(gcd(24,36)==12);
int main(){}
```
6.
```cpp
#include <vector>
#include <iostream>
template<class V, class...T> void push_all(V& v, const T&... x){ (v.push_back(x), ...); }
int main(){ std::vector<int> v; push_all(v,1,2,3); for(int i:v) std::cout<<i; std::cout<<'\n'; } // 123
```
7.
```cpp
#include <array>
#include <iostream>
constexpr long long pow10(int n){ long long r=1; while(n--) r*=10; return r; }
constexpr std::array<long long,5> P{ pow10(0),pow10(1),pow10(2),pow10(3),pow10(4) };
int main(){ std::cout<<P[3]<<'\n'; } // 1000
```
8.
```cpp
#include <algorithm>
#include <iostream>
template<class T, class...R> constexpr T min_of(T a, R... r){ return (std::min)({a, static_cast<T>(r)...}); }
template<class T, class...R> constexpr T max_of(T a, R... r){ return (std::max)({a, static_cast<T>(r)...}); }
int main(){ std::cout<<min_of(3,1,2)<<max_of(3,1,2)<<'\n'; } // 13
```
9.
```cpp
consteval int checked_index(int i){
    // in real use, compare against a compile-time N; here just validate non-negative
    return i;   // if called with a constant, evaluated at compile time
}
int main(){ constexpr int idx = checked_index(3); (void)idx; }
```
10.
```cpp
#include <iostream>
template<class...T> constexpr int count_if_positive(T...x){ return (0+...+(x>0 ? 1 : 0)); }
int main(){ std::cout<<count_if_positive(-1,2,3,-4,5)<<'\n'; } // 3
```

**Advanced (reference sketches):**

1.
```cpp
#include <tuple>
#include <iostream>
template<class F, class Tuple>
void apply_to_tuple(F f, Tuple&& t){
    std::apply([&](auto&&... xs){ (f(xs), ...); }, std::forward<Tuple>(t));
}
int main(){ apply_to_tuple([](auto x){ std::cout<<x<<' '; }, std::make_tuple(1,2.5,'c')); }
```
2.
```cpp
#include <cstdint>
constexpr std::uint64_t fnv1a(const char* s){
    std::uint64_t h = 1469598103934665603ULL;
    while(*s){ h ^= static_cast<std::uint64_t>(*s++); h *= 1099511628211ULL; }
    return h;
}
static_assert(fnv1a("hello") != fnv1a("world"));
int main(){}
```
3.
```cpp
#include <iostream>
template<class F, class...A> void for_each_arg(F f, A&&... a){ (f(a), ...); }
template<class Init, class Op, class Tr, class...A>
auto transform_reduce_args(Init init, Op op, Tr tr, A... a){
    return (init = ... = op(init, tr(a))), init;   // illustrative; simpler below
}
// simpler:
template<class Init, class Op, class Tr, class...A>
auto tr_reduce(Init init, Op op, Tr tr, A... a){
    ((init = op(init, tr(a))), ...);
    return init;
}
int main(){
    for_each_arg([](int x){ std::cout<<x; }, 1,2,3); std::cout<<'\n';
    std::cout << tr_reduce(0, [](int s,int v){return s+v;}, [](int x){return x*x;}, 1,2,3) << '\n'; // 14
}
```
4.
```cpp
#include <array>
#include <iostream>
constexpr std::array<long long,13> make_factorials(){
    std::array<long long,13> a{}; a[0]=1;
    for(int i=1;i<13;++i) a[i]=a[i-1]*i;
    return a;
}
constexpr auto kFact = make_factorials();
int main(){ int n=6; std::cout<<kFact[n]<<'\n'; } // 720
```
5.
```cpp
#include <array>
#include <utility>
#include <iostream>
template<std::size_t...I>
constexpr std::array<int,sizeof...(I)> squares_impl(std::index_sequence<I...>){
    return { static_cast<int>(I*I)... };   // pack expansion
}
template<std::size_t N>
constexpr std::array<int,N> to_array_of_squares(){
    return squares_impl(std::make_index_sequence<N>{});
}
int main(){ constexpr auto a = to_array_of_squares<5>(); for(int x:a) std::cout<<x<<' '; std::cout<<'\n'; }
// 0 1 4 9 16
```

---

## 18. Memory Tricks

- **"Pack-then-dots = RIGHT fold; dots-then-pack = LEFT fold."** The associativity mnemonic.
- **"Binary fold = bring your own identity."** `+`→0, `*`→1, `&&`→true, `||`→false.
- **"Empty unary fold only for `&&`, `||`, `,`."** Everything else errors.
- **"Comma fold = for-each."** `((f(x)), ...)` does a side effect per element.
- **"`constexpr` MAY, `consteval` MUST, `constinit` INITIALIZES."** The three C-words.
- **"`constexpr` for values, templates for types."** Division of labor.
- **"Fold, don't recurse."** Modern pack processing.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** **Fold expressions** (C++17) apply a binary operator across a parameter pack without recursion, in one parenthesized expression. There are four forms: **unary right** `(E op ...)`, **unary left** `(... op E)`, **binary right** `(E op ... op I)`, **binary left** `(I op ... op E)`; the pack's position relative to `...` decides associativity (*pack-then-dots = right fold*). **Empty packs** are only valid for unary `&&` (→`true`), `||` (→`false`), and `,` (→`void()`); for everything else use a **binary fold** whose init value is the operator's **identity** (`0`,`1`,`true`,`false`). The **comma fold** `((f(x)), ...)` is the idiomatic "for each argument." **Compile-time programming** uses **`constexpr` functions** (which *may* run at compile time; C++14 made them practical with loops/locals, C++20 added `constexpr` containers), **`consteval`** (immediate functions that *must* be compile-time), and **`constinit`** (statics *initialized* at compile time but still mutable). Modern `constexpr` replaces classic **template metaprogramming** for computing *values* (readable, fast to compile, dual-use); templates/traits remain for computing *types*. All of it is **zero runtime cost** when evaluated at compile time — precompute tables, sizes, hashes, and validate with `static_assert`.

**Pointer-based recap:**
- → **Fold** = apply binary op across a pack; always parenthesized; no recursion.
- → **Forms**: unary right `(E op ...)`, unary left `(... op E)`, binary right `(E op...op I)`, binary left `(I op...op E)`.
- → **Associativity**: *pack-then-dots = right fold*; matters for `-`, `/`, `<<`, side effects.
- → **Empty pack**: only `&&`(true), `||`(false), `,`(void) for unary; else use **binary fold with identity**.
- → **Identities**: `+`→0, `*`→1, `&&`→true, `||`→false.
- → **Comma fold** `((f(x)),...)` = for-each side effect.
- → **`constexpr`** = may be compile-time; **`consteval`** = must be; **`constinit`** = compile-time init, mutable.
- → **`constexpr` > TMP** for values; templates/traits for types.
- → **Zero runtime cost**; watch compile-time step limits; verify with `static_assert`.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── FOLDS & COMPILE-TIME CHEAT SHEET ────────────────┐
│ FOLD FORMS (always parenthesized):                               │
│   unary right : (E op ...)      = E1 op (E2 op E3)               │
│   unary left  : (... op E)      = (E1 op E2) op E3               │
│   binary right: (E op ... op I) = E1 op (E2 op (E3 op I))        │
│   binary left : (I op ... op E) = ((I op E1) op E2) op E3        │
│   MNEMONIC: pack-then-dots = RIGHT fold                          │
│                                                                   │
│ EMPTY PACK (unary): && →true | || →false | , →void() | else ERR  │
│ IDENTITIES (binary): + →0 | * →1 | && →true | || →false          │
│ FOR-EACH: ((f(xs)), ...);   // comma fold, left→right             │
│                                                                   │
│ COMPILE-TIME:                                                     │
│   constexpr  : MAY run at compile time (else runtime)            │
│   consteval  : MUST (immediate fn; runtime call = error)         │
│   constinit  : static var INITIALIZED at compile time (mutable)  │
│   force eval : constexpr var | static_assert | array size | NTTP │
│                                                                   │
│ constexpr > TMP for VALUES ; templates/traits for TYPES          │
│ compile-time table: constexpr std::array + constexpr fn          │
│ examples: (0+...+x) sum | (1*...*x) prod | (true&&...&&x) all     │
│ COST: 0 at runtime when compile-time evaluated                   │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp -o f        │
└────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- Fold: `(0 + ... + xs)` reduces a pack with no recursion; must be parenthesized.
- *Pack-then-dots = right fold*; empty unary fold ok only for `&&`/`||`/`,`.
- Use **binary folds with an identity** for possibly-empty packs.
- Comma fold `((f(x)),...)` = do something for each argument.
- `constexpr` may / `consteval` must / `constinit` initializes — at compile time.
- Prefer `constexpr` over TMP for computing **values**; use templates for **types**.

---

*End of Chapter 34. Next: [Chapter 35 — Move Semantics & Perfect Forwarding (deep dive)](ch35-move-perfect-forwarding.md).*
