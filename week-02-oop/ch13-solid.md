# Chapter 13 — SOLID Principles

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 8/10
>
> **Section:** S2 Object-Oriented Programming | **Week:** 2 | **Prerequisites:** [Ch 07 — Inheritance & Composition](ch07-inheritance-composition.md), [Ch 08 — Polymorphism](ch08-polymorphism-vtables.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Why SOLID; coupling & cohesion
   - 4.2 S — Single Responsibility Principle
   - 4.3 O — Open/Closed Principle
   - 4.4 L — Liskov Substitution Principle
   - 4.5 I — Interface Segregation Principle
   - 4.6 D — Dependency Inversion Principle
   - 4.7 SOLID together; related principles (DRY/KISS/YAGNI)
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

- State and explain each **SOLID** principle in plain language and in C++.
- Recognize violations of each principle in real code and refactor them.
- Explain **coupling** and **cohesion** and how SOLID improves both.
- Apply the **Liskov Substitution Principle** rigorously (contracts, invariants, the circle/ellipse and square/rectangle problems).
- Use **abstract interfaces** and **dependency injection** to invert dependencies.
- Balance SOLID against **KISS/YAGNI** (don't over-engineer).

---

## 2. Prerequisites

- [Ch 07](ch07-inheritance-composition.md): inheritance vs composition, IS-A, interfaces.
- [Ch 08](ch08-polymorphism-vtables.md): abstract classes, virtual dispatch (the mechanism SOLID leans on for OCP/DIP).
- [Ch 06](ch06-classes-objects.md): classes, encapsulation, invariants.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

As software grows, the enemy is **change**. A small requirement change shouldn't force edits across dozens of files, break unrelated features, or require re-testing everything. **SOLID** is five design principles (coined by Robert C. Martin, from ideas by Bertrand Meyer and Barbara Liskov) that keep code **flexible, testable, and resistant to change** by managing **dependencies** between parts.

### Analogy: a well-designed kitchen

- **S (Single Responsibility):** each appliance does **one** job well — the toaster toasts, the kettle boils. A single "toaster-kettle-blender" gadget is a nightmare to fix or replace.
- **O (Open/Closed):** you can add a new appliance (an air-fryer) by **plugging it into the standard socket** — you don't rewire the kitchen.
- **L (Liskov Substitution):** any appliance you plug into the "kettle socket" must actually behave like a kettle — if a "kettle" secretly electrocutes you, it's not a valid substitute.
- **I (Interface Segregation):** a simple lamp needs only an on/off switch — don't force it to implement "brew," "toast," and "blend" it will never use.
- **D (Dependency Inversion):** your recipes depend on the **concept** "a heat source," not on "this specific 2019 gas stove" — so you can swap in an induction cooktop without rewriting the recipes.

### Key insight

> SOLID is fundamentally about **depending on abstractions, not details**, and giving each unit **one reason to change**. The payoff is code you can **extend** (add features) without **modifying** (and breaking) what already works. But SOLID is a *guide*, not dogma — over-applying it produces needless indirection (violating KISS/YAGNI).

---

## 4. Complete Explanation (Theory)

### 4.1 Why SOLID; coupling & cohesion

Two core quality metrics underlie SOLID:

- **Coupling**: how much one module depends on another. **Low (loose) coupling** is good — modules can change independently.
- **Cohesion**: how focused a module is on a single purpose. **High cohesion** is good — everything in the class belongs together.

SOLID pushes toward **low coupling + high cohesion**, primarily by inserting **abstractions (interfaces)** between components so they depend on *stable contracts* rather than *volatile implementations*.

The overarching goal, from Meyer's Open/Closed idea: **software should be open for extension but closed for modification** — you add behavior by adding new code, not editing existing, tested code.

### 4.2 S — Single Responsibility Principle

> **A class should have one, and only one, reason to change.**

A "reason to change" corresponds to an **actor**/concern (business logic, persistence, formatting, logging…). Bundling multiple concerns into one class makes it fragile: a change to formatting risks breaking persistence.

**Violation:** a `Report` class that computes data, formats it as HTML, **and** saves it to disk.

```cpp
// VIOLATES SRP: three responsibilities in one class
class Report {
public:
    void compute();           // business logic
    std::string toHtml();     // presentation
    void saveToFile();        // persistence
};
```

**Fix:** split by responsibility.

```cpp
class Report      { /* just the data + computation */ };
class HtmlFormatter { public: std::string format(const Report&); };  // presentation
class FileSaver     { public: void save(const std::string&);      };  // persistence
```

Now a change to HTML formatting touches only `HtmlFormatter`. SRP raises **cohesion** and shrinks the blast radius of change. (Don't over-split into anemic one-method classes; group things that change *together*.)

### 4.3 O — Open/Closed Principle

> **Software entities should be open for extension but closed for modification.**

You should be able to add new behavior **without editing existing code** — typically by adding a new class that implements an existing abstraction (polymorphism) rather than editing a growing `switch`/`if-else`.

**Violation:** an `AreaCalculator` with a type switch that you must edit for every new shape.

```cpp
// VIOLATES OCP: adding a Triangle requires editing this function
double area(const Shape& s) {
    switch (s.type) {
        case CIRCLE: return 3.14159 * s.r * s.r;
        case SQUARE: return s.side * s.side;
        // add TRIANGLE here every time... (modification)
    }
}
```

**Fix:** an abstract `Shape` with a virtual `area()`; new shapes are new classes.

```cpp
struct Shape { virtual double area() const = 0; virtual ~Shape() = default; };
struct Circle : Shape { double r; double area() const override { return 3.14159*r*r; } };
struct Triangle : Shape { double b,h; double area() const override { return 0.5*b*h; } };  // added, no edits elsewhere
```

Adding `Triangle` requires **zero** changes to existing code — OCP achieved via [polymorphism](ch08-polymorphism-vtables.md) (or templates/CRTP for static OCP).

### 4.4 L — Liskov Substitution Principle

> **Subtypes must be substitutable for their base types** without altering the correctness of the program (Barbara Liskov, 1987).

If `D` is a subtype of `B`, code written against `B` must work correctly when given a `D` — no surprises, no strengthened preconditions, no weakened postconditions, no broken invariants. LSP is what makes `public` inheritance ([Ch 07](ch07-inheritance-composition.md)) and polymorphism ([Ch 08](ch08-polymorphism-vtables.md)) *safe*.

**Rules an override must respect:**
- **Preconditions cannot be strengthened** (don't demand more than the base).
- **Postconditions cannot be weakened** (don't deliver less than the base promised).
- **Invariants of the base must be preserved.**
- **No new exceptions** the base didn't declare/allow; **history constraint** (don't allow state changes the base forbids).

**Classic violation — Square/Rectangle:** a `Square` "is a" `Rectangle` mathematically, but if `Rectangle` has independent `setWidth`/`setHeight`, a `Square` must break one to keep sides equal — violating the base's contract that `setWidth` leaves height unchanged.

```cpp
struct Rectangle {
    virtual void setWidth(int w)  { w_ = w; }
    virtual void setHeight(int h) { h_ = h; }
    int area() const { return w_ * h_; }
    int w_ = 0, h_ = 0;
};
struct Square : Rectangle {                 // VIOLATES LSP
    void setWidth(int w)  override { w_ = h_ = w; }  // changes height too!
    void setHeight(int h) override { w_ = h_ = h; }
};
// Code expecting rect.setWidth(5) to leave height alone breaks for Square.
```

**Fix:** don't force the IS-A; model them separately (both are `Shape`s) or make them immutable value types. LSP tells you that a *true* IS-A requires **behavioral** substitutability, not just conceptual similarity.

### 4.5 I — Interface Segregation Principle

> **Clients should not be forced to depend on interfaces they do not use.** Prefer many small, focused interfaces over one large "fat" interface.

A fat interface forces implementers to provide methods they don't need (often stubbed to throw or do nothing — itself an LSP violation), and couples clients to methods they never call.

**Violation:** an `IMachine` with `print`, `scan`, `fax` — a simple printer must implement `scan`/`fax` it can't do.

```cpp
struct IMachine {                     // FAT interface (violates ISP)
    virtual void print() = 0;
    virtual void scan()  = 0;
    virtual void fax()   = 0;
    virtual ~IMachine() = default;
};
struct SimplePrinter : IMachine {
    void print() override {}
    void scan()  override { throw std::logic_error("no scanner"); }  // forced, bad
    void fax()   override { throw std::logic_error("no fax"); }
};
```

**Fix:** split into role interfaces; compose as needed.

```cpp
struct IPrinter { virtual void print() = 0; virtual ~IPrinter() = default; };
struct IScanner { virtual void scan()  = 0; virtual ~IScanner() = default; };
struct SimplePrinter : IPrinter { void print() override {} };            // only what it needs
struct MFP : IPrinter, IScanner { void print() override {} void scan() override {} };  // MI of interfaces
```

ISP is the interface-level counterpart of SRP and leans on **multiple inheritance of small interfaces** ([Ch 12](ch12-crtp-multiple-inheritance.md)).

### 4.6 D — Dependency Inversion Principle

> **High-level modules should not depend on low-level modules; both should depend on abstractions. Abstractions should not depend on details; details should depend on abstractions.**

Instead of a high-level policy class directly creating/using a concrete low-level class, both depend on an **interface**; the concrete implementation is **injected** (dependency injection). This inverts the usual compile-time dependency arrow.

**Violation:** a `NotificationService` that hard-codes `EmailSender`.

```cpp
class EmailSender { public: void send(const std::string&); };
class NotificationService {
    EmailSender sender_;                    // depends on a CONCRETE detail
public:
    void notify(const std::string& msg) { sender_.send(msg); }
};   // can't switch to SMS/push without editing NotificationService
```

**Fix:** depend on an abstraction; inject the concrete implementation.

```cpp
struct IMessageSender { virtual void send(const std::string&) = 0; virtual ~IMessageSender() = default; };
class EmailSender : public IMessageSender { public: void send(const std::string&) override {} };
class SmsSender   : public IMessageSender { public: void send(const std::string&) override {} };

class NotificationService {
    IMessageSender& sender_;                // depends on the ABSTRACTION
public:
    explicit NotificationService(IMessageSender& s) : sender_(s) {}   // injected
    void notify(const std::string& msg) { sender_.send(msg); }
};
```

Now `NotificationService` (high-level) and `EmailSender` (low-level) both depend on `IMessageSender`. You can swap senders, and — crucially — **unit-test** `NotificationService` with a mock sender. DIP is the backbone of testable, modular architectures.

### 4.7 SOLID together; related principles (DRY/KISS/YAGNI)

SOLID principles reinforce each other: DIP + OCP rely on abstractions; ISP + SRP keep those abstractions small and focused; LSP keeps substitution safe. Together they yield **loosely coupled, highly cohesive** designs.

Complementary principles you should mention:
- **DRY** (Don't Repeat Yourself): each piece of knowledge has one authoritative representation.
- **KISS** (Keep It Simple): the simplest thing that works; don't add layers you don't need.
- **YAGNI** (You Aren't Gonna Need It): don't build flexibility for hypothetical future requirements.

> **Balance:** SOLID reduces the cost of *change*, but each abstraction adds indirection and cognitive cost. Apply SOLID where change is likely; don't pre-abstract everything (that violates KISS/YAGNI). Interviewers value engineers who know **when not** to over-engineer.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 SOLID at a glance

```text
  S  Single Responsibility  → one class, one reason to change      (cohesion↑)
  O  Open/Closed            → extend by adding, not modifying      (add classes)
  L  Liskov Substitution    → subtypes behave like their base      (safe polymorphism)
  I  Interface Segregation  → small focused interfaces             (no fat interfaces)
  D  Dependency Inversion   → depend on abstractions, inject deps   (coupling↓)
```

### 5.2 OCP: switch (closed to extension) vs polymorphism (open)

```text
   BEFORE (violates OCP)              AFTER (OCP)
   area(Shape s){                     struct Shape{ virtual area()=0; };
     switch(s.type){                        ▲         ▲          ▲
       CIRCLE: ...                       Circle    Square    Triangle(new!)
       SQUARE: ...    ← edit here        each overrides area()
       // add case → MODIFY }            add a class → NO edits to callers
```

### 5.3 DIP: inverting the dependency arrow

```text
   WITHOUT DIP                         WITH DIP
   High-level ──depends──► Low-level   High-level ──►  IAbstraction  ◄── Low-level
   NotificationService → EmailSender   NotificationService → IMessageSender ← EmailSender/SmsSender
   (rigid; edit to swap)               (inject any sender; testable with a mock)
```

### 5.4 LSP: square/rectangle contract break

```text
   Contract of Rectangle: setWidth(w) leaves height unchanged.
   r.setWidth(5); r.setHeight(4);  assert(r.area()==20)   ← holds for Rectangle
   Square overrides setWidth to also change height:
   r.setWidth(5); r.setHeight(4);  area()==16  ✗  → LSP VIOLATED (surprise)
```

---

## 6. Syntax Reference

```cpp
#include <memory>
#include <string>
#include <vector>

// OCP + LSP: abstract base, substitutable subtypes
struct Shape {
    virtual double area() const = 0;
    virtual ~Shape() = default;
};
struct Circle : Shape { double r; explicit Circle(double r):r(r){} double area() const override { return 3.14159*r*r; } };

// ISP: small role interfaces, combine via MI
struct IPrinter { virtual void print() = 0; virtual ~IPrinter() = default; };
struct IScanner { virtual void scan()  = 0; virtual ~IScanner() = default; };
struct MFP : IPrinter, IScanner { void print() override {} void scan() override {} };

// DIP: depend on abstraction, inject the implementation
struct ILogger { virtual void log(const std::string&) = 0; virtual ~ILogger() = default; };
class Service {
    ILogger& log_;                                  // abstraction, injected
public:
    explicit Service(ILogger& l) : log_(l) {}
    void run() { log_.log("running"); }
};

// SRP: one responsibility per class (data / format / persist kept separate)
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — SRP: split responsibilities

```cpp
// srp.cpp
#include <iostream>
#include <string>
#include <vector>

// Responsibility 1: hold + compute the data
class SalesReport {
    std::vector<double> sales_;
public:
    void add(double s) { sales_.push_back(s); }
    double total() const { double t = 0; for (double s : sales_) t += s; return t; }
};

// Responsibility 2: presentation
class ReportPrinter {
public:
    std::string asText(const SalesReport& r) const {
        return "Total sales: " + std::to_string(r.total());
    }
};

int main() {
    SalesReport r;
    r.add(10.0); r.add(25.5);
    ReportPrinter p;
    std::cout << p.asText(r) << '\n';    // presentation change → touch only ReportPrinter
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic srp.cpp -o srp && ./srp
```

Expected output:

```text
Total sales: 35.500000
```

### Example 2 — OCP + LSP: add a shape with no edits to the calculator

```cpp
// ocp.cpp
#include <iostream>
#include <memory>
#include <vector>

struct Shape {
    virtual double area() const = 0;
    virtual ~Shape() = default;
};
struct Circle : Shape { double r; explicit Circle(double r):r(r){} double area() const override { return 3.14159*r*r; } };
struct Square : Shape { double s; explicit Square(double s):s(s){} double area() const override { return s*s; } };
struct Triangle : Shape { double b,h; Triangle(double b,double h):b(b),h(h){} double area() const override { return 0.5*b*h; } };

double totalArea(const std::vector<std::unique_ptr<Shape>>& shapes) {   // NEVER edited when a shape is added
    double sum = 0;
    for (const auto& s : shapes) sum += s->area();
    return sum;
}

int main() {
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(1));
    shapes.push_back(std::make_unique<Square>(2));
    shapes.push_back(std::make_unique<Triangle>(3, 4));   // new type; totalArea unchanged
    std::cout << "total area = " << totalArea(shapes) << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ocp.cpp -o ocp && ./ocp
```

Expected output:

```text
total area = 13.1416
```

### Example 3 — ISP: role interfaces

```cpp
// isp.cpp
#include <iostream>

struct IPrinter { virtual void print() = 0; virtual ~IPrinter() = default; };
struct IScanner { virtual void scan()  = 0; virtual ~IScanner() = default; };

class SimplePrinter : public IPrinter {          // implements ONLY what it can do
public:
    void print() override { std::cout << "printing\n"; }
};
class MultiFunction : public IPrinter, public IScanner {
public:
    void print() override { std::cout << "MFP printing\n"; }
    void scan()  override { std::cout << "MFP scanning\n"; }
};

void doPrint(IPrinter& p) { p.print(); }         // clients depend only on the role they use

int main() {
    SimplePrinter sp;  doPrint(sp);
    MultiFunction mfp; doPrint(mfp); mfp.scan();
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic isp.cpp -o isp && ./isp
```

Expected output:

```text
printing
MFP printing
MFP scanning
```

### Example 4 — DIP: inject the dependency (and test with a mock)

```cpp
// dip.cpp
#include <iostream>
#include <string>
#include <vector>

struct IMessageSender {
    virtual void send(const std::string& msg) = 0;
    virtual ~IMessageSender() = default;
};

class EmailSender : public IMessageSender {
public:
    void send(const std::string& msg) override { std::cout << "EMAIL: " << msg << '\n'; }
};

// A high-level policy depending on the ABSTRACTION, not EmailSender:
class NotificationService {
    IMessageSender& sender_;
public:
    explicit NotificationService(IMessageSender& s) : sender_(s) {}
    void notify(const std::string& msg) { sender_.send(msg); }
};

// A test double (mock) — possible only because of DIP:
class MockSender : public IMessageSender {
public:
    std::vector<std::string> sent;
    void send(const std::string& msg) override { sent.push_back(msg); }
};

int main() {
    EmailSender email;
    NotificationService svc(email);       // production: real sender
    svc.notify("hello");

    MockSender mock;
    NotificationService test(mock);        // test: mock sender
    test.notify("unit-test");
    std::cout << "mock captured: " << mock.sent.size() << " message(s)\n";
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic dip.cpp -o dip && ./dip
```

Expected output:

```text
EMAIL: hello
mock captured: 1 message(s)
```

### Example 5 — LSP violation and its fix

```cpp
// lsp.cpp
#include <iostream>

// A function written against the Rectangle CONTRACT:
struct Rectangle {
    virtual void setWidth(int w)  { w_ = w; }
    virtual void setHeight(int h) { h_ = h; }
    int area() const { return w_ * h_; }
    virtual ~Rectangle() = default;
    int w_ = 0, h_ = 0;
};

// A "Square is a Rectangle" that BREAKS the contract:
struct BadSquare : Rectangle {
    void setWidth(int w)  override { w_ = h_ = w; }
    void setHeight(int h) override { w_ = h_ = h; }
};

void resizeAndCheck(Rectangle& r) {
    r.setWidth(5);
    r.setHeight(4);
    std::cout << "expected 20, got " << r.area() << '\n';   // LSP demands 20
}

int main() {
    Rectangle rect;   resizeAndCheck(rect);        // 20  (contract honored)
    BadSquare sq;     resizeAndCheck(sq);          // 16  → LSP VIOLATED
    // Fix: don't make Square derive from a mutable Rectangle. Model both as immutable Shapes:
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic lsp.cpp -o lsp && ./lsp
```

Expected output:

```text
expected 20, got 20
expected 20, got 16
```

> The second line proves the violation: substituting a `BadSquare` for a `Rectangle` changed the program's correctness. The fix is to **not** inherit here — model `Square` and `Rectangle` as separate immutable value types (or both as `Shape`s), so no code relies on a broken contract.

---

## 8. Step-by-Step Walkthrough

Let's refactor a violating design into a SOLID one, step by step, using the notification example.

**Starting point (violates SRP + DIP + OCP):**
```cpp
class NotificationService {
public:
    void notify(const std::string& msg) {
        // 1. format
        std::string body = "[ALERT] " + msg;
        // 2. send via a hard-coded email library
        EmailLib::sendEmail("admin@x.com", body);
        // 3. log to a file directly
        std::ofstream("log.txt", std::ios::app) << body << '\n';
    }
};
```
Problems: three responsibilities (format, send, log — **SRP**); hard dependency on `EmailLib` and a file (**DIP**); adding SMS or changing the log sink means **editing** this class (**OCP**); it's **untestable** without sending real emails.

**Step 1 — DIP: extract abstractions for the volatile details.**
```cpp
struct IMessageSender { virtual void send(const std::string&) = 0; virtual ~IMessageSender() = default; };
struct ILogger       { virtual void log(const std::string&)  = 0; virtual ~ILogger()       = default; };
```
Now the volatile "how we send / how we log" hides behind stable contracts.

**Step 2 — DIP: inject the abstractions instead of constructing concretes.**
```cpp
class NotificationService {
    IMessageSender& sender_;
    ILogger&        logger_;
public:
    NotificationService(IMessageSender& s, ILogger& l) : sender_(s), logger_(l) {}
    void notify(const std::string& msg) {
        std::string body = "[ALERT] " + msg;   // (formatting still here — address next)
        sender_.send(body);
        logger_.log(body);
    }
};
```
`NotificationService` (high-level) no longer depends on `EmailLib` (low-level); both depend on interfaces.

**Step 3 — SRP: pull formatting into its own responsibility.**
```cpp
struct IФormatter;                     // (conceptually) a Formatter role
class AlertFormatter { public: std::string format(const std::string& m) const { return "[ALERT] " + m; } };
```
Inject or use a formatter; now each class has one reason to change (send / log / format / orchestrate).

**Step 4 — OCP: add new behavior by adding classes.**
```cpp
struct SmsSender : IMessageSender { void send(const std::string&) override { /*...*/ } };
struct ConsoleLogger : ILogger    { void log(const std::string&)  override { /*...*/ } };
```
Switching to SMS or console logging requires **no edits** to `NotificationService` — you pass different implementations.

**Step 5 — testability (the DIP payoff).**
```cpp
struct MockSender : IMessageSender { std::string last; void send(const std::string& m) override { last = m; } };
// In a unit test: inject MockSender, call notify(), assert last == "[ALERT] hi".
```
The class is now unit-testable in isolation. Each step reduced coupling and increased cohesion — the concrete measurable outcome of applying SOLID.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Abstractions (OCP/DIP) | pure-virtual interfaces + raw pointers | interfaces + `unique_ptr`/`shared_ptr` for ownership |
| Dependency injection | raw pointers, manual lifetime | smart pointers / references; DI frameworks optional |
| Static OCP | templates | templates + **concepts** (C++20) for constrained polymorphism |
| Interface segregation | many abstract classes | same + concepts as lightweight "interfaces" |
| Substitutability checks | manual/tests | `override`/`final` catch signature errors; concepts constrain |
| Function-based strategy | function pointers | `std::function`, lambdas ([Ch 27](../week-04-stl/ch27-lambdas-functional.md)) |

Modern note: **C++20 concepts** offer a *compile-time* way to express "depends on an abstraction" (a constraint) without runtime vtables — DIP/OCP can be achieved statically (like [CRTP](ch12-crtp-multiple-inheritance.md)) where the type set is closed and performance matters.

```cpp
// Static DIP via a concept (C++20): depend on an abstraction with zero runtime cost
template <class T>
concept Sender = requires(T t, std::string s) { t.send(s); };

template <Sender S>
class NotificationService {          // depends on the CONCEPT, not a concrete type
    S& sender_;
public:
    explicit NotificationService(S& s) : sender_(s) {}
    void notify(const std::string& m) { sender_.send(m); }
};
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | Java | Rust | Python | Go |
|--------|-----|------|------|--------|----|
| Interfaces for DIP/OCP | abstract classes / concepts | `interface` | `trait` | ABCs / duck typing | `interface` (structural) |
| Dependency injection | ctor injection (refs/smart ptrs) | DI frameworks (Spring) common | ctor injection / generics | ctor injection / duck typing | ctor injection |
| LSP enforcement | via contracts/tests | via contracts/tests | traits + type system help | duck typing (runtime) | interfaces + tests |
| Static vs dynamic abstraction | both (templates+virtual) | mostly dynamic | mostly static (monomorphized) | dynamic | dynamic (interface) |
| ISP support | MI of small interfaces | multiple interface impl | multiple trait impls | multiple ABC/mixins | many small interfaces (idiomatic) |

**Big picture:** SOLID is **language-agnostic OOP design**. Go's culture ("accept interfaces, return structs"; many tiny interfaces) is essentially ISP + DIP by convention. Rust achieves OCP/DIP largely at compile time via traits/generics. Java popularized DI frameworks. C++ uniquely offers **both** runtime (virtual) and compile-time (templates/concepts) realizations of these principles.

---

## 11. Compiler Behavior & Memory Implications

- **OCP/DIP via virtual functions** cost a vptr per object and an indirect call ([Ch 08](ch08-polymorphism-vtables.md)); the abstraction has a small, well-understood runtime cost.
- **OCP/DIP via templates/concepts** cost **nothing at runtime** (monomorphized, inlinable) but can increase compile time and binary size (template instantiations, like [CRTP](ch12-crtp-multiple-inheritance.md)).
- **Interfaces (abstract classes)** need `virtual` destructors so deletion through an interface pointer is correct ([Ch 08](ch08-polymorphism-vtables.md)).
- **Dependency injection by reference** adds no storage beyond a reference/pointer; by `shared_ptr` adds reference-counting overhead.
- **ISP via MI of interfaces** follows the MI layout rules ([Ch 12](ch12-crtp-multiple-inheritance.md)) — pointer adjustment when casting to a non-first interface.
- SOLID is primarily a **design** concern; its compiler impact is just the impact of the mechanisms it uses (virtual vs templates).

## 12. Performance Considerations

- **Abstraction has a cost.** Each interface boundary that uses `virtual` adds an indirect call and blocks inlining. On hot paths, prefer **static** polymorphism (templates/concepts/CRTP) to keep SOLID *and* speed.
- **Don't let DIP mandate heap allocation everywhere**; inject by reference where lifetimes allow, or use `unique_ptr` when ownership transfers.
- **SRP can increase the number of small objects/calls**; usually negligible and often *improves* performance by enabling focused optimization, but avoid gratuitous indirection in tight loops.
- **`std::function` for strategy** adds type-erasure overhead (possible allocation + indirect call); a template parameter or concept avoids it when the type is known.
- **Balance with KISS:** premature abstraction can hurt both performance and clarity. Measure; apply heavy abstraction where change/testing benefits justify it.

---

## 13. Common Mistakes

- **God classes** doing everything (violating SRP) → fragile, hard to test. Fix: split by reason-to-change/actor.
- **Type-switch/`if-else` chains that grow** (violating OCP) → edit-and-break cycle. Fix: polymorphism (virtual) or templates.
- **Inheriting for reuse where behavior isn't substitutable** (violating LSP), e.g., Square/Rectangle, `Stack : vector`. Fix: compose, or model separately; honor base contracts.
- **Fat interfaces** forcing empty/throwing method stubs (violating ISP) → an LSP violation too. Fix: split into role interfaces.
- **Hard-coding concrete dependencies** (violating DIP) → rigid, untestable. Fix: depend on an interface, inject the concrete.
- **Over-applying SOLID** (interface for every class, needless layers) → violates KISS/YAGNI, adds indirection. Fix: abstract where change is likely, not everywhere.
- **Interfaces without virtual destructors** → UB on delete via interface pointer. Fix: `virtual ~I() = default;`.
- **"Reason to change" confusion** — splitting by *nouns* instead of *actors/concerns*. Fix: group what changes together.
- **Leaky abstractions** — the interface exposes implementation details, so swapping implementations still breaks clients. Fix: design the contract, not the current implementation.
- **Confusing DIP with DI** — DIP is the *principle* (depend on abstractions); *dependency injection* is one technique to achieve it.

---

## 14. Best Practices & Coding Standards

- **Give each class one clear responsibility**; name it after that responsibility (SRP).
- **Add features by adding classes that implement existing abstractions**, not by editing stable code (OCP).
- **Ensure overrides honor base contracts** (preconditions/postconditions/invariants); if they can't, don't inherit (LSP; Core Guidelines C.120–C.135 on hierarchies).
- **Prefer small, role-focused interfaces**; combine via MI where needed (ISP; C.135).
- **Depend on abstractions and inject dependencies** (constructor injection); use interfaces for volatile collaborators (DIP; C.129 favors composition/interfaces).
- **Give interfaces virtual destructors** and pure-virtual methods (C.121, C.127).
- **Use C++20 concepts/templates for static abstractions** on performance-critical paths.
- **Apply DRY/KISS/YAGNI as counterweights** — abstract for *likely* change, not hypothetical.
- **Make designs testable** — if a class is hard to unit-test, it usually violates SRP or DIP.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "What does SOLID stand for? Explain each with an example." — Be able to give a one-line definition + a C++ refactor for each.
- "Give a real LSP violation and fix it." — Square/Rectangle or `Stack : vector`; explain contract breakage.
- "How would you make this class testable?" — Recognize DIP: extract an interface, inject a mock.
- "How do you add a new feature without touching existing code?" — OCP via polymorphism/strategy.
- "When would you *not* apply SOLID?" — KISS/YAGNI; avoid over-engineering.
- "Difference between DIP and dependency injection?" — Principle vs technique.

**Real industry usage:**

- **DIP + interfaces** underpin testable, mockable services (the standard for unit testing in every large codebase).
- **OCP via plugins/strategies** lets teams add payment methods, codecs, shapes, backends without destabilizing core code.
- **ISP** shows up as many small interfaces (Go's idiom, C++ role interfaces) that keep clients decoupled.
- **LSP** violations are common defect sources (a subclass that throws where the base didn't, or strengthens preconditions) caught in code review and by contract tests.
- **SRP** guides module/service boundaries in both OOP and microservice architectures.
- Senior interviews reward **judgment**: applying SOLID where it pays off and resisting needless abstraction (KISS/YAGNI).

---

## 16. FAQs

**Q: What does SOLID stand for?**
A: **S**ingle Responsibility, **O**pen/Closed, **L**iskov Substitution, **I**nterface Segregation, **D**ependency Inversion.

**Q: What is the Single Responsibility Principle really about?**
A: A class should have exactly one *reason to change* — one actor/concern. It maximizes cohesion and limits the blast radius of changes.

**Q: How is OCP achieved in C++?**
A: Via **polymorphism** (abstract base + virtual methods; add new subclasses) or **templates/concepts** (static). You extend by adding code, not editing existing code.

**Q: Give a concrete LSP violation.**
A: `Square : Rectangle` with independent `setWidth`/`setHeight`: a `Square` must change both to keep sides equal, breaking the `Rectangle` contract that `setWidth` leaves height unchanged. Substituting a Square breaks code written for Rectangles.

**Q: What's the difference between ISP and SRP?**
A: SRP is about a **class** having one responsibility; ISP is about **interfaces** being small and focused so clients don't depend on methods they don't use. ISP is SRP applied to interfaces.

**Q: DIP vs dependency injection?**
A: **DIP** is the principle: high- and low-level modules both depend on abstractions. **Dependency injection** is a common *technique* (pass the dependency in) used to achieve DIP.

**Q: Do I always need interfaces/virtual functions for SOLID?**
A: No. C++ can realize OCP/DIP at **compile time** with templates/concepts (zero runtime cost). Choose runtime (virtual) for open sets and dynamic dispatch, static for closed sets and performance.

**Q: Can SOLID be over-applied?**
A: Yes. Excessive interfaces/layers violate **KISS/YAGNI**, adding indirection and cognitive load. Apply SOLID where change/testing benefits justify it.

**Q: How does SOLID relate to testability?**
A: Strongly. DIP (inject abstractions) enables mocking; SRP keeps units small and focused. Hard-to-test code usually violates one of these.

**Q: Are SOLID principles C++-specific?**
A: No — they're general OOP design principles applicable across languages, though the mechanisms (virtual, templates, traits, interfaces) differ.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. The 'S' in SOLID is:
   A) Substitution B) Single Responsibility C) Segregation D) Static
2. "Open for extension, closed for modification" is:
   A) SRP B) OCP C) LSP D) DIP
3. LSP is about:
   A) small interfaces B) subtypes being substitutable for base types C) one responsibility D) injection
