# Appendix A — 500 Most-Asked C++ Interview Questions

> **How to use this appendix.** These are the 500 questions most frequently asked in SDE-II / SE-II C++ interviews at product companies. Each question is tagged with **Frequency** (⭐⭐⭐⭐ Very Frequent · ⭐⭐⭐ Frequent · ⭐⭐ Occasional · ⭐ Rare) and **Difficulty** (Easy · Medium · Hard). Answers are concise but complete — a strong verbal answer, sometimes with a minimal C++17/20 snippet. All code compiles with `g++ -std=c++20 -Wall -Wextra -Wpedantic`.
>
> **Cross-references** point back to the main chapters (e.g., *Ch 18*) where a topic is taught in full.

## Section Index

| # | Section | Questions | Range |
|---|---------|:---------:|:-----:|
| 1 | Language Basics & the Build Model | 60 | 1–60 |
| 2 | Object-Oriented Programming | 60 | 61–120 |
| 3 | Memory Management | 40 | 121–160 |
| 4 | Pointers | 30 | 161–190 |
| 5 | STL (Containers, Iterators, Algorithms) | 50 | 191–240 |
| 6 | Templates | 35 | 241–275 |
| 7 | Modern C++ (11/14/17/20) | 40 | 276–315 |
| 8 | Concurrency & Multithreading | 45 | 316–360 |
| 9 | Operating System Concepts | 30 | 361–390 |
| 10 | Networking Basics | 25 | 391–415 |
| 11 | Data Structures & Algorithms | 45 | 416–460 |
| 12 | System Design & LLD | 25 | 461–485 |
| 13 | Behavioral | 15 | 486–500 |
| | **Total** | **500** | |

---

## Section 1 — Language Basics & the Build Model (Questions 1–60)

**1. What are the phases of C++ compilation?** ⭐⭐⭐⭐ · Medium
Translation proceeds through preprocessing (macro/`#include` expansion), compilation (source → assembly/IR with syntax and semantic checks), assembly (assembly → object files with machine code and a symbol table), and linking (object files + libraries → an executable, resolving symbols). The preprocessor produces a *translation unit*; each `.cpp` becomes one object file; the linker merges them and lays out the final binary. See *Ch 01*.

**2. What is a translation unit?** ⭐⭐⭐ · Easy
A translation unit is a single source file after the preprocessor has run — i.e., the `.cpp` plus all headers it `#include`s, with macros expanded and conditional directives resolved. The compiler processes exactly one translation unit at a time, which is why declarations must be visible within each unit and why the ODR governs entities shared across units.

**3. Declaration vs definition — what's the difference?** ⭐⭐⭐⭐ · Easy
A *declaration* introduces a name and its type so the compiler can type-check uses (`extern int x;`, a function prototype). A *definition* additionally allocates storage or provides a body (`int x;`, a function with `{...}`). You may declare an entity many times but define it exactly once (per the ODR).

**4. State the One Definition Rule (ODR).** ⭐⭐⭐ · Medium
Every entity must have exactly one definition across the whole program; a variable or function may be *declared* multiple times but *defined* once. Inline functions, templates, and class definitions may appear in multiple translation units provided every definition is token-for-token identical. Violating the ODR is undefined behavior, often surfacing as duplicate-symbol linker errors.

**5. What does `inline` actually mean in modern C++?** ⭐⭐⭐ · Medium
`inline` primarily relaxes the ODR: it permits multiple identical definitions across translation units and tells the linker to merge them into one. It is only a *hint* about literal inlining of the call — the compiler decides that independently. C++17 added `inline` variables, enabling header-only definition of globals and `static` class members.

**6. What is the difference between `#include <>` and `#include ""`?** ⭐⭐⭐ · Easy
Angle brackets search the implementation-defined system/include paths first (standard library, `-I` directories), while quotes search the current file's directory first and then fall back to the system paths. Use quotes for your own project headers and angle brackets for system/third-party headers.

**7. What are header guards and why use `#pragma once`?** ⭐⭐⭐⭐ · Easy
Header guards (`#ifndef X / #define X / ... / #endif`) prevent a header's contents from being included more than once per translation unit, avoiding redefinition errors. `#pragma once` is a non-standard but universally supported single-line equivalent that is faster and avoids macro-name collisions, though include guards remain the portable choice.

**8. Static vs dynamic linking — trade-offs?** ⭐⭐⭐ · Medium
Static linking copies library code into the executable at build time: larger binaries, no runtime dependency, and version isolation. Dynamic linking resolves shared libraries (`.so`/`.dll`) at load/run time: smaller binaries, shared memory across processes, and easy patching, but you must ship compatible libraries and pay symbol-resolution cost. HFT and container images often prefer static for reproducibility.

**9. What is name mangling and why does `extern "C"` exist?** ⭐⭐⭐ · Medium
The C++ compiler encodes function signatures (namespaces, parameter types, etc.) into symbol names so overloading and namespaces can coexist at link time. `extern "C"` disables mangling for a declaration so it uses a plain C symbol, enabling interop with C libraries and stable ABIs across the FFI boundary.

**10. What is the difference between `const` and `constexpr`?** ⭐⭐⭐⭐ · Medium
`const` means "cannot be modified after initialization"; the value may still be computed at runtime. `constexpr` means "usable in a constant expression" — it must be initializable at compile time and can be used for array sizes, template arguments, etc. Every `constexpr` object is implicitly `const`, but not every `const` object is `constexpr`.

**11. `constexpr` vs `consteval` vs `constinit`?** ⭐⭐⭐ · Hard
`constexpr` *may* run at compile time and falls back to runtime if inputs aren't constant. `consteval` (C++20) declares an *immediate function* that **must** produce a compile-time result on every call. `constinit` (C++20) guarantees a variable has *static initialization* (no dynamic init), preventing the static-initialization-order fiasco without implying `const`.

**12. What is the static initialization order fiasco?** ⭐⭐⭐ · Hard
The order of dynamic initialization of non-local `static`/global objects across different translation units is unspecified, so one global's constructor may use another that isn't yet initialized. Fixes include the Construct-On-First-Use idiom (a function returning a `static` local), `constinit`, or avoiding cross-TU global dependencies entirely.

**13. What is `auto` type deduction and when does it drop qualifiers?** ⭐⭐⭐⭐ · Medium
`auto` deduces the type of an initializer using template-argument-deduction rules. By value, it strips top-level `const`/`volatile` and references (`auto x = cref;` gives a non-const copy). Use `const auto&` to bind without copying, or `decltype(auto)` to preserve references and cv-qualifiers exactly.

**14. `auto` vs `decltype` vs `decltype(auto)`?** ⭐⭐⭐ · Hard
`auto` uses template deduction (decays, drops references). `decltype(expr)` yields the *declared* type of an expression, preserving references and const, and distinguishes id-expressions from parenthesized lvalues. `decltype(auto)` deduces using `decltype` rules — essential for perfect-forwarding return types where reference-ness must be kept.

**15. What are structured bindings?** ⭐⭐⭐ · Easy
C++17 structured bindings unpack a tuple-like object, array, or struct into named variables: `auto [k, v] = *map.begin();`. They improve readability when iterating maps or returning multiple values, and can bind by reference (`auto&`) to modify the source.

**16. What is the difference between `struct` and `class`?** ⭐⭐⭐⭐ · Easy
The only language-level differences are default access (public for `struct`, private for `class`) and default inheritance access. By convention, `struct` is used for passive aggregates of public data and `class` for types with invariants and encapsulated behavior.

**17. What is an lvalue vs an rvalue?** ⭐⭐⭐⭐ · Medium
An *lvalue* names an object with a stable identity you can take the address of; an *rvalue* is a temporary/expiring value. C++11 refined this into value categories: lvalue, xvalue (expiring, movable), and prvalue (pure temporary). This taxonomy underpins move semantics and reference binding.

**18. What is the difference between `i++` and `++i`?** ⭐⭐⭐ · Easy
`++i` increments and returns a reference to the updated object; `i++` copies the old value, increments, and returns the old copy. For iterators/objects, prefer pre-increment in loops to avoid the extra copy — for built-in ints the compiler usually optimizes both identically.

**19. What is undefined behavior? Give examples.** ⭐⭐⭐⭐ · Medium
UB is a program construct for which the standard imposes no requirements — anything may happen, including "working." Classic examples: signed integer overflow, out-of-bounds access, dereferencing null/dangling pointers, data races, reading uninitialized memory, and violating strict aliasing. Compilers exploit the assumption that UB never occurs, so UB can silently delete checks.

**20. What is the difference between undefined, unspecified, and implementation-defined behavior?** ⭐⭐⭐ · Medium
*Undefined*: no constraints at all (e.g., buffer overflow). *Unspecified*: the standard allows several behaviors but need not document the choice (e.g., order of evaluation of function arguments). *Implementation-defined*: unspecified but the implementation must document it (e.g., `sizeof(int)`).

**21. Explain integer promotion and the usual arithmetic conversions.** ⭐⭐ · Medium
Small integer types (`char`, `short`, `bool`) promote to `int` in most expressions. When operands differ, the *usual arithmetic conversions* bring them to a common type by rank and signedness — a frequent source of signed/unsigned comparison bugs, e.g., `-1 < 0u` is `false`.

**22. What are the fundamental integer and floating types and their guaranteed sizes?** ⭐⭐ · Easy
The standard guarantees ranges, not exact sizes: `char` ≥ 8 bits, `short`/`int` ≥ 16 bits, `long` ≥ 32, `long long` ≥ 64, with `sizeof(char)==1`. Use fixed-width types from `<cstdint>` (`int32_t`, `uint64_t`) when exact layout matters.

**23. Signed vs unsigned: what are the pitfalls?** ⭐⭐⭐ · Medium
Mixing them triggers conversion of the signed value to unsigned, wrapping negatives to huge values; unsigned subtraction underflows silently. Loop counters using `size_t` decrementing below zero wrap around. Prefer signed for arithmetic and only use unsigned for bit manipulation or when modular semantics are wanted.

**24. What is the difference between `NULL`, `0`, and `nullptr`?** ⭐⭐⭐⭐ · Easy
`0` is an integer literal; `NULL` is an implementation macro usually defined as `0`, so both can wrongly resolve to integer overloads. `nullptr` (C++11) has type `std::nullptr_t`, converts to any pointer type but not to integers, resolving overload ambiguity and improving type safety. Always use `nullptr`.

**25. What does `volatile` mean? Is it for threading?** ⭐⭐⭐ · Medium
`volatile` tells the compiler a variable may change outside the program's control (memory-mapped hardware, signal handlers), so it must not cache or reorder those accesses. It does **not** provide atomicity or inter-thread ordering — use `std::atomic` for threading. Conflating the two is a classic mistake.

**26. What is the difference between `#define` constants and `const`/`constexpr`?** ⭐⭐⭐ · Easy
Macros are textual substitutions with no type, no scope, and no debugger visibility, and can cause subtle precedence bugs. `const`/`constexpr` are typed, scoped, respect namespaces, and are visible to tools. Prefer `constexpr`/`const` (or `enum`/`enum class`) over `#define` for constants.

**27. What are function-like macros' dangers?** ⭐⭐ · Medium
They evaluate arguments textually, so `#define SQ(x) x*x` breaks on `SQ(a+b)` and double-evaluates side effects in `SQ(i++)`. Always parenthesize (`((x)*(x))`) or, better, use an `inline`/`constexpr` function or template which is type-safe and evaluates arguments once.

**28. What is the difference between pass-by-value, pass-by-reference, and pass-by-pointer?** ⭐⭐⭐⭐ · Easy
By value copies the argument (safe, but costly for large objects). By reference aliases the caller's object (no copy, can modify, cannot be null, cannot rebind). By pointer also aliases but can be null and reseated, requiring explicit dereference. Prefer `const&` for large read-only inputs.

**29. When should you pass by `const&` vs by value?** ⭐⭐⭐ · Medium
Pass cheap-to-copy types (ints, small structs) by value. Pass large or non-trivially-copyable read-only types by `const&`. If the function needs its own copy anyway and the type is movable, taking by value and moving ("sink" parameter) can be as efficient and simpler.

**30. What is function overloading and how is the best match chosen?** ⭐⭐⭐⭐ · Medium
Overloading lets multiple functions share a name distinguished by parameter list (not return type). Overload resolution ranks viable candidates by conversion quality (exact > promotion > standard conversion > user-defined) and picks the unique best; ambiguity is an error. Return type alone cannot overload.

**31. What are default arguments and their gotchas?** ⭐⭐⭐ · Easy
Default arguments supply values when callers omit trailing parameters. They are bound at the call site and must appear in a declaration visible there, typically the header; redefining them in the definition or across declarations causes errors. Avoid defaults that depend on evaluation order or overload with them ambiguously.

**32. What is the difference between `constexpr` function and a normal function?** ⭐⭐⭐ · Medium
A `constexpr` function *can* be evaluated at compile time when given constant arguments and satisfies restrictions (no runtime-only operations for the constant path). Called with runtime arguments it behaves like an ordinary function. This enables compile-time computation of lookup tables, sizes, etc.

**33. What is namespace and what problem does it solve?** ⭐⭐⭐ · Easy
A namespace groups related names to avoid collisions across libraries. You access members via `ns::name`, `using ns::name;`, or (discouraged in headers) `using namespace ns;`. Anonymous namespaces give internal linkage, and inline namespaces support ABI versioning.

**34. What is argument-dependent lookup (ADL)?** ⭐⭐⭐ · Hard
ADL (Koenig lookup) also searches the namespaces of a function call's argument types for matching functions, which is why `std::cout << x` and unqualified `swap(a,b)` work. It enables customization points but can surprise you by pulling in unexpected overloads.

**35. What is the difference between `using` alias and `typedef`?** ⭐⭐⭐ · Easy
Both create type aliases, but `using Name = Type;` reads left-to-right and, crucially, supports *alias templates* (`template<class T> using Vec = std::vector<T>;`), which `typedef` cannot. Prefer `using` in modern code.

**36. What are the different storage durations?** ⭐⭐⭐ · Medium
*Automatic* (locals, destroyed at scope exit), *static* (whole program lifetime), *thread* (`thread_local`, per-thread), and *dynamic* (`new`/allocator controlled). Storage duration governs when constructors/destructors run and where the object lives.

**37. What does `static` mean in its different contexts?** ⭐⭐⭐⭐ · Medium
At file/namespace scope it gives *internal linkage* (symbol private to the TU). For a local variable it gives *static storage duration* with lazy, thread-safe initialization. For a class member it means one shared instance not tied to any object. Same keyword, three distinct meanings.

**38. What is the difference between `extern` and `static` at file scope?** ⭐⭐⭐ · Medium
`static` at file scope gives internal linkage (name invisible to other TUs). `extern` declares external linkage / references a definition elsewhere. A non-`static`, non-`const` namespace-scope variable has external linkage by default.

**39. Explain the memory layout of a typical C++ program.** ⭐⭐⭐⭐ · Medium
Regions include text/code (read-only instructions), initialized data, BSS (zero-initialized globals), the heap (grows upward, dynamic allocation), and the stack (grows downward, automatic storage). Command-line args/env sit above the stack. Understanding this explains segfaults, stack overflow, and where objects live. See *Ch 15*.

**40. What is stack overflow and what causes it?** ⭐⭐⭐ · Easy
The stack has a fixed size (often 1–8 MB); exceeding it — via unbounded recursion or huge local arrays — corrupts memory and crashes. Fixes: convert deep recursion to iteration, allocate large buffers on the heap, or increase stack size where appropriate.

**41. What is the difference between compile-time and run-time errors?** ⭐⭐⭐ · Easy
Compile-time errors (syntax, type mismatches, failed overload resolution) are caught before execution and are cheap to fix. Run-time errors (segfaults, exceptions, logic bugs) occur during execution and need debugging/testing. C++ pushes many checks to compile time via the type system, `constexpr`, and concepts.

**42. What are `[[nodiscard]]`, `[[maybe_unused]]`, and other attributes?** ⭐⭐ · Easy
Attributes give the compiler standardized hints. `[[nodiscard]]` warns if a return value is ignored (great for error codes/`unique_ptr` factories); `[[maybe_unused]]` silences unused warnings; `[[likely]]`/`[[unlikely]]` guide branch layout; `[[deprecated]]` flags obsolete APIs.

**43. What is short-circuit evaluation?** ⭐⭐⭐ · Easy
`&&` and `||` evaluate their right operand only if needed: `a && b` skips `b` when `a` is false; `a || b` skips `b` when `a` is true. This enables safe guards like `p && p->ok()` and can control side-effect ordering, since there is a sequence point between operands.

**44. What is the comma operator?** ⭐ · Easy
The comma operator evaluates its left operand, discards the result, then evaluates and yields the right operand, with a sequence point between them. It's rarely needed and easily confused with argument separators; overuse hurts readability.

**45. What is the difference between `sizeof` and `strlen`?** ⭐⭐⭐ · Easy
`sizeof` is a compile-time operator giving the storage size in bytes (for `char[N]` it includes the null terminator and counts the array). `strlen` is a runtime function counting characters up to (excluding) the null terminator. `sizeof(ptr)` gives pointer size, not the pointed-to buffer.

**46. What are the sequence points / sequencing rules in C++11+?** ⭐⭐ · Hard
C++11 replaced "sequence points" with *sequenced-before* relationships. Modifying an object and reading/modifying it again without intervening sequencing is UB, so `i = i++ + 1;` is UB. Function argument evaluation order remains unspecified (though indeterminately sequenced), so avoid relying on it.

**47. What is `enum` vs `enum class`?** ⭐⭐⭐⭐ · Easy
Plain `enum` leaks its enumerators into the enclosing scope and implicitly converts to `int`. `enum class` (scoped enum) keeps names scoped (`Color::Red`), has no implicit int conversion, and lets you fix the underlying type. Prefer `enum class` for type safety.

**48. How does `switch` fallthrough work and how do you mark intentional fallthrough?** ⭐⭐ · Easy
Without `break`, control falls through to the next case, which is a common bug. C++17's `[[fallthrough]];` documents intentional fallthrough and suppresses warnings. Cases jumping over an initialization also require a block scope.

**49. What is the difference between `throw`, `noexcept`, and exception specifications?** ⭐⭐⭐ · Medium
`throw expr;` raises an exception; dynamic exception specs (`throw(T)`) are removed. `noexcept` declares a function won't throw — if it does, `std::terminate` runs. `noexcept` enables optimizations (e.g., `vector` move-during-realloc) and is part of the type in C++17.

**50. How does exception handling work under the hood (stack unwinding)?** ⭐⭐⭐ · Hard
When an exception is thrown, the runtime searches up the call stack for a matching handler, destroying automatic objects along the way (stack unwinding) — this is why RAII is essential. Zero-cost EH tables mean no overhead on the happy path but costly throws. An exception escaping a `noexcept` function or a destructor during unwinding calls `terminate`.

**51. What is RAII and why is it central to C++?** ⭐⭐⭐⭐ · Medium
Resource Acquisition Is Initialization ties a resource's lifetime to an object's scope: acquire in the constructor, release in the destructor. Because destructors run deterministically (including during exception unwinding), RAII gives leak-free, exception-safe management of memory, locks, files, and sockets. It's the foundation of smart pointers and lock guards. See *Ch 19*.

**52. What is the difference between `\n` and `std::endl`?** ⭐⭐⭐ · Easy
`'\n'` inserts a newline; `std::endl` inserts a newline **and** flushes the stream buffer. Flushing is costly in loops, so prefer `'\n'` and flush explicitly only when needed (e.g., before blocking or at program exit).

**53. What is the difference between buffered and unbuffered I/O?** ⭐⭐ · Medium
Buffered I/O accumulates data and transfers it in blocks, reducing expensive system calls; unbuffered I/O transfers immediately. `std::cout` is buffered (and tied to `cin`); `std::cerr` is unbuffered for prompt error reporting. Use `sync_with_stdio(false)` to speed up competitive I/O.

**54. What are `constexpr if` and its use?** ⭐⭐⭐ · Medium
`if constexpr (cond)` (C++17) discards the untaken branch at compile time, so it need not even compile for the current template instantiation. It replaces much SFINAE/tag-dispatch boilerplate, enabling clean compile-time branching inside templates.

**55. What is copy elision / RVO / NRVO?** ⭐⭐⭐⭐ · Medium
Return Value Optimization constructs the returned object directly in the caller's storage, eliding the copy/move. Since C++17, elision for prvalues (returning a temporary) is *guaranteed*; NRVO (returning a named local) is permitted but not mandatory. This makes returning by value cheap.

**56. What are C++20 modules and why do they matter?** ⭐⭐ · Medium
Modules replace textual `#include` with a compiled interface (`export module M;`), giving faster builds (no repeated header parsing), true encapsulation (no macro leakage), and order-independent imports. Adoption is gradual due to tooling maturity. See *Ch 37*.

