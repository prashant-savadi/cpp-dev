# Chapter 32 — SFINAE, `enable_if` & Type Traits

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Hard | **Expected interview time:** 20–30 min | **Importance:** 8/10
>
> **Section:** S7 Templates | **Week:** 5 | **Prerequisites:** Ch 30 (Template Fundamentals), Ch 31 (Specialization & Variadics). Overload resolution (Ch 04).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The problem: constraining templates
   - 4.2 What SFINAE *is*
   - 4.3 The "immediate context" rule (soft vs hard errors)
   - 4.4 Type traits: the vocabulary of compile-time introspection
   - 4.5 `std::enable_if` and how it gates overloads
   - 4.6 Where to put `enable_if` (4 placements)
   - 4.7 The detection idiom (`std::void_t`)
   - 4.8 `if constexpr` — the modern replacement for much SFINAE
   - 4.9 `decltype`, `declval`, and expression SFINAE
   - 4.10 SFINAE vs concepts (bridge to Ch 33)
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

- Explain **SFINAE** ("Substitution Failure Is Not An Error") in one sentence and demonstrate it.
- Distinguish a **soft** substitution failure (candidate silently removed) from a **hard** error (compilation fails).
- Read and write **type traits** from `<type_traits>` (`is_integral`, `remove_reference`, `enable_if`, `is_same`, `decay`, …) and their `_v`/`_t` helpers.
- Use **`std::enable_if`** to enable/disable function overloads and class specializations based on type properties.
- Apply the **detection idiom** with `std::void_t` to test "does type `T` have member `X`?"
- Use **`if constexpr`** (C++17) to replace many SFINAE overloads with a single readable function.
- Use **`decltype`**, **`std::declval`**, and **expression SFINAE** to probe validity of expressions.
- Explain **why concepts (Ch 33) supersede most SFINAE** while still reading legacy SFINAE code fluently.

---

## 2. Prerequisites

- **Ch 30 & 31:** template instantiation, overload resolution among templates, specialization, and variadics. SFINAE operates *during template argument substitution*, so you must understand when substitution happens.
- **Ch 04 — Overload resolution:** SFINAE works by *adding/removing candidates* from the overload set.
- **`decltype`/`auto`** (Ch 02): used pervasively here.
- Concepts (Ch 33) are the modern successor; this chapter is the foundation that makes concepts make sense.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Templates are *too* accepting. `template<class T> void f(T)` will try to compile for **any** `T`. But often you want a function to apply *only* to certain types:

- `to_number(x)` should work for integers *and* floats, but with different code (integer parse vs float parse).
- A serialize function should accept only types that *have* a `.serialize()` method.
- You want *two* overloads: one for "container-like" types, one for scalars, and the compiler to pick correctly.

You need a way to say: **"consider this template only if the type satisfies some property; otherwise, pretend it doesn't exist."** That mechanism, historically, is **SFINAE** combined with **type traits**.

### What SFINAE means, in plain English

When the compiler tries to use a function template, it **substitutes** your concrete type into the template's signature. If that substitution produces something **invalid** *in the signature* (e.g., `typename T::value_type` when `T` has no `value_type`), the compiler does **not** immediately error. Instead it quietly **discards that candidate** and keeps looking at other overloads. Only if *no* candidate survives does it finally error.

> **SFINAE = "Substitution Failure Is Not An Error."** A failed substitution removes a candidate from the menu; it doesn't crash the kitchen.

### Analogy: a job application filter

Imagine a hiring system with several specialists, each with a *requirement line* in their job posting:

- Specialist A: *"requires a driver's license."*
- Specialist B: *"requires a pilot's license."*

You submit your résumé (your type `T`). The system checks each posting's requirement. If you lack a pilot's license, Specialist B's posting is **silently skipped** — you're not rejected from the whole company, just filtered out of that one role. If you *do* have a driver's license, Specialist A stays in the running. SFINAE is exactly this filtering: each overload has a *requirement* (encoded via `enable_if`/`decltype`), and failing it removes that overload from consideration **without** aborting the whole compilation.

Type traits are the **checkboxes** on the application: "is integral? ✓/✗", "has member `size()`? ✓/✗", "is copyable? ✓/✗".

---

## 4. Complete Explanation (Theory)

### 4.1 The problem: constraining templates

A raw template accepts everything, then fails *deep inside* if the type is wrong — producing a wall of errors far from the call site. We want to **constrain** at the boundary: accept only suitable types, and when multiple templates could apply, steer the compiler to the right one. The tools:

1. **Type traits** — compile-time questions about types (`is_integral<T>`, `has_member<T>`).
2. **SFINAE** — a rule that lets a *failed* trait check *remove* an overload rather than error.
3. **`enable_if`** — the classic gadget that turns a boolean trait into "enable/disable this overload."
4. Modern replacements: **`if constexpr`** (one function, compile-time branch) and **concepts** (Ch 33).

### 4.2 What SFINAE *is*

During **template argument deduction/substitution**, the compiler plugs the deduced types into the template's declaration (return type, parameter types, template parameter defaults). If this substitution yields an **ill-formed type or expression** *in the immediate context* of the signature, that specialization is **removed from the overload set** — silently. This is SFINAE.

```cpp
// Two overloads distinguished by SFINAE:
template <class T>
auto size_of(const T& c) -> decltype(c.size()) {   // enabled only if c.size() is valid
    return c.size();
}

std::size_t size_of(...) { return 0; }              // fallback (C-style ellipsis, lowest priority)
```

For a `std::vector`, `c.size()` is valid → first overload stays and wins. For an `int`, `c.size()` is invalid → first overload is *removed by SFINAE*, and the fallback is used. No error either way.

### 4.3 The "immediate context" rule (soft vs hard errors)

SFINAE only saves you when the failure occurs in the **immediate context** of the substitution — roughly, *in the signature*, not deep in the function body or in some unrelated instantiation.

- **Soft (SFINAE-friendly) failure:** `typename T::value_type` in the return type, `decltype(expr)` in the signature, `enable_if` in a template parameter. → candidate removed.
- **Hard error:** something ill-formed *inside the body*, or a failure triggered by instantiating *another* template as a side effect. → compilation fails, SFINAE cannot rescue it.

```cpp
template <class T>
void f(T) {
    typename T::value_type x;   // if T has no value_type, THIS is a HARD error (body, not signature)
    (void)x;
}
```

Rule of thumb: **put the constraint in the signature** (return type / parameter / template parameter), not the body, if you want SFINAE to filter rather than fail.

### 4.4 Type traits: the vocabulary of compile-time introspection

`<type_traits>` provides ~100 compile-time "questions" and "transformations." Two families:

**Predicate traits** (answer true/false) — expose `::value` (a `bool`), and a C++17 `_v` shortcut:

| Trait | True when… |
|-------|------------|
| `std::is_integral<T>` | `T` is `int`, `char`, `bool`, `long`, … |
| `std::is_floating_point<T>` | `float`/`double`/`long double` |
| `std::is_pointer<T>` | `T` is a pointer |
| `std::is_same<A,B>` | `A` and `B` are the same type |
| `std::is_base_of<B,D>` | `B` is a base class of `D` |
| `std::is_convertible<A,B>` | `A` converts to `B` |
| `std::is_arithmetic<T>` | integral or floating |
| `std::is_class<T>` | `T` is a class/struct |
| `std::is_default_constructible<T>` | `T{}` is valid |

Usage: `std::is_integral<T>::value` or the shortcut `std::is_integral_v<T>`.

**Transformation traits** (produce a type) — expose `::type`, and a C++14 `_t` shortcut:

| Trait | Produces |
|-------|----------|
| `std::remove_reference<T>` | `T` with `&`/`&&` stripped |
| `std::remove_const<T>` | `T` without top-level `const` |
| `std::remove_cv<T>` | strips `const` and `volatile` |
| `std::decay<T>` | what `T` becomes when passed by value (strips ref/cv, arrays→ptr) |
| `std::add_pointer<T>` | `T*` |
| `std::conditional<b,X,Y>` | `X` if `b` else `Y` |
| `std::common_type<Ts...>` | the common type of several |
| `std::underlying_type<E>` | the integer type of an enum |

Usage: `std::remove_reference<T>::type` or `std::remove_reference_t<T>`.

You can build your own traits with partial specialization (Ch 31): that's exactly how `remove_pointer` etc. are implemented.

### 4.5 `std::enable_if` and how it gates overloads

`std::enable_if<Condition, Type>` is defined roughly as:

```cpp
template <bool B, class T = void> struct enable_if {};              // primary: NO ::type
template <class T>                struct enable_if<true, T> { using type = T; };  // spec: HAS ::type
```

The trick: `enable_if<true, T>::type` is `T`; `enable_if<false, T>::type` **does not exist**. If you *name* `enable_if<false,...>::type` in a signature, that is a **substitution failure** → the overload is SFINAE'd away. The C++14 helper `std::enable_if_t<B, T>` = `typename std::enable_if<B, T>::type`.

```cpp
template <class T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
void process(T x) { /* integer path */ }

template <class T, std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
void process(T x) { /* float path */ }
```

For `process(5)`: integral true → first enabled, float false → second removed. Clean dispatch.

### 4.6 Where to put `enable_if` (4 placements)

There are four canonical spots; each has trade-offs:

1. **Return type:**
```cpp
template <class T>
std::enable_if_t<std::is_integral_v<T>, T> f(T x) { return x; }
```
Con: can't use on constructors (no return type).

2. **Non-type template parameter (preferred for functions):**
```cpp
template <class T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
void f(T x) {}
```
Pro: works on constructors; doesn't clutter the return/parameter types.

3. **Function parameter (default argument):**
```cpp
template <class T>
void f(T x, std::enable_if_t<std::is_integral_v<T>, int> = 0) {}
```
Con: pollutes the parameter list / can conflict with real overloads.

4. **Class template partial specialization** (enable/disable specializations):
```cpp
template <class T, class Enable = void> struct Widget;               // primary
template <class T> struct Widget<T, std::enable_if_t<std::is_integral_v<T>>> { /* int-like */ };
```

