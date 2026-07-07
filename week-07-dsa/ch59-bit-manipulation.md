# Chapter 59 — Bit Manipulation

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 10–25 min | **Importance:** 8/10
>
> **Section:** S13 Algorithms | **Week:** 7 | **Prerequisites:** [Ch 02 Variables & Data Types](../week-01-foundations/ch02-variables-types.md), [Ch 03 Operators & Expressions](../week-01-foundations/ch03-operators-expressions.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Binary representation & integer types
   - 4.2 Signed integers & two's complement
   - 4.3 The bitwise operators (`& | ^ ~ << >>`)
   - 4.4 The fundamental bit tricks (test/set/clear/toggle)
   - 4.5 XOR — the workhorse
   - 4.6 Power-of-two tricks & `x & (x-1)`
   - 4.7 Counting bits, lowest set bit, masks
   - 4.8 Bitmasks as sets (subset enumeration, bitmask DP)
   - 4.9 C++20 `<bit>` and compiler intrinsics
   - 4.10 Undefined behavior & portability pitfalls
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

- Read and write **binary** and **hexadecimal** and convert to/from decimal.
- Explain **two's complement** and why `-x == ~x + 1`.
- Use all bitwise operators (`&`, `|`, `^`, `~`, `<<`, `>>`) correctly, including their precedence traps.
- Perform the fundamental single-bit operations: **test, set, clear, toggle, extract lowest set bit**.
- Use **XOR** to swap without a temp, find a unique element, and detect differences.
- Recognize and use the classic identities: **`x & (x-1)`** (clear lowest set bit), **`x & -x`** (isolate lowest set bit), **power-of-two test**, and Brian Kernighan's bit-count.
- Use **bitmasks as sets** for subset enumeration and **bitmask DP** (bridge to [Ch 56](ch56-greedy-dp.md)).
- Use C++20 `<bit>` (`std::popcount`, `std::countl_zero`, `std::bit_width`, `std::rotl`) and know the intrinsic equivalents.
- Avoid the **undefined-behavior** traps: shifting by ≥ width, shifting signed negatives, overflow.

---

## 2. Prerequisites

- **Integer types & sizes** (`int`, `unsigned`, `long long`, `uint32_t`) — [Ch 02](../week-01-foundations/ch02-variables-types.md).
- **Operators & precedence** — [Ch 03](../week-01-foundations/ch03-operators-expressions.md). Bitwise operators have surprising precedence.
- **Hexadecimal literals** (`0xFF`) and binary literals (`0b1010`, C++14).

No hardware background is assumed — we build binary from scratch.

---

## 3. Intuition & Real-World Analogy

### The problem bit manipulation solves

Computers store everything as **bits** (0/1). Working directly with bits lets you: pack many boolean flags into a single integer (memory-efficient sets), do arithmetic tricks faster than division/modulo, and solve certain problems in `O(1)` space or with elegant one-liners. In performance-critical code (graphics, crypto, compression, databases, embedded), bit manipulation is everyday work.

### Analogy 1: a row of light switches

Picture 8 light switches in a row; each is on (1) or off (0). A single **byte** is exactly this. Operations become physical:
- **Set bit 3** = flip switch 3 on (leave others).
- **Clear bit 3** = flip switch 3 off.
- **Toggle bit 3** = flip whatever switch 3 currently is.
- **Test bit 3** = look at switch 3.
A **mask** is a stencil that selects which switches an operation touches.

### Analogy 2: XOR as a light toggle / lock

XOR (`^`) with 1 flips a bit; XOR with 0 leaves it. XOR-ing something twice with the same key returns the original (`a ^ k ^ k == a`) — like a reversible light toggle or a one-time-pad cipher. This "apply twice to undo" property is why XOR finds the unique unpaired element in a list where everything else appears twice.

### Analogy 3: odometer rollover (two's complement)

A car odometer that reads 000000 and rolls **backward** shows 999999 — a wrap-around representing "−1" in that fixed-width system. Two's complement is the binary version: in 8 bits, `11111111` is `−1`, `11111110` is `−2`. Fixed width + wrap-around is the whole idea.

---

## 4. Complete Explanation (Theory)

### 4.1 Binary representation & integer types

A non-negative integer in binary is a sum of powers of two. For an 8-bit value, bit `i` has place value `2^i`:

```
bit index:   7   6   5   4   3   2   1   0
place value:128  64  32  16   8   4   2   1
value 0b0010'1101 = 32 + 8 + 4 + 1 = 45
```

**Hexadecimal** groups 4 bits into one digit (`0`–`f`): `0x2D = 0010 1101 = 45`. C++ integer widths: `int` is usually 32-bit, `long long` 64-bit; fixed-width types `uint8_t`/`uint32_t`/`uint64_t` (from `<cstdint>`) make width explicit — **prefer these for bit work.**

### 4.2 Signed integers & two's complement

Signed integers use **two's complement**: the top bit is the **sign bit** (1 = negative), and negation is `~x + 1`. In `n` bits, the range is `[-2^(n-1), 2^(n-1) - 1]`. Key facts:

- `-x == ~x + 1` (flip all bits, add one).
- `~x == -x - 1`.
- There's one more negative than positive (e.g., 8-bit: `-128..127`), so `-INT_MIN` overflows.

**Right-shifting a *negative signed* value is implementation-defined/arithmetic** (usually sign-extends). **Do bit tricks on `unsigned` types** to get well-defined, portable behavior.

### 4.3 The bitwise operators (`& | ^ ~ << >>`)

| Op | Name | Rule | Example (4-bit) |
|----|------|------|-----------------|
| `&` | AND | 1 iff both 1 | `1100 & 1010 = 1000` |
| `\|` | OR | 1 iff either 1 | `1100 \| 1010 = 1110` |
| `^` | XOR | 1 iff bits differ | `1100 ^ 1010 = 0110` |
| `~` | NOT | flip every bit | `~1100 = 0011` (in width) |
| `<<` | left shift | multiply by `2^k` | `0011 << 2 = 1100` |
| `>>` | right shift | divide by `2^k` (unsigned) | `1100 >> 2 = 0011` |

**Precedence trap:** bitwise operators bind **looser** than comparison/arithmetic. `x & 1 == 0` parses as `x & (1 == 0)` = `x & 0` = `0` — a classic bug. **Parenthesize:** `(x & 1) == 0`.

### 4.4 The fundamental bit tricks (test/set/clear/toggle)

For bit position `i` (0-indexed from the least-significant bit), with mask `1u << i`:

| Operation | Expression | Effect |
|-----------|-----------|--------|
| **Test** bit `i` | `(x >> i) & 1` or `x & (1u << i)` | is it set? |
| **Set** bit `i` | `x \|= (1u << i)` | force to 1 |
| **Clear** bit `i` | `x &= ~(1u << i)` | force to 0 |
| **Toggle** bit `i` | `x ^= (1u << i)` | flip |
| **Clear lowest set** | `x & (x - 1)` | remove rightmost 1 |
| **Isolate lowest set** | `x & (-x)` | keep only rightmost 1 |
| **Set all below lowest set** | `x \| (x - 1)` | fill trailing zeros |

Memorize these seven — they cover the vast majority of bit problems.

### 4.5 XOR — the workhorse

XOR properties make it uniquely useful:

- **Identity:** `x ^ 0 = x`.
- **Self-inverse:** `x ^ x = 0`.
- **Commutative & associative:** order doesn't matter.

Consequences:
- **Find the single unpaired number** (all others appear twice): XOR everything → pairs cancel to 0, leaving the unique value. `O(n)` time, `O(1)` space.
- **Swap without a temp:** `a ^= b; b ^= a; a ^= b;` (avoid when `a` and `b` alias).
- **Missing number in `[0..n]`:** XOR all indices and values; the missing one remains.
- **Find two unique numbers** (others in pairs): XOR all → `x^y`; a set bit of that distinguishes the two groups; XOR each group separately.

### 4.6 Power-of-two tricks & `x & (x-1)`

A positive integer is a **power of two** iff it has exactly one set bit. Subtracting 1 flips that bit to 0 and all lower bits to 1, so:

```
x is power of two  <=>  x > 0 && (x & (x - 1)) == 0
```

`x & (x-1)` **clears the lowest set bit** — the basis of Brian Kernighan's popcount (loop runs once per set bit). `x & -x` **isolates the lowest set bit** (useful in Fenwick/BIT trees, [Ch 51](ch51-segment-fenwick-trees.md)).

### 4.7 Counting bits, lowest set bit, masks

- **Population count (popcount)** = number of set bits. Brian Kernighan: `for (c=0; x; x &= x-1) ++c;` runs `O(popcount)` iterations. C++20: `std::popcount(x)`; GCC/Clang: `__builtin_popcount`.
- **Lowest/highest set bit index:** `__builtin_ctz(x)` (count trailing zeros) / `__builtin_clz(x)` (count leading zeros); C++20 `std::countr_zero`/`std::countl_zero`. **Undefined for `x == 0`** — guard it.
- **Common masks:** all ones `~0u`; low `k` bits `(1u << k) - 1`; a range `[l, r]` set = `((1u << (r-l+1)) - 1) << l`.

### 4.8 Bitmasks as sets (subset enumeration, bitmask DP)

An integer's bits can represent a **subset** of up to 32/64 elements: bit `i` set ⇔ element `i` in the set. Set operations become bit ops:

| Set operation | Bit operation |
|---------------|---------------|
| union | `a \| b` |
| intersection | `a & b` |
| difference | `a & ~b` |
| add element `i` | `a \| (1 << i)` |
| remove element `i` | `a & ~(1 << i)` |
| is `i` in set | `(a >> i) & 1` |
| size | `popcount(a)` |
| empty / full | `0` / `(1 << n) - 1` |

**Enumerate all `2^n` subsets:** `for (int m = 0; m < (1 << n); ++m)`. **Enumerate all submasks of `m`:** `for (int s = m; s; s = (s - 1) & m)` — visits every subset of `m`'s set bits. This underpins **bitmask DP** (TSP `dp[mask][i]`, assignment problems, set-cover) covered in [Ch 56](ch56-greedy-dp.md).

### 4.9 C++20 `<bit>` and compiler intrinsics

C++20's `<bit>` header standardizes fast, portable bit operations:

| C++20 `<bit>` | Meaning | GCC/Clang intrinsic |
|---------------|---------|---------------------|
| `std::popcount(x)` | number of set bits | `__builtin_popcount(x)` |
| `std::countl_zero(x)` | leading zeros | `__builtin_clz(x)` |
| `std::countr_zero(x)` | trailing zeros | `__builtin_ctz(x)` |
| `std::bit_width(x)` | bits needed = `floor(log2 x)+1` | — |
| `std::has_single_bit(x)` | is power of two | — |
| `std::rotl/rotr(x, k)` | rotate left/right | — |
| `std::bit_ceil/bit_floor(x)` | round to power of two | — |

These operate on **unsigned** types and are **defined for all inputs** (unlike raw `__builtin_clz(0)` which is UB). Prefer `<bit>` in modern code.

### 4.10 Undefined behavior & portability pitfalls

- **Shift ≥ bit width is UB:** `1 << 32` for 32-bit `int` is undefined. Use `1ull << k` and keep `k < 64`.
- **Left-shifting into/at the sign bit of a signed type** can overflow (UB pre-C++20; well-defined for unsigned always). **Use unsigned.**
- **`1 << 31`** on 32-bit `int` overflows the sign bit → UB; use `1u << 31`.
- **`__builtin_clz(0)` / `__builtin_ctz(0)`** are undefined — guard zero.
- **Right shift of negative signed** is implementation-defined (usually arithmetic). Use unsigned for logical shifts.
- **Assuming `int` is 32 bits** — use `<cstdint>` fixed-width types for portability.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Bit positions and place values

```
 value 45 in 8 bits:
 bit:    7   6   5   4   3   2   1   0
 place: 128  64  32  16   8   4   2   1
 bits:   0   0   1   0   1   1   0   1   = 32+8+4+1 = 45  (0x2D)
```

### 5.2 The operators on 1100 and 1010

```
    1100        1100        1100        ~1100
  & 1010      | 1010      ^ 1010       = 0011
  ------      ------      ------
    1000        1110        0110
   (AND)        (OR)        (XOR)       (NOT, within width)
```

### 5.3 x & (x-1) clears the lowest set bit

```
 x     = 0101 1000   (88)
 x-1   = 0101 0111   (subtract 1: lowest 1 -> 0, trailing 0s -> 1)
 x&(x-1)= 0101 0000   (72)   <- the rightmost 1 of x is gone
Repeat until 0 -> number of iterations = popcount (Kernighan)
```

### 5.4 x & -x isolates the lowest set bit

```
 x     = 0101 1000
 -x    = 1010 1000   (~x + 1)
 x & -x= 0000 1000    <- only the lowest set bit remains (value 8)
```

### 5.5 Power-of-two test

```
 8  = 1000   8-1 = 0111   8 & 7 = 0000  -> power of two (single bit) YES
 12 = 1100  12-1 = 1011  12 & 11= 1000  -> not zero -> NOT a power of two
```

### 5.6 Bitmask as a subset of {0,1,2,3}

```
 mask 1011 (=11) means set {0,1,3}   (bits 0,1,3 are on)
 add element 2:    1011 | (1<<2)=0100 -> 1111  {0,1,2,3}
 remove element 0: 1111 & ~(1<<0)      -> 1110  {1,2,3}
 is 3 in set?      (1110 >> 3)&1 = 1   yes
```

---

## 6. Syntax Reference

```cpp
#include <cstdint>   // uint32_t, uint64_t
#include <bit>       // C++20: popcount, countr_zero, bit_width, rotl, has_single_bit

uint32_t x = 0b0010'1101;   // 45 (digit separators + binary literal, C++14)

// single-bit ops at position i
bool  isSet  = (x >> i) & 1u;
x |=  (1u << i);            // set
x &= ~(1u << i);            // clear
x ^=  (1u << i);            // toggle

// classic identities
bool isPow2   = x && !(x & (x - 1));
uint32_t lowest = x & (-x);         // isolate lowest set bit
uint32_t dropLowest = x & (x - 1);  // clear lowest set bit

// counting (C++20)
int bits    = std::popcount(x);
int trailing= std::countr_zero(x);  // UB-safe (returns width if x==0)
int leading = std::countl_zero(x);
int width   = std::bit_width(x);    // 1+floor(log2 x); 0 for x==0
bool p2     = std::has_single_bit(x);

// intrinsics (GCC/Clang) — guard zero
int bitsGnu = __builtin_popcount(x);
// __builtin_ctz(0) is UB!

// masks
uint32_t lowK = (1u << k) - 1;      // low k bits set
uint32_t all  = ~0u;                // all ones

// subset enumeration
for (int m = 0; m < (1 << n); ++m) { /* every subset */ }
for (int s = m; s; s = (s - 1) & m) { /* every submask of m */ }
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Test/set/clear/toggle a bit

```cpp
// bit_ops.cpp
#include <iostream>
#include <cstdint>

int main() {
    uint32_t x = 0b1010;                 // = 10
    int i = 2;
    std::cout << "bit " << i << " set? " << ((x >> i) & 1u) << '\n';  // 0
    x |=  (1u << i); std::cout << "after set:    " << x << '\n';       // 1110 = 14
    x ^=  (1u << 1); std::cout << "after toggle1:" << x << '\n';       // 1100 = 12
    x &= ~(1u << 3); std::cout << "after clear3: " << x << '\n';       // 0100 = 4
}
```

Expected output:

```text
bit 2 set? 0
after set:    14
after toggle1:12
after clear3: 4
```

### Example 2 — XOR: single unique number & swap without temp

```cpp
// xor_tricks.cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> a = {4, 1, 2, 1, 2};    // every number twice except 4
    int unique = 0;
    for (int x : a) unique ^= x;             // pairs cancel
    std::cout << "unique = " << unique << '\n';   // 4

    int p = 7, q = 12;
    p ^= q; q ^= p; p ^= q;                  // swap without a temporary
    std::cout << "p=" << p << " q=" << q << '\n';  // p=12 q=7
}
```

Expected output:

```text
unique = 4
p=12 q=7
```

### Example 3 — Count set bits (Kernighan, C++20, intrinsic)

```cpp
// popcount.cpp
#include <iostream>
#include <bit>
#include <cstdint>