4. ISP says:
   A) inject dependencies B) don't force clients to depend on unused methods C) subtypes substitute D) one reason to change
5. DIP says high-level modules should depend on:
   A) low-level modules B) abstractions C) concrete classes D) globals
6. A class doing computation + formatting + persistence violates:
   A) OCP B) SRP C) LSP D) ISP
7. A growing `switch(type)` for behavior violates:
   A) OCP B) ISP C) LSP D) DIP
8. Square/Rectangle with independent setters is a classic:
   A) SRP violation B) LSP violation C) DIP violation D) ISP violation
9. A fat `IMachine{print,scan,fax}` forcing a printer to stub `scan` violates:
   A) OCP B) ISP C) SRP D) LSP
10. Hard-coding `EmailSender` inside a service violates:
    A) LSP B) DIP C) ISP D) SRP
11. Dependency injection is:
    A) the same as DIP B) a technique to achieve DIP C) unrelated D) a design smell
12. OCP is typically achieved via:
    A) global variables B) polymorphism or templates C) friend functions D) casts
13. High cohesion + low coupling is the goal of:
    A) DRY only B) SOLID overall C) KISS only D) YAGNI
14. Which counters over-abstraction?
    A) OCP B) YAGNI/KISS C) DIP D) LSP
15. Interfaces used for DIP should have:
    A) many methods B) virtual destructors C) data members D) no methods
