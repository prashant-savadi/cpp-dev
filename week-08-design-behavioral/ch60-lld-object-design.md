# Chapter 60 — Low-Level Design & Object Design

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 35–45 min | **Importance:** 10/10
>
> **Section:** S14 System Design Fundamentals | **Week:** 8 | **Prerequisites:** Ch 06–13 (OOP, inheritance, polymorphism, SOLID), Ch 18 (smart pointers), Ch 22–25 (STL containers)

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

- Explain what **Low-Level Design (LLD)** is and how it differs from **High-Level Design (HLD)**.
- Turn a vague problem statement ("design a parking lot") into **requirements**, **entities**, **relationships**, and **APIs** in a repeatable way.
- Identify the right **classes**, their **responsibilities**, and their **collaborations** (nouns → classes, verbs → methods).
- Draw **UML-style class diagrams** in ASCII and read the four relationship types: association, aggregation, composition, inheritance.
- Apply **SOLID** and **encapsulation** to keep a design extensible and testable.
- Choose between **enum**, **inheritance**, and **strategy** for modeling variation.
- Produce two complete, compiling LLD walkthroughs: a **Parking Lot** and an **Elevator system** (plus a bonus **Rate Limiter**).
- Communicate a design in an interview: clarify → scope → model → API → deep-dive → trade-offs.

---

## 2. Prerequisites

- **Classes & encapsulation** (Ch 06): access specifiers, constructors/destructors.
- **Inheritance & composition** (Ch 07): "is-a" vs "has-a".
- **Polymorphism & vtables** (Ch 08): virtual functions, dynamic dispatch.
- **SOLID principles** (Ch 13): SRP, OCP, LSP, ISP, DIP — LLD *is* applied SOLID.
- **Smart pointers** (Ch 18): `std::unique_ptr`, `std::shared_ptr` for ownership.
- **STL containers** (Ch 22–25): `vector`, `unordered_map`, `queue` for wiring objects together.

If any of these are shaky, skim them first — LLD is where they all meet.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

When someone says *"design a parking lot in code,"* they are not asking for an algorithm. They are asking: **How do you decompose a messy real-world system into classes, responsibilities, and interfaces that a team could build and change safely?**

LLD is the bridge between *"what the system does"* (requirements) and *"the exact classes and method signatures"* a developer types. High-Level Design (HLD) decides **boxes and arrows across machines** (load balancers, databases, queues). Low-Level Design decides **classes and methods inside one service**.

### Analogy: designing a house's rooms vs. its city block

- **HLD** is the *city planner*: where the house sits, how water and electricity reach it, which roads connect it. (Servers, DBs, networks.)
- **LLD** is the *architect of the interior*: how many rooms, what each room is responsible for (kitchen cooks, bathroom washes), where the doors are (interfaces), and how rooms connect (hallways = associations).

A kitchen doesn't need to know how the city's power grid works — it just needs a socket (an **interface**). That is the whole game of LLD: **give each object one clear job and a clean socket to talk to others.**

### Why this "feature" exists

Without disciplined object design you get the **big ball of mud**: one 5,000-line class that everything touches, impossible to test, terrifying to change. LLD exists to make software **changeable**. Interviewers test it because a strong LLD is the daily bread of an SDE-II: you spend far more time *changing* code than writing it from scratch.

---

## 4. Complete Explanation (Theory)

### 4.1 What is Low-Level Design?

**Low-Level Design (LLD)** is the activity of specifying the **classes**, their **data (attributes)**, their **behavior (methods)**, and the **relationships** among them, for a single component or service, in enough detail that code follows almost mechanically.

Deliverables of an LLD interview:

1. **Requirements** — functional (what it does) and non-functional (scale, latency, concurrency).
2. **Core entities / classes** — the nouns of the domain.
3. **Class diagram** — attributes, methods, relationships.
4. **Public API / key method signatures**.
5. **A deep-dive** on one hard part (concurrency, a specific algorithm, extensibility).
6. **Trade-off discussion**.

### 4.2 The repeatable LLD process (memorize this)

```text
1. CLARIFY      Ask questions. Nail scope. ("Multiple floors? Payment? Electric cars?")
2. REQUIREMENTS List functional + non-functional. Write them down.
3. ENTITIES     Extract nouns → candidate classes. Extract verbs → methods.
4. RELATIONSHIPS Decide association / aggregation / composition / inheritance.
5. API          Define the public methods clients will call.
6. DIAGRAM      Draw the class diagram; assign responsibilities (SRP).
7. DEEP DIVE    Pick one hard area and detail it.
8. TRADE-OFFS   Discuss alternatives, extensibility, concurrency, testing.
```

This is the same skeleton every strong candidate uses. The interviewer mostly wants to see the **process**, not a perfect answer.

### 4.3 Noun/Verb extraction (finding classes)

A cheap but effective first pass: underline **nouns** and **verbs** in the problem.

> "A **parking lot** has multiple **floors**. Each floor has **parking spots** of different **sizes**. A **vehicle** **enters**, receives a **ticket**, **parks** in a spot, and on **exit** **pays** a **fee**."

- Nouns → candidate classes: `ParkingLot`, `Floor`, `ParkingSpot`, `Vehicle`, `Ticket`.
- "sizes", "fee" → **value objects / enums** (`VehicleType`, `SpotType`, `Money`).
- Verbs → methods: `enter()`, `park()`, `exit()`, `pay()`, `calculateFee()`.