**Gotcha:** two overloads that differ *only* by `enable_if` in the **return type** or the *default value* of a template parameter can be treated as re-declarations of the *same* signature. The idiomatic fix is to give them distinct anonymous NTTPs (placement #2) so they are distinct signatures.

### 4.7 The detection idiom (`std::void_t`)

To ask "does type `T` have a member `X`?" use `std::void_t` (C++17): it maps any well-formed type list to `void`, and is ill-formed (SFINAE) if any type is invalid.

```cpp
#include <type_traits>

template <class, class = void>
struct has_size : std::false_type {};                       // primary: default false

template <class T>
struct has_size<T, std::void_t<decltype(std::declval<T>().size())>>
    : std::true_type {};                                    // matches iff T has .size()
```

- `std::declval<T>()` produces a "fake" `T` value in an unevaluated context (you can't actually call it; it's only for `decltype`).
- If `T().size()` is valid, `decltype(...)` is a valid type, `void_t<...>` is `void`, and the specialization (matching `<T, void>`) is chosen → `true_type`.
- If invalid, the specialization is SFINAE'd away → the primary (`false_type`) is used.

`std::true_type`/`std::false_type` are `std::integral_constant<bool, true/false>`; they carry a `::value`.

### 4.8 `if constexpr` — the modern replacement for much SFINAE

C++17's **`if constexpr`** evaluates a compile-time condition and *discards* the untaken branch — the discarded branch is **not instantiated**, so it may contain code that would be invalid for the current type. This collapses many SFINAE overload sets into one readable function:

```cpp
template <class T>
std::string stringify(const T& x) {
    if constexpr (std::is_integral_v<T>)
        return "int:" + std::to_string(x);
    else if constexpr (std::is_floating_point_v<T>)
        return "float:" + std::to_string(x);
    else
        return "other";
}
```

No `enable_if`, no overload juggling — one function, compile-time branching. Prefer `if constexpr` when you're choosing *behavior inside one function*; use SFINAE/concepts when you're *selecting among overloads* or *constraining the interface*.

### 4.9 `decltype`, `declval`, and expression SFINAE

**Expression SFINAE** puts an *expression's validity* into the signature via `decltype`:

```cpp
template <class T>
auto increment(T& x) -> decltype(++x, void()) {   // enabled iff ++x compiles
    ++x;
}
```

`decltype(++x, void())` uses the comma operator: it checks `++x` is valid (SFINAE point) and yields `void`. `std::declval<T>()` is essential when `T` has no accessible default constructor but you still want to name an expression involving a `T` value in an unevaluated context.

### 4.10 SFINAE vs concepts (bridge to Ch 33)

SFINAE works but is **verbose, cryptic, and produces terrible error messages**. C++20 **concepts** provide the same "constrain a template" capability with:

- Readable syntax (`requires`, named concepts).
- Clear error messages ("constraint not satisfied" instead of a 200-line dump).
- Better overload ordering (more-constrained wins).

Concepts largely **replace** `enable_if`/detection idioms in new code. But billions of lines of existing code use SFINAE, and understanding it is expected in interviews. Rule: **read SFINAE, write concepts** (once C++20 is available). Ch 33 covers concepts fully.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 SFINAE filtering the overload set

```text
   call: process(5)      candidates (function templates):
                         ┌────────────────────────────────────────────┐
   substitute T=int ───► │ (A) enable_if<is_integral<int>>  → true     │  KEPT ✓
                         │ (B) enable_if<is_floating<int>>  → FALSE    │  removed (SFINAE) ✗
                         └────────────────────────────────────────────┘
                              │ overload resolution on survivors
                              ▼
                         call (A)  — no error, (B) silently gone
```

### 5.2 Soft vs hard failure

```text
   SIGNATURE (immediate context)          BODY (not immediate context)
   ┌─────────────────────────────┐        ┌─────────────────────────────┐
   │ auto f(T c)                 │        │ void f(T c){                │
   │   -> decltype(c.size());    │        │   typename T::value_type v; │
   │  invalid → CANDIDATE        │        │  invalid → HARD ERROR       │
   │  REMOVED (SFINAE) ✓         │        │  compilation FAILS ✗        │
   └─────────────────────────────┘        └─────────────────────────────┘
```

### 5.3 `enable_if` mechanism

```text
   enable_if<true , T>::type  ==  T          (specialization has ::type)
   enable_if<false, T>::type  ==  (missing)  (primary has NO ::type)
                                    │
                    naming ::type when false → substitution failure → SFINAE
```

### 5.4 Detection idiom flow

```text
   has_size<T>:
     primary <T, void>            = false_type        (fallback)
     spec    <T, void_t<decltype(declval<T>().size())>> = true_type
                          │
             T has .size()?  yes → void_t is void → spec matches → TRUE
                             no  → decltype invalid → spec SFINAE'd → FALSE
```

### 5.5 `if constexpr` discards the untaken branch

```text
   stringify<int>:
     if constexpr(is_integral)   → KEPT & instantiated
     else if constexpr(is_float) → DISCARDED (not instantiated, may be invalid for int)
     else                        → DISCARDED
```

---

## 6. Syntax Reference

```cpp
#include <type_traits>
#include <utility>   // std::declval

// ---- Predicate traits ----
std::is_integral<T>::value;   std::is_integral_v<T>;      // bool
std::is_same<A,B>::value;     std::is_same_v<A,B>;

// ---- Transformation traits ----
typename std::remove_reference<T>::type;  std::remove_reference_t<T>;
std::decay_t<T>;   std::conditional_t<B, X, Y>;   std::common_type_t<Ts...>;

// ---- enable_if (4 placements) ----
template <class T> std::enable_if_t<COND, T> f1(T);                     // return type
template <class T, std::enable_if_t<COND, int> = 0> void f2(T);         // NTTP (preferred)
template <class T> void f3(T, std::enable_if_t<COND, int> = 0);         // param
template <class T, class = void> struct S;                             // class primary
template <class T> struct S<T, std::enable_if_t<COND>> {};             // gated spec

// ---- Detection idiom ----
template <class, class = void> struct has_foo : std::false_type {};
template <class T> struct has_foo<T, std::void_t<decltype(std::declval<T>().foo())>>
    : std::true_type {};

// ---- Expression SFINAE ----
template <class T> auto g(T& x) -> decltype(++x, void()) { ++x; }

// ---- if constexpr (C++17) ----
template <class T> void h(T x) {
    if constexpr (std::is_pointer_v<T>) { /* pointer path */ }
    else                                { /* value path   */ }
}

// ---- declval (unevaluated fake value) ----
using R = decltype(std::declval<T>() + std::declval<U>());
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `enable_if` to split integer vs floating overloads

```cpp
// ex1_enableif.cpp
#include <iostream>
#include <type_traits>

template <class T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
const char* kind(T) { return "integral"; }

template <class T, std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
const char* kind(T) { return "floating"; }

int main() {
    std::cout << kind(42) << '\n';     // integral
    std::cout << kind(3.14) << '\n';   // floating
    std::cout << kind('a') << '\n';    // char is integral
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_enableif.cpp -o ex1 && ./ex1
```

Expected output:

```text
integral
floating
integral
```

### Example 2 — Detection idiom: does `T` have `.size()`?

```cpp
// ex2_detect.cpp
#include <iostream>
#include <type_traits>
#include <utility>
#include <vector>
#include <string>

template <class, class = void>
struct has_size : std::false_type {};

template <class T>
struct has_size<T, std::void_t<decltype(std::declval<T>().size())>>
    : std::true_type {};

template <class T> constexpr bool has_size_v = has_size<T>::value;

int main() {
    std::cout << std::boolalpha;
    std::cout << has_size_v<std::vector<int>> << '\n';  // true
    std::cout << has_size_v<std::string>      << '\n';  // true
    std::cout << has_size_v<int>              << '\n';  // false
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_detect.cpp -o ex2 && ./ex2
```

Expected output:

```text
true
true
false
```

### Example 3 — `if constexpr` collapses SFINAE into one function

```cpp
// ex3_ifconstexpr.cpp
#include <iostream>
#include <string>
#include <type_traits>

template <class T>
std::string describe(const T& x) {
    if constexpr (std::is_integral_v<T>)
        return "integral: " + std::to_string(x);
    else if constexpr (std::is_floating_point_v<T>)
        return "float: " + std::to_string(x);
    else if constexpr (std::is_pointer_v<T>)
        return "pointer";
    else
        return "other";
}

int main() {
    std::cout << describe(7) << '\n';
    std::cout << describe(2.5) << '\n';
    int y = 0;
    std::cout << describe(&y) << '\n';
    std::cout << describe(std::string{"hi"}) << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_ifconstexpr.cpp -o ex3 && ./ex3
```

Expected output:

```text
integral: 7
float: 2.500000
pointer
other
```

### Example 4 — Transformation traits: `remove_reference`, `decay`

```cpp
// ex4_transform.cpp
#include <iostream>
#include <type_traits>

int main() {
    std::cout << std::boolalpha;
    std::cout << std::is_same_v<std::remove_reference_t<int&>, int> << '\n';  // true
    std::cout << std::is_same_v<std::remove_const_t<const int>, int> << '\n'; // true
    std::cout << std::is_same_v<std::decay_t<const int&>, int> << '\n';       // true
    std::cout << std::is_same_v<std::decay_t<int[5]>, int*> << '\n';          // true (array decays)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_transform.cpp -o ex4 && ./ex4
```

Expected output:

```text
true
true
true
true
```

### Example 5 — Expression SFINAE fallback

```cpp
// ex5_exprsfinae.cpp
#include <iostream>
#include <type_traits>
#include <utility>
#include <vector>

// Overload 1: enabled only if c.size() is valid
template <class C>
auto get_size(const C& c) -> decltype(c.size()) {
    return c.size();
}

// Overload 2: fallback (ellipsis = lowest priority in overload resolution)
std::size_t get_size(...) {
    return 0;
}

int main() {
    std::vector<int> v{1, 2, 3, 4};
    std::cout << get_size(v) << '\n';   // 4 (overload 1)
    std::cout << get_size(42) << '\n';  // 0 (overload 2 fallback)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex5_exprsfinae.cpp -o ex5 && ./ex5
```

Expected output:

```text
4
0
```

### Example 6 — Enabling a class specialization with `enable_if`

```cpp
// ex6_classenable.cpp
#include <iostream>
#include <type_traits>

template <class T, class Enable = void>
struct Category { static const char* name() { return "generic"; } };

template <class T>
struct Category<T, std::enable_if_t<std::is_integral_v<T>>> {
    static const char* name() { return "integer-like"; }
};

int main() {
    std::cout << Category<double>::name() << '\n';  // generic
    std::cout << Category<int>::name() << '\n';     // integer-like
    std::cout << Category<long>::name() << '\n';    // integer-like
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex6_classenable.cpp -o ex6 && ./ex6
```

Expected output:

```text
generic
integer-like
integer-like
```

---

## 8. Step-by-Step Walkthrough

Trace `kind(42)` from Example 1.

**Step 1 — Name lookup.** `kind` names two function templates. Both are candidates.

**Step 2 — Deduce `T`.** For both, argument `42` is `int` → `T = int`.

**Step 3 — Substitute into candidate A** (`enable_if_t<is_integral_v<T>, int> = 0`):
- `is_integral_v<int>` = `true`.
- `enable_if_t<true, int>` = `int`. So the hidden template parameter is `int = 0` — a valid signature.
- **Candidate A survives.**

**Step 4 — Substitute into candidate B** (`enable_if_t<is_floating_point_v<T>, int> = 0`):
- `is_floating_point_v<int>` = `false`.
- `enable_if_t<false, int>` → the primary `enable_if<false,int>` has **no `::type`**.
- Naming `::type` is a **substitution failure** *in the immediate context* (the template parameter list) → **SFINAE removes candidate B**. No error.

**Step 5 — Overload resolution among survivors.** Only A remains → selected. `kind(42)` returns `"integral"`.

**Step 6 — `kind(3.14)`.** Symmetric: A is removed (float not integral), B survives → `"floating"`.

**Key insight for interviews:** the compiler tried *both*, and the *failure* of B's substitution did not error — it just pruned B. That pruning is the entire point of SFINAE. Contrast with `if constexpr` (Example 3), where there is *one* function and the branch is chosen *inside* it — no overload set, no candidate pruning.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | C++11/14 | Modern (C++17/20) |
|--------|-------------------|----------|-------------------|
| Constraining templates | Hand-rolled SFINAE tricks | `std::enable_if`, `<type_traits>` | **Concepts** (C++20); `if constexpr` (C++17) |
| Trait usage | `Trait<T>::value` / `::type` | same | `_v`/`_t` shortcuts: `is_integral_v`, `remove_cv_t` |
| "Has member?" test | Custom `sizeof` SFINAE hacks | Custom detection | `std::void_t` detection idiom (C++17) |
| Choosing behavior in one function | Overload sets / tag dispatch | Overloads | **`if constexpr`** (one function) |
| Error messages | Cryptic, huge | Cryptic, huge | Concepts give readable messages |
| `declval` | roll your own | `std::declval` (C++11) | same |

Legacy note: pre-C++11 you'd see the "`sizeof` two-overload" SFINAE trick returning `char` vs `char[2]` to detect features. `void_t` (C++17) and concepts (C++20) made these obsolete, but you'll meet them in old Boost-era code.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Constrain generics | SFINAE / concepts | N/A | `<T extends Comparable>` bounds | `trait` bounds (`where T: Ord`) | Duck typing (runtime) |
| Compile-time type introspection | `<type_traits>`, `decltype` | N/A | Reflection (runtime) | `std::any`, traits, some `const` eval | `type()`, `hasattr` (runtime) |
| "Has method X?" | detection idiom / concept `requires` | N/A | interface/reflection | trait bound | `hasattr(obj,'x')` runtime |
| Overload pruning | SFINAE removes candidates | N/A | Overload by signature | Trait-based dispatch | N/A (dynamic) |
| Error quality | poor (SFINAE) / good (concepts) | N/A | good | very good | runtime exceptions |

**Big picture:** SFINAE is C++'s (historically awkward) way to do what Rust does elegantly with **trait bounds** and Java with **bounded type parameters** — *statically* restrict which types a generic accepts. C++20 concepts finally bring that ergonomics to C++. Python simply tries at runtime and throws if a method is missing.

---

## 11. Compiler Behavior & Memory Implications

- **SFINAE is purely compile-time.** It affects *which* overload is selected; the emitted code is just the chosen function. **Zero runtime cost.**
- **Traits are empty types / constants.** `std::true_type` is an empty struct; `is_integral_v<T>` is a `constexpr bool` — they vanish at runtime.
- **`declval` is never called** — it exists only in unevaluated (`decltype`, `sizeof`, `noexcept`) contexts. Calling it in evaluated code is a link/compile error by design.
- **`if constexpr` prunes code generation:** the discarded branch is *not instantiated*, so it emits no code and needn't even be valid for the current type — a real reduction in generated code and a way to avoid instantiating heavy templates.
- **Compile-time cost:** heavy SFINAE (deep `enable_if`, big detection sets) slows compilation and inflates error output. Concepts and `if constexpr` reduce both.
- **Diagnostics:** SFINAE failures are *silent*; the eventual error (if all candidates removed) is "no matching function," often far from the real cause. This is the #1 practical pain of SFINAE.

---

## 12. Performance Considerations

- **Runtime: nothing to see.** All of SFINAE/traits/`if constexpr` is resolved before code generation; the program runs the selected code at full speed.
- **Better code selection = better runtime.** Traits let you pick the *optimal* algorithm per type (e.g., `memcpy` for trivially-copyable types via `std::is_trivially_copyable_v<T>`), which *is* a real performance lever.
- **Compile-time is the cost center.** `enable_if`-heavy overload sets force the compiler to substitute into many candidates. Prefer:
  - `if constexpr` for behavior selection (one instantiation, no overload set).
  - Concepts (Ch 33) for constraints (faster subsumption checks, better caching in modern compilers).
- **`std::is_trivially_copyable_v`, `std::is_nothrow_move_constructible_v`** etc. are the traits libraries use to *specialize hot paths* — e.g., `std::vector` uses trait checks to choose `memmove` vs element-wise move.
- **Measure** with `-ftime-report`; watch for combinatorial blowups when many overloads each carry `enable_if`.

---

## 13. Common Mistakes

- **Putting the constraint in the body, not the signature** → *hard* error instead of SFINAE pruning. *Fix:* move the failing expression into the return type/`decltype`/template parameter.
- **Two `enable_if` overloads with the same signature** (both gate via return type only) → "redefinition"/"cannot overload." *Fix:* use distinct anonymous NTTPs (`std::enable_if_t<C, int> = 0`).
- **Forgetting `typename`** before `enable_if<...>::type` (pre-`_t`) → parse error. *Fix:* use `enable_if_t`.
- **Non-mutually-exclusive conditions** → ambiguity when two overloads are both enabled. *Fix:* make conditions disjoint or add priority (tag dispatch / more constrained concept).
- **Calling `std::declval<T>()` in evaluated context** → error (it has no definition). *Fix:* only use inside `decltype`/`noexcept`/`sizeof`.
- **Expecting `if constexpr` to work like a runtime `if`** for overload selection — it selects a *branch in one function*, not among overloads; the condition must be a compile-time `bool`.
- **Trait misuse:** `std::is_integral<T>` (the type) vs `std::is_integral_v<T>` (the value). Using the type where a `bool` is needed. *Fix:* append `_v`.
- **Assuming SFINAE checks the body** — it only checks the *immediate context* of substitution.
- **Over-engineering with SFINAE** when a `static_assert` (for a hard requirement) or a **concept** (for overload selection) would be clearer.
- **`decltype((x))` vs `decltype(x)`** subtlety (extra parens yield a reference type) biting expression-SFINAE results.

---

## 14. Best Practices & Coding Standards

- **Prefer concepts (C++20)** for constraining templates; they're clearer and give better errors (Core Guidelines **T.10**, **T.48**). Use SFINAE only when targeting older standards or reading legacy code.
- **Prefer `if constexpr`** when choosing behavior *inside one function*; reserve overload-based SFINAE for genuinely distinct interfaces.
- **Use the `_v`/`_t` helpers** (`is_integral_v`, `remove_cv_t`) for readability.
- **Put constraints in the signature** so they SFINAE cleanly; keep bodies unconstrained.
- **Prefer the NTTP placement** of `enable_if` (`std::enable_if_t<C, int> = 0`) — works for constructors and avoids return/param pollution.
- **Add a `static_assert` with a message** for *hard* requirements you never want to SFINAE away ("this type must be trivially copyable").
- **Keep conditions mutually exclusive** to avoid ambiguity.
- **Use standard traits** rather than rolling your own when one exists.
- **Encapsulate detection** in a named trait (`has_size_v<T>`) rather than repeating `void_t` incantations.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"What does SFINAE stand for and mean?"* — "Substitution Failure Is Not An Error"; failed substitution *removes a candidate*, not the compile.
- *"Write an overload enabled only for integral types."* — `enable_if` + `is_integral_v`.
- *"How do you detect if a type has a `.begin()` method?"* — detection idiom with `void_t`/`declval`.
- *"Soft vs hard error — where must the failure occur?"* — the immediate context (signature).
- *"How does `if constexpr` differ from SFINAE?"* — one function, branch discarded, vs overload pruning.
- *"How do concepts improve on SFINAE?"* — readability, error messages, subsumption ordering.

**Real industry usage:**

- The **STL itself** uses traits everywhere: `std::vector` picks `memcpy`-style moves for trivially copyable types; `std::sort` and iterator algorithms dispatch on iterator category traits.
- **`std::enable_if`** appears throughout Boost, older Abseil, and any pre-C++20 generic library to constrain overloads.
- **Detection idioms** power "if the type supports X, use X; else fall back" logic in serialization, logging, and adapter layers.
- **`if constexpr`** is now the default for per-type behavior in modern libraries (fmt, ranges implementations).
- **Trait-driven optimization** (trivially copyable, nothrow move) is a core performance technique in high-performance containers and HFT code.

---

## 16. FAQs

**Q: What exactly is SFINAE?**
A: A rule: if substituting template arguments into a candidate's *signature* produces an ill-formed type/expression in the immediate context, that candidate is silently removed from overload resolution instead of causing a compile error.

**Q: Where must the failure be for SFINAE to apply?**
A: In the **immediate context** of substitution — the return type, parameter types, or template parameter list. Failures inside the function **body** are hard errors.

**Q: `enable_if` — how does it disable an overload?**
A: `enable_if<false, T>` has **no** member `type`. Naming `enable_if_t<false, T>` in a signature is a substitution failure → the overload is dropped. `enable_if<true, T>::type` is just `T`, so the overload stays.

**Q: What's `std::void_t` for?**
A: It maps any list of *valid* types to `void`; if any is invalid, it's a substitution failure. It's the engine of the detection idiom ("does `T` have member X?").

**Q: Why `std::declval`?**
A: To obtain a value of type `T` in an *unevaluated* context (inside `decltype`) without needing `T` to be constructible. It's never actually called.

**Q: Should I still learn SFINAE if I have C++20 concepts?**
A: Yes — for reading the enormous body of existing code and for interviews. Write new constraints with concepts; read old ones as SFINAE.

**Q: When do I use `if constexpr` vs `enable_if`?**
A: `if constexpr` for choosing *behavior within one function*; `enable_if`/concepts for *selecting among overloads* or *restricting the interface* callers see.

**Q: Why are SFINAE error messages so bad?**
A: When all candidates are pruned, the compiler only reports "no matching function," having silently discarded the ones that failed — so the *reason* is hidden. Concepts fix this by reporting which constraint failed.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Try first.

### 17.1 Multiple Choice (20)

1. SFINAE stands for:
   A) Static Function Is Not An Error B) Substitution Failure Is Not An Error C) Standard Feature In Native Environments D) Simple Function Argument Naming
2. A substitution failure in a candidate's signature causes:
   A) A compile error B) The candidate to be removed from overload resolution C) A runtime error D) A warning
3. `std::enable_if<false, T>::type` is:
   A) `T` B) `void` C) Nonexistent (substitution failure) D) `false`
4. Failures that SFINAE can rescue must occur in:
   A) The function body B) The immediate context (signature) C) Any translation unit D) The linker
5. `std::is_integral_v<T>` is:
   A) A type B) A `constexpr bool` C) A macro D) A function
6. `std::remove_reference_t<int&>` is:
   A) `int&` B) `int` C) `int&&` D) `void`
7. The detection idiom uses:
   A) `std::move` B) `std::void_t` + `declval` C) macros D) `dynamic_cast`
8. `std::declval<T>()`:
   A) Constructs a T at runtime B) Yields a T value only in unevaluated contexts C) Is a trait D) Allocates memory
9. `if constexpr` discards:
   A) All branches B) The untaken branch (not instantiated) C) Nothing D) The whole function
10. Which chooses among **overloads**?
    A) `if constexpr` B) `enable_if`/SFINAE/concepts C) `switch` D) `decltype`
11. `std::decay_t<int[5]>` is:
    A) `int[5]` B) `int*` C) `int&` D) `int**`
12. Two overloads gated only via return-type `enable_if`:
    A) Always fine B) May be treated as the same signature → error C) Faster D) Preferred
13. `std::void_t<...>` maps valid type lists to:
    A) `int` B) `void` C) `bool` D) The first type
14. Concepts improve SFINAE mainly by:
    A) Faster runtime B) Better error messages & readability C) Smaller binaries D) Threading
15. Which trait tests same-type?
    A) `is_same` B) `is_base_of` C) `is_convertible` D) `common_type`
16. `enable_if` preferred placement for a constructor is:
    A) Return type B) Anonymous NTTP `= 0` C) `#ifdef` D) Body
17. `std::true_type::value` is:
    A) `1` (int) B) `true` (bool) C) A type D) undefined
18. Calling `declval` in evaluated code:
    A) Works B) Is an error by design C) Returns nullptr D) Is UB at runtime