16. A subclass override that strengthens preconditions violates:
    A) OCP B) LSP C) ISP D) SRP
17. C++20 concepts help realize OCP/DIP:
    A) at runtime only B) at compile time (zero cost) C) never D) via RTTI
18. ISP is essentially SRP applied to:
    A) functions B) interfaces C) files D) namespaces
19. Which principle most enables unit testing with mocks?
    A) SRP B) OCP C) DIP D) LSP
20. DIP inverts the usual dependency so both sides depend on:
    A) the high-level module B) the low-level module C) an abstraction D) main()

### 17.2 Output Prediction (10)

> These focus on *identifying the principle* or the behavior of a SOLID-structured snippet.

1. In Example 2, adding `Triangle` required editing `totalArea`? (yes/no)
2. In Example 4, how many messages does the mock capture after one `notify`?
3. In Example 5, what does `resizeAndCheck(sq)` print for area?
4. A class with methods `parse()`, `render()`, `saveDB()` — how many responsibilities (roughly)?
5. Given `struct IPrinter{...}; struct IScanner{...}; struct MFP:IPrinter,IScanner{...};`, how many interfaces does `SimplePrinter:IPrinter` implement?
6.
```cpp
#include <iostream>
struct IL{ virtual void log(const char*)=0; virtual ~IL()=default; };
struct C{ IL& l; explicit C(IL& x):l(x){} void run(){ l.log("hi"); } };
struct Mock:IL{ int n=0; void log(const char*)override{++n;} };
int main(){ Mock m; C c(m); c.run(); c.run(); std::cout<<m.n; }
```
7.
```cpp
#include <iostream>
struct S{ virtual int area()const=0; virtual ~S()=default; };
struct Sq:S{ int s; Sq(int s):s(s){} int area()const override{return s*s;} };
int main(){ Sq q(4); S& r=q; std::cout<<r.area(); }
```
8. Does OCP require modifying existing tested code to add a feature? (yes/no)
9. Is "depend on `IMessageSender` and inject `EmailSender`" a DIP example? (yes/no)
10. Splitting one 500-line class into three focused classes primarily improves which metric — cohesion or coupling?