Not every noun becomes a class — some are attributes (a spot's *size* is an enum field, not a class). Judgment comes with practice; the exercises drill it.

### 4.4 Responsibilities & CRC cards

A **CRC card** (Class–Responsibility–Collaborator) is a 3-line index card per class:

```text
┌─────────────────────────────────────────┐
│ Class:        ParkingSpot                 │
│ Responsibility: Track occupancy of one    │
│                 physical spot; hold a car. │
│ Collaborators:  Vehicle, SpotType          │
└─────────────────────────────────────────┘
```

If a class's responsibility can't be stated in one sentence, it probably violates the **Single Responsibility Principle** and should be split.

### 4.5 The four UML relationships (crucial)

Interviewers love asking the difference between these. Define each precisely:

| Relationship | Meaning | Lifetime coupling | UML arrow | C++ realization |
|---|---|---|---|---|
| **Association** | "uses / knows about" | independent | plain line `───` | raw pointer / reference to something it doesn't own |
| **Aggregation** | "has-a" (shared, whole–part but parts can outlive whole) | weak | hollow diamond `◇──` | `shared_ptr` or non-owning container of pointers |
| **Composition** | "owns-a" (part dies with whole) | strong | filled diamond `◆──` | value member or `unique_ptr` member |
| **Inheritance** | "is-a" | n/a | hollow triangle `△──` | `class D : public B` |

**Rule of thumb:** if destroying the whole *must* destroy the part → **composition** (owning). If the part can be shared or reassigned → **aggregation**. If one object merely *calls* another → **association**.

```text
Composition (Lot owns Floors — filled diamond):
   ParkingLot ◆────────── Floor

Aggregation (Team has Players — hollow diamond, players exist without team):
   Team ◇────────── Player

Association (Order references Customer — plain line):
   Order ─────────── Customer

Inheritance (Car is a Vehicle — hollow triangle points to base):
   Car ────────△ Vehicle
```

### 4.6 Modeling variation: enum vs inheritance vs strategy

A recurring LLD decision: how to represent "types that behave differently."

1. **Enum + switch** — simplest; good when behavior differences are trivial and closed.
   ```cpp
   enum class VehicleType { Motorcycle, Car, Truck };
   ```
   Downside: adding a new type means editing every `switch` (violates OCP).

2. **Inheritance / polymorphism** — each subtype overrides behavior.
   ```cpp
   struct Vehicle { virtual int spotsNeeded() const = 0; };
   struct Car : Vehicle { int spotsNeeded() const override { return 1; } };
   ```
   Good when subtypes have genuinely different behavior. Open for extension (OCP).

3. **Strategy pattern** — pull the varying behavior into a separate object.
   ```cpp
   struct FeeStrategy { virtual Money fee(Duration) const = 0; };
   ```
   Good when the *same* type needs different behavior at runtime (e.g., weekend vs weekday pricing).

**Interview heuristic:** use an **enum** for pure data tags; use **inheritance** when subtypes *own* different behavior; use **strategy** when behavior varies independently of the type.

### 4.7 Ownership in C++ LLD

Because C++ has manual object lifetime, LLD must answer **"who owns whom?"** Use smart pointers to encode it:

- **Composition (owns):** `std::unique_ptr<Part>` member, or a `std::vector<std::unique_ptr<Part>>`.
- **Shared ownership:** `std::shared_ptr` (use sparingly; it hides lifetime).
- **Non-owning reference:** raw pointer `Part*` or reference `Part&` (observer).
- **Break cycles:** `std::weak_ptr` (e.g., child → parent back-pointer).

This is a C++-specific superpower in interviews: while a Java candidate hand-waves lifetime, you show it explicitly.

### 4.8 Interfaces and the Dependency Inversion Principle

Depend on **abstractions**, not concretions. In C++ an "interface" is an **abstract base class** with pure virtual functions and a virtual destructor:

```cpp
class PaymentProcessor {
public:
    virtual ~PaymentProcessor() = default;          // virtual dtor: delete via base ptr
    virtual bool charge(Money amount) = 0;           // pure virtual
};
```

High-level modules (`ParkingLot`) hold a `PaymentProcessor*` / `unique_ptr<PaymentProcessor>` and never know if it's Stripe, cash, or a mock in a test. That single move makes the design testable and swappable.

### 4.9 Non-functional requirements

LLD is not just class names. Always address:

- **Concurrency:** can two cars grab the same spot? (Need a mutex or atomic reservation.)
- **Scale:** 10 spots vs 10,000 — does an O(n) scan matter?
- **Extensibility:** electric charging spots later? new vehicle types?
- **Testability:** can I unit-test fee calculation without a real clock?

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Parking Lot — full class diagram

```text
                         ┌───────────────────────────┐
                         │        ParkingLot          │
                         ├───────────────────────────┤
                         │ - name : string            │
                         │ - floors : vector<Floor>   │◆────────────┐ composition
                         │ - activeTickets : map<...>  │             │ (lot owns floors)
                         ├───────────────────────────┤             │
                         │ + parkVehicle(Vehicle&)     │             ▼
                         │ + unparkVehicle(Ticket&)    │    ┌──────────────────────┐
                         │ + getFee(Ticket&) : Money   │    │      ParkingFloor      │
                         └───────────────────────────┘    ├──────────────────────┤
                                     │ association           │ - level : int          │
                                     │ (uses strategy)        │ - spots : vector<Spot> │◆──┐
                                     ▼                        ├──────────────────────┤   │
                         ┌───────────────────────────┐       │ + findSpot(type)       │   │
                         │   FeeStrategy (interface)   │       │ + park(Vehicle&)       │   │
                         ├───────────────────────────┤       └──────────────────────┘   │
                         │ + fee(Duration) : Money =0  │                                  │
                         └───────────────────────────┘                                  ▼
                                     △ inheritance                          ┌────────────────────┐
                        ┌────────────┴────────────┐                         │    ParkingSpot      │
              ┌──────────────────┐   ┌──────────────────┐                   ├────────────────────┤
              │ HourlyFeeStrategy │   │  FlatFeeStrategy  │                   │ - id : int          │
              └──────────────────┘   └──────────────────┘                   │ - type : SpotType   │
                                                                            │ - vehicle : Vehicle*│─── association (non-owning)
                                                                            ├────────────────────┤
                                                                            │ + isFree() : bool   │
                                                                            │ + assign(Vehicle&)  │
                                                                            └────────────────────┘
        ┌────────────────────┐
        │  Vehicle (abstract) │△───┬──────────────┬───────────────┐  inheritance
        ├────────────────────┤    │              │               │
        │ - plate : string    │  ┌──────┐     ┌──────┐        ┌────────┐
        │ + type() : SpotType │  │ Car  │     │ Bike │        │ Truck  │
        └────────────────────┘  └──────┘     └──────┘        └────────┘
```

### 5.2 State machine of a ParkingSpot

```text
      assign(v)                 remove()
  ┌──────────┐  ───────────▶  ┌──────────┐
  │   FREE   │                │ OCCUPIED │
  └──────────┘  ◀───────────  └──────────┘
       ▲                            │
       └──────────  remove()  ◀─────┘
```

### 5.3 Ticket lifecycle (sequence)

```text
Client        ParkingLot        Floor          Spot          FeeStrategy
  │  park(car)    │                │              │                │
  │──────────────▶│  findSpot()    │              │                │
  │               │───────────────▶│  isFree()    │                │
  │               │                │─────────────▶│                │
  │               │                │◀── spot ─────│                │
  │               │  assign(car)   │              │                │
  │               │───────────────────────────────▶ (OCCUPIED)     │
  │◀── Ticket ────│                │              │                │
  │               │                │              │                │
  │ unpark(ticket)│                │              │                │
  │──────────────▶│  fee(duration) │              │                │
  │               │────────────────────────────────────────────────▶
  │◀── Money ─────│                │              │                │
```

---

## 6. Syntax Reference

Key C++ building blocks used in LLD (each explained where it first appears in §7):

```cpp
// 1. Abstract base class (interface) with virtual destructor
class IFoo {
public:
    virtual ~IFoo() = default;
    virtual int doThing() = 0;          // pure virtual
};

// 2. Concrete override
class Foo : public IFoo {
public:
    int doThing() override { return 42; }   // 'override' catches signature typos
};

// 3. Owning composition
std::unique_ptr<IFoo> owner = std::make_unique<Foo>();

// 4. Container of owned polymorphic objects
std::vector<std::unique_ptr<IFoo>> things;
things.push_back(std::make_unique<Foo>());

// 5. Scoped enum (type tag)
enum class Color { Red, Green, Blue };

// 6. Non-owning reference member (association)
class Bar { IFoo* observer_; };          // does NOT delete observer_

// 7. Thread-safe section
std::mutex m;
{ std::scoped_lock lk(m); /* critical section */ }
```

---

## 7. Worked Examples (Copyable, Compilable)

### 7.1 Example A — Minimal object design: a `Logger` with pluggable sinks

This tiny example shows interface, composition, and DIP before the big designs.

```cpp
// file: logger.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic logger.cpp -o logger && ./logger
#include <iostream>
#include <memory>
#include <string>
#include <vector>

// Interface (abstraction) — high-level code depends on THIS, not concrete sinks.
class LogSink {
public:
    virtual ~LogSink() = default;
    virtual void write(const std::string& msg) = 0;
};

class ConsoleSink : public LogSink {
public:
    void write(const std::string& msg) override {
        std::cout << "[console] " << msg << '\n';
    }
};

class PrefixSink : public LogSink {
    std::string prefix_;
public:
    explicit PrefixSink(std::string p) : prefix_(std::move(p)) {}
    void write(const std::string& msg) override {
        std::cout << prefix_ << msg << '\n';
    }
};

// Logger OWNS its sinks (composition via unique_ptr) and fans messages out.
class Logger {
    std::vector<std::unique_ptr<LogSink>> sinks_;
public:
    void addSink(std::unique_ptr<LogSink> s) { sinks_.push_back(std::move(s)); }
    void log(const std::string& msg) {
        for (auto& s : sinks_) s->write(msg);
    }
};

int main() {
    Logger logger;
    logger.addSink(std::make_unique<ConsoleSink>());
    logger.addSink(std::make_unique<PrefixSink>("[audit] "));
    logger.log("system started");
    logger.log("user logged in");
    return 0;
}
```

Expected output:

```text
[console] system started
[audit] system started
[console] user logged in
[audit] user logged in
```

### 7.2 Example B — Full Parking Lot LLD (compilable)

```cpp
// file: parking_lot.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic parking_lot.cpp -o parking && ./parking
#include <cstdint>
#include <iostream>
#include <memory>
#include <optional>
#include <string>
#include <unordered_map>
#include <vector>

// ---------- Value tags ----------
enum class VehicleType { Motorcycle, Car, Truck };
enum class SpotType    { Small, Compact, Large };

// A spot can hold a vehicle if the spot is at least as big as the vehicle needs.
static SpotType requiredSpot(VehicleType v) {
    switch (v) {
        case VehicleType::Motorcycle: return SpotType::Small;
        case VehicleType::Car:        return SpotType::Compact;
        case VehicleType::Truck:      return SpotType::Large;
    }
    return SpotType::Large;
}
static bool spotFits(SpotType spot, VehicleType v) {
    // ordering: Small < Compact < Large
    return static_cast<int>(spot) >= static_cast<int>(requiredSpot(v));
}

// ---------- Vehicle (abstract) ----------
class Vehicle {
    std::string plate_;
    VehicleType type_;
public:
    Vehicle(std::string plate, VehicleType t) : plate_(std::move(plate)), type_(t) {}
    virtual ~Vehicle() = default;
    const std::string& plate() const { return plate_; }
    VehicleType type() const { return type_; }
};
class Car        : public Vehicle { public: explicit Car(std::string p)        : Vehicle(std::move(p), VehicleType::Car){} };
class Motorcycle : public Vehicle { public: explicit Motorcycle(std::string p) : Vehicle(std::move(p), VehicleType::Motorcycle){} };
class Truck      : public Vehicle { public: explicit Truck(std::string p)      : Vehicle(std::move(p), VehicleType::Truck){} };

// ---------- ParkingSpot ----------
class ParkingSpot {
    int id_;
    SpotType type_;
    Vehicle* vehicle_ = nullptr;   // NON-owning association (the caller owns the vehicle)
public:
    ParkingSpot(int id, SpotType t) : id_(id), type_(t) {}
    int id() const { return id_; }
    bool isFree() const { return vehicle_ == nullptr; }
    bool canFit(VehicleType v) const { return isFree() && spotFits(type_, v); }
    void assign(Vehicle* v) { vehicle_ = v; }
    void release() { vehicle_ = nullptr; }
};

// ---------- Fee strategy (Strategy pattern + DIP) ----------
class FeeStrategy {
public:
    virtual ~FeeStrategy() = default;
    virtual std::int64_t fee(int hours, VehicleType t) const = 0;  // cents
};
class HourlyFeeStrategy : public FeeStrategy {
public:
    std::int64_t fee(int hours, VehicleType t) const override {
        std::int64_t rate = (t == VehicleType::Truck) ? 300 : (t == VehicleType::Car ? 200 : 100);
        return rate * hours;
    }
};

// ---------- Ticket ----------
struct Ticket {
    int ticketId;
    int spotId;
    std::string plate;
    VehicleType type;
    int entryHour;   // simplified clock
};

// ---------- ParkingFloor (owns spots: composition) ----------
class ParkingFloor {
    int level_;
    std::vector<ParkingSpot> spots_;  // value members => composition (die with floor)
public:
    explicit ParkingFloor(int level) : level_(level) {}
    void addSpot(int id, SpotType t) { spots_.emplace_back(id, t); }
    int level() const { return level_; }
    ParkingSpot* findFreeSpot(VehicleType v) {
        for (auto& s : spots_) if (s.canFit(v)) return &s;
        return nullptr;
    }
    ParkingSpot* spotById(int id) {
        for (auto& s : spots_) if (s.id() == id) return &s;
        return nullptr;
    }
};

// ---------- ParkingLot (facade, owns floors + strategy) ----------
class ParkingLot {
    std::string name_;
    std::vector<ParkingFloor> floors_;
    std::unique_ptr<FeeStrategy> feeStrategy_;
    std::unordered_map<int, Ticket> active_;
    int nextTicket_ = 1;
public:
    ParkingLot(std::string name, std::unique_ptr<FeeStrategy> fs)
        : name_(std::move(name)), feeStrategy_(std::move(fs)) {}

    ParkingFloor& addFloor(int level) { floors_.emplace_back(level); return floors_.back(); }

    std::optional<Ticket> park(Vehicle& v, int entryHour) {
        for (auto& floor : floors_) {
            if (ParkingSpot* s = floor.findFreeSpot(v.type())) {
                s->assign(&v);
                Ticket t{nextTicket_++, s->id(), v.plate(), v.type(), entryHour};
                active_[t.ticketId] = t;
                std::cout << "Parked " << v.plate() << " at spot " << s->id()
                          << " (floor " << floor.level() << "), ticket " << t.ticketId << '\n';
                return t;
            }
        }
        std::cout << "No spot for " << v.plate() << '\n';
        return std::nullopt;
    }

    std::int64_t unpark(int ticketId, int exitHour) {
        auto it = active_.find(ticketId);
        if (it == active_.end()) { std::cout << "Invalid ticket\n"; return -1; }
        const Ticket& t = it->second;
        for (auto& floor : floors_) if (auto* s = floor.spotById(t.spotId)) s->release();
        int hours = std::max(1, exitHour - t.entryHour);
        std::int64_t fee = feeStrategy_->fee(hours, t.type);
        std::cout << "Unparked ticket " << ticketId << ", " << hours << "h, fee=" << fee << " cents\n";
        active_.erase(it);
        return fee;
    }
};

int main() {
    ParkingLot lot("Downtown", std::make_unique<HourlyFeeStrategy>());
    auto& f0 = lot.addFloor(0);
    f0.addSpot(1, SpotType::Small);
    f0.addSpot(2, SpotType::Compact);
    f0.addSpot(3, SpotType::Large);

    Car car("KA01-1234");
    Motorcycle bike("KA02-9999");
    Truck truck("KA03-7777");

    auto t1 = lot.park(bike, 9);    // fits Small
    auto t2 = lot.park(car, 9);     // fits Compact
    auto t3 = lot.park(truck, 10);  // fits Large

    if (t1) lot.unpark(t1->ticketId, 12);
    if (t2) lot.unpark(t2->ticketId, 11);
    if (t3) lot.unpark(t3->ticketId, 15);
    return 0;
}
```

Expected output:

```text
Parked KA02-9999 at spot 1 (floor 0), ticket 1
Parked KA01-1234 at spot 2 (floor 0), ticket 2
Parked KA03-7777 at spot 3 (floor 0), ticket 3
Unparked ticket 1, 3h, fee=300 cents
Unparked ticket 2, 2h, fee=400 cents
Unparked ticket 3, 5h, fee=1500 cents
```

### 7.3 Example C — Elevator system LLD (compilable)

```cpp
// file: elevator.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic elevator.cpp -o elevator && ./elevator
#include <algorithm>
#include <iostream>
#include <set>
#include <string>
#include <vector>

enum class Direction { Up, Down, Idle };

static std::string dirName(Direction d) {
    switch (d) { case Direction::Up: return "UP"; case Direction::Down: return "DOWN"; default: return "IDLE"; }
}

// One elevator car. Uses the classic SCAN ("elevator algorithm"): keep going in the
// current direction, serving stops in order, then reverse.
class ElevatorCar {
    int id_;
    int currentFloor_ = 0;
    Direction dir_ = Direction::Idle;
    std::set<int> up_;    // requested floors above/at current, served ascending
    std::set<int> down_;  // requested floors below, served descending
public:
    ElevatorCar(int id) : id_(id) {}
    int id() const { return id_; }
    int floor() const { return currentFloor_; }
    Direction direction() const { return dir_; }
    bool idle() const { return up_.empty() && down_.empty(); }

    void request(int floor) {
        if (floor >= currentFloor_) up_.insert(floor);
        else down_.insert(floor);
        if (dir_ == Direction::Idle) dir_ = (floor >= currentFloor_) ? Direction::Up : Direction::Down;
    }

    // Advance one "tick": move toward the next stop in the current direction.
    void step() {
        if (idle()) { dir_ = Direction::Idle; return; }
        if (dir_ == Direction::Up) {
            if (!up_.empty()) {
                int target = *up_.begin();
                currentFloor_ += (currentFloor_ < target) ? 1 : 0;
                if (currentFloor_ == target) { open(target); up_.erase(up_.begin()); }
            }
            if (up_.empty()) dir_ = down_.empty() ? Direction::Idle : Direction::Down;
        } else if (dir_ == Direction::Down) {
            if (!down_.empty()) {
                int target = *down_.rbegin();
                currentFloor_ -= (currentFloor_ > target) ? 1 : 0;
                if (currentFloor_ == target) { open(target); down_.erase(std::prev(down_.end())); }
            }
            if (down_.empty()) dir_ = up_.empty() ? Direction::Idle : Direction::Up;
        }
    }
private:
    void open(int f) { std::cout << "  Car " << id_ << " opens at floor " << f << '\n'; }
};

// Dispatcher picks the best car for a hall call (nearest idle / same-direction car).
class ElevatorController {
    std::vector<ElevatorCar> cars_;
public:
    explicit ElevatorController(int n) { for (int i = 0; i < n; ++i) cars_.emplace_back(i); }

    ElevatorCar& pickCar(int floor) {
        // Simple heuristic: choose the car with the smallest distance to the floor.
        auto best = cars_.begin();
        int bestDist = 1'000'000;
        for (auto it = cars_.begin(); it != cars_.end(); ++it) {
            int dist = std::abs(it->floor() - floor);
            if (dist < bestDist) { bestDist = dist; best = it; }
        }
        return *best;
    }

    void hallCall(int floor) {
        ElevatorCar& car = pickCar(floor);
        std::cout << "Hall call at floor " << floor << " -> car " << car.id() << '\n';
        car.request(floor);
    }

    void run(int ticks) {
        for (int t = 0; t < ticks; ++t) {
            for (auto& c : cars_) c.step();
        }
    }
    void status() {
        for (auto& c : cars_)
            std::cout << "Car " << c.id() << " @floor " << c.floor()
                      << " dir=" << dirName(c.direction()) << '\n';
    }
};

int main() {
    ElevatorController ctrl(2);
    ctrl.hallCall(5);
    ctrl.hallCall(3);
    ctrl.hallCall(1);
    ctrl.run(6);
    ctrl.status();
    return 0;
}
```

Expected output:

```text
Hall call at floor 5 -> car 0
Hall call at floor 3 -> car 1
Hall call at floor 1 -> car 1
  Car 1 opens at floor 1
  Car 1 opens at floor 3
  Car 0 opens at floor 5
Car 0 @floor 5 dir=IDLE
Car 1 @floor 3 dir=IDLE
```

*(Note: car 1 serves floor 1 first because it starts at floor 0 heading down; then reverses up to 3. Car 0 climbs to 5.)*

### 7.4 Example D — Bonus LLD: Rate Limiter (token bucket, compilable)

```cpp
// file: rate_limiter.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic rate_limiter.cpp -o rl && ./rl
#include <algorithm>
#include <iostream>
#include <string>
#include <unordered_map>

// Token-bucket rate limiter. Each client gets a bucket that refills over time.
// Interface first (DIP) so we could swap in sliding-window later.
class IRateLimiter {
public:
    virtual ~IRateLimiter() = default;
    virtual bool allow(const std::string& clientId, long nowMs) = 0;
};

class TokenBucketLimiter : public IRateLimiter {
    struct Bucket { double tokens; long lastMs; };
    double capacity_;      // max tokens
    double refillPerMs_;   // tokens added per millisecond
    std::unordered_map<std::string, Bucket> buckets_;
public:
    TokenBucketLimiter(double capacity, double refillPerSec)
        : capacity_(capacity), refillPerMs_(refillPerSec / 1000.0) {}

    bool allow(const std::string& clientId, long nowMs) override {
        auto& b = buckets_.try_emplace(clientId, Bucket{capacity_, nowMs}).first->second;
        double elapsed = static_cast<double>(nowMs - b.lastMs);
        b.tokens = std::min(capacity_, b.tokens + elapsed * refillPerMs_);
        b.lastMs = nowMs;
        if (b.tokens >= 1.0) { b.tokens -= 1.0; return true; }
        return false;
    }
};

int main() {
    TokenBucketLimiter rl(/*capacity=*/3, /*refillPerSec=*/1.0); // burst 3, 1/sec refill
    long t = 0;
    for (int i = 0; i < 5; ++i)                 // 5 rapid requests at t=0
        std::cout << "t=0 req" << i << " -> " << (rl.allow("userA", 0) ? "ALLOW" : "DENY") << '\n';
    std::cout << "-- wait 2s --\n";
    t = 2000;
    for (int i = 0; i < 3; ++i)
        std::cout << "t=2s req" << i << " -> " << (rl.allow("userA", t) ? "ALLOW" : "DENY") << '\n';
    return 0;
}
```

Expected output:

```text
t=0 req0 -> ALLOW
t=0 req1 -> ALLOW
t=0 req2 -> ALLOW
t=0 req3 -> DENY
t=0 req4 -> DENY
-- wait 2s --
t=2s req0 -> ALLOW
t=2s req1 -> ALLOW
t=2s req2 -> DENY
```

---

## 8. Step-by-Step Walkthroughs

### 8.1 Walkthrough: designing the Parking Lot from scratch

Trace the LLD process on the parking-lot problem exactly as you would in an interview.

**Step 1 — Clarify (ask, don't assume):**
- Multiple floors? → *Yes.*
- Vehicle types? → *Motorcycle, Car, Truck.*
- Payment? → *Yes, hourly.*
- Concurrency (many gates at once)? → *Assume single-threaded for now, mention locking later.*

**Step 2 — Requirements:**
- Functional: park a vehicle, assign a fitting spot, issue a ticket, compute fee on exit.
- Non-functional: O(1)/O(log n) spot lookup ideally; extensible fee rules; thread-safe later.

**Step 3 — Entities (noun extraction):** `ParkingLot`, `ParkingFloor`, `ParkingSpot`, `Vehicle` (+ subtypes), `Ticket`, `FeeStrategy`.

**Step 4 — Relationships:**
- `ParkingLot ◆── ParkingFloor` (composition — floors die with lot; `std::vector<ParkingFloor>` value members).
- `ParkingFloor ◆── ParkingSpot` (composition).
- `ParkingSpot ─── Vehicle` (association — spot points at a vehicle it does **not** own).
- `Vehicle △── Car/Truck/Motorcycle` (inheritance).
- `ParkingLot ─── FeeStrategy` (association to an owned strategy via `unique_ptr`).

**Step 5 — API:** `park(Vehicle&) -> optional<Ticket>`, `unpark(ticketId) -> fee`.

**Step 6 — Trace one `park(car)` call** (matching §7.2 code):
1. `park` loops floors, calls `floor.findFreeSpot(Car)`.
2. `findFreeSpot` scans spots; `spot.canFit(Car)` is true when spot free **and** `spotFits(type, Car)`.
3. First matching spot → `s->assign(&car)` flips it to OCCUPIED.
4. Build `Ticket{id, spotId, plate, type, entryHour}`, store in `active_`, return it.

**Step 7 — Deep dive (concurrency):** two threads could both see the same free spot. Fix: guard `park`/`unpark` with a `std::mutex`, or make each spot's `assign` a CAS on an atomic "occupied" flag so reservation is atomic.

**Step 8 — Trade-offs:** linear spot scan is O(spots). For huge lots, keep a per-`SpotType` free-list (`queue<ParkingSpot*>`) for O(1) assignment; trade memory + bookkeeping for speed.

### 8.2 Walkthrough: elevator `step()` for the SCAN algorithm

Given car 0 starting at floor 0 with requests {5} (from §7.3):
1. `request(5)`: 5 ≥ 0 → goes in `up_`; dir set to `Up`.
2. Tick 1: dir Up, target = `*up_.begin()` = 5, `currentFloor_ (0<5)` → becomes 1. Not target yet.
3. Ticks 2–5: floor climbs 2,3,4,5. On reaching 5, `open(5)`, erase 5 from `up_`.
4. `up_` empty and `down_` empty → dir becomes `Idle`.

The `set` keeps requested floors sorted, so "serve the nearest stop in the current direction" is just `*up_.begin()` (ascending) or `*down_.rbegin()` (descending) — the essence of the elevator algorithm.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++17/20) |
|---|---|---|
| Ownership | raw `new`/`delete`, manual lifetime | `unique_ptr`/`shared_ptr`, `make_unique` |
| Polymorphic containers | `vector<Base*>` + manual `delete` loop | `vector<unique_ptr<Base>>` (auto cleanup) |
| Optional "no spot" | sentinel `-1` / null pointer | `std::optional<Ticket>` |
| Enums | unscoped `enum { Car, Truck }` (pollutes namespace) | `enum class VehicleType` (scoped, typed) |
| Overrides | `virtual` only; typos silently create new methods | `override` keyword catches mismatches |
| Interfaces | ABC + manual virtual dtor discipline | same, but `= default` dtor and `= 0` idioms standard |
| Init | separate declare + assign | in-class member initializers, `emplace_back` |

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|---|---|---|---|---|---|
| Interface | abstract base class + pure virtual | function-pointer structs | `interface` | `trait` | ABC / duck typing |
| Ownership modeling | explicit (`unique/shared_ptr`) | fully manual | GC (implicit) | ownership + borrow checker | GC (implicit) |
| Composition cleanup | RAII / destructors | manual `free` | GC + `finalize`(rare) | `Drop` | GC / `__del__` |
| Runtime polymorphism | vtable via `virtual` | manual vtable | always virtual | `dyn Trait` (vtable) | dynamic dispatch always |
| "null result" | `std::optional` | null ptr / errno | `null` / `Optional` | `Option<T>` | `None` |
| Enum with behavior | enum + strategy/inheritance | `enum` + switch | `enum` (can have methods) | `enum` (can hold data) | `Enum` class |

**Takeaway:** C++ forces you to *state ownership*, which is exactly what an LLD interviewer rewards. Use smart pointers to make it visible.

---

## 11. Compiler Behavior & Memory Implications

- **Virtual functions** add a hidden **vtable pointer** (`vptr`, one per polymorphic object, typically 8 bytes on 64-bit). A `Vehicle` with virtuals is 8 bytes larger than a plain struct with the same fields. Cheap, but real in tight loops.
- **`vector<unique_ptr<T>>`** stores 8-byte pointers contiguously; each pointed-to object is a separate heap allocation. Iterating touches scattered cache lines (pointer-chasing) — fine for control-plane LLD, not for hot data-plane loops.
- **`std::optional<Ticket>`** is roughly `sizeof(Ticket) + 1` (plus padding) — stored inline, no heap allocation, so returning it is cheap.
- **`enum class`** underlying type defaults to `int` (4 bytes). It participates in layout/padding like any int.
- **`std::unordered_map`** (active tickets) allocates nodes on the heap and stores a bucket array; lookups are average O(1) but with a pointer indirection per node.
- A **missing virtual destructor** on a polymorphic base deleted through a base pointer is **undefined behavior** (only the base part is destroyed) — always `virtual ~Base() = default;`.

---

## 12. Performance Considerations

- **Spot lookup:** the demo scans O(spots). For scale, maintain per-type free lists → O(1) assignment. Measure with a microbenchmark before optimizing.
- **Allocation churn:** creating/destroying `Ticket` objects per park/unpark is cheap (small, stack/inline). Avoid `shared_ptr` where `unique_ptr` suffices — atomic refcount ops cost cycles.
- **Cache locality:** prefer `vector<T>` (value objects) over `vector<T*>` when you iterate hot; the parking spots are values precisely for this reason.
- **Concurrency cost:** a single global mutex serializes all gates. For high throughput, shard locks per floor or use lock-free reservation (atomic flag CAS per spot).
- **Elevator dispatch:** picking the nearest car is O(cars); trivial. The real cost in production is the scheduling policy, not the data structure.

---

## 13. Common Mistakes

- **God class.** Putting parking, payment, and reporting into `ParkingLot`. *Fix:* split responsibilities (`FeeStrategy`, `Ticket`, `Floor`).
- **Confusing aggregation and composition.** Making a spot `own` the vehicle (`unique_ptr<Vehicle>`) so exiting the lot destroys the car. *Fix:* a spot **references** a vehicle (non-owning pointer).
- **Missing virtual destructor** on `Vehicle`/`FeeStrategy` bases. *Fix:* `virtual ~T() = default;`.
- **Enum + switch everywhere** instead of polymorphism, then editing 10 switches to add a type (OCP violation). *Fix:* push behavior into subtypes or a strategy.
- **Leaking implementation in the API.** Returning internal `ParkingSpot*` to clients. *Fix:* return a `Ticket` (opaque handle).
- **Premature concurrency.** Adding locks before clarifying whether concurrency is in scope. *Fix:* state the assumption, add locking in the deep dive.
- **Sentinel returns** (`-1` for "no spot") that callers forget to check. *Fix:* `std::optional`.
- **Designing data, not behavior.** Listing fields but no methods/relationships. *Fix:* CRC cards force responsibilities.

---

## 14. Best Practices & Coding Standards

- **One responsibility per class** (SRP). If you say "and" describing a class, split it.
- **Program to interfaces** (DIP): high-level policy holds an abstract base pointer.
- **Make ownership explicit** with smart pointers; default to `unique_ptr`.
- **Open for extension** (OCP): add a subtype/strategy without editing existing classes.
- **Prefer composition over inheritance** unless there's a true "is-a" with substitutability (LSP).
- **Use `enum class`**, `override`, `[[nodiscard]]` on APIs that return status.
- **Keep the public API small**; hide internals (`private` members, opaque tickets).
- **Name by domain**, not by pattern (`FeeStrategy`, not `AbstractFeeAlgorithmImpl`).
- Follow **C++ Core Guidelines** C.35 (base classes need virtual dtor), C.128 (use `override`), R.20/R.21 (`unique_ptr` for exclusive ownership).

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (45-min LLD round):**
- Do you **clarify** before coding? (Silent assumptions are a red flag.)
- Can you name **classes and responsibilities** cleanly?
- Do you know **relationships** (composition vs aggregation) and encode ownership?
- Can you make it **extensible** (new vehicle type, new fee rule) without rewrites?
- Do you handle **concurrency / edge cases** when pushed?
- Can you **write real, compiling code** for at least the core methods?

**Signals of seniority:** proactively mentioning testability (inject a clock/strategy), thread-safety, and trade-offs; refactoring when the interviewer adds a requirement.

**Real usage:** LLD is what you do every sprint — modeling a `PaymentGateway`, a `RetryPolicy`, a `FeatureFlag` service. The parking-lot/elevator problems are proxies for "can you model a domain cleanly?" Payment systems, ride matching, inventory, and booking systems are all built from exactly these moves.

---

## 16. FAQs

- **Q:** How much code should I actually write in an LLD round?
  **A:** Enough to make the design concrete — class skeletons with fields, relationships, and the 2–3 key methods fully implemented. You rarely finish a full system; depth on core methods beats breadth.

- **Q:** Composition or inheritance?
  **A:** Default to **composition** ("has-a"). Use inheritance only for a genuine "is-a" where subtypes are substitutable (LSP). Overusing inheritance creates fragile hierarchies.

- **Q:** When is `shared_ptr` justified in LLD?
  **A:** Only for genuinely shared ownership with unclear lifetime (e.g., a cache entry referenced by several owners). Otherwise `unique_ptr` + non-owning raw pointers/references.

- **Q:** Should I use design patterns explicitly?
  **A:** Use them when they fit and **name them** ("this is a Strategy for pricing"), but don't force patterns. Ch 61 covers them; over-patterning is a junior tell.

- **Q:** How do I handle "now make it thread-safe"?
  **A:** Identify the shared mutable state (spot occupancy, ticket map), protect it with a mutex or make reservation atomic, and discuss lock granularity (global vs per-floor).

- **Q:** Enum vs class hierarchy for vehicle types?
  **A:** Enum when types differ only in data (a size tag). Hierarchy when they have different behavior. In the demo, types differ only in required spot size, so an enum + helper is enough — but I showed subclasses to demonstrate the "is-a" and future extensibility.

- **Q:** What's the difference between LLD and HLD?
  **A:** HLD = services, databases, queues across machines (Ch 62). LLD = classes and methods inside one service (this chapter).

---

## 17. Exercises

### 17.1 Multiple Choice (20)

1. LLD primarily specifies:
   A) server topology B) classes, responsibilities, relationships C) network protocols D) CI pipelines
