# Chapter 10 — Operator Overloading & `friend`

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–20 min | **Importance:** 8/10
>
> **Section:** S2 Object-Oriented Programming | **Week:** 2 | **Prerequisites:** [Ch 06 — Classes](ch06-classes-objects.md), [Ch 07 — Inheritance](ch07-inheritance-composition.md); helpful: [Ch 11 — Copy & Move](ch11-copy-move-rule-of-five.md), [Ch 14 — References](ch14-references.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What operator overloading is
   - 4.2 Member vs non-member (free) operators
   - 4.3 `friend` functions & classes
   - 4.4 Arithmetic & compound assignment
   - 4.5 Comparison operators & the spaceship `<=>`
   - 4.6 Stream insertion/extraction `<<` `>>`
   - 4.7 Subscript `[]`, call `()`, arrow `->`, dereference `*`
   - 4.8 Increment/decrement (pre vs post)
   - 4.9 Conversion operators
   - 4.10 What you cannot overload; rules & canonical forms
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

- Explain what **operator overloading** is and when it improves (or harms) readability.
- Decide whether an operator should be a **member** or a **non-member (free)** function.
- Use **`friend`** functions/classes correctly and explain why they don't break encapsulation.
- Implement the canonical forms of **arithmetic**, **compound assignment**, **comparison** (including C++20 `<=>`), **stream** (`<<`/`>>`), **subscript**, **call**, **increment/decrement**, and **conversion** operators.
- State the **rules and restrictions** on operator overloading and the list of operators you *cannot* overload.
- Follow the "**do as the ints do**" principle to make overloaded operators intuitive.

---

## 2. Prerequisites

- [Ch 06](ch06-classes-objects.md): member functions, `const` correctness, `this`, `explicit`.
- [Ch 07](ch07-inheritance-composition.md): access levels (for `friend`).
- References ([Ch 14](ch14-references.md)) are used heavily (return by reference/value); copy/move ([Ch 11](ch11-copy-move-rule-of-five.md)) underlies assignment operators — we cross-reference where needed and explain inline.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Built-in types let you write `a + b`, `a == b`, `cout << a`. For your own types, without operator overloading you'd write `add(a, b)`, `equals(a, b)`, `print(cout, a)` — verbose and unnatural for types that *behave like numbers or values* (complex numbers, money, matrices, dates, vectors). **Operator overloading** lets your types reuse the familiar operator syntax so `Money a, b; auto c = a + b;` reads exactly like arithmetic — because conceptually it *is*.

### Analogy: universal power adapters

Operators are like the standard shape of a **power socket**. Every appliance (type) that wants to plug into the "arithmetic grid" agrees to expose the same socket shape (`+`, `-`, `*`). Overloading an operator is **wiring your appliance's internals to the standard socket** so users plug in the same way they do for any other appliance. But — crucially — if you wire the "+" socket to actually *subtract*, you've built a confusing, dangerous adapter. The socket's *shape* is standardized; its *meaning* must match expectations too.

### Key insight

> Overloaded operators are just **functions with funny names** (`operator+`, `operator==`). The compiler rewrites `a + b` into a function call. Overload them **only** when the operation is genuinely operator-like and its meaning is **obvious**; otherwise a named function is clearer. Golden rule: **"When in doubt, do as the `int`s do."**

---

## 4. Complete Explanation (Theory)

### 4.1 What operator overloading is

**Operator overloading** gives operators (`+`, `==`, `<<`, `[]`, …) a meaning for **user-defined types**. Each operator maps to a specially named function:

```cpp
a + b     →  operator+(a, b)      // or  a.operator+(b)
a == b    →  operator==(a, b)
cout << a →  operator<<(cout, a)
a[i]      →  a.operator[](i)
```

You cannot invent new operators or change **arity** (number of operands), **precedence**, or **associativity** — only the *behavior* for your types. At least one operand must be a user-defined type (you can't redefine `int + int`).

### 4.2 Member vs non-member (free) operators

An operator can be a **member function** (its left operand is `*this`) or a **non-member (free) function** (all operands are parameters).

```cpp
struct Vec2 {
    double x, y;
    // MEMBER: left operand is *this
    Vec2& operator+=(const Vec2& r) { x += r.x; y += r.y; return *this; }
};
// NON-MEMBER (free): both operands explicit
Vec2 operator+(Vec2 a, const Vec2& b) { a += b; return a; }
```

**How to choose:**

- **Must be members:** `=`, `[]`, `()`, `->`, and conversion operators (language requirement).
- **Prefer non-member (free)** for **symmetric binary operators** (`+`, `-`, `*`, `==`, `<`, etc.). Why: a free function allows **implicit conversion on both operands**. If `operator+` is a member, `2 + money` won't compile (the left `int` can't be `*this`), but `money + 2` will — an asymmetry. A free `operator+(const Money&, const Money&)` lets both `money + 2` and `2 + money` work (if `Money` has a converting constructor).
- **`<<`/`>>` for streams must be non-member** because the left operand is `std::ostream`, a type you don't own.
- **Compound assignment (`+=`)** is naturally a **member** (it mutates the left operand); then implement the binary `+` as a **free function in terms of `+=`**.

### 4.3 `friend` functions & classes

A **`friend`** declaration grants a specific external function or class access to a class's **`private`** and **`protected`** members. It is declared *inside* the class it grants access to.

```cpp
class Money {
    long cents_;
public:
    explicit Money(long c) : cents_(c) {}
    friend std::ostream& operator<<(std::ostream&, const Money&);   // grant access
    friend bool operator==(const Money&, const Money&);             // symmetric compare
};
std::ostream& operator<<(std::ostream& os, const Money& m) {
    return os << m.cents_ << "c";        // can touch private cents_
}
bool operator==(const Money& a, const Money& b) { return a.cents_ == b.cents_; }
```

Key facts:
- A `friend` is **not a member** — it has no `this`, isn't called with `.`/`->`, and isn't inherited.
- Friendship is **granted, not taken** (you can't declare yourself a friend) and is **not transitive** (a friend of a friend isn't a friend) nor **inherited**.
- It does **not** break encapsulation when used deliberately: the class author *chooses* exactly who gets access, keeping the invariant-protecting boundary intact. It's the standard tool for non-member operators (like `<<`) that need internals.
- A **friend function can be defined inside the class body** (the "hidden friend" idiom), which keeps it out of normal name lookup except via ADL — good for operators.

### 4.4 Arithmetic & compound assignment

Canonical pattern: implement compound assignment as a **member**, then binary arithmetic as a **free function** using it. This avoids duplicated logic and gives correct value semantics.

```cpp
struct Complex {
    double re = 0, im = 0;
    Complex& operator+=(const Complex& r) { re += r.re; im += r.im; return *this; }
    Complex& operator*=(const Complex& r) {
        double nr = re*r.re - im*r.im, ni = re*r.im + im*r.re;
        re = nr; im = ni; return *this;
    }
};
inline Complex operator+(Complex a, const Complex& b) { a += b; return a; }  // take a BY VALUE, reuse +=
inline Complex operator*(Complex a, const Complex& b) { a *= b; return a; }
```

Note `operator+` takes its first argument **by value** — that copy becomes the result, so we mutate it with `+=` and return it (enables copy elision / move). Compound-assignment operators return `*this` **by reference** to allow chaining (`a += b += c`).

### 4.5 Comparison operators & the spaceship `<=>`

Before C++20 you wrote up to **six** comparison operators (`==`, `!=`, `<`, `<=`, `>`, `>=`), usually implementing `==` and `<` and deriving the rest. Since **C++20**, the **three-way comparison operator `<=>`** (the "spaceship") plus `==` can generate all of them:

```cpp
#include <compare>
struct Version {
    int major, minor, patch;
    auto operator<=>(const Version&) const = default;   // generates < <= > >=
    bool operator==(const Version&) const = default;    // generates == and !=
};
// Now v1 < v2, v1 == v2, v1 >= v2, etc. all work with member-wise lexicographic order.
```

`<=>` returns a **comparison category**: `std::strong_ordering`, `std::weak_ordering`, or `std::partial_ordering` (e.g., floating point is `partial_ordering` due to NaN). `= default` gives **member-wise lexicographic** comparison. You can also write a custom `<=>` returning the appropriate category. Note: defaulted `==` is separate from `<=>` (for performance — equality can short-circuit), so declare both when you want all six.

### 4.6 Stream insertion/extraction `<<` `>>`

Because the **left operand is a stream** (`std::ostream&`/`std::istream&`), these **must be non-member** functions, and they **return the stream by reference** to allow chaining (`cout << a << b`).

```cpp
std::ostream& operator<<(std::ostream& os, const Point& p) {
    return os << '(' << p.x << ", " << p.y << ')';   // return os for chaining
}
std::istream& operator>>(std::istream& is, Point& p) {
    return is >> p.x >> p.y;                           // p is non-const (we fill it)
}
```

Often declared `friend` if they need private access. Take the stream by **non-const reference** (streams are stateful).

### 4.7 Subscript `[]`, call `()`, arrow `->`, dereference `*`

- **`operator[]`** (member): element access. Provide **const and non-const** overloads so it works on const and non-const objects. (C++23 allows multiple subscript arguments `a[i, j]`.)
- **`operator()`** (member): makes objects **callable** (function objects / functors). Can take any signature; central to lambdas/`std::function` ([Ch 27](../week-04-stl/ch27-lambdas-functional.md)).
- **`operator->`** (member) and **`operator*`** (member): make a class behave like a **pointer** (smart pointers, iterators). `operator->` must return a pointer (or an object that itself has `operator->`), and the compiler "drills" until it reaches a raw pointer.

```cpp
struct Array {
    int data_[10]{};
    int&       operator[](std::size_t i)       { return data_[i]; }   // non-const
    const int& operator[](std::size_t i) const { return data_[i]; }   // const
};
struct Adder {
    int base;
    int operator()(int x) const { return base + x; }   // functor: Adder{10}(5) == 15
};
```

### 4.8 Increment/decrement (pre vs post)

The compiler distinguishes **prefix** (`++x`) from **postfix** (`x++`) by a **dummy `int` parameter** on the postfix version:

```cpp
struct Counter {
    int n = 0;
    Counter& operator++()    { ++n; return *this; }        // PREFIX: return ref, no dummy
    Counter  operator++(int) { Counter old = *this; ++n; return old; }  // POSTFIX: int dummy, return old value
};
```

**Prefix** returns a reference to the incremented object (cheap). **Postfix** must return the *old* value (a copy), so it's more expensive — prefer `++x` over `x++` for non-trivial types.

### 4.9 Conversion operators

A **conversion operator** converts your type *to* another type. Make them **`explicit`** unless implicit conversion is truly desired (to avoid surprising conversions, echoing `explicit` constructors from [Ch 06](ch06-classes-objects.md)).

```cpp
class Fraction {
    int n_, d_;
public:
    Fraction(int n, int d) : n_(n), d_(d) {}
    explicit operator double() const { return static_cast<double>(n_) / d_; }  // Fraction → double
    explicit operator bool()   const { return n_ != 0; }                       // "is non-zero?"
};
Fraction f{1, 2};
double d = static_cast<double>(f);   // 0.5 (explicit)
if (f) { /* uses explicit operator bool in boolean context */ }
```

`explicit operator bool()` is special: it's usable in **boolean contexts** (`if`, `while`, `&&`) without an explicit cast (contextual conversion), which is why smart pointers and streams work in `if (ptr)`.

### 4.10 What you cannot overload; rules & canonical forms

**Cannot be overloaded:** `::` (scope resolution), `.` (member access), `.*` (pointer-to-member access), `?:` (ternary), `sizeof`, `alignof`, `typeid`, and the compile-time cast operators (`static_cast`, etc.). Also you cannot change **precedence, associativity, or arity**, and cannot create new operators (like `**`).

**Special rules:**
- `=`, `[]`, `()`, `->` **must be members**.
- At least one operand must be a **user-defined type** (class or enum).
- Default arguments are not allowed for overloaded operators (except `operator()`).
- `operator&&`, `operator||`, and `operator,` **lose their short-circuit / sequencing semantics** when overloaded (they become ordinary function calls) — a strong reason **not** to overload them.

**Canonical forms** (the shapes reviewers expect):
- `a += b` member returning `T&`; `a + b` free returning `T` (by value), implemented via `+=`.
- `==`/`<=>` symmetric free or member; in C++20 default them where possible.
- `<<` free `friend` returning `std::ostream&`.
- Prefix `++` returns `T&`; postfix `++(int)` returns `T` (old value).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Operators are functions

```text
   Source              Compiler rewrites to
   ─────────────       ────────────────────────────────
   a + b               operator+(a, b)   (free)   OR   a.operator+(b)  (member)
   a == b              operator==(a, b)
   cout << a           operator<<(cout, a)   (must be free; left is ostream)
   a[i]                a.operator[](i)       (must be member)
   a()                 a.operator()()        (must be member)
   ++a                 a.operator++()        (prefix)
   a++                 a.operator++(0)       (postfix: dummy int)
```

### 5.2 Member vs free & the symmetric-conversion problem

```text
   MEMBER  Money::operator+(const Money&)
       money + 2   → money.operator+(Money(2))    ✅ (2 converts to Money)
       2 + money   → 2.operator+(...)             ✗  (int has no member operator+)  ← ASYMMETRY

   FREE    operator+(const Money&, const Money&)
       money + 2   → operator+(money, Money(2))   ✅
       2 + money   → operator+(Money(2), money)   ✅  ← both sides convert → SYMMETRIC
```

### 5.3 `friend` grants access (chosen by the class)

```text
   class Money {                         operator<<  (NON-member, NON-friend)
     long cents_;   (private)                 │  cannot read cents_  ✗
     friend operator<<(...);  ◄───────────────┘
   };                                     operator<<  (declared friend)
                                               │  CAN read cents_    ✅
   friendship: granted by the class, not transitive, not inherited
```

### 5.4 `operator->` drill-down (smart-pointer-like)

```text
   ptr->member   with   T* operator->() const;
        │
        ▼  compiler applies -> repeatedly until it reaches a raw pointer
   (ptr.operator->())->member   →   rawPtr->member
```

---

## 6. Syntax Reference

```cpp
#include <iostream>
#include <compare>   // for <=> (C++20)

class Money {
    long cents_ = 0;
public:
    Money() = default;
    explicit Money(long c) : cents_(c) {}

    // compound assignment: member, returns T&
    Money& operator+=(const Money& r) { cents_ += r.cents_; return *this; }
    Money& operator-=(const Money& r) { cents_ -= r.cents_; return *this; }

    // unary minus: member
    Money operator-() const { return Money(-cents_); }

    // comparison (C++20): default gives all six via <=> and ==
    auto operator<=>(const Money&) const = default;
    bool operator==(const Money&) const = default;

    // conversion operator: explicit
    explicit operator double() const { return static_cast<double>(cents_) / 100.0; }

    // subscript-like access example on a container type would go here (member)

    // stream operator needs private access → friend
    friend std::ostream& operator<<(std::ostream& os, const Money& m) {   // hidden friend
        return os << '$' << (m.cents_ / 100) << '.' << (m.cents_ % 100);
    }

    long cents() const { return cents_; }
};

// binary + as a FREE function in terms of += (symmetric, value return)
inline Money operator+(Money a, const Money& b) { a += b; return a; }
inline Money operator-(Money a, const Money& b) { a -= b; return a; }

// increment example
struct Counter {
    int n = 0;
    Counter& operator++()    { ++n; return *this; }                 // prefix
    Counter  operator++(int) { Counter t = *this; ++n; return t; }  // postfix (dummy int)
};

// functor
struct Times { int k; int operator()(int x) const { return k * x; } };
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — A `Vec2` with arithmetic, comparison, and streaming

```cpp
// vec2.cpp
#include <iostream>
#include <compare>

struct Vec2 {
    double x = 0, y = 0;

    Vec2& operator+=(const Vec2& r) { x += r.x; y += r.y; return *this; }
    Vec2& operator*=(double s)      { x *= s;   y *= s;   return *this; }

    bool operator==(const Vec2&) const = default;   // C++20 member-wise ==
    friend std::ostream& operator<<(std::ostream& os, const Vec2& v) {
        return os << '(' << v.x << ", " << v.y << ')';
    }
};

inline Vec2 operator+(Vec2 a, const Vec2& b) { a += b; return a; }   // free, via +=
inline Vec2 operator*(Vec2 a, double s)      { a *= s; return a; }
inline Vec2 operator*(double s, Vec2 a)      { a *= s; return a; }   // symmetric scalar*vec

int main() {
    Vec2 a{1, 2}, b{3, 4};
    std::cout << a + b << '\n';       // (4, 6)
    std::cout << 2.0 * a << '\n';     // (2, 4)  — scalar on the LEFT works (free function)
    std::cout << (a == Vec2{1, 2}) << '\n';  // 1 (true)
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic vec2.cpp -o vec2 && ./vec2
```

Expected output:

```text
(4, 6)
(2, 4)
1
```

### Example 2 — `friend operator<<` accessing private data

```cpp
// friend.cpp
#include <iostream>

class Temperature {
    double celsius_;
public:
    explicit Temperature(double c) : celsius_(c) {}
    friend std::ostream& operator<<(std::ostream& os, const Temperature& t) {
        return os << t.celsius_ << "\u00B0C";     // friend can read private celsius_
    }
};

int main() {
    Temperature t(21.5);
    std::cout << t << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic friend.cpp -o friend && ./friend
```

Expected output:

```text
21.5°C
```

### Example 3 — Spaceship `<=>` generates all comparisons

```cpp
// spaceship.cpp
#include <iostream>
#include <compare>

struct Version {
    int major, minor, patch;
    auto operator<=>(const Version&) const = default;   // < <= > >=
    bool operator==(const Version&) const = default;    // == !=
};

int main() {
    Version a{1, 2, 0}, b{1, 3, 0};
    std::cout << (a < b)  << '\n';   // 1
    std::cout << (a == b) << '\n';   // 0
    std::cout << (a >= Version{1,2,0}) << '\n';  // 1
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic spaceship.cpp -o spaceship && ./spaceship
```

Expected output:

```text
1
0
1
```

### Example 4 — Subscript (`[]`) with const/non-const overloads

```cpp
// subscript.cpp
#include <iostream>
#include <stdexcept>

class SafeArray {
    int data_[5]{10, 20, 30, 40, 50};
public:
    int& operator[](std::size_t i) {
        if (i >= 5) throw std::out_of_range("index");
        return data_[i];
    }
    const int& operator[](std::size_t i) const {
        if (i >= 5) throw std::out_of_range("index");
        return data_[i];
    }
};

int main() {
    SafeArray a;
    a[0] = 99;                       // non-const overload (assignable)
    const SafeArray& ca = a;
    std::cout << ca[0] << ' ' << ca[2] << '\n';   // const overload → 99 30
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic subscript.cpp -o subscript && ./subscript
```

Expected output:

```text
99 30
```

### Example 5 — Function object (`operator()`) and pre/post increment

```cpp
// functor_incr.cpp
#include <iostream>

struct MultiplyBy {
    int k;
    int operator()(int x) const { return k * x; }   // callable object
};

struct Counter {
    int n = 0;
    Counter& operator++()    { ++n; return *this; }                  // prefix
    Counter  operator++(int) { Counter old = *this; ++n; return old; } // postfix
};

int main() {
    MultiplyBy times3{3};
    std::cout << times3(10) << '\n';        // 30

    Counter c;
    std::cout << (++c).n << '\n';           // prefix → 1 (returns updated)
    std::cout << (c++).n << '\n';           // postfix → 1 (returns OLD), c.n now 2
    std::cout << c.n << '\n';               // 2
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic functor_incr.cpp -o functor_incr && ./functor_incr
```

Expected output:

```text
30
1
1
2
```

### Example 6 — Conversion operators (`explicit`)

```cpp
// conversion.cpp
#include <iostream>

class Fraction {
    int n_, d_;
public:
    Fraction(int n, int d) : n_(n), d_(d) {}
    explicit operator double() const { return static_cast<double>(n_) / d_; }
    explicit operator bool()   const { return n_ != 0; }
};

int main() {
    Fraction half(1, 2), zero(0, 5);
    std::cout << static_cast<double>(half) << '\n';   // 0.5
    if (half) std::cout << "half is non-zero\n";      // explicit operator bool in bool context
    if (!zero) std::cout << "zero is zero\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic conversion.cpp -o conversion && ./conversion
```

Expected output:

```text
0.5
half is non-zero
zero is zero
```

---

## 8. Step-by-Step Walkthrough

Trace `std::cout << (2.0 * a) << '\n';` from **Example 1** where `a = {1, 2}`.

1. **Operator precedence & rewriting:** `*` binds tighter than `<<`, so it's `std::cout << (operator*(2.0, a)) << '\n';`.
2. **Resolve `2.0 * a`:** the left operand is `double`, so a **member** `operator*` on `double` is impossible; the compiler looks for a **free** `operator*`. It finds `operator*(double, Vec2)`.
3. **Call `operator*(2.0, a)`:** parameter `a` is taken **by value** (`Vec2 a`), copying `{1,2}` into the parameter named `a` inside the function.
4. Inside, `a *= s;` invokes the **member** `operator*=(double)` on the local copy: `x = 1*2 = 2`, `y = 2*2 = 4`. It returns `*this` (the local), but we ignore that reference here.
5. `return a;` returns the local `Vec2{2,4}` **by value**. Thanks to copy elision (RVO), no extra copy is made — the result is constructed directly into the temporary used by `<<`.
6. **Resolve `std::cout << temp`:** left operand is `std::ostream&`, so the compiler picks the **free `friend` `operator<<(std::ostream&, const Vec2&)`**. (It must be free because you can't add members to `std::ostream`.)
7. Inside `operator<<`, it streams `'(' << 2 << ", " << 4 << ')'`, each `<<` returning `os` so they **chain**. The function returns `os` (the same `std::cout`).
8. **Resolve the outer `<< '\n'`:** the returned `std::cout&` now `<<`s the newline (a built-in `char` overload). Returns `std::cout&`, and the full-expression completes.

**Why free functions mattered here:** step 2 (scalar on the left) and step 6 (stream on the left) both required non-member operators, because in each case the **left operand's type is not yours** (`double`, `std::ostream`) and so can't provide a member operator. This is the concrete reason the guideline says "prefer free functions for symmetric binary operators and always for streams."

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03/11) | Modern (C++17/20) |
|--------|----------------------|-------------------|
| Comparisons | write all 6 by hand (or via Boost.Operators) | `<=>` + `= default` generates them (C++20) |
| Equality vs ordering | one `<` reused everywhere | separate `==` (short-circuit) and `<=>` (ordering) |
| `explicit` conversions | only on constructors (C++98); conversion ops implicit | `explicit` conversion operators (C++11), `explicit operator bool` |
| Boolean conversion | "safe bool idiom" (pointer-to-member hack) | `explicit operator bool()` (contextual) |
| Hidden friends | uncommon | idiomatic (define friend `operator<<` in-class) |
| Heterogeneous compare | manual overloads | transparent comparators, `<=>` with mixed types |
| Copy elision on return | often a copy | guaranteed elision for prvalues (C++17) makes value-returning operators cheap |

Pre-C++20 comparison boilerplate (for contrast):

```cpp
struct V { int a, b;
    bool operator==(const V& o) const { return a==o.a && b==o.b; }
    bool operator!=(const V& o) const { return !(*this == o); }
    bool operator<(const V& o)  const { return a<o.a || (a==o.a && b<o.b); }
    bool operator>(const V& o)  const { return o < *this; }
    bool operator<=(const V& o) const { return !(o < *this); }
    bool operator>=(const V& o) const { return !(*this < o); }
};
// C++20 replaces ALL of the above with: auto operator<=>(const V&) const = default;
//                                       bool operator==(const V&) const = default;
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Operator overloading | **Yes** (rich) | No | **No** (except `+` for String) | **Yes** (via traits: `Add`, `PartialEq`, …) | **Yes** (dunder methods `__add__`, …) |
| Mechanism | `operator+` functions | n/a | n/a | trait impls | `__op__` methods |
| Comparison | `<=>`/`==` (C++20) | n/a | `equals`/`compareTo` methods | `PartialOrd`/`Ord` traits | `__lt__`/`__eq__` etc. |
| Stream/print | `operator<<` | `printf` | `toString` | `Display`/`Debug` traits | `__str__`/`__repr__` |
| Callable objects | `operator()` (functors) | function pointers | functional interfaces/lambdas | `Fn`/`FnMut`/`FnOnce` traits | `__call__` |
| Conversions | conversion operators (`explicit`) | casts | explicit methods | `From`/`Into` traits | `__int__`, `__float__` |
| Can overload `&&`/`||`? | yes but loses short-circuit | n/a | n/a | no (reserved) | no |

**Big picture:** C++, Rust, and Python allow operator overloading; **Java deliberately forbids it** (except built-in `String +`) to avoid abuse. Rust ties operators to **traits** (`impl Add for T`), making the contract explicit. Python uses **dunder methods**. C has none. Across all languages that allow it, the same guidance holds: overload only when the meaning is obvious.

---

## 11. Compiler Behavior & Memory Implications

- **Operators are ordinary functions.** `a + b` is a normal call to `operator+`, subject to overload resolution, ADL (argument-dependent lookup), inlining, and name mangling like any function. There is **no runtime magic**.
- **Hidden friends** (friend functions defined in the class body) are found **only via ADL**, which speeds up overload resolution and avoids polluting the global namespace — a modern best practice for operators.
- **Inlining:** small operators (`+=`, `[]`, `operator()`) typically inline at `-O2`, so a `Vec2 + Vec2` compiles to the same instructions as hand-written field arithmetic — zero abstraction penalty.
- **Return-by-value operators** (`+`, `*`) rely on **RVO / move** ([Ch 11](ch11-copy-move-rule-of-five.md)) to avoid copies; C++17 guarantees elision for prvalue returns.
- **`<=>` defaulting** generates comparison functions that compare members lexicographically; the compiler may generate them lazily and inline them.
- **Conversion operators** participate in **implicit conversion sequences** during overload resolution (unless `explicit`), which can cause ambiguities — `explicit` keeps this in check.
- **Object size is unaffected** by adding operators — they're member/free functions, not data (see [Ch 06](ch06-classes-objects.md) §11).

## 12. Performance Considerations

- **Prefer `+=` (member, in-place) over `a = a + b`** for heavy types (matrices, big integers): `+=` mutates without creating a temporary; `+` creates a result object.
- **Prefer prefix `++`/`--`** over postfix for non-trivial types — postfix copies the old value. For iterators in loops, `++it` avoids that copy.
- **Take the first operand of binary `+` by value** (`operator+(T a, const T& b)`) so the copy needed for the result is made once and can be elided/moved.
- **Return streams and compound-assignment by reference**; return arithmetic results by value (enabling RVO).
- **Avoid overloading `&&`/`||`/`,`** — besides losing short-circuit/sequencing, they can silently change evaluation costs and correctness.
- **Small operators inline to nothing extra**; the abstraction is free at `-O2`. Measure with `objdump -d` if in doubt.
- **Conversion operators** can trigger surprising temporary creation; `explicit` avoids hidden conversion costs.

---

## 13. Common Mistakes

- **Making a symmetric binary operator a member** → `2 + money` fails while `money + 2` works. Fix: make `+`, `==`, etc. **free** functions.
- **Overloading operators with surprising meaning** (e.g., `+` that mutates, `==` that isn't reflexive) → confuses everyone. Fix: "do as the ints do."
- **Forgetting to return `*this` (by reference) from `=`/`+=`** → breaks chaining (`a = b = c`). Fix: `return *this;` with return type `T&`.
- **Postfix `++` returning a reference or the new value** → wrong semantics. Fix: return the **old value by value**; signature `T operator++(int)`.
- **`operator<<`/`>>` as members** → won't compile with `cout << obj` naturally. Fix: non-member (usually `friend`), return the stream by reference.
- **Overloading `&&`/`||`/`,`** → lose short-circuit/sequencing. Fix: don't overload these.
- **Non-`explicit` conversion operator** → surprising implicit conversions and ambiguities. Fix: mark `explicit` unless implicit is intended.
- **Only a non-const `operator[]`** → can't index a `const` object. Fix: provide both const and non-const overloads.
- **`friend` overuse** → granting friendship broadly leaks internals. Fix: grant to the minimum set; prefer public accessors when possible.
- **Deep-copy/assignment bugs in `operator=`** for resource-owning classes → covered by the Rule of Five ([Ch 11](ch11-copy-move-rule-of-five.md)); don't hand-roll a broken `operator=`.
- **Not handling self-assignment / not being exception-safe in `operator=`** → see the copy-and-swap idiom in [Ch 11](ch11-copy-move-rule-of-five.md).

---

## 14. Best Practices & Coding Standards

- **Overload operators only for operator-like semantics** with obvious meaning (C.160). When unsure, use a named function.
- **"Do as the ints do"**: keep the conventional meaning, symmetry, and return types (C.161).
- **Symmetric binary operators as non-members**; compound assignment as members; define `+` in terms of `+=` (C.161, C.166 for `->`).
- **Stream operators as non-member `friend`s** returning the stream by reference.
- **Use C++20 `<=>` and `= default`** for comparisons; declare `==` too when you want equality (F.4/C.86-ish guidance).
- **Make conversion operators `explicit`** (C.164); use `explicit operator bool()` for boolean testability.
- **Provide const and non-const `operator[]`** and other accessors.
- **Prefer hidden friends** (define friend operators in-class) to constrain lookup and avoid namespace pollution.
- **Never overload `&&`, `||`, `,`** (C.168 caution).
- **Grant `friend`ship minimally**; it's a deliberate, narrow access grant.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "When should an operator be a member vs a non-member?" — Members for `=`/`[]`/`()`/`->`/conversions; free for symmetric binary and streams (conversion symmetry argument).
- "Why is `operator<<` a non-member/friend?" — Left operand is `std::ostream`, which you don't own.
- "Implement prefix vs postfix `++`." — Prefix returns `T&`; postfix takes a dummy `int` and returns the old value by value.
- "What is the spaceship operator?" — C++20 `<=>` generating ordering; comparison categories; `= default`.
- "Does `friend` break encapsulation?" — No; it's a deliberate, class-controlled access grant.
- "Which operators can't be overloaded?" — `::`, `.`, `.*`, `?:`, `sizeof`, etc.
- "Why not overload `&&`/`||`?" — Lose short-circuit evaluation.

**Real industry usage:**

- **Value types** — `Money`, `Duration`/`chrono`, matrices/vectors (graphics, ML), big integers, complex numbers — define arithmetic/comparison/stream operators for natural syntax.
- **Smart pointers & iterators** implement `*`, `->`, `++`, `==` (STL, `unique_ptr`, ranges).
- **Functors** (`operator()`) power STL algorithms, comparators, and `std::function` (`sort(v.begin(), v.end(), Cmp{})`).
- **Logging/serialization** relies on `operator<<`.
- **C++20 `<=>`** is rapidly replacing hand-written comparison boilerplate in modern codebases; reviewers expect it.

---

## 16. FAQs

**Q: Should an operator be a member or a free function?**
A: `=`, `[]`, `()`, `->`, and conversions **must** be members. Symmetric binary operators (`+`, `==`, `<`) should be **free** so both operands can convert; stream operators **must** be free. Compound assignment (`+=`) is a member.

**Q: Why is `operator<<` usually a `friend`?**
A: It must be a non-member (left operand is `std::ostream`), and it often needs access to private data — `friend` grants exactly that access.

**Q: Does `friend` break encapsulation?**
A: No. The class *chooses* its friends, so the encapsulation boundary is intact and deliberate; it's the standard way to let a non-member operator touch internals.

**Q: How do prefix and postfix `++` differ in code?**
A: Prefix is `T& operator++()`; postfix is `T operator++(int)` (the `int` is an unused tag) and returns the **old** value by copy.

**Q: What's the spaceship operator `<=>`?**
A: C++20's three-way comparison. `auto operator<=>(const T&) const = default;` (plus a defaulted `==`) generates all six comparison operators via lexicographic member comparison; it returns a comparison category (`strong/weak/partial_ordering`).

**Q: Which operators can't be overloaded?**
A: `::`, `.`, `.*`, `?:`, `sizeof`, `alignof`, `typeid`, and the named cast operators. You also can't change precedence/associativity/arity or invent new operators.

**Q: Why avoid overloading `&&` and `||`?**
A: Overloaded versions are ordinary function calls and **lose short-circuit evaluation**, changing semantics and possibly correctness/performance.

**Q: When should a conversion operator be `explicit`?**
A: Almost always, to avoid surprising implicit conversions and ambiguities. Exception: `explicit operator bool()` is the idiomatic "testable in `if`" pattern.

**Q: Why implement `+` in terms of `+=`?**
A: Avoids duplicated logic and gives correct value semantics; `+=` mutates in place (efficient), and `+` reuses it on a by-value copy that becomes the result.

**Q: Are overloaded operators slower than functions?**
A: No — they *are* functions. Small ones inline away, giving zero abstraction penalty.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `a + b` for a user type maps to:
   A) add(a,b) B) operator+(a,b) or a.operator+(b) C) a.plus(b) D) compiler error always
2. Which operator MUST be a member?
   A) `+` B) `<<` C) `[]` D) `==`
