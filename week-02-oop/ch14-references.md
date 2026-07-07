# Chapter 14 — References (lvalue, rvalue, forwarding, dangling)

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 15–30 min | **Importance:** 9/10
>
> **Section:** S5 References | **Week:** 2 | **Prerequisites:** [Ch 06 — Classes](ch06-classes-objects.md), [Ch 11 — Copy & Move](ch11-copy-move-rule-of-five.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a reference is
   - 4.2 References vs pointers
   - 4.3 lvalues, rvalues & value categories
   - 4.4 lvalue references (`T&`) & `const T&`
   - 4.5 rvalue references (`T&&`)
   - 4.6 Reference binding rules & lifetime extension
   - 4.7 Forwarding (universal) references & reference collapsing
   - 4.8 Perfect forwarding & `std::forward`
   - 4.9 Dangling references
   - 4.10 References in the language (params, returns, range-for, members)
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

- Explain what a **reference** is and how it differs from a **pointer**.
- Define **value categories** (lvalue, prvalue, xvalue) and classify expressions.
- Use **lvalue references** (`T&`) and **`const T&`** correctly, including **lifetime extension** of temporaries.
- Use **rvalue references** (`T&&`) to enable move semantics ([Ch 11](ch11-copy-move-rule-of-five.md)).
- Explain **forwarding (universal) references** and **reference collapsing**.
- Implement **perfect forwarding** with `std::forward` and explain why it matters.
- Diagnose and prevent **dangling references** (the #1 reference bug).
- Choose the right parameter-passing convention (`T`, `const T&`, `T&`, `T&&`, forwarding).

---

## 2. Prerequisites

- [Ch 06](ch06-classes-objects.md): objects, `const` correctness.
- [Ch 11](ch11-copy-move-rule-of-five.md): `std::move`, move constructors — references are the machinery behind moves.
- Basic pointers (`&`, `*`) — full pointer treatment is [Ch 20](../week-03-memory-pointers/ch20-pointers.md); templates (for forwarding references) are [Ch 30](../week-05-templates-modern/ch30-template-fundamentals.md), touched lightly here.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

A **reference** is an **alias** — another name for an existing object. It lets a function operate on the *caller's* object (not a copy), lets you avoid copying large objects, and — via **rvalue references** — lets the language tell "this object is a temporary you may plunder" from "this object is still needed." References are the foundation of efficient parameter passing and of move semantics.

### Analogy: nicknames and forwarding addresses

- An **lvalue reference (`T&`)** is a **nickname** for a person who is definitely present: "Bob" and "Robert" refer to the *same* person; talk to either and you talk to Bob.
- A **`const T&`** is a **read-only nickname**: you can look up Bob's details but not change them — and it's polite enough to also accept a *temporary stand-in* (a prvalue), keeping that stand-in alive as long as the nickname lives (lifetime extension).
- An **rvalue reference (`T&&`)** is a tag on a **package marked "disposable — take what you want"**: it binds to temporaries you're allowed to gut (move from).
- A **dangling reference** is a **forwarding address to a house that's been demolished** — you follow it and there's nothing there (undefined behavior).

### Key insight

> A reference is just an **alias** with no independent storage or null state; once bound it can't be re-seated. The `&` vs `&&` distinction encodes **value category** — `T&` binds to lvalues (things with a persistent identity), `T&&` binds to rvalues (expiring temporaries) — and that is precisely how the compiler chooses **copy vs move** and enables **perfect forwarding**. Never return/keep a reference to something that has died — that's a **dangling reference**.

---

## 4. Complete Explanation (Theory)

### 4.1 What a reference is

A **reference** is an alias for an existing object. It must be **initialized** when declared (no null references), and once bound it **always refers to the same object** (you cannot re-seat it). Operations on the reference act on the referred-to object.

```cpp
int x = 10;
int& r = x;      // r is an alias for x (must init)
r = 20;          // changes x → x == 20
int y = 5;
r = y;           // does NOT re-seat r; assigns y's value to x → x == 5
```

There is no "reference to nothing" and no "reference reassignment" — those are pointer features. A reference is best thought of as the object under a second name.

### 4.2 References vs pointers

| Aspect | Reference (`T&`) | Pointer (`T*`) |
|--------|------------------|----------------|
| Can be null? | **No** (always bound) | Yes (`nullptr`) |
| Must be initialized? | **Yes** | No (but should be) |
| Re-seatable (point elsewhere)? | **No** | Yes |
| Syntax to use | like the object (`r = 5`) | dereference (`*p = 5`) |
| Arithmetic | No | Yes (pointer arithmetic) |
| "Address-of" gives | address of the referred object | address of the pointer variable |
| Storage | usually none (alias); may be a hidden pointer | occupies memory (a pointer) |
| Level of indirection | one name, no explicit deref | explicit indirection |

Use a **reference** when the alias is mandatory and non-null (function parameters you always have, operator overloads, range-for). Use a **pointer** when it can be null, must be re-seated, or you need arithmetic/ownership (smart pointers).

### 4.3 lvalues, rvalues & value categories

Every C++ expression has a **type** and a **value category**. The categories you must know:

- **lvalue** ("locator value"): has identity (an addressable, named object). E.g., a variable `x`, `obj.member`, `*p`, `arr[i]`. Persists beyond the expression. You can take its address.
- **prvalue** ("pure rvalue"): a temporary/value with no identity. E.g., `42`, `x + y`, `foo()` returning by value, `Buffer(10)`. About to be used and discarded.
- **xvalue** ("eXpiring value"): an object near the end of its life whose resources can be reused. E.g., `std::move(x)`, a function returning `T&&`.

Grouping:
- **glvalue** ("generalized lvalue") = lvalue **or** xvalue (has identity).
- **rvalue** = prvalue **or** xvalue (can be moved from).

```text
              expressions
             /           \
        glvalue          rvalue
        /     \         /      \
    lvalue   xvalue   xvalue  prvalue
   (identity) (expiring)      (pure temp)
```

Practical rule: **lvalue = "has a name you can point at and it'll still be there"; rvalue = "a temporary you can safely steal from."** `std::move(x)` turns the lvalue `x` into an xvalue (rvalue) so move operations are chosen.

### 4.4 lvalue references (`T&`) & `const T&`

- **`T&`** (non-const lvalue reference) binds **only to modifiable lvalues**. It cannot bind to a temporary/prvalue or to a `const` object.

```cpp
int x = 1;
int& r = x;        // OK: x is a modifiable lvalue
// int& bad = 42;  // ERROR: can't bind non-const ref to a prvalue
// int& c = someConstInt; // ERROR: can't bind non-const ref to const
```

- **`const T&`** binds to **almost anything** — modifiable lvalues, const lvalues, **and prvalues (temporaries)**. When bound to a temporary, it **extends that temporary's lifetime** to the reference's lifetime (see 4.6). This is why `const T&` is the go-to for **read-only parameters**: it avoids a copy and accepts every argument kind.

```cpp
void print(const std::string& s);   // accepts lvalues, const lvalues, and temporaries
print(name);                        // lvalue
print("literal");                   // temporary std::string — bound, lifetime extended for the call
```

### 4.5 rvalue references (`T&&`)

An **rvalue reference `T&&`** binds to **rvalues** (prvalues and xvalues) — temporaries and `std::move`d objects. It signals "this object is expiring; you may **move** (steal) from it." This is the mechanism behind move constructors/assignment ([Ch 11](ch11-copy-move-rule-of-five.md)).

```cpp
int&& rr = 42;                 // binds to a temporary
std::string&& s = std::string("hi") + "!";  // binds to a temporary
// std::string&& bad = name;   // ERROR: name is an lvalue, can't bind to T&&
std::string&& moved = std::move(name);       // OK: std::move casts to rvalue
```

**Subtle but crucial:** a *named* rvalue reference variable (like `rr` or the parameter `T&& o` in a move ctor) is itself an **lvalue** (it has a name!). So inside a move constructor you must use `std::move` again to keep passing it as an rvalue — "**a named rvalue reference is an lvalue.**"

### 4.6 Reference binding rules & lifetime extension

Binding summary:

| Reference | binds to modifiable lvalue | const lvalue | rvalue (temporary/`move`) |
|-----------|:--------------------------:|:------------:|:-------------------------:|
| `T&`      | ✅ | ❌ | ❌ |
| `const T&`| ✅ | ✅ | ✅ (extends lifetime) |
| `T&&`     | ❌ | ❌ | ✅ |
| `const T&&` | ❌ | ❌ | ✅ (rare) |

**Lifetime extension:** binding a temporary (prvalue) to a `const T&` (or a `T&&`) **local** reference extends the temporary's lifetime to match the reference. This works **only for a local reference bound directly to the temporary** — it does **not** work through function returns or when stored in a class member.

```cpp
const std::string& r = std::string("temp");   // temporary lives as long as r (extended)
std::cout << r;                                 // OK

// NOT extended (dangling):
const std::string& bad() { return std::string("x"); }  // returns ref to destroyed temp → UB
```

### 4.7 Forwarding (universal) references & reference collapsing

In a **deduced template context**, `T&&` is **not** an rvalue reference — it's a **forwarding reference** (a.k.a. universal reference, Scott Meyers' term). It can bind to **both** lvalues and rvalues, deducing `T` accordingly:

```cpp
template <class T>
void f(T&& x);       // FORWARDING reference (T is deduced)

int a = 1;
f(a);                // lvalue → T deduced as int&,  x has type int&
f(42);               // rvalue → T deduced as int,   x has type int&&
```

This works via **reference collapsing** — the rules that combine references-to-references (which arise only in templates/typedefs):

```text
   T&  &   → T&        (lvalue ref wins)
   T&  &&  → T&
   T&& &   → T&
   T&& &&  → T&&       (only rvalue+rvalue stays rvalue)
```

So when `T = int&` (lvalue case), `T&&` = `int& &&` = `int&`; when `T = int` (rvalue case), `T&&` = `int&&`. **A `T&&` is a forwarding reference *only* when `T` is a template parameter being deduced for that very function** (also `auto&&`). `std::vector<int>&&`, or `T&&` where `T` is a class template parameter (not deduced here), is a plain rvalue reference.

### 4.8 Perfect forwarding & `std::forward`

**Perfect forwarding** means passing an argument to another function **preserving its value category** (lvalue stays lvalue, rvalue stays rvalue) so the downstream sees exactly what the caller passed — critical for wrappers/factories (`make_unique`, `emplace_back`).

The tool is **`std::forward<T>(x)`**: a *conditional cast* that yields an rvalue if `x` was bound to an rvalue and an lvalue otherwise.

```cpp
template <class T>
void wrapper(T&& x) {
    downstream(std::forward<T>(x));   // preserves lvalue/rvalue-ness of the original argument
}
```

- Use **`std::forward<T>`** on a **forwarding reference** to forward it.
- Use **`std::move`** on an **rvalue reference / a value you own** to unconditionally cast to rvalue.
- Mnemonic: **`std::move` = unconditional cast to rvalue; `std::forward` = conditional cast (only if it was an rvalue).**

Both are just casts (no runtime work). Misusing them: `std::move` on a forwarding reference would wrongly move lvalue arguments; `std::forward` where you meant to always move is a code smell.

### 4.9 Dangling references

A **dangling reference** refers to an object whose lifetime has **ended**. Using it is **undefined behavior**. The common causes:

1. **Returning a reference to a local** (destroyed at return):

```cpp
int& bad() { int x = 5; return x; }        // x dies → dangling
```

2. **Returning a reference to a by-value parameter** (also local).
3. **Binding a `const T&` member to a temporary** (lifetime extension does **not** apply to members):

```cpp
struct Holder { const std::string& s; };   // DANGER
Holder h{ std::string("temp") };            // temp dies at end of the full-expression → h.s dangles
```

4. **A reference outliving the object it aliases** (e.g., reference into a `vector` after `push_back` reallocates, or into a container element that was erased).
5. **Lambda capturing by reference** a local that outlives the lambda's use.

Prevention: never return references to locals/parameters (return by value — RVO makes it cheap, [Ch 11](ch11-copy-move-rule-of-five.md)); don't store `const T&` members bound to temporaries (store by value or ensure lifetime); be careful with references into containers that may reallocate; prefer capturing by value in lambdas that escape. Tools: AddressSanitizer, `-Wdangling-reference` (GCC 13+), `-Wreturn-stack-address`.

### 4.10 References in the language (params, returns, range-for, members)

References appear throughout C++:

- **Parameters:** `const T&` (read-only, no copy), `T&` (in/out), `T&&`/forwarding (move/forward). This is the main decision (§12).
- **Return values:** return `T&` for chaining/accessors **only when the referent outlives the call** (e.g., `operator[]` returning a reference into `*this`); never to a local.
- **Range-based for:** `for (auto& e : v)` avoids copies and allows mutation; `for (const auto& e : v)` for read-only; `for (auto&& e : v)` is the generic form (forwarding).
- **Reference members:** legal but make the class non-assignable and require the referent to outlive the object; often a raw pointer or `std::reference_wrapper` is a better choice.
- **`std::reference_wrapper<T>`** (`std::ref`/`std::cref`): a copyable, reassignable "reference" object usable in containers (which can't hold real references).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Reference = alias (no new storage)

```text
   int x = 10;   int& r = x;

   name x ─┐
           ├──►  [ 10 ]   (one object, two names)
   name r ─┘
   r = 20;  → the SAME box becomes [ 20 ]  (x is also 20)
```

### 5.2 Reference vs pointer

```text
   REFERENCE                          POINTER
   int x=10; int& r=x;                int x=10; int* p=&x;
   r ─────► [ 10 ] ◄── x              p:[ &x ]───► [ 10 ] ◄── x
   (alias; no separate storage)       (its own storage holding an address)
   r=5 → x=5                          *p=5 → x=5 ;  p=&y → re-seat (allowed)
```

### 5.3 Value categories

```text
   int x;  foo() returns int;  std::move(x)

   x            → lvalue   (has identity, addressable, persists)
   42, x+1      → prvalue  (pure temporary)
   foo()        → prvalue  (returns by value)
   std::move(x) → xvalue   (identity + expiring → movable)

   const T& binds: lvalue, const lvalue, prvalue(+extend)
   T&&      binds: prvalue, xvalue (rvalues only)
```

### 5.4 Reference collapsing (templates only)

```text
   T   deduced    T&&  collapses to
   ───────────    ─────────────────
   int   (rvalue) int&&        ← rvalue stays rvalue
   int&  (lvalue) int& && = int&  ← lvalue wins
   Rule: any & → &;  only && && → &&
```

### 5.5 Dangling reference

```text
   int& bad(){ int x=5; return x; }   // x lives on bad()'s stack frame
        │ return
        ▼
   frame popped → x DESTROYED
   caller holds a reference to freed stack slot → DANGLING → UB
```

---

## 6. Syntax Reference

```cpp
#include <string>
#include <utility>      // std::move, std::forward
#include <functional>   // std::ref, std::cref, std::reference_wrapper

// lvalue references
int x = 1;
int& r = x;             // must init; aliases x
const int& cr = x;      // read-only alias; also binds temporaries
const int& t = 42;      // binds a temporary; lifetime extended to t

// rvalue references
int&& rr = 42;          // binds a temporary
int&& m  = std::move(x);// binds via cast to rvalue

// forwarding reference (deduced template context ONLY)
template <class T> void f(T&& x);        // universal ref; binds lvalue & rvalue
auto&& g = anyExpr;                       // auto&& is also a forwarding reference

// perfect forwarding
template <class T> void wrap(T&& a) { callee(std::forward<T>(a)); }

// reference parameters — the decision matrix
void readOnly(const std::string& s);      // no copy, read-only, accepts everything
void inout(std::string& s);               // mutate the caller's object
void sink(std::string s);                 // take by value + std::move inside (owns a copy)
template <class T> void generic(T&& s);   // forward downstream

// returning references (only to something that outlives the call!)
struct Box { int v; int& ref() { return v; } };   // OK: v outlives the call
// int& bad() { int local; return local; }         // NEVER: dangling

// reference_wrapper for containers
int a = 1, b = 2;
std::vector<std::reference_wrapper<int>> refs { std::ref(a), std::ref(b) };
refs[0].get() = 99;      // modifies a
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Reference vs pointer semantics

```cpp
// ref_vs_ptr.cpp
#include <iostream>

int main() {
    int x = 10, y = 99;

    int& r = x;      // alias for x
    r = 20;          // x becomes 20
    r = y;           // ASSIGN y's value into x (NOT re-seat) → x becomes 99
    std::cout << "x=" << x << " (ref cannot re-seat)\n";

    int* p = &x;     // pointer to x
    p = &y;          // re-seat: now points to y
    *p = 7;          // y becomes 7
    std::cout << "x=" << x << " y=" << y << " (ptr re-seated)\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ref_vs_ptr.cpp -o ref_vs_ptr && ./ref_vs_ptr
```

Expected output:

```text
x=99 (ref cannot re-seat)
x=99 y=7 (ptr re-seated)
```

### Example 2 — `const T&` accepts temporaries + lifetime extension

```cpp
// const_ref.cpp
#include <iostream>
#include <string>

std::size_t length(const std::string& s) { return s.size(); }   // accepts lvalues AND temporaries

int main() {
    std::string name = "Ada";
    std::cout << length(name) << '\n';        // lvalue
    std::cout << length("Lovelace") << '\n';  // temporary std::string bound to const&

    const std::string& r = std::string("temporary");  // lifetime EXTENDED to r
    std::cout << r << " len=" << r.size() << '\n';     // still valid here
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic const_ref.cpp -o const_ref && ./const_ref
```

Expected output:

```text
3
8
temporary len=9
```

### Example 3 — lvalue vs rvalue overloads (how move is chosen)

```cpp
// overloads.cpp
#include <iostream>
#include <utility>

void handle(int& x)  { std::cout << "lvalue ref\n"; }
void handle(int&& x) { std::cout << "rvalue ref\n"; }

int main() {
    int a = 5;
    handle(a);              // lvalue → int&
    handle(10);             // rvalue → int&&
    handle(std::move(a));   // xvalue → int&&
    int&& rr = 20;
    handle(rr);             // rr is NAMED → it's an LVALUE → int& !
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic overloads.cpp -o overloads && ./overloads
```

Expected output:

```text
lvalue ref
rvalue ref
rvalue ref
lvalue ref
```

> The last line is the classic gotcha: **a named rvalue reference is an lvalue**, so `handle(rr)` picks the `int&` overload.

### Example 4 — Forwarding reference & perfect forwarding

```cpp
// forwarding.cpp
#include <iostream>
#include <utility>
#include <string>

void target(const std::string&) { std::cout << "lvalue\n"; }
void target(std::string&&)      { std::cout << "rvalue\n"; }

template <class T>
void relayMove(T&& x) { target(std::move(x)); }            // always rvalue (may be wrong for lvalues)

template <class T>
void relayForward(T&& x) { target(std::forward<T>(x)); }   // preserves category (correct)

int main() {
    std::string s = "hi";
    std::cout << "forward lvalue: "; relayForward(s);          // lvalue
    std::cout << "forward rvalue: "; relayForward(std::string("t"));  // rvalue
    std::cout << "move    lvalue: "; relayMove(s);             // rvalue (forced!) — note the difference
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic forwarding.cpp -o forwarding && ./forwarding
```

Expected output:

```text
forward lvalue: lvalue
forward rvalue: rvalue
move    lvalue: rvalue
```

> `relayForward` preserves the caller's category; `relayMove` forces an rvalue even for the lvalue `s` (which would wrongly move a caller's object). Use `std::forward` on forwarding references.

### Example 5 — A dangling reference (and the fix)

```cpp
// dangling.cpp
#include <iostream>
#include <string>

// BAD (do not do this) — returns a reference to a local; commented to keep the program well-defined:
// const std::string& bad() { std::string local = "oops"; return local; }  // dangling → UB

std::string good() { return "safe"; }   // return by value → RVO, no dangling

int main() {
    std::string s = good();
    std::cout << s << '\n';

    // Demonstrate a valid reference return: into an object that outlives the call
    struct Box { std::string v = "inside"; std::string& ref() { return v; } };
    Box b;
    std::string& r = b.ref();   // r aliases b.v, which outlives the call
    r += "!";
    std::cout << b.v << '\n';   // inside!
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic dangling.cpp -o dangling && ./dangling
```

Expected output:

```text
safe
inside!
```

### Example 6 — `reference_wrapper` to store references in a container

```cpp
// refwrap.cpp
#include <functional>
#include <iostream>
#include <vector>

int main() {
    int a = 1, b = 2, c = 3;
    std::vector<std::reference_wrapper<int>> refs{ std::ref(a), std::ref(b), std::ref(c) };
    for (int& x : refs) x *= 10;        // modifies the originals through the wrappers
    std::cout << a << ' ' << b << ' ' << c << '\n';   // 10 20 30
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic refwrap.cpp -o refwrap && ./refwrap
```

Expected output:

```text
10 20 30
```

---

## 8. Step-by-Step Walkthrough

Trace **Example 4**'s three calls to see how value category flows through a forwarding reference.

**`relayForward(s)` where `s` is a named `std::string` (an lvalue):**
1. `relayForward` is `template<class T> void relayForward(T&& x)`. Because `s` is an **lvalue**, template deduction sets **`T = std::string&`** (a special rule for forwarding references: lvalues deduce `T` as an lvalue reference).
2. `x`'s type is `T&&` = `std::string& &&` → by **reference collapsing** = `std::string&`. So `x` is an lvalue reference bound to `s`.
3. `std::forward<T>(x)` = `std::forward<std::string&>(x)`. `std::forward` with an lvalue-reference `T` returns an **lvalue** (`static_cast<std::string&>(x)`).
4. Overload resolution on `target(...)` with an lvalue picks `target(const std::string&)` → prints `lvalue`. The caller's `s` is **not** moved. Correct.

**`relayForward(std::string("t"))` (a prvalue):**
1. The argument is an **rvalue**, so deduction sets **`T = std::string`** (no reference).
2. `x`'s type is `T&&` = `std::string&&` — an rvalue reference bound to the temporary. (But note: **inside the function, `x` is a named variable → an lvalue**.)
3. `std::forward<T>(x)` = `std::forward<std::string>(x)` returns an **rvalue** (`static_cast<std::string&&>(x)`), restoring the original rvalue category.
4. Overload resolution picks `target(std::string&&)` → prints `rvalue`. The temporary can be moved from. Correct.

**`relayMove(s)` (contrast):**
1. Same deduction as the first case: `x` is an lvalue reference to `s`.
2. But the body calls `target(std::move(x))` — `std::move` **unconditionally** casts to rvalue regardless of the original category.
3. Overload resolution picks `target(std::string&&)` → prints `rvalue`, even though the caller passed an **lvalue** `s`. This means `s` could be plundered behind the caller's back — a **bug** if the caller still needs `s`.

**Lesson:** on a forwarding reference, use `std::forward<T>` (conditional) — it reproduces the caller's value category. Reserve `std::move` for cases where you *own* the object and truly want to move it. This is exactly why `std::make_unique`, `emplace_back`, etc. use `std::forward`.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Reference kinds | lvalue references only (`T&`, `const T&`) | + **rvalue references** (`T&&`), forwarding references |
| Move semantics | impossible | enabled by `T&&` + `std::move` ([Ch 11](ch11-copy-move-rule-of-five.md)) |
| Perfect forwarding | not possible | `T&&` + `std::forward` (factories, `emplace`) |
| Generic references | `const T&` (copies for rvalues sometimes) | `auto&&`, forwarding refs preserve category |
| Dangling detection | manual | `-Wdangling-reference` (GCC 13+), sanitizers, `-Wreturn-stack-address` |
| Range-for | manual iterators | `for (auto&& e : range)` |
| Storing references | raw pointers | `std::reference_wrapper` / `std::ref` |

Modern move/forward pair (the two casts):

```cpp
T&& r = std::move(x);              // std::move  = static_cast<T&&>  (unconditional)
callee(std::forward<T>(arg));      // std::forward = conditional cast (rvalue iff arg was rvalue)
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Reference concept | true alias (`T&`), plus `T&&` | none (use pointers) | all object variables are references (to heap) | **references** `&T`/`&mut T` (borrows) | names bind to objects (reference-like) |
| Null reference | **No** (`T&` never null) | n/a | Yes (`null`) | **No** (`&T` never null; use `Option`) | `None` is an object |
| Rebindable | No | pointers yes | yes (reassign the variable) | the binding yes, the borrow rules restrict | yes |
| Move/forward | `T&&`, `std::move`, `std::forward` | n/a | n/a | move is default; no forwarding needed | n/a |
| Dangling prevention | programmer's job (+warnings/sanitizers) | programmer | GC prevents | **borrow checker prevents at compile time** | GC prevents |
| Const reference | `const T&` | `const T*` | `final` (shallow) | `&T` (immutable borrow) | n/a |

**Big picture:** C++ references are compile-time aliases with **no null and no rebinding**, unlike Java/Python "references" (which are really rebindable handles to GC'd heap objects). **Rust** formalizes references as *borrows* and uses the **borrow checker** to prevent dangling references at compile time — solving the exact class of bug (§4.9) that C++ leaves to discipline/tools. C has only pointers.

---

## 11. Compiler Behavior & Memory Implications

- **A reference usually occupies no storage** — it's an alias the compiler resolves to the underlying object (e.g., a local `int& r = x;` compiles to using `x` directly). When a reference must be stored (a class **member** reference, or a reference that escapes), the compiler typically implements it as a **hidden pointer**, so a reference member makes the class contain a pointer-sized field.
- **`sizeof` a reference** isn't a thing you can query directly (`sizeof(r)` gives `sizeof(T)`, the referent's size). Reference *members* add pointer-sized storage.
- **Reference members disable the implicit copy-assignment** (you can't re-seat a reference), making such classes non-assignable — often a reason to prefer a pointer or `reference_wrapper`.
- **Binding a temporary to `const T&`/`T&&`** materializes the temporary and extends its lifetime to the reference's scope; the compiler emits the temporary's destructor at the end of that scope.
- **`std::move` and `std::forward` emit no code** — they're casts affecting overload resolution only.
- **Forwarding references** are a compile-time template mechanism (reference collapsing); no runtime representation beyond the chosen reference.
- **Dangling references are UB**; the compiler may warn (`-Wreturn-stack-address`, `-Wdangling-reference`) but often can't catch cross-function cases. Sanitizers (ASan) catch many at runtime.

## 12. Performance Considerations

- **Pass read-only parameters by `const T&`** to avoid copies of large objects; for small trivially-copyable types (`int`, `Point`), pass **by value** (cheaper, register-friendly).
- **Pass-by-value-and-move for "sink" parameters** you'll store (`void set(std::string s){ s_=std::move(s); }`): one copy for lvalues, one move for rvalues — often optimal and simple.
- **Use forwarding references (`T&&` + `std::forward`)** in generic wrappers/factories to avoid unnecessary copies while preserving category (`emplace_back`, `make_unique`).
- **Return by value** and rely on RVO ([Ch 11](ch11-copy-move-rule-of-five.md)); returning `const T&` to avoid a copy is only valid when the referent outlives the call — otherwise it's a dangling bug, not an optimization.
- **Range-for with `auto&`/`const auto&`** avoids per-element copies; `for (auto e : bigThings)` copies each element (slow).
- **Reference parameters can inhibit some optimizations** due to aliasing assumptions, but this is rarely significant; correctness/clarity dominate.
- **Measure**: check that large types are passed by reference (not silently copied) via profiling or by adding copy-ctor logging in hot code.

---

## 13. Common Mistakes

- **Returning a reference to a local or by-value parameter** → dangling → UB. Fix: return by value (RVO makes it cheap).
- **Binding a `const T&` (or `T&&`) member to a temporary** → lifetime extension does **not** apply to members → dangling. Fix: store by value, or ensure the referent outlives the object.
- **Assuming a named `T&&` is an rvalue** → it's an **lvalue**; you must `std::move`/`std::forward` it again. Fix: `std::move(named_rref)` when passing on.
- **Using `std::move` on a forwarding reference** → forces a move even for lvalue arguments (steals the caller's object). Fix: use `std::forward<T>`.
- **Using `std::forward` where you always own/want a move** → confusing/incorrect; use `std::move`.
- **Trying to bind a non-const `T&` to a temporary/const** → compile error. Fix: use `const T&` (or take by value).
- **Reference into a `vector` used after reallocation** (`push_back`/`resize`) → dangling (elements moved). Fix: re-fetch the reference, or use indices.
- **Lambda capturing a local by reference that outlives the call** → dangling. Fix: capture by value (or ensure lifetime).
- **Storing real references in containers** → doesn't compile. Fix: `std::reference_wrapper`/`std::ref` or pointers.
- **Overusing `T&&` non-template thinking it's universal** → in a non-deduced context `T&&` is a plain rvalue reference, not forwarding. Fix: know when it's a forwarding reference (deduced `T`/`auto&&`).

---

## 14. Best Practices & Coding Standards

- **Prefer `const T&` for read-only parameters of non-trivial types; pass small/trivial types by value** (F.16, F.15).
- **Use `T&` for in/out parameters** you must modify; document the mutation (F.17).
- **Use pass-by-value-and-`std::move` for sink parameters** you'll store (F.15).
- **Use forwarding references + `std::forward`** for perfect-forwarding wrappers/factories (F.19).
- **Never return a reference (or pointer) to a local/temporary** (F.42, F.43); return by value.
- **Don't store `const T&` members bound to temporaries**; prefer value members or clearly-owned lifetimes (ES.65).
- **`std::move` on rvalue refs / owned values; `std::forward` on forwarding refs** — never mix them up.
- **Prefer references over pointers when the alias is mandatory and non-null** (F.60 — use `T*` for "may be null," `T&` otherwise).
- **Use `std::reference_wrapper`** to keep references in containers/algorithms.
- **Enable warnings/sanitizers** (`-Wdangling-reference`, `-Wreturn-stack-address`, ASan) to catch dangling refs.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "References vs pointers?" — Null/rebind/init/arithmetic differences; when to use each.
- "What are lvalues and rvalues?" — Value categories; how they select copy vs move.
- "What does `std::move` do vs `std::forward`?" — Unconditional vs conditional cast to rvalue; both are casts.
- "What is a forwarding/universal reference and reference collapsing?" — Deduced `T&&` binds both; collapsing rules.
- "Implement perfect forwarding." — `template<class T> wrap(T&& x){ f(std::forward<T>(x)); }`.
- "Give a dangling-reference example and fix it." — Return-by-value; member-binding pitfall.
- "Why is a named rvalue reference an lvalue?" — It has a name/identity; must `std::move` again.
- "How would you pass a large object to a function?" — `const T&` (read), value+move (sink), forwarding (generic).

**Real industry usage:**

- **`const T&` parameters** are pervasive for efficiency; **value+move sinks** and **forwarding references** power modern APIs (`emplace_back`, `make_unique`, `std::function` construction).
- **Dangling references** are a top real-world bug class (returning refs to locals, refs into reallocated containers, lambda captures) — caught via ASan and reviews; Rust's popularity partly stems from eliminating them at compile time.
- **`std::forward`/`std::move` discipline** is a standard code-review checklist item in template-heavy/library code.
- **`std::reference_wrapper`** appears in observer lists, `std::bind`, and storing references in containers.

---

## 16. FAQs

**Q: What's the difference between a reference and a pointer?**
A: A reference is a non-null, always-initialized, non-rebindable alias used like the object itself. A pointer can be null, uninitialized, re-seated, and supports arithmetic; you dereference it explicitly. Use a reference when the alias is mandatory and non-null.

**Q: What are lvalues and rvalues?**
A: An **lvalue** has identity and persists (a named object; addressable). An **rvalue** is a temporary/expiring value you can move from (a literal, a by-value return, `std::move(x)`). Value category drives copy-vs-move selection.

**Q: What does `std::move` actually do?**
A: Nothing at runtime — it's `static_cast<T&&>`, turning an lvalue into an rvalue so a **move** overload is chosen. The moving happens in the move constructor/assignment.

**Q: `std::move` vs `std::forward`?**
A: `std::move` unconditionally casts to an rvalue (use when you own the object). `std::forward<T>` conditionally casts — rvalue only if the original was an rvalue — used on **forwarding references** to preserve value category.

**Q: What is a forwarding (universal) reference?**
A: A `T&&` where `T` is a template parameter being deduced (or `auto&&`). It binds to both lvalues and rvalues, deducing `T` so that reference collapsing yields the right reference type.

**Q: Why is a named rvalue reference an lvalue?**
A: Because it has a name and identity — you can take its address and it persists. So inside a move constructor you must `std::move` the parameter to keep passing it as an rvalue.

**Q: What is a dangling reference and how do I avoid it?**
A: A reference to an object whose lifetime ended (returning a ref to a local, a reference member bound to a temporary, a reference into a reallocated container). Avoid by returning by value, not storing refs to temporaries, and being careful with container/lambda lifetimes.

**Q: Does binding a temporary to `const T&` always extend its lifetime?**
A: Only for a **local** reference bound **directly** to the temporary. It does **not** extend through function returns or when stored as a class member.

**Q: How should I pass parameters?**
A: Read-only non-trivial → `const T&`; small/trivial → by value; in/out → `T&`; sink you'll store → by value + `std::move`; generic wrapper → forwarding reference + `std::forward`.

**Q: Can I store references in a `std::vector`?**
A: Not real references. Use `std::reference_wrapper<T>` (`std::ref`) or pointers.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A reference must be:
   A) null-able B) initialized when declared C) re-seatable D) a pointer
2. Which can be null?
   A) `T&` B) `const T&` C) `T*` D) none
3. `int&& r = 42;` — after this, `r` used by name is an:
   A) rvalue B) lvalue C) prvalue D) xvalue