2. A filled diamond in UML denotes:
   A) inheritance B) association C) composition D) dependency
3. "Part dies with the whole" is:
   A) aggregation B) composition C) association D) realization
4. In C++, composition of an owned part is best expressed by:
   A) raw pointer B) `unique_ptr`/value member C) `weak_ptr` D) reference to external object
5. A non-owning "knows-about" link is best modeled with:
   A) `unique_ptr` B) `shared_ptr` C) raw pointer/reference D) value member
6. Which SOLID principle says "depend on abstractions"?
   A) SRP B) OCP C) LSP D) DIP
7. Adding a new vehicle type should require editing existing classes least under:
   A) enum+switch B) polymorphism/strategy C) global variables D) macros
8. A pure virtual function is declared with:
   A) `= default` B) `= 0` C) `virtual` only D) `final`
9. Missing a virtual destructor in a polymorphic base deleted via base pointer causes:
   A) compile error B) memory leak/UB C) nothing D) double free always
10. `std::optional<Ticket>` is preferable to returning `-1` because:
    A) it's faster B) it makes "absent" explicit and type-safe C) it uses the heap D) it's shorter
11. CRC cards capture:
    A) code, runtime, cost B) class, responsibility, collaborators C) create, read, close D) cache, RAM, CPU
12. Which is an association (not ownership)?
    A) `ParkingLot` holds `vector<Floor>` B) `Spot` points to the current `Vehicle` C) `Floor` holds its `Spot`s D) `Lot` owns `FeeStrategy`
