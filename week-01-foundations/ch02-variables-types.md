# Chapter 02 — Variables, Data Types & Type Deduction

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S1 Programming Fundamentals | **Week:** 1 | **Prerequisites:** [Ch 01 — The Compilation & Linking Model](ch01-compilation-model.md). Ability to read a trivial `main`.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a Variable Really Is
   - 4.2 The Fundamental (Built-in) Types
   - 4.3 Integer Types, Widths & `<cstdint>`
   - 4.4 Signed vs Unsigned & Integer Conversions
   - 4.5 Floating-Point Types
   - 4.6 `char`, `bool`, and the Character Types
   - 4.7 Literals & Suffixes
   - 4.8 Initialization: The Four (and a Half) Forms
   - 4.9 `const`, `constexpr`, `volatile` & `mutable`
   - 4.10 `auto` and Type Deduction
   - 4.11 `decltype` and `decltype(auto)`
   - 4.12 Structured Bindings (C++17)
   - 4.13 Scope, Lifetime, Storage Duration & Linkage
   - 4.14 Type Aliases: `typedef` vs `using`
   - 4.15 Attributes (`[[nodiscard]]`, `[[maybe_unused]]`, …)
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

- Explain what a **variable** is in terms of **name, type, storage, and value**.
- Name every **fundamental type**, its typical size, and its guaranteed minimum range.
- Choose fixed-width types from `<cstdint>` (`int32_t`, `uint64_t`, …) and know *why* portable code prefers them.
- Reason precisely about **signed/unsigned** arithmetic, implicit conversions, and the dreaded `unsigned` wraparound.
- Distinguish the **four initialization forms** and explain *why `{}` (brace init) is preferred* and how it forbids narrowing.
- Use `const`, `constexpr`, `constinit`, `volatile`, and `mutable` correctly and state what each guarantees.
- Predict exactly what `auto`, `decltype`, and `decltype(auto)` deduce, including the reference/const-stripping rules.
- Use **structured bindings** to unpack tuples, pairs, arrays, and structs.
- Define **scope**, **lifetime**, **storage duration**, and **linkage**, and tell them apart.
- Apply modern attributes such as `[[nodiscard]]` and `[[maybe_unused]]`.

---

## 2. Prerequisites

- **Ch 01** — you should know what a *translation unit* is and the difference between a declaration and a definition. Linkage (below) builds directly on that.
- Basic ability to compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`.
- No prior knowledge of memory layout is required; the pieces you need are explained inline. (Full memory model: **Chapter 15**.)

---

## 3. Intuition & Real-World Analogy

### The problem this solves

A running program needs to *remember things*: a counter, a user's age, a temperature. The machine only has **memory** — a huge array of numbered byte-boxes. Working with raw box numbers ("store 42 in box 0x7ffe1234") is error-prone and unreadable. A **variable** is a human-friendly *name* attached to one of those boxes, plus a **type** that tells the compiler *how big the box is* and *how to interpret the bits*.

### Analogy: labeled jars on a shelf

Picture a kitchen shelf of jars:

```
   name:  "age"        "pi"           "initial"
          ┌──────┐     ┌──────────┐   ┌────┐
   jar:   │  30  │     │ 3.14159  │   │ 'A'│
          └──────┘     └──────────┘   └────┘
   type:  int          double         char
   size:  4 bytes      8 bytes        1 byte
