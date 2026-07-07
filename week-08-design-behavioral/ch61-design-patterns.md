# Chapter 61 — Design Patterns (GoF Creational / Structural / Behavioral + Concurrency Patterns)

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 30–45 min | **Importance:** 10/10
>
> **Section:** S14 System Design Fundamentals | **Week:** 8 | **Prerequisites:** Ch 60 (LLD), Ch 08 (polymorphism/vtables), Ch 13 (SOLID), Ch 18 (smart pointers), Ch 38–41 (concurrency)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference](#6-syntax-reference)
7. [Worked Examples (Copyable, Compilable)](#7-worked-examples-copyable-compilable)
8. [Step-by-Step Walkthroughs](#8-step-by-step-walkthroughs)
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

- Explain what a **design pattern** is (a named, reusable solution to a recurring design problem) and when *not* to use one.
- Classify the 23 **Gang of Four (GoF)** patterns into **creational**, **structural**, and **behavioral**.
- Implement, in modern compiling C++20, the highest-frequency patterns: **Singleton, Factory Method, Abstract Factory, Builder, Prototype** (creational); **Adapter, Decorator, Facade, Composite, Proxy, Bridge, Flyweight** (structural); **Strategy, Observer, Command, State, Template Method, Iterator, Chain of Responsibility, Visitor** (behavioral).
- Draw a **UML class diagram** for each pattern in ASCII.
- Apply key **concurrency patterns**: thread-safe Singleton, Producer–Consumer, Thread Pool, Monitor Object, Active Object, Future/Promise, Read-Write Lock.
- Recognize each pattern in real C++ libraries (STL, iostreams, smart pointers).
- Pick the right pattern in an interview and justify the trade-off.

---

## 2. Prerequisites

- **Polymorphism & virtual dispatch** (Ch 08) — most patterns rely on an abstract base + overrides.
- **SOLID** (Ch 13) — patterns are SOLID made concrete (Strategy = OCP, most = DIP).
- **Smart pointers** (Ch 18) — ownership of pattern participants.
- **Templates** (Ch 30–33) — CRTP/policy-based static patterns.
- **Concurrency** (Ch 38–41) — threads, mutex, condition variables, futures for concurrency patterns.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Experienced engineers kept solving the *same* design problems ("I need exactly one of these," "I need to add behavior without editing the class," "I need to notify many objects when one changes"). In 1994, the **Gang of Four** catalogued 23 recurring solutions and gave them **names**. The names are the real value: saying *"let's use a Strategy here"* transmits an entire design in two words to any engineer on earth.

### Analogy: recipes vs. cooking

A design pattern is a **recipe**, not a finished dish. A recipe for "risotto" tells you the *technique* (toast rice, add stock gradually, stir); you adapt it to your ingredients. Likewise, "Observer" tells you the technique (subject keeps a list of observers, notifies them on change); you adapt it to your classes. You would never say "always cook risotto" — you cook it *when it fits*. Same with patterns: **apply when the problem matches, never by reflex.**

### Why patterns exist

They (1) give a **shared vocabulary**, (2) encode **battle-tested solutions** so you don't reinvent them, and (3) push you toward **loosely coupled, extensible** designs (they are essentially SOLID applied). The danger is **over-engineering** — wrapping a 3-line problem in five patterns. Interviews test both: *do you know them* and *do you know when to stop.*

---

## 4. Complete Explanation (Theory)

### 4.1 What is a design pattern?

A **design pattern** is a named description of a problem, a general solution, and its consequences. It is language-agnostic but we implement in C++. Each pattern has: **intent**, **participants** (the classes/roles), **collaboration** (how they interact), and **trade-offs**.

### 4.2 The three GoF categories

| Category | Concern | Patterns |
|---|---|---|
| **Creational** | *How objects are created* (decouple construction) | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** | *How objects are composed* (build larger structures) | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** | *How objects interact & distribute responsibility* | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

### 4.3 Creational patterns

**Singleton** — ensure a class has exactly **one instance** with global access. Use for a single logger, config, or connection pool. Danger: hidden global state, hard to test. In C++, the **Meyers Singleton** (a function-local `static`) is thread-safe since C++11 (the standard guarantees the static's initialization is synchronized).

**Factory Method** — define an interface for creating an object but let subclasses decide the concrete class. Decouples client from `new ConcreteX`.

**Abstract Factory** — create **families** of related objects (e.g., a whole "dark theme" widget set) without specifying concrete classes.

**Builder** — construct a complex object **step by step**; separate construction from representation. Great for objects with many optional parameters (avoids telescoping constructors).

**Prototype** — create new objects by **cloning** an existing prototype (`clone()`), useful when construction is expensive or the concrete type is decided at runtime.

### 4.4 Structural patterns

**Adapter** — convert one interface into another the client expects (a "plug converter"). Wraps an incompatible class.

**Decorator** — attach responsibilities to an object **dynamically** by wrapping it in objects that share its interface. Alternative to subclass explosion. (STL: buffered streams wrap raw streams conceptually.)

**Facade** — provide a **simplified unified interface** to a complex subsystem. (A `Compiler.compile()` hiding lexer/parser/codegen.)

**Composite** — treat individual objects and compositions **uniformly** via a common interface (file/folder tree, GUI widget tree).

**Proxy** — a **stand-in** controlling access to another object (lazy loading, access control, remote proxy). `shared_ptr` is arguably a smart-pointer proxy for lifetime.

**Bridge** — decouple an **abstraction** from its **implementation** so they vary independently (shape × rendering API). Prefer composition over a combinatorial class explosion.

**Flyweight** — share fine-grained objects to save memory by separating **intrinsic** (shared) from **extrinsic** (per-use) state (glyphs in a text editor).

### 4.5 Behavioral patterns

**Strategy** — encapsulate interchangeable algorithms behind a common interface; swap at runtime (sorting comparator, pricing rule). Pure OCP.

**Observer** — a **subject** maintains a list of **observers** and notifies them of state changes (pub/sub, GUI events, `std::signal`-like systems).

**Command** — encapsulate a request as an object (enables undo/redo, queuing, logging). A `std::function<void()>` is a lightweight command.

**State** — let an object change behavior when its internal **state** changes; each state is a class (vending machine, TCP connection states).

**Template Method** — define the **skeleton** of an algorithm in a base method, deferring steps to overrides (base calls virtual hooks).

**Iterator** — sequentially access elements without exposing the underlying representation (STL iterators are the canonical example).

**Chain of Responsibility** — pass a request along a chain of handlers until one handles it (middleware, event bubbling, logging levels).

**Visitor** — separate an algorithm from the object structure it operates on, adding new operations without editing the elements (AST traversal).

**Mediator / Memento / Interpreter** — coordinate objects centrally / snapshot & restore state / evaluate a grammar (lower frequency; know the intent).

### 4.6 Concurrency patterns (C++-specific, high value)

- **Thread-safe Singleton** — Meyers singleton (C++11 magic statics) or `std::call_once` + `std::once_flag`.
- **Producer–Consumer** — a bounded buffer with a mutex + condition variables; producers push, consumers pop.
- **Thread Pool** — a fixed set of worker threads pulling tasks from a queue (avoids thread-creation cost).
- **Monitor Object** — an object whose methods are mutually exclusive (mutex inside the class).
- **Active Object** — decouple method invocation from execution; calls become tasks run on the object's own thread (returns a `future`).
- **Future/Promise** — represent a value that will be available later (`std::future`/`std::promise`, `std::async`).
- **Read-Write Lock** — many readers or one writer (`std::shared_mutex`).

### 4.7 Anti-patterns & when NOT to use patterns

- **Singleton abuse** → global state, untestable code. Prefer dependency injection.
- **Pattern soup** → forcing five patterns onto a small problem.
- **Speculative generality** → building for flexibility you don't need (YAGNI).

**Rule:** reach for a pattern when a real force pushes you there (change, duplication, coupling), not preemptively.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Strategy

```text
        ┌────────────┐        uses         ┌──────────────────┐
        │  Context   │ ─────────────────▶ │ Strategy (iface)  │
        │ - strat*   │                     │ + execute() = 0   │
        │ + run()    │                     └──────────────────┘
        └────────────┘                              △
                                          ┌──────────┴──────────┐
                                   ┌──────────────┐    ┌──────────────┐
                                   │ StrategyA    │    │ StrategyB    │
                                   │ + execute()  │    │ + execute()  │
                                   └──────────────┘    └──────────────┘
```

### 5.2 Observer

```text
   ┌────────────────┐   notifies    ┌──────────────────┐
   │    Subject      │──────────────▶│ Observer (iface)  │
   │ - observers[]   │◀───register───│ + update(state)=0 │
   │ + attach(o)     │               └──────────────────┘
   │ + notify()      │                        △
   └────────────────┘             ┌───────────┴───────────┐
                            ┌──────────────┐        ┌──────────────┐
                            │ ConcreteObsA │        │ ConcreteObsB │
                            └──────────────┘        └──────────────┘
```

### 5.3 Decorator

```text
        ┌──────────────────┐
        │ Component (iface) │◀───────────────┐ wraps (has-a Component)
        │ + op() = 0        │                │
        └──────────────────┘                │
                 △                            │
      ┌──────────┴────────────┐               │
┌──────────────┐      ┌──────────────────┐    │
│ ConcreteComp │      │ Decorator (abs)   │◆───┘
│ + op()       │      │ - inner: Component│
└──────────────┘      │ + op()            │
                      └──────────────────┘
                               △
                   ┌───────────┴───────────┐
            ┌──────────────┐        ┌──────────────┐
            │ MilkDecorator│        │ SugarDecorator│
            └──────────────┘        └──────────────┘
```

### 5.4 Factory Method

```text
   ┌───────────────┐  creates  ┌──────────────┐
   │ Creator (abs) │──────────▶│ Product(iface)│
   │ +create()=0   │           │ + use() = 0   │
   │ +operation()  │           └──────────────┘
   └───────────────┘                  △
          △                 ┌──────────┴──────────┐
   ┌──────────────┐   ┌──────────────┐    ┌──────────────┐
   │ ConcreteCreat│   │ ProductA     │    │ ProductB     │
   │ +create()    │──▶│              │    │              │
   └──────────────┘   └──────────────┘    └──────────────┘
```

### 5.5 Producer–Consumer (concurrency)

```text
   Producers                Bounded Buffer                 Consumers
   ┌────────┐  push  ┌───────────────────────────┐  pop  ┌────────┐
   │ P1  P2 │──────▶ │ [ ][ ][x][x][x][ ][ ] queue│ ─────▶│ C1  C2 │
   └────────┘        │  mutex + notFull + notEmpty │       └────────┘
                     └───────────────────────────┘
   push blocks when full (wait notFull); pop blocks when empty (wait notEmpty)
```

---

## 6. Syntax Reference

```cpp
// Meyers Singleton (thread-safe since C++11)
class Config {
public:
    static Config& instance() { static Config c; return c; }   // magic static
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
private:
    Config() = default;
};

// Strategy via std::function (lightweight)
std::function<int(int,int)> op = [](int a, int b){ return a + b; };

// Prototype clone signature
struct Shape { virtual std::unique_ptr<Shape> clone() const = 0; virtual ~Shape()=default; };

// call_once for one-time init
std::once_flag flag;
std::call_once(flag, []{ /* init */ });

// shared_mutex read/write lock (C++17)
std::shared_mutex m;
{ std::shared_lock r(m); }   // many readers
{ std::unique_lock w(m); }   // one writer
```

---

## 7. Worked Examples (Copyable, Compilable)

### 7.1 Creational bundle: Singleton + Factory Method + Builder

```cpp
// file: creational.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic creational.cpp -o creational && ./creational
#include <iostream>
#include <memory>
#include <string>

// ---- Singleton (Meyers, thread-safe) ----
class Logger {
public:
    static Logger& instance() { static Logger l; return l; }
    void log(const std::string& m) { std::cout << "[log] " << m << '\n'; }
    Logger(const Logger&) = delete;
    Logger& operator=(const Logger&) = delete;
private:
    Logger() = default;
};

// ---- Factory Method ----
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;
    virtual std::string name() const = 0;
};
class Circle : public Shape {
    double r_;
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.14159265 * r_ * r_; }
    std::string name() const override { return "Circle"; }
};
class Square : public Shape {
    double s_;
public:
    explicit Square(double s) : s_(s) {}
    double area() const override { return s_ * s_; }
    std::string name() const override { return "Square"; }
};
class ShapeFactory {
public:
    static std::unique_ptr<Shape> create(const std::string& type, double dim) {
        if (type == "circle") return std::make_unique<Circle>(dim);
        if (type == "square") return std::make_unique<Square>(dim);
        return nullptr;
    }
};

// ---- Builder ----
class Pizza {
public:
    std::string size = "medium";
    bool cheese = false, pepperoni = false, mushroom = false;
    void print() const {
        std::cout << "Pizza(" << size
                  << (cheese ? ", cheese" : "")
                  << (pepperoni ? ", pepperoni" : "")
                  << (mushroom ? ", mushroom" : "") << ")\n";
    }
};
class PizzaBuilder {
    Pizza p_;
public:
    PizzaBuilder& setSize(std::string s) { p_.size = std::move(s); return *this; }
    PizzaBuilder& addCheese()    { p_.cheese = true; return *this; }
    PizzaBuilder& addPepperoni() { p_.pepperoni = true; return *this; }
    PizzaBuilder& addMushroom()  { p_.mushroom = true; return *this; }
    Pizza build() { return p_; }
};

int main() {
    Logger::instance().log("app start");

    auto s = ShapeFactory::create("circle", 2.0);
    std::cout << s->name() << " area=" << s->area() << '\n';

    Pizza pizza = PizzaBuilder().setSize("large").addCheese().addPepperoni().build();
    pizza.print();
    return 0;
}
```

Expected output:

```text
[log] app start
Circle area=12.5664
Pizza(large, cheese, pepperoni)
```

### 7.2 Structural: Decorator + Adapter + Facade

```cpp
// file: structural.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic structural.cpp -o structural && ./structural
#include <iostream>
#include <memory>
#include <string>

// ---- Decorator: coffee with add-ons ----
class Beverage {
public:
    virtual ~Beverage() = default;
    virtual std::string desc() const = 0;
    virtual double cost() const = 0;
};
class Espresso : public Beverage {
public:
    std::string desc() const override { return "Espresso"; }
    double cost() const override { return 2.0; }
};
class AddOn : public Beverage {           // abstract decorator
protected:
    std::unique_ptr<Beverage> inner_;
public:
    explicit AddOn(std::unique_ptr<Beverage> b) : inner_(std::move(b)) {}
};
class Milk : public AddOn {
public:
    using AddOn::AddOn;
    std::string desc() const override { return inner_->desc() + " + Milk"; }
    double cost() const override { return inner_->cost() + 0.5; }
};
class Sugar : public AddOn {
public:
    using AddOn::AddOn;
    std::string desc() const override { return inner_->desc() + " + Sugar"; }
    double cost() const override { return inner_->cost() + 0.25; }
};

// ---- Adapter: legacy printer -> modern interface ----
class LegacyPrinter { public: void printUpper(const std::string& s) { for (char c : s) std::cout << char(std::toupper(c)); std::cout << '\n'; } };
class IWriter { public: virtual ~IWriter() = default; virtual void write(const std::string&) = 0; };
class PrinterAdapter : public IWriter {
    LegacyPrinter legacy_;
public:
    void write(const std::string& s) override { legacy_.printUpper(s); }
};

// ---- Facade: hide subsystem ----
class CPU    { public: void freeze(){} void jump(long){} void execute(){ std::cout << "CPU executing\n"; } };
class Memory { public: void load(long, const std::string&){ std::cout << "Memory loaded\n"; } };
class ComputerFacade {
    CPU cpu_; Memory mem_;
public:
    void start() { cpu_.freeze(); mem_.load(0, "OS"); cpu_.jump(0); cpu_.execute(); }
};

int main() {
    std::unique_ptr<Beverage> drink =
        std::make_unique<Sugar>(std::make_unique<Milk>(std::make_unique<Espresso>()));
    std::cout << drink->desc() << " = $" << drink->cost() << '\n';

    std::unique_ptr<IWriter> w = std::make_unique<PrinterAdapter>();
    w->write("hello");

    ComputerFacade().start();
    return 0;
}
```

Expected output:

```text
Espresso + Milk + Sugar = $2.75
HELLO
Memory loaded
CPU executing
```

### 7.3 Behavioral: Observer + State + Command

```cpp
// file: behavioral.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic behavioral.cpp -o behavioral && ./behavioral
#include <functional>
#include <iostream>
#include <memory>
#include <string>
#include <vector>

// ---- Observer ----
class Observer { public: virtual ~Observer() = default; virtual void update(int v) = 0; };
class Subject {
    std::vector<Observer*> obs_;   // non-owning: observers outlive notifications
    int value_ = 0;
public:
    void attach(Observer* o) { obs_.push_back(o); }
    void setValue(int v) { value_ = v; for (auto* o : obs_) o->update(value_); }
};
class Display : public Observer {
    std::string tag_;
public:
    explicit Display(std::string t) : tag_(std::move(t)) {}
    void update(int v) override { std::cout << tag_ << " sees " << v << '\n'; }
};

// ---- State (traffic light) ----
class TrafficLight;
class LightState {
public:
    virtual ~LightState() = default;
    virtual void next(TrafficLight& ctx) = 0;
    virtual std::string name() const = 0;
};
class TrafficLight {
    std::unique_ptr<LightState> state_;
public:
    explicit TrafficLight(std::unique_ptr<LightState> s) : state_(std::move(s)) {}
    void setState(std::unique_ptr<LightState> s) { state_ = std::move(s); }
    void advance() { state_->next(*this); }
    std::string current() const { return state_->name(); }
};
class RedState; class GreenState; class YellowState;
class GreenState : public LightState { public: void next(TrafficLight& c) override; std::string name() const override { return "GREEN"; } };
class YellowState: public LightState { public: void next(TrafficLight& c) override; std::string name() const override { return "YELLOW"; } };
class RedState   : public LightState { public: void next(TrafficLight& c) override; std::string name() const override { return "RED"; } };
void RedState::next(TrafficLight& c)    { c.setState(std::make_unique<GreenState>()); }
void GreenState::next(TrafficLight& c)  { c.setState(std::make_unique<YellowState>()); }
void YellowState::next(TrafficLight& c) { c.setState(std::make_unique<RedState>()); }

// ---- Command (undoable) ----
struct Command { std::function<void()> exec; std::function<void()> undo; };

int main() {
    // Observer
    Subject subj;
    Display d1("Phone"), d2("Web");
    subj.attach(&d1); subj.attach(&d2);
    subj.setValue(42);

    // State
    TrafficLight light(std::make_unique<RedState>());
    for (int i = 0; i < 4; ++i) { std::cout << "Light: " << light.current() << '\n'; light.advance(); }

    // Command with undo
    int account = 100;
    Command deposit{ [&]{ account += 50; }, [&]{ account -= 50; } };
    deposit.exec(); std::cout << "After deposit: " << account << '\n';
    deposit.undo(); std::cout << "After undo:    " << account << '\n';
    return 0;
}
```

Expected output:

```text
Phone sees 42
Web sees 42
Light: RED
Light: GREEN
Light: YELLOW
Light: RED
After deposit: 150
After undo:    100
```

### 7.4 Concurrency: thread-safe Singleton + Producer–Consumer + Thread Pool

```cpp
// file: concurrency_patterns.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread concurrency_patterns.cpp -o cp && ./cp
#include <condition_variable>
#include <functional>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>
#include <vector>

// ---- Producer/Consumer bounded buffer (Monitor Object) ----
template <typename T>
class BoundedBuffer {
    std::queue<T> q_;
    size_t cap_;
    std::mutex m_;
    std::condition_variable notFull_, notEmpty_;
public:
    explicit BoundedBuffer(size_t cap) : cap_(cap) {}
    void push(T v) {
        std::unique_lock lk(m_);
        notFull_.wait(lk, [&]{ return q_.size() < cap_; });
        q_.push(std::move(v));
        notEmpty_.notify_one();
    }
    T pop() {
        std::unique_lock lk(m_);
        notEmpty_.wait(lk, [&]{ return !q_.empty(); });
        T v = std::move(q_.front()); q_.pop();
        notFull_.notify_one();
        return v;
    }
};

// ---- Thread Pool ----
class ThreadPool {
    std::vector<std::thread> workers_;
    std::queue<std::function<void()>> tasks_;
    std::mutex m_;
    std::condition_variable cv_;
    bool stop_ = false;
public:
    explicit ThreadPool(size_t n) {
        for (size_t i = 0; i < n; ++i)
            workers_.emplace_back([this]{
                for (;;) {
                    std::function<void()> task;
                    {
                        std::unique_lock lk(m_);
                        cv_.wait(lk, [this]{ return stop_ || !tasks_.empty(); });
                        if (stop_ && tasks_.empty()) return;
                        task = std::move(tasks_.front()); tasks_.pop();
                    }
                    task();
                }
            });
    }
    void submit(std::function<void()> f) {
        { std::scoped_lock lk(m_); tasks_.push(std::move(f)); }
        cv_.notify_one();
    }
    ~ThreadPool() {
        { std::scoped_lock lk(m_); stop_ = true; }
        cv_.notify_all();
        for (auto& w : workers_) w.join();
    }
};

int main() {
    std::atomic<int> sum{0};
    {
        ThreadPool pool(4);
        for (int i = 1; i <= 100; ++i)
            pool.submit([i, &sum]{ sum += i; });
    } // pool dtor joins all workers -> all tasks done
    std::cout << "sum 1..100 = " << sum.load() << '\n';

    // Producer/consumer demo
    BoundedBuffer<int> buf(4);
    std::thread prod([&]{ for (int i = 1; i <= 5; ++i) buf.push(i); buf.push(-1); });
    std::thread cons([&]{ int x; while ((x = buf.pop()) != -1) std::cout << "consumed " << x << '\n'; });
    prod.join(); cons.join();
    return 0;
}
```

Expected output (thread-pool sum is deterministic; consumed order is deterministic here because a single producer/consumer pair preserves FIFO):

```text
sum 1..100 = 5050
consumed 1
consumed 2
consumed 3
consumed 4
consumed 5
```

---

## 8. Step-by-Step Walkthroughs

### 8.1 Decorator wrapping trace (§7.2)

`make_unique<Sugar>(make_unique<Milk>(make_unique<Espresso>()))` builds a chain:
```text
Sugar.inner_ -> Milk.inner_ -> Espresso
```
- `drink->cost()` calls `Sugar::cost()` → `inner_->cost() + 0.25`.
- `inner_` is `Milk`, so `Milk::cost()` → `inner_->cost() + 0.5`.
- `inner_` is `Espresso` → `2.0`.
- Unwinds: `2.0 + 0.5 = 2.5`, then `2.5 + 0.25 = 2.75`.
- `desc()` unwinds symmetrically: `"Espresso" + " + Milk" + " + Sugar"`.

The key insight: each decorator **has-a** component and **is-a** component, so wrappers nest arbitrarily without touching `Espresso`.

### 8.2 State machine trace (§7.3)

Start in `RedState`. Loop prints then `advance()` calls `state_->next(*this)`:
1. print RED → next → GreenState.
2. print GREEN → next → YellowState.
3. print YELLOW → next → RedState.
4. print RED (loop ends).

Behavior changes by swapping the state object — no `if/switch` on an enum. Adding a new state = new class (OCP).

### 8.3 Thread pool lifecycle (§7.4)

1. Constructor spawns 4 workers; each loops waiting on `cv_`.
2. `submit` locks, pushes a task, notifies one worker.
3. A worker wakes, pops a task under lock, releases lock, runs it (so tasks run concurrently).
4. Destructor sets `stop_`, notifies all; workers drain the queue then return; `join()` waits for them.
5. Because the pool's scope closes before we print `sum`, all 100 `sum += i` have completed → 5050. `sum` is `std::atomic` so the increments don't race.

---

## 9. Legacy C++ vs Modern C++

| Pattern aspect | Legacy (C++98/03) | Modern (C++17/20) |
|---|---|---|
| Singleton thread-safety | double-checked locking (subtly broken pre-C++11) | Meyers magic static / `call_once` |
| Object ownership in patterns | raw `new`/`delete`, manual cleanup | `unique_ptr`/`shared_ptr` |
| Strategy/Command | function pointers / functor classes | `std::function` + lambdas |
| Iterator | hand-written iterator classes | range-based `for`, ranges/views |
| Prototype clone | raw `Base* clone()` | `unique_ptr<Base> clone()` (covariant-ish via smart ptr) |
| Observer callbacks | virtual `update()` only | `std::function` callbacks, `weak_ptr` to avoid dangling |
| Concurrency | pthreads, manual mutexes | `std::thread`, `scoped_lock`, `shared_mutex`, `future` |

---

## 10. Cross-Language Comparison

| Pattern | C++ | Java | Rust | Python |
|---|---|---|---|---|
| Singleton | Meyers static | `enum`/holder idiom | `once_cell`/`lazy_static` | module-level object |
| Strategy | interface / `std::function` | interface / lambda | trait object / `fn` | first-class functions |
| Observer | virtual `update` / signals | `Observable`/listeners | channels / callbacks | callbacks / `Observable` libs |
| Iterator | STL iterators (built-in) | `Iterator` | `Iterator` trait | `__iter__`/generators |
| Decorator | wrap via composition | wrapping classes | wrapper structs | `@decorator` syntax (functions) |
| Factory | virtual create / templates | factory classes | enum + match / builder | class methods / functions |
| Command | `std::function` | `Runnable`/functional iface | closures `Box<dyn Fn>` | callables |

**Note:** many "patterns" that need boilerplate in Java are one-liners in languages with first-class functions (Strategy/Command = a lambda). C++ sits in between: use `std::function`/lambdas for behavioral patterns, classes for the rest.

---

## 11. Compiler Behavior & Memory Implications

- **Virtual-based patterns** (Strategy, Observer, State, Decorator) add a **vptr** per object and cost an indirect call per virtual invocation (a load + indirect branch; usually well-predicted).
- **`std::function`** may **heap-allocate** for large captures (small-buffer optimization stores small callables inline, typically ≤ ~16 bytes). A Strategy via `std::function` can therefore allocate; a Strategy via a stateless virtual class does not.
- **Meyers Singleton** compiles to a guard variable check (an atomic-acquire load in the fast path after first init) — nearly free after initialization.
- **Decorator chains** are a linked list of heap objects; each `op()` is a virtual call down the chain → pointer-chasing, poor locality for deep chains.
- **Thread pool / producer-consumer** cost = mutex lock/unlock (a few tens of ns uncontended) + condition-variable wakeups (syscall on contention).
- **Flyweight** trades a lookup (map/pool) for large memory savings when many objects share intrinsic state.

---

## 12. Performance Considerations

- Prefer **static polymorphism** (templates/CRTP/policy) over virtual dispatch in hot paths — it inlines and erases the vtable cost. Use runtime patterns for **flexibility on the control plane**, not the data plane.
- **`std::function` in tight loops** can allocate and defeats inlining; consider a template parameter or a plain function pointer.
- **Singletons** create a synchronization point and hidden contention if they hold locks; keep them stateless or lock-free where possible.
- **Thread pool sizing:** ~= number of hardware threads for CPU-bound work; more for I/O-bound. Measure.
- **Observer** notifications are O(observers); watch for accidental O(n²) update storms.
- Always **measure** before replacing a clean pattern with a "faster" hand-rolled version.

---

## 13. Common Mistakes

- **Singleton everywhere** → global mutable state, untestable. Prefer injecting dependencies.
- **Forgetting virtual destructor** on pattern base classes → UB on `delete base`.
- **Decorator/Adapter owning what it shouldn't** (or dangling when it should own). Decide ownership explicitly.
- **Observer dangling pointers**: an observer is destroyed but still registered → crash on notify. Fix: detach in destructor or use `weak_ptr`.
- **State pattern with a giant `switch`** instead of state classes — that's not the State pattern, it's the thing it replaces.
- **`std::function` cost** ignored in hot loops.
- **Double-checked locking** hand-rolled pre-C++11 style — use magic statics / `call_once`.
- **Pattern for its own sake** — using Abstract Factory when a simple function would do.
- **Thread pool destructor not joining** → detached threads touch freed state → UB.

---

## 14. Best Practices & Coding Standards

- Use patterns to **satisfy a real force** (change, coupling, duplication), then **name them** in comments/discussion.
- Prefer **composition + interfaces** (Strategy, Decorator, Bridge) over deep inheritance.
- Prefer **`unique_ptr`** ownership; **non-owning raw pointers/`weak_ptr`** for observers.
- For behavioral patterns, prefer **`std::function`/lambdas** unless you need class-based extension.
- Make Singletons **thread-safe by construction** (Meyers) and **deletable copy/move**.
- For concurrency: use **RAII locks** (`scoped_lock`, `unique_lock`), **condition-variable predicates** (the lambda form), and **join** all threads.
- Follow Core Guidelines: C.35 (virtual dtor), CP.20+ (prefer RAII locks), F.50/F.51 (use lambdas/`function` for callbacks).

---

## 15. Interview Expectations & Real Industry Usage

**Interviewers probe:**
- Can you **name** the right pattern for a scenario and **justify** it?
- Can you **implement** Strategy/Observer/Factory/Singleton from memory in clean C++?
- Do you know **trade-offs** (Singleton downsides, Decorator vs subclassing, virtual cost)?
- Can you spot patterns in the **STL** (iterators, allocators as policy, `std::function` as Command/Strategy)?
- For senior roles: **concurrency patterns** (thread pool, producer-consumer) implemented correctly.

**Real usage:** Strategy for pluggable pricing/ranking; Observer for event systems and reactive UI; Factory/Abstract Factory for cross-platform object creation; Decorator for I/O streams and middleware; Command for undo/redo and task queues; State for protocol/connection state machines; Thread Pool in virtually every server. Recognizing them speeds up reading large codebases.

---

## 16. FAQs

- **Q:** Is Singleton an anti-pattern?
  **A:** It's overused. It introduces global state and hurts testability. It's fine for genuinely single resources (logging), but prefer dependency injection so tests can substitute a fake.

- **Q:** Strategy vs State — they look identical.
  **A:** Structurally similar (both delegate to an interface). **Strategy** = client picks an algorithm; strategies don't know about each other. **State** = the object transitions between states, and states often trigger the next state. Intent differs.

- **Q:** Factory Method vs Abstract Factory?
  **A:** Factory Method creates **one** product via a subclass hook. Abstract Factory creates **families** of related products through a factory object.

- **Q:** When Decorator vs inheritance?
  **A:** Decorator when combinations multiply (cheese × sugar × milk...) — subclassing every combination explodes. Decorator composes them at runtime.

- **Q:** Is `std::function` a pattern?
  **A:** It's the vehicle for Command/Strategy in modern C++ — a type-erased callable. It captures state (like a functor) and can be stored, queued, and invoked later.

- **Q:** How is a thread-safe Singleton implemented in C++?
  **A:** Meyers Singleton: `static T instance; return instance;` inside a function. C++11 guarantees thread-safe initialization of function-local statics ("magic statics").

- **Q:** Do I need all 23 patterns?
  **A:** No. Master ~10 (the ones implemented here). Know the *intent* of the rest so you can name them.

- **Q:** Pattern vs anti-pattern line?
  **A:** If the pattern removes a real pain (coupling/duplication/rigidity), it's good. If it adds indirection with no current need, it's over-engineering (YAGNI).

---

## 17. Exercises

### 17.1 Multiple Choice (20)

1. Which category does Builder belong to? A) creational B) structural C) behavioral D) concurrency
2. The Meyers Singleton relies on: A) DCLP B) thread-safe function-local statics C) `mutex` always D) `atomic`
3. Which pattern adds behavior by wrapping? A) Adapter B) Decorator C) Facade D) Proxy
4. Which converts an incompatible interface? A) Adapter B) Bridge C) Composite D) Visitor
5. STL iterators are an example of which pattern? A) Strategy B) Iterator C) Visitor D) State
6. Strategy primarily supports which SOLID principle? A) SRP B) OCP C) LSP D) ISP
7. Observer's subject holds observers usually as: A) owning `unique_ptr` B) non-owning pointers/weak_ptr C) values D) globals
8. Which creates families of related objects? A) Factory Method B) Abstract Factory C) Prototype D) Builder
9. Prototype creates objects by: A) new B) cloning C) reflection D) static factory
10. Facade provides: A) one instance B) a simplified subsystem interface C) undo D) iteration
11. Command commonly enables: A) cloning B) undo/redo & queuing C) singletons D) adaptation
12. Which pattern lets an object change behavior with internal state? A) Strategy B) State C) Mediator D) Memento
13. Composite lets you treat: A) one interface as many B) individual & groups uniformly C) remote as local D) many as one instance
14. Proxy is used for: A) lazy load/access control B) undo C) iteration D) cloning
15. Bridge decouples: A) creation from use B) abstraction from implementation C) subject from observer D) request from handler
16. Flyweight saves memory by sharing: A) extrinsic state B) intrinsic state C) vtables D) locks
17. A thread pool's main benefit: A) fewer bugs B) reuse threads / avoid creation cost C) less memory always D) no locks
18. `std::shared_mutex` allows: A) one reader one writer B) many readers or one writer C) many writers D) none
19. Chain of Responsibility passes a request: A) to all handlers B) along handlers until one handles it C) to a singleton D) to observers
20. Visitor's key benefit: A) add new element types easily B) add new operations without editing elements C) fewer classes D) thread safety

