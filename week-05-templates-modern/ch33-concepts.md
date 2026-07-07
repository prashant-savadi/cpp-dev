# Chapter 33 — Concepts & Constraints (C++20)

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 8/10
>
> **Section:** S7 Templates | **Week:** 5 | **Prerequisites:** Ch 30 (Fundamentals), Ch 31 (Specialization/Variadics), Ch 32 (SFINAE & Traits). Concepts are the modern successor to SFINAE.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a concept is
   - 4.2 Defining concepts
   - 4.3 `requires` expressions (the four requirement kinds)
   - 4.4 The four ways to apply a constraint
   - 4.5 `requires` clause vs `requires` expression
   - 4.6 Standard library concepts
   - 4.7 Subsumption & partial ordering of constraints
   - 4.8 Abbreviated function templates (`auto` params)
   - 4.9 Constrained `auto` and return types
   - 4.10 Concepts vs SFINAE — the migration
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

- Explain what a **concept** is — a named, reusable, compile-time predicate on types — and why C++20 added it.
- Define concepts with `concept Name = ...;` using traits and `requires` expressions.
- Write **`requires` expressions** using all four requirement kinds: simple, type, compound (with return-type constraints and `noexcept`), and nested.
- Apply constraints in all four positions: `requires` clause, trailing `requires`, constrained template parameter, and constrained `auto`.
- Use the **standard concepts** (`std::integral`, `std::same_as`, `std::convertible_to`, `std::ranges::range`, …).
- Explain **subsumption**: how the *more constrained* overload is preferred, giving clean overload selection.
- Use **abbreviated function templates** (`void f(std::integral auto x)`).
- Migrate a SFINAE/`enable_if` design to concepts and appreciate the improved error messages.

---

## 2. Prerequisites

- **Ch 32 — SFINAE & Type Traits:** concepts *are* the successor; you'll reuse traits (`is_integral_v`) inside concepts and compare against `enable_if`.
- **Ch 30/31:** templates, overloading, specialization — constraints attach to these.
- A **C++20** compiler (GCC 10+, Clang 10+, MSVC 19.28+). Compile everything with `-std=c++20`.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

In Ch 32 we constrained templates with **SFINAE/`enable_if`** — powerful but *verbose*, *unreadable*, and it produces *catastrophic* error messages ("no matching function for call to ..." followed by 200 lines). What we actually want is to write, in plain words:

> "This function works for any type `T` that is **sortable**."
> "This function needs a type that is **an integer**."
> "This container operation needs a **random-access range**."

**Concepts** let you say exactly that: give a *name* to a set of requirements, attach it to a template, and get:

1. **Readable constraints** — `template <std::integral T>` instead of `enable_if_t<is_integral_v<T>, ...>`.
2. **Great error messages** — "constraint `std::integral<std::string>` was not satisfied" instead of a substitution-failure wall.
3. **Better overload selection** — the *more specific* concept automatically wins (**subsumption**).

### Analogy: job requirements written as named qualifications

In Ch 32 the hiring analogy had each job posting spell out raw checkboxes inline. **Concepts** are like defining *named qualifications* once — "Licensed Electrician," "Certified Welder" — and then postings simply say `requires Licensed Electrician`. Benefits:

- **Reuse:** many postings reference the same named qualification.
- **Clarity:** a reviewer instantly sees the requirement.
- **Ranking:** if one candidate is a "Licensed Electrician" and another is a "Licensed *Master* Electrician" (a stricter, subsuming qualification), the system automatically prefers the more qualified one for a master-level job. That automatic "more-qualified-wins" is **subsumption**.

A concept is a **named, checkable qualification for a type**.

---

## 4. Complete Explanation (Theory)

### 4.1 What a concept is

A **concept** is a compile-time boolean predicate on one or more template parameters, given a *name*. It evaluates to `true` or `false` for concrete arguments and is used to **constrain** templates. Unlike a plain `constexpr bool`, a concept participates in **subsumption** (constraint ordering) and integrates with template syntax.

```cpp
template <typename T>
concept Integral = std::is_integral_v<T>;   // a concept built from a trait

static_assert(Integral<int>);      // true
static_assert(!Integral<double>);  // false
```

`Integral<int>` is itself a `constexpr bool`-like expression you can test with `static_assert`.

### 4.2 Defining concepts

General form:

```cpp
template <typename T /*, more params */>
concept Name = /* a constant boolean expression */ ;
```

The right-hand side can be:
- a trait: `std::is_arithmetic_v<T>`,
- a combination: `std::is_integral_v<T> || std::is_floating_point_v<T>`,
- another concept: `Integral<T> && Signed<T>`,
- a **`requires` expression** (see 4.3),
- any mix with `&&` / `||`.

```cpp
template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;

template <typename T>
concept Addable = requires (T a, T b) { a + b; };   // uses a requires-expression
```

### 4.3 `requires` expressions (the four requirement kinds)

A **`requires` expression** is a compile-time check that a set of expressions/types is **valid**. It yields `true` if everything inside compiles, else `false`. It does **not** run the code — it only checks validity. Syntax: `requires (optional-params) { requirements; }`.

Four kinds of requirements:

**1. Simple requirement** — an expression must be valid:
```cpp
requires (T a, T b) { a + b; };        // "a + b must compile"
```

**2. Type requirement** — a type must exist:
```cpp
requires { typename T::value_type; };  // "T::value_type must be a valid type"
```