19. `if constexpr (std::is_pointer_v<T>)` requires the condition be:
    A) Runtime bool B) Compile-time constant bool C) A type D) A trait class
20. The main downside of SFINAE is:
    A) Runtime cost B) Cryptic errors & verbosity C) It's non-standard D) Memory use

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <type_traits>
int main(){ std::cout<<std::boolalpha<<std::is_integral_v<char><<std::is_integral_v<double>; }
```
2.
```cpp
#include <iostream>
#include <type_traits>
int main(){ std::cout<<std::is_same_v<std::remove_const_t<const int>,int>; }
```
3.
```cpp
#include <iostream>
#include <type_traits>
template<class T,std::enable_if_t<std::is_integral_v<T>,int> =0> int f(T){return 1;}
template<class T,std::enable_if_t<!std::is_integral_v<T>,int> =0> int f(T){return 2;}
int main(){ std::cout<<f(3)<<f(3.0); }
```
4.
```cpp
#include <iostream>
#include <type_traits>
template<class T> void g(T){
  if constexpr(std::is_floating_point_v<T>) std::cout<<"f"; else std::cout<<"o";
}
int main(){ g(1); g(1.0); g("x"); }
```
5.
```cpp
#include <iostream>
#include <type_traits>
#include <utility>
#include <vector>
template<class,class=void> struct HB:std::false_type{};
template<class T> struct HB<T,std::void_t<decltype(std::declval<T>().begin())>>:std::true_type{};
int main(){ std::cout<<std::boolalpha<<HB<std::vector<int>>::value<<HB<int>::value; }
```
6.
```cpp
#include <iostream>
#include <type_traits>
int main(){ std::cout<<std::is_same_v<std::decay_t<const int&>,int>; }
```
7.
```cpp
#include <iostream>
#include <type_traits>
template<class T> auto sz(const T&c)->decltype(c.size()){return c.size();}
std::size_t sz(...){return 99;}
int main(){ std::cout<<sz(5); }
```
8.
```cpp
#include <iostream>
#include <type_traits>
int main(){ std::cout<<std::is_pointer_v<int*><<std::is_pointer_v<int>; }
```
9.
```cpp
#include <iostream>
#include <type_traits>
template<class T> std::string d(T){
  if constexpr(std::is_integral_v<T>) return "I"; else return "O";
}
int main(){ std::cout<<d(1)<<d(2.0)<<d('c'); }
```
10.
```cpp
#include <iostream>
#include <type_traits>
int main(){ std::cout<<std::boolalpha
  <<std::is_convertible_v<int,double><<' '<<std::is_convertible_v<int*,double*>; }