### 17.2 Output Prediction (10)

1. §7.1: what does `ShapeFactory::create("circle", 2.0)->area()` print (approx)?
2. §7.1: output of the Pizza builder line.
3. §7.2: `drink->cost()` value.
4. §7.2: `drink->desc()` string.
5. §7.2: adapter output for `"hello"`.
6. §7.3: the four printed light states in order.
7. §7.3: account values after deposit then undo.
8. §7.4: value of `sum 1..100`.
9. If two `Logger::instance()` calls compared with `&`, are they equal? (Yes/No)
10. §7.4: order of "consumed" lines for the single producer/consumer.

### 17.3 Debugging (10)

1. Singleton with a public constructor — instances can be created freely. Fix.
2. `class Base{~Base(){}};` used as decorator base — missing `virtual`. Fix.
3. Observer stored as raw pointer; observer destroyed but not detached → crash. Fix.
4. Decorator that copies the inner by value causing slicing (`Beverage inner_;`). Fix to `unique_ptr`.
5. Thread pool destructor forgets to `notify_all()` → workers hang forever. Fix.
6. Producer/consumer uses `if` instead of `while`/predicate on the CV wait → spurious wakeup bug. Fix.
7. Double-checked locking with a plain `bool` flag (data race). Fix with `call_once`.
8. Strategy stored as `std::function` but never checked for empty → calling empty `function` throws `bad_function_call`. Fix.
9. State machine uses an `int state` + giant switch and leaks on transition. Refactor to State classes.
10. Factory returns raw `new` pointers that callers leak. Fix to `unique_ptr`.

