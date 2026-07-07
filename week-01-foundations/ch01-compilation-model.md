# Chapter 01 — The Compilation & Linking Model

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 10–20 min | **Importance:** 8/10
>
> **Section:** S1 Programming Fundamentals | **Week:** 1 | **Prerequisites:** Ability to read basic C++ (`int main`, `#include`, functions). Nothing else.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The Big Picture
   - 4.2 Stage 1 — Preprocessing
   - 4.3 Stage 2 — Compilation (to assembly)
   - 4.4 Stage 3 — Assembly (to object code)
   - 4.5 Stage 4 — Linking
   - 4.6 Translation Units & the ODR
   - 4.7 Declaration vs Definition
   - 4.8 Header Files & Include Guards
   - 4.9 Static vs Dynamic Libraries
   - 4.10 Loading & Execution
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

- Describe **exactly** what happens between typing `g++ hello.cpp` and getting a running program.
- Name and explain the **four stages**: preprocessing, compilation, assembly, linking.
- Explain what a **translation unit** is and why it matters.
- Distinguish a **declaration** from a **definition**, and state the **One Definition Rule (ODR)**.
- Explain why **header files** exist, and how **include guards** / `#pragma once` prevent duplicate definitions.
- Explain the difference between a **compiler error** and a **linker error**, and diagnose each from the message.
- Explain **static** vs **dynamic (shared) libraries** and their trade-offs.
- Produce the intermediate output of each stage yourself (`-E`, `-S`, `-c`) and read it.

---

## 2. Prerequisites

- You can write and read a trivial C++ program (a `main`, an `#include <iostream>`, a function call).
- You have a compiler installed. Check with:

```bash
g++ --version      # GCC
clang++ --version  # Clang / LLVM
```

- **No prior knowledge of build systems, memory, or assembly is assumed.** Every term is defined here the first time it is used.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Your computer's CPU does **not** understand C++. It understands only **machine code** — raw binary numbers that mean "add these two registers," "jump here," "load this byte." C++ is for humans. Something must translate human-readable C++ into machine code the CPU can execute. That translation pipeline is what this chapter is about.

### Analogy: publishing a book from many authors

Imagine a publishing house producing one printed book, where each chapter is written by a different author:

| Publishing step | C++ equivalent |
|-----------------|----------------|
| Each author writes their chapter, expanding shorthand notes into full text | **Preprocessing** — expand `#include` and macros |
| An editor rewrites each chapter into the house's formal style | **Compilation** — C++ → assembly |
| A typesetter turns each edited chapter into print-ready plates | **Assembly** — assembly → object code (machine code) |
| The bindery gathers all chapters, resolves cross-references ("see Chapter 7"), and binds one book | **Linking** — combine object files, resolve symbols → one executable |
| A reader opens the book and starts reading page 1 | **Loading & execution** — OS loads the program, runs `main` |

Two key insights fall out of this analogy immediately:

1. **Each chapter (source file) is processed independently** up to the object-code stage. The typesetter for Chapter 3 doesn't need to see Chapter 7. This is why C++ can compile files separately and in parallel.
2. **Cross-references are only resolved at binding time (linking).** If Chapter 3 says "see the recipe in Chapter 7" but no chapter actually contains that recipe, the *binder* discovers the problem — not the individual author. That is exactly why "function not found" is a **linker** error, not a compiler error.

Hold onto insight #2 — it explains 90% of confusing build errors.

---

## 4. Complete Explanation (Theory)

### 4.1 The Big Picture

When you run a single command like:

```bash
g++ hello.cpp -o hello
```

it *looks* like one step, but `g++` is a **driver** that quietly runs four tools in sequence:

```text
                    THE C++ BUILD PIPELINE

  hello.cpp
     │
     ▼
┌───────────────┐   Preprocessor (cpp)
│ 1. PREPROCESS │   • expands #include, #define, #if
└───────────────┘   • strips comments
     │  output: a single big .i / .ii file ("translation unit")
     ▼
┌───────────────┐   Compiler (cc1plus)
│ 2. COMPILE    │   • C++  →  assembly language
└───────────────┘   • type checking, optimization
     │  output: hello.s   (human-readable assembly text)
     ▼
┌───────────────┐   Assembler (as)
│ 3. ASSEMBLE   │   • assembly  →  machine code
└───────────────┘   • produces relocatable object code
     │  output: hello.o   (binary object file)
     ▼
┌───────────────┐   Linker (ld)
│ 4. LINK       │   • combine all .o files + libraries
└───────────────┘   • resolve symbols, assign addresses
     │  output: hello    (executable)
     ▼
   ./hello   ──► OS loader ──► program runs, main() executes
```

You can stop the pipeline at any stage to inspect the output:

| Flag | Stops after | Output file |
|------|-------------|-------------|
| `-E` | Preprocessing | text sent to stdout (or `.i`) |
| `-S` | Compilation | `.s` (assembly) |
| `-c` | Assembly | `.o` (object file) |
| *(none)* | Linking | executable |

We now walk through each stage in detail.

---

### 4.2 Stage 1 — Preprocessing

The **preprocessor** is a simple text-substitution engine. It does **not** understand C++ syntax, types, or functions. It only manipulates text based on lines starting with `#` (called **directives**).

What it does, in order:

1. **Removes comments** (`// ...` and `/* ... */`) — replaced by a single space.
2. **Handles `#include`** — literally pastes the *entire contents* of the included file in place of the `#include` line. If that file has its own `#include`s, those are pasted too, recursively.
3. **Expands macros** (`#define`) — textual find-and-replace.
4. **Evaluates conditional compilation** (`#if`, `#ifdef`, `#ifndef`, `#else`, `#endif`) — keeps or discards blocks of text.
5. **Handles other directives** like `#pragma`, `#line`, `#error`.

The result is a single, self-contained blob of C++ text with **no `#` directives left**. This blob is called a **translation unit** (see 4.6).

**Key mental model:** After preprocessing, `#include <iostream>` is *gone* — replaced by ~30,000 lines of the actual `iostream` header (and everything *it* includes). This is why C++ compiles slowly compared to languages with real modules.

```text
   hello.cpp                         preprocessed output (.i)
  ┌──────────────────────┐          ┌───────────────────────────┐
  │ #include <iostream>  │          │ ...30,000 lines of         │
  │ #define PI 3.14      │  ─────►  │    iostream pasted here... │
  │ // a comment         │          │ (comment removed)          │
  │ int main() {         │          │ int main() {               │
  │   double c = PI * 2; │          │   double c = 3.14 * 2;     │
  │ }                    │          │ }                          │
  └──────────────────────┘          └───────────────────────────┘
```

Try it yourself:

```bash
g++ -E hello.cpp -o hello.i   # see the fully expanded text
```

---

### 4.3 Stage 2 — Compilation (to assembly)

The **compiler proper** takes one translation unit and does the heavy intellectual work:

