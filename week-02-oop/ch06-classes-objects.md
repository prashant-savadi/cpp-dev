# Chapter 06 — Classes, Objects & Encapsulation

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 15–25 min | **Importance:** 10/10
>
> **Section:** S2 Object-Oriented Programming | **Week:** 2 | **Prerequisites:** [Ch 01 — Compilation & Linking Model](../week-01-foundations/ch01-compilation-model.md); ability to read basic C++ (functions, `struct`, `#include`).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a class *is*
   - 4.2 `class` vs `struct`
   - 4.3 Access specifiers & encapsulation
   - 4.4 Data members & member functions
   - 4.5 `this` pointer
   - 4.6 Constructors
   - 4.7 Member initializer lists & initialization order
   - 4.8 Destructors & object lifetime
   - 4.9 `static` members
   - 4.10 `const` correctness, `mutable`
   - 4.11 Special member functions overview
   - 4.12 Aggregates, POD & trivial types
   - 4.13 `explicit`, delegating & inheriting constructors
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

- Define a **class** and explain the difference between a **class** (a type/blueprint) and an **object** (an instance in memory).
- Explain **encapsulation** and why access specifiers (`public`/`private`/`protected`) exist.
- State the *only* difference between `class` and `struct` in C++.
- Write **constructors** (default, parameterized, delegating) and **destructors** correctly.
- Use a **member initializer list** and explain **initialization order** (and the classic bug it causes).
- Explain the **`this` pointer**, when it is needed, and what `const` member functions do to it.
- Use `static` data members and `static` member functions correctly, including their storage and linkage.
- Apply **`const` correctness** and `mutable`.
- Distinguish **aggregate**, **POD**, and **trivial** types and know why interviewers care.
- Use `explicit` to prevent surprising implicit conversions.

---

## 2. Prerequisites

- [Chapter 01 — The Compilation & Linking Model](../week-01-foundations/ch01-compilation-model.md): you should know what a *declaration* vs *definition* is, and why non-inline definitions live in one `.cpp`.
- Basic C++: you can write a `main`, call functions, and read a `struct` with plain data.
- Every OOP term used here (encapsulation, instance, member) is defined the first time it appears — no prior OOP experience assumed.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Before classes, programs modeled the world with **free functions plus raw data structures**. Data and the code that operated on it lived apart, so nothing stopped any part of the program from corrupting that data — e.g., setting a bank balance to a nonsense value, or forgetting to keep two related fields consistent. As programs grew, this became unmanageable.

A **class** bundles **data** (state) together with the **functions** that are allowed to touch that data (behavior), and lets you **hide** the internal representation behind a controlled interface. That bundling + hiding is **encapsulation**.

### Analogy: a coffee machine

A coffee machine has:

- **Private internals**: water pump, heating element, pressure valve. You cannot (and should not) poke these directly — you might scald yourself or break the machine.
- **A public interface**: an "Espresso" button, a "Water" light. You interact only through these.
- **Invariants it protects**: it never dispenses coffee without enough water and correct pressure.

A C++ class is the coffee machine. The pump and valve are **private data members**. The "Espresso" button is a **public member function**. The rule "never brew without water" is an **invariant** the class enforces in its member functions and constructors. You get to *use* the machine without knowing — or being able to break — how it works inside.

### Key insight

> A class is a **blueprint** (a *type*). An **object** is a physical machine built from that blueprint (an *instance* occupying memory). One blueprint → many machines. `class Machine {...};` is the blueprint; `Machine m;` builds one.

---

## 4. Complete Explanation (Theory)

### 4.1 What a class *is*

A **class** is a user-defined **type**. It describes:

- **Data members** (also called *fields*, *attributes*, or *instance variables*): the state each object holds.
- **Member functions** (also called *methods*): the operations on that state.
- **Access rules**: who may touch each member.

An **object** (or **instance**) is a concrete value of that type — an actual region of memory laid out according to the class, with its own copy of the non-static data members.

```cpp
class Point {      // the class = the blueprint (a type)
    int x_;        // data member
    int y_;        // data member
public:
    int x() const { return x_; }   // member function
    int y() const { return y_; }
};

Point p;           // p is an OBJECT (an instance of Point)
```

Terminology note used throughout this book: a trailing underscore (`x_`) is a common convention marking a **private data member**, distinguishing it from a parameter or accessor named `x`.

### 4.2 `class` vs `struct`

In C++ there is exactly **one** difference between `class` and `struct`:

| | `struct` | `class` |
|---|----------|---------|
| Default member access | **`public`** | **`private`** |
| Default base-class inheritance access | **`public`** | **`private`** |

Everything else is identical: both can have constructors, destructors, member functions, `private`/`protected`/`public` sections, inheritance, templates, etc. This is unlike C, where `struct` is *only* passive data.

Convention (not a language rule): use `struct` for **passive aggregates** with public data and no invariants; use `class` when you have **invariants** to protect behind a private interface.

### 4.3 Access specifiers & encapsulation

Three access levels control who can name a member:

- **`public`** — accessible from anywhere. This is the class's **interface**.
- **`private`** — accessible only from within the class's own member functions (and its `friend`s, see [Ch 10](ch10-operator-overloading.md)). This is the **implementation**.
- **`protected`** — like `private`, but also accessible from **derived classes** (see [Ch 07](ch07-inheritance-composition.md)).

**Encapsulation** is the principle of exposing a minimal, stable *interface* (public) while hiding the *implementation* (private) so that (a) callers cannot violate the class's **invariants**, and (b) you can change the internals later without breaking callers.

An **invariant** is a condition that must always be true for a valid object (e.g., "a `Date`'s month is 1–12"). Encapsulation lets the class *guarantee* invariants because only its own code can mutate the state.

```cpp
class Temperature {
    double celsius_;                       // hidden representation
public:
    void setCelsius(double c) { celsius_ = c; }
    double fahrenheit() const {            // interface doesn't reveal storage
        return celsius_ * 9.0 / 5.0 + 32.0;
    }
};
```

If tomorrow you store Kelvin internally, callers of `fahrenheit()` never notice — that is the payoff of encapsulation.

### 4.4 Data members & member functions

- **Non-static data members** exist **once per object**. Their layout defines `sizeof(the class)` (plus padding, see [Ch 16](../week-03-memory-pointers/ch16-alignment-padding.md)).
- **Member functions** exist **once per class** (as code in the `.text` section), *not* per object. Calling `p.f()` passes `p`'s address as a hidden `this` argument — there is no per-object copy of the function.

This is the single most common misconception for beginners: adding a member function does **not** grow `sizeof` the object. Only (non-static) *data* members and virtual machinery ([Ch 08](ch08-polymorphism-vtables.md)) affect object size.

### 4.5 `this` pointer

Inside a non-static member function, **`this`** is an implicit pointer to the object the function was called on. For a class `T`:

- In a non-`const` member function, `this` has type `T*`.
- In a `const` member function, `this` has type `const T*` — so you cannot modify the object through it.

```cpp
struct Counter {
    int n = 0;
    Counter& increment() {   // returns *this by reference to allow chaining
        ++n;                 // same as ++this->n
        return *this;        // return the object itself
    }
};
// usage: c.increment().increment();  // chaining
```

You need explicit `this->` mainly to (a) disambiguate a member from a parameter of the same name, (b) access members of a dependent base in templates, or (c) take the object's address.

### 4.6 Constructors

A **constructor** is a special member function that **initializes** an object. It has the class's name and **no return type**. It runs automatically when an object is created.

Kinds you must know:

- **Default constructor**: callable with no arguments — `T()`.
- **Parameterized constructor**: takes arguments — `T(int, int)`.
- **Copy constructor**: `T(const T&)` — builds a new object from an existing one. (Full treatment in [Ch 11](ch11-copy-move-rule-of-five.md).)
- **Move constructor**: `T(T&&)` — steals resources from a temporary. (See [Ch 11](ch11-copy-move-rule-of-five.md).)

If you declare **no** constructors at all, the compiler generates a default one (which default-initializes members). The moment you declare *any* constructor, the compiler stops generating the no-arg default unless you ask for it with `= default`.

```cpp
class Widget {
    int id_;
public:
    Widget() : id_(0) {}            // default ctor
    explicit Widget(int id) : id_(id) {}  // parameterized ctor
};
```

### 4.7 Member initializer lists & initialization order

The part after the `:` and before the `{` is the **member initializer list**. It **initializes** members directly, as opposed to assigning to them inside the body (which first default-initializes, then assigns — wasteful, and impossible for `const`/reference members).

```cpp
class Account {
    std::string owner_;
    const int id_;          // const member — MUST be initialized in the list
    double balance_;
public:
    Account(std::string owner, int id)
        : owner_(std::move(owner)), id_(id), balance_(0.0) {}   // initializer list
};
```

**Critical rule (a top interview gotcha):** members are initialized in the **order they are declared in the class**, *not* the order they appear in the initializer list. Writing them out of order can silently use an uninitialized member.

```cpp
struct Bad {
    int a;
    int b;
    Bad(int x) : b(x), a(b) {}  // a is initialized FIRST (declared first),
                                // using b which is not yet initialized → UB!
};
```

Compile with `-Wall -Wextra` and the compiler warns: `-Wreorder`. Always list initializers in declaration order.

### 4.8 Destructors & object lifetime

A **destructor** (`~T()`) runs automatically when an object's lifetime ends. It is where you release resources the object owns (memory, files, locks). It takes no arguments and has no return type; there is exactly one per class.

Object lifetime by storage:

- **Automatic (stack) objects**: destroyed at end of their enclosing scope `{ ... }`, in **reverse order of construction**.
- **`static`/global objects**: destroyed at program shutdown (after `main` returns), in reverse order of construction.
- **Dynamic (heap) objects**: created with `new`, destroyed only when you `delete` them (or a smart pointer does — [Ch 18](../week-03-memory-pointers/ch18-smart-pointers.md)).

```cpp
struct Noisy {
    std::string name;
    explicit Noisy(std::string n) : name(std::move(n)) { std::cout << "ctor " << name << '\n'; }
    ~Noisy() { std::cout << "dtor " << name << '\n'; }
};
```

If a class manages a raw resource, the destructor is essential — this is the foundation of **RAII** ([Ch 19](../week-03-memory-pointers/ch19-raii.md)).

### 4.9 `static` members

- A **static data member** belongs to the **class**, not to any object — there is exactly one shared copy for all instances. It must be *declared* in the class and (pre-C++17) *defined* once in a `.cpp`. Since C++17, `inline static` lets you define it in the header.
- A **static member function** has **no `this`**; it can access only static members (or things passed to it). Call it as `T::f()`.

```cpp
struct Widget {
    static inline int count = 0;   // C++17: one shared counter, defined in-class
    Widget()  { ++count; }
    ~Widget() { --count; }
    static int alive() { return count; }  // no 'this'
};
```

Static data members have **static storage duration** (they live for the whole program), not per-object storage, so they do **not** contribute to `sizeof(Widget)`.

### 4.10 `const` correctness, `mutable`

A **`const` member function** promises not to modify the object's observable state; you can call it on `const` objects. Mark every member function that doesn't mutate as `const` — this is **const correctness**, and it is expected at SDE-II level.

```cpp
class Box {
    int volume_;
public:
    int volume() const { return volume_; }  // const: safe on const Box
    void setVolume(int v) { volume_ = v; }   // non-const: mutates
};
const Box b = /*...*/;
b.volume();      // OK
// b.setVolume(3); // ERROR: cannot call non-const member on const object
```

**`mutable`** lets a specific data member be modified even inside a `const` member function — used for things that don't affect *logical* state, like a cache or a mutex.

```cpp
class Cache {
    mutable bool computed_ = false;
    mutable int value_ = 0;
public:
    int get() const {                 // logically const...
        if (!computed_) {             // ...but may fill the cache
            value_ = expensive();
            computed_ = true;
        }
        return value_;
    }
private:
    static int expensive() { return 42; }
};
```

### 4.11 Special member functions overview

Six functions the compiler may generate for you (the **special member functions**):

1. Default constructor `T()`
2. Destructor `~T()`
3. Copy constructor `T(const T&)`
4. Copy assignment `T& operator=(const T&)`
5. Move constructor `T(T&&)`
6. Move assignment `T& operator=(T&&)`

This chapter introduces #1 and #2. The copy/move ones and the **Rule of 0/3/5** are the whole subject of [Ch 11](ch11-copy-move-rule-of-five.md). For now: if you write nothing special, the compiler generates sensible defaults for value-like classes.

### 4.12 Aggregates, POD & trivial types

Interviewers probe these definitions because they govern initialization and ABI:

- **Aggregate**: a class/struct with no user-declared/inherited constructors, no private/protected non-static data members, no virtual functions, and no private/protected/virtual bases. Aggregates support **aggregate initialization**: `Point p{1, 2};`.
- **Trivial type**: has only compiler-provided (trivial) special members and can be safely copied with `memcpy`.
- **Standard-layout type**: layout is predictable and compatible with C (no mixing of access levels for data members, no virtuals, etc.).
- **POD (Plain Old Data)**: historically = trivial **and** standard-layout. The term "POD" is deprecated wording in the standard since C++20, split into "trivial" and "standard-layout," but interviewers still say "POD."

```cpp
struct Point { int x, y; };     // aggregate, trivial, standard-layout (a "POD")
Point p{1, 2};                  // aggregate initialization
```

### 4.13 `explicit`, delegating & inheriting constructors

