# Chapter 09 — Casting (`static`/`dynamic`/`const`/`reinterpret`) & RTTI

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 8/10
>
> **Section:** S2 Object-Oriented Programming | **Week:** 2 | **Prerequisites:** [Ch 06 — Classes](ch06-classes-objects.md), [Ch 07 — Inheritance](ch07-inheritance-composition.md), [Ch 08 — Polymorphism & vtables](ch08-polymorphism-vtables.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a cast is; the four named casts
   - 4.2 `static_cast`
   - 4.3 `dynamic_cast`
   - 4.4 `const_cast`
   - 4.5 `reinterpret_cast`
   - 4.6 C-style and function-style casts
   - 4.7 RTTI: `typeid` & `type_info`
   - 4.8 Upcast / downcast / crosscast
   - 4.9 Alternatives to casting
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

- Explain what a **cast** is and why C++ has **four named casts** instead of one C-style cast.
- Use **`static_cast`** for well-defined, compile-time-checked conversions (numeric, up/downcast without runtime check, `void*`).
- Use **`dynamic_cast`** for **safe, checked** downcasts/crosscasts in polymorphic hierarchies and know its cost.
- Use **`const_cast`** to add/remove `const`/`volatile` and know when doing so is UB.
- Understand **`reinterpret_cast`** as a raw bit reinterpretation and why it's the most dangerous.
- Explain **RTTI** (`typeid`, `type_info`) and how it relates to the vtable.
- Distinguish **upcast**, **downcast**, and **crosscast**.
- Choose the *least powerful* cast for a task, and prefer **designs that avoid casting**.

---

## 2. Prerequisites

- [Ch 08](ch08-polymorphism-vtables.md): vtables, vptr, dynamic type — `dynamic_cast` and `typeid` use RTTI reachable via the vtable.
- [Ch 07](ch07-inheritance-composition.md): base subobject layout, up/down the hierarchy.
- Pointer/reference basics ([Ch 14](ch14-references.md) for full treatment); `void*` from [Ch 20](../week-03-memory-pointers/ch20-pointers.md).

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Sometimes you have a value of one type and need to treat it as another: an `int` as a `double`, a `Base*` that you *know* actually points to a `Derived`, or raw bytes as a struct. **Casting** is the tool. But casts range from *totally safe* (int→double) to *totally unsafe* (bytes→arbitrary type). C's single `(T)x` cast hides which kind you're doing, so bugs slip through silently. C++ replaces it with **four named casts** that each say *exactly* what conversion you intend — making intent explicit, greppable, and compiler-checked.

### Analogy: airport security lanes

Think of converting a value like moving a passenger between areas of an airport:

- **`static_cast`** = the **normal security lane**: allowed, checked *at the gate* (compile time) against the rules. Fast, no runtime guard.
- **`dynamic_cast`** = the **ID verification desk** for international transfers: it actually *checks at runtime* whether the passenger really is who they claim (the real derived type). If not, it turns them away (`nullptr` or throws).
- **`const_cast`** = **removing a "do-not-disturb" sticker**: you're not changing the person, just their *permissions* label (const/volatile). If the person was genuinely off-limits (a truly `const` object), acting on it anyway is UB.
- **`reinterpret_cast`** = **relabeling the luggage tag without inspection**: "this suitcase is now a piano." The bytes don't change; you just reinterpret them. Extremely dangerous and platform-dependent.

### Key insight

> Pick the **least powerful cast** that expresses your intent. If you find yourself reaching for `reinterpret_cast` or `dynamic_cast` a lot, your **design** probably needs a virtual function or a redesign, not a cast.

---

## 4. Complete Explanation (Theory)

### 4.1 What a cast is; the four named casts

A **cast** is an explicit request to convert a value from one type to another. C++ provides four named cast operators, each with a distinct, restricted meaning:

| Cast | Purpose | Checked? | Runtime cost | Danger |
|------|---------|----------|--------------|--------|
| `static_cast<T>(e)` | well-defined conversions (numeric, up/downcast, `void*`, explicit ctors) | **compile-time** | none | medium (unchecked downcast) |
| `dynamic_cast<T>(e)` | **safe** downcast/crosscast in polymorphic hierarchies | **runtime** | small (RTTI walk) | low (fails safely) |
| `const_cast<T>(e)` | add/remove `const`/`volatile` | compile-time | none | high (UB if you modify a truly const object) |
| `reinterpret_cast<T>(e)` | reinterpret the bit pattern | none | none | **highest** (implementation-defined/UB) |

They exist because they are **explicit and searchable** (`grep reinterpret_cast` finds every dangerous conversion), each does **only** its narrow job (so you can't accidentally strip `const` while converting a number), and the compiler enforces the rules per-cast. This is a major upgrade over C's `(T)x`, which silently does *whatever combination is needed*.

### 4.2 `static_cast`

`static_cast<T>(e)` performs conversions that are **known valid at compile time**:

- **Numeric conversions:** `int`↔`double`, `enum`↔integer, etc. (may lose data, but well-defined).
- **Upcasts:** `Derived*`→`Base*` / `Derived&`→`Base&` (always safe; the base subobject exists).
- **Downcasts *without* a runtime check:** `Base*`→`Derived*` — **you** guarantee correctness; if wrong, it's UB.
- **`void*`→typed pointer** (that you originally had as that type).
- **Explicit constructor / conversion-operator invocation:** `static_cast<std::string>(...)`, `static_cast<Meters>(3.0)`.
- **`std::move` is `static_cast<T&&>`** conceptually (cast to rvalue reference — see [Ch 11](ch11-copy-move-rule-of-five.md), [Ch 14](ch14-references.md)).

```cpp
double d = 3.9;
int    i = static_cast<int>(d);          // 3 (truncates, well-defined)

struct Base {}; struct Derived : Base {};
Derived der;
Base* bp = static_cast<Base*>(&der);      // upcast: always safe
Derived* dp = static_cast<Derived*>(bp);  // downcast: safe ONLY if bp really points to a Derived
```

`static_cast` will **refuse** unrelated conversions at compile time (e.g., `int*`→`double*`), which is a feature. It does **not** check downcast correctness at runtime — that's `dynamic_cast`'s job.

### 4.3 `dynamic_cast`

`dynamic_cast<T>(e)` performs a **runtime-checked** conversion within a **polymorphic** hierarchy (the type must have at least one virtual function, i.e., a vptr/RTTI). Uses:

- **Safe downcast:** `Base*`→`Derived*`. If the object *is* a `Derived`, you get a valid pointer; otherwise you get **`nullptr`**.
- **Safe crosscast:** across sibling bases in multiple inheritance.
- **Reference form:** `dynamic_cast<Derived&>(base_ref)` — on failure it **throws `std::bad_cast`** (references can't be null).

```cpp
struct Animal { virtual ~Animal() = default; };   // polymorphic (virtual dtor)
struct Dog : Animal { void bark() const {} };
struct Cat : Animal {};

void handle(Animal* a) {
    if (auto* d = dynamic_cast<Dog*>(a)) {   // checked: nullptr if not a Dog
        d->bark();
    }
}
Animal& ref = /*...*/;
Dog& dref = dynamic_cast<Dog&>(ref);   // throws std::bad_cast if not a Dog
```

**Requirements & cost:** the source type must be polymorphic (have a vtable). At runtime, `dynamic_cast` consults the object's **RTTI** (reachable via the vptr) and walks the inheritance graph — a small but non-zero cost. Disabled by `-fno-rtti`.

`dynamic_cast<void*>(p)` yields a pointer to the **most-derived object**, occasionally useful for identity comparisons.

### 4.4 `const_cast`

`const_cast<T>(e)` adds or (more commonly) removes **`const`** (and `volatile`). It's the **only** cast that can change constness. Two truths:

- **Legal & safe:** removing `const` to call a non-const API on an object that is **not actually `const`** (it was only *viewed* through a `const` reference/pointer).
- **Undefined behavior:** actually **modifying** an object that was **originally defined `const`**.

```cpp
void legacy(char* s);                 // old API, non-const (doesn't modify)
void wrapper(const std::string& s) {
    legacy(const_cast<char*>(s.c_str()));   // OK IF legacy() doesn't modify
}

const int ci = 42;
int* p = const_cast<int*>(&ci);
// *p = 7;   // UNDEFINED BEHAVIOR: ci is truly const
```

A common **legit** use is implementing a non-const member function in terms of the const one (or vice versa) to avoid code duplication (see Example 4). `const_cast` cannot change the *type* — only cv-qualifiers.

### 4.5 `reinterpret_cast`

`reinterpret_cast<T>(e)` **reinterprets the bit pattern** of a value as another type with (almost) no rules. It compiles to *no instructions* — it just changes how the compiler treats the bits. Typical (rare, low-level) uses:

- Pointer ↔ integer (`std::uintptr_t`) for addresses.
- Pointer ↔ unrelated pointer type (e.g., serialization, hardware registers).

```cpp
int x = 65;
auto addr = reinterpret_cast<std::uintptr_t>(&x);   // pointer → integer
int* back = reinterpret_cast<int*>(addr);           // integer → pointer (round-trips)

float f = 1.0f;
// Reading through an unrelated pointer type violates strict aliasing:
// int bits = *reinterpret_cast<int*>(&f);          // UB (aliasing) — use std::bit_cast
```

**Dangers:** most `reinterpret_cast` uses that *dereference* the result violate the **strict aliasing rule** (accessing an object through an incompatible type is UB) and are non-portable (endianness, alignment). For type-punning bits, use **`std::bit_cast`** (C++20) or `memcpy` instead. Reserve `reinterpret_cast` for pointer↔integer and genuinely low-level code.

### 4.6 C-style and function-style casts

- **C-style cast** `(T)e` and **function-style** `T(e)` try, in order: `const_cast`, `static_cast`, `static_cast`+`const_cast`, `reinterpret_cast`, `reinterpret_cast`+`const_cast` — picking the first that compiles. This makes them **dangerous** (may silently do a `reinterpret_cast`) and **unsearchable**.

```cpp
Derived* d = (Derived*)base_ptr;   // could be static or reinterpret — unclear & unchecked!
```

Avoid C-style casts in C++. If a reviewer sees `static_cast`, they know it's a "safe-ish" conversion; a C-style cast hides which of five behaviors you got.

### 4.7 RTTI: `typeid` & `type_info`

**RTTI (Run-Time Type Information)** lets you query an object's type at runtime. Two pieces:

- **`typeid(expr)`** returns a reference to a `const std::type_info` describing the type. For a **polymorphic** object accessed via base pointer/reference, `typeid` reports the **dynamic** (actual) type; for non-polymorphic types it reports the **static** type.
- **`std::type_info`** (from `<typeinfo>`) provides `==`/`!=` comparison, a `.name()` (implementation-defined, often mangled), `.hash_code()`, and `.before()` for ordering.

```cpp
#include <typeinfo>
struct Animal { virtual ~Animal() = default; };
struct Dog : Animal {};

Animal* a = new Dog;
if (typeid(*a) == typeid(Dog)) { /* exact type is Dog */ }   // dynamic type
// typeid(a) would be Animal* (static type of the pointer itself)
```

`typeid(*nullptr_polymorphic)` throws `std::bad_typeid`. RTTI (both `typeid` on polymorphic types and `dynamic_cast`) is stored via the vtable and removed by `-fno-rtti`.

**`typeid` vs `dynamic_cast`:** `typeid(*a) == typeid(Dog)` checks the **exact** most-derived type; `dynamic_cast<Dog*>(a)` succeeds for `Dog` **or any subclass of `Dog`** (is-a check). Prefer `dynamic_cast` for "is it a kind of Dog?" and `typeid` for "is it exactly Dog?".

### 4.8 Upcast / downcast / crosscast

- **Upcast**: derived → base (`Derived*`→`Base*`). Always safe; implicit or `static_cast`. The base subobject genuinely exists inside the derived object.
- **Downcast**: base → derived (`Base*`→`Derived*`). Safe only if the object really is that derived type. Use `dynamic_cast` (checked) or `static_cast` (only when you're certain).
- **Crosscast**: between two sibling classes in a multiple-inheritance graph. Requires `dynamic_cast`.

```text
        Base                 upcast   ↑ (safe, implicit)
       /    \                downcast ↓ (needs check: dynamic_cast)
   LeftB    RightB           crosscast ↔ (dynamic_cast, multiple inheritance)
       \    /
      Diamond
```

### 4.9 Alternatives to casting

Often a cast is a **design smell**. Prefer:

- **Virtual functions** ([Ch 08](ch08-polymorphism-vtables.md)): instead of `dynamic_cast` + type-specific code, add a virtual method the derived classes override.
- **The Visitor pattern** for operations that vary by concrete type.
- **`std::variant` + `std::visit`** for closed type sets (no inheritance, no RTTI).
- **`std::bit_cast`** (C++20) / `memcpy` for safe type-punning instead of `reinterpret_cast`.
- **Templates** for compile-time type variation.

A codebase littered with `dynamic_cast` chains (`if (dynamic_cast<A*>) ... else if (dynamic_cast<B*>)`) usually wants a virtual function.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The four casts on a power/safety spectrum

```text
   SAFE / SPECIFIC ─────────────────────────────► DANGEROUS / GENERAL
   ┌────────────┬──────────────┬─────────────┬──────────────────────┐
   │ static_cast│ dynamic_cast │ const_cast  │ reinterpret_cast     │
   ├────────────┼──────────────┼─────────────┼──────────────────────┤
   │ compile    │ RUNTIME      │ cv-qualifier│ raw bits, no checks   │
   │ checked    │ checked      │ only        │                      │
   │ no cost    │ small cost   │ no cost     │ no cost (but UB-prone)│
   └────────────┴──────────────┴─────────────┴──────────────────────┘
        C-style (T)x = tries all of the above silently → AVOID
```

### 5.2 Downcast: static vs dynamic

```text
   Animal* a  ──► actual object is a Cat

   static_cast<Dog*>(a):   NO runtime check
        pretends it's a Dog → using it = UNDEFINED BEHAVIOR

   dynamic_cast<Dog*>(a):  runtime check via RTTI
        object is Cat, not Dog → returns nullptr   ✅ (you can test it)
```

### 5.3 How `dynamic_cast` uses the vptr → RTTI

```text
   a (Base*) ─► object ┌──────────┐
                       │ vptr ─────┼──► vtable ─► [ ... | &type_info(Dog) ]
                       │ ...data   │                         │
                       └──────────┘                         ▼
   dynamic_cast<Dog*>(a): follow vptr → find dynamic type_info → is it Dog
                          (or derived from Dog)? yes → adjust pointer; no → nullptr
```

### 5.4 `const_cast` changes the label, not the object

```text
   const int ci = 42;         [ 42 ]  ← storage is genuinely read-only (const)
        │
   int* p = const_cast<int*>(&ci);   // label removed, SAME bytes
        │
   *p = 7;   ✗ UNDEFINED BEHAVIOR (writing to a truly-const object)

   vs.  int n = 42; const int& cr = n;   // n is NOT const
        *const_cast<int*>(&cr) = 7;      // OK: n was never const
```

---

## 6. Syntax Reference

```cpp
#include <typeinfo>   // for typeid / std::type_info / std::bad_cast / std::bad_typeid
#include <cstdint>    // std::uintptr_t
#include <bit>        // std::bit_cast (C++20)

// static_cast — well-defined conversions
double d = static_cast<double>(3);        // int → double
int    i = static_cast<int>(3.9);         // double → int (truncates)
Base*  b = static_cast<Base*>(&derived);  // upcast (safe)
Derived* dp = static_cast<Derived*>(bptr);// downcast (unchecked; you guarantee it)
void*  v = static_cast<void*>(&i);        // typed → void*
int*   ip = static_cast<int*>(v);         // void* → typed (must match original)

// dynamic_cast — runtime-checked (needs a polymorphic type)
Derived* dd = dynamic_cast<Derived*>(bptr);   // nullptr if not a Derived
Derived& rr = dynamic_cast<Derived&>(bref);   // throws std::bad_cast on failure

// const_cast — add/remove const/volatile
const int ci = 5;
int* pc = const_cast<int*>(&ci);          // remove const (don't write if truly const!)
int  n  = 5; const int* cp = &n;
*const_cast<int*>(cp) = 9;                 // OK: n is not truly const

// reinterpret_cast — raw reinterpretation (low-level)
std::uintptr_t addr = reinterpret_cast<std::uintptr_t>(&i);
int* back = reinterpret_cast<int*>(addr);

// C++20 safe type-punning instead of reinterpret_cast
float f = 1.0f;
std::uint32_t bits = std::bit_cast<std::uint32_t>(f);

// RTTI
if (typeid(*bptr) == typeid(Derived)) { /* exact dynamic type */ }
const std::type_info& ti = typeid(*bptr);
// ti.name()  // implementation-defined string
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `static_cast` numeric & upcast

```cpp
// static_cast.cpp
#include <iostream>

struct Base { int b = 1; };
struct Derived : Base { int d = 2; };

int main() {
    double pi = 3.99;
    int truncated = static_cast<int>(pi);          // 3
    std::cout << "int(pi) = " << truncated << '\n';

    Derived der;
    Base* bp = static_cast<Base*>(&der);           // upcast (safe)
    std::cout << "base member via upcast = " << bp->b << '\n';

    Derived* dp = static_cast<Derived*>(bp);       // downcast we KNOW is valid
    std::cout << "derived member via downcast = " << dp->d << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic static_cast.cpp -o static_cast && ./static_cast
```

Expected output:

```text
int(pi) = 3
base member via upcast = 1
derived member via downcast = 2
```

### Example 2 — `dynamic_cast` safe downcast (pointer & reference forms)

```cpp
// dynamic_cast.cpp
#include <iostream>
#include <typeinfo>

struct Animal { virtual ~Animal() = default; };
struct Dog : Animal { void bark() const { std::cout << "Woof\n"; } };
struct Cat : Animal { void meow() const { std::cout << "Meow\n"; } };

void tryDog(Animal* a) {
    if (Dog* d = dynamic_cast<Dog*>(a)) d->bark();   // nullptr if not a Dog
    else std::cout << "not a Dog\n";
}

int main() {
    Dog dog; Cat cat;
    tryDog(&dog);        // Woof
    tryDog(&cat);        // not a Dog

    try {
        Animal& r = cat;
        Dog& d = dynamic_cast<Dog&>(r);              // reference form throws
        d.bark();
    } catch (const std::bad_cast& e) {
        std::cout << "bad_cast caught\n";
    }
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic dynamic_cast.cpp -o dynamic_cast && ./dynamic_cast
```

Expected output:

```text
Woof
not a Dog
bad_cast caught
```

### Example 3 — `typeid` reports the dynamic type

```cpp
// rtti.cpp
#include <iostream>
#include <typeinfo>

struct Shape { virtual ~Shape() = default; };
struct Circle : Shape {};
struct Square : Shape {};

const char* kind(const Shape& s) {
    if (typeid(s) == typeid(Circle)) return "Circle";
    if (typeid(s) == typeid(Square)) return "Square";
    return "Shape";
}

int main() {
    Circle c; Square s;
    Shape& a = c;
    Shape& b = s;
    std::cout << kind(a) << ' ' << kind(b) << '\n';   // Circle Square
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic rtti.cpp -o rtti && ./rtti
```

Expected output:

```text
Circle Square
```

### Example 4 — Legit `const_cast`: share code between const/non-const overloads

```cpp
// const_cast.cpp
#include <iostream>
#include <vector>

class Grid {
    std::vector<int> data_{10, 20, 30};
public:
    const int& at(std::size_t i) const {          // the "real" implementation
        return data_.at(i);
    }
    int& at(std::size_t i) {                        // non-const reuses const version
        // Safe: 'this' is non-const here, so removing const is legitimate.
        return const_cast<int&>(std::as_const(*this).at(i));
    }
};

int main() {
    Grid g;
    g.at(1) = 99;                    // uses non-const overload
    const Grid& cg = g;
    std::cout << cg.at(1) << '\n';   // uses const overload → 99
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic const_cast.cpp -o const_cast && ./const_cast
```

Expected output:

```text
99
```

### Example 5 — `reinterpret_cast` for pointer↔integer, and `bit_cast` for punning

```cpp
// reinterpret.cpp
#include <iostream>
#include <cstdint>
#include <bit>

int main() {
    int x = 65;
    std::uintptr_t addr = reinterpret_cast<std::uintptr_t>(&x);  // ptr → int
    int* back = reinterpret_cast<int*>(addr);                    // int → ptr
    std::cout << "round-trip value = " << *back << '\n';         // 65

    float f = 3.14f;
    std::uint32_t bits = std::bit_cast<std::uint32_t>(f);        // SAFE type-punning (C++20)
    float f2 = std::bit_cast<float>(bits);
    std::cout << "bit_cast round-trip = " << f2 << '\n';         // 3.14
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic reinterpret.cpp -o reinterpret && ./reinterpret
```

Expected output:

```text
round-trip value = 65
bit_cast round-trip = 3.14
```

### Example 6 — Why `dynamic_cast` is often a design smell (prefer virtual)

```cpp
// prefer_virtual.cpp
#include <iostream>
#include <memory>
#include <vector>

struct Shape {
    virtual double area() const = 0;     // add behavior to the interface instead of casting
    virtual ~Shape() = default;
};
struct Circle : Shape { double r; explicit Circle(double r):r(r){} double area() const override { return 3.14159*r*r; } };
struct Square : Shape { double s; explicit Square(double s):s(s){} double area() const override { return s*s; } };

int main() {
    std::vector<std::unique_ptr<Shape>> v;
    v.push_back(std::make_unique<Circle>(1));
    v.push_back(std::make_unique<Square>(2));
    double total = 0;
    for (const auto& sh : v) total += sh->area();   // no dynamic_cast needed
    std::cout << "total = " << total << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic prefer_virtual.cpp -o prefer_virtual && ./prefer_virtual
```

Expected output:

```text
total = 7.14159
```

---

## 8. Step-by-Step Walkthrough

Trace `dynamic_cast<Dog*>(a)` from **Example 2** when `a` points to a `Cat`.

1. **Static check (compile time):** the compiler verifies `Animal` is **polymorphic** (it has a virtual destructor → a vptr/RTTI exists). If `Animal` had no virtuals, `dynamic_cast` on it would be a **compile error**. Passes.
2. **Load the vptr:** at runtime, from the object `*a`, load the hidden vptr (offset 0). It points to the **`Cat` vtable** (because the object is really a `Cat`).
3. **Find the RTTI:** adjacent to the vtable is a pointer to the object's `std::type_info` — for a `Cat`, that's `typeid(Cat)`.
4. **Walk the hierarchy:** `dynamic_cast<Dog*>` asks "is the most-derived object a `Dog`, or does a `Dog` base subobject exist in it?" The runtime traverses `Cat`'s base graph: `Cat → Animal`. There is **no `Dog`** anywhere. 
5. **Result:** the check fails → `dynamic_cast<Dog*>(a)` yields **`nullptr`**. The `if` is false, so `tryDog` prints `not a Dog`.

Now contrast with `tryDog(&dog)`:
- Steps 1–3 same, but the vptr points to the **`Dog` vtable**, RTTI is `typeid(Dog)`.
- Step 4: "is it a `Dog`?" → yes (exact match). The runtime also **adjusts the pointer** if needed (in single inheritance the offset is 0, so no adjustment).
- Step 5: returns a valid `Dog*`; `d->bark()` prints `Woof`.

**Reference form (`dynamic_cast<Dog&>(r)` where `r` is a `Cat`):** the same runtime check fails, but since a reference **cannot be null**, the operator **throws `std::bad_cast`** instead — caught by the `try/catch`, printing `bad_cast caught`.

**Cost note:** steps 2–4 are the runtime overhead — a couple of loads plus a graph walk whose length depends on hierarchy depth/complexity. For single, shallow hierarchies it's cheap; for deep/multiple inheritance it's more work. This is why hot paths avoid `dynamic_cast`.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C / C++98) | Modern (C++11/17/20) |
|--------|--------------------|----------------------|
| Cast syntax | C-style `(T)x` everywhere | Named casts (`static_cast`, etc.) — explicit & searchable |
| Safe downcast | `dynamic_cast` (C++98) | same, plus `if (auto* d = dynamic_cast<D*>(p))` idiom |
| Type-punning | `reinterpret_cast`/union (UB-prone) | **`std::bit_cast`** (C++20), `memcpy` |
| Removing const safely | `const_cast` + care | `std::as_const` + `const_cast` idiom for overload sharing |
| Move semantics | copy only | `std::move` = `static_cast<T&&>` (C++11) |
| RTTI control | `-fno-rtti` | same; plus `std::variant`/`std::visit` to avoid RTTI |
| Avoiding casts | virtual functions | virtual + `variant` + concepts/templates |

Modern idioms:

```cpp
// 1. Checked downcast in a condition
if (auto* d = dynamic_cast<Derived*>(base)) { d->specific(); }

// 2. Safe bit reinterpretation (no aliasing UB)
std::uint64_t bits = std::bit_cast<std::uint64_t>(some_double);

// 3. std::move is just a cast to rvalue
T&& r = static_cast<T&&>(obj);   // what std::move(obj) expands to
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Named casts | 4 (`static/dynamic/const/reinterpret`) | 1 (`(T)x`) | `(T)x` + `instanceof` | `as`, `From`/`Into`, `dyn` downcast via `Any` | `int()`, `str()`, `isinstance` |
| Checked downcast | `dynamic_cast` (nullptr/throw) | none (manual) | `(T)x` throws `ClassCastException` | `Any::downcast_ref` (Option) | `isinstance` + attribute access |
| Runtime type query | `typeid`/`type_info` (RTTI) | none | `getClass()`, `instanceof` | `TypeId`/`Any` | `type()`, `isinstance` |
| Numeric conversion | `static_cast` (explicit) | implicit/`(T)` | explicit for narrowing | `as` (explicit) | implicit-ish, `int()` |
| Raw reinterpretation | `reinterpret_cast`/`bit_cast` | pointer casts/unions | none (safe) | `transmute` (unsafe)/`bit_cast` | `struct`/`ctypes` |
| Const/mutability escape | `const_cast` | cast away | `final` not castable | `unsafe`/interior mutability | n/a |

**Big picture:** C++ is unusual in exposing **four explicit** cast tools, forcing you to state intent. Java's downcast is always runtime-checked (throws). Rust makes unsafe reinterpretation loud (`unsafe { transmute }`) and pushes `From/Into` for conversions and traits (not casts) for polymorphism. Python resolves types dynamically, so "casting" is mostly construction (`int(x)`) or `isinstance` checks.

---

## 11. Compiler Behavior & Memory Implications

- **`static_cast`** typically emits **no runtime code** for pointer up/downcasts in single inheritance (same address); numeric conversions emit the appropriate convert instruction; in *multiple* inheritance an up/downcast may add a **pointer offset adjustment** (a constant add).
- **`dynamic_cast`** calls into the runtime (`__dynamic_cast` in the Itanium ABI), reading the object's **`type_info`** via the vptr and walking the base-class graph — cost grows with hierarchy complexity. Requires RTTI (`-fno-rtti` disables it → compile error if used).
- **`const_cast`/`reinterpret_cast`** emit **no instructions** — they only change the compiler's type view. Their "cost" is entirely in correctness (UB risk), not cycles.
- **RTTI data**: each polymorphic class has a `std::type_info` object, referenced from its vtable. This adds a little to binary size; `-fno-rtti` removes it (and forbids `typeid` on polymorphic types + `dynamic_cast`).
- **Strict aliasing:** the optimizer assumes objects of unrelated types don't alias; dereferencing a `reinterpret_cast`ed pointer to an incompatible type is UB and can be miscompiled. `std::bit_cast`/`memcpy` are the defined alternatives.
- **`std::bit_cast`** requires source and destination to be the **same size** and **trivially copyable**; it's `constexpr`-friendly and compiles to a `memcpy`/register move.

## 12. Performance Considerations

- **`static_cast`, `const_cast`, `reinterpret_cast`: effectively free** (compile-time; at most a pointer offset for MI upcasts). Use freely where appropriate.
- **`dynamic_cast` is the only cast with real runtime cost** — an RTTI lookup + graph walk. Avoid it in hot loops; hoist it out or replace with a virtual function.
- **RTTI footprint:** `type_info` objects add to binary size; embedded/size-constrained builds sometimes use `-fno-rtti` and design around it (virtuals, tags).
- **Prefer virtual dispatch over `dynamic_cast` chains**: a virtual call is one indirect branch; a chain of `dynamic_cast`s is several RTTI walks.
- **`std::variant` + `std::visit`**: no vptr, no RTTI, dispatch via a jump table — often faster than `dynamic_cast` for closed sets.
- **Measure**: `perf`/microbenchmarks reveal whether `dynamic_cast` matters; often it doesn't outside tight loops, but when it does, it's significant.

---

## 13. Common Mistakes

- **Using a C-style cast** `(T)x` — may silently become a `reinterpret_cast`, hiding a dangerous conversion. Fix: use the specific named cast.
- **`static_cast`ing a downcast that's actually wrong** → UB when you use the result. Fix: `dynamic_cast` (checked) unless you can *prove* the type.
- **Forgetting to test `dynamic_cast`'s result** for `nullptr` → deref crash. Fix: `if (auto* d = dynamic_cast<D*>(p))`.
- **`dynamic_cast` on a non-polymorphic type** → compile error ("source type is not polymorphic"). Fix: give the base a virtual function (usually a virtual destructor).
- **Modifying a truly-`const` object via `const_cast`** → UB. Fix: only `const_cast` objects that aren't actually const.
- **Dereferencing a `reinterpret_cast`ed pointer of incompatible type** → strict-aliasing UB. Fix: `std::bit_cast`/`memcpy`.
- **Confusing `typeid` (exact type) with `dynamic_cast` (is-a)** → wrong logic for subclasses. Fix: `dynamic_cast` for "kind of", `typeid ==` for "exactly".
- **`typeid` on a dereferenced null polymorphic pointer** → throws `std::bad_typeid`. Fix: null-check first.
- **Overusing `dynamic_cast` chains** instead of virtual functions → brittle, slow. Fix: add a virtual method / visitor.
- **Assuming `.name()` is portable/human-readable** — it's implementation-defined (often mangled). Fix: demangle (`c++filt`/`abi::__cxa_demangle`) if you need readability; don't rely on its format.

---

## 14. Best Practices & Coding Standards

- **Never use C-style or function-style casts in C++**; use named casts (ES.48, ES.49).
- **Choose the least powerful cast** that works: prefer implicit/`static_cast` over `dynamic_cast` over `reinterpret_cast` (Type.1).
- **Prefer virtual functions / `variant` over `dynamic_cast`** for type-dependent behavior (C.146 uses `dynamic_cast` only when unavoidable).
- **When you do downcast, use `dynamic_cast` and check the result** (or the reference form + catch) unless correctness is provable.
- **Restrict `const_cast` to removing const on objects that aren't truly const**; document why it's safe.
- **Avoid `reinterpret_cast`; use `std::bit_cast`/`memcpy`** for type-punning (C++20).
- **Give polymorphic bases a virtual destructor** so RTTI/`dynamic_cast` work and deletion is correct ([Ch 08](ch08-polymorphism-vtables.md)).
- **Keep `dynamic_cast` out of hot paths**; hoist or redesign.
- **Make conversions explicit** with `explicit` constructors/conversion operators rather than relying on casts.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Name the four C++ casts and when to use each." — The table in §4.1, with danger levels.
- "Difference between `static_cast` and `dynamic_cast` for a downcast?" — Compile-time unchecked vs runtime-checked (nullptr/throw); `dynamic_cast` needs a polymorphic type + RTTI.
- "What does `dynamic_cast` cost and how does it work?" — RTTI via vptr + base-graph walk.
- "When is `const_cast` UB?" — Modifying an object that was originally `const`.
- "Why avoid `reinterpret_cast` / C-style casts?" — Aliasing UB, portability, hidden `reinterpret`; prefer `bit_cast`.
- "`typeid` vs `dynamic_cast`?" — Exact type vs is-a; both need RTTI for polymorphic types.
- "How would you avoid a `dynamic_cast` chain?" — Virtual function / visitor / `variant`.

**Real industry usage:**

- **Plugin systems / message dispatch** occasionally need `dynamic_cast` to recover a concrete type from a base interface — but well-designed ones use virtual dispatch or visitors.
- **Serialization / networking / hardware** use `reinterpret_cast`/`bit_cast`/`memcpy` for byte-level work (carefully, with attention to endianness/alignment).
- **Legacy C API interop** uses `const_cast` to bridge non-const C signatures.
- **Performance-critical code** (games, HFT) often builds with `-fno-rtti` and forbids `dynamic_cast` on hot paths, preferring tags/`variant`.
- **Code review gates**: C-style casts are frequently banned by style guides/linters; named casts are required.

---

## 16. FAQs

**Q: Why does C++ have four casts instead of one?**
A: To make intent explicit, searchable, and individually checked. Each cast does only its narrow job, so you can't accidentally combine (say) a `reinterpret` with stripping `const` the way a C-style cast can.

**Q: `static_cast` vs `dynamic_cast` for downcasting?**
A: `static_cast` is unchecked (UB if wrong) and free; `dynamic_cast` checks at runtime (returns `nullptr` for pointers, throws `std::bad_cast` for references) but needs a polymorphic type and costs an RTTI walk.

**Q: What makes a type "polymorphic" for `dynamic_cast`/`typeid`?**
A: It has at least one virtual function (hence a vptr and RTTI). Usually a virtual destructor.

**Q: When is `const_cast` safe vs UB?**
A: Safe to remove `const` when the object isn't actually `const` (you only had a const view). UB to **modify** an object that was **defined** `const`.

**Q: Why is `reinterpret_cast` dangerous?**
A: It reinterprets bits with almost no rules; dereferencing the result through an incompatible type breaks strict aliasing (UB) and is non-portable. Use `std::bit_cast`/`memcpy` for punning.

**Q: `typeid` vs `dynamic_cast`?**
A: `typeid(x) == typeid(T)` tests the **exact** dynamic type; `dynamic_cast<T*>(p)` succeeds for `T` **or any derived type** (an is-a test).

**Q: Does `dynamic_cast` work without RTTI?**
A: No. With `-fno-rtti`, `dynamic_cast` (on polymorphic types) and `typeid` on polymorphic types won't work.

**Q: Is `std::move` a cast?**
A: Effectively yes — it's `static_cast<T&&>` producing an rvalue reference so move operations are selected ([Ch 11](ch11-copy-move-rule-of-five.md)).

**Q: What's the modern replacement for `reinterpret_cast` type-punning?**
A: `std::bit_cast<Dest>(src)` (C++20) for same-size trivially-copyable types, or `std::memcpy`.

**Q: How do I get a readable type name from `type_info::name()`?**
A: It's implementation-defined (often mangled). Demangle with `c++filt` or `abi::__cxa_demangle` on GCC/Clang.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. Which cast is runtime-checked?
   A) static_cast B) dynamic_cast C) const_cast D) reinterpret_cast
2. Which cast can add/remove `const`?
   A) static_cast B) dynamic_cast C) const_cast D) reinterpret_cast
3. `dynamic_cast<D*>(p)` on failure returns:
   A) garbage B) nullptr C) throws D) the base pointer