- **Lexical analysis (tokenizing):** breaks text into tokens (`int`, `main`, `(`, `)`, ...).
- **Parsing:** builds an Abstract Syntax Tree (AST) representing program structure.
- **Semantic analysis:** type checking, name lookup, overload resolution, template instantiation. *This is where most of your "compiler errors" come from* (type mismatches, undeclared names, etc.).
- **Optimization:** rewrites the code to be faster/smaller (inlining, constant folding, dead-code elimination), governed by `-O0/-O1/-O2/-O3/-Os`.
- **Code generation:** emits **assembly language** — a human-readable, CPU-specific text form of machine instructions.

Output: a `.s` file. Crucially, the compiler works on **one translation unit at a time** and knows nothing about other files. If your `.cpp` *calls* a function defined in another `.cpp`, the compiler is happy as long as it has seen a **declaration** of that function — it just emits a "call to symbol `foo`" placeholder and moves on.

```bash
g++ -S hello.cpp -o hello.s   # produce assembly text
```

---

### 4.4 Stage 3 — Assembly (to object code)

The **assembler** translates the human-readable assembly (`.s`) into **machine code** — the actual binary instruction encodings for your CPU — packaged into an **object file** (`.o` on Linux/macOS, `.obj` on Windows).

An object file is **not runnable yet**. It contains:

- **Machine code** for the functions defined in this translation unit (the `.text` section).
- **Initialized global/static data** (`.data`) and **zero-initialized data** (`.bss`).
- **Read-only data** like string literals (`.rodata`).
- A **symbol table**: a list of names this file *defines* (e.g., `main`, `add`) and names it *needs but does not define* (e.g., `printf`, `some_other_function`). Undefined ones are marked "undefined / external."
- **Relocation information**: notes saying "the final address here isn't known yet; fix it up during linking."

```bash
g++ -c hello.cpp -o hello.o   # produce object file
nm hello.o                    # inspect the symbol table
```

In `nm` output: `T`/`t` = a symbol **defined** in this file (text), `U` = a symbol that is **undefined** here (must come from elsewhere).

---

### 4.5 Stage 4 — Linking

The **linker** takes all the object files and libraries and produces one runnable program (or a library). Its two big jobs:

1. **Symbol resolution.** For every "undefined" symbol in every object file, find exactly one object/library that **defines** it, and wire them together. This is the "resolve cross-references" step from our book analogy.
   - If a needed symbol is **not found anywhere** → **undefined reference** linker error.
   - If a symbol is **defined more than once** → **multiple definition** / ODR-violation linker error.
2. **Relocation.** Lay out all the code and data at final addresses in the executable, and patch every placeholder address to the real location.

```text
        SYMBOL RESOLUTION AT LINK TIME

  main.o                          math.o
  ┌───────────────────┐          ┌───────────────────┐
  │ defines: main      │         │ defines: add       │
  │ needs:   add  ──────────────►│ (found here!)      │
  │ needs:   printf ─┐ │         └───────────────────┘
  └──────────────────┼┘
                     │            libc (C standard library)
                     └───────────►┌───────────────────┐
                                  │ defines: printf    │
                                  └───────────────────┘
                 │
                 ▼
           ┌───────────┐
           │ executable │  all symbols resolved, addresses fixed
           └───────────┘
```

**This is the single most important takeaway of the chapter:**

> **Compiler errors** = something wrong *within one translation unit* (syntax, types, undeclared names).
> **Linker errors** = something wrong *between* translation units (a definition is missing, or duplicated).

---

### 4.6 Translation Units & the ODR

A **translation unit (TU)** is one source file *after preprocessing* — i.e., the `.cpp` plus everything it `#include`d, with macros expanded and conditionals resolved. **The compiler's unit of work is one TU.** One `.cpp` → one TU → one `.o`.

Because each TU is compiled independently, the language needs rules about how names defined in different TUs relate. The central rule is the **One Definition Rule (ODR)**:

- A given entity (function, variable, class, template) may be **declared** many times, but must be **defined exactly once** across the whole program.
- Exception: **inline** functions/variables, templates, and class definitions may appear (identically) in multiple TUs — that's why they can live in headers.

Violating the ODR (e.g., defining a non-inline function in a header that two `.cpp` files include) causes a **multiple definition** linker error, or — if the definitions differ — **undefined behavior**.

---

### 4.7 Declaration vs Definition

This distinction is the backbone of understanding headers and linker errors.

- A **declaration** introduces a name and its type, promising "this exists somewhere." It does **not** allocate storage or provide a body.
- A **definition** actually provides the entity: the function *body*, the variable *storage*, the class *members*.

```cpp
// Declarations (no body / no storage):
int add(int, int);          // function declaration
extern int counter;         // variable declaration (extern = "defined elsewhere")
class Widget;               // forward declaration of a type

// Definitions (the real thing):
int add(int a, int b) { return a + b; }   // function definition
int counter = 0;                          // variable definition
class Widget { int x; };                  // class definition
```

Rule of thumb:
- **Declarations go in headers** (`.h`/`.hpp`) so many TUs can see them.
- **Definitions go in one source file** (`.cpp`) so the ODR is satisfied.
- Exceptions that may be defined in headers: `inline` functions/variables, `constexpr` (implicitly inline) things, templates, and class definitions.

---

### 4.8 Header Files & Include Guards

A **header file** exists to **share declarations** across translation units without copy-pasting. You write the declaration once in a `.h`, and every `.cpp` that needs it does `#include "that.h"`.

But `#include` is literal text pasting. If a header gets included **twice** into the same TU (e.g., directly and again transitively through another header), its contents appear twice — and if it defines a class or struct, you get a "redefinition" **compiler** error.

**Include guards** prevent this:

```cpp
// widget.h
#ifndef WIDGET_H          // if this macro is NOT defined...
#define WIDGET_H          // ...define it, and include the body once

class Widget {
    int x;
public:
    void set(int v);
};

#endif // WIDGET_H
```

The first time the preprocessor sees this header, `WIDGET_H` isn't defined, so it defines it and keeps the body. The second time, `WIDGET_H` **is** defined, so the `#ifndef` block is skipped entirely. Net effect: the body appears once per TU.

The modern shorthand, supported by all mainstream compilers:

```cpp
#pragma once
class Widget { int x; };
```

| | Include guards | `#pragma once` |
|---|----------------|----------------|
| Standard C++? | Yes (fully portable) | No (but universally supported) |
| Verbosity | 3 lines, need a unique macro | 1 line |
| Risk | Macro name collision if not unique | Can misfire with odd filesystems (symlinks) — rare |
| Recommendation | Fine | **Preferred** in modern code |

> **Note:** include guards prevent double inclusion *within a single TU*. They do **not** make it safe to put non-inline *definitions* in a header — that would still break the ODR across *different* TUs. Guards solve intra-TU duplication; the ODR is about inter-TU duplication.

---

### 4.9 Static vs Dynamic Libraries

A **library** is a bundle of precompiled object code you can reuse. Two flavors:

| | Static library | Dynamic / shared library |
|---|----------------|--------------------------|
| Extension | `.a` (Linux/mac), `.lib` (Windows) | `.so` (Linux), `.dylib` (mac), `.dll` (Windows) |
| When combined | At **link time** — copied *into* your executable | At **run time** — loaded by the OS when the program starts |
| Executable size | Larger (code baked in) | Smaller (code stays in the shared file) |
| Memory (many programs) | Each process has its own copy | One copy shared across processes (saves RAM) |
| Updating the library | Must **relink** the program | Replace the `.so`; programs pick it up on next run |
| Deployment | Self-contained, fewer surprises | Must ship/find the right `.so` version ("DLL hell") |
| Startup cost | None extra | Small: dynamic loader resolves symbols at launch |

```text
  STATIC LINKING                       DYNAMIC LINKING

  app.o  +  libmath.a                  app.o  +  libmath.so (referenced)
      │                                    │
      ▼ (code copied in)                   ▼ (only a reference stored)
  ┌───────────────┐                    ┌───────────────┐   at runtime   ┌────────────┐
  │  executable    │                   │  executable    │ ─────────────► │ libmath.so │
  │  [app + math]  │                   │  [app only]    │   OS loads     │  (shared)  │
  └───────────────┘                    └───────────────┘                └────────────┘
```

Interview soundbite: *"Static = bigger binary, no runtime dependency, must relink to update. Dynamic = smaller binary, shared in memory, update without recompiling, but you must ship the right shared object."*

---

### 4.10 Loading & Execution

The build produces an executable, but running it is one more step handled by the **operating system**:

1. You run `./hello`. The OS **loader** reads the executable file format (ELF on Linux, Mach-O on macOS, PE on Windows).
2. It maps the code (`.text`), data (`.data`/`.bss`), etc. into the process's **virtual address space**.
3. It resolves any **dynamic library** dependencies (loads the needed `.so`s, binds their symbols — sometimes lazily on first use).
4. C++ runtime startup code runs: it initializes global/static objects (calls their constructors) and sets up the standard streams.
5. Control jumps to `main()`. Your program is now running.
6. When `main` returns (or `exit` is called), static/global **destructors** run, buffers flush, and the OS reclaims resources.

> The full memory layout (text/data/bss/heap/stack) is covered in **Chapter 15**. For now, just know that "linking makes a file" and "loading runs that file" are two different moments.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Multi-file build — the full journey

```text
  main.cpp            math.cpp             math.h  (declarations only)
     │                   │                    ▲
     │  #include "math.h"│  #include "math.h" │
     └─────────┬─────────┴──────────┬─────────┘
               ▼                    ▼
        PREPROCESS            PREPROCESS
               ▼                    ▼
        main TU               math TU
               ▼                    ▼
        COMPILE               COMPILE
               ▼                    ▼
        main.s                math.s
               ▼                    ▼
        ASSEMBLE              ASSEMBLE
               ▼                    ▼
        main.o                math.o
        (needs: add)          (defines: add)
               └────────┬───────────┘
                        ▼
                   L I N K E R   ◄── + C++ standard library, libc, etc.
                        │  matches "needs add" to "defines add"
                        ▼
                   ./program   (single executable)
```

### 5.2 Where each kind of error appears

```text
  ┌──────────────┬───────────────────────────────────────────────┐
  │ STAGE        │ TYPICAL ERROR                                   │
  ├──────────────┼───────────────────────────────────────────────┤
  │ Preprocess   │ "No such file or directory" (bad #include path) │
  │ Compile      │ "expected ';'", "'x' was not declared",         │
  │              │ "no matching function", type mismatches         │
  │ Assemble     │ (rare; usually internal compiler issues)        │
  │ Link         │ "undefined reference to `foo`"                  │
  │              │ "multiple definition of `bar`"                  │
  │ Run (loader) │ "error while loading shared libraries: X.so"    │
  └──────────────┴───────────────────────────────────────────────┘
```

### 5.3 Decision flow: "Is my error a compiler or linker error?"

```text
        Build failed
             │
             ▼
   Does the message mention a line number
   in your source and a syntax/type issue?
             │
      ┌──────┴───────┐
     YES             NO
      │               │
      ▼               ▼
  COMPILER      Does it say "undefined reference"
  ERROR         or "multiple definition"?
  (fix syntax/         │
   types/          ┌───┴────┐
   declarations)  YES       NO
                   │         │
                   ▼         ▼
               LINKER    Does it appear only when you RUN
               ERROR     the program ("cannot open .so")?
               (fix         │
                missing  ┌──┴───┐
                defs/   YES     NO
                dup)     │       │
                         ▼       ▼
                     LOADER   Re-read message;
                     ERROR    likely build-system/path issue
                     (ship/   
                      set the 
                      library)
```

---

## 6. Syntax Reference

### 6.1 Driver commands (GCC/Clang; flags are identical)

```bash
# One-shot: compile + link
g++ -std=c++20 -Wall -Wextra -Wpedantic hello.cpp -o hello

# Stop after each stage
g++ -E hello.cpp -o hello.i     # 1. preprocess only
g++ -S hello.cpp -o hello.s     # 2. compile to assembly
g++ -c hello.cpp -o hello.o     # 3. assemble to object file

# Multi-file build: compile each TU, then link
g++ -c main.cpp -o main.o
g++ -c math.cpp -o math.o
g++ main.o math.o -o program    # link step

# Useful flags
-I<dir>        # add a header search directory
-L<dir>        # add a library search directory
-l<name>       # link library "lib<name>.a" or "lib<name>.so"  (e.g. -lm, -lpthread)
-O2            # optimization level
-g             # include debug symbols
-D NAME=VAL    # define a preprocessor macro from the command line
```

### 6.2 Declaration vs definition patterns

```cpp
// --- header: math.h ---
#pragma once
int add(int a, int b);          // DECLARATION (promise)
extern int callCount;           // DECLARATION of a global
inline int square(int x) {      // inline DEFINITION allowed in header
    return x * x;
}

// --- source: math.cpp ---
#include "math.h"
int callCount = 0;              // DEFINITION (storage) — exactly once
int add(int a, int b) {         // DEFINITION (body) — exactly once
    ++callCount;
    return a + b;
}
```

### 6.3 Inspection tools

```bash
nm hello.o            # list symbols (T=defined text, U=undefined, D=data)
nm -C hello.o         # same, but demangle C++ names
objdump -d hello.o    # disassemble machine code back to assembly
ldd ./hello           # (Linux) list dynamic libraries the exe needs
c++filt _Z3addii      # demangle a single mangled C++ symbol -> add(int, int)
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — The classic single file

```cpp
// hello.cpp
#include <iostream>

