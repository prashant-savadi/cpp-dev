# Week 2 — Revision Sheet (OOP & References)

> **Covers:** Ch 06–14 (S2 OOP + S5 References). Use this as your last-mile review before the Week 2 checkpoint and mock. Every item links back to the chapter that teaches it.
>
> **Compile everything with:** `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

---

## Table of Contents
1. [Revision Sheet (topic-by-topic)](#1-revision-sheet-topic-by-topic)
2. [Formula / Rules Sheet](#2-formula--rules-sheet)
3. [One-Screen Cheat Sheet](#3-one-screen-cheat-sheet)
4. [Flash Cards](#4-flash-cards)
5. [Common Mistakes (Week-wide)](#5-common-mistakes-week-wide)
6. [Top 50 Interview Questions (with brief answers)](#6-top-50-interview-questions-with-brief-answers)
7. [Top Coding Questions](#7-top-coding-questions)
8. [Mock Interview — Week 2](#8-mock-interview--week-2)

---

## 1. Revision Sheet (topic-by-topic)

### Ch 06 — Classes, Objects & Encapsulation
- **Class** = type/blueprint; **object** = instance in memory (each has its own non-static data).
- `class` vs `struct`: **only** the default access (private vs public) and default inheritance access.
- **Encapsulation** = private data + public interface → protects **invariants**, allows changing internals.
- **Member init list** runs in **declaration order** (not list order) — classic reorder bug.
- **`this`**: `T*` in normal methods, `const T*` in `const` methods.
- **`static` members**: one shared copy, static storage, not in `sizeof`; `inline static` (C++17) defines in header.
- **`const` correctness**; `mutable` for non-logical state (caches/mutex). **`explicit`** blocks implicit conversion.
- **POD** = trivial (memcpy-able) + standard-layout (C-compatible). Member functions/statics don't grow `sizeof`.

### Ch 07 — Inheritance, Composition, Aggregation, Dependency
- **IS-A → inheritance**; **HAS-A owned → composition**; **HAS-A not owned → aggregation**; **USES-A → dependency**.
- **Ctor order**: base(s) → members (declaration order) → derived body; **dtor** reverses.
- `public` inheritance = IS-A (substitutable); `private`/`protected` = implemented-in-terms-of (rare).
- **Name hiding**: a derived name hides all base overloads → `using Base::name;`.
- **Favor composition over inheritance.** EBO: empty base = 0 bytes; empty member ≥ 1.
- Polymorphic base ⇒ virtual destructor (bridge to Ch 08).

### Ch 08 — Polymorphism, Virtual Tables & Object Layout
- **virtual** → dynamic dispatch by the **object's dynamic type**.
- **vtable** per class; **vptr** per object (offset 0). Call: load vptr → index slot → indirect call.
- Size: **+1 pointer** for the first virtual; more virtuals ≠ more vptrs.
- **Virtual destructor** required for `delete` via base pointer (else UB/leak).
- **`override`** catches signature typos; **`final`** blocks override/derive + enables devirtualization.
- **Abstract class** = has a pure virtual (`=0`); can't instantiate → interface.
- Hazards: **slicing**, **virtual calls in ctor/dtor** (resolve to current level), **default args on virtuals** (static type).

### Ch 09 — Casting & RTTI
- **`static_cast`** compile-time (numeric, safe upcast, unchecked downcast, `void*`).
- **`dynamic_cast`** runtime-checked (polymorphic only): ptr→`nullptr`, ref→`throw std::bad_cast`; is-a.
- **`const_cast`** cv only; modifying a truly-const object = **UB**.
- **`reinterpret_cast`** raw bits; deref of incompatible type = aliasing **UB** → prefer `std::bit_cast`.
- **RTTI**: `typeid` (exact type) vs `dynamic_cast` (is-a); both need a polymorphic type; `-fno-rtti` disables.
- Avoid C-style casts; prefer least-powerful cast; prefer **virtual functions** over `dynamic_cast` chains.

### Ch 10 — Operator Overloading & `friend`
- Operators are functions (`a+b` → `operator+(a,b)`); no runtime magic, no size cost.
- **Must be members**: `=`, `[]`, `()`, `->`, conversions. **Prefer free**: symmetric binary + streams.
- Canonical: `+=` member (returns `T&`); `+` free via `+=` (first arg by value). Postfix `++(int)` returns old value.
- **C++20 `<=>`** + defaulted `==` generate all six comparisons.
- **`friend`** grants private access; not inherited/transitive; doesn't break encapsulation.
- Never overload `&&`, `||`, `,` (lose short-circuit/sequencing). Make conversions `explicit`.

### Ch 11 — Copy & Move, Rule of 0/3/5
- **6 special members**: default ctor, dtor, copy ctor, copy=, move ctor, move=.
- **Shallow copy** of a raw pointer = double free; **deep copy** = new storage + contents.
- **Move** = steal + null source → O(1); moved-from = valid but unspecified.
- **`std::move`** = cast to rvalue (enables move, does nothing itself).
- **Rule of Zero** (own nothing raw → write none) ★ > **Five** (dtor+2 copy+2 move) > **Three**.
- User dtor/copy suppresses implicit **moves**; user move deletes implicit **copies**. `= default`/`= delete`.
- **RVO** guaranteed for prvalues (C++17); never `return std::move(local)`. **`noexcept` moves** → vector moves on growth.
- **copy-and-swap**: by-value param + `noexcept` swap → self-assignment + strong exception safety.

### Ch 12 — CRTP, Multiple Inheritance, Diamond, Slicing
- **Slicing**: copy derived→base value drops derived parts → use refs/pointers/`unique_ptr`.
- **MI**: multiple bases (best for interfaces); ambiguous names must be **qualified**.
- **Diamond**: shared ancestor duplicated → **`virtual` inheritance** = single shared base (built by most-derived).
- **MI layout**: bases concatenated; non-first base pointer is **offset-adjusted** (`reinterpret_cast` breaks it).
- **CRTP**: `class D : Base<D>` → **compile-time** polymorphism, inlinable, no vtable; but **closed set**.
- CRTP vs virtual: static/zero-cost/closed vs runtime/vptr/open.

### Ch 13 — SOLID
- **S** one reason to change; **O** extend by adding not editing; **L** subtypes honor base contract; **I** small interfaces; **D** depend on abstractions + inject.
- Goal: **low coupling + high cohesion**; depend on abstractions, not details.
- Classic violations: God class (S), `switch(type)` (O), Square/Rectangle (L), fat interface (I), hard-coded dependency (D).
- **DIP = principle; DI = technique.** Balance with **DRY/KISS/YAGNI**.

### Ch 14 — References
- Reference = non-null, must-init, non-rebindable **alias**; pointer = nullable/rebindable/arithmetic.
- **Value categories**: lvalue (identity/persists), prvalue (pure temp), xvalue (`std::move`). rvalue = prvalue|xvalue.
- `T&` binds modifiable lvalues; `const T&` binds everything (+lifetime-extends a **local**-bound temporary); `T&&` binds rvalues.
- **Forwarding reference** = deduced `T&&`/`auto&&` → binds both; **reference collapsing** (only `&& &&`→`&&`).
- **`std::move`** unconditional cast; **`std::forward<T>`** conditional → **perfect forwarding**. A **named rvalue ref is an lvalue**.
- **Dangling**: return ref to local, member `const T&`=temporary, ref into reallocated vector → UB.

---

## 2. Formula / Rules Sheet

**Construction / destruction order**
```
Construct: virtual base(s) → non-virtual base(s, decl order) → members (decl order) → body
Destruct : body → members (reverse) → base(s) (reverse)
Stack objects destroyed in REVERSE order of construction.
```

**Object size rules**
```
sizeof(class) = Σ non-static data members + padding
  + 1 pointer if the class has any virtual function (single inheritance)