4. `const T&` can bind to:
   A) only lvalues B) only rvalues C) lvalues, const lvalues, and rvalues D) nothing
5. `T&` (non-const) can bind to:
   A) a temporary B) a const object C) a modifiable lvalue D) an rvalue
6. `std::move(x)` is:
   A) a deep copy B) `static_cast<T&&>(x)` C) a swap D) a function that moves
7. In `template<class T> void f(T&& x)`, `T&&` is a:
   A) rvalue reference always B) forwarding reference C) lvalue reference D) pointer
8. Reference collapsing: `T& &&` becomes:
   A) `T&&` B) `T&` C) `T` D) error
9. `std::forward<T>(x)` yields an rvalue when:
   A) always B) never C) the original argument was an rvalue D) T is const
10. Returning a reference to a local variable is:
    A) fine B) dangling/UB C) a copy D) a move
11. Lifetime extension of a temporary applies when bound to:
    A) a `T&` B) a local `const T&` C) a member `const T&` D) a returned reference
12. `std::move` on a forwarding reference:
    A) is correct B) forces a move even for lvalues (bug) C) does nothing D) is required
13. An xvalue is produced by:
    A) `42` B) `std::move(x)` C) a named variable D) `x+1`
14. Which is the correct sink-parameter idiom?
    A) `void f(const T&){}` B) `void f(T&&){}` C) `void f(T s){ member=std::move(s); }` D) `void f(T*)`
