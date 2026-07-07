# Chapter 31 — Template Specialization & Variadic Templates

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–30 min | **Importance:** 8/10
>
> **Section:** S7 Templates | **Week:** 5 | **Prerequisites:** Ch 30 (Template Fundamentals & Instantiation). Comfort with function/class templates, deduction, and instantiation.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Why specialization exists
   - 4.2 Full (explicit) specialization
   - 4.3 Partial specialization (class templates only)
   - 4.4 Function templates: no partial specialization — overload instead
   - 4.5 The primary template & how the compiler picks
   - 4.6 Variadic templates & parameter packs
   - 4.7 Pack expansion patterns
   - 4.8 `sizeof...`, recursion, and the base case
   - 4.9 Perfect-forwarding a pack (preview of Ch 35)
   - 4.10 Common variadic idioms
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

- Explain **why** specialization exists — to give *specific* types custom behavior while keeping one generic interface.
- Write a **full (explicit) specialization** of a class or function template.
- Write a **partial specialization** of a class template (`T*`, `T[]`, `Foo<T>`), and explain why function templates **cannot** be partially specialized (and what to do instead).
- Describe how the compiler **chooses** among the primary template and its specializations (most-specialized-wins).
- Write **variadic templates** with parameter packs (`typename... Ts`, `Ts... args`).
- Use **pack expansion** (`args...`, `f(args)...`, `(... op args)` fold — see Ch 34) and `sizeof...`.
- Implement classic variadic idioms: type-safe `print`, `make_unique`-style forwarding factory, tuple-like storage.
- Diagnose specialization/variadic errors and their (verbose) messages.

---

## 2. Prerequisites

- **Ch 30 — Template Fundamentals:** instantiation, deduction, two-phase lookup, headers. This chapter builds directly on it.
- Familiarity with **overload resolution** (Ch 04) — function-template "specialization" is really overloading.
- You have used `std::vector`, `std::pair`, `std::tuple`, `printf`-style variadic functions.
- **Move semantics / forwarding references** are previewed here but fully covered in **Ch 35**; we use `std::forward` and explain it briefly.

---

## 3. Intuition & Real-World Analogy

### The problem specialization solves

A generic template gives *one* behavior for *all* types. But sometimes a specific type deserves **special handling**:

- A generic `Printer<T>` prints with `<<`. But `Printer<bool>` should print `true`/`false`, not `1`/`0`.
- A generic `Storage<T>` allocates `sizeof(T)` bytes. But `Storage<void>` should store *nothing*.
- `std::vector<bool>` famously packs bits instead of storing full `bool`s — that's a *specialization* of `vector` for `bool`.

**Specialization** lets you say: "Use the general recipe for everything, *except* for these specific types, where here is a custom recipe." The generic version is the **primary template**; the custom versions are **specializations**.

### The problem variadics solve

Some functions take *any number* of arguments of *any types*: `printf("%d %s", 42, "hi")`, `std::make_tuple(1, 'a', 3.14)`, `emplace_back(args...)`. Before C++11 this meant either C-style `...` varargs (no type safety, undefined behavior if misused) or writing 10 overloads (`f(a)`, `f(a,b)`, `f(a,b,c)`, ...). **Variadic templates** let you write **one** template that accepts any number of typed arguments, fully type-checked.

### Analogies

- **Specialization = a recipe book with exceptions.** "Bake all cakes 30 min at 180°C. *Exception:* cheesecake — bake in a water bath for 60 min." The general rule (primary template) plus targeted overrides (specializations).
- **Variadic template = a conveyor belt of any length.** You describe how to process *one* item and how to hand the rest down the line; the belt handles 0, 1, or 100 items with the same code.

---

## 4. Complete Explanation (Theory)

### 4.1 Why specialization exists

A template says "for all `T`, do X." Specialization says "…but for this particular `T` (or family of `T`s), do Y instead." The key properties:

- The **interface stays uniform** — callers write `Printer<X>` regardless.
- The **implementation can differ** entirely per specialization (different members, different storage, different algorithm).
- The compiler picks the **most specialized** matching version automatically.

There are two kinds:

- **Full / explicit specialization:** fix *all* template parameters to concrete arguments (`template<> class Foo<int> { ... };`).
- **Partial specialization:** fix *some* parameters or constrain their *shape* (`template<class T> class Foo<T*> { ... };`). **Class templates only.**

### 4.2 Full (explicit) specialization

You provide a completely separate definition for specific arguments. Syntax uses an empty `template<>`:

```cpp
template <typename T>          // primary template
struct TypeName { static const char* get() { return "unknown"; } };

template <>                    // full specialization for int
struct TypeName<int> { static const char* get() { return "int"; } };

template <>                    // full specialization for double
struct TypeName<double> { static const char* get() { return "double"; } };
```

Now `TypeName<int>::get()` returns `"int"`, `TypeName<char>::get()` returns `"unknown"` (falls back to primary).

Function templates can be **fully** specialized too, but it is *rarely the right tool* (see 4.4):

```cpp
template <typename T> void describe(T)      { /* generic */ }
template <>           void describe<int>(int){ /* int-specific */ }  // legal but usually prefer overloading
```

**Important:** a full specialization is **not itself a template** — `template<> struct Foo<int>` defines a concrete class. It must appear *after* the primary template is declared and *before* the first use that would instantiate it.

### 4.3 Partial specialization (class templates only)

Partial specialization keeps *some* genericity while constraining the *pattern* of the arguments. Classic uses:

```cpp
template <typename T>                 // primary
struct IsPointer { static constexpr bool value = false; };

template <typename T>                 // partial spec: any pointer
struct IsPointer<T*> { static constexpr bool value = true; };
```

You can partially specialize on structure (`T*`, `T&`, `T[]`, `T[N]`, `Foo<T>`, `std::pair<T,U>`), or fix some of several parameters:

```cpp
template <typename A, typename B> struct Pair2 { /* general */ };
template <typename A>             struct Pair2<A, int> { /* B fixed to int */ };
template <typename A>             struct Pair2<A, A>   { /* both equal */ };
```

The `template <...>` list now holds the *still-free* parameters; the `<...>` after the name gives the *pattern*.

### 4.4 Function templates: no partial specialization — overload instead

**You cannot partially specialize a function template.** This is a top interview trap. Instead you **overload**:

```cpp
template <typename T> void handle(T)   { /* general */ }        // (1) primary
template <typename T> void handle(T*)  { /* pointers */ }       // (2) OVERLOAD, not a specialization
```

