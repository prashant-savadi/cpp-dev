# Chapter 36 — `noexcept`, `constexpr`, and Modern Idioms

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 8/10
>
> **Section:** S8 Modern C++ | **Week:** 5 | **Prerequisites:** Ch 34 (`constexpr`/`consteval`), Ch 35 (move semantics), Ch 11 (Rule of 5). Exception basics.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 `noexcept` — the promise and the operator
   - 4.2 Why `noexcept` matters (the move/`vector` connection)
   - 4.3 Conditional `noexcept(expr)`
   - 4.4 What happens if a `noexcept` function throws
   - 4.5 `constexpr`/`consteval`/`constinit` recap & when to use each
   - 4.6 `[[nodiscard]]`, `[[maybe_unused]]`, `[[likely]]`/`[[unlikely]]`
   - 4.7 Structured bindings, `if`/`switch` with initializer
   - 4.8 `std::optional`, `std::variant`, `std::any`, `std::string_view`
   - 4.9 RAII, `std::span`, designated initializers, `<=>`
   - 4.10 Modern idioms roundup (CTAD, `auto` return, `using`, `enum class`)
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

- Use **`noexcept`** correctly as both a **specifier** and an **operator**, and explain its contract.
- Explain **why `noexcept` moves matter** to `std::vector` and other containers (the performance cliff from Ch 35).
- Write **conditional `noexcept(expr)`** that propagates the noexcept-ness of operations.
- State what happens when a `noexcept` function throws (`std::terminate`).
- Choose correctly among **`constexpr`**, **`consteval`**, **`constinit`**, and `const`.
- Apply modern **attributes** (`[[nodiscard]]`, `[[maybe_unused]]`, `[[likely]]`).
- Use **structured bindings** and **init-statements** in `if`/`switch`.
- Use the **vocabulary types**: `std::optional`, `std::variant`, `std::any`, `std::string_view`, `std::span`.
- Recognize and apply the **spaceship operator `<=>`**, designated initializers, and CTAD as modern idioms.

---

## 2. Prerequisites

- **Ch 34 — `constexpr`/`consteval`/`constinit`:** foundation for the compile-time part of this chapter.
- **Ch 35 — Move semantics:** the `noexcept`-move-vector connection is the practical crux of `noexcept`.
- **Ch 11 — Rule of 5** and **exception basics** (`throw`/`try`/`catch`): `noexcept` is about exception guarantees.
- **Ch 19 — RAII** (referenced): modern idioms lean on RAII.

---

## 3. Intuition & Real-World Analogy

### The problem `noexcept` solves

Exceptions are powerful but have a cost: to support them, the compiler must generate **unwinding** machinery (know how to destroy every live object if an exception propagates through). Some functions — swaps, destructors, moves — are *guaranteed* not to throw. If you **promise** that with `noexcept`, two things happen:

1. The compiler can **omit unwinding overhead** and optimize more aggressively.
2. **Other code can make decisions** based on the promise. The biggest example: `std::vector` will **move** your elements during reallocation *only if* your move constructor is `noexcept`; otherwise it **copies** them (to preserve the strong exception guarantee). So a missing `noexcept` silently turns O(1) moves into O(n) copies (Ch 35, §12).

### The problem the modern idioms solve

Modern C++ (11→20) added a toolbox that makes code **safer, clearer, and faster**:
- `std::optional` — "a value that might be absent" without sentinel hacks (`-1`, null).
- `std::variant` — a type-safe tagged union (no more `union` + manual tag).
- `std::string_view` / `std::span` — non-owning views that avoid copies.
- `[[nodiscard]]` — the compiler warns if you ignore an important return value.
- Structured bindings — `auto [a, b] = pair;` instead of `.first`/`.second`.
- `<=>` — write one comparison and get all six operators.

### Analogies

- **`noexcept` = a "no-return-policy" sign.** A shop that guarantees "no returns" (no exceptions thrown) lets the mall skip building return-desks (unwinding) near it and lets suppliers ship directly (move) instead of keeping backup copies.
- **`std::optional` = a box that may be empty**, with a clear "is there anything inside?" flag — versus using a magic value like `-1` to mean "nothing," which everyone forgets to check.
- **`string_view` = a window, not a copy.** You look *through* the window at someone else's string; you don't photocopy it.

---

## 4. Complete Explanation (Theory)

### 4.1 `noexcept` — the promise and the operator

`noexcept` has **two distinct roles**:

**(a) As a specifier** on a function declaration — a promise "this function will not throw":
```cpp
void f() noexcept;              // promises not to throw
void g() noexcept(true);        // same
void h() noexcept(false);       // may throw (same as no specifier, but explicit)
```

**(b) As an operator** — a compile-time query "would this expression throw?":
```cpp
bool a = noexcept(f());   // true if f() is declared noexcept
bool b = noexcept(1 + 1); // true (built-in ops don't throw)
```

The operator does **not evaluate** its argument (like `sizeof`); it just inspects whether the expression is declared non-throwing.

### 4.2 Why `noexcept` matters (the move/`vector` connection)

When `std::vector` grows and must reallocate, it needs to relocate existing elements to the new buffer. It uses `std::move_if_noexcept`:

- If the element's **move constructor is `noexcept`** → **move** each element (fast, O(1) each).
- If the move ctor **might throw** (not `noexcept`) → **copy** each element (slow), because if a move threw halfway, the vector couldn't restore the strong exception guarantee (some elements moved, source corrupted).

```cpp
struct Good { Good(Good&&) noexcept; };   // vector MOVES on growth
struct Bad  { Bad(Bad&&); };              // vector COPIES on growth (silent perf loss)
```

**Interview soundbite:** *"Mark move constructors and swaps `noexcept`, or `std::vector` reallocation will copy instead of move."*

Destructors are **implicitly `noexcept`** in C++11+; throwing from a destructor during stack unwinding calls `std::terminate`.

### 4.3 Conditional `noexcept(expr)`

Generic code often can't promise unconditionally — it depends on the type. Use `noexcept(bool-expr)`, commonly with the `noexcept` operator to *propagate*:

```cpp
template <class T>
void swap_(T& a, T& b) noexcept(std::is_nothrow_move_constructible_v<T> &&
                                std::is_nothrow_move_assignable_v<T>) {
    T tmp = std::move(a); a = std::move(b); b = std::move(tmp);
}

template <class T>
T make() noexcept(noexcept(T())) { return T(); }   // noexcept iff T() is noexcept
```

The pattern `noexcept(noexcept(expr))` reads: "this function is `noexcept` exactly when `expr` is `noexcept`."