13. The Strategy pattern is chosen when:
    A) you need one global instance B) behavior varies independently of type at runtime C) you build objects step-by-step D) you adapt an interface
14. "God class" is a symptom of violating:
    A) DIP B) SRP C) LSP D) ISP
15. The best first step in an LLD interview is:
    A) write code B) draw DB schema C) clarify requirements/scope D) pick a pattern
16. `enum class` improves over plain `enum` by:
    A) being faster B) scoping names + stronger typing C) allowing methods D) using less memory
17. Which container gives O(1) average ticket lookup by id?
    A) `vector` B) `list` C) `unordered_map` D) `set`
18. LSP violation example:
    A) `Square` overriding `setWidth` to also change height B) using composition C) adding a method D) a virtual dtor
19. To break a parent↔child ownership cycle use:
    A) `unique_ptr` both ways B) `shared_ptr` both ways C) `weak_ptr` for the back-reference D) raw new/delete
20. The elevator "SCAN" idea is:
    A) random stops B) serve stops in current direction, then reverse C) FIFO only D) LIFO only

### 17.2 Output Prediction (10)

For each, state the program's output.

1. In §7.2, after parking bike/car/truck on spots Small/Compact/Large, what ticket id does the truck get?
2. In §7.2, `unpark` of the truck at exit 15 with entry 10 prints how many hours and what fee?
3. If `HourlyFeeStrategy::fee` is called with `hours=0` after `std::max(1, ...)`, what hours value is used?
4. In §7.4, how many of the first five `t=0` requests are ALLOWed?
5. In §7.4, after waiting 2s (2000 ms, refill 1/sec), how many tokens are available, and how many of 3 requests pass?
6. In §7.3, which car serves floor 5?
7. In §7.1 (Logger), how many lines does `logger.log("x")` print with two sinks?
8. If you call `spotFits(SpotType::Small, VehicleType::Truck)` what does it return?
9. `static_cast<int>(SpotType::Large)` equals what (given the enum order Small=0)?
10. In §7.2, parking a second truck (only one Large spot) prints what?