### 17.4 Coding (10)

1. Implement **Abstract Factory** for a GUI toolkit (`Button`, `Checkbox`) with `WinFactory` and `MacFactory`.
2. Implement **Prototype**: a `Shape` hierarchy with `clone()` and a registry that clones by name.
3. Implement **Composite**: a file-system tree (`File`, `Directory`) computing total size.
4. Implement **Proxy**: a `LazyImage` that loads only on first `display()`.
5. Implement **Template Method**: a `Game` base with `initialize/startPlay/endPlay` hooks and two games.
6. Implement **Chain of Responsibility**: a logger chain (INFO→DEBUG→ERROR) that handles by level.
7. Implement **Iterator**: a custom `Range` type usable in range-based `for`.
8. Implement **Bridge**: `Shape` (Circle/Square) × `Renderer` (Vector/Raster).
9. Implement **Read-Write lock** demo with `std::shared_mutex`: many readers, one writer.
10. Implement **Active Object**: a counter whose `increment()` returns a `std::future<int>` executed on its own worker thread.

### 17.5 Advanced Coding (5)

1. Build an **event system** combining Observer + Command: subscribers register `std::function` handlers; publishing enqueues commands processed by a thread pool.
2. Implement a **Visitor** over an expression AST (`Num`, `Add`, `Mul`) with two visitors: an evaluator and a pretty-printer; prove adding a new operation needs no element edits.
3. Implement a **generic thread pool returning `std::future<T>`** via `std::packaged_task`, and use it to parallelize computing squares 1..8, collecting results in order.
4. Implement a **State-based TCP-like connection** (`Closed`, `Listen`, `Established`, `Closed`) with events `open/send/close`, printing legal/illegal transitions.
5. Implement a **decorator + strategy** combo: a data pipeline where each stage (Compress, Encrypt) is a decorator and the compression algorithm is a swappable Strategy.

