# Chapter 20 — Every Pointer Concept (arithmetic, `void*`, `const`, function, member)

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 10/10
>
> **Section:** S4 Pointers | **Week:** 3 | **Prerequisites:** Ch 15 (Memory Model), Ch 16 (Alignment). References (Ch 14) helpful for comparison.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a pointer is
   - 4.2 Declaration, `&`, and `*`
   - 4.3 `nullptr` and null pointers
   - 4.4 Pointer arithmetic
   - 4.5 Pointers and arrays (decay)
   - 4.6 Pointer to pointer
   - 4.7 `void*` — the typeless pointer
   - 4.8 `const` and pointers (the four combinations)
   - 4.9 Function pointers
   - 4.10 Pointers to members (data & functions)
   - 4.11 Pointers vs references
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

- Explain precisely what a pointer stores and how `&` and `*` relate.
- Use `nullptr` and know why it replaced `NULL`/`0`.
- Perform **pointer arithmetic** correctly, understanding that it scales by `sizeof(T)`.
- Explain **array-to-pointer decay** and its consequences.
- Use **pointer-to-pointer** (`T**`) and know real use cases.
- Use `void*` safely and know its limits (no arithmetic, must cast to use).
- Read and write all four **`const`/pointer** combinations, including the right-to-left rule.
- Declare and use **function pointers** and **pointers-to-members** (data and function).
- Contrast **pointers vs references** crisply.

---

## 2. Prerequisites

- **Ch 15 — Memory Model:** addresses, bytes, stack/heap, that a pointer holds an address.
- **Ch 16 — Alignment:** why arithmetic scales by `sizeof` and alignment matters.
- Basic classes (for pointers-to-members) and functions (for function pointers).

---

## 3. Intuition & Real-World Analogy

### The problem this solves

A pointer lets one piece of code refer to, share, and modify data that lives elsewhere — without copying it. It is how C++ programs build linked structures (lists, trees, graphs), pass large objects cheaply, implement polymorphism (a base pointer to a derived object), interface with hardware and OS APIs, and choose behavior at runtime (function pointers/callbacks). Pointers are the low-level substrate beneath references, iterators, and smart pointers.

### Analogy: house addresses

Think of memory as a street of houses, each with an **address**:

- A **pointer** is a slip of paper with a house address written on it. It is *not* the house — just a note telling you where to find it.
- **`&house`** = "write down this house's address" (take the address).
- **`*note`** = "go to the address on this note and look inside" (dereference).
- **`nullptr`** = a blank slip: "no house." Trying to visit it (`*nullptr`) crashes.
- **Pointer arithmetic** = "the next house down the street" — but a *street of mansions* advances by mansion-widths, a street of *sheds* by shed-widths. That "width" is `sizeof(T)`; that's why `p + 1` moves by the element size, not by 1 byte.
- **`void*`** = a slip that says "there's *something* at this address" but not what kind — you must be told the type before you can look inside.
- **Function pointer** = an address of a *set of instructions* (a recipe) rather than data — "call whatever lives here."

### Why this feature exists

C++ inherited pointers from C because they map directly to how hardware works (addresses and indirection). They give unmatched control and efficiency, at the cost of safety — which is why modern C++ layers references, iterators, and smart pointers on top. You must master raw pointers both to use low-level/legacy code and to understand what the safe abstractions do underneath.

---

## 4. Complete Explanation (Theory)

### 4.1 What a pointer is

> **Term — pointer:** a variable whose value is a memory **address** — the location of another object (or function). Its type records what kind of thing lives at that address.

A pointer itself occupies memory (typically 8 bytes on a 64-bit system, regardless of what it points to). `sizeof(int*) == sizeof(double*) == 8` on x86-64.

### 4.2 Declaration, `&`, and `*`

```cpp
int  x = 10;
int* p = &x;    // p holds the ADDRESS of x   (& = address-of)
int  y = *p;    // y = the VALUE at that address = 10   (* = dereference)
*p = 20;        // writes through the pointer: x is now 20
```

- `&` (address-of, unary) yields a pointer to its operand.
- `*` (dereference, unary) accesses the object a pointer points to (as an lvalue — you can read or write it).
- These are inverses: `*(&x)` is `x`; `&(*p)` is `p`.

Note `int* p, q;` declares `p` as `int*` but `q` as `int` — the `*` binds to the declarator, not the type. Prefer one declaration per line.

### 4.3 `nullptr` and null pointers

A **null pointer** points to nothing. Since C++11 the keyword is **`nullptr`** (type `std::nullptr_t`). It replaced `NULL` (a macro, usually `0`) and the literal `0`, which caused overload-resolution bugs:

```cpp
void f(int);
void f(char*);
f(NULL);     // AMBIGUOUS/surprising: NULL is 0 → calls f(int)
f(nullptr);  // unambiguous: calls f(char*)
```

Dereferencing a null pointer is **undefined behavior** (typically a segfault). Always check or guarantee non-null before dereferencing. `delete nullptr` is safe.

### 4.4 Pointer arithmetic

Arithmetic on a pointer is defined **in units of the pointed-to type**, not bytes:

```cpp
int a[5] = {10,20,30,40,50};
int* p = a;        // points to a[0]
p + 1;             // points to a[1] — advances by sizeof(int) (4) bytes
*(p + 2);          // 30  == a[2] == p[2]
++p;               // now points to a[1]
p - a;             // pointer difference: number of ELEMENTS between them (ptrdiff_t)
```