```

### 17.3 Debugging (10)

1. `template<class T> void f(T){ typename T::value_type v; }` fails hard for `f(3)`. Why, and how to make it SFINAE instead?
2. Two overloads gated only by `enable_if` in the **return type** → "cannot be overloaded." Fix?
3. `std::enable_if<cond, T>::type` gives "need typename". Fix?
4. `declval<T>()` used inside a normal `return` statement → error. Why?
5. `if constexpr(runtime_flag)` where `runtime_flag` is a `bool` variable → error. Why, fix?
6. Detection trait always reports false even though the member exists — the check used `decltype(T::member)` for a *non-static* member. Fix?
7. `is_integral<T>` used directly as a `bool` in `enable_if<is_integral<T>>` → error. Fix?
8. Two `enable_if` conditions overlap (`is_arithmetic` and `is_integral`) → ambiguous call. Fix?
9. `decltype((x))` in expression SFINAE unexpectedly yields a reference and breaks a comparison. Explain.
10. A concept-free codebase wants "has `to_string()` member" detection but wrote the trait's specialization *before* the primary → error. Fix?

### 17.4 Coding (10)

1. Write `is_bool_v<T>` using `std::is_same`.
2. Write two `enable_if` overloads of `half(x)`: integer → integer division by 2; float → `x/2.0`.
3. Write a detection trait `has_push_back<T>` for containers with `push_back`.
4. Rewrite exercise 2 as a **single** function using `if constexpr`.
5. Write a trait `remove_all_pointers<T>` that strips every level of pointer (`int***`→`int`) using recursion + partial specialization.
6. Write `print_if_printable(x)` that prints `x` if `operator<<` is valid, else prints `"<unprintable>"` (expression SFINAE or `if constexpr` + detection).
7. Write `enable_if`-gated `serialize(T)` enabled only if `T` has a `.serialize()` method (use detection trait as the condition).
8. Write a trait `is_container_v<T>` = has both `begin()` and `end()`.
9. Write `to_underlying(e)` for enums using `std::underlying_type_t` and `static_cast`.
10. Write `safe_divide(a,b)` that uses `if constexpr` to only guard against divide-by-zero for integral types (float division by zero is defined as inf).

### 17.5 Advanced Coding (5)

1. Implement a generic `Detected`/`is_detected` mini-framework (à la Library Fundamentals TS) using `void_t`, and use it to detect `.reserve(size_t)`.
2. Implement tag dispatch: an algorithm that uses `std::random_access_iterator_tag` vs `std::forward_iterator_tag` to pick O(1) vs O(n) `advance`.
3. Implement `optional_call(obj)`: if `obj.log()` exists call it, else no-op — using `if constexpr` + detection, with zero runtime overhead when absent.
4. Implement `common_type`-like `PromotedSum<Ts...>` returning the type of summing all args, using `decltype` + `declval` folds.
5. Implement a SFINAE-based `has_operator_plus<A,B>` and then re-express the same constraint as a C++20 `requires`-expression (preview Ch 33); compare error messages conceptually.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Write `serialize<T>` that uses `T::serialize()` if present, else byte-copies trivially-copyable types, else static_asserts. Explain the dispatch." *Expected: detection idiom + `if constexpr` + trait + `static_assert`.*
2. **(Bloomberg-style)** "Our `enable_if` overload set produces 300-line errors. How do you improve DX pre-C++20 and post-C++20?" *Expected: `static_assert` messages / tag dispatch; concepts in C++20.*
3. **(Meta-style)** "Explain soft vs hard SFINAE failure with an example that bit you." *Expected: constraint in body = hard; move to signature.*
4. **(Systems-style)** "How does `std::vector` decide to `memcpy` vs move elements?" *Expected: `is_trivially_copyable`/trait dispatch.*
5. **(NVIDIA-style)** "Detect at compile time whether a type supports a GPU-friendly `contiguous_data()` API and branch." *Expected: detection idiom + `if constexpr`.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑C, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑A, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `truefalse` — `char` integral, `double` not.
2. `1` (`true`) — `remove_const_t<const int>` is `int`. (`std::is_same_v` prints as `1` without `boolalpha`.)
3. `12` — `f(3)` integral →1, `f(3.0)` non-integral →2.
4. `off` — `g(1)`→`o`, `g(1.0)`→`f`, `g("x")`→`o`. Order printed: `o f o` = `ofo`. Correction: prints `o`,`f`,`o` → `ofo`.
5. `truefalse` — vector has `begin()`, int doesn't.
6. `1` (`true`) — `decay_t<const int&>` is `int`.
7. `99` — `sz(5)`: `5.size()` invalid → first removed → ellipsis returns 99.
8. `10` — `is_pointer_v<int*>`=1, `<int>`=0.
9. `IOI` — `d(1)`→I, `d(2.0)`→O, `d('c')`→I (char is integral).
10. `true true` — int→double convertible; `int*`→`double*` **not** convertible, so this is `false`… correction: `is_convertible_v<int*,double*>` is `false`. Output: `true false`.

**Debugging:**
1. `typename T::value_type v;` is in the **body** → hard error. Move the check to the signature, e.g., a return type `-> typename T::value_type` or use `enable_if`/detection so `f(3)` is simply not a candidate.
2. Return-type-only `enable_if` overloads share a signature. Fix: use anonymous NTTPs `std::enable_if_t<C,int> = 0`.
3. `enable_if<...>::type` is a dependent type; write `typename std::enable_if<...>::type` or use `std::enable_if_t<...>`.
4. `declval` has no definition; it's only usable in unevaluated contexts (`decltype`). Using it in a `return` odr-uses it → error.
5. `if constexpr` needs a compile-time constant. A runtime `bool` isn't `constexpr`. Fix: make it `constexpr`/template parameter, or use a normal `if`.
6. `decltype(T::member)` names a *static* access; for a non-static member use `decltype(std::declval<T>().member)`.
7. `enable_if` wants a `bool`; `is_integral<T>` is a *type*. Use `is_integral_v<T>` (or `::value`).
8. Overlapping conditions enable both overloads → ambiguity. Make them mutually exclusive (e.g., `is_integral` vs `is_floating_point`, not `is_arithmetic` vs `is_integral`).
9. Extra parentheses make `decltype((x))` deduce a *reference* to `x`'s type (lvalue → `T&`), differing from `decltype(x)` (`T`). This changes SFINAE/return types.
10. The `void_t` specialization must appear *after* the primary trait template. Reorder.

**Coding (reference solutions):**

1.
```cpp
#include <type_traits>
template<class T> constexpr bool is_bool_v = std::is_same_v<std::remove_cv_t<T>, bool>;
static_assert(is_bool_v<bool> && !is_bool_v<int>);
int main(){}
```
2.
```cpp
#include <iostream>
#include <type_traits>
template<class T, std::enable_if_t<std::is_integral_v<T>,int> =0>
T half(T x){ return x/2; }
template<class T, std::enable_if_t<std::is_floating_point_v<T>,int> =0>
T half(T x){ return x/2.0; }
int main(){ std::cout<<half(7)<<' '<<half(7.0)<<'\n'; } // 3 3.5
```
3.
```cpp
#include <type_traits>
#include <utility>
#include <vector>
template<class,class=void> struct has_push_back:std::false_type{};
template<class T> struct has_push_back<T,
    std::void_t<decltype(std::declval<T&>().push_back(std::declval<typename T::value_type>()))>>
    :std::true_type{};