int kernighan(uint32_t x) {
    int c = 0;
    while (x) { x &= (x - 1); ++c; }         // clears lowest set bit each pass
    return c;
}

int main() {
    uint32_t x = 0b1011'0100;                // 3 set bits... actually count: 1011 0100 -> 4
    std::cout << "kernighan   = " << kernighan(x)      << '\n';
    std::cout << "std::popcount = " << std::popcount(x) << '\n';
    std::cout << "__builtin   = " << __builtin_popcount(x) << '\n';
}
```

Expected output:

```text
kernighan   = 4
std::popcount = 4
__builtin   = 4
```

### Example 4 — Power of two, lowest set bit, bit width

```cpp
// pow2_bits.cpp
#include <iostream>
#include <bit>
#include <cstdint>

int main() {
    for (uint32_t x : {1u, 2u, 3u, 8u, 12u, 16u}) {
        bool p2 = x && !(x & (x - 1));
        std::cout << x << ": pow2=" << std::boolalpha << p2
                  << " lowestSetBit=" << (x & (~x + 1))
                  << " bit_width=" << std::bit_width(x) << '\n';
    }
}
```

Expected output:

```text
1: pow2=true lowestSetBit=1 bit_width=1
2: pow2=true lowestSetBit=2 bit_width=2
3: pow2=false lowestSetBit=1 bit_width=2
8: pow2=true lowestSetBit=8 bit_width=4
12: pow2=false lowestSetBit=4 bit_width=4
16: pow2=true lowestSetBit=16 bit_width=5
```

### Example 5 — Subsets via bitmask enumeration

```cpp
// subsets_bitmask.cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> nums = {1, 2, 3};
    int n = static_cast<int>(nums.size());
    for (int mask = 0; mask < (1 << n); ++mask) {
        std::cout << '{';
        bool first = true;
        for (int i = 0; i < n; ++i)
            if (mask & (1 << i)) { std::cout << (first ? "" : ",") << nums[i]; first = false; }
        std::cout << "}\n";
    }
}
```

Expected output:

```text
{}
{1}
{2}
{1,2}
{3}
{1,3}
{2,3}
{1,2,3}
```

### Example 6 — Missing number and two unique numbers

```cpp
// missing_two_unique.cpp
#include <iostream>
#include <vector>