**57. What is the difference between a definition in a header vs a source file?** ⭐⭐⭐ · Medium
Non-inline function/variable *definitions* in a header included by multiple TUs cause ODR/duplicate-symbol errors; put them in one `.cpp`. Headers should hold declarations, templates, `inline`/`constexpr` definitions, and class definitions. This declaration/definition split drives C++'s separate-compilation model.

**58. What is the preprocessor and what are its main directives?** ⭐⭐⭐ · Easy
The preprocessor is a text-substitution pass before compilation. Key directives: `#include` (paste files), `#define`/`#undef` (macros), `#if`/`#ifdef`/`#ifndef`/`#endif` (conditional compilation), `#pragma` (implementation hints), and `#error`. It has no knowledge of C++ types or scope.

**59. What is the difference between `type& ref = x;` and `type* ptr = &x;` at the machine level?** ⭐⭐⭐ · Medium
A reference is an alias with no independent storage guaranteed — often implemented as a pointer, but it cannot be null or reseated and needs no dereference syntax. A pointer is a first-class object holding an address; it can be null, reassigned, and has its own `sizeof`. References express "always valid alias," pointers express "optional/rebindable handle."

**60. What is `std::byte` and how does it differ from `char`?** ⭐⭐ · Easy
`std::byte` (C++17) is a distinct type representing raw memory with only bitwise operations, no arithmetic or character semantics — clearer intent for byte-level code. Unlike `char`/`unsigned char` it won't accidentally participate in integer arithmetic or text handling.

---

## Section 2 — Object-Oriented Programming (Questions 61–120)

**61. What are the four pillars of OOP?** ⭐⭐⭐⭐ · Easy
Encapsulation (bundle data with the operations on it and hide internals behind an interface), Abstraction (expose *what* not *how*), Inheritance (derive types that reuse/extend a base), and Polymorphism (one interface, many behaviors). C++ supports all four with fine control over cost and layout.

**62. What is encapsulation and how does C++ enforce it?** ⭐⭐⭐⭐ · Easy
Encapsulation hides implementation behind access specifiers (`private`, `protected`, `public`) so invariants can only change through a controlled interface. This lets you refactor internals without breaking clients and enforce class invariants in one place (the member functions).

**63. What is the difference between abstraction and encapsulation?** ⭐⭐⭐ · Medium
Abstraction is a *design* concern — modeling the essential interface and hiding irrelevant detail (e.g., an abstract `Shape`). Encapsulation is the *mechanism* — using access control to bundle and protect data. Abstraction decides what to expose; encapsulation enforces it.

**64. What is the order of constructor and destructor calls in an inheritance chain?** ⭐⭐⭐⭐ · Medium
Construction goes base → members → derived; destruction is the exact reverse: derived → members → base. Virtual bases are constructed first (by the most-derived class). This ordering guarantees a derived object never uses an uninitialized base.

**65. What is a virtual function and how does it enable runtime polymorphism?** ⭐⭐⭐⭐ · Medium
A `virtual` function is resolved by the object's dynamic type at runtime via a vtable, so calling through a base pointer/reference dispatches to the derived override. This lets code written against the base interface operate on any derived type. See *Ch 08*.

**66. How does a vtable work?** ⭐⭐⭐⭐ · Hard
Each polymorphic class has a vtable — an array of function pointers to its final overriders. Each object stores a hidden vptr to its class's vtable. A virtual call dereferences the vptr, indexes the slot, and calls through it — one extra indirection, defeating inlining. Constructors set the vptr as each class layer initializes.

**67. Why should base class destructors be virtual?** ⭐⭐⭐⭐ · Medium
Deleting a derived object through a base pointer with a non-virtual destructor is undefined behavior and typically leaks the derived part, because only the base destructor runs. Make the destructor `virtual` (or `protected` non-virtual if deletion via base is disallowed) for any class used polymorphically.

**68. What is a pure virtual function and an abstract class?** ⭐⭐⭐⭐ · Easy
`virtual void f() = 0;` declares a pure virtual with no (required) implementation, making the class *abstract* — it cannot be instantiated and forces derived classes to override `f`. Abstract classes define interfaces/contracts. A pure virtual may still have a body that derived classes call explicitly.

**69. What is the difference between overloading and overriding?** ⭐⭐⭐⭐ · Easy
Overloading: same name, different parameter lists, resolved at compile time within a scope. Overriding: a derived class redefines a base `virtual` with the same signature, resolved at runtime. Hiding (name shadowing) is a third, distinct case where a derived name hides all base overloads.

**70. What is name hiding in inheritance?** ⭐⭐⭐ · Medium
If a derived class declares any member with the same name as a base member, all base overloads of that name become hidden (not overloaded) in the derived scope. Bring them back with `using Base::name;`. This surprises people expecting overload sets to merge across the hierarchy.

**71. What do `override` and `final` do?** ⭐⭐⭐⭐ · Easy
`override` asserts that a function actually overrides a base virtual — the compiler errors if the signature doesn't match, catching subtle bugs. `final` prevents further overriding of a virtual, or prevents deriving from a class, and can enable devirtualization. Always mark intended overrides `override`.

**72. What is object slicing?** ⭐⭐⭐⭐ · Medium
Assigning or copying a derived object into a base *value* copies only the base subobject, discarding the derived data and dynamic type — subsequent virtual calls dispatch to the base. Avoid by handling polymorphic objects through references, pointers, or smart pointers, never by value.

**73. What is the diamond problem and how does virtual inheritance solve it?** ⭐⭐⭐ · Hard
When `D` inherits from `B` and `C`, both deriving from `A`, `D` gets two `A` subobjects — ambiguous access and duplicated state. Declaring `B`/`C` as `virtual public A` makes them share one `A` subobject, resolved by the most-derived class. It adds a virtual-base pointer and complicates layout/construction.

**74. What is the Rule of Three?** ⭐⭐⭐⭐ · Medium
If a class needs a user-defined destructor, copy constructor, or copy assignment (usually because it manages a resource), it almost certainly needs all three, since the compiler-generated versions would do shallow copies leading to double-free or leaks.

**75. What is the Rule of Five?** ⭐⭐⭐⭐ · Medium
C++11 adds move constructor and move assignment to the Rule of Three. A class managing resources should define/`= default`/`= delete` all five special members consistently, so it copies safely and moves efficiently. Declaring any of them affects which others are implicitly generated.

**76. What is the Rule of Zero?** ⭐⭐⭐⭐ · Medium
Design classes so they need *none* of the five special members by delegating ownership to RAII types (`std::string`, `std::vector`, smart pointers). The compiler-generated defaults then behave correctly, minimizing bugs and boilerplate. Prefer Rule of Zero; reach for Rule of Five only in resource-owning wrappers.

**77. What is a copy constructor and when is it called?** ⭐⭐⭐⭐ · Easy
`T(const T&)` creates a new object as a copy of an existing one. It's invoked when initializing from another `T`, passing/returning by value (absent elision), and in container operations. If you don't declare one, the compiler generates a member-wise copy.

**78. What is the difference between copy and move semantics?** ⭐⭐⭐⭐ · Medium
Copy duplicates the resource (deep copy), leaving the source intact. Move transfers ownership of the resource from a soon-to-die source to the destination, leaving the source in a valid but unspecified state — typically O(1) pointer steals instead of O(n) copies. Move is chosen for rvalues. See *Ch 11*.

**79. What is `std::move` and does it move anything?** ⭐⭐⭐⭐ · Medium
`std::move` is just a cast to an rvalue reference; it moves nothing by itself. It marks an object as eligible to be moved from, so an overload taking `T&&` (move ctor/assign) is selected. After moving, treat the source as valid-but-unspecified.

**80. What is the difference between shallow and deep copy?** ⭐⭐⭐⭐ · Easy
A shallow copy duplicates pointer values, so two objects share (and may double-free) the same resource. A deep copy duplicates the underlying resource so each object owns its own. Resource-managing classes must implement deep copy (or delete copying and rely on move).

**81. What is a move constructor's typical implementation?** ⭐⭐⭐ · Medium
It steals the source's handles and nulls them out:
```cpp
Buffer(Buffer&& o) noexcept : data_(o.data_), size_(o.size_) {
    o.data_ = nullptr; o.size_ = 0;
}
```
Mark it `noexcept` so containers use it during reallocation. The source must remain destructible.

**82. Why should move operations be `noexcept`?** ⭐⭐⭐ · Hard
Containers like `vector` only use a type's move constructor during reallocation if it's `noexcept`; otherwise they copy to preserve the strong exception guarantee. A throwing move could leave the container in a broken state mid-reallocation. So `noexcept` moves unlock major performance wins.

**83. What is operator overloading and what are its rules?** ⭐⭐⭐ · Medium
It lets user types define the meaning of operators (`+`, `==`, `<<`, `[]`, etc.). At least one operand must be a user type; you can't invent new operators or change precedence/arity. Prefer member functions for asymmetric mutating ops (`+=`), non-members (often `friend`) for symmetric ones (`+`, `==`).

**84. How do you overload the stream insertion operator `<<`?** ⭐⭐⭐ · Easy
As a non-member (often `friend`) so the stream is the left operand:
```cpp
friend std::ostream& operator<<(std::ostream& os, const Point& p) {
    return os << '(' << p.x << ',' << p.y << ')';
}
```
Return the stream to allow chaining.

**85. What is the C++20 spaceship operator `<=>`?** ⭐⭐⭐ · Medium
`operator<=>` (three-way comparison) lets you `= default` all six relational operators at once, returning `strong_ordering`/`weak_ordering`/`partial_ordering`. It removes boilerplate and guarantees consistent comparisons; `==` is generated separately for efficiency.

**86. What is a `friend` function/class?** ⭐⭐⭐ · Medium
A `friend` is granted access to a class's private/protected members without being a member itself. Useful for operator overloads and tightly-coupled helper types. Friendship is not inherited, not transitive, and breaks encapsulation, so use it sparingly.

**87. What is the difference between `public`, `protected`, and `private` inheritance?** ⭐⭐⭐ · Medium
Public models "is-a" and keeps base access levels. Protected/private inheritance model "implemented-in-terms-of": public base members become protected/private in the derived class, so the relationship isn't exposed to outside code. Most designs use public inheritance or, better, composition.

**88. Composition vs inheritance — when to use which?** ⭐⭐⭐⭐ · Medium
Prefer composition ("has-a") for reuse: it's more flexible, avoids fragile base classes, and reduces coupling. Use public inheritance only for genuine "is-a" substitutability (LSP). "Favor composition over inheritance" is a core guideline.

**89. What are the SOLID principles?** ⭐⭐⭐ · Medium
Single Responsibility (one reason to change), Open/Closed (open to extension, closed to modification), Liskov Substitution (subtypes usable via base contract), Interface Segregation (small focused interfaces), Dependency Inversion (depend on abstractions). They guide maintainable OO design. See *Ch 13*.

**90. Explain the Liskov Substitution Principle with a violation example.** ⭐⭐⭐ · Medium
Subtypes must be usable anywhere the base is expected without breaking contracts. The classic violation: `Square` inheriting `Rectangle` — setting width independently of height breaks callers assuming rectangle semantics. Fix by modeling them separately or via composition.

**91. What is a vptr and where is it stored?** ⭐⭐⭐ · Hard
The vptr is a hidden pointer, usually the first word of a polymorphic object, pointing to its class's vtable. It's set by constructors as each class layer runs, which is why virtual calls in a base constructor dispatch to the base version. It adds `sizeof(void*)` per object.

**92. Why do virtual calls in constructors/destructors not dispatch to derived overrides?** ⭐⭐⭐ · Hard
During a base constructor/destructor the object's dynamic type is the base (the derived part isn't constructed yet / already destroyed), and the vptr points to the base vtable. So a virtual call resolves to the base version — never rely on derived behavior there.

**93. What is RTTI and `dynamic_cast`?** ⭐⭐⭐ · Medium
Run-Time Type Information lets you query an object's dynamic type via `typeid` and safely downcast with `dynamic_cast`, which returns `nullptr` (pointers) or throws `bad_cast` (references) on failure. It requires a polymorphic type and has runtime cost; overuse often signals a design that should use virtual dispatch.

**94. Compare `static_cast`, `dynamic_cast`, `const_cast`, `reinterpret_cast`.** ⭐⭐⭐⭐ · Medium
`static_cast`: compile-time checked conversions (numeric, up/down-cast without runtime check). `dynamic_cast`: runtime-checked polymorphic downcast. `const_cast`: add/remove `const`/`volatile` only. `reinterpret_cast`: bit-level reinterpretation with no checks (most dangerous). Prefer named casts over C-style casts for clarity and safety. See *Ch 09*.

**95. What are the dangers of `reinterpret_cast`?** ⭐⭐⭐ · Hard
It reinterprets the bit pattern with no conversion, so misusing it violates the object model and strict aliasing, giving UB. Safe uses are narrow (e.g., to/from `std::uintptr_t`, hardware addresses). For type-punning prefer `std::bit_cast` (C++20) or `memcpy`.

**96. What is the difference between a shallow interface (abstract base) and a concrete class?** ⭐⭐ · Easy
An interface (abstract base with pure virtuals) declares a contract with no state/implementation, enabling polymorphic use and dependency inversion. A concrete class provides full implementation and can be instantiated. Program to interfaces to decouple modules.

**97. What is CRTP (Curiously Recurring Template Pattern)?** ⭐⭐⭐ · Hard
A class derives from a template instantiated with itself: `class D : public Base<D>`. `Base` can call `static_cast<D*>(this)->impl()` to get *static* polymorphism — dispatch resolved at compile time, no vtable. Used for mixins, `enable_shared_from_this`, and zero-overhead interfaces. See *Ch 12*.

**98. What is the difference between static (compile-time) and dynamic (runtime) polymorphism?** ⭐⭐⭐⭐ · Medium
Static polymorphism (templates, overloading, CRTP) is resolved at compile time — zero runtime cost, full inlining, but code bloat and compile-time coupling. Dynamic polymorphism (virtual functions) is resolved at runtime — flexible, supports heterogeneous containers, at the cost of an indirection.

**99. What is an explicit constructor and why use it?** ⭐⭐⭐⭐ · Easy
`explicit` prevents a single-argument constructor (or `{}` conversion) from being used for implicit conversions, so `Widget w = 5;` won't silently compile. It avoids surprising conversions; `explicit` on conversion operators similarly blocks implicit use. Mark single-arg constructors `explicit` by default.

**100. What is a conversion operator?** ⭐⭐ · Medium
`operator T() const` defines an implicit (or `explicit`) conversion from your class to type `T`, e.g., `explicit operator bool()` for a smart handle. Prefer `explicit` to avoid ambiguous or surprising conversions in overload resolution.

**101. What is a delegating constructor?** ⭐⭐⭐ · Easy
C++11 lets one constructor call another of the same class in its initializer list (`A() : A(0) {}`) to avoid duplicated initialization logic. The delegated-to constructor completes before the delegating body runs.

**102. What is the member initializer list and why prefer it?** ⭐⭐⭐⭐ · Medium
The `: a_(x), b_(y)` list initializes members directly, before the constructor body. It's required for `const`/reference members and base classes, and avoids the default-construct-then-assign cost. Members initialize in *declaration order*, not list order — mismatches cause bugs.

**103. What is `= default` and `= delete`?** ⭐⭐⭐⭐ · Easy
`= default` asks the compiler to generate the standard special member (documenting intent, restoring one suppressed by other declarations). `= delete` removes a function so any use is a compile error — used to forbid copying, dangerous overloads, or implicit conversions.

**104. What is the difference between aggregate initialization and constructor initialization?** ⭐⭐ · Medium
Aggregates (no user-provided constructors, all public members, no virtuals) can be brace-initialized member-wise: `Point p{1,2};`. Classes with constructors use those. C++20 also allows designated initializers `Point{.x=1,.y=2}` for aggregates.

**105. What is the most vexing parse?** ⭐⭐⭐ · Medium
`Widget w(Type());` is parsed as a *function declaration* (a function `w` taking a pointer-to-function returning `Type`) rather than an object with a default-constructed argument. Use brace init `Widget w{Type{}};` to disambiguate.

**106. What is the difference between direct and copy initialization?** ⭐⭐ · Medium
Direct init `T a(x);`/`T a{x};` considers all constructors including `explicit` ones. Copy init `T a = x;` won't use `explicit` constructors and conceptually creates from a conversion. This is why `explicit` blocks `T a = x;` style construction.

**107. What is a functor (function object)?** ⭐⭐⭐ · Easy
A functor is an object with `operator()` overloaded, so it's callable like a function but can carry state and be inlined by algorithms. STL comparators/predicates are typically functors or lambdas (which compile to functors).

**108. What is the difference between an interface class and multiple inheritance of interfaces?** ⭐⭐ · Medium
C++ has no `interface` keyword; you model interfaces as abstract classes with only pure virtuals. A class can inherit multiple such interfaces (mixin-style) safely because there's no shared state to duplicate — the main legitimate use of multiple inheritance.

**109. What are virtual base classes' cost?** ⭐⭐ · Hard
Virtual inheritance adds indirection: accessing the shared virtual base requires a vbase pointer/offset lookup, and construction is more complex (the most-derived class initializes the virtual base). Use only when the diamond's shared state is genuinely required.

**110. What is upcasting vs downcasting?** ⭐⭐⭐ · Easy
Upcasting (derived → base) is always safe and implicit. Downcasting (base → derived) is only valid if the object truly is that derived type; use `dynamic_cast` for a checked downcast or `static_cast` when you're certain (unchecked). Frequent downcasting often signals a missing virtual function.

**111. What is the PIMPL idiom?** ⭐⭐⭐ · Medium
Pointer-to-IMPLementation hides a class's data members behind an opaque pointer (`std::unique_ptr<Impl>`) declared in the header and defined in the `.cpp`. Benefits: stable ABI, faster compiles (fewer header dependencies), and true encapsulation — at the cost of an indirection and a heap allocation. See *Ch 61*.

**112. What is a virtual destructor's impact on the vtable?** ⭐⭐ · Medium
Adding any virtual function (including the destructor) gives the class a vtable and each object a vptr, increasing size by a pointer. The destructor occupies a vtable slot so `delete base_ptr` dispatches to the correct derived destructor.

**113. Can constructors be virtual? Why not, and what's the workaround?** ⭐⭐⭐ · Medium
No — the object's type must be known to construct it, and the vptr isn't set until construction. To create objects polymorphically, use a *virtual clone* method (`virtual Base* clone() const;`) or a factory function, the "virtual constructor" idiom.

**114. What is the difference between association, aggregation, and composition?** ⭐⭐ · Easy
Association is a general "uses" link. Aggregation is a whole-part where parts can outlive the whole (shared, non-owning). Composition is a strong whole-part where the whole owns and controls the parts' lifetime (they die together). Composition maps to by-value members; aggregation to non-owning references/pointers.

**115. What is the fragile base class problem?** ⭐⭐ · Hard
Changes to a base class (adding a method, changing a called virtual) can silently break derived classes that depended on the old behavior, especially with implementation inheritance. It motivates preferring composition and keeping base contracts explicit and stable.

**116. How do you prevent a class from being inherited?** ⭐⭐ · Easy
Mark it `final`: `class Sealed final { ... };`. Any attempt to derive is a compile error. Historically people used private constructors with friend factories, but `final` is the clear modern way.

**117. What is a static member function and how does it differ from a non-static one?** ⭐⭐⭐ · Easy
A static member function belongs to the class, not an instance: it has no `this`, can't access non-static members directly, and is called as `Class::f()`. Use it for factory functions or operations that don't need object state.

**118. What is the difference between a mutable member and a const member function?** ⭐⭐⭐ · Medium
A `const` member function promises not to modify the observable state and can be called on const objects. A `mutable` data member may still be modified inside a `const` member function — used for caches, mutexes, or lazily-computed values that don't affect logical constness.

**119. What are special member functions and when are they implicitly generated?** ⭐⭐⭐ · Hard
The six are: default constructor, destructor, copy ctor, copy assign, move ctor, move assign. Declaring a destructor or copy operation suppresses implicit move generation; declaring a move operation deletes the copies. This interaction is why the Rule of Five stresses declaring them consistently.

**120. What is empty base optimization (EBO)?** ⭐⭐ · Hard
An empty base class (no non-static data) can occupy zero bytes in a derived object, unlike an empty *member* which must have size ≥ 1. Libraries exploit EBO (and C++20 `[[no_unique_address]]`) to store stateless allocators/comparators without size overhead.

---

## Section 3 — Memory Management (Questions 121–160)