```

- The **label** (name) is how *you* refer to the jar — `age`.
- The **jar's shape/size** (type) determines what fits and how it is read: an `int` jar holds a whole number in 4 bytes; a `double` jar holds a real number in 8 bytes; a `char` jar holds one byte.
- The **contents** (value) can change (unless you glue the lid shut — that's `const`).

The **type** is the crucial idea. The same 4 bytes `0100 0001 0000 0000 ...` mean the integer `65`, the character `'A'`, or part of a float — *entirely depending on the type you told the compiler*. Types give meaning to bits.

### Why type deduction (`auto`) exists

Writing types by hand is repetitive and sometimes impossible to name (a lambda's type, a deeply nested iterator). `auto` lets the compiler figure out the type from the initializer, keeping code readable and correct — the compiler never guesses wrong the way a human might.

---

## 4. Complete Explanation (Theory)

### 4.1 What a Variable Really Is

A **variable** is a named region of storage of a particular **type**. Four properties define it:

| Property | Meaning | Example |
|----------|---------|---------|
| **Name** (identifier) | How you refer to it in code | `age` |
| **Type** | Size + interpretation of the bits + allowed operations | `int` |
| **Storage / address** | *Where* in memory it lives | `0x7ffe...` |
| **Value** | The bit pattern currently stored | `30` |

An **object** in C++ standardese is "a region of storage" — every non-reference variable is an object. (This is *not* the OOP "object with methods" — that is Chapter 06. Here "object" just means "a typed box of bytes.")

### 4.2 The Fundamental (Built-in) Types

C++ ships with a set of **fundamental types** baked into the language:

- **Boolean:** `bool` (holds `true` / `false`).
- **Character types:** `char`, `signed char`, `unsigned char`, `wchar_t`, `char8_t` (C++20), `char16_t`, `char32_t`.
- **Signed integer types:** `short`, `int`, `long`, `long long`.
- **Unsigned integer types:** `unsigned short`, `unsigned int`, `unsigned long`, `unsigned long long`.
- **Floating-point types:** `float`, `double`, `long double`.
- **`void`:** the "no type" type (functions returning nothing; generic pointers `void*`).
- **`std::nullptr_t`:** the type of the literal `nullptr`.

### 4.3 Integer Types, Widths & `<cstdint>`

A frequent surprise: **the C++ standard does not fix the exact size of `int`.** It only mandates *minimum ranges* and an ordering:

```
sizeof(char) == 1  ≤  sizeof(short)  ≤  sizeof(int)  ≤  sizeof(long)  ≤  sizeof(long long)
```

Guaranteed **minimum** widths (bits): `char` ≥ 8, `short` ≥ 16, `int` ≥ 16, `long` ≥ 32, `long long` ≥ 64.

On virtually every 64-bit desktop/server (the "LP64" model used by Linux/macOS):

| Type | Typical size (bytes) | Typical bits |
|------|:--------------------:|:------------:|
| `char` | 1 | 8 |
| `short` | 2 | 16 |
| `int` | 4 | 32 |
| `long` | 8 (Linux/mac) / 4 (Windows LLP64) | 64 / 32 |
| `long long` | 8 | 64 |

> ⚠️ `long` is **4 bytes on 64-bit Windows** but **8 bytes on 64-bit Linux/macOS**. This is a classic portability trap.

Because sizes vary, portable code uses the **fixed-width aliases** from `<cstdint>`:

```cpp
#include <cstdint>
int8_t   a;   // exactly 8 bits, signed
uint8_t  b;   // exactly 8 bits, unsigned
int32_t  c;   // exactly 32 bits, signed
uint64_t d;   // exactly 64 bits, unsigned
std::size_t n; // unsigned, big enough to index any array (from <cstddef>)
std::intptr_t p; // signed integer wide enough to hold a pointer
```

Use `std::size_t` for sizes/indices, `int32_t`/`int64_t` for wire formats and anything where exact width matters.

### 4.4 Signed vs Unsigned & Integer Conversions

- **Signed** types represent negative and positive numbers (two's-complement on all mainstream hardware; C++20 *mandates* two's-complement).
- **Unsigned** types represent only `0 … 2ⁿ−1` and use **modular (wraparound) arithmetic** — this is *well-defined*, not UB.

```cpp
unsigned int u = 0;
u = u - 1;   // NOT undefined: wraps to 4294967295 (2^32 - 1)
```

- **Signed overflow is undefined behavior (UB).** `INT_MAX + 1` is UB; the optimizer may assume it never happens.

**Implicit conversions** happen constantly and cause bugs:

1. **Integer promotion:** small types (`char`, `short`, `bool`) are promoted to `int` before arithmetic.
2. **Usual arithmetic conversions:** in a mixed expression, operands convert to a common type. If one is unsigned and "wins," a signed operand becomes unsigned — turning negatives into huge positives.

```cpp
int i = -1;
unsigned u = 1;
// i is converted to unsigned: -1 -> 4294967295, so (i < u) is FALSE!
bool wrong = (i < u);   // false — the famous signed/unsigned comparison bug
```

Compile with `-Wall -Wextra` and the compiler warns: *"comparison of integer expressions of different signedness."* C++20 adds `std::cmp_less`, `std::cmp_greater`, etc. (in `<utility>`) for *safe* mixed comparisons.

### 4.5 Floating-Point Types

`float` (usually 32-bit IEEE-754), `double` (64-bit), `long double` (80-bit on x86 Linux, 64-bit on MSVC). Key facts:

- They store an **approximation**: `0.1` is not exactly representable, so `0.1 + 0.2 != 0.3`.
- **Never compare floats with `==`.** Compare within a tolerance (epsilon).
- Special values: `+0.0`, `-0.0`, `+inf`, `-inf`, `NaN` (Not-a-Number). `NaN != NaN` is `true`.

```cpp
#include <cmath>
bool nearly_equal(double a, double b, double eps = 1e-9) {
    return std::fabs(a - b) <= eps;
}
```

### 4.6 `char`, `bool`, and the Character Types

- `char` holds one byte and is used for text. **Crucially, plain `char` may be signed or unsigned — it is implementation-defined.** Use `signed char`/`unsigned char` when you need a small integer with a known sign.
- `char`, `signed char`, and `unsigned char` are **three distinct types** (unlike `int`/`signed int` which are the same).
- `bool` holds `true`/`false`. Converting any nonzero number to `bool` yields `true`; `bool` → `int` yields `1`/`0`.
- Unicode: `char8_t` (UTF-8, C++20), `char16_t` (UTF-16), `char32_t` (UTF-32), `wchar_t` (platform-wide char).

### 4.7 Literals & Suffixes

A **literal** is a value written directly in source. Suffixes and prefixes control its type:

```cpp
42        // int
42u       // unsigned int
42L       // long
42LL      // long long
42ULL     // unsigned long long
3.14      // double
3.14f     // float
3.14L     // long double
0x2A      // hex int (42)
0b101010  // binary int (42)  (C++14)
052       // OCTAL 42 (leading zero!)  == decimal 42
1'000'000 // digit separators (C++14) — same as 1000000
'A'       // char literal
u8'A'     // char8_t (C++20)
"text"    // const char[5]  (includes '\0')
u8"text"  // UTF-8 string literal
R"(raw\n)" // raw string: no escapes, prints backslash-n literally
```

Beware leading zero = **octal**: `int x = 010;` is `8`, not `10`.

### 4.8 Initialization: The Four (and a Half) Forms

This is a heavily tested topic. There are several syntaxes:

```cpp
int a = 5;        // (1) copy initialization
int b(5);         // (2) direct initialization
int c{5};         // (3) direct-list (brace) initialization  ← PREFERRED
int d = {5};      // (4) copy-list initialization
int e{};          // value initialization → e == 0
int f;            // (5) default init → INDETERMINATE for local built-ins (garbage!)
```

Why **brace initialization `{}` is preferred** in modern C++:

1. **It forbids narrowing conversions** (data loss) at compile time:
   ```cpp
   int x{3.14};   // ERROR: narrowing double->int  (caught at compile time!)
   int y = 3.14;  // compiles, silently truncates to 3
   ```
2. **It is uniform** — works for built-ins, aggregates, containers, and constructors alike.
3. **It avoids the "most vexing parse"** (see below).

The **most vexing parse**: `Widget w();` declares a *function* named `w` returning `Widget`, not a variable! `Widget w{};` unambiguously creates an object.

`int f;` at block scope leaves `f` **uninitialized** (indeterminate value) — reading it is UB. At namespace/static scope, objects are **zero-initialized**. Always initialize locals.

### 4.9 `const`, `constexpr`, `volatile` & `mutable`

- **`const`** — "I promise not to modify this through this name." Read-only after initialization. Enforced by the compiler.
  ```cpp
  const int max = 100;   // max cannot be reassigned
  ```
- **`constexpr`** — "this can be computed at **compile time**." Stronger than `const`: a `constexpr` variable is `const` *and* a compile-time constant usable in array sizes, template args, etc. (Deep dive in [Ch 05](ch05-preprocessor-macros-constexpr.md).)
  ```cpp
  constexpr int size = 4 * 8;   // computed by the compiler
  int arr[size];                // legal: size is a compile-time constant
  ```
- **`volatile`** — "this value may change outside the program's control (memory-mapped hardware register, signal handler)." Tells the compiler *not to optimize away* reads/writes. **It has nothing to do with threading** — a top interview trap. Use `std::atomic` for concurrency, not `volatile`.
- **`mutable`** — allows a specific member of a `const` object to still be modified (e.g., a cache or mutex inside an otherwise-const object). Covered fully with classes in Ch 06.

`const` correctness — "top vs low-level const" for pointers:

```cpp
int x = 1, y = 2;
const int* p1 = &x;   // pointer to const int: can't change *p1, can change p1
int* const p2 = &x;   // const pointer to int: can change *p2, can't change p2
const int* const p3 = &x; // both fixed
```

Read pointer declarations **right to left**: `p2` is a `const` pointer to `int`.

### 4.10 `auto` and Type Deduction

`auto` tells the compiler to deduce the variable's type from its initializer, using the same rules as **template argument deduction**. The key gotchas:

1. **`auto` by itself strips top-level `const` and references:**
   ```cpp
   const int  ci = 5;
   auto a = ci;        // a is  int   (const dropped, it's a copy)
   int&  r  = /*...*/;
   auto b = r;         // b is  int   (reference dropped, it's a copy)
   ```
2. **Add `&`, `const`, `*` to shape the deduced type:**
   ```cpp
   auto&       ra = ci;   // ra is const int&   (binds to ci, keeps const)
   const auto& cr = 5;    // cr is const int&
   auto*       pa = &ci;  // pa is const int*
   ```
3. **`auto&&` is a forwarding reference** (a universal reference — full treatment in Week 5).
4. **Braced-init with `auto` deduces `std::initializer_list`** (a common surprise):
   ```cpp
   auto x = {1, 2, 3};   // x is std::initializer_list<int>
   auto y{5};            // y is int (single element, C++17 rule)
   ```
5. **`auto` never deduces a reference or `const` unless you write it.** It always gives you a value type by default.

`auto` in function return types (C++14) and abbreviated function templates with `auto` parameters (C++20) are covered in [Ch 04](ch04-control-flow-functions.md).

### 4.11 `decltype` and `decltype(auto)`

`decltype(expr)` yields the **declared type of an expression**, *preserving* references and `const` — unlike `auto`.

The rules:
- `decltype(name)` where `name` is an entity → its declared type exactly.
- `decltype(expr)` where `expr` is an lvalue of type `T` (and not a bare name) → `T&`.
- `decltype(expr)` where `expr` is a prvalue of type `T` → `T`.

```cpp
int i = 0;
const int ci = 0;
int& ri = i;