### 17.3 Debugging (10)

Identify the violated SOLID principle and the fix.

1. `class UserManager { void validate(); void saveToDb(); void sendEmail(); };`
2. `double price(Item i){ switch(i.type){ case A:...; case B:...; } }` — new types need edits.
3. `struct Bird{ virtual void fly(); }; struct Ostrich:Bird{ void fly(){ throw; } };`
4. `struct IWorker{ virtual void work()=0; virtual void eat()=0; }; struct Robot:IWorker{ void eat()override{throw;} };`
5. `class Report{ MySqlDb db; void save(){ db.write(...); } };` — can't switch DB or test.
6. A `Square : Rectangle` breaks code that sets width/height independently.
7. A `Logger` interface has 12 methods; most loggers implement only 2.
8. A high-level `OrderProcessor` `new`s a concrete `StripeGateway` inside itself.
9. A single `Utils` class accumulates 40 unrelated static methods.
10. Every tiny class in a codebase has its own interface "just in case," making it hard to navigate.

### 17.4 Coding (10)

1. Refactor a 3-responsibility `Invoice` class (compute/format/persist) into three classes (SRP).
2. Implement an OCP shape-area system where adding a `Pentagon` needs no edits to the calculator.
3. Fix an LSP-violating `Square:Rectangle` by modeling both as immutable `Shape`s.
4. Split a fat `IMultiFunctionDevice` into `IPrinter`/`IScanner`/`IFax` and implement a print-only device (ISP).
5. Refactor a `PaymentService` that hard-codes a gateway to depend on an `IPaymentGateway` (DIP) and inject it.
6. Write a `MockGateway` and use it to unit-test the DIP'd `PaymentService`.
7. Implement OCP with a `std::function`-based strategy (discount policy) instead of inheritance.
8. Implement static DIP with a C++20 concept `Sender` and a templated `Notifier`.
9. Design a plugin system (register handlers by key) demonstrating OCP.
10. Given a `Rectangle`/`Square` pair, write a contract test that a valid subtype must pass (LSP).