### 17.3 Debugging (10)

Each snippet has a bug. Identify and fix it.

1. `class Vehicle { ~Vehicle(){} virtual int type(); };` — base used polymorphically. *(missing `virtual` dtor / pure virtual)*
2. `std::vector<Base*> v; v.push_back(new Derived); // never deleted` — leak. Fix with smart pointers.
3. `ParkingSpot { std::unique_ptr<Vehicle> v; };` where lot doesn't own vehicles — wrong ownership.
4. `enum VehicleType { Car, Truck }; enum SpotType { Car };` — name clash; fix with `enum class`.
5. A `FeeStrategy*` stored as raw pointer created with `new` but never deleted in `ParkingLot` dtor.
6. `int findSpot(){ for(auto s: spots_) if(s.isFree()) return s.id(); }` — no return on not-found path (UB).
7. `spot.assign(&Car("X"));` — taking address of a temporary → dangling pointer.
8. `override` missing: `int type() { return 1; }` in derived silently doesn't override base's `type() const`.
9. Two threads call `park`; both read the same free spot before either assigns → double assignment. Fix with lock.
10. `auto t = lot.park(v); lot.unpark(t.ticketId);` where `park` returns `optional` — must check/deref `*t`.

### 17.4 Coding (10)

1. Add an `ElectricCar` vehicle type and an `ElectricSpot` that only electric cars can use.
2. Extend the parking lot with a per-`SpotType` **free list** for O(1) assignment.
3. Add a `WeekendFeeStrategy` and inject it; verify fees differ.
4. Add a `ParkingLot::availability()` method returning free spot counts by type.
5. Make `park`/`unpark` thread-safe with a `std::mutex`; write a small multithreaded test.
6. Implement a `DisplayBoard` observer that prints availability whenever it changes (Observer pattern preview).
7. Design an LLD for a **vending machine** (states: idle, has-money, dispensing) with classes + a `main` demo.
8. Design an LLD for a **library** (Book, Member, Loan, Catalog) with borrow/return and a due-date fee.
9. Add multi-floor spot search that prefers the lowest floor with a free fitting spot.
10. Implement a `Ticket` printer that formats entry time, spot, and (on exit) fee as a receipt string.