Member functions / static members / typedefs add 0.
Empty class = 1 byte; empty BASE = 0 bytes (EBO).
```

**Virtual call**
```
p->f()  ≈  (*(p->vptr[slot_of_f]))(p)
```

**Reference binding**
```
              modifiable lvalue | const lvalue | rvalue
   T&               yes         |    no        |  no
   const T&         yes         |    yes       |  yes (+lifetime extend if local)
   T&&              no          |    no        |  yes
```

**Reference collapsing (templates only)**
```
   & &  → &      & && → &      && & → &      && && → &&   (only && && stays &&)
```

**move vs forward**
```
   std::move(x)       = static_cast<T&&>(x)              // ALWAYS rvalue
   std::forward<T>(x) = static_cast<T&&>(x) if T is/was rvalue, else lvalue  // conditional
```

**Rule of 0/3/5 decision**
```
   Own a raw resource?  NO  → Rule of ZERO (write none; use vector/string/unique_ptr)  ★
                        YES → Rule of FIVE (dtor + copy-ctor + copy= + move-ctor + move=)
   (Rule of THREE = C++98 subset: dtor + copy-ctor + copy=)
```

**Special-member auto-generation**
```
   user destructor OR any copy op  ⇒  MOVE ops NOT generated (silent copies)
   user move op                    ⇒  COPY ops DELETED (unless = default)
   → state intent with = default / = delete