- `p + n` moves `n * sizeof(T)` bytes.
- `p - q` (same array) yields the number of **elements** between them, of type `std::ptrdiff_t`.
- `p[n]` is exactly `*(p + n)` — that's what subscripting *is*.
- Valid range: within an array, plus **one past the end** (you may form but not dereference `a + 5`). Going further is UB.
- Arithmetic on pointers to non-array objects, or across different arrays, is UB.

### 4.5 Pointers and arrays (decay)

An array name **decays** to a pointer to its first element in most expressions:

```cpp
int a[5];
int* p = a;          // a decays to &a[0]
sizeof(a);           // 20 (5*4) — array, NOT decayed here
sizeof(p);           // 8 — a pointer
void f(int arr[]);   // parameter is actually int* (decayed) — sizeof(arr)==8 inside!
```

Consequences: passing an array to a function passes a pointer (size is lost — pass the length separately, or use `std::span`/`std::array`/`std::vector`). `&a` (address of the whole array) has type `int(*)[5]`, distinct from `int*`.

### 4.6 Pointer to pointer

A `T**` holds the address of a `T*`. Uses: modifying a caller's pointer, dynamic 2D arrays, arrays of C-strings (`char* argv[]` is `char**`).

```cpp
int x = 5;
int*  p = &x;
int** pp = &p;    // pp points to p
**pp = 9;         // x = 9   (double dereference)
*pp = nullptr;    // sets p to nullptr through pp
```

### 4.7 `void*` — the typeless pointer

`void*` can hold the address of any object type but has **no** element type, so:

- You **cannot dereference** it directly (`*vp` is ill-formed) — no type to interpret.
- You **cannot do arithmetic** on it (no `sizeof`). (GCC allows `void*` arithmetic as an extension; `-Wpedantic` flags it.)
- You **must cast** it back to a concrete type to use it.

```cpp
int x = 42;
void* vp = &x;                 // any object pointer converts to void*
int*  ip = static_cast<int*>(vp);
std::cout << *ip;              // 42
```

Uses: type-erased APIs, C interfaces (`memcpy`, `malloc` returns `void*`, `qsort` callbacks), allocators. In modern C++, templates/`std::any`/`std::variant` usually replace `void*`.

### 4.8 `const` and pointers (the four combinations)

Read declarations **right to left**, and remember: `const` applies to whatever is on its **left**, unless it is leftmost, then to its right.

```cpp
int x = 1, y = 2;

int*             p1 = &x;   // pointer to int:             change ptr YES, change *ptr YES
const int*       p2 = &x;   // pointer to const int:       change ptr YES, change *ptr NO
int const*       p3 = &x;   // same as p2 (const int == int const)
int* const       p4 = &x;   // const pointer to int:       change ptr NO,  change *ptr YES
const int* const p5 = &x;   // const pointer to const int: change ptr NO,  change *ptr NO

// p2 = &y;    OK (repoint)          *p2 = 9;   ERROR (can't modify pointee)
// p4 = &y;    ERROR (const pointer) *p4 = 9;   OK
```

Summary table:

| Declaration | Can change the pointer? | Can change the pointee? | Name |
|-------------|:-----------------------:|:-----------------------:|------|
| `int* p` | Yes | Yes | pointer to int |
| `const int* p` / `int const* p` | Yes | **No** | pointer to const |
| `int* const p` | **No** | Yes | const pointer |
| `const int* const p` | **No** | **No** | const pointer to const |

Mnemonic: *"`const` left of `*` → the data is const; `const` right of `*` → the pointer is const."*

### 4.9 Function pointers

A **function pointer** stores the address of a function, enabling callbacks and runtime dispatch.

```cpp
int add(int a, int b) { return a + b; }

int (*fp)(int, int) = &add;   // fp points to a function taking (int,int) returning int
int r = fp(2, 3);             // call through it — 5   (also (*fp)(2,3))
```

