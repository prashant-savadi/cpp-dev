# Chapter 30 — Template Fundamentals & Instantiation

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 20–30 min | **Importance:** 9/10
>
> **Section:** S7 Templates | **Week:** 5 | **Prerequisites:** Ch 01 (Compilation & Linking), Ch 02 (Types & `auto`), Ch 04 (Functions & overloading). A working knowledge of function calls and header/source separation.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a template *is* (and is not)
   - 4.2 Function templates
   - 4.3 Template argument deduction
   - 4.4 Class templates
   - 4.5 Non-type template parameters (NTTP)
   - 4.6 The two-phase lookup model
   - 4.7 Instantiation: implicit and explicit
   - 4.8 `template`/`typename` disambiguators
   - 4.9 Default template arguments & CTAD
   - 4.10 Why template code lives in headers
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

- Explain what a template is — **a recipe for generating code**, not code itself — and why C++ has them.
- Write **function templates** and **class templates** from scratch.
- Explain **template argument deduction** precisely, including how `T`, `T&`, `T&&`, `const T&` deduce.
- Use **non-type template parameters** (integers, pointers, `auto` NTTPs in C++17/20).
- Explain **two-phase name lookup** and why `this->member` and `typename` disambiguators are sometimes required.
- Distinguish **implicit** from **explicit** instantiation and know when each happens.
- Explain why templates are almost always defined **in headers**, and what an *instantiation* actually costs.
- Use **Class Template Argument Deduction (CTAD)** and **default template arguments** (C++17).
- Diagnose the classic template compiler errors and read the (long) messages.

---

## 2. Prerequisites

- **Ch 01 — Compilation & Linking Model:** you must understand *translation units*, the *ODR*, and why declarations live in headers. Templates bend the ODR, so this is essential.
- **Ch 02 — Variables & Type Deduction:** `auto` and `decltype` deduction rules are *the same rules* used by templates. If `auto x = expr;` makes sense, template deduction will too.
- **Ch 04 — Functions:** overloading and overload resolution. Templates participate in overload resolution.
- You have seen `std::vector<int>` and `std::pair<int, std::string>` and know they are *generic* — this chapter explains the machinery underneath.

Every new term is defined here the first time it appears.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Suppose you write a function that returns the larger of two `int`s:

```cpp
int max_int(int a, int b) { return a > b ? a : b; }
```

Now you need it for `double`. And `long`. And `std::string`. The *logic is identical* — `a > b ? a : b` — only the **type** changes. Before templates, C++ programmers had three bad options:

1. **Copy-paste** the function for every type (a maintenance nightmare; fix a bug in one, forget the others).
2. **Macros** (`#define MAX(a,b) ((a)>(b)?(a):(b))`) — no type checking, double-evaluation bugs, no scoping.
3. **`void*` + casts** (the C way) — throws away all type safety.

**Templates** solve this cleanly: you write the logic **once**, parameterized by type, and the compiler *stamps out* a correct, fully type-checked version for each type you actually use.

### Analogy: a cookie cutter and a stamp press

A template is a **cookie cutter**. The cutter itself is not a cookie — you cannot eat it. But press it into any dough (int-dough, double-dough, string-dough) and out comes a cookie of that flavour, all the same *shape* (same logic). 

More precisely, a template is like a **rubber stamp with a blank space**. The stamp reads `max<___>` . When you stamp it onto the page with `max<int>`, the compiler fills the blank and prints a concrete function `max<int>(int,int)`. Each distinct fill produces a distinct concrete function in your binary — this "filling in and printing" is called **instantiation**.

Two consequences fall out immediately, and they explain almost everything about templates:

1. **A template generates nothing until it is used.** An unused cookie cutter produces zero cookies. An uninstantiated template produces zero machine code. (This is why a template with a bug in an unused branch may compile silently — the branch was never stamped out.)
2. **The compiler needs to see the whole recipe at the point of use.** You cannot stamp a page in New York with a cutter locked in a vault in Tokyo. This is why template *definitions* (not just declarations) must be visible in every translation unit that uses them — i.e., they live in **headers**.

---

## 4. Complete Explanation (Theory)

### 4.1 What a template *is* (and is not)

A **template** is a *parameterized description* from which the compiler generates ("instantiates") concrete entities. C++ has these kinds of templates:

- **Function templates** — generate functions.
- **Class templates** — generate classes (`std::vector`, `std::pair`).
- **Variable templates** (C++14) — generate variables (`std::is_integral_v<T>`).
- **Alias templates** (C++11) — generate type aliases (`template<class T> using Vec = std::vector<T>;`).

The parameters after `template<...>` are **template parameters**. When you supply concrete values for them, those are **template arguments**. Key vocabulary you must use precisely in interviews:

- **Template** = the pattern (`template<class T> T max(T,T)`).
- **Specialization** = a specific version for specific arguments (`max<int>` is *the* specialization of `max` for `T = int`). (Beware: "specialization" is also the name of an explicit user-provided override — Ch 31. The generated one is an *implicit* specialization.)
- **Instantiation** = the *act* of generating a specialization's code.

> **Critical mental model:** a template is **not compiled into machine code by itself**. It is more like a stored parse tree. Only when instantiated does real code appear.

### 4.2 Function templates

```cpp
template <typename T>      // T is a "type template parameter"
T max_value(T a, T b) {
    return a > b ? a : b;
}
```

- `template <typename T>` introduces a template parameter list. `typename` and `class` are **exactly interchangeable** here (`template <class T>` is identical). Most modern code prefers `typename` for parameters that are types.
- `T` is a placeholder for any type.
- You call it either with explicit arguments `max_value<int>(3, 4)` or, far more commonly, let the compiler deduce: `max_value(3, 4)` → `T = int`.

Multiple parameters are allowed:

```cpp
template <typename T, typename U>
auto add(T a, U b) { return a + b; }   // return type deduced (C++14)
```

### 4.3 Template argument deduction

When you call `max_value(3, 4)` without `<...>`, the compiler **deduces** `T` from the argument types. The rules mirror `auto`. The three canonical forms:

| Parameter form | Given argument | Deduced `T` | Parameter type |
|----------------|----------------|-------------|----------------|
| `T`   (by value)      | `int` lvalue/rvalue | `int` | `int` (copies; `const`/ref stripped) |
| `T&`  (lvalue ref)    | `int` lvalue        | `int` | `int&` |
| `const T&`            | `int` / `const int` | `int` | `const int&` |
| `T&&` (forwarding ref)| `int` lvalue        | `int&`| `int&` (reference collapsing — Ch 35) |
| `T&&` (forwarding ref)| `int` rvalue        | `int` | `int&&` |

Two rules to memorize:

1. **By value (`T`) strips top-level `const`, `volatile`, and references.** `const int x; f(x);` with `template<class T> void f(T)` deduces `T = int` (the copy needn't be const).
2. **Arrays and functions decay** when deduced by value (`int[5]` → `int*`), but *keep their identity* when deduced by reference (`T&` binds to `int(&)[5]`, so `T = int[5]`).

Deduction happens **independently per argument**; if two arguments must yield the same `T` but disagree, it is an error:

```cpp
max_value(3, 4.0);   // ERROR: arg1 → T=int, arg2 → T=double, conflict
```

Fixes: cast, or use two parameters `template<class T, class U>`, or force `max_value<double>(3, 4.0)`.

### 4.4 Class templates

```cpp
template <typename T>
class Box {
    T value_;
public:
    explicit Box(T v) : value_(std::move(v)) {}
    const T& get() const { return value_; }
    void set(T v) { value_ = std::move(v); }
};
```

- `Box` alone is **not a type** — it is a template. `Box<int>` *is* a type.
- Historically you had to write the arguments: `Box<int> b{5};`. Since C++17, **CTAD** lets you write `Box b{5};` and the compiler deduces `Box<int>` (see 4.9).
- Member functions of a class template are **themselves templates** and are only instantiated **when called**. A member function with a bug that is never called will not cause an error (a frequently-tested subtlety).

### 4.5 Non-type template parameters (NTTP)

Template parameters need not be types. They can be **compile-time constant values**:

```cpp
template <typename T, std::size_t N>   // N is a non-type parameter
class Array {
    T data_[N];
public:
    constexpr std::size_t size() const { return N; }
    T& operator[](std::size_t i) { return data_[i]; }
};

Array<int, 4> a;   // N = 4 baked into the type
```

`std::array<T, N>` works exactly like this. Legal NTTP types historically: integral types, enums, pointers/references to objects/functions, `std::nullptr_t`. Since **C++17** you can write `template <auto N>` to let the NTTP's type be deduced. Since **C++20**, NTTPs may be *floating-point* and even certain *literal class types* (structural types).

`Array<int, 4>` and `Array<int, 5>` are **completely different, unrelated types** — this is the source of much template bloat and also of strong compile-time guarantees.

### 4.6 The two-phase lookup model

This is the single most misunderstood template topic and a frequent interview probe.

A template is checked in **two phases**:

- **Phase 1 (at definition, before instantiation):** the compiler parses the template and checks everything that does *not* depend on the template parameters — syntax, non-dependent names, non-dependent types. Names that don't depend on `T` are looked up **here**, using the context visible at the template's definition.
- **Phase 2 (at instantiation, once `T` is known):** names that **depend on `T`** (called *dependent names*) are looked up now, in the context of the instantiation, and the parameter-dependent parts are type-checked.

Consequence #1 — **dependent base class members are not found by unqualified lookup:**

```cpp
template <typename T>
struct Base { void greet() {} };

template <typename T>
struct Derived : Base<T> {
    void f() {
        greet();        // ERROR: 'greet' not found in phase 1 (Base<T> is dependent)
        this->greet();  // OK: 'this' makes it dependent → looked up in phase 2
        Base<T>::greet();// OK: explicit qualification
    }
};
```

Consequence #2 — **`typename` needed before dependent type names** (see 4.8).

### 4.7 Instantiation: implicit and explicit

- **Implicit instantiation** happens automatically when you *use* a specialization in a way that requires its definition (call the function, create an object, access `sizeof`). The compiler generates the code on demand.
- **Explicit instantiation** is a directive you write to force generation in a specific TU:

```cpp
template class Box<int>;        // explicit instantiation DEFINITION
extern template class Box<int>; // explicit instantiation DECLARATION (don't instantiate here)
```

`extern template` (C++11) is a build-time optimization: it tells every TU "do *not* instantiate `Box<int>` here; it is instantiated in exactly one `.cpp`." This cuts redundant instantiation and can dramatically speed up large builds.

### 4.8 `template` / `typename` disambiguators

Inside a template, a name like `T::something` is ambiguous to the parser: is `something` a **type**, a **static member**, or a **member template**? By default the compiler assumes it is a *value/non-type*. You must annotate:

- Put **`typename`** before a dependent name that is a **type**:

```cpp
template <typename C>
void f(const C& c) {
    typename C::value_type x{};   // 'typename' says: value_type is a TYPE
    // C::value_type x;           // ERROR without typename
}
```

- Put **`.template`** / **`->template`** / **`::template`** before a dependent **member template**:

```cpp
template <typename T>
void g(T& obj) {
    obj.template get<0>();   // 'template' says: get is a member TEMPLATE
}
```

(C++20 relaxed *some* cases where `typename` is now optional, but knowing the rule is expected.)

### 4.9 Default template arguments & CTAD

**Default template arguments** work like default function arguments:

```cpp
template <typename T, typename Alloc = std::allocator<T>>
class MyVector { /* ... */ };

MyVector<int> v;   // Alloc defaults to std::allocator<int>
```

**Class Template Argument Deduction (CTAD, C++17)** lets you omit `<...>` when constructing:

```cpp
std::pair p{1, 2.0};        // deduced std::pair<int, double>
std::vector v{1, 2, 3};     // deduced std::vector<int>
Box b{42};                  // deduced Box<int>
```

When the built-in deduction isn't smart enough, you write a **deduction guide**:

```cpp
template <typename T> struct Wrapper { T t; };
template <typename T> Wrapper(T) -> Wrapper<T>;   // deduction guide
```

### 4.10 Why template code lives in headers

Because instantiation needs the **full definition** visible in the using TU (§3, insight #2), you cannot put a template's *definition* in a `.cpp` and only its *declaration* in a header the way you do for ordinary functions — the linker would later fail with "undefined reference" because no TU ever generated the code. So:

- **Templates go entirely in headers** (declaration + definition together), or
- You use **explicit instantiation** in one `.cpp` for a *known, closed set* of types (works only when you know every type in advance).

Templates are ODR-exempt like `inline`: identical definitions may appear in many TUs; the linker merges the instantiations (COMDAT folding).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Template = recipe → instantiation = generated code

```text
        SOURCE (one template)                 BINARY (many instantiations)
   ┌──────────────────────────────┐
   │ template <class T>           │      use max_value(3,4)   ┌────────────────────┐
   │ T max_value(T a, T b){       │ ───────────────────────► │ max_value<int>     │
   │   return a>b?a:b;            │      T = int              │ (int,int)->int     │
   │ }                            │                           └────────────────────┘
   │  (no machine code yet —      │      use max_value(1.5,.5)┌────────────────────┐
   │   just a stored recipe)      │ ───────────────────────► │ max_value<double>  │
   └──────────────────────────────┘      T = double          │ (double,double)... │
                                                              └────────────────────┘
   Unused instantiations are NEVER generated → zero cost for what you don't use.
```

### 5.2 Argument deduction cheat-map

```text
   call:  f(expr)   with parameter written as ...
   ┌───────────────┬───────────────────────────────────────────────┐
   │ param: T       │ copy; strips &, const, volatile; array→ptr     │
   │ param: T&      │ binds lvalue; keeps const; array stays array   │
   │ param: const T&│ binds anything; T has no const                 │
   │ param: T&&     │ FORWARDING ref: lvalue→T=U&, rvalue→T=U        │
   │                │ (reference collapsing, see Ch 35)              │
   └───────────────┴───────────────────────────────────────────────┘
```

### 5.3 Two-phase lookup

```text
  PHASE 1  (template DEFINITION is seen)          PHASE 2 (INSTANTIATION, T known)
  ┌───────────────────────────────────┐           ┌───────────────────────────────────┐
  │ • parse syntax                    │           │ • look up DEPENDENT names          │
  │ • check NON-dependent names       │  T=int    │   (things using T)                 │
  │ • bind non-dependent types        │ ────────► │ • instantiate member bodies used   │
  │ • 'greet()' unqualified: FAILS if │           │ • full type-check with T=int       │
  │   it lives in dependent base      │           │ • 'this->greet()' resolved HERE    │
  └───────────────────────────────────┘           └───────────────────────────────────┘
```

### 5.4 Where instantiation lives in the binary (COMDAT merge)

```text
  a.cpp uses Box<int> ─► a.o : [Box<int> code, weak/COMDAT]
  b.cpp uses Box<int> ─► b.o : [Box<int> code, weak/COMDAT]
                                        │  linker sees duplicates
                                        ▼
                              keeps ONE copy in the exe  (ODR-merged)
```

---

## 6. Syntax Reference

```cpp
// ---- Function template ----
template <typename T>
T identity(T x) { return x; }

template <typename T, typename U>          // multiple params
auto sum(T a, U b) -> decltype(a + b) { return a + b; }   // trailing return

// ---- Class template ----
template <typename T, std::size_t N = 8>   // type param + NTTP with default
class RingBuffer { T buf_[N]; /* ... */ };

// ---- Variable template (C++14) ----
template <typename T>
constexpr T pi_v = T(3.1415926535897932385L);

// ---- Alias template (C++11) ----
template <typename T>
using Ptr = T*;

// ---- Member function defined OUTSIDE the class template ----
template <typename T>
class Box { T v_; public: T get() const; };
template <typename T>            // repeat the template header
T Box<T>::get() const { return v_; }

// ---- Explicit template argument vs deduction ----
identity<int>(5);   // explicit
identity(5);        // deduced (T=int)

// ---- Disambiguators inside templates ----
template <typename C> void f(C& c) {
    typename C::iterator it = c.begin();  // 'typename' for dependent TYPE
}

// ---- Explicit instantiation ----
template class Box<int>;          // definition (generate here)
extern template class Box<int>;   // declaration (do NOT generate here)

// ---- Deduction guide (CTAD, C++17) ----
template <typename T> struct S { S(T); };
template <typename T> S(T) -> S<T>;
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — A generic `max_value` with deduction

```cpp
// ex1_maxvalue.cpp
#include <iostream>
#include <string>

template <typename T>
T max_value(T a, T b) {
    return a > b ? a : b;
}

int main() {
    std::cout << max_value(3, 7) << '\n';              // T = int
    std::cout << max_value(2.5, 1.5) << '\n';          // T = double
    std::cout << max_value<double>(3, 1.5) << '\n';    // force T = double
    std::cout << max_value(std::string{"apple"},
                           std::string{"banana"}) << '\n'; // T = std::string
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_maxvalue.cpp -o ex1 && ./ex1
```

Expected output:

```text
7
2.5
3
banana
```

Note `max_value<double>(3, 1.5)` compiles because we *forced* `T = double`; the `3` converts to `3.0`. Without the explicit `<double>`, `max_value(3, 1.5)` would be a **deduction conflict** error.

### Example 2 — A class template `Box` with CTAD

```cpp
// ex2_box.cpp
#include <iostream>
#include <string>
#include <utility>

template <typename T>
class Box {
    T value_;
public:
    explicit Box(T v) : value_(std::move(v)) {}
    const T& get() const { return value_; }
    void set(T v) { value_ = std::move(v); }
};

int main() {
    Box<int> a{10};        // explicit argument
    Box b{std::string{"hi"}}; // CTAD deduces Box<std::string>
    a.set(20);
    std::cout << a.get() << ' ' << b.get() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_box.cpp -o ex2 && ./ex2
```

Expected output:

```text
20 hi
```

### Example 3 — Non-type template parameter (fixed-size array)

```cpp
// ex3_array.cpp
#include <cstddef>
#include <iostream>

template <typename T, std::size_t N>
class FixedArray {
    T data_[N]{};
public:
    constexpr std::size_t size() const { return N; }
    T& operator[](std::size_t i) { return data_[i]; }
    const T& operator[](std::size_t i) const { return data_[i]; }
};

int main() {
    FixedArray<int, 4> a;
    for (std::size_t i = 0; i < a.size(); ++i) a[i] = static_cast<int>(i * i);
    for (std::size_t i = 0; i < a.size(); ++i) std::cout << a[i] << ' ';
    std::cout << "\nsize = " << a.size() << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_array.cpp -o ex3 && ./ex3
```

Expected output:

```text
0 1 4 9 
size = 4
```

### Example 4 — Two-phase lookup: fixing a dependent-base error

```cpp
// ex4_twophase.cpp
#include <iostream>

template <typename T>
struct Base {
    void hello() const { std::cout << "hello from Base<T>\n"; }
};

template <typename T>
struct Derived : Base<T> {
    void call() const {
        // hello();          // would be a Phase-1 ERROR: not found
        this->hello();       // OK: dependent → resolved in Phase 2
        Base<T>::hello();    // OK: explicit qualification
    }
};

int main() {
    Derived<int> d;
    d.call();
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_twophase.cpp -o ex4 && ./ex4
```

Expected output:

```text
hello from Base<T>
hello from Base<T>
```

### Example 5 — `typename` disambiguator with a container

```cpp
// ex5_typename.cpp
#include <iostream>
#include <vector>

template <typename Container>
typename Container::value_type sum(const Container& c) {
    typename Container::value_type total{};   // 'typename' required: dependent type
    for (const auto& x : c) total += x;
    return total;
}

int main() {
    std::vector<int> v{1, 2, 3, 4};
    std::cout << sum(v) << '\n';   // 10
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex5_typename.cpp -o ex5 && ./ex5
```

Expected output:

```text
10
```

### Example 6 — Explicit vs implicit instantiation across TUs

```cpp
// box.hpp
#pragma once
template <typename T>
class Counter {
    T n_{};
public:
    void inc() { ++n_; }
    T value() const { return n_; }
};
extern template class Counter<int>;   // "do not instantiate here"
```

```cpp
// box.cpp  — the single TU that DOES instantiate
#include "box.hpp"
template class Counter<int>;          // explicit instantiation DEFINITION
```

```cpp
// main.cpp
#include <iostream>
#include "box.hpp"
int main() {
    Counter<int> c;
    c.inc(); c.inc();
    std::cout << c.value() << '\n';   // 2
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp box.cpp -o ex6 && ./ex6
```

Expected output:

```text
2
```

Here `Counter<int>` is generated **once** (in `box.cpp`), not in every TU — a real build-time optimization used by large libraries.

---

## 8. Step-by-Step Walkthrough

Let's trace `max_value(3, 7)` from Example 1 through the compiler.

**Step 1 — Parse the template (Phase 1).** The compiler sees `template <typename T> T max_value(T,T)`. It checks syntax and the parts not depending on `T`. `a > b`, `? :`, `return` are structurally fine. No code is emitted yet.

**Step 2 — Encounter the call `max_value(3, 7)`.** The compiler must pick which function to call. It sees the function template `max_value`. It attempts **template argument deduction**.

**Step 3 — Deduce `T`.** Parameter is `T` (by value). Argument 1 is `3` → `int`. Argument 2 is `7` → `int`. Both agree: `T = int`. (If they disagreed, hard error.)

**Step 4 — Form the specialization signature.** `max_value<int>(int, int) -> int`. It enters overload resolution against any other candidates (here none), wins, and is selected.

**Step 5 — Implicit instantiation (Phase 2).** Because the call *uses* the function, the compiler now generates the body with `T = int`: `int max_value(int a, int b){ return a > b ? a : b; }`. Dependent parts (`a > b` for `int`) are type-checked now: `>` on `int` is fine. Machine code for `max_value<int>` is emitted (as a weak/COMDAT symbol).

**Step 6 — Call `max_value(2.5, 1.5)`.** Same process, `T = double`, a *second* distinct function `max_value<double>` is instantiated. The binary now contains two functions.

**Step 7 — Link.** If two TUs each instantiated `max_value<int>`, the linker folds the duplicate COMDAT sections into one (ODR-merge), so the final executable has a single copy.

**What this proves for interviews:** deduction happens *before* instantiation; instantiation happens *because of use*; each distinct `T` yields distinct code; unused instantiations cost nothing.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03/11) | Modern (C++17/20) |
|--------|----------------------|-------------------|
| Class template args at construction | Always explicit: `std::pair<int,double> p(1,2.0);` | **CTAD**: `std::pair p{1, 2.0};` |
| NTTP kinds | Integral/enum/pointer/ref | Adds `auto` NTTP (C++17), floating-point & structural class types (C++20) |
| Variable templates | Not available | `template<class T> constexpr T pi_v = ...;` (C++14) |
| Alias templates | `typedef` only (no parameters) | `template<class T> using Vec = std::vector<T>;` (C++11) |
| `>>` in nested templates | `vector<vector<int> >` needed a space | `vector<vector<int>>` fine (C++11) |
| Reducing build cost | Manual explicit instantiation | `extern template` (C++11) standardizes it |
| Two-phase lookup | Same rule, but MSVC historically lax | Standard-conforming everywhere; C++20 trims some `typename` requirements |
| Compile-time computation in templates | Heavy TMP with recursion (Ch 34) | Prefer `constexpr`/`consteval` functions (Ch 36) |

Legacy note: pre-C++11, deeply nested templates required `> >` with a space to avoid the `>>` right-shift token. Modern compilers handle `>>` correctly. You will still see the spaced form in old codebases.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Generic mechanism | **Templates** (compile-time code generation) | None (use `void*`/macros) | **Generics** (type erasure) | **Generics** (monomorphization) | **Duck typing** (runtime) |
| When specialized | Compile time, per concrete type | N/A | Erased to `Object`; one bytecode | Compile time, per concrete type (like C++) | Never; resolved at runtime |
| Runtime cost | Zero abstraction penalty (each type gets tailored code) | Casts, no checks | Boxing, casts, runtime checks | Zero-cost (like C++) | Dynamic dispatch every call |
| Type checking | Full, at instantiation | None | At compile (with erasure caveats) | Full, with `trait` bounds | At runtime only |
| Code bloat risk | Yes (one copy per type) | No | No (single copy) | Yes (like C++) | No |
| Constraints on `T` | Concepts (C++20) / SFINAE | N/A | `extends`/`super` bounds | `trait` bounds (required) | none (implicit) |

**Big picture:** C++ templates and Rust generics both use **monomorphization** — the compiler emits a separate specialized copy per type, giving zero-overhead abstraction at the cost of binary size and compile time. Java uses **type erasure** — one copy, boxed values, runtime casts, smaller binary but boxing overhead. Python defers everything to runtime (duck typing). C has no generics; you emulate with `void*` or the preprocessor.

---

## 11. Compiler Behavior & Memory Implications

- **Each distinct instantiation is separate code.** `vector<int>`, `vector<double>`, `vector<MyType>` produce three independent sets of functions in the binary. This is **template bloat** — a real concern in embedded and large binaries.
- **Symbols are weak/COMDAT.** Instantiated template symbols are emitted with *weak* linkage and placed in COMDAT groups so the linker can merge identical copies from multiple TUs (satisfying the ODR). This is why templates in headers don't cause "multiple definition" errors.
- **Mangled names encode the arguments.** `max_value<int>` mangles to something like `_Z9max_valueIiET_S0_S0_`. `nm -C` demangles it; useful when reading linker errors and object dumps.
- **`sizeof`/layout.** `Box<T>` has the layout of a struct containing a `T`. `FixedArray<int,4>` occupies `4 * sizeof(int)` (plus any padding) — the `N` is *not* stored at runtime; it is baked into the type. `a.size()` returns a compile-time constant.
- **Instantiation is lazy at the member level.** Only *used* member functions of a class template are instantiated. An unused member with code that would be ill-formed for that `T` does **not** cause an error unless called.
- **Debug info & compile time balloon** with heavy template use; each instantiation is separately parsed, type-checked, and (at `-O0`) emitted. `extern template` and reducing distinct instantiations are the mitigations.

---

## 12. Performance Considerations

- **Runtime: zero-overhead.** A `max_value<int>` is as fast as a hand-written `int` function; the abstraction has no runtime cost (no vtable, no boxing). This is the headline reason templates dominate performance-critical C++ (STL, Eigen, trading systems).
- **Inlining.** Because the definition is visible at the call site (it's in a header), the optimizer readily inlines template functions, often eliminating the call entirely.
- **Binary size vs speed trade-off.** Monomorphization can bloat the binary (many near-identical copies). Techniques:
  - Factor type-independent logic into a **non-template base** (e.g., a `vector<T>` implemented atop a `void*`-based core) — the classic "thin template" idiom.
  - Limit the set of instantiated types; use `extern template` to instantiate once.
- **Compile-time cost** is the main practical penalty: every instantiation is re-parsed/checked per TU (before COMDAT merge). Precompiled headers, `extern template`, and (eventually) modules (Ch 37) reduce this.
- **Measure** with `-ftime-report` (GCC/Clang) to see template instantiation time, and `nm --size-sort`/`bloaty` to see per-symbol binary cost.

---

## 13. Common Mistakes

- **Putting a template definition in a `.cpp`** and only a declaration in the header → "undefined reference" at link (no TU instantiated it). *Fix:* define templates in headers, or use explicit instantiation.
- **Forgetting `typename` before a dependent type** (`C::value_type x;`) → confusing parse error. *Fix:* `typename C::value_type x;`.
- **Calling an unqualified base-class member from a dependent base** (`greet();`) → "not declared in this scope." *Fix:* `this->greet()` or `Base<T>::greet()`.
- **Deduction conflict** (`max_value(3, 4.0)`) → "no matching function / deduced conflicting types." *Fix:* explicit `<T>`, cast, or two type params.
- **Expecting deduction to add conversions.** Deduction does **not** do implicit conversions to determine `T` (only exact/reference-adjusting matches). `max_value(3, 4.0)` won't "pick double."
- **Assuming class template args deduce like functions pre-C++17.** Before CTAD, `Box b{5};` was an error; you needed `Box<int> b{5};`.
- **Confusing `template<class T>` and `template<typename T>`** as different — they are identical for type parameters.
- **Instantiating with an incomplete type** where a complete type is required (e.g., `sizeof(T)` inside) → error only *at instantiation*, often far from the cause.
- **Over-generic code** that accepts types it shouldn't, producing cryptic deep-instantiation errors. *Fix:* constrain with concepts (Ch 33).
- **Thinking an unused buggy member function will error** — it won't until called (can hide bugs).

---

## 14. Best Practices & Coding Standards

- **Define templates in headers**; keep the interface clean and documented. (Core Guidelines T.140s / general template guidance.)
- **Prefer `typename` for type parameters** for readability (`template <typename T>`), reserve `class` where a codebase convention demands.
- **Constrain your templates** with concepts (C++20) or at least `static_assert`/SFINAE so misuse produces *clear* errors at the boundary, not a 200-line dump from deep inside (Core Guidelines **T.10**, **T.48**).
- **Name template parameters meaningfully** when they carry semantics (`template <typename Iterator>`, `template <typename Duration>`), not always `T`.
- **Prefer CTAD and `auto`** to reduce noise, but keep explicit arguments where they aid clarity or correctness.
- **Use `extern template`** for expensive, widely-used instantiations to cut build time.
- **Avoid unnecessary genericity** — don't template code that is only ever used with one type ("YAGNI").
- **Keep templates SFINAE/`requires`-friendly**: put the constraint where callers see it.
- **Separate policy from mechanism**: pass behavior via template *policy* parameters rather than hard-coding.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II level):**

- *"What is a template and what does 'instantiation' mean?"* — Recipe vs generated code; per-type code generation; lazy/on-use.
- *"Why must template definitions be in headers?"* — Full definition needed at the point of instantiation; ODR-exempt like inline.
- *"Explain two-phase lookup."* — Non-dependent names at definition, dependent names at instantiation; why `this->`/`typename` are needed. This separates strong candidates from memorizers.
- *"How does argument deduction handle `T`, `T&`, `const T&`, `T&&`?"* — Sets up perfect forwarding (Ch 35).
- *"What's the difference between a class template and a template class / a specialization vs instantiation?"* — Vocabulary precision.
- *"What is template bloat and how do you control it?"* — Monomorphization, thin templates, `extern template`.

**Real industry usage:**

- The **entire STL** is templates (`vector`, `map`, `sort`, `unique_ptr`). You use instantiation every time you write `std::vector<int>`.
- **High-performance libraries** (Eigen, Boost, Abseil, folly) lean on templates for zero-overhead generic math/containers.
- **HFT/systems** teams care intensely about instantiation cost and binary size; `extern template` and thin-template idioms are standard.
- Generic **infrastructure** (serialization, logging, RPC stubs) is template-driven so one implementation serves all message types.

---

## 16. FAQs

**Q: Is `template <class T>` different from `template <typename T>`?**
A: No — for a *type* parameter they are 100% equivalent. `typename` is often preferred stylistically. (`class` cannot be replaced by `typename` when declaring a *template template parameter* in pre-C++17, a rare corner.)

**Q: Why do I get a huge error message for a tiny template mistake?**
A: The error surfaces at *instantiation*, deep inside nested template code, and the compiler prints the whole instantiation stack. Constrain templates (concepts/`static_assert`) to fail early with a clear message.

**Q: Does a template generate code even if I never use it?**
A: No. Uninstantiated templates emit no code. Even *members* of a used class template are only instantiated when called.

**Q: Can I put a template in a `.cpp` file?**
A: Only if that `.cpp` also *explicitly instantiates* it for every type you'll use, and callers see a matching `extern template` declaration. Otherwise you get link errors. Default advice: keep templates in headers.

**Q: What is CTAD and when did it arrive?**
A: Class Template Argument Deduction (C++17) lets you write `std::pair p{1, 2.0}` and have `<int,double>` deduced from the constructor arguments, optionally guided by *deduction guides*.

**Q: When do I need `typename`?**
A: Before a **dependent** name that names a **type** (`typename C::value_type`). Not needed for non-dependent names or non-type members.

**Q: Are `int` and `long` instantiations shared?**
A: No. Every distinct set of template arguments is a distinct type/function with its own code.

**Q: What's the difference between specialization and instantiation?**
A: *Instantiation* is the act of generating code; the generated entity is an *implicit specialization*. An *explicit (user) specialization* is a hand-written override for specific arguments (Ch 31).

---

## 17. Exercises

> Solutions are in [§17.7 Answer Key](#177-answer-key). Attempt them before peeking.

### 17.1 Multiple Choice (20)

1. A template is best described as:
   A) Compiled machine code B) A recipe the compiler uses to generate code C) A macro D) A runtime object
2. `template <class T>` vs `template <typename T>` for a type parameter:
   A) Different meaning B) Identical C) `class` only for classes D) `typename` only for built-ins
3. In `max(3, 4.0)` with `template<class T> T max(T,T)`:
   A) T=double B) T=int C) Deduction conflict — error D) T=float
4. Template definitions usually go in headers because:
   A) Headers compile faster B) The full definition must be visible at instantiation C) It's stylistic D) Linkers require it for all functions
5. Two-phase lookup checks dependent names:
   A) At definition B) At instantiation C) At link time D) Never
6. `typename` before `C::value_type` is needed because:
   A) It's a macro B) The name is a dependent type and defaults to non-type C) Performance D) Legacy only
7. `Box<int>` and `Box<double>` are:
   A) The same type B) Related by inheritance C) Completely distinct types D) Convertible implicitly
8. A non-type template parameter can be (pre-C++20):
   A) Any type B) An integral constant / pointer / enum C) A `double` D) A lambda
9. CTAD (C++17) lets you:
   A) Deduce class template args from constructor args B) Deduce return types C) Skip `typename` D) Merge instantiations
10. An unused member function of a class template:
    A) Always instantiated B) Instantiated only if called C) Causes an error D) Removed by preprocessor
11. `extern template class Box<int>;` means:
    A) Instantiate here B) Do NOT instantiate here C) Delete the template D) Make it inline
12. Which is a variable template?
    A) `using P = T*;` B) `template<class T> constexpr T zero = T{};` C) `typedef int I;` D) `template class X<int>;`
13. Deduction for `template<class T> void f(T&)` given `int x` (lvalue) yields:
    A) T=int, param int B) T=int, param int& C) T=int&, param int& D) error
14. Template code that is never instantiated:
    A) Emits code B) Emits no code C) Errors at link D) Runs at startup
15. `this->foo()` inside a derived class template is used to:
    A) Improve speed B) Make the name dependent so it's found at instantiation C) Call virtually D) Avoid recursion
16. Which requires `.template`?
    A) A dependent member *template* call B) A regular member C) A free function D) A static variable
17. Template symbols in object files typically have:
    A) Strong linkage B) Weak/COMDAT linkage C) Internal linkage D) No linkage
18. Monomorphization means:
    A) One copy for all types (erasure) B) A separate specialized copy per type C) Runtime dispatch D) Boxing
19. `template<auto N>` (C++17) means:
    A) N is a type B) N is a value whose type is deduced C) N is `auto`-typed variable D) illegal
20. The main runtime cost of templates is:
    A) vtable lookups B) boxing C) essentially none (zero-overhead) D) reflection

### 17.2 Output Prediction (10)

State the output (or the error and its cause).

1.
```cpp
#include <iostream>
template<class T> T id(T x){ return x; }
int main(){ std::cout << id(5) << ' ' << id(2.5); }
```
2.
```cpp
#include <iostream>
template<class T> T mx(T a,T b){ return a>b?a:b; }
int main(){ std::cout << mx(3, 4.0); }
```
3.
```cpp
#include <iostream>
template<class T, int N> int sz(){ return N; }
int main(){ std::cout << sz<int,7>(); }
```
4.
```cpp
#include <iostream>
template<class T> struct S{ static int c; };
template<class T> int S<T>::c = 0;
int main(){ S<int>::c=5; S<double>::c=9; std::cout<<S<int>::c<<S<double>::c; }
```
5.
```cpp
#include <iostream>
#include <typeinfo>
template<class T> void f(T){ std::cout << sizeof(T); }
int main(){ f(3); f(3.0); }
```
6.
```cpp
#include <iostream>
template<class T> class Box{ public: T v; void bug(){ T x = 1/0; (void)x; } };
int main(){ Box<int> b; b.v=42; std::cout<<b.v; }   // bug() never called
```
7.
```cpp
#include <iostream>
template<class T> T add(T a,T b){ return a+b; }
int main(){ std::cout << add<int>(3,4) << add(1.5,2.5); }
```
8.
```cpp
#include <iostream>
template<class T=double> T zero(){ return T{}; }
int main(){ std::cout << zero() << ' ' << zero<int>(); }
```
9.
```cpp
#include <iostream>
#include <string>
template<class T> auto len(const T& c){ return c.size(); }
int main(){ std::cout << len(std::string("hello")); }
```
10.
```cpp
#include <iostream>
template<class T> void f(T a){ std::cout<<"val "; }
template<class T> void f(T* a){ std::cout<<"ptr "; }
int main(){ int x=0; f(x); f(&x); }
```

### 17.3 Debugging (10)

Find the bug, name the stage/phase, and give the fix.

1. Header has `template<class T> T sq(T x){return x*x;}` moved to `sq.cpp`; caller in `main.cpp` gets "undefined reference to `int sq<int>(int)`". Why?
2. Inside `template<class C> void f(C& c){ C::value_type v; ... }` the compiler errors "expected `;` before `v`". Fix?
3. `template<class T> struct D: Base<T>{ void g(){ init(); } };` errors "'init' was not declared". Fix?
4. `max(1, 2u)` (unsigned) with `template<class T> T max(T,T)` errors "conflicting types". Two fixes?
5. `Box b(5);` (a class template) errors "missing template arguments" on a C++14 compiler. Fix (C++14) and note the C++17 alternative.
6. `template<class T> void f(){} template<class T> void f(){}` — "redefinition". Why, fix?
7. `template<class T> class V{ void h(){} }; template class V<int>; template class V<int>;` — error. Why?
8. `std::vector<std::vector<int>> v;` fails on an ancient `-std=c++98` build. Why and fix?
9. `template<class T> T pick(bool b){ return b ? 1 : 2; }` used as `pick<std::string>(true)` — cryptic error. Why?
10. A function template and a non-template overload both match `f(0)`; the template is picked unexpectedly. Explain the tie-break and how to force the non-template.

### 17.4 Coding (10)

1. Write a function template `minimum(a, b)` returning the smaller; test with `int` and `std::string`.
2. Write a class template `Pair<A,B>` with `first`/`second` and a `swapped()` returning `Pair<B,A>`.
3. Write a variable template `is_even_v<N>` (NTTP `int N`) that is `true` when `N` is even; test with `static_assert`.
4. Write `template<class T, std::size_t N> constexpr std::size_t array_len(const T(&)[N])` returning `N`; test on a C-array.
5. Write a class template `Stack<T>` with `push`, `pop`, `top`, `empty` backed by `std::vector<T>`.
6. Write `template<class It> auto range_sum(It first, It last)` that sums a range; test on `std::vector<double>`.
7. Write an alias template `Matrix<T> = std::vector<std::vector<T>>` and a function to print it.
8. Write a class template with a defaulted second parameter: `template<class T, class Cmp = std::less<T>> class Sorter`.
9. Write `template<class T> void print_all(const T& container)` using a range-`for`; require `typename T::value_type` in a `static_assert`-free way (just use `auto`).
10. Demonstrate `extern template` + explicit instantiation across three files for `Stack<int>`.

### 17.5 Advanced Coding (5)

1. Implement a **thin-template** `Vector<T>`: a small templated wrapper over a non-template `VectorBase` that stores `void*` + size, so `Vector<int>` and `Vector<long>` share most code. Discuss bloat reduction.
2. Write a function template `apply_n(f, n, x)` that applies unary callable `f` to `x` exactly `n` times and returns the result; deduce all types.
3. Implement `template<class T, std::size_t N> class StaticVector` (fixed capacity `N`, dynamic size) with `push_back`/`size`; use placement-`new`-free storage via a `T data[N]`.
4. Write a class template `TaggedValue<T, class Tag>` producing distinct types (`using Meters = TaggedValue<double, struct MetersTag>;`) that don't implicitly convert to each other — show why the phantom `Tag` matters.
5. Using explicit instantiation, build a library `lib.a` that instantiates `Stack<int>` and `Stack<std::string>` only, and a program that links against it without re-instantiating (verify with `nm`).

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain exactly what happens when the compiler sees `std::vector<int> v; v.push_back(1);` — from template to emitted code." *Expected: instantiation of `vector<int>` and only the used members, monomorphization, header visibility.*
2. **(Bloomberg/HFT-style)** "Our binary grew 60 MB after adding a generic `SmallVector<T>` used with 40 types. Why, and how do you shrink it?" *Expected: monomorphization bloat; thin templates, `extern template`, limit instantiations.*
3. **(Meta-style)** "A junior added a template to a `.cpp` and now gets undefined-reference. Teach them the rule." *Expected: definitions in headers or explicit instantiation.*
4. **(Systems-style)** "Explain two-phase lookup and give a real case where `this->` fixed a build." *Expected: dependent base member, Phase-1 lookup failure.*
5. **(NVIDIA-style)** "Compare C++ template monomorphization to Java generics for a math kernel. Which do you want and why?" *Expected: zero-overhead specialization vs erasure/boxing; C++ for the kernel.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑C, 4‑B, 5‑B, 6‑B, 7‑C, 8‑B, 9‑A, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑A, 17‑B, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. `5 2.5` — `id<int>` then `id<double>`.
2. **Error**: deduction conflict (`int` vs `double` for the same `T`).
3. `7` — NTTP `N=7` returned.
4. `59` — each `S<T>` has its *own* static `c`; `S<int>::c=5`, `S<double>::c=9`, printed adjacent → `5` then `9`.
5. `48` — `sizeof(int)=4` then `sizeof(double)=8`, printed adjacent.
6. `42` — `bug()` is never *called*, so it's never instantiated; the division-by-zero code is never generated. (Note: `1/0` with constants can warn/err if evaluated; here it's never instantiated.) Prints `42`.
7. `74` — `add<int>(3,4)=7`, then `add(1.5,2.5)=4.0` prints as `4`. Output `74`.
8. `0 0` — `zero()` uses default `T=double` → `0`; `zero<int>()` → `0`. Prints `0 0`.
9. `5` — `std::string::size()` returns 5.
10. `val ptr ` — `f(x)` picks `T` by value, `f(&x)` picks the `T*` overload (more specialized).

**Debugging:**
1. The template's *definition* is in `sq.cpp`; no TU instantiating `sq<int>` is visible to `main.cpp`, and `sq.cpp` never instantiated it either. Link-time. Fix: put the template in the header, or add `template int sq<int>(int);` (explicit instantiation) in `sq.cpp`.
2. `C::value_type` is a **dependent type**; needs `typename`. Fix: `typename C::value_type v;`. Phase-1 parse.
3. `init` presumably lives in the dependent base `Base<T>`; unqualified lookup fails in Phase 1. Fix: `this->init()` or `Base<T>::init()`.
4. `1` is `int`, `2u` is `unsigned` → conflicting `T`. Fixes: `max<unsigned>(1,2u)` (or `<int>`), or cast `1u`, or use `template<class A,class B>`.
5. C++14 has no CTAD: write `Box<int> b(5);`. C++17 alternative: `Box b(5);` works via CTAD (add a deduction guide if needed).
6. Two identical function template definitions = ODR redefinition. Keep one.
7. Two explicit instantiation **definitions** of `V<int>` = duplicate; keep one (use `extern template` in the other TU).
8. `>>` parsed as right-shift pre-C++11. Fix: add a space `> >`, or compile with `-std=c++11` or later.
9. Body `return b ? 1 : 2;` yields `int`; converting `int` to `std::string` return type is ill-formed. Only fails when instantiated with `T=std::string`. Fix: don't instantiate with `std::string`, or make the body generic.
10. A **non-template** exact match is preferred over a function template when both are equally good. If the template still wins, it means it's a *better* match; force the non-template by calling `f(0)` where the non-template is exact, or use `static_cast`, or supply explicit template args to steer. (Empty template arg list `f<>(0)` forces the template; a plain call prefers the non-template on ties.)

**Coding (reference solutions):**

1.
```cpp
#include <iostream>
#include <string>
template<class T> T minimum(T a, T b){ return a < b ? a : b; }
int main(){
    std::cout << minimum(3, 7) << ' '
              << minimum(std::string("pear"), std::string("apple")) << '\n';
}
// g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp && ./a.out  -> "3 apple"
```
2.
```cpp
#include <iostream>
template<class A, class B> struct Pair {
    A first; B second;
    Pair<B,A> swapped() const { return Pair<B,A>{second, first}; }
};
int main(){ Pair<int,char> p{1,'z'}; auto q = p.swapped();
            std::cout << q.first << q.second << '\n'; }  // "z1"
```
3.
```cpp
template<int N> constexpr bool is_even_v = (N % 2 == 0);
static_assert(is_even_v<4> && !is_even_v<3>);
int main(){}
```
4.
```cpp
#include <cstddef>
#include <iostream>
template<class T, std::size_t N>
constexpr std::size_t array_len(const T(&)[N]) { return N; }
int main(){ int a[5]{}; std::cout << array_len(a) << '\n'; }  // 5
```
5.
```cpp
#include <vector>
#include <iostream>
template<class T> class Stack {
    std::vector<T> d_;
public:
    void push(const T& x){ d_.push_back(x); }
    void pop(){ d_.pop_back(); }
    const T& top() const { return d_.back(); }
    bool empty() const { return d_.empty(); }
};
int main(){ Stack<int> s; s.push(1); s.push(2);
            std::cout << s.top(); s.pop(); std::cout << s.top() << '\n'; } // "21"
```
6.
```cpp
#include <vector>
#include <iostream>
template<class It> auto range_sum(It first, It last){
    typename std::iterator_traits<It>::value_type acc{};
    for (; first != last; ++first) acc += *first;
    return acc;
}
int main(){ std::vector<double> v{1.5,2.5,3.0};
            std::cout << range_sum(v.begin(), v.end()) << '\n'; } // 7
```
7.
```cpp
#include <vector>
#include <iostream>
template<class T> using Matrix = std::vector<std::vector<T>>;
template<class T> void print(const Matrix<T>& m){
    for (const auto& row : m){ for (auto x : row) std::cout << x << ' '; std::cout << '\n'; }
}
int main(){ Matrix<int> m{{1,2},{3,4}}; print(m); }
```
8.
```cpp
#include <functional>
#include <vector>
#include <algorithm>
template<class T, class Cmp = std::less<T>>
class Sorter {
    Cmp cmp_{};
public:
    void sort(std::vector<T>& v){ std::sort(v.begin(), v.end(), cmp_); }
};
int main(){ std::vector<int> v{3,1,2}; Sorter<int> s; s.sort(v); }
```
9.
```cpp
#include <iostream>
#include <vector>
template<class T> void print_all(const T& c){
    for (const auto& x : c) std::cout << x << ' ';
    std::cout << '\n';
}
int main(){ print_all(std::vector<int>{1,2,3}); }
```
10. Files:
```cpp
// stack.hpp
#pragma once
#include <vector>
template<class T> class Stack {
    std::vector<T> d_;
public:
    void push(const T& x){ d_.push_back(x); }
    T top() const { return d_.back(); }
};
extern template class Stack<int>;
```
```cpp
// stack.cpp
#include "stack.hpp"
template class Stack<int>;   // instantiated once here
```
```cpp
// main.cpp
#include "stack.hpp"
#include <iostream>
int main(){ Stack<int> s; s.push(9); std::cout << s.top() << '\n'; }
```
```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp stack.cpp -o app && ./app  # 9
```

**Advanced (reference sketches):**

1. Thin template:
```cpp
#include <cstddef>
#include <iostream>
class VectorBase {              // non-template: shared code
protected:
    void** data_ = nullptr; std::size_t size_ = 0, cap_ = 0;
    void grow();                // defined once, not per type
public:
    std::size_t size() const { return size_; }
};
template<class T>
class Vector : private VectorBase {  // thin wrapper adds only type-safe API
public:
    using VectorBase::size;
    void push_back(T* p){ /* delegate to base storage of void* */ (void)p; }
};
int main(){ Vector<int> vi; Vector<long> vl; std::cout << vi.size() << vl.size(); }
```
Discussion: the byte-moving/growth logic is compiled once in `VectorBase`; only the tiny typed wrappers are per-`T`, so 40 types share one core → far less bloat. (`std::vector` uses a related idea for some parts.)

2.
```cpp
#include <iostream>
template<class F, class X>
X apply_n(F f, int n, X x){ for (int i=0;i<n;++i) x = f(x); return x; }
int main(){ std::cout << apply_n([](int v){return v*2;}, 3, 1) << '\n'; } // 8
```
3.
```cpp
#include <cstddef>
#include <iostream>
template<class T, std::size_t N>
class StaticVector {
    T data_[N]{}; std::size_t sz_ = 0;
public:
    void push_back(const T& x){ if (sz_ < N) data_[sz_++] = x; }
    std::size_t size() const { return sz_; }
    T& operator[](std::size_t i){ return data_[i]; }
};
int main(){ StaticVector<int,4> v; v.push_back(10); v.push_back(20);
            std::cout << v.size() << ' ' << v[1] << '\n'; } // "2 20"
```
4.
```cpp
#include <iostream>
template<class T, class Tag> struct TaggedValue {
    T value;
    explicit TaggedValue(T v): value(v) {}
};
using Meters = TaggedValue<double, struct MetersTag>;
using Feet   = TaggedValue<double, struct FeetTag>;
double f(Meters m){ return m.value; }
int main(){ Meters m{3.0}; std::cout << f(m) << '\n';
            // f(Feet{3.0});  // ERROR: distinct type — phantom Tag prevents mixing
}
```
The `Tag` type participates in the type identity, so `Meters` and `Feet` are unrelated types even though both wrap `double` — the compiler rejects passing feet where meters are expected. Zero runtime cost.

5.
```cpp
// stack.hpp: template + extern template class Stack<int>; extern template class Stack<std::string>;
// stack.cpp: template class Stack<int>; template class Stack<std::string>;
// build lib:  g++ -std=c++20 -c stack.cpp -o stack.o && ar rcs libstk.a stack.o
// program:    g++ -std=c++20 main.cpp -L. -lstk -o app
// verify:     nm -C app | grep 'Stack<int>'   -> defined once, from the library
```

---

## 18. Memory Tricks

- **"Template = cookie cutter; instantiation = the cookie."** Cutter isn't food; the cookie is.
- **"No use, no code."** Uninstantiated templates and uncalled members emit nothing.
- **"Header, not source."** Templates go in headers because the recipe must be visible where it's stamped.
- **"Two phases: Definition-checks-the-obvious, Instantiation-checks-the-T-parts."** (D before I.)
- **"`typename` for a type, `template` for a template."** Disambiguators name what the dependent thing is.
- **"`this->` un-hides the base."** Add `this->` to reach a dependent base member.
- **"Deduce doesn't convert."** Deduction matches; it won't insert conversions to agree on `T`.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A template is a *parameterized recipe* the compiler uses to **generate** concrete functions and classes on demand — an act called **instantiation**. Nothing is generated until a specialization is *used*, and even then only the *used* members of a class template are instantiated. Deduction figures out template arguments from call arguments, using the same rules as `auto`, and it matches rather than converts. Templates are checked in **two phases**: non-dependent parts at definition, dependent parts (those using `T`) at instantiation — which is why you sometimes need `this->`, `Base<T>::`, `typename`, and `.template`. Because instantiation needs the full definition, templates live in **headers**, and their symbols are weak/COMDAT so the linker merges duplicates. Each distinct set of arguments yields distinct code (**monomorphization**), giving zero-overhead abstraction at the cost of binary size and compile time — controllable with thin templates and `extern template`. C++17 added CTAD and `auto` NTTPs; C++20 broadened NTTPs further.

**Pointer-based recap:**
- → **Template** = recipe; **instantiation** = generate code for concrete args.
- → **Lazy**: no use → no code; uncalled members not instantiated.
- → **Deduction** mirrors `auto`; `T`/`T&`/`const T&`/`T&&`; matches, never converts; conflicts are errors.
- → **NTTP**: compile-time values as parameters (`<class T, size_t N>`); `auto` NTTP (C++17), floats/structural (C++20).
- → **Two-phase lookup**: non-dependent @definition, dependent @instantiation → `this->`, `typename`, `.template`.
- → **Definitions in headers** (or `extern template` + explicit instantiation); symbols are weak/COMDAT (ODR-exempt).
- → **Monomorphization**: one copy per type → zero runtime overhead, potential bloat → thin templates / `extern template`.
- → **CTAD** (C++17): deduce class args from constructor args; **deduction guides** help.
- → **Vocabulary**: instantiation (generation) vs specialization (specific version, implicit or explicit).

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────── TEMPLATE FUNDAMENTALS CHEAT SHEET ──────────────────────┐
│ DECLARE:  template<typename T> ret name(params);                               │
│ CLASS:    template<typename T, size_t N> class C { ... };                      │
│ VAR:      template<typename T> constexpr T v = ...;   (C++14)                  │
│ ALIAS:    template<typename T> using A = X<T>;        (C++11)                  │
│                                                                                │
│ DEDUCTION (like auto):                                                         │
│   T        -> copy, strips const/&, array->ptr                                 │
│   T&       -> lvalue, keeps const, array stays array                           │
│   const T& -> binds anything, T has no const                                   │
│   T&&      -> forwarding ref (Ch35): lvalue->T=U&, rvalue->T=U                 │
│   NOTE: deduction MATCHES; it does NOT insert conversions.                     │
│                                                                                │
│ TWO-PHASE:  non-dependent @definition | dependent(T) @instantiation            │
│   fixes:  this->m()  |  Base<T>::m()  |  typename T::type  |  x.template g<0>() │
│                                                                                │
│ WHERE:  templates live in HEADERS (defn visible at instantiation)              │
│   ODR-exempt (weak/COMDAT); linker merges duplicate instantiations             │
│                                                                                │
│ INSTANTIATION:  implicit (on use) | explicit `template class C<int>;`          │
│   build speedup: `extern template class C<int>;` (don't instantiate here)      │
│                                                                                │
│ CTAD (C++17):  std::pair p{1,2.0};  + deduction guides                         │
│ NTTP:  <auto N> (C++17); floats & structural types (C++20)                     │
│                                                                                │
│ COST:  runtime = zero-overhead; binary/compile = per-type copy (bloat)         │
│ vs Java(erasure,boxing) / Rust(monomorph like C++) / C(none)                   │
│ BUILD:  g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file               │
└────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Template* = recipe; *instantiation* = compiler generates code per concrete type.
- Templates go in **headers** because the full definition is needed at instantiation.
- *Two-phase lookup*: dependent names resolved at instantiation → `this->`/`typename` needed.
- Deduction **matches, never converts**; conflicting deductions = error.
- Each distinct `<args>` = distinct code (**monomorphization**), zero runtime overhead.
- `extern template` cuts build time by instantiating once.

---

*End of Chapter 30. Next: [Chapter 31 — Template Specialization & Variadic Templates](ch31-specialization-variadics.md).*