decltype(i)   a;   // int
decltype(ci)  b = 0; // const int
decltype(ri)  c = i; // int&
decltype((i)) d = i; // int&  ← note the DOUBLE parens: (i) is an lvalue expr!
```

That last one — `decltype((i))` is `int&` while `decltype(i)` is `int` — is a favorite interview curveball. The extra parentheses turn a name into an lvalue *expression*, which decltype reports as a reference.

`decltype(auto)` (C++14) deduces using `decltype` rules instead of `auto` rules — use it to *perfectly preserve* a return type's reference-ness.

### 4.12 Structured Bindings (C++17)

Structured bindings unpack a tuple/pair/array/struct into named variables in one line:

```cpp
#include <tuple>
#include <map>

std::tuple<int, double, char> t{1, 2.5, 'x'};
auto [i, d, c] = t;         // i=1, d=2.5, c='x'

int arr[2] = {10, 20};
auto [a, b] = arr;          // a=10, b=20

std::map<std::string, int> m{{"one", 1}};
for (const auto& [key, val] : m)   // clean map iteration
    /* use key, val */;
```

You can bind by value (`auto [..]`), by reference (`auto& [..]`), or `const auto& [..]`. Extremely idiomatic for returning multiple values and iterating maps.

### 4.13 Scope, Lifetime, Storage Duration & Linkage

These four concepts are constantly confused. Keep them separate:

| Concept | Question it answers | Values |
|---------|--------------------|--------|
| **Scope** | *Where* in the source is the name visible? | block, function, namespace, class, global |
| **Lifetime** | *When* does the object exist (alive) at runtime? | from init to destruction |
| **Storage duration** | *How long* is storage allocated? | automatic, static, thread, dynamic |
| **Linkage** | Can other TUs see this name? | none, internal, external |

- **Automatic storage** — local variables; created on entry, destroyed at end of block (the **stack**).
- **Static storage** — globals, `static` locals, namespace-scope variables; exist for the whole program. A `static` local is initialized **once**, on first pass through its declaration.
- **Thread storage** — `thread_local`; one instance per thread.
- **Dynamic storage** — `new`/`delete` (heap); lifetime you control (Ch 17).

**Linkage** (builds on Ch 01's ODR):
- **External linkage** — visible to other TUs (non-`const` globals, functions).
- **Internal linkage** — visible only within its TU (`static` at file scope, anonymous namespaces, `const`/`constexpr` globals by default).
- **No linkage** — locals.

```cpp
int counter = 0;                 // external linkage (other TUs can `extern` it)
static int hidden = 0;           // internal linkage (this TU only)
const int k = 5;                 // internal linkage by default (const at namespace scope)

void f() {
    static int calls = 0;        // static storage, no linkage, initialized once
    ++calls;                     // remembers value across calls
}
```

### 4.14 Type Aliases: `typedef` vs `using`

Both create a synonym for a type. `using` (C++11) is more readable and, unlike `typedef`, can be templated (alias templates).

```cpp
typedef unsigned long ulong;      // old style
using ulong = unsigned long;      // modern, same meaning

// Function-pointer alias — using reads far better:
typedef int (*FnPtr)(int, int);   // old
using FnPtr = int (*)(int, int);  // new

// Alias template (impossible with typedef):
template <typename T> using Vec = std::vector<T>;
Vec<int> v;   // == std::vector<int>
```

### 4.15 Attributes (`[[nodiscard]]`, `[[maybe_unused]]`, …)

Attributes give the compiler extra information in a standardized `[[...]]` syntax:

- `[[nodiscard]]` — warn if a function's return value is ignored (great for error codes, `empty()`).
- `[[maybe_unused]]` — suppress "unused variable/parameter" warnings.
- `[[fallthrough]]` — intentional `switch` fall-through (silences the warning; see [Ch 04](ch04-control-flow-functions.md)).
- `[[deprecated("msg")]]` — warn on use of an old API.
- `[[likely]]` / `[[unlikely]]` (C++20) — branch-prediction hints.
- `[[noreturn]]` — function never returns (e.g., calls `std::abort`).

```cpp
[[nodiscard]] int compute();
void g() {
    compute();          // warning: ignoring return value of 'compute'
    [[maybe_unused]] int debug = compute();  // no "unused" warning
}
```

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 A variable = name + type + storage + value

```text
    Source:   int age = 30;

    ┌─── name ───┐
    │            │
    age  ─────────►  ┌───────────────┐   address 0x7ffee3b0
                     │ 0x1E 00 00 00 │   ← 4 bytes (little-endian): 30
                     └───────────────┘
                       ▲          ▲
                    type=int    value=30
                    (how to read the bytes)
```

### 5.2 Signed vs unsigned 8-bit wheel (wraparound)

```text
   UNSIGNED char (0..255)              SIGNED char (-128..127)
        255 ── 0 ── 1                      -1 ── 0 ── 1
       /             \                    /             \
     254              2                -2               2
      |               |                 |               |
     ...   +1 wraps   ...              ...  +1 at 127    ...
      \    255→0      /                  \   →  -128    /   (that step is UB!)
       128 ─────── 127                   -128 ─────── 127
   (adding 1 to 255 = 0, DEFINED)   (adding 1 to 127 = UB for signed)
```

### 5.3 `auto` deduction decision flow

```text
        auto <qualifiers> name = expr;
                    │
     ┌──────────────┼─────────────────────────┐
     ▼              ▼                          ▼
  plain `auto`   `auto&` / `const auto&`   `auto&&`
     │              │                          │
  strip ref+     keep ref, bind directly   forwarding ref:
  top-level      to the object; const      lvalue→T& , rvalue→T
  const → VALUE  preserved                  (Week 5)
     │
  is initializer a  { braces } ?
     │
   YES → std::initializer_list<T>
   NO  → the decayed value type
