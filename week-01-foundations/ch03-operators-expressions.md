# Chapter 03 — Operators, Expressions & Statements

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 10–20 min | **Importance:** 8/10
>
> **Section:** S1 Programming Fundamentals | **Week:** 1 | **Prerequisites:** [Ch 02 — Variables, Data Types & Type Deduction](ch02-variables-types.md).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Expressions, Statements, Value Categories
   - 4.2 Arithmetic Operators & Integer Division
   - 4.3 Relational & Equality Operators (incl. `<=>`)
   - 4.4 Logical Operators & Short-Circuiting
   - 4.5 Bitwise Operators & Shifts
   - 4.6 Assignment & Compound Assignment
   - 4.7 Increment / Decrement (pre vs post)
   - 4.8 The Conditional (Ternary) Operator
   - 4.9 Comma, `sizeof`, and Other Operators
   - 4.10 Precedence & Associativity
   - 4.11 Implicit Conversions in Expressions
   - 4.12 Casts (the four C++ casts + C cast)
   - 4.13 Sequence Points, Sequencing & Undefined Behavior
   - 4.14 Operator Overloading (overview)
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

- Distinguish **expressions** from **statements**, and classify expressions by **value category** (lvalue, prvalue, xvalue).
- Use every operator category correctly: arithmetic, relational, logical, bitwise, assignment, increment/decrement, ternary, comma.
- Explain **integer division and modulo** rules, including negative operands.
- Explain **short-circuit evaluation** and use it to write safe guards.
- Manipulate bits: masks, set/clear/toggle/test, shifts, and why shifting signed/negative values can be UB.
- State **precedence and associativity** for the common operators and use parentheses to remove ambiguity.
- Choose the correct **C++ cast** (`static_cast`, `const_cast`, `reinterpret_cast`, `dynamic_cast`) and explain why C-style casts are discouraged.
- Explain **sequencing** rules and identify undefined behavior like `i = i++ + ++i`.
- Understand the C++20 **three-way comparison** operator `<=>` (spaceship) at an overview level.

---

## 2. Prerequisites

- **Ch 02** — types, signed/unsigned behavior, implicit conversions, and `auto`/`decltype` (value categories build on this).
- Comfort compiling: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`.
- `dynamic_cast` and operator overloading are only *previewed* here; full treatment in Week 2 (Ch 09, Ch 10).

---

## 3. Intuition & Real-World Analogy

### The problem this solves

A program computes. **Operators** are the verbs of computation — "add," "compare," "and-together-these-bits." **Expressions** combine values and operators to produce new values. **Statements** are the sentences that *do* something (declare, assign, branch, loop). If types (Ch 02) are the nouns, operators are the verbs and expressions are the phrases.

### Analogy: a calculator vs. a recipe

- An **expression** is like a calculation on a calculator: `3 + 4 * 2`. It has a **value** (`11`) and possibly **side effects** (like `x++` also changing `x`).
- A **statement** is like a line in a recipe: "add the flour," "if the dough is dry, add water." It is executed for its effect; it doesn't itself *have* a value.
- **Precedence** is the calculator's built-in rule that multiplication binds tighter than addition — so `3 + 4 * 2` is `3 + (4*2)`, not `(3+4)*2`.

### Why value categories exist

The compiler must know, for every expression, *"does this name a storage location I can take the address of and assign to (an **lvalue**), or is it just a temporary value (an **rvalue**)?"* This distinction powers references, move semantics, and overload resolution (Week 2 & 5). Learning it now makes those advanced topics painless.

---

## 4. Complete Explanation (Theory)

### 4.1 Expressions, Statements, Value Categories

An **expression** is a sequence of operators and operands that computes a value (and may have side effects). A **statement** is a complete unit of execution, usually ending in `;`.

```cpp
a + b            // expression
x = a + b;       // expression statement (the ; makes it a statement)
int y = a + b;   // declaration statement
if (x) f();      // selection statement
```

**Value categories** (C++11 model): every expression is one of three primary categories:

- **lvalue** ("locator value") — names a persistent object with an identity/address. You can take `&` of it and (if non-const) assign to it. Examples: a variable name `x`, `*ptr`, `arr[i]`.
- **prvalue** ("pure rvalue") — a temporary that computes a value with no identity. Examples: `42`, `a + b`, `foo()` returning by value.
- **xvalue** ("expiring value") — an object near the end of its life, "movable." Examples: `std::move(x)`, a function returning `T&&`.

Grouped: **glvalue** = lvalue ∪ xvalue (has identity); **rvalue** = prvalue ∪ xvalue (movable).

```text
                 expression
                /          \
            glvalue       rvalue
            /     \       /     \
        lvalue    xvalue      prvalue
       (named)  (expiring)   (temporary)
