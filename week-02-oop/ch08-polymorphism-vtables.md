# Chapter 08 — Polymorphism, Virtual Tables & Object Memory Layout

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–35 min | **Importance:** 10/10
>
> **Section:** S2 Object-Oriented Programming | **Week:** 2 | **Prerequisites:** [Ch 06 — Classes & Encapsulation](ch06-classes-objects.md), [Ch 07 — Inheritance & Composition](ch07-inheritance-composition.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Two kinds of polymorphism
   - 4.2 `virtual` functions & overriding
   - 4.3 How dynamic dispatch works: the vtable & vptr
   - 4.4 `override` and `final`
   - 4.5 Virtual destructors
   - 4.6 Abstract classes & pure virtual functions
   - 4.7 Object memory layout with a vptr
   - 4.8 Layout across a hierarchy & overriding entries
   - 4.9 Calling virtuals in constructors/destructors
   - 4.10 Default arguments & covariant returns
   - 4.11 The cost model & devirtualization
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

- Distinguish **compile-time (static) polymorphism** from **runtime (dynamic) polymorphism**.
- Write **virtual functions** and explain exactly what `virtual` changes at the call site.
- **Draw the vtable and vptr** for a base/derived pair and trace a virtual call by hand.
- Explain **object memory layout** with and without a vptr, including `sizeof` implications.
- Use `override` and `final` and explain the bugs they prevent.
- Explain why a polymorphic base needs a **virtual destructor**, and what happens without one.
- Define **abstract classes** and **pure virtual** functions and use them as interfaces.
- Explain why **virtual calls in constructors/destructors** don't dispatch to derived overrides.
- Reason about the **performance cost** of virtual dispatch and when the compiler can **devirtualize**.

---

## 2. Prerequisites

- [Ch 06](ch06-classes-objects.md): `this`, constructors/destructors, object layout basics.
- [Ch 07](ch07-inheritance-composition.md): inheritance mechanics, construction/destruction order, base subobject at offset 0.
- Pointers/references basics; we use `Base*`/`Base&` to hold `Derived` objects. Full reference treatment is in [Ch 14](ch14-references.md).

---

## 3. Intuition & Real-World Analogy

### The problem this solves

You want to write code **once** against a general concept (`Shape`) and have it automatically do the right thing for each specific kind (`Circle`, `Square`) — *even code you write later*. Without polymorphism you'd write giant `switch (shape.type)` statements everywhere and edit them every time you add a shape. **Runtime polymorphism** lets you call `shape.area()` through a `Shape*` and have the correct `Circle::area` or `Square::area` run, chosen **at runtime** based on the actual object.

### Analogy: a universal remote with a "POWER" button

Imagine a universal remote (`Shape*`) with a **POWER** button (`area()`). The remote doesn't know or care whether it's pointing at a TV, a fan, or a speaker. Each device ships with its **own instruction card** — a small table mapping "POWER" → the device's specific power routine. When you press POWER, the remote looks up the device's card and runs *that device's* routine.

- The **remote** is a base pointer/reference (`Shape*`).
- Each **device's instruction card** is a **vtable** (virtual table).
- The **serial-number sticker** on each device that says "my card is over here" is the **vptr** (virtual pointer) stored inside the object.
- Pressing POWER = a **virtual call**: follow the object's vptr to its vtable, find the "POWER" slot, jump there.

### Key insight

> `virtual` turns a function call from **"decide at compile time by the pointer's declared type"** into **"decide at runtime by the object's actual type."** The mechanism is one hidden pointer per object (the **vptr**) pointing to a per-class table of function addresses (the **vtable**).

---

## 4. Complete Explanation (Theory)

### 4.1 Two kinds of polymorphism

**Polymorphism** = "many forms": one interface, many behaviors.

- **Compile-time / static polymorphism:** the specific function is chosen **at compile time**. Achieved via **function overloading**, **templates** ([Ch 30](../week-05-templates-modern/ch30-template-fundamentals.md)), and **CRTP** ([Ch 12](ch12-crtp-multiple-inheritance.md)). Zero runtime overhead; the call target is fixed in the binary.
- **Runtime / dynamic polymorphism:** the specific function is chosen **at runtime** based on the object's actual (dynamic) type. Achieved via **`virtual` functions** and inheritance. Small runtime overhead (an indirect call); enables open-ended extension through base pointers/references.

This chapter is about **runtime** polymorphism. The word "polymorphism" *unqualified* in interviews usually means this.

### 4.2 `virtual` functions & overriding

A **virtual function** is a member function declared `virtual` in the base class. When you call it through a **pointer or reference to the base**, the **derived** version runs if the object is actually a derived type. This is **dynamic dispatch** (a.k.a. **late binding**).

```cpp
struct Shape {
    virtual double area() const { return 0.0; }   // virtual → dispatched at runtime
    virtual ~Shape() = default;                     // virtual dtor (see 4.5)
};
struct Circle : Shape {
    double r;
    explicit Circle(double r) : r(r) {}
    double area() const override { return 3.141592653589793 * r * r; }  // override
};

Shape* s = new Circle(2.0);
double a = s->area();     // calls Circle::area (2.0² · π), NOT Shape::area
delete s;                 // virtual dtor → ~Circle then ~Shape
```

**Overriding** = a derived class provides its own version of a base **virtual** function with the **same signature**. Contrast with:
- **Overloading**: same name, *different* parameters, in the *same* scope — resolved at compile time.
- **Hiding**: a derived name hides base names ([Ch 07](ch07-inheritance-composition.md) §4.5) — unrelated to virtual dispatch.

A call is dispatched dynamically only when **all** hold: the function is `virtual`, and it's called through a **pointer or reference** (not a by-value object). A call on a value object (`Circle c; c.area();`) or a qualified call (`s->Shape::area()`) is resolved statically.

### 4.3 How dynamic dispatch works: the vtable & vptr

The standard doesn't mandate an implementation, but **every mainstream compiler** (GCC, Clang, MSVC) uses the **vtable** model (Itanium C++ ABI on Linux/macOS):

- For each class **with at least one virtual function**, the compiler builds a **virtual table (vtable)**: a static, per-class array of function pointers, one slot per virtual function, holding the address of the **most-derived override** for that class.
- Each **object** of such a class stores a hidden **vptr** (virtual pointer) — usually as the **first** member (offset 0) — pointing to its class's vtable.
- A virtual call `p->f()` compiles to: **load** the vptr from `*p`, **index** into the vtable at `f`'s fixed slot, **call** the function pointer found there (passing `p` as `this`).

```text
   p->f()   ≈   (*(p->__vptr[slot_of_f]))(p)
```

Because the **object** carries the vptr and each class's vtable points to that class's overrides, the *object* — not the pointer's type — determines which function runs. The vtable is shared by all objects of a class (stored once in a read-only data section); only the small vptr is per-object.

### 4.4 `override` and `final`

- **`override`** (C++11): an explicit annotation that a function is *meant* to override a base virtual. If it doesn't actually override anything (typo, wrong signature, missing `const`), the compiler **errors**. Always use it — it turns silent bugs into compile errors.

```cpp
struct Base { virtual void f(int) const; };
struct Derived : Base {
    void f(int) const override;   // OK, matches
    // void f(double) override;   // ERROR: doesn't override anything
    // void f(int) override;      // ERROR: missing const, doesn't override
};
```

- **`final`**: on a virtual function, forbids further overriding; on a class, forbids further derivation. Enables devirtualization and expresses design intent.

```cpp
struct D2 : Derived { void f(int) const final; };  // no further override allowed
struct Leaf final : D2 { };                          // no class may derive from Leaf
```

### 4.5 Virtual destructors

**Rule:** if a class is intended to be used **polymorphically** (deleted through a base pointer), its destructor **must be `virtual`**.

```cpp
struct Base { virtual ~Base() = default; };   // virtual dtor
struct Derived : Base { std::string big; };

Base* p = new Derived;
delete p;   // virtual dtor → ~Derived() runs (frees `big`), then ~Base()
```

If `~Base` is **not** virtual, `delete p` (where `p` is `Base*` but points to a `Derived`) has **undefined behavior** — in practice, only `~Base()` runs, so `Derived`'s members (e.g., `big`'s heap buffer) leak, and the wrong amount of memory may be freed.