3. `operator<<` for streams should be:
   A) a member B) a non-member (often friend) C) static D) virtual
4. Postfix `operator++` is distinguished by:
   A) return type B) a dummy `int` parameter C) `const` D) `friend`
5. Prefix `++` should return:
   A) void B) T by value C) T& (reference to updated) D) bool
6. Postfix `++` should return:
   A) T& B) the old value by value C) void D) bool
7. `friend`ship is:
   A) inherited B) transitive C) granted by the class, not inherited/transitive D) automatic
8. Which cannot be overloaded?
   A) `[]` B) `?:` C) `()` D) `->`
9. The spaceship operator is:
   A) `<>` B) `<=>` C) `==` D) `<<`
10. `auto operator<=>(const T&) const = default;` gives:
    A) only `<` B) `< <= > >=` (and with `==` all six) C) nothing D) only `==`
11. A symmetric binary operator is best a:
    A) member B) free function C) static member D) virtual
12. Overloading `&&` causes it to lose:
    A) precedence B) short-circuit evaluation C) type safety D) constness
13. `explicit operator bool()` is usable in:
    A) arithmetic B) boolean contexts (if/while) without a cast C) nowhere D) only with static_cast
14. `operator[]` should typically have:
    A) one overload B) const and non-const overloads C) a friend D) virtual