int missingNumber(const std::vector<int>& a) {   // values 0..n with one missing
    int x = static_cast<int>(a.size());           // start with n
    for (int i = 0; i < static_cast<int>(a.size()); ++i) x ^= i ^ a[i];
    return x;
}

int main() {
    std::cout << "missing = " << missingNumber({0,1,3,4}) << '\n';   // 2

    // two numbers appear once, all others twice
    std::vector<int> b = {1, 2, 1, 3, 2, 5};
    int xorAll = 0; for (int v : b) xorAll ^= v;   // = 3 ^ 5
    int diff = xorAll & (-xorAll);                 // a bit where 3,5 differ
    int p = 0, q = 0;
    for (int v : b) { if (v & diff) p ^= v; else q ^= v; }
    std::cout << "two uniques = " << p << ' ' << q << '\n';   // 3 5 (order may vary)
}
```

Expected output:

```text
missing = 2
two uniques = 3 5
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 6's "two unique numbers"** on `b = {1, 2, 1, 3, 2, 5}` where `3` and `5` appear once and everything else twice.

**Phase 1 — XOR everything.** Pairs cancel (`x ^ x = 0`), leaving `3 ^ 5`:

```
1^2^1^3^2^5
= (1^1) ^ (2^2) ^ 3 ^ 5
= 0 ^ 0 ^ 3 ^ 5
= 3 ^ 5
3 = 011
5 = 101
3^5 = 110   (binary)  = 6
```