```

### 5.4 Storage duration timeline

```text
program start ──────────────────────────────────────────► program end
  │                                                            │
  ├── STATIC storage (globals, static locals) ─────────────────┤   whole run
  │
  │   function called ──► block entered ──► block exit ──► returns
  │                          │  AUTOMATIC (stack) alive │
  │                          └──────────────────────────┘
  │
  │        p = new T;  ──────────────── DYNAMIC (heap) ──────── delete p;
  │                    (you control start & end)
```

---

## 6. Syntax Reference

```cpp
// ---- Declaring & initializing ----
int a = 5;            // copy init
int b(5);             // direct init
int c{5};             // brace init (preferred; forbids narrowing)
int d{};              // value init -> 0
auto e = 5;           // deduced int
auto& f = a;          // int&
const auto g = a;     // const int (top-level const kept because written)

// ---- Fixed-width & size types ----
#include <cstdint>
#include <cstddef>
int32_t  i32;
uint64_t u64;
std::size_t idx;      // for sizes/indices

// ---- Qualifiers ----
const int   MAX = 100;
constexpr int SZ = 4 * 8;    // compile-time constant
volatile int reg;            // do not optimize accesses (hardware/signals)

// ---- Pointers & const ----
const int* p1;        // pointer to const
int* const p2 = &a;   // const pointer
const int* const p3 = &a;

// ---- Deduction helpers ----
decltype(a)     x1;   // int
decltype((a))   x2 = a; // int&  (parens!)
decltype(auto)  x3 = a; // int

// ---- Structured bindings ----
auto [p, q] = std::pair{1, 2};

// ---- Aliases ----
using Byte = unsigned char;
template <class T> using Ptr = T*;

// ---- Attributes ----
[[nodiscard]] int mustUse();
[[maybe_unused]] int dbg = 0;
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Sizes, ranges, and `<limits>`

```cpp
// sizes.cpp
#include <iostream>
#include <limits>
#include <cstdint>

int main() {
    std::cout << "sizeof(int)       = " << sizeof(int) << " bytes\n";
    std::cout << "sizeof(long)      = " << sizeof(long) << " bytes\n";
    std::cout << "sizeof(long long) = " << sizeof(long long) << " bytes\n";
    std::cout << "int max  = " << std::numeric_limits<int>::max() << '\n';
    std::cout << "int min  = " << std::numeric_limits<int>::min() << '\n';
    std::cout << "uint max = " << std::numeric_limits<unsigned>::max() << '\n';
    std::cout << "sizeof(int32_t)   = " << sizeof(std::int32_t) << " bytes\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic sizes.cpp -o sizes && ./sizes
```

Expected output (on a typical 64-bit Linux/macOS):

```text
sizeof(int)       = 4 bytes
sizeof(long)      = 8 bytes
sizeof(long long) = 8 bytes
int max  = 2147483647
int min  = -2147483648
uint max = 4294967295
sizeof(int32_t)   = 4 bytes
```

### Example 2 — The signed/unsigned comparison trap

```cpp
// signedness.cpp
#include <iostream>
#include <utility>   // std::cmp_less (C++20)

int main() {
    int i = -1;
    unsigned u = 1;

    std::cout << std::boolalpha;
    std::cout << "(i < u) naive : " << (i < u) << '\n';        // false (!!)
    std::cout << "cmp_less safe : " << std::cmp_less(i, u) << '\n'; // true
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic signedness.cpp -o signedness && ./signedness
```

Expected output:

```text
(i < u) naive : false
cmp_less safe : true
```

**Why:** in `i < u`, `i` is converted to `unsigned`, so `-1` becomes `4294967295`, which is *not* `< 1`. `std::cmp_less` compares mathematically correct values.

### Example 3 — Brace init forbids narrowing

```cpp
// narrowing.cpp
#include <iostream>

int main() {
    int ok{42};          // fine
    // int bad{3.99};    // <-- uncomment: compile ERROR (narrowing double->int)
    int trunc = 3.99;    // legal but truncates to 3 (no warning without -Wconversion)
    std::cout << ok << ' ' << trunc << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic narrowing.cpp -o narrowing && ./narrowing
```

Expected output:

```text
42 3
```

Uncommenting the `int bad{3.99};` line produces a compile error like *"narrowing conversion of '3.9900000000000002e+0' from 'double' to 'int'"*.

### Example 4 — `auto` vs `decltype`

```cpp
// deduction.cpp
#include <iostream>
#include <type_traits>

int main() {
    const int ci = 10;
    int& r = *(new int(5));   // just to have a reference

    auto a = ci;              // int (const stripped)
    decltype(ci) b = 7;       // const int (preserved)

    std::cout << std::boolalpha;
    std::cout << "a is int?        " << std::is_same_v<decltype(a), int> << '\n';
    std::cout << "b is const int?  " << std::is_same_v<decltype(b), const int> << '\n';
    std::cout << "decltype(r) is int&? "
              << std::is_same_v<decltype(r), int&> << '\n';
    std::cout << "decltype((ci)) is const int&? "
              << std::is_same_v<decltype((ci)), const int&> << '\n';

    delete &r;
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic deduction.cpp -o deduction && ./deduction
```

Expected output:

```text
a is int?        true
b is const int?  true
decltype(r) is int&? true
decltype((ci)) is const int&? true
```

### Example 5 — Structured bindings + static local

```cpp
// bindings.cpp
#include <iostream>
#include <tuple>
#include <string>

std::tuple<std::string, int> makeUser() {
    return {"alice", 30};
}

int nextId() {
    static int id = 0;   // initialized ONCE; remembers across calls
    return ++id;
}

int main() {
    auto [name, age] = makeUser();
    std::cout << name << " is " << age << '\n';
    std::cout << nextId() << ' ' << nextId() << ' ' << nextId() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic bindings.cpp -o bindings && ./bindings
```

Expected output:

```text
alice is 30
1 2 3
```

### Example 6 — `[[nodiscard]]` in action

```cpp
// nodiscard.cpp
#include <iostream>

[[nodiscard]] bool isValid(int x) { return x > 0; }

int main() {
    if (isValid(5)) std::cout << "valid\n";
    // isValid(5);   // <-- uncomment: warning "ignoring return value"
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic nodiscard.cpp -o nodiscard && ./nodiscard
```

Expected output:

```text
valid
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 2** (the signed/unsigned trap) exactly as the compiler reasons about `i < u`:

**Step 1 — Identify operand types.** `i` is `int` (signed, 32-bit). `u` is `unsigned int` (32-bit).

**Step 2 — Apply "usual arithmetic conversions."** The rule: if the types have the same rank but different signedness, the operand with signed type is converted to the unsigned type. So `i` (`int`) is converted to `unsigned int`.

**Step 3 — Convert the value.** `-1` as `unsigned int` is computed modulo 2³² → `4294967295`.

**Step 4 — Compare.** Now the comparison is `4294967295u < 1u`, which is **false**.

**Step 5 — The fix.** `std::cmp_less(i, u)` is specifically designed to compare the *mathematical* values without conversion. It internally checks signs first: `i` is negative and `u` is non-negative, therefore `i < u` is mathematically **true**.

This is *the* reason the C++ Core Guidelines say "prefer signed integers for arithmetic, and use `size_t` carefully in loops." A classic bug:

```cpp
for (size_t i = v.size() - 1; i >= 0; --i)   // INFINITE LOOP if v is empty!
```
When `v.size()` is `0`, `v.size() - 1` wraps to a huge number, and `i >= 0` is *always true* for unsigned. Trace it and you'll never forget it.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Type inference | none — write every type | `auto`, `decltype`, `decltype(auto)` |
| Multiple return values | out-params or `std::pair` w/ `.first`/`.second` | structured bindings `auto [a,b] = ...` |
| Compile-time constants | `#define` or `enum` hacks, `const` | `constexpr`, `consteval`, `constinit` |
| Fixed-width ints | homegrown typedefs | `<cstdint>` (`int32_t`, …) |
| Type alias | `typedef` only | `using` + alias templates |
| Null pointer | `NULL` / `0` (ambiguous) | `nullptr` (own type `nullptr_t`) |
| Narrowing safety | silent truncation | brace-init `{}` forbids narrowing |
| Unused/return warnings | comments/casts to void | `[[maybe_unused]]`, `[[nodiscard]]` |
| Digit grouping | none | `1'000'000` separators |

Modern idiom to internalize:

```cpp
// Legacy
std::pair<int,int> p = minmax(v);
int lo = p.first, hi = p.second;

// Modern
auto [lo, hi] = minmax(v);
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Typing discipline | Static, strong | Static, weaker | Static, strong | Static, strong | Dynamic |
| Type inference | `auto` / `decltype` | none (C23 adds `auto`) | `var` (local only) | `let` inference | implicit (dynamic) |
| Fixed-width ints | `<cstdint>` optional | `<stdint.h>` optional | fixed by spec (`int`=32, `long`=64) | fixed (`i32`,`u64`) | arbitrary precision `int` |
| Unsigned types | yes | yes | **no** (Java has none) | yes | n/a |
| Integer overflow | signed=UB, unsigned=wrap | same | wraps (defined) | panics in debug, wraps in release | never (bignum) |
| `null` | `nullptr` | `NULL` | `null` | `Option<T>` (no null) | `None` |
| Constants | `const`/`constexpr` | `const`/`#define` | `final` / `static final` | `const`/`let` | UPPER_CASE convention |
| Booleans | `bool` | `_Bool`/`<stdbool.h>` | `boolean` | `bool` | `bool` |

**Big picture:** C++ shares C's "sizes are platform-dependent, overflow is dangerous" model but adds strong inference (`auto`), safe init (`{}`), and compile-time constants. Java fixes all integer sizes and drops unsigned entirely. Rust makes sizes explicit and turns overflow into a panic (debug) rather than silent UB. Python sidesteps the whole issue with arbitrary-precision integers and dynamic typing.

---

## 11. Compiler Behavior & Memory Implications

- **`sizeof` is evaluated at compile time** and yields `std::size_t`. `sizeof(x)` never evaluates `x`.
- **Endianness:** multi-byte integers are stored little-endian on x86/ARM (least-significant byte first). This matters for serialization/`reinterpret_cast`, not for normal arithmetic.
- **Alignment:** each type has an alignment requirement (`alignof(T)`); the compiler may add **padding** inside structs so members are aligned. (Full treatment: Ch 16.)
- **`const`/`constexpr` globals** with internal linkage that are never ODR-used may be **folded away entirely** — no storage emitted.
- **`auto` produces the same machine code** as writing the type by hand — it is a *compile-time* convenience with zero runtime cost.
- **`volatile`** forces the compiler to emit an actual load/store for every access (no caching in registers, no elision) — but provides **no ordering or atomicity** guarantees across threads.
- **Integer promotions** mean `char a,b; a+b` is computed in `int` and the result is `int` — `sizeof(a+b) == 4`, not `1`.

---

## 12. Performance Considerations

- **Pick the right width.** Using `int` (register-width) is usually fastest for arithmetic; over-using `int8_t`/`int16_t` can add promotion/masking instructions. Use small types to *save memory* in large arrays, not to speed up scalar math.
- **`size_t` vs `int` in loops.** `size_t` is unsigned; mixing with signed indices risks the wraparound bug. Prefer signed loop counters unless you need the full range, or use range-`for`.
- **Floating point:** `float` uses half the memory of `double` and can be faster in SIMD/GPU code, but has ~7 significant digits vs ~15 for `double`. Default to `double` for CPU math unless memory/bandwidth-bound.
- **`constexpr` moves work to compile time** — zero runtime cost for constants and lookup tables computed at build time.
- **Cache locality:** choosing compact types (`int32_t` vs `int64_t`) in big arrays halves memory traffic and can dramatically speed up memory-bound loops. Measure with tools; don't guess.
- **`auto` has no cost**, but accidentally deducing a *copy* where you wanted a reference (`auto x = bigObject;`) can be an expensive silent copy — prefer `const auto&` for large objects you only read.

---

## 13. Common Mistakes

- **Reading an uninitialized local** — `int x; use(x);` is UB (garbage value). Always initialize (`int x{};`).
- **Signed/unsigned comparison** — `for (unsigned i = ...; i >= 0; --i)` never ends. Use signed counters or `std::cmp_*`.
- **Assuming `int` is 32 bits or `long` is 64 bits everywhere.** Use `<cstdint>` when width matters.
- **Comparing floats with `==`** — use an epsilon tolerance.
- **Leading-zero octal** — `int t = 011;` is `9`, not `11`.
- **`auto x = {1};`** deduces `std::initializer_list<int>`, not `int` — surprising in generic code.
- **Forgetting `auto` strips `const`/`&`** — `auto x = bigVec;` copies the whole vector. Use `const auto&`.
- **Most vexing parse** — `Widget w();` is a function declaration, not an object. Use `Widget w{};`.
- **Using `volatile` for thread safety** — it does **not** synchronize; use `std::atomic`.
- **`char` sign assumption** — plain `char` may be signed or unsigned; use `unsigned char` for byte manipulation.
- **Narrowing silently** with `=` init where `{}` would have caught the bug.
- **Shadowing** — declaring an inner variable with the same name as an outer one (`-Wshadow` catches it).

---

## 14. Best Practices & Coding Standards

- **Always initialize variables** at declaration; prefer `{}` (uniform + no narrowing).
- **Prefer `auto`** when the type is obvious from the RHS or unspellable (iterators, lambdas); write the type explicitly when it aids readability or pins an interface.
- **Use `const` by default** (const-correctness). Make everything `const` that you don't mutate. (Core Guidelines Con.1–Con.4.)
- **Prefer `constexpr`** over `#define` for constants (typed, scoped, debuggable).
- **Use `<cstdint>` fixed-width types** for serialization, hardware, and anything width-sensitive; use `std::size_t` for sizes/indices.
- **Prefer signed integers for arithmetic** (Core Guidelines ES.106) to avoid wraparound surprises.
- **Use `using` over `typedef`.**
- **Use `nullptr`**, never `NULL` or `0`, for pointers.
- **Mark value-returning functions `[[nodiscard]]`** when ignoring the result is a bug.
- **Enable `-Wall -Wextra -Wconversion -Wshadow`** and treat warnings as errors in CI.
- **Scope variables as narrowly as possible**; declare at first use, not at the top of the function (ES.21/ES.22).

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II level):**