```

**Cast selection (least powerful first)**
```
   numeric / safe upcast / void*      → static_cast
   checked downcast (polymorphic)     → dynamic_cast (nullptr / bad_cast)
   add/remove const                   → const_cast (never modify a truly-const object)
   raw bits / ptr↔int                 → reinterpret_cast (prefer std::bit_cast for punning)
   NEVER use C-style (T)x
```

**Operator placement**
```
   members: = [] () ->  and conversion operators
   free   : symmetric binary (+ - * == < ...) and streams (<< >>)
   += member returns T& ; + free via +=(first arg by value, returns T)
   postfix: T operator++(int) returns OLD value ; prefix: T& operator++()
   C++20:  auto operator<=>(const T&) const = default; + bool operator==(...)=default;
```

---

## 3. One-Screen Cheat Sheet

```text
┌──────────────────────────── WEEK 2 — OOP & REFERENCES ────────────────────────────┐
│ CLASS vs STRUCT: only default access (private vs public)                            │
│ INIT LIST: runs in DECLARATION order  |  this: const T* in const methods            │
│ static member: shared, static storage, not in sizeof (inline static → header)       │
│ explicit: blocks implicit conversion  |  POD = trivial + standard-layout            │
│                                                                                     │
│ RELATIONSHIPS: IS-A inherit | HAS-A owned compose | HAS-A ref aggregate | USES-A dep │
│ CTOR: base→members(decl)→body ; DTOR reverses  |  FAVOR COMPOSITION                  │
│ name hiding → using Base::name;  |  EBO: empty base = 0 bytes                        │
│                                                                                     │
│ VIRTUAL: dispatch by dynamic type ; vtable/class, vptr/object(offset0); +1 ptr size  │
│ virtual ~Base()  (delete via base ptr) ; override/final ; pure virtual(=0)=abstract  │
│ hazards: slicing, virtual-in-ctor/dtor(base level), default args on virtual(static)  │
│                                                                                     │
│ CASTS: static(compile) dynamic(runtime,null/throw) const(cv;UB if mod) reinterpret   │
│ RTTI: typeid=exact, dynamic_cast=is-a ; polymorphic only ; -fno-rtti disables        │
│                                                                                     │
│ OPERATORS: members = [] () -> conv ; free symmetric+streams ; <=> gen all 6          │
│ friend: grants private access, not inherited/transitive ; never overload && || ,     │
│                                                                                     │
│ COPY/MOVE: shallow=double free ; deep=new+copy ; move=steal+null (O(1))              │
│ std::move=cast-to-rvalue ; RULE of 0>5>3 ; noexcept moves→vector moves               │
│ RVO guaranteed(prvalue,C++17); never return std::move(local); copy-and-swap          │
│                                                                                     │
│ SLICING: base value copy drops derived → use refs/ptrs/unique_ptr                    │
│ DIAMOND: virtual inheritance → 1 shared base (most-derived builds it)                │
│ MI: non-first base ptr offset-adjusted ; CRTP: Base<Derived> = static polymorphism   │
│                                                                                     │
│ SOLID: S one reason O extend-not-edit L substitutable I small-iface D inject-abstr    │
│                                                                                     │
│ REFERENCE: alias (non-null, must-init, no rebind)                                    │
│ const T& binds all (+extend local temp) ; T&& = rvalue ; deduced T&& = forwarding    │
│ move=unconditional, forward=conditional ; named rvalue-ref is an LVALUE              │
│ DANGLING: return ref to local / member const T&=temp / ref into reallocated vector    │
│                                                                                     │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file                     │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Flash Cards

> Cover the answer; recall it; flip. (Q → A)