**121. What is the difference between stack and heap memory?** ⭐⭐⭐⭐ · Easy
The stack stores automatic locals with LIFO allocation via pointer bumps — extremely fast, size-limited, and freed at scope exit. The heap serves dynamic, variable-lifetime allocations managed by the allocator — flexible and large but slower, and you must free it (ideally via RAII). Stack objects have deterministic lifetime; heap objects live until deleted.

**122. What is the difference between `new`/`delete` and `malloc`/`free`?** ⭐⭐⭐⭐ · Medium
`new` allocates *and* runs the constructor and is type-safe (returns the right type); `delete` runs the destructor then frees. `malloc`/`free` only manage raw bytes with no construction/destruction and return `void*`. Never mix them (`free` on `new`, or `delete` on `malloc`) — that's UB. `new` throws `bad_alloc` on failure; `malloc` returns null.

**123. What is the difference between `delete` and `delete[]`?** ⭐⭐⭐⭐ · Medium
`delete` frees a single object; `delete[]` frees an array and calls each element's destructor. Using the wrong form (e.g., `delete` on `new[]`) is undefined behavior. This mismatch is a common leak/corruption source — another reason to use `std::vector`/smart pointers instead of raw arrays.

**124. What is placement new?** ⭐⭐⭐ · Hard
Placement new constructs an object in already-allocated storage: `new (buffer) T(args);`. It performs no allocation, so you must manually call `p->~T()` and free the buffer separately. It's the basis for containers, memory pools, and `std::vector`'s separation of capacity from size.

**125. What are smart pointers and why prefer them over raw pointers?** ⭐⭐⭐⭐ · Easy
Smart pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`) are RAII wrappers that own heap memory and free it automatically, giving exception-safe, leak-free ownership with clear semantics. Raw pointers should express non-owning references only. See *Ch 18*.

**126. What is `std::unique_ptr` and its semantics?** ⭐⭐⭐⭐ · Medium
`unique_ptr` is a zero-overhead, exclusive-ownership smart pointer: non-copyable, movable, and it deletes the object when it goes out of scope. Create with `std::make_unique<T>(...)`. It's the default choice for heap ownership and can hold a custom deleter and arrays.

**127. What is `std::shared_ptr` and how does reference counting work?** ⭐⭐⭐⭐ · Medium
`shared_ptr` provides shared ownership via a control block holding a *strong* count and a *weak* count. Copying increments the strong count; destruction decrements it; when it hits zero the managed object is destroyed, and when the weak count also hits zero the control block is freed. The count updates are atomic (thread-safe count, not thread-safe object).

**128. What is `std::weak_ptr` and what problem does it solve?** ⭐⭐⭐⭐ · Medium
`weak_ptr` is a non-owning observer of a `shared_ptr`-managed object; it doesn't affect the strong count and must be `lock()`ed into a `shared_ptr` to access the object (returning empty if already destroyed). Its main use is breaking `shared_ptr` reference cycles (e.g., parent↔child), which would otherwise leak.

**129. How does a `shared_ptr` cause a memory leak and how do you fix it?** ⭐⭐⭐⭐ · Hard
Two objects holding `shared_ptr`s to each other form a cycle: neither strong count reaches zero, so both leak. Break the cycle by making one direction a `weak_ptr` (typically the "back" pointer). Cycle detection tools/leak sanitizers help find these.

**130. Why prefer `make_shared`/`make_unique` over `new`?** ⭐⭐⭐⭐ · Medium
They are exception-safe (no leak if another argument's evaluation throws), more concise, and `make_shared` performs a single allocation combining object and control block (better cache locality, less overhead). The one caveat: `make_shared`'s combined allocation keeps the object's memory alive while any `weak_ptr` exists.

**131. What is a control block in `shared_ptr`?** ⭐⭐⭐ · Hard
The control block is a heap structure storing the strong count, weak count, the deleter, and (for `make_shared`) the object itself. All `shared_ptr`/`weak_ptr` copies of one object point to the same control block; its atomic counters coordinate destruction.

**132. What is a custom deleter and when is it needed?** ⭐⭐⭐ · Medium
A custom deleter overrides how a smart pointer releases its resource — e.g., `fclose` for a `FILE*`, `free` for `malloc`ed memory, or an array delete. `unique_ptr` encodes the deleter in its type; `shared_ptr` stores it type-erased in the control block.

**133. What is memory alignment and why does it matter?** ⭐⭐⭐ · Medium
Alignment is the requirement that an object's address be a multiple of its alignment (often its size). Aligned access is faster and, on some architectures, mandatory; misaligned access can trap or be slow. `alignof` queries it and `alignas` requests it, e.g., aligning to a cache line to avoid false sharing.

**134. What is structure padding?** ⭐⭐⭐⭐ · Medium
The compiler inserts padding bytes between members so each satisfies its alignment, and pads the struct's tail so arrays stay aligned. Reordering members largest-to-smallest minimizes padding. This explains why `sizeof` a struct can exceed the sum of member sizes. See *Ch 16*.

**135. How can you reduce the size of a struct?** ⭐⭐⭐ · Medium
Order members from largest to smallest alignment to minimize inter-member padding, use bit-fields for small flags, prefer smaller integer types where valid, and consider `#pragma pack` only when the ABI/layout is externally fixed (it can cost performance and portability).

**136. What is internal vs external fragmentation?** ⭐⭐⭐ · Medium
Internal fragmentation is wasted space *inside* an allocation (rounding up to block sizes/alignment). External fragmentation is free memory split into chunks too small to satisfy a request despite sufficient total free space. Pool/arena allocators reduce both for specific patterns. See *Ch 16*.

**137. What is a memory leak and how do you detect one?** ⭐⭐⭐⭐ · Easy
A leak is allocated memory that's never freed and no longer reachable, growing usage over time. Detect with Valgrind, AddressSanitizer/LeakSanitizer, or heap profilers. The best prevention is RAII/smart pointers so ownership is explicit and release automatic.

**138. What is a dangling pointer and use-after-free?** ⭐⭐⭐⭐ · Medium
A dangling pointer references memory that has been freed or gone out of scope. Dereferencing it (use-after-free) is UB and a top security vulnerability. Prevent with clear ownership (smart pointers), setting pointers to `nullptr` after delete, and not returning addresses of locals. See *Ch 21*.

**139. What is a double free and its consequences?** ⭐⭐⭐⭐ · Medium
Freeing the same allocation twice corrupts the allocator's metadata, leading to crashes or exploitable behavior. It typically arises from unclear ownership or shallow copies. `unique_ptr`/`shared_ptr` make it structurally impossible when used correctly.

**140. What is the difference between `nullptr` dereference and wild pointer?** ⭐⭐ · Easy
Dereferencing `nullptr` reliably faults (usually a segfault) and is easy to catch. A wild/uninitialized pointer holds garbage, so dereferencing it may corrupt arbitrary memory silently — far more dangerous. Always initialize pointers, ideally to `nullptr`.

**141. What is an allocator in C++?** ⭐⭐⭐ · Hard
An allocator abstracts memory acquisition/release for containers, decoupling *what* to store from *how* to allocate. The default `std::allocator` wraps `::operator new`. Custom allocators (pools, arenas, `pmr`) tune performance, locality, or placement for specific workloads. See *Ch 17*.

**142. What are polymorphic memory resources (PMR)?** ⭐⭐ · Hard
C++17 `std::pmr` provides runtime-polymorphic allocators via `memory_resource`, so you can switch allocation strategy (e.g., `monotonic_buffer_resource`, `pool` resources) without changing a container's type. It combines the flexibility of virtual allocators with `pmr` container aliases.

**143. What happens when `new` fails?** ⭐⭐⭐ · Easy
By default `new` throws `std::bad_alloc`. `new(std::nothrow) T` returns `nullptr` instead. You can install a `new_handler` (via `std::set_new_handler`) that runs on failure to free memory or terminate. Always handle allocation failure paths in memory-constrained systems.

**144. What is RAII and how does it guarantee cleanup?** ⭐⭐⭐⭐ · Medium
RAII binds resource release to object destruction; because destructors run deterministically at scope exit — including during exception unwinding — resources are freed exactly once on every path. It's why C++ needs no `finally` and how `lock_guard`, `unique_ptr`, and file wrappers work.

**145. What is the difference between a memory pool and general-purpose allocation?** ⭐⭐ · Medium
A memory pool pre-allocates a block and hands out fixed-size chunks with near-constant-time alloc/free and low fragmentation — ideal for many same-size objects (nodes, messages). General-purpose allocators handle arbitrary sizes with more bookkeeping and overhead. Pools trade flexibility for speed.

**146. What is `std::aligned_storage` / how do you store an object without constructing it?** ⭐ · Hard
`std::aligned_storage` (deprecated in C++23 in favor of `alignas` byte buffers) provides raw storage suitably aligned for a type, into which you placement-new an object. Used by `optional`/`variant`-like types and small-buffer optimizations to control lifetime explicitly.

**147. What is small buffer/string optimization (SBO/SSO)?** ⭐⭐⭐ · Medium
SSO stores short strings inline in the `std::string` object itself, avoiding a heap allocation for common short strings; only longer strings allocate. Similar small-buffer optimizations appear in `std::function`. It trades a slightly larger object for far fewer allocations.

**148. How does `std::vector` grow and what is amortized O(1) push_back?** ⭐⭐⭐⭐ · Medium
When full, `vector` allocates a larger buffer (typically 1.5–2×), moves/copies elements, and frees the old one. Because reallocations happen geometrically, the total copy work over n insertions is O(n), giving *amortized* O(1) `push_back`. `reserve` avoids reallocations when the size is known. See *Ch 23*.

**149. What is the difference between `reserve` and `resize`?** ⭐⭐⭐⭐ · Easy
`reserve(n)` grows capacity without creating elements (size unchanged), preventing reallocations. `resize(n)` changes the *size*, constructing (or destroying) elements so the container actually holds `n` elements. Use `reserve` before bulk insertion.

**150. What causes iterator/pointer invalidation in `vector`?** ⭐⭐⭐⭐ · Medium
Any reallocation (from `push_back`/`insert` exceeding capacity, or `resize` larger) invalidates all iterators, pointers, and references. Erasing invalidates elements at/after the point. Knowing invalidation rules per container prevents dangling-iterator bugs. See *Ch 23*.

**151. What is the difference between deep ownership and shared ownership design?** ⭐⭐ · Medium
Deep/unique ownership (`unique_ptr`, value members) gives a single clear owner, simplest to reason about and cheapest. Shared ownership (`shared_ptr`) is for genuinely shared lifetimes but adds atomic counting and cycle risk. Default to unique; escalate to shared only when required.

**152. What is stack unwinding and how does it interact with memory?** ⭐⭐⭐ · Medium
When an exception propagates, the runtime destroys all automatic objects in each exited scope in reverse construction order, releasing their RAII-managed resources. Heap memory held by raw pointers is *not* freed automatically — which is exactly why raw owning pointers are unsafe under exceptions.

**153. What is the difference between `std::allocator` and `operator new`?** ⭐⭐ · Hard
`operator new` is the low-level allocation function (`void* operator new(size_t)`) you can overload globally or per class. `std::allocator` is a higher-level, container-facing wrapper providing `allocate`/`deallocate`/`construct` and satisfying the Allocator concept. Containers talk to allocators, which typically call `operator new`.

**154. How do you overload `operator new`/`operator delete` and why?** ⭐⭐ · Hard
Define member or global `operator new`/`operator delete` to customize allocation — e.g., pool allocation, tracking/debugging, or alignment. If you overload one form you should overload the matching `delete` (and array forms), and keep sizes consistent. Common in game engines and embedded systems.

**155. What is memory ordering's relationship to the memory model?** ⭐⭐ · Hard
The C++ memory model defines when one thread's writes become visible to another. Atomics take a `memory_order` (relaxed, acquire, release, seq_cst) controlling reordering and visibility. It's a memory-management/concurrency intersection — covered in *Ch 41*.

**156. What is the difference between zero-initialization, default-initialization, and value-initialization?** ⭐⭐⭐ · Hard
Default-init leaves trivial types indeterminate and calls default constructors for class types. Value-init (`T{}`/`T()`) zero-initializes scalars and value-inits members. Zero-init sets memory to zero (applies to static storage before other init). Choosing `T x;` vs `T x{};` changes whether scalars are defined.

**157. What is a smart pointer's overhead compared to a raw pointer?** ⭐⭐⭐ · Medium
`unique_ptr` with the default deleter is the same size as a raw pointer with zero runtime overhead. `shared_ptr` is two pointers (object + control block) and pays atomic increments/decrements on copy/destroy plus an extra allocation (unless `make_shared`). Choose based on ownership needs.

**158. How do you transfer ownership out of a function safely?** ⭐⭐⭐ · Easy
Return a `unique_ptr` by value — move semantics (and elision) transfer ownership cheaply and make the contract explicit, unlike returning a raw `new`ed pointer that the caller might forget to delete. `[[nodiscard]]` factories further guard against dropped ownership.

**159. What is the "rule of DRY ownership" / who owns the memory?** ⭐⭐ · Medium
Every dynamic resource should have exactly one clearly identified owner responsible for release, expressed in the type system (owning smart pointer/value) rather than convention. Non-owners use raw pointers/references/`weak_ptr`. Ambiguous ownership is the root of most memory bugs.

**160. What tools help debug memory issues?** ⭐⭐⭐ · Easy
AddressSanitizer (use-after-free, overflows), LeakSanitizer/Valgrind Memcheck (leaks), MemorySanitizer (uninitialized reads), UBSan (undefined behavior), and heap profilers (massif, heaptrack). Enable sanitizers in CI; they catch classes of bugs that are otherwise nondeterministic.

---

## Section 4 — Pointers (Questions 161–190)

**161. What is a pointer?** ⭐⭐⭐⭐ · Easy
A pointer is a variable holding the memory address of another object (or function). It has its own storage and type (which governs dereference and arithmetic). Dereferencing (`*p`) accesses the pointee; `&x` takes an address. Pointers enable indirection, dynamic structures, and by-reference semantics. See *Ch 20*.

**162. What is pointer arithmetic and how does it scale by type?** ⭐⭐⭐⭐ · Medium
Adding `n` to a `T*` advances by `n * sizeof(T)` bytes, so it lands on the n-th element, not the n-th byte. Subtracting two pointers into the same array yields the element count between them. Arithmetic is only defined within a single array (plus one-past-the-end).

**163. What is the difference between `const int*`, `int* const`, and `const int* const`?** ⭐⭐⭐⭐ · Medium
`const int*` is a pointer to const (can't modify the pointee, can reseat). `int* const` is a const pointer (can modify pointee, can't reseat). `const int* const` is a const pointer to const (neither). Read right-to-left. This "const east/west" distinction is a common interview trap.

**164. What is a pointer to pointer and when is it useful?** ⭐⭐⭐ · Medium
A `T**` stores the address of a `T*`. Uses: modifying a caller's pointer (output parameter), dynamic 2D "arrays" (array of pointers), and argv (`char**`). In modern C++, references or containers usually express these more safely.

**165. What is a `void*` and its limitations?** ⭐⭐⭐ · Easy
`void*` is a typeless pointer that can hold any object address but can't be dereferenced or do arithmetic without casting back to a concrete type. It's used in C interop and low-level code; prefer templates or `std::any`/type-erasure in C++.

**166. What is the difference between an array and a pointer?** ⭐⭐⭐⭐ · Medium
An array is a contiguous block of N elements with its own size (`sizeof` gives the whole array); a pointer holds one address. Arrays *decay* to pointers to their first element in most expressions, losing size info. `sizeof(arr)/sizeof(arr[0])` gives length only before decay.

**167. What is array-to-pointer decay?** ⭐⭐⭐⭐ · Medium
In most contexts (function arguments, arithmetic), an array name implicitly converts to a pointer to its first element, dropping length information. That's why `void f(int a[])` really takes `int*`. Pass `std::array`/`std::span`/containers to preserve size.

**168. What is a function pointer and its syntax?** ⭐⭐⭐ · Medium
A function pointer stores a function's address: `int (*fp)(int,int) = &add;` then `fp(2,3)`. Uses include callbacks, dispatch tables, and C APIs. In modern C++, `std::function` and lambdas are usually preferred for flexibility, with function pointers reserved for zero-overhead C interop.

**169. What is a pointer-to-member and how does it differ from a normal pointer?** ⭐⭐ · Hard
A pointer-to-member (`int C::*p = &C::x;` or `void (C::*f)() = &C::g;`) stores an *offset/selector* within a class, not an absolute address. You bind it to an object with `.*` or `->*`. It's larger/more complex than a normal pointer and used in generic member access and callbacks.

**170. What is the difference between `p->x` and `(*p).x`?** ⭐⭐⭐⭐ · Easy
They're equivalent: `->` dereferences the pointer then accesses the member. `->` is preferred for readability. Overloadable `operator->` (in smart pointers/iterators) makes custom types behave like pointers.

**171. What are the dangers of returning a pointer/reference to a local?** ⭐⭐⭐⭐ · Medium
The local is destroyed at function return, so the returned pointer/reference dangles and using it is UB. Return by value (cheap with move/elision), or allocate with clear ownership (smart pointer). Static locals are an exception but introduce shared-state concerns.

**172. What is a null pointer and how do you check for it?** ⭐⭐⭐ · Easy
A null pointer points to no object; use `nullptr` and test with `if (p)` / `if (p != nullptr)`. Dereferencing null is UB (typically a crash). Prefer references or `std::optional`/smart pointers when "no value" must be represented safely.

**173. What is the difference between shallow and deep copying of pointers?** ⭐⭐⭐ · Medium
Copying a pointer (shallow) duplicates the address so both point to the same object — dangerous for ownership (double free). Deep copy duplicates the pointee. Value semantics (containers/strings) or clear ownership (smart pointers) avoid the ambiguity.

**174. What is the difference between `int* p = new int[10]` and `std::vector<int>`?** ⭐⭐⭐ · Easy
The raw array requires manual `delete[]`, tracks its own size externally, and is exception-unsafe. `std::vector` manages memory via RAII, knows its size, grows dynamically, and is exception-safe. Always prefer `vector` unless you have a very specific low-level reason.

**175. What is pointer aliasing and the strict aliasing rule?** ⭐⭐ · Hard
Aliasing is two pointers referring to overlapping memory. The strict aliasing rule says accessing an object through an incompatible pointer type (except `char`/`std::byte`) is UB, which lets the compiler assume differently-typed pointers don't alias and optimize. Use `memcpy`/`bit_cast` for type-punning.

**176. What is `restrict` (and its C++ status)?** ⭐ · Hard
`restrict` (a C keyword, available as `__restrict` extension in C++) promises a pointer is the only access path to its object, enabling optimizations by assuming no aliasing. C++ has no standard `restrict`; misusing it (aliasing anyway) is UB.

**177. What is the difference between passing a pointer by value and by reference?** ⭐⭐⭐ · Medium
Passing `T*` by value copies the address — the callee can change the pointee but not the caller's pointer. Passing `T*&` (or `T**`) lets the callee reseat the caller's pointer (e.g., allocate and return via parameter). Choose based on whether the caller's pointer must change.

**178. How do you implement a dynamic 2D array?** ⭐⭐⭐ · Medium
Options: a single `std::vector<int>` of size `rows*cols` indexed as `v[r*cols+c]` (best locality), a `std::vector<std::vector<int>>` (simple, less contiguous), or raw `int**` (avoid). The flat vector is preferred for performance and safety.

**179. What is a dangling pointer after `delete` and how to mitigate?** ⭐⭐⭐ · Easy
After `delete p`, `p` still holds the freed address (dangling). Reading/writing/deleting it again is UB. Mitigate by setting `p = nullptr`, limiting pointer scope, and using smart pointers so ownership handles this automatically.

**180. What is the difference between `const_cast` on a truly const object vs a const reference to a non-const object?** ⭐⭐ · Hard
Casting away const and modifying an object that was *originally declared* `const` is UB. Casting away const on a reference/pointer that actually refers to a *non-const* object and modifying it is legal (though a code smell). The origin's real constness is what matters.

**181. What is a smart pointer's `get()` and its risks?** ⭐⭐⭐ · Easy
`get()` returns the raw pointer without transferring ownership, for passing to APIs that take raw pointers. Risk: never `delete` it, don't build another owning smart pointer from it, and don't let it outlive the owner — that reintroduces the very bugs smart pointers prevent.

**182. What is `reinterpret_cast` between pointer types used for legitimately?** ⭐⭐ · Hard
Legitimate uses include converting to/from `std::uintptr_t`, interfacing with hardware/OS addresses, and serialization at the byte level (via `char*`/`std::byte*`). It never changes the bits, so any interpretation mismatch is UB — keep such casts isolated and documented.