```

Why it matters now: **you can only assign to (or bind a non-const lvalue reference to) an lvalue.** `42 = x;` is an error because `42` is a prvalue. This rule explains half of "cannot bind" compiler errors.

### 4.2 Arithmetic Operators & Integer Division

`+  -  *  /  %` and unary `+ -`.

- **`/` on two integers does integer (truncating) division:** `7 / 2 == 3` (fraction discarded, truncates toward zero). `-7 / 2 == -3` (C++11+ truncates toward zero).
- **`%` is the remainder:** `7 % 3 == 1`. For negatives, the sign follows the dividend: `-7 % 3 == -1`, `7 % -3 == 1`. The identity `(a/b)*b + a%b == a` always holds.
- **`%` requires integer operands** — `5.0 % 2` is a compile error; use `std::fmod` for floating point.
- **Division/modulo by zero** is **undefined behavior** for integers (often a crash/SIGFPE); for floating point it yields `inf`/`NaN`.
- Recall from Ch 02: operands smaller than `int` are **promoted to `int`** first; mixed signed/unsigned convert to a common type.

### 4.3 Relational & Equality Operators (incl. `<=>`)

`<  <=  >  >=  ==  !=` yield `bool`. Traps:

- **Never compare floats with `==`** (Ch 02) — rounding.
- **Signed/unsigned comparison** converts signed→unsigned (Ch 02 bug). Use `std::cmp_*`.
- **Chained comparisons don't mean what math means:** `a < b < c` parses as `(a < b) < c` — comparing a `bool` (0/1) to `c`. Almost always a bug.

**C++20 three-way comparison `<=>` ("spaceship")** returns an ordering object, not a bool:

```cpp
#include <compare>
auto r = (a <=> b);   // r < 0 if a<b, ==0 if equal, >0 if a>b
// Types: std::strong_ordering / weak_ordering / partial_ordering
```

Its biggest win: `= default`ing it auto-generates all six relational operators for a class (Ch 10/11). For built-in ints it yields `std::strong_ordering`; for floats `std::partial_ordering` (because of `NaN`).

### 4.4 Logical Operators & Short-Circuiting

`&&` (and), `||` (or), `!` (not) — operate on `bool`, yield `bool`.

**Short-circuit evaluation** is the key behavior:
- `A && B` — if `A` is `false`, `B` is **not evaluated** (result already `false`).
- `A || B` — if `A` is `true`, `B` is **not evaluated**.

This is used for **safe guards**:

```cpp
if (p != nullptr && p->ready())   // p->ready() only runs if p is non-null
if (i < n && arr[i] == target)    // bounds-check before indexing
```

The right side's **side effects may be skipped** — a common source of "why didn't my function get called?" bugs.

### 4.5 Bitwise Operators & Shifts

Operate on the individual bits of integer operands: `&` (AND), `|` (OR), `^` (XOR), `~` (NOT/complement), `<<` (left shift), `>>` (right shift).

Canonical bit manipulations (with a bit position `n`):

```cpp
x |  (1u << n)      // SET bit n
x & ~(1u << n)      // CLEAR bit n
x ^  (1u << n)      // TOGGLE bit n
(x >> n) & 1u       // TEST bit n (0 or 1)
```

Shift facts:
- `x << n` multiplies by `2ⁿ`; `x >> n` divides by `2ⁿ` (for unsigned / non-negative).
- **Shifting by ≥ the type's width is UB** (`int32 << 32` is UB).
- **Shifting a negative signed value left is UB**; right-shift of a negative value is implementation-defined (usually arithmetic, sign-extending). **Do bit tricks on unsigned types.**
- **Don't confuse `&` with `&&` or `|` with `||`** — `1 & 2 == 0` (bitwise) but `1 && 2 == true`.

### 4.6 Assignment & Compound Assignment

`=` assigns and yields the assigned value as an **lvalue** (that's why `a = b = c` works — right associative). Compound forms: `+= -= *= /= %= &= |= ^= <<= >>=`.

`x += y;` is (roughly) `x = x + y;` but evaluates `x` **once** — important when the left side has side effects (e.g., `v[f()] += 1;` calls `f` once).

### 4.7 Increment / Decrement (pre vs post)

- **Pre-increment `++x`**: increments, then yields the **new** value (as an lvalue).
- **Post-increment `x++`**: yields a **copy of the old** value, then increments.

```cpp
int a = 5;
int b = a++;   // b = 5, a = 6
int c = ++a;   // c = 7, a = 7
```

Prefer `++it` for iterators/objects: post-increment must make a copy of the old state, which can cost for non-trivial types. For plain `int` in a `for`-loop, compilers make them identical.

### 4.8 The Conditional (Ternary) Operator

`cond ? A : B` — the only ternary operator. Evaluates `cond`; if true yields `A`, else `B` (only one branch is evaluated — it short-circuits). It's an **expression**, so it can be used where a value is needed:

```cpp
int max = (a > b) ? a : b;
std::cout << (n == 1 ? "item" : "items");
```

`A` and `B` must have a common type. It can be an lvalue if both operands are lvalues of the same type: `(cond ? x : y) = 5;` is legal.

### 4.9 Comma, `sizeof`, and Other Operators

- **Comma operator `,`**: evaluates left, discards it, evaluates right, yields the right. `(a, b)` has value `b`. Rare outside `for`-loop headers. (Not the comma separating function arguments — that's punctuation, not the operator.)
- **`sizeof`**: compile-time size in bytes; `sizeof expr` doesn't evaluate `expr`.
- **`alignof(T)`**: alignment requirement.
- Address-of `&`, dereference `*`, member access `.` / `->`, subscript `[]`, function call `()`, scope `::`, `new`/`delete`, `throw`, and `co_await` (coroutines) are all operators too.

### 4.10 Precedence & Associativity

**Precedence** decides which operator binds tighter (`*` before `+`). **Associativity** decides grouping among equal precedence (`-` is left-associative: `a - b - c == (a-b)-c`; assignment is right-associative: `a = b = c`).

High-to-low (abbreviated, most-tested):

```
::                                        (highest)
++ -- (postfix)  ()  []  .  ->
++ -- (prefix)  + - (unary)  !  ~  *deref  &addr  sizeof  (cast)
*  /  %
+  -
<<  >>
<=>                                       (C++20 three-way)
<  <=  >  >=
==  !=
&
^
|
&&
||
?:  =  +=  -=  ... (assignment, right-assoc)
,                                         (lowest)
```

Notorious precedence bugs:
- `*p++` is `*(p++)` (postfix binds tighter than deref).
- `if (x & 1 == 0)` is `if (x & (1 == 0))` = `x & 0` = 0! `==` binds tighter than `&`. Write `if ((x & 1) == 0)`.
- `a << b + c` is `a << (b + c)` (`+` binds tighter than `<<`).

**When in doubt, parenthesize.** Compilers warn (`-Wparentheses`) on the classic traps.

### 4.11 Implicit Conversions in Expressions

Recap from Ch 02, applied to expressions:
1. **Integral promotion** — `bool/char/short` → `int` before arithmetic.
2. **Usual arithmetic conversions** — bring both operands to a common type (float beats int; wider beats narrower; unsigned can beat signed of same rank).
3. **Boolean conversions** — in conditions, any scalar is compared to zero; nonzero → `true`.
4. **Array-to-pointer decay**, **function-to-pointer decay**.

These conversions cause the signed/unsigned and `int`-division surprises. Turn on `-Wconversion` to see risky ones.

### 4.12 Casts (the four C++ casts + C cast)

A **cast** explicitly converts a value to another type. C++ offers four *named* casts (searchable, intention-revealing, checked):

| Cast | Purpose | Checked? |
|------|---------|----------|
| `static_cast<T>(e)` | "sensible" conversions: numeric, up/down-cast in a known hierarchy, `void*`→`T*`, explicit conversions | compile-time |
| `const_cast<T>(e)` | add/remove `const`/`volatile` only | compile-time |
| `reinterpret_cast<T>(e)` | reinterpret bit pattern (pointer↔integer, unrelated pointer types) — dangerous | none |
| `dynamic_cast<T>(e)` | safe **downcast** in a polymorphic hierarchy; returns `nullptr`/throws on failure | **runtime** (RTTI) |

```cpp
double d = 3.9;
int n = static_cast<int>(d);         // 3 (explicit, clear)
const int ci = 5;
int& r = const_cast<int&>(ci);       // remove const (UB to write if truly const)
auto addr = reinterpret_cast<std::uintptr_t>(&d);  // pointer -> integer
```

**Avoid C-style casts** `(int)x` / `int(x)`: they silently try `static_cast`, then `const_cast`, then `reinterpret_cast` in turn — hiding dangerous conversions and being un-greppable. (Full deep dive: Ch 09.)

### 4.13 Sequence Points, Sequencing & Undefined Behavior

Within a single expression, the compiler may evaluate sub-expressions in **any order** unless the language *sequences* them. Modifying the same object twice, or modifying and reading it, without a sequencing guarantee, is **undefined behavior (UB)**.

Classic UB (do **not** write these):

```cpp
i = i++ + ++i;       // UB: i modified multiple times, unsequenced
a[i] = i++;          // UB (pre-C++11); unsequenced read/modify of i
int x = f() + g();   // f and g may run in ANY order (not UB, but non-deterministic if they share state)
```

C++17 tightened some rules (e.g., the right side of `=` is now sequenced before the left; `a[i]=i++` became defined in some cases), but the safe rule is simple:

> **Don't modify a variable more than once, or modify and read it, in the same expression without an intervening `;`.**

`&&`, `||`, `?:`, and `,` **do** impose left-to-right sequencing (they're the exceptions). Function call *arguments* are **indeterminately sequenced** relative to each other.

### 4.14 Operator Overloading (overview)

For user-defined types, most operators can be **overloaded** to give them meaning (e.g., `+` on a `Vector2D`). This is how `std::string + std::string`, `std::cout << x`, and iterator `++` work. Rules and best practices are covered fully in **Ch 10**; here just know that `a + b` may be a function call `operator+(a, b)` when `a`/`b` are class types.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Expression tree & precedence for `3 + 4 * 2`

```text
        (+)                 evaluate bottom-up:
       /   \                  4 * 2  = 8
     3     (*)                3 + 8  = 11
          /   \
         4     2      because * has HIGHER precedence than +