int main() {
    std::cout << "Hello, build pipeline!\n";
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra hello.cpp -o hello
./hello
```

Expected output:

```text
Hello, build pipeline!
```

### Example 2 — Two translation units linked together

```cpp
// math.h
#pragma once
int add(int a, int b);   // declaration shared with any TU that includes this
```

```cpp
// math.cpp
#include "math.h"
int add(int a, int b) {  // the single definition
    return a + b;
}
```

```cpp
// main.cpp
#include <iostream>
#include "math.h"        // we only need the DECLARATION to compile main.cpp

int main() {
    std::cout << "2 + 3 = " << add(2, 3) << '\n';
    return 0;
}
```

Build and run (note: two compile steps, one link step):

```bash
g++ -std=c++20 -c main.cpp -o main.o
g++ -std=c++20 -c math.cpp -o math.o
g++ main.o math.o -o program
./program
```

Expected output:

```text
2 + 3 = 5
```

**What to notice:** `main.cpp` compiles fine *without ever seeing the body of `add`* — it only needs the declaration from `math.h`. The two functions are wired together at the final **link** step.

### Example 3 — Reproduce an "undefined reference" (linker) error on purpose

Take Example 2 but **forget to link `math.o`**:

```bash
g++ -std=c++20 main.cpp -o program   # compiles main.cpp, tries to link, but add() is nowhere
```

Expected error (wording varies by compiler):

```text
/usr/bin/ld: main.o: in function `main':
main.cpp:(.text+0x1e): undefined reference to `add(int, int)'
collect2: error: ld returned 1 exit status
```

**Diagnosis:** `main.cpp` *compiled* fine (the declaration was visible). The failure is at **link** time because the *definition* of `add` was never provided to the linker. Fix: include `math.cpp`/`math.o` in the link command.

### Example 4 — Reproduce a "multiple definition" (ODR) error on purpose

Put a **non-inline definition** in a header, then include it from two TUs:

```cpp
// bad.h  (WRONG: definition in a header, not inline)
#pragma once
int shared() { return 42; }   // DEFINITION — will exist in every TU that includes this
```

```cpp
// a.cpp
#include "bad.h"
int fromA() { return shared(); }
```

```cpp
// b.cpp
#include "bad.h"
int fromB() { return shared(); }
int main() { return fromA() + fromB(); }
```

```bash
g++ -std=c++20 a.cpp b.cpp -o app
```

Expected error:

```text
/usr/bin/ld: b.o: in function `shared()':
b.cpp:(.text+0x0): multiple definition of `shared()'; a.o:a.cpp:(.text+0x0): first defined here
```

Notice `#pragma once` did **not** save us — it only prevents double inclusion *within one TU*. Here `shared()` is defined once in `a.o` and once in `b.o` → ODR violation across TUs.

**Two fixes:**

```cpp
// Fix 1: mark it inline (allowed to appear in multiple TUs)
#pragma once
inline int shared() { return 42; }
```

```cpp
// Fix 2: declaration in header, definition in ONE .cpp
// shared.h
#pragma once
int shared();
// shared.cpp
#include "shared.h"
int shared() { return 42; }
```

### Example 5 — See the preprocessor in action

```cpp
// pp.cpp
#define SQUARE(x) ((x) * (x))
#define GREETING "Hi"

int main() {
    int a = SQUARE(5);          // becomes ((5) * (5))
    const char* g = GREETING;   // becomes "Hi"
    return a;                   // returns 25
}
```

```bash
g++ -E pp.cpp | tail -n 8   # view the tail of the preprocessed text
```

Expected (roughly) the last lines show the substitution already done:

```text
int main() {
    int a = ((5) * (5));
    const char* g = "Hi";
    return a;
}
```

The macro names are **gone** by the time the compiler sees the code — proof that the preprocessor is pure text substitution running *before* compilation.

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 2** (`main.cpp` + `math.cpp`) through all four stages, mentally.

**Step 1 — Preprocess `main.cpp`:**
- `#include <iostream>` → pasted (tens of thousands of lines).
- `#include "math.h"` → pasted, so now `main`'s TU literally contains `int add(int a, int b);`.
- Comments removed. Result = "main translation unit."

**Step 2 — Compile the main TU:**
- Parser sees `add(2, 3)`. It looks up `add` — found the *declaration* from `math.h`. Types match (`int, int` → `int`). ✅
- The compiler emits a `call` instruction targeting the symbol `_Z3addii` (the **mangled** name of `add(int,int)` — see §11), marked **undefined** because no body is in this TU.
- Output: `main.o` with `main` defined and `_Z3addii` undefined.

**Step 3 — Preprocess + compile + assemble `math.cpp`:**
- Its TU contains the *definition* of `add`. Compiler generates the machine code for `add`.
- Output: `math.o` with `_Z3addii` **defined**.

**Step 4 — Link:**
- Linker sees `main.o` needs `_Z3addii`, finds it defined in `math.o`. Match! It patches `main.o`'s call to point at `add`'s real address.
- It also pulls `std::cout`/`operator<<` machinery from the C++ standard library.
- All symbols resolved, addresses assigned → `./program` produced.

**Step 5 — Run:**
- OS loader maps `program` into memory, runtime initializes `std::cout`, jumps to `main`, which calls `add(2,3)` → prints `2 + 3 = 5`.

If at **Step 4** `math.o` were missing, `_Z3addii` stays undefined → **undefined reference** (Example 3). This walkthrough *is* the mental model interviewers want to hear.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03/11) | Modern (C++17/20) |
|--------|----------------------|-------------------|
| Sharing declarations | Header files + include guards | Same, **or C++20 Modules** (`import std;`) |
| Duplicate-include protection | `#ifndef` include guards | `#pragma once` (ubiquitous) or modules (no textual include at all) |
| Inline variables in headers | Not possible (link errors for header globals) | `inline` **variables** (C++17) let you define globals/constants in headers safely |
| Constants in headers | `static const` (each TU gets a copy) or `extern const` + one def | `inline constexpr` — one entity, header-only, no ODR issue |
| Compile speed | Slow: every TU re-parses giant headers | Modules parse an interface **once**, drastically faster (where supported) |
| Header-only libraries | Common but bloat compile times | Still common; modules are the long-term fix |

Modern header-safe constant, for contrast:

```cpp
// constants.h  (C++17+) — safe to include everywhere, one definition
#pragma once
inline constexpr double kPi = 3.14159265358979;
```

Modules preview (C++20; toolchain support still maturing in 2026):

```cpp
// math.ixx  (a module interface unit)
export module math;
export int add(int a, int b) { return a + b; }
```

```cpp
// main.cpp
import math;                 // no textual #include, no preprocessor paste
int main() { return add(2, 3); }
```

Modules replace textual inclusion with a precompiled interface — solving the "paste 30,000 lines per TU" problem at the root. Covered at overview level in **Chapter 37**.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Translation model | Compile each TU → object → **link** to native exe | Same as C++ (simpler, no name mangling) | Compile `.java` → **bytecode** `.class`; linked/loaded by JVM at runtime | Compile crate → native; linking handled by `cargo`/`rustc` | **Interpreted**/bytecode at runtime; no separate link step |
| Sharing declarations | Header files (`#include`) | Header files (`#include`) | No headers; compiler reads other `.class`/source | `mod`/`use`, no headers; real module system | `import`; no headers |
| Preprocessor | Yes (text macros) | Yes (text macros) | No | No (has `macro_rules!`, hygienic) | No |
| Missing-function error surfaces at | **Link** time | **Link** time | **Run** time (`NoSuchMethodError`) or compile time | **Compile/link** time | **Run** time (`NameError`) |
| Name mangling | Yes (for overloading) | No | N/A (uses signatures) | Yes | N/A |
| Produces standalone native binary | Yes | Yes | No (needs JVM) | Yes | No (needs interpreter) |