- Declaration syntax: `ReturnType (*name)(ParamTypes)`. The parentheses around `*name` are required (else it's a function *returning* a pointer).
- `&add` and `add` both yield the function pointer (function names decay like arrays).
- Use `using` to tame the syntax: `using BinOp = int(*)(int,int);`
- Typical use: `qsort` comparator, plugin tables, state machines. In modern C++, prefer `std::function` (can hold any callable, including lambdas with state) or templates — but raw function pointers are the cheapest (no allocation) and are required for C APIs.

### 4.10 Pointers to members (data & functions)

A **pointer to member** refers to a member *of a class* — not to any specific object. You combine it with an object to access the member. Its type includes the class.

```cpp
struct Point { int x; int y; void print() const; };

int Point::* pmx = &Point::x;      // pointer to data member x
Point pt{3, 4};
pt.*pmx;                            // 3   — access via object (.*)
Point* pp = &pt;
pp->*pmx;                          // 3   — access via pointer (->*)

void (Point::* pmf)() const = &Point::print;   // pointer to member function
(pt.*pmf)();                       // call member function on pt
(pp->*pmf)();                      // call via pointer
```

- Syntax: `Type Class::* name` for data members; `Ret (Class::* name)(Params)` for member functions.
- A pointer-to-member is **not** a plain address — for virtual functions it encodes vtable dispatch; its size can exceed a normal pointer.
- Uses: generic algorithms selecting a field/method, serialization frameworks, `std::invoke`, `std::mem_fn`.

### 4.11 Pointers vs references

| Aspect | Pointer `T*` | Reference `T&` |
|--------|--------------|----------------|
| Can be null | Yes (`nullptr`) | No (must bind to an object) |
| Rebindable | Yes (repoint) | No (bound once at init) |
| Must initialize | No (but should) | Yes |
| Arithmetic | Yes | No |
| Syntax to access | `*p`, `p->m` | `r`, `r.m` (like the object) |
| Levels of indirection | Multiple (`T**`) | One |
| Use when | optional/rebindable/owning-adjacent, C APIs | required, fixed alias, cleaner syntax |

Rule of thumb: prefer references when the thing must exist and never changes target; use pointers when it can be null or rebindable, or for arrays/arithmetic/C interop.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Pointer, address-of, dereference

```text
   int x = 10;      int* p = &x;

   memory:
     addr 0x100 ┌──────┐   x  = 10
                │  10  │◄──────────────┐
                └──────┘               │ p holds 0x100
     addr 0x200 ┌──────┐   p  = 0x100  │
                │0x100 │───────────────┘
                └──────┘
   *p  → go to 0x100 → 10        &x → 0x100
```

### 5.2 Pointer arithmetic scales by `sizeof(T)`

```text
   int a[4];   int* p = a;     (int = 4 bytes)

   a: ┌────┬────┬────┬────┐
      │a[0]│a[1]│a[2]│a[3]│
      └────┴────┴────┴────┘
      ▲p    ▲p+1 ▲p+2 ▲p+3
   p+1 advances 4 BYTES (one int), not 1 byte.
   p[2] == *(p+2) == a[2].   Valid to form p+4 (one-past-end), not deref it.
```

### 5.3 Pointer to pointer

```text
   int x=9;  int* p=&x;  int** pp=&p;

   pp ──► p ──► x
   [0x300]  [0x200]  [0x100]
    =0x200   =0x100    =9

   **pp → x (9).   *pp → p.   pp → address of p.
```

### 5.4 The four `const` combinations

```text
        int* p                 const int* p            int* const p          const int* const p
   ┌───────────────┐      ┌───────────────┐      ┌───────────────┐      ┌───────────────┐
   │ repoint  ✔     │      │ repoint  ✔    │       │ repoint  ✘    │       │ repoint  ✘    │
   │ modify*p ✔     │      │ modify*p ✘    │       │ modify*p ✔    │       │ modify*p ✘    │
   └───────────────┘      └───────────────┘      └───────────────┘      └───────────────┘
   const LEFT of *  → pointee is const.   const RIGHT of * → pointer is const.
```

---

## 6. Syntax Reference

```cpp
// basics
int x = 5;
int* p = &x;          // address-of
int  v = *p;          // dereference (read)
*p = 7;               // dereference (write)
int* q = nullptr;     // null pointer (C++11)

// arithmetic / arrays
int a[3] = {1,2,3};
int* pa = a;          // decay
*(pa + 1);            // 2
pa[2];                // 3  == *(pa+2)
std::ptrdiff_t d = (a+3) - a;   // 3

// pointer to pointer
int** pp = &p;
**pp;                 // x

// void*
void* vp = &x;
int* back = static_cast<int*>(vp);

// const combinations
const int*       cptr = &x;   // pointer to const
int* const       pcon = &x;   // const pointer
const int* const cc   = &x;   // const pointer to const

// function pointer
int add(int,int);
int (*fp)(int,int) = &add;    // or = add;
fp(2,3);                       // call
using BinOp = int(*)(int,int); // alias

// pointer to member
struct S { int m; void f(); };
int  S::* pdm = &S::m;
void (S::* pfm)() = &S::f;
S s; (s.*pfm)(); s.*pdm = 1;
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Address-of, dereference, modify through pointer

```cpp
// basics.cpp
#include <iostream>

int main() {
    int x = 10;
    int* p = &x;
    std::cout << "x=" << x << " *p=" << *p << '\n';
    *p = 25;                      // modify x through p
    std::cout << "after *p=25 -> x=" << x << '\n';
    std::cout << "sizeof(int*)=" << sizeof(p) << '\n';   // 8 on 64-bit
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic basics.cpp -o basics && ./basics
```

Expected output:

```text
x=10 *p=10
after *p=25 -> x=25
sizeof(int*)=8
```

### Example 2 — Pointer arithmetic over an array

```cpp
// arithmetic.cpp
#include <iostream>
#include <cstddef>

int main() {
    int a[5] = {10, 20, 30, 40, 50};
    int* p = a;                            // decay to &a[0]
    for (int* it = p; it != a + 5; ++it)   // one-past-end sentinel
        std::cout << *it << ' ';
    std::cout << '\n';
    std::cout << "a[3] via *(p+3) = " << *(p + 3) << '\n';
    std::ptrdiff_t dist = (a + 4) - a;     // element count
    std::cout << "distance = " << dist << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic arithmetic.cpp -o arithmetic && ./arithmetic
```

Expected output:

```text
10 20 30 40 50 
a[3] via *(p+3) = 40
distance = 4
```

### Example 3 — `const` combinations

```cpp
// const_ptr.cpp
#include <iostream>

int main() {
    int x = 1, y = 2;

    const int* ptrToConst = &x;    // can repoint, cannot modify *
    ptrToConst = &y;               // OK
    // *ptrToConst = 9;            // would ERROR
    std::cout << *ptrToConst << '\n';   // 2

    int* const constPtr = &x;      // cannot repoint, can modify *
    *constPtr = 99;                // OK
    // constPtr = &y;              // would ERROR
    std::cout << x << '\n';        // 99

    const int* const both = &y;    // neither
    std::cout << *both << '\n';    // 2
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic const_ptr.cpp -o const_ptr && ./const_ptr
```

Expected output:

```text
2
99
2
```

### Example 4 — Function pointers as callbacks

```cpp
// funcptr.cpp
#include <iostream>

int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

int apply(int (*op)(int, int), int a, int b) { return op(a, b); }

int main() {
    using BinOp = int(*)(int, int);
    BinOp fp = &add;
    std::cout << "add: " << fp(3, 4) << '\n';       // 7
    fp = &mul;                                       // repoint
    std::cout << "mul: " << fp(3, 4) << '\n';        // 12
    std::cout << "apply(add,5,6) = " << apply(add, 5, 6) << '\n';  // 11
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic funcptr.cpp -o funcptr && ./funcptr
```

Expected output:

```text
add: 7
mul: 12
apply(add,5,6) = 11
```

### Example 5 — Pointers to members

```cpp
// memptr.cpp
#include <iostream>

struct Point {
    int x, y;
    void print() const { std::cout << '(' << x << ',' << y << ")\n"; }
};

int main() {
    int Point::* pmx = &Point::x;            // pointer to data member
    void (Point::* pmf)() const = &Point::print;   // pointer to member function

    Point pt{3, 4};
    Point* pp = &pt;

    std::cout << "pt.*pmx = " << pt.*pmx << '\n';    // 3
    pt.*pmx = 30;                                    // modify member via pointer
    std::cout << "after set: " << pt.x << '\n';      // 30

    (pt.*pmf)();     // call member function via object
    (pp->*pmf)();    // via pointer
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic memptr.cpp -o memptr && ./memptr
```

Expected output:

```text
pt.*pmx = 3
after set: 30
(30,4)
(30,4)
```

### Example 6 — `void*` round-trip and pointer-to-pointer

```cpp
// voidpp.cpp
#include <iostream>

void setToNull(int** pp) { *pp = nullptr; }   // modify caller's pointer

int main() {
    int x = 7;
    void* vp = &x;                             // erase type
    int* ip = static_cast<int*>(vp);           // restore type
    std::cout << "*ip = " << *ip << '\n';       // 7

    int* p = &x;
    std::cout << "p is " << (p ? "set" : "null") << '\n';
    setToNull(&p);                             // pass address of pointer
    std::cout << "p is " << (p ? "set" : "null") << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic voidpp.cpp -o voidpp && ./voidpp
```

Expected output:

```text
*ip = 7
p is set
p is null
```

---

## 8. Step-by-Step Walkthrough

Trace the pointer-arithmetic loop from Example 2 (`int a[5] = {10,20,30,40,50};`).

**Setup:** Suppose `a` begins at address `0x1000`. `int` is 4 bytes, so:
- `a[0]`@`0x1000`, `a[1]`@`0x1004`, `a[2]`@`0x1008`, `a[3]`@`0x100C`, `a[4]`@`0x1010`.
- One-past-the-end `a + 5` is address `0x1014` (valid to form, not to dereference).

**`int* p = a;`** — array decays: `p = 0x1000` (address of `a[0]`).

**Loop `for (int* it = p; it != a + 5; ++it)`:**

| Iteration | `it` (address) | `*it` | Note |
|-----------|----------------|-------|------|
| 1 | `0x1000` | 10 | prints 10; `++it` adds `sizeof(int)`=4 → `0x1004` |
| 2 | `0x1004` | 20 | → `0x1008` |
| 3 | `0x1008` | 30 | → `0x100C` |
| 4 | `0x100C` | 40 | → `0x1010` |
| 5 | `0x1010` | 50 | → `0x1014` |
| — | `0x1014` | — | equals `a+5` → loop stops (no deref) |

**`*(p + 3)`:** `p + 3` = `0x1000 + 3*4` = `0x100C` → `*` reads `a[3]` = 40.

**`(a + 4) - a`:** pointer difference = `(0x1010 - 0x1000)/sizeof(int)` = `16/4` = 4 elements (`ptrdiff_t`).

**Key insights interviewers want:**
- `++it` moves by **element size**, not 1 byte — the compiler multiplies by `sizeof(T)`.
- Comparing against the **one-past-end** pointer is the canonical, safe loop bound (this is exactly how iterators work — Ch 22).
- Pointer subtraction yields a **count of elements**, not bytes.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Null pointer | `NULL`/`0` (ambiguous) | **`nullptr`** (type-safe) |
| Owning raw pointers | common | avoid; use `unique_ptr`/`shared_ptr` (Ch 18) |
| Function pointers for callbacks | primary tool | `std::function` / lambdas / templates (raw fp for C APIs) |
| Array + length passing | pointer + size | `std::span` (C++20), `std::array`, `std::vector` |
| Iteration | index/pointer loops | range-for, iterators, ranges |
| Member function calls generically | manual `.*`/`->*` | `std::invoke`, `std::mem_fn` |
| `void*` type erasure | everywhere | `std::any`, `std::variant`, templates |

Modern guidance: raw pointers are for **non-owning observation** and low-level/C interop; ownership goes to smart pointers, and array/length goes to `std::span`.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Raw pointers | Yes | Yes | No (references only) | Yes (`*const`/`*mut`, `unsafe`) | No (names→objects) |
| Pointer arithmetic | Yes | Yes | No | Only in `unsafe` | No |
| Null | `nullptr` | `NULL` | `null` (references) | `Option<T>` (no null) | `None` |
| `void*` | Yes | Yes | `Object` | `*mut c_void` (FFI) | N/A |
| Function pointers | Yes | Yes | method refs / functional ifaces | `fn` pointers + closures | first-class functions |
| Member pointers | Yes | No | reflection | N/A (traits/closures) | bound methods |
| Safety | manual | manual | GC + no arithmetic | borrow checker | GC |

**Big picture:** C++ and C expose raw pointers and arithmetic directly. Java hides pointers behind safe references (no arithmetic, `null` allowed). Rust has raw pointers but restricts arithmetic/deref to `unsafe` and replaces null with `Option`. Python has no pointers — names bind to heap objects. Function pointers/callbacks exist everywhere, spelled differently.

---

## 11. Compiler Behavior & Memory Implications

- **Pointer size** is the platform's address width (8 bytes on 64-bit), independent of pointee type. Function pointers are the same size; **pointers-to-members can be larger** (they may encode vtable/offset info, especially with multiple/virtual inheritance).
- **Arithmetic is compile-time scaled:** `p + n` compiles to `address + n*sizeof(T)`. For `void*` there's no `sizeof`, hence no standard arithmetic.
- **Array decay** happens in most contexts; `sizeof`, `&`, and binding to a reference-to-array preserve the array type.
- **Strict aliasing:** the optimizer assumes pointers of unrelated types don't alias (except `char*`/`std::byte*`). Type-punning via incompatible pointers is UB; use `std::memcpy` or `std::bit_cast` (C++20).
- **`nullptr`** has its own type `std::nullptr_t`, enabling correct overload resolution.
- Dereferencing invalid/null pointers is UB; the hardware often faults (SIGSEGV) but the standard promises nothing.

---

## 12. Performance Considerations

- **Passing a pointer is cheap** (one word) vs copying a large object — the classic reason to pass by pointer/reference.
- **Indirection has a cost:** following a pointer may miss cache; pointer-chasing data structures (linked lists, trees) are slower than contiguous arrays due to cache behavior (Ch 15/16).
- **Function pointers** prevent inlining across the call (the target is a runtime value), so tight loops calling through a function pointer can be slower than templates/inlined lambdas. `std::function` adds further overhead (possible heap allocation, type erasure).
- **`restrict`-like assumptions** (strict aliasing) let the compiler optimize; violating them silently breaks code under `-O2`.
- Prefer indices/`span` over raw pointer pairs for bounds-checkable, cache-friendly iteration; prefer contiguous containers when performance matters.

---

## 13. Common Mistakes

- **Dereferencing null/uninitialized/dangling pointers** → UB/crash (Ch 21). Initialize to `nullptr` or a valid object; check before deref.
- **Using `NULL`/`0` instead of `nullptr`** → overload/ambiguity bugs.
- **`int* p, q;` confusion** — only `p` is a pointer. One declaration per line.
- **Pointer arithmetic beyond array bounds** (including 2-past-end) → UB.
- **Mixing up the `const` position** — `const int*` (pointee const) vs `int* const` (pointer const).
- **Dereferencing `void*`** or doing arithmetic on it → ill-formed / non-portable.
- **Losing array size via decay** then reading past the end — pass length or use `std::span`.
- **Forgetting the parentheses in function-pointer declarations** — `int* f(int)` (returns `int*`) vs `int (*f)(int)` (pointer to function).
- **Treating a pointer-to-member as a raw address** — it isn't; it needs an object and may be larger.
- **Type-punning through incompatible pointers** (strict-aliasing UB) — use `memcpy`/`bit_cast`.
- **Comparing pointers into different arrays** with `<`/`>` → UB (only `==`/`!=` is meaningful across unrelated objects).

---

## 14. Best Practices & Coding Standards

- **Use `nullptr`**, never `NULL`/`0` (Core Guidelines **ES.47**).
- **Raw pointers are non-owning**; express ownership with smart pointers (**R.3**, **F.7**: prefer `T*`/`T&` for parameters you don't own).
- **Initialize pointers** at declaration; never leave them indeterminate.
- **Prefer references** when the target must exist and never rebinds.
- **Prefer `std::span`/`std::array`/`std::vector`** over pointer+length pairs (**ES.42**: keep pointer arithmetic simple; **avoid** it where a container/`span` works).
- **Prefer `std::function`/lambdas/templates** over raw function pointers except for C interop or hot inlined paths.
- **One declaration per line** for pointer variables.
- **Use `const` correctly** to document and enforce non-mutation (pointer-to-const for read-only parameters).
- Run **`-fsanitize=address,undefined`** to catch pointer misuse in testing.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"What is a pointer; difference between `*` and `&`?"* — Address storage; dereference vs address-of.
- *"Explain pointer arithmetic — what does `p+1` do?"* — Scales by `sizeof(T)`; `p[n]==*(p+n)`.
- *"Read this declaration: `const int* const p`."* — Right-to-left; const pointer to const int.
- *"Difference between `const int*` and `int* const`?"* — Pointee-const vs pointer-const.
- *"Pointer vs reference?"* — Nullability, rebindability, arithmetic, must-initialize.
- *"Declare a function pointer / a callback."* — Syntax + use.
- *"What is a pointer-to-member and how do you call through it?"* — `.*`/`->*`.
- *"What's `void*` for and its limitations?"* — Type erasure; no deref/arithmetic without cast.
- *"Array-to-pointer decay — why does `sizeof` differ inside a function?"*

**Real industry usage:**
- **Data structures** (lists/trees/graphs) are built from pointers/links.
- **C interop and OS/hardware APIs** use raw pointers, `void*`, and function-pointer callbacks pervasively.
- **Polymorphism** uses base pointers to derived objects (Ch 08).
- **Serialization/reflection frameworks** use pointers-to-members.
- **Performance-critical code** passes by pointer/reference and prefers contiguous memory.

---

## 16. FAQs

**Q: What's the difference between `*` in a declaration and `*` in an expression?**
A: In a declaration (`int* p`), `*` marks `p` as a pointer type. In an expression (`*p`), `*` dereferences. Same symbol, different roles.

**Q: Why does `p + 1` skip more than one byte?**
A: Pointer arithmetic is in units of the pointed-to type. `p + 1` advances `sizeof(T)` bytes so it lands on the next element.

**Q: `const int*` vs `int* const` — how do I remember?**
A: Read right-to-left. `const` to the **left** of `*` makes the **pointee** const; to the **right** of `*` makes the **pointer** const.

**Q: Why `nullptr` over `NULL`?**
A: `NULL` is `0`/an integer and picks the wrong overload (`f(int)` over `f(T*)`). `nullptr` has type `nullptr_t` and resolves to pointer overloads correctly.

**Q: Can I do arithmetic on `void*`?**
A: Not in standard C++ (no element size). GCC allows it as an extension (`-Wpedantic` warns). Cast to a typed pointer first.

**Q: Is a function pointer the same size as a data pointer?**
A: On common platforms yes, but the standard doesn't guarantee it. **Pointers-to-members** may be larger.

**Q: When should I use a pointer instead of a reference?**
A: When it can be null, must be rebindable, needs arithmetic, or you're talking to a C API. Otherwise prefer a reference.

**Q: What does array decay mean for function parameters?**
A: `void f(int a[])` is really `void f(int* a)`; the size is lost, so `sizeof(a)` inside is the pointer size. Pass the length or use `std::span`.

**Q: How do I call a member function through a pointer-to-member?**
A: `(obj.*pmf)(args)` or `(objptr->*pmf)(args)`. The extra parentheses are required due to precedence.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A pointer stores: A)a value B)a memory address C)a type D)a reference
2. `&x` yields: A)the value of x B)a pointer to x C)a reference D)x+1
3. `*p` when `p` is `int*`: A)the address B)the int at that address C)a copy of p D)UB always
4. `p + 1` for `int* p` advances: A)1 byte B)`sizeof(int)` bytes C)8 bytes always D)nothing
5. `p[n]` is equivalent to: A)`p+n` B)`*(p+n)` C)`&p[n]` D)`*p+n`
6. `sizeof(int*)` on 64-bit is: A)4 B)8 C)equals sizeof(int) D)2
7. `const int* p` means: A)const pointer B)pointer to const int C)both const D)neither
8. `int* const p` means: A)pointer to const B)const pointer to int C)both D)neither
9. The modern null pointer literal is: A)`NULL` B)`0` C)`nullptr` D)`void`
10. `void*` cannot: A)hold an address B)be dereferenced directly C)be cast D)be assigned
11. Array `a` in most expressions decays to: A)`&a` B)`a[0]` C)`&a[0]` D)`sizeof(a)`
12. `int** pp` is: A)an int B)pointer to int C)pointer to pointer to int D)array
13. Function pointer type for `int f(int)`: A)`int* (int)` B)`int (*)(int)` C)`int (int)*` D)`*int(int)`
14. To call member function via pointer-to-member on object `o`: A)`o.pmf()` B)`(o.*pmf)()` C)`o->pmf()` D)`*pmf(o)`
15. Pointer subtraction `q - p` (same array) yields: A)bytes B)element count (`ptrdiff_t`) C)a pointer D)UB
16. One-past-the-end pointer: A)can be dereferenced B)can be formed but not dereferenced C)is UB to form D)equals null
17. `const int* const p` allows: A)repoint only B)modify pointee only C)neither D)both
18. Compared to references, pointers can be: A)never null B)null and rebindable C)only const D)only local
19. Pointers-to-members are: A)always 8 bytes B)plain addresses C)possibly larger than normal pointers D)references
20. Dereferencing `nullptr` is: A)0 B)safe C)undefined behavior D)a compile error

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
int main(){ int x=5; int* p=&x; *p=8; std::cout<<x; }
```
2.
```cpp
#include <iostream>
int main(){ int a[3]={1,2,3}; int* p=a; std::cout<<*(p+2)<<p[1]; }
```
3.
```cpp
#include <iostream>
int main(){ int a[4]={0}; std::cout<<(a+3)-a; }
```
4.
```cpp
#include <iostream>
int main(){ int x=9; int* p=&x; int** pp=&p; std::cout<<**pp; }
```
5.
```cpp
#include <iostream>
int main(){ int a[5]; std::cout<<sizeof(a)<<' '<<sizeof(&a[0]); }
```
6.
```cpp
#include <iostream>
void g(int arr[]){ std::cout<<sizeof(arr); }
int main(){ int a[10]; g(a); }
```
7.
```cpp
#include <iostream>
int f(int x){return x*x;}
int main(){ int(*fp)(int)=f; std::cout<<fp(5); }
```
8.
```cpp
#include <iostream>
struct S{int m;};
int main(){ int S::*p=&S::m; S s{7}; std::cout<<s.*p; }
```
9.
```cpp
#include <iostream>
int main(){ int x=1,y=2; const int* p=&x; p=&y; std::cout<<*p; }
```
10.
```cpp
#include <iostream>
int main(){ int a[3]={10,20,30}; int* p=a; ++p; std::cout<<*p<<*(p-1); }
```

### 17.3 Debugging (10)

1. `int* p; *p = 5;` crashes. Bug + fix.
2. `int* p, q; p=&x; q=&y;` — `q=&y` fails to compile. Why?
3. `const int* p=&x; *p=9;` fails. Why + which fix depending on intent?
4. `void* v=&x; std::cout<<*v;` fails. Fix.
5. `f(NULL)` calls the wrong overload among `f(int)`/`f(char*)`. Fix.
6. `int (*fp)(int) = &add;` where `add` is `int add(int,int)` fails. Why?
7. `int a[5]; int* p=a; std::cout<<*(p+5);` — what's wrong?
8. `(o.*pmf)` without trailing `()` doesn't call the function. Fix.
9. A function receives `int arr[]` and uses `sizeof(arr)/sizeof(int)` to get length — wrong value. Fix.
10. Two pointers into different arrays compared with `<`; behavior is UB. Better approach?

### 17.4 Coding (10)

1. Write `void swap(int* a, int* b)` and demonstrate it swaps two ints.
2. Write `int sum(const int* arr, std::size_t n)` using pointer arithmetic; call with an array.
3. Reverse an array in place using two pointers (start/end).
4. Write a function that takes `int** p` and allocates an int, returning it through the pointer.
5. Declare all four `const`/pointer combinations and show which assignments compile.
6. Implement a callback-based `forEach(int* a, size_t n, void(*fn)(int&))` that doubles each element.
7. Use a pointer-to-data-member to print a chosen field across a vector of structs.
8. Use a pointer-to-member-function to invoke one of several methods chosen at runtime.
9. Demonstrate array decay: print `sizeof` of an array in `main` vs inside a function taking it.
10. Round-trip a value through `void*` and back with `static_cast`; verify equality.

### 17.5 Advanced Coding (5)

1. Implement a tiny type-erased `AnyPtr` using `void*` + a stored type tag; safely retrieve with a checked cast.
2. Build a dispatch table: `std::array<int(*)(int,int), 4>` of arithmetic ops selected by an index; evaluate expressions.
3. Implement `std::mem_fn`-like behavior: a helper that binds a pointer-to-member-function and calls it on any object.
4. Write a generic `min_by` that takes a pointer-to-data-member to compare struct instances by that field.
5. Demonstrate strict-aliasing-safe type punning: reinterpret an `int`'s bytes as `float` using `std::bit_cast` (C++20) and via `memcpy`; compare.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain pointer arithmetic and why `p+1` isn't `+1 byte`." *Expected: scaled by `sizeof`.*
2. **(Systems/embedded-style)** "Read and explain `const char* const argv[]`-style declarations." *Expected: right-to-left parsing.*
3. **(C-interop-style)** "Register a C callback with a function pointer; why not a lambda-with-capture?" *Expected: capturing lambdas aren't function pointers; use stateless lambda or `+lambda` or a context `void*`.*
4. **(Data-structures-style)** "Why are linked lists slower than vectors despite same big-O?" *Expected: pointer chasing / cache misses.*
5. **(Correctness-style)** "Difference between pointer and reference, and when to use each?" *Expected: nullability/rebind/arithmetic/must-init.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑C, 10‑B, 11‑C, 12‑C, 13‑B, 14‑B, 15‑B, 16‑B, 17‑C, 18‑B, 19‑C, 20‑C.

**Output Prediction:**
1. `8`. 2. `32` — `*(p+2)`=3, `p[1]`=2 → prints `3` then `2`. 3. `3`. 4. `9`. 5. `20 8` — `sizeof(a)`=5*4=20; `sizeof(&a[0])`=8. 6. `8` — parameter decayed to `int*`. 7. `25`. 8. `7`. 9. `2`. 10. `2010` — `*p`=20 after `++p`; `*(p-1)`=10.

**Debugging:**
1. `p` is uninitialized (wild); deref is UB. Fix: point it at a valid int (`int x; int* p=&x;`).
2. `q` is declared `int` (only `p` is `int*`). Fix: `int *p, *q;` or separate lines.
3. `p` is pointer-to-const; can't modify pointee. Fix: use `int* p` if you must modify, or don't modify.
4. Can't deref `void*`. Fix: `*static_cast<int*>(v)`.
5. Use `nullptr` instead of `NULL`.
6. `add` takes two ints; `fp` type must be `int(*)(int,int)`. Match the signature.
7. `*(p+5)` dereferences one-past-... actually 2 past valid (a+5 is one-past-end, dereferencing it is UB). Don't dereference beyond `a[4]`.
8. Add `()`: `(o.*pmf)();`.
9. Array decayed to pointer; `sizeof(arr)` is pointer size. Pass length explicitly or use `std::span`.
10. Relational comparison across arrays is UB; use indices within one array, or compare `==`/`!=`, or restructure.

**Coding & Advanced (sketches):**
1. `void swap(int*a,int*b){int t=*a;*a=*b;*b=t;}`.
2. `int s=0; for(size_t i=0;i<n;++i) s+=*(arr+i);`.
3. `while(lo<hi){std::swap(*lo,*hi);++lo;--hi;}`.
4. `void make(int**p){*p=new int(42);}` (caller deletes).
5. Show `const int*` repoint OK/modify no; `int* const` opposite; etc.
6. `for(size_t i=0;i<n;++i) fn(a[i]);` with `fn` doubling via `int&`.
7. `for(auto& s:vec) std::cout<<s.*pdm;`.
8. `(&s->*pmf)()`-style selection from a table of member pointers.
9. `sizeof(a)` in main = N*sizeof(elem); inside f = 8.
10. `void* v=&x; int back=*static_cast<int*>(v); assert(back==x);`.
- Advanced 1: store `void*` + `std::type_index`; `get<T>()` checks tag before casting.
- Advanced 2: `ops[i](a,b)` dispatches.
- Advanced 3: `template<class C,class R> auto call(R(C::*m)(),C&o){return (o.*m)();}`.
- Advanced 4: compare `a.*pm < b.*pm`.
- Advanced 5: `float f=std::bit_cast<float>(i);` equals `memcpy` result.

---

## 18. Memory Tricks

- **"`&` gets the address; `*` follows it."** (Address ↔ dereference are inverses.)
- **"`p + 1` = next *element*, not next *byte*."** (Scaled by `sizeof(T)`.)
- **"Read pointer declarations RIGHT to LEFT."**
- **"const LEFT of `*` → data const; const RIGHT of `*` → pointer const."**
- **"`p[n]` is just `*(p+n)`."**
- **"`void*` = mystery box: cast before you open."**
- **"Function pointer needs `(*name)`; forget the parens and you get a function returning a pointer."**
- **"`.*` and `->*` call through pointer-to-member — mind the extra parentheses."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A pointer holds the **address** of another object (or function); `&` takes an address and `*` follows it. Use **`nullptr`** for "points to nothing" (never `NULL`/`0`). **Pointer arithmetic** works in units of the pointed-to type — `p + n` advances `n * sizeof(T)` bytes, `p[n]` is `*(p+n)`, and `q - p` is a count of elements — with validity limited to within an array plus one-past-the-end. Arrays **decay** to pointers in most contexts, losing their size (pass a length or use `std::span`). **`T**`** points to a pointer, enabling caller-pointer modification and dynamic 2D structures. **`void*`** erases type: it can hold any object address but cannot be dereferenced or arithmetic'd without casting back. The four **`const`/pointer** combinations (read right-to-left) control whether the pointer and/or the pointee are mutable. **Function pointers** enable callbacks/runtime dispatch (`Ret (*)(Params)`), and **pointers-to-members** refer to a class member, combined with an object via `.*`/`->*`. Pointers differ from references by being nullable, rebindable, and arithmetic-capable. In modern C++, raw pointers are for non-owning observation and interop; ownership goes to smart pointers and array/length to `std::span`.

**Pointer-based recap:**
- → **Pointer** = holds an address; `sizeof(T*)`=8 on 64-bit regardless of `T`.
- → **`&`** = address-of; **`*`** = dereference; they're inverses.
- → **`nullptr`** (C++11) over `NULL`/`0`; deref of null = UB.
- → **Arithmetic** scales by `sizeof(T)`; `p[n]==*(p+n)`; `q-p`=element count; valid within array + one-past-end.
- → **Array decay**: `a` → `&a[0]`; size lost in functions (use length/`std::span`).
- → **`T**`** = pointer to pointer; modify caller's pointer, 2D arrays, `char** argv`.
- → **`void*`** = typeless; no deref/arithmetic; `static_cast` back to use.
- → **const combos**: `const int*`=pointee const; `int* const`=pointer const; read right-to-left.
- → **Function pointer**: `Ret (*fp)(Args)`; callbacks/dispatch; prefer `std::function`/lambdas except C interop.
- → **Pointer-to-member**: `T C::*` / `Ret (C::*)(...)`; access with `.*` / `->*`; not a plain address.
- → **Pointer vs reference**: nullable, rebindable, arithmetic vs must-bind, fixed, cleaner syntax.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────────── POINTERS CHEAT SHEET ─────────────────────────────┐
│ int x; int* p=&x;   *p reads/writes x.   &x = address.   sizeof(T*)=8 (64-bit).│
│ nullptr = null (C++11). deref null/wild/dangling = UB.                         │
│                                                                               │
│ ARITHMETIC (scaled by sizeof(T)):                                             │
│   p+n → n elements forward   p[n]==*(p+n)   q-p = element count (ptrdiff_t)     │
│   valid: within array + ONE past end (don't deref the one-past).              │
│                                                                               │
│ ARRAY DECAY: a → &a[0] in most contexts; size LOST in functions.              │
│   sizeof(array)=full; inside f(int arr[]) sizeof(arr)=8. Use span/length.     │
│                                                                               │
│ T** : pointer to pointer (modify caller's ptr; 2D; char** argv).               │
│ void*: any object addr; NO deref/arithmetic; static_cast<T*> to use.          │
│                                                                               │
│ CONST (read RIGHT→LEFT):                                                       │
│   const int* p / int const* p → POINTEE const (repoint ok)                     │
│   int* const p                → POINTER  const (modify *p ok)                  │
│   const int* const p          → both const                                    │
│   "const LEFT of * = data const; RIGHT of * = pointer const"                  │
│                                                                               │
│ FUNCTION PTR: int (*fp)(int,int)=&f;  fp(2,3);  using BinOp=int(*)(int,int);   │
│ MEMBER PTR: int C::*pd=&C::m;  o.*pd;  o->*pd;                                  │
│   void(C::*pf)()=&C::g;  (o.*pf)();  (op->*pf)();  (parens required)           │
│                                                                               │
│ PTR vs REF: ptr=nullable/rebindable/arithmetic; ref=must-bind/fixed/clean.    │
│ MODERN: raw ptr = NON-owning observer; ownership→smart ptr; array→std::span.  │
└───────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *`&`* = address-of; *`*`* = dereference.
- *`p+1`* advances `sizeof(T)` bytes (next element).
- *`const int*`* = pointee const; *`int* const`* = pointer const.
- *`void*`* = typeless; cast before use; no arithmetic.
- *Function pointer* = `Ret (*)(Args)`; *member pointer* uses `.*`/`->*`.
- *Pointer vs reference* = nullable/rebindable/arithmetic vs must-bind/fixed.

---

*End of Chapter 20. Next: [Chapter 21 — Memory Bugs: Leaks, Double-Delete, Dangling, Use-After-Free](ch21-memory-bugs.md).*