```

### 5.2 Value categories

```text
   int x = 10;

   x         → lvalue   (named, has address, assignable)
   x + 1     → prvalue  (temporary, no address)
   &x        → prvalue  (the address value) whose target x is an lvalue
   std::move(x) → xvalue (expiring; movable)
   ++x       → lvalue   (yields x itself)
   x++       → prvalue  (yields old value copy)
```

### 5.3 Short-circuit evaluation flow

```text
   if (p != nullptr && p->ready()) { ... }

        p != nullptr ?
          /        \
        false      true
          │          │
     (skip RHS)   evaluate p->ready()
          │          │
        result=    result = p->ready()
        false
```

### 5.4 Bit operations on an 8-bit value (set/clear/toggle bit 2)

```text
   value      = 0b0100 1001   (0x49)
   mask (1<<2)= 0b0000 0100

   SET   v |  mask = 0b0100 1101   (bit2 forced 1)
   CLEAR v & ~mask = 0b0100 1001   (bit2 forced 0; was 0 here)
   TOGGLE v ^ mask = 0b0100 1101   (bit2 flipped 0→1)
   TEST (v>>2)&1   = 0             (bit2 was 0)
```

### 5.5 Bitwise `&` vs logical `&&`

```text
     1 & 2                     1 && 2
   0b01 & 0b10                 (1≠0)=true, (2≠0)=true
   = 0b00 = 0                  true && true = true (1)
   ─────────────────          ─────────────────
   operates on BITS           operates on TRUTH values
```

---

## 6. Syntax Reference

```cpp
// Arithmetic
a + b;  a - b;  a * b;  a / b;  a % b;  -a;  +a;

// Relational / equality / three-way (C++20)
a < b; a <= b; a > b; a >= b; a == b; a != b;
auto ord = a <=> b;   // <compare>

// Logical (short-circuit)
a && b;  a || b;  !a;

// Bitwise / shifts (use UNSIGNED for tricks)
a & b;  a | b;  a ^ b;  ~a;  a << n;  a >> n;

// Assignment / compound
x = y;  x += y;  x -= y;  x *= y;  x /= y;  x %= y;
x &= y; x |= y; x ^= y;  x <<= n; x >>= n;

// Increment / decrement
++x; x++; --x; x--;

// Ternary, comma, sizeof
int m = (a > b) ? a : b;
int z = (a, b);        // z == b
auto sz = sizeof(int); // size_t

// C++ casts (prefer these over (T)x)
static_cast<int>(3.9);
const_cast<int&>(ci);
reinterpret_cast<std::uintptr_t>(ptr);
dynamic_cast<Derived*>(basePtr);   // needs a polymorphic base

// Common bit idioms
x |  (1u << n);   // set
x & ~(1u << n);   // clear
x ^  (1u << n);   // toggle
(x >> n) & 1u;    // test
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Integer division, modulo, and negatives