`(2)` is a *separate function template* that participates in overload resolution; for a pointer argument it is *more specialized* and wins. This achieves what partial specialization would — via overloading, which for functions is both legal and clearer.

Why the restriction? Function templates already have **overload resolution**, a richer mechanism; allowing partial specialization too would create ambiguous, hard-to-reason-about interactions. So the language says: classes → specialize; functions → overload.

If you truly need to specialize function *behavior* on a fixed type, either add a non-template overload or delegate to a specialized *class* template (the "tag dispatch to a class" idiom).

### 4.5 The primary template & how the compiler picks

Given a use like `Foo<int*>`, the compiler:

1. Collects the **primary template** and all **specializations** that could match.
2. For **full specializations**, an exact argument match wins outright.
3. For **partial specializations**, it runs **partial ordering** — "which pattern is *more specialized*?" `Foo<T*>` is more specialized than `Foo<T>` because every `Foo<T*>` is a `Foo<T>` but not vice versa. The most specialized viable one is chosen.
4. If two partial specializations are equally specialized and both match → **ambiguity error**.
5. If none match → the **primary template** is used.

```text
   most specialized  ─────────────────────────────►  least specialized
   Foo<int*>  >  Foo<T*>  >  Foo<T>
   (full)        (partial)   (primary)
```

### 4.6 Variadic templates & parameter packs

A **parameter pack** is a template parameter that accepts *zero or more* arguments. Introduced with `...`:

```cpp
template <typename... Ts>          // Ts is a TEMPLATE type parameter pack
void f(Ts... args);                // args is a FUNCTION parameter pack
```

- `typename... Ts` — a pack of *types* (`Ts` = "the list of types").
- `Ts... args` — a pack of *function parameters*, one per type in `Ts`.
- Call `f(1, 'a', 3.14)` → `Ts = {int, char, double}`, `args = {1, 'a', 3.14}`.

You **cannot index** a pack directly (`args[0]` is invalid). You process packs via **expansion**, **recursion**, or **fold expressions** (Ch 34).

### 4.7 Pack expansion patterns

**Expansion** means "repeat a pattern once per element, comma-separated." The `...` goes *after* the pattern:

```cpp
f(args...);           // f(a0, a1, a2)
g(h(args)...);        // g(h(a0), h(a1), h(a2))    — pattern is h(args)
Tuple<Ts...> t;       // Tuple<T0, T1, T2>
foo(args..., extra);  // f(a0, a1, a2, extra)
```

The pattern to the left of `...` is repeated, substituting each pack element in turn. This is powerful: `std::forward<Ts>(args)...` forwards an entire argument list (see 4.9).

### 4.8 `sizeof...`, recursion, and the base case

`sizeof...(pack)` yields the **number of elements** (a compile-time `std::size_t`), *not* a byte size:

```cpp
template <typename... Ts>
constexpr std::size_t count(Ts...) { return sizeof...(Ts); }  // count(1,'a') == 2
```

The classic pre-C++17 way to *process* a pack is **head/tail recursion** with a base case:

```cpp
void print() { }                                   // base case: empty pack

template <typename First, typename... Rest>
void print(const First& first, const Rest&... rest) {
    std::cout << first;
    if (sizeof...(rest) > 0) std::cout << ", ";
    print(rest...);                                // recurse on the tail
}
```

Each recursive call peels one argument (`First`) off and forwards the rest; the empty overload terminates it. Since C++17, **fold expressions** (Ch 34) often replace this recursion with a one-liner.

### 4.9 Perfect-forwarding a pack (preview of Ch 35)

The single most important variadic idiom is forwarding an argument list into a constructor — the heart of `make_unique`, `emplace_back`, `make_tuple`:

```cpp
template <typename T, typename... Args>
std::unique_ptr<T> my_make_unique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

- `Args&&...` is a pack of **forwarding references** (Ch 35).
- `std::forward<Args>(args)...` expands to forward *each* argument preserving its value category (lvalue stays lvalue, rvalue stays rvalue) into `T`'s constructor.

This lets one function construct any `T` from any constructor arguments with **zero extra copies**. We fully justify `forward` in Ch 35; here, memorize the *shape*.

### 4.10 Common variadic idioms

- **Type-safe variadic print** (replaces `printf`): recursion or fold.
- **Forwarding factory** (`make_unique`, `emplace`): `Args&&... + std::forward`.
- **Compile-time counting/typelists**: `sizeof...`, packs as type lists.
- **`std::tuple`-like storage**: recursive inheritance or aggregate of pack members.
- **Applying a function to each argument**: fold over the comma operator `(f(args), ...)` (Ch 34).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Specialization selection (most-specialized-wins)

```text
   Use:  Cache<int*>
                 │
                 ▼   compiler gathers candidates
   ┌─────────────────────────────────────────────────────┐
   │  template<class T> struct Cache        (primary)     │  matches (T=int*)
   │  template<class T> struct Cache<T*>    (partial)     │  matches (T=int)  ← MORE specialized
   │  template<>        struct Cache<int*>  (full)        │  matches exactly  ← MOST specialized
   └─────────────────────────────────────────────────────┘
                 │  pick most specialized
                 ▼
        Cache<int*>  (the full specialization)
```

### 5.2 Parameter pack expansion

```text
   template<class... Ts> void f(Ts... args);
   call:  f(1, 'a', 3.14)

   Ts    = { int , char , double }
   args  = {  1  , 'a'  , 3.14   }

   expansion  g(args...)            ->  g(1, 'a', 3.14)
   expansion  g(h(args)...)         ->  g(h(1), h('a'), h(3.14))
   expansion  std::forward<Ts>(args)... -> forward<int>(1), forward<char>('a'), ...
   sizeof...(Ts)  == 3
```

### 5.3 Variadic recursion (head/tail peeling)

```text
   print(1, 2, 3)
     First=1, Rest={2,3}   -> print 1 , then call print(2,3)
        First=2, Rest={3}  -> print 2 , then call print(3)
           First=3, Rest={} -> print 3 , then call print()
              print()        -> base case, stop
```

### 5.4 Function template: overload, NOT partial specialization

```text
   template<class T> void h(T);    // (1) any
   template<class T> void h(T*);   // (2) pointers  (an OVERLOAD)
                                    // NOT: template<class T> void h<T*>(...) ← ILLEGAL
   h(x)   -> (1)     h(&x) -> (2, more specialized wins)
```

---

## 6. Syntax Reference

```cpp
// ---- Full specialization (class) ----
template <typename T> struct S { /* primary */ };
template <>           struct S<int> { /* for int */ };