- **`explicit`** on a single-argument constructor prevents it from being used for **implicit conversions**, avoiding surprising conversions. Prefer `explicit` for single-argument constructors unless implicit conversion is genuinely desired.

```cpp
struct Meters {
    explicit Meters(double v) : v_(v) {}
    double v_;
};
// Meters m = 3.0;   // ERROR (good!): no implicit double->Meters
Meters m{3.0};       // OK: explicit construction
```

- **Delegating constructor**: one constructor calls another to avoid duplicated initialization:

```cpp
class Rect {
    int w_, h_;
public:
    Rect(int w, int h) : w_(w), h_(h) {}
    Rect() : Rect(1, 1) {}          // delegates to the two-arg ctor
};
```

- **Inheriting constructors**: `using Base::Base;` pulls a base's constructors into a derived class (see [Ch 07](ch07-inheritance-composition.md)).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Class (blueprint) vs objects (instances)

```text
       CLASS  Point  (a TYPE / blueprint — no memory of its own)
       ┌────────────────────────────┐
       │ layout: int x_; int y_;    │
       │ code:   x(), y() (shared)  │
       └────────────────────────────┘
                 │  "stamp out" instances
     ┌───────────┼───────────────┐
     ▼           ▼               ▼
  Object p    Object q        Object r
 ┌────────┐  ┌────────┐      ┌────────┐
 │ x_ = 1 │  │ x_ = 5 │      │ x_ = 9 │   each object: its OWN data
 │ y_ = 2 │  │ y_ = 6 │      │ y_ = 0 │
 └────────┘  └────────┘      └────────┘
   member functions x(), y() exist ONCE (in code), shared by all objects
```

### 5.2 Object memory layout & `this`

```text
   Point p;   // on the stack

   address        contents
   0x7ffc..00 ┌──────────────┐  ◄── this == &p  (points here)
              │  x_  (4 bytes)│
   0x7ffc..04 │  y_  (4 bytes)│
              └──────────────┘
   sizeof(Point) == 8   (no padding needed; two 4-byte ints)

   p.x()  ≡  Point::x(&p)     // 'this' = &p passed implicitly
```

### 5.3 Construction / destruction lifecycle (stack objects, reverse order)

```text
{
    Noisy a("A");    // ctor A
    Noisy b("B");    // ctor B
    Noisy c("C");    // ctor C
}   // scope ends: dtor C, dtor B, dtor A   (REVERSE order of construction)
```

### 5.4 Initializer-list order trap

```text
   class T {           declaration order fixes init order:
       int a;   ◄── initialized 1st  (regardless of list order)
       int b;   ◄── initialized 2nd
       T(int x) : b(x), a(b) { }
                        └── a uses b, but b not yet set → garbage!
   };
```

---

## 6. Syntax Reference

```cpp
// --- class definition ---
class Widget {
public:                       // interface
    Widget();                 // default ctor (declaration)
    explicit Widget(int id);  // parameterized ctor, explicit
    ~Widget();                // destructor

    int id() const;           // const member function
    void setId(int id);       // mutating member function

    static int count();       // static member function (no 'this')

private:                      // implementation
    int id_ = 0;              // in-class default member initializer
    static inline int count_ = 0;  // C++17 inline static data member
    mutable int cache_ = 0;   // modifiable in const members
};

// --- out-of-class definitions ---
Widget::Widget() : id_(0) {}
Widget::Widget(int id) : id_(id) { ++count_; }
Widget::~Widget() { --count_; }
int  Widget::id() const { return id_; }
void Widget::setId(int id) { id_ = id; }
int  Widget::count() { return count_; }

// --- creating objects ---
Widget a;             // default-constructed (automatic storage)
Widget b{42};         // direct-list-initialization
auto   c = Widget{7}; // also direct construction (no implicit conversion needed)
Widget* p = new Widget{9};  // dynamic; must delete p later

// --- aggregate ---
struct Point { int x, y; };
Point pt{1, 2};       // aggregate initialization

// --- delegating ctor ---
class Rect { int w_, h_; public:
    Rect(int w, int h) : w_(w), h_(h) {}
    Rect() : Rect(1, 1) {} };
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Encapsulation with an enforced invariant

```cpp
// account.cpp
#include <iostream>
#include <stdexcept>
#include <string>

class Account {
    std::string owner_;
    long long cents_;                 // store money as integer cents (avoid float bugs)
public:
    Account(std::string owner, long long cents)
        : owner_(std::move(owner)), cents_(cents) {
        if (cents_ < 0) throw std::invalid_argument("balance cannot be negative");
    }

    void deposit(long long c) {
        if (c < 0) throw std::invalid_argument("deposit must be non-negative");
        cents_ += c;
    }
    void withdraw(long long c) {
        if (c < 0 || c > cents_) throw std::invalid_argument("invalid withdrawal");
        cents_ -= c;
    }
    long long balance() const { return cents_; }          // read-only accessor
    const std::string& owner() const { return owner_; }
};