```cpp
// division.cpp
#include <iostream>
int main() {
    std::cout << 7 / 2   << '\n';   // 3
    std::cout << 7 % 3   << '\n';   // 1
    std::cout << -7 / 2  << '\n';   // -3 (truncates toward zero)
    std::cout << -7 % 3  << '\n';   // -1 (sign of dividend)
    std::cout << 7 % -3  << '\n';   // 1
    std::cout << 7.0 / 2 << '\n';   // 3.5 (double division)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic division.cpp -o division && ./division
```

Expected output:

```text
3
1
-3
-1
1
3.5
```

### Example 2 — Short-circuit evaluation with a visible side effect

```cpp
// shortcircuit.cpp
#include <iostream>

bool loud(const char* name, bool v) {
    std::cout << "eval " << name << ' ';
    return v;
}

int main() {
    std::cout << "AND: ";
    bool r1 = loud("A", false) && loud("B", true);   // B skipped
    std::cout << "=> " << std::boolalpha << r1 << '\n';

    std::cout << "OR:  ";
    bool r2 = loud("C", true) || loud("D", false);    // D skipped
    std::cout << "=> " << r2 << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic shortcircuit.cpp -o shortcircuit && ./shortcircuit
```

Expected output:

```text
AND: eval A => false
OR:  eval C => true
```

`B` and `D` are never evaluated — proof of short-circuiting.

### Example 3 — Bit manipulation toolkit

```cpp
// bits.cpp
#include <iostream>
#include <bitset>
#include <cstdint>

int main() {
    uint8_t x = 0b0100'1001;      // 0x49
    auto show = [](const char* s, uint8_t v){
        std::cout << s << std::bitset<8>(v) << '\n';
    };
    show("start : ", x);
    show("set 2 : ", x |  (1u << 2));
    show("clr 0 : ", x & ~(1u << 0));
    show("tgl 7 : ", x ^  (1u << 7));
    std::cout << "bit 6 = " << ((x >> 6) & 1u) << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic bits.cpp -o bits && ./bits
```

Expected output:

```text
start : 01001001
set 2 : 01001101
clr 0 : 01001000
tgl 7 : 11001001
bit 6 = 1
```

### Example 4 — Precedence trap and the fix

```cpp
// precedence.cpp
#include <iostream>
int main() {
    int x = 6;              // 0b110
    // WRONG: == binds tighter than &  ->  x & (1 == 0)  ->  x & 0  -> 0
    std::cout << (x & 1 == 0) << '\n';     // prints 0
    // RIGHT:
    std::cout << ((x & 1) == 0) << '\n';   // prints 1 (6 is even)
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic precedence.cpp -o precedence && ./precedence
```

Expected output:

```text
0
1
```

(The compiler also emits a `-Wparentheses` warning on the first line — heed it.)

### Example 5 — Pre vs post increment

```cpp
// incr.cpp
#include <iostream>
int main() {
    int a = 5;
    int b = a++;      // b=5, a=6
    int c = ++a;      // c=7, a=7
    std::cout << "a=" << a << " b=" << b << " c=" << c << '\n';
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic incr.cpp -o incr && ./incr
```

Expected output:

```text
a=7 b=5 c=7
```

### Example 6 — C++20 three-way comparison

```cpp
// spaceship.cpp
#include <iostream>
#include <compare>

const char* rel(std::strong_ordering o) {
    if (o < 0) return "less";
    if (o > 0) return "greater";
    return "equal";
}

int main() {
    std::cout << rel(3 <=> 5) << '\n';   // less
    std::cout << rel(5 <=> 5) << '\n';   // equal
    std::cout << rel(9 <=> 5) << '\n';   // greater
    return 0;
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic spaceship.cpp -o spaceship && ./spaceship
```

Expected output:

```text
less
equal
greater
```

---

## 8. Step-by-Step Walkthrough

Let's dissect the infamous `if (x & 1 == 0)` from Example 4, exactly as the compiler parses it.

**Step 1 — Tokenize:** `if`, `(`, `x`, `&`, `1`, `==`, `0`, `)`.

**Step 2 — Apply precedence.** `==` has **higher** precedence than bitwise `&`. So the parser groups `1 == 0` first, not `x & 1`.

**Step 3 — Build the tree:**
```text
        (&)
       /   \
      x    (==)
           /  \
          1    0
```

**Step 4 — Evaluate.** `1 == 0` is `false` = `0`. Then `x & 0` = `0` for any `x`. So the condition is always `false` — the branch never runs, regardless of `x`.

**Step 5 — The programmer's intent** was "is `x` even?" → test the low bit == 0: `(x & 1) == 0`. Parenthesize to force `x & 1` first.

**Step 6 — Compiler help.** With `-Wall`, GCC/Clang emit *"suggest parentheses around comparison in operand of `&`"* — this warning exists *specifically* because this bug is so common. This is why "compile with warnings on" is a recurring commandment in this book.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Comparisons | write all 6 (`==`,`!=`,`<`,`<=`,`>`,`>=`) by hand | `<=>` + `==`; `= default` generates the rest |
| Casts | often C-style `(T)x` | named casts (`static_cast`, …) enforced by style guides |
| Safe int compare | manual sign checks | `std::cmp_less/greater/...` (C++20) |
| `a[i] = i++` | UB | still avoid; some cases defined in C++17 |
| Null | `NULL`/`0` in comparisons | `nullptr` |
| Bit ops helpers | manual | `<bit>`: `std::popcount`, `std::rotl`, `std::has_single_bit` (C++20) |

C++20 `<bit>` niceties:

```cpp
#include <bit>
std::popcount(0b1011u);        // 3 set bits
std::has_single_bit(8u);       // true (power of two)
std::rotl(0b0001u, 1);         // rotate left
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Integer `/` | truncates | truncates | truncates | truncates | `//` truncates; `/` gives float |
| `%` sign | follows dividend | follows dividend | follows dividend | follows dividend | follows **divisor** |
| Chained compare `a<b<c` | `(a<b)<c` (bug) | same | same | compile error (bool not comparable) | **means `a<b and b<c`** |
| Logical short-circuit | `&&` `||` | same | same | `&&` `||` | `and` `or` |
| Bitwise on bool | allowed (`&`/`|`) | allowed | separate `&`/`|` (non-short-circuit) | on ints only | on ints |
| Ternary | `c ? a : b` | same | same | `if c { a } else { b }` (expr) | `a if c else b` |
| Overflow of signed | UB | UB | wraps | panic(debug)/wrap(release) | never (bignum) |
| `<=>` spaceship | yes (C++20) | no | `compareTo` | `Ord`/`cmp` | `__lt__` etc. |

**Big picture:** C++ and C share operator semantics almost exactly (including the `%`-follows-dividend rule and signed-overflow UB). Java matches most but drops unsigned and adds bitwise ops on booleans. Rust forbids nonsensical chained comparisons and turns overflow into a panic. Python is the outlier: `%` follows the divisor's sign, `a<b<c` is real chained comparison, and integers never overflow.

---

## 11. Compiler Behavior & Memory Implications

- **Constant folding:** `3 + 4 * 2` is computed at compile time to `11` — no runtime instructions.
- **Strength reduction:** `x * 2` becomes `x << 1`, `x / 8` (unsigned) becomes `x >> 3`. You rarely need to hand-optimize these.
- **`x % 2` for unsigned** compiles to `x & 1`; signed `%` needs extra instructions to get the sign right — a reason to prefer unsigned for pure bit-math.
- **Short-circuit** compiles to conditional branches; the skipped side generates no evaluation.
- **UB is a license:** because signed overflow is UB, the optimizer may assume `x + 1 > x` is always true and delete "impossible" branches — surprising if you *relied* on overflow. This is why UB isn't just "might crash," it's "the compiler may transform your code in ways that assume it never happens."
- **Casts:** `static_cast` between numerics may emit conversion instructions (e.g., `cvttsd2si` for double→int); `reinterpret_cast` between pointer types usually emits **no** instructions (it just relabels the bits) but risks violating strict aliasing.

---

## 12. Performance Considerations

- **Prefer `++it` over `it++`** for iterators and heavy objects (post must copy the old value). For built-in integers in loops, they're identical after optimization.
- **Bit tricks** (`& mask`, shifts) are among the cheapest CPU operations; use them for flags/sets, but don't obfuscate hot-but-simple code prematurely.
- **Branch cost:** short-circuit and ternary compile to branches; mispredicted branches are expensive on modern CPUs. For tiny, predictable expressions, branchless forms (`std::min`, bit tricks, `[[likely]]`) can help — *measure first*.
- **Integer division/modulo are slow** (10–40+ cycles) compared to add/shift. Replace `/`/`%` by constants when possible (the compiler already does for compile-time constants) and avoid them in hot loops.
- **Avoid unnecessary conversions**: mixing `float`/`double`/`int` in a hot expression inserts conversion instructions each iteration.

---

## 13. Common Mistakes

- **`=` vs `==`:** `if (x = 5)` assigns and is always true. Use `==`; enable `-Wparentheses`/`-Wall`. (Yoda `if (5 == x)` avoids it but hurts readability.)
- **Precedence: `x & 1 == 0`** → `x & (1==0)`. Parenthesize: `(x & 1) == 0`.
- **`*p++`** — this is `*(p++)`; to increment the pointee, write `(*p)++`.
- **Integer division surprise:** `double avg = sum / count;` where both are `int` → integer division, then converted. Cast one: `double(sum) / count`.
- **Modulo/divide by zero** — integer division by zero is UB.
- **Signed shift/UB:** shifting negative or by ≥ width; do bit-work on unsigned.
- **`&`/`|` instead of `&&`/`||`** — loses short-circuiting and evaluates both sides (may crash on a null deref).
- **`a < b < c`** — parses as `(a<b)<c`; write `a < b && b < c`.
- **Comparing floats with `==`.**
- **C-style casts** hiding a `reinterpret_cast`; prefer named casts.
- **Self-modifying expressions** — `i = i++ + ++i;` is UB.
- **Comma vs argument separator confusion** — `f(a, b)` passes two args; `(a, b)` is the comma operator.

---

## 14. Best Practices & Coding Standards

- **Parenthesize** mixed bitwise/comparison/shift expressions; don't rely on memorized precedence for readers (ES.41).
- **Use named casts**, never C-style; and cast as narrowly as possible (ES.48, ES.49).
- **Prefer `++i`** in loops and for iterators (ES.stateless habit).
- **Do bit manipulation on unsigned types** to avoid UB and implementation-defined behavior.
- **Keep expressions free of multiple side effects** on the same object.
- **Use `std::cmp_*`** for mixed-sign comparisons; keep loop counters signed where possible.
- **Use the ternary** for simple value selection, not to cram statements; if a branch has side effects, use `if`.
- **Prefer standard helpers**: `std::min/max`, `<bit>` functions, `std::abs`, `std::fmod` over hand-rolled bit hacks in application code.
- **Enable `-Wall -Wextra -Wconversion -Wsign-conversion -Wshadow`** and fix every warning.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- "What is `-7 % 3` in C++?" — `-1` (sign of dividend); contrast with Python's `2`.
- "Explain short-circuit evaluation and give a safe-guard example." — null check before deref.
- "Set/clear/toggle/test a bit." — the four idioms; expected instantly at systems/embedded companies.
- "What's wrong with `if (x & 1 == 0)`?" — precedence bug.
- "Difference between the four C++ casts?" — and why C-style casts are banned in most style guides.
- "Is `i = i++ + ++i;` defined?" — no, UB; explain sequencing.
- "lvalue vs rvalue?" — foundation for references/move (Week 2/5).
- "What does `<=>` return?" — an ordering, and it can `= default` all comparisons.

**Real industry usage:**