- "What does `auto` deduce here, and does it keep `const`/references?" — tests the stripping rules (§4.10).
- "What's the difference between `auto` and `decltype`? What about `decltype((x))`?" — the parentheses trick.
- "Why is `for (unsigned i = n-1; i >= 0; --i)` buggy?" — signed/unsigned wraparound.
- "Why prefer `{}` initialization?" — narrowing + most-vexing-parse.
- "Is `volatile` enough for thread safety?" — expected answer: **no**, use `std::atomic`.
- "How big is `int`? Is that guaranteed?" — minimum-range guarantees, platform variance, `<cstdint>`.
- "`const int*` vs `int* const`?" — read right-to-left.
- "Difference between scope, lifetime, storage duration, and linkage?" — the four-way distinction.

**Real industry usage:**

- **Fixed-width types** are mandatory in networking, file formats, embedded, and cross-platform code (`int32_t` on the wire).
- **`constexpr`** builds compile-time lookup tables and configuration in performance-critical systems (game engines, HFT).
- **`auto` + structured bindings** are pervasive in modern codebases for readability (iterating maps, unpacking results).
- **`const`-correctness** is enforced in every serious C++ style guide (Google, LLVM, Core Guidelines) — reviewers reject non-const code that could be const.
- **`[[nodiscard]]`** guards error-code and status-returning APIs across large systems.

---

## 16. FAQs

**Q: Is `int` always 32 bits?**
A: No. The standard only guarantees *at least* 16 bits and the ordering `char ≤ short ≤ int ≤ long ≤ long long`. It's 32 bits on essentially all modern desktops/servers, but use `<cstdint>` when you need certainty.

**Q: Is `char` signed or unsigned?**
A: Implementation-defined. `char`, `signed char`, and `unsigned char` are three distinct types. For raw bytes use `unsigned char` (or `std::byte`).

**Q: When should I use `auto`?**
A: When the type is obvious from the initializer or impossible/verbose to spell (iterators, lambdas, template results). Avoid it where an explicit type documents intent better.

**Q: Why doesn't `auto` keep the `const` or reference?**
A: `auto` uses template-deduction rules, which strip top-level `const` and references to give you a value. Write `const auto&` to keep them.

**Q: What's the difference between `const` and `constexpr`?**
A: `const` = "read-only after init" (value may be computed at runtime). `constexpr` = "usable at compile time" (a stronger promise; it's also `const`). See [Ch 05](ch05-preprocessor-macros-constexpr.md).

**Q: `0.1 + 0.2 == 0.3`?**
A: `false`. Floating-point is approximate; compare with a tolerance.

**Q: `NULL` vs `nullptr`?**
A: `nullptr` has its own type (`std::nullptr_t`) and doesn't accidentally convert to `int`. Always use `nullptr`.

**Q: Does `volatile` make variables thread-safe?**
A: No. It only prevents the compiler from optimizing away/reordering *that* access; it gives no atomicity or inter-thread ordering. Use `std::atomic` (Week 6).

**Q: What is the "most vexing parse"?**
A: `T obj();` is parsed as a function declaration, not an object with a default constructor. Use `T obj{};`.

---

## 17. Exercises

> Solutions are in [§17.7 Answer Key](#177-answer-key). Attempt them before peeking.

### 17.1 Multiple Choice (20)

1. Which is guaranteed by the standard?
   A) `sizeof(int)==4` B) `sizeof(char)==1` C) `sizeof(long)==8` D) `sizeof(double)==8`
2. `auto x = 3.14;` — the type of `x` is:
   A) `float` B) `double` C) `long double` D) `auto`
3. `const int ci = 5; auto a = ci;` — type of `a`:
   A) `const int` B) `int` C) `const int&` D) `int&`
4. `int c{3.5};` results in:
   A) `c == 3` B) `c == 4` C) compile error (narrowing) D) UB
5. `unsigned u = 0; --u;` gives:
   A) UB B) `-1` C) `4294967295` (wraps) D) `0`
6. `decltype((x))` where `x` is `int` is:
   A) `int` B) `int&` C) `const int` D) error
7. Which literal is octal?
   A) `0x10` B) `010` C) `0b10` D) `10`
8. `size_t` is:
   A) always 32-bit B) signed C) unsigned, big enough to index arrays D) a floating type
9. Plain `char` is:
   A) always signed B) always unsigned C) implementation-defined sign D) 2 bytes
10. Which keyword makes a value usable in an array-size at compile time?
    A) `const` B) `constexpr` C) `volatile` D) `static`
11. `int* const p` is:
    A) pointer to const int B) const pointer to int C) both const D) reference
12. Structured bindings were introduced in:
    A) C++11 B) C++14 C) C++17 D) C++20
13. `auto y{5};` (C++17) deduces:
    A) `std::initializer_list<int>` B) `int` C) error D) `auto`
14. Which correctly compares `int i` and `unsigned u` mathematically?
    A) `i < u` B) `(unsigned)i < u` C) `std::cmp_less(i,u)` D) `i - u < 0`
15. Signed integer overflow is:
    A) defined wraparound B) undefined behavior C) always 0 D) a compile error
16. The type of `nullptr` is:
    A) `int` B) `void*` C) `std::nullptr_t` D) `NULL`
17. `static` local variables are initialized:
    A) every call B) once, on first pass C) at program start always D) never
18. Which strips reference and top-level const?
    A) `decltype(x)` B) `decltype((x))` C) `auto` D) `const auto&`
19. `volatile` guarantees:
    A) atomicity B) thread ordering C) no elision of that access D) constant folding
20. `using Vec = std::vector<int>;` is a:
    A) macro B) type alias C) variable D) function

### 17.2 Output Prediction (10)

State the output (or the error + stage).

1.
```cpp
#include <iostream>
int main(){ std::cout << (sizeof('A')); }   // C++
```
2.
```cpp
#include <iostream>
int main(){ int x = 011; std::cout << x; }
```
3.
```cpp
#include <iostream>
int main(){ std::cout << (0.1 + 0.2 == 0.3 ? "eq" : "neq"); }
```
4.
```cpp
#include <iostream>
int main(){ unsigned u = 3; int i = -1; std::cout << (i > u); }
```
5.
```cpp
#include <iostream>
int main(){ auto x = {1,2,3}; std::cout << x.size(); }
```
6.
```cpp
#include <iostream>
int main(){ int a{}; std::cout << a; }
```
7.
```cpp
#include <iostream>
int main(){ char c = 200; std::cout << (int)c; }   // assume signed char
```
8.
```cpp
#include <iostream>
int main(){ int n=0; auto f=[&]{ static int s=0; return ++s; }; std::cout<<f()<<f(); (void)n; }
```
9.
```cpp
#include <iostream>
int main(){ const char* s = "abc"; std::cout << sizeof(s) << ' ' << sizeof("abc"); }
```
10.
```cpp
#include <iostream>
int main(){ double d = 5/2; std::cout << d; }
```