So `xorAll = 6 = 110b`. This equals `a ^ b` for the two unknowns, but we can't separate them yet.

**Phase 2 — isolate a distinguishing bit.** `diff = xorAll & (-xorAll)` isolates the **lowest set bit** of `6`:

```
xorAll  = 0000 0110
-xorAll = 1111 1010   (~6 + 1)
diff    = 0000 0010   = 2   (the lowest bit where 3 and 5 differ)
```

Because `3` and `5` differ in this bit, one of them has it set and the other doesn't. Bit value 2 (`010`): `3 = 011` has it **set**; `5 = 101` has it **clear**.

**Phase 3 — partition and XOR each group.** Split all elements by whether they have `diff` set; within each group, the duplicate pairs still cancel, leaving one unique per group:

```
have diff (bit 1 set):  1(001? no)  2(010 yes) 1(no) 3(011 yes) 2(yes) 5(no)
  -> group A = {2, 3, 2} -> 2^3^2 = 3
  -> group B = {1, 1, 5} -> 1^1^5 = 5
result: p = 3, q = 5
```

Each duplicate lands in the *same* group as its twin (identical bits), so it cancels; the two uniques land in different groups (they differ in `diff`). Total work is two linear passes → **`O(n)` time, `O(1)` space** — impossible to beat with sorting or hashing on the space axis. This is a canonical demonstration of XOR's cancellation power plus the `x & -x` lowest-bit trick.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03/11) | Modern (C++17/20) |
|--------|----------------------|-------------------|
| popcount | `__builtin_popcount` (non-portable) or manual loop | **`std::popcount`** (`<bit>`, portable) |
| leading/trailing zeros | `__builtin_clz/ctz` (UB at 0) | **`std::countl_zero/countr_zero`** (defined at 0) |
| power-of-two test | `x && !(x&(x-1))` | **`std::has_single_bit(x)`** |
| binary literals | not available (<C++14) | `0b1010` (C++14), digit separators `0b1010'1100` |
| rotate | hand-rolled (UB risk) | **`std::rotl/rotr`** |
| fixed-width types | `<stdint.h>` | `<cstdint>` (`uint32_t`, …) |
| bit set container | `std::bitset` | same, plus `<bit>` free functions |

Modern portable idioms:

```cpp
#include <bit>
bool p2   = std::has_single_bit(x);   // was x && !(x&(x-1))
int  bits = std::popcount(x);         // was __builtin_popcount(x)
uint32_t r = std::rotl(x, 3);         // rotate left by 3, no UB
```

`std::bitset<N>` is the go-to when you want a *named, sized* set of flags with `.count()`, `.test()`, `.set()`, `.flip()`, and `<<`/`>>` — safer than raw integer masks for fixed-size flag collections.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Bitwise ops | `& \| ^ ~ << >>` | same | same (+ `>>>` unsigned shift) | same | same |
| Unsigned shift | `>>` on unsigned | on unsigned | **`>>>`** (logical), `>>` arithmetic | on unsigned | ints are arbitrary precision |
| popcount | `std::popcount` (C++20) | `__builtin_popcount` | `Integer.bitCount` | `u32::count_ones` | `int.bit_count()` (3.10+) / `bin(x).count('1')` |
| leading zeros | `std::countl_zero` | `__builtin_clz` | `Integer.numberOfLeadingZeros` | `u32::leading_zeros` | manual |
| fixed width | `uint32_t` | `uint32_t` | primitives fixed by spec | `u8/u16/u32/u64` | none (bignum) |
| overflow on shift | UB if ≥ width | UB | masks shift amount (mod 32/64) | panics in debug / wraps | no overflow (bignum) |

**Big picture:** the operators are near-universal. Key differences: Java has a distinct **logical right shift `>>>`** because all its integers are signed; Java/Rust **mask the shift amount** (shifting by 32 wraps to 0) whereas C/C++ leave it **undefined**; Python integers are arbitrary-precision so there's no fixed width or overflow (and `~x == -x-1` still holds mathematically). Always use **unsigned, fixed-width** types in C++ for portable bit code.

---

## 11. Compiler Behavior & Memory Implications