// ---- Full specialization (function) — allowed, but prefer overloading ----
template <typename T> void g(T) {}
template <>           void g<int>(int) {}

// ---- Partial specialization (class only) ----
template <typename T>            struct S2 { };          // primary
template <typename T>            struct S2<T*> { };      // pointers
template <typename T, size_t N>  struct S2<T[N]> { };    // arrays
template <typename A, typename B> struct P { };          // primary
template <typename A>            struct P<A, A> { };      // both equal

// ---- Function "specialization" via OVERLOAD ----
template <typename T> void handle(T) {}
template <typename T> void handle(T*) {}                 // overload for pointers

// ---- Variadic templates ----
template <typename... Ts>            // type pack
void f(Ts... args);                  // function param pack
sizeof...(Ts);                       // number of types
sizeof...(args);                     // number of args (same count)

// ---- Pack expansion patterns ----
f(args...);                          // pass all
g(std::forward<Ts>(args)...);        // forward all
Tuple<Ts...> t;                      // type-list expansion
(void)std::initializer_list<int>{ (use(args), 0)... };  // C++11 "for-each" trick

// ---- Variadic class template ----
template <typename... Ts> struct TypeList {};
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Full specialization: type names

```cpp
// ex1_typename.cpp
#include <iostream>

template <typename T> struct TypeName { static const char* get() { return "unknown"; } };
template <> struct TypeName<int>    { static const char* get() { return "int"; } };
template <> struct TypeName<double> { static const char* get() { return "double"; } };
template <> struct TypeName<char>   { static const char* get() { return "char"; } };

template <typename T>
void show() { std::cout << TypeName<T>::get() << '\n'; }

int main() {
    show<int>();
    show<double>();
    show<char>();
    show<float>();   // no specialization → primary
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_typename.cpp -o ex1 && ./ex1
```

Expected output:

```text
int
double
char
unknown
```

### Example 2 — Partial specialization: a tiny `is_pointer`

```cpp
// ex2_ispointer.cpp
#include <iostream>

template <typename T> struct IsPointer            { static constexpr bool value = false; };
template <typename T> struct IsPointer<T*>        { static constexpr bool value = true; };

int main() {
    std::cout << std::boolalpha;
    std::cout << IsPointer<int>::value  << '\n';   // false
    std::cout << IsPointer<int*>::value << '\n';   // true
    std::cout << IsPointer<char**>::value << '\n'; // true (char** is a pointer)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_ispointer.cpp -o ex2 && ./ex2
```

Expected output:

```text
false
true
true
```

### Example 3 — Function overload instead of partial specialization

```cpp
// ex3_overload.cpp
#include <iostream>

template <typename T> void handle(T)  { std::cout << "value\n"; }
template <typename T> void handle(T*) { std::cout << "pointer\n"; }   // overload, not spec

int main() {
    int x = 5;
    handle(x);    // value
    handle(&x);   // pointer (more specialized overload)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_overload.cpp -o ex3 && ./ex3
```

Expected output:

```text
value
pointer
```

### Example 4 — Variadic `print` via recursion

```cpp
// ex4_print.cpp
#include <iostream>

void print() { std::cout << '\n'; }   // base case

template <typename First, typename... Rest>
void print(const First& first, const Rest&... rest) {
    std::cout << first;
    if (sizeof...(rest) > 0) std::cout << ", ";
    print(rest...);
}

int main() {
    print(1, 2.5, "three", 'x');
    print();          // just a newline
    print(42);
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_print.cpp -o ex4 && ./ex4
```

Expected output:

```text
1, 2.5, three, x

42
```

### Example 5 — Variadic `sum` and `sizeof...`

```cpp
// ex5_sum.cpp
#include <iostream>
#include <cstddef>

template <typename... Ts>
constexpr std::size_t how_many(Ts...) { return sizeof...(Ts); }

template <typename T>
T sum(T v) { return v; }                       // base case: one element

template <typename First, typename... Rest>
First sum(First first, Rest... rest) {         // peel one, recurse
    return first + sum(rest...);
}

int main() {
    std::cout << sum(1, 2, 3, 4, 5) << '\n';    // 15
    std::cout << how_many(1, 'a', 3.14) << '\n'; // 3
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex5_sum.cpp -o ex5 && ./ex5
```

Expected output:

```text
15
3
```

### Example 6 — Perfect-forwarding factory (`make_unique`-style)

```cpp
// ex6_factory.cpp
#include <iostream>
#include <memory>
#include <string>
#include <utility>

struct Person {
    std::string name;
    int age;
    Person(std::string n, int a) : name(std::move(n)), age(a) {
        std::cout << "Constructed " << name << " (" << age << ")\n";
    }
};

template <typename T, typename... Args>
std::unique_ptr<T> make(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

int main() {
    auto p = make<Person>(std::string{"Ada"}, 36);
    std::cout << p->name << " is " << p->age << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex6_factory.cpp -o ex6 && ./ex6
```

Expected output:

```text
Constructed Ada (36)
Ada is 36
```

### Example 7 — `std::vector<bool>` illustrates a library specialization

```cpp
// ex7_vecbool.cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<bool> vb{true, false, true};   // specialized: bit-packed
    std::vector<int>  vi{1, 0, 1};              // primary template
    std::cout << "vector<bool> element type is a PROXY, not bool&\n";
    vb[1] = true;                               // uses a proxy reference
    for (bool b : vb) std::cout << b;
    std::cout << '\n';
    for (int  x : vi) std::cout << x;
    std::cout << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex7_vecbool.cpp -o ex7 && ./ex7
```

Expected output:

```text
vector<bool> element type is a PROXY, not bool&
111
101
```

`std::vector<bool>` is a *full specialization* of `std::vector` that packs bits; its `operator[]` returns a **proxy**, not `bool&` — a famous consequence of specialization.

---

## 8. Step-by-Step Walkthrough

Trace `sum(1, 2, 3)` from Example 5.

**Step 1 — Call `sum(1, 2, 3)`.** Two `sum` candidates: the one-arg base `sum(T)` and the variadic `sum(First, Rest...)`. With 3 args only the variadic matches: `First=int (=1)`, `Rest={int,int} (={2,3})`.

**Step 2 — Body executes conceptually:** `return 1 + sum(2, 3);`. To evaluate it, the compiler must instantiate `sum(2, 3)`.

**Step 3 — Instantiate `sum(2, 3)`.** Variadic again: `First=2`, `Rest={3}`. Body: `return 2 + sum(3);`.

