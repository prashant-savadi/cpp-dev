# Chapter 12 — CRTP, Multiple Inheritance, Diamond Problem & Object Slicing

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–30 min | **Importance:** 8/10
>
> **Section:** S2 Object-Oriented Programming | **Week:** 2 | **Prerequisites:** [Ch 07 — Inheritance](ch07-inheritance-composition.md), [Ch 08 — Polymorphism & vtables](ch08-polymorphism-vtables.md), [Ch 11 — Copy & Move](ch11-copy-move-rule-of-five.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Object slicing
   - 4.2 Multiple inheritance basics
   - 4.3 Ambiguity & name resolution in MI
   - 4.4 The diamond problem
   - 4.5 Virtual inheritance (the fix)
   - 4.6 MI object layout & pointer adjustment
   - 4.7 CRTP: the curiously recurring template pattern
   - 4.8 CRTP for static polymorphism
   - 4.9 CRTP mixins & common uses
   - 4.10 CRTP vs virtual: trade-offs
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

- Explain **object slicing**, when it happens, and how to prevent it.
- Use **multiple inheritance (MI)** and resolve **name ambiguities**.
- Explain the **diamond problem** and fix it with **virtual inheritance**.
- Describe MI **object layout** and why some casts require **pointer adjustment**.
- Implement and explain the **CRTP** (Curiously Recurring Template Pattern) for **static polymorphism** and **mixins**.
- Compare **CRTP vs virtual functions** and choose appropriately.
- Recognize where MI is appropriate (interfaces) vs harmful.

---

## 2. Prerequisites

- [Ch 07](ch07-inheritance-composition.md): base subobjects, construction order, `using`.
- [Ch 08](ch08-polymorphism-vtables.md): vtables/vptr, dynamic dispatch, slicing preview.
- [Ch 11](ch11-copy-move-rule-of-five.md): copy semantics (slicing is a copy phenomenon).
- Templates are used for CRTP; a light touch is enough — full templates are in [Ch 30](../week-05-templates-modern/ch30-template-fundamentals.md).

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Three distinct but related hazards/tools live here:

1. **Object slicing** — a *bug*: copying a derived object into a base-typed value "shaves off" the derived part.
2. **Multiple inheritance & the diamond** — a *feature with a sharp edge*: a class can have several bases, but if two bases share a common ancestor, that ancestor can be duplicated, causing ambiguity.
3. **CRTP** — a *technique*: get polymorphism-like customization **at compile time** with zero runtime cost.

### Analogies

- **Slicing = shipping a deluxe phone in a standard-phone box.** If the box (a `Phone` by value) only has room for the standard model's parts, the deluxe features get physically cut off to fit. You must ship it in a "reference/pointer" (a shipping label to the real device) to keep all its parts.
- **Diamond problem = a person who is both an *Employee* and a *Student*, each of which is a *Person*.** Without care, this person ends up with **two** copies of their `Person` identity (two names, two IDs). **Virtual inheritance** says "there is exactly **one** shared `Person` inside." 
- **CRTP = a template that hands the base a mirror.** The base class is told, at compile time, exactly *which* derived class it lives inside (`Base<Derived>`), so it can call the derived's methods directly — no vtable, all resolved by the compiler.

### Key insight

> **Slicing**: never store or pass polymorphic objects **by value** — use references/pointers/smart pointers. **Diamond**: use **`virtual` inheritance** to keep a single shared base. **CRTP**: `class Derived : public Base<Derived>` gives static (compile-time) polymorphism — fast, but the type set is closed.

---

## 4. Complete Explanation (Theory)

### 4.1 Object slicing

**Object slicing** occurs when a **derived** object is copied into a **base-typed value** (not a reference/pointer). Only the base subobject is copied; the derived data and the polymorphic identity (vptr set to base) are lost.

```cpp
struct Base { int b = 1; virtual const char* who() const { return "Base"; } virtual ~Base() = default; };
struct Derived : Base { int d = 2; const char* who() const override { return "Derived"; } };

Derived der;
Base sliced = der;          // SLICING: only Base part copied; sliced.who() == "Base"
std::cout << sliced.who();  // "Base" — polymorphism lost
```

Where slicing bites:
- **Assigning/initializing a base value** from a derived (`Base b = derived;`).
- **Passing by value** to a `Base` parameter (`void f(Base b)`).
- **Storing in a `std::vector<Base>`** (each `push_back(derived)` slices).

**Prevention:** use `Base&`/`const Base&` parameters, `Base*`, or `std::unique_ptr<Base>`/`std::vector<std::unique_ptr<Base>>`. You can also make the base **non-copyable** or abstract so slicing won't compile.

### 4.2 Multiple inheritance basics

**Multiple inheritance (MI)**: a class derives from **more than one** base.

```cpp
struct Printable  { virtual void print() const = 0; virtual ~Printable() = default; };
struct Serializable { virtual std::string serialize() const = 0; virtual ~Serializable() = default; };

class Document : public Printable, public Serializable {   // MI: two interfaces
public:
    void print() const override { /* ... */ }
    std::string serialize() const override { return "..."; }
};
```

The **safest, most common** use of MI is inheriting from multiple **interfaces** (abstract classes with no data), which is exactly how Java's "implements multiple interfaces" is modeled in C++. MI with **stateful** bases is where trouble (the diamond) appears.

A `Document` object contains **both** base subobjects. Construction order follows the **declaration order of bases** (`Printable` then `Serializable`), then members, then the derived body (destruction reverses).

### 4.3 Ambiguity & name resolution in MI

If two bases declare a member with the **same name**, using it unqualified in the derived class is **ambiguous** — you must qualify with `Base::`.

```cpp
struct A { void f() {} int x = 0; };
struct B { void f() {} int x = 0; };
struct C : A, B {
    void g() {
        // f();      // ERROR: ambiguous (A::f or B::f?)
        A::f();      // qualify to disambiguate
        // x = 1;    // ERROR: ambiguous
        A::x = 1;
    }
};
```

This ambiguity is a **compile-time** error (not silent), which is good. You resolve it with qualification or a `using` declaration.

### 4.4 The diamond problem

The **diamond problem** arises when a class inherits (through MI) from two classes that **share a common base**, and that base is **duplicated**:

```cpp
struct Person { std::string name; };
struct Employee : Person {};     // has a Person
struct Student  : Person {};     // has a Person
struct TA : Employee, Student {};// TA has TWO Person subobjects! (Employee::Person and Student::Person)

TA t;
// t.name = "Ada";   // ERROR: ambiguous — which Person's name?
t.Employee::name = "Ada";        // must qualify; and there are literally two 'name's
```

Consequences: **two copies** of `Person` (wasted space, inconsistent state — two `name`s), and **ambiguous access**. This is the canonical MI pitfall.

### 4.5 Virtual inheritance (the fix)

**Virtual inheritance** makes the shared base a **single, shared subobject** regardless of how many paths reach it. Declare the *intermediate* classes' inheritance as `virtual`:

```cpp
struct Person { std::string name; };
struct Employee : virtual Person {};   // virtual → share the Person
struct Student  : virtual Person {};   // virtual → share the Person
struct TA : Employee, Student {};        // exactly ONE Person subobject now

TA t;
t.name = "Ada";                          // OK: unambiguous, single Person
```

Rules & costs of virtual inheritance:
- There is now **one** `Person` shared by `Employee` and `Student` inside `TA`.
- **The most-derived class (`TA`) is responsible for constructing the virtual base** (`Person`) directly — the intermediate classes' initializations of it are ignored. So `TA` must (implicitly or explicitly) initialize `Person`.
- It adds overhead: objects gain a **vbase pointer/offset** mechanism so the shared base can be located regardless of path — accessing the virtual base member is slightly slower and objects are a bit larger.
- Prefer **stateless (interface) bases** to avoid needing virtual inheritance at all; use `virtual` inheritance only when a **shared stateful base** is genuinely required.

### 4.6 MI object layout & pointer adjustment

With multiple **non-virtual** bases, the derived object concatenates base subobjects; only the **first** base sits at offset 0. Casting `Derived*` to a **non-first** base pointer therefore **adjusts the address** by that base's offset.

```text
   struct A { int a; };  struct B { int b; };  struct C : A, B { int c; };
   C object layout:  [ A::a | B::b | C::c ]
                       ^offset0  ^offset(sizeof A)

   C* c = &obj;
   A* pa = c;   // same address (offset 0)
   B* pb = c;   // address = (char*)c + sizeof(A)   ← POINTER ADJUSTED
   // (void*)pa != (void*)pb  even though they refer to the same object!
```

This is why `static_cast`/`dynamic_cast` may emit an add/subtract for MI, and why comparing raw `void*` of different-base pointers to the "same" object can differ. With **virtual** inheritance, locating the shared base uses an offset stored per-object (vtable/vbase-offset), adding indirection.

### 4.7 CRTP: the curiously recurring template pattern

**CRTP** is a template idiom where a class **derives from a template base instantiated with itself**:

```cpp
template <class Derived>
class Base {
public:
    void interface() {                 // calls into Derived at COMPILE time
        static_cast<Derived*>(this)->implementation();
    }
};

class Widget : public Base<Widget> {   // ← the "curious" recurrence
public:
    void implementation() { /* Widget-specific */ }
};
```

The name comes from the recurrence: `Widget` inherits from `Base<Widget>`. Because the base is a template parameterized on the **concrete** derived type, `static_cast<Derived*>(this)` is valid and lets the base call derived methods **directly** — resolved entirely at **compile time** (no vtable, no vptr, fully inlinable).

Safety note: the `static_cast<Derived*>(this)` is safe **as long as** `Widget` truly is the `Derived` used to instantiate the base (the normal CRTP usage). Misusing it (deriving `class Bad : public Base<Widget>`) is UB.

### 4.8 CRTP for static polymorphism

CRTP achieves **compile-time polymorphism**: the base provides a common interface, each derived customizes it, and dispatch is resolved without runtime cost. Contrast with virtual functions (runtime dispatch, [Ch 08](ch08-polymorphism-vtables.md)).

```cpp
template <class D>
struct Shape {
    double area() const { return static_cast<const D&>(*this).area_impl(); }
};
struct Circle : Shape<Circle> {
    double r;
    explicit Circle(double r) : r(r) {}
    double area_impl() const { return 3.141592653589793 * r * r; }
};
// Circle c(2); c.area();  → inlined call to Circle::area_impl, no vtable
```

Because the concrete type is known at compile time, the calls **inline** and there is **no `Shape*` that can hold any shape** — CRTP does not give you a common base pointer for a heterogeneous container. That's the fundamental trade-off (closed set, static).

### 4.9 CRTP mixins & common uses

CRTP shines as a **mixin** that injects behavior derived from the concrete type:

- **`enable_shared_from_this`** (standard library) is CRTP.
- **Comparison mixins:** define `<` and `==` in the derived; the CRTP base provides `>`, `<=`, `>=`, `!=` (pre-C++20; superseded by `<=>`).
- **Counting instances**, adding `clone()`, or a fluent interface.

```cpp
template <class D>
struct Comparable {
    friend bool operator>(const D& a, const D& b)  { return b < a; }
    friend bool operator<=(const D& a, const D& b) { return !(b < a); }
    friend bool operator>=(const D& a, const D& b) { return !(a < b); }
};
struct Version : Comparable<Version> {
    int v;
    friend bool operator<(const Version& a, const Version& b) { return a.v < b.v; }
};
// Version gets >, <=, >= for free from the mixin, given only operator<
```

### 4.10 CRTP vs virtual: trade-offs

| Aspect | CRTP (static polymorphism) | virtual (runtime polymorphism) |
|--------|----------------------------|--------------------------------|
| Dispatch time | compile time | runtime (vtable) |
| Cost | zero (inlinable) | indirect call + vptr per object |
| Heterogeneous container | **No** (each `Base<D>` is a distinct type) | **Yes** (`vector<unique_ptr<Base>>`) |
| Open extension (add types later, via base ptr) | **No** (closed set) | **Yes** |
| Binary/code size | can bloat (template instantiations) | one shared vtable |
| Use when | hot paths, known type set, mixins | plugin/interface boundaries, open sets |

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Object slicing

```text
   Derived der:  [ Base part | Derived extra ]   vptr → Derived vtable

   Base sliced = der;    (copy into a Base VALUE)
        │ copies ONLY the Base part; sets vptr → Base vtable
        ▼
   sliced:  [ Base part ]        Derived extra = GONE, who() → "Base"

   Fix: Base& r = der;  or  Base* p = &der;  (no copy → keeps full object)
```

### 5.2 Diamond problem: non-virtual vs virtual

```text
   NON-VIRTUAL (duplicated base)          VIRTUAL (shared base)
        Person   Person                        Person   (ONE shared)
          │        │                             ╱   ╲
      Employee  Student                    Employee  Student
           ╲     ╱                              ╲     ╱
             TA                                    TA
   TA has 2 Persons (2 names) → ambiguous   TA has 1 Person → unambiguous

   Layout NON-VIRTUAL:  [ Emp[Person] | Stu[Person] | TA ]   (Person twice)
   Layout VIRTUAL:      [ Emp | Stu | TA | Person(shared) ]  (Person once)
```

### 5.3 MI layout & pointer adjustment

```text
   struct A{int a;}; struct B{int b;}; struct C:A,B{int c;};

   C obj:   offset0 ┌──────┐
                    │ a (A)│  ◄── A* pa = &obj   (same address)
        sizeof(A)   ├──────┤
                    │ b (B)│  ◄── B* pb = &obj   (address + sizeof(A)!)
                    ├──────┤
                    │ c    │
                    └──────┘
   (char*)pb - (char*)pa == sizeof(A)   → cast to non-first base ADJUSTS the pointer
```

### 5.4 CRTP: base sees the derived at compile time

```text
   template<class D> struct Base { void f(){ static_cast<D*>(this)->impl(); } };
   struct Widget : Base<Widget> { void impl(){...} };

   w.f()  ──►  Base<Widget>::f  ──► static_cast<Widget*>(this)->impl()
              (all resolved & inlined at COMPILE time — no vtable/vptr)
```

---

## 6. Syntax Reference

```cpp
#include <string>

// --- slicing (what to avoid) ---
struct Base { virtual ~Base() = default; virtual void f() const {} };
struct Derived : Base { void f() const override {} };
void byValue(Base b);          // SLICES a Derived argument (avoid)
void byRef(const Base& b);     // OK, keeps dynamic type
void byPtr(const Base* b);     // OK

// --- multiple inheritance (interfaces) ---
struct IPrint    { virtual void print() const = 0;      virtual ~IPrint()    = default; };
struct ISerial   { virtual std::string save() const = 0; virtual ~ISerial()  = default; };
struct Doc : public IPrint, public ISerial {
    void print() const override {}
    std::string save() const override { return {}; }
};

// --- disambiguation ---
struct A { void g() {} };
struct B { void g() {} };
struct C : A, B { void h() { A::g(); B::g(); } };   // qualify

// --- diamond + virtual inheritance ---
struct Person   { std::string name; };
struct Employee : virtual Person {};    // virtual base
struct Student  : virtual Person {};
struct TA : Employee, Student {          // single shared Person
    TA() { name = "shared"; }            // most-derived initializes virtual base
};

// --- CRTP ---
template <class D>
struct Printable {
    void print() const { static_cast<const D&>(*this).printImpl(); }
};
struct Report : Printable<Report> {
    void printImpl() const { /* ... */ }
};
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Object slicing demonstrated and prevented

```cpp
// slicing.cpp
#include <iostream>
#include <memory>
#include <vector>

struct Animal {
    virtual const char* sound() const { return "..."; }
    virtual ~Animal() = default;
};
struct Dog : Animal { const char* sound() const override { return "Woof"; } };

void byValue(Animal a) { std::cout << "byValue: " << a.sound() << '\n'; }   // SLICES
void byRef(const Animal& a) { std::cout << "byRef:   " << a.sound() << '\n'; } // keeps type

int main() {
    Dog d;
    byValue(d);        // sliced → "..."
    byRef(d);          // dynamic → "Woof"

    // Correct polymorphic container: pointers, not values
    std::vector<std::unique_ptr<Animal>> zoo;
    zoo.push_back(std::make_unique<Dog>());
    std::cout << "zoo:     " << zoo[0]->sound() << '\n';   // "Woof"
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic slicing.cpp -o slicing && ./slicing
```

Expected output:

```text
byValue: ...
byRef:   Woof
zoo:     Woof
```

### Example 2 — Multiple inheritance of interfaces

```cpp
// mi_interfaces.cpp
#include <iostream>
#include <string>

struct IPrintable  { virtual void print() const = 0;        virtual ~IPrintable() = default; };
struct ISerializable { virtual std::string serialize() const = 0; virtual ~ISerializable() = default; };

class Document : public IPrintable, public ISerializable {
    std::string text_;
public:
    explicit Document(std::string t) : text_(std::move(t)) {}
    void print() const override { std::cout << "[" << text_ << "]\n"; }
    std::string serialize() const override { return "{\"text\":\"" + text_ + "\"}"; }
};

int main() {
    Document doc("hi");
    IPrintable&    p = doc;   p.print();
    ISerializable& s = doc;   std::cout << s.serialize() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic mi_interfaces.cpp -o mi_interfaces && ./mi_interfaces
```

Expected output:

```text
[hi]
{"text":"hi"}
```

### Example 3 — Diamond problem and the virtual-inheritance fix

```cpp
// diamond.cpp
#include <iostream>
#include <string>

struct Person { std::string name = "?"; };
struct Employee : virtual Person {};    // virtual → shared Person
struct Student  : virtual Person {};
struct TA : Employee, Student {
    TA(std::string n) { name = std::move(n); }   // single shared Person
};

int main() {
    TA t("Ada");
    std::cout << t.name << '\n';                 // unambiguous → Ada
    Person& p = t;                               // one Person subobject
    std::cout << p.name << '\n';                 // Ada
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic diamond.cpp -o diamond && ./diamond
```

Expected output:

```text
Ada
Ada
```

> Remove `virtual` from both bases and `t.name` becomes **ambiguous** (two `Person`s) → compile error; you'd have to write `t.Employee::name` / `t.Student::name` and they'd be independent.

### Example 4 — MI pointer adjustment (addresses differ)

```cpp
// mi_layout.cpp
#include <iostream>

struct A { int a = 1; virtual ~A() = default; };
struct B { int b = 2; virtual ~B() = default; };
struct C : A, B { int c = 3; };

int main() {
    C obj;
    A* pa = &obj;
    B* pb = &obj;
    std::cout << std::boolalpha;
    std::cout << "pa==obj addr? " << (static_cast<void*>(pa) == static_cast<void*>(&obj)) << '\n';
    std::cout << "pb==obj addr? " << (static_cast<void*>(pb) == static_cast<void*>(&obj)) << '\n';
    // pb points into the B subobject → different address than &obj
    C* back = dynamic_cast<C*>(pb);     // cross back correctly (adjusts pointer)
    std::cout << "recovered c = " << back->c << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic mi_layout.cpp -o mi_layout && ./mi_layout
```

Expected output (typical; the B address differs):

```text
pa==obj addr? true
pb==obj addr? false
recovered c = 3
```

### Example 5 — CRTP static polymorphism

```cpp
// crtp.cpp
#include <iostream>

template <class Derived>
class Shape {
public:
    double area() const { return static_cast<const Derived&>(*this).area_impl(); }
    void describe() const { std::cout << "area = " << area() << '\n'; }
};

class Circle : public Shape<Circle> {
    double r_;
public:
    explicit Circle(double r) : r_(r) {}
    double area_impl() const { return 3.141592653589793 * r_ * r_; }
};
class Square : public Shape<Square> {
    double s_;
public:
    explicit Square(double s) : s_(s) {}
    double area_impl() const { return s_ * s_; }
};

int main() {
    Circle c(2.0);
    Square s(3.0);
    c.describe();     // compile-time dispatch → Circle::area_impl (inlined)
    s.describe();
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic crtp.cpp -o crtp && ./crtp
```

Expected output:

```text
area = 12.5664
area = 9
```

### Example 6 — CRTP mixin (comparison operators from one `<`)

```cpp
// crtp_mixin.cpp
#include <iostream>

template <class D>
struct Ordered {
    friend bool operator>(const D& a, const D& b)  { return b < a; }
    friend bool operator<=(const D& a, const D& b) { return !(b < a); }
    friend bool operator>=(const D& a, const D& b) { return !(a < b); }
    friend bool operator!=(const D& a, const D& b) { return !(a == b); }
};

struct Version : Ordered<Version> {
    int major, minor;
    friend bool operator<(const Version& a, const Version& b) {
        return a.major != b.major ? a.major < b.major : a.minor < b.minor;
    }
    friend bool operator==(const Version& a, const Version& b) {
        return a.major == b.major && a.minor == b.minor;
    }
};

int main() {
    Version a{1, 2}, b{1, 5};
    std::cout << (a < b) << (a > b) << (a <= b) << (a >= b) << (a != b) << '\n';  // from the mixin
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic crtp_mixin.cpp -o crtp_mixin && ./crtp_mixin
```

Expected output:

```text
10011
```

---

## 8. Step-by-Step Walkthrough

Trace **Example 3** (`TA t("Ada");`) with **virtual** inheritance to see why there's exactly one `Person`.

1. **Construction order with a virtual base:** the most-derived class `TA` is constructed. The special rule: **the virtual base `Person` is constructed first, by the most-derived class `TA`** (not by `Employee` or `Student`).
   - The compiler default-constructs `Person` (its `name = "?"`), *once*, because it's a **shared** subobject.
2. Then the **non-virtual bases** in declaration order: `Employee`, then `Student`. Crucially, their `: virtual Person` initialization of `Person` is **skipped** (the most-derived already built the shared `Person`).
3. Then `TA`'s **members** (none here), then **`TA`'s constructor body**: `name = std::move(n);` sets the *single* shared `Person::name` to `"Ada"`.
4. **`t.name`** resolves unambiguously: there is only one `Person` subobject, so `name` refers to it → prints `Ada`.
5. **`Person& p = t;`** — the compiler locates the shared `Person` subobject inside `t` (using the object's stored virtual-base offset, since with virtual inheritance the base's position isn't a fixed compile-time offset). `p.name` is the same storage → `Ada`.

**Contrast (non-virtual):** without `virtual`, step 1 wouldn't create a shared base; instead `Employee` builds *its* `Person` and `Student` builds *its own* `Person` — **two** subobjects. Then `t.name` in step 4 would be **ambiguous** (a compile error), and you'd have two independent `name`s. Step 5's `Person& p = t;` would also be ambiguous (which `Person`?).

**Cost trace:** virtual inheritance means the position of `Person` within `TA` is found via a per-object offset (stored alongside vtable info), so `p.name` involves one extra indirection compared to a plain base member — the price for having a single shared base.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Comparison mixins (CRTP) | common (Boost.Operators) | mostly replaced by `<=>` (C++20) |
| Preventing slicing | discipline, non-copyable base | `= delete` copy, abstract base, `unique_ptr` containers |
| Interface MI | pure-virtual classes | same; `override`/`final` add safety |
| CRTP ergonomics | verbose | `if constexpr`, concepts, `auto` simplify CRTP bases |
| Static vs dynamic poly | CRTP or virtual | CRTP, virtual, **`std::variant`+`visit`**, concepts |
| Shared ownership in diamonds | manual | `shared_ptr` + virtual inheritance where needed |

Modern note: C++20 **concepts** often replace CRTP for constraint-checking, and `<=>` replaces CRTP comparison mixins. CRTP remains valuable for **static polymorphism**, **mixins injecting behavior**, and library patterns (`enable_shared_from_this`).

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Multiple inheritance | **Yes** (classes) | No | No (interfaces only) | No (traits) | **Yes** (with MRO) |
| Diamond resolution | `virtual` inheritance | n/a | N/A (no state in interfaces) | trait default methods; no state diamond | **C3 linearization (MRO)** |
| Object slicing | **Yes** (value semantics) | struct copy | No (references) | No (moves/refs) | No (references) |
| Static polymorphism | templates / CRTP | macros | generics (type-erased) | generics/traits (monomorphized) | duck typing (runtime) |
| Mixins | CRTP / MI | n/a | interfaces w/ default methods | traits w/ default methods | multiple inheritance / mixins |
| Interface impl | inherit pure-virtual bases | function pointers | `implements` | `impl Trait` | ABCs / duck typing |

**Big picture:** C++ and Python allow full multiple inheritance and must resolve diamonds (C++ via `virtual` inheritance, Python via **MRO/C3 linearization**). Java/Rust sidestep the state-diamond by disallowing multiple **implementation** inheritance (interfaces/traits carry behavior, and Rust monomorphizes generics like CRTP does — zero-cost static dispatch). Object slicing is a C++-specific hazard born of value semantics.

---

## 11. Compiler Behavior & Memory Implications

- **Slicing** is an ordinary copy: the base copy constructor runs on the base subobject only; the destination's vptr is set to the **base** vtable (so it's genuinely a `Base`, not a sliced-but-still-polymorphic thing).
- **Non-virtual MI layout**: base subobjects laid out in declaration order; only the first is at offset 0. Casts to later bases add a **constant offset**; `dynamic_cast`/`static_cast` emit the adjustment. `reinterpret_cast` between base types does **not** adjust → bug.
- **Virtual inheritance** adds a mechanism (a **vbase offset**, typically via the vtable or a hidden pointer) so the shared base can be found from any path. This makes objects larger and virtual-base member access an extra indirection.
- **Construction with virtual bases**: the **most-derived** class constructs each virtual base **once**, before non-virtual bases. Intermediate classes' mem-initializers for the virtual base are ignored.
- **CRTP** produces **no vtable/vptr** (unless you add virtuals): calls are static, fully inlinable. Each `Base<D>` instantiation is a **distinct type**, so heavy CRTP can cause template **code bloat**.
- **`sizeof`**: MI sums base subobjects + members + padding; virtual inheritance adds pointer/offset overhead; CRTP adds nothing beyond the members.

## 12. Performance Considerations

- **CRTP = zero-overhead polymorphism**: no vptr, no indirect call, everything inlines — ideal for hot paths and numeric kernels (used heavily in expression templates, e.g., Eigen).
- **CRTP downside**: can't store mixed types behind one base pointer, and template instantiation per type can **bloat** binary/compile time.
- **Virtual inheritance costs**: larger objects, an extra indirection to reach the shared base, and more complex construction. Use only when a shared stateful base is truly needed; prefer stateless interfaces.
- **Slicing isn't just a bug — it silently copies** (potentially a lot) and destroys behavior; passing by reference avoids both the copy and the correctness loss.
- **MI pointer adjustment** is a cheap constant add, but be wary of `reinterpret_cast` across bases (skips it) and of storing `void*` across base types.
- **Prefer composition / single inheritance of interfaces**; they're simpler and usually as fast.
- **Measure**: CRTP wins in microbenchmarks with tight loops; for open, low-frequency dispatch, virtual is fine and simpler.

---

## 13. Common Mistakes

- **Storing polymorphic objects by value** (`vector<Base>`, `Base b = derived;`, `void f(Base)`) → **slicing**. Fix: references/pointers/`unique_ptr`.
- **Non-virtual diamond** → duplicated base, ambiguous access, inconsistent state. Fix: `virtual` inheritance (or redesign to avoid the shared stateful base).
- **Forgetting the most-derived initializes the virtual base** → surprising default-construction of the shared base. Fix: initialize the virtual base explicitly in the most-derived class if needed.
- **`reinterpret_cast` between MI base types** → skips pointer adjustment → wrong `this`. Fix: `static_cast`/`dynamic_cast`.
- **Ambiguous member access in MI** left unqualified → compile error. Fix: qualify (`A::x`) or `using`.
- **CRTP with the wrong derived type** (`class X : Base<Y>`) → `static_cast<Y*>(this)` is UB. Fix: always `class X : Base<X>`.
- **Expecting a heterogeneous container from CRTP** → impossible (distinct types). Fix: use virtual polymorphism for that.
- **Overusing MI with stateful bases** → complexity, diamonds. Fix: prefer MI of **interfaces** only.
- **Assuming `void*` equality across base pointers** → false under MI (adjusted addresses). Fix: compare typed pointers or `dynamic_cast<void*>` (most-derived) for identity.
- **CRTP base calling derived members in its constructor** → the derived isn't constructed yet (same hazard as virtual calls in ctors, [Ch 08](ch08-polymorphism-vtables.md)). Fix: don't call derived methods during base construction.

---

## 14. Best Practices & Coding Standards

- **Avoid slicing**: pass polymorphic types by `const&`/pointer; store them via `unique_ptr`; make polymorphic bases non-copyable or abstract (C.67 — a polymorphic class should suppress public copy/move).
- **Prefer single inheritance + interfaces**; use MI mainly to **combine interfaces** (C.135).
- **Use `virtual` inheritance only for a genuinely shared base**; keep shared bases **stateless** where possible (C.137).
- **Qualify ambiguous names** or add `using` declarations in MI.
- **CRTP**: ensure `Derived : Base<Derived>`; document the contract; watch template bloat.
- **Prefer `<=>`/concepts (C++20)** over CRTP mixins for comparisons/constraints where applicable.
- **Give polymorphic bases virtual destructors** ([Ch 08](ch08-polymorphism-vtables.md)); relevant when deleting through interface pointers in MI.
- **Don't call derived methods from a CRTP base constructor**.
- **Choose CRTP for zero-cost/static** dispatch (closed set) and **virtual for open/heterogeneous** dispatch.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "What is object slicing? Show it and prevent it." — By-value copy to base; use references/pointers/`unique_ptr`.
- "Explain the diamond problem and how `virtual` inheritance fixes it." — Duplicated base → single shared base; most-derived constructs it.
- "What's the object layout under multiple inheritance? Why do pointers get adjusted?" — Base subobjects concatenated; non-first base at an offset.
- "What is CRTP and why use it?" — Static polymorphism/mixins; zero runtime cost; base derives on `Base<Derived>`.
- "CRTP vs virtual functions — trade-offs?" — Compile-time/inlinable/closed vs runtime/open/heterogeneous.
- "When is multiple inheritance acceptable?" — Combining interfaces; avoid stateful diamonds.

**Real industry usage:**

- **Slicing bugs** are common real incidents (a `vector<Base>` silently dropping derived state); reviewers watch for value storage of polymorphic types.
- **Interface MI** is ubiquitous (a class implementing several abstract interfaces), the C++ analog of Java's multiple `implements`.
- **Virtual inheritance** appears in complex frameworks (e.g., iostreams' `basic_iostream` inherits `basic_istream` and `basic_ostream`, both virtually from `basic_ios`).
- **CRTP** powers high-performance libraries (Eigen expression templates, `enable_shared_from_this`, static interface/policy design, and comparison/serialization mixins).
- **Data-oriented / HFT code** favors CRTP or `variant` over virtual on hot paths.

---

## 16. FAQs

**Q: What is object slicing?**
A: Copying a derived object into a base **value** copies only the base subobject (and sets a base vptr), losing derived data and polymorphic behavior. Happens with `Base b = derived;`, by-value parameters, and `vector<Base>`.

**Q: How do I prevent slicing?**
A: Use `const Base&`/`Base*`/`std::unique_ptr<Base>`; store polymorphic objects via pointers; make the base non-copyable or abstract.

**Q: What is the diamond problem?**
A: When a class inherits from two classes that share a common base, the base is **duplicated**, causing ambiguous access and inconsistent state.

**Q: How does `virtual` inheritance fix the diamond?**
A: It makes the shared base a **single** subobject regardless of paths. The most-derived class constructs the virtual base once. Cost: larger objects and an indirection to reach the base.

**Q: Why do pointers to the same object differ under multiple inheritance?**
A: Base subobjects are laid out sequentially; a pointer to a non-first base points *into* the object at that base's offset, so its numeric address differs from the derived pointer.

**Q: What is CRTP?**
A: A pattern where a class derives from a template base instantiated with itself (`class D : Base<D>`), letting the base call the derived's methods at **compile time** — static polymorphism with no vtable.

**Q: CRTP vs virtual functions?**
A: CRTP is compile-time, zero-cost, inlinable, but closed (no common base pointer, no heterogeneous container). Virtual is runtime, has vptr overhead, but supports open sets and heterogeneous containers.

**Q: When should I use multiple inheritance?**
A: Mainly to **implement multiple interfaces** (stateless abstract bases). Avoid MI with stateful bases; if unavoidable and they share an ancestor, use `virtual` inheritance.

**Q: Is CRTP still needed in C++20?**
A: Less for comparisons (use `<=>`) and constraints (use concepts), but still valuable for static polymorphism, mixins injecting behavior, and library idioms like `enable_shared_from_this`.

**Q: Who constructs the virtual base?**
A: The **most-derived** class, exactly once, before the non-virtual bases; intermediate classes' initializers for the virtual base are ignored.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. Object slicing happens when you:
   A) use a base pointer B) copy a derived into a base value C) use references D) call a virtual
2. To store polymorphic objects safely use:
   A) vector<Base> B) vector<unique_ptr<Base>> C) Base by value D) array<Base>
3. The diamond problem causes:
   A) faster code B) a duplicated shared base C) a linker error D) slicing
4. Virtual inheritance ensures:
   A) faster dispatch B) a single shared base subobject C) no vtable D) deep copy
5. The virtual base is constructed by:
   A) the first base B) each intermediate C) the most-derived class D) nobody
6. Under non-virtual MI, the second base subobject is at offset:
   A) 0 B) sizeof(first base) C) end D) random
7. CRTP means a class derives from:
   A) two bases B) a template base instantiated with itself C) a virtual base D) std::enable_if
8. CRTP dispatch happens at:
   A) runtime B) compile time C) link time D) load time
9. CRTP can NOT easily provide:
   A) inlining B) a heterogeneous container via a common base pointer C) mixins D) static polymorphism
10. Passing a `Derived` to `void f(Base b)`:
    A) is fine B) slices C) moves D) is a compile error
11. Ambiguous member access in MI is:
    A) silently resolved B) a compile error (must qualify) C) UB D) a warning
12. `reinterpret_cast` between MI base types:
    A) adjusts the pointer B) skips adjustment (bug) C) is safe D) throws
13. Which library type is CRTP?
    A) std::vector B) std::enable_shared_from_this C) std::variant D) std::function
14. Virtual inheritance adds:
    A) nothing B) a vbase offset/indirection C) a deep copy D) a destructor
15. CRTP base calling a derived method in its constructor is:
    A) fine B) a hazard (derived not constructed) C) faster D) required
16. Which prevents slicing at compile time?
    A) making the base copyable B) deleting the base copy ctor / abstract base C) more members D) friend
17. iostreams use virtual inheritance because:
    A) speed B) basic_iostream shares one basic_ios via istream+ostream C) RTTI D) slicing
18. CRTP vs virtual: CRTP is preferable for:
    A) plugins B) hot paths with a known type set C) open extension D) heterogeneous containers
19. In `struct C:A,B`, construction order is:
    A) B then A B) A then B (declaration order) C) alphabetical D) derived first
20. `void*` addresses of `A*` and `B*` to the same MI object are:
    A) always equal B) may differ (adjusted) C) always different D) undefined

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
struct B{ virtual const char* w()const{return "B";} virtual ~B()=default; };
struct D:B{ const char* w()const override{return "D";} };
int main(){ D d; B b=d; std::cout<<b.w(); }
```
2.
```cpp
#include <iostream>
struct B{ virtual const char* w()const{return "B";} virtual ~B()=default; };
struct D:B{ const char* w()const override{return "D";} };
int main(){ D d; B& r=d; std::cout<<r.w(); }
```
3.
```cpp
#include <iostream>
#include <string>
struct P{ std::string n="?"; };
struct E:virtual P{}; struct S:virtual P{};
struct T:E,S{ T(){ n="X"; } };
int main(){ T t; std::cout<<t.n; }
```
4.
```cpp
#include <iostream>
struct A{int a=1;}; struct B{int b=2;}; struct C:A,B{int c=3;};
int main(){ C o; A* pa=&o; B* pb=&o; std::cout<<(static_cast<void*>(pa)==static_cast<void*>(pb)); }
```
5.
```cpp
#include <iostream>
template<class D> struct Base{ int twice(){ return static_cast<D*>(this)->val()*2; } };
struct X:Base<X>{ int val(){return 5;} };
int main(){ X x; std::cout<<x.twice(); }
```
6.
```cpp
#include <iostream>
struct A{ void f(){std::cout<<"A";} }; struct B{ void f(){std::cout<<"B";} };
struct C:A,B{ void g(){ A::f(); B::f(); } };
int main(){ C c; c.g(); }
```
7.
```cpp
#include <iostream>
#include <vector>
struct B{ virtual int v()const{return 1;} virtual ~B()=default; };
struct D:B{ int v()const override{return 2;} };
int main(){ std::vector<B> vec; vec.push_back(D{}); std::cout<<vec[0].v(); }
```
8.
```cpp
#include <iostream>
template<class D> struct Cmp{ friend bool operator!=(const D&a,const D&b){return !(a==b);} };
struct N:Cmp<N>{ int x; friend bool operator==(const N&a,const N&b){return a.x==b.x;} };
int main(){ N a{1},b{2}; std::cout<<(a!=b); }
```
9.
```cpp
#include <iostream>
#include <string>
struct P{ std::string n="?"; };
struct E:P{}; struct S:P{};
struct T:E,S{};
int main(){ T t; t.E::n="a"; t.S::n="b"; std::cout<<t.E::n<<t.S::n; }
```
10.
```cpp
#include <iostream>
struct A{ A(){std::cout<<"A";} }; struct B{ B(){std::cout<<"B";} };
struct C:B,A{ C(){std::cout<<"C";} };   // base list: B, A
int main(){ C c; }
```

### 17.3 Debugging (10)

1. `std::vector<Base> v; v.push_back(derived);` loses behavior. Fix.
2. A non-virtual diamond makes `t.name` ambiguous. Fix (two options).
3. `reinterpret_cast<B*>(cPtr)` (MI) gives a wrong `b`. Why, and fix?
4. `class X : Base<Y> {};` (CRTP typo) compiles but crashes/UB. Fix.
5. A CRTP base calls `static_cast<D*>(this)->init()` in its constructor and reads garbage. Explain and fix.
6. Virtual base `Person` is default-constructed instead of with a name; the intermediate class's initializer was ignored. Explain.
7. Comparing `(void*)a==(void*)b` for `A*`/`B*` of one MI object returns false; a dev assumes a bug. Explain.
8. A polymorphic base is copyable and gets sliced across the codebase. How to prevent structurally?
9. CRTP-heavy header explodes compile times / binary size. Diagnose and mitigation.
10. `void process(Base b)` is called in a loop with derived objects; behavior is wrong and it's slow. Fix.

### 17.4 Coding (10)

1. Demonstrate slicing with a by-value function and fix it with a reference.
2. Build a `Document : IPrint, ISerialize` (two interfaces) and use it via each interface reference.
3. Implement the diamond with `virtual` inheritance and show a single shared base.
4. Show MI pointer adjustment by printing addresses of the same object as different base pointers.
5. Implement a CRTP `Shape<D>` with `Circle`/`Square` and a `describe()`.
6. Implement a CRTP `Ordered<D>` mixin giving `>,<=,>=,!=` from `<` and `==`.
7. Implement a CRTP instance counter that counts objects per concrete type.
8. Implement a CRTP `Cloneable<D>` mixin adding a `clone()` returning `unique_ptr<D>`.
9. Store polymorphic shapes in a `vector<unique_ptr<Base>>` (virtual) and, separately, show why CRTP can't do the same.
10. Reproduce and fix an ambiguous-name MI error with qualification.

### 17.5 Advanced Coding (5)

1. Implement a CRTP-based static `Visitor`/`Printable` where the base's `print()` forwards to the derived — compare generated assembly (no `call` via vtable).
2. Build a virtual-inheritance hierarchy modeling `basic_ios`/`istream`/`ostream`/`iostream` (simplified) and verify one shared base.
3. Implement a CRTP `expression template` for `Vec + Vec` that avoids temporaries (sketch of Eigen-style).
4. Show, with addresses and `dynamic_cast<void*>`, how to get a stable object identity under MI.
5. Combine CRTP with a policy base (private inheritance + EBO) to inject behavior at zero size cost.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain object slicing and where it silently happens in real code." *Expected: `vector<Base>`, by-value params; use pointers/refs.*
2. **(Bloomberg/HFT-style)** "We need polymorphism but can't afford vtable cost in a hot loop. Options?" *Expected: CRTP / variant; trade-offs (closed set).*
3. **(Microsoft-style)** "Explain the diamond problem and how the STL iostreams solve it." *Expected: virtual inheritance; single `basic_ios`.*
4. **(Amazon-style)** "When is multiple inheritance OK vs dangerous?" *Expected: interfaces OK; stateful diamonds dangerous.*
5. **(Apple/systems-style)** "Why do `A*` and `B*` to the same MI object have different addresses?" *Expected: base subobject offsets / pointer adjustment.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑C, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `B` — `B b=d;` slices.
2. `D` — reference keeps dynamic type.
3. `X` — single shared virtual base set to "X".
4. `0` — addresses differ under MI (false).
5. `10` — 5*2.
6. `AB` — qualified calls.
7. `1` — `vector<B>` slices the `D{}` → `B::v()` returns 1.
8. `1` — `a!=b` true (mixin uses `==`).
9. `ab` — non-virtual diamond: two independent `Person`s, so E::n="a", S::n="b".
10. `BAC` — bases constructed in declaration order (B, A), then C body.

**Debugging:**
1. Use `std::vector<std::unique_ptr<Base>>` and `push_back(std::make_unique<Derived>())`.
2. Make the intermediates inherit `virtual` from the shared base; or (option 2) qualify access (`t.Employee::name`) if two independent bases are actually intended.
3. `reinterpret_cast` doesn't adjust for the base offset; use `static_cast`/`dynamic_cast` which apply the offset.
4. `class X : Base<X> {};` — the CRTP base must be instantiated with the deriving class itself.
5. During the base constructor the derived part isn't built; calling derived methods is UB. Defer to after construction (e.g., an `init()` called by the user, or a two-phase pattern).
6. With virtual inheritance, only the **most-derived** class initializes the virtual base; intermediate mem-initializers for it are ignored. Initialize it in the most-derived class.
7. Not a bug: under MI, a non-first base pointer points into the object at an offset, so raw addresses differ. Use typed comparison or `dynamic_cast<void*>` for identity.
8. Make the base's copy ctor/assignment `protected` or `= delete` (polymorphic bases shouldn't be publicly copyable), or make the base abstract.
9. Each `Base<D>` instantiation is a separate type → template bloat. Mitigate by moving non-dependent code into a non-template base, limiting instantiations, or using virtual where the set is open.
10. Change to `void process(const Base& b)` — avoids slicing and the copy; dynamic dispatch works.

**Coding (sketches):**
1. See Example 1.
2. See Example 2.
3. See Example 3.
4. See Example 4.
5. See Example 5.
6. See Example 6.
7.
```cpp
template<class D> struct Counted{ static inline int count=0; Counted(){++count;} ~Counted(){--count;} };
struct Foo:Counted<Foo>{};   // Foo::count independent from Bar::count
```
8.
```cpp
template<class D> struct Cloneable{ std::unique_ptr<D> clone()const{ return std::make_unique<D>(static_cast<const D&>(*this)); } };
struct Node:Cloneable<Node>{ int v; };
```
9. Virtual: `vector<unique_ptr<Shape>>` works via base pointer. CRTP: `Shape<Circle>` and `Shape<Square>` are unrelated types — no common base pointer, so no single container.
10. See Example (qualify `A::f()`).

**Advanced (sketches):**
1. `-O2 -S` on Example 5 shows a direct/inlined call to `area_impl` (no vtable load).
2. `struct Ios{}; struct Istream:virtual Ios{}; struct Ostream:virtual Ios{}; struct Iostream:Istream,Ostream{};` — one shared `Ios`.
3. Expression template: `operator+` returns a lightweight `Sum<A,B>` node with `operator[]`; evaluation happens on assignment, avoiding temporaries.
4. Print `(void*)dynamic_cast<void*>(basePtr)` — yields the most-derived object address consistently across base pointers.
5. `template<class D, class Policy> struct Widget : private Policy { void act(){ Policy::behavior(); } };` with a stateless `Policy` (EBO → 0 bytes).

---

## 18. Memory Tricks

- **"Slicing = ship the deluxe phone in a standard box."** Copy to a base value loses the extras. Use refs/pointers.
- **"Diamond doubles unless you go `virtual`."** Virtual inheritance = one shared base.
- **"Most-derived builds the virtual base."**
- **"Second base = second address."** Non-first MI base pointers are offset-adjusted.
- **"CRTP: the base looks in the mirror (`Base<Derived>`)."** Compile-time, no vtable.
- **"CRTP = closed & fast; virtual = open & flexible."**
- **"reinterpret across bases forgets the offset."** Use `static_cast`/`dynamic_cast`.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** **Object slicing** is a copy bug: assigning/passing/storing a derived object **by value** as a base keeps only the base subobject and loses the derived data and polymorphism — always use references, pointers, or `unique_ptr`. **Multiple inheritance** lets a class have several bases; its safest use is combining **interfaces**. When two bases share a common ancestor, the **diamond problem** duplicates that ancestor, causing ambiguity and inconsistent state; **`virtual` inheritance** fixes it by keeping a **single shared** base (constructed by the most-derived class, at some runtime cost). Under non-virtual MI, base subobjects are concatenated so **non-first base pointers are offset-adjusted** — `static_cast`/`dynamic_cast` handle this, `reinterpret_cast` does not. **CRTP** (`class D : Base<D>`) provides **static polymorphism**: the base statically downcasts `this` to call derived methods, giving zero-overhead, inlinable dispatch and powerful **mixins** — but it's a **closed** set (no common base pointer / heterogeneous container). Choose **CRTP** for hot, known-type-set code and mixins; choose **virtual** for open, heterogeneous polymorphism.

**Pointer-based recap:**
- → **Slicing**: copy derived→base value drops derived parts; avoid via `const Base&`/`Base*`/`unique_ptr`.
- → **MI**: multiple bases; safest for combining **interfaces**; ambiguous names must be **qualified**.
- → **Diamond**: shared ancestor duplicated → ambiguity; fix with **`virtual` inheritance** (single shared base).
- → **Virtual base** is constructed **once by the most-derived** class; adds size + indirection.
- → **MI layout**: bases concatenated; non-first base pointer is **offset-adjusted** (`reinterpret_cast` breaks this).
- → **CRTP**: `class D : Base<D>`; base does `static_cast<D*>(this)` → **compile-time** dispatch, inlinable, no vtable.
- → **CRTP trade-off**: closed set, potential code bloat, **no** common base pointer/heterogeneous container.
- → **CRTP uses**: static polymorphism, mixins (comparison, counting, `clone`), `enable_shared_from_this`.
- → **CRTP vs virtual**: static/zero-cost/closed vs runtime/vptr/open.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────── CRTP / MI / DIAMOND / SLICING CHEAT SHEET ────────────┐
│ SLICING: Base b = derived;  void f(Base);  vector<Base>            │
│   → keeps only base part, loses derived + polymorphism             │
│   FIX: const Base& / Base* / unique_ptr<Base> / vector<unique_ptr> │
│                                                                    │
│ MULTIPLE INHERITANCE: class D : public A, public B                 │
│   • best for combining INTERFACES (stateless abstract bases)       │
│   • ambiguous names → qualify (A::x) or using                      │
│   • layout: [A | B | D]; non-first base ptr is OFFSET-ADJUSTED     │
│   • reinterpret_cast across bases = BUG (no adjust); use static/dyn │
│                                                                    │
│ DIAMOND:  A→B, A→C, then D:B,C  → TWO A's (ambiguous)              │
│   FIX: struct B : virtual A; struct C : virtual A;                 │
│        → ONE shared A; most-derived D constructs A once            │
│        (cost: bigger objects + indirection to reach A)             │
│                                                                    │
│ CRTP:  template<class D> struct Base{ ... static_cast<D*>(this) };  │
│        struct Widget : Base<Widget> { ... };                       │
│   • STATIC polymorphism: compile-time, inlinable, NO vtable        │
│   • uses: mixins (Ordered, Counted, Cloneable), enable_shared_from_this │
│   • trade-off: CLOSED set, no common base ptr, template bloat      │
│                                                                    │
│ CRTP vs virtual: static/zero-cost/closed  vs  runtime/vptr/open    │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file    │
└──────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *slicing* → by-value base copy drops derived part; use refs/pointers.
- *diamond fix* → `virtual` inheritance → one shared base (built by most-derived).
- *MI pointers* → non-first base pointer is offset-adjusted.
- *CRTP* → `Base<Derived>`; compile-time polymorphism, no vtable.
- *CRTP vs virtual* → closed/fast vs open/heterogeneous.

---

*End of Chapter 12. Next: [Chapter 13 — SOLID Principles](ch13-solid.md).*