**183. What is the difference between a reference and a pointer, summarized?** ⭐⭐⭐⭐ · Easy
A reference must bind on creation, can't be null, can't be reseated, and needs no dereference syntax — it's an alias. A pointer is nullable, reseatable, has its own storage, and supports arithmetic. Prefer references for mandatory aliases and pointers/smart pointers for optional/owning/rebindable ones.

**184. What is `std::addressof` and why not just use `&`?** ⭐⭐ · Hard
`std::addressof(x)` returns the true address of `x` even when its type overloads `operator&` (which `&x` would call). It's essential in generic library code that must not be fooled by an overloaded address-of operator.

**185. What are the dangers of pointer arithmetic beyond array bounds?** ⭐⭐⭐ · Medium
Forming a pointer more than one-past-the-end, or dereferencing out-of-bounds, is UB — even if you never dereference the invalid pointer. It can corrupt memory or be optimized away unexpectedly. Use containers, `at()`, `std::span`, or explicit bounds checks.

**186. What is the difference between `char*` and `std::string`?** ⭐⭐⭐⭐ · Easy
`char*` is a raw pointer to characters with manual memory/length management and null termination. `std::string` owns its buffer (RAII), tracks length, grows dynamically, and offers rich operations. Prefer `std::string`/`std::string_view` over `char*` in C++.

**187. What is `std::string_view` and its pointer-related risks?** ⭐⭐⭐⭐ · Medium
`string_view` is a non-owning (pointer + length) view into character data — cheap to pass, no allocation. Risk: it can dangle if the underlying string is destroyed or reallocated, and it isn't guaranteed null-terminated. Never store a `string_view` outliving its source.

**188. How does `nullptr` improve on `NULL` for pointer overloads?** ⭐⭐⭐ · Easy
`f(NULL)` may call `f(int)` because `NULL` is often `0`; `f(nullptr)` unambiguously selects the pointer overload since `nullptr_t` doesn't convert to integers. This removes a whole class of overload-resolution bugs.

**189. What is the difference between owning and non-owning pointers, and how to express it?** ⭐⭐⭐⭐ · Medium
Owning pointers are responsible for deletion — express with `unique_ptr`/`shared_ptr`. Non-owning pointers merely observe — express with raw `T*`, `T&`, `std::span`, or `weak_ptr`. Encoding ownership in the type makes lifetimes reviewable and prevents leaks/double-frees.

**190. How do function pointers compare to `std::function` and lambdas?** ⭐⭐⭐ · Medium
Function pointers are tiny and zero-overhead but can't capture state. Lambdas can capture and are inlined when used directly (fastest for templates). `std::function` type-erases any callable (function ptr, lambda, functor) into a uniform type with some indirection/possible allocation — flexible but not free.

---

## Section 5 — STL: Containers, Iterators, Algorithms (Questions 191–240)

**191. What are the main categories of STL containers?** ⭐⭐⭐⭐ · Easy
Sequence containers (`vector`, `deque`, `list`, `forward_list`, `array`) keep insertion order; associative containers (`set`, `map`, `multiset`, `multimap`) keep sorted order via balanced trees; unordered containers (`unordered_set/map`) use hashing; and container adaptors (`stack`, `queue`, `priority_queue`) restrict interfaces over an underlying container. See *Ch 22*.

**192. When should you use `vector` vs `list` vs `deque`?** ⭐⭐⭐⭐ · Medium
`vector` for contiguous storage, fast random access, and cache-friendly iteration (default choice). `list` (doubly linked) for O(1) splice/insert/erase anywhere with stable iterators but poor locality. `deque` for fast push/pop at both ends with random access but non-contiguous storage.

**193. What is the time complexity of `vector` operations?** ⭐⭐⭐⭐ · Medium
Index access O(1); `push_back` amortized O(1) (O(n) on reallocation); `insert`/`erase` in the middle O(n) due to shifting; `find` O(n). Reserve capacity to avoid reallocations. Contiguity makes even O(n) scans fast due to caching. See *Ch 29*.

**194. What is the difference between `map` and `unordered_map`?** ⭐⭐⭐⭐ · Medium
`map` is a balanced BST (red-black tree): sorted keys, O(log n) operations, ordered iteration. `unordered_map` is a hash table: average O(1) operations, no ordering, and worst-case O(n) on collisions. Use `map` when you need order/range queries, `unordered_map` for raw lookup speed. See *Ch 24*.

**195. How is `std::unordered_map` implemented?** ⭐⭐⭐ · Hard
As a hash table with separate chaining: buckets hold linked lists of nodes. A hash function maps keys to buckets; collisions chain within a bucket. Load factor triggers rehashing (bucket count grows), which invalidates iterators. Standard mandates reference stability of elements across rehash, forcing node-based storage.

**196. What causes `unordered_map` performance to degrade?** ⭐⭐⭐ · Medium
A poor hash function causing many collisions (all keys in few buckets → O(n)), a high load factor before rehash, or adversarial keys (hash-flooding). Mitigate with a good/​randomized hash, `reserve` to pre-size, and tuning `max_load_factor`.

**197. What is the difference between `set` and `multiset`?** ⭐⭐⭐ · Easy
`set` stores unique sorted keys; `multiset` allows duplicates. Both are balanced trees with O(log n) operations and ordered iteration. `count`/`equal_range` are the usual ways to work with duplicates in a `multiset`.

**198. What is an iterator and what are the iterator categories?** ⭐⭐⭐⭐ · Medium
An iterator abstracts positional traversal over a container. Categories (increasing capability): input, output, forward, bidirectional, random-access, and C++20 contiguous. Category determines which algorithms/operations are valid — e.g., `std::sort` needs random-access, so it won't work on `std::list`.

**199. What is iterator invalidation and why does it matter?** ⭐⭐⭐⭐ · Medium
Container mutations can invalidate iterators/pointers/references, making their use UB. Rules differ per container: `vector` reallocation invalidates all; `list`/node-based containers invalidate only erased elements; `unordered_map` rehash invalidates iterators but not references. Knowing these prevents subtle crashes. See *Ch 23*.

**200. What is the erase-remove idiom?** ⭐⭐⭐⭐ · Medium
`std::remove` shifts kept elements forward and returns the new logical end, but doesn't change size; `container.erase(remove(...), end())` actually shrinks it:
```cpp
v.erase(std::remove(v.begin(), v.end(), val), v.end());
```
C++20 adds `std::erase(v, val)` as a one-liner replacement.

**201. What is the difference between `emplace_back` and `push_back`?** ⭐⭐⭐⭐ · Medium
`push_back` takes a constructed object (copy/move it in). `emplace_back` forwards constructor arguments and constructs the element *in place*, avoiding a temporary. For simple types they're equivalent; for expensive types `emplace_back` can save a move — but beware it bypasses `explicit`/narrowing checks.