### 4.4 What happens if a `noexcept` function throws

If an exception tries to escape a function marked `noexcept`, the runtime calls **`std::terminate()`** immediately (no unwinding beyond that point, no `catch` upstream can stop it). So `noexcept` is a *hard* promise — only mark functions `noexcept` when you're certain, or use conditional `noexcept`. This is why blindly slapping `noexcept` everywhere is dangerous.

### 4.5 `constexpr`/`consteval`/`constinit` recap & when to use each

(From Ch 34, consolidated as a *decision guide*:)

| Keyword | Meaning | Use when |
|---------|---------|----------|
| `const` | Runtime-immutable (may be runtime-initialized) | You just need "don't modify." |
| `constexpr` (var) | Must be a compile-time constant | You need a true compile-time constant (array size, template arg). |
| `constexpr` (fn) | *May* run at compile time or runtime | Function usable in constant expressions *and* at runtime. |
| `consteval` (fn) | *Must* run at compile time | Force compile-time (e.g., compile-time-only checks/factories). |
| `constinit` (var) | Static/thread-local initialized at compile time (mutable) | Avoid static-init-order fiasco / runtime init cost for a mutable global. |

Modern rule: mark functions `constexpr` when feasible (free capability), reach for `consteval`/`constinit` for the guarantees they add.

### 4.6 `[[nodiscard]]`, `[[maybe_unused]]`, `[[likely]]`/`[[unlikely]]`

**Attributes** are standardized annotations:

- **`[[nodiscard]]`** — warns if the return value is ignored. Put it on functions where discarding the result is a bug (`empty()`, factory functions, error codes):
```cpp
[[nodiscard]] bool empty() const;      // ignoring this is almost always a bug
[[nodiscard("check the error")]] int do_thing();  // C++20 reason string
```
- **`[[maybe_unused]]`** — suppresses "unused variable/parameter" warnings for intentionally-unused entities:
```cpp
[[maybe_unused]] int debugOnly = compute();
```
- **`[[likely]]` / `[[unlikely]]`** (C++20) — hint the optimizer about branch probability:
```cpp
if (ptr) [[likely]] { use(ptr); } else [[unlikely]] { handle_null(); }
```
- **`[[fallthrough]]`** — mark intentional `switch` fallthrough; **`[[deprecated]]`** — warn on use.

### 4.7 Structured bindings, `if`/`switch` with initializer

**Structured bindings** (C++17) unpack tuples, pairs, arrays, and structs into named variables:
```cpp
std::map<int, std::string> m;
for (const auto& [key, value] : m) { /* use key, value */ }
auto [x, y] = std::pair{1, 2.0};
```

**Init-statement in `if`/`switch`** (C++17) scopes a variable to the branch:
```cpp
if (auto it = m.find(k); it != m.end()) { use(it->second); }   // 'it' scoped to the if
switch (int v = get(); v) { case 1: ...; }
```

This keeps names tightly scoped and pairs naturally with `optional`/iterator returns.

### 4.8 `std::optional`, `std::variant`, `std::any`, `std::string_view`

- **`std::optional<T>`** (C++17) — holds a `T` or nothing. Replaces "sentinel value" and out-params:
```cpp
std::optional<int> parse(const std::string&);   // returns nullopt on failure
if (auto r = parse(s)) use(*r);                  // has_value() + operator*
```
- **`std::variant<Ts...>`** (C++17) — a type-safe union; access via `std::get`/`std::visit`:
```cpp
std::variant<int, std::string> v = 42;
std::visit([](auto&& x){ /* handle */ }, v);
```
- **`std::any`** (C++17) — holds a value of *any* type (type-erased); retrieve with `std::any_cast`. Use sparingly.
- **`std::string_view`** (C++17) — a non-owning `{ptr, len}` view over a character range; avoids copying substrings/parameters:
```cpp
void log(std::string_view msg);   // accepts std::string, const char*, literal — no copy
```
**Caveat:** `string_view`/`span` don't own; the underlying data must outlive the view (dangling risk).

### 4.9 RAII, `std::span`, designated initializers, `<=>`

- **`std::span<T>`** (C++20) — a non-owning view over a contiguous sequence (`{ptr, size}`); the array/vector analog of `string_view`.
- **Designated initializers** (C++20) — initialize aggregate members by name:
```cpp
struct Config { int width; int height; bool fullscreen; };
Config c{ .width = 800, .height = 600, .fullscreen = true };
```
- **Three-way comparison `<=>`** (the "spaceship," C++20) — define one operator and get `<,<=,>,>=,==,!=`:
```cpp
struct Point { int x, y; auto operator<=>(const Point&) const = default; };
```
`= default` synthesizes lexicographic comparison; `<=>` returns `std::strong_ordering`/`weak_ordering`/`partial_ordering`.

### 4.10 Modern idioms roundup

- **CTAD** (Ch 30): `std::lock_guard lk{m};` deduces the type.
- **`auto` return type**: `auto f() { return x; }` deduces; `decltype(auto)` preserves references.
- **`using` over `typedef`**: `using Id = std::uint64_t;` (also for alias templates).
- **`enum class`**: scoped, strongly-typed enums (no implicit int conversion, no name leakage).
- **`nullptr`** over `NULL`/`0`; **uniform initialization** `{}`; **`= delete`/`= default`** for special members.
- **Ranges** (Ch 28) and **`if constexpr`** (Ch 32) round out the modern style.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 `noexcept` two roles

```text
   SPECIFIER (a promise):     void f() noexcept;        // "won't throw"
   OPERATOR  (a query):       constexpr bool b = noexcept(f());  // true/false, no eval
```

### 5.2 The vector reallocation decision

```text
   vector grows → needs to relocate elements
                    │
         move ctor noexcept?
          ┌─────────┴─────────┐
         YES                  NO
          │                    │
      MOVE each (O(1))     COPY each (O(n))  ← silent performance cliff
   (mark your move ctor noexcept!)
```

### 5.3 Throwing from `noexcept` → terminate

```text
   void f() noexcept { throw X{}; }
                    │  exception tries to escape
                    ▼
              std::terminate()   (no catch can stop it)
```

### 5.4 Compile-time keyword decision

```text
   need compile-time CONSTANT value?  ── yes ─► constexpr (var)
   function usable in constexpr?      ── yes ─► constexpr (fn)
   MUST be compile-time only?         ── yes ─► consteval
   mutable global, compile-time init? ── yes ─► constinit
   just immutable?                    ── yes ─► const
```

### 5.5 optional / variant / view