1. **class vs struct?** → Only default access: `class`=private, `struct`=public.
2. **Init-list order?** → Declaration order in the class, not the list order.
3. **`this` in a const method?** → `const T*`.
4. **Do member functions affect `sizeof`?** → No; only non-static data (+vptr).
5. **What does `explicit` do?** → Blocks implicit conversions from a 1-arg ctor / conversion op.
6. **Empty class size?** → 1 byte (empty base = 0 via EBO).
7. **IS-A vs HAS-A?** → IS-A inheritance; HAS-A composition/aggregation.
8. **Composition vs aggregation?** → Owned (dies together) vs referenced (independent lifetimes).
9. **Construction order in a hierarchy?** → Base → members (decl order) → derived body.
10. **Fix name hiding?** → `using Base::name;`.
11. **What is a vtable / vptr?** → Per-class table of virtual fn pointers / per-object pointer to it (offset 0).
12. **Object size with virtuals?** → +1 pointer (vptr), regardless of virtual count.
13. **Why virtual destructor?** → Correct destruction through a base pointer (else UB/leak).
14. **override vs final?** → Checks a real override / blocks further override or derivation.
15. **Abstract class?** → Has a pure virtual (`=0`); can't be instantiated.
16. **Object slicing?** → By-value copy to base drops derived parts + polymorphism.
17. **Virtual call in a constructor resolves to?** → The base (current) version.
18. **static_cast vs dynamic_cast downcast?** → Unchecked (UB if wrong) vs runtime-checked (null/throw).
19. **When is const_cast UB?** → Modifying an object originally declared `const`.
20. **typeid vs dynamic_cast?** → Exact type vs is-a.
21. **Which operators must be members?** → `=`, `[]`, `()`, `->`, conversions.
22. **Why is `<<` a free/friend?** → Left operand is `std::ostream` (not yours).
23. **Postfix `++` signature?** → `T operator++(int)`, returns the old value.
24. **What does `<=>` do?** → Generates all six comparisons (with defaulted `==`).
25. **Does `friend` break encapsulation?** → No; a deliberate, class-chosen grant.
26. **What is a shallow copy bug?** → Two objects share a raw pointer → double free.
27. **What does `std::move` do?** → Casts to rvalue; enables (not performs) a move.
28. **Rule of Zero/Three/Five?** → Own nothing (0) / own resource pre-C++11 (3) / with moves (5). Prefer 0.
29. **Why `noexcept` moves?** → So `std::vector` moves (not copies) on reallocation.
30. **What is RVO?** → Return value constructed in place; guaranteed for prvalues (C++17).
31. **copy-and-swap benefits?** → Self-assignment + strong exception safety; handles copy & move.
32. **Diamond fix?** → `virtual` inheritance → one shared base (built by most-derived).
33. **CRTP?** → `class D : Base<D>` → compile-time polymorphism, no vtable.
34. **CRTP vs virtual?** → Static/zero-cost/closed vs runtime/vptr/open.
35. **Why do MI base pointers differ in address?** → Non-first base subobject sits at an offset.
36. **SOLID letters?** → SRP, OCP, LSP, ISP, DIP.
37. **LSP classic violation?** → Square/Rectangle with independent setters.
38. **DIP vs DI?** → Principle (depend on abstractions) vs technique (inject the dependency).
39. **Reference vs pointer?** → Alias (non-null, no rebind) vs address (nullable, rebindable).
40. **lvalue vs rvalue?** → Identity/persists vs temporary/movable.
41. **What binds a temporary?** → `const T&` (lifetime-extends locally) or `T&&`.
42. **Forwarding reference?** → Deduced `T&&`/`auto&&`; binds both via reference collapsing.
43. **move vs forward?** → Unconditional vs conditional cast to rvalue.
44. **Is a named `T&&` an lvalue or rvalue?** → An lvalue (it has a name).
45. **#1 reference bug?** → Dangling reference (return ref to local, etc.).
46. **How to store references in a container?** → `std::reference_wrapper` / pointers.
47. **When does lifetime extension NOT apply?** → Through returns or class members.
48. **How to pass a big read-only object?** → `const T&`.
49. **Sink parameter idiom?** → Pass by value + `std::move` into the member.
50. **Prefer composition or inheritance?** → Composition, unless a true substitutable IS-A.

---

## 5. Common Mistakes (Week-wide)