- **Bit manipulation** is everywhere in systems code: permission flags, feature toggles, compression, hashing, graphics, network protocol headers, and competitive programming.
- **Short-circuiting** guards null/bounds checks in virtually every codebase.
- **Named casts** are mandated by Google/LLVM/Core Guidelines; `reinterpret_cast` is flagged in reviews as needing justification.
- **`<=>`** dramatically reduces boilerplate for comparable value types in modern C++20 code.
- **UB awareness** (overflow, shifting, aliasing) is a senior-level differentiator, especially in security- and performance-sensitive teams (HFT, browsers, kernels).

---

## 16. FAQs

**Q: What is `-7 % 3`?**
A: `-1` in C/C++ (the result has the sign of the dividend). Note `(-7/3)*3 + (-7%3) == -7`.

**Q: Why is `1 & 2 == 0` true but `1 && 2` also true — aren't they the same?**
A: No. `&` is bitwise (`0b01 & 0b10 == 0`), `&&` is logical (`true && true == true`). Also precedence bites `1 & 2 == 0`.

**Q: When should I use bitwise vs logical operators?**
A: Bitwise (`&`,`|`,`^`) for manipulating bits/flags; logical (`&&`,`||`) for combining truth conditions (and to get short-circuiting).

**Q: Are `x++` and `++x` different in a `for` loop?**
A: Semantically post- yields the old value, but as a standalone loop step (`for(...; ; ++i)` vs `i++`) they behave the same and optimize identically for `int`. For iterators, prefer `++it`.

**Q: Why avoid C-style casts?**
A: They silently pick among `static/const/reinterpret_cast`, hiding dangerous conversions, and can't be searched for. Named casts state intent and are checked.

**Q: What's an lvalue vs rvalue in one sentence?**
A: An lvalue names a persistent object (has an address, assignable); an rvalue is a temporary value. You can bind non-const lvalue references only to lvalues.

**Q: Is `a[i] = i++;` safe?**
A: Avoid it. It was UB pre-C++17; even where defined now it's confusing. Split into two statements.