```text
   optional<int> :  [ has? | value ]   (0 or 1 value)
   variant<A,B>  :  [ tag  | A or B ]   (exactly one, type-safe)
   string_view   :  [ ptr ]──► "someone else's chars"  (non-owning, no copy)
   span<T>       :  [ ptr | size ]──► contiguous elements (non-owning)
```

---

## 6. Syntax Reference

```cpp
#include <optional>
#include <variant>
#include <string_view>
#include <span>
#include <type_traits>

// ---- noexcept ----
void f() noexcept;                                   // specifier
void g() noexcept(false);                            // may throw
template<class T> void s(T&) noexcept(std::is_nothrow_move_constructible_v<T>);
static_assert(noexcept(f()));                        // operator (compile-time query)
template<class T> T mk() noexcept(noexcept(T()));    // propagate

// ---- compile-time keywords ----
constexpr int N = 10;            // compile-time constant
constexpr int sq(int x){ return x*x; }   // usable at compile & run time
consteval int must(int x){ return x+1; } // compile-time only
constinit int g_id = must(41);   // compile-time init, mutable

// ---- attributes ----
[[nodiscard]] bool ok();
[[maybe_unused]] int tmp = 0;
if (cond) [[likely]] { } else [[unlikely]] { }

// ---- structured bindings & init-if ----
auto [a, b] = std::pair{1, 2};
if (auto it = m.find(k); it != m.end()) { }

// ---- vocabulary types ----
std::optional<int> o = 5; if (o) use(*o);
std::variant<int, std::string> v = "x"; std::visit(vis, v);
void log(std::string_view sv);
void sum(std::span<const int> data);

// ---- spaceship & designated init ----
struct P { int x,y; auto operator<=>(const P&) const = default; };
struct C { int w; int h; }; C c{ .w = 4, .h = 3 };
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `noexcept` specifier and operator

```cpp
// ex1_noexcept.cpp
#include <iostream>

void safe() noexcept {}
void risky() {}