- **Single-cycle hardware.** `&`, `|`, `^`, `~`, and shifts are single (or few) CPU instructions. `std::popcount` compiles to the `POPCNT` instruction on modern x86 (with `-mpopcnt`/`-march=native`); `countl_zero`/`countr_zero` map to `LZCNT`/`TZCNT` (or `BSR`/`BSF`).
- **`x * 2` vs `x << 1`.** Compilers already turn multiplication/division by constants into shifts and multiplies where beneficial — don't hand-obfuscate; write clear code and let `-O2` optimize. Bit tricks matter when they express something the compiler *can't* infer (e.g., branchless algorithms).
- **`std::bitset<N>`** stores `N` bits packed into words (`ceil(N/64)` `uint64_t`s) — 64× denser than `vector<bool>`-of-`char` and often faster for set operations, but is fixed-size at compile time.
- **Branchless code.** Bit tricks let you avoid branches (e.g., `int min = b ^ ((a ^ b) & -(a < b))`), which can help in tight loops by avoiding branch mispredictions — but measure; modern branch predictors are excellent.
- **Alignment/endianness** matter when reinterpreting bytes (`std::bit_cast`, C++20) — bit *values* are endianness-independent, but byte *order in memory* is not.

### `std::bitset` example

```cpp
#include <bitset>
#include <iostream>
int main() {
    std::bitset<8> b{0b1011'0100};
    std::cout << b << " count=" << b.count() << " bit2=" << b.test(2) << '\n';
    b.set(0); b.flip(7);
    std::cout << b << '\n';
}
```

### 4.x note: intrinsics vs `<bit>`

Prefer `<bit>` (portable, UB-safe at 0). Reserve `__builtin_*` for pre-C++20 code, and always guard `__builtin_ctz(0)`/`clz(0)`.

---

## 12. Performance Considerations

- **`std::popcount` / intrinsics** beat manual loops when hardware `POPCNT` exists (`O(1)` vs `O(popcount)`); Kernighan's loop is still great when the value is sparse (few set bits) or the instruction isn't available.
- **Bitmask sets** are extremely cache-friendly: an entire subset of ≤64 elements fits in one register/word; set union/intersection/difference are single instructions vs `O(n)` for `std::set`.
- **`std::bitset`** for large fixed flag arrays: word-parallel `&`/`|`/`^`/`count` process 64 bits per instruction — huge speedups for sieves, reachability bitsets, and DP-over-subsets.
- **Avoid `%` and `/` with power-of-two constants:** `x % 8 == x & 7`, `x / 8 == x >> 3` (for unsigned) — but compilers do this automatically; write clearly.
- **Branchless tricks** can win in hot inner loops (min/max, conditional set) by dodging mispredictions; always benchmark.
- **Bitmask DP** (`dp[mask][i]`) trades exponential state (`2^n`) for polynomial-in-states time — feasible only for `n ≤ ~20`.

---

## 13. Common Mistakes

- **Precedence:** `x & 1 == 0` means `x & (1 == 0)`. Always parenthesize: `(x & 1) == 0`.
- **Shifting by ≥ type width** (`1 << 32` for 32-bit `int`) → **UB**. Use `1ull << k`.
- **`1 << 31` on signed `int`** overflows the sign bit → UB. Use `1u << 31` / `1ull << 31`.
- **Bit tricks on signed types** — right-shift of negatives and left-shift into the sign bit are non-portable/UB. **Use `unsigned`/`uint32_t`/`uint64_t`.**
- **`__builtin_ctz(0)` / `__builtin_clz(0)`** are undefined — guard zero or use `<bit>` functions.
- **Assuming `int` is 32 bits** — use fixed-width types for portable masks.
- **XOR swap with aliasing** — `swap(a[i], a[i])` via XOR zeroes the value. Prefer `std::swap`.
- **Off-by-one in masks** — low `k` bits is `(1u << k) - 1`, not `1u << k`.
- **Forgetting `x > 0`** in the power-of-two test — `0 & (0-1) == 0` would falsely report 0 as a power of two.
- **Signed overflow in `-x`** for `INT_MIN` — `-INT_MIN` overflows; use unsigned for `x & -x`.

---

## 14. Best Practices & Coding Standards

- **Use unsigned, fixed-width types** (`uint32_t`, `uint64_t`) for all bit manipulation.
- **Parenthesize** bitwise expressions mixed with comparisons/arithmetic.
- **Prefer C++20 `<bit>`** (`std::popcount`, `std::has_single_bit`, `std::countr_zero`, `std::rotl`) over intrinsics for portability and UB-safety.
- **Use `std::bitset`** for named, fixed-size flag sets — clearer and safer than raw masks.
- **Name your masks/flags** with `enum` constants rather than magic `1 << 3`.
- **Guard zero** before `ctz`/`clz`/intrinsics.
- **Don't micro-obfuscate** arithmetic into shifts for "speed" — the compiler already does it; write readable code.
- **Comment the intent** of nonobvious tricks (`// clear lowest set bit`).
- **Core Guidelines:** ES.101/ES.102 (use unsigned for bit manipulation), avoid UB (shifts, overflow), prefer standard library facilities.
- Validate with `-Wall -Wextra -Wpedantic` and `-fsanitize=undefined` to catch shift/overflow UB.

Named flags with an enum:

```cpp
enum Perm : uint32_t { Read = 1u << 0, Write = 1u << 1, Exec = 1u << 2 };
uint32_t p = Read | Write;
bool canWrite = p & Write;
p &= ~Write;                 // revoke write
```

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"Count the set bits in an integer."* — Kernighan and/or `std::popcount`; complexity.
- *"Find the single number (others appear twice / thrice)."* — XOR for twice; bit-count-mod-3 or two-mask automaton for thrice.
- *"Is this a power of two?"* — `x > 0 && (x & (x-1)) == 0`.
- *"Reverse the bits of a 32-bit integer."* — shift/mask, or divide-and-conquer swap of bit groups.
- *"Generate all subsets."* — bitmask enumeration.
- *"Swap without a temp / add without `+`."* — XOR swap; addition via XOR (sum) + AND-shift (carry).
- *"Explain two's complement / why `-x = ~x+1`."* — foundational systems knowledge.
- *Bitmask DP* (TSP, assignment) for harder rounds.