### 17.6 Scenario-Based & Company Questions

1. **Amazon:** "You need pluggable shipping-cost calculators." Which pattern and why? Sketch it.
2. **Google:** "Design a logging library used across the company." Singleton vs injection — argue both; how do you make it testable?
3. **Meta:** "A UI reacts to a data model changing." Which pattern? How do you avoid dangling observers?
4. **Microsoft:** "Implement undo/redo in an editor." Which pattern; how do you store history?
5. **NVIDIA/HFT:** "You're told virtual dispatch is too slow in the hot path." How do you keep the pattern's flexibility while removing the cost? (CRTP/policy/`if constexpr`.)
6. **Bloomberg:** "Cross-platform object creation for widgets." Factory Method vs Abstract Factory — pick and justify.

### 17.7 Answer Key

**MCQ:** 1-A, 2-B, 3-B, 4-A, 5-B, 6-B, 7-B, 8-B, 9-B, 10-B, 11-B, 12-B, 13-B, 14-A, 15-B, 16-B, 17-B, 18-B, 19-B, 20-B.

**Output Prediction:**
1. ≈ **12.5664**.
2. `Pizza(large, cheese, pepperoni)`.
3. **2.75**.
4. `Espresso + Milk + Sugar`.
5. `HELLO`.
6. `RED, GREEN, YELLOW, RED`.
7. **150** then **100**.
8. **5050**.
9. **Yes** — same address (one instance).
10. `consumed 1..5` in order (single producer/consumer FIFO).