int main() {
    std::cout << std::boolalpha;
    std::cout << noexcept(safe())  << '\n';   // true
    std::cout << noexcept(risky()) << '\n';   // false
    std::cout << noexcept(1 + 2)   << '\n';   // true (built-in)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_noexcept.cpp -o ex1 && ./ex1
```

Expected output:

```text
true
false
true
```

### Example 2 — Conditional `noexcept` that propagates

```cpp
// ex2_conditional.cpp
#include <iostream>
#include <type_traits>
#include <utility>

template <class T>
void my_swap(T& a, T& b)
    noexcept(std::is_nothrow_move_constructible_v<T> &&
             std::is_nothrow_move_assignable_v<T>) {
    T t = std::move(a);
    a = std::move(b);
    b = std::move(t);
}

struct Nothrow { Nothrow() = default; Nothrow(Nothrow&&) noexcept = default;
                 Nothrow& operator=(Nothrow&&) noexcept = default; };

int main() {
    std::cout << std::boolalpha;
    int x = 1, y = 2;
    std::cout << noexcept(my_swap(x, y)) << '\n';        // true (int)
    Nothrow a, b;
    std::cout << noexcept(my_swap(a, b)) << '\n';        // true
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_conditional.cpp -o ex2 && ./ex2
```

Expected output:

```text
true
true
```

### Example 3 — `[[nodiscard]]` catches an ignored result

```cpp
// ex3_nodiscard.cpp
#include <iostream>

[[nodiscard]] bool is_valid(int x) { return x >= 0; }

int main() {
    if (is_valid(5)) std::cout << "ok\n";   // used → fine
    // is_valid(5);   // if uncommented: warning "ignoring return value of ..."
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_nodiscard.cpp -o ex3 && ./ex3
```

Expected output:

```text
ok
```

### Example 4 — `std::optional` and structured bindings

```cpp
// ex4_optional.cpp
#include <iostream>
#include <optional>
#include <string>
#include <map>

std::optional<int> to_int(const std::string& s) {
    try { return std::stoi(s); }
    catch (...) { return std::nullopt; }
}

int main() {
    if (auto v = to_int("123"); v) std::cout << "parsed " << *v << '\n';
    if (auto v = to_int("abc"); !v) std::cout << "parse failed\n";

    std::map<std::string, int> ages{{"Ada", 36}, {"Bo", 29}};
    for (const auto& [name, age] : ages)
        std::cout << name << " = " << age << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_optional.cpp -o ex4 && ./ex4
```

Expected output:

```text
parsed 123
parse failed
Ada = 36
Bo = 29
```

### Example 5 — `std::variant` with `std::visit`

```cpp
// ex5_variant.cpp
#include <iostream>
#include <variant>
#include <string>

int main() {
    std::variant<int, double, std::string> v;
    v = 42;
    std::visit([](auto&& x){ std::cout << "value: " << x << '\n'; }, v);
    v = std::string{"hello"};
    std::visit([](auto&& x){ std::cout << "value: " << x << '\n'; }, v);
    std::cout << "index = " << v.index() << '\n';   // 2 (string)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex5_variant.cpp -o ex5 && ./ex5
```

Expected output:

```text
value: 42
value: hello
index = 2
```

### Example 6 — `string_view`, spaceship `<=>`, designated init

```cpp
// ex6_modern.cpp
#include <iostream>
#include <string_view>
#include <compare>

void greet(std::string_view name) {          // no copy of the argument
    std::cout << "Hello, " << name << "!\n";
}

struct Version {
    int major, minor, patch;
    auto operator<=>(const Version&) const = default;   // all 6 comparisons
};

struct Rect { int w; int h; };

int main() {
    greet("World");                 // literal → string_view, no allocation
    std::string s = "Ada";
    greet(s);                       // std::string → string_view, no copy

    Version a{1, 2, 0}, b{1, 3, 0};
    std::cout << std::boolalpha << (a < b) << ' ' << (a == a) << '\n';  // true true

    Rect r{ .w = 800, .h = 600 };   // designated initializers
    std::cout << r.w << 'x' << r.h << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex6_modern.cpp -o ex6 && ./ex6
```

Expected output:

```text
Hello, World!
Hello, Ada!
true true
800x600
```

---

## 8. Step-by-Step Walkthrough

Trace the `noexcept`-vs-copy behaviour that makes this topic matter, using a `vector<T>` reallocation.

**Setup.** `std::vector<T> v` with `capacity == size == 2`. We call `v.push_back(x)`, which needs more room → reallocation.

**Step 1 — Allocate a bigger buffer.** `vector` requests memory for (typically) 4 elements.

**Step 2 — Decide: move or copy the 2 existing elements?** The implementation calls `std::move_if_noexcept(elem)` for each. This checks `std::is_nothrow_move_constructible_v<T>`:
- If **`T`'s move ctor is `noexcept`** → `move_if_noexcept` yields an **rvalue** → the **move constructor** runs → O(1) pointer steal per element.
- If **not `noexcept`** (and `T` is copyable) → `move_if_noexcept` yields an **lvalue** → the **copy constructor** runs → O(n) duplication per element.

**Step 3 — Why the pessimism?** `vector::push_back` offers the **strong exception guarantee**: if anything throws, the vector is unchanged. If it *moved* elements and the 3rd move threw, the first 2 sources are already gutted — the vector couldn't roll back. Copying is safe to roll back (originals untouched), so a *potentially-throwing* move forces a copy.

**Step 4 — The fix.** Declare `T`'s move constructor (and move assignment) `noexcept`. Now `move_if_noexcept` picks moves, and reallocation is fast. This single keyword can change a hot loop's complexity.

**Step 5 — Verify.** Use a tracing type (as in Ch 35, Example 5): with `noexcept` you see `move` on growth; remove it and you see `copy`. The `noexcept` operator lets generic code *query* this and propagate it (Example 2).

**Interview takeaway:** `noexcept` isn't just documentation — the standard library *branches on it* at compile time, so it has direct, measurable performance consequences.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/14/17/20) |
|--------|-------------------|--------------------------|
| Exception spec | `throw()` / dynamic specs (deprecated, removed) | `noexcept` / `noexcept(expr)` |
| "Maybe a value" | Sentinels (`-1`, null), out-params | `std::optional` |
| Tagged union | `union` + manual tag enum | `std::variant` + `std::visit` |
| Any type | `void*` + casts | `std::any` |
| Pass a string cheaply | `const std::string&` (still copies from `const char*`) | `std::string_view` |
| Array + size params | pointer + length pair | `std::span` |
| Comparisons | Write all 6 operators | `operator<=>` `= default` |
| Unpack pair | `.first`/`.second` | Structured bindings |
| Ignore-return safety | Comments/hope | `[[nodiscard]]` |
| Enums | unscoped `enum` (leaks, implicit int) | `enum class` (scoped, typed) |
| Null pointer | `NULL`/`0` | `nullptr` |

Legacy note: C++ once had *dynamic exception specifications* (`throw(int, char)`); they were error-prone, hurt performance, were deprecated in C++11, and removed in C++17. `noexcept` is the surviving, useful form.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| "No-throw" marker | `noexcept` | N/A | (no equivalent; `throws` is opposite) | functions don't throw; use `Result`/`panic` | N/A |
| Optional/absent | `std::optional` | null pointer | `Optional<T>` | `Option<T>` | `None` |
| Tagged union | `std::variant` | `union`+tag | sealed classes / `Object` | `enum` (sum type) | class hierarchy / union types |
| Non-owning view | `string_view`/`span` | pointer+len | `CharSequence`/arrays | `&str`/slices `&[T]` | `memoryview` |
| Ignore-return warning | `[[nodiscard]]` | none | none (some tools) | `#[must_use]` | none |
| Three-way compare | `<=>` | manual | `compareTo` | `Ord`/`PartialOrd` | `__lt__` etc. |
| Compile-time const | `constexpr`/`consteval` | macros | none | `const fn` | none |

**Big picture:** Rust is the closest cousin — `Option<T>` (≈`optional`), `Result`/`enum` (≈`variant`), `&str`/`&[T]` (≈`string_view`/`span`), `#[must_use]` (≈`[[nodiscard]]`), and `const fn` (≈`constexpr`). Rust makes many of these *the default and enforced*; C++ offers them as opt-in library/language features. Java/Python provide `Optional`/`None` but rely on GC and runtime typing rather than compile-time value semantics.

---

## 11. Compiler Behavior & Memory Implications

- **`noexcept` reduces code size and enables optimization.** The compiler can omit exception-unwinding tables/landing pads for `noexcept` functions and reorder/inline more freely. It's part of the function's **type** in C++17+ (affects function-pointer compatibility).
- **`move_if_noexcept` is a compile-time branch:** the container inspects `is_nothrow_move_constructible` and emits either move or copy code — no runtime check.
- **`std::optional<T>`** stores a `T` (in-place, no heap) plus a `bool` flag → `sizeof(optional<T>)` ≈ `sizeof(T)` + alignment padding for the flag. No dynamic allocation.
- **`std::variant<Ts...>`** stores the largest alternative in-place plus a small index → `sizeof` ≈ max member size + index; no heap.
- **`std::any`** may allocate on the heap for large/non-trivial types (small-buffer optimization for small ones) — heavier than `variant`/`optional`.
- **`string_view`/`span`** are just `{pointer, size}` — trivially copyable, cheap to pass by value, but **own nothing** (dangling if the source dies).
- **`<=>` `= default`** generates the comparison members; the compiler synthesizes lexicographic logic with no extra runtime cost versus hand-written comparisons.

---

## 12. Performance Considerations

- **`noexcept` moves/swaps are the highest-leverage win here** — they flip container reallocation from copy to move (Ch 35). Always `noexcept` your move ctor, move assign, and `swap`.
- **`string_view`/`span` avoid copies**: taking `std::string_view` instead of `const std::string&` avoids constructing a temporary `std::string` from a `const char*` literal, and avoids substring copies (`sv.substr` is O(1)).
- **`optional`/`variant` are stack-based** (no allocation) — cheap; `any` may allocate — use it sparingly in hot paths.
- **`[[likely]]/[[unlikely]]`** guide branch layout; use only when you have real profiling data (misuse can hurt).
- **`constexpr` precomputation** moves work to compile time (Ch 34) — zero runtime cost for constants/tables.
- **`<=>`** lets the compiler generate efficient comparisons and can enable optimizations (e.g., memcmp for trivially-comparable members) that hand-written operators might miss.
- **Beware dangling views**: a `string_view` to a temporary is a correctness (and thus catastrophic performance/UB) bug, not a speed one — measure and sanitize (`-fsanitize=address`).

---

## 13. Common Mistakes

- **Forgetting `noexcept` on move ctor/assign/`swap`** → `vector` copies on reallocation (silent O(n) cost).
- **Marking a function `noexcept` that can throw** → `std::terminate` at runtime if it does. Use conditional `noexcept` for generic code.
- **Confusing the `noexcept` specifier with the operator** — `void f() noexcept` (promise) vs `noexcept(f())` (query).
- **`std::optional` deref without checking** (`*opt` when empty) → UB. Check `if (opt)` / use `.value()` (throws) or `.value_or(default)`.
- **Dangling `string_view`/`span`** — viewing a temporary or a destroyed buffer. Never return a `string_view` to a local `std::string`.
- **`std::variant` wrong `std::get`** (`get<int>` when it holds a string) → throws `std::bad_variant_access`. Use `std::visit` or `std::get_if`.
- **Ignoring `[[nodiscard]]` returns** — warnings you should heed (e.g., error codes, `empty()` vs `clear()`).
- **Using `const` where `constexpr` is needed** — `const` may be runtime-initialized; array sizes/template args need `constexpr`.
- **`enum` (unscoped) leaking names / implicit int conversions** — prefer `enum class`.
- **Overusing `std::any`** where `variant`/`optional`/a base class would be clearer and faster.
- **`operator<=>` = default with members that aren't comparable** → the defaulted comparison is deleted; ensure all members support the ordering.

---

## 14. Best Practices & Coding Standards

- **Mark move constructor, move assignment, `swap`, and destructors `noexcept`** (Core Guidelines **C.66**, **C.85**, **E.16**). Use conditional `noexcept` in generic code.
- **Only promise `noexcept` when true** — a false promise risks `std::terminate`.
- **Use `[[nodiscard]]`** on functions whose result must be used (factories, `empty()`, error codes, allocations).
- **Prefer `std::optional`** over sentinel values/out-params for "maybe a value" (F.20-style return semantics).
- **Prefer `std::variant` + `std::visit`** over `union`+tag or inheritance for closed sets of alternatives.
- **Prefer `std::string_view`/`std::span`** for non-owning read-only parameters; document lifetime requirements to avoid dangling.
- **Use structured bindings and init-`if`** to keep scopes tight and code readable.
- **Default `operator<=>`** for value types needing ordering; use designated initializers for clear aggregate construction.
- **Prefer `enum class`, `nullptr`, `using`, `= default`/`= delete`, uniform init** — the baseline modern style.
- **Mark functions `constexpr`** when feasible; reach for `consteval`/`constinit` for guarantees.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"What does `noexcept` do, and why does it matter for `std::vector`?"* — Promise + `move_if_noexcept` → move vs copy on growth.
- *"Difference between the `noexcept` specifier and operator?"* — Promise vs compile-time query; conditional `noexcept(noexcept(expr))`.
- *"What happens if a `noexcept` function throws?"* — `std::terminate`.
- *"When would you use `std::optional` vs `std::variant` vs `std::any`?"* — absent value / closed alternatives / type-erased any.
- *"Why `string_view`, and what's the danger?"* — non-owning, no copy; dangling.
- *"What does `operator<=>` give you?"* — all six comparisons from one.
- *"`const` vs `constexpr` vs `consteval` vs `constinit`?"* — the decision guide.

**Real industry usage:**

- **`noexcept` on moves/swaps** is a standard review requirement in performance-critical code (containers, HFT, engines).
- **`std::optional`** is ubiquitous for fallible lookups/parsing APIs; **`std::variant`** for state machines, ASTs, and message types.
- **`std::string_view`/`std::span`** are the modern way to pass buffers without copies — pervasive in parsers, networking, and APIs.
- **`[[nodiscard]]`** is applied across standard and company libraries to catch ignored errors/handles.
- **`<=>`** dramatically reduces boilerplate for comparable value types.
- **`constinit`** eliminates static-init-order bugs and startup cost in systems code; **`consteval`** powers compile-time format-string/config validation.

---

## 16. FAQs

**Q: What does `noexcept` actually guarantee?**
A: That the function will not let an exception escape. If one tries to, `std::terminate` is called. It also lets the compiler skip unwinding overhead and lets library code (like `vector`) branch on the promise.

**Q: Why must move constructors be `noexcept`?**
A: `std::vector` (and other containers) use `move_if_noexcept` during reallocation: they move elements only if the move is `noexcept`, otherwise they copy (to keep the strong exception guarantee). A non-`noexcept` move silently becomes a copy.

**Q: `noexcept` specifier vs operator?**
A: The *specifier* `void f() noexcept` is a promise. The *operator* `noexcept(expr)` is a compile-time query (`true`/`false`) that doesn't evaluate `expr`. `noexcept(noexcept(expr))` makes a function's promise depend on `expr`.

**Q: `std::optional` vs `std::variant` vs `std::any`?**
A: `optional<T>` = a `T` or nothing. `variant<Ts...>` = exactly one of a *fixed* set of types (type-safe union). `any` = a value of *any* type (type-erased, may allocate). Prefer the most specific one.

**Q: What's the danger with `string_view`/`span`?**
A: They don't own their data. If the underlying buffer is destroyed (e.g., a temporary `std::string`), the view **dangles** → UB. Ensure the source outlives the view; never return a view to a local.

**Q: What does `operator<=>` give me?**
A: One three-way comparison from which the compiler derives `<`, `<=`, `>`, `>=` (and `==`/`!=` when defaulted). It returns an ordering category (`strong_ordering`, etc.).

**Q: `const` vs `constexpr`?**
A: `const` = runtime-immutable (may be initialized at runtime). `constexpr` = a compile-time constant (usable as array size, template arg). Use `constexpr` when you need a true compile-time value.

**Q: Should I put `noexcept` on everything?**
A: No. Only where you can guarantee no throw. Over-promising risks `std::terminate`. Do prioritize move ops, swaps, and destructors.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `noexcept` as a specifier means the function:
   A) Is fast B) Promises not to throw C) Is inline D) Is const
2. `noexcept(expr)` as an operator:
   A) Evaluates expr B) Returns whether expr is non-throwing (no eval) C) Throws D) Is runtime