static_assert(has_push_back<std::vector<int>>::value);
int main(){}
```
4.
```cpp
#include <iostream>
#include <type_traits>
template<class T> T half(T x){
    if constexpr(std::is_integral_v<T>) return x/2;
    else return x/2.0;
}
int main(){ std::cout<<half(7)<<' '<<half(7.0)<<'\n'; }
```
5.
```cpp
#include <type_traits>
template<class T> struct remove_all_pointers { using type = T; };
template<class T> struct remove_all_pointers<T*> { using type = typename remove_all_pointers<T>::type; };
template<class T> using remove_all_pointers_t = typename remove_all_pointers<T>::type;
static_assert(std::is_same_v<remove_all_pointers_t<int***>, int>);
int main(){}
```
6.
```cpp
#include <iostream>
#include <type_traits>
#include <utility>
template<class,class=void> struct printable:std::false_type{};
template<class T> struct printable<T,
    std::void_t<decltype(std::declval<std::ostream&>()<<std::declval<T>())>>:std::true_type{};
template<class T> void print_if(const T& x){
    if constexpr(printable<T>::value) std::cout<<x<<'\n';
    else std::cout<<"<unprintable>\n";
}
struct NoPrint{};
int main(){ print_if(42); print_if(NoPrint{}); }
```
7.
```cpp
#include <iostream>
#include <type_traits>
#include <utility>
template<class,class=void> struct has_serialize:std::false_type{};
template<class T> struct has_serialize<T,
    std::void_t<decltype(std::declval<T>().serialize())>>:std::true_type{};