**Big-picture:** C and C++ share the same compile-then-link native model (C++ adds name mangling for overloading). Java compiles to portable bytecode and defers linking/loading to the JVM. Rust is compile-to-native like C++ but with a real module system (no textual headers, no preprocessor). Python skips ahead-of-time compilation entirely.

---

## 11. Compiler Behavior & Memory Implications

- **Name mangling.** Because C++ allows overloading (`add(int,int)` and `add(double,double)`), the linker needs distinct symbol names. The compiler **mangles** names to encode the signature: `add(int,int)` → `_Z3addii` (Itanium ABI). This is why linker errors show cryptic names; use `c++filt` or `nm -C` to demangle.
- **`extern "C"`.** To interoperate with C (or expose a stable symbol name), wrap declarations in `extern "C" { ... }` to **disable mangling**. Common when writing plugins or calling C libraries.
- **Sections in the object file.** Code goes to `.text`, initialized globals to `.data`, zero-initialized globals to `.bss` (takes no file space, just a size), string literals/const data to `.rodata`. The linker merges same-named sections from all `.o` files.
- **`inline` and the ODR.** `inline` originally hinted "expand at call site," but its *guaranteed* meaning today is "**this definition may appear in multiple TUs**; the linker will merge them into one." That linker-merge property — not the optimization hint — is why `inline`/templates/`constexpr` can live in headers.
- **Static (internal) linkage.** A name marked `static` at file scope (or in an anonymous namespace) is **local to its TU** — invisible to the linker, so it never clashes across files and never causes multiple-definition errors. Contrast with `extern` (external linkage, visible to the linker).

---

## 12. Performance Considerations

- **Compile-time performance** is dominated by header size. Every `#include <iostream>` pastes ~20k–40k lines *into every TU*. Techniques:
  - **Forward-declare** types instead of `#include`-ing when you only use pointers/references (`class Widget;`).
  - Keep headers lean; push heavy includes into `.cpp` files.
  - Use **precompiled headers (PCH)** for stable, widely-included headers.
  - Prefer **C++20 modules** where your toolchain supports them (parsed once, reused).
- **Incremental builds.** Because each TU compiles independently, editing one `.cpp` only recompiles that TU, then relinks — fast. But editing a widely-included **header** forces recompilation of *every* TU that includes it (directly or transitively). This is why header hygiene matters at scale.
- **Link-time optimization (LTO, `-flto`).** Normally the compiler can't optimize across TU boundaries (it sees one TU at a time). LTO defers some optimization to link time so the optimizer can see the whole program (e.g., inline `add` from another `.cpp`). Trade-off: slower, more memory-hungry links.
- **Static vs dynamic linking runtime cost.** Dynamic linking adds small startup overhead (symbol resolution) and an indirection on cross-library calls (via the PLT/GOT); static linking avoids both but bloats the binary and duplicates code across processes.

---

## 13. Common Mistakes

- **Defining a non-inline function or global variable in a header** → *multiple definition* linker error once two TUs include it. Fix: declaration in header, definition in one `.cpp`, or mark it `inline`.
- **Forgetting to link a `.o` / library** → *undefined reference*. Add the missing object or `-l<lib>` (e.g., `-lpthread` for threads).
- **Confusing compiler vs linker errors.** "undefined reference" is **never** a syntax problem — don't hunt for missing semicolons; you're missing a *definition* at link time.
- **Missing include guard / `#pragma once`** → *redefinition* compiler error when a header is included twice in one TU.
- **Relying on include order** to make things compile — a sign a header isn't self-contained. Every header should compile on its own (include what you use).
- **Assuming `#pragma once` prevents ODR violations across TUs.** It only stops duplicate inclusion *within one TU*.
- **Putting `using namespace std;` in a header** — it leaks into every TU that includes it, causing surprising name clashes.
- **Forgetting `extern "C"`** when linking C++ against a C library → mangled-name *undefined reference*.
- **Circular `#include`s** — two headers include each other. Fix with include guards + forward declarations.
- **Header defines a global with `int counter = 0;`** instead of `inline int counter = 0;` (C++17) or `extern` + one definition → multiple-definition error.

---

## 14. Best Practices & Coding Standards

- **One class/module per header + source pair**, named consistently (`widget.h` / `widget.cpp`).
- **Always** guard headers (`#pragma once` preferred).
- **Headers contain declarations; sources contain definitions.** Exceptions: `inline`, `constexpr`, templates, class definitions.
- **Include what you use (IWYU):** each file includes exactly the headers it directly needs — don't rely on transitive includes.
- **Forward-declare** to cut compile-time dependencies when full definitions aren't needed.
- **Never** put `using namespace ...;` in a header.
- Prefer **`inline constexpr`** for header constants (C++17+) over `#define` macros or `static const`.
- Compile with **warnings on**: `-Wall -Wextra -Wpedantic` (and `-Werror` in CI).
- Use a **build system** (CMake) rather than hand-typed commands for anything beyond a toy — it tracks dependencies and parallelizes correctly.