**Debugging:**
1. Make constructor `private` and delete copy/assignment; expose `instance()`.
2. `virtual ~Base() = default;`.
3. Detach in observer destructor, or store `weak_ptr`/register/unregister.
4. Store `std::unique_ptr<Beverage> inner_;` to keep polymorphism (no slicing).
5. Add `cv_.notify_all()` in destructor after setting `stop_`.
6. Use `cv.wait(lk, predicate)` (loops internally) or a `while` loop.
7. Replace with `std::call_once`/`std::once_flag` or a Meyers static.
8. Check `if (fn) fn();` or ensure it's always assigned.
9. Replace with `State` interface + concrete state classes managed by `unique_ptr`.
10. Return `std::unique_ptr<Product>` from the factory.

**Coding & Advanced:** Reference solutions mirror §7 structure. Rubric: correct pattern participants and roles; compiles clean under `-Wall -Wextra -Wpedantic`; ownership via smart pointers; a `main` demonstrating the pattern's benefit (e.g., **17.5 #2 Visitor**: adding a `LatexPrinter` visitor must require zero edits to `Num/Add/Mul`, proving the Open-Closed benefit; **17.5 #3**: `std::packaged_task<T()>` pushed to the queue, `future` returned to caller, results gathered as `{1,4,9,16,25,36,49,64}`).