4. `dynamic_cast<D&>(r)` on failure:
   A) returns nullptr B) throws std::bad_cast C) is UB D) returns base
5. `dynamic_cast` requires the source type to be:
   A) trivial B) polymorphic (has a virtual) C) final D) an aggregate
6. Truncating `double`→`int` is best done with:
   A) reinterpret_cast B) const_cast C) static_cast D) C-style
7. Reinterpreting a pointer's bits as an integer uses:
   A) static_cast B) dynamic_cast C) reinterpret_cast D) const_cast
8. Modifying an object originally declared `const` via `const_cast` is:
   A) fine B) UB C) a compile error D) a linker error
9. `typeid(*p) == typeid(D)` tests:
   A) is-a D B) exact dynamic type is D C) static type D) size
10. `dynamic_cast<D*>(p)` succeeds when the object is:
    A) exactly D only B) D or a subclass of D C) any Base D) never
11. C-style cast `(T)x` is discouraged because it:
    A) is slow B) may silently become reinterpret_cast C) needs RTTI D) throws
12. RTTI is disabled by:
    A) -O2 B) -fno-rtti C) -Wall D) -std=c++20
13. Safe type-punning in C++20 uses:
    A) reinterpret_cast B) union C) std::bit_cast D) const_cast
14. An upcast (Derived*→Base*) is:
    A) always unsafe B) always safe C) needs dynamic_cast D) UB