Minimal CMake for our two-file example:

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.16)
project(demo CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_executable(program main.cpp math.cpp)  # CMake handles compile-per-TU + link
```

```bash
cmake -S . -B build && cmake --build build && ./build/program
```

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers actually probe (SDE-II level):**

- "Walk me through what happens when you compile and run a C++ program." — They want the four stages, clearly named, with what each produces.
- "You're getting `undefined reference to foo`. What does it mean and how do you fix it?" — They're testing whether you understand it's a **link-time** missing definition, not a syntax bug.
- "Why can you put a function *declaration* in a header but not (usually) its *definition*?" — Tests ODR understanding.
- "What's the difference between `static` and `dynamic` libraries? Trade-offs?" — Common at systems/infra companies (NVIDIA, Bloomberg, HFT).
- "Why is C++ compilation slow, and how would you speed up a large build?" — Header hygiene, forward declarations, PCH, modules, LTO trade-offs.
- "What is name mangling and why does it exist?" — Overloading + linker symbol uniqueness; `extern "C"` for C interop.

**Real industry usage:**

- **Large codebases** (millions of lines) live or die by build times; teams enforce IWYU, forward-declaration discipline, and modularization precisely because of the TU/header model in this chapter.
- **`extern "C"`** is everywhere plugins, OS syscalls, and cross-language FFI meet C++.
- **Static linking** is favored in HFT and containerized deployments (predictable, no runtime dependency surprises); **dynamic linking** is favored where many binaries share big libraries or need hot-swappable updates.
- **LTO** and PGO (profile-guided optimization) are standard in performance-critical shipping builds (browsers, databases, trading systems).

---

## 16. FAQs

**Q: Is `#include` the same as `import` in Python/Java?**
A: No. `#include` is a *literal text paste* done by the preprocessor before compilation. `import` in Python/Java is a runtime/compile-time module lookup with no text pasting. C++20 **modules** are the closer analog to `import`.

**Q: Why do I get a cryptic name like `_Z3addii` in linker errors?**
A: That's the **mangled** name encoding `add(int,int)`. Run it through `c++filt` or use `nm -C`/`g++ ... 2>&1 | c++filt` to read it.

**Q: My program compiles but won't link. Where do I even start?**
A: Read the symbol in the "undefined reference" message. Either (a) you forgot to compile/link the `.cpp` that defines it, (b) you forgot a `-l<library>` flag, or (c) it's a C symbol needing `extern "C"`. It is *not* a syntax error.

**Q: Do header files get compiled?**
A: Not on their own. They get *pasted* into `.cpp` files (TUs) by the preprocessor, and it's the resulting TU that gets compiled. (Precompiled headers are an optimization on top of this.)

**Q: What exactly is a translation unit?**
A: One source file *after* preprocessing — the `.cpp` plus all pasted headers, macros expanded, conditionals resolved. It is the compiler's unit of work; it becomes one object file.

**Q: `#pragma once` vs include guards — which should I use?**
A: `#pragma once` for brevity (supported by all mainstream compilers). Include guards for strict standard portability. Never rely on *neither*.

**Q: Why can templates and `inline` functions live in headers without ODR errors?**
A: They have special ODR permission: identical definitions may appear in multiple TUs, and the linker merges them into one. Templates additionally need their full definition visible where they're instantiated.

**Q: What's the difference between `-c` and building the whole thing?**
A: `-c` stops after producing the `.o` (no linking) — used to compile each TU separately. Omitting it (and giving all inputs) runs the link step to produce the executable.

---

## 17. Exercises

> Solutions are in [§17.7 Answer Key](#177-answer-key). Do them before peeking.

### 17.1 Multiple Choice (20)

1. Which stage expands `#include` directives?
   A) Compiler B) Preprocessor C) Assembler D) Linker
2. "undefined reference to `foo`" is produced by the:
   A) Preprocessor B) Compiler C) Assembler D) Linker
3. A translation unit is:
   A) A single `.cpp` file exactly as typed B) A `.cpp` after preprocessing C) An object file D) The final executable
4. Which flag stops the build right after producing assembly?
   A) `-E` B) `-S` C) `-c` D) `-o`
5. The One Definition Rule says a non-inline function must be defined:
   A) At least once B) Exactly once across the program C) Once per TU D) Never in a header
6. `#pragma once` prevents:
   A) Multiple definition across TUs B) Double inclusion within one TU C) Name mangling D) Linker errors of all kinds
7. Which of these belongs in a header (safely)?
   A) `int g = 0;` B) `int add(int,int);` C) `int add(int a,int b){return a+b;}` (non-inline) D) `using namespace std;`
8. Name mangling exists primarily to support:
   A) Faster linking B) Function overloading C) Smaller binaries D) Dynamic loading
9. `extern "C"` is used to:
   A) Enable optimization B) Disable name mangling C) Force inlining D) Import a module
10. Which produces a `.o` file?
    A) `g++ -E` B) `g++ -S` C) `g++ -c` D) `g++` (no flags)
11. A symbol marked `U` in `nm` output is:
    A) Defined text B) Undefined (needed elsewhere) C) A data symbol D) A weak symbol
12. Static libraries have the extension (Linux):
    A) `.so` B) `.dll` C) `.a` D) `.o`
13. Which is TRUE about dynamic libraries?
    A) Copied into the exe at link time B) Loaded at runtime by the OS C) Always faster than static D) Cannot be updated without recompiling the app
14. A "redefinition of class X" error most likely means:
    A) Missing include guard B) Missing `-l` flag C) Wrong optimization level D) A dangling pointer
15. Forward declaration (`class Widget;`) is enough when you use:
    A) A `Widget` by value B) A pointer/reference to `Widget` C) A member of `Widget` D) `sizeof(Widget)`
16. Compilation is slow in C++ mostly because:
    A) The CPU is slow B) Headers are textually pasted into every TU C) Linking is expensive D) Assembly is verbose
17. `inline` in modern C++ primarily guarantees:
    A) The function is expanded at the call site B) The definition may appear in multiple TUs C) The function is faster D) The function is thread-safe
18. Which error appears only when you *run* the program?
    A) undefined reference B) redefinition C) "cannot open shared object file" D) "expected ';'"
19. `-flto` enables optimization across:
    A) Functions in one TU B) Translation-unit boundaries C) Only headers D) Only templates
20. Anonymous-namespace / `static` file-scope names have:
    A) External linkage B) Internal linkage (local to the TU) C) No linkage at all D) Weak linkage

### 17.2 Output Prediction (10)

For each, state what the program prints (or what error, and at which stage).

1.
```cpp
#include <iostream>
#define TWICE(x) x + x
int main(){ std::cout << TWICE(3) * 2; }
```
2.
```cpp
#include <iostream>
#define TWICE(x) ((x) + (x))
int main(){ std::cout << TWICE(3) * 2; }
```
3.
```cpp
// a.cpp compiled and linked ALONE
int add(int,int);
int main(){ return add(1,2); }
```
4.
```cpp
#include <iostream>
int main(){
#ifdef DEBUG
    std::cout << "debug\n";
#else
    std::cout << "release\n";
#endif
}
// compiled WITHOUT -DDEBUG
```
5.
```cpp
#include <iostream>
int main(){ std::cout << __cplusplus; }  // compiled with -std=c++20
```
6.
```cpp
// header foo.h has NO include guard and defines: struct S { int x; };
// main.cpp:
#include "foo.h"
#include "foo.h"
int main(){ S s{1}; return s.x; }
```
7.
```cpp
#include <iostream>
#define N 5
#undef N
int main(){ std::cout << N; }
```
8.
```cpp
#include <iostream>
inline int seven(){ return 7; }   // in a header included by two TUs
// this TU:
int main(){ std::cout << seven(); }
```
9.
```cpp
#include <iostream>
int main(){
    std::cout << (sizeof("abc"));   // string literal size
}
```
10.
```cpp
#include <iostream>
#define STR(x) #x
int main(){ std::cout << STR(hello world); }
```

### 17.3 Debugging (10)

Each snippet is broken. Identify the bug, the stage it fails at, and the fix.