**Step 4 — Instantiate `sum(3)`.** Now *both* candidates are viable: base `sum(T)` with `T=int`, and variadic with `First=3, Rest={}`. **Overload resolution prefers the non-variadic `sum(T)`** (a fixed-arity function is more specialized than a variadic one for the same call). So `sum(3)` returns `3`.

**Step 5 — Unwind.** `sum(3)=3` → `sum(2,3)=2+3=5` → `sum(1,2,3)=1+5=6`. Result printed: but wait — Example 5 sums `1..5`. Same logic gives `15`.

**Step 6 — What the compiler generated.** It instantiated `sum<int,int,int,int,int>`, `sum<int,int,int,int>`, …, down to `sum<int>` — a *chain* of instantiations, one per suffix length. This is why deep recursion-based variadics can be slow to compile and why **fold expressions** (Ch 34) — which need *no* recursion — are preferred in modern code.

**Interview point:** the base case is reached because a **fixed-arity overload out-competes the variadic** at one argument, *or* because you provided an explicit empty overload (Example 4's `print()`). Forgetting the base case → "no matching function for call to `sum()`" (empty pack).

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/14/17/20) |
|--------|-------------------|--------------------------|
| Variable-arity generic functions | C varargs (`...`, `va_list`) — unsafe | **Variadic templates** — type-safe (C++11) |
| Multiple overloads for arity | `f(a)`, `f(a,b)`, `f(a,b,c)`… hand-written | One variadic template |
| Processing a pack | N/A | Recursion (C++11) → **fold expressions** (C++17) |
| Forwarding args to a constructor | Copy-heavy overloads | `Args&&... + std::forward` (C++11) |
| Class specialization | Full & partial (C++98) | Same, plus interacts with concepts (C++20) |
| Function partial specialization | Never allowed | Still never allowed → overload |
| Counting args | N/A | `sizeof...` (C++11) |
| Iterating a pack for side effects | N/A | `initializer_list` trick (C++11) → fold `(f(args),...)` (C++17) |

Legacy note: `printf` uses C varargs — no compile-time type checking, and passing the wrong type is undefined behavior. Variadic templates give the same flexibility with full type safety, which is why `std::format`/`fmt` and logging libraries use them.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Var-arg functions | Variadic templates (typed) + C `...` | `...`/`va_list` (untyped) | `T... args` (varargs → array) | Macros (`macro_rules!`) or slices | `*args`, `**kwargs` |
| Type safety of var-args | Full (templates) | None | Boxed, runtime | Full (macros expand at compile) | Runtime only |
| Type specialization | Full + partial (classes); overload (functions) | None | No true specialization | `impl` blocks per type; specialization nightly-only | Duck typing / `functools.singledispatch` |
| Compile-time pack ops | `sizeof...`, fold, recursion | N/A | N/A | Recursion in macros; const generics | N/A |
| "For each argument" | fold `(f(x),...)` | manual loop over `va_list` | for-each over the array | iterate slice | loop over `args` tuple |

**Big picture:** C++ variadic templates are *compile-time, type-checked, zero-overhead* — each instantiation is tailored. Java varargs are sugar for an `Object[]`/`T[]` array (boxing, runtime). Python `*args` is a runtime tuple. C `...` is unsafe. Rust lacks variadic generics (uses macros/tuples). C++'s combination of typed variadics + specialization is unusually powerful, powering `std::tuple`, `std::format`, and `emplace`.

---

## 11. Compiler Behavior & Memory Implications

- **Each specialization is independent code.** `TypeName<int>` and the primary `TypeName<T>` are unrelated in the binary; the specialization completely replaces the primary for that argument.
- **Recursion-based variadics create an instantiation chain.** `sum` over 5 args instantiates 5 functions (one per suffix). This inflates compile time and (before inlining) code size. `-O2` typically inlines the whole chain into a single flat computation at the call site, so *runtime* cost collapses to a straight-line add.
- **`sizeof...` is a compile-time constant** — no runtime work; it becomes a literal in the emitted code.
- **Pack expansion is not a loop.** `f(args...)` generates a *fixed* call `f(a0,a1,a2)` at compile time — there is no runtime iteration over the pack.
- **`std::vector<bool>` layout** differs entirely from `std::vector<int>` because it's specialized: bits packed into machine words, `operator[]` returns a proxy object (not a reference). This is a real gotcha: `auto& r = vb[0];` doesn't give a `bool&`.
- **Mangled names** encode the full specialization arguments; ambiguous partial specializations are diagnosed at compile time, not link time.

---

## 12. Performance Considerations

- **Runtime: zero-overhead** for both specialization and variadics — everything is resolved at compile time; expansions become direct calls, `sizeof...` becomes a constant. Optimized variadic `sum` compiles to the same instructions as a hand-written `a+b+c+d+e`.
- **Compile-time: recursion is the cost.** Deep recursive variadics (hundreds of args, or recursion for metaprogramming) can be *quadratic* in instantiations. **Fold expressions (Ch 34)** avoid recursion → far faster compiles. Prefer them.
- **Binary size:** each distinct arity/type combination instantiates separate code (monomorphization). A variadic used with many signatures can bloat the binary; factor invariant work out of the template.
- **`std::forward` avoids copies:** the forwarding-factory idiom constructs `T` *in place* from the original arguments with no intermediate copies/moves beyond what the constructor needs.
- **Measure** with `-ftime-report` for instantiation time and inspect assembly with `-O2 -S` to confirm variadic code inlined to straight-line ops.

---

## 13. Common Mistakes

- **Trying to partially specialize a function template** (`template<class T> void f<T*>(...)`) → error. *Fix:* overload instead.
- **Forgetting the base case** in recursive variadics → "no matching function for `print()`" when the pack empties. *Fix:* provide the empty/one-arg overload (or use fold).
- **Placing a specialization after its first use** → "specialization after instantiation" error. *Fix:* declare specializations before any code that instantiates that type.
- **Indexing a pack** (`args[0]`) or using it outside an expansion → error. *Fix:* recursion, fold, or `std::get` on a captured `std::tuple`.
- **Ambiguous partial specializations** equally specialized for a use → error. *Fix:* add a more specialized tie-breaker or restructure.
- **Assuming `sizeof...` is a byte count** — it's the *element count*.
- **`std::vector<bool>` surprises:** treating `vb[i]` as `bool&`, taking its address, or binding `auto&` — all break because it's a proxy. *Fix:* use `vb[i] = x;` value semantics, or a different container (`std::deque<bool>`, `std::vector<char>`).
- **Expanding the wrong pattern:** `f(args)...` vs `f(args...)` mean different things (element-wise call vs one call with all args). Know which you want.
- **Full-specializing a function template when you meant to overload**, causing surprising overload-resolution interactions (specializations don't participate in overload resolution the way you'd expect). *Fix:* prefer overloads for functions.
- **Missing `typename`/`std::forward`** in forwarding factories → extra copies or parse errors.