3. If a `noexcept` function throws:
   A) It's caught B) `std::terminate` is called C) UB silently D) It returns
4. `std::vector` moves elements on reallocation only if the move ctor is:
   A) `const` B) `noexcept` C) `virtual` D) `explicit`
5. Destructors in C++11+ are implicitly:
   A) `noexcept` B) throwing C) `virtual` D) `constexpr`
6. `std::optional<int>` holds:
   A) Exactly one int always B) An int or nothing C) Any type D) Multiple ints
7. `std::variant<int,string>` accessed with the wrong `get` type:
   A) Returns 0 B) Throws `bad_variant_access` C) UB D) Compiles error
8. `std::string_view` is:
   A) An owning string B) A non-owning view (ptr+len) C) A copy D) Heap-allocated
9. `[[nodiscard]]` causes:
   A) An error if used B) A warning if the return is ignored C) Faster code D) Inlining
10. `operator<=>` `= default` generates:
    A) Only `==` B) All six comparisons C) Only `<` D) Nothing
11. `consteval` functions:
    A) May run at runtime B) Must run at compile time C) Are macros D) Are const
12. `constinit` guarantees:
    A) Immutability B) Compile-time initialization (mutable) C) Thread safety D) noexcept
13. Structured binding `auto [a,b] = pair;`:
    A) Copies pair into a,b names B) Is illegal C) Requires tuple only D) Runtime cost
