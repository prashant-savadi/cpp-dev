# Week 1 Revision — Language Foundations & the Build Process

> **Covers:** [Ch 01 Compilation & Linking](ch01-compilation-model.md) · [Ch 02 Variables & Types](ch02-variables-types.md) · [Ch 03 Operators & Expressions](ch03-operators-expressions.md) · [Ch 04 Control Flow & Functions](ch04-control-flow-functions.md) · [Ch 05 Preprocessor, `constexpr` & Modules](ch05-preprocessor-macros-constexpr.md)
>
> **Exit milestone:** *"I understand exactly what the compiler does."*
>
> **How to use this file:** Sunday revision. Read the Revision Sheet top-to-bottom, drill the Flash Cards until instant, skim the Cheat Sheet before the mock, then run the Mock Interview script out loud. Everything compiles with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

---

## Table of Contents
1. [Revision Sheet (concept-by-concept)](#1-revision-sheet)
2. [Formula / Rules Sheet](#2-formula--rules-sheet)
3. [One-Page Cheat Sheet](#3-one-page-cheat-sheet)
4. [Flash Cards (Q → A)](#4-flash-cards)
5. [Common Mistakes (whole week)](#5-common-mistakes-whole-week)
6. [Top 50 Interview Questions (with brief answers)](#6-top-50-interview-questions)
7. [Top Coding Questions](#7-top-coding-questions)
8. [Mock Interview Script (Week 1)](#8-mock-interview-script)

---

## 1. Revision Sheet

### Ch 01 — Compilation & Linking
- **Four stages:** Preprocess → Compile → Assemble → Link (then OS load & run). Stop-after flags: `-E`, `-S`, `-c`, none.
- **Preprocessor** = pure text: expands `#include`/macros, resolves `#if`, strips comments → a **translation unit (TU)**.
- **Compiler** turns one TU → assembly; does type checking (source of most **compiler errors**).
- **Assembler** → object file `.o` (machine code + symbol table + relocations). `nm`: `T`=defined, `U`=undefined.
- **Linker** resolves symbols across `.o`/libraries + assigns addresses. `undefined reference` = missing definition; `multiple definition` = ODR violation. Both are **linker errors**.
- **Compiler error = inside one TU; Linker error = between TUs.** (The single biggest takeaway.)
- **ODR:** every non-inline entity defined **exactly once** program-wide. Header-safe exceptions: `inline`, `constexpr`, templates, class definitions.
- **Declaration vs definition:** declarations in headers, definitions in one `.cpp`.
- **Include guards / `#pragma once`** stop double inclusion **within one TU** (not cross-TU ODR).
- **Static lib** `.a` (copied in at link time, bigger, self-contained) vs **dynamic lib** `.so`/`.dll` (loaded at runtime, shared, updatable). 
- **Name mangling** encodes signatures (enables overloading); `extern "C"` disables it for C interop.

### Ch 02 — Variables, Types & Deduction
- Variable = **name + type + storage + value**. Type sizes: **only minima guaranteed** (`char`==1); ordering `char ≤ short ≤ int ≤ long ≤ long long`. `long` is 4 bytes on Win64, 8 on Linux/mac.
- Portable widths: `<cstdint>` (`int32_t`, `uint64_t`), `std::size_t` for sizes/indices.
- **Unsigned wraps** (defined); **signed overflow = UB**. Mixed comparisons convert signed→unsigned (bug!). Use `std::cmp_less/greater`.
- **Init:** prefer `{}` (forbids narrowing, avoids most-vexing-parse). Uninitialized locals = UB. `int x{}` = 0.
- **`auto`** strips top-level `const` + references (value by default); add `&`/`const`. `auto = {..}` → `initializer_list`.
- **`decltype(x)`** = declared type; **`decltype((x))`** = `T&` (extra parens!). `decltype(auto)` preserves ref-ness.
- **Structured bindings:** `auto [a,b] = pair/tuple/array/struct`.
- **`const`** read-only; **`constexpr`** compile-time; **`volatile`** = no-optimize (hardware, *not* threads); **`mutable`** = mutable member of const object.
- Pointer const (read right-to-left): `const int* p` (ptr to const) vs `int* const q` (const ptr).
- **Four concepts:** scope (where visible) · lifetime (alive when) · storage duration (auto/static/thread/dynamic) · linkage (TU visibility). `static` local: static storage, no linkage, init once.
- Prefer `using` over `typedef`, `nullptr` over `NULL`, `[[nodiscard]]` on must-use returns.

### Ch 03 — Operators & Expressions
- **Value categories:** lvalue (named/addressable) · prvalue (temporary) · xvalue (expiring). Assign/bind `&` only to lvalues.
- **`/`** integer division truncates; **`%`** sign follows the **dividend** (`-7%3 == -1`). Divide/mod by zero (int) = UB.
- **`&&`/`||` short-circuit** (skip RHS) → use for null/bounds guards. `?:` evaluates only the chosen branch.
- **Bit idioms (use unsigned):** set `x|(1u<<n)`, clear `x&~(1u<<n)`, toggle `x^(1u<<n)`, test `(x>>n)&1u`. Shift ≥ width = UB.
- **Precedence traps:** `x & 1 == 0` → `x & (1==0)`; `*p++` → `*(p++)`; `a<<b+c` → `a<<(b+c)`. **Parenthesize.**
- **Casts:** `static_cast` (sane), `const_cast` (const only), `reinterpret_cast` (bits, dangerous), `dynamic_cast` (runtime, polymorphic). Avoid C-style.
- **Sequencing:** never modify one object twice / modify+read in a single expression → UB (`i=i++ + ++i`).
- **C++20:** `a<=>b` returns an ordering (generates all comparisons); `<bit>` gives `popcount`, `rotl`, `has_single_bit`.

### Ch 04 — Control Flow, Loops & Functions
- **Selection:** `if`/`else`, init-`if` (C++17), `switch` (integral/enum; **fall-through by default** → `break`/`[[fallthrough]]`; give `default`).
- **Iteration:** `while` (0+), `do-while` (1+), `for`, **range-`for`** (prefer; `const auto&` read, `auto&` write, `auto` cheap copy). Don't resize a container while range-`for`-ing it.
- **Jumps:** `break`, `continue`, `return`; avoid `goto`; no labeled break in C++.
- **Function call:** eval args → push **stack frame** → run → `return` pops frame.
- **Parameter passing:** small by value · big by `const&` · modify by `&` · optional by `*` · move by `&&`. **Never return a ref/ptr to a local.**
- **Return by value is cheap** (RVO/NRVO/move) — C++17 guarantees elision for prvalues.
- **Overloading:** differ by parameters (not return type); resolved by best conversion. **Default arguments:** trailing, in the declaration.
- **`inline`** = ODR permission (multi-TU definition), not a speed guarantee.
- **Recursion:** base case + progress; deep → stack overflow → convert to iteration.
- **Lambdas:** `[capture](args){}` zero-overhead callables; `[=]` copy, `[&]` ref, `[this]` object.
- **Namespaces** avoid clashes; ADL finds functions via argument types; never `using namespace` in headers.

### Ch 05 — Preprocessor, `constexpr` & Modules
- **Preprocessor** is blind text substitution. Directives: `#include #define #undef #if/#ifdef #pragma #error`. Macro ops: `#` stringize, `##` paste, `__VA_ARGS__`/`__VA_OPT__`.
- **Macros are dangerous:** no scope/type, double-evaluation, precedence bugs, debugging pain. **Parenthesize everything.** Legit uses: include guards + conditional compilation.
- **`const`** (read-only, maybe runtime) vs **`constexpr`** (compile-time constant/function, implies const).
- **`consteval`** = must run at compile time. **`constinit`** = static var guaranteed constant-init but still mutable (fixes static-init-order fiasco).
- **`if constexpr`** picks a branch at compile time and discards (doesn't instantiate) the other.
- **`inline` functions AND variables** (C++17): header-safe globals via `inline constexpr`.
- **Modules (C++20):** `export module` / `import` — parse once (fast builds), no macro leakage, order-independent, fewer ODR pitfalls.

---

## 2. Formula / Rules Sheet

**Integer math**
- `(a / b) * b + (a % b) == a` always holds. `%` sign = dividend's sign.
- `x << n == x * 2ⁿ`; `x >> n == x / 2ⁿ` (unsigned/non-negative).
- Unsigned range: `0 … 2ⁿ − 1`; wrap: `(a - b) mod 2ⁿ`.
- Signed range (two's complement, n bits): `−2ⁿ⁻¹ … 2ⁿ⁻¹ − 1`.

**Bit tricks**
- Set bit n: `x | (1u<<n)` · Clear: `x & ~(1u<<n)` · Toggle: `x ^ (1u<<n)` · Test: `(x>>n)&1u`.
- Is power of two: `x && !(x & (x-1))` (or `std::has_single_bit`).
- Lowest set bit: `x & (-x)`. Clear lowest set bit: `x & (x-1)`.
- Count set bits: `std::popcount(x)`.

**Deduction rules**
- `auto x = expr;` → strip ref + top-level const → value.
- `auto& x`, `const auto& x` → keep ref/const.
- `auto x = {..};` → `std::initializer_list<T>`.
- `decltype(name)` → declared type; `decltype((expr))` → `T&` for lvalue expr.

**Parameter passing rule of thumb**
- Pass by value if cheap to copy (≈ ≤ 2 pointers) or you need a copy; else `const T&`. Modify → `T&`; optional → `T*`; sink/move → `T&&`.

**ODR / linkage**
- Non-inline entity: defined **exactly once**. Header-safe: `inline`, `constexpr`, templates, class defs.
- Header constant: `inline constexpr T k = v;`. Header global: `inline T g = v;`.

**Const family truth table**

| Feature | Compile-time? | `const`? | Applies to |
|---------|:-------------:|:--------:|-----------|
| `const` | maybe | yes | variable |
| `constexpr` | yes | yes | variable / function |
| `consteval` | yes (always) | n/a | function |
| `constinit` | yes (init only) | **no** | static/global variable |

---

## 3. One-Page Cheat Sheet

```text
┌──────────────────────────── WEEK 1 CHEAT SHEET ─────────────────────────────┐
│ BUILD:  source →[E]preprocess→[S]compile→[c]assemble→link→exe→load/run       │
│   ERRORS: inside a TU = COMPILER ; between TUs = LINKER                       │
│     undefined reference = missing def ; multiple definition = ODR violation  │
│   ODR: define non-inline entity ONCE. header-safe: inline/constexpr/template │
│   #pragma once → no double include IN a TU (not cross-TU ODR)                │
│   static lib .a (link-time, big) | dynamic .so/.dll (runtime, shared)        │
│   name mangling = overloading ; extern "C" = no mangle (C interop)           │
│                                                                              │
│ TYPES: sizes = minima only; use <cstdint> int32_t/uint64_t, size_t          │
│   INIT: prefer {} (no narrowing). locals uninitialized = UB. int x{}=0       │
│   unsigned WRAPS (defined) ; signed overflow = UB ; mixed cmp→unsigned (bug) │
│   auto: strips const/& → value ; decltype((x)) = T& ; decltype(auto) keeps   │
│   const=read-only  constexpr=compile-time  volatile=HW(not threads)          │
│   const int* p (ptr→const)  |  int* const q (const ptr)                      │
│   scope≠lifetime≠storage≠linkage ; static local: static storage, init once   │
│                                                                              │
│ OPERATORS: / truncates; % sign=dividend; /0,%0 int=UB                        │
│   && || short-circuit (guards). bit: |set &~clear ^toggle (>>)&1 test (uns.) │
│   PRECEDENCE TRAP: (x&1)==0 not x&1==0. *p++ = *(p++). PARENTHESIZE.          │
│   casts: static/const/reinterpret/dynamic (avoid C-style)                    │
│   never modify obj twice / modify+read in one expr (UB). a<=>b = ordering    │
│                                                                              │
│ FLOW: switch falls through→break/[[fallthrough]]+default. range-for const&   │
│   call: eval args→push frame→run→return pops. pass: val/const&/&/* ; RVO free│
│   overload by PARAMS not return type. defaults trailing. inline=ODR(multi-TU)│
│   recursion: base + progress (deep→overflow). lambda [=][&][this].           │
│                                                                              │
│ PP/CONSTEXPR: macros=blind text (parenthesize!). legit: guards + #ifdef      │
│   const(maybe runtime) constexpr(compile-time) consteval(must) constinit(mut)│
│   if constexpr discards untaken branch. inline var (C++17)→header globals    │
│   modules: import (parse-once, no macro leak). static-init-order→constinit    │
│                                                                              │
│ COMPILE: g++ -std=c++20 -Wall -Wextra -Wpedantic -Wconversion -Wshadow f.cpp │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Flash Cards

> Cover the answer; say it aloud; check. Target: instant recall.

**Build & Linking**
1. **Q:** Four build stages? **A:** Preprocess → Compile → Assemble → Link.
2. **Q:** `undefined reference` — which stage? **A:** Linker (missing definition).
3. **Q:** `multiple definition` — cause? **A:** ODR violation (non-inline entity defined in >1 TU).
4. **Q:** What is a translation unit? **A:** One `.cpp` after preprocessing (pasted headers, expanded macros).
5. **Q:** `#pragma once` prevents what? **A:** Double inclusion within one TU (not cross-TU ODR).
6. **Q:** Static vs dynamic library — when combined? **A:** Static at link time (copied in); dynamic at runtime (loaded).
7. **Q:** Why name mangling? **A:** To give overloaded functions distinct linker symbols; `extern "C"` disables it.
8. **Q:** Which entities are header-safe (multi-TU)? **A:** `inline`, `constexpr`, templates, class definitions.

**Types**
9. **Q:** Is `int` guaranteed 32 bits? **A:** No — only ≥16 bits and the size ordering; use `<cstdint>`.
10. **Q:** Result of `unsigned(0) - 1`? **A:** Wraps to `UINT_MAX` (defined).
11. **Q:** Signed overflow? **A:** Undefined behavior.
12. **Q:** Why prefer `{}` init? **A:** Forbids narrowing; avoids the most-vexing-parse.
13. **Q:** `auto a = ci;` where `ci` is `const int`? **A:** `a` is `int` (const stripped).
14. **Q:** `decltype((x))` for `int x`? **A:** `int&` (parenthesized lvalue expression).
15. **Q:** `const` vs `constexpr`? **A:** Read-only (maybe runtime) vs compile-time constant.
16. **Q:** Does `volatile` give thread safety? **A:** No — use `std::atomic`.
17. **Q:** `const int* p` vs `int* const q`? **A:** Pointer-to-const vs const-pointer (read right-to-left).
18. **Q:** When is a `static` local initialized? **A:** Once, on first pass through its declaration.

**Operators**
19. **Q:** `-7 % 3`? **A:** `-1` (sign of dividend).
20. **Q:** `7 / 2`? **A:** `3` (integer truncation).
21. **Q:** What does `A && B` do if `A` is false? **A:** Skips `B` (short-circuit).
22. **Q:** Set bit n? **A:** `x | (1u << n)`.
23. **Q:** Clear bit n? **A:** `x & ~(1u << n)`.
24. **Q:** Test bit n? **A:** `(x >> n) & 1u`.
25. **Q:** What's wrong with `x & 1 == 0`? **A:** Parses as `x & (1==0)`; use `(x&1)==0`.
26. **Q:** `*p++` means? **A:** `*(p++)`.
27. **Q:** Which cast for polymorphic downcast? **A:** `dynamic_cast` (runtime-checked).
28. **Q:** `i = i++ + ++i;`? **A:** Undefined behavior (double modify, unsequenced).
29. **Q:** lvalue vs rvalue in one line? **A:** lvalue = named/addressable; rvalue = temporary.

**Flow & Functions**
30. **Q:** `while` vs `do-while`? **A:** `while` may run 0 times; `do-while` runs ≥1.
31. **Q:** Default `switch` behavior without `break`? **A:** Fall-through into next case.
32. **Q:** Best range-`for` for read-only large elements? **A:** `for (const auto& x : c)`.
33. **Q:** Is returning a big `vector` by value slow? **A:** No — RVO/NRVO/move.
34. **Q:** Can you overload on return type? **A:** No — parameters must differ.
35. **Q:** Real meaning of `inline`? **A:** ODR permission to define in multiple TUs.
36. **Q:** What does a function call push? **A:** A stack frame (params, locals, return address).
37. **Q:** Return a reference to a local? **A:** Dangling — bug.
38. **Q:** Default argument placement? **A:** Trailing parameters, in the declaration.

**Preprocessor & constexpr**
39. **Q:** `#define SQ(x) x*x`, `SQ(2+3)`? **A:** `2+3*2+3 = 11`.
40. **Q:** `#` vs `##` in macros? **A:** `#` stringize, `##` token paste.
41. **Q:** `consteval` vs `constexpr`? **A:** Must vs may run at compile time.
42. **Q:** What is `constinit` for? **A:** Guarantee constant initialization of a static var (still mutable); fixes init-order fiasco.
43. **Q:** What does `if constexpr` discard? **A:** The untaken branch (not instantiated).
44. **Q:** Header-only constant without ODR issues? **A:** `inline constexpr T k = v;`.
45. **Q:** Legit preprocessor uses? **A:** Include guards + conditional compilation.
46. **Q:** Static-init-order fiasco? **A:** Cross-TU global init order is unspecified.
47. **Q:** One benefit of modules over headers? **A:** Parse once (faster builds), no macro leakage.
48. **Q:** `NDEBUG` disables what? **A:** `assert()`.
49. **Q:** `__cplusplus` for C++20? **A:** `202002L`.
50. **Q:** Why is a macro `MAX(i++, j)` risky? **A:** `i++` may be evaluated twice.

---

## 5. Common Mistakes (whole week)

- **Confusing compiler vs linker errors** — `undefined reference` is never a syntax bug (Ch 01).
- **Non-inline definition in a header** → multiple definition (Ch 01/05). Use `inline`/`inline constexpr`.
- **Reading uninitialized locals** → UB. Initialize with `{}` (Ch 02).
- **Signed/unsigned comparison & loops** — `for (unsigned i=n-1; i>=0; --i)` never ends (Ch 02/03).
- **Assuming `int`/`long` widths** — use `<cstdint>` (Ch 02).
- **Comparing floats with `==`** — use epsilon (Ch 02).
- **`auto` copying big objects** — use `const auto&` (Ch 02/04).
- **Precedence: `x & 1 == 0`** → `x & (1==0)`; parenthesize (Ch 03).
- **Bit tricks on signed / shifting ≥ width** → UB; use unsigned (Ch 03).
- **`i = i++ + ++i`** and similar → UB (Ch 03).
- **Missing `break` in `switch`** → fall-through (Ch 04).
- **Returning ref/ptr to a local** → dangling (Ch 04).
- **Modifying a container during range-`for`** → invalidated iterators (Ch 04).
- **Deep/unbounded recursion** → stack overflow (Ch 04).
- **`#define` for constants/functions** instead of `constexpr`/`enum class` (Ch 05).
- **Unparenthesized / double-evaluating macros** (Ch 05).
- **Ignoring the static-init-order fiasco** for cross-TU globals (Ch 05).
- **`using namespace std;` in a header** → name leakage (Ch 01/04).

---

## 6. Top 50 Interview Questions

> Brief, interview-ready answers. Expand with the linked chapters.

1. **Walk me through what happens from `g++ main.cpp` to a running program.** Preprocess (expand includes/macros → TU) → compile (→ assembly, type-checked) → assemble (→ object file) → link (resolve symbols, assign addresses → exe) → OS loads, runs static init, calls `main`. (Ch 01)
2. **Compiler vs linker error?** Compiler = inside one TU (syntax/types/undeclared); linker = between TUs (`undefined reference` missing def, `multiple definition` ODR). (Ch 01)
3. **What is a translation unit?** A `.cpp` after preprocessing (pasted headers, expanded macros); the compiler's unit of work → one object file. (Ch 01)
4. **State the ODR.** Every non-inline entity defined exactly once program-wide; `inline`/templates/`constexpr`/class defs may repeat identically across TUs. (Ch 01)
5. **`#pragma once` vs include guards?** Both prevent double inclusion within a TU; `#pragma once` is terser (near-universal), guards are strictly portable. Neither fixes cross-TU ODR. (Ch 01)
6. **Static vs dynamic libraries?** Static `.a` copied into the exe at link time (bigger, self-contained); dynamic `.so`/`.dll` loaded at runtime (smaller, shared, updatable, deploy-sensitive). (Ch 01)
7. **What is name mangling and why?** Encodes parameter types into symbol names so overloads get unique linker symbols; `extern "C"` disables it for C interop. (Ch 01)
8. **Why is C++ compilation slow, and how to speed it up?** Headers are textually pasted per TU; use forward declarations, IWYU, PCH, modules, LTO. (Ch 01/05)
9. **Declaration vs definition?** Declaration introduces name/type (no storage/body); definition provides storage/body. Declarations in headers, definitions in one `.cpp`. (Ch 01)
10. **Is `int` always 32 bits?** No — only ≥16 bits and size ordering guaranteed; use `<cstdint>` when width matters. (Ch 02)
11. **Signed vs unsigned overflow?** Unsigned wraps (defined); signed overflow is UB. (Ch 02/03)
12. **Why does `for (unsigned i=n-1; i>=0; --i)` loop forever?** Unsigned `i>=0` is always true; `n-1` wraps when `n==0`. Use signed or `i-- > 0`. (Ch 02/03)
13. **What does `auto` deduce, and does it keep const/refs?** Uses template rules: strips top-level const and references (value by default); add `&`/`const` explicitly. (Ch 02)
14. **`auto` vs `decltype`? `decltype((x))`?** `auto` strips; `decltype(name)` keeps declared type; `decltype((x))` is `T&` (parenthesized lvalue). (Ch 02)
15. **Why prefer `{}` initialization?** Forbids narrowing conversions; avoids the most-vexing-parse. (Ch 02)
16. **What is the most-vexing-parse?** `T obj();` is parsed as a function declaration, not an object; use `T obj{};`. (Ch 02)
17. **`const` vs `constexpr`?** `const` = read-only (maybe runtime); `constexpr` = compile-time constant (also const). (Ch 02/05)
18. **Does `volatile` provide thread safety?** No — it only prevents optimization of that access; use `std::atomic`. (Ch 02)
19. **`const int*` vs `int* const`?** Pointer-to-const (can't change `*p`) vs const-pointer (can't change `p`); read right-to-left. (Ch 02)
20. **Difference: scope, lifetime, storage duration, linkage?** Where visible / when alive / how long storage lasts (auto/static/thread/dynamic) / TU visibility (none/internal/external). (Ch 02)
21. **When is a `static` local initialized?** Once, on first control-flow pass through its declaration (thread-safe since C++11). (Ch 02/04)
22. **What is `std::size_t`?** Unsigned integer type big enough to index any array; used for sizes/indices. (Ch 02)
23. **`nullptr` vs `NULL`?** `nullptr` has its own type (`nullptr_t`) and avoids `int` ambiguity. (Ch 02)
24. **What are structured bindings?** `auto [a,b] = pair/tuple/array/struct;` unpack into named variables. (Ch 02)
25. **lvalue vs rvalue vs xvalue?** lvalue = named/addressable; prvalue = temporary; xvalue = expiring (movable). (Ch 03)
26. **`-7 % 3`?** `-1` — remainder takes the dividend's sign. (Ch 03)
27. **What is short-circuit evaluation?** `&&`/`||` skip the RHS when the result is already determined; enables null/bounds guards. (Ch 03)
28. **Set/clear/toggle/test a bit.** `x|(1<<n)`, `x&~(1<<n)`, `x^(1<<n)`, `(x>>n)&1` — on unsigned. (Ch 03)
29. **What's wrong with `if (x & 1 == 0)`?** `==` binds tighter than `&` → `x & (1==0)`; use `(x&1)==0`. (Ch 03)
30. **The four C++ casts?** `static_cast` (sane conversions), `const_cast` (const/volatile), `reinterpret_cast` (bit reinterpret), `dynamic_cast` (runtime polymorphic). Avoid C-style. (Ch 03)
31. **Why avoid C-style casts?** They silently pick among static/const/reinterpret, hiding danger, and are un-greppable. (Ch 03)
32. **Is `i = i++ + ++i;` defined?** No — modifies `i` multiple times unsequenced → UB. (Ch 03)
33. **What does `<=>` return?** A comparison-category ordering (strong/weak/partial); defaulting it generates all six relational operators. (Ch 03)
34. **`while` vs `do-while`?** `while` tests first (0+ runs); `do-while` runs body once then tests. (Ch 04)
35. **Why must you `break` in a `switch`?** Cases fall through by default; use `break` or `[[fallthrough]]`. (Ch 04)
36. **Pass by value vs `const&` vs `&`?** Small/cheap by value; large read-only by `const&`; modify caller by `&` (or `*` if optional). (Ch 04)
37. **Is returning a big object by value slow?** No — RVO/NRVO/move make it cheap; C++17 guarantees prvalue elision. (Ch 04)
38. **Can you overload on return type?** No — overloads must differ in parameters. (Ch 04)
39. **What does `inline` really mean?** ODR permission to define a function/variable in multiple TUs; actual inlining is the optimizer's call. (Ch 01/04/05)
40. **How deep can recursion go?** Until the stack is exhausted → stack overflow; bound depth or iterate. (Ch 04)
41. **What is a lambda and what can it capture?** An anonymous callable; captures `[=]` by value, `[&]` by reference, `[this]` the enclosing object. (Ch 04)
42. **What is ADL?** Argument-Dependent Lookup: unqualified calls also search the namespaces of the argument types (finds `operator<<`, custom `swap`). (Ch 04)
43. **What does the preprocessor do?** Text substitution before compilation: `#include`, macros, `#if`; produces a TU. (Ch 01/05)
44. **`#define SQUARE(x) x*x`, `SQUARE(3+1)`?** `3+1*3+1 = 7`; textual substitution ignores precedence. Parenthesize or use `constexpr`. (Ch 05)
45. **Why are macros dangerous?** No scope/type, double-evaluation, precedence bugs, debugging pain. (Ch 05)
46. **`constexpr` vs `consteval` vs `constinit`?** May run at compile time / must run at compile time / static var guaranteed constant-init but mutable. (Ch 05)
47. **What does `if constexpr` do?** Selects a branch at compile time and discards (doesn't instantiate) the untaken one — key in templates. (Ch 05)
48. **How to make a header-only global constant safely?** `inline constexpr T k = v;` (C++17). (Ch 05)
49. **What is the static-init-order fiasco and a fix?** Cross-TU global init order is unspecified; fix with `constinit` or Construct-On-First-Use (function-local static). (Ch 05)
50. **What do C++20 modules solve?** Parse-once compilation (faster builds), no macro leakage, order independence, fewer ODR pitfalls. (Ch 01/05)

---

## 7. Top Coding Questions

> Practice writing these from scratch; each compiles with `g++ -std=c++20 -Wall -Wextra -Wpedantic`.

1. **Two-file build by hand.** Write `math.h` (declaration), `math.cpp` (definition), `main.cpp`; build via `-c` then link. *Feel the TU/link boundary.*
2. **Reproduce & fix `undefined reference`.** Omit `math.o` from the link, read the error, fix it.
3. **Reproduce & fix `multiple definition`.** Put a non-inline function in a header, include from 2 TUs; fix with `inline` or move to one `.cpp`.
4. **Safe signed/unsigned comparison.** Compare `int i=-1` and `unsigned u=1` naively and with `std::cmp_less`; explain the difference.
5. **Narrowing detection.** Show `int x{3.14};` is a compile error while `int y = 3.14;` truncates.
6. **`auto`/`decltype` probe.** Use `std::is_same_v` to prove `auto` strips const/ref and `decltype((x))` is `T&`.
7. **Bit toolkit.** Implement `setBit/clearBit/toggleBit/testBit` and `isPowerOfTwo`; verify with `std::has_single_bit`/`std::popcount`.
8. **Integer division/modulo table.** Print `/` and `%` for mixed-sign operands; confirm `(a/b)*b + a%b == a`.
9. **Precedence bug.** Show `x & 1 == 0` vs `(x & 1) == 0` output difference and the `-Wparentheses` warning.
10. **`switch` state machine.** Word-count via `enum class State` + `switch` over a string.
11. **Range-`for` copy vs reference.** Sum `sizeof` of strings via `for (auto s : v)` (slow copy) then `const auto&` (fast).
12. **Parameter passing.** `byValue`, `byRef`, `len(const std::string&)` demonstrating copies vs aliases.
13. **RVO factory.** Return a filled `std::vector` by value from a factory; note no deep copy.
14. **Recursion vs iteration.** Implement `factorial`/`fibonacci` both ways; discuss stack depth.
15. **`constexpr` lookup table.** Build a compile-time `std::array` of squares; `static_assert` entries.
16. **`consteval` literal check.** A `consteval` that computes a compile-time value and rejects runtime args.
17. **`if constexpr` type dispatch.** `describe<T>()` returning different results for integral vs floating types.
18. **Header-only constant.** `inline constexpr` config used from two `.cpp` files; prove it links.
19. **Macro → `constexpr` refactor.** Rewrite `#define SQUARE(x)` and `#define MAX(a,b)` as `constexpr` functions; show single-evaluation.
20. **Conditional compilation.** Print a platform-specific message using `_WIN32`/`__linux__`/`__APPLE__` and dump `__cplusplus`.

---

## 8. Mock Interview Script

> **Format:** 45 minutes, fundamentals round. Read the interviewer lines, answer out loud *before* reading the model answer, then self-score. Simulates a Google/Meta/Bloomberg SDE-II phone screen on foundations.

### Part A — Build model (0:00–0:12)

**Interviewer:** "Walk me through everything that happens when you run `g++ main.cpp -o app` and then `./app`."
**Model answer:** Four stages + load. (1) **Preprocess**: expand `#include`/macros, resolve `#if`, strip comments → one translation unit. (2) **Compile**: TU → assembly, with lexing, parsing, type checking (most errors here), optimization. (3) **Assemble**: assembly → object file (machine code + symbol table + relocations). (4) **Link**: resolve every undefined symbol to exactly one definition across objects/libraries, assign addresses → executable. Then the **OS loader** maps it into memory, the runtime runs global/static constructors, and control jumps to `main`.

**Interviewer:** "You get `undefined reference to foo()`. What is it and how do you fix it?"
**Model answer:** A **linker** error — `foo` was *declared* (so it compiled) but its *definition* was never linked. Fix: compile/link the `.cpp` that defines it, add the right `-l<lib>`, or wrap a C symbol in `extern "C"`. It's never a syntax bug.

**Follow-up:** "Why can you put a function *declaration* in a header but not a non-inline *definition*?"
**Model answer:** The ODR: a non-inline definition in a header gets compiled into every TU that includes it → multiple-definition linker error. Declarations are fine everywhere; put the single definition in one `.cpp`, or mark it `inline`.

### Part B — Types & deduction (0:12–0:22)

**Interviewer:** "Is `int` guaranteed 32 bits? How do you write portable fixed-width code?"
**Model answer:** No — only ≥16 bits and the size ordering are guaranteed; `long` even differs between Win64 (4) and Linux (8). Use `<cstdint>` (`int32_t`, `uint64_t`) and `std::size_t` for sizes/indices.

**Interviewer:** "What does `auto` deduce here: `const int ci = 5; auto a = ci; const auto& r = ci;`?"
**Model answer:** `a` is `int` — `auto` strips top-level const and references (value semantics). `r` is `const int&` because I wrote `const` and `&`. If I wanted a compile-time-preserved type I'd use `decltype(ci)` → `const int`.

**Curveball:** "What's `decltype(ci)` vs `decltype((ci))`?"
**Model answer:** `decltype(ci)` is `const int` (declared type). `decltype((ci))` is `const int&` — the extra parentheses make it an lvalue *expression*, which `decltype` reports as a reference.

**Interviewer:** "Why is `for (unsigned i = v.size() - 1; i >= 0; --i)` a bug?"
**Model answer:** `i` is unsigned, so `i >= 0` is always true → infinite loop; and if `v` is empty, `size()-1` wraps to a huge value → out-of-bounds. Use a signed index, `for (size_t i = v.size(); i-- > 0;)`, or range-`for`.

### Part C — Operators (0:22–0:30)

**Interviewer:** "What does `x & 1 == 0` evaluate to, and what did the author probably mean?"
**Model answer:** `==` binds tighter than `&`, so it's `x & (1==0)` = `x & 0` = `0` always. They meant "is `x` even": `(x & 1) == 0`. Always parenthesize mixed bitwise/comparison expressions.

**Interviewer:** "Give me set/clear/toggle/test for bit `n`, and check if a number is a power of two."
**Model answer:** `x | (1u<<n)`, `x & ~(1u<<n)`, `x ^ (1u<<n)`, `(x>>n)&1u`. Power of two: `x && !(x & (x-1))`, or `std::has_single_bit(x)`. Do this on unsigned types to avoid UB.

**Interviewer:** "Is `i = i++ + ++i;` well-defined?"
**Model answer:** No — it modifies `i` multiple times without sequencing → undefined behavior. Never modify an object more than once (or modify and read it) in a single expression.

### Part D — Functions & flow (0:30–0:38)

**Interviewer:** "This function returns a `std::vector<int>` by value. Is that a performance problem?"
**Model answer:** No. RVO/NRVO usually elide the copy (C++17 guarantees it for prvalues); otherwise it's moved, not deep-copied. Returning by value is idiomatic and cheap — I wouldn't add an out-parameter for "performance."

**Interviewer:** "When do you pass by value, `const&`, `&`, or `*`?"
**Model answer:** By value for small/cheap types (`int`, `string_view`); `const T&` for large read-only objects (avoids copies); `T&` to modify the caller's object; `T*` when the argument is optional (can be `nullptr`) or for C-style APIs.

**Interviewer:** "What does `inline` actually guarantee?"
**Model answer:** Its guaranteed effect is ODR: the function (or variable, C++17) may be defined in multiple TUs and the linker merges them — that's why `inline`/`constexpr`/template code lives in headers. Whether it's literally inlined is the optimizer's decision.

### Part E — Preprocessor & constexpr (0:38–0:45)

**Interviewer:** "`#define SQUARE(x) x*x` — what is `SQUARE(3+1)` and why? How would you fix it?"
**Model answer:** It's `3+1*3+1 = 7` because the preprocessor does blind textual substitution, ignoring precedence. Fix by parenthesizing — `((x)*(x))` — or better, use a `constexpr` function: `constexpr int square(int x){ return x*x; }`, which is typed, scoped, and evaluates its argument exactly once.

**Interviewer:** "Distinguish `const`, `constexpr`, `consteval`, `constinit`."
**Model answer:** `const` = read-only (value may be computed at runtime). `constexpr` = a true compile-time constant/function (also `const`). `consteval` = a function that *must* run at compile time. `constinit` = a static/global guaranteed to be constant-initialized (fixing the static-init-order fiasco) but still mutable at runtime.

**Interviewer:** "Explain the static-initialization-order fiasco and how you'd fix it."
**Model answer:** The initialization order of non-local statics across *different* translation units is unspecified, so one global's dynamic initializer may read another that isn't initialized yet → subtle crashes. Fixes: make the dependency `constinit` (constant-initialized before any dynamic init), or use Construct-On-First-Use (return a function-local `static` by reference, initialized on first call).

**Closing interviewer question:** "One sentence: why C++20 modules over headers?"
**Model answer:** Modules are compiled once and imported (not textually pasted per TU), so builds are faster, macros don't leak across imports, include order stops mattering, and ODR pitfalls shrink.

### Scoring rubric (self-assess)

| Area | Strong (2) | OK (1) | Weak (0) |
|------|-----------|--------|----------|
| Build model | Names 4 stages + load, maps errors to stages | Vague on assemble/link | Confuses compile/link |
| Types | Fixed-width + auto/decltype rules crisp | Minor slips | Assumes fixed sizes |
| Operators | Precedence + bit idioms + UB fluent | Needs hints | Precedence bug unnoticed |
| Functions | RVO + passing + inline/ODR clear | Partial | Fears value returns |
| Preprocessor/constexpr | const-family + fiasco + modules | Some gaps | Only knows `#define` |

**Target to advance to Week 2:** ≥ 8/10 total, with no 0s in "Build model" or "Types."

---

*End of Week 1 Revision. Next week: [Week 2 — Object-Oriented Programming & References](../week-02-oop/README.md).*