**Scenario answers (sketch):**
1. **Strategy** — `IShippingCalculator` interface, concrete calculators, injected into the checkout; add new carriers without editing checkout (OCP).
2. Provide a Singleton *facade* for convenience but back it by an injectable interface; tests substitute a `MockSink`. Discuss global-state downsides.
3. **Observer** with `weak_ptr` observers (or explicit detach in dtor) to avoid dangling; batch notifications to avoid update storms.
4. **Command** pattern: each edit is a command with `execute`/`undo`; keep two stacks (undo/redo).
5. Keep the interface but use **CRTP/policy** (`template<class Impl>`), `if constexpr`, or `final` to devirtualize; benchmark to confirm.
6. **Abstract Factory** if you create *families* (button+checkbox+menu per OS); Factory Method if it's a single product type per subclass.

---

## 18. Memory Tricks

- **Categories:** **"CSB"** — **C**reational (make), **S**tructural (compose), **B**ehavioral (interact).
- **Creational 5:** **"SF-ABP"** — **S**ingleton, **F**actory Method, **A**bstract Factory, **B**uilder, **P**rototype.
- **Strategy vs State:** *Strategy = you choose the algorithm; State = the object changes itself.*
- **Decorator = gift wrap:** same box (interface), more layers, added value.
- **Facade = front desk:** one simple counter hiding a complex back office.
- **Observer = newsletter:** subscribe once, get every update.
- **Singleton = the one ring.** (Powerful, but global state corrupts — use sparingly.)