### 17.5 Advanced Coding (5)

1. Design a **movie-ticket booking** LLD (Theatre, Screen, Show, Seat, Booking) with seat-locking to prevent double booking (use a mutex or atomic seat state) and a compiling demo.
2. Design a **chess** LLD: `Board`, `Piece` hierarchy, `Move`, `Game`; implement legal-move check for a rook and a compiling demo of a few moves.
3. Extend the elevator to **N cars with a pluggable dispatch strategy** (`NearestCar`, `LeastBusy`) via an interface; show two strategies producing different assignments.
4. Design a **splitwise-style expense sharing** LLD (User, Group, Expense, Balance) supporting equal/exact/percentage splits; compile a demo settling balances.
5. Build a **sliding-window rate limiter** implementing the same `IRateLimiter` interface as §7.4 and compare its allow/deny decisions with the token bucket on the same request stream.

### 17.6 Scenario-Based & Company Questions

1. **Amazon:** "Design a parking lot." Walk through clarify → entities → API → concurrency. What do you optimize for scale?
2. **Uber:** "Design the object model for ride matching (Rider, Driver, Trip, MatchingService)." How do you keep matching swappable?
3. **Google:** "Design an in-memory rate limiter used by 10k QPS." Which algorithm and why; how do you make it thread-safe and per-client?
4. **Meta:** "Design a notification system's LLD (Channel, Message, Subscriber)." Which relationships and patterns?
5. **Microsoft:** "Design an elevator controller." Discuss the scheduling policy and how you'd test it deterministically.
6. **Bloomberg:** "Design an order book LLD (Order, PriceLevel, Book) with add/cancel/match." What data structures give the right complexities?