template<class T, std::enable_if_t<has_serialize<T>::value,int> =0>
void serialize(const T& t){ t.serialize(); }
struct Doc{ void serialize() const { std::cout<<"doc\n"; } };
int main(){ serialize(Doc{}); }
```
8.
```cpp
#include <type_traits>
#include <utility>
#include <vector>
template<class,class=void> struct is_container:std::false_type{};
template<class T> struct is_container<T, std::void_t<
    decltype(std::declval<T>().begin()), decltype(std::declval<T>().end())>>:std::true_type{};
template<class T> constexpr bool is_container_v = is_container<T>::value;
static_assert(is_container_v<std::vector<int>> && !is_container_v<int>);
int main(){}
```
9.
```cpp
#include <type_traits>
#include <iostream>
enum class Color:int{ Red=1, Green=2 };
template<class E> constexpr auto to_underlying(E e){ return static_cast<std::underlying_type_t<E>>(e); }
int main(){ std::cout<<to_underlying(Color::Green)<<'\n'; } // 2
```
10.
```cpp
#include <iostream>
#include <type_traits>
#include <optional>
template<class T> std::optional<T> safe_divide(T a, T b){
    if constexpr(std::is_integral_v<T>){ if(b==0) return std::nullopt; return a/b; }
    else return a/b;  // float: inf/nan is defined
}
int main(){ auto r=safe_divide(6,0); std::cout<<(r? "ok":"none")<<'\n'; } // none
```

**Advanced (reference sketches):**

1.
```cpp
#include <type_traits>
#include <utility>
#include <vector>
template<class, template<class...> class Op, class... Args>
struct detector : std::false_type {};
template<template<class...> class Op, class... Args>
struct detector<std::void_t<Op<Args...>>, Op, Args...> : std::true_type {};
template<template<class...> class Op, class... Args>
constexpr bool is_detected_v = detector<void, Op, Args...>::value;