15. Which cast typically emits no runtime instructions (single inheritance ptr)?
    A) dynamic_cast B) static_cast upcast C) neither D) both A and B
16. `typeid(*p)` where `p` is a null polymorphic pointer:
    A) returns nullptr B) throws std::bad_typeid C) UB D) returns Base info
17. `std::move(x)` is essentially:
    A) dynamic_cast B) static_cast<T&&> C) const_cast D) reinterpret_cast
18. A crosscast between sibling bases needs:
    A) static_cast B) dynamic_cast C) const_cast D) no cast
19. Dereferencing a reinterpret_cast'd incompatible pointer is:
    A) fine B) strict-aliasing UB C) checked D) slow but safe
20. Best replacement for a `dynamic_cast` chain by concrete type:
    A) more casts B) a virtual function C) reinterpret_cast D) const_cast

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
int main(){ double d=7.9; std::cout << static_cast<int>(d); }
```
2.
```cpp
#include <iostream>
struct A{virtual ~A()=default;}; struct B:A{}; struct C:A{};
int main(){ A* a=new B; std::cout << (dynamic_cast<B*>(a)!=nullptr) << (dynamic_cast<C*>(a)!=nullptr); delete a; }
```
3.
```cpp
#include <iostream>
#include <typeinfo>
struct A{virtual ~A()=default;}; struct B:A{};
int main(){ A* a=new B; std::cout << (typeid(*a)==typeid(B)); delete a; }
```
4.
```cpp
#include <iostream>
int main(){ int n=5; const int* p=&n; *const_cast<int*>(p)=9; std::cout<<n; }
```
5.
```cpp
#include <iostream>
#include <typeinfo>
struct A{virtual ~A()=default;}; struct B:A{}; struct C:B{};
int main(){ A* a=new C; std::cout << (dynamic_cast<B*>(a)!=nullptr); delete a; }
```
6.
```cpp
#include <iostream>
#include <bit>
#include <cstdint>
int main(){ float f=2.0f; auto b=std::bit_cast<std::uint32_t>(f); std::cout << (std::bit_cast<float>(b)==2.0f); }
```
7.
```cpp
#include <iostream>
struct A{virtual ~A()=default;}; struct B:A{ int x=7; };
int main(){ A* a=new B; if(auto* b=dynamic_cast<B*>(a)) std::cout<<b->x; delete a; }
```
8.
```cpp
#include <iostream>
struct A{virtual ~A()=default;}; struct B:A{}; struct C:A{};
int main(){ A* a=new C; auto* b=dynamic_cast<B*>(a); std::cout << (b==nullptr); delete a; }
```
9.
```cpp
#include <iostream>
int main(){ int x=10; long addr=reinterpret_cast<long>(&x); int* p=reinterpret_cast<int*>(addr); std::cout<<*p; }
```
10.
```cpp
#include <iostream>
#include <typeinfo>
struct A{}; // non-polymorphic
int main(){ A a; std::cout << (typeid(a)==typeid(A)); }
```

### 17.3 Debugging (10)

1. `Derived* d = static_cast<Derived*>(basePtr);` then `d->onlyInDerived()` crashes when `basePtr` is a different type. Fix?
2. `dynamic_cast<Derived*>(basePtr)` fails to compile: "source type is not polymorphic". Cause and fix?
3. `const int ci=5; int* p=const_cast<int*>(&ci); *p=9;` — "works" in debug, crashes in release. Explain.
4. `int bits = *reinterpret_cast<int*>(&someFloat);` gives wrong values at `-O2`. Why, and the correct approach?
5. Code uses `(Derived*)basePtr` and nobody notices it's actually a `reinterpret_cast`. How to make such bugs visible?
6. `if (typeid(*p) == typeid(Base))` never matches even though `p` sometimes points to a `Base`-derived object. Explain the semantics vs `dynamic_cast`.
7. `dynamic_cast<Derived&>(baseRef)` crashes the program with an uncaught exception. What's happening and the fix?
8. Program built with `-fno-rtti` fails to compile on a `dynamic_cast`. Options?
9. `typeid(*p)` throws when `p` is null. Fix?
10. A hot loop does `dynamic_cast` millions of times and is slow. Redesign suggestion?

### 17.4 Coding (10)

1. Write a function `describe(const Shape&)` using `dynamic_cast` to print concrete-type-specific info; then rewrite it using a virtual function.
2. Implement const/non-const `at()` overloads sharing code via the `std::as_const` + `const_cast` idiom.
3. Use `static_cast` to safely traverse a `void*` round-trip and print the value.
4. Demonstrate `dynamic_cast` returning `nullptr` for a wrong type and handle it.
5. Use `std::bit_cast` to inspect the raw bits of a `float`; print them in hex.
6. Show a crosscast in a multiple-inheritance diamond using `dynamic_cast`.
7. Write a safe wrapper that calls a legacy `void log(char*)` from a `const std::string&` using `const_cast` (documenting the safety precondition).
8. Compare `typeid` exact-match vs `dynamic_cast` is-a on a 3-level hierarchy.
9. Reinterpret an array of `std::byte` as a struct via `memcpy` (not `reinterpret_cast`) and print a field.
10. Build a `variant<Circle,Square>` + `visit` version of a shape-area function (no casting/RTTI).

### 17.5 Advanced Coding (5)

1. Implement a mini type-registry: map `std::type_index` → factory function; construct objects by their `type_info`.
2. Demonstrate strict-aliasing UB: show a `reinterpret_cast` pun that miscompiles at `-O2` and fix it with `std::bit_cast`.
3. Write a `checked_cast<T>(Base*)` helper that `dynamic_cast`s and throws a custom exception with the mangled type name (demangled via `abi::__cxa_demangle` on GCC).
4. Measure `dynamic_cast` vs virtual-call vs `variant::visit` for the same dispatch in a loop; report timings.
5. Implement pointer adjustment awareness: in a multiple-inheritance layout, print the numeric addresses of the same object as `Base1*`, `Base2*`, and `Derived*` to show the offsets `static_cast` applies.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "You receive a `Base*` from a plugin and must handle `TypeA` and `TypeB` differently. How, and how would you avoid casting?" *Expected: `dynamic_cast` if forced; better, a virtual method / visitor.*
2. **(Bloomberg/HFT-style)** "Profiling shows `dynamic_cast` dominating a hot path. Options?" *Expected: virtual dispatch, tag+`variant`, `-fno-rtti` design, hoist the cast.*
3. **(Systems-style)** "You must parse a binary packet into a struct. Which cast, and what are the pitfalls?" *Expected: `memcpy`/`bit_cast`, alignment/endianness/aliasing, not raw `reinterpret_cast` deref.*
4. **(Microsoft-style)** "Explain when `const_cast` is legitimate." *Expected: bridging const-incorrect APIs / sharing overload code; never modify a truly-const object.*
5. **(Apple-style)** "Difference between `typeid` and `dynamic_cast`, and their runtime requirements?" *Expected: exact vs is-a; both need RTTI/polymorphic type.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑B, 5‑B, 6‑C, 7‑C, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑C, 14‑B, 15‑D, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `7` — truncation toward zero.
2. `10` — is a `B` (1), not a `C` (0).
3. `1` — dynamic type is exactly `B`.
4. `9` — `n` isn't truly const; modifying via `const_cast` is legal here.
5. `1` — `C` derives from `B`, so `dynamic_cast<B*>` succeeds (is-a).
6. `1` — `bit_cast` round-trips.
7. `7` — checked downcast succeeds, prints `x`.
8. `1` — `C` is not a `B`; `dynamic_cast<B*>` → nullptr → `b==nullptr` is true.
9. `10` — pointer↔integer round-trip.
10. `1` — non-polymorphic `typeid` uses the static type, matches `A`.

**Debugging:**
1. Use `dynamic_cast<Derived*>` and test for null, or ensure the type via design; `static_cast` doesn't check.
2. Base isn't polymorphic. Add a virtual function (typically `virtual ~Base()=default;`).
3. Modifying a truly-`const` object is UB; the optimizer may place `ci` in read-only memory or constant-fold it. Never write through `const_cast` to a const object.
4. Strict-aliasing violation: reading a `float` through an `int*`. Use `std::bit_cast<int>(someFloat)` or `memcpy`.
5. Ban C-style casts (compiler `-Wold-style-cast`, linter); require named casts so `reinterpret_cast` is visible/greppable.
6. `typeid ==` matches the **exact** dynamic type; a derived object's `typeid` is the derived type, not `Base`. Use `dynamic_cast<Base*>` (always true here) or test the actual derived types.
7. Reference `dynamic_cast` throws `std::bad_cast` on failure; wrap in `try/catch` or use the pointer form and check null.
8. Either build with RTTI enabled, or redesign to avoid `dynamic_cast` (virtual function, tag/`variant`).
9. Null-check `p` before `typeid(*p)`; or use `typeid(p)` (pointer's static type) if that's what you need.
10. Replace with a virtual function or `variant`+`visit`; hoist the type check out of the loop.

**Coding (sketches):**
1.
```cpp
// dynamic_cast version:
void describe(const Shape& s){ if(auto* c=dynamic_cast<const Circle*>(&s)) std::cout<<"r="<<c->r; }
// virtual version: add  virtual void describe() const = 0;  and override per shape.
```
2. See Example 4.
3.
```cpp
int i=42; void* v=static_cast<void*>(&i); int* p=static_cast<int*>(v); std::cout<<*p;
```
4. See Example 2 (`tryDog(&cat)`).
5.
```cpp
#include <bit>
#include <cstdint>
#include <iostream>
float f=1.5f; auto b=std::bit_cast<std::uint32_t>(f); std::cout<<std::hex<<b;
```
6.
```cpp
struct L{virtual ~L()=default;}; struct R{virtual ~R()=default;}; struct D:L,R{};
L* l=new D; R* r=dynamic_cast<R*>(l);   // crosscast L*→R* via dynamic_cast
```
7.
```cpp
void log(char*);                       // legacy, does NOT modify
void wrap(const std::string& s){ log(const_cast<char*>(s.c_str())); } // precondition: log won't write
```
8. `typeid(*p)==typeid(Mid)` (exact) vs `dynamic_cast<Mid*>(p)` (true for Mid and Leaf).
9.
```cpp
struct S{int a;}; std::byte buf[sizeof(S)]{}; S s; std::memcpy(&s,buf,sizeof(S)); std::cout<<s.a;
```
10. See Example 6 style + `std::visit` (Ch 08 answer key #10).

**Advanced (sketches):**
1.
```cpp
#include <typeindex><unordered_map><functional>
std::unordered_map<std::type_index, std::function<Base*()>> reg;
reg[std::type_index(typeid(Derived))] = []{ return new Derived; };
```
2. `*reinterpret_cast<int*>(&f)` may be hoisted/miscompiled at `-O2`; `std::bit_cast<int>(f)` is defined.
3.
```cpp
template<class T> T* checked(Base* b){ if(auto* p=dynamic_cast<T*>(b)) return p; throw std::runtime_error(typeid(T).name()); }
```
4. Loop three variants; expect virtual ≈ variant << dynamic_cast in cost typically.
5. Print `(void*)static_cast<L*>(&d)`, `(void*)static_cast<R*>(&d)`, `(void*)&d`; the `R*` address differs by the `L` subobject size (offset).

---

## 18. Memory Tricks

- **"Sane, Dynamic, Const, Reckless"** → **s**tatic (Sane), **d**ynamic (checked), **c**onst (labels), **r**einterpret (Reckless).
- **"static = compile-time promise; dynamic = runtime proof."**
- **"const_cast changes the sticker, not the object."** Modifying a truly-const object = UB.
- **"reinterpret = re-label the bits, no questions asked."** Prefer `bit_cast`.
- **"dynamic_cast: pointer fails to null, reference fails to throw."**
- **"typeid = exactly; dynamic_cast = kind-of."**
- **"Reach for a cast? First reach for a virtual function."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** C++ replaces C's ambiguous `(T)x` with **four named casts** so intent is explicit and checkable. **`static_cast`** handles well-defined, compile-time conversions — numeric changes, safe upcasts, unchecked downcasts (you guarantee correctness), and `void*` round-trips. **`dynamic_cast`** performs **runtime-checked** downcasts/crosscasts in **polymorphic** hierarchies, returning `nullptr` (pointer form) or throwing `std::bad_cast` (reference form); it uses **RTTI** reachable through the object's vptr and costs a base-graph walk. **`const_cast`** adds/removes `const`/`volatile` — safe unless you modify an object that was truly `const` (UB). **`reinterpret_cast`** reinterprets bits with almost no rules; dereferencing incompatible types breaks strict aliasing, so prefer **`std::bit_cast`**/`memcpy`. **RTTI** (`typeid`/`type_info`) reports the dynamic type of polymorphic objects (`typeid ==` tests the *exact* type; `dynamic_cast` tests *is-a*). Choose the **least powerful cast**, and prefer **virtual functions / `variant`** over `dynamic_cast` chains.

**Pointer-based recap:**
- → **4 casts**: `static_cast` (compile-time), `dynamic_cast` (runtime-checked), `const_cast` (cv only), `reinterpret_cast` (raw bits).
- → **`static_cast`**: numeric, upcast (safe), downcast (unchecked/UB if wrong), `void*`.
- → **`dynamic_cast`**: polymorphic types only; ptr→`nullptr`, ref→`throw std::bad_cast`; uses RTTI (cost).
- → **`const_cast`**: only changes const/volatile; modifying a truly-const object = **UB**.
- → **`reinterpret_cast`**: bit reinterpretation; deref of incompatible type = aliasing **UB**; prefer `bit_cast`.
- → **RTTI**: `typeid` (exact dynamic type) vs `dynamic_cast` (is-a); both need a polymorphic type; `-fno-rtti` disables.
- → **Avoid C-style casts** (`(T)x`) — may silently `reinterpret`; use named casts.
- → **Prefer least powerful cast**; better yet, a **virtual function**/`variant` over `dynamic_cast`.
- → **Up/down/cross**: upcast safe/implicit, downcast checked, crosscast needs `dynamic_cast`.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── CASTS & RTTI CHEAT SHEET ────────────────────────┐
│ static_cast<T>(e)   compile-time, well-defined                            │
│   • int↔double, enum↔int   • upcast D*→B* (safe)                          │
│   • downcast B*→D* UNCHECKED (UB if wrong)  • void*↔T*  • explicit ctors  │
│                                                                            │
│ dynamic_cast<T>(e)  RUNTIME-checked, needs polymorphic type (RTTI)         │
│   • ptr: nullptr on fail   • ref: throws std::bad_cast                    │
│   • succeeds for T or subclass of T (is-a)   • cost: base-graph walk      │
│                                                                            │
│ const_cast<T>(e)    add/remove const/volatile ONLY                        │
│   • OK if object not truly const   • modify truly-const object = UB        │
│                                                                            │
│ reinterpret_cast<T>(e)  raw bit reinterpretation, no checks                │
│   • ptr↔uintptr_t   • deref incompatible type = strict-aliasing UB         │
│   • PREFER std::bit_cast<T>(x) (C++20) / memcpy for punning               │
│                                                                            │
│ C-style (T)x  = tries const/static/reinterpret silently → AVOID           │
│                                                                            │
│ RTTI:  typeid(x) → const std::type_info&                                  │
│   • typeid(*p)==typeid(D)  → EXACT dynamic type                           │
│   • dynamic_cast<D*>(p)    → IS-A (D or derived)                          │
│   • needs virtual (vptr); -fno-rtti disables; null deref → bad_typeid     │
│                                                                            │
│ RULE: least powerful cast; prefer virtual fn / variant over dynamic_cast  │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file           │
└──────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *static vs dynamic downcast* → unchecked (UB) vs runtime-checked (null/throw).
- *const_cast UB* → modifying a truly-const object.
- *reinterpret danger* → aliasing UB; use `bit_cast`.
- *typeid vs dynamic_cast* → exact type vs is-a.
- *avoid* → C-style casts and `dynamic_cast` chains (use virtuals).

---

*End of Chapter 09. Next: [Chapter 10 — Operator Overloading & `friend`](ch10-operator-overloading.md).*