15. `operator()` makes an object:
    A) copyable B) callable (a functor) C) comparable D) streamable
16. Which is TRUE about overloaded operators?
    A) they can change precedence B) they are ordinary functions C) they need RTTI D) they're always virtual
17. To make `2 + money` compile you need:
    A) a member operator+ B) a free operator+ (with converting ctor) C) reinterpret_cast D) friend only
18. Compound assignment `+=` should return:
    A) void B) T by value C) T& D) bool
19. You cannot overload an operator if:
    A) both operands are user types B) no operand is a user-defined type C) it's binary D) it returns void
20. Defining a friend operator inside the class body (hidden friend):
    A) is illegal B) limits it to ADL lookup (good practice) C) makes it virtual D) requires RTTI

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
struct P{int x,y; P& operator+=(const P&o){x+=o.x;y+=o.y;return *this;}};
P operator+(P a,const P&b){a+=b;return a;}
int main(){ P a{1,2},b{3,4}; P c=a+b; std::cout<<c.x<<c.y; }
```
2.
```cpp
#include <iostream>
struct C{int n=0; C& operator++(){++n;return *this;} C operator++(int){C t=*this;++n;return t;}};
int main(){ C c; std::cout<<(++c).n<<(c++).n<<c.n; }
```
3.
```cpp
#include <iostream>
struct M{int k; int operator()(int x)const{return k*x;}};
int main(){ M m{4}; std::cout<<m(5); }
```
4.
```cpp
#include <iostream>
#include <compare>
struct V{int a,b; auto operator<=>(const V&)const=default; bool operator==(const V&)const=default;};
int main(){ V x{1,2},y{1,3}; std::cout<<(x<y)<<(x==y)<<(x>y); }
```
5.
```cpp
#include <iostream>
struct F{int n,d; explicit operator double()const{return double(n)/d;}};
int main(){ F f{3,4}; std::cout<<static_cast<double>(f); }
```
6.
```cpp
#include <iostream>
struct A{int v; friend std::ostream& operator<<(std::ostream&os,const A&a){return os<<a.v;}};
int main(){ A a{7}; std::cout<<a<<a; }
```
7.
```cpp
#include <iostream>
struct Arr{int d[3]={1,2,3}; int& operator[](int i){return d[i];} const int& operator[](int i)const{return d[i];}};
int main(){ Arr a; a[0]=9; const Arr& c=a; std::cout<<c[0]<<c[2]; }
```
8.
```cpp
#include <iostream>
struct N{int v; explicit operator bool()const{return v!=0;}};
int main(){ N a{0},b{5}; std::cout<<(bool)a<<(bool)b; }
```
9.
```cpp
#include <iostream>
struct P{int x; P operator-()const{return P{-x};}};
int main(){ P a{5}; P b=-a; std::cout<<b.x; }
```
10.
```cpp
#include <iostream>
struct S{int v; S& operator=(const S&)=default;};
int main(){ S a{1},b{2},c{3}; a=b=c; std::cout<<a.v<<b.v; }
```

### 17.3 Debugging (10)

1. `struct M{ Money operator+(const Money&)const; };` — `2 + m` fails to compile. Fix?
2. `Counter operator++(){...}` for postfix returns the new value; loop logic breaks. Fix the signatures.
3. `std::ostream& operator<<(std::ostream&, const T&)` declared as a member won't compile with `cout << t`. Fix?
4. `T& operator+(const T&)` returns a reference to a local temporary → dangling. Fix?
5. A class overloads `operator&&` and users are surprised the right side always evaluates. Explain.
6. `operator[]` has only a non-const version; `const Vec v; v[0];` fails. Fix?
7. A non-`explicit` `operator bool()` makes `int x = obj;` compile unexpectedly. Fix?
8. `operator=` returns `void`; `a = b = c;` fails. Fix?
9. `friend` declared but the free function still can't access private members (defined in another namespace). What's likely wrong?
10. Defaulted `<=>` present but `x == y` fails to compile. Why (subtlety) and fix?

### 17.4 Coding (10)

1. Implement `Money` (integer cents) with `+`, `-`, `+=`, `-=`, `==`, `<=>`, and `operator<<`.
2. Implement `Matrix2x2` with `+`, `*` (matrix multiply), `==`, and stream output.
3. Implement a `Complex` number with `+`, `*`, `==`, and `operator<<`, plus `operator-` (unary).
4. Implement a `BigInt`-lite (vector of digits) with `+` and `<` and stream output.
5. Implement a fixed `Vector3` with `+`, scalar `*` (both sides), dot via a named function, and `==`.
6. Implement `SafeArray` with bounds-checked const/non-const `operator[]`.
7. Implement a `Fraction` with arithmetic, comparison via `<=>`, and an `explicit operator double`.
8. Implement a functor `Between{low,high}` with `operator()(int)` returning whether a value is in range.
9. Implement prefix/postfix `++`/`--` for a `RingIndex` that wraps modulo N.
10. Implement `operator<<` and `operator>>` for a `Point` so it round-trips through a `stringstream`.

### 17.5 Advanced Coding (5)

1. Implement a minimal `unique_ptr`-like `Owner<T>` with `operator*`, `operator->`, and `explicit operator bool` (no copy; move only — preview [Ch 11](ch11-copy-move-rule-of-five.md)).
2. Implement heterogeneous comparison: a `Meters` type comparable with `int` via `<=>` returning `std::strong_ordering`.
3. Implement `operator+` for a `String` class using copy-and-swap-safe `operator=` (bridge to [Ch 11](ch11-copy-move-rule-of-five.md)).
4. Implement a `Money` where `operator<=>` returns `std::strong_ordering` but `operator==` is customized to compare after currency normalization.
5. Implement a proxy returned by `operator[]` that distinguishes reads from writes (like `std::vector<bool>`'s reference proxy); explain the technique.

### 17.6 Scenario-Based & Company Questions

1. **(Bloomberg-style)** "Design a `Price`/`Money` value type for a trading system. Which operators, member vs free, and why integer cents?" *Expected: `+ - += -= == <=> <<`; free symmetric; integer to avoid float error.*
2. **(Google-style)** "Implement `operator<<` for logging a custom type. Member or free? Why?" *Expected: free `friend`, returns stream, chaining.*
3. **(Meta-style)** "Explain prefix vs postfix increment and their performance." *Expected: postfix copies old value; prefer prefix for non-trivial types/iterators.*
4. **(Microsoft-style)** "Why does C++20 `<=>` exist and what does defaulting it do?" *Expected: removes 6-operator boilerplate; lexicographic; comparison categories.*
5. **(Systems-style)** "A teammate overloaded `operator&&` for a DSL. What's the hidden bug?" *Expected: lost short-circuit evaluation.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑B, 5‑C, 6‑B, 7‑C, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑C, 19‑B, 20‑B.

**Output Prediction:**
1. `46` — c = {4,6}.
2. `112` — `(++c).n`=1; `(c++).n`=1 (old), then c.n=2 → prints `1`,`1`,`2` = `112`.
3. `20`.
4. `100` — `x<y` true(1), `x==y` false(0), `x>y` false(0).
5. `0.75`.
6. `77`.
7. `93` — a[0]=9 (non-const), c[0]=9, c[2]=3.
8. `01` — bool(0)=false(0), bool(5)=true(1).
9. `-5`.
10. `33` — chained assignment: c=3 propagates to b and a → a.v=3, b.v=3.

**Debugging:**
1. Make `operator+` a **free** function `Money operator+(const Money&, const Money&)` (with a converting/`explicit` ctor as appropriate) so the left `int` can convert.
2. Prefix: `Counter& operator++()`; postfix: `Counter operator++(int)` returning the old value by copy.
3. Make it a non-member: `std::ostream& operator<<(std::ostream&, const T&)` (friend if it needs privates).
4. Return **by value** (`T operator+(...)`), not by reference — never return a reference to a local.
5. Overloaded `operator&&` is a normal function call, so **both** operands are always evaluated (no short-circuit). Don't overload it.
6. Add a `const` overload: `const T& operator[](std::size_t) const`.
7. Mark it `explicit operator bool() const`.
8. Return `T&` and `return *this;`.
9. The friend's **definition/signature must match** the declared friend exactly (same namespace/parameters). Ensure the free function is the one named as friend; consider the hidden-friend (in-class) form.
10. Defaulted `<=>` does **not** implicitly give `==` in all cases; declare `bool operator==(const T&) const = default;` alongside.

**Coding (sketches):**
1. See §6 `Money` (add `-`, `-=`).
2.
```cpp
struct Mat2{ double a,b,c,d;
  Mat2 operator+(const Mat2&o)const{return{a+o.a,b+o.b,c+o.c,d+o.d};}
  Mat2 operator*(const Mat2&o)const{return{a*o.a+b*o.c, a*o.b+b*o.d, c*o.a+d*o.c, c*o.b+d*o.d};}
  bool operator==(const Mat2&)const=default; };