14. `noexcept(noexcept(T()))` means the function is noexcept:
    A) Always B) When `T()` is noexcept C) Never D) When T is const
15. `std::any` retrieval uses:
    A) `std::get` B) `std::any_cast` C) `std::visit` D) `.value()`
16. `if (auto x = f(); x)` scopes `x` to:
    A) The whole function B) The if/else C) Global D) The class
17. Which avoids copying a substring?
    A) `std::string::substr` B) `string_view::substr` C) `strcpy` D) `+`
18. `[[likely]]` is a:
    A) Requirement B) Optimizer branch hint C) Trait D) noexcept variant
19. `enum class` differs from `enum` by being:
    A) Faster B) Scoped & strongly typed C) Larger D) virtual
20. Passing a large read-only array is best done with:
    A) Copy B) `std::span<const T>` C) `std::any` D) `void*`

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
void f() noexcept {} void g() {}
int main(){ std::cout<<std::boolalpha<<noexcept(f())<<noexcept(g()); }
```
2.
```cpp
#include <iostream>
#include <optional>
std::optional<int> o;
int main(){ std::cout<<o.value_or(-1); o=7; std::cout<<o.value_or(-1); }
```
3.
```cpp
#include <iostream>
#include <variant>
int main(){ std::variant<int,double> v=3.5; std::cout<<v.index(); }
```
4.
```cpp
#include <iostream>
#include <string_view>
int main(){ std::string_view s="hello world"; std::cout<<s.substr(6); }
```
5.
```cpp
#include <iostream>
#include <compare>
struct P{ int x,y; auto operator<=>(const P&)const=default; };
int main(){ P a{1,2},b{1,3}; std::cout<<std::boolalpha<<(a<b)<<(a==a); }
```
6.
```cpp
#include <iostream>
#include <map>
int main(){ std::map<int,int> m{{1,10},{2,20}}; for(auto[k,v]:m) std::cout<<k<<v; }
```
7.
```cpp
#include <iostream>
consteval int inc(int x){ return x+1; }
int main(){ constexpr int a=inc(41); std::cout<<a; }
```
8.
```cpp
#include <iostream>
#include <optional>
int main(){ std::optional<int> o=5; if(o) std::cout<<"has"<<*o; }
```
9.
```cpp
#include <iostream>
struct R{ int w,h; };
int main(){ R r{.w=3,.h=4}; std::cout<<r.w*r.h; }
```
10.
```cpp
#include <iostream>
#include <type_traits>
struct A{ A(A&&)noexcept{} A(){} };
int main(){ std::cout<<std::boolalpha<<std::is_nothrow_move_constructible_v<A>; }
```

### 17.3 Debugging (10)

1. `vector<Widget>` reallocation copies instead of moving. Diagnose and fix.
2. A `noexcept` function occasionally calls `new` (which can throw) and crashes with terminate. Fix (two options).
3. `*opt` dereferenced when `opt` is empty → crash. Fix safely.
4. `return std::string_view(local_string);` from a function → garbage/crash at caller. Why, fix?
5. `std::get<int>(v)` when the variant holds a `double` throws. Fix to safe access.
6. `const int n = f(); int arr[n];` errors. Fix.
7. A `[[nodiscard]]` factory's result is ignored, leaking. What does the compiler tell you and how to fix?
8. `operator<=>` `= default` is deleted because a member is a raw pointer with no ordering. Fix conceptually.
9. `enum Color{ Red };` collides with another `Red` elsewhere. Fix.
10. A generic `swap` is unconditionally `noexcept` but `T`'s move can throw → terminate. Fix.

### 17.4 Coding (10)

1. Write a move ctor/assign for a resource class, both `noexcept`, and static_assert `is_nothrow_move_constructible`.
2. Write a conditional-`noexcept` generic `move_into(dst, src)`.
3. Write a `[[nodiscard]] std::optional<int> safe_div(int,int)` returning nullopt on divide-by-zero.
4. Write a function taking `std::string_view` and counting vowels (no copies).
5. Write a `std::variant<Circle, Square>` and an area `std::visit`.
6. Use structured bindings to iterate a `std::map` and sum values.
7. Add `operator<=>` `= default` to a `Version{major,minor,patch}` and sort a vector of them.
8. Write a function taking `std::span<const int>` and returning the max.
9. Use an init-`if` with `map::find` to look up and use a value safely.
10. Write a `constinit` global initialized by a `consteval` function and mutate it in `main`.

### 17.5 Advanced Coding (5)

1. Implement `expected`-like `Result<T,E>` using `std::variant<T,E>` with `has_value`, `value`, `error`; add `[[nodiscard]]`.
2. Implement a type-safe visitor with the `overloaded` idiom (Ch 31) over a `std::variant`.
3. Implement a `noexcept`-correct generic `Stack<T>` whose `push` uses move and whose `swap` is conditionally `noexcept`.
4. Implement a small `string_view`-based tokenizer that splits without allocating, returning `std::vector<std::string_view>` into the original buffer; document the lifetime contract.
5. Implement a `constexpr` + `consteval` compile-time config validator that rejects invalid settings at compile time via `static_assert`.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Our `vector<Order>` is slow to grow. What one keyword likely fixes it and why?" *Expected: `noexcept` on the move ctor.*
2. **(Bloomberg-style)** "Replace our error-code-returning API with something that can't be silently ignored." *Expected: `std::optional`/`expected` + `[[nodiscard]]`.*
3. **(Meta-style)** "We pass `const std::string&` everywhere but still see allocations from `const char*` literals. Fix." *Expected: `std::string_view`.*
4. **(Systems-style)** "Design a message type that is one of N variants and dispatch on it type-safely." *Expected: `std::variant` + `std::visit`.*
5. **(NVIDIA-style)** "Validate kernel launch parameters at compile time so bad configs don't build." *Expected: `consteval`/`constexpr` + `static_assert`.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑A, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑A, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `truefalse`.
2. `-17` — empty → `-1`, then `o=7` → `7`. Output `-17`.
3. `1` — variant holds a `double` (index 1).
4. `world` — `substr(6)` of "hello world".
5. `truetrue` — `a<b` true, `a==a` true.
6. `110220` — pairs (1,10),(2,20) printed as `1``10``2``20`.
7. `42`.
8. `has5`.
9. `12` — 3*4.
10. `true`.

**Debugging:**
1. `Widget`'s move ctor isn't `noexcept`; `vector` uses `move_if_noexcept` → copies. Add `noexcept` to the move ctor (and move assign).
2. Either (a) remove `noexcept` (the function can throw), or (b) ensure it can't throw (pre-allocate / use `new(nothrow)` and handle null). Don't promise `noexcept` for code that may throw.
3. Check first: `if (opt) use(*opt);` or `opt.value_or(default)`; `.value()` throws if empty (also acceptable if you want an exception).
4. The `string_view` points into `local_string`, which is destroyed on return → dangling. Return a `std::string` (owning), or take the buffer from a longer-lived source.
5. Use `std::get_if<int>(&v)` (returns nullptr if wrong) or `std::visit`, or check `v.index()` first.
6. `const` may be runtime-initialized. Use `constexpr int n = f();` with `f` `constexpr`.
7. Compiler warns "ignoring return value of function declared 'nodiscard'." Capture and use the result (e.g., store the returned handle).
8. Defaulted `<=>` requires all members be comparable; a raw pointer has no meaningful ordering by default (well, it does compare, but often you want value semantics). Provide a custom comparison or make the member comparable (e.g., compare pointee or use a smart pointer/`std::compare_three_way`).
9. Use `enum class Color { Red };` (scoped) so `Color::Red` doesn't collide.
10. Make it conditionally `noexcept`: `noexcept(std::is_nothrow_move_constructible_v<T> && std::is_nothrow_move_assignable_v<T>)`.

**Coding (reference solutions):**

1.
```cpp
#include <type_traits>
#include <utility>
struct Res {
    int* p;
    Res(): p(new int(0)) {}
    ~Res(){ delete p; }
    Res(Res&& o) noexcept : p(o.p){ o.p=nullptr; }
    Res& operator=(Res&& o) noexcept { if(this!=&o){ delete p; p=o.p; o.p=nullptr; } return *this; }
    Res(const Res&)=delete;
};
static_assert(std::is_nothrow_move_constructible_v<Res>);
int main(){}
```
2.
```cpp
#include <utility>
#include <type_traits>
template<class T> void move_into(T& dst, T& src)
    noexcept(std::is_nothrow_move_assignable_v<T>) { dst = std::move(src); }