### 17.7 Answer Key

**MCQ:** 1-B, 2-C, 3-B, 4-B, 5-C, 6-D, 7-B, 8-B, 9-B, 10-B, 11-B, 12-B, 13-B, 14-B, 15-C, 16-B, 17-C, 18-A, 19-C, 20-B.

**Output Prediction:**
1. Ticket id **3** (issued in order bike=1, car=2, truck=3).
2. **5 hours**, fee **1500 cents** (300/hr × 5).
3. `std::max(1,0)` → **1 hour** is used.
4. **3** ALLOWed (capacity 3), then 2 DENYed.
5. Refill 1/sec × 2s = 2 tokens (bucket was empty). So **2 ALLOW, 1 DENY**.
6. **Car 0** serves floor 5.
7. **2** lines (one per sink).
8. **false** — a Truck needs Large; Small doesn't fit.
9. **2** (Small=0, Compact=1, Large=2).
10. Prints **"No spot for <plate>"** and returns `nullopt`.

**Debugging:**
1. Add `virtual ~Vehicle() = default;` and make `type()` pure virtual or defined.
2. Use `std::vector<std::unique_ptr<Base>>` and `make_unique`.
3. Change to non-owning `Vehicle*` — the lot/caller owns vehicles.
4. Use `enum class VehicleType {...}; enum class SpotType {...};` to scope names.
5. Store `std::unique_ptr<FeeStrategy>` so it's freed automatically.
6. Add `return -1;` (or `optional`) on the not-found path.
7. Bind the vehicle to a named variable so its lifetime outlives the assignment.
8. Add `const` and `override`: `int type() const override`.
9. Guard `park` with `std::scoped_lock` (or atomically reserve the spot).
10. `if (t) lot.unpark(t->ticketId, ...);` — check the optional before deref.