1. Header `math.h` contains `int add(int a,int b){ return a+b; }` and is included by `a.cpp` and `b.cpp`. Build fails. Why?
2. `g++ main.cpp -o app` gives `undefined reference to 'helper()'` even though `helper` is defined in `helper.cpp`. Why?
3. A header has no include guard and is included twice in one TU; compiler says "redefinition of 'struct Point'". Fix?
4. Linking a program that uses `std::thread` gives `undefined reference to pthread_create`. Fix?
5. `#include <iostream>` gives "No such file or directory". What category of problem is this and how to fix?
6. Calling a C function `void c_init();` from C++ gives `undefined reference to c_init()` even though the C `.o` is linked. Fix?
7. Header defines `int counter = 0;` (no `inline`, no `extern`) and is included in 3 TUs → "multiple definition of counter". Two possible fixes?
8. `constexpr double pi = 3.14;` placed in a header included everywhere in C++11 causes ODR concerns for ODR-use. What modern fix (C++17) removes the worry?
9. Two headers `a.h` and `b.h` include each other; compilation loops/errors. Fix strategy?
10. A program compiles and links, but at startup prints `error while loading shared libraries: libfoo.so.1: cannot open shared object file`. Where's the problem and one fix?

### 17.4 Coding (10)

1. Split a single-file program (a `main` that calls `int factorial(int)`) into `factorial.h`, `factorial.cpp`, `main.cpp`; build with three commands.
2. Write the `#pragma once`-guarded header for #1.
3. Write a header-only utility with an `inline constexpr` constant and an `inline` function; include it in two `.cpp` files and prove it links.
4. Write a `CMakeLists.txt` that builds the three-file project from #1.
5. Use `g++ -E` to show that a `#define MAX(a,b)` macro is expanded; capture and paste the relevant output line.
6. Write a tiny C library (`c_add.c` with `extern "C"`-compatible header) and call it from C++; build and link both.
7. Produce `main.o` with `-c`, run `nm -C main.o`, and identify one defined and one undefined symbol.
8. Create a static library `libmymath.a` from `math.o` (`ar rcs`) and link a program against it with `-L. -lmymath`.
9. Create a shared library `libmymath.so` (`-shared -fPIC`) and link a program against it; run it setting `LD_LIBRARY_PATH`.
10. Trigger and then fix a "multiple definition" error by moving a definition from a header into a single `.cpp`.

### 17.5 Advanced Coding (5)

1. Demonstrate name mangling: compile a file with two overloads `f(int)` and `f(double)`, run `nm -C` and `nm` (no demangle), and explain the two symbol names.
2. Show a measurable compile-time win: create a header with a heavy `#include`, then refactor a `.cpp` to forward-declare instead; compare `time g++ -c` before/after.
3. Build the same program with and without `-flto` and show (via `objdump -d`) that a small cross-TU function got inlined only with LTO.
4. Write a header that is safe to include from both C and C++ (`#ifdef __cplusplus` + `extern "C"`), and link a mixed C/C++ program.
5. Given a project where editing one header recompiles everything, restructure it (forward declarations + moving includes to `.cpp`s) so editing the header recompiles only one TU; describe the dependency change.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain end-to-end what happens from `g++ main.cpp` to a running process." *Expected: four stages named + loader/runtime init.*
2. **(Bloomberg/HFT-style)** "Our binary is 400 MB and starts slowly. We statically link everything. Discuss trade-offs of switching some libraries to dynamic." *Expected: binary size vs shared memory vs startup vs deployment/versioning.*
3. **(Meta-style)** "A teammate's PR added a definition to a widely-included header and CI build times doubled. Explain why and propose fixes." *Expected: header paste per-TU, IWYU, forward decls, move def to `.cpp`, PCH/modules.*
4. **(Systems-style)** "You see `undefined reference to pthread_create`. Walk me through diagnosis." *Expected: link-time missing symbol; add `-lpthread`/`-pthread`.*
5. **(NVIDIA/driver-style)** "Why is `extern "C"` all over our plugin ABI headers?" *Expected: stable, unmangled symbol names for C ABI/interop and `dlopen`.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑D, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑C, 11‑B, 12‑C, 13‑B, 14‑A, 15‑B, 16‑B, 17‑B, 18‑C, 19‑B, 20‑B.

**Output Prediction:**
1. `TWICE(3) * 2` → `3 + 3 * 2` → `3 + 6` = **9** (macro has no parentheses → precedence bug).
2. `((3)+(3)) * 2` = **12** (properly parenthesized macro).
3. **Linker error** — `undefined reference to add(int,int)`. It *compiles* (declaration present) but no definition is linked.
4. Prints **`release`** (`DEBUG` not defined).
5. Prints **`202002`** (the value of `__cplusplus` for C++20).
6. **Compiler error**: "redefinition of struct S" — no include guard, pasted twice in one TU.
7. **Compiler error**: `N` was `#undef`'d, so `N` is now an undeclared identifier.
8. Prints **`7`** — `inline` allows the definition in multiple TUs; links fine.
9. Prints **`4`** — `"abc"` is 4 bytes including the null terminator.
10. Prints **`hello world`** — `#x` (stringize) turns the token(s) into the string literal `"hello world"`.

**Debugging:**
1. ODR violation: non-inline function *defined* in a header → multiple definition at **link**. Fix: `inline`, or declaration-in-header + definition-in-one-`.cpp`.
2. `helper.cpp`/`helper.o` was never given to the linker. Fix: `g++ main.cpp helper.cpp -o app`.
3. Add `#pragma once` (or `#ifndef` guard) to the header. Compiler-stage fix.
4. Add `-pthread` (or `-lpthread`) to the compile/link command.
5. Preprocessor/toolchain **not finding the header** — missing/incorrect include path or compiler not installed. Fix: install toolchain or add `-I<dir>`.
6. Missing `extern "C"` around the C declaration in the C++ side → C++ mangled the name. Wrap the declaration in `extern "C"`.
7. (a) `inline int counter = 0;` (C++17), or (b) `extern int counter;` in header + `int counter = 0;` in one `.cpp`.
8. Use `inline constexpr double pi = 3.14;` (C++17) — one entity, header-safe, no ODR-use worry.
9. Break the cycle with **forward declarations**; include the full header only in the `.cpp` where the definition is needed. Keep include guards.
10. **Loader** can't find the shared library at runtime. Fixes: set `LD_LIBRARY_PATH`, install the `.so` to a standard path, or link with an rpath (`-Wl,-rpath,...`).