---

## 14. Best Practices & Coding Standards

- **Classes → specialize; functions → overload.** Never reach for function partial specialization (it doesn't exist); use overloads or tag dispatch (Core Guidelines **T.144**, don't specialize function templates gratuitously).
- **Prefer fold expressions (C++17)** over recursion for pack processing — clearer and faster to compile (Ch 34).
- **Constrain variadics** with concepts (`requires (std::integral<Ts> && ...)`) so misuse fails at the boundary (Ch 33).
- **Use `std::forward<Args>(args)...`** for forwarding factories; forward *exactly once* per argument.
- **Declare specializations near the primary template**, before use.
- **Avoid over-specialization**: each special case is code to maintain; only specialize when behavior genuinely differs.
- **Beware `std::vector<bool>`** — document its proxy behavior; consider alternatives when you need real `bool&`.
- **Keep recursion depth bounded**; for large packs prefer folds / index sequences.
- **Name packs meaningfully** (`typename... Args`, `typename... Handlers`).

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"Full vs partial specialization — and can you partially specialize a function template?"* — The answer **no** (overload instead) is a classic gotcha.
- *"Implement a type-safe variadic `print`/`log`."* — Tests packs, expansion, recursion vs fold, base case.
- *"How does `make_unique`/`emplace_back` forward its arguments?"* — `Args&&... + std::forward`, perfect forwarding (Ch 35).
- *"Why does `std::vector<bool>` behave oddly?"* — It's a specialization returning proxies.
- *"How does the compiler pick between primary and specializations?"* — Most-specialized-wins / partial ordering.
- *"What is `sizeof...` and how do you terminate variadic recursion?"* — Base case / fold.

**Real industry usage:**

- **`std::tuple`, `std::variant`, `std::function`, `std::format`** are all built on variadic templates.
- **Logging/telemetry libraries** (spdlog, fmt) use variadic templates for type-safe, printf-like APIs without varargs UB.
- **`emplace_back`/`make_shared`/`make_unique`** rely on forwarding variadics — used constantly in production code.
- **Type traits** (`<type_traits>`, Ch 32) are built almost entirely from partial specialization (`is_pointer<T*>`, `remove_const<const T>`).
- **Serialization / reflection-ish frameworks** use variadics to iterate struct members.

---

## 16. FAQs

**Q: Can I partially specialize a function template?**
A: No. C++ forbids it. Overload the function template instead (a `T*` overload, etc.), or delegate to a specialized class template.

**Q: What's the difference between full and partial specialization?**
A: *Full* fixes **all** parameters to concrete arguments (`Foo<int>`); it's not a template. *Partial* fixes **some** or constrains the *shape* (`Foo<T*>`) and remains a template over the free parameters. Only class templates can be partially specialized.

**Q: How does the compiler choose which specialization to use?**
A: It gathers all viable candidates and picks the **most specialized** (partial ordering); an exact full specialization beats partials, which beat the primary. Equally-specialized matches → ambiguity error.

**Q: How do I stop variadic recursion?**
A: Provide a base-case overload (empty pack or single argument), or avoid recursion entirely with a **fold expression** (C++17).

**Q: What does `sizeof...(pack)` return?**
A: The **number of elements** in the pack as a `constexpr std::size_t` — not a byte size.

**Q: Why is `std::vector<bool>` special?**
A: It's a full specialization that packs bits; `operator[]` returns a proxy reference rather than `bool&`, breaking code that expects a real reference.

**Q: `f(args...)` vs `f(args)...` — what's the difference?**
A: `f(args...)` is *one* call passing all elements. `f(args)...` is an expansion that produces *multiple* `f(elem)` results (valid only where a comma-separated list is expected, e.g., inside another call or an initializer).

**Q: Are specializations and overloads the same?**
A: No. Specializations are chosen *after* overload resolution picks the primary template; overloads compete *in* overload resolution. For functions, overloading is the tool; explicit specialization interacts subtly and is discouraged.

---

## 17. Exercises

> Solutions are in [§17.7 Answer Key](#177-answer-key). Attempt first.

### 17.1 Multiple Choice (20)

1. Which can be **partially** specialized?
   A) Function templates B) Class templates C) Both D) Neither
2. `template<> struct S<int> {...}` is a:
   A) Partial specialization B) Full specialization C) Overload D) Primary template
3. To give a function template special behavior for pointers, you:
   A) Partially specialize B) Overload with `T*` C) Use `#ifdef` D) It's impossible
4. Among `Foo<T>`, `Foo<T*>`, `Foo<int*>` for use `Foo<int*>`, the chosen one is:
   A) `Foo<T>` B) `Foo<T*>` C) `Foo<int*>` D) Ambiguous
5. `template<typename... Ts>` declares:
   A) One type B) A type parameter pack C) A variadic macro D) An array
6. `sizeof...(Ts)` returns:
   A) Bytes of the pack B) Number of elements C) Always 1 D) sizeof largest type
7. Which stops variadic recursion?
   A) `return;` B) A base-case overload / fold C) `break;` D) `sizeof...`
8. `std::vector<bool>::operator[]` returns:
   A) `bool&` B) `bool` C) A proxy object D) `const bool&`
9. You cannot do which to a parameter pack directly?
   A) Expand it B) `sizeof...` it C) Index it (`pack[0]`) D) Forward it
10. `g(h(args)...)` produces:
    A) `g(h(a0,a1,a2))` B) `g(h(a0), h(a1), h(a2))` C) `h(g(args))` D) error
11. A full specialization must appear:
    A) Before the primary B) After the primary and before first use C) In a .cpp only D) Anywhere
12. Partial specialization list `template<typename A> struct P<A,A>` matches:
    A) Any two types B) Only when both args are the same type C) Only pointers D) Never
13. Perfect-forwarding factory uses:
    A) `Args&... ` B) `Args&&... + std::forward` C) `Args... + std::move` D) `const Args&...`
14. Two equally specialized partial specializations both matching → :
    A) Primary chosen B) First wins C) Ambiguity error D) Both used
15. `std::tuple` is implemented with:
    A) Macros B) Variadic templates C) `void*` D) Inheritance from `std::vector`