### 17.5 Advanced Coding (5)

1. Build a small event system: `IEventHandler` interface + a dispatcher that's open for new handler types (OCP + DIP), testable with a mock handler.
2. Implement both a **runtime** (virtual) and a **compile-time** (concept/template) version of the same DIP'd service; compare code and (conceptually) cost.
3. Implement a repository pattern: `IUserRepository` with an in-memory test double and a "real" impl; show a service depending only on the interface.
4. Demonstrate an LSP-safe hierarchy using contracts (assert preconditions/postconditions) and show a bad subtype failing them.
5. Refactor a "god" `GameEntity` class into components (composition) illustrating SRP + OCP (entity-component style).

### 17.6 Scenario-Based & Company Questions

1. **(Amazon-style)** "Design an order-processing system applying SOLID. Where do interfaces go?" *Expected: DIP for gateways/repositories; SRP for services; OCP for new payment types.*
2. **(Google-style)** "Give a real LSP violation from code you've seen and how you fixed it." *Expected: concrete contract breakage + fix (composition/redesign).*
3. **(Microsoft-style)** "How would you make this untestable class testable?" *Expected: DIP — extract interface, inject mock.*
4. **(Meta-style)** "When would you NOT introduce an interface?" *Expected: YAGNI/KISS; single implementation, unlikely to change.*
5. **(Bloomberg/HFT-style)** "You need SOLID design but zero vtable overhead on a hot path. How?" *Expected: templates/concepts/CRTP for static OCP/DIP.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑B, 7‑A, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑C, 20‑C.