**Coding (1–10) & Advanced (1–5):** Reference solutions follow the same structure as §7 (interfaces + owned parts + a `main` demo). Grading rubric per solution: (a) correct relationships/ownership, (b) SRP-respecting classes, (c) extensibility (new type/strategy without editing existing code), (d) compiles clean under `-Wall -Wextra -Wpedantic`, (e) a `main` that prints observable behavior. For example, **17.4 #1** adds `enum class` value `Electric`, an `ElectricSpot`/`SpotType::Electric`, updates `spotFits` so only electric vehicles match electric spots, and demonstrates an electric car parking while a normal car is rejected from the electric spot. **17.5 #1 (booking)** must show that two threads attempting to book the same seat result in exactly one success (seat state guarded by a mutex or atomic compare-exchange), proving the double-booking bug is prevented.

**Scenario answers (sketch):**
1. Clarify floors/types/payment; classes as §7.2; for scale use per-type free lists (O(1)), shard locks per floor, and a distributed spot index if multi-node; optimize for park/unpark latency and correctness under concurrency.
2. `MatchingService` depends on an `IMatchingStrategy` interface; `Trip` composes `Rider`+`Driver` (association) ; swap strategies (nearest, surge-aware) via DIP.
3. Token bucket per client in an `unordered_map`; guard with a sharded mutex or per-bucket atomic; O(1) per request; discuss memory eviction of idle clients.
4. `Channel` interface (Email/SMS/Push), `Message` value object, `Subscriber` list; Observer + Strategy; composition of channels in a `Notifier`.
5. Controller owns cars; pluggable `IDispatchStrategy`; test by driving a deterministic tick loop and asserting stop order (as in §7.3).
6. `Book` = map price→`PriceLevel`; `PriceLevel` = FIFO queue of orders; add/cancel O(log n)/O(1); match by crossing best bid/ask.

---

## 18. Memory Tricks

- **"CARD"** for the process: **C**larify → **A**ttributes/entities → **R**elationships → **D**eep-dive.
- **Diamond direction:** **F**illed = **F**used (composition, dies together). Hollow = held loosely (aggregation).
- **Nouns → classes, Verbs → methods.**
- **"Owns → `unique_ptr`; Shares → `shared_ptr`; Watches → raw pointer; Cycles → `weak_ptr`."**
- **SOLID** = **S**RP, **O**CP, **L**SP, **I**SP, **D**IP — the five checks for any class diagram.

---

## 19. Summary + Pointer-Based Recap

Low-Level Design turns a fuzzy prompt into classes, responsibilities, relationships, and APIs. You follow a repeatable process: clarify, list requirements, extract entities (nouns) and behavior (verbs), decide relationships (association/aggregation/composition/inheritance), define the API, draw the diagram, deep-dive one hard part, and discuss trade-offs. In C++ you make ownership explicit with smart pointers, program to interfaces (abstract base classes) for testability and extensibility, and lean on SOLID to keep the design changeable. The parking lot, elevator, and rate limiter are canonical proxies for real domain modeling.

**Pointer-based recap:**
- LLD = classes + responsibilities + relationships + API (inside one service).
- Process: **clarify → requirements → entities → relationships → API → diagram → deep-dive → trade-offs.**
- Relationships: association (uses), aggregation (has, shared), composition (owns, dies-with), inheritance (is-a).
- Ownership in C++: `unique_ptr` (owns), `shared_ptr` (shares), raw ptr/ref (observes), `weak_ptr` (breaks cycles).
- Model variation: enum (data tag), inheritance (behavioral subtype), strategy (runtime-swappable behavior).
- Always: virtual dtor on polymorphic bases, `override`, `enum class`, `std::optional` for "absent".
- SOLID keeps it extensible; SRP kills god classes; DIP enables testing via interfaces.

---

## 20. Revision Notes + Cheat Sheet

```text
LLD ONE-SCREEN CHEAT SHEET
──────────────────────────────────────────────────────────
PROCESS:  Clarify → Requirements → Entities → Relationships
          → API → Diagram → Deep-dive → Trade-offs
FIND CLASSES:  nouns → classes/attrs ; verbs → methods
RELATIONSHIPS (UML):
   ───   association   (uses/knows)      -> raw ptr / ref
   ◇──   aggregation   (has, shared)     -> shared_ptr / ptr container
   ◆──   composition   (owns, dies-with) -> value member / unique_ptr
   △──   inheritance   (is-a)            -> : public Base
OWNERSHIP:  own=unique_ptr  share=shared_ptr  watch=raw*  cycle=weak_ptr
VARIATION:  data-tag=enum class | behavior=subclass | runtime-swap=Strategy
SOLID:  SRP one job | OCP extend-don't-edit | LSP substitutable
        ISP small interfaces | DIP depend on abstractions
ALWAYS: virtual ~Base()=default; use 'override'; enum class; optional
DECISIONS TO STATE: concurrency? scale? extensibility? testability?
CANONICAL PROBLEMS: parking lot, elevator, rate limiter, vending
        machine, library, movie booking, splitwise, chess, order book
──────────────────────────────────────────────────────────
INTERVIEW OPENERS:
  "Let me clarify scope first..."   "Who owns whom?"
  "I'll program to an interface here so we can swap/ test it."
  "For scale, this scan becomes a free-list for O(1)."
```