**Q: What does the spaceship operator return?**
A: A comparison-category object (`strong_ordering`/`weak_ordering`/`partial_ordering`), comparable to `0`. Defaulting `operator<=>` generates all relational operators.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `7 / 2` in C++ is: A) 3.5 B) 3 C) 4 D) error
2. `-7 % 3` is: A) 2 B) 1 C) -1 D) -2
3. `if (x & 1 == 0)` actually evaluates: A) `(x&1)==0` B) `x & (1==0)` C) `x==0` D) error
4. In `A && B`, `B` is evaluated when `A` is: A) false B) true C) always D) never
5. `*p++` means: A) `(*p)++` B) `*(p++)` C) error D) `++(*p)`
6. Post-increment `x++` yields: A) new value B) old value C) reference D) void
7. Which is an lvalue? A) `42` B) `a + b` C) `x` (a variable) D) `foo()` by value
8. `1 << 3` equals: A) 3 B) 6 C) 8 D) 16
9. Which cast removes `const`? A) static B) reinterpret C) const D) dynamic
10. `a = b = c` works because `=` is: A) left-assoc B) right-assoc C) unary D) commutative
11. `sizeof x` where `x` is `int`: A) evaluates x B) doesn't evaluate x C) is runtime D) error
12. Shifting an `int` by 32 (32-bit int) is: A) 0 B) UB C) unchanged D) 1
13. The ternary `c?a:b` evaluates: A) both a and b B) only the chosen one C) neither D) c twice
14. `std::popcount(0b1011u)` is: A) 2 B) 3 C) 4 D) 11
15. `a < b < c` compares: A) math range B) `(a<b)` then vs c C) error D) c<b<a
16. Which operator does NOT short-circuit? A) `&&` B) `||` C) `&` D) `?:`
17. `x % 0` (integers) is: A) 0 B) x C) UB D) inf
18. `reinterpret_cast` typically emits: A) many instructions B) no/near-zero instructions C) a runtime check D) a copy
19. `dynamic_cast` requires the base to be: A) final B) polymorphic (has virtual) C) abstract D) trivially copyable
20. The comma operator `(a, b)` yields: A) a B) b C) pair D) error

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
int main(){ std::cout << (10 % 3) << (10 / 3); }
```
2.
```cpp
#include <iostream>
int main(){ int a=1; std::cout << (a++ + ++a); }
```
3.
```cpp
#include <iostream>
int main(){ std::cout << (5 & 3) << ' ' << (5 | 3) << ' ' << (5 ^ 3); }
```
4.
```cpp
#include <iostream>
#include <cstdio>
int main(){ std::cout << (true && (std::printf("X"), false)); }
```
5.
```cpp
#include <iostream>
int main(){ std::cout << (1 << 4); }
```
6.
```cpp
#include <iostream>
int main(){ double d = 5 / 2; std::cout << d; }
```
7.
```cpp
#include <iostream>
int main(){ int x=6; std::cout << ((x & 1) == 0); }
```
8.
```cpp
#include <iostream>
int main(){ int a=2,b=3; std::cout << (a,b); }
```
9.
```cpp
#include <iostream>
int main(){ std::cout << (7 > 3 ? "yes" : "no"); }
```
10.
```cpp
#include <iostream>
int main(){ unsigned x=1; std::cout << (x - 2); }
```

### 17.3 Debugging (10)

1. `if (n = 0) ...` never enters. Bug & fix?
2. `double avg = total / count;` (both int) gives wrong average. Fix?
3. `for(int i=0;i<n;i++) mask = mask | 1<<i;` sets wrong bits sometimes. What's the precedence issue?
4. `int y = x >> 33;` on 32-bit int gives garbage. Why?
5. `if (a < b < c)` compiles but logic is wrong. Fix?
6. `char c = 'A'; int code = (int)c; /* want unsigned byte */` occasionally negative. Fix?
7. `int r = 10 % 0;` crashes. Why & how to guard?
8. `if (ptr && ptr->x || fallback())` — precedence unclear; make intent explicit.
9. `x = x++;` gives inconsistent results across compilers. Why?
10. `float f = 1/3; ` yields `0`. Fix to get 0.333?

### 17.4 Coding (10)

1. Write `bool isEven(int)` using a bit test.
2. Write `int setBit(int x, int n)`, `clearBit`, `toggleBit`, `testBit`.
3. Write `int myAbs(int)` without `if` (hint: use branchless bit trick or `std::abs`) and compare.
4. Implement `int gcd(int a,int b)` using `%`.
5. Swap two ints using XOR (and note why the normal swap is better).
6. Count set bits in a `uint32_t` two ways: loop, and `std::popcount`.
7. Write a `clamp(x, lo, hi)` using the ternary.
8. Given flags `enum { A=1, B=2, C=4 }`, write functions to combine and query flags.
9. Show that `static_cast<int>(3.9)` and `(int)3.9` give the same value; prefer the named cast.
10. Write a function that returns `strong_ordering` for two ints using `<=>`.

### 17.5 Advanced Coding (5)

1. Implement `uint32_t reverseBits(uint32_t)` and test with `0x00000001 -> 0x80000000`.
2. Detect whether an unsigned integer is a power of two using `x && !(x & (x-1))`, and compare with `std::has_single_bit`.
3. Write a branchless `min`/`max` for ints using bit tricks and benchmark vs the ternary (note the pitfalls with overflow).
4. Implement fixed-point multiply: multiply two Q16.16 values (`int32_t`) using a 64-bit intermediate and shifts.
5. Write a `constexpr` function that computes `log2` (integer, floor) of a `uint64_t` using shifts, and static_assert several values.

### 17.6 Scenario-Based & Company Questions

1. **(Embedded/Qualcomm)** "Configure a hardware register: set bits 3–5 to `0b101` without disturbing others." Write the mask/shift expression.
2. **(Google)** "Explain UB in `i = i++ + ++i` and why the compiler is allowed to do anything."
3. **(HFT)** "You must avoid integer division in a hot loop that divides by a runtime-constant. Approaches?" (precompute reciprocal / restructure).
4. **(Bloomberg)** "Why is `if (x & FLAG == FLAG)` a bug, and how do you write the flag check correctly?"
5. **(Systems)** "When is `reinterpret_cast` acceptable, and what is strict aliasing?"

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑B, 5‑B, 6‑B, 7‑C, 8‑C, 9‑C, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑C, 17‑C, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. **`13`** — `10%3`=1, `10/3`=3, printed adjacent → `1` then `3`.
2. **UB / unspecified** — `a++ + ++a` modifies `a` twice unsequenced. (Do not rely on any value.)
3. **`1 7 6`** — `5&3`=1, `5|3`=7, `5^3`=6.
4. **`X0`** — `printf("X")` runs (comma operator), value `false`, `true && false`=`0`; prints `X` then `0`.
5. **`16`** — `1<<4`.
6. **`2`** — integer `5/2`=2, converted to double.
7. **`1`** — 6 is even.
8. **`3`** — comma operator yields `b`.
9. **`yes`**.
10. **`4294967295`** — unsigned `1-2` wraps.

**Debugging:**
1. `n = 0` assigns (result 0=false). Use `==`. Enable `-Wparentheses`.
2. Integer division. Cast: `double(total)/count`.
3. `1<<i` is fine here (`<<` higher than `|`), but `mask | 1<<i` groups as `mask | (1<<i)` — correct. The subtle bug is usually forgetting `1u` (use unsigned) or shifting ≥ width; use `mask |= (1u << i)`.
4. Shift ≥ type width (33 ≥ 32) is UB.
5. `(a<b)<c`. Write `a < b && b < c`.
6. Plain `char` may be signed; 'A' is fine but bytes ≥128 go negative. Use `unsigned char`.
7. Integer modulo by zero is UB. Guard `if (count != 0)`.
8. Group explicitly: `if ((ptr && ptr->x) || fallback())`.
9. `x = x++` modifies `x` twice → UB.
10. `1/3` is integer division = 0. Use `1.0/3`.

**Coding (sketches):**
1. `bool isEven(int x){ return (x & 1) == 0; }`
2.
```cpp
int setBit(int x,int n){ return x | (1<<n); }
int clearBit(int x,int n){ return x & ~(1<<n); }
int toggleBit(int x,int n){ return x ^ (1<<n); }
int testBit(int x,int n){ return (x>>n)&1; }
```
3. `int myAbs(int x){ int m = x >> (sizeof(int)*8-1); return (x + m) ^ m; }` — equals `std::abs(x)` for non-INT_MIN.
4. `int gcd(int a,int b){ while(b){ int t=a%b; a=b; b=t; } return a; }`
5. `a^=b; b^=a; a^=b;` (fails if `&a==&b`); prefer `std::swap`.
6. loop: `int c=0; while(x){ c+=x&1u; x>>=1; }` vs `std::popcount(x)`.
7. `auto clamp=[](int x,int lo,int hi){ return x<lo?lo:(x>hi?hi:x); };`
8. `int combine(int a,int b){return a|b;} bool has(int f,int q){return (f&q)==q;}`
9. Both give `3`; prefer `static_cast<int>(3.9)`.
10. `std::strong_ordering cmp(int a,int b){ return a<=>b; }`

**Advanced (sketches):**
1.
```cpp
uint32_t reverseBits(uint32_t x){
    uint32_t r=0;
    for(int i=0;i<32;++i){ r=(r<<1)|(x&1u); x>>=1; }
    return r;
}
// reverseBits(1) == 0x80000000
```
2. `bool isPow2(unsigned x){ return x && !(x & (x-1)); }` matches `std::has_single_bit(x)`.
3. Branchless: `int mn = b ^ ((a ^ b) & -(a < b));` — careful, `a<b` promoted; document overflow caveats.
4. `int32_t mul(int32_t a,int32_t b){ return int32_t((int64_t(a)*b) >> 16); }`
5.
```cpp
constexpr int ilog2(uint64_t x){ int r=0; while(x>>=1) ++r; return r; }
static_assert(ilog2(1)==0 && ilog2(1024)==10);
```

---

## 18. Memory Tricks

- **"Please Excuse My Dear Aunt Sally"** works for math precedence; for C++ remember **"unary → `* / %` → `+ -` → shifts → relational → equality → bit `&` → `^` → `|` → `&&` → `||` → `?:`/assign → comma."**
- **"Bitwise binds LOOSER than comparison"** — that's why `x & 1 == 0` is a trap. Parenthesize the mask test.
- **Set/Clear/Toggle/Test = "OR / AND-NOT / XOR / SHIFT-AND":** `|`, `& ~`, `^`, `>>&1`.
- **"`&&` guards, `&` mangles"** — logical for guarding, bitwise for bits.
- **"Pre gives NEW, Post gives OLD."**
- **"Shift ≥ width = UB; negative shift = UB"** — bit-work on **unsigned**.
- **"`%` takes the DIVIDEND's sign"** (C++), unlike Python (divisor's sign).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Operators are the verbs that turn typed values into new values inside **expressions**; **statements** execute those expressions for effect. Every expression has a **value category** — lvalue (named, assignable), prvalue (temporary), or xvalue (expiring) — which governs what you can assign to and bind references to. Integer `/` truncates and `%` takes the dividend's sign; both are UB on divide-by-zero. Logical `&&`/`||` **short-circuit**, enabling safe null/bounds guards, while bitwise `&`/`|`/`^`/`~`/shifts manipulate individual bits (do it on unsigned types to avoid UB). **Precedence and associativity** silently regroup expressions — the classic `x & 1 == 0` trap — so parenthesize and heed `-Wparentheses`. Prefer the four **named casts** over C-style casts for clarity and safety. Finally, respect **sequencing**: don't modify an object more than once (or modify-and-read) in a single expression, or you invoke undefined behavior. C++20 adds the **spaceship `<=>`** operator to generate comparisons and `<bit>` helpers for common bit operations.

**Pointer-based recap:**
- → **Expression** = computes a value (+ maybe side effects); **statement** = a unit of execution.
- → **Value categories:** lvalue (named/addressable) · prvalue (temporary) · xvalue (expiring/movable). Assign only to lvalues.
- → **`/`** truncates; **`%`** takes dividend's sign; divide/mod by zero = UB.
- → **`&&`/`||` short-circuit** (skip RHS) → use for guards; **`?:`** evaluates only the chosen branch.
- → **Bit idioms:** set `|(1<<n)`, clear `& ~(1<<n)`, toggle `^(1<<n)`, test `(x>>n)&1`. Use **unsigned**; shift < width.
- → **Precedence traps:** `x & 1 == 0` → `x & (1==0)`; `*p++` → `*(p++)`; `a<<b+c` → `a<<(b+c)`. **Parenthesize.**
- → **Casts:** `static_cast` (sane), `const_cast` (const only), `reinterpret_cast` (bits, dangerous), `dynamic_cast` (runtime, polymorphic). Avoid C-style.
- → **Sequencing:** no double-modify / modify+read of one object in one expression → else UB (`i=i++ + ++i`).
- → **C++20:** `<=>` returns an ordering (generates all comparisons); `<bit>` gives `popcount`, `rotl`, `has_single_bit`.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── OPERATORS & EXPRESSIONS CHEAT SHEET ───────────────┐
│ VALUE CATEGORIES:  lvalue(named,addr)  prvalue(temp)  xvalue(expiring)  │
│   assign / bind &  only to LVALUES.  42 = x;  ← error                   │
│                                                                        │
│ ARITHMETIC:  /  truncates (7/2=3).  %  sign = DIVIDEND (-7%3=-1).       │
│              /0 or %0 (int) = UB.  float uses std::fmod.                │
│                                                                        │
│ LOGICAL (short-circuit): A&&B skips B if A false; A||B skips B if true. │
│   guard:  if (p && p->ok())   if (i<n && a[i]==t)                       │
│                                                                        │
│ BITWISE (use UNSIGNED):  &  |  ^  ~  <<  >>                             │
│   set   x |  (1u<<n)     clear x & ~(1u<<n)                             │
│   toggle x ^ (1u<<n)     test (x>>n)&1u                                 │
│   shift ≥ width = UB ;  negative-signed shift = UB                     │
│                                                                        │
│ PRECEDENCE (high→low): unary  * / %  + -  << >>  <=>  < <= > >=  == !=  │
│   &  ^  |  &&  ||  ?: = += ...  ,     (PARENTHESIZE bit+compare!)       │
│   TRAP: x & 1 == 0  →  x & (1==0).  Write (x&1)==0.                     │
│                                                                        │
│ INC/DEC:  ++x = new value ; x++ = old value. Prefer ++it for objects.  │
│ TERNARY:  c ? a : b  (only one branch runs; is an expression).         │
│                                                                        │
│ CASTS:  static_cast(sane) const_cast(const) reinterpret_cast(bits)     │
│         dynamic_cast(runtime, polymorphic).  Avoid (T)x C-style.       │
│                                                                        │
│ SEQUENCING: never modify an object twice / modify+read in one expr.    │
│ C++20: a<=>b → ordering ;  <bit>: popcount, rotl, has_single_bit       │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wparentheses -Wconversion f.cpp   │
└────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *`-7 % 3`* → `-1` (dividend's sign).
- *`x & 1 == 0`* → parses as `x & (1==0)`; use `(x&1)==0`.
- *Short-circuit* → `&&`/`||` skip the RHS; `&`/`|` don't.
- *Bit set/clear/toggle/test* → `|`, `& ~`, `^`, `(>>)&1` on unsigned.
- *`i = i++ + ++i`* → undefined behavior.
- *Four casts* → static / const / reinterpret / dynamic; avoid C-style.

---

*End of Chapter 03. Next: [Chapter 04 — Control Flow, Loops & Functions](ch04-control-flow-functions.md).*