15. To store references in a vector use:
    A) `vector<T&>` B) `vector<reference_wrapper<T>>` C) `vector<T&&>` D) impossible
16. A reference member makes the class:
    A) larger by a pointer & non-assignable B) abstract C) trivially copyable D) final
17. `for (auto& e : v)` vs `for (auto e : v)`:
    A) same B) `auto&` avoids copies C) `auto` avoids copies D) both copy
18. Which correctly forwards in a wrapper?
    A) `f(x)` B) `f(std::move(x))` C) `f(std::forward<T>(x))` D) `f(&x)`
19. `sizeof(r)` where `int& r=x;` gives:
    A) size of a pointer B) `sizeof(int)` C) 0 D) error
20. Binding a temporary to a class `const T&` member is:
    A) safe (extended) B) dangling C) a move D) a copy

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
int main(){ int x=1; int& r=x; r=5; int y=9; r=y; std::cout<<x; }
```
2.
```cpp
#include <iostream>
void f(int&){std::cout<<"L";} void f(int&&){std::cout<<"R";}
int main(){ int a=1; f(a); f(2); }
```
3.
```cpp
#include <iostream>
#include <utility>
void f(int&){std::cout<<"L";} void f(int&&){std::cout<<"R";}
int main(){ int a=1; int&& r=std::move(a); f(r); f(std::move(r)); }
```
4.
```cpp
#include <iostream>
#include <string>
std::size_t len(const std::string& s){return s.size();}
int main(){ std::cout<<len("hello"); }
```
5.
```cpp
#include <iostream>
template<class T> void f(T&&){ std::cout<<"one"; }
int main(){ int a=1; f(a); f(2); std::cout<<"|"; }
```
6.
```cpp
#include <iostream>
#include <utility>
void t(const int&){std::cout<<"c";} void t(int&&){std::cout<<"r";}
template<class T> void relay(T&& x){ t(std::forward<T>(x)); }
int main(){ int a=1; relay(a); relay(2); }
```
7.
```cpp
#include <iostream>
int main(){ const int& r=42; std::cout<<r; }
```
8.
```cpp
#include <iostream>
#include <functional>
#include <vector>
int main(){ int a=1,b=2; std::vector<std::reference_wrapper<int>> v{a,b}; v[0].get()=100; std::cout<<a<<b; }
```
9.
```cpp
#include <iostream>
struct Box{ int v=7; int& ref(){return v;} };
int main(){ Box b; int& r=b.ref(); r=42; std::cout<<b.v; }
```
10.
```cpp
#include <iostream>
#include <utility>
void t(const int&){std::cout<<"c";} void t(int&&){std::cout<<"r";}
template<class T> void relayMove(T&& x){ t(std::move(x)); }
int main(){ int a=1; relayMove(a); }
```

### 17.3 Debugging (10)

1. `int& f(){ int x=5; return x; }` — flagged by the compiler. Why and fix?
2. `int& r; r=5;` won't compile. Why?
3. `int& r = 42;` won't compile. Fix?
4. A move ctor `T(T&& o){ other(o); }` calls the copy path, not move. Why, and fix?
5. `template<class T> void w(T&& x){ f(std::move(x)); }` steals a caller's lvalue. Fix?
6. `struct H{ const std::string& s; }; H h{std::string("x")};` — `h.s` dangles. Explain and fix.
7. A reference into a `vector` is used after `v.push_back(...)` and crashes. Why?
8. `std::vector<int&> v;` won't compile. Fix?
9. A lambda `[&]{ return local; }` returned from a function dangles. Fix?
10. `const int& big() { return computeTemp(); }` returns a dangling ref. Fix?

### 17.4 Coding (10)

1. Write `swap(T&, T&)` using references (no pointers).
2. Write a `const T&` read-only function and call it with an lvalue and a temporary.
3. Implement a function with an in/out `T&` parameter that doubles the argument.
4. Implement a sink setter `set_name(std::string)` using value + `std::move`.
5. Write a perfect-forwarding factory `make<T>(Args&&...)` that forwards to `T`'s constructor.
6. Demonstrate the named-rvalue-reference-is-lvalue gotcha with two overloads.
7. Write a wrapper that logs then forwards to any callable, preserving value categories.
8. Store references to several `int`s in a container and mutate the originals (`reference_wrapper`).
9. Show lifetime extension of a temporary bound to a local `const&`.
10. Write range-for loops with `auto&`, `const auto&`, and `auto&&`; explain each.

### 17.5 Advanced Coding (5)

1. Implement `std::forward`-like `myForward<T>` and `myMove` from scratch (as casts) and test with overloads.
2. Implement a variadic perfect-forwarding `emplace`-style function into a small container.
3. Demonstrate reference collapsing by printing `std::is_lvalue_reference`/`is_rvalue_reference` of the deduced parameter for lvalue vs rvalue arguments.
4. Write a `ScopeGuard` that captures a reference to a resource and runs a cleanup; discuss dangling risk if the resource dies first.
5. Implement a `zip`-like view that stores `reference_wrapper`s into two vectors and iterates in lockstep.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "References vs pointers — when do you use each?" *Expected: null/rebind/init/arithmetic; ref for mandatory non-null alias.*
2. **(Meta-style)** "Explain `std::move` vs `std::forward` and where each is used." *Expected: unconditional vs conditional cast; move on owned, forward on forwarding refs.*
3. **(Bloomberg/HFT-style)** "How do you pass a large object without copying, and what are the risks?" *Expected: `const T&`; risk = dangling if referent dies.*
4. **(Amazon-style)** "Show a dangling-reference bug you'd catch in review." *Expected: return ref to local; member binding a temporary.*
5. **(Microsoft-style)** "What is a forwarding reference and reference collapsing?" *Expected: deduced `T&&`; collapsing rules; perfect forwarding.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑C, 5‑C, 6‑B, 7‑B, 8‑B, 9‑C, 10‑B, 11‑B, 12‑B, 13‑B, 14‑C, 15‑B, 16‑A, 17‑B, 18‑C, 19‑B, 20‑B.

**Output Prediction:**
1. `9` — `r=y` assigns 9 into x (no re-seat).
2. `LR` — lvalue then rvalue.
3. `LR` — `f(r)` where `r` is named → lvalue (`L`); `f(std::move(r))` → rvalue (`R`).
4. `5` — length of "hello".
5. `oneone|` — both calls instantiate `f`, printing `one` twice.
6. `cr` — forward preserves category: `a` lvalue → `c`, `2` rvalue → `r`.
7. `42`.
8. `1002` — `a` becomes 100, `b` stays 2 → prints `100` then `2` = `1002`.
9. `42`.
10. `r` — `std::move` forces rvalue even for lvalue `a`.

**Debugging:**
1. Returns a reference to a local destroyed at return (dangling/UB). Fix: return by value (`int f(){ int x=5; return x; }`).
2. `int& r;` — a reference must be initialized. Provide an initializer.
3. Can't bind non-const `T&` to a prvalue. Use `const int& r = 42;` (or `int&& r = 42;`).
4. The parameter `o` is a **named** rvalue reference → an lvalue, so `other(o)` picks the copy path. Fix: `other(std::move(o))`.
5. `std::move` forces a move on lvalue args. Fix: `f(std::forward<T>(x))`.
6. Lifetime extension doesn't apply to a **member** `const&`; the temporary dies at the end of the full-expression. Fix: store `std::string s;` by value.
7. `push_back` may reallocate, invalidating references/pointers/iterators into the vector. Fix: re-obtain the reference after modification or use an index.
8. Containers can't hold real references. Use `std::vector<std::reference_wrapper<int>>` or `std::vector<int*>`.
9. The lambda captures a local by reference that dies when the function returns. Fix: capture by value (`[local]` / `[=]`) or return the value.
10. Returns a reference to a temporary → dangling. Fix: return by value.

**Coding (sketches):**
1. `template<class T> void swap(T& a, T& b){ T t=std::move(a); a=std::move(b); b=std::move(t); }`
2. `std::size_t len(const std::string& s){return s.size();} len(name); len("temp");`
3. `void dbl(int& x){ x*=2; }`
4. `void set_name(std::string n){ name_ = std::move(n); }`
5. `template<class T, class...A> T make(A&&...a){ return T(std::forward<A>(a)...); }`
6. See Example 3.
7. `template<class F, class...A> auto logCall(F&& f, A&&...a){ /*log*/ return std::forward<F>(f)(std::forward<A>(a)...); }`
8. See Example 6.
9. `const std::string& r = std::string("temp"); use r;`
10. `for(auto& e:v)` mutate/no-copy; `for(const auto& e:v)` read-only; `for(auto&& e:v)` generic (forwarding, works for proxy iterators).

**Advanced (sketches):**
1.
```cpp
template<class T> T&& myMove(T& x){ return static_cast<T&&>(x); }        // (illustrative)
template<class T> T&& myForward(std::remove_reference_t<T>& x){ return static_cast<T&&>(x); }
```
2. `template<class...A> void emplace(A&&...a){ storage.construct(std::forward<A>(a)...); }`
3. Inside `template<class T> void f(T&&)`, print `std::is_lvalue_reference_v<T&&>` etc. for lvalue vs rvalue calls.
4. `ScopeGuard` holds `Resource& r;` + `std::function<void()> cleanup;`; if `r` outlives the guard it's fine, else dangling — document/own carefully.
5. `struct Zip{ std::vector<std::reference_wrapper<int>> a,b; };` iterate both; each element aliases originals.

---

## 18. Memory Tricks

- **"A reference is a nickname; a pointer is an address book entry."** Nickname can't be null or point elsewhere.
- **"`const T&` is the friendly ref"** — accepts lvalues, consts, and temporaries (and keeps a temporary alive locally).
- **"`&&` = 'I'm expiring, steal from me.'"**
- **"A named rvalue reference is an lvalue."** (It has a name.) `std::move` it again.
- **"`move` = always rvalue; `forward` = rvalue only if it was one."**
- **"Any `&` in collapsing wins; only `&& &&` stays `&&`."**
- **"Never return a reference to a local."** (Return by value — RVO is free.)
- **"Lifetime extension is local-only; not for members or returns."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A **reference** is a non-null, always-initialized, non-rebindable **alias** for an existing object — use it where a mandatory, non-null alias is wanted (pointers when it can be null/re-seated/own). Every expression has a **value category**: **lvalues** have identity and persist; **rvalues** (prvalues/xvalues) are temporaries you may move from. **`T&`** binds to modifiable lvalues; **`const T&`** binds to virtually anything (and **extends the lifetime** of a temporary bound to a *local* reference); **`T&&`** (rvalue reference) binds to rvalues and enables **move semantics** ([Ch 11](ch11-copy-move-rule-of-five.md)). In a **deduced template context**, `T&&` (and `auto&&`) is a **forwarding reference** that binds to both, using **reference collapsing**; combined with **`std::forward<T>`** it enables **perfect forwarding** (preserving the caller's value category), the basis of `make_unique`/`emplace_back`. Remember **a named rvalue reference is an lvalue**, so pass it on with `std::move`/`std::forward`. The dominant reference bug is the **dangling reference** — never return a reference to a local, don't bind a member `const T&` to a temporary, and beware references into reallocated containers.

**Pointer-based recap:**
- → **Reference** = non-null, must-init, non-rebindable **alias**; **pointer** = nullable, re-seatable, arithmetic, its own storage.
- → **Value categories**: lvalue (identity, persists), prvalue (pure temp), xvalue (`std::move`, expiring). rvalue = prvalue|xvalue.
- → **`T&`** binds modifiable lvalues; **`const T&`** binds everything (+lifetime-extends a temporary in a *local* ref).
- → **`T&&`** (non-template) = rvalue reference → enables **move**.
- → **`T&&` with deduced `T`** (and `auto&&`) = **forwarding reference** → binds both; **reference collapsing** (only `&& &&`→`&&`).
- → **`std::move`** = unconditional cast to rvalue; **`std::forward<T>`** = conditional (rvalue iff original was) → **perfect forwarding**.
- → **A named rvalue reference is an lvalue** → `std::move`/`std::forward` it to pass along.
- → **Dangling references**: returning ref to local, member `const T&` bound to temporary, refs into reallocated containers → UB. Return by value; mind lifetimes.
- → **Parameter passing**: read-only non-trivial → `const T&`; small → value; in/out → `T&`; sink → value+`std::move`; generic → forwarding ref.
- → **Store references** via `std::reference_wrapper`/pointers (containers can't hold real references).

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────────── REFERENCES CHEAT SHEET ──────────────────────────┐
│ reference = alias: non-null, must init, NOT rebindable (pointer = the opposite)│
│                                                                              │
│ VALUE CATEGORIES:                                                            │
│   lvalue  = has identity, persists (x, obj.m, *p, a[i])                      │
│   prvalue = pure temporary (42, x+1, foo() by value)                        │
│   xvalue  = expiring (std::move(x))    rvalue = prvalue | xvalue             │
│                                                                              │
│ BINDING:            modifiable-lvalue | const-lvalue | rvalue                │
│   T&                     ✅               ❌            ❌                    │
│   const T&               ✅               ✅            ✅ (+lifetime extend) │
│   T&&                    ❌               ❌            ✅                    │
│                                                                              │
│ FORWARDING REF: template<class T> f(T&& x)  or  auto&& → binds BOTH          │
│   reference collapsing: & &→&,  & &&→&,  && &→&,  && &&→&& (only && stays)   │
│                                                                              │
│ std::move(x)      = static_cast<T&&>  → UNCONDITIONAL rvalue (owned objects) │
│ std::forward<T>(x)= CONDITIONAL rvalue (rvalue iff original was) → forward   │
│ ★ a NAMED rvalue reference is an LVALUE → move/forward it to pass on          │
│                                                                              │
│ DANGLING (UB): return ref to local; member const T& = temporary;            │
│                ref into reallocated vector; lambda [&] escaping local        │
│   FIX: return by value (RVO); store by value; re-fetch refs; capture by value│
│ LIFETIME EXTENSION: only LOCAL const T&/T&& bound directly to a temporary    │
│                                                                              │
│ PASS: read-only→const T& | small→value | in/out→T& | sink→value+move |      │
│       generic→T&&(forward)                                                   │
│ store refs → std::reference_wrapper / pointers                              │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file             │
└──────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *ref vs ptr* → alias (non-null, no rebind) vs address (nullable, rebindable).
- *lvalue/rvalue* → identity/persists vs temporary/movable.
- *move vs forward* → unconditional vs conditional cast to rvalue.
- *forwarding ref* → deduced `T&&`, binds both, via reference collapsing.
- *dangling* → reference to a dead object; return by value, mind lifetimes.

---

*End of Chapter 14 — the final chapter of Week 2. Next: [Week 2 Revision Sheet](week-02-revision.md), then [Week 3 — Memory Management & Pointers](../week-03-memory-pointers/README.md).*