16. Which is NOT allowed?
    A) `template<class T> struct S<T*>` B) `template<class T> void f<T*>(T*)` C) `template<> struct S<int>` D) overload `f(T*)`
17. `print()` (empty) alongside `print(First, Rest...)` serves as:
    A) An error B) The recursion base case C) A specialization D) A fold
18. `Ts... args` where `Ts = {int, char}` means `args` has:
    A) 1 element B) 2 elements C) 0 elements D) unknown
19. Compared to recursion, fold expressions (C++17) are:
    A) Slower to compile B) Faster to compile, no base case needed C) Runtime slower D) Deprecated
20. A specialization for `Storage<void>` that stores nothing is a:
    A) Partial spec B) Full spec C) Overload D) Alias

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
template<class T> struct N{ static int v(){return 0;} };
template<> struct N<int>{ static int v(){return 1;} };
int main(){ std::cout << N<char>::v() << N<int>::v(); }
```
2.
```cpp
#include <iostream>
template<class T> struct P{ static const char* s(){return "gen";} };
template<class T> struct P<T*>{ static const char* s(){return "ptr";} };
int main(){ std::cout << P<int>::s() << ' ' << P<int*>::s(); }
```
3.
```cpp
#include <iostream>
template<class T> void f(T){ std::cout<<"v"; }
template<class T> void f(T*){ std::cout<<"p"; }
int main(){ int a=0; f(a); f(&a); f(3.0); }
```
4.
```cpp
#include <iostream>
template<class... Ts> void c(Ts...){ std::cout << sizeof...(Ts); }
int main(){ c(); c(1); c(1,2,3); }
```
5.
```cpp
#include <iostream>
template<class T> T s(T x){ return x; }
template<class F,class... R> F s(F f,R... r){ return f + s(r...); }
int main(){ std::cout << s(1,2,3,4); }
```
6.
```cpp
#include <iostream>
void pr(){ std::cout << "|"; }
template<class A,class... B> void pr(A a, B... b){ std::cout<<a; pr(b...); }
int main(){ pr(1,2,3); }
```
7.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<bool> v{1,0,1}; v[1]=1; for(bool b:v) std::cout<<b; }
```
8.
```cpp
#include <iostream>
template<class A,class B> struct Same{ static const bool v=false; };
template<class A> struct Same<A,A>{ static const bool v=true; };
int main(){ std::cout<<std::boolalpha<<Same<int,int>::v<<Same<int,char>::v; }
```
9.
```cpp
#include <iostream>
template<class... T> int cnt(T&&...){ return sizeof...(T); }
int main(){ int x=1; std::cout << cnt(x, 2, 3.0, "s"); }
```
10.
```cpp
#include <iostream>
template<class T> struct Tag{ static int id(){return 0;} };
template<> struct Tag<double>{ static int id(){return 2;} };
template<> struct Tag<int>{ static int id(){return 1;} };
int main(){ std::cout<<Tag<int>::id()<<Tag<double>::id()<<Tag<char>::id(); }
```

### 17.3 Debugging (10)

Identify the bug and fix.

1. `template<class T> void f(T){} template<class T> void f<T*>(T*){}` — compile error. Fix?
2. Recursive `sum(First, Rest...)` with no base case; `sum(1)` errors "no matching function for sum()". Fix?
3. `template<> struct S<int>{...};` written *above* the primary `template<class T> struct S{...};` — error. Fix?
4. `args[0]` used inside a variadic function to grab the first element — error. Fix?
5. Two partial specializations `S<T*>` and `S<const T>` both match `S<const int*>` ambiguously. How to resolve conceptually?
6. `auto& r = vb[0];` where `vb` is `std::vector<bool>` — compile error. Why, fix?
7. `template<class... Ts> void g(Ts... a){ h(a); }` — wanted to pass all args to `h`. Fix?
8. `sizeof...(args)` used expecting the byte size of the arguments. Semantic bug — what does it actually give?
9. `template<> void print<int>(int){}` used to customize a function template but overload resolution ignores it in a surprising case. Preferred fix?
10. A variadic forwarding factory uses `T(args...)` (no forward) and makes extra copies of a heavy argument. Fix?

### 17.4 Coding (10)

1. Write a class template `Describe<T>` with primary returning `"other"` and full specializations for `int`→`"int"`, `bool`→`"bool"`.
2. Write partial specialization `Rank<T>` = 0 for `T`, 1 for `T*`, 2 for `T**`.
3. Write a variadic `max_of(a, b, ...)` returning the maximum of any number of same-typed args (recursion).
4. Write `count_args(...)` returning `sizeof...` as `constexpr` and `static_assert` it.
5. Write a type-safe variadic `log(level, args...)` that prints `[level] arg0 arg1 ...`.
6. Write a partial specialization to detect `std::pair<A,B>`: `IsPair<T>` false, `IsPair<std::pair<A,B>>` true.
7. Write a forwarding factory `construct<T>(args...)` returning a `T` by value using `std::forward`.
8. Write `all_true(bools...)` returning true iff all bool args are true (recursion; fold later in Ch 34).
9. Specialize a class template `Serializer<T>` generically (calls `.serialize()`), and fully for `int` (writes bytes).
10. Write a variadic `make_vector(args...)` returning `std::vector<CommonType>` from same-typed args.

### 17.5 Advanced Coding (5)