template<class T> using reserve_t = decltype(std::declval<T&>().reserve(std::size_t{}));
static_assert(is_detected_v<reserve_t, std::vector<int>>);
int main(){}
```
2.
```cpp
#include <iterator>
#include <iostream>
template<class It> void adv(It& it, int n, std::random_access_iterator_tag){ it += n; }
template<class It> void adv(It& it, int n, std::forward_iterator_tag){ while(n--) ++it; }
template<class It> void advance_(It& it, int n){
    adv(it, n, typename std::iterator_traits<It>::iterator_category{});
}
#include <vector>
#include <list>
int main(){
    std::vector<int> v{1,2,3,4}; auto vi=v.begin(); advance_(vi,2); std::cout<<*vi<<'\n'; // 3
    std::list<int> l{1,2,3,4}; auto li=l.begin(); advance_(li,2); std::cout<<*li<<'\n';   // 3
}
```
3.
```cpp
#include <type_traits>
#include <utility>
#include <iostream>
template<class,class=void> struct has_log:std::false_type{};
template<class T> struct has_log<T,std::void_t<decltype(std::declval<T>().log())>>:std::true_type{};
template<class T> void optional_call(T& obj){
    if constexpr(has_log<T>::value) obj.log();   // else discarded, zero overhead
}
struct A{ void log(){ std::cout<<"log\n"; } };
struct B{};
int main(){ A a; B b; optional_call(a); optional_call(b); }
```
4.
```cpp
#include <utility>
#include <type_traits>
template<class... Ts>
using PromotedSum = decltype((std::declval<Ts>() + ...));   // fold (Ch 34)
static_assert(std::is_same_v<PromotedSum<int,double>, double>);
int main(){}
```
5. SFINAE version:
```cpp
#include <type_traits>
#include <utility>
template<class,class,class=void> struct has_plus:std::false_type{};
template<class A,class B> struct has_plus<A,B,
    std::void_t<decltype(std::declval<A>()+std::declval<B>())>>:std::true_type{};
```
C++20 concept version (preview):
```cpp
template<class A, class B>
concept HasPlus = requires(A a, B b){ a + b; };
```
Discussion: the concept version is one line, self-documenting, and on failure the compiler says "constraint `HasPlus` not satisfied," versus the SFINAE version's "no matching function" wall.

---

## 18. Memory Tricks

- **SFINAE = "Silent Filter, Not An Error."** A failed candidate is *filtered out*, not fatal.
- **"Signature soft, body hard."** Failures in the signature SFINAE; failures in the body are hard errors.
- **`enable_if<true>` has a `type`; `enable_if<false>` doesn't.** That missing `::type` is the whole trick.
- **`void_t` = "if all valid → void."** The detection idiom's engine.
- **`declval` = "pretend I have one" (never really call it).**
- **`if constexpr` = "compile only the branch I take."**
- **"`_v` for value, `_t` for type."** Trait helper suffixes.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** **SFINAE** ("Substitution Failure Is Not An Error") is the rule that lets a *failed template argument substitution in a candidate's signature* silently **remove** that candidate from overload resolution instead of erroring — enabling type-based overload selection. The failure must be in the **immediate context** (return type, parameters, template parameter list); failures in the **body** are hard errors. **Type traits** (`<type_traits>`) are the compile-time vocabulary — *predicate* traits (`is_integral_v`) and *transformation* traits (`remove_reference_t`, `decay_t`) — you feed into constraints. **`std::enable_if`** is the classic gate: `enable_if<false,T>::type` doesn't exist, so naming it prunes an overload; place it as an anonymous NTTP for functions/constructors. The **detection idiom** (`std::void_t` + `std::declval`) answers "does `T` have member X?". **`if constexpr`** (C++17) replaces many SFINAE overload sets with a single function whose untaken branch is discarded (not instantiated). All of this is compile-time with **zero runtime cost**; its downsides are compile time and famously cryptic errors — which **C++20 concepts (Ch 33)** fix. Rule of thumb: *read SFINAE, write concepts.*

**Pointer-based recap:**
- → **SFINAE** = failed substitution *in the signature* removes a candidate (no error).
- → **Immediate context** matters: signature = soft (SFINAE), body = hard error.
- → **Traits**: predicate (`is_integral_v`, `is_same_v`) + transformation (`remove_reference_t`, `decay_t`); `_v`/`_t` helpers.
- → **`enable_if`**: `<true,T>::type = T`; `<false,T>::type` missing → prunes overload; prefer NTTP placement `= 0`.
- → **Detection idiom**: `void_t<decltype(declval<T>().member())>` → `true_type`/`false_type`.
- → **`declval`**: fake value for unevaluated contexts (never called).
- → **`if constexpr`**: one function; untaken branch not instantiated; for behavior selection.
- → **Zero runtime cost**; cost is compile time + cryptic "no matching function" errors.
- → **Concepts (Ch 33)** supersede SFINAE: readable, better errors, subsumption ordering.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── SFINAE / TRAITS CHEAT SHEET ────────────────────┐
│ SFINAE: substitution failure in SIGNATURE → candidate removed (soft) │
│         failure in BODY → HARD error                                 │
│                                                                       │
│ TRAITS (<type_traits>):                                              │
│   predicate: is_integral_v<T>, is_same_v<A,B>, is_pointer_v<T>,      │
│              is_convertible_v<A,B>, is_trivially_copyable_v<T>        │
│   transform: remove_reference_t<T>, remove_cv_t<T>, decay_t<T>,      │
│              conditional_t<b,X,Y>, common_type_t<Ts...>              │
│   (_v = value/bool, _t = type)                                       │
│                                                                       │
│ enable_if:  enable_if<true,T>::type = T ; <false,...> has NO ::type   │
│   placements:                                                         │
│     ret:   enable_if_t<C,T> f(T);                                    │
│     NTTP:  template<class T, enable_if_t<C,int> =0> void f(T);  ←pref │
│     param: void f(T, enable_if_t<C,int> =0);                        │
│     class: template<class T,class=void> struct S; +gated spec        │
│                                                                       │
│ DETECTION IDIOM:                                                     │
│   template<class,class=void> struct has_X: false_type{};            │
│   template<class T> struct has_X<T,                                 │
│     void_t<decltype(declval<T>().X())>>: true_type{};               │
│                                                                       │
│ if constexpr (C++17): one fn, untaken branch NOT instantiated        │
│   if constexpr(is_integral_v<T>) ... else ...                       │
│                                                                       │
│ declval<T>(): fake T in unevaluated context (decltype) — never call  │
│ RULE: read SFINAE, WRITE CONCEPTS (Ch 33)                            │
│ COST: runtime 0; compile-time + ugly errors                          │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp -o f            │
└───────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *SFINAE* = failed substitution in the signature drops the candidate (not an error).
- Constraint in **signature** = SFINAE; in **body** = hard error.
- `enable_if<false>` has **no `::type`** → that's how it disables an overload.
- **Detection idiom** = `void_t` + `declval` to test member existence.
- **`if constexpr`** discards the untaken branch (not instantiated).
- **Concepts (C++20)** replace SFINAE with readable constraints and better errors.

---

*End of Chapter 32. Next: [Chapter 33 — Concepts & Constraints (C++20)](ch33-concepts.md).*