- **Initializer list not in declaration order** → uses uninitialized members (`-Wreorder`).
- **Shallow copy of a raw-owning class** → double free; forgot Rule of 3/5 (or should be Rule of 0).
- **Missing `virtual` destructor** on a polymorphic base → UB/leak on `delete base_ptr`.
- **Object slicing** via `vector<Base>`, `Base b = derived;`, `void f(Base)` → use pointers/refs/`unique_ptr`.
- **Forgetting `override`** → silent non-override; base version keeps running.
- **Non-`noexcept` move** → `std::vector` copies on growth (silent perf regression).
- **`return std::move(local)`** → inhibits NRVO.
- **Using a moved-from object's value** → it's empty/unspecified.
- **`std::move` on a forwarding reference** (should be `std::forward`) → steals lvalue arguments.
- **Assuming a named rvalue reference is an rvalue** → it's an lvalue; `std::move`/`forward` again.
- **Returning a reference to a local / binding a member `const T&` to a temporary** → dangling.
- **C-style casts** → may silently `reinterpret`; use named casts.
- **`dynamic_cast` on a non-polymorphic type** → compile error (add a virtual).
- **Modifying a truly-`const` object via `const_cast`** → UB.
- **Symmetric operator as a member** → `2 + money` fails; make it free.
- **Overloading `&&`/`||`/`,`** → lose short-circuit/sequencing.
- **Non-virtual diamond** → duplicated base, ambiguous access; use `virtual` inheritance.
- **`reinterpret_cast` across MI bases** → skips pointer adjustment.
- **Inheriting for reuse where IS-A/Liskov fails** (`Stack : vector`) → compose instead.
- **Over-abstracting (interface everywhere)** → violates KISS/YAGNI.

---

## 6. Top 50 Interview Questions (with brief answers)