1. Implement a minimal `Tuple<Ts...>` using recursive inheritance/composition with a `get<I>()` accessor (implement `get<0>` and `get<1>` at least).
2. Implement `TypeList<Ts...>` plus a `Length` (via `sizeof...`) and a `Contains<T, List>` trait via partial specialization + recursion.
3. Implement `apply_to_all(f, args...)` that calls `f` on each argument (use the `initializer_list` comma trick, pre-fold).
4. Implement `overloaded` — a struct that inherits from multiple lambdas via variadic base classes and `using` (the `std::visit` idiom), and use it.
5. Implement `zip_print(a..., b...)`-style: given two packs of equal length, print pairs `(a_i, b_i)` — discuss why two packs can't both be deduced freely and how to structure it (e.g., via `std::tuple` + index sequence).

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Implement `emplace`-style forwarding for our container; explain each `&&` and `forward`." *Expected: forwarding refs + `std::forward<Args>(args)...`.*
2. **(Bloomberg-style)** "We have `printf`-based logging causing crashes on format/type mismatch. Redesign type-safely." *Expected: variadic template log, no varargs UB.*
3. **(Meta-style)** "Explain why `std::vector<bool>` broke someone's `for(auto& b : v)` code." *Expected: proxy reference from specialization.*
4. **(Systems-style)** "You need `is_pointer`/`remove_pointer` without `<type_traits>`. Implement via specialization." *Expected: partial specialization on `T*`.*
5. **(NVIDIA-style)** "A recursive variadic reduce compiles slowly for 200 args. Optimize." *Expected: switch to fold expression / tree reduction; discuss instantiation count.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑C, 5‑B, 6‑B, 7‑B, 8‑C, 9‑C, 10‑B, 11‑B, 12‑B, 13‑B, 14‑C, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `01` — `N<char>` primary → 0, `N<int>` spec → 1.
2. `gen ptr` — primary for `int`, pointer partial for `int*`.
3. `vpv` — `f(a)`→value, `f(&a)`→pointer, `f(3.0)`→value.
4. `013` — counts 0, 1, 3.
5. `10` — `s(1,2,3,4)=1+2+3+4=10`.
6. `123|` — prints 1,2,3 then base case prints `|`.
7. `101` — bit-packed vector prints values 1,0,1.
8. `truefalse` — `Same<int,int>` true, `Same<int,char>` false.
9. `4` — four arguments counted (forwarding refs don't change count).
10. `112 0`… actually: `Tag<int>::id()=1`, `Tag<double>::id()=2`, `Tag<char>::id()=0` → `120`.

**Debugging:**
1. Function partial specialization is illegal. Fix: overload → `template<class T> void f(T*){}`.
2. Add a base case: `template<class T> T sum(T x){ return x; }` (or an empty-pack overload / fold).
3. Full specialization must come *after* the primary template. Move it below the primary.
4. Packs can't be indexed. Peel via recursion (`First`, `Rest...`) or capture into a `std::tuple` and use `std::get<0>`.
5. Add a *more specialized* specialization that covers the overlap (e.g., `S<const T*>`) to break the tie, or restructure so patterns don't overlap.
6. `vb[0]` is a proxy (rvalue), can't bind non-const `bool&`. Fix: `bool r = vb[0];` (by value) or `auto r = vb[0];` then assign back via `vb[0] = ...`.
7. Expand the pack: `h(a...);`.
8. It gives the **count** of arguments, not bytes. To get total bytes: `(sizeof(args) + ... )` fold (Ch 34).
9. Explicit function-template specializations don't participate in overload resolution as expected. Prefer a plain **overload** (`void print(int)`), which does.
10. Forward the arguments: `T(std::forward<Args>(args)...)` with `Args&&... args`.

**Coding (reference solutions):**

1.
```cpp
#include <iostream>
template<class T> struct Describe{ static const char* s(){return "other";} };
template<> struct Describe<int>{ static const char* s(){return "int";} };
template<> struct Describe<bool>{ static const char* s(){return "bool";} };
int main(){ std::cout<<Describe<int>::s()<<' '<<Describe<bool>::s()<<' '<<Describe<char>::s()<<'\n'; }
// int bool other
```
2.
```cpp
template<class T> struct Rank{ static constexpr int v=0; };
template<class T> struct Rank<T*>{ static constexpr int v=1; };
template<class T> struct Rank<T**>{ static constexpr int v=2; };
static_assert(Rank<int>::v==0 && Rank<int*>::v==1 && Rank<int**>::v==2);
int main(){}
```
3.
```cpp
#include <iostream>
template<class T> T max_of(T a){ return a; }
template<class T, class... R> T max_of(T a, R... r){ T m=max_of(r...); return a>m?a:m; }
int main(){ std::cout<<max_of(3,9,2,7,1)<<'\n'; } // 9
```
4.
```cpp
#include <cstddef>
template<class... Ts> constexpr std::size_t count_args(Ts...){ return sizeof...(Ts); }
static_assert(count_args(1,'a',3.0)==3);
int main(){}
```
5.
```cpp
#include <iostream>
#include <string>
template<class... Ts> void logmsg(const std::string& level, const Ts&... args){
    std::cout << '[' << level << ']';
    ((std::cout << ' ' << args), ...);   // fold (Ch 34) — or recursion
    std::cout << '\n';
}
int main(){ logmsg("INFO", "user", 42, "logged in"); }
```
6.
```cpp
#include <utility>
template<class T> struct IsPair{ static constexpr bool v=false; };
template<class A,class B> struct IsPair<std::pair<A,B>>{ static constexpr bool v=true; };
static_assert(!IsPair<int>::v && IsPair<std::pair<int,char>>::v);
int main(){}
```
7.
```cpp
#include <utility>
#include <iostream>
#include <string>
template<class T,class... A> T construct(A&&... a){ return T(std::forward<A>(a)...); }
int main(){ auto s = construct<std::string>(3, 'x'); std::cout<<s<<'\n'; } // xxx
```
8.
```cpp
#include <iostream>
bool all_true(){ return true; }
template<class... R> bool all_true(bool b, R... r){ return b && all_true(r...); }
int main(){ std::cout<<std::boolalpha<<all_true(true,true,false)<<all_true(true,true); }
// falsetrue
```
9.
```cpp
#include <iostream>
template<class T> struct Serializer{ static void write(const T& t){ t.serialize(); } };
template<> struct Serializer<int>{ static void write(int v){ std::cout<<"int bytes:"<<v<<'\n'; } };
int main(){ Serializer<int>::write(42); }
```
10.
```cpp
#include <vector>
#include <iostream>
#include <type_traits>
template<class... Ts>
auto make_vector(Ts... args){
    using C = std::common_type_t<Ts...>;
    return std::vector<C>{ static_cast<C>(args)... };
}
int main(){ auto v = make_vector(1,2,3); for(int x:v) std::cout<<x; std::cout<<'\n'; } // 123
```

**Advanced (reference sketches):**

1. Minimal tuple via recursion:
```cpp
#include <iostream>
template<class... Ts> struct Tuple {};
template<class H, class... T>
struct Tuple<H, T...> : Tuple<T...> {
    H head;
    Tuple(H h, T... t) : Tuple<T...>(t...), head(h) {}
};
template<std::size_t I, class H, class... T>
auto& get(Tuple<H,T...>& tp){
    if constexpr (I==0) return tp.head;
    else return get<I-1>(static_cast<Tuple<T...>&>(tp));
}
int main(){ Tuple<int,char> t(7,'z'); std::cout<<get<0>(t)<<get<1>(t)<<'\n'; } // 7z
```
2.
```cpp
#include <cstddef>
template<class... Ts> struct TypeList { static constexpr std::size_t Length = sizeof...(Ts); };
template<class T, class List> struct Contains;
template<class T> struct Contains<T, TypeList<>> { static constexpr bool v=false; };
template<class T, class H, class... R>
struct Contains<T, TypeList<H,R...>> {
    static constexpr bool v = std::is_same_v<T,H> || Contains<T, TypeList<R...>>::v;
};
#include <type_traits>
static_assert(Contains<int, TypeList<char,int,double>>::v);
static_assert(!Contains<float, TypeList<char,int,double>>::v);
int main(){}
```
3.
```cpp
#include <iostream>
#include <initializer_list>
template<class F, class... A> void apply_to_all(F f, A... a){
    (void)std::initializer_list<int>{ (f(a), 0)... };   // pre-fold "for each"
}
int main(){ apply_to_all([](auto x){ std::cout<<x<<' '; }, 1, 2.5, "hi"); }
```
4.
```cpp
#include <iostream>
#include <variant>
template<class... Fs> struct overloaded : Fs... { using Fs::operator()...; };
template<class... Fs> overloaded(Fs...) -> overloaded<Fs...>;   // deduction guide
int main(){
    std::variant<int,double> v = 3.5;
    std::visit(overloaded{
        [](int i){ std::cout<<"int "<<i<<'\n'; },
        [](double d){ std::cout<<"double "<<d<<'\n'; }
    }, v);
}
```
5. Two independent packs cannot both be deduced from a single flat call; pack them into containers/tuples. Sketch: `zip_print(std::tuple<As...>, std::tuple<Bs...>)` using `std::index_sequence` to expand indices `I...` and print `std::get<I>(a), std::get<I>(b)` pairs. Discussion: only the *last* parameter can be a deduced trailing pack; a second pack must be bundled (tuple/array) so the compiler knows the split point.

---

## 18. Memory Tricks

- **"Classes specialize, functions overload."** The rule for the #1 gotcha.
- **"Full = all fixed; Partial = pattern."** Full spec pins every argument; partial pins the shape.
- **"Most specialized wins."** `int*` beats `T*` beats `T`.
- **"Peel and recurse; base case stops."** Variadic recursion mental model — or "fold and forget the base case" (C++17).
- **"`sizeof...` counts, doesn't weigh."** It's element count, not bytes.
- **"`args...` = pass all; `f(args)...` = call each."** Where the `...` sits changes everything.
- **"`vector<bool>` lies about `bool&`."** It returns a proxy.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** **Specialization** lets one generic interface have type-specific implementations: a **primary template** plus **full specializations** (all arguments fixed) and, for *class templates only*, **partial specializations** (arguments constrained by shape, like `T*`). The compiler picks the **most specialized** matching version; ties are ambiguity errors; no match falls back to the primary. **Function templates cannot be partially specialized** — you **overload** instead, letting overload resolution and partial ordering do the work. **Variadic templates** accept a parameter pack (`typename... Ts`, `Ts... args`) of zero or more typed arguments; you process packs by **expansion** (`args...`, `f(args)...`), **`sizeof...`**, **recursion** (head/tail with a base case), or — best in modern C++ — **fold expressions** (Ch 34). The killer idiom is the **perfect-forwarding factory** (`Args&&... + std::forward`), the basis of `make_unique`/`emplace`. Everything is compile-time and zero-overhead at runtime; the cost is compile time (recursion) and binary size (monomorphization). `std::vector<bool>` is the canonical library specialization whose proxy `operator[]` trips people up.

**Pointer-based recap:**
- → **Primary template** = default; **full spec** = all args fixed; **partial spec** = shape constrained (classes only).
- → **Compiler picks most specialized**; ambiguity = error; no match → primary.
- → **Functions: no partial specialization → overload** (partial ordering picks `T*` over `T`).
- → **Pack**: `typename... Ts` (types), `Ts... args` (values); `sizeof...` = element count.
- → **Expansion**: `args...` (all), `f(args)...` (each), `std::forward<Ts>(args)...` (forward each).
- → **Process packs**: recursion + base case, or **fold expressions** (C++17, preferred).
- → **Forwarding factory**: `Args&&... args` + `std::forward<Args>(args)...` = `make_unique`/`emplace`.
- → **Zero runtime cost**; watch compile-time (recursion) & bloat (monomorphization).
- → **`std::vector<bool>`** = full specialization with proxy references — a classic gotcha.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── SPECIALIZATION & VARIADICS CHEAT SHEET ────────────────┐
│ PRIMARY:   template<class T> struct S { ... };                          │
│ FULL:      template<>        struct S<int> { ... };   // all fixed       │
│ PARTIAL:   template<class T> struct S<T*> { ... };    // classes only    │
│ FUNCTION:  NO partial spec → OVERLOAD:                                   │
│            template<class T> void f(T);                                  │
│            template<class T> void f(T*);   // more specialized wins      │
│                                                                          │
│ PICK ORDER:  full  >  partial(more specialized)  >  primary              │
│              equal partials that match → AMBIGUITY error                 │
│                                                                          │
│ VARIADIC:  template<class... Ts> void f(Ts... args);                     │
│   sizeof...(Ts)  = element COUNT (constexpr size_t)                      │
│   EXPAND: f(args...)            -> f(a0,a1,a2)                           │
│           g(h(args)...)         -> g(h(a0),h(a1),h(a2))                  │
│           std::forward<Ts>(args)...  (perfect forward each)             │
│   PROCESS: recursion + base case | fold (Ch34, preferred)               │
│                                                                          │
│ FORWARDING FACTORY (make_unique/emplace):                               │
│   template<class T,class...A> T make(A&&...a)                            │
│   { return T(std::forward<A>(a)...); }                                   │
│                                                                          │
│ GOTCHAS: no fn partial spec | forget base case | pack[i] illegal |      │
│          vector<bool> returns a PROXY (not bool&)                        │
│ COST: runtime 0; compile-time recursion; binary bloat (monomorph)       │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file          │
└──────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- Only **class** templates can be partially specialized; **functions → overload**.
- Compiler chooses the **most specialized** matching template.
- `sizeof...` = **number of pack elements**, not bytes.
- Terminate variadic recursion with a **base-case overload** (or use a **fold**).
- Forwarding factory = `Args&&... + std::forward<Args>(args)...`.
- `std::vector<bool>` is a **specialization** returning **proxy** references.

---

*End of Chapter 31. Next: [Chapter 32 — SFINAE, `enable_if` & Type Traits](ch32-sfinae-type-traits.md).*