**Coding (sketches):**
1.
```cpp
// factorial.h
#pragma once
int factorial(int n);
// factorial.cpp
#include "factorial.h"
int factorial(int n){ return n <= 1 ? 1 : n * factorial(n-1); }
// main.cpp
#include <iostream>
#include "factorial.h"
int main(){ std::cout << factorial(5) << '\n'; }  // 120
```
```bash
g++ -c factorial.cpp -o factorial.o
g++ -c main.cpp -o main.o
g++ factorial.o main.o -o app && ./app
```
2. Shown above (the `#pragma once` header).
3.
```cpp
// util.h
#pragma once
inline constexpr int kAnswer = 42;
inline int doubled(int x){ return x + x; }
```
Include from `a.cpp` and `b.cpp`; links cleanly because both symbols are `inline`.
4.
```cmake
cmake_minimum_required(VERSION 3.16)
project(fact CXX)
set(CMAKE_CXX_STANDARD 20)
add_executable(app main.cpp factorial.cpp)
```
5. `g++ -E` output shows e.g. `int m = ((a) < (b) ? (b) : (a));` where `MAX(a,b)` was written.
6.
```c
/* c_add.h */
#ifdef __cplusplus
extern "C" {
#endif
int c_add(int, int);
#ifdef __cplusplus
}
#endif
```
```c
/* c_add.c */
#include "c_add.h"
int c_add(int a,int b){ return a+b; }
```
```bash
gcc -c c_add.c -o c_add.o
g++ -c main.cpp -o main.o
g++ main.o c_add.o -o app
```
7. `nm -C main.o` → `main` shows as `T` (defined), `factorial(int)` shows as `U` (undefined) if not defined in this TU.
8.
```bash
g++ -c math.cpp -o math.o
ar rcs libmymath.a math.o
g++ main.cpp -L. -lmymath -o app
```
9.
```bash
g++ -fPIC -c math.cpp -o math.o
g++ -shared math.o -o libmymath.so
g++ main.cpp -L. -lmymath -o app
LD_LIBRARY_PATH=. ./app
```
10. Move `int shared(){...}` out of the header into one `shared.cpp`; leave only `int shared();` in the header.

**Advanced (sketches):**
1. `nm` shows `_Z1fi` and `_Z1fd`; `nm -C` shows `f(int)` and `f(double)` — different mangled names encode the parameter types, which is exactly how overloading survives to the linker.
2. Before: heavy include pulled into the TU → long `g++ -c` time. After: `class Heavy;` forward declaration + include moved to the `.cpp` that truly needs it → faster compile of dependents. `time` shows the difference.
3. Without LTO the cross-TU call remains a `call`; with `-flto` `objdump -d` shows the callee's body inlined (no `call`).
4. The `#ifdef __cplusplus` + `extern "C"` header lets the same declaration serve C and C++; link `gcc`-compiled `.o` with `g++`-compiled `.o`.
5. Replace `#include "big.h"` in headers with forward declarations; move `#include "big.h"` into the `.cpp` that dereferences the type. Now the header's dependents don't transitively depend on `big.h`, so editing `big.h` only recompiles the one `.cpp`.

---

## 18. Memory Tricks

- **"Pre-Comp-Ass-Link"** → the four stages in order: **Pre**process, **Comp**ile, **Ass**emble, **Link**. (Mnemonic: *"**P**lease **C**ome **A**nd **L**ink."*)
- **"Inside = compiler, Between = linker."** Errors *inside* one file (syntax/types) are compiler errors; errors *between* files (missing/duplicate definitions) are linker errors.
- **"Declare in .h, Define in .cpp"** — rhymes, and it's the ODR in five words.
- **`-E -S -c` = "Eat, See, Cook"** in increasing order of how far the pipeline runs (Eat=preprocess text, See=assembly, Cook=object).
- **"undefined reference = you forgot to bring the recipe"** (the definition) to the link party.
- **Static = Stuffed** (into the binary); **Dynamic = Delivered** (at runtime).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Turning C++ into a running program is a four-stage pipeline. The **preprocessor** does pure text substitution (`#include`, macros, conditionals), producing one **translation unit** per source file. The **compiler** turns each TU into **assembly**, doing all type checking and optimization — this is where syntax/type errors surface. The **assembler** converts assembly into a binary **object file** containing machine code plus a symbol table of what it defines and what it still needs. The **linker** stitches all object files and libraries together, resolving every needed symbol to exactly one definition and assigning final addresses — this is where "undefined reference" and "multiple definition" errors surface. Finally, the **OS loader** maps the executable into memory, runs static initializers, and calls `main`. The **One Definition Rule** and the declaration/definition split explain why declarations go in headers and definitions go in one source file, and why `inline`/templates/`constexpr` are the header-safe exceptions.

**Pointer-based recap:**
- → **4 stages:** preprocess → compile → assemble → link (then load/run).
- → **Preprocessor** = text paste; kills `#include`, macros, comments.
- → **Translation unit** = one `.cpp` after preprocessing = compiler's unit of work = one `.o`.
- → **Compiler errors** = *inside* a TU (syntax, types, undeclared names).
- → **Linker errors** = *between* TUs → `undefined reference` (missing def) or `multiple definition` (dup def).
- → **ODR:** define non-inline entities **exactly once** program-wide.
- → **Headers = declarations**; **sources = definitions**; **inline/constexpr/templates** may live in headers.
- → **Include guards / `#pragma once`** stop double inclusion *within a TU* (not cross-TU ODR).
- → **Name mangling** encodes signatures for overloading; `extern "C"` disables it for C interop.
- → **Static lib** = copied in at link time (bigger, self-contained). **Dynamic lib** = loaded at runtime (smaller, shared, updatable, deploy-sensitive).
- → **Slow compiles** come from giant pasted headers → forward-declare, IWYU, PCH, modules; **LTO** optimizes across TUs.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── C++ BUILD CHEAT SHEET ────────────────────────┐
│ PIPELINE:  source → [Preprocess] → [Compile] → [Assemble] → [Link] → exe│
│            then OS Loader → static init → main()                        │
│                                                                          │
│ STOP-AFTER FLAGS:  -E (preproc)   -S (asm .s)   -c (obj .o)   none(link) │
│                                                                          │
│ ERROR MAP:                                                              │
│   compile-time  → syntax / type / undeclared name   (inside one TU)     │
│   link-time     → "undefined reference"  (missing definition)           │
│                 → "multiple definition"  (ODR violation across TUs)     │
│   run-time      → "cannot open shared object"        (loader)           │
│                                                                          │
│ DECL vs DEF:  header = declarations;  one .cpp = definitions            │
│   header-safe defs: inline fn/var, constexpr, templates, class defs     │
│                                                                          │
│ ODR: every non-inline entity defined EXACTLY ONCE program-wide          │
│ GUARDS: #pragma once  (or #ifndef/#define/#endif) → no double-include/TU │
│                                                                          │
│ LIBS:   static .a/.lib → linked in (big, self-contained)                │
│         dynamic .so/.dll → loaded at runtime (small, shared, updatable) │
│                                                                          │
│ NAME MANGLING: encodes signature (overloading). extern "C" = no mangle. │
│ SPEED: forward-declare, include-what-you-use, PCH, C++20 modules, LTO.  │
│                                                                          │
│ INSPECT: nm -C f.o | objdump -d f.o | c++filt | ldd ./exe | g++ -E/-S   │
│ BUILD:  g++ -std=c++20 -Wall -Wextra -Wpedantic a.cpp b.cpp -o app      │
└──────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *Translation unit* = a `.cpp` after preprocessing.
- *Undefined reference* = link-time; a definition is missing.
- *Multiple definition* = link-time; ODR violated.
- *`#pragma once`* = prevents double inclusion within a TU, not cross-TU ODR.
- *Static lib* = compile-time copy; *dynamic lib* = runtime load.
- *Name mangling* enables overloading; *`extern "C"`* disables it.

---

*End of Chapter 01. Next: [Chapter 02 — Variables, Data Types & Type Deduction](ch02-variables-types.md).*