The destructor gets a vtable slot like any virtual function; the correct `~Derived` is found via the vptr. Guideline: a base class's destructor should be **either `public` and `virtual`, or `protected` and non-virtual** (the latter forbids polymorphic deletion).

### 4.6 Abstract classes & pure virtual functions

A **pure virtual function** is declared with `= 0` and (usually) has no body. A class with at least one pure virtual function is **abstract**: you **cannot instantiate it**; it exists to define an **interface** that derived classes must implement.

```cpp
struct Drawable {                    // an interface
    virtual void draw() const = 0;   // pure virtual → must be overridden
    virtual ~Drawable() = default;
};
// Drawable d;                       // ERROR: abstract
struct Button : Drawable {
    void draw() const override { /* ... */ }   // provides implementation
};
Button b;                            // OK: concrete
```

- A derived class that doesn't override *all* inherited pure virtuals is **also abstract**.
- A pure virtual can still have a **definition** (`void Drawable::draw() const {}`), callable explicitly via `Drawable::draw()` — useful for shared default logic.
- A class with only pure virtual functions and no data is the C++ equivalent of a **Java/Rust interface / trait**.

### 4.7 Object memory layout with a vptr

Adding a virtual function changes the object's layout: the compiler inserts a **vptr**, typically at **offset 0** (before the declared data members).

```text
struct Plain { int x; int y; };            // no virtuals
   sizeof(Plain) == 8      layout: [ x(4) | y(4) ]

struct Poly  { virtual void f(); int x; int y; };
   sizeof(Poly)  == 16 (on 64-bit)         // +8 for the vptr
   layout: [ vptr(8) | x(4) | y(4) | pad(4)? ]  (alignment to 8)
```