int main() {
    Account a("Ada", 10000);          // $100.00
    a.deposit(2500);                  // +$25.00
    a.withdraw(500);                  // -$5.00
    std::cout << a.owner() << " balance = " << a.balance() << " cents\n";
    try {
        a.withdraw(999999);           // invariant guards against overdraw
    } catch (const std::exception& e) {
        std::cout << "rejected: " << e.what() << '\n';
    }
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic account.cpp -o account && ./account
```

Expected output:

```text
Ada balance = 12000 cents
rejected: invalid withdrawal
```

### Example 2 — Lifetime, construction/destruction order

```cpp
// lifetime.cpp
#include <iostream>
#include <string>

struct Noisy {
    std::string name;
    explicit Noisy(std::string n) : name(std::move(n)) {
        std::cout << "ctor " << name << '\n';
    }
    ~Noisy() { std::cout << "dtor " << name << '\n'; }
};

int main() {
    std::cout << "-- enter --\n";
    Noisy a("A");
    {
        Noisy b("B");
        Noisy c("C");
    }                       // b and c destroyed here (reverse: C then B)
    std::cout << "-- leave --\n";
}                           // a destroyed here
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic lifetime.cpp -o lifetime && ./lifetime
```

Expected output:

```text
-- enter --
ctor A
ctor B
ctor C
dtor C
dtor B
-- leave --
dtor A
```

### Example 3 — `static` member as an instance counter

```cpp
// counter.cpp
#include <iostream>

class Widget {
    static inline int count_ = 0;     // C++17: shared across all objects
public:
    Widget()  { ++count_; }
    ~Widget() { --count_; }
    static int alive() { return count_; }   // no 'this'
};

int main() {
    std::cout << Widget::alive() << '\n';    // 0
    Widget a;
    Widget b;
    std::cout << Widget::alive() << '\n';    // 2
    {
        Widget c;
        std::cout << Widget::alive() << '\n'; // 3
    }
    std::cout << Widget::alive() << '\n';    // 2
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic counter.cpp -o counter && ./counter
```

Expected output:

```text
0
2
3
2
```

### Example 4 — `const` correctness and `mutable` cache

```cpp
// cache.cpp
#include <iostream>

class Squared {
    int input_;
    mutable bool has_ = false;    // cache validity; not "logical" state
    mutable long cached_ = 0;
public:
    explicit Squared(int n) : input_(n) {}
    long value() const {          // const: callable on const objects
        if (!has_) {              // fill cache lazily
            cached_ = static_cast<long>(input_) * input_;
            has_ = true;
            std::cout << "(computed)\n";
        }
        return cached_;
    }
};

int main() {
    const Squared s(9);           // const object
    std::cout << s.value() << '\n';   // computes
    std::cout << s.value() << '\n';   // cached, no recompute
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic cache.cpp -o cache && ./cache
```

Expected output:

```text
(computed)
81
81
```

### Example 5 — `explicit` prevents a surprising conversion

```cpp
// explicit_demo.cpp
#include <iostream>

struct Grams {
    explicit Grams(double v) : v(v) {}
    double v;
};

void printMass(const Grams& g) { std::cout << g.v << " g\n"; }

int main() {
    printMass(Grams{500.0});   // OK: explicit construction
    // printMass(500.0);       // ERROR if uncommented: no implicit double->Grams
    Grams g{250.0};
    printMass(g);
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic explicit_demo.cpp -o explicit_demo && ./explicit_demo
```

Expected output:

```text
500 g
250 g
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 1** (`Account a("Ada", 10000);` then `a.deposit(2500)`).

1. **`Account a("Ada", 10000);`** — the compiler picks the constructor `Account(std::string, long long)`.
2. **Member initializer list runs, in declaration order**:
   - `owner_` is declared first → initialized from the string `"Ada"` (moved in). `owner_ == "Ada"`.
   - `cents_` is declared second → initialized to `10000`.
3. **Constructor body runs**: checks `cents_ < 0` → false, so no exception. Object `a` is now fully constructed and valid; its invariant (balance ≥ 0) holds.
4. **`a.deposit(2500);`** — desugars to `Account::deposit(&a, 2500)`. Inside, `this == &a`. `c == 2500`, not negative, so `cents_ += 2500` → `cents_ == 12500`.
5. Later `a.withdraw(500)` → `cents_ == 12000`. Then `balance()` (a `const` member; `this` is `const Account*`) returns `12000`.
6. **`a.withdraw(999999)`** — `c > cents_` is true → `throw std::invalid_argument`. The `catch` prints the message. `a`'s state is unchanged because the check happened *before* mutation (a **strong exception guarantee** for this operation).
7. At the end of `main`, `a` goes out of scope → `~Account()` runs (compiler-generated; it destroys `owner_`, the `std::string`, freeing its buffer).

The invariant "balance ≥ 0" is *guaranteed* by encapsulation: `cents_` is private, so no external code can set it to a bad value — only the constructor and the two checked mutators can change it.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Member default values | Only via constructor initializer lists | **In-class member initializers** (`int id_ = 0;`) since C++11 |
| Static data member with value | Declare in class, **define in `.cpp`**; `static const int` could init in-class | `inline static` (C++17) defines it in-class, header-only |
| Preventing implicit conversion | `explicit` (single-arg only, C++98) | `explicit` also on conversion operators; `explicit(bool)` (C++20) |
| Delegating constructors | Not available (duplicate init code) | `Ctor() : Ctor(args) {}` (C++11) |
| Compiler-gen special members control | Implicit only | `= default` / `= delete` (C++11) |
| Uniform initialization | `T t(a,b);` or `= {}` inconsistently | Brace init `T t{a,b};` (C++11), guards narrowing |
| Aggregate init with bases | Not allowed | Aggregates may have public bases (C++17) |

Modern default-member-initializer example:

```cpp
struct Config {
    int retries = 3;          // C++11 in-class initializer
    bool verbose = false;
    std::string host = "localhost";
};
Config c;                     // uses the defaults; no ctor needed
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Bundling data+behavior | `class`/`struct` with member functions | `struct` (data only) + free functions | `class` | `struct` + `impl` blocks | `class` |
| Default field access | `class`=private, `struct`=public | public (no access control) | package-private by default | private to module by default | public (convention `_name` = private) |
| Encapsulation | `public`/`private`/`protected` | none (by convention only) | `public`/`private`/`protected`/package | `pub` / module privacy | convention (`_`, `__` name-mangling) |
| Constructor | ctor with class name, no return | none (init functions by hand) | ctor with class name | no ctors; associated `fn new()` convention | `__init__` |
| Destructor / cleanup | `~T()` deterministic (RAII) | manual `free`/cleanup | `finalize` (deprecated)/GC, `try-with-resources` | `Drop` trait, deterministic | `__del__` (non-deterministic, GC) |
| Objects on stack | Yes (value semantics) | Yes | No (objects always heap refs) | Yes (value semantics) | No (all objects heap refs) |
| `this`/self | implicit `this` pointer | n/a | implicit `this` | explicit `&self` parameter | explicit `self` parameter |

**Big picture:** C++ (like Rust) gives you **value semantics** and **deterministic destruction** — objects can live on the stack and are cleaned up exactly when scope ends. Java and Python put objects on the heap behind references with garbage collection, so cleanup timing is non-deterministic. C has structs but no built-in encapsulation or constructors — you enforce invariants by convention.

---

## 11. Compiler Behavior & Memory Implications

- **`sizeof` a class** = sum of its non-static data members plus **padding** for alignment ([Ch 16](../week-03-memory-pointers/ch16-alignment-padding.md)). Member *functions*, `static` members, and `typedef`s add **nothing** to object size.
- An **empty class** has `sizeof >= 1` (never 0) so that distinct objects have distinct addresses. `struct Empty{};` → `sizeof == 1`.
- **Member functions** are ordinary functions with a hidden first parameter (`this`). `p.f(x)` compiles roughly to `f(&p, x)`. There is one copy of the code, shared by all objects.
- **`const` member functions** take `this` as `const T*`; this is a compile-time contract, not a runtime cost. Two overloads differing only in `const` are distinct functions (the const one is chosen for const objects).
- **Static data members** live in the `.data`/`.bss` section (static storage duration), *not* inside each object. Pre-C++17 they need one out-of-class definition to avoid a linker error; `inline static` fixes that.
- **Name mangling** encodes the class and signature into the symbol, e.g., `Account::deposit(long long)` mangles to something like `_ZN7Account7depositEx`. Use `nm -C`/`c++filt` to read it (see [Ch 01](../week-01-foundations/ch01-compilation-model.md)).
- **Standard-layout** types have a defined layout compatible with C, enabling `offsetof` and `memcpy` interop; adding access-level mixing or virtual functions breaks that guarantee.

---

## 12. Performance Considerations

- **No overhead for encapsulation.** `getset` accessors and `private` cost nothing at runtime; small accessors inline away at `-O2`, so `p.x()` is as fast as reading a field.
- **Pass big objects by `const&`, not by value**, to avoid copies. Pass small trivially-copyable objects (like `Point`) by value — it can be cheaper and enables optimization.
- **Prefer member initializer lists** over assignment in the body: for members with non-trivial constructors, the body-assignment form default-constructs *then* assigns (two operations); the list constructs once.
- **In-class member initializers** are effectively part of every constructor's initializer list — no extra cost, and they prevent "forgot to initialize" bugs.
- **`static` members** are free of per-object memory but beware thread-safety if mutated concurrently ([Ch 39](../week-06-concurrency-os-net/ch39-mutex-locks.md)).
- **Object size matters for cache**: fewer, well-packed data members → better cache utilization. Reorder members largest-to-smallest to minimize padding (see [Ch 16](../week-03-memory-pointers/ch16-alignment-padding.md)).
- **Measure**: `sizeof(T)` at compile time; use `-O2` and inspect with `objdump -d` to confirm accessors inlined.

---

## 13. Common Mistakes

- **Initializer list order ≠ declaration order.** Members init in *declaration* order; listing out of order (using one member to init another) reads garbage. Fix: match declaration order; enable `-Wreorder`.
- **Assigning in the body instead of initializing.** For `const`/reference members this won't even compile; for others it's wasteful. Fix: use the initializer list.
- **Forgetting to make read-only member functions `const`.** Then you can't call them on `const` objects/`const&` parameters. Fix: mark all non-mutating members `const`.
- **Shadowing members with parameters** without `this->`: `void set(int id_) { id_ = id_; }` assigns the parameter to itself. Fix: rename the parameter or use `this->id_ = id;`.
- **Non-`explicit` single-arg constructor** causing surprising implicit conversions. Fix: mark single-arg constructors `explicit` unless conversion is intended.
- **Defining a `static` data member's storage in a header (pre-C++17)** → multiple-definition linker error. Fix: define in one `.cpp`, or use `inline static` (C++17).
- **Confusing `struct` with C's struct** — assuming no access control. In C++ `struct` members are `public` by default but everything else (ctors, methods) works.
- **Returning a reference/pointer to a private member, breaking encapsulation.** A `const&` getter is fine; a non-const reference to internals lets callers bypass invariants.
- **Uninitialized members.** A default constructor that leaves `int`/pointer members uninitialized yields garbage. Fix: in-class initializers or explicit init in the list.
- **Putting expensive work in a getter without `mutable` caching** or, conversely, marking mutating logic `const` improperly.

---

## 14. Best Practices & Coding Standards

- **Keep data members `private`; expose a minimal public interface.** (Core Guidelines C.9: minimize exposure of members.)
- **Establish and maintain invariants in constructors**; make it impossible to create an invalid object (C.40, C.42).
- **Use in-class member initializers** for defaults; prefer them over repeating values in every constructor (C.48).
- **List initializers in declaration order** and prefer the initializer list over body assignment (C.47).
- **Mark non-mutating member functions `const`** (const correctness, Con.2).
- **Make single-argument constructors `explicit`** (C.46) unless implicit conversion is intended.
- **Prefer `struct` for passive data with no invariants, `class` when you enforce invariants** (C.2, C.8).
- **Use `= default`/`= delete`** to state intent about special members (covered in [Ch 11](ch11-copy-move-rule-of-five.md)).
- **Don't return non-const handles to internals**; preserve encapsulation.
- **One class per header/source pair**, named consistently (see [Ch 01](../week-01-foundations/ch01-compilation-model.md)).

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "What's the difference between a class and a struct in C++?" — Only the default access level (private vs public). Bonus: mention default inheritance access.
- "What is encapsulation and why does it matter?" — Bundling data+behavior and hiding representation to protect invariants and allow safe change.
- "Explain the member initializer list and its order." — Members init in declaration order; classic bug when list order differs.
- "When is a constructor `explicit` and why?" — Prevent implicit conversions; show the `printMass(500.0)` pitfall.
- "Where do static members live? Do member functions increase object size?" — Static: static storage, shared; member functions: shared code, no size impact.
- "What is a POD/trivial/standard-layout type?" — Definitions + why (memcpy, C interop, ABI).
- "How does `const` member function work with `this`?" — `this` becomes `const T*`.

**Real industry usage:**

- **Every codebase** models domain entities as classes with invariants (money, dates, IDs, handles). Encapsulation is how large teams change internals without breaking callers.
- **RAII wrappers** (files, locks, sockets) rely on constructors/destructors for deterministic cleanup — a defining C++ strength used everywhere from databases to game engines.
- **`static` counters/registries**, `explicit` on unit types (e.g., `Meters`, `Seconds`) to prevent unit-mixing bugs, and `const` correctness are standard review requirements at product companies.

---

## 16. FAQs

**Q: What is the difference between a class and an object?**
A: A class is a *type* (a blueprint) that describes layout and behavior. An object is an *instance* — actual memory laid out per the class. One class, many objects.

**Q: Is there any real difference between `class` and `struct`?**
A: Only the default access (and default base access): `class` defaults to `private`, `struct` to `public`. Everything else is identical.

**Q: Does adding a member function make my objects bigger?**
A: No. Member functions are shared code; only non-static data members (and virtual machinery) affect `sizeof`.

**Q: Why do members initialize in declaration order, not initializer-list order?**
A: So that destruction can be the exact reverse regardless of how you wrote the list, and to give a single, unambiguous order. Always write the list in declaration order.

**Q: When must I use the initializer list (not body assignment)?**
A: For `const` members, reference members, base classes, and members without a default constructor. It's also more efficient for members with non-trivial constructors.

**Q: What does `explicit` do?**
A: It forbids using a constructor for implicit conversions, so `Type t = value;` and silent argument conversions won't compile — preventing surprising conversions.

**Q: What's `mutable` for?**
A: To allow modifying a member inside a `const` member function when that member isn't part of the object's logical state (caches, mutexes, lazy computation).

**Q: Where do `static` data members live and how do I initialize them?**
A: In static storage (not per object). Pre-C++17: declare in class, define once in a `.cpp`. C++17+: use `inline static` to define in the header.

**Q: What's a POD?**
A: Legacy term for a type that is both *trivial* (memcpy-able, trivial special members) and *standard-layout* (predictable, C-compatible layout). C++20 uses those two terms instead.

**Q: Should everything be a `class` with getters/setters?**
A: No. Use `struct` for passive data bundles with no invariants; add encapsulation only where you have invariants to protect. Avoid reflexive getset boilerplate.

---

## 17. Exercises

> Solutions are in [§17.7 Answer Key](#177-answer-key). Attempt them before peeking.

### 17.1 Multiple Choice (20)

1. The only difference between `class` and `struct` in C++ is:
   A) structs can't have methods B) default member access C) structs can't have ctors D) classes can't inherit
2. Member functions of a class are stored:
   A) once per object B) once per class (shared code) C) on the heap D) in each object's vtable always
3. Members are initialized in the order:
   A) of the initializer list B) of declaration in the class C) alphabetical D) reverse declaration
4. Which member MUST be set in the initializer list?
   A) an `int` B) a `const int` C) a `static int` D) a `std::string`
5. `sizeof` an empty class `struct E{};` is:
   A) 0 B) 1 C) 4 D) implementation-defined but ≥1 (and typically 1)
6. Inside a `const` member function, `this` has type (for class `T`):
   A) `T*` B) `const T*` C) `T&` D) `const T&`
7. A `static` member function:
   A) has `this` B) has no `this` C) can access non-static members freely D) must be `const`
8. `explicit` on a one-argument constructor:
   A) makes it faster B) prevents implicit conversions C) makes it virtual D) deletes it
9. Which increases `sizeof` an object?
   A) a member function B) a static data member C) a non-static data member D) a typedef
10. A destructor:
    A) can take arguments B) can be overloaded C) has no return type and no args D) returns `int`
11. `mutable` allows:
    A) modifying a member in a `const` function B) inheritance C) faster access D) static storage
12. In-class member initializers (`int x = 5;`) were added in:
    A) C++98 B) C++11 C) C++17 D) C++20
13. `inline static int n = 0;` in a header is valid since:
    A) C++11 B) C++14 C) C++17 D) C++20
14. A delegating constructor:
    A) calls a base constructor B) calls another constructor of the same class C) is always default D) is virtual
15. Which is an aggregate?
    A) `struct P{int x; private: int y;};` B) `struct P{int x,y;};` C) a class with a user ctor D) a class with a virtual function
16. Stack objects are destroyed:
    A) in construction order B) in reverse construction order C) at program end D) never
17. Passing a large object by value vs `const&`:
    A) same cost B) value copies (slower) C) `const&` copies D) value is always faster
18. Which is TRUE about encapsulation?
    A) it slows the program B) it hides representation to protect invariants C) it requires inheritance D) it forbids `struct`
19. A copy constructor has the signature:
    A) `T(T)` B) `T(const T&)` C) `T(T*)` D) `T&()`
20. If you declare any constructor, the compiler:
    A) still generates a default ctor B) stops generating the no-arg default (unless `=default`) C) deletes all ctors D) generates a destructor only

### 17.2 Output Prediction (10)

State the output (or the error and why).

1.
```cpp
#include <iostream>
struct T { int a; int b; T(int x): b(x), a(b) {} };
int main(){ T t(5); std::cout << t.a << ' ' << t.b; }
```
2.
```cpp
#include <iostream>
struct Noisy { Noisy(){std::cout<<"C";} ~Noisy(){std::cout<<"D";} };
int main(){ { Noisy a; Noisy b; } std::cout << "|"; }
```
3.
```cpp
#include <iostream>
struct W { static inline int n=0; W(){++n;} ~W(){--n;} };
int main(){ W a; { W b; std::cout<<W::n<<' '; } std::cout<<W::n; }
```
4.
```cpp
#include <iostream>
struct Box { int v_; int v() const { return v_; } };
int main(){ const Box b{7}; std::cout << b.v(); }
```
5.
```cpp
#include <iostream>
struct E {};
int main(){ std::cout << sizeof(E); }
```
6.
```cpp
#include <iostream>
struct M { explicit M(int){ std::cout<<"M"; } };
void f(M){}
int main(){ M m{3}; f(m); }
```
7.
```cpp
#include <iostream>
struct P { int x=1, y=2; };
int main(){ P p; P q{10,20}; std::cout << p.x+p.y << ' ' << q.x+q.y; }
```
8.
```cpp
#include <iostream>
struct C { int v_; C(int v):v_(v){} int get(){ return v_; } };
int main(){ C c(9); std::cout << c.get(); }
```
9.
```cpp
#include <iostream>
struct Chain { int n=0; Chain& inc(){ ++n; return *this; } };
int main(){ Chain c; c.inc().inc().inc(); std::cout << c.n; }
```
10.
```cpp
#include <iostream>
struct R { int w_,h_; R(int w,int h):w_(w),h_(h){} R():R(2,3){} int area()const{return w_*h_;} };
int main(){ R r; std::cout << r.area(); }
```

### 17.3 Debugging (10)

Find the bug, the stage it fails at (compile/link/runtime/UB), and the fix.

1. `struct T{ const int id; T(){} };` — won't compile. Why?
2. A `static int count;` declared in a class and used, but link fails with "undefined reference to count" (compiled as C++14). Fix?
3. `void setId(int id_) { id_ = id_; }` where `id_` is also a member — the member never changes. Why, and fix?
4. `class Money{ double amt_; public: double amt(){return amt_;} };` — `const Money m; m.amt();` won't compile. Fix?
5. `struct T{int a,b; T(int x):b(x),a(b){}};` produces a warning and wrong value. Explain and fix.
6. A single-arg ctor `Meters(double)` (not explicit) lets `Meters m = 5.0;` compile, causing a unit bug elsewhere. Fix?
7. `struct S{ int* p; S(){ p = new int(0);} };` copies of `S` share the same pointer and double-free on destruction (once a dtor is added). Which chapter/rule addresses this, and what's the immediate concept?
8. `class A{ int x; }; A a; std::cout<<a.x;` prints garbage. Why, and fix?
9. Returning `int& value(){ return v_; }` for a private `v_` lets callers write `obj.value()=999`, bypassing validation. Fix?
10. `struct T{ ~T(int){} };` — won't compile. Why?

### 17.4 Coding (10)

1. Write a `Point3D` aggregate with `x,y,z` and a free function computing its magnitude; initialize with braces.
2. Write a `Stack` of `int` (fixed capacity 100) with `push`, `pop`, `top`, `size`, `empty`, enforcing the invariant (no overflow/underflow via exceptions).
3. Write a `Date` class enforcing month 1–12 and day 1–31 in the constructor; add `const` accessors.
4. Add an instance counter to any class using `inline static` and a `static` accessor; demonstrate it.
5. Write a `Temperature` class storing Celsius privately with `celsius()`, `fahrenheit()`, `kelvin()` accessors (all `const`).
6. Convert a struct that assigns members in the constructor body to use a member initializer list instead.
7. Write a class with a delegating constructor (a `Circle(double r)` and a `Circle()` defaulting to `r=1`).
8. Write a class with a `mutable` cache for an expensive `const` computation; print when it computes.
9. Write a `Rational` (numerator/denominator) that normalizes sign and reduces by gcd in the constructor; add `const` accessors and an `explicit` conversion to `double`.
10. Demonstrate construction/destruction order with three stack objects and one nested scope; predict then verify the output.

### 17.5 Advanced Coding (5)

1. Implement a `NonCopyable` base idea *manually here* (declare copy ops deleted) and show a class that inherits from it cannot be copied. (Deletion is previewed here; full treatment in [Ch 11](ch11-copy-move-rule-of-five.md).)
2. Write a `SmallString` that stores up to 15 chars inline (no heap) plus a length byte; provide `size()`, `c_str()`, and enforce the capacity invariant. Report `sizeof`.
3. Implement a `Singleton` (Meyers' singleton using a function-local `static`) and explain why it's thread-safe since C++11.
4. Write a class whose members are reordered to minimize padding; show `sizeof` before and after (use `char`, `int`, `double`, `char`).
5. Implement a `Result<T>`-like value type holding either a value or an error string, enforcing that exactly one is set; provide `has_value()`, `value()`, `error()` with proper `const` correctness.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Design a `BankAccount` class. What invariants would you enforce, and where?" *Expected: private balance, checked mutators, ctor validation, const accessors, integer cents.*
2. **(Bloomberg-style)** "Why store money as integer cents instead of `double`?" *Expected: floating-point rounding; class encapsulates the representation choice.*
3. **(Amazon-style)** "A teammate exposes all members as `public` for convenience. What's the risk and how do you push back?" *Expected: broken invariants, coupling to representation, harder to change; encapsulate.*
4. **(Meta-style)** "Explain the initializer-list order bug you've seen in code review." *Expected: declaration order vs list order; `-Wreorder`.*
5. **(Systems/HFT-style)** "How do you make a type `memcpy`-able for a lock-free ring buffer?" *Expected: keep it trivial/standard-layout (POD): no virtuals, trivial special members.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑D, 6‑B, 7‑B, 8‑B, 9‑C, 10‑C, 11‑A, 12‑B, 13‑C, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. **Garbage then 5** (e.g., `<garbage> 5`). `a` is declared first, initialized as `a(b)` before `b` is set → UB; `b` becomes 5. (Compiler warns with `-Wreorder`.)
2. `CCDD|` — two ctors (C,C), then both dtors in reverse (D,D), then `|`.
3. `2 1` — `a` makes `n=1`; entering the block `b` makes `n=2`, so it prints `2 `; leaving the block destroys `b` → `n=1`, so it prints `1`.
4. `7` — `v()` is `const`, callable on `const Box`.
5. `1` — empty class has size 1.
6. `M` — `m{3}` calls the explicit ctor (prints `M`); `f(m)` copies `m` (implicit copy ctor prints nothing). Output: `M`.
7. `3 30` — `p` uses defaults (1+2=3), `q{10,20}` → 30.
8. `9`.
9. `3` — chained `inc()` three times.
10. `6` — default delegates to `R(2,3)` → area 6.

**Debugging:**
1. `const int id` is never initialized; a `const` member must be initialized in the initializer list. Fix: `T() : id(0) {}`. (Compile error.)
2. Pre-C++17 `static` data member needs an out-of-class definition: `int T::count = 0;` in a `.cpp`. Or use `inline static int count = 0;` (C++17). (Link error.)
3. The parameter `id_` shadows the member; `id_ = id_` assigns the parameter to itself. Fix: rename param (`int id`) and do `id_ = id;`, or `this->id_ = id_;`. (Logic bug.)
4. `amt()` isn't `const`, so it can't be called on a `const Money`. Fix: `double amt() const { return amt_; }`. (Compile error.)
5. `a` is initialized before `b` (declaration order) using uninitialized `b`. Fix: initialize in declaration order: `T(int x): a(x), b(x) {}` or reorder members. (UB + `-Wreorder` warning.)
6. Make it `explicit Meters(double)`. Then `Meters m = 5.0;` fails; you must write `Meters m{5.0};`. (Prevents logic bug.)
7. This is the **Rule of Three/Five** and ownership — the default copy does a *shallow* copy of the pointer. Addressed in [Ch 11](ch11-copy-move-rule-of-five.md); immediate concept: a class owning a raw resource needs user-defined copy/move (or a smart pointer).
8. `x` is uninitialized (no in-class initializer, no ctor init). Fix: `int x = 0;` or a ctor that initializes it. (UB.)
9. Return by value or `const` reference: `int value() const { return v_; }`. Never hand out a non-const reference to internals. (Encapsulation bug.)
10. A destructor cannot take parameters. Fix: `~T() {}`. (Compile error.)

**Coding (sketches):**
1.
```cpp
#include <cmath>
#include <iostream>
struct Point3D { double x, y, z; };
double magnitude(const Point3D& p){ return std::sqrt(p.x*p.x + p.y*p.y + p.z*p.z); }
int main(){ Point3D p{3,4,0}; std::cout << magnitude(p); }  // 5
```
2.
```cpp
#include <stdexcept>
class Stack {
    int data_[100]; int size_ = 0;
public:
    void push(int v){ if(size_==100) throw std::overflow_error("full"); data_[size_++]=v; }
    int  pop(){ if(size_==0) throw std::underflow_error("empty"); return data_[--size_]; }
    int  top() const { if(size_==0) throw std::underflow_error("empty"); return data_[size_-1]; }
    int  size() const { return size_; }
    bool empty() const { return size_==0; }
};
```
3.
```cpp
#include <stdexcept>
class Date {
    int y_, m_, d_;
public:
    Date(int y,int m,int d):y_(y),m_(m),d_(d){
        if(m<1||m>12||d<1||d>31) throw std::invalid_argument("bad date");
    }
    int year() const {return y_;} int month() const {return m_;} int day() const {return d_;}
};
```
4. See Example 3 (`inline static int count_`, `static int alive()`).
5.
```cpp
class Temperature {
    double c_;
public:
    explicit Temperature(double c):c_(c){}
    double celsius() const { return c_; }
    double fahrenheit() const { return c_*9.0/5.0+32.0; }
    double kelvin() const { return c_+273.15; }
};
```
6. Replace `T(int x){ a_=x; b_=x; }` with `T(int x): a_(x), b_(x) {}`.
7.
```cpp
class Circle { double r_; public:
    explicit Circle(double r):r_(r){}
    Circle():Circle(1.0){}
    double radius() const { return r_; } };
```
8. See Example 4 (`mutable` cache).
9.
```cpp
#include <numeric>
class Rational {
    long n_, d_;
public:
    Rational(long n, long d): n_(n), d_(d) {
        if(d_==0) throw std::invalid_argument("zero denominator");
        if(d_<0){ n_=-n_; d_=-d_; }
        long g = std::gcd(n_<0?-n_:n_, d_);
        if(g){ n_/=g; d_/=g; }
    }
    long num() const { return n_; } long den() const { return d_; }
    explicit operator double() const { return static_cast<double>(n_)/d_; }
};
```
10. Mirror Example 2; predict ctors in order, dtors in reverse (inner scope's objects destroyed first).

**Advanced (sketches):**
1.
```cpp
struct NonCopyable {
    NonCopyable() = default;
    NonCopyable(const NonCopyable&) = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
};
struct Handle : NonCopyable { int fd = -1; };
// Handle a; Handle b = a;  // ERROR: copy deleted
```
2.
```cpp
#include <cstring>
#include <cstddef>
class SmallString {
    char buf_[15]; unsigned char len_ = 0;   // sizeof == 16
public:
    SmallString() { buf_[0]='\0'; }
    void assign(const char* s){ std::size_t n=std::strlen(s); if(n>15) n=15; std::memcpy(buf_,s,n); len_=(unsigned char)n; }
    unsigned size() const { return len_; }
    // c_str() needs null-termination; simplest is to reserve a slot; shown conceptually
};
// sizeof(SmallString) == 16
```
3.
```cpp
class Singleton {
    Singleton() = default;
public:
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;
    static Singleton& instance() {
        static Singleton s;    // C++11: initialized once, thread-safe ("magic statics")
        return s;
    }
};
```
Thread-safe because C++11 mandates that function-local `static` initialization is executed exactly once, with the compiler inserting a guard.
4.
```cpp
struct Bad  { char a; int b; char c; double d; };  // padding-heavy (often 24)
struct Good { double d; int b; char a; char c; };  // fewer holes (often 16)
// print sizeof(Bad), sizeof(Good)
```
5.
```cpp
#include <string>
#include <stdexcept>
template <class T>
class Result {
    bool ok_;
    T val_{};
    std::string err_;
public:
    static Result success(T v){ Result r; r.ok_=true; r.val_=std::move(v); return r; }
    static Result failure(std::string e){ Result r; r.ok_=false; r.err_=std::move(e); return r; }
    bool has_value() const { return ok_; }
    const T& value() const { if(!ok_) throw std::logic_error("no value"); return val_; }
    const std::string& error() const { if(ok_) throw std::logic_error("no error"); return err_; }
private:
    Result() = default;
};
```

---

## 18. Memory Tricks

- **"Class = cookie cutter, Object = cookie."** One cutter, many cookies, each its own dough.
- **"DECLARE order rules."** Members initialize in **declaration** order — not list order. (*"Declaration Decides."*)
- **"Functions are free (in size)."** Methods and statics don't grow the object; only non-static data does.
- **"`const` locks the `this`."** In a `const` method, `this` is `const T*` — the object is read-only.
- **"`explicit` = no sneaky conversions."**
- **"`mutable` = 'except this one'"** — the member that's allowed to change in a `const` method.
- **"Reverse the ribbon."** Destruction is the reverse of construction (last built, first destroyed).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A **class** is a user-defined type bundling **data members** (per-object state) with **member functions** (shared behavior), guarded by **access specifiers**. Making data `private` and exposing a small `public` interface is **encapsulation**, which lets a class enforce **invariants** and change its internals without breaking callers. `class` and `struct` differ only in default access. **Constructors** initialize objects (prefer the **member initializer list**, which runs in *declaration order*), and **destructors** clean up deterministically as objects leave scope (reverse construction order) — the basis of RAII. Non-static member functions receive a hidden **`this`** pointer; `const` member functions get `const T*`. **`static`** members belong to the class, not objects, and don't affect `sizeof`. Use **`const` correctness**, `mutable` for non-logical state, and **`explicit`** to avoid surprising conversions. Know **aggregate/trivial/standard-layout (POD)** because they govern initialization, `memcpy`, and ABI.

**Pointer-based recap:**
- → **Class** = blueprint/type; **object** = instance in memory.
- → `class` vs `struct`: only **default access** (private vs public).
- → **Encapsulation**: private data + public interface → protect invariants, allow change.
- → **Member functions** shared (no size cost); only **non-static data** grows `sizeof`.
- → **`this`**: `T*` in normal methods, `const T*` in `const` methods.
- → **Initializer list** initializes in **declaration order** — watch the reorder bug.
- → **Constructors** build (default/param/delegating/`explicit`); **destructors** clean up in reverse.
- → **`static` members**: one shared copy, static storage; `inline static` (C++17) defines in header.
- → **`const` correctness**: mark non-mutating methods `const`; `mutable` for caches/mutexes.
- → **`explicit`**: block implicit conversions from single-arg constructors.
- → **POD / trivial / standard-layout**: memcpy-able, C-compatible; no virtuals, trivial special members.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── CLASSES & ENCAPSULATION CHEAT SHEET ────────────────────┐
│ class  = private by default   |   struct = public by default (ONLY diff)      │
│ object = instance in memory; each has its OWN non-static data members         │
│                                                                                │
│ ACCESS:  public = interface | private = implementation | protected = +derived │
│ ENCAPSULATION = hide representation behind public interface → guard invariants │
│                                                                                │
│ CTOR: name of class, no return; default / param / delegating / explicit        │
│   member INIT LIST  T(a): x_(a), y_(0) {}   ← runs in DECLARATION order!        │
│   const & reference members MUST be in the init list                           │
│ DTOR: ~T(); no args/return; runs at scope end in REVERSE construction order     │
│                                                                                │
│ this:  T*  in normal method,  const T*  in const method                        │
│ const member fn → callable on const objects; mark all non-mutating as const     │
│ mutable member → modifiable inside const methods (caches, mutex)                │
│                                                                                │
│ STATIC data member: one shared copy, static storage (not in sizeof)            │
│   C++17: inline static int n = 0;  (define in header, no .cpp needed)          │
│ STATIC member fn: no this; call T::f()                                          │
│                                                                                │
│ sizeof(T) = non-static data + padding; methods/statics add 0; empty class = 1  │
│ explicit  → no implicit conversion from 1-arg ctor                             │
│ AGGREGATE: no user ctors/private data/virtuals → brace init P p{1,2};          │
│ POD = trivial (memcpy-able) + standard-layout (C-compatible)                    │
│                                                                                │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file                │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *class vs struct* → default access only (private vs public).
- *init order* → declaration order, not list order.
- *this in const method* → `const T*`.
- *static member* → shared, static storage, not in `sizeof`.
- *explicit* → blocks implicit conversion.
- *POD* → trivial + standard-layout (memcpy/C-compatible).

---

*End of Chapter 06. Next: [Chapter 07 — Inheritance, Composition, Aggregation & Dependency](ch07-inheritance-composition.md).*
