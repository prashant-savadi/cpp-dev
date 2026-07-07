# Chapter 07 — Inheritance, Composition, Aggregation & Dependency

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S2 Object-Oriented Programming | **Week:** 2 | **Prerequisites:** [Ch 06 — Classes, Objects & Encapsulation](ch06-classes-objects.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The four relationships (IS-A, HAS-A, USES-A)
   - 4.2 Inheritance mechanics
   - 4.3 `public` / `protected` / `private` inheritance
   - 4.4 Construction & destruction order under inheritance
   - 4.5 Name hiding & `using`
   - 4.6 Composition
   - 4.7 Aggregation
   - 4.8 Dependency
   - 4.9 Inheritance vs composition (the big decision)
   - 4.10 `final`, inheriting constructors, `protected`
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

- Distinguish the four object relationships: **inheritance (IS-A)**, **composition (HAS-A, owned)**, **aggregation (HAS-A, not owned)**, and **dependency (USES-A)**.
- Write class hierarchies with `public` inheritance and explain what derived classes inherit.
- Explain the difference between `public`, `protected`, and `private` inheritance and when each is (rarely) appropriate.
- State the exact **construction and destruction order** across base and member subobjects.
- Diagnose and fix **name hiding** using `using`.
- Decide between **inheritance and composition** using "IS-A vs HAS-A" and the Liskov test.
- Understand object memory layout of a derived object (base subobject + members).
- Use `final`, inheriting constructors (`using Base::Base;`), and `protected` correctly.

---

## 2. Prerequisites

- [Chapter 06 — Classes, Objects & Encapsulation](ch06-classes-objects.md): constructors, destructors, initializer lists, access specifiers, `this`.
- Comfort with object lifetime (stack vs heap) from Ch 06 §4.8.
- Runtime polymorphism (`virtual`) is introduced *lightly* here and covered fully in [Ch 08](ch08-polymorphism-vtables.md); this chapter focuses on the *relationships and mechanics*, not vtables.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Real systems are built from parts that **relate** to each other. A `Car` **has** an `Engine`. A `Manager` **is a** kind of `Employee`. A `Logger` **uses** a `Clock`. If you model every relationship the same way, you get rigid, tangled designs. C++ gives you distinct tools for distinct relationships, and choosing the right one is the essence of good object-oriented design.

### Analogy: building with LEGO

- **Inheritance (IS-A):** a "spaceship brick set" is a *specialized* version of a "vehicle brick set" — it *is a* vehicle with extra parts. You reuse the base design and extend it.
- **Composition (HAS-A, owned):** a car model you build *contains* wheels and an engine that are **part of** it. If you smash the car, those specific wheels are gone with it — their lifetime is tied to the car.
- **Aggregation (HAS-A, not owned):** a parking lot *contains* cars, but the cars exist independently — remove the lot and the cars still exist. The lot references cars it does not own.
- **Dependency (USES-A):** a mechanic *uses* a wrench to fix a car. The mechanic doesn't own the wrench permanently; it's just needed for one operation (a parameter).

### Key insight

> Ask **"IS-A or HAS-A?"** IS-A → inheritance. HAS-A → composition or aggregation (owned vs not). Merely USES-A → dependency (a parameter or transient reference). Most beginners overuse inheritance; **prefer composition** unless a true IS-A + substitutability relationship exists.

---

## 4. Complete Explanation (Theory)

### 4.1 The four relationships (IS-A, HAS-A, USES-A)

| Relationship | Meaning | UML term | Lifetime coupling | C++ realization |
|--------------|---------|----------|-------------------|-----------------|
| **Inheritance** | IS-A / is-a-kind-of | Generalization | derived contains base subobject | `class D : public B` |
| **Composition** | HAS-A, **owns** the part | Composition (filled diamond) | part dies with whole | member by value / `unique_ptr` member |
| **Aggregation** | HAS-A, **references**, doesn't own | Aggregation (hollow diamond) | independent lifetimes | pointer/reference member (non-owning) |
| **Dependency** | USES-A (transiently) | Dependency (dashed arrow) | none | function parameter / local use |

The distinctions matter because they decide **who deletes what**, **how tightly coupled** the classes are, and **how the design evolves**.

### 4.2 Inheritance mechanics

**Inheritance** creates a new class (the **derived** class) from an existing one (the **base** class). The derived class:

- **Contains a base subobject** — every derived object physically includes a complete base object inside it.
- **Inherits** all data members and member functions of the base (subject to access rules).
- Can **add** new members and **override** virtual functions (see [Ch 08](ch08-polymorphism-vtables.md)).

```cpp
class Employee {
    std::string name_;
protected:
    double base_;
public:
    Employee(std::string n, double b) : name_(std::move(n)), base_(b) {}
    const std::string& name() const { return name_; }
    double salary() const { return base_; }
};

class Manager : public Employee {   // Manager IS-A Employee
    double bonus_;
public:
    Manager(std::string n, double b, double bonus)
        : Employee(std::move(n), b), bonus_(bonus) {}   // must init base first
    double salary() const { return base_ + bonus_; }    // uses protected base_
};
```

A `Manager` **is an** `Employee`: it has a `name_` and `base_` (via the base subobject) plus its own `bonus_`. A `Manager*` can be used where an `Employee*` is expected (that's **substitutability**, the point of `public` inheritance).

**What is NOT inherited:** constructors (but can be inherited explicitly via `using`), destructor, copy/move assignment operators, and `friend`ships. The derived class gets its own special members that call the base's.

### 4.3 `public` / `protected` / `private` inheritance

The inheritance access specifier controls how the base's members appear *in the derived class and to outside code*:

| Base member is... | `public` inheritance | `protected` inheritance | `private` inheritance |
|-------------------|----------------------|-------------------------|-----------------------|
| `public` | stays `public` | becomes `protected` | becomes `private` |
| `protected` | stays `protected` | stays `protected` | becomes `private` |
| `private` | inaccessible | inaccessible | inaccessible |

- **`public` inheritance = IS-A.** The derived type *is* a base type; substitutable. **This is what you want 99% of the time.**
- **`private` inheritance = "implemented-in-terms-of"** (a form of composition). The base's interface is *not* exposed; the derived class merely reuses the base's implementation. Usually **composition is clearer** — prefer a member over private inheritance unless you need to override a virtual or access `protected` members.
- **`protected` inheritance** is rare; the base interface is available to further-derived classes but not to outsiders.

A base's **`private` members are never accessible** in the derived class regardless of inheritance mode — encapsulation still holds. Use `protected` in the base to grant derived-class access.

### 4.4 Construction & destruction order under inheritance

This is a **guaranteed order** and a frequent interview question:

**Construction (outermost effect built last):**
1. **Base class constructor(s)** run first (in order of declaration for multiple bases).
2. **Non-static data members** of the derived class, in **declaration order**.
3. The **derived constructor body**.

**Destruction is the exact reverse:**
1. Derived destructor body.
2. Derived members destroyed (reverse declaration order).
3. Base destructor(s).

The reason: the derived constructor body may use base members and its own members, so they must already be built. Destruction unwinds symmetrically.

> **Critical rule (previewed, detailed in [Ch 08](ch08-polymorphism-vtables.md)):** if you might `delete` a derived object through a **base pointer**, the base's destructor **must be `virtual`** — otherwise only the base destructor runs → resource leak / UB.

### 4.5 Name hiding & `using`

If a derived class declares a function (or any name) that matches a base function's **name**, it **hides all base overloads of that name**, even those with different signatures. This surprises many people.

```cpp
struct Base {
    void f(int)    { }
    void f(double) { }
};
struct Derived : Base {
    void f(const char*) { }   // hides BOTH Base::f(int) and Base::f(double)
};
// Derived d; d.f(3);   // ERROR: Base::f(int) is hidden, no matching f
```

Fix with a **`using` declaration** to bring the base overloads into scope:

```cpp
struct Derived : Base {
    using Base::f;            // re-expose Base::f(int) and Base::f(double)
    void f(const char*) { }
};
// now d.f(3), d.f(2.5), d.f("x") all work
```

Name hiding is about **names**, not signatures, and it is *independent* of `virtual`/overriding.

### 4.6 Composition

**Composition** = a class **owns** another object as a member; the part's lifetime is tied to the whole. Modeled as a **by-value member** or an **owning smart pointer** (`std::unique_ptr`).

```cpp
class Engine {
public:
    void start() { /* ... */ }
};
class Car {
    Engine engine_;      // Car OWNS this Engine (composition)
public:
    void ignite() { engine_.start(); }
};
// When a Car is destroyed, its Engine is destroyed automatically.
```

Composition gives you reuse **without** the tight coupling of inheritance: `Car` uses `Engine`'s public interface only, can hold several engines, and can swap the engine type behind an interface. This is why the guideline is "**favor composition over inheritance**."

### 4.7 Aggregation

**Aggregation** = HAS-A where the whole **references** parts it does **not own**; lifetimes are independent. Modeled as a **non-owning pointer or reference** member.

```cpp
class Course {
    std::string title_;
public:
    explicit Course(std::string t) : title_(std::move(t)) {}
    const std::string& title() const { return title_; }
};
class Student {
    std::vector<Course*> enrolled_;   // references courses; does NOT own them
public:
    void enroll(Course& c) { enrolled_.push_back(&c); }
    std::size_t count() const { return enrolled_.size(); }
};
// Courses outlive or outnumber students; deleting a Student must NOT delete Courses.
```

The key difference from composition is **ownership/lifetime**: aggregation's pointers are non-owning (never `delete`d by the aggregate). Prefer `T*` or `std::weak_ptr`/reference to signal "I observe, I don't own."

### 4.8 Dependency

**Dependency** = the weakest relationship: one class **uses** another *transiently*, typically as a **function parameter**, local variable, or return type — no member holds it.

```cpp
class Report;                 // forward declaration is enough
class Printer {
public:
    void print(const Report& r);   // Printer DEPENDS ON Report (uses-a)
};
```

`Printer` doesn't *have* a `Report`; it just *uses* one when `print` is called. Dependencies are cheap to change and often only require a forward declaration (fast compiles, see [Ch 01](../week-01-foundations/ch01-compilation-model.md)).

### 4.9 Inheritance vs composition (the big decision)

Use **inheritance** only when **all** of these hold:
1. **IS-A** is truthful ("a `Manager` is an `Employee`").
2. **Liskov Substitution** holds: anywhere a `Base` is expected, a `Derived` works correctly without surprising the caller (see [Ch 13 SOLID](ch13-solid.md)).
3. You want **polymorphism** (call derived behavior through a base pointer/reference).

Otherwise use **composition** (owned) or **aggregation** (referenced). Classic anti-pattern: `class Stack : public std::vector<T>` — a stack is *not* a vector (you shouldn't be able to `insert` in the middle). Prefer `class Stack { std::vector<T> data_; };` (composition).

Rule of thumb: **"Inherit to be substituted; compose to reuse."**

### 4.10 `final`, inheriting constructors, `protected`

- **`final`** prevents further inheritance (on a class) or further overriding (on a virtual function):

```cpp
class Widget final { };            // no class may derive from Widget
struct B { virtual void f(); };
struct D : B { void f() final; };  // no class may override D::f
```

- **Inheriting constructors**: `using Base::Base;` makes the base's constructors usable to build the derived object (when the derived adds no new members that need init):

```cpp
struct Base { Base(int); Base(const char*); };
struct Derived : Base {
    using Base::Base;    // Derived(int) and Derived(const char*) now available
};
```

- **`protected`** grants derived classes access to base members while keeping them hidden from outside code — use sparingly; overusing `protected` data leaks the base's representation to all subclasses.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The four relationships (UML-ish)

```text
 INHERITANCE (IS-A)        COMPOSITION (owns)        AGGREGATION (refs)      DEPENDENCY (uses)
   Employee                     Car                     ParkingLot              Printer
      △                          ◆                          ◇                     ┆
      │ (solid, hollow           │ (filled diamond)         │ (hollow diamond)    ┆ (dashed)
      │  triangle)               │                          │                     ▼
   Manager                    Engine                      Car (independent)     Report (param)

   "Manager is an        "Car has-a Engine,        "Lot has cars it does    "Printer uses a
    Employee"             owns its lifetime"         NOT own"                 Report transiently"
```

### 5.2 Derived object memory layout

```text
   class Base    { int a; int b; };            // 8 bytes
   class Derived : public Base { int c; };     // Base subobject + c

   Derived d;
   ┌───────────────────────────┐  ◄── &d  (also usable as Base*)
   │  Base subobject            │
   │    a  (4)                  │
   │    b  (4)                  │
   ├───────────────────────────┤
   │  Derived part             │
   │    c  (4)                  │
   └───────────────────────────┘
   sizeof(Derived) = 12 (no padding here)
   A Base* can point at the Base subobject at the START of d → upcast is "free".
```

### 5.3 Construction / destruction order

```text
   Derived d;   builds:
     1) Base()          ← base subobject first
     2) members of Derived (declaration order)
     3) Derived() body

   ~Derived():  tears down in REVERSE:
     1) ~Derived() body
     2) members of Derived (reverse declaration order)
     3) ~Base()
```

### 5.4 Composition vs Aggregation lifetime

```text
 COMPOSITION (owned)                   AGGREGATION (not owned)
  Car ─────owns────► Engine             Student ──refs──► Course
   destroy Car  ⇒  Engine destroyed      destroy Student ⇒ Course survives
   (Engine member by value / unique_ptr) (Course* non-owning pointer)
```

---

## 6. Syntax Reference

```cpp
// --- inheritance modes ---
class D1 : public    Base { };   // IS-A (substitutable)     ← default use
class D2 : protected Base { };    // implemented-in-terms-of, visible to further derived
class D3 : private   Base { };    // implemented-in-terms-of, hidden (like composition)
struct S : Base { };              // struct default inheritance is public

// --- calling base ctor in derived ctor ---
class Derived : public Base {
    int extra_;
public:
    Derived(int b, int e) : Base(b), extra_(e) {}  // base first, then members
};

// --- inheriting constructors ---
struct Derived2 : Base { using Base::Base; };

// --- un-hiding overloaded base names ---
struct Der : Base { using Base::f; void f(const char*); };

// --- final ---
class NoDerive final { };
struct D : B { void g() final; };   // g cannot be overridden further

// --- composition (owned) ---
class Car { Engine engine_; /* by value → owned */ };
class Car2 { std::unique_ptr<Engine> engine_; /* owned via smart ptr */ };

// --- aggregation (not owned) ---
class Lot { std::vector<Car*> cars_; /* non-owning */ };

// --- dependency (uses-a) ---
class Printer { public: void print(const Report& r); };  // param only
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — `public` inheritance + construction/destruction order

```cpp
// order.cpp
#include <iostream>
#include <string>

struct Part {
    std::string tag;
    explicit Part(std::string t) : tag(std::move(t)) { std::cout << "  ctor member " << tag << '\n'; }
    ~Part() { std::cout << "  dtor member " << tag << '\n'; }
};

struct Base {
    Base()  { std::cout << "ctor Base\n"; }
    ~Base() { std::cout << "dtor Base\n"; }
};

struct Derived : Base {
    Part p1{"p1"};
    Part p2{"p2"};
    Derived()  { std::cout << "ctor Derived body\n"; }
    ~Derived() { std::cout << "dtor Derived body\n"; }
};

int main() {
    std::cout << "== create ==\n";
    Derived d;
    std::cout << "== destroy ==\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic order.cpp -o order && ./order
```

Expected output:

```text
== create ==
ctor Base
  ctor member p1
  ctor member p2
ctor Derived body
== destroy ==
dtor Derived body
  dtor member p2
  dtor member p1
dtor Base
```

### Example 2 — IS-A substitutability with `protected`

```cpp
// employee.cpp
#include <iostream>
#include <string>

class Employee {
    std::string name_;
protected:
    double base_;
public:
    Employee(std::string n, double b) : name_(std::move(n)), base_(b) {}
    const std::string& name() const { return name_; }
    double salary() const { return base_; }
};

class Manager : public Employee {
    double bonus_;
public:
    Manager(std::string n, double b, double bonus)
        : Employee(std::move(n), b), bonus_(bonus) {}
    double salary() const { return base_ + bonus_; }   // access protected base_
};

void printPay(const Employee& e) {                     // works for any Employee...
    std::cout << e.name() << ": " << e.salary() << '\n';
}

int main() {
    Employee e("Ada", 100);
    Manager  m("Grace", 150, 50);
    printPay(e);        // 100
    printPay(m);        // NOTE: prints 150 (Employee::salary — not virtual!) 
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic employee.cpp -o employee && ./employee
```

Expected output:

```text
Ada: 100
Grace: 150
```

**Teaching point:** `printPay` calls `Employee::salary()` because `salary` is **not** `virtual`. To get `Manager`'s `salary` through a base reference you need runtime polymorphism ([Ch 08](ch08-polymorphism-vtables.md)). This example deliberately shows the *non-virtual* behavior so the difference is unmistakable.

### Example 3 — Composition (owned)

```cpp
// composition.cpp
#include <iostream>

class Engine {
    int hp_;
public:
    explicit Engine(int hp) : hp_(hp) { std::cout << "Engine(" << hp_ << ") built\n"; }
    ~Engine() { std::cout << "Engine destroyed\n"; }
    void start() const { std::cout << "vroom " << hp_ << "hp\n"; }
};

class Car {
    Engine engine_;                 // OWNED: part of the Car
public:
    explicit Car(int hp) : engine_(hp) {}
    void drive() const { engine_.start(); }
};

int main() {
    {
        Car c(200);
        c.drive();
    }                               // Car destroyed → Engine destroyed automatically
    std::cout << "after scope\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic composition.cpp -o composition && ./composition
```

Expected output:

```text
Engine(200) built
vroom 200hp
Engine destroyed
after scope
```

### Example 4 — Aggregation (not owned)

```cpp
// aggregation.cpp
#include <iostream>
#include <string>
#include <vector>

class Course {
    std::string title_;
public:
    explicit Course(std::string t) : title_(std::move(t)) {}
    const std::string& title() const { return title_; }
};

class Student {
    std::string name_;
    std::vector<Course*> enrolled_;   // NON-owning references
public:
    explicit Student(std::string n) : name_(std::move(n)) {}
    void enroll(Course& c) { enrolled_.push_back(&c); }
    void list() const {
        std::cout << name_ << " takes:";
        for (const Course* c : enrolled_) std::cout << ' ' << c->title();
        std::cout << '\n';
    }
};

int main() {
    Course cpp("C++"), ds("DataStructures");   // courses live independently
    Student s("Ada");
    s.enroll(cpp);
    s.enroll(ds);
    s.list();
}   // Student destroyed; courses NOT deleted by Student (they own themselves)
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic aggregation.cpp -o aggregation && ./aggregation
```

Expected output:

```text
Ada takes: C++ DataStructures
```

### Example 5 — Name hiding and the `using` fix

```cpp
// hiding.cpp
#include <iostream>

struct Base {
    void f(int)    { std::cout << "f(int)\n"; }
    void f(double) { std::cout << "f(double)\n"; }
};

struct Derived : Base {
    using Base::f;                 // remove this line → d.f(3) fails to compile
    void f(const char* s) { std::cout << "f(" << s << ")\n"; }
};

int main() {
    Derived d;
    d.f(3);        // f(int)   — visible thanks to using
    d.f(2.5);      // f(double)
    d.f("hi");     // f(hi)
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic hiding.cpp -o hiding && ./hiding
```

Expected output:

```text
f(int)
f(double)
f(hi)
```

---

## 8. Step-by-Step Walkthrough

Trace **Example 1** (`Derived d;` then scope exit).

**Construction of `d`:**
1. `Derived`'s constructor is invoked. Before its body runs, the compiler ensures subobjects are built.
2. **Base subobject first:** `Base()` runs → prints `ctor Base`.
3. **Members in declaration order:** `p1` is declared before `p2`. `p1` is constructed with `"p1"` → prints `  ctor member p1`. Then `p2` → `  ctor member p2`.
4. **Derived body:** prints `ctor Derived body`. Now `d` is fully constructed.

**Destruction at end of `main` (scope exit):**
1. `~Derived()` body runs first → `dtor Derived body`.
2. Members destroyed in **reverse declaration order:** `p2` first → `  dtor member p2`, then `p1` → `  dtor member p1`.
3. **Base subobject last:** `~Base()` → `dtor Base`.

This symmetric order is guaranteed by the standard: a derived object is "a base with extra stuff," so the base must exist before the derived parts and outlive them during teardown only in the sense that it is destroyed *last*. Note how members always sit "between" base and derived-body in both directions.

**Why it matters:** if `Base` had a `virtual` destructor and you `delete`d a `Derived` via `Base*`, this same chain runs correctly. Without a virtual destructor, deleting via `Base*` runs **only** `~Base()` (skips steps for Derived members) → leak/UB. That is the bridge to [Ch 08](ch08-polymorphism-vtables.md).

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Preventing further inheritance | tricks (private ctor + friend) | `final` keyword |
| Preventing override | not directly expressible | `override` (checked) and `final` |
| Reusing base ctors | re-declare each forwarding ctor by hand | `using Base::Base;` (inheriting ctors) |
| Owned parts | raw pointer + manual `delete` in dtor | `std::unique_ptr<T>` member (auto cleanup) |
| Non-owning references | raw `T*` (ambiguous ownership) | still `T*`, but express intent (`observer_ptr`, `weak_ptr`) |
| Marking overrides | comment/convention | `override` catches signature mistakes at compile time |
| Interface classes | pure virtual + non-virtual dtor pitfalls | virtual dtor guidance codified; `= default` |

Modern owned-part via `unique_ptr` (composition that supports polymorphic parts):

```cpp
#include <memory>
struct Engine { virtual ~Engine() = default; virtual void start() = 0; };
struct V8 : Engine { void start() override {} };
class Car {
    std::unique_ptr<Engine> engine_;      // owns a polymorphic engine
public:
    explicit Car(std::unique_ptr<Engine> e) : engine_(std::move(e)) {}
};   // ~Car automatically deletes the engine
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Single inheritance | Yes (`: public B`) | No | Yes (`extends`) | **No class inheritance** | Yes |
| Multiple inheritance | **Yes** (see [Ch 12](ch12-crtp-multiple-inheritance.md)) | No | No (interfaces only) | No (traits instead) | Yes (MRO) |
| Interface mechanism | abstract class / pure virtual | function pointers by hand | `interface` | **traits** | ABCs / duck typing |
| Composition | member by value / smart ptr | struct with members | member reference (heap) | struct with fields | attributes |
| Favored reuse style | composition (guideline) | composition (only option) | composition + interfaces | **composition + traits** (no inheritance) | mixins/composition |
| Access under inheritance | public/protected/private inheritance | n/a | always "public-like" | n/a (no inheritance) | all public |
| Runtime polymorphism | `virtual` (opt-in) | manual vtables | default (all methods virtual) | trait objects `dyn` | default (dynamic) |

**Big picture:** C++ and Python allow multiple inheritance; Java restricts to single inheritance + interfaces. **Rust rejects implementation inheritance entirely**, pushing composition + traits — the modern consensus that inheritance is often overused. C has no inheritance; you emulate it with nested structs and function pointers.

---

## 11. Compiler Behavior & Memory Implications

- **Derived layout = base subobject first, then derived members.** With single, non-virtual inheritance, the base subobject sits at **offset 0**, so `Derived*` → `Base*` upcast is a *no-op* (same address). Downcast (`Base*`→`Derived*`) needs `static_cast`/`dynamic_cast` ([Ch 09](ch09-casting-rtti.md)).
- **Empty Base Optimization (EBO):** an empty base class contributes **0 bytes** to the derived object (unlike an empty *member*, which would take ≥1). This is why policy/tag base classes are cheaper than member equivalents.
- **`protected`/`private` inheritance changes accessibility, not layout.** The base subobject is still there.
- **Multiple inheritance** shifts base subobjects to non-zero offsets, making some upcasts a pointer *adjustment* (see [Ch 12](ch12-crtp-multiple-inheritance.md)).
- **No inheritance overhead without `virtual`.** Non-virtual inheritance adds no vtable pointer; `sizeof(Derived)` = `sizeof(Base subobject)` + derived members + padding.
- **Construction emits base ctor call then member ctors**; the compiler enforces the order regardless of how you write the initializer list.
- **Forward declaration suffices for dependencies** (parameters/return by reference/pointer), reducing header coupling and compile times.

---

## 12. Performance Considerations

- **Composition vs inheritance is usually a design, not a perf, choice** — both add the same data. But inheritance with `virtual` adds a vtable pointer per object and an indirect call ([Ch 08](ch08-polymorphism-vtables.md)); plain composition doesn't.
- **Prefer by-value members** for owned parts when the part is small and always present — better cache locality than heap-allocated `unique_ptr` (which adds an indirection + allocation).
- **Use `unique_ptr` members** when the part is polymorphic, optional, large, or must be swapped — the cost is one allocation and a pointer hop.
- **EBO** makes stateless policy bases free; prefer inheriting from an empty policy over holding it as a member if size matters.
- **Aggregation via raw pointers** is cheap (just a pointer) but you pay in correctness risk (dangling if the referenced object dies first) — measure lifetimes, not cycles.
- **Deep hierarchies hurt** compile times and I-cache; wide, shallow designs with composition tend to perform and build better.

---

## 13. Common Mistakes

- **Using inheritance for code reuse when IS-A is false** (e.g., `Stack : vector`). Fix: compose (`Stack { vector data_; }`).
- **Forgetting a `virtual` destructor** in a base meant for polymorphic deletion → deleting via `Base*` leaks derived parts. Fix: `virtual ~Base() = default;` (see [Ch 08](ch08-polymorphism-vtables.md)).
- **Assuming a base reference calls derived methods** for **non-virtual** functions — it calls the base version (Example 2). Fix: mark the method `virtual` if you want dynamic dispatch.
- **Name hiding surprises:** declaring one overload in the derived hides all base overloads of that name. Fix: `using Base::name;`.
- **Slicing:** assigning/copying a derived into a base *by value* drops the derived parts (see [Ch 12](ch12-crtp-multiple-inheritance.md)). Fix: use references/pointers for polymorphism.
- **Initializing the base in the body instead of the initializer list** — the base is already default-constructed by then; you can't re-init it. Fix: `Derived(...) : Base(args) { }`.
- **Overusing `protected` data** — it exposes the base's representation to every subclass, breaking encapsulation. Prefer `protected` functions or keep data `private`.
- **Aggregation that deletes what it doesn't own** → double free/dangling. Fix: non-owning pointers never `delete`.
- **Confusing composition and aggregation** in ownership → leaks or double frees. Decide who owns and encode it (`unique_ptr` = owns; raw/`weak_ptr` = observes).
- **Deep, fragile hierarchies** ("yo-yo problem"): navigating up/down many levels to understand behavior. Fix: prefer composition and shallow hierarchies.

---

## 14. Best Practices & Coding Standards

- **Favor composition over inheritance** (C.129, and the classic GoF advice). Inherit only for genuine IS-A + substitutability.
- **Use `public` inheritance for IS-A**; avoid `private`/`protected` inheritance unless you specifically need to override a virtual or access `protected` members (C.120, C.121).
- **Make base destructors `virtual`** (or `protected` non-virtual) if the class is meant to be a polymorphic base (C.35 — detailed in [Ch 08](ch08-polymorphism-vtables.md)).
- **Mark overrides `override`** and leaf types/methods `final` where appropriate (C.128).
- **Express ownership in types:** owned parts as value or `unique_ptr` (composition); observed parts as raw pointer/`weak_ptr`/reference (aggregation) (R.3, R.4).
- **Keep base-class data `private`; expose via `protected` functions** if subclasses need controlled access.
- **Use `using Base::name;`** to intentionally un-hide base overloads.
- **Prefer shallow hierarchies**; model behavior variation with composition/strategy where possible.
- **Forward-declare for dependencies** to minimize header coupling ([Ch 01](../week-01-foundations/ch01-compilation-model.md)).

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Difference between inheritance, composition, aggregation, and dependency?" — IS-A vs HAS-A(owned) vs HAS-A(not owned) vs USES-A, with lifetime coupling.
- "When would you use composition over inheritance?" — Almost always unless true IS-A + substitutability + polymorphism; cite the `Stack : vector` anti-pattern.
- "What's the construction/destruction order in a hierarchy?" — Base → members → derived body; reverse on destruction.
- "What is name hiding and how do you fix it?" — Derived name hides base overloads; `using`.
- "Public vs private inheritance?" — IS-A vs implemented-in-terms-of.
- "Why must a polymorphic base have a virtual destructor?" — Correct destruction through base pointers (leads into [Ch 08](ch08-polymorphism-vtables.md)).

**Real industry usage:**

- **Interface classes** (pure-virtual abstract bases) define plugin/driver boundaries; concrete classes IS-A the interface. Ubiquitous in engines, drivers, and service layers.
- **Composition** dominates modern designs (ECS in games, dependency injection in services) precisely to avoid rigid hierarchies.
- **Ownership discipline** (composition via `unique_ptr` vs aggregation via non-owning pointers) is a core review topic; getting it wrong causes leaks/UAF that show up in production incident reviews.
- **`final`** is used on hot leaf classes to enable devirtualization optimizations.

---

## 16. FAQs

**Q: When should I use inheritance vs composition?**
A: Inheritance only for a genuine IS-A relationship where a derived object can substitute for the base (Liskov) and you want polymorphism. Otherwise compose. Default to composition.

**Q: What exactly does a derived class inherit?**
A: Base data members and member functions (per access rules). It does **not** inherit constructors (unless `using Base::Base;`), the destructor, assignment operators, or friendships — it gets its own that call the base's.

**Q: Composition vs aggregation — what's the real difference?**
A: Ownership/lifetime. Composition owns the part (dies with the whole; by-value or `unique_ptr`). Aggregation references parts it doesn't own (independent lifetimes; non-owning pointer/reference).

**Q: What's the construction order?**
A: Base(s) first, then members in declaration order, then the derived constructor body. Destruction is the exact reverse.

**Q: Why did my base reference call the base's method, not the derived one?**
A: The method isn't `virtual`. Non-virtual calls are resolved by the static type. Add `virtual` for dynamic dispatch ([Ch 08](ch08-polymorphism-vtables.md)).

**Q: My derived overload of `f` hid all the base `f`s. Why?**
A: Name hiding — declaring any `f` in the derived scope hides all base `f` overloads. Add `using Base::f;`.

**Q: Is private inheritance ever useful?**
A: Rarely — it means "implemented in terms of." Usually a member (composition) is clearer. Use private inheritance mainly to override a base virtual or access `protected` members while not exposing the base interface.

**Q: Does inheritance cost performance?**
A: Non-virtual inheritance adds no runtime cost (just layout). `virtual` adds a vtable pointer and indirect calls. Composition adds the member's cost only.

**Q: What is the Empty Base Optimization?**
A: An empty base class occupies 0 bytes in the derived object (an empty member would take ≥1), letting stateless policy bases be free.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `class D : public B` expresses:
   A) HAS-A B) IS-A C) USES-A D) owns-a
2. Composition models:
   A) IS-A B) HAS-A (owned) C) HAS-A (not owned) D) USES-A