1. **Difference between class and struct in C++?** → Only default member/inheritance access (private vs public). [Ch 06](ch06-classes-objects.md)
2. **What is encapsulation and why does it matter?** → Bundling data + behavior and hiding representation to protect invariants and allow safe change. [Ch 06](ch06-classes-objects.md)
3. **Explain the member initializer list and its order.** → Initializes members before the body, in **declaration** order; `const`/reference members must use it. [Ch 06](ch06-classes-objects.md)
4. **What does `explicit` do?** → Prevents a constructor/conversion operator from being used for implicit conversions. [Ch 06](ch06-classes-objects.md)
5. **Do member functions increase object size?** → No; only non-static data members (and the vptr) do. [Ch 06](ch06-classes-objects.md)
6. **Where do static members live?** → Static storage, one shared copy; not part of `sizeof`. [Ch 06](ch06-classes-objects.md)
7. **What is a POD / trivial / standard-layout type?** → memcpy-able + C-compatible layout; no virtuals, trivial special members. [Ch 06](ch06-classes-objects.md)
8. **Inheritance vs composition vs aggregation vs dependency?** → IS-A / HAS-A owned / HAS-A not owned / USES-A. [Ch 07](ch07-inheritance-composition.md)
9. **When prefer composition over inheritance?** → Almost always unless a true substitutable IS-A with polymorphism (e.g., `Stack : vector` is wrong). [Ch 07](ch07-inheritance-composition.md)
10. **Construction/destruction order in a hierarchy?** → Base → members (decl order) → derived body; destruction reverses. [Ch 07](ch07-inheritance-composition.md)
11. **What is name hiding and how to fix it?** → A derived name hides all base overloads; `using Base::name;`. [Ch 07](ch07-inheritance-composition.md)
12. **public vs private inheritance?** → IS-A vs implemented-in-terms-of. [Ch 07](ch07-inheritance-composition.md)
13. **How does a virtual call work?** → Load the object's vptr → index the vtable slot → indirect call. [Ch 08](ch08-polymorphism-vtables.md)
14. **vtable vs vptr?** → Table per class of virtual fn pointers; pointer per object (offset 0) to it. [Ch 08](ch08-polymorphism-vtables.md)
15. **How much does virtual add to object size?** → One pointer (vptr), regardless of virtual count. [Ch 08](ch08-polymorphism-vtables.md)
16. **Why must a polymorphic base have a virtual destructor?** → So `delete base_ptr` runs the derived destructor; else UB/leak. [Ch 08](ch08-polymorphism-vtables.md)
17. **Compile-time vs runtime polymorphism?** → Overloading/templates/CRTP vs virtual functions. [Ch 08](ch08-polymorphism-vtables.md)/[Ch 12](ch12-crtp-multiple-inheritance.md)
18. **What is object slicing?** → Copying a derived into a base value drops derived data + polymorphism. [Ch 08](ch08-polymorphism-vtables.md)/[Ch 12](ch12-crtp-multiple-inheritance.md)
19. **What happens if you call a virtual in a constructor?** → It resolves to the base (current) version. [Ch 08](ch08-polymorphism-vtables.md)
20. **What does `override`/`final` buy you?** → Compile-time override checking / block further override & enable devirtualization. [Ch 08](ch08-polymorphism-vtables.md)
21. **What is an abstract class?** → One with a pure virtual (`=0`); can't be instantiated; defines an interface. [Ch 08](ch08-polymorphism-vtables.md)
22. **Name the four casts and their uses.** → static (compile), dynamic (runtime-checked), const (cv), reinterpret (bits). [Ch 09](ch09-casting-rtti.md)
23. **static_cast vs dynamic_cast for downcasting?** → Unchecked (UB if wrong) vs runtime-checked (null/throw), needs a polymorphic type. [Ch 09](ch09-casting-rtti.md)
24. **When is `const_cast` UB?** → Modifying an object that was originally declared `const`. [Ch 09](ch09-casting-rtti.md)
25. **Why avoid `reinterpret_cast` / C-style casts?** → Strict-aliasing UB / portability; C-style may silently `reinterpret`. Prefer `std::bit_cast`/named casts. [Ch 09](ch09-casting-rtti.md)
26. **typeid vs dynamic_cast?** → Exact dynamic type vs is-a; both need RTTI/polymorphic type. [Ch 09](ch09-casting-rtti.md)
27. **Member vs non-member operator?** → `= [] () ->`/conversions are members; symmetric binary + streams are free. [Ch 10](ch10-operator-overloading.md)
28. **Why is `operator<<` a non-member/friend?** → Left operand is `std::ostream` you don't own. [Ch 10](ch10-operator-overloading.md)
29. **Prefix vs postfix `++`?** → Prefix `T&`; postfix `T operator++(int)` returns old value (costlier). [Ch 10](ch10-operator-overloading.md)
30. **What is the spaceship operator?** → C++20 `<=>` (+defaulted `==`) generates all six comparisons. [Ch 10](ch10-operator-overloading.md)
31. **Which operators can't be overloaded?** → `::`, `.`, `.*`, `?:`, `sizeof`, `typeid`, named casts. [Ch 10](ch10-operator-overloading.md)
32. **Why not overload `&&`/`||`?** → Overloads lose short-circuit evaluation. [Ch 10](ch10-operator-overloading.md)
33. **What does `friend` do and does it break encapsulation?** → Grants private access; no (deliberate, class-controlled). [Ch 10](ch10-operator-overloading.md)
34. **What is the Rule of Three/Five/Zero?** → Own a resource → 3 (dtor+copy) → 5 (+move); own nothing raw → 0. Prefer Zero. [Ch 11](ch11-copy-move-rule-of-five.md)
35. **What does `std::move` do?** → Casts to rvalue so the move overload is chosen; does no work itself. [Ch 11](ch11-copy-move-rule-of-five.md)
36. **Shallow vs deep copy?** → Duplicate the pointer (shared → double free) vs new storage + contents. [Ch 11](ch11-copy-move-rule-of-five.md)
37. **Why must moves be `noexcept`?** → `std::vector` moves elements on reallocation only if the move is `noexcept`. [Ch 11](ch11-copy-move-rule-of-five.md)
38. **What is copy elision / RVO?** → Constructing the return in place; guaranteed for prvalues (C++17). Don't `return std::move(local)`. [Ch 11](ch11-copy-move-rule-of-five.md)
39. **State of a moved-from object?** → Valid but unspecified; destructible/assignable. [Ch 11](ch11-copy-move-rule-of-five.md)
40. **Explain copy-and-swap.** → By-value param + `noexcept` swap → self-assignment + strong exception safety. [Ch 11](ch11-copy-move-rule-of-five.md)
41. **Explain the diamond problem and its fix.** → Shared ancestor duplicated → ambiguity; `virtual` inheritance → one shared base. [Ch 12](ch12-crtp-multiple-inheritance.md)
42. **What is CRTP and when to use it?** → `class D : Base<D>` for static polymorphism/mixins; zero runtime cost, closed set. [Ch 12](ch12-crtp-multiple-inheritance.md)
43. **Why do MI base pointers to one object differ?** → Non-first base subobjects sit at offsets (pointer adjustment). [Ch 12](ch12-crtp-multiple-inheritance.md)
44. **What does SOLID stand for?** → SRP, OCP, LSP, ISP, DIP. [Ch 13](ch13-solid.md)
45. **Give an LSP violation.** → Square/Rectangle with independent setters breaks the base contract. [Ch 13](ch13-solid.md)
46. **DIP vs dependency injection?** → Principle (depend on abstractions) vs technique (pass the dependency in). [Ch 13](ch13-solid.md)
47. **References vs pointers?** → Alias (non-null, must-init, no rebind) vs address (nullable, rebindable, arithmetic). [Ch 14](ch14-references.md)
48. **lvalue vs rvalue; what binds a temporary?** → Identity/persists vs temporary/movable; `const T&` or `T&&` binds a temporary. [Ch 14](ch14-references.md)
49. **`std::move` vs `std::forward`?** → Unconditional vs conditional cast to rvalue; forward preserves the caller's category. [Ch 14](ch14-references.md)
50. **What is a dangling reference and how to avoid it?** → A reference to a dead object; return by value, don't bind members to temporaries, mind container reallocation. [Ch 14](ch14-references.md)