```
3.
```cpp
struct Complex{ double re,im;
  Complex& operator+=(const Complex&o){re+=o.re;im+=o.im;return *this;}
  Complex operator-()const{return{-re,-im};}
  bool operator==(const Complex&)const=default;
  friend std::ostream& operator<<(std::ostream&os,const Complex&c){return os<<c.re<<"+"<<c.im<<"i";} };
Complex operator+(Complex a,const Complex&b){a+=b;return a;}
```
4. Store digits little-endian; implement schoolbook `+`, lexicographic-by-length `<`, print reversed.
5.
```cpp
struct V3{ double x,y,z; V3& operator+=(const V3&o){x+=o.x;y+=o.y;z+=o.z;return *this;} bool operator==(const V3&)const=default;};
V3 operator+(V3 a,const V3&b){a+=b;return a;}
V3 operator*(V3 a,double s){a.x*=s;a.y*=s;a.z*=s;return a;}
V3 operator*(double s,V3 a){return a*s;}
double dot(const V3&a,const V3&b){return a.x*b.x+a.y*b.y+a.z*b.z;}
```
6. See Example 4.
7. See §6 (Fraction with `<=>` and `explicit operator double`).
8. `struct Between{int lo,hi; bool operator()(int x)const{return lo<=x&&x<=hi;}};`
9.
```cpp
template<int N> struct Ring{ int i=0;
  Ring& operator++(){ i=(i+1)%N; return *this; }
  Ring operator++(int){ Ring t=*this; ++*this; return t; } };