---

## 19. Summary + Pointer-Based Recap

Design patterns are named, reusable solutions to recurring design problems, split into creational (object creation), structural (object composition), and behavioral (object interaction), plus a vital set of concurrency patterns. They are SOLID made concrete: Strategy and most others realize OCP/DIP by programming to interfaces. In modern C++, behavioral patterns often collapse to `std::function` + lambdas, ownership is expressed with smart pointers, and Singletons are made safe by Meyers magic statics. The craft is choosing the right pattern for a real force and avoiding pattern soup / over-engineering.

**Pointer-based recap:**
- Pattern = named problem + solution + trade-offs; apply on demand, not reflexively.
- Creational: Singleton, Factory Method, Abstract Factory, Builder, Prototype.
- Structural: Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy.
- Behavioral: Strategy, Observer, Command, State, Template Method, Iterator, Chain of Responsibility, Visitor, Mediator, Memento, Interpreter.
- Concurrency: thread-safe Singleton, Producer–Consumer, Thread Pool, Monitor, Active Object, Future/Promise, RW-lock.
- Modern C++: `std::function`/lambdas for Strategy/Command; `unique_ptr` ownership; Meyers Singleton; `shared_mutex` for RW.
- Watch trade-offs: virtual cost, `std::function` allocation, Singleton global state, dangling observers.