int main(){ int a=1,b=2; move_into(a,b); }
```
3.
```cpp
#include <optional>
[[nodiscard]] std::optional<int> safe_div(int a,int b){
    if(b==0) return std::nullopt; return a/b;
}
int main(){ auto r=safe_div(6,2); return r? *r : -1; }
```
4.
```cpp
#include <string_view>
#include <iostream>
int count_vowels(std::string_view s){
    int c=0; for(char ch: s) if(ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u') ++c; return c;
}
int main(){ std::cout<<count_vowels("education")<<'\n'; } // 5
```
5.
```cpp
#include <variant>
#include <iostream>
struct Circle{ double r; };
struct Square{ double s; };
int main(){
    std::variant<Circle,Square> shape = Circle{2.0};
    double area = std::visit([](auto&& x)->double{
        if constexpr(std::is_same_v<std::decay_t<decltype(x)>,Circle>) return 3.14159*x.r*x.r;
        else return x.s*x.s;
    }, shape);
    std::cout<<area<<'\n';
}
```
6.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<std::string,int> m{{"a",1},{"b",2}}; int sum=0;
    for(const auto&[k,v]:m){ (void)k; sum+=v; } std::cout<<sum<<'\n'; } // 3
```
7.
```cpp
#include <compare>
#include <vector>
#include <algorithm>
#include <iostream>
struct Version{ int major,minor,patch; auto operator<=>(const Version&)const=default; };
int main(){
    std::vector<Version> v{{1,2,0},{1,0,5},{1,2,1}};
    std::sort(v.begin(), v.end());
    for(auto&x:v) std::cout<<x.major<<'.'<<x.minor<<'.'<<x.patch<<' ';
    std::cout<<'\n';
}
```
8.
```cpp
#include <span>
#include <algorithm>
#include <iostream>
int max_of(std::span<const int> d){ return *std::max_element(d.begin(), d.end()); }
int main(){ int a[]{3,9,2,7}; std::cout<<max_of(a)<<'\n'; } // 9
```
9.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<std::string,int> m{{"x",42}};
    if(auto it=m.find("x"); it!=m.end()) std::cout<<it->second<<'\n'; } // 42