3. Aggregation is best represented by:
   A) by-value member B) `unique_ptr` member C) non-owning pointer/reference D) inheritance
4. Construction order in a hierarchy is:
   A) derived body, members, base B) base, members, derived body C) members, base, derived body D) base, derived body, members
5. Destruction order is:
   A) same as construction B) reverse of construction C) random D) base first
6. Which is NOT inherited?
   A) public member functions B) constructors (by default) C) protected data D) public data
7. Default inheritance for `struct S : B {}` is:
   A) private B) protected C) public D) none
8. Default inheritance for `class C : B {}` is:
   A) private B) protected C) public D) none
9. A derived function with the same name as a base function:
   A) always overrides B) hides base overloads of that name C) is an error D) is ignored
10. To un-hide base overloads use:
    A) `friend` B) `using Base::name;` C) `virtual` D) `final`
11. `final` on a class:
    A) prevents copying B) prevents further inheritance C) makes it abstract D) deletes ctors
12. `using Base::Base;` provides:
    A) inherited destructors B) inheriting constructors C) friendship D) virtual functions
13. Empty Base Optimization means an empty base contributes:
    A) 1 byte B) 0 bytes C) 4 bytes D) a vptr
14. In single non-virtual inheritance, the base subobject is at offset:
    A) end of object B) 0 C) after vptr always D) random