**202. How does `std::sort` work and what's its complexity?** ⭐⭐⭐⭐ · Medium
`std::sort` uses introsort: quicksort with a fallback to heapsort when recursion gets too deep (avoiding quicksort's O(n²) worst case) and insertion sort for small ranges. It's O(n log n) worst case, not stable. Use `std::stable_sort` (O(n log n) with extra memory) for stability. See *Ch 54*.

**203. What is the difference between `std::sort` and `std::stable_sort`?** ⭐⭐⭐ · Medium
Both are O(n log n), but `stable_sort` preserves the relative order of equal elements (needed for multi-key sorting), typically using extra memory (merge sort). `sort` may reorder equal elements and is generally faster/in-place.

**204. How do you provide a custom comparator to a container or algorithm?** ⭐⭐⭐⭐ · Easy
Pass a callable returning strict-weak-ordering `true` if `a` should come before `b`:
```cpp
std::sort(v.begin(), v.end(), [](auto&a, auto&b){ return a.score > b.score; });
std::map<K,V,std::greater<>> m;   // custom order for associative containers
```
The comparator must be a strict weak ordering or behavior is UB.

**205. What is a strict weak ordering?** ⭐⭐⭐ · Hard
A comparator `comp` defining a valid ordering must be irreflexive (`comp(a,a)` false), asymmetric, transitive, and have transitive equivalence. Violating it (e.g., `<=` instead of `<`) causes UB in sorted containers/algorithms — a subtle but serious bug.

**206. What is `std::vector<bool>` and why is it special?** ⭐⭐⭐ · Medium
`vector<bool>` is a space-optimized specialization storing bits, not `bool`s, so it doesn't hold real `bool` objects: `operator[]` returns a proxy, you can't take `&v[i]`, and it breaks generic code expecting a normal container. Prefer `std::deque<bool>`, `std::bitset`, or `vector<char>` when you need standard semantics.

**207. What is the difference between `std::array` and a C array?** ⭐⭐⭐ · Easy
`std::array<T,N>` is a fixed-size container that knows its size, doesn't decay to a pointer, supports iterators/`.size()`/range-for, and is copyable/comparable — all with zero overhead over a C array. Prefer it over C arrays for stack-allocated fixed sequences.

**208. What is the difference between `at()` and `operator[]`?** ⭐⭐⭐⭐ · Easy
`at()` does bounds checking and throws `std::out_of_range` on invalid index; `operator[]` does not check (UB if out of bounds) and is faster. Use `at()` when indices may be invalid, `[]` in performance-critical validated code.

**209. What is `std::priority_queue` and how is it implemented?** ⭐⭐⭐⭐ · Medium
It's a container adaptor over a `vector` implementing a binary *max-heap* by default: `top()` is O(1), `push`/`pop` are O(log n). Supply `std::greater<>` for a min-heap. It gives no iteration in sorted order and no random access. See *Ch 25*.

**210. How do you make a min-heap with `priority_queue`?** ⭐⭐⭐⭐ · Easy
```cpp
std::priority_queue<int, std::vector<int>, std::greater<int>> minheap;
```
The third template argument is the comparator; `greater` makes the smallest element the top.

**211. What is `std::stack` / `std::queue` and their default backing containers?** ⭐⭐⭐ · Easy
`std::stack` (LIFO) defaults to `std::deque`; `std::queue` (FIFO) also defaults to `std::deque`. They expose only the adaptor's operations (`push`/`pop`/`top`/`front`/`back`), hiding the underlying container's full interface. You can swap the backing container via a template argument.

**212. What is the difference between `find` (member) and `std::find` (algorithm)?** ⭐⭐⭐ · Medium
Associative/unordered containers have a member `find` using their internal structure (O(log n) or O(1)). `std::find` is a linear O(n) scan for any input range. Always prefer the member `find` on `map`/`set` for correctness and speed.

**213. What are `std::lower_bound` and `std::upper_bound`?** ⭐⭐⭐⭐ · Medium
On a sorted range, `lower_bound` returns the first element `>= value`; `upper_bound` returns the first `> value`. Together they bracket the equal range (`equal_range`). Both are O(log n) via binary search — foundational for sorted-array queries and insertion points.

**214. What is the difference between `std::map::operator[]` and `insert`/`at`?** ⭐⭐⭐⭐ · Medium
`operator[]` default-constructs and inserts the key if absent (and can't be used on `const map`), which can silently create entries. `insert`/`emplace` don't overwrite existing keys and report success. `at()` throws if the key is missing. Choose based on whether missing-key insertion is desired.

**215. What does `std::move` do to a container element / whole container?** ⭐⭐⭐ · Medium
Moving a whole container steals its internal buffer in O(1), leaving the source empty. Moving an element out (`std::move(v[i])`) transfers its resources but leaves a valid-but-unspecified element in place. Useful to avoid deep copies when transferring ownership.

**216. What is `std::span` (C++20)?** ⭐⭐⭐ · Medium
`std::span<T>` is a non-owning view (pointer + length) over a contiguous sequence (array, `vector`, `std::array`), giving bounds-aware, container-agnostic function interfaces without copying. Like `string_view`, it must not outlive the underlying storage.

**217. What are C++20 ranges and views?** ⭐⭐⭐ · Medium
Ranges let algorithms take a range object directly (`std::ranges::sort(v)`) and compose lazy, non-owning *views* via pipes (`v | std::views::filter(...) | std::views::transform(...)`). Views compute on demand without intermediate containers, improving readability and often performance. See *Ch 28*.

**218. What is the difference between `std::for_each` and a range-based for loop?** ⭐⭐ · Easy
`std::for_each(b,e,f)` applies `f` to each element and works with iterator ranges/execution policies. A range-for is simpler, works on anything with `begin`/`end`, and reads more naturally. Prefer range-for for readability; use `for_each` for parallel policies or functional composition.

**219. What are execution policies (C++17 parallel algorithms)?** ⭐⭐ · Hard
Passing `std::execution::par` (or `par_unseq`) to algorithms like `sort`/`for_each` allows parallel/vectorized execution. Your callables must then be thread-safe and free of data races. It's an easy way to parallelize but requires care about side effects and load.

**220. What is `std::accumulate` and a gotcha with it?** ⭐⭐⭐ · Easy
`std::accumulate(b,e,init)` folds a range with `+` (or a custom binary op). Gotcha: the accumulator type is that of `init`, so `accumulate(v.begin(), v.end(), 0)` on `double`s truncates to `int` — pass `0.0`. C++20 offers `std::reduce` for parallel, order-independent folding.

**221. What is the difference between `std::transform` and `std::for_each`?** ⭐⭐⭐ · Easy
`std::transform` maps inputs to an output range via a function (produces results), while `for_each` applies a function for side effects (returns nothing useful). Use `transform` to build a new sequence from an existing one.

**222. How do lambdas capture variables?** ⭐⭐⭐⭐ · Medium
`[=]` captures by copy, `[&]` by reference, or you list specific captures (`[x, &y]`). C++14 allows init-captures (`[z = std::move(obj)]`) and generic lambdas (`auto` params); C++20 allows templated lambdas. Capturing by reference risks dangling if the lambda outlives the referent.

**223. What is the type of a lambda, and how do you store one?** ⭐⭐⭐ · Medium
Each lambda has a unique, unnamable compiler-generated closure type. Store it with `auto` (zero overhead, keeps the type), or type-erase into `std::function<Sig>` when you need a uniform type (at the cost of possible allocation/indirection). Non-capturing lambdas also convert to function pointers.

**224. What is `std::function` and its overhead?** ⭐⭐⭐ · Medium
`std::function<R(Args...)>` is a type-erased wrapper storing any compatible callable behind a uniform interface. It may heap-allocate for large captures and adds an indirect call (no inlining), so avoid it in hot paths; prefer templates or `auto` when the concrete type can be kept.

**225. What is the difference between `std::bind` and lambdas?** ⭐⭐ · Medium
`std::bind` binds arguments/placeholders to a callable, but lambdas are clearer, more flexible, and better optimized. Modern guidance: prefer lambdas over `std::bind` in essentially all cases.

**226. What is `std::optional` and when to use it?** ⭐⭐⭐⭐ · Easy
`std::optional<T>` holds either a value or nothing, expressing "maybe a value" without sentinels or heap allocation. Use it for functions that may not return a result (`find`), optional members, and clearer APIs than null pointers or magic values. Access with `has_value()`/`value()`/`*`/`value_or()`.

**227. What is `std::variant` and how is it different from a union?** ⭐⭐⭐ · Medium
`std::variant<A,B,C>` is a type-safe tagged union: it knows which alternative it holds, constructs/destructs correctly, and is accessed via `std::get`/`std::visit`. Unlike a raw `union`, it prevents reading the wrong member (throws/UB-free) and supports non-trivial types.

**228. What is `std::any`?** ⭐⭐ · Medium
`std::any` stores a single value of *any* copyable type with type-safe retrieval via `std::any_cast` (throws on type mismatch). Use it sparingly for heterogeneous storage where types aren't known at compile time; prefer `variant` when the set of types is fixed.

**229. What is `std::tuple` and how do you unpack it?** ⭐⭐⭐ · Easy
`std::tuple` holds a fixed heterogeneous collection. Access via `std::get<I>` / `std::get<Type>`, or unpack with structured bindings (`auto [a,b,c] = t;`) or `std::tie`. Useful for returning multiple values and generic programming.

**230. What is the difference between `std::pair` and `std::tuple`?** ⭐⭐ · Easy
`std::pair` is exactly two elements (`first`/`second`); `std::tuple` generalizes to any number accessed by index/type. `map` elements are `pair<const K,V>`. Use `pair` for two values, `tuple` for more.

**231. What is `std::move_iterator` / when do algorithms move elements?** ⭐ · Hard
`std::make_move_iterator` adapts an iterator so dereferencing yields an rvalue, letting algorithms move rather than copy elements (e.g., `std::copy` becomes a move). Useful when transferring elements between containers to avoid deep copies.

**232. What is the difference between `count` and `count_if`?** ⭐⭐ · Easy
`std::count(b,e,val)` counts elements equal to `val`; `std::count_if(b,e,pred)` counts elements satisfying a predicate. Both are O(n). Use `count_if` for arbitrary conditions.

**233. How do you remove duplicates from a sorted range?** ⭐⭐⭐ · Easy
`std::unique` collapses *consecutive* equal elements and returns the new logical end; combine with `erase`:
```cpp
std::sort(v.begin(), v.end());
v.erase(std::unique(v.begin(), v.end()), v.end());
```
`unique` only works on adjacent duplicates, hence the prior sort.

**234. What is `std::rotate` / `std::reverse` used for?** ⭐⭐ · Medium
`std::reverse` reverses a range in place (O(n)); `std::rotate` cyclically shifts elements so a chosen middle becomes the new first (O(n)). They're building blocks for array rearrangement problems (e.g., rotating an array by k, in-place partitioning).

**235. What is the difference between `insert` on `vector` vs `list` complexity?** ⭐⭐⭐ · Medium
`vector::insert` in the middle is O(n) (shift elements) and may reallocate; `list::insert` is O(1) given the position (just relink nodes) but you pay O(n) to *find* the position and lose cache locality. This trade-off drives container choice.

**236. What is the difference between associative container `lower_bound` member and the algorithm?** ⭐⭐ · Medium
`map`/`set` provide member `lower_bound` that uses the tree (O(log n)) and respects the container's comparator. The `std::lower_bound` algorithm needs a sorted random-access-ish range and is O(log n) only with random-access iterators (O(n) advances otherwise). Use the member on trees.

**237. How do you iterate and safely erase from a `map`/`set`?** ⭐⭐⭐⭐ · Medium
Use the return value of `erase` (C++11+):
```cpp
for (auto it = m.begin(); it != m.end(); )
    if (pred(*it)) it = m.erase(it); else ++it;
```
`erase` invalidates only the erased element and returns the next iterator. C++20's `std::erase_if(m, pred)` is simpler.

**238. What is a hash function's contract for `unordered_map` keys?** ⭐⭐⭐ · Medium
Keys need a `std::hash` specialization (or custom hasher) and `operator==`. Equal keys must hash equally; a good hash spreads values uniformly to minimize collisions. For custom types, provide both a hasher and equality; combine member hashes carefully (e.g., with `boost::hash_combine`-style mixing).

**239. What is the difference between `clear()`, `shrink_to_fit()`, and swap-with-empty?** ⭐⭐ · Medium
`clear()` removes elements but keeps capacity. `shrink_to_fit()` is a non-binding request to release unused capacity. The classic `std::vector<T>().swap(v)` (or `v = {}` then `shrink_to_fit`) forcibly frees memory. Use these to reclaim large buffers.

**240. What algorithm would you use to find the k-th smallest element efficiently?** ⭐⭐⭐ · Medium
`std::nth_element(b, b+k, e)` partitions so the k-th element is in place with everything smaller before it — average O(n), better than a full O(n log n) sort. For streaming/top-k, a size-k heap (`priority_queue`) in O(n log k) is preferred.

---

## Section 6 — Templates (Questions 241–275)

**241. What is a template and what problem does it solve?** ⭐⭐⭐⭐ · Easy
A template is a blueprint from which the compiler generates concrete functions/classes for specific types, enabling type-safe generic code without duplication or runtime cost. `std::vector<T>` is the canonical example. Templates give compile-time polymorphism. See *Ch 30*.

**242. What is template instantiation?** ⭐⭐⭐⭐ · Medium
When you use a template with concrete arguments, the compiler generates ("instantiates") a specialized version. It's *lazy*: only the members you actually use are instantiated. This is why template definitions live in headers — the compiler needs the body at each instantiation site.

**243. Why must template definitions usually be in headers?** ⭐⭐⭐⭐ · Medium
The compiler needs the full template body to instantiate it for each type used in a translation unit. If the definition were only in a `.cpp`, other TUs couldn't instantiate it, causing linker errors. Alternatives are explicit instantiation or C++20 modules.

**244. What is the difference between function templates and class templates?** ⭐⭐⭐ · Easy
Function templates generate functions and support *argument deduction* (you often omit `<...>`). Class templates generate types and (pre-C++17) required explicit arguments, though CTAD now deduces many. Class templates can have member function templates and partial specialization.

**245. What is template argument deduction?** ⭐⭐⭐⭐ · Medium
For function templates, the compiler infers template parameters from the call arguments' types (with array/function decay and cv/ref adjustments). It's why `std::max(1,2)` works without `<int>`. Deduction doesn't consider return type or implicit conversions on deduced params.

**246. What is CTAD (Class Template Argument Deduction)?** ⭐⭐⭐ · Medium
C++17 lets the compiler deduce class template arguments from constructor arguments: `std::vector v{1,2,3};` deduces `vector<int>`, `std::pair p{1, 'a'};` deduces `pair<int,char>`. Deduction guides customize this. It reduces boilerplate for template types.

**247. What is template specialization (full)?** ⭐⭐⭐ · Medium
Full specialization provides a completely custom implementation for a specific set of template arguments: `template<> struct Hash<std::string> { ... };`. It lets you special-case particular types while the primary template handles the rest. See *Ch 31*.

**248. What is partial specialization and which templates support it?** ⭐⭐⭐ · Hard
Partial specialization customizes a template for a *pattern* of arguments (e.g., `template<class T> struct S<T*>` for all pointers). Only *class* templates (and variable templates) support partial specialization; function templates use overloading instead.

**249. What are variadic templates and parameter packs?** ⭐⭐⭐ · Hard
Variadic templates accept any number of template/function arguments via a parameter pack (`template<class... Ts>`, `Ts... args`). You expand packs with `args...` and process them via recursion or fold expressions. They power `make_unique`, `tuple`, `emplace`, and type-safe printf-like APIs.

**250. What are fold expressions (C++17)?** ⭐⭐⭐ · Medium
Fold expressions reduce a parameter pack with a binary operator without recursion:
```cpp
template<class... T> auto sum(T... a){ return (a + ... + 0); }
```
Unary/binary and left/right folds exist (`(... op pack)`, `(pack op ...)`). They vastly simplify variadic code.

**251. What is SFINAE?** ⭐⭐⭐ · Hard
"Substitution Failure Is Not An Error": if substituting template arguments produces an invalid type/expression in the *immediate context*, that candidate is silently removed from overload resolution rather than causing a hard error. It enables compile-time overload selection based on type properties (via `enable_if`, `decltype`, etc.). See *Ch 32*.

**252. What is `std::enable_if` and how is it used?** ⭐⭐⭐ · Hard
`std::enable_if<Cond, T>::type` exists only when `Cond` is true, so putting it in a signature enables/disables an overload via SFINAE:
```cpp
template<class T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
void f(T){ /* only for integrals */ }
```
C++20 concepts largely supersede this with cleaner syntax.

**253. What are C++20 concepts and why are they better than SFINAE?** ⭐⭐⭐⭐ · Medium
Concepts are named, composable compile-time predicates on template parameters (`template<std::integral T>`). They give readable constraints, far better error messages, and cleaner overload control than `enable_if`/SFINAE. `requires` clauses/expressions express ad hoc constraints. See *Ch 33*.

**254. What is a `requires` clause vs a `requires` expression?** ⭐⭐⭐ · Hard
A `requires` *clause* constrains a template (`template<class T> requires Cond<T>`). A `requires` *expression* (`requires(T a){ a.size(); }`) is a compile-time bool testing whether operations are valid. You often use a requires-expression to define a concept, then apply it in a requires-clause.

**255. What are type traits?** ⭐⭐⭐ · Medium
Type traits (`<type_traits>`) are compile-time metafunctions querying or transforming types: `is_integral_v<T>`, `is_same_v<A,B>`, `remove_reference_t<T>`, `conditional_t<...>`. They're the toolbox for template metaprogramming, constraints, and perfect forwarding.

**256. What is `std::is_same` / `std::decay` used for?** ⭐⭐ · Medium
`is_same_v<A,B>` tests type identity at compile time. `std::decay_t<T>` applies the conversions that occur when passing by value (removes references/cv, decays arrays/functions to pointers) — useful to get the "stored" type of a forwarded argument.

**257. What is template metaprogramming (TMP)?** ⭐⭐ · Hard
TMP performs computation at compile time using templates (recursive instantiation, traits) to generate types or values — e.g., compile-time factorials, type lists. Modern C++ increasingly replaces heavy TMP with `constexpr` functions and concepts, which are more readable.

**258. What is the difference between `typename` and `class` in template parameters?** ⭐⭐⭐ · Easy
In a template parameter list they're interchangeable (`template<class T>` ≡ `template<typename T>`). `typename` is *also* required to disambiguate a dependent type (`typename T::value_type`). Convention: `class` for type params, `typename` where clarity or dependent-name disambiguation is needed.

**259. Why do you sometimes need `typename` before a dependent name?** ⭐⭐⭐ · Hard
For a name dependent on a template parameter, the compiler assumes it's a value unless told otherwise. `typename T::iterator it;` tells it that `T::iterator` is a type. Similarly `template` disambiguates dependent template members (`obj.template get<0>()`).

**260. What is a non-type template parameter (NTTP)?** ⭐⭐⭐ · Medium
A template parameter that is a value, not a type: `template<int N> struct Array { int data[N]; };` or `std::array<T,N>`. C++20 broadened allowed NTTP types (including some literal class types), enabling compile-time strings and richer generic code.

**261. What is `if constexpr` and how does it simplify templates?** ⭐⭐⭐ · Medium
`if constexpr(cond)` compiles only the taken branch for a given instantiation, so the other branch may contain code invalid for that type. It replaces tag dispatch/SFINAE for many compile-time branches, e.g., handling pointer vs value types in one function.

**262. What is the difference between overloading and specialization for functions?** ⭐⭐⭐ · Hard
Function templates can't be *partially* specialized; you overload instead. Full specialization of function templates is allowed but interacts confusingly with overload resolution, so the guidance is to prefer plain overloading (and `if constexpr`/concepts) over specializing function templates.

**263. What are variable templates?** ⭐⭐ · Easy
C++14 variable templates parameterize a variable by type/value: `template<class T> constexpr T pi = T(3.1415926535);`. The trait `_v` helpers (`is_integral_v`) are variable templates, giving cleaner syntax than `::value`.

**264. What is two-phase name lookup?** ⭐⭐ · Hard
Template code is checked in two phases: non-dependent names are looked up at *definition* time; dependent names (on template params) are looked up at *instantiation* time (partly via ADL). This is why some correct-looking code fails until instantiated and why `this->` is sometimes needed to access base members in templates.

**265. Why might you need `this->` to access base class members in a template?** ⭐⭐ · Hard
In a class template deriving from a dependent base, unqualified names to base members aren't looked up in the dependent base during phase one. Writing `this->member` (or `Base<T>::member`) defers lookup to instantiation, making the member visible.

**266. What is perfect forwarding and how do templates enable it?** ⭐⭐⭐⭐ · Hard
Perfect forwarding passes arguments to another function preserving their value category (lvalue/rvalue) and cv-qualifiers, using a forwarding reference `T&&` plus `std::forward<T>(arg)`. It lets wrappers like `make_unique`/`emplace` construct objects as if called directly. See *Ch 35*.

**267. What is a forwarding (universal) reference vs an rvalue reference?** ⭐⭐⭐⭐ · Hard
`T&&` is a *forwarding reference* only when `T` is a deduced template parameter (or `auto&&`); then reference collapsing lets it bind to both lvalues and rvalues. A concrete `Widget&&` is a plain rvalue reference binding only to rvalues. The distinction determines whether to use `std::forward` vs `std::move`.

**268. What is reference collapsing?** ⭐⭐⭐ · Hard
When references combine during deduction/aliasing, they collapse by the rule "any lvalue ref wins": `& &`, `& &&`, `&& &` → `&`; only `&& &&` → `&&`. This mechanism makes forwarding references work: an lvalue argument deduces `T&`, so `T&&` collapses to `T&`.

**269. What is the difference between `std::move` and `std::forward` in generic code?** ⭐⭐⭐⭐ · Hard
`std::move` unconditionally casts to rvalue (use when you *own* the value and want to move it). `std::forward<T>` conditionally casts — to rvalue only if the original argument was an rvalue — preserving value category through a forwarding reference. Use `forward` in perfect-forwarding wrappers, `move` when moving out.

**270. What is a deduction guide?** ⭐⭐ · Hard
A deduction guide tells CTAD how to deduce class template arguments from constructor calls when the implicit guides are insufficient:
```cpp
template<class It> Vec(It,It) -> Vec<typename std::iterator_traits<It>::value_type>;
```
It maps constructor argument types to the class's template arguments.

**271. What are the costs of templates (code bloat, compile time)?** ⭐⭐⭐ · Medium
Each distinct instantiation generates separate code, potentially bloating the binary and slowing compiles. Mitigations: factor type-independent logic into non-template base functions, use explicit instantiation, and prefer `constexpr`/concepts over heavy TMP. Weigh generality against build cost.

**272. What is tag dispatch?** ⭐⭐ · Hard
Tag dispatch selects an overload at compile time using small empty "tag" types (often iterator-category tags) as extra arguments, routing to the best implementation without runtime checks. Pre-C++17 it was the idiomatic alternative to `if constexpr`.

**273. What is the curiously recurring template pattern used for in libraries?** ⭐⭐ · Hard
CRTP provides static polymorphism and mixins: a base template can inject functionality that calls into the derived type without virtual overhead (e.g., comparison mixins, `enable_shared_from_this`, expression templates). It trades runtime flexibility for compile-time performance.

**274. What is `std::declval` and where is it used?** ⭐⭐ · Hard
`std::declval<T>()` yields an rvalue of `T` in unevaluated contexts (like `decltype`) without needing a constructor, letting you probe member/return types: `decltype(std::declval<T>().foo())`. It never actually creates an object — only valid inside `decltype`/`noexcept`/`sizeof`.

**275. How do concepts improve template error messages?** ⭐⭐⭐ · Medium
Because constraints are checked at the call site with named requirements, the compiler can say "constraint `Sortable` not satisfied: `T` has no `operator<`" instead of dumping a deep instantiation backtrace. This front-loads and localizes errors, dramatically improving the template debugging experience.

---

## Section 7 — Modern C++ (11/14/17/20) (Questions 276–315)

**276. What are the headline features of C++11?** ⭐⭐⭐⭐ · Medium
Move semantics/rvalue references, `auto`/`decltype`, lambdas, range-for, smart pointers, `nullptr`, `constexpr`, uniform `{}` initialization, variadic templates, `std::thread`/atomics, `enum class`, `override`/`final`, and `std::function`. It's the release that defined "modern C++."

**277. What did C++14 add?** ⭐⭐⭐ · Easy
Generic lambdas (`auto` params), lambda init-captures, return-type deduction for normal functions (`auto f(){...}`), variable templates, `std::make_unique`, relaxed `constexpr`, and binary literals/digit separators. It's a refinement release over C++11.

**278. What are the major C++17 features?** ⭐⭐⭐⭐ · Medium
Structured bindings, `if`/`switch` init statements, `if constexpr`, fold expressions, CTAD, `std::optional`/`variant`/`any`/`string_view`, parallel algorithms, guaranteed copy elision, inline variables, and filesystem library. A very practical, widely-adopted release.

**279. What are the major C++20 features?** ⭐⭐⭐⭐ · Medium
Concepts, ranges, coroutines, modules, the spaceship operator `<=>`, `constexpr` expansions, `std::span`, `std::format`, `std::jthread`/`stop_token`, atomic smart-pointer/wait, calendar/timezone, and `consteval`/`constinit`. A landmark release comparable to C++11.

**280. What is move semantics and why was it added?** ⭐⭐⭐⭐ · Medium
Move semantics lets resources be transferred from temporaries/expiring objects instead of deep-copied, turning O(n) copies into O(1) pointer steals. It made returning large objects by value and storing them in containers efficient, and underpins `unique_ptr`. See *Ch 35*.

**281. What is an rvalue reference?** ⭐⭐⭐⭐ · Medium
`T&&` binds to rvalues (temporaries/`std::move`d values), enabling functions to detect "this value is expiring and can be pillaged." Move constructors/assignment take rvalue references to steal resources safely.

**282. What is the difference between `std::move` and copy at the call site?** ⭐⭐⭐ · Easy
`func(x)` copies `x` (lvalue), leaving it usable. `func(std::move(x))` casts `x` to rvalue so a move overload can steal its guts; afterward `x` is valid-but-unspecified and shouldn't be read except to reassign/destroy. Use `move` only when you truly no longer need `x`.

**283. What is uniform initialization (`{}`) and its benefits/pitfalls?** ⭐⭐⭐ · Medium
Brace initialization works consistently across aggregates, containers, and scalars, and forbids narrowing conversions (`int x{3.5};` is an error). Pitfall: for types with an `initializer_list` constructor, `{}` prefers it (`std::vector<int>{3}` makes `{3}`, not size 3), which can surprise.

**284. What is an initializer_list?** ⭐⭐⭐ · Easy
`std::initializer_list<T>` is a lightweight read-only view over a brace-enclosed sequence, enabling `std::vector<int> v{1,2,3};` and custom types to accept `{...}`. Its elements are const and backed by temporary storage, so don't hold onto them beyond the expression.

**285. What are lambdas and their anatomy?** ⭐⭐⭐⭐ · Easy
A lambda `[captures](params) specifiers -> ret { body }` creates an anonymous function object. Captures bind surrounding variables; specifiers include `mutable`/`constexpr`/`noexcept`. Lambdas are the idiomatic way to pass behavior to algorithms and threads. See *Ch 27*.

**286. What is a generic lambda?** ⭐⭐⭐ · Easy
A lambda with `auto` parameters (C++14), which compiles to a closure with a templated `operator()`: `[](auto a, auto b){ return a + b; }`. It works for any argument types, like a mini function template inline.

**287. What is `constexpr` and how has it evolved?** ⭐⭐⭐⭐ · Medium
`constexpr` marks functions/objects usable in constant expressions. It has steadily relaxed: C++14 allowed loops/locals, C++17 added `if constexpr` and `constexpr` lambdas, C++20 permits `try`/allocation/virtual calls and `std::vector`/`string` in constexpr. It enables ever more compile-time computation.

**288. What is `noexcept` and its two roles?** ⭐⭐⭐ · Medium
`noexcept` (specifier) declares a function won't throw; violating it calls `std::terminate`. `noexcept(expr)` (operator) queries at compile time whether an expression is non-throwing. It enables optimizations (move-in-vector) and is part of the function type since C++17.

**289. What are coroutines in C++20?** ⭐⭐ · Hard
Coroutines are functions that can suspend and resume, using `co_await`, `co_yield`, and `co_return`. They enable async I/O, generators, and lazy sequences without manual state machines. C++20 provides the low-level machinery; you typically use a library type (task/generator) on top. See *Ch 37*.

**290. What is `std::format` (C++20)?** ⭐⭐⭐ · Easy
`std::format("{} + {} = {}", a, b, a+b)` provides type-safe, Python-style string formatting, replacing `printf` (unsafe) and iostream verbosity. It's fast, extensible for user types, and returns a `std::string`. C++23 adds `std::print`.

**291. What is `std::string_view` and its main benefit/danger?** ⭐⭐⭐⭐ · Medium
A non-owning view (ptr+len) over character data enabling zero-copy string parameters and substrings. Benefit: no allocation/copy. Danger: dangling if the source string dies or reallocates, and it may not be null-terminated — never store one beyond the source's lifetime.

**292. What is `std::optional` vs returning a pointer or sentinel?** ⭐⭐⭐⭐ · Easy
`optional<T>` clearly encodes "value or none" with value semantics (no heap, no lifetime issues), unlike pointers (nullability plus ownership ambiguity) or magic sentinels (`-1`, empty string). It self-documents intent and prevents forgetting the "missing" case.

**293. What is `std::variant` + `std::visit`?** ⭐⭐⭐ · Medium
`variant` holds one of several types; `std::visit(visitor, var)` dispatches to the right overload for the active alternative — a type-safe, exhaustive alternative to manual tagging or virtual hierarchies. Great for ASTs, state machines, and sum types.

**294. What are designated initializers (C++20)?** ⭐⭐ · Easy
For aggregates, you can name members: `Config c{.timeout = 30, .retries = 3};`. This improves readability and lets you skip defaulted members, though (unlike C) the order must match declaration order.

**295. What is `[[no_unique_address]]`?** ⭐⭐ · Hard
This C++20 attribute lets a potentially-empty member occupy no space by overlapping with other members, extending empty-base-optimization to member subobjects. Libraries use it to store stateless allocators/comparators without size cost.

**296. What is the difference between `emplace` and `insert` in modern APIs?** ⭐⭐⭐ · Medium
`emplace`/`emplace_back` construct elements in place by forwarding constructor arguments, avoiding a temporary; `insert`/`push_back` take an already-built object. For expensive-to-construct types `emplace` can be faster, though results are often equal thanks to elision/moves.

**297. What is `std::jthread` and how does it improve on `std::thread`?** ⭐⭐⭐ · Medium
`std::jthread` (C++20) automatically joins in its destructor (RAII, no `terminate` from forgetting to join) and supports cooperative cancellation via `std::stop_token`. It's the safer default for owning threads. See *Ch 38*.

**298. What is structured binding with maps?** ⭐⭐⭐ · Easy
```cpp
for (const auto& [key, value] : myMap) { ... }
```
This unpacks each `pair<const K,V>` into named references, far clearer than `it->first`/`it->second`.

**299. What is the difference between `const` and `constexpr` for member functions in modern C++?** ⭐⭐ · Medium
`const` member functions can be called on const objects and promise not to mutate logical state. `constexpr` member functions can also be evaluated at compile time. A function can be both, and C++20/23 keep expanding what `constexpr` members may do (including many standard containers).

**300. What are attributes added across C++ versions?** ⭐⭐ · Easy
`[[noreturn]]`, `[[carries_dependency]]` (C++11); `[[deprecated]]` (C++14); `[[nodiscard]]`, `[[maybe_unused]]`, `[[fallthrough]]` (C++17); `[[likely]]`, `[[unlikely]]`, `[[no_unique_address]]` (C++20). They standardize hints previously done via compiler-specific pragmas.

**301. What is `std::span` and how does it improve function interfaces?** ⭐⭐⭐ · Medium
`std::span<T>` lets a function accept any contiguous range (array, vector, `std::array`) with size info, without templates or copies, and with bounds-aware access. It replaces the error-prone `(pointer, length)` pair idiom.

**302. What is the difference between `auto` return and trailing return type?** ⭐⭐ · Medium
`auto f()` deduces the return type from `return` statements (C++14). A trailing return type `auto f() -> T` is needed when the type depends on parameters (e.g., `decltype(a+b)`) or for clarity. Use trailing returns for `decltype`-dependent or complex return types.

**303. What are transparent comparators (`std::less<>`)?** ⭐⭐ · Hard
`std::map<K,V,std::less<>>` (with empty angle brackets) enables *heterogeneous lookup*: you can `find` with a type comparable to `K` (e.g., look up a `std::string` key with a `string_view`) without constructing a temporary key. It avoids needless allocations.

**304. What is `if`/`switch` with initializer (C++17)?** ⭐⭐⭐ · Easy
`if (auto it = m.find(k); it != m.end()) {...}` scopes a variable to the condition and its branches, keeping the enclosing scope clean and reducing lifetime bugs. Same pattern works with `switch`.

**305. What is the difference between `std::endl` avoidance and modern I/O practices?** ⭐⭐ · Easy
Modern practice: use `'\n'` not `std::endl` in loops (avoid flushes), `std::format`/`std::print` for formatting, `sync_with_stdio(false)` for speed when not mixing C I/O, and pass strings by `string_view`. These reduce overhead and improve clarity.

**306. What is a fold expression's use in modern variadic code?** ⭐⭐⭐ · Medium
Folds concisely implement variadic operations: printing all args (`((std::cout << args << ' '), ...)`), summing, checking all/any conditions (`(pred(args) && ...)`), or calling a function on each. They replaced verbose recursive variadic templates.

**307. What is `consteval` and a use case?** ⭐⭐ · Hard
`consteval` functions must execute at compile time; calling one with runtime values is an error. Use cases: enforce compile-time-only computations (e.g., validated format strings, compile-time hashing) where a runtime fallback would be a bug.

**308. What is `constinit` and what does it prevent?** ⭐⭐ · Hard
`constinit` guarantees a static/thread-storage variable is initialized at compile time (static initialization), preventing the static-initialization-order fiasco. Unlike `constexpr`, it doesn't make the variable `const`, so it can still be mutated at runtime.

**309. What is the difference between C++ modules and headers?** ⭐⭐ · Medium
Modules are compiled once into a binary interface and `import`ed, avoiding repeated text inclusion/parsing, macro leakage, and include-order fragility — yielding faster builds and true encapsulation. Headers are textual and re-parsed per TU. Migration is gradual due to tooling. See *Ch 37*.

**310. What is `std::bit_cast` (C++20)?** ⭐⭐ · Medium
`std::bit_cast<To>(from)` reinterprets an object's bits as another same-size trivially-copyable type without UB (unlike `reinterpret_cast`), and is `constexpr`. It's the correct way to type-pun (e.g., float↔uint32 for bit tricks).

**311. What are the C++20 comparison categories?** ⭐⭐ · Hard
`operator<=>` returns `std::strong_ordering` (equal values are indistinguishable), `weak_ordering` (equivalent but distinguishable, e.g., case-insensitive strings), or `partial_ordering` (some values unordered, e.g., floating-point NaN). Choosing the right category defines correct semantics for defaulted comparisons.

**312. What is the difference between `std::move` on a `const` object?** ⭐⭐⭐ · Medium
`std::move(constObj)` yields a `const T&&`, which can't bind to a move constructor (`T&&`), so it silently *copies* instead. Moving from const objects is a common performance bug — don't declare things you intend to move from as `const`.

**313. What is guaranteed copy elision (C++17) and its consequences?** ⭐⭐⭐ · Medium
Returning/initializing from a prvalue no longer creates a temporary at all — the object is constructed directly in its destination, so no copy/move is performed *or even required to exist*. This lets you return non-movable types by value from factory functions.

**314. What is the significance of `std::ranges` algorithms over classic ones?** ⭐⭐⭐ · Medium
`std::ranges::sort(v)` takes ranges directly (no `begin/end` pairs), supports projections (sort by a member), enforces constraints via concepts (clearer errors), and composes with views. They're safer and more expressive than the iterator-pair algorithms. See *Ch 28*.

**315. How do you decide which C++ standard to target?** ⭐⭐ · Easy
Match your compilers/toolchain and dependencies: C++17 is a safe, broadly supported baseline; C++20 is production-ready in recent toolchains (concepts/ranges/format are compelling). Prefer the newest standard your build matrix and libraries fully support, and gate experimental features behind feature-test macros.

---

## Section 8 — Concurrency & Multithreading (Questions 316–360)

**316. What is the difference between a process and a thread?** ⭐⭐⭐⭐ · Easy
A process is an independent program with its own address space and resources; a thread is a unit of execution within a process sharing that address space (code, heap, globals) but with its own stack and registers. Threads are cheaper to create and communicate via shared memory, but that sharing introduces data races. See *Ch 43*.

**317. What is `std::thread` and how do you start/join one?** ⭐⭐⭐⭐ · Easy
`std::thread t(func, args...)` starts a thread running `func`. You must `t.join()` (wait for it) or `t.detach()` (let it run independently) before it's destroyed, or the destructor calls `std::terminate`. `std::jthread` (C++20) auto-joins. See *Ch 38*.

**318. What happens if you don't join or detach a `std::thread`?** ⭐⭐⭐⭐ · Medium
Its destructor calls `std::terminate`, crashing the program. This forces explicit lifetime decisions. `std::jthread` fixes this by joining automatically in its destructor — prefer it.

**319. What is a data race and how is it different from a race condition?** ⭐⭐⭐⭐ · Medium
A *data race* is concurrent, unsynchronized access to the same memory where at least one is a write — it's undefined behavior in C++. A *race condition* is a broader logic bug where correctness depends on timing/ordering; it can exist even without a data race. Fix data races with synchronization (mutexes/atomics).

**320. What is a mutex and how do you use it safely?** ⭐⭐⭐⭐ · Easy
A mutex (mutual exclusion) ensures only one thread enters a critical section at a time. Use RAII locks (`std::lock_guard`/`std::scoped_lock`) rather than manual `lock()`/`unlock()` so the mutex releases even on exceptions/early returns. See *Ch 39*.

**321. What is the difference between `lock_guard`, `unique_lock`, and `scoped_lock`?** ⭐⭐⭐⭐ · Medium
`lock_guard` is a minimal RAII lock (lock on construction, unlock on destruction, no flexibility). `unique_lock` adds deferred locking, timed locking, manual unlock/relock, and works with condition variables. `scoped_lock` (C++17) locks multiple mutexes at once deadlock-free. Prefer `lock_guard`/`scoped_lock` unless you need `unique_lock`'s flexibility.

**322. What is a deadlock and what are its four conditions?** ⭐⭐⭐⭐ · Medium
Deadlock is when threads wait forever for each other's resources. Coffman's conditions: mutual exclusion, hold-and-wait, no preemption, and circular wait — all four must hold. Break any one to prevent it (e.g., consistent lock ordering breaks circular wait).

**323. How do you prevent deadlocks?** ⭐⭐⭐⭐ · Medium
Acquire locks in a consistent global order, use `std::scoped_lock`/`std::lock` to grab multiple mutexes atomically, prefer lock-free or single-lock designs, use `try_lock` with backoff, and minimize lock scope. Avoid calling unknown callbacks while holding a lock.

**324. What is a condition variable and the wait/notify pattern?** ⭐⭐⭐⭐ · Medium
A condition variable lets threads sleep until notified of a state change, avoiding busy-waiting. Wait with a predicate under a `unique_lock`:
```cpp
cv.wait(lock, []{ return ready; });   // guards against spurious wakeups
```
Producers set state and call `cv.notify_one()`/`notify_all()`. See *Ch 39*.

**325. What is a spurious wakeup and how do you handle it?** ⭐⭐⭐ · Medium
A condition variable may wake without a matching notification. Always wait with a predicate (or a `while` loop rechecking the condition) so the thread re-sleeps if the condition isn't actually met — never a bare `cv.wait(lock)`.

**326. Why must you hold the mutex when modifying the shared state a CV guards?** ⭐⭐⭐ · Hard
To avoid a lost wakeup: if you change state and notify without the lock, a waiting thread could check the predicate, find it false, and sleep *between* your change and notify, missing it. Holding the mutex around the state change orders it correctly with the waiter's predicate check.

**327. What is `std::atomic` and when do you use it?** ⭐⭐⭐⭐ · Medium
`std::atomic<T>` provides indivisible read/modify/write operations without locks for simple shared data (counters, flags, pointers). It prevents data races on that variable and lets you specify memory ordering. Use it for lightweight synchronization; use mutexes for compound invariants. See *Ch 41*.

**328. What is the difference between `std::atomic` and `volatile`?** ⭐⭐⭐⭐ · Medium
`volatile` prevents compiler caching/reordering of *that* access for hardware/signal purposes but gives no atomicity or inter-thread ordering. `std::atomic` guarantees atomic operations and defines cross-thread visibility/ordering. For threading, always use `atomic`, never `volatile`.

**329. What are the memory orderings in C++?** ⭐⭐ · Hard
`memory_order_relaxed` (atomicity only, no ordering), `acquire` (no reads/writes move before it), `release` (none move after it), `acq_rel` (both, for RMW), and `seq_cst` (default, single total order). Acquire/release pairs establish happens-before between threads. Choosing weaker orderings is a performance/correctness trade-off. See *Ch 41*.

**330. What is the difference between acquire and release semantics?** ⭐⭐ · Hard
A *release* store publishes all prior writes so that a thread performing an *acquire* load on the same atomic sees them (happens-before). Together they form a one-way barrier used to hand off data (e.g., set data, then release-store a "ready" flag; reader acquire-loads the flag then reads data safely).

**331. What is sequential consistency (`seq_cst`)?** ⭐⭐ · Hard
`seq_cst` gives all `seq_cst` operations a single global total order consistent with program order, the most intuitive model and the default for atomics. It's the safest but can be slower than acquire/release on some hardware because it may require stronger fences.

**332. What is a `std::future` and `std::promise`?** ⭐⭐⭐⭐ · Medium
A `promise` is a write-end you set a value/exception on; the paired `future` is a read-end another thread `get()`s (blocking until ready). They provide a one-shot, thread-safe communication channel for asynchronous results. See *Ch 40*.

**333. What is `std::async` and its launch policies?** ⭐⭐⭐ · Medium
`std::async(policy, f, args...)` runs `f` and returns a `future`. `std::launch::async` forces a new thread; `std::launch::deferred` runs lazily on `get()`; the default lets the implementation choose. Caveat: a `future` from `async` blocks in its destructor until completion.

**334. What is `std::packaged_task`?** ⭐⭐ · Medium
`packaged_task<Sig>` wraps a callable so that invoking it stores the result in an associated `future`. It's useful for building thread pools/task queues: create tasks, hand out their futures, and run the tasks on worker threads.

**335. What is thread pool and why use one?** ⭐⭐⭐ · Medium
A thread pool maintains a fixed set of worker threads consuming tasks from a queue, amortizing thread-creation cost and bounding concurrency to hardware. It's the standard pattern for server workloads instead of spawning a thread per task. Often implemented with a queue + CV + workers.

**336. What is false sharing and how do you avoid it?** ⭐⭐⭐ · Hard
False sharing occurs when two threads modify different variables that happen to share a cache line, causing the line to ping-pong between cores' caches and killing performance despite no logical sharing. Avoid by padding/aligning hot per-thread data to cache-line boundaries (`alignas(std::hardware_destructive_interference_size)`).

**337. What is `thread_local` storage?** ⭐⭐⭐ · Medium
`thread_local` gives each thread its own instance of a variable, initialized per thread, avoiding synchronization for per-thread state (e.g., per-thread buffers, RNG state). It has construction/destruction cost per thread and can complicate lifetimes.

**338. What is a lock-free vs wait-free algorithm?** ⭐⭐ · Hard
Lock-free: system-wide progress is guaranteed (at least one thread advances), so no deadlock, though individual threads may retry. Wait-free (stronger): every thread completes in a bounded number of steps regardless of others. Both avoid locks via atomics/CAS but are hard to design correctly. See *Ch 42*.

**339. What is a compare-and-swap (CAS) operation?** ⭐⭐⭐ · Hard
`compare_exchange_strong/weak(expected, desired)` atomically sets an atomic to `desired` only if it currently equals `expected`, else updates `expected` with the current value. It's the primitive for lock-free algorithms (typically in a retry loop). `weak` may fail spuriously but is cheaper in loops.

**340. What is the ABA problem?** ⭐⭐ · Hard
In lock-free code, a value changes from A to B and back to A between a thread's read and its CAS, so the CAS wrongly succeeds even though state changed meaningfully (e.g., a freed-and-reused node). Solutions: tagged pointers/version counters, hazard pointers, or RCU.

**341. What is `std::call_once` / `std::once_flag`?** ⭐⭐⭐ · Easy
They ensure an initialization runs exactly once across threads even under contention: `std::call_once(flag, init);`. It's the thread-safe way to do lazy one-time setup (e.g., a singleton), and function-local `static` initialization provides the same guarantee more simply.

**342. Is a local `static` initialization thread-safe?** ⭐⭐⭐ · Medium
Yes — since C++11, initialization of a function-local `static` is guaranteed thread-safe ("magic statics"): concurrent callers block until the first completes initialization. This makes the Meyers singleton safe without explicit locking.

**343. What is a `std::shared_mutex` (reader-writer lock)?** ⭐⭐⭐ · Medium
It allows many concurrent readers (`shared_lock`) or one exclusive writer (`unique_lock`), improving throughput for read-heavy data. Use `std::shared_lock` for reads and `std::unique_lock`/`lock_guard` for writes. Beware writer starvation under constant reads.

**344. What is the producer-consumer problem and a solution?** ⭐⭐⭐⭐ · Medium
Producers add items, consumers remove them, sharing a bounded buffer. Solution: a mutex protecting the queue plus condition variables for "not empty"/"not full," so consumers wait when empty and producers wait when full. It's the canonical CV exercise (thread-safe queue).

**345. How do you implement a thread-safe queue?** ⭐⭐⭐⭐ · Hard
Wrap a `std::queue` with a `std::mutex` and a `condition_variable`; `push` locks, enqueues, and `notify_one`; `pop` waits on the CV with a predicate `!q.empty()`, then dequeues. Return values by move/`optional` and consider a shutdown flag to unblock waiters. See *Ch 39*.

**346. What is a semaphore and does C++ have one?** ⭐⭐⭐ · Medium
A semaphore is a counter controlling access to N resources: `acquire` decrements (blocking at 0), `release` increments. C++20 adds `std::counting_semaphore` and `std::binary_semaphore`, useful for signaling and bounding concurrency without a full mutex+CV.

**347. What is a `std::latch` and `std::barrier` (C++20)?** ⭐⭐ · Medium
A `latch` is a single-use countdown: threads `count_down` and `wait` until it reaches zero (e.g., wait for N tasks to finish). A `barrier` is reusable: threads rendezvous per phase, optionally running a completion function, ideal for iterative parallel algorithms.

**348. What is memory model happens-before?** ⭐⭐ · Hard
"Happens-before" is the partial order guaranteeing visibility: if A happens-before B, A's effects are visible to B. It's established by sequenced-before (within a thread) and synchronizes-with (e.g., a release store observed by an acquire load). Absence of happens-before between conflicting accesses is a data race.

**349. What is livelock?** ⭐⭐ · Medium
Livelock is when threads keep changing state in response to each other without making progress (e.g., both repeatedly back off and retry in lockstep). Unlike deadlock they're not blocked, but no work completes. Randomized backoff or arbitration resolves it.

**350. What is thread starvation?** ⭐⭐ · Medium
Starvation is when a thread is perpetually denied a resource because others monopolize it (e.g., low-priority thread under a busy high-priority one, or writers under constant readers). Fair scheduling, fair locks, or priority adjustments mitigate it.

**351. What is the difference between concurrency and parallelism?** ⭐⭐⭐ · Easy
Concurrency is *structuring* a program as independently progressing tasks (may interleave on one core); parallelism is *executing* multiple tasks simultaneously on multiple cores. Concurrency is about design/composition; parallelism is about hardware execution. You can have one without the other.

**352. What is a memory fence/barrier?** ⭐⭐ · Hard
`std::atomic_thread_fence(order)` imposes ordering constraints on surrounding memory operations without an associated atomic variable, preventing the compiler/CPU from reordering across it. It's a lower-level tool to pair with relaxed atomics; acquire/release on atomics usually suffice.

**353. What are the pitfalls of detaching threads?** ⭐⭐⭐ · Medium
A detached thread may outlive objects it references (dangling access), can't be joined/waited on, and may still be running at program exit (accessing destroyed globals). Prefer joining (`jthread`) or a managed pool; detach only for truly fire-and-forget work with self-contained lifetime.

**354. How do you cancel a thread cooperatively?** ⭐⭐⭐ · Medium
C++ has no forced kill; use cooperative cancellation: check an atomic/`std::stop_token` flag periodically and return when set. `std::jthread` passes a `stop_token` and requests stop on destruction, the idiomatic C++20 approach.

**355. What is the double-checked locking pattern and its historical bug?** ⭐⭐ · Hard
It checks a flag without a lock, then locks and rechecks before initializing, to avoid locking on the fast path. Pre-C++11 it was broken due to reordering/visibility (no memory model). It's now correct with `std::atomic` acquire/release or, more simply, replaced by magic statics/`call_once`.

**356. What is `std::atomic_flag`?** ⭐⭐ · Medium
`atomic_flag` is the simplest, guaranteed lock-free atomic boolean with `test_and_set`/`clear` (and `test`/wait in C++20). It's the primitive for building spinlocks and is the only type guaranteed lock-free on all platforms.

**357. What is a spinlock and when is it appropriate?** ⭐⭐ · Hard
A spinlock busy-waits (looping on an atomic) instead of sleeping, avoiding context-switch overhead when critical sections are extremely short and contention is low. It wastes CPU under contention or long holds, so mutexes are usually better; spinlocks suit kernel/low-latency niches.

**358. Why are singletons tricky in multithreaded code?** ⭐⭐⭐ · Medium
Naive lazy initialization races on first access. Safe approaches: Meyers singleton (function-local `static`, thread-safe since C++11), `std::call_once`, or eager initialization. Also mind destruction order and testability concerns of singletons generally.

**359. What is oversubscription and its effect?** ⭐⭐ · Medium
Oversubscription is running many more threads than hardware cores, causing excessive context switching, cache thrashing, and reduced throughput. Size thread pools to `std::thread::hardware_concurrency()` (adjusted for I/O-bound vs CPU-bound work) rather than spawning unboundedly.

**360. How do you debug and detect concurrency bugs?** ⭐⭐⭐ · Medium
Use ThreadSanitizer (data-race detection), stress/soak tests, deterministic testing where possible, code review of lock ordering, and logging with thread IDs. Design to minimize shared mutable state (immutability, message passing) since races are nondeterministic and hard to reproduce.

---

## Section 9 — Operating System Concepts (Questions 361–390)

**361. What is the difference between a process and a thread (OS view)?** ⭐⭐⭐⭐ · Easy
A process has its own virtual address space, file descriptors, and PCB; threads within a process share that address space and resources but have separate stacks/registers/PC. Context switching between threads is cheaper than between processes (no address-space switch). See *Ch 43*.

**362. What is context switching and its cost?** ⭐⭐⭐⭐ · Medium
A context switch saves one thread/process's CPU state (registers, PC, stack pointer) and restores another's so the CPU can multiplex execution. Costs include the save/restore, scheduler overhead, and — for processes — TLB/cache flushing, making switches on the order of microseconds. Excessive switching (oversubscription) hurts throughput.

**363. What is virtual memory?** ⭐⭐⭐⭐ · Medium
Virtual memory gives each process a private, contiguous-looking address space mapped to physical frames (and disk) by the MMU via page tables. It enables isolation, more memory than physical RAM (via paging), and simpler linking. Address translation is cached by the TLB.

**364. What is paging?** ⭐⭐⭐⭐ · Medium
Paging divides memory into fixed-size pages (virtual) and frames (physical); page tables map pages to frames. It eliminates external fragmentation and enables demand paging (load pages on access) and swapping. A missing page triggers a page fault handled by the OS.

**365. What is a page fault?** ⭐⭐⭐ · Medium
A page fault occurs when a program accesses a page not currently in RAM. The OS traps, loads the page from disk (or allocates it), updates the page table, and resumes. "Minor" faults just need mapping; "major" faults require disk I/O and are costly. Excessive faulting is thrashing.

**366. What is thrashing?** ⭐⭐⭐ · Medium
Thrashing is when a system spends more time paging in/out than executing, because the working set exceeds physical memory. Throughput collapses. Fixes: add RAM, reduce multiprogramming degree, or improve locality; the OS may use working-set models to avoid it.

**367. What is the TLB?** ⭐⭐⭐ · Medium
The Translation Lookaside Buffer is a small, fast cache of recent virtual→physical page translations inside the MMU, avoiding a full page-table walk on every access. TLB misses are costly; large pages ("huge pages") reduce TLB pressure for big working sets.

**368. What is the difference between paging and segmentation?** ⭐⭐ · Medium
Paging splits memory into fixed-size pages (no external fragmentation, may waste with internal fragmentation). Segmentation splits it into variable-size logical segments (code/data/stack) matching program structure but causing external fragmentation. Modern systems mostly use paging, sometimes with a thin segmentation layer.

**369. What are CPU scheduling algorithms?** ⭐⭐⭐ · Medium
Common ones: FCFS (simple, convoy effect), SJF/SRTF (optimal average wait but needs burst prediction, can starve), Round Robin (fair, time-sliced, good for interactivity), Priority (can starve, needs aging), and Multilevel Feedback Queues (adaptive, used in real OSes). Trade-offs balance throughput, latency, and fairness.

**370. What is the difference between preemptive and non-preemptive scheduling?** ⭐⭐⭐ · Easy
Preemptive scheduling can interrupt a running task to switch to another (better responsiveness, needs synchronization). Non-preemptive lets a task run until it blocks/yields (simpler, but a long task can hog the CPU). Modern general-purpose OSes are preemptive.

**371. What is a deadlock at the OS level and how is it handled?** ⭐⭐⭐ · Medium
OS deadlock: processes block forever waiting on each other's held resources (same Coffman conditions). Handling strategies: prevention (deny a condition), avoidance (Banker's algorithm using max-claims), detection + recovery (kill/rollback), or the "ostrich" approach (ignore, as many OSes do for rare cases).

**372. What is a semaphore vs a mutex (OS)?** ⭐⭐⭐ · Medium
A mutex is a locking primitive with ownership — only the locker unlocks — for mutual exclusion. A semaphore is a signaling counter (no ownership) allowing up to N concurrent holders; a binary semaphore can signal between threads. Using a semaphore where a mutex is needed loses ownership guarantees.

**373. What is a race condition and critical section?** ⭐⭐⭐⭐ · Easy
A critical section is code accessing shared resources that must not run concurrently. A race condition is when the outcome depends on the unsynchronized interleaving of threads in a critical section. Protect critical sections with locks/atomics to enforce mutual exclusion.

**374. What is the producer-consumer / bounded-buffer problem (OS)?** ⭐⭐⭐ · Medium
A classic synchronization problem: producers and consumers share a fixed buffer and must not overfill/underflow it. Solved with a mutex plus two counting semaphores (empty slots, full slots) or a mutex + condition variables. It models pipelines and I/O buffering.

**375. What is the difference between user mode and kernel mode?** ⭐⭐⭐ · Medium
User mode runs application code with restricted privileges (no direct hardware access); kernel mode runs the OS with full privileges. Crossing from user to kernel (via a system call/trap) is controlled and has overhead. This separation protects the system from buggy/malicious programs.

**376. What is a system call?** ⭐⭐⭐ · Easy
A system call is the controlled interface by which a user program requests a privileged service from the kernel (I/O, memory, process control), switching to kernel mode. Examples: `read`, `write`, `fork`, `mmap`. They're relatively expensive, so libraries batch/buffer to reduce them.

**377. What is `fork()` and copy-on-write?** ⭐⭐⭐ · Medium
`fork()` creates a child process duplicating the parent's address space. Copy-on-write makes this cheap: pages are shared read-only and only copied when either process writes, avoiding duplicating memory that's never modified (especially before an `exec`).

**378. What is cache coherence?** ⭐⭐ · Hard
In multicore systems each core caches memory; cache coherence protocols (e.g., MESI) ensure all cores see a consistent view by tracking cache-line states and invalidating/updating on writes. Coherence traffic (and false sharing) is a key multithreading performance factor.

**379. What is the memory hierarchy and why does it matter?** ⭐⭐⭐⭐ · Medium
From fastest/smallest to slowest/largest: registers → L1/L2/L3 cache → RAM → SSD/disk. Each level is ~an order of magnitude slower. Because cache misses cost hundreds of cycles, cache-friendly data layout (contiguity, locality) often matters more than algorithmic constants.

**380. What is spatial vs temporal locality?** ⭐⭐⭐ · Easy
Temporal locality: recently accessed data is likely accessed again soon (favor reuse/caching). Spatial locality: data near recently accessed addresses is likely accessed soon (favor contiguous layouts like `vector`). Exploiting both maximizes cache hit rates.

**381. What is NUMA?** ⭐⭐ · Hard
Non-Uniform Memory Access: in multi-socket systems, each CPU has faster access to its local memory than to remote memory attached to another socket. NUMA-aware code pins threads and allocates memory locally to avoid slow cross-node access; ignoring NUMA can halve performance.

**382. What is the difference between a mutex and a spinlock (OS)?** ⭐⭐⭐ · Medium
A mutex blocks (sleeps) the waiting thread, yielding the CPU (good for longer waits). A spinlock busy-loops (good only for very short critical sections, avoids context-switch cost). Kernels use spinlocks in interrupt contexts where sleeping is forbidden.

**383. What is demand paging and lazy allocation?** ⭐⭐ · Medium
Demand paging loads a page into RAM only when first accessed (via a page fault), rather than up front, saving memory and startup time. Similarly, `malloc`/`mmap` may reserve virtual address space and commit physical pages lazily on first touch.

**384. What is a zombie process and an orphan process?** ⭐⭐ · Medium
A zombie has terminated but its exit status hasn't been reaped by the parent (`wait`), so its PCB lingers. An orphan's parent died first; it's re-parented to `init`/`systemd`, which reaps it. Too many zombies leak PIDs — parents should reap children.

**385. What are the states of a process?** ⭐⭐⭐ · Easy
Typical states: New, Ready (waiting for CPU), Running, Blocked/Waiting (on I/O or event), and Terminated. The scheduler moves processes between Ready and Running; I/O moves Running to Blocked and back to Ready on completion.

**386. What is inter-process communication (IPC)?** ⭐⭐⭐ · Medium
IPC mechanisms let processes exchange data despite separate address spaces: pipes/FIFOs, message queues, shared memory (fastest, needs synchronization), sockets (also across machines), and signals. Choice depends on locality, data volume, and synchronization needs.

**387. What is virtual memory overcommit?** ⭐⭐ · Medium
The OS may allow processes to allocate more virtual memory than physically available, betting not all is used simultaneously (thanks to lazy paging/COW). If usage exceeds capacity, the OOM killer terminates processes. Overcommit improves utilization but risks unpredictable kills.

**388. What is the working set of a process?** ⭐⭐ · Medium
The working set is the set of pages a process actively uses in a time window. Keeping each process's working set resident avoids thrashing; the OS uses working-set estimates to decide how many processes to keep in memory and which pages to evict.

**389. What is a context switch's effect on cache/TLB?** ⭐⭐ · Hard
Switching processes often invalidates the TLB (different address space) and pollutes caches with the new process's data, so the resumed process suffers cold-cache/TLB misses. This "cache footprint" cost is why frequent switching and poor affinity degrade performance; CPU affinity helps.

**390. What is priority inversion and how is it solved?** ⭐⭐ · Hard
Priority inversion is when a high-priority task waits on a lock held by a low-priority task that itself is preempted by medium-priority tasks, effectively blocking the high-priority one. Solutions: priority inheritance (the holder temporarily inherits the waiter's priority) or priority ceiling protocols.

---

## Section 10 — Networking Basics (Questions 391–415)

**391. What is the difference between TCP and UDP?** ⭐⭐⭐⭐ · Easy
TCP is connection-oriented, reliable, ordered, and flow/congestion-controlled (at the cost of latency/overhead) — used for web, email, file transfer. UDP is connectionless, unreliable, unordered, and lightweight — used for real-time media, gaming, DNS, where speed beats guaranteed delivery. See *Ch 44*.

**392. What is the TCP three-way handshake?** ⭐⭐⭐⭐ · Medium
Connection setup: client sends SYN, server replies SYN-ACK, client sends ACK. This synchronizes sequence numbers and confirms both directions work before data flows. Teardown uses a four-way FIN/ACK exchange. It adds one round-trip of latency before data.

**393. How does TCP ensure reliability?** ⭐⭐⭐ · Medium
Via sequence numbers (ordering), acknowledgments and retransmission (lost segments resent), checksums (corruption detection), sliding-window flow control (don't overwhelm the receiver), and congestion control (don't overwhelm the network). Together they deliver a reliable ordered byte stream over an unreliable IP layer.

**394. What is the OSI model vs the TCP/IP model?** ⭐⭐⭐ · Easy
OSI has 7 layers (Physical, Data Link, Network, Transport, Session, Presentation, Application) as a conceptual reference. TCP/IP is the practical 4/5-layer model (Link, Internet, Transport, Application). Interviewers mainly probe Transport (TCP/UDP) and Application (HTTP/DNS).

**395. What happens when you type a URL in a browser?** ⭐⭐⭐⭐ · Medium
DNS resolves the hostname to an IP; a TCP connection (and TLS handshake for HTTPS) is established; the browser sends an HTTP request; the server responds; the browser parses HTML and fetches sub-resources (CSS/JS/images), then renders. Caching, keep-alive, and CDNs optimize each step.

**396. What is DNS and how does resolution work?** ⭐⭐⭐⭐ · Medium
DNS maps human-readable names to IP addresses. Resolution walks a hierarchy: resolver → root servers → TLD servers → authoritative servers, with caching at each level (and TTLs) to reduce lookups. It usually runs over UDP (port 53), falling back to TCP for large responses.

**397. What is HTTP and how do HTTP/1.1, HTTP/2, HTTP/3 differ?** ⭐⭐⭐ · Medium
HTTP is a stateless request/response protocol. HTTP/1.1 uses text and one request per connection at a time (head-of-line blocking); HTTP/2 adds binary framing and multiplexing over one TCP connection; HTTP/3 runs over QUIC (UDP), removing TCP head-of-line blocking and speeding up setup.

**398. What is the difference between HTTP and HTTPS?** ⭐⭐⭐⭐ · Easy
HTTPS is HTTP over TLS, adding encryption (confidentiality), integrity, and server authentication via certificates. It prevents eavesdropping and tampering. It's now the default; browsers flag plain HTTP as insecure.

**399. What is TLS and how does the handshake work (briefly)?** ⭐⭐⭐ · Medium
TLS secures a channel: the client and server negotiate a cipher suite, the server proves identity with a certificate (chain to a trusted CA), and they establish a shared symmetric session key (via ECDHE for forward secrecy). Subsequent data is encrypted/authenticated with that key. TLS 1.3 streamlines this to one round-trip.

**400. What is a socket?** ⭐⭐⭐⭐ · Easy
A socket is an endpoint for network communication, identified by an IP address and port (plus protocol). The Berkeley sockets API (`socket`, `bind`, `listen`, `accept`, `connect`, `send`/`recv`) is the standard interface. A TCP connection is uniquely identified by the 4-tuple (src IP:port, dst IP:port).

**401. What are the main socket API calls for a TCP server/client?** ⭐⭐⭐ · Medium
Server: `socket()` → `bind()` → `listen()` → `accept()` (per connection) → `recv`/`send` → `close`. Client: `socket()` → `connect()` → `send`/`recv` → `close`. `accept` returns a new socket per client so the listener keeps accepting.

**402. What is the difference between blocking and non-blocking I/O?** ⭐⭐⭐ · Medium
Blocking I/O suspends the thread until the operation completes (simple but needs a thread per connection). Non-blocking I/O returns immediately (often `EWOULDBLOCK`), letting one thread manage many connections via readiness notification. Non-blocking scales better for high connection counts.

**403. What is I/O multiplexing (`select`/`poll`/`epoll`)?** ⭐⭐⭐ · Hard
These let one thread wait on many file descriptors for readiness. `select`/`poll` scan all fds each call (O(n)); `epoll` (Linux) / `kqueue` (BSD) use event registration for O(1) readiness delivery, scaling to tens of thousands of connections — the basis of high-performance servers (the C10k solution).

**404. What is the difference between latency and bandwidth/throughput?** ⭐⭐⭐ · Easy
Latency is the delay for a single message (round-trip time). Bandwidth is the channel's capacity; throughput is the actual data rate achieved. High bandwidth doesn't fix high latency — a satellite link can have huge bandwidth but poor latency. Both shape protocol design.

**405. What is the difference between a port and an IP address?** ⭐⭐⭐ · Easy
An IP address identifies a host on the network; a port (0–65535) identifies a specific service/socket on that host. Together (IP:port) they address a communication endpoint. Well-known ports include 80 (HTTP), 443 (HTTPS), 22 (SSH), 53 (DNS).

**406. What is NAT?** ⭐⭐ · Medium
Network Address Translation maps many private (internal) IPs to one or few public IPs by rewriting address/port in packets, conserving IPv4 addresses and adding a layer of isolation. It complicates peer-to-peer connectivity (hence STUN/TURN/hole-punching).

**407. What is the difference between REST and RPC?** ⭐⭐⭐ · Medium
REST models resources with uniform HTTP verbs (GET/POST/PUT/DELETE) and is stateless/cacheable, great for public web APIs. RPC (e.g., gRPC) models remote *procedure calls*, often over binary protocols (Protocol Buffers/HTTP/2), lower-latency and strongly typed, favored for internal microservices.

**408. What makes an API RESTful?** ⭐⭐ · Easy
Statelessness, resource-based URIs, use of standard HTTP methods and status codes, representation via JSON/XML, cacheability, and (ideally) HATEOAS. These constraints yield scalable, uniform, evolvable interfaces.

**409. What are common HTTP status code classes?** ⭐⭐⭐ · Easy
1xx informational, 2xx success (200 OK, 201 Created), 3xx redirection (301/304), 4xx client errors (400 Bad Request, 401/403, 404 Not Found, 429 Too Many Requests), 5xx server errors (500, 502, 503). Correct codes make APIs debuggable and standards-compliant.

**410. What is TCP flow control vs congestion control?** ⭐⭐ · Hard
Flow control (receiver window) prevents a fast sender from overwhelming a slow *receiver*. Congestion control (e.g., slow start, AIMD, CUBIC) prevents overwhelming the *network*, inferring congestion from loss/delay and adjusting the sending rate. Both regulate throughput but for different bottlenecks.

**411. What is head-of-line blocking?** ⭐⭐ · Medium
When one delayed/lost item stalls all items behind it. In HTTP/1.1 a slow response blocks the connection; in HTTP/2, a lost TCP segment stalls all multiplexed streams (TCP-level HOL). HTTP/3 over QUIC eliminates transport-level HOL blocking with independent streams.

**412. What is a WebSocket and how does it differ from HTTP?** ⭐⭐ · Medium
WebSocket provides a persistent, full-duplex connection over a single TCP link, established by upgrading an HTTP handshake. Unlike request/response HTTP, either side can push messages anytime, ideal for real-time apps (chat, live updates) without polling.

**413. What is the difference between symmetric and asymmetric encryption?** ⭐⭐⭐ · Medium
Symmetric uses one shared key for encrypt/decrypt — fast, but key distribution is hard. Asymmetric uses a public/private key pair — solves key exchange and enables signatures, but is slow. TLS combines them: asymmetric to exchange a symmetric session key, then symmetric for bulk data.

**414. What is idempotency in APIs?** ⭐⭐⭐ · Medium
An idempotent operation produces the same result whether performed once or many times (GET, PUT, DELETE), so retries after network failures are safe. POST is generally non-idempotent (creates duplicates); idempotency keys make it safe to retry. Crucial for reliable distributed systems.

**415. How do you handle partial reads/writes on a TCP socket?** ⭐⭐⭐ · Medium
TCP is a byte stream, so `recv`/`send` may transfer fewer bytes than requested. You must loop until the full message is read/written, and frame messages (length prefix or delimiters) since TCP has no message boundaries. Ignoring this is a classic networking bug.

---

## Section 11 — Data Structures & Algorithms (Questions 416–460)

**416. What is Big-O notation and why do we use it?** ⭐⭐⭐⭐ · Easy
Big-O describes an algorithm's asymptotic upper-bound growth rate as input size n grows, ignoring constants and lower-order terms. It lets us compare algorithms independent of hardware. Related: Ω (lower bound), Θ (tight bound). Interviewers expect both time and space complexity for every solution. See *Ch 29*.

**417. What is the difference between time and space complexity?** ⭐⭐⭐⭐ · Easy
Time complexity measures how running time scales with input size; space complexity measures how auxiliary memory scales. There's often a trade-off (e.g., hashing trades space for time). Always state both, and clarify whether space counts the output/recursion stack.

**418. What is amortized complexity?** ⭐⭐⭐ · Medium
Amortized complexity averages the cost of an operation over a sequence, so occasional expensive operations are spread out. `vector::push_back` is amortized O(1) despite O(n) reallocations because they're geometrically rare. It's the honest per-operation cost over time.

**419. What is the difference between an array and a linked list?** ⭐⭐⭐⭐ · Easy
Arrays give O(1) random access and cache-friendly contiguous storage but O(n) insert/delete in the middle and costly resizing. Linked lists give O(1) insert/delete given a node but O(n) access and poor locality (pointer chasing). Choose arrays by default; lists for frequent splicing.

**420. How do you reverse a linked list?** ⭐⭐⭐⭐ · Easy
Iteratively rewire `next` pointers with three pointers (prev, curr, next) in O(n) time, O(1) space:
```cpp
Node* rev(Node* h){ Node* p=nullptr; while(h){ Node* n=h->next; h->next=p; p=h; h=n; } return p; }
```
A recursive version is O(n) space due to the call stack.

**421. How do you detect a cycle in a linked list?** ⭐⭐⭐⭐ · Medium
Floyd's tortoise-and-hare: advance one pointer by 1 and another by 2; if they meet there's a cycle, O(n) time, O(1) space. To find the cycle start, reset one pointer to the head and advance both by 1 until they meet again.

**422. What is a hash table and how does it achieve O(1)?** ⭐⭐⭐⭐ · Medium
A hash table maps keys to bucket indices via a hash function, giving average O(1) insert/lookup/delete. Collisions are handled by chaining or open addressing. Worst case degrades to O(n) with bad hashing; a good hash and load-factor management keep it near O(1). See *Ch 47*.

**423. What is the difference between a BST and a balanced BST?** ⭐⭐⭐⭐ · Medium
A plain BST keeps keys ordered (left < node < right) for O(h) operations, but a skewed tree degrades to O(n). Balanced BSTs (AVL, red-black) enforce O(log n) height via rotations on insert/delete, guaranteeing O(log n) operations. `std::map`/`set` use red-black trees. See *Ch 48*.

**424. What is the difference between AVL and red-black trees?** ⭐⭐⭐ · Hard
AVL trees are more strictly balanced (height difference ≤ 1), giving faster lookups but more rotations on modification. Red-black trees allow looser balance (longest path ≤ 2× shortest), fewer rotations, so they favor insert/delete-heavy workloads — which is why the STL uses them.

**425. What is a heap and what is it used for?** ⭐⭐⭐⭐ · Medium
A binary heap is a complete tree stored in an array satisfying the heap property (parent ≥ children for a max-heap). It gives O(1) access to the max/min and O(log n) insert/extract. Uses: priority queues, heapsort, top-k, and Dijkstra/Prim. See *Ch 49*.

**426. How do you build a heap in O(n)?** ⭐⭐⭐ · Hard
Bottom-up heapify: starting from the last non-leaf down to the root, sift each node down. Although each sift is O(log n), most nodes are near the bottom with small subtrees, so the total is O(n) — better than n inserts (O(n log n)). `std::make_heap` does this.

**427. What is a trie and when is it useful?** ⭐⭐⭐ · Medium
A trie (prefix tree) stores strings by shared prefixes, giving O(L) insert/lookup where L is key length, independent of the number of keys. It excels at prefix queries, autocomplete, and dictionary lookups, at the cost of higher memory than a hash set. See *Ch 50*.

**428. What is the difference between BFS and DFS?** ⭐⭐⭐⭐ · Medium
BFS explores level by level using a queue, finding shortest paths in unweighted graphs; DFS goes deep using a stack/recursion, natural for connectivity, cycle detection, topological sort, and backtracking. Both are O(V+E). Choose BFS for shortest/level problems, DFS for exhaustive/path problems. See *Ch 58*.

**429. How does Dijkstra's algorithm work and what are its limits?** ⭐⭐⭐⭐ · Hard
Dijkstra finds shortest paths from a source in graphs with non-negative weights, greedily expanding the closest unsettled vertex using a min-priority-queue: O((V+E) log V). It fails with negative edges (use Bellman-Ford). It's a staple of routing and network problems. See *Ch 58*.

**430. What is the difference between Dijkstra and Bellman-Ford?** ⭐⭐⭐ · Hard
Dijkstra is faster (O((V+E) log V)) but requires non-negative weights. Bellman-Ford handles negative edges and detects negative cycles, relaxing all edges V-1 times in O(V·E). Use Bellman-Ford only when negative weights are possible.

**431. What is dynamic programming?** ⭐⭐⭐⭐ · Medium
DP solves problems with overlapping subproblems and optimal substructure by storing subproblem results to avoid recomputation. Two styles: top-down memoization (recursion + cache) and bottom-up tabulation. It turns exponential brute force into polynomial time. See *Ch 56*.

**432. What is the difference between memoization and tabulation?** ⭐⭐⭐⭐ · Medium
Memoization is top-down: recurse naturally and cache results, computing only needed subproblems (recursion overhead, possible stack depth). Tabulation is bottom-up: fill a table iteratively in dependency order (no recursion, easier to optimize space). Both share the same complexity; choose by clarity/constraints.

**433. How do you recognize a DP problem?** ⭐⭐⭐ · Medium
Look for optimal substructure (optimal solution built from optimal subproblems) and overlapping subproblems (same computations repeat). Signals include "count the number of ways," "min/max cost," "longest/shortest," and choices at each step with future dependence. Define the state and transition first.

**434. What is the difference between greedy and DP?** ⭐⭐⭐⭐ · Medium
Greedy makes a locally optimal choice at each step and never reconsiders — fast and simple but only correct when the problem has the greedy-choice property (e.g., interval scheduling, Huffman). DP explores overlapping subproblems for a globally optimal answer. When greedy is unproven, use DP. See *Ch 56*.

**435. What is the two-pointer technique?** ⭐⭐⭐⭐ · Medium
Two indices move through data (same or opposite directions) to solve problems in O(n) that would otherwise be O(n²): pair-sum in a sorted array, removing duplicates, partitioning, merging. It exploits sortedness or monotonic structure to avoid nested loops. See *Ch 57*.

**436. What is the sliding window technique?** ⭐⭐⭐⭐ · Medium
Maintain a window (subarray/substring) with two pointers, expanding/contracting to satisfy a constraint while tracking an aggregate, giving O(n) for many subarray/substring problems (max sum of size k, longest substring without repeats). Works when the metric updates incrementally. See *Ch 57*.

**437. What is binary search and its key invariant?** ⭐⭐⭐⭐ · Medium
Binary search finds a target in a sorted range by halving the search space each step, O(log n). The invariant is that the answer stays within `[lo, hi]`. Pitfalls: overflow in `mid = lo + (hi-lo)/2`, and correct boundary updates. It also applies to "binary search on the answer." See *Ch 57*.

**438. What is "binary search on the answer"?** ⭐⭐⭐ · Hard
When the answer is a value in a monotonic feasibility range (e.g., minimum capacity, max speed), binary-search the answer space and check feasibility with a predicate at each midpoint. It converts optimization into O(log(range) · check) — common in "minimize the maximum" problems.

**439. What is backtracking?** ⭐⭐⭐⭐ · Medium
Backtracking incrementally builds candidates and abandons ("backtracks") a partial solution as soon as it can't lead to a valid one, exploring the state space as a tree with pruning. It solves permutations, combinations, N-Queens, Sudoku, and subset problems. Complexity is often exponential but pruning helps. See *Ch 55*.

**440. What is the difference between a stack and a queue?** ⭐⭐⭐⭐ · Easy
A stack is LIFO (push/pop at one end) — used for recursion, undo, expression parsing, DFS. A queue is FIFO (enqueue at back, dequeue at front) — used for BFS, scheduling, buffering. Both support O(1) core operations. See *Ch 46*.

**441. What is a deque and its advantages?** ⭐⭐⭐ · Medium
A double-ended queue supports O(1) insertion/removal at both ends. It's used for sliding-window maximum (monotonic deque), work-stealing schedulers, and as the default backing for `stack`/`queue`. `std::deque` also allows O(1) random access.

**442. What is Union-Find (Disjoint Set Union)?** ⭐⭐⭐⭐ · Hard
DSU tracks a partition of elements into disjoint sets with `find` (representative) and `union` operations. With path compression and union by rank/size, operations run in near-constant amortized time (inverse Ackermann). Uses: Kruskal's MST, connectivity, cycle detection. See *Ch 52*.

**443. What is topological sort?** ⭐⭐⭐ · Medium
A linear ordering of a DAG's vertices such that every edge u→v has u before v. Computed via DFS (postorder reversed) or Kahn's algorithm (repeatedly remove in-degree-0 nodes), both O(V+E). Uses: build/dependency ordering, course scheduling. A cycle means no valid ordering exists.

**444. What is the difference between quicksort and mergesort?** ⭐⭐⭐⭐ · Medium
Quicksort partitions around a pivot in place (O(1) extra), average O(n log n) but worst-case O(n²), not stable. Mergesort divides and merges, always O(n log n) and stable, but needs O(n) extra space. Quicksort is usually faster in practice (cache); mergesort suits linked lists/stability/external sort. See *Ch 54*.

**445. Why is quicksort's worst case O(n²) and how is it avoided?** ⭐⭐⭐ · Medium
Consistently bad pivots (e.g., smallest/largest on sorted input) make partitions of size n-1, yielding O(n²). Avoid with randomized/median-of-three pivots and introsort's switch to heapsort at deep recursion (what `std::sort` does), guaranteeing O(n log n).

**446. What is the complexity of common sorting algorithms?** ⭐⭐⭐ · Easy
Bubble/insertion/selection: O(n²) (insertion is O(n) on nearly sorted). Merge/heap: O(n log n) always. Quick: O(n log n) average, O(n²) worst. Counting/radix/bucket: O(n+k) for bounded integer keys (non-comparison). Comparison sorts have an Ω(n log n) lower bound.

**447. What is the lower bound for comparison-based sorting?** ⭐⭐⭐ · Hard
Ω(n log n), because a comparison sort's decision tree must distinguish n! permutations, and a binary tree with n! leaves has height ≥ log₂(n!) = Θ(n log n). Non-comparison sorts (counting/radix) beat this by exploiting key structure.

**448. What is a segment tree used for?** ⭐⭐ · Hard
A segment tree answers range queries (sum/min/max) and point/range updates in O(log n) over an array, with O(n) build and O(n) space. With lazy propagation it supports range updates efficiently. Uses: range-sum/min problems, competitive programming. See *Ch 51*.

**449. What is a Fenwick (Binary Indexed) tree?** ⭐⭐ · Hard
A Fenwick tree supports prefix-sum queries and point updates in O(log n) with O(n) space, using clever bit manipulation of indices. It's simpler and more memory-efficient than a segment tree for prefix-sum/inversion-count style problems, though less general.

**450. How do you find the shortest path in an unweighted graph?** ⭐⭐⭐⭐ · Easy
BFS from the source: because it explores by increasing distance, the first time it reaches a node is via a shortest path, O(V+E). Track distances/parents in the BFS. For weighted graphs use Dijkstra/Bellman-Ford instead.

**451. What is the difference between an adjacency matrix and adjacency list?** ⭐⭐⭐ · Easy
An adjacency matrix uses O(V²) space with O(1) edge lookup — good for dense graphs. An adjacency list uses O(V+E) space and iterates neighbors efficiently — good for sparse graphs (most real graphs). Choose based on density and operations. See *Ch 52*.

**452. What is the complexity of graph traversal?** ⭐⭐⭐ · Easy
Both BFS and DFS visit each vertex and edge once: O(V+E) with an adjacency list, O(V²) with an adjacency matrix (scanning each row). Space is O(V) for the visited set and the queue/stack.

**453. What is a minimum spanning tree and which algorithms find it?** ⭐⭐⭐ · Hard
An MST connects all vertices of a weighted undirected graph with minimum total edge weight and no cycles. Kruskal's (sort edges, add with Union-Find) is O(E log E); Prim's (grow from a vertex with a min-heap) is O(E log V). Uses: network/clustering design. See *Ch 58*.

**454. What is the difference between a complete, full, and balanced binary tree?** ⭐⭐ · Medium
A full binary tree has every node with 0 or 2 children. A complete tree has all levels full except possibly the last, filled left-to-right (heaps). A balanced tree keeps height O(log n). These terms are often conflated but have precise, distinct meanings.

**455. How do you find the lowest common ancestor (LCA)?** ⭐⭐⭐ · Hard
For a BST, walk from the root going left/right until the two values split — O(h). For a general binary tree, recurse and return the node where the two targets are found in different subtrees — O(n). For many queries, preprocess with binary lifting or Euler tour + sparse table for O(log n)/O(1) queries.

**456. What is memoization's impact on recursion complexity (example: Fibonacci)?** ⭐⭐⭐ · Easy
Naive recursive Fibonacci is O(2ⁿ) due to recomputation; memoizing each `fib(k)` once makes it O(n) time, O(n) space. An iterative bottom-up version reduces space to O(1). It's the canonical demonstration of DP's power.

**457. What is the knapsack problem and its variants?** ⭐⭐⭐ · Hard
0/1 knapsack: maximize value within a weight capacity, each item used once — DP over (item, capacity), O(nW) pseudo-polynomial. Unbounded knapsack allows repeats; fractional knapsack is solvable greedily. It models resource allocation and is a DP archetype. See *Ch 56*.

**458. What is the longest common subsequence (LCS) problem?** ⭐⭐⭐ · Medium
LCS finds the longest subsequence common to two sequences (not necessarily contiguous) via DP on a 2D table in O(mn) time/space (space reducible to O(min(m,n))). It underlies diff tools and edit distance. Distinguish it from longest common *substring* (contiguous).

**459. What is the difference between a subarray, subsequence, and subset?** ⭐⭐⭐ · Easy
A subarray is contiguous; a subsequence preserves order but can skip elements (not contiguous); a subset ignores order entirely. Mixing them up leads to wrong algorithms — clarify which the problem means before solving.

**460. How do you approach a coding problem in an interview?** ⭐⭐⭐⭐ · Medium
Clarify requirements and constraints, work through examples/edge cases, state a brute-force approach and its complexity, then optimize (identify the pattern: two-pointer, DP, hashing…), code cleanly while talking through it, and finally test with examples and edge cases. Communicate throughout. See *Ch 63*.

---

## Section 12 — System Design & LLD (Questions 461–485)

**461. What is the difference between HLD and LLD?** ⭐⭐⭐⭐ · Medium
High-Level Design defines the system architecture — components, services, data flow, storage, scaling — answering "how do the pieces fit." Low-Level Design details classes, interfaces, methods, and relationships within a component, answering "how do I implement this cleanly" (often the C++ LLD round). See *Ch 60*.

**462. What are the SOLID principles' role in LLD?** ⭐⭐⭐⭐ · Medium
SOLID guides class-level design so systems stay extensible and maintainable: single responsibility keeps classes focused, open/closed lets you add features without editing existing code, LSP preserves substitutability, ISP avoids fat interfaces, and DIP decouples via abstractions. Interviewers expect you to justify designs with them. See *Ch 13*.

**463. What is the Singleton pattern and its drawbacks?** ⭐⭐⭐ · Medium
Singleton ensures one instance with global access (via a static local for thread safety). Drawbacks: it's essentially global state (hard to test/mock), hides dependencies, and can cause lifetime/ordering issues. Prefer dependency injection; use singletons sparingly for genuinely single resources. See *Ch 61*.

**464. What is the Factory pattern?** ⭐⭐⭐⭐ · Medium
A Factory encapsulates object creation, returning objects through a common interface so clients don't depend on concrete types. Factory Method defers instantiation to subclasses; Abstract Factory creates families of related objects. It supports the open/closed and dependency-inversion principles.

**465. What is the Observer pattern?** ⭐⭐⭐ · Medium
Observer defines a one-to-many dependency: subjects notify registered observers of state changes, decoupling publishers from subscribers. Used for event systems, MVC, and reactive updates. Watch for lifetime issues (dangling observers) and notification storms.

**466. What is the Strategy pattern?** ⭐⭐⭐ · Medium
Strategy encapsulates interchangeable algorithms behind a common interface so behavior can be selected/swapped at runtime without changing the client. In C++ it's often a `std::function`, a template policy, or an interface pointer. It embodies "favor composition over inheritance."

**467. What is the difference between the Adapter, Decorator, and Proxy patterns?** ⭐⭐ · Hard
Adapter converts one interface into another expected by clients. Decorator adds responsibilities to an object dynamically by wrapping it (same interface). Proxy controls access to an object (lazy loading, access control, remoting) with the same interface. All three wrap, but for different intents.

**468. What is dependency injection?** ⭐⭐⭐ · Medium
DI provides a class's dependencies from outside (via constructor/setter/interface) instead of the class creating them, decoupling components and enabling testing with mocks. It's the practical realization of the dependency-inversion principle. Constructor injection is preferred for required dependencies.

**469. How would you design an LRU cache?** ⭐⭐⭐⭐ · Hard
Combine a hash map (key → list node) with a doubly linked list ordered by recency: on access, move the node to the front (O(1)); on insert past capacity, evict the tail (least recently used). Both get/put are O(1). It's a classic LLD + coding problem. See *Ch 53*.

**470. What is the difference between LRU and LFU eviction?** ⭐⭐⭐ · Medium
LRU evicts the least *recently* used item (recency-based, simple, good for temporal locality). LFU evicts the least *frequently* used (frequency-based, better when popularity is stable, but needs frequency counts and handles aging poorly). Choose based on access patterns.

**471. What is horizontal vs vertical scaling?** ⭐⭐⭐⭐ · Easy
Vertical scaling adds power to one machine (more CPU/RAM) — simple but capped and a single point of failure. Horizontal scaling adds more machines — near-limitless and fault-tolerant, but needs load balancing, statelessness, and data partitioning. Modern systems favor horizontal.

**472. What is load balancing?** ⭐⭐⭐ · Medium
A load balancer distributes incoming requests across multiple servers to improve throughput, availability, and fault tolerance, using strategies like round-robin, least-connections, or consistent hashing. It also performs health checks to route around failed instances.

**473. What is caching and what are common caching strategies?** ⭐⭐⭐⭐ · Medium
Caching stores frequently accessed data in fast storage to reduce latency/load. Strategies: cache-aside (app loads on miss), read-through/write-through (cache handles DB), write-back (defer writes), and write-around. Key concerns: eviction policy, TTL, and invalidation ("one of the two hard problems"). See *Ch 62*.

**474. What is the CAP theorem?** ⭐⭐⭐ · Hard
In a distributed system you can guarantee at most two of Consistency, Availability, and Partition tolerance. Since network partitions are unavoidable, you effectively choose between consistency (CP) and availability (AP) during a partition. It frames trade-offs in database/system choices.

**475. What is the difference between SQL and NoSQL?** ⭐⭐⭐ · Medium
SQL databases are relational, schema-based, ACID-compliant, and great for structured data and complex queries/joins. NoSQL (key-value, document, column, graph) offers flexible schemas and horizontal scalability with eventual consistency, suiting large-scale, high-velocity, or unstructured data. Choose by consistency and access-pattern needs.

**476. What is a message queue and why use one?** ⭐⭐⭐ · Medium
A message queue (e.g., Kafka, RabbitMQ) decouples producers from consumers via asynchronous messaging, enabling buffering, load leveling, retries, and independent scaling. It improves resilience (consumers can be down temporarily) and supports event-driven architectures.

**477. How would you design a rate limiter?** ⭐⭐⭐ · Hard
Common algorithms: token bucket (refill tokens at a rate, allow bursts up to bucket size), leaky bucket (constant outflow), fixed/sliding window counters. Store counters in a fast shared store (Redis) for distributed limiting. Token bucket is the most common for smooth limiting with bursts.

**478. What is idempotency and why does it matter in distributed systems?** ⭐⭐⭐ · Medium
An idempotent operation yields the same result no matter how many times it's applied, making retries after timeouts/failures safe (no duplicate charges/orders). Achieve it with idempotency keys and dedup checks. It's essential because distributed calls fail and get retried.

**479. What is eventual consistency?** ⭐⭐ · Medium
In eventual consistency, replicas may temporarily diverge but converge to the same value if no new updates occur — trading immediate consistency for availability and low latency (AP systems). It's acceptable for many use cases (social feeds) but not for, say, bank balances.

**480. What is the difference between synchronous and asynchronous communication?** ⭐⭐⭐ · Easy
Synchronous calls block until a response (simple, tight coupling, latency-sensitive, e.g., REST/gRPC request-response). Asynchronous communication (message queues, events) decouples timing, improving resilience and scalability at the cost of complexity and eventual consistency.

**481. How would you design a URL shortener (key ideas)?** ⭐⭐⭐ · Medium
Generate a unique short key (base-62 of an ID or hash), store key→URL mapping in a scalable KV store, redirect on lookup (301/302), and add caching for hot links plus analytics. Concerns: key generation without collisions, custom aliases, and read-heavy scaling.

**482. What is a thread pool's role in server design?** ⭐⭐⭐ · Medium
A thread pool bounds concurrency and reuses threads to handle requests, avoiding per-request thread creation cost and oversubscription. Combined with an event loop (`epoll`) for I/O, it enables high-throughput servers. Sizing balances CPU-bound vs I/O-bound workloads.

**483. What are the tradeoffs of microservices vs a monolith?** ⭐⭐⭐ · Medium
Monoliths are simpler to build/deploy/test initially but scale and evolve poorly at large team sizes. Microservices enable independent scaling/deployment and team autonomy but add network latency, distributed-systems complexity, and operational overhead. Start monolithic; split when justified by scale/organization.

**484. How do you ensure thread safety in a shared cache design?** ⭐⭐⭐ · Hard
Options: a mutex/`shared_mutex` around the structure (reader-writer for read-heavy), sharding/striping the cache to reduce contention, lock-free/atomic structures, or a concurrent hash map. For an LRU cache, guard the map+list together; consider per-shard locks to scale.

**485. What is back-of-the-envelope estimation and why do interviewers ask for it?** ⭐⭐⭐ · Medium
It's rough quantitative reasoning about scale — QPS, storage, bandwidth, memory — using round numbers (e.g., "1M users × 10 KB = 10 GB"). It shows you can size systems, pick appropriate technologies, and identify bottlenecks before designing. Know key latency numbers and powers of two.

---

## Section 13 — Behavioral (Questions 486–500)

**486. What is the STAR method?** ⭐⭐⭐⭐ · Easy
STAR structures behavioral answers: Situation (context), Task (your responsibility), Action (what *you* specifically did), and Result (measurable outcome). It keeps stories concise and focused on your impact. Prepare 6–8 STAR stories covering leadership, conflict, failure, and success. See *Ch 64*.

**487. "Tell me about yourself" — how should you answer?** ⭐⭐⭐⭐ · Easy
Give a tight 60–90-second narrative: present (current role/impact), past (relevant experience and a key achievement), and future (why this role/company). Tailor it to the job, lead with strengths, and avoid reciting your résumé chronologically. End with why you're excited about this opportunity.

**488. "Tell me about a time you faced a conflict with a teammate."** ⭐⭐⭐ · Medium
Use STAR: describe a real disagreement, focus on how you sought to understand their view, communicated data/tradeoffs, and reached a constructive resolution, ending with the positive outcome and what you learned. Show empathy and ownership, never blame.

**489. "Tell me about your biggest failure."** ⭐⭐⭐⭐ · Medium
Choose a real, meaningful failure you owned. Explain the situation honestly, what went wrong and your role in it, the corrective action, and — most importantly — the concrete lessons and how you've applied them since. Growth and accountability are what interviewers assess.

**490. "Why do you want to work here?"** ⭐⭐⭐⭐ · Easy
Connect specifics about the company (products, technology, mission, scale, culture) to your skills and goals. Show you've researched them and explain the mutual fit — what excites you and what you'll contribute. Avoid generic answers that fit any company.

**491. "Why are you leaving your current job?"** ⭐⭐⭐ · Medium
Frame it positively around growth: seeking new challenges, larger scale, technical depth, or impact that your current role can't offer. Never disparage your current employer or colleagues — it signals a red flag about how you'd speak of them later.

**492. "Tell me about a time you showed leadership."** ⭐⭐⭐ · Medium
Leadership doesn't require a title. Describe driving a project, mentoring, resolving ambiguity, or influencing without authority — via STAR — emphasizing initiative, how you aligned others, and the result. For senior roles, highlight ownership and multiplying others' impact.

**493. "How do you handle disagreement with your manager?"** ⭐⭐⭐ · Medium
Show you disagree respectfully and with data: raise concerns privately, present tradeoffs, listen to their context, and — once a decision is made — commit and support it ("disagree and commit"). Give a concrete example where this led to a good outcome.

**494. "Tell me about a time you had to meet a tight deadline."** ⭐⭐⭐ · Medium
Use STAR: describe how you prioritized ruthlessly, scoped/negotiated requirements, communicated risks early, and delivered — or delivered a well-communicated reduced scope. Emphasize planning and stakeholder communication over heroics/burnout.

**495. "How do you prioritize competing tasks?"** ⭐⭐⭐ · Medium
Explain a framework: assess impact vs effort/urgency, align with team/business goals, communicate tradeoffs with stakeholders, and revisit as things change. Give a real example where prioritization decisions produced good outcomes. Show you focus on impact, not just busyness.

**496. "Tell me about a time you received difficult feedback."** ⭐⭐⭐ · Medium
Pick genuine feedback, show you listened without defensiveness, reflected, and made a concrete change with a positive result. It demonstrates coachability and self-awareness — traits interviewers value highly, especially for senior engineers who must keep growing.

**497. "Describe a project you're most proud of."** ⭐⭐⭐⭐ · Easy
Choose something with real impact and your clear contribution. Cover the problem, your technical approach and decisions, challenges overcome, and quantified results (performance, users, revenue). Convey genuine enthusiasm — proud stories are memorable and reveal what you value.

**498. "How do you handle a teammate who isn't contributing?"** ⭐⭐ · Medium
Show empathy and directness: first understand the cause privately (blockers, unclear expectations, personal issues), offer help/clarity, and escalate constructively only if needed. Emphasize supporting the person and the team's outcome, not punitive reactions.

**499. "Where do you see yourself in five years?"** ⭐⭐ · Easy
Show ambition aligned with a realistic growth path at the company (deeper technical expertise, larger scope, mentoring/leadership) without sounding rigid or like you'll leave. Convey that you want to grow *with* the team and take on increasing impact.

**500. What questions should you ask the interviewer?** ⭐⭐⭐⭐ · Easy
Ask thoughtful, specific questions: team challenges and roadmap, what success looks like in 6–12 months, engineering culture (code review, testing, on-call), growth/mentorship, and why *they* enjoy working there. Good questions show genuine interest and help you evaluate fit. Never say "no questions."

---

*End of Appendix A — 500 questions across 13 sections.*