**Output Prediction:**
1. **No** — that's the point of OCP.
2. **1**.
3. **16** (LSP violation).
4. **~3** (parse/render/persist).
5. **1** (`IPrinter`).
6. `2` — two `run()` calls increment the mock.
7. `16`.
8. **No** — OCP means add without modifying.
9. **Yes** — depending on the abstraction + injecting a concrete is DIP.
10. **Cohesion** (each class becomes more focused; also lowers coupling, but cohesion is the primary gain).

**Debugging:**
1. **SRP** — validation, persistence, and email are three responsibilities. Split into `UserValidator`, `UserRepository`, `EmailService`.
2. **OCP** — behavior switch grows with types. Use polymorphism (a `priceStrategy`/virtual) so new types add classes.
3. **LSP** — `Ostrich` can't `fly` (throws), breaking the `Bird` contract. Redesign: separate `IFlyable`; not all birds fly.
4. **ISP** (and LSP) — `IWorker` forces `eat()` on a `Robot`. Split `IWorkable`/`IEatable`.
5. **DIP** — hard dependency on `MySqlDb`. Depend on `IDatabase` and inject it (also enables testing).
6. **LSP** — `Square` breaks the mutable `Rectangle` contract. Model separately/immutably.
7. **ISP** — fat interface. Split into role interfaces; loggers implement only what they support.
8. **DIP** — high-level `new`s a concrete gateway. Inject `IPaymentGateway`.
9. **SRP/cohesion** — `Utils` grab-bag. Group related helpers into cohesive modules.
10. **YAGNI/KISS** — over-abstraction. Remove interfaces with a single implementation unlikely to change.