15. `private` inheritance means:
    A) IS-A B) implemented-in-terms-of C) friend access D) no access to base
16. A base reference calls the derived override only if the method is:
    A) `const` B) `static` C) `virtual` D) `inline`
17. `Stack : public std::vector<int>` is an anti-pattern because:
    A) vector is final B) a stack is not substitutable for a vector C) it's slow D) it won't compile
18. Deleting an aggregated (non-owned) object in the aggregate's destructor causes:
    A) nothing B) double free/dangling C) faster code D) a compile error
19. Which relationship typically needs only a forward declaration?
    A) inheritance B) composition (by value) C) dependency (parameter) D) aggregation (by value member)
20. `protected` members are accessible from:
    A) anywhere B) the class and its derived classes C) only the class D) only friends

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
struct B{ B(){std::cout<<"B";} ~B(){std::cout<<"b";} };
struct D:B{ D(){std::cout<<"D";} ~D(){std::cout<<"d";} };
int main(){ D x; }
```
2.
```cpp
#include <iostream>
struct M{ M(){std::cout<<"M";} ~M(){std::cout<<"m";} };
struct B{ B(){std::cout<<"B";} ~B(){std::cout<<"b";} };
struct D:B{ M m; D(){std::cout<<"D";} ~D(){std::cout<<"d";} };
int main(){ D x; }
```
3.
```cpp
#include <iostream>
struct B{ void f(){std::cout<<"Bf";} };
struct D:B{ void f(){std::cout<<"Df";} };
int main(){ D d; B& b=d; b.f(); }
```
4.
```cpp
#include <iostream>
struct B{ int x=1; };
struct D:B{ int y=2; };
int main(){ std::cout << sizeof(D); }
```
5.
```cpp
#include <iostream>
struct B{ void f(int){std::cout<<"i";} };
struct D:B{ using B::f; void f(double){std::cout<<"d";} };
int main(){ D d; d.f(1); d.f(1.0); }
```
6.
```cpp
#include <iostream>
struct Empty{};
struct D: Empty { int x; };
int main(){ std::cout << sizeof(D); }
```
7.
```cpp
#include <iostream>
struct B{ B(int v){std::cout<<v;} };
struct D:B{ using B::B; };
int main(){ D d(7); }
```
8.
```cpp
#include <iostream>
struct Engine{ Engine(){std::cout<<"E";} ~Engine(){std::cout<<"e";} };
struct Car{ Engine eng; Car(){std::cout<<"C";} ~Car(){std::cout<<"c";} };
int main(){ Car c; }
```
9.
```cpp
#include <iostream>
struct A{ A(){std::cout<<"A";} };
struct B{ B(){std::cout<<"B";} };
struct D: A, B { D(){std::cout<<"D";} };
int main(){ D d; }
```
10.
```cpp
#include <iostream>
struct B{ virtual ~B(){std::cout<<"b";} };
struct D:B{ ~D(){std::cout<<"d";} };
int main(){ B* p=new D; delete p; }
```

### 17.3 Debugging (10)

1. `class D:public B{ D(){ B(5); } };` — the base "isn't initialized with 5". Why, and fix?
2. Deleting a `Derived` via `Base*` leaks the derived part. What's missing?
3. `struct D:B{ void f(const char*); }; D d; d.f(3);` fails to compile. Fix?
4. `class Stack: public std::vector<int>{};` lets users `insert()` in the middle. Redesign.
5. A `Car` holds `Engine* e;` and does `delete e;` in `~Car`, but the same `Engine` is shared with another object → double free. Diagnose.
6. `Derived(int a,int b): a_(a), Base(b) {}` warns and the base is built before `a_` anyway. Explain the warning and correct style.
7. A base has `protected: int data;` and every one of 10 subclasses reads/writes it; a refactor of `data` breaks all 10. What principle was violated and the fix?
8. `struct D: private B{}; B* p = new D;` fails to compile. Why?
9. A `Logger` stores `Clock& c;` (aggregation) but the `Clock` is a temporary that dies immediately → dangling reference. Fix?
10. Forgetting `using B::B;`, `D d(7);` fails when `D` adds no ctor. Explain and give two fixes.

### 17.4 Coding (10)

1. Model `Shape` (base) and `Rectangle`/`Circle` (derived) with a non-virtual `area()`; show it doesn't dispatch via `Shape&` (bridge to Ch 08).
2. Model a `Car` composed of an `Engine` and four `Wheel`s (by value); print construction order.
3. Model a `University` aggregating `Student`s (non-owning); show students survive the university's destruction.
4. Reproduce and fix name hiding with `using`.
5. Use inheriting constructors (`using Base::Base;`) for a `Derived` that adds no data.
6. Convert a `Stack : vector` anti-pattern into composition with `push/pop/top`.
7. Demonstrate the Empty Base Optimization: show `sizeof` with an empty base vs an empty member.
8. Model dependency: a `ReportPrinter::print(const Report&)` using only a forward declaration in the header.
9. Build a polymorphic-part composition: `Car` owns a `std::unique_ptr<Engine>` where `Engine` is abstract with `V8`/`Electric` subclasses.
10. Implement `Manager : public Employee` with `protected` base salary; show construction order and salary computation.

### 17.5 Advanced Coding (5)

1. Implement a policy-based `Widget<LoggingPolicy>` using **private inheritance** from the policy (EBO), and show `sizeof` unaffected by a stateless policy.
2. Show the difference in object size and one indirection between composition-by-value and composition-by-`unique_ptr` for the same part.
3. Build a two-level hierarchy `A → B → C` and print the full construction/destruction chain, including a member in each level.
4. Demonstrate the slicing problem: store `Derived` in a `std::vector<Base>` and show data loss; then fix with `std::vector<std::unique_ptr<Base>>` (preview of [Ch 12](ch12-crtp-multiple-inheritance.md)).
5. Implement an ownership-correct `Scene` graph where nodes **own** children (`vector<unique_ptr<Node>>`) but hold a **non-owning** parent pointer; show no double free.

### 17.6 Scenario-Based & Company Questions

1. **(Amazon-style)** "Design an order system: `Order`, `LineItem`, `Customer`, `Product`. Which relationships (composition/aggregation/dependency) for each pair?" *Expected: Order composes LineItems; LineItem aggregates Product; Order aggregates Customer; services depend on repositories.*
2. **(Google-style)** "Why favor composition over inheritance? Give a concrete refactor." *Expected: flexibility, avoids fragile base class; `Stack : vector` → member vector.*
3. **(Meta-style)** "Explain the construction order and why the base must be built first." *Expected: derived body may use base state; base subobject first.*
4. **(Bloomberg-style)** "A base class exposes `protected` data used by 20 subclasses. What's the risk?" *Expected: representation leak, brittle refactors; prefer private data + protected accessors.*
5. **(Systems-style)** "Deleting through a base pointer leaked memory. Diagnose." *Expected: missing `virtual` destructor; leads to [Ch 08](ch08-polymorphism-vtables.md).*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑C, 4‑B, 5‑B, 6‑B, 7‑C, 8‑A, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑C, 17‑B, 18‑B, 19‑C, 20‑B.

**Output Prediction:**
1. `BDdb` — construct B then D; destruct D then B.
2. `BMDdmb` — B, then member M, then D body; destruct: D body, member m, base b.
3. `Bf` — `f` is non-virtual, so `B&` calls `B::f`.
4. `8` — two ints, no vptr.
5. `id` — `f(1)` → `B::f(int)` (un-hidden), `f(1.0)` → `D::f(double)`.
6. `4` — EBO: empty base adds 0; only `int x`.
7. `7` — inheriting ctor forwards `7` to `B(int)`.
8. `ECce`? Trace: Car ctor builds member `eng` first → `E`, then Car body → `C`. Destruct: Car body `c`, then member `e`. Output: `ECce`.
9. `ABD` — bases in declaration order A, B; then D body.
10. `db` — virtual destructor: `~D` then `~B`.

**Debugging:**
1. `B(5);` in the body creates a **temporary** `B`, it does not initialize the base subobject (already default-constructed). Fix: `D() : B(5) {}`.
2. The base class needs a `virtual ~B()`. Add `virtual ~B() = default;`.
3. `D::f(const char*)` hides `B::f`. Add `using B::f;` in `D`.
4. Use composition: `class Stack { std::vector<int> d_; public: void push(int x){d_.push_back(x);} void pop(){d_.pop_back();} int top()const{return d_.back();} };`.
5. Shared ownership modeled as raw pointer + `delete` in one owner → double free. Use `std::shared_ptr<Engine>` if truly shared, or make ownership single (`unique_ptr`) and others observe.
6. `-Wreorder`: initializers must be in declaration order; base is always initialized before members regardless. Write `Derived(int a,int b): Base(b), a_(a) {}`.
7. Violates encapsulation (exposing base representation via `protected` data). Fix: make `data` `private`, expose `protected` accessor functions so representation can change.
8. `private` inheritance means the IS-A relationship is not public; `D*`→`B*` conversion isn't accessible outside `D`. Use `public` inheritance for IS-A.
9. Store by value or ensure the `Clock` outlives the `Logger` (e.g., inject a long-lived `Clock&`, or hold a `shared_ptr`). Never bind a reference member to a temporary.
10. Without a user ctor and no inherited ctor, `D` has only the implicit default ctor; `D(7)` doesn't match. Fixes: add `using B::B;`, or write `D(int v):B(v){}`.

**Coding (sketches):**
1.
```cpp
struct Shape { double area() const { return 0; } };
struct Circle : Shape { double r; explicit Circle(double r):r(r){} double area() const { return 3.14159*r*r; } };
// Shape& s = c; s.area();  // calls Shape::area (non-virtual) → 0  (bridge to Ch08)
```
2.
```cpp
struct Engine{ Engine(){std::cout<<"E";} };
struct Wheel{ Wheel(){std::cout<<"W";} };
struct Car{ Engine e; Wheel w[4]; };   // prints E then WWWW
```
3. `University` holds `std::vector<Student*>` (non-owning); destroy the university, students (owned elsewhere) remain valid.
4. See Example 5.
5.
```cpp
struct B{ B(int){} B(const char*){} };
struct D:B{ using B::B; };   // D(7), D("x") both work
```
6. See Debugging #4.
7. `struct E{}; struct WithBase:E{int x;};` → `sizeof==4`; `struct WithMember{E e; int x;};` → `sizeof>=8` (member E takes ≥1 + padding).
8.
```cpp
// printer.h
class Report;                 // forward declaration only
class ReportPrinter { public: void print(const Report& r); };
```
9.
```cpp
#include <memory>
struct Engine{ virtual ~Engine()=default; virtual void go()=0; };
struct V8:Engine{ void go() override{} };
struct Electric:Engine{ void go() override{} };
class Car{ std::unique_ptr<Engine> e_; public: explicit Car(std::unique_ptr<Engine> e):e_(std::move(e)){} };
```
10. See Example 2 (add construction-order prints per Example 1).

**Advanced (sketches):**
1.
```cpp
struct LogPolicy {};   // stateless
template <class P>
class Widget : private P {   // EBO: P contributes 0 bytes
    int data_;
};
// sizeof(Widget<LogPolicy>) == sizeof(int)
```
2. By-value: part is inline (better locality, no allocation). By-`unique_ptr`: 1 pointer + heap allocation + one indirection to reach the part.
3. Print in ctors/dtors of A, B, C plus a member each; expect A-members-B-members-C order up, exact reverse down.
4. `std::vector<Base> v; v.push_back(Derived{...});` slices (only Base part stored). Fix: `std::vector<std::unique_ptr<Base>>`.
5.
```cpp
#include <memory>
#include <vector>
struct Node {
    Node* parent = nullptr;                 // non-owning
    std::vector<std::unique_ptr<Node>> kids;// owning
    void add(std::unique_ptr<Node> n){ n->parent=this; kids.push_back(std::move(n)); }
};   // destroying root frees all kids once; parent pointers never delete
```

---

## 18. Memory Tricks

- **"IS-A → inherit, HAS-A → hold, USES-A → pass."** The relationship names the tool.
- **"Compose to reuse, inherit to be substituted."**
- **"Base builds first, base dies last."** Construction: base→members→body; destruction reverses.
- **"Own = die together (composition); Reference = live apart (aggregation)."**
- **"One name hides the family."** A derived overload hides *all* base overloads of that name → `using` to bring them back.
- **"Stack is not a Vector."** The canonical prefer-composition anti-pattern.
- **"No virtual dtor, no delete via base."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Objects relate in four ways. **Inheritance** (`: public Base`) models **IS-A**: a derived object contains a base subobject, inherits its members, and (with `virtual`) can be substituted for the base. **Composition** models **HAS-A with ownership** (by-value or `unique_ptr` member): the part dies with the whole. **Aggregation** models **HAS-A without ownership** (non-owning pointer/reference): lifetimes are independent. **Dependency** models **USES-A**: a transient use, usually a parameter, often needing only a forward declaration. Construction runs **base → members (declaration order) → derived body**, and destruction reverses it. Beware **name hiding** (a derived name hides base overloads — fix with `using`) and remember that non-virtual functions don't dispatch through base references. The overarching guideline: **favor composition over inheritance**, reserving `public` inheritance for genuine IS-A + Liskov-substitutable relationships.

**Pointer-based recap:**
- → **Inheritance = IS-A**; `class D : public B` → D contains a B subobject (at offset 0 in single inheritance).
- → **Composition = HAS-A owned** (value / `unique_ptr`); part's lifetime tied to whole.
- → **Aggregation = HAS-A not owned** (non-owning `T*`/ref); independent lifetimes.
- → **Dependency = USES-A** (parameter/local); forward declaration often enough.
- → **Ctor order:** base(s) → members (declaration order) → derived body; **dtor** reverses.
- → **Inheritance access:** `public` = IS-A; `private`/`protected` = implemented-in-terms-of (rare).
- → **Name hiding:** derived name hides all base overloads → `using Base::name;`.
- → **Non-virtual calls** resolve by static type; add `virtual` for dynamic dispatch ([Ch 08](ch08-polymorphism-vtables.md)).
- → **Virtual destructor** required for polymorphic deletion via base pointer.
- → **Favor composition**; inherit only for true, substitutable IS-A.
- → **EBO:** empty base = 0 bytes; empty member ≥ 1 byte.

---

## 20. Revision Notes + Cheat Sheet

```text
┌─────────────── RELATIONSHIPS CHEAT SHEET ───────────────┐
│ IS-A   → inheritance     class D : public B             │
│ HAS-A owned  → composition   Engine e; / unique_ptr<E>  │
│ HAS-A not-owned → aggregation  E* e; / weak_ptr / E&    │
│ USES-A → dependency       void f(const Report&);        │
│                                                          │
│ CTOR ORDER:  Base(s) → members(decl order) → D body      │
│ DTOR ORDER:  D body → members(reverse) → Base(s)         │
│                                                          │
│ INHERITANCE MODE:                                        │
│   public   = IS-A (substitutable)     ← use this        │
│   private  = implemented-in-terms-of  (like member)     │
│   protected= rare                                        │
│   struct default = public; class default = private       │
│                                                          │
│ NAME HIDING: D's name hides ALL base overloads           │
│   fix: using Base::name;                                 │
│ INHERITING CTORS: using Base::Base;                      │
│ final: no further inheritance/override                   │
│                                                          │
│ LAYOUT: [ Base subobject | Derived members ]             │
│   single non-virtual → base at offset 0 (free upcast)   │
│   EBO: empty base = 0 bytes                              │
│                                                          │
│ RULE: FAVOR COMPOSITION OVER INHERITANCE                 │
│   inherit only for true IS-A + Liskov substitutability   │
│ Polymorphic base ⇒ virtual ~Base();  (see Ch08)          │
└──────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *4 relationships* → IS-A (inherit), HAS-A owned (compose), HAS-A not-owned (aggregate), USES-A (depend).
- *ctor order* → base → members → derived body; dtor reverses.
- *name hiding fix* → `using Base::name;`.
- *public vs private inheritance* → IS-A vs implemented-in-terms-of.
- *guideline* → favor composition over inheritance.

---

*End of Chapter 07. Next: [Chapter 08 — Polymorphism, Virtual Tables & Object Memory Layout](ch08-polymorphism-vtables.md).*