```
10.
```cpp
std::istream& operator>>(std::istream&is,Point&p){return is>>p.x>>p.y;}
std::ostream& operator<<(std::ostream&os,const Point&p){return os<<p.x<<' '<<p.y;}
```

**Advanced (sketches):**
1.
```cpp
template<class T> class Owner{ T* p_=nullptr; public:
  explicit Owner(T* p):p_(p){} ~Owner(){delete p_;}
  Owner(const Owner&)=delete; Owner& operator=(const Owner&)=delete;
  Owner(Owner&&o)noexcept:p_(o.p_){o.p_=nullptr;}
  T& operator*()const{return *p_;} T* operator->()const{return p_;}
  explicit operator bool()const{return p_!=nullptr;} };
```
2. `struct Meters{ long v; std::strong_ordering operator<=>(int o)const{return v<=>o;} bool operator==(int o)const{return v==o;} };`
3. Implement `operator=` via copy-and-swap ([Ch 11](ch11-copy-move-rule-of-five.md)); `operator+` builds a new `String` from concatenated buffers.
4. `<=>` compares normalized amounts; `operator==` returns true only if normalized amounts (and currency) match.
5. Return a small `Proxy{container, index}` from `operator[]`; its `operator=` performs a write, its `operator T()` performs a read — enabling different behavior for `a[i]=x` vs `x=a[i]`.

---

## 18. Memory Tricks

- **"Operators are functions with funny names."** `a+b` → `operator+(a,b)`.
- **"Do as the ints do."** Match built-in meaning, symmetry, and return types.
- **"Members: = [] () ->; free: the symmetric rest + streams."** (Mnemonic: **"ASBO free"** — Assignment, Subscript, ... are members; Binary/Ordering/Output are free.)
- **"+= is the engine; + is the wrapper."** Implement `+` via `+=`.
- **"Prefix returns the new ref; postfix returns the old copy (with a dummy int)."**
- **"Friend is granted, not grabbed"** — and it's neither inherited nor transitive.
- **"Spaceship launches all six."** `<=>` (+`==`) generates every comparison.
- **"Never overload && || , (comma)"** — you lose short-circuit/sequencing.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Operator overloading lets user-defined types reuse operator syntax by defining specially named functions (`operator+`, `operator==`, `operator<<`). The compiler rewrites `a + b` into a function call, so operators are ordinary functions subject to overload resolution and inlining — **no runtime magic and no size cost**. Some operators (`=`, `[]`, `()`, `->`, conversions) **must** be members; **symmetric binary operators and streams should be non-members** so both operands can convert and because you don't own `std::ostream`. Implement **compound assignment (`+=`) as a member** returning `T&`, then binary `+` as a **free function** in terms of it (first argument by value). Comparisons in **C++20** collapse to the **spaceship `<=>`** plus `==` with `= default`, generating all six. **`friend`** is a deliberate, class-controlled grant of access to privates (not inherited, not transitive) and is the standard tool for non-member operators like `<<`. Follow **"do as the ints do"**: overload only for genuinely operator-like, unambiguous semantics; make conversion operators `explicit`; provide const/non-const `[]`; prefer prefix `++`; and **never** overload `&&`, `||`, or `,`.

**Pointer-based recap:**
- → Operators = functions: `a+b` → `operator+(a,b)`; no runtime magic, no size cost.
- → **Must be members:** `=`, `[]`, `()`, `->`, conversion operators.
- → **Prefer free (non-member):** symmetric binary (`+`, `==`, `<`) for conversion symmetry; **streams must be free**.
- → **Canonical:** `+=` member (returns `T&`); `+` free via `+=` (first arg by value, returns `T`).
- → **C++20 `<=>`** + defaulted `==` generate all six comparisons (comparison categories).
- → **Streams:** `operator<<` non-member `friend`, return `std::ostream&` for chaining.
- → **`++`/`--`:** prefix returns `T&`; postfix `T operator++(int)` returns old value by value.
- → **Conversions:** make `explicit`; `explicit operator bool()` for boolean contexts.
- → **`friend`:** grants access to privates; not inherited/transitive; doesn't break encapsulation.
- → **Can't overload:** `::`, `.`, `.*`, `?:`, `sizeof`, `typeid`, casts; can't change precedence/arity.
- → **Never overload** `&&`, `||`, `,` (lose short-circuit/sequencing).

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── OPERATOR OVERLOADING & friend CHEAT SHEET ────────────────┐
│ a op b  →  operator op(a,b)   (free)   or   a.operator op(b)   (member)     │
│                                                                            │
│ MUST be members: =  []  ()  ->  and conversion operators                   │
│ PREFER free:     + - * / == != < ...  (symmetric conversion) ; << >> (stream)│
│ COMPOUND assign: += -= ...  → member, return T&                            │
│   define + via +=:  T operator+(T a, const T& b){ a+=b; return a; }        │
│                                                                            │
│ COMPARISON (C++20):                                                        │
│   auto operator<=>(const T&) const = default;  // < <= > >=                │
│   bool operator==(const T&) const = default;   // == !=                    │
│   category: strong / weak / partial_ordering                              │
│                                                                            │
│ STREAM:  friend ostream& operator<<(ostream& os, const T& t){...return os;}│
│ INCREMENT: prefix  T& operator++();   postfix  T operator++(int){old;}     │
│ SUBSCRIPT: provide const AND non-const operator[]                          │
│ CALL: operator()  → functor;  ARROW/DEREF: operator-> / operator*          │
│ CONVERSION: explicit operator U() const;  explicit operator bool()         │
│                                                                            │
│ friend: grants private access; NOT inherited, NOT transitive; class chooses│
│ CANNOT overload: ::  .  .*  ?:  sizeof  alignof  typeid  named-casts       │
│ NEVER overload: &&  ||  ,  (lose short-circuit / sequencing)              │
│ RULE: "do as the ints do"; overload only when meaning is obvious           │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file           │
└──────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *member vs free* → `= [] () ->`/conversions are members; symmetric binary + streams are free.
- *why `<<` is free/friend* → left operand is `std::ostream` you don't own.
- *postfix `++`* → `T operator++(int)`, returns old value by value.
- *spaceship* → `<=>` + defaulted `==` generate all six comparisons.
- *never overload* → `&&`, `||`, `,`.

---

*End of Chapter 10. Next: [Chapter 11 — Copy & Move Semantics, Rule of 0/3/5](ch11-copy-move-rule-of-five.md).*