**Coding (sketches):**
1. `Invoice` (data + compute), `InvoiceFormatter` (format), `InvoiceRepository` (persist).
2. See Example 2 (add `Pentagon : Shape`).
3. `struct Shape{virtual double area()const=0;...}; struct Rectangle:Shape{...}; struct Square:Shape{...};` — no inheritance between them.
4. `IPrinter`/`IScanner`/`IFax`; `struct BasicPrinter:IPrinter{ void print()override{} };`.
5. `struct IPaymentGateway{virtual bool charge(int)=0;...}; class PaymentService{ IPaymentGateway& g_; ... };`.
6. `struct MockGateway:IPaymentGateway{ int charged=0; bool charge(int a)override{charged+=a;return true;} };` inject into `PaymentService` in a test.
7. `class Cart{ std::function<double(double)> discount_; public: Cart(std::function<double(double)> d):discount_(std::move(d)){} };`
8. See §9 concept example (`concept Sender`, `template<Sender S> class Notifier`).
9. `std::unordered_map<std::string, std::function<void()>> handlers;` register by key; new handlers = new registrations (OCP).
10.
```cpp
void rectangleContract(Rectangle& r){ r.setWidth(5); r.setHeight(4); assert(r.area()==20); }
// A valid subtype must pass rectangleContract; BadSquare fails it → not substitutable.
```