---

## 7. Top Coding Questions

> Full worked solutions appear in each chapter's exercises; here are the canonical problems to be able to write from scratch under time pressure.

1. **`String` with Rule of Five** — deep copy, `noexcept` move, copy-and-swap `operator=`; prove self-assignment safety. ([Ch 11](ch11-copy-move-rule-of-five.md))
   ```cpp
   class Str {
       char* p_ = nullptr; std::size_t n_ = 0;
   public:
       Str() = default;
       Str(const char* s) : n_(std::char_traits<char>::length(s)), p_(new char[n_+1]) { std::copy(s, s+n_+1, p_); }
       ~Str() { delete[] p_; }
       Str(const Str& o) : n_(o.n_), p_(new char[o.n_+1]) { std::copy(o.p_, o.p_+n_+1, p_); }
       Str(Str&& o) noexcept : p_(o.p_), n_(o.n_) { o.p_=nullptr; o.n_=0; }
       Str& operator=(Str o) noexcept { swap(o); return *this; }
       void swap(Str& o) noexcept { std::swap(p_,o.p_); std::swap(n_,o.n_); }
   };
   ```
2. **Shape hierarchy with a `clone()`** — pure-virtual `area()`/`name()`, `virtual ~`, covariant/`unique_ptr` clone; iterate `vector<unique_ptr<Shape>>`. ([Ch 08](ch08-polymorphism-vtables.md))
3. **Draw + implement a `Base`/`Derived` with 2 virtual methods** and explain the vtable/vptr layout. ([Ch 08](ch08-polymorphism-vtables.md))
4. **`Money` value type** — integer cents; `+ - += -= == <=> <<`; free symmetric operators. ([Ch 10](ch10-operator-overloading.md))
5. **`Matrix`/`Complex`/`Vector3`** with arithmetic + stream operators (`+=` member, `+` free). ([Ch 10](ch10-operator-overloading.md))
6. **Fix a double-free** by adding a deep copy ctor / converting to `std::vector` (Rule of Zero). ([Ch 11](ch11-copy-move-rule-of-five.md))
7. **Move-only `FileHandle`/`unique_ptr`-like** — `= delete` copies, `noexcept` moves, `operator*`/`operator->`. ([Ch 11](ch11-copy-move-rule-of-five.md)/[Ch 10](ch10-operator-overloading.md))
8. **Perfect-forwarding factory** `make<T>(Args&&...)` using `std::forward`. ([Ch 14](ch14-references.md))
9. **CRTP mixin** — `Ordered<D>` giving `>,<=,>=,!=` from `<` and `==`. ([Ch 12](ch12-crtp-multiple-inheritance.md))
10. **Diamond with virtual inheritance** — show a single shared base and correct construction. ([Ch 12](ch12-crtp-multiple-inheritance.md))
11. **DIP refactor** — extract an `IMessageSender`/`ILogger`, inject it, unit-test with a mock. ([Ch 13](ch13-solid.md))
12. **OCP shape-area** — add a new shape with zero edits to the calculator. ([Ch 13](ch13-solid.md))
13. **`SafeArray`** with bounds-checked const/non-const `operator[]`. ([Ch 10](ch10-operator-overloading.md))
14. **`checked_cast<T>`** using `dynamic_cast` + throw on failure. ([Ch 09](ch09-casting-rtti.md))
15. **`Singleton`** (Meyers') and explain thread-safety since C++11. ([Ch 06](ch06-classes-objects.md))

---

## 8. Mock Interview — Week 2

> **Format:** 45 minutes. Simulates the Saturday design + concepts round. Try answering aloud before reading the "what a strong answer covers" notes.

### Part A — Warm-up concepts (10 min)
1. "Walk me through what happens, memory-wise, when I write `Derived d;` for a class with one base and two members, one of which is virtual." — *Strong answer: vptr set (base ctor then derived ctor updates it), base subobject at offset 0, members in declaration order, +1 pointer for the vptr; destruction reverses.* ([Ch 07](ch07-inheritance-composition.md)/[Ch 08](ch08-polymorphism-vtables.md))
2. "What's the difference between `std::move` and `std::forward`, and where is each used?" — *Unconditional vs conditional cast to rvalue; move on owned values, forward on forwarding references in generic code.* ([Ch 14](ch14-references.md))

### Part B — Design task (20 min)
**Prompt:** "Design a **shape hierarchy**. Support computing area, drawing, and making a deep copy (`clone`). Show how you'd store a mixed collection of shapes and iterate over them. Then explain what happens if I store them **by value** in a `std::vector<Shape>`."

*What a strong answer covers:*
- An **abstract** `Shape` interface: pure virtual `area()`, `draw()`, and `clone()` returning `std::unique_ptr<Shape>`; **`virtual ~Shape() = default;`**. ([Ch 08](ch08-polymorphism-vtables.md))
- Concrete `Circle`/`Rectangle` overriding with `override`.
- Storage as **`std::vector<std::unique_ptr<Shape>>`** and a range-for calling virtuals through the base pointer.
- Storing by value in `std::vector<Shape>` **won't compile** (abstract) — and if `Shape` were concrete, it would **slice**. Explain slicing. ([Ch 12](ch12-crtp-multiple-inheritance.md))
- **Follow-ups you should nail:**
  - *"Why virtual destructor?"* → correct destruction via base pointer. ([Ch 08](ch08-polymorphism-vtables.md))
  - *"`dynamic_cast` cost?"* → RTTI walk; prefer virtual functions over cast chains. ([Ch 09](ch09-casting-rtti.md))
  - *"Move vs copy of a shape; copy elision?"* → `clone` for polymorphic copy; RVO for value returns. ([Ch 11](ch11-copy-move-rule-of-five.md))
  - *"How would you make this design open to new shapes without editing existing code?"* → OCP via the interface. ([Ch 13](ch13-solid.md))

### Part C — Rule of Five implementation (10 min)
**Prompt:** "Implement a `Buffer` class that owns a heap `int[]`. Give it correct copy and move semantics with a swap-based assignment. Then tell me what breaks if the move constructor isn't `noexcept`."

*What a strong answer covers:*
- Deep copy ctor; **`noexcept`** move ctor (steal + null); **copy-and-swap** `operator=`; `noexcept swap`. ([Ch 11](ch11-copy-move-rule-of-five.md))
- Self-assignment safety and the **strong exception guarantee** from copy-and-swap.
- Without `noexcept`, **`std::vector<Buffer>` copies (not moves) on reallocation** → big perf regression.
- Bonus: mention **Rule of Zero** — using `std::vector<int>` would make all five unnecessary. ([Ch 11](ch11-copy-move-rule-of-five.md))

### Part D — Rapid fire (5 min)
- "class vs struct?" → default access. ([Ch 06](ch06-classes-objects.md))
- "diamond fix?" → virtual inheritance. ([Ch 12](ch12-crtp-multiple-inheritance.md))
- "why not overload `&&`?" → loses short-circuit. ([Ch 10](ch10-operator-overloading.md))
- "LSP example?" → Square/Rectangle. ([Ch 13](ch13-solid.md))
- "dangling reference example?" → return a reference to a local. ([Ch 14](ch14-references.md))
- "CRTP vs virtual?" → compile-time/zero-cost/closed vs runtime/vptr/open. ([Ch 12](ch12-crtp-multiple-inheritance.md))

### Self-scoring checkpoint
- [ ] I can **draw a vtable** for a 2-level hierarchy and trace a virtual call. ([Ch 08](ch08-polymorphism-vtables.md))
- [ ] I can **implement Rule of Five** with no leaks and self-assignment safety. ([Ch 11](ch11-copy-move-rule-of-five.md))
- [ ] I can **explain object slicing and the diamond problem** with diagrams. ([Ch 12](ch12-crtp-multiple-inheritance.md))
- [ ] I can **pick member vs free** for any operator and justify it. ([Ch 10](ch10-operator-overloading.md))
- [ ] I can **choose the right cast** and explain each cast's danger. ([Ch 09](ch09-casting-rtti.md))
- [ ] I can **refactor toward SOLID** and know when *not* to over-abstract. ([Ch 13](ch13-solid.md))
- [ ] I can explain **`std::move`/`std::forward`, value categories, and dangling references**. ([Ch 14](ch14-references.md))

---

*End of Week 2 Revision. Back to [Week 2 Overview](README.md) · Onward to [Week 3 — Memory Management & Pointers](../week-03-memory-pointers/README.md).*