### 17.3 Debugging (10)

Find the bug, name the stage, give the fix.

1. `for (size_t i = v.size()-1; i >= 0; --i) use(v[i]);` — loops forever when `v` empty. Fix?
2. `int x; std::cout << x;` prints garbage. Fix?
3. `float f = 0.1; if (f == 0.1) ...` never true. Why & fix?
4. `int arr[n];` where `const int n = someRuntimeValue;` fails/works? When is `constexpr` needed?
5. `Widget w();` then `w.doThing();` — compiler says `w` is not an object. Fix?
6. `auto v = getBigVector();` unexpectedly slow in a read-only loop. Fix?
7. `if (i < v.size())` warns about signedness where `i` is `int`. Two fixes?
8. `char buf[3] = "abc";` fails to compile. Why?
9. `#define PI 3.14` then `int PI = 5;` breaks weirdly. Better approach?
10. `volatile int flag;` used to signal between threads occasionally misses updates. Correct tool?

### 17.4 Coding (10)

1. Write a function `bool nearlyEqual(double,double,double eps)` and test it on `0.1+0.2` vs `0.3`.
2. Print the size and `numeric_limits` min/max of `int`, `unsigned`, `long long`, `double`.
3. Use structured bindings to iterate a `std::map<std::string,int>` and print `key=value`.
4. Write a `constexpr` function `factorial(int)` and use it to size an array.
5. Demonstrate `auto` stripping const/ref, and `const auto&` preserving them, using `std::is_same_v`.
6. Write a safe comparison of a signed and unsigned value using `std::cmp_less` and print the result.
7. Show narrowing detection: a function template that static_asserts a value fits in `int8_t`.
8. Create alias templates `Ptr<T>` and `Vec<T>` and use them.
9. Implement a `nextId()` using a `static` local; call it 5 times.
10. Use `decltype(auto)` to write a wrapper that returns exactly what the inner call returns (value or ref).

### 17.5 Advanced Coding (5)

1. Write a `constexpr` compile-time lookup table (e.g., squares 0..15) as a `std::array` filled by a `constexpr` loop, and static_assert some entries.
2. Implement a tiny `type_name<T>()` using `if constexpr`/traits that prints `"int"`, `"const int&"`, etc., and verify `auto`/`decltype` deductions with it.
3. Demonstrate the endianness of your machine by inspecting the bytes of a `uint32_t` via `unsigned char*` (well-defined aliasing), and explain the output.
4. Write a `struct` and show, with `alignof`/`sizeof`/`offsetof`, where padding was inserted; then reorder members to shrink it.
5. Build a `constexpr` `fnv1a` hash of a string literal usable as a `switch`-like dispatcher at compile time.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain what `auto` deduces in three tricky cases and why. When would you *not* use `auto`?"
2. **(Bloomberg/HFT-style)** "We store millions of records. Walk me through choosing between `int32_t` and `int64_t` and its cache impact."
3. **(Embedded/Qualcomm-style)** "When is `volatile` correct, and why is it wrong for inter-thread signaling?"
4. **(Meta-style)** "A loop using `size_t` occasionally corrupts data at the boundary. Diagnose it."
5. **(Systems-style)** "Design a portable serialization type policy for a cross-platform (Windows + Linux) binary protocol."

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑C, 5‑C, 6‑B, 7‑B, 8‑C, 9‑C, 10‑B, 11‑B, 12‑C, 13‑B, 14‑C, 15‑B, 16‑C, 17‑B, 18‑C, 19‑C, 20‑B.

**Output Prediction:**
1. **`1`** — in **C++** a character literal `'A'` has type `char` (size 1). (In C it would be `sizeof(int)`.)
2. **`9`** — `011` is octal = 9.
3. **`neq`** — `0.1+0.2 != 0.3` in floating point.
4. **`1`** — `i` converts to unsigned: `-1` → `4294967295`, which **is** `> 3`, so it prints `1` (`true`).
5. **`3`** — `auto x = {1,2,3}` is `initializer_list<int>` of size 3.
6. **`0`** — value-initialized `int`.
7. **`-56`** — signed `char` 200 wraps to `200-256 = -56`.
8. **`12`** — the `static` inside the lambda persists: `f()`→1, `f()`→2.
9. **`8 4`** (typical 64-bit) — `sizeof(pointer)` is 8; `sizeof("abc")` is 4 (includes `\0`).
10. **`2`** — `5/2` is *integer* division = 2, then converted to `double`.