**Advanced (sketches):**
1. `struct IEventHandler{ virtual void handle(const Event&)=0; ... }; class Dispatcher{ std::vector<IEventHandler*> hs; ... };` add handlers without editing the dispatcher; mock handler for tests.
2. Runtime: `IService*`/virtual. Compile-time: `template<Service S>`. Runtime = vptr/indirect call/open set; compile-time = inlined/zero-cost/closed set.
3. `struct IUserRepo{ virtual User get(int)=0; ... }; struct InMemoryRepo:IUserRepo{...}; class UserService{ IUserRepo& repo_; };`
4. Wrap overrides with `assert` on pre/postconditions; a subtype violating them trips an assert → demonstrates LSP breakage.
5. Replace `GameEntity` mega-class with `Transform`, `Renderer`, `Physics` components composed into an entity; systems operate on components.

---

## 18. Memory Tricks

- **"SOLID"** itself is the mnemonic: **S**RP, **O**CP, **L**SP, **I**SP, **D**IP.
- **S — "One class, one job."**
- **O — "Extend, don't edit."** (Add classes, not `case`s.)
- **L — "A subtype must keep the base's promises."**
- **I — "No fat interfaces; give clients only what they use."**
- **D — "Depend on the plug, not the appliance."** (Abstractions, injected.)
- **"DIP is the principle; DI is the trick."**
- **"SOLID buys flexibility; KISS/YAGNI keep the bill reasonable."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** SOLID is five design principles for building software that is **flexible, testable, and resistant to change** by managing dependencies toward **low coupling and high cohesion**. **SRP** gives each class one reason to change (one actor/concern). **OCP** lets you add behavior by adding code (new subclasses/templates) rather than editing stable code — realized via polymorphism or templates. **LSP** demands that subtypes be genuinely substitutable, honoring the base's preconditions, postconditions, and invariants (the Square/Rectangle problem shows conceptual IS-A isn't enough). **ISP** favors small, role-focused interfaces so clients don't depend on methods they don't use. **DIP** says both high- and low-level modules should depend on **abstractions**, with concrete implementations **injected** — the foundation of testability (mocks). C++ can realize OCP/DIP at **runtime** (virtual) or **compile time** (templates/concepts, zero cost). SOLID reduces the cost of change, but must be balanced with **DRY/KISS/YAGNI** — abstract where change is likely, not everywhere.

**Pointer-based recap:**
- → **S — Single Responsibility:** one reason to change; high cohesion; split God classes.
- → **O — Open/Closed:** open for extension, closed for modification; add subclasses/templates, not `switch` cases.
- → **L — Liskov Substitution:** subtypes substitutable; keep base contracts (no stronger preconditions / weaker postconditions / broken invariants). Square/Rectangle = classic violation.
- → **I — Interface Segregation:** small, role-focused interfaces; no fat interfaces forcing unused methods (SRP for interfaces).
- → **D — Dependency Inversion:** depend on **abstractions**, inject concretes; enables mocking/testing. DIP = principle, DI = technique.
- → **Goal:** low coupling + high cohesion; depend on abstractions, not details.
- → **C++ realization:** virtual (runtime, open set) or templates/concepts/CRTP (compile time, zero cost).
- → **Interfaces need virtual destructors.**
- → **Balance with DRY/KISS/YAGNI** — don't over-abstract.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────────── SOLID CHEAT SHEET ──────────────────────────┐
│ S  Single Responsibility  one class → one reason to change (cohesion↑)  │
│ O  Open/Closed            extend by ADDING code, not editing (polymorph)│
│ L  Liskov Substitution    subtypes substitutable; honor base contract   │
│      (no stronger pre / weaker post / broken invariants)               │
│ I  Interface Segregation  small role interfaces; no fat interfaces      │
│ D  Dependency Inversion    depend on ABSTRACTIONS; inject concretes      │
│                                                                        │
│ CLASSIC VIOLATIONS & FIXES:                                            │
│   God class            → SRP: split by responsibility                  │
│   switch(type){...}    → OCP: virtual method / strategy                │
│   Square:Rectangle     → LSP: don't inherit; model separately          │
│   fat IMachine         → ISP: IPrinter/IScanner/IFax                   │
│   hard-coded EmailSender→ DIP: IMessageSender + inject                 │
│                                                                        │
│ GOAL: low coupling + high cohesion; depend on abstractions             │
│ C++: runtime (virtual, open set)  OR  compile-time (templates/concepts) │
│ DIP = principle; Dependency Injection = technique                      │
│ BALANCE with DRY / KISS / YAGNI — abstract for LIKELY change only       │
│ Interfaces → virtual destructor + pure-virtual methods                 │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file        │
└──────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *SRP* → one reason to change.
- *OCP* → extend by adding, not modifying.
- *LSP* → subtypes must honor the base's contract (Square/Rectangle).
- *ISP* → small interfaces; no forced unused methods.
- *DIP* → depend on abstractions; inject dependencies (enables mocks).

---

*End of Chapter 13. Next: [Chapter 14 — References (lvalue, rvalue, forwarding, dangling)](ch14-references.md).*