Consequences:
- One virtual function costs **one pointer per object** (8 bytes on 64-bit), no matter how *many* virtuals you add (they share one vtable, so still one vptr).
- A class with virtuals is **no longer trivially copyable in the "POD" sense** for layout guarantees (the vptr must be set by the constructor, not `memcpy`ed — copying an object copies data but the vptr is set to point at the *destination's* class vtable by the constructor).
- `sizeof` grows by exactly one pointer for single inheritance with virtuals (multiple/virtual inheritance can add more — [Ch 12](ch12-crtp-multiple-inheritance.md)).

### 4.8 Layout across a hierarchy & overriding entries

For `Circle : Shape`, the `Circle` object contains the `Shape` subobject (with the shared vptr slot) at offset 0, then `Circle`'s own members. The **vptr in a `Circle` points to `Circle`'s vtable**, whose `area` slot holds `&Circle::area` (the override), while `Shape`'s vtable `area` slot holds `&Shape::area`.

```text
   Shape vtable                 Circle vtable
   ┌────────────────────┐       ┌────────────────────┐
   │ [0] &Shape::~Shape │       │ [0] &Circle::~Circle│  (override)
   │ [1] &Shape::area   │       │ [1] &Circle::area   │  (override)
   └────────────────────┘       └────────────────────┘

   Shape s;                      Circle c(2);
   ┌──────────────┐             ┌──────────────────────┐
   │ vptr ─────────┼──►Shape vt │ vptr ─────────────────┼──►Circle vt
   └──────────────┘             │ r = 2.0               │
                                └──────────────────────┘
   Shape* p = &c;  p->area();  → follow c.vptr → Circle vt[1] → Circle::area
```

Overriding **replaces the slot's contents** in the derived vtable; adding a *new* virtual in the derived class **appends a new slot**.

### 4.9 Calling virtuals in constructors/destructors

During a base class's constructor or destructor, the object is (respectively) *not yet* or *no longer* a derived object. So the **vptr points to the base's vtable** at that moment, and a virtual call resolves to the **base** version — **not** the derived override.

```cpp
struct Base {
    Base()  { init(); }              // calls Base::init, NOT Derived::init
    virtual void init() { /* base */ }
    virtual ~Base() { cleanup(); }   // calls Base::cleanup, NOT Derived::cleanup
    virtual void cleanup() {}
};
struct Derived : Base {
    void init() override { /* NEVER called from Base() */ }
};
```

This is by design (the derived part isn't constructed yet / already destroyed), but it surprises people. **Never rely on virtual dispatch to derived overrides inside constructors/destructors.**

### 4.10 Default arguments & covariant returns

- **Default arguments on virtual functions are resolved statically** by the pointer's type, while the *function body* is chosen dynamically — a notorious mismatch:

```cpp
struct B { virtual void f(int x = 1) { std::cout << "B" << x; } };
struct D : B { void f(int x = 2) override { std::cout << "D" << x; } };
B* p = new D;
p->f();     // prints "D1" — D's body, but B's default argument (1)!  Avoid.
```

Fix: don't give virtual functions default arguments (make them non-defaulted or use overloads).

- **Covariant return types:** an override may return a type *derived from* the base's return type (pointer/reference), which is useful for `clone()`:

```cpp
struct Shape { virtual Shape* clone() const { return new Shape(*this); } };
struct Circle : Shape { Circle* clone() const override { return new Circle(*this); } }; // covariant
```

### 4.11 The cost model & devirtualization

A virtual call costs, at the machine level:
1. Load the vptr from the object (`this`).
2. Load the function address from `vptr[slot]`.
3. Indirect `call` to that address.

Extra cost vs a direct call: one or two dependent memory loads and an **indirect branch** the CPU may mispredict. It also **inhibits inlining** at the call site (the target isn't known at compile time). For hot loops this can matter; for typical code it's negligible.

**Devirtualization:** if the compiler can *prove* the dynamic type (e.g., you call on a concrete local `Circle c; c.area();`, or the class/method is `final`, or through LTO/whole-program analysis), it replaces the virtual call with a direct call — and may inline it. `final` is the most reliable hint you can give.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The core mechanism (single override)

```text
   struct Shape  { virtual double area() const; virtual ~Shape(); };
   struct Circle : Shape { double r; double area() const override; };

   OBJECTS (heap/stack)                 PER-CLASS VTABLES (read-only data)
   ┌───────────────┐                    ┌──────────── Shape vtable ─────────┐
 s │ vptr ──────────┼───────────────►   │ slot0: &Shape::~Shape             │
   └───────────────┘                    │ slot1: &Shape::area               │
                                        └───────────────────────────────────┘
   ┌───────────────┐                    ┌──────────── Circle vtable ────────┐
 c │ vptr ──────────┼───────────────►   │ slot0: &Circle::~Circle  (override)│
   │ r  = 2.0      │                    │ slot1: &Circle::area     (override)│
   └───────────────┘                    └───────────────────────────────────┘

   Shape* p = &c;
   p->area();  ──►  load p->vptr (= &Circle vtable)
                    ──► fetch slot1 (= &Circle::area)
                        ──► call Circle::area(p)     ← DERIVED runs
```

### 5.2 Object size: vptr overhead

```text
   struct Plain { int x; int y; };           struct Poly { virtual void f(); int x; int y; };

   [ x | y ]                                 [   vptr   | x | y | pad ]
    4   4   = 8 bytes                          8          4   4    4   = 16 bytes (64-bit)

   ADDING MORE VIRTUALS DOES NOT ADD MORE VPTRS:
   struct Poly2 { virtual void f(); virtual void g(); virtual void h(); int x; };
   [   vptr   | x | pad ]  → still ONE vptr; vtable just has 3 slots.
```

### 5.3 Virtual call vs non-virtual call decision

```text
                 call  obj-or-ptr . func()
                          │
        ┌─────────────────┴──────────────────┐
     func is virtual?                     not virtual
        │                                     │
   called via pointer/ref?              STATIC dispatch
        │                               (by declared type)
   ┌────┴─────┐
  YES         NO (value object, or  Base::func qualified)
   │           │
 DYNAMIC    STATIC dispatch
 dispatch   (exact type known)
 (via vptr)
```

### 5.4 Why deleting via base without virtual dtor leaks

```text
   Base* p = new Derived;   // Derived has std::string s (owns heap buffer)

   delete p;   with NON-virtual ~Base:
       runs ~Base() ONLY  ──►  Derived::s destructor NOT called
                                   ──► s's heap buffer LEAKS   (UB)

   delete p;   with VIRTUAL ~Base:
       vptr → Derived vtable → ~Derived()  ──► frees s  ──► then ~Base()   ✅
```

### 5.5 Constructor-time vptr

```text
   new Derived:
     step 1: Base::Base() runs → vptr set to &Base_vtable
              a virtual call here → BASE version (Derived part not built yet)
     step 2: Derived::Derived() runs → vptr updated to &Derived_vtable
              now virtual calls resolve to Derived overrides
     (destruction reverses: vptr reset to Base_vtable during ~Base)
```

---

## 6. Syntax Reference

```cpp
// --- declaring virtuals ---
struct Base {
    virtual void f();                 // virtual member function
    virtual int  g() const;           // const virtual
    virtual void h() = 0;             // PURE virtual → Base is abstract
    virtual ~Base() = default;        // virtual destructor (required for polymorphic delete)
};

// --- overriding in derived ---
struct Derived : Base {
    void f() override;                // must match base signature exactly
    int  g() const override;
    void h() override;                // implements the pure virtual → Derived concrete
    void f2() final;                  // (if f2 were virtual) no further override
};

// --- final class ---
struct Leaf final : Derived { };      // no class may derive from Leaf

// --- pure virtual WITH a definition (optional shared logic) ---
struct AbstractLogger {
    virtual void log(const char*) = 0;
    virtual ~AbstractLogger() = default;
};
// void AbstractLogger::log(const char*) { /* default logic, call explicitly */ }

// --- dynamic dispatch requires pointer/reference ---
Derived d;
Base& br = d;  br.f();      // dynamic → Derived::f
Base* bp = &d; bp->f();     // dynamic → Derived::f
Base  bv = d;  bv.f();      // STATIC (sliced value) → Base::f
bp->Base::f();              // qualified → STATIC Base::f

// --- covariant return (clone idiom) ---
struct Shape  { virtual Shape*  clone() const { return new Shape(*this); } virtual ~Shape()=default; };
struct Circle : Shape { Circle* clone() const override { return new Circle(*this); } };
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Classic shape hierarchy with dynamic dispatch

```cpp
// shapes.cpp
#include <iostream>
#include <memory>
#include <vector>

struct Shape {
    virtual double area() const = 0;         // pure virtual → abstract interface
    virtual const char* name() const = 0;
    virtual ~Shape() = default;              // virtual dtor
};

struct Circle : Shape {
    double r;
    explicit Circle(double r) : r(r) {}
    double area() const override { return 3.141592653589793 * r * r; }
    const char* name() const override { return "Circle"; }
};

struct Rectangle : Shape {
    double w, h;
    Rectangle(double w, double h) : w(w), h(h) {}
    double area() const override { return w * h; }
    const char* name() const override { return "Rectangle"; }
};

int main() {
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(1.0));
    shapes.push_back(std::make_unique<Rectangle>(2.0, 3.0));

    for (const auto& s : shapes)             // one loop, many behaviors
        std::cout << s->name() << " area = " << s->area() << '\n';
}   // unique_ptr deletes each Shape via virtual dtor → correct destruction
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic shapes.cpp -o shapes && ./shapes
```

Expected output:

```text
Circle area = 3.14159
Rectangle area = 6
```

### Example 2 — Prove the vtable overhead in `sizeof`

```cpp
// sizes.cpp
#include <iostream>

struct Plain { int x; int y; };
struct One   { virtual void f(); int x; int y; };
struct Three { virtual void f(); virtual void g(); virtual void h(); int x; int y; };
void One::f() {}
void Three::f() {} void Three::g() {} void Three::h() {}

int main() {
    std::cout << "Plain: " << sizeof(Plain) << '\n';
    std::cout << "One:   " << sizeof(One)   << '\n';   // +1 pointer
    std::cout << "Three: " << sizeof(Three) << '\n';   // still +1 pointer (one vptr)
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic sizes.cpp -o sizes && ./sizes
```

Expected output (64-bit, typical):

```text
Plain: 8
One:   16
Three: 16
```

### Example 3 — Virtual destructor matters

```cpp
// vdtor.cpp
#include <iostream>

struct Base {
    virtual ~Base() { std::cout << "~Base\n"; }   // try removing 'virtual' to see the bug
};
struct Derived : Base {
    Derived()  { std::cout << "Derived built\n"; }
    ~Derived() override { std::cout << "~Derived\n"; }
};

int main() {
    Base* p = new Derived;   // dynamic type is Derived
    delete p;                // virtual → ~Derived then ~Base
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic vdtor.cpp -o vdtor && ./vdtor
```

Expected output:

```text
Derived built
~Derived
~Base
```

> If you delete `virtual` from `~Base`, compiling with `-Wall -Wextra` triggers `-Wdelete-non-virtual-dtor`, and only `~Base` runs at runtime (UB / leak). This is the interview's favorite footgun.

### Example 4 — Static vs dynamic dispatch, and slicing

```cpp
// dispatch.cpp
#include <iostream>

struct Animal {
    virtual void speak() const { std::cout << "..."; }
    virtual ~Animal() = default;
};
struct Dog : Animal {
    void speak() const override { std::cout << "Woof"; }
};

int main() {
    Dog d;
    Animal& ref = d;   ref.speak();  std::cout << '\n';   // dynamic → Woof
    Animal* ptr = &d;  ptr->speak(); std::cout << '\n';   // dynamic → Woof
    Animal val = d;    val.speak();  std::cout << '\n';   // SLICED → "..."
    ptr->Animal::speak(); std::cout << '\n';              // qualified → "..."
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic dispatch.cpp -o dispatch && ./dispatch
```

Expected output:

```text
Woof
Woof
...
...
```

### Example 5 — Virtual call inside a constructor does NOT dispatch to derived

```cpp
// ctor_virtual.cpp
#include <iostream>

struct Base {
    Base() { std::cout << "Base ctor calls who(): "; who(); }
    virtual void who() const { std::cout << "Base\n"; }
    virtual ~Base() = default;
};
struct Derived : Base {
    void who() const override { std::cout << "Derived\n"; }
};

int main() {
    Derived d;      // during Base(), vptr is Base's → prints "Base"
    d.who();        // now fully Derived → prints "Derived"
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ctor_virtual.cpp -o ctor_virtual && ./ctor_virtual
```

Expected output:

```text
Base ctor calls who(): Base
Derived
```

### Example 6 — The `clone()` idiom (covariant return + polymorphic copy)

```cpp
// clone.cpp
#include <iostream>
#include <memory>

struct Shape {
    virtual std::unique_ptr<Shape> clone() const = 0;
    virtual const char* name() const = 0;
    virtual ~Shape() = default;
};
struct Square : Shape {
    int side;
    explicit Square(int s) : side(s) {}
    std::unique_ptr<Shape> clone() const override { return std::make_unique<Square>(*this); }
    const char* name() const override { return "Square"; }
};

int main() {
    std::unique_ptr<Shape> a = std::make_unique<Square>(5);
    std::unique_ptr<Shape> b = a->clone();      // deep polymorphic copy
    std::cout << a->name() << " and " << b->name() << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic clone.cpp -o clone && ./clone
```

Expected output:

```text
Square and Square
```

---

## 8. Step-by-Step Walkthrough

Trace `s->area()` from **Example 1** where `s` holds a `Circle`.

**Setup (construction of the `Circle`):**
1. `std::make_unique<Circle>(1.0)` calls `new Circle(1.0)`.
2. `Circle`'s construction first runs `Shape`'s constructor part; the compiler sets the object's **vptr** to `&Shape_vtable` momentarily.
3. Then `Circle`'s constructor completes and sets the **vptr** to `&Circle_vtable`. The object now looks like `[ vptr→Circle_vtable | r=1.0 ]`.
4. The `unique_ptr<Shape>` stores this address; `Shape* s = <that address>`.

**The virtual call `s->area()`:**
1. The compiler generated code equivalent to: `tmp = s->__vptr; fn = tmp[slot_area]; fn(s);`.
2. `s->__vptr` reads the pointer stored at offset 0 of the object → it's `&Circle_vtable` (because the object is really a `Circle`).
3. `Circle_vtable[slot_area]` holds `&Circle::area` (the override replaced this slot).
4. The indirect `call` jumps to `Circle::area`, passing `s` (the object address) as `this`.
5. Inside `Circle::area`, `this->r == 1.0`, returns `π·1² = 3.14159…`.

**Why the *object*, not the *pointer type*, decides:** the pointer's declared type (`Shape*`) only fixes the **slot index** (`area` is slot 1 in both vtables — the ABI keeps overridden functions at the same slot). The **contents** of that slot depend on which vtable the object's vptr points to, which was set by the *most-derived constructor*. Hence a `Circle` runs `Circle::area`, a `Rectangle` runs `Rectangle::area` — through the *same* `Shape*` call site.

**Destruction (`unique_ptr` resets):** `delete s;` uses the **virtual** destructor slot: vptr→Circle_vtable[slot_dtor] = `&Circle::~Circle` → runs `~Circle`, then chains to `~Shape`. Correct cleanup. If `~Shape` weren't virtual, only `~Shape` would run — the bug from §4.5.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Marking overrides | comment/convention (silent bugs on mismatch) | `override` keyword → compile-time check |
| Preventing override/derivation | private ctor tricks | `final` |
| Default/deleted special members | implicit only | `~Base() = default;`, `= delete` |
| Polymorphic ownership | raw `new`/`delete`, manual dtor discipline | `std::unique_ptr<Base>` + virtual dtor |
| Pure virtual defaults | allowed but obscure | same, clearer with `= default` elsewhere |
| Covariant returns | supported (C++98) | supported; often returns smart pointers now |
| Devirtualization | limited | `final` + LTO enable aggressive devirtualization |

Modern polymorphic container idiom:

```cpp
std::vector<std::unique_ptr<Shape>> shapes;      // owns polymorphic objects safely
shapes.push_back(std::make_unique<Circle>(1.0)); // no manual delete, no slicing
```

> Alternatives to inheritance-based polymorphism exist in modern C++: `std::variant` + `std::visit` (closed set, value semantics, no vptr), `std::function` (type-erased callables), and CRTP ([Ch 12](ch12-crtp-multiple-inheritance.md)) for static polymorphism. Choose runtime polymorphism for **open** extension sets.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Virtual by default? | **No** (opt-in `virtual`) | n/a | **Yes** (all non-static, non-final) | via `dyn Trait` (opt-in) | **Yes** (all methods) |
| Mechanism | vtable + vptr | manual function pointers | vtable (JVM) | vtable (fat pointer: data+vtable) | dict lookup (`__dict__`/MRO) |
| Interface construct | abstract class / pure virtual | struct of function pointers | `interface` | `trait` | ABC / duck typing |
| Where vtable ptr lives | inside object (vptr) | wherever you put it | in object header | in the **fat pointer** (not the object) | n/a (dynamic dict) |
| Cost of dispatch | 1 indirect call | 1 indirect call | 1 indirect call (JIT can devirtualize) | 1 indirect call | dict lookup (slower) |
| Multiple dispatch | no (single dispatch) | manual | no | no | via libraries |
| Object slicing risk | **Yes** (value copies) | n/a | No (refs only) | No (moves; trait objects behind ptr) | No (refs only) |

**Big picture:** C++ makes virtual **opt-in** (pay only when you ask), storing the vptr *inside* the object. Java/Python make everything virtual by default. Rust uses **trait objects** where the vtable pointer lives in a *fat pointer* alongside the data pointer — so the data object itself carries no vptr. C++'s value semantics introduce a hazard the others avoid: **object slicing**.

---

## 11. Compiler Behavior & Memory Implications

- **vptr placement:** Itanium ABI puts the vptr at **offset 0**, before declared members. This makes base-subobject vptr sharing natural in single inheritance.
- **One vtable per polymorphic class**, emitted in a read-only section, shared by all instances. The **key function** rule (Itanium ABI): the vtable is emitted in the TU that defines the first non-inline, non-pure virtual function — put at least one virtual's definition in a `.cpp` to avoid vtable duplication/`undefined reference to vtable` linker errors.
- **`undefined reference to 'vtable for X'`** is a classic linker error meaning you declared virtuals but didn't define them (or the key function) — see [Ch 01](../week-01-foundations/ch01-compilation-model.md).
- **vptr set by constructors/destructors:** it's written during construction (base→derived) and rewound during destruction, which is *why* virtual calls in ctors/dtors resolve to the currently-constructed level.
- **`sizeof`:** +1 pointer for the first virtual (single inheritance). Virtual/multiple inheritance can add more vptrs and offset adjustments ([Ch 12](ch12-crtp-multiple-inheritance.md)).
- **Copying:** copy/move constructors copy the **data**; the vptr of the destination is set by *its* constructor to the destination class's vtable — you can't change an object's dynamic type by assignment (that's slicing when types differ).
- **RTTI data** (`type_info`) hangs off the vtable, enabling `dynamic_cast`/`typeid` ([Ch 09](ch09-casting-rtti.md)); disabling with `-fno-rtti` removes it.

---

## 12. Performance Considerations

- **Per-object memory:** one pointer (8 bytes on 64-bit) for the vptr. Millions of tiny polymorphic objects → measurable memory + cache pressure. If you have a *closed* set, consider `std::variant` (no vptr) or a tag + union.
- **Per-call cost:** a virtual call adds ~1–2 dependent loads + an indirect branch (possible misprediction) and **blocks inlining**. Direct calls can be inlined; virtual ones usually can't unless devirtualized.
- **Cache/locality:** storing `vector<unique_ptr<Base>>` scatters objects across the heap (pointer chasing). For hot data, prefer contiguous storage (SoA, `variant` arrays) over polymorphic pointer vectors.
- **Devirtualization wins:** mark leaf classes/methods `final`; enable LTO (`-flto`). Calls on concrete local objects are devirtualized automatically.
- **Branch prediction:** a call site that always sees the same dynamic type predicts well; a "megamorphic" site (many types) mispredicts more.
- **Measure**, don't guess: profile hot paths; the cost is often irrelevant except in tight loops. Use `perf`/`objdump -d` to confirm whether a call was devirtualized/inlined.

---

## 13. Common Mistakes

- **Non-virtual destructor in a polymorphic base** → deleting via `Base*` is UB / leaks derived parts. Fix: `virtual ~Base() = default;` (or `protected` non-virtual if no polymorphic delete).
- **Forgetting `override`** → a signature typo silently creates a *new* function instead of overriding; the base version keeps running. Fix: always write `override`.
- **Expecting virtual dispatch on a value object** (slicing): `Base b = derived; b.f();` calls `Base::f`. Fix: use `Base&`/`Base*`/smart pointers.
- **Object slicing** when storing derived objects in a `vector<Base>` or passing by value → derived data lost. Fix: store pointers/`unique_ptr`, pass by reference.
- **Calling virtuals in constructors/destructors** expecting derived behavior → you get the base version. Fix: don't; use two-phase init or pass behavior in.
- **Default arguments on virtual functions** → default taken from static type, body from dynamic type (mismatch). Fix: avoid default args on virtuals.
- **`undefined reference to vtable for X`** → declared virtuals not defined / no key function definition. Fix: define the virtuals (at least the key function) in a `.cpp`.
- **Assuming more virtuals = more memory per object** → it's still **one** vptr. Only the vtable (shared) grows.
- **Overriding with a slightly different signature** (missing `const`, different param) → hiding, not overriding. Fix: `override` catches it.
- **Making everything virtual "just in case"** → needless overhead and design coupling. Make virtual only what's meant to be customized.

---

## 14. Best Practices & Coding Standards

- **Give polymorphic bases a `virtual` (public) destructor**, or a `protected` non-virtual one if deletion through the base is disallowed (C.35, C.127).
- **Always mark overrides `override`** and use `final` on leaf classes/methods where appropriate (C.128).
- **Prefer abstract interfaces (pure virtual) for polymorphic boundaries**; keep interfaces small (C.121, and ISP in [Ch 13](ch13-solid.md)).
- **Store and pass polymorphic objects by reference or smart pointer**, never by value, to avoid slicing (C.145, ES.63).
- **Don't call virtuals in constructors/destructors** expecting dynamic dispatch (C.82).
- **Avoid default arguments on virtual functions** (C.140).
- **Use `std::unique_ptr<Base>`** (or `shared_ptr` when shared) to own polymorphic objects (R.20).
- **Provide a `clone()`** (covariant/smart-pointer return) when you need polymorphic copies (C.130).
- **Consider non-inheritance alternatives** (`std::variant`, CRTP) for closed sets or hot paths.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "How does a virtual function call work under the hood?" — vtable per class, vptr per object, load vptr → index slot → indirect call. **Be ready to draw it.**
- "How much bigger is an object with virtual functions?" — one pointer (vptr), regardless of how many virtuals.
- "Why does a base class need a virtual destructor?" — correct destruction through base pointers; otherwise UB/leak.
- "What is object slicing?" — copying a derived into a base by value drops derived parts and vptr identity.
- "Compile-time vs runtime polymorphism?" — overloading/templates/CRTP vs `virtual`; trade-offs.
- "What happens if you call a virtual in a constructor?" — resolves to the current class level, not the derived override.
- "How can the compiler devirtualize?" — `final`, concrete types, LTO.

**Real industry usage:**

- **Plugin/driver interfaces**, rendering backends, serialization formats, and strategy objects are built on abstract bases + virtual dispatch for **open** extensibility.
- **Game engines / HFT** carefully *avoid* virtual dispatch on hot paths (data-oriented design, `variant`, CRTP) precisely because of the cost model in §12.
- **`clone()` and virtual-dtor discipline** are standard code-review gates; the "undefined reference to vtable" and slicing bugs are common real-world incidents.
- **`final`** is applied to hot leaf types to unlock devirtualization/inlining in performance-sensitive builds.

---

## 16. FAQs

**Q: What is a vtable and a vptr?**
A: A **vtable** is a per-class array of pointers to that class's virtual function implementations (one slot per virtual). A **vptr** is a hidden per-object pointer (usually at offset 0) to the object's class vtable. A virtual call follows the vptr to the vtable, indexes the slot, and calls the function.

**Q: How much memory does virtual add?**
A: One pointer per object (the vptr), no matter how many virtual functions. The vtable itself is shared per class (not per object).

**Q: Why must the base destructor be virtual?**
A: So `delete base_ptr;` invokes the derived destructor first (via the vtable). Without it, deleting a derived object through a base pointer is undefined behavior and typically leaks the derived parts.

**Q: What's the difference between overriding, overloading, and hiding?**
A: **Override** = same signature, `virtual`, dynamic dispatch. **Overload** = same name, different params, same scope, static resolution. **Hiding** = a derived name hides base names of the same identifier (unrelated to virtual).

**Q: What is object slicing?**
A: Copying/assigning a derived object into a base *by value* copies only the base subobject (and sets a base vptr), losing derived data and polymorphic behavior.

**Q: Why doesn't a virtual call in a constructor reach the derived override?**
A: During the base constructor the object isn't a derived object yet, so its vptr points to the base vtable; the call resolves to the base version.

**Q: Do templates provide polymorphism?**
A: Yes — **compile-time** polymorphism (the type is known at compile time; no vptr). `virtual` is **runtime** polymorphism. CRTP ([Ch 12](ch12-crtp-multiple-inheritance.md)) mixes the ideas.

**Q: What causes "undefined reference to vtable for X"?**
A: You declared virtual functions but didn't define them (or the ABI's "key function") in any TU. Define the virtuals (at least one non-inline, non-pure virtual) in a `.cpp`.

**Q: Can a pure virtual function have a body?**
A: Yes. It stays abstract, but the definition can be called explicitly (`Base::f()`) to share default logic.

**Q: How do I copy polymorphic objects?**
A: Provide a virtual `clone()` (often returning `unique_ptr<Base>` via covariant return), since the copy constructor of `Base` alone would slice.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A virtual call is dispatched based on:
   A) the pointer's declared type B) the object's dynamic type C) the function name D) the return type
2. The vptr is stored:
   A) in the vtable B) once per class C) once per object (usually offset 0) D) on the stack only
3. The vtable is stored:
   A) once per object B) once per class C) inside each vptr D) on the heap per call
4. Adding 5 virtual functions to a class adds how many vptrs per object?
   A) 5 B) 1 C) 0 D) depends on inheritance
5. `sizeof` a class typically increases by ___ when it gets its first virtual function (64-bit):
   A) 1 B) 4 C) 8 D) 16
6. A pure virtual function is declared with:
   A) `= default` B) `= delete` C) `= 0` D) `final`
7. A class with a pure virtual function is:
   A) final B) abstract (can't instantiate) C) trivial D) a POD
8. `override` primarily:
   A) speeds up dispatch B) catches signature mismatches at compile time C) makes a function virtual D) deletes the base version
9. Deleting a derived object through a base pointer without a virtual dtor is:
   A) fine B) a compile error C) undefined behavior D) a linker error
10. Object slicing happens when you:
    A) use a base pointer B) copy a derived into a base by value C) call override D) use references
11. A virtual call inside a base constructor resolves to:
    A) the derived override B) the base version C) undefined D) pure virtual
12. `final` on a class:
    A) makes it abstract B) prevents derivation C) removes the vptr D) deletes the dtor
13. Which enables dynamic dispatch?
    A) value object B) base pointer/reference to a virtual C) `static` function D) qualified `Base::f()`
14. `dynamic_cast` and `typeid` rely on data reachable via:
    A) the stack B) the vtable (RTTI) C) the heap D) registers
15. Compile-time polymorphism is provided by:
    A) virtual functions B) templates/overloading/CRTP C) RTTI D) vtables
16. The number of vtable slots equals (roughly):
    A) number of objects B) number of virtual functions (incl. inherited) C) number of data members D) 1
17. Covariant return type means an override may return:
    A) any type B) a type derived from the base's return (ptr/ref) C) void only D) the same type only
18. "undefined reference to vtable for X" usually means:
    A) missing `-lpthread` B) virtuals declared but not defined C) slicing D) missing `override`
19. Which is TRUE?
    A) more virtuals = more vptrs B) the vtable is per object C) the vptr identifies the object's class D) virtual calls are always inlined
20. Rust trait objects store the vtable pointer:
    A) inside the data object B) in a fat pointer alongside data C) in a global table D) they don't use vtables

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
struct A{ virtual void f()const{std::cout<<"A";} };
struct B:A{ void f()const override{std::cout<<"B";} };
int main(){ A* p=new B; p->f(); delete p; }
```
2.
```cpp
#include <iostream>
struct A{ void f()const{std::cout<<"A";} };   // NOT virtual
struct B:A{ void f()const{std::cout<<"B";} };
int main(){ A* p=new B; p->f(); delete p; }
```
3.
```cpp
#include <iostream>
struct A{ virtual void f()const{std::cout<<"A";} virtual ~A()=default; };
struct B:A{ void f()const override{std::cout<<"B";} };
int main(){ B b; A a=b; a.f(); }
```
4.
```cpp
#include <iostream>
struct A{ A(){g();} virtual void g(){std::cout<<"A";} virtual ~A()=default; };
struct B:A{ void g() override {std::cout<<"B";} };
int main(){ B b; b.g(); }
```
5.
```cpp
#include <iostream>
struct P{int x,y;}; struct Q{virtual void f(); int x,y;};
void Q::f(){}
int main(){ std::cout<<sizeof(P)<<' '<<sizeof(Q); }
```
6.
```cpp
#include <iostream>
struct A{ virtual void f(int x=1){std::cout<<"A"<<x;} virtual ~A()=default; };
struct B:A{ void f(int x=2) override {std::cout<<"B"<<x;} };
int main(){ A* p=new B; p->f(); delete p; }
```
7.
```cpp
#include <iostream>
struct A{ virtual ~A(){std::cout<<"~A";} };
struct B:A{ ~B() override {std::cout<<"~B";} };
int main(){ A* p=new B; delete p; }
```
8.
```cpp
#include <iostream>
struct A{ virtual void f()const{std::cout<<"A";} virtual ~A()=default; };
struct B:A{ void f()const override{std::cout<<"B";} };
int main(){ B b; A& r=b; r.A::f(); }
```
9.
```cpp
#include <iostream>
struct Shape{ virtual double area()const=0; virtual ~Shape()=default; };
struct Sq:Shape{ int s; Sq(int s):s(s){} double area()const override{return s*s;} };
int main(){ Shape* p=new Sq(3); std::cout<<p->area(); delete p; }
```
10.
```cpp
#include <iostream>
struct A{ virtual void f()const{std::cout<<"A";} virtual ~A()=default; };
struct B:A{ void f()const override{std::cout<<"B";} };
struct C:B{ void f()const override{std::cout<<"C";} };
int main(){ A* p=new C; p->f(); delete p; }
```

### 17.3 Debugging (10)

1. `struct B{ ~B(){} }; struct D:B{ std::string s; }; B* p=new D; delete p;` leaks `s`. Fix?
2. `struct D:B{ void f(int); };` was meant to override `B::virtual void f(int) const;` but doesn't. How to catch it at compile time?
3. `Base b = getDerived();` then `b.speak()` prints the base message despite a derived override. Diagnose.
4. Link fails with `undefined reference to 'vtable for Shape'`. Cause and fix?
5. A virtual `render(int quality=HIGH)` prints LOW quality through a `Base*` even though Derived defaults to HIGH. Explain.
6. Calling `init()` (virtual) inside `Base()` runs the base version, not the derived override the author expected. Explain and give a fix pattern.
7. `std::vector<Shape> v; v.push_back(Circle{...});` loses the circle's radius/behavior. Diagnose and fix.
8. A class has 20 virtual functions; a teammate claims each object is 20 pointers bigger. Correct them.
9. `dynamic_cast` fails to compile with `-fno-rtti`. Why, and what's the trade-off?
10. `struct A{ virtual void f()=0; }; A a;` fails. Why, and how to use `A`?

### 17.4 Coding (10)

1. Build a `Shape` interface (pure virtual `area`, `perimeter`, `name`) with `Circle`, `Rectangle`, `Triangle`; iterate a `vector<unique_ptr<Shape>>`.
2. Add a virtual `clone()` returning `unique_ptr<Shape>` and demonstrate a deep polymorphic copy.
3. Demonstrate the size overhead: print `sizeof` for a non-virtual and a virtual version of the same class.
4. Show slicing: pass a `Derived` by value to a `void f(Base)` and by reference to `void g(const Base&)`; contrast outputs.
5. Prove constructor-time dispatch: call a virtual from a base constructor and show the base version runs.
6. Implement an abstract `Logger` (pure virtual `log`) with `ConsoleLogger` and `NullLogger`; inject via `Logger&`.
7. Show `override` catching a bug: write a mismatched signature and observe the compile error (comment it, explain).
8. Implement a two-level hierarchy `A→B→C` all overriding `f`; call through `A*` for each and print which runs.
9. Give a base a `protected` non-virtual destructor to forbid `delete base_ptr;` and explain the compile error.
10. Replace a small closed hierarchy with `std::variant<Circle, Rectangle>` + `std::visit` and compare (no vptr).

### 17.5 Advanced Coding (5)

1. Manually emulate a vtable: a `struct` holding function pointers + a base holding a pointer to it; show how it mirrors `virtual`.
2. Measure virtual vs non-virtual call cost in a tight loop (`std::chrono`); report the difference and discuss inlining.
3. Demonstrate devirtualization: compile a `final` method call with `-O2 -S` and show the direct call vs the virtual version.
4. Implement double dispatch (visitor pattern) for `Shape × Renderer` and explain why single dispatch isn't enough.
5. Build a type-erased `AnyShape` (like `std::function`) that stores any shape with `area()` **without** inheritance, using a small internal vtable-by-hand; compare with the virtual approach.

### 17.6 Scenario-Based & Company Questions

1. **(Google/Meta-style)** "Draw the memory layout and vtable for `Base`/`Derived` with two virtual methods; trace a call through a `Base*`." *Expected: vptr at offset 0, per-class vtables, slot indexing.*
2. **(Bloomberg/HFT-style)** "We have 10M polymorphic objects in a hot loop. How would you reduce virtual-dispatch cost?" *Expected: variant/tag+union, SoA, `final`+LTO, avoid pointer chasing.*
3. **(Amazon-style)** "Why did deleting through a base pointer leak? How do you prevent it in code review?" *Expected: virtual dtor rule; enable `-Wdelete-non-virtual-dtor`.*
4. **(Microsoft-style)** "Explain object slicing with a concrete example and how to prevent it." *Expected: value copy drops derived parts; use refs/smart pointers.*
5. **(Apple/systems-style)** "What exactly changes in the object and the binary when I add `virtual`?" *Expected: +vptr per object, a per-class vtable, RTTI, constructor sets vptr.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑B, 5‑C, 6‑C, 7‑B, 8‑B, 9‑C, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑C, 20‑B.

**Output Prediction:**
1. `B` — virtual, called via `A*` → `B::f`.
2. `A` — non-virtual → static dispatch by `A*`.
3. `A` — `A a=b;` slices; `a.f()` calls `A::f`.
4. `AB` — `B()` runs `A()` first, which calls `g()` → base `A` (vptr is A's); then `b.g()` → `B`.
5. `8 16` — vptr adds one pointer.
6. `B1` — `B`'s body runs (dynamic), but the default arg `1` comes from the static type `A`.
7. `~B~A` — virtual dtor chains derived then base.
8. `A` — qualified `r.A::f()` forces static base call.
9. `9` — `Sq::area` returns 3·3.
10. `C` — most-derived override runs.

**Debugging:**
1. Make `~B` virtual: `struct B{ virtual ~B()=default; };`.
2. Add `override`: `void f(int) const override;` → compiler errors because signatures differ (missing `const`).
3. `Base b = ...;` is a value copy → slicing. Use `Base&`/`Base*`/`unique_ptr<Base>`.
4. `Shape` declares virtuals but none are defined (no key function). Define at least one non-inline, non-pure virtual (e.g., the destructor) in a `.cpp`, or ensure all are defined.
5. Default arguments on virtuals bind to the *static* type; `Base*`'s default (LOW) is used while `Derived`'s body runs. Remove default args from virtuals.
6. Virtual dispatch in constructors resolves to the current (base) level. Fix: two-phase init (call an `init()` after construction) or pass the behavior/strategy in.
7. `vector<Shape>` stores base values → slicing. Use `vector<unique_ptr<Shape>>`.
8. Wrong: it's still **one** vptr per object regardless of virtual count; only the shared vtable has 20 slots.
9. `-fno-rtti` removes `type_info`, disabling `dynamic_cast`/`typeid`. Trade-off: smaller binary but no runtime type queries; use `static_cast` where safe or a virtual method instead.
10. `A` is abstract (pure virtual) → can't instantiate. Use it via a derived concrete class through `A*`/`A&`.

**Coding (sketches):**
1. See Example 1 (add `perimeter`, `Triangle`).
2. See Example 6 (`clone`).
3. See Example 2.
4.
```cpp
void byval(Base b){ b.speak(); }         // sliced → base
void byref(const Base& b){ b.speak(); }  // dynamic → derived
```
5. See Example 5.
6.
```cpp
struct Logger{ virtual void log(const char*)=0; virtual ~Logger()=default; };
struct ConsoleLogger:Logger{ void log(const char* m) override{ std::cout<<m<<'\n'; } };
struct NullLogger:Logger{ void log(const char*) override{} };
void run(Logger& lg){ lg.log("hi"); }
```
7. `void f(int) override;` (base is `f(int) const`) → error `'f' marked override but does not override`.
8. See prediction #10 pattern.
9.
```cpp
struct Base { protected: ~Base()=default; };  // delete base_ptr; → error (dtor not accessible)
```
10.
```cpp
#include <variant>
using Sh = std::variant<Circle, Rectangle>;
double area(const Sh& s){ return std::visit([](const auto& x){ return x.area(); }, s); }
```
No vptr; closed set; value semantics.

**Advanced (sketches):**
1.
```cpp
struct VTable { double (*area)(const void*); };
struct Base { const VTable* vptr; };   // emulate: call base.vptr->area(&obj)
```
2. Loop calling `area()` N times through a `Shape*` vs a concrete `Circle`; the concrete/`final` version inlines; measure with `std::chrono`.
3. With `struct D final : B { void f() final; };`, `-O2 -S` shows a direct `call D::f` (or inlined body) vs an indirect load-through-vptr in the non-final case.
4. Visitor: `Shape::accept(Renderer&)` calls `renderer.visit(*this)` overloaded per shape → resolves both types (double dispatch).
5. Store a `void*` + a hand-built vtable (`double (*area)(void*)`, `void (*destroy)(void*)`), assign from any type with an `area()` — mirrors how `std::function`/`std::any` erase types without inheritance.

---

## 18. Memory Tricks

- **"vptr per object, vtable per class."** Objects carry a pointer; the table is shared.
- **"One vptr rules them all."** Any number of virtuals → still one vptr.
- **"Virtual dtor or it's murder."** Polymorphic base without a virtual destructor = UB on delete.
- **"Slicing sheds the derived skin."** By-value copy to a base keeps only the base part.
- **"In the ctor, you're only the base (so far)."** Virtual calls in ctors/dtors use the current level.
- **"override or regret."** Let the compiler catch signature mistakes.
- **"Object decides, pointer only picks the slot."** The vptr (object) chooses which function; the type fixes the index.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** **Runtime polymorphism** lets one call site (`base_ptr->f()`) invoke the right derived behavior chosen by the object's **dynamic type**. The standard mechanism is the **vtable/vptr** model: each polymorphic class has one **vtable** (array of function-pointer slots for its virtuals), and each object stores a hidden **vptr** (usually at offset 0) to its class's vtable. A virtual call loads the vptr, indexes the fixed slot, and does an indirect call. Adding virtuals costs **one pointer per object** (the vptr) plus a shared per-class table. A polymorphic base **must** have a `virtual` destructor, or deleting through a base pointer is UB. Use `override` to catch signature mistakes and `final` to lock down/optimize. **Abstract classes** (pure virtual `= 0`) define interfaces. Watch the hazards: **object slicing** (by-value copies drop derived parts), **virtual calls in ctors/dtors** (resolve to the current level, not the override), and **default arguments on virtuals** (taken from the static type). Runtime dispatch has a small cost (indirect branch, no inlining) that `final`/LTO/devirtualization can remove; for closed sets consider `std::variant` or CRTP.

**Pointer-based recap:**
- → **virtual** = choose function by **object's dynamic type** (dynamic dispatch).
- → **vtable**: per **class**, array of virtual-function pointers. **vptr**: per **object**, points to the vtable (offset 0).
- → **Call**: load vptr → index slot → indirect call(this).
- → **Size**: +1 pointer for the first virtual; more virtuals ≠ more vptrs.
- → **Virtual destructor** required for `delete` through a base pointer (else UB/leak).
- → **`override`** catches mismatches; **`final`** blocks override/derivation and enables devirtualization.
- → **Abstract class** = has a pure virtual (`= 0`); can't be instantiated; defines an interface.
- → **Slicing**: copying derived→base by value keeps only the base part.
- → **Ctor/dtor virtual calls** resolve to the **current** class level, not derived.
- → **Default args on virtuals** come from the **static** type — avoid them.
- → **Dispatch cost**: indirect branch + no inlining; `final`/LTO devirtualize; `variant`/CRTP avoid vptr.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── POLYMORPHISM & VTABLE CHEAT SHEET ────────────────┐
│ virtual  → dynamic dispatch by OBJECT's dynamic type               │
│   call:  p->f()  ≈  (*p->vptr[slot])(p)                            │
│                                                                    │
│ vtable = per CLASS  (array of fn-pointers, one per virtual)        │
│ vptr   = per OBJECT (usually offset 0) → points to class vtable    │
│ sizeof: +1 pointer for FIRST virtual; more virtuals ≠ more vptrs   │
│                                                                    │
│ OBJECT LAYOUT (single inheritance):                               │
│   [ vptr | base members | derived members ]                       │
│   Base subobject (incl. shared vptr slot) at offset 0             │
│                                                                    │
│ RULES:                                                             │
│  • polymorphic base ⇒ virtual ~Base();  (else delete via B* = UB)  │
│  • use override (catches signature typos)                          │
│  • final = no further override/derive (+devirtualization)         │
│  • pure virtual (=0) ⇒ abstract, can't instantiate → interface     │
│                                                                    │
│ HAZARDS:                                                           │
│  • slicing: Base b = derived;  → keeps only base part             │
│  • virtual in ctor/dtor → resolves to CURRENT level (not derived)  │
│  • default args on virtuals → from STATIC type (avoid)            │
│                                                                    │
│ DISPATCH NEEDS pointer/reference; value obj or B::f() = static     │
│ COST: indirect branch + no inline; final/LTO devirtualize         │
│ CLOSED SET? consider std::variant + std::visit (no vptr)          │
│ LINKER: "undefined reference to vtable for X" = define the virtuals│
│                                                                    │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file   │
└────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *vtable/vptr* → table per class, pointer per object (offset 0).
- *size cost* → one vptr, regardless of virtual count.
- *virtual dtor* → mandatory for polymorphic delete.
- *slicing* → by-value copy to base drops derived parts.
- *ctor virtual call* → base version runs.
- *override/final* → catch bugs / enable devirtualization.

---

*End of Chapter 08. Next: [Chapter 09 — Casting (static/dynamic/const/reinterpret) & RTTI](ch09-casting-rtti.md).*