**3. Compound requirement** — expression validity + return-type constraint + optional `noexcept`:
```cpp
requires (T a) {
    { a.size() } -> std::convertible_to<std::size_t>;  // size() valid AND result convertible to size_t
    { a.clear() } noexcept;                            // clear() valid AND noexcept
};
```
The braces `{ expr }` capture the expression; `-> Concept` constrains its (decltype'd) type.

**4. Nested requirement** — assert another boolean/concept holds, using `requires`:
```cpp
requires (T a) {
    requires std::integral<decltype(a.count())>;   // nested: the inner concept must hold
};
```

Full example combining kinds:

```cpp
template <typename T>
concept Container = requires (T c) {
    typename T::value_type;                              // type requirement
    { c.size() } -> std::convertible_to<std::size_t>;    // compound
    c.begin();                                           // simple
    c.end();                                             // simple
};
```

### 4.4 The four ways to apply a constraint

Suppose `Integral` is a concept. You can constrain a template in four equivalent styles:

**(a) Constrained template parameter:**
```cpp
template <Integral T>
T twice(T x) { return x + x; }
```

**(b) `requires` clause after the template header:**
```cpp
template <typename T>
requires Integral<T>
T twice(T x) { return x + x; }
```

**(c) Trailing `requires` clause (after the parameter list):**
```cpp
template <typename T>
T twice(T x) requires Integral<T> { return x + x; }
```

**(d) Abbreviated function template (constrained `auto`):**
```cpp
Integral auto twice(Integral auto x) { return x + x; }
```

All four express "`T` must satisfy `Integral`." Style (a) is the most common; (b)/(c) allow complex multi-parameter constraints; (d) is the terse form.

### 4.5 `requires` clause vs `requires` expression

These are two *different* uses of the keyword `requires` — a frequent confusion:

- A **`requires` clause** *applies* a constraint: `requires Integral<T>` or `requires (sizeof(T) > 4)`. It follows a template header or function declaration and takes a **boolean constant expression**.
- A **`requires` expression** *defines* a check: `requires (T a) { a + b; }`. It **produces** a bool and usually lives inside a concept definition.

You often see them **combined** — a `requires` clause whose condition is a `requires` expression:

```cpp
template <typename T>
requires requires (T a) { a + a; }   // clause 'requires' + expression 'requires {...}'
T dbl(T a) { return a + a; }
```

The doubled `requires requires` looks odd but is correct: the first introduces the clause, the second is the expression. In practice, name the concept instead for clarity.

### 4.6 Standard library concepts

C++20 ships a rich set (in `<concepts>` and `<ranges>` / `<iterator>`):

| Concept | Meaning |
|---------|---------|
| `std::same_as<T,U>` | `T` and `U` are the same type |
| `std::convertible_to<F,T>` | `F` converts to `T` |
| `std::integral<T>` | integral type |
| `std::signed_integral<T>` / `std::unsigned_integral<T>` | signed/unsigned integral |
| `std::floating_point<T>` | float/double/long double |
| `std::default_initializable<T>` | `T{}` valid |
| `std::copyable<T>` / `std::movable<T>` | copyable / movable |
| `std::equality_comparable<T>` | `==`/`!=` work |
| `std::totally_ordered<T>` | `<,<=,>,>=` work consistently |
| `std::invocable<F,Args...>` | `F` callable with `Args...` |
| `std::derived_from<D,B>` | `D` derives from `B` |
| `std::ranges::range<R>` | has `begin()`/`end()` |
| `std::ranges::random_access_range<R>` | O(1) indexing range |

Use them directly: `template <std::ranges::range R> void f(R&&);`.

### 4.7 Subsumption & partial ordering of constraints

When multiple constrained overloads match, the compiler picks the **most constrained** one — provided the constraints are related by **subsumption**. Concept `A && B` *subsumes* `A` (it's stronger), so an overload constrained by `A && B` is preferred over one constrained by just `A`.

```cpp
template <std::integral T>            void g(T) { /* (1) any integral */ }
template <std::integral T>
requires std::signed_integral<T>      void g(T) { /* (2) signed only — MORE constrained */ }

g(5);    // int is signed integral → (2) chosen (subsumes (1))
g(5u);   // unsigned → only (1) viable → (1) chosen
```

**Crucial subtlety:** subsumption works on the *decomposed atomic constraints*, not on runtime-equal booleans. Two concepts that happen to be `true` for the same types but are written as *unrelated expressions* do **not** subsume each other → ambiguity. This is why you should **build concepts from other concepts** (so the compiler can see the logical relationship), not from opaque `constexpr bool`s.

### 4.8 Abbreviated function templates (`auto` params)

Since C++20, a function with `auto` parameters is implicitly a template. Add a concept before `auto` to constrain it:

```cpp
void print(const auto& x);                 // template, unconstrained
void printNum(std::integral auto x);       // template constrained to integral
auto add(std::integral auto a, std::integral auto b) { return a + b; }
```

Each `auto` parameter is an *independent* template parameter (so `add(1, 2L)` gives two different types). This is the terse cousin of `template <std::integral T>`.

### 4.9 Constrained `auto` and return types

`auto` variables and return types can be constrained too:

```cpp
std::integral auto x = compute();          // error unless compute() returns an integral
std::ranges::range auto make_data();       // return type must satisfy range
```

If the deduced type doesn't satisfy the concept, you get a clear compile error at that line.

### 4.10 Concepts vs SFINAE — the migration

| Aspect | SFINAE (`enable_if`) | Concepts (C++20) |
|--------|----------------------|-------------------|
| Readability | Poor (`enable_if_t<...>` noise) | Excellent (`std::integral T`) |
| Error messages | "no matching function" wall | "constraint not satisfied: `X<Y>`" |
| Overload ordering | Manual (tag dispatch, disjoint conditions) | Automatic **subsumption** |
| Reuse | Ad-hoc traits | Named, composable concepts |
| Where usable | Everywhere (C++11+) | C++20+ only |
| Detection idiom | `void_t` + specialization | `requires` expression inline |

**Migration recipe:** replace `enable_if_t<Cond, T>` gates with `requires Cond` (or a named concept); replace detection traits with `requires` expressions; keep `if constexpr` for in-body branching. New code should prefer concepts; you still must *read* SFINAE.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Concept = named type predicate

```text
   template<class T> concept Integral = std::is_integral_v<T>;
                          │
           ┌──────────────┴───────────────┐
       Integral<int>  = true          Integral<double> = false
                          │
         template<Integral T> void f(T);   // f accepts ONLY integral T
         f(5)   OK           f(5.0)  ERROR: "constraint not satisfied"
```

### 5.2 The four requirement kinds inside `requires { }`

```text
   requires (T a, T b) {
       a + b;                                   // 1. SIMPLE   (expr valid)
       typename T::value_type;                  // 2. TYPE     (type exists)
       { a.size() } -> std::convertible_to<size_t>; // 3. COMPOUND (valid + ret constrained)
       { a.clear() } noexcept;                  //    COMPOUND with noexcept
       requires std::integral<decltype(a.id())>;// 4. NESTED   (inner concept holds)
   };
```

### 5.3 Four ways to attach a constraint

```text
   (a) template<Integral T> T f(T);                    // constrained param
   (b) template<class T> requires Integral<T> T f(T);  // requires clause
   (c) template<class T> T f(T) requires Integral<T>;  // trailing requires
   (d) Integral auto f(Integral auto);                 // abbreviated
                   └── all mean: T must satisfy Integral
```

### 5.4 Subsumption picks the most constrained

```text
   (1) requires  Integral<T>                (weaker)
   (2) requires  Integral<T> && Signed<T>   (stronger — SUBSUMES (1))

   call g(5)  [int is signed] :  both viable → (2) chosen (more constrained)
   call g(5u) [unsigned]      :  only (1) viable → (1) chosen
```

### 5.5 Error-message quality

```text
   SFINAE:   error: no matching function for call to 'sort(std::list<int>&)'
             note: candidate ... [with ... = ...] : substitution failure ... (200 lines)

   CONCEPT:  error: constraint not satisfied
             note: 'std::random_access_iterator<...>' is not satisfied
             note: because 'it += n' is not valid          ← the ACTUAL reason
```

---

## 6. Syntax Reference

```cpp
#include <concepts>
#include <type_traits>

// ---- Define a concept ----
template <typename T>
concept Integral = std::is_integral_v<T>;

template <typename T>
concept Addable = requires (T a, T b) { a + b; };

template <typename T>
concept Sized = requires (const T& c) {
    { c.size() } -> std::convertible_to<std::size_t>;
};

// ---- Compose concepts ----
template <typename T>
concept SignedIntegral = Integral<T> && std::is_signed_v<T>;

// ---- Apply: four styles ----
template <Integral T>              T a1(T x);                       // (a)
template <typename T> requires Integral<T> T a2(T x);              // (b)
template <typename T> T a3(T x) requires Integral<T>;             // (c)
Integral auto a4(Integral auto x);                                // (d)

// ---- requires clause with ad-hoc condition ----
template <typename T> requires (sizeof(T) >= 4) void big(T);

// ---- requires expression as the condition (double requires) ----
template <typename T> requires requires (T a) { a.begin(); } void iter(T);

// ---- constrained auto variable / return ----
std::integral auto v = 5;
std::ranges::range auto get();

// ---- test a concept ----
static_assert(Integral<int>);
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — First concept, four application styles

```cpp
// ex1_styles.cpp
#include <iostream>
#include <concepts>
#include <type_traits>

template <typename T>
concept Integral = std::is_integral_v<T>;

template <Integral T>                 T sa(T x) { return x + 1; } // (a)
template <typename T> requires Integral<T> T sb(T x){ return x + 2; } // (b)
template <typename T> T sc(T x) requires Integral<T> { return x + 3; } // (c)
Integral auto sd(Integral auto x) { return x + 4; }               // (d)

int main() {
    std::cout << sa(10) << ' ' << sb(10) << ' ' << sc(10) << ' ' << sd(10) << '\n';
    // sa(1.0);  // would error: constraint not satisfied
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_styles.cpp -o ex1 && ./ex1
```

Expected output:

```text
11 12 13 14
```

### Example 2 — `requires` expression with compound requirements

```cpp
// ex2_container.cpp
#include <iostream>
#include <concepts>
#include <cstddef>
#include <vector>
#include <string>

template <typename T>
concept HasSize = requires (const T& c) {
    { c.size() } -> std::convertible_to<std::size_t>;
};

template <HasSize T>
void report(const T& c) {
    std::cout << "size = " << c.size() << '\n';
}

int main() {
    report(std::vector<int>{1, 2, 3});
    report(std::string{"hello"});
    // report(42);  // error: HasSize<int> not satisfied
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_container.cpp -o ex2 && ./ex2
```

Expected output:

```text
size = 3
size = 5
```

### Example 3 — Subsumption: most-constrained overload wins

```cpp
// ex3_subsume.cpp
#include <iostream>
#include <concepts>

template <std::integral T>
const char* classify(T) { return "integral"; }

template <std::integral T>
requires std::signed_integral<T>
const char* classify(T) { return "signed integral"; }   // more constrained

int main() {
    std::cout << classify(5)   << '\n';   // signed integral (int)
    std::cout << classify(5u)  << '\n';   // integral       (unsigned)
    std::cout << classify(5L)  << '\n';   // signed integral (long)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_subsume.cpp -o ex3 && ./ex3
```

Expected output:

```text
signed integral
integral
signed integral
```

### Example 4 — Using standard concepts

```cpp
// ex4_std.cpp
#include <iostream>
#include <concepts>

template <std::floating_point T>
T average(T a, T b) { return (a + b) / T(2); }

auto add(std::integral auto a, std::integral auto b) { return a + b; }

int main() {
    std::cout << average(2.0, 4.0) << '\n';   // 3
    std::cout << add(3, 4L) << '\n';          // 7 (int + long)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_std.cpp -o ex4 && ./ex4
```

Expected output:

```text
3
7
```

### Example 5 — Migrating SFINAE to a concept

```cpp
// ex5_migrate.cpp
#include <iostream>
#include <concepts>
#include <type_traits>

// OLD (SFINAE), shown for contrast in a comment:
// template<class T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
// T dbl(T x){ return x + x; }

// NEW (concept):
template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;

template <Number T>
T dbl(T x) { return x + x; }

int main() {
    std::cout << dbl(21) << '\n';    // 42
    std::cout << dbl(1.5) << '\n';   // 3
    // dbl("no");                    // error: Number<const char*> not satisfied
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex5_migrate.cpp -o ex5 && ./ex5
```

Expected output:

```text
42
3
```

### Example 6 — Constraining a class template & a member

```cpp
// ex6_class.cpp
#include <iostream>
#include <concepts>

template <std::totally_ordered T>   // T must support <, <=, >, >=
class SortedPair {
    T lo_, hi_;
public:
    SortedPair(T a, T b) : lo_(a < b ? a : b), hi_(a < b ? b : a) {}
    T min() const { return lo_; }
    T max() const { return hi_; }
};

int main() {
    SortedPair<int> p{7, 3};
    std::cout << p.min() << ' ' << p.max() << '\n';   // 3 7
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex6_class.cpp -o ex6 && ./ex6
```

Expected output:

```text
3 7
```

---

## 8. Step-by-Step Walkthrough

Trace `classify(5)` and `classify(5u)` from Example 3.

**Setup.** Two overloads:
- (1) `template <std::integral T> const char* classify(T)` — constraint `std::integral<T>`.
- (2) same, plus `requires std::signed_integral<T>` — constraint `std::integral<T> && std::signed_integral<T>`.

**Step 1 — `classify(5)`, `T = int`.** Both constraints are checked:
- (1) `std::integral<int>` = satisfied.
- (2) `std::integral<int> && std::signed_integral<int>` = satisfied (`int` is signed).
- Both overloads are **viable**.

**Step 2 — Subsumption.** The compiler compares constraints. (2)'s constraint *includes* (1)'s (`integral` is a common atomic term) plus the extra `signed_integral`. So (2) **subsumes** (1) — it is *more constrained*. The more-constrained overload wins → (2) selected → `"signed integral"`.

**Step 3 — `classify(5u)`, `T = unsigned`.**
- (1) `std::integral<unsigned>` = satisfied.
- (2) `std::signed_integral<unsigned>` = **not** satisfied → overload (2) is **not viable**.
- Only (1) remains → `"integral"`.

**Step 4 — Why this beats SFINAE.** With `enable_if` you'd have to make the conditions *mutually exclusive by hand* (e.g., `is_integral && is_signed` vs `is_integral && !is_signed`) to avoid ambiguity. Concepts let you write the *natural* "integral" and "signed integral," and subsumption resolves the overlap automatically by preferring the stronger constraint.

**Step 5 — Error case (`classify("hi")`).** `T = const char*`. Neither `std::integral<const char*>` holds → both overloads non-viable → the compiler reports: *"constraint not satisfied: `std::integral<const char*>`"* — a precise, one-line diagnosis, versus SFINAE's "no matching function."

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (pre-C++20) | Modern (C++20) |
|--------|--------------------|-----------------|
| Constrain a template | `std::enable_if` / SFINAE | `concept` + `requires` |
| Detect member | `void_t` detection idiom | inline `requires` expression |
| Overload ordering by strength | Manual (disjoint conditions, tag dispatch) | Automatic **subsumption** |
| Error messages | "no matching function" wall | "constraint X not satisfied because …" |
| Terse generics | `template<class T> void f(T)` | `void f(auto)` / `void f(Concept auto)` |
| Named requirement reuse | Ad-hoc traits | First-class named `concept` |
| Ranges/iterators constraints | iterator_traits + tags | `std::ranges` / `std::iterator` concepts |

Legacy note: concepts were nearly in C++11 (Concepts-Lite), cut, then finalized in C++20. Boost had "Concept Check" macros emulating them. If your codebase is pre-C++20, you're stuck with SFINAE; the *ideas* (constrain the interface) carry over directly.

---

## 10. Cross-Language Comparison

| Aspect | C++ (concepts) | C | Java | Rust | Python |
|--------|----------------|---|------|------|--------|
| Constraint mechanism | `concept` / `requires` | none | bounded type params `<T extends X>` | **trait bounds** `where T: Trait` | `Protocol`/duck typing |
| Checked at | Compile time | — | Compile time | Compile time | Runtime (typing.Protocol static-checkable) |
| Named, reusable | Yes | — | Interfaces | Traits | Protocols (PEP 544) |
| Preference of stronger constraint | **Subsumption** (automatic) | — | No | Specialization (partial) | No |
| Error quality | Good | — | Good | Excellent | Runtime errors |
| Structural or nominal | **Structural** (requires-expr) + nominal (named) | — | Nominal | Nominal (must `impl`) | Structural (Protocol) |

**Big picture:** C++ concepts are closest to **Rust trait bounds** in spirit (compile-time constraints with clear errors), but C++ checks *structurally* (a `requires` expression asks "does this expression compile?") rather than requiring an explicit `impl`/`extends` declaration like Rust/Java. Python's `typing.Protocol` is the structural analog but only enforced by external type checkers, not at runtime.

---

## 11. Compiler Behavior & Memory Implications

- **Concepts are compile-time only.** They influence *which* template is instantiated and produce diagnostics; the generated code is identical to an equivalent unconstrained/`enable_if` version. **Zero runtime footprint** — no vtables, no metadata, nothing stored.
- **A concept is not a type.** You cannot make a `Concept c;` variable or store a concept; it's a predicate. (Constrained `auto` is still a concrete deduced type.)
- **Subsumption uses the constraint's atomic decomposition,** cached by the compiler. Constraints built from **named concepts** decompose into comparable atoms; constraints built from opaque `bool` expressions are treated as single atoms and don't subsume — affecting overload selection and error clarity.
- **Faster, clearer diagnostics.** Compilers evaluate constraints early and report the *first unsatisfied atomic requirement*, avoiding deep instantiation dumps. In practice this also speeds compilation vs elaborate SFINAE in some cases (fewer failed instantiations), though heavy `requires` expressions still cost time.
- **ABI:** constraints do not appear in mangled names in a way that changes runtime layout; two functions differing only by constraints must differ enough to be distinct overloads at the source level.

---

## 12. Performance Considerations

- **Runtime: zero cost**, identical to unconstrained templates. Concepts are a *compile-time interface contract*, not a runtime check.
- **Enables better algorithm selection:** like traits, concepts let you pick the optimal implementation (`std::random_access_iterator` → O(1) path). The performance win comes from *selecting the right code*, not from concepts themselves.
- **Compile-time:** concepts often *improve* build times versus deeply nested SFINAE because the compiler prunes non-viable overloads earlier and produces fewer speculative instantiations. But very large `requires` expressions still take time to check.
- **Diagnostics-driven productivity:** clearer errors mean less time debugging template misuse — a real (if indirect) engineering-speed benefit.
- **Measure** with `-ftime-report`. Prefer named, composable concepts (better subsumption caching) over monolithic `requires` blobs when overload selection matters.

---

## 13. Common Mistakes

- **Confusing `requires` clause with `requires` expression.** A *clause* applies a constraint (takes a bool); an *expression* defines a check (produces a bool). Mixing them up yields parse errors. *Fix:* name the concept; use `requires ConceptName<T>`.
- **Writing `requires (T a) { ... }` and expecting the code to run.** It only checks *validity*, never executes. 
- **Building concepts from opaque `constexpr bool`** instead of other concepts → **no subsumption** → ambiguous overloads. *Fix:* compose from named concepts.
- **Forgetting the compound-requirement braces/`->`:** `{ expr } -> Concept;` — omitting braces makes it a simple requirement (no return-type check).
- **`-> Type` instead of `-> Concept` in compound requirements** — the arrow expects a *concept* (or `same_as<Type>`), not a bare type. *Fix:* `-> std::same_as<int>` or `-> std::convertible_to<int>`.
- **Over-constraining** (demanding more than the body uses) → rejecting valid types. *Fix:* require exactly what you use.
- **Under-constraining** (no constraint) → deep instantiation errors return. *Fix:* constrain the interface.
- **Assuming a concept is a type** (`Concept x;`) → error; it's a predicate.
- **Each `auto` parameter is a separate type:** `void f(std::integral auto a, std::integral auto b)` allows `f(1, 2L)`; if you need *the same* type, use `template <std::integral T> void f(T a, T b)`.
- **Expecting subsumption between logically-equivalent but syntactically-different concepts** — subsumption is syntactic (atomic constraints), not semantic.

---

## 14. Best Practices & Coding Standards

- **Prefer concepts over SFINAE** in C++20 code (Core Guidelines **T.10** "specify concepts for all template arguments", **T.11** "use standard concepts where possible").
- **Use standard concepts** (`std::integral`, `std::ranges::range`, `std::invocable`) before rolling your own.
- **Name and compose concepts** (`SortableRange = range<R> && sortable<iterator_t<R>>`) so subsumption and reuse work.
- **Constrain the interface, not the body** — put `requires` on the declaration callers see.
- **Require exactly what you use** — no more (avoid over-constraining), no less (avoid deep errors).
- **Prefer the constrained-parameter form** `template <Concept T>` for single constraints; use `requires` clauses for multi-parameter or complex logic.
- **Use compound requirements with `-> convertible_to<...>`** to pin return-type expectations of member functions.
- **Keep `requires` expressions readable**; factor complex ones into named sub-concepts.
- **Document concepts** as the public contract of your generic API.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"What are concepts and why were they added?"* — Named type predicates; readability, errors, subsumption; successor to SFINAE.
- *"Write a concept `Addable`/`Container`."* — `requires` expression with the right requirement kinds.
- *"`requires` clause vs `requires` expression?"* — Apply vs define.
- *"How does overload selection work with concepts?"* — Subsumption (most-constrained wins), and why you build concepts from concepts.
- *"Migrate this `enable_if` overload to a concept."* — Shows modern fluency.
- *"What are the standard concepts you'd reach for?"* — `integral`, `same_as`, `convertible_to`, `range`, `invocable`.

**Real industry usage:**

- **C++20 Ranges** (`std::ranges`) are built entirely on concepts (`range`, `view`, `sized_range`); using them is using concepts.
- **Modern libraries** (fmt/`std::format`, newer Abseil, ranges-v3) constrain their APIs with concepts for better errors.
- **Generic infrastructure** (serialization, ECS game engines, numeric libraries) uses concepts to give users clear compile-time contracts.
- **Codebase migrations**: teams moving to C++20 replace `enable_if` walls with concepts to cut error-message pain and onboarding time.
- **API design**: concepts document and enforce the requirements of template parameters, acting as machine-checked documentation.

---

## 16. FAQs

**Q: What is a concept, precisely?**
A: A named compile-time boolean predicate over template parameters, used to constrain templates and participating in subsumption (constraint ordering).

**Q: Difference between a `requires` clause and a `requires` expression?**
A: A *clause* (`requires Cond`) **applies** a constraint and takes a bool. An *expression* (`requires(params){...}`) **defines** a validity check and **produces** a bool. `requires requires {...}` combines both.

**Q: Do concepts have any runtime cost?**
A: None. They are compile-time contracts; the emitted code is the same as the unconstrained equivalent.

**Q: How does overload resolution use concepts?**
A: Among viable overloads, the **most constrained** (via subsumption) wins. Build concepts from other concepts so the compiler can compare their atomic constraints.

**Q: Can I use `auto` parameters instead of writing a template?**
A: Yes — `void f(std::integral auto x)` is an abbreviated (constrained) function template. Each `auto` param is an independent template parameter.

**Q: Are concepts structural or nominal?**
A: The `requires`-expression style is **structural** ("does this expression compile?"); you don't declare `impl`. Named concepts give you nominal-style reuse on top.

**Q: Should I still learn SFINAE?**
A: Yes, to read the vast existing code and answer interview questions. Write new constraints with concepts.

**Q: Why do two concepts that are `true` for the same types cause ambiguity?**
A: Subsumption is *syntactic*: it compares atomic constraints, not runtime truth. Unrelated expressions don't subsume even if logically equivalent — compose from shared named concepts to fix this.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A concept is:
   A) A runtime object B) A named compile-time predicate on types C) A macro D) A base class
2. `template<class T> concept C = std::is_integral_v<T>;` defines a concept from:
   A) A class B) A trait/boolean expression C) A function D) A lambda
3. `requires (T a){ a + a; }` is a:
   A) requires clause B) requires expression C) function D) macro
4. `requires C<T>` after a template header is a:
   A) requires expression B) requires clause C) concept D) trait
5. Concepts primarily improve which over SFINAE?
   A) Runtime speed B) Error messages & readability C) Binary size D) Threading
6. Subsumption means the compiler prefers the:
   A) First overload B) Most constrained overload C) Shortest D) Non-template
7. A compound requirement `{ e } -> Concept;` checks:
   A) Only that e compiles B) e compiles AND its type satisfies Concept C) e is noexcept D) e is constexpr
8. `std::same_as<T,U>` is:
   A) A trait B) A standard concept C) A function D) A macro
9. `void f(std::integral auto x)` is:
   A) A normal function B) An abbreviated constrained function template C) A concept D) illegal
10. Concepts have runtime cost of:
    A) One vtable B) Zero C) One allocation D) A type tag
11. `requires requires (T a){ a.f(); }` uses:
    A) Two clauses B) A clause + an expression C) Two expressions D) invalid
12. Building a concept from an opaque `constexpr bool` (not other concepts):
    A) Improves subsumption B) Breaks subsumption relationships C) Is required D) Is faster at runtime
13. A concept can be tested with:
    A) `static_assert(C<int>)` B) `sizeof` C) `dynamic_cast` D) `typeid`
14. `{ a.clear() } noexcept;` requires:
    A) clear() returns void B) clear() is valid and noexcept C) clear() is constexpr D) clear() is virtual
15. Which is a standard concept for "callable"?
    A) `std::callable` B) `std::invocable` C) `std::function` D) `std::bind`
16. Each `auto` parameter in an abbreviated template is:
    A) The same type B) An independent template parameter C) `void` D) deduced identically
17. `std::totally_ordered<T>` guarantees:
    A) `==` only B) `<,<=,>,>=` consistently C) hashing D) copying
18. Concepts are:
    A) Types you can instantiate B) Predicates, not types C) Runtime flags D) Macros
19. To require `T::value_type` exists, use a:
    A) simple requirement B) type requirement C) nested requirement D) clause
20. Migrating `enable_if_t<is_integral_v<T>,int> =0` to concepts gives:
    A) `template<std::integral T>` B) `#define` C) `virtual` D) `static_assert` only

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <concepts>
template<class T> concept I = std::is_integral_v<T>;
int main(){ std::cout<<std::boolalpha<<I<int><<I<double>; }
```
2.
```cpp
#include <iostream>
#include <concepts>
template<std::integral T> int f(T){return 1;}
template<std::integral T> requires std::signed_integral<T> int f(T){return 2;}
int main(){ std::cout<<f(1)<<f(1u); }
```
3.
```cpp
#include <iostream>
#include <concepts>
template<class T> concept Add=requires(T a,T b){a+b;};
int main(){ std::cout<<std::boolalpha<<Add<int><<Add<std::string>; }
```
(Assume `#include <string>`.)
4.
```cpp
#include <iostream>
#include <concepts>
auto add(std::integral auto a, std::integral auto b){ return a+b; }
int main(){ std::cout<<add(3,4L); }
```
5.
```cpp
#include <iostream>
#include <concepts>
template<std::floating_point T> const char* k(T){return "f";}
template<std::integral T> const char* k(T){return "i";}
int main(){ std::cout<<k(1)<<k(1.0); }
```
6.
```cpp
#include <iostream>
#include <concepts>
#include <vector>
template<class T> concept Sized=requires(const T&c){c.size();};
int main(){ std::cout<<std::boolalpha<<Sized<std::vector<int>><<Sized<int>; }
```
7.
```cpp
#include <iostream>
#include <concepts>
template<class T> concept Small = sizeof(T)<=2;
template<Small T> int g(T){return 1;} template<class T> int g(T){return 2;}
int main(){ std::cout<<g('a')<<g(1000000L); }
```
8.
```cpp
#include <iostream>
#include <concepts>
static_assert(std::convertible_to<int,double>);
int main(){ std::cout<<"ok"; }
```
9.
```cpp
#include <iostream>
#include <concepts>
template<class T> concept Eq=std::equality_comparable<T>;
int main(){ std::cout<<std::boolalpha<<Eq<int>; }
```
10.
```cpp
#include <iostream>
#include <concepts>
std::integral auto x = 7;
int main(){ std::cout<<x; }
```

### 17.3 Debugging (10)

1. `template<class T> concept C = requires{ a+a; };` — error "a not declared". Fix?
2. `requires C` (concept `C` needs an argument) used as `template<class T> requires C void f(T);` — error. Fix?
3. `void f(Concept c);` trying to use a concept as a parameter type — error. Fix?
4. Two concepts `A` and `B` both `true` for `int`, written from separate `bool`s; overloads constrained by each are ambiguous for `int`. Why, fix?
5. Compound requirement `{ c.size() } -> std::size_t;` — error. Fix?
6. `template<std::integral auto x>` intending an integral NTTP but wrote `std::integral T` in body — clarify correct NTTP-concept syntax.
7. `requires (T a){ a.run(); }` expected to *call* run at check time but nothing happens. Explain.
8. Abbreviated `void f(std::integral auto a, std::integral auto b)` rejected a valid call `f(x,x)` where both are `int`? (It shouldn't.) If instead the requirement was "same type", how to express?
9. Over-constrained concept demands `T` be `std::floating_point` but body only needs `+`; call with `int` fails. Fix the constraint.
10. `concept Big = sizeof(T) > 100;` used but `Big` isn't templated. Fix?

### 17.4 Coding (10)

1. Define `concept Arithmetic` = integral or floating; write `sum(a,b)` constrained by it.
2. Define `concept Printable` = `requires(std::ostream& os, const T& t){ os << t; }`; use it to constrain `print`.
3. Define `concept Container` requiring `begin()`, `end()`, and `value_type`; constrain a `first_element(c)` function.
4. Write two overloads of `dist(a,b)`: one for `std::integral` (abs diff), one for `std::floating_point` (fabs), using concepts.
5. Define `concept Hashable` = `requires(T t){ { std::hash<T>{}(t) } -> std::convertible_to<std::size_t>; }`.
6. Constrain a class template `MinHeap<T>` with `std::totally_ordered`.
7. Write `concept Incrementable` = `requires(T x){ ++x; x++; }`; constrain a `count_up(x,n)`.
8. Write a `Range`-constrained `template<std::ranges::range R> auto size_of(R&& r)` returning `std::ranges::distance`.
9. Compose `concept SignedNumber = Arithmetic<T> && std::is_signed_v<T>` and show subsumption over `Arithmetic`.
10. Write `concept Callable` for `F` invocable with `int`, using `std::invocable<F,int>`; constrain `apply(f)`.

### 17.5 Advanced Coding (5)

1. Build a `Sortable` concept (random-access range + comparable element) and a `mysort` that only accepts sortable ranges; show the clear error when passing a `std::list`.
2. Implement a numeric `Vector3<T>` constrained by `std::floating_point`, with `dot`, `length` (`std::sqrt`), constrained member operations.
3. Implement subsumption-based dispatch: `serialize` with three overloads — `TriviallyCopyable`, `HasSerializeMember`, and a generic fallback — where the most specific applies.
4. Write a concept `WeaklyIncrementable`-like requirement and a minimal `iota_view`-style generator constrained by it.
5. Re-express Ch 32's `has_size` detection trait as a concept, and write a function that uses `if constexpr (HasSize<T>)` vs a constrained overload — compare the two approaches and when each is better.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Rewrite our `enable_if`-heavy math API using concepts; justify subsumption for `signed`/`unsigned` paths." 
2. **(Bloomberg-style)** "New hires struggle with our template error messages. How do concepts help, concretely?" *Expected: 'constraint not satisfied' vs substitution walls.*
3. **(Meta-style)** "Design a `Serializable` concept for our RPC layer; what requirements belong in it?" *Expected: member/free function requirements, return-type constraints.*
4. **(Systems-style)** "Constrain an algorithm to random-access iterators using concepts; contrast with C++17 tag dispatch." 
5. **(NVIDIA-style)** "Define a `TriviallyRelocatable`-style concept to enable a fast memcpy path; how would subsumption select it over the generic path?"

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑A, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑A.

**Output Prediction:**
1. `truefalse`.
2. `21` — `f(1)`: int signed → more-constrained (2)→2; `f(1u)`: unsigned → only (1)→1.
3. `truefalse` — `int` addable, `std::string` addable too? `std::string + std::string` is valid (concatenation)! So `Add<std::string>` is **true** → output `truetrue`. (Correct answer: `truetrue`.)
4. `7`.
5. `if` — `k(1)`→`i` (integral), `k(1.0)`→`f`. Output `if`.
6. `truefalse`.
7. `12` — `g('a')`: `char` size 1 ≤2 → Small more constrained →1; `g(1000000L)`: `long` size 8 → generic →2.
8. `ok`.
9. `true`.
10. `7`.

**Debugging:**
1. `requires` needs parameters to name `a`. Fix: `concept C = requires(T a){ a+a; };`.
2. Use the concept with its argument: `requires C<T>`.
3. A concept isn't a type. Use `template<C T> void f(T);` or `void f(C auto c);`.
4. Subsumption is syntactic; unrelated `bool`-based concepts don't subsume → both equally viable → ambiguous. Fix: define one in terms of the other (`B = A && extra`) so subsumption orders them.
5. Compound requirement must use a concept after `->`: `{ c.size() } -> std::convertible_to<std::size_t>;` (or `std::same_as<std::size_t>`).
6. NTTP with concept: `template<std::integral auto N>` (constrains the *value's* type). `std::integral T` constrains a *type* parameter — different roles.
7. A `requires` expression only checks *validity*, never executes `run()`. To actually call it, put it in the function body.
8. Independent `auto` params allow differing types (that's fine). To force same type: `template<std::integral T> void f(T a, T b);`.
9. Constrain by what you use: `template<class T> requires requires(T a){a+a;} T dbl(T);` or a `Number`/`Addable` concept — don't demand `floating_point`.
10. Concepts are templates: `template<class T> concept Big = sizeof(T) > 100;`.

**Coding (reference solutions):**

1.
```cpp
#include <concepts>
#include <iostream>
template<class T> concept Arithmetic = std::integral<T> || std::floating_point<T>;
template<Arithmetic T> T sum(T a, T b){ return a + b; }
int main(){ std::cout<<sum(2,3)<<' '<<sum(1.5,2.5)<<'\n'; } // 5 4
```
2.
```cpp
#include <iostream>
#include <concepts>
template<class T> concept Printable = requires(std::ostream& os, const T& t){ os << t; };
template<Printable T> void print(const T& t){ std::cout<<t<<'\n'; }
int main(){ print(42); print("hi"); }
```
3.
```cpp
#include <iostream>
#include <concepts>
#include <vector>
template<class T> concept Container = requires(T c){
    typename T::value_type; c.begin(); c.end();
};
template<Container C> auto first_element(const C& c){ return *c.begin(); }
int main(){ std::cout<<first_element(std::vector<int>{9,8,7})<<'\n'; } // 9
```
4.
```cpp
#include <iostream>
#include <concepts>
#include <cmath>
template<std::integral T> T dist(T a, T b){ return a>b? a-b : b-a; }
template<std::floating_point T> T dist(T a, T b){ return std::fabs(a-b); }
int main(){ std::cout<<dist(3,7)<<' '<<dist(1.5,4.0)<<'\n'; } // 4 2.5
```
5.
```cpp
#include <concepts>
#include <functional>
#include <cstddef>
template<class T> concept Hashable = requires(T t){
    { std::hash<T>{}(t) } -> std::convertible_to<std::size_t>;
};
static_assert(Hashable<int>);
int main(){}
```
6.
```cpp
#include <concepts>
#include <vector>
template<std::totally_ordered T> class MinHeap { std::vector<T> d_; /* ... */ };
int main(){ MinHeap<int> h; (void)h; }
```
7.
```cpp
#include <concepts>
#include <iostream>
template<class T> concept Incrementable = requires(T x){ ++x; x++; };
template<Incrementable T> T count_up(T x, int n){ while(n--) ++x; return x; }
int main(){ std::cout<<count_up(0,5)<<'\n'; } // 5
```
8.
```cpp
#include <ranges>
#include <iostream>
#include <vector>
template<std::ranges::range R> auto size_of(R&& r){ return std::ranges::distance(r); }
int main(){ std::cout<<size_of(std::vector<int>{1,2,3,4})<<'\n'; } // 4
```
9.
```cpp
#include <concepts>
#include <iostream>
#include <type_traits>
template<class T> concept Arithmetic = std::integral<T> || std::floating_point<T>;
template<class T> concept SignedNumber = Arithmetic<T> && std::is_signed_v<T>;
template<Arithmetic T> const char* w(T){ return "arith"; }
template<SignedNumber T> const char* w(T){ return "signed"; }   // subsumes Arithmetic
int main(){ std::cout<<w(1)<<' '<<w(1u)<<'\n'; } // signed arith
```
10.
```cpp
#include <concepts>
#include <iostream>
template<std::invocable<int> F> auto apply(F f){ return f(21); }
int main(){ std::cout<<apply([](int x){ return x*2; })<<'\n'; } // 42
```

**Advanced (reference sketches):**

1.
```cpp
#include <ranges>
#include <algorithm>
#include <concepts>
#include <vector>
#include <list>
template<class R>
concept Sortable = std::ranges::random_access_range<R> &&
                   std::sortable<std::ranges::iterator_t<R>>;
template<Sortable R> void mysort(R& r){ std::ranges::sort(r); }
int main(){
    std::vector<int> v{3,1,2}; mysort(v);           // OK
    // std::list<int> l{3,1,2}; mysort(l);          // ERROR: not random_access_range (clear message)
}
```
2.
```cpp
#include <concepts>
#include <cmath>
#include <iostream>
template<std::floating_point T>
struct Vector3 {
    T x,y,z;
    T dot(const Vector3& o) const { return x*o.x + y*o.y + z*o.z; }
    T length() const { return std::sqrt(dot(*this)); }
};
int main(){ Vector3<double> v{3,4,0}; std::cout<<v.length()<<'\n'; } // 5
```
3.
```cpp
#include <type_traits>
#include <concepts>
#include <utility>
#include <iostream>
template<class T> concept TrivCopy = std::is_trivially_copyable_v<T>;
template<class T> concept HasSerialize = requires(const T& t){ t.serialize(); };
template<class T> void serialize(const T&){ std::cout<<"generic\n"; }
template<TrivCopy T> void serialize(const T&){ std::cout<<"memcpy\n"; }
template<HasSerialize T> void serialize(const T& t){ t.serialize(); }
struct Doc{ void serialize() const { std::cout<<"member\n"; } };
int main(){ serialize(42); serialize(Doc{}); }   // memcpy ; member
```
(Note: real subsumption ordering among unrelated concepts may need care; in practice constrain to be mutually exclusive or order via a common base concept.)

4.
```cpp
#include <concepts>
#include <iostream>
template<class I> concept WeaklyInc = requires(I i){ ++i; };
template<WeaklyInc I> void print_n(I start, int n){
    for(int k=0;k<n;++k){ std::cout<<start<<' '; ++start; }
    std::cout<<'\n';
}
int main(){ print_n(0,5); } // 0 1 2 3 4
```
5.
```cpp
#include <concepts>
#include <utility>
#include <iostream>
#include <vector>
template<class T> concept HasSize = requires(const T& c){
    { c.size() } -> std::convertible_to<std::size_t>;
};
template<class T> void report(const T& c){
    if constexpr(HasSize<T>) std::cout<<"size="<<c.size()<<'\n';
    else std::cout<<"no size\n";
}
int main(){ report(std::vector<int>{1,2,3}); report(42); }
```
Comparison: `if constexpr(HasSize<T>)` keeps *one* function that accepts everything and branches; a *constrained overload* (`template<HasSize T> void report(...)`) accepts only sized types and would reject `int` at the call site. Use `if constexpr` when you want to *handle both*; use a constraint when you want to *exclude* unsupported types from the overload set.

---

## 18. Memory Tricks

- **"Concept = named qualification for a type."** Reusable, checkable requirement.
- **"Clause applies, expression defines."** `requires Cond` (apply) vs `requires(){...}` (define).
- **"`requires requires` = apply-a-check."** The doubled keyword is clause + expression.
- **"Most constrained wins" = subsumption.** Stronger constraint is preferred.
- **"Build concepts from concepts"** so subsumption can compare them.
- **"`{ e } -> Concept` checks validity + result type."** Compound requirement shape.
- **"Read SFINAE, write concepts."** The C++20 mantra.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A **concept** is a named, compile-time boolean predicate on template parameters — the C++20 successor to SFINAE/`enable_if`. You define one with `template<class T> concept Name = <bool-expr>;`, where the expression can use traits, other concepts, and **`requires` expressions**. A `requires` expression checks the *validity* (never execution) of a set of requirements: **simple** (`a+b;`), **type** (`typename T::x;`), **compound** (`{ e } -> Concept;` with optional `noexcept`), and **nested** (`requires Concept<...>;`). You **apply** a constraint in four ways — constrained parameter `template<Concept T>`, `requires` clause, trailing `requires`, or constrained `auto` (abbreviated function template). Among viable overloads, the **most constrained** wins via **subsumption**, which compares *atomic* constraints — so you must build concepts *from other concepts* for it to work. The standard library ships many concepts (`integral`, `same_as`, `convertible_to`, `ranges::range`, `invocable`), and C++20 Ranges are built on them. Concepts are **zero runtime cost**; their payoff is dramatically better error messages, readability, reuse, and automatic overload ordering. Mantra: **read SFINAE, write concepts.**

**Pointer-based recap:**
- → **Concept** = named compile-time predicate: `template<class T> concept C = ...;`.
- → **`requires` expression** checks *validity* (4 kinds: simple, type, compound `{e}->C`, nested `requires`).
- → **`requires` clause** *applies* a constraint (takes a bool); `requires requires{...}` = clause + expression.
- → **Apply 4 ways**: `template<C T>` | `requires C<T>` clause | trailing `requires` | `C auto`.
- → **Subsumption**: most-constrained overload wins; works on *atomic* constraints → build concepts from concepts.
- → **Standard concepts**: `integral`, `same_as`, `convertible_to`, `totally_ordered`, `invocable`, `ranges::range`.
- → **Abbreviated templates**: `void f(std::integral auto x)`; each `auto` = independent type.
- → **Zero runtime cost**; huge win in error messages + readability + reuse.
- → **Migration**: `enable_if_t<Cond,...>` → `requires Cond`; detection idiom → `requires` expression; keep `if constexpr` for in-body branching.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────── CONCEPTS (C++20) CHEAT SHEET ──────────────────────┐
│ DEFINE:  template<class T> concept Name = <bool expr / requires-expr>;    │
│                                                                            │
│ requires-EXPRESSION (checks VALIDITY, never runs):                        │
│   requires (T a, T b) {                                                    │
│       a + b;                                 // simple                     │
│       typename T::value_type;                // type                       │
│       { a.size() } -> std::convertible_to<std::size_t>;  // compound       │
│       { a.clear() } noexcept;                // compound + noexcept         │
│       requires std::integral<decltype(a.n())>; // nested                   │
│   }                                                                        │
│                                                                            │
│ APPLY a constraint (4 ways):                                              │
│   template<Concept T> R f(T);            // constrained param              │
│   template<class T> requires C<T> R f(T);// requires CLAUSE                │
│   template<class T> R f(T) requires C<T>;// trailing requires              │
│   R f(Concept auto x);                   // abbreviated / constrained auto │
│                                                                            │
│ SUBSUMPTION: most-constrained overload wins (A&&B subsumes A)             │
│   → BUILD concepts FROM concepts (subsumption is syntactic/atomic)         │
│                                                                            │
│ STD CONCEPTS: same_as, convertible_to, integral, signed_integral,         │
│   floating_point, totally_ordered, equality_comparable, invocable,        │
│   default_initializable, copyable, ranges::range, random_access_range     │
│                                                                            │
│ TEST: static_assert(Concept<int>);                                        │
│ COST: runtime 0; benefit = readable + great errors + auto ordering        │
│ MANTRA: read SFINAE, WRITE concepts.                                      │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp -o f                 │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Concept* = named compile-time predicate on types (successor to SFINAE).
- *`requires` clause* applies a constraint; *`requires` expression* defines a validity check.
- Compound requirement: `{ expr } -> Concept;` checks validity + result type.
- *Subsumption*: the more-constrained overload wins (build concepts from concepts).
- Concepts are **zero runtime cost**; the win is error messages and readability.
- Standard concepts: `integral`, `same_as`, `convertible_to`, `ranges::range`, `invocable`.

---

*End of Chapter 33. Next: [Chapter 34 — Fold Expressions & Compile-Time Programming](ch34-fold-compile-time.md).*