```
10.
```cpp
#include <iostream>
consteval int start(){ return 100; }
constinit int g = start();
int main(){ std::cout<<g<<'\n'; g=200; std::cout<<g<<'\n'; } // 100 then 200
```

**Advanced (reference sketches):**

1.
```cpp
#include <variant>
#include <string>
#include <iostream>
template<class T, class E>
class [[nodiscard]] Result {
    std::variant<T,E> v_;
public:
    Result(T t): v_(std::move(t)) {}
    static Result fail(E e){ Result r{T{}}; r.v_=std::move(e); return r; }
    bool has_value() const { return v_.index()==0; }
    const T& value() const { return std::get<0>(v_); }
    const E& error() const { return std::get<1>(v_); }
};
int main(){ Result<int,std::string> r{5}; std::cout<<std::boolalpha<<r.has_value()<<r.value()<<'\n'; }
```
2.
```cpp
#include <variant>
#include <iostream>
#include <string>
template<class...Fs> struct overloaded: Fs... { using Fs::operator()...; };
template<class...Fs> overloaded(Fs...)->overloaded<Fs...>;
int main(){
    std::variant<int,std::string> v = std::string{"hi"};
    std::visit(overloaded{
        [](int i){ std::cout<<"int "<<i<<'\n'; },
        [](const std::string& s){ std::cout<<"str "<<s<<'\n'; }
    }, v);
}
```
3.
```cpp
#include <vector>
#include <utility>
#include <type_traits>
template<class T> class Stack {
    std::vector<T> d_;
public:
    void push(T x){ d_.push_back(std::move(x)); }
    void swap(Stack& o) noexcept(std::is_nothrow_swappable_v<std::vector<T>>){ d_.swap(o.d_); }
};
int main(){ Stack<int> a,b; a.push(1); a.swap(b); }
```
4.
```cpp
#include <string_view>
#include <vector>
#include <iostream>
std::vector<std::string_view> split(std::string_view s, char sep){
    std::vector<std::string_view> out; std::size_t start=0;
    for(std::size_t i=0;i<=s.size();++i){
        if(i==s.size()||s[i]==sep){ out.push_back(s.substr(start,i-start)); start=i+1; }
    }
    return out;   // views into the ORIGINAL buffer — it must outlive the result
}
int main(){ std::string data="a,bb,ccc"; for(auto t: split(data,',')) std::cout<<t<<'|'; std::cout<<'\n'; }
// a|bb|ccc|
```
5.
```cpp
struct Config{ int threads; int buffer; };
consteval bool valid(Config c){ return c.threads>0 && c.threads<=64 && c.buffer>=1024; }
constexpr Config kCfg{ .threads=8, .buffer=4096 };
static_assert(valid(kCfg), "invalid configuration");
int main(){}
```

---

## 18. Memory Tricks

- **"`noexcept` or `vector` copies."** The one thing to remember about move performance.
- **"Specifier promises, operator asks."** `f() noexcept` vs `noexcept(f())`.
- **"Break the promise → `terminate`."** Throwing from `noexcept` ends the program.
- **"`optional` = maybe; `variant` = one-of; `any` = anything."**
- **"`view`/`span` = borrow, don't own."** Watch dangling.
- **"`<=>` = one to rule all six."** One spaceship → all comparisons.
- **"`const` locks, `constexpr` computes, `consteval` insists, `constinit` seeds."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** **`noexcept`** is both a **specifier** (a promise a function won't throw) and an **operator** (a compile-time query of whether an expression can throw). Its most important practical effect: `std::vector` (via `move_if_noexcept`) **moves** elements on reallocation only if the move constructor is `noexcept`, else it **copies** — so marking moves/swaps `noexcept` is a high-leverage performance fix. Breaking the promise (throwing from a `noexcept` function) calls **`std::terminate`**; for generic code use **conditional `noexcept(expr)`**, often `noexcept(noexcept(...))`, to propagate. On the compile-time axis, choose **`const`** (immutable), **`constexpr`** (compile-time constant / dual-use function), **`consteval`** (compile-time-only), or **`constinit`** (compile-time-initialized mutable static). Modern C++ also brings a toolbox: **`[[nodiscard]]`/`[[maybe_unused]]`/`[[likely]]`** attributes; **structured bindings** and **init-`if`/`switch`** for tight, readable scopes; and the **vocabulary types** — **`std::optional`** (maybe a value), **`std::variant`** (type-safe one-of), **`std::any`** (type-erased), **`std::string_view`/`std::span`** (non-owning views, watch dangling). Rounding it out: **`operator<=>`** (`= default`) synthesizes all comparisons, **designated initializers** name aggregate members, and CTAD/`auto`/`enum class`/`nullptr`/`= default`/`= delete` define idiomatic modern style.

**Pointer-based recap:**
- → **`noexcept` specifier** = "won't throw"; **operator** `noexcept(expr)` = compile-time query (no eval).
- → **Move/swap `noexcept`** → `vector` moves on growth; else it **copies** (perf cliff).
- → **Throw from `noexcept`** → `std::terminate`; use conditional `noexcept(noexcept(...))` in generics.
- → **`const`/`constexpr`/`consteval`/`constinit`**: immutable / compile-const / compile-only / compile-init-mutable.
- → **Attributes**: `[[nodiscard]]` (warn on ignore), `[[maybe_unused]]`, `[[likely]]`/`[[unlikely]]`.
- → **Structured bindings** `auto [a,b] = ...;` + **init-`if`** `if (auto x = f(); x)`.
- → **`optional`** = maybe-value; **`variant`** = type-safe one-of (`visit`); **`any`** = type-erased.
- → **`string_view`/`span`** = non-owning views (no copy) → beware dangling.
- → **`operator<=>` = default** → all six comparisons; **designated initializers** `{.x=1}`.
- → Idioms: CTAD, `auto`/`decltype(auto)` returns, `enum class`, `nullptr`, `= default`/`= delete`.

---

## 20. Revision Notes + Cheat Sheet

```text
┌─────────────── noexcept / MODERN IDIOMS CHEAT SHEET ───────────────┐
│ noexcept SPECIFIER: void f() noexcept;   // promise (throw→terminate)│
│ noexcept OPERATOR : noexcept(expr)       // compile-time query, no eval│
│ CONDITIONAL       : noexcept(noexcept(expr))  // propagate            │
│ WHY IT MATTERS: vector uses move_if_noexcept →                       │
│   noexcept move  → MOVE on realloc (fast)                            │
│   throwing move  → COPY on realloc (slow!)  ⇒ mark moves/swap noexcept│
│                                                                       │
│ COMPILE-TIME:                                                         │
│   const     : runtime-immutable (maybe runtime init)                 │
│   constexpr : compile-time constant / dual-use function              │
│   consteval : MUST be compile-time                                    │
│   constinit : static var initialized at compile time (mutable)        │
│                                                                       │
│ ATTRIBUTES: [[nodiscard]] [[maybe_unused]] [[likely]]/[[unlikely]]   │
│             [[fallthrough]] [[deprecated]]                            │
│ SCOPES: auto [a,b]=pair; | if(auto x=f(); x){...}                    │
│                                                                       │
│ VOCAB TYPES:                                                          │
│   optional<T> : value or nothing  (*o / o.value_or(d))               │
│   variant<Ts> : type-safe one-of  (std::visit / get_if)              │
│   any         : any type (any_cast) — may allocate                   │
│   string_view : non-owning chars  |  span<T> : non-owning array      │
│     ⚠ views DON'T own → beware dangling                              │
│                                                                       │
│ MODERN: operator<=> =default (all 6) | designated init {.x=1}        │
│   CTAD | auto/decltype(auto) | enum class | nullptr | =default/=delete│
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic f.cpp -o f            │
└──────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- `noexcept` specifier = "won't throw"; operator = compile-time query.
- Mark **move ctor/assign/swap `noexcept`** or `vector` copies on reallocation.
- Throwing from a `noexcept` function → **`std::terminate`**.
- `const`/`constexpr`/`consteval`/`constinit` = immutable / compile-const / compile-only / compile-init.
- `optional` = maybe; `variant` = one-of; `any` = anything; `string_view`/`span` = non-owning views.
- `operator<=> = default` gives all six comparisons.

---

*End of Chapter 36. Next: [Chapter 37 — Coroutines & Modules Overview](ch37-coroutines-modules.md).*