---

## 20. Revision Notes + Cheat Sheet

```text
DESIGN PATTERNS ONE-SCREEN CHEAT SHEET
──────────────────────────────────────────────────────────
CREATIONAL (make objects)
  Singleton      one instance         -> Meyers static
  Factory Method subclass picks type  -> virtual create()
  Abstract Fact. families of products -> factory object
  Builder        step-by-step build   -> fluent setters
  Prototype      clone existing       -> virtual clone()
STRUCTURAL (compose objects)
  Adapter   convert interface     Decorator wrap+add behavior
  Facade    simplify subsystem    Composite tree, uniform
  Proxy     control access        Bridge   split abstr/impl
  Flyweight share intrinsic state
BEHAVIORAL (interaction)
  Strategy  swap algorithm        Observer  notify list
  Command   request as object     State     behavior by state
  Template  skeleton + hooks      Iterator  traverse
  Chain     handlers in line      Visitor   op w/o edit elems
CONCURRENCY
  Thread-safe Singleton (magic static / call_once)
  Producer-Consumer (mutex + 2 condvars, bounded buffer)
  Thread Pool (worker threads pull tasks from queue)
  Monitor Object (mutex inside class), Active Object (future)
  Future/Promise (std::async), RW-lock (shared_mutex)
DECISIONS
  behavior varies at runtime? -> Strategy
  add behavior w/o subclass explosion? -> Decorator
  one↔many notify? -> Observer   undo/redo/queue? -> Command
  interface mismatch? -> Adapter  simplify API? -> Facade
PITFALLS: Singleton global state; missing virtual dtor;
  std::function alloc in hot loops; dangling observers;
  pattern soup / YAGNI.
──────────────────────────────────────────────────────────
```