**Debugging:**
1. `i` is unsigned so `i >= 0` is always true; when empty, `size()-1` wraps huge. Fix: iterate with signed index, or `for (size_t i = v.size(); i-- > 0;)`, or range-`for`.
2. Reading uninitialized local (UB). Fix: `int x{};`.
3. `0.1` (double) vs `f` (float) rounding differ; never compare floats with `==`. Use epsilon.
4. Variable-length arrays aren't standard C++. `const int n=runtime;` won't work as array size; need `constexpr int n = ...;` (compile-time) or use `std::vector`.
5. Most vexing parse: `Widget w();` declares a function. Fix: `Widget w{};`.
6. `auto` copied the whole vector. Fix: `const auto& v = getBigVector();` (careful: don't dangle a temporary beyond its life — bind to a named value).
7. `size_t` is unsigned. Fix: make `i` `size_t`, or use `std::cmp_less(i, v.size())`.
8. `"abc"` is 4 chars incl. `\0`; doesn't fit in `char[3]`. Use `char buf[4]` or `char buf[] = "abc";`.
9. Macro `PI` textually replaces the identifier, breaking `int PI = 5;`. Use `constexpr double PI = 3.14;`.
10. `volatile` gives no atomicity/ordering. Use `std::atomic<int>` (Week 6).

**Coding (sketches):**
1.
```cpp
#include <cmath>
bool nearlyEqual(double a,double b,double eps){ return std::fabs(a-b) <= eps; }
// nearlyEqual(0.1+0.2, 0.3, 1e-9) == true
```
2. Use `sizeof` and `std::numeric_limits<T>::min()/max()` for each type (see Example 1 pattern).
3.
```cpp
for (const auto& [k, val] : m) std::cout << k << '=' << val << '\n';
```
4.
```cpp
constexpr int factorial(int n){ return n<=1?1:n*factorial(n-1); }
int arr[factorial(4)]; // size 24
```
5. `auto a = ci;` → `is_same_v<decltype(a),int>` true; `const auto& r = ci;` → `is_same_v<decltype(r),const int&>` true.
6. `std::cout << std::boolalpha << std::cmp_less(-1, 1u);` → `true`.
7.
```cpp
#include <limits>
template<class T> void checkFits(T v){
    static_assert(sizeof(T)>=1);
    // runtime check example:
    if (v < std::numeric_limits<signed char>::min() || v > std::numeric_limits<signed char>::max())
        /* out of range */;
}
```
8. `template<class T> using Ptr = T*; template<class T> using Vec = std::vector<T>; Ptr<int> p; Vec<int> v;`
9. See `nextId()` in Example 5; calling 5 times → `1 2 3 4 5`.
10.
```cpp
template<class F, class... A>
decltype(auto) call(F&& f, A&&... a){ return std::forward<F>(f)(std::forward<A>(a)...); }
```

**Advanced (sketches):**
1.
```cpp
#include <array>
constexpr std::array<int,16> squares = []{
    std::array<int,16> a{};
    for (int i=0;i<16;++i) a[i]=i*i;
    return a;
}();
static_assert(squares[4]==16);
```
2. Use `std::is_same_v`, `std::is_const_v`, `std::is_reference_v` and `if constexpr` to build type strings.
3. `uint32_t x = 0x01020304; auto* p = reinterpret_cast<unsigned char*>(&x);` — on little-endian, `p[0]==0x04`. Inspecting via `unsigned char*` is the one legal aliasing exception.
4. Put a `char` then `int` then `char` in a struct; `sizeof` is 12 with padding; reorder to `int,char,char` → 8.
5.
```cpp
constexpr unsigned fnv1a(const char* s){ unsigned h=2166136261u; while(*s){ h^=(unsigned char)*s++; h*=16777619u; } return h; }
static_assert(fnv1a("GET") != fnv1a("PUT"));
```

---

## 18. Memory Tricks

- **"NTSV"** — a variable is **N**ame + **T**ype + **S**torage + **V**alue.
- **`auto` = "Away with const & refs"** — plain `auto` strips top-level `const` and references; add them back explicitly.
- **`decltype` = "Declared, exactly"** — keeps `const`/refs; and **extra parens = extra ampersand** (`decltype((x))` → `T&`).
- **"Braces Bar Bad conversions"** — `{}` init forbids narrowing.
- **"Signed Sanity"** — mixed signed/unsigned → signed becomes unsigned → negatives explode. Keep loop counters signed.
- **Read pointers right-to-left:** `int* const p` → "p is a const pointer to int."
- **"Volatile ≠ atomic"** — volatile is for hardware, atomic is for threads.
- **`-Wall -Wextra` are your unpaid code reviewers** — turn them on.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A variable binds a **name** and a **type** to a region of **storage** holding a **value**. C++'s fundamental types have platform-dependent sizes (only minimum ranges are guaranteed), so portable code reaches for `<cstdint>`. Signed and unsigned integers behave very differently: unsigned wraps (defined), signed overflow is undefined, and mixed comparisons silently convert signed to unsigned — the source of infamous loop bugs. Modern C++ makes declarations safer and terser: **brace initialization** forbids narrowing, **`auto`** deduces value types (stripping `const`/references) while **`decltype`** preserves them, and **structured bindings** unpack aggregates cleanly. `const`/`constexpr` express read-only and compile-time constants; `volatile` is for hardware, not threads. Finally, four orthogonal concepts — **scope, lifetime, storage duration, linkage** — govern where a name is visible, when the object lives, how long its storage lasts, and whether other translation units can see it.

**Pointer-based recap:**
- → Variable = **name + type + storage + value**; "object" = a typed region of storage.
- → Type sizes are **not fixed** — only min ranges + ordering. Use `<cstdint>` (`int32_t`, `uint64_t`) and `size_t`.
- → **Unsigned wraps** (defined); **signed overflow = UB**; mixed comparisons convert signed→unsigned (bug!). Use `std::cmp_*`.
- → **`{}` init** forbids narrowing, avoids most-vexing-parse — prefer it. Uninitialized locals are UB.
- → **`auto`** strips top-level `const` + refs (template rules); `auto = {..}` → `initializer_list`. Add `&`/`const` to keep them.
- → **`decltype(name)`** = declared type; **`decltype((expr))`** = reference. `decltype(auto)` preserves ref-ness in returns.
- → **Structured bindings** `auto [a,b] = ...` unpack tuple/pair/array/struct; great for maps and multi-returns.
- → **`const`** = read-only; **`constexpr`** = compile-time; **`volatile`** = no-optimize (hardware, *not* threads); **`mutable`** = mutable member of const object.
- → **Scope ≠ lifetime ≠ storage duration ≠ linkage.** `static` local: static storage, no linkage, init once.
- → Prefer **`using`** over `typedef`, **`nullptr`** over `NULL`, and mark must-use returns **`[[nodiscard]]`**.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── VARIABLES & TYPES CHEAT SHEET ─────────────────────┐
│ FUNDAMENTAL:  bool char (w)char16/32 short int long longlong           │
│               float double longdouble  void  nullptr_t                 │
│ SIZES: only MINIMA guaranteed; char==1. Portable → <cstdint>:          │
│        int8/16/32/64_t, uint..._t, size_t (index), intptr_t            │
│                                                                        │
│ INIT:  int c{5};  ← PREFER braces (no narrowing, no vexing parse)      │
│        int d{};   ← value-init = 0     int x;  ← UB if read (locals)   │
│                                                                        │
│ SIGN:  unsigned wraps (DEFINED). signed overflow = UB.                 │
│        mixed cmp: signed→unsigned (BUG). Use std::cmp_less/greater.    │
│        Loop down: for(size_t i=n; i-- > 0;) …  (safe)                  │
│                                                                        │
│ auto  : strips top-level const + &   → value. `auto&`/`const auto&`    │
│         to keep. `auto={..}` = initializer_list.                       │
│ decltype(x)=declared type; decltype((x))=T& ; decltype(auto)=preserve  │
│                                                                        │
│ QUALIFIERS: const=read-only  constexpr=compile-time                    │
│             volatile=no-optimize(HW, NOT threads)  mutable=member      │
│ POINTERS (read →←): const int* p (ptr to const) ; int* const q (const  │
│                     ptr) ; const int* const r (both)                   │
│                                                                        │
│ STRUCTURED BINDINGS: auto [a,b] = pair/tuple/array/struct              │
│ ALIAS: using X = T;  template<class T> using P = T*;                   │
│ ATTRS: [[nodiscard]] [[maybe_unused]] [[fallthrough]] [[deprecated]]   │
│                                                                        │
│ 4 CONCEPTS: scope(visible where) · lifetime(alive when) ·             │
│             storage(auto/static/thread/dynamic) · linkage(TU visibility)│
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wconversion -Wshadow f.cpp        │
└────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *Type sizes* → only minima guaranteed; use `<cstdint>`.
- *`{}` init* → forbids narrowing; always initialize locals.
- *unsigned* → wraps (defined); *signed overflow* → UB.
- *`auto`* → strips const/ref; *`decltype((x))`* → reference.
- *`volatile`* → hardware, not thread safety.
- *`const int*` vs `int* const`* → pointer-to-const vs const-pointer (read right-to-left).

---

*End of Chapter 02. Next: [Chapter 03 — Operators, Expressions & Statements](ch03-operators-expressions.md).*