**Real industry usage:** flags & permissions (file modes `rwx`, feature toggles) pack booleans into ints; **networking** uses bitmasks for IP subnets/netmasks and TCP flags; **graphics** uses bit packing for colors (RGBA in 32 bits) and shaders; **compression** (Huffman, run-length) and **crypto** are built on XOR/shift/rotate; **databases** use bitmap indexes for fast set operations over rows; **operating systems** use bitmaps for free-page/inode allocation; **hashing** and **Bloom filters** rely on bit arrays; **chess/board-game engines** use 64-bit "bitboards." Bit tricks are the native language of performance-critical and systems code.

---

## 16. FAQs

**Q: Why use `unsigned` for bit manipulation?**
A: Signed types have undefined/implementation-defined behavior for left-shifting into the sign bit and right-shifting negatives. Unsigned arithmetic is well-defined (modular), making bit tricks portable.

**Q: What does `x & (x-1)` do, and `x & -x`?**
A: `x & (x-1)` clears the lowest set bit (used in Kernighan's popcount). `x & -x` isolates the lowest set bit (used in Fenwick trees).

**Q: How do I test for a power of two?**
A: `x > 0 && (x & (x - 1)) == 0` — exactly one set bit. Or C++20 `std::has_single_bit(x)`.

**Q: Why is `x & 1 == 0` buggy?**
A: `==` has higher precedence than `&`, so it parses as `x & (1 == 0)` = `x & 0` = 0. Write `(x & 1) == 0`.

**Q: Is `1 << 31` safe?**
A: Not on a 32-bit signed `int` — it overflows the sign bit (UB). Use `1u << 31` or `1ull << 31`.

**Q: How does XOR find the unique element?**
A: `x ^ x = 0` and XOR is commutative/associative, so every duplicated value cancels to 0, leaving only the unpaired value.

**Q: `std::popcount` vs `__builtin_popcount`?**
A: `std::popcount` (C++20, `<bit>`) is standard, portable, and works on any unsigned type; `__builtin_popcount` is a GCC/Clang extension. Prefer the standard one.

**Q: What's the difference between `>>` in C++ and `>>>` in Java?**
A: Java's `>>>` is a *logical* right shift (fills with 0) for its always-signed integers; `>>` is arithmetic (sign-extends). In C++, `>>` on an **unsigned** type is already logical, and on signed is implementation-defined — hence use unsigned.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `0b1100 & 0b1010` = : A) 1110 B) 1000 C) 0110 D) 0100
2. `0b1100 | 0b1010` = : A) 1110 B) 1000 C) 0110 D) 0100
3. `0b1100 ^ 0b1010` = : A) 1110 B) 1000 C) 0110 D) 0100
4. `x & (x-1)` : A) sets lowest bit B) clears lowest set bit C) isolates lowest bit D) toggles all
5. `x & -x` : A) clears lowest set bit B) isolates lowest set bit C) negates D) counts bits
6. Power-of-two test: A) `x&(x+1)==0` B) `x>0 && (x&(x-1))==0` C) `x%2==0` D) `x^1==0`
7. `x & 1 == 0` evaluates as: A) `(x&1)==0` B) `x & (1==0)` C) compile error D) `x==0`
8. Two's complement of `x`: A) `~x` B) `~x+1` C) `x+1` D) `-~x`
9. Number of set bits is called: A) parity B) popcount C) width D) mask
10. `std::popcount` requires: A) signed int B) unsigned type C) float D) bitset
11. `1 << 31` on 32-bit signed int is: A) fine B) UB (sign-bit overflow) C) always 0 D) negative and defined
12. Toggle bit i: A) `x|=(1<<i)` B) `x&=~(1<<i)` C) `x^=(1<<i)` D) `x>>i`
13. Clear bit i: A) `x|=(1<<i)` B) `x&=~(1<<i)` C) `x^=(1<<i)` D) `x<<i`
14. XOR of a number with itself: A) 1 B) the number C) 0 D) -1
15. Low k bits mask: A) `1<<k` B) `(1<<k)-1` C) `~(1<<k)` D) `1<<(k-1)`
16. `__builtin_ctz(0)` is: A) 32 B) 0 C) undefined D) -1
17. Enumerate all subsets of n elements: A) `for m in 0..n` B) `for m in 0..(1<<n)` C) `for m in 1..n²` D) `for m in 0..2n`
18. Set union of bitmasks a,b: A) `a&b` B) `a|b` C) `a^b` D) `a&~b`
19. `x >> 3` for unsigned x equals: A) `x*8` B) `x/8` C) `x%8` D) `x-3`
20. Right shift of a negative signed int is: A) always logical B) always arithmetic C) implementation-defined D) UB

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
int main(){ std::cout << (0b1010 & 0b0110); }
```
2.
```cpp
#include <iostream>
int main(){ std::cout << (5 ^ 3); }
```
3.
```cpp
#include <iostream>
int main(){ int x=12; std::cout << (x & (x-1)); }
```
4.
```cpp
#include <iostream>
int main(){ int x=12; std::cout << (x & -x); }
```
5.
```cpp
#include <iostream>
#include <bit>
int main(){ std::cout << std::popcount(255u); }
```
6.
```cpp
#include <iostream>
int main(){ std::cout << (1u << 4); }
```
7.
```cpp
#include <iostream>
int main(){ int a=0; for(int x:{7,3,7,3,9}) a^=x; std::cout<<a; }
```
8.
```cpp
#include <iostream>
int main(){ int x=6; bool p=x&&!(x&(x-1)); std::cout<<std::boolalpha<<p; }
```
9.
```cpp
#include <iostream>
int main(){ std::cout << ((0b1011 >> 1) & 1); }
```
10.
```cpp
#include <iostream>
int main(){ unsigned x=0b1010; x|=(1u<<0); std::cout<<x; }
```

### 17.3 Debugging (10)

1.
```cpp
if(x & 1 == 0) even();   // never triggers
```
2.
```cpp
int mask = 1 << 31;      // want top bit of 32-bit unsigned
```
3.
```cpp
int lowbit = x & -x;     // x is signed and may be INT_MIN
```
4.
```cpp
int c = __builtin_ctz(x); // x could be 0
```
5.
```cpp
bool p2 = (x & (x-1)) == 0;  // reports 0 as power of two
```
6.
```cpp
unsigned m = (1u << k);   // want low k bits set
```
7.
```cpp
int y = x << 40;          // x is 32-bit int
```
8.
```cpp
// swap via xor
a ^= b; b ^= a; a ^= b;   // called as swapXor(v[i], v[i])
```
9.
```cpp
int r = x >> 2;           // x negative, expected logical shift
```
10.
```cpp
// count bits but infinite loop
while(x) { c++; x &= x; } // never clears bits
```

### 17.4 Coding (10)

1. Count set bits using Brian Kernighan's method.
2. Check if a number is a power of two (no loops).
3. Find the single number where every other element appears twice (XOR).
4. Reverse the bits of a 32-bit unsigned integer.
5. Determine if the i-th bit is set; then set, clear, and toggle it.
6. Swap two integers without a temporary variable.
7. Compute `x % 2^k` and `x / 2^k` using bit operations (unsigned).
8. Count the number of bits that differ between two integers (Hamming distance).
9. Generate all subsets of an array using bitmask enumeration.
10. Find the two elements that appear once while all others appear twice.

### 17.5 Advanced Coding (5)

1. Single number II: every element appears three times except one — find it (bit-count mod 3, or a two-mask automaton), `O(n)` time `O(1)` space.
2. Add two integers without using `+` or `-` (XOR for sum, AND+shift for carry).
3. Count bits for every number from 0 to n in `O(n)` using DP (`dp[i] = dp[i >> 1] + (i & 1)`).
4. Enumerate all submasks of a mask and use it to solve a small set-cover / assignment via bitmask DP.
5. Implement `std::bitset`-style operations (set/reset/flip/count) on a fixed-size array of `uint64_t` words.

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Given `n`, count how many integers in `[0,n]` have no two adjacent set bits." *Expected: bit DP / Fibonacci-like counting.*
2. **(Amazon)** "Design a permission system using bit flags; support grant/revoke/check." *Expected: enum flags + `|`, `&~`, `&`.*
3. **(Meta)** "Find the majority bit-pattern element / single number II." *Expected: bit-count mod 3.*
4. **(Microsoft)** "Reverse bits / count bits for a range." *Expected: mask-swap reverse; DP bit count.*
5. **(NVIDIA/Qualcomm)** "Pack RGBA color into a 32-bit int and extract channels." *Expected: shifts + masks per 8-bit channel.*
6. **(Bloomberg)** "Represent a small set of items and compute unions/intersections fast." *Expected: bitmask sets, `popcount` for size.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑A, 3‑C, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑C, 13‑B, 14‑C, 15‑B, 16‑C, 17‑B, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. `2` (`1010 & 0110 = 0010`).
2. `6` (`101 ^ 011 = 110`).
3. `8` (`12 & 11 = 1100 & 1011 = 1000`).
4. `4` (`12 & -12`: lowest set bit of 1100 is 100 = 4).
5. `8` (255 = `11111111`, 8 set bits).
6. `16` (`1 << 4`).
7. `9` (7^7=0, 3^3=0, leaves 9).
8. `false` (6 = `110`, two set bits, not a power of two).
9. `1` (`1011 >> 1 = 101`, `& 1 = 1`).
10. `11` (`1010 | 0001 = 1011` = 11).

**Debugging:**
1. Precedence: `1 == 0` evaluates first. Write `if((x & 1) == 0)`.
2. `1 << 31` on signed `int` is UB. Use `1u << 31` (and store in `unsigned`).
3. `-x` for `INT_MIN` overflows (UB). Use `unsigned`: `unsigned lowbit = x & (~x + 1)`.
4. `__builtin_ctz(0)` is UB. Guard `if(x) ...` or use `std::countr_zero` (defined at 0).
5. Missing `x > 0` (or `x != 0`): `0 & -1 == 0` falsely passes. Use `x && !(x&(x-1))`.
6. `(1u << k)` sets only bit k. Low k bits = `(1u << k) - 1`.
7. Shifting a 32-bit `int` by 40 (≥ width) is UB. Use a 64-bit type and shift < 64.
8. XOR swap with aliasing (`a` and `b` the same object) zeroes it. Use `std::swap` or guard `if(&a != &b)`.
9. `>>` on a negative signed int is implementation-defined (usually arithmetic). Use `unsigned` for a logical shift.
10. `x &= x` never changes `x` → infinite loop. Use `x &= (x - 1)` to clear the lowest set bit.

**Coding (reference sketches):**
1. `int c=0; while(x){ x&=x-1; ++c; } return c;`
2. `return x>0 && (x&(x-1))==0;`
3. `int r=0; for(int v:a) r^=v; return r;`
4. `uint32_t r=0; for(int i=0;i<32;++i){ r=(r<<1)|(x&1); x>>=1; } return r;`
5. test `(x>>i)&1`; set `x|=(1u<<i)`; clear `x&=~(1u<<i)`; toggle `x^=(1u<<i)`.
6. `a^=b; b^=a; a^=b;` (guard aliasing).
7. `x % (1u<<k) == x & ((1u<<k)-1)`; `x / (1u<<k) == x >> k` (unsigned).
8. `return std::popcount(a ^ b);`
9. `for(int m=0;m<(1<<n);++m){ for(i) if(m&(1<<i)) use a[i]; }`
10. XOR all → `d`; `bit = d & -d`; partition by `bit`, XOR each group (see §8).

**Advanced (sketches):**
1. For each of 32 bit positions, count set bits across all numbers mod 3; bits with remainder 1 form the answer. Or maintain `ones`/`twos` masks with the classic automaton: `ones = (ones ^ x) & ~twos; twos = (twos ^ x) & ~ones;`.
2. `while(b){ carry=(a&b)<<1; a=a^b; b=carry; } return a;` (use unsigned to avoid UB).
3. `dp[0]=0; for(i=1..n) dp[i]=dp[i>>1]+(i&1);`
4. `for(int s=m; s; s=(s-1)&m)` visits submasks; combine with `dp[mask]` transitions to cover the full set at minimum cost.
5. Word index `i/64`, bit `i%64`; set `w[i>>6] |= (1ull<<(i&63))`; count = sum of `popcount` over words.

---

## 18. Memory Tricks

- **"AND masks OFF, OR turns ON, XOR FLIPS, NOT inverts."**
- **"Set = OR, Clear = AND-NOT, Toggle = XOR, Test = shift-AND-1."**
- **`x & (x-1)` = "kill the lowest 1"; `x & -x` = "keep only the lowest 1."**
- **Power of two: "one bit only" → `x & (x-1) == 0` (and `x>0`).**
- **XOR: "same cancels (x^x=0), zero is identity (x^0=x)."**
- **Precedence: "bitwise is weak — always parenthesize with `==`."**
- **Two's complement: "flip and add one" (`-x = ~x + 1`).**
- **Bitmask set: `|`=union, `&`=intersect, `&~`=difference, `1<<i`=singleton.**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Integers are bit patterns; signed values use two's complement (`-x = ~x + 1`). The six bitwise operators (`& | ^ ~ << >>`) manipulate those bits, but their loose precedence relative to `==` is a common bug source — parenthesize. The single-bit toolkit (test/set/clear/toggle via `1u << i`) plus the identities `x & (x-1)` (clear lowest set bit) and `x & -x` (isolate lowest set bit) solve most bit problems. XOR is the workhorse: self-inverse and commutative, it finds unique elements, detects differences, and swaps without a temporary. A power of two has exactly one set bit. Integers double as **sets** via bitmasks — union/intersection/difference become `| & &~`, subsets enumerate with `for(m=0;m<(1<<n);++m)`, and submasks with `(s-1)&m` — the foundation of bitmask DP. C++20's `<bit>` header (`std::popcount`, `has_single_bit`, `countr_zero`, `rotl`) provides portable, UB-safe versions of the old compiler intrinsics. Always use unsigned, fixed-width types and avoid the UB traps: shifting by ≥ width, `1 << 31` on signed int, and `ctz/clz(0)`.

**Pointer-based recap:**
- → **Bits & two's complement:** `-x = ~x + 1`; use **unsigned/fixed-width** types.
- → **Operators:** `&` (AND/mask off), `|` (OR/set), `^` (XOR/flip), `~` (NOT), `<<`/`>>` (×/÷ by 2^k).
- → **Precedence trap:** `(x & 1) == 0`, never `x & 1 == 0`.
- → **Single-bit ops:** test `(x>>i)&1`, set `x|=1<<i`, clear `x&=~(1<<i)`, toggle `x^=1<<i`.
- → **Identities:** `x & (x-1)` clears lowest set bit; `x & -x` isolates it.
- → **Power of two:** `x > 0 && (x & (x-1)) == 0`.
- → **XOR:** `x^x=0`, `x^0=x` → unique element, missing number, swap-no-temp.
- → **Bitmask sets:** `|`,`&`,`&~`; subsets `for(m<1<<n)`, submasks `(s-1)&m` → bitmask DP.
- → **C++20 `<bit>`:** `popcount`, `has_single_bit`, `countl/r_zero`, `bit_width`, `rotl` (portable, UB-safe).
- → **UB traps:** shift ≥ width, `1<<31` signed, `ctz/clz(0)`.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────────────── BIT MANIPULATION CHEAT SHEET ──────────────────────────────┐
│ OPERATORS  & AND  | OR  ^ XOR  ~ NOT  << left(×2^k)  >> right(÷2^k, unsigned)               │
│ PRECEDENCE TRAP:  write (x & 1) == 0   (NOT  x & 1 == 0)                                    │
│ TWO'S COMPLEMENT:  -x = ~x + 1 ;  use UNSIGNED / fixed-width (uint32_t) for bit work        │
│                                                                                            │
│ SINGLE-BIT (mask = 1u << i)                                                                 │
│   test   (x >> i) & 1        set    x |=  (1u << i)                                         │
│   clear  x &= ~(1u << i)     toggle x ^=  (1u << i)                                         │
│                                                                                            │
│ IDENTITIES                                                                                  │
│   x & (x-1)  -> clear lowest set bit  (Kernighan popcount)                                  │
│   x & -x     -> isolate lowest set bit (Fenwick)                                            │
│   power of two: x > 0 && (x & (x-1)) == 0                                                    │
│   low k bits mask: (1u << k) - 1 ;  all ones: ~0u                                           │
│                                                                                            │
│ XOR:  x^x=0 , x^0=x , commutative/associative                                               │
│   unique element (others twice) = XOR all                                                   │
│   two uniques: d=XORall; bit=d&-d; split by bit, XOR each group                             │
│   swap no temp: a^=b; b^=a; a^=b;  (not if aliased)                                         │
│                                                                                            │
│ BITMASK SETS: union a|b, intersect a&b, diff a&~b, add 1<<i, has (a>>i)&1, size popcount    │
│   all subsets: for(m=0;m<(1<<n);++m)   submasks: for(s=m;s;s=(s-1)&m)                        │
│                                                                                            │
│ C++20 <bit>: popcount, has_single_bit, countl_zero, countr_zero, bit_width, rotl/rotr       │
│ UB TRAPS: shift >= width | 1<<31 on signed int | __builtin_ctz/clz(0)                       │
└────────────────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *`x & (x-1)`* clears the lowest set bit; *`x & -x`* isolates it.
- *Power of two* = `x > 0 && (x & (x-1)) == 0`.
- *XOR all* finds the unique element (others appear twice).
- *Precedence:* always `(x & 1) == 0`.
- *Use unsigned/fixed-width* to avoid shift/overflow UB.
- *C++20:* `std::popcount` / `std::has_single_bit` replace intrinsics portably.

---

*End of Chapter 59. Next: [Week 7 Revision — Data Structures & Algorithms](week-07-revision.md).*
