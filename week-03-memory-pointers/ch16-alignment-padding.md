# Chapter 16 — Alignment, Padding & Fragmentation

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–20 min | **Importance:** 8/10
>
> **Section:** S3 Memory Management | **Week:** 3 | **Prerequisites:** Ch 15 (Memory Model). Basic knowledge of `struct`/`class` and `sizeof`.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Why alignment exists (the hardware truth)
   - 4.2 Alignment requirement & `alignof`
   - 4.3 Padding: internal and trailing
   - 4.4 Computing `sizeof` a struct, step by step
   - 4.5 Field reordering to shrink structs
   - 4.6 `#pragma pack` and packed structs
   - 4.7 `alignas` — over-aligning
   - 4.8 Bit-fields
   - 4.9 Fragmentation: internal vs external
   - 4.10 False sharing (a cache-line alignment issue)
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

- Explain **why** CPUs require (or prefer) data at aligned addresses.
- Define **alignment requirement**, **padding**, and predict `alignof(T)` for any type.
- **Compute `sizeof`** of any struct by hand, accounting for internal and trailing padding.
- **Reorder fields** to minimize a struct's size and justify the savings.
- Use `alignas` to over-align, and understand the risks of `#pragma pack`.
- Explain **bit-fields** and when they are worth it.
- Distinguish **internal** from **external fragmentation** and describe how each arises.
- Explain **false sharing** and how alignment fixes it.

---

## 2. Prerequisites

- **Chapter 15 — Memory Model.** You must be comfortable with addresses, bytes, the heap, and that objects occupy contiguous bytes at some address.
- You can declare a `struct`/`class` with members and call `sizeof` on it.
- Basic idea of a CPU **cache** and a **cache line** helps for §4.10/§12 but is introduced inline.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Computers do not read memory one byte at a time; they read in fixed-size chunks (a **word**, and above that, a **cache line**). Hardware is designed so that a 4-byte `int` is fetched most efficiently when it sits at an address that is a multiple of 4. If data straddles those natural boundaries, the CPU may need two accesses instead of one — or, on some architectures, it faults outright. **Alignment** is the set of rules that keeps each value on a "nice" address; **padding** is the filler the compiler inserts to make that happen.

### Analogy: parking a fleet of vehicles in a lot with fixed bays

Imagine a parking lot painted with bays of a fixed width:

- A **motorcycle** (1 byte, `char`) fits anywhere.
- A **car** (4 bytes, `int`) must start at a bay whose number is a multiple of 4, or it overlaps two bays and blocks traffic.
- A **bus** (8 bytes, `double`) needs a bay number that is a multiple of 8.

If you park a motorcycle, then a bus, you can't put the bus right next to the motorcycle — you must skip empty space until the next multiple-of-8 bay. **That skipped space is padding.** The lot ends up bigger than the raw vehicle sizes suggest. And if you park the vehicles in a smart *order* (buses first, then cars, then motorcycles), you waste far less space — exactly the field-reordering trick.

### Why this feature exists

Alignment is a bargain: the compiler "wastes" a few bytes so that every memory access is fast (single fetch) and correct (no fault). For a 3-year-experienced engineer, this shows up as *"why is my struct bigger than the sum of its fields?"* and *"how do I shrink this struct that we allocate millions of?"* — both very common interview and real-world questions.

---

## 4. Complete Explanation (Theory)

### 4.1 Why alignment exists (the hardware truth)

The CPU's memory subsystem transfers data in aligned units. A load of a 4-byte value from an address that is a multiple of 4 is a single bus/cache operation. A load from a **misaligned** address may:

- require **two** memory accesses that the hardware then stitches together (slower), or
- on strict architectures (some ARM, older MIPS, SIMD instructions like `movaps`) trigger a **hardware fault** (a crash).

x86-64 tolerates misaligned scalar access with a performance penalty, but *aligned* is always at least as fast and sometimes mandatory (e.g., aligned SIMD). C++ therefore guarantees objects are placed at addresses meeting their type's alignment.

### 4.2 Alignment requirement & `alignof`

> **Term — alignment requirement:** a positive power of two, `alignof(T)`, such that an object of type `T` must be stored at an address that is a multiple of it.

Typical values on x86-64 (Linux/SysV ABI):

| Type | `sizeof` | `alignof` |
|------|---------:|----------:|
| `char`, `bool`, `int8_t` | 1 | 1 |
| `short`, `int16_t` | 2 | 2 |
| `int`, `float`, `int32_t` | 4 | 4 |
| `long`, `double`, `int64_t`, pointer `T*` | 8 | 8 |
| `long double` (x86-64) | 16 | 16 |

**Rule:** the alignment of a `struct`/`class` equals the **largest alignment among its members** (unless you force otherwise). The size of a struct is always a **multiple of its alignment**, so that arrays of it keep every element aligned.

You can query both at compile time:

```cpp
static_assert(alignof(double) == 8);
static_assert(sizeof(int) == 4);
```

### 4.3 Padding: internal and trailing

> **Term — padding:** unused bytes the compiler inserts so that each member starts at an address meeting its alignment.

Two flavors:

- **Internal padding** — inserted *between* members to align a later member.
- **Trailing padding** — inserted *after* the last member so `sizeof(struct)` is a multiple of the struct's alignment (keeps array elements aligned).

Consider:

```cpp
struct S {
    char  a;   // offset 0
    int   b;   // needs offset multiple of 4 -> 3 bytes padding at 1,2,3; b at 4..7
    char  c;   // offset 8
};             // struct align = 4 -> pad 3 bytes at 9,10,11; sizeof = 12
```

`sizeof(S) == 12`, not `1+4+1 = 6`.

### 4.4 Computing `sizeof` a struct, step by step

The algorithm the compiler follows (standard layout, no inheritance):

1. Start `offset = 0`, `structAlign = 1`.
2. For each member `m` in declaration order:
   a. Round `offset` **up** to a multiple of `alignof(m)` (that gap is internal padding).
   b. Place `m` at `offset`; then `offset += sizeof(m)`.
   c. `structAlign = max(structAlign, alignof(m))`.
3. Round final `offset` **up** to a multiple of `structAlign` (trailing padding). That is `sizeof`.

Worked (assuming `int`=4, `double`=8, pointer=8):

```cpp
struct Mixed {
    char   c;   // off 0; offset=1
    double d;   // round 1→8 (pad 7); off 8; offset=16
    int    i;   // round 16→16 (ok); off 16; offset=20
    char*  p;   // round 20→24 (pad 4); off 24; offset=32
};              // structAlign = 8; 32 already multiple of 8 → sizeof = 32
```

### 4.5 Field reordering to shrink structs

Because padding depends on *order*, sorting members from **largest alignment to smallest** minimizes internal padding.

```cpp
struct Bad  { char a; double b; char c; int d; };  // 24 bytes (lots of padding)
struct Good { double b; int d; char a; char c; };   // 16 bytes
```

Same data, 33% smaller. When you allocate millions (nodes, particles, packets), this directly cuts memory and improves cache utilization.

### 4.6 `#pragma pack` and packed structs

`#pragma pack(n)` (or `__attribute__((packed))`) forces the compiler to use at most `n`-byte alignment, removing padding. Used for **binary file formats** and **network/hardware protocols** where the byte layout is fixed by an external spec.

```cpp
#pragma pack(push, 1)
struct WireHeader { uint8_t type; uint32_t length; };  // sizeof == 5, no padding
#pragma pack(pop)
```

**Danger:** members may now be **misaligned**, so taking a pointer/reference to `length` and dereferencing it can be slow or fault on strict CPUs, and is technically UB to form a misaligned pointer. Read/write through the struct directly or via `memcpy`.

### 4.7 `alignas` — over-aligning

`alignas(N)` forces a *stricter* (larger) alignment than the natural one — useful for SIMD (16/32/64-byte) and for putting hot data on its own cache line (§4.10).

```cpp
struct alignas(64) CacheLineAligned { int counter; };
static_assert(alignof(CacheLineAligned) == 64);
```

You cannot use `alignas` to make alignment *smaller* than the natural requirement (that's what `pack` is for).

### 4.8 Bit-fields

**Bit-fields** let you specify member widths in *bits*, packing several small values into one integer's worth of storage. Great for flags/hardware registers; layout is largely implementation-defined.

```cpp
struct Flags {
    unsigned isVisible : 1;   // 1 bit
    unsigned isDirty   : 1;
    unsigned priority  : 3;   // 0..7
    unsigned reserved  : 27;
};  // typically 4 bytes total
```

Caveats: you can't take the address of a bit-field; cross-field/cross-boundary packing is implementation-defined; not portable for wire formats without care.

### 4.9 Fragmentation: internal vs external

> **Term — fragmentation:** wasted memory that cannot be used effectively even though the total free amount would suffice.

- **Internal fragmentation:** waste *inside* an allocated block — you asked for 5 bytes but the allocator gave 8 (rounding to a size class), or padding inside a struct. The slack is unusable.
- **External fragmentation:** free memory exists but is split into small non-contiguous holes, so a large request fails even though `sum(free) >= request`. Classic in long-running heaps that mix many sizes and lifetimes.

```text
External fragmentation:
   [used][free 8][used][free 8][used][free 8]   total free = 24
   Request 16 contiguous → FAILS (no single 16-byte hole)
```

Mitigations: size-class allocators, pools/arenas (Ch 17), compaction (needs movable objects — hard in C++ because raw pointers can't be relocated), and simply allocating same-sized objects together.

### 4.10 False sharing (a cache-line alignment issue)

CPUs cache memory in **cache lines** (commonly 64 bytes). If two threads write to two *different* variables that happen to sit on the **same cache line**, each write invalidates the other core's cached copy — the line "ping-pongs" between cores, destroying performance even though there's no logical sharing. This is **false sharing**.

Fix: align/pad the per-thread data to its own cache line, e.g. `alignas(std::hardware_destructive_interference_size)` (C++17) or `alignas(64)`.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Padding inside `struct S { char a; int b; char c; };`

```text
 offset:  0    1    2    3    4    5    6    7    8    9   10   11
        ┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐
        │ a  │pad │pad │pad │      b (4 bytes)   │ c  │pad │pad │pad │
        └────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘
          ▲    └── internal padding ──┘             └ trailing padding ┘
        a@0                     b@4                c@8
        sizeof(S) = 12   alignof(S) = 4
```

### 5.2 Reordering saves space

```text
 struct Bad { char a; double b; char c; int d; };   // align 8
   a@0 [pad×7] b@8..15  c@16 [pad×3] d@20..23 [pad×0? no: round to 8]
   → sizeof = 24

 struct Good { double b; int d; char a; char c; };   // align 8
   b@0..7  d@8..11  a@12  c@13  [pad 2] → round to 8 → 16
   → sizeof = 16      (saved 8 bytes = 33%)
```

### 5.3 External vs internal fragmentation

```text
 INTERNAL (waste inside blocks):
   request 5B → allocator gives 8B block
   [ 5 used | 3 wasted ]  ← 3 bytes unusable

 EXTERNAL (waste between blocks):
   [USED][ free4 ][USED][ free4 ][USED][ free4 ]
   free total = 12, but a 5-byte contiguous request FAILS
```

### 5.4 False sharing

```text
 Cache line (64 bytes):
   [ counterA (thread 1) ...... counterB (thread 2) ]
        ▲ core1 writes                 ▲ core2 writes
   Each write invalidates the other core's copy of the WHOLE line
   → line bounces between cores → slow.

 FIX: alignas(64) each counter → separate lines → no ping-pong.
```

---

## 6. Syntax Reference

```cpp
#include <cstddef>   // std::max_align_t, offsetof
#include <cstdint>
#include <new>       // std::hardware_destructive_interference_size (C++17)

alignof(int);                 // alignment requirement of a type
alignof(SomeStruct);
sizeof(SomeStruct);

struct alignas(16) Vec4 { float x, y, z, w; };   // over-align to 16
alignas(64) int hotCounter;                       // align a variable

offsetof(S, member);          // byte offset of a member (standard-layout types)

// Packed (compiler-specific; here GCC/Clang):
struct __attribute__((packed)) Packed { uint8_t a; uint32_t b; };
// or:
#pragma pack(push, 1)
struct Wire { uint8_t a; uint32_t b; };
#pragma pack(pop)

// Bit-fields:
struct Bits { unsigned flag:1; unsigned kind:3; };

// Aligned dynamic allocation (C++17):
void* p = ::operator new(64, std::align_val_t{64});
::operator delete(p, std::align_val_t{64});
// or std::aligned_alloc(alignment, size) from <cstdlib>
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Observe padding and `offsetof`

```cpp
// padding.cpp
#include <iostream>
#include <cstddef>

struct S { char a; int b; char c; };

int main() {
    std::cout << "sizeof(S)   = " << sizeof(S)      << '\n';
    std::cout << "alignof(S)  = " << alignof(S)     << '\n';
    std::cout << "offset a    = " << offsetof(S, a) << '\n';
    std::cout << "offset b    = " << offsetof(S, b) << '\n';
    std::cout << "offset c    = " << offsetof(S, c) << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic padding.cpp -o padding && ./padding
```

Expected output (x86-64):

```text
sizeof(S)   = 12
alignof(S)  = 4
offset a    = 0
offset b    = 4
offset c    = 8
```

### Example 2 — Reordering shrinks the struct

```cpp
// reorder.cpp
#include <iostream>

struct Bad  { char a; double b; char c; int d; };
struct Good { double b; int d; char a; char c; };

int main() {
    std::cout << "sizeof(Bad)  = " << sizeof(Bad)  << '\n';
    std::cout << "sizeof(Good) = " << sizeof(Good) << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic reorder.cpp -o reorder && ./reorder
```

Expected output:

```text
sizeof(Bad)  = 24
sizeof(Good) = 16
```

### Example 3 — Packed struct removes padding

```cpp
// packed.cpp
#include <iostream>
#include <cstdint>

struct Normal { std::uint8_t type; std::uint32_t length; };

#pragma pack(push, 1)
struct Packed { std::uint8_t type; std::uint32_t length; };
#pragma pack(pop)

int main() {
    std::cout << "sizeof(Normal) = " << sizeof(Normal) << '\n';
    std::cout << "sizeof(Packed) = " << sizeof(Packed) << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic packed.cpp -o packed && ./packed
```

Expected output:

```text
sizeof(Normal) = 8
sizeof(Packed) = 5
```

### Example 4 — `alignas` and a compile-time check

```cpp
// alignas.cpp
#include <iostream>
#include <new>

struct alignas(64) LineHot { long counter; };

int main() {
    static_assert(alignof(LineHot) == 64, "must be cache-line aligned");
    LineHot x{};
    std::cout << "alignof(LineHot) = " << alignof(LineHot) << '\n';
    std::cout << "sizeof(LineHot)  = " << sizeof(LineHot)  << '\n';
    std::cout << "address % 64     = "
              << (reinterpret_cast<std::uintptr_t>(&x) % 64) << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic alignas.cpp -o alignas && ./alignas
```

Expected output:

```text
alignof(LineHot) = 64
sizeof(LineHot)  = 64
address % 64     = 0
```

### Example 5 — Bit-fields pack flags into 4 bytes

```cpp
// bitfields.cpp
#include <iostream>

struct Flags {
    unsigned visible  : 1;
    unsigned dirty    : 1;
    unsigned priority : 3;   // 0..7
    unsigned reserved : 27;
};

int main() {
    Flags f{};
    f.visible = 1; f.priority = 5;
    std::cout << "sizeof(Flags) = " << sizeof(Flags) << '\n';
    std::cout << "visible=" << f.visible
              << " priority=" << f.priority << '\n';
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic bitfields.cpp -o bitfields && ./bitfields
```

Expected output:

```text
sizeof(Flags) = 4
visible=1 priority=5
```

---

## 8. Step-by-Step Walkthrough

Compute `sizeof` of this struct by hand (x86-64: `int`=4, `double`=8, `short`=2, pointer=8):

```cpp
struct Rec {
    short  s;   // align 2, size 2
    char   c;   // align 1, size 1
    double d;   // align 8, size 8
    int    i;   // align 4, size 4
    char*  p;   // align 8, size 8
};
```

**Trace:**

1. `offset=0, A=1`.
2. `s` (align 2): 0 is multiple of 2 → place at **0**; offset=2; A=max(1,2)=2.
3. `c` (align 1): 2 ok → place at **2**; offset=3; A=2.
4. `d` (align 8): round 3→8 (pad 5 bytes at 3..7) → place at **8**; offset=16; A=8.
5. `i` (align 4): 16 is multiple of 4 → place at **16**; offset=20; A=8.
6. `p` (align 8): round 20→24 (pad 4 bytes at 20..23) → place at **24**; offset=32; A=8.
7. Round final offset 32 to multiple of A=8 → 32 (already). **sizeof(Rec)=32.**

Padding total = 5 + 4 = 9 wasted bytes. **Reorder** largest-first:

```cpp
struct RecGood { double d; char* p; int i; short s; char c; };
// d@0..7, p@8..15, i@16..19, s@20..21, c@22, pad@23 → round to 24
```

`sizeof(RecGood)=24` — saved 8 bytes. This hand-trace is exactly what interviewers ask you to perform on the whiteboard.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Query alignment | Non-standard (`__alignof__`) | `alignof(T)` (standard, C++11) |
| Force alignment | Compiler extensions (`__attribute__((aligned))`, `__declspec(align)`) | `alignas(N)` (standard, C++11) |
| Aligned heap alloc | `posix_memalign`, `_aligned_malloc` | `std::aligned_alloc` (C++17), aligned `operator new` with `std::align_val_t` |
| Max scalar alignment | ad hoc | `std::max_align_t` (C++11) |
| Cache-line constant | hardcode 64 | `std::hardware_destructive_interference_size` (C++17) |
| Over-aligned types in containers | broken/UB pre-C++17 | allocator-aware, honored since C++17 |

Note: `std::aligned_storage`/`aligned_union` are **deprecated in C++23** — prefer `alignas` on a `std::byte` buffer or just `alignas`-ed members.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Struct padding | Yes (ABI-driven) | Yes (same rules) | Object layout hidden (JVM decides) | Yes; `#[repr(C)]` for C layout, `#[repr(packed)]` to pack | Not exposed (objects are dicts/slots) |
| Query alignment | `alignof` | `_Alignof` (C11) | reflection can't; unsafe | `align_of::<T>()` | via `ctypes`/`struct` only |
| Force alignment | `alignas` | `_Alignas` (C11) | N/A | `#[repr(align(N))]` | N/A |
| Reorder fields for size | Manual | Manual | JVM may reorder automatically | Compiler **may reorder** unless `repr(C)` | N/A |
| Packed layout | `#pragma pack`/attr | `#pragma pack`/attr | N/A | `#[repr(packed)]` | `struct` module format strings |
| Bit-fields | Yes | Yes | No (use masks) | Via crates (`bitflags`) | No |

**Big picture:** C and C++ share identical padding rules (same ABI). Rust gives the compiler freedom to reorder for size by default and requires `repr(C)` for predictable layout — the opposite default from C++. Java/Python hide layout entirely; the runtime decides.

---

## 11. Compiler Behavior & Memory Implications

- Layout follows the platform **ABI** (Itanium C++ ABI on Linux/mac, MSVC ABI on Windows). Same source can yield different `sizeof` across ABIs — never hardcode struct sizes for serialization; use explicit packing or field-by-field I/O.
- The compiler will **not reorder** your fields (C++ preserves declaration order for members with the same access specifier). *You* must reorder for size. (Different access-specifier groups may be ordered relative to each other by the implementation.)
- `[[no_unique_address]]` (C++20) lets an empty member (e.g., a stateless comparator/allocator) occupy **zero** bytes by overlapping — shrinking wrappers.
- **EBO (Empty Base Optimization):** an empty base class contributes 0 bytes; used heavily by the standard library (e.g., allocators in containers).
- `offsetof` is well-defined only for **standard-layout** types; using it on types with virtual functions or mixed access is UB.
- Over-aligned types (`alignas > max_align_t`) require the aligned `operator new` overloads — automatically used since C++17.

---

## 12. Performance Considerations

- **Smaller structs = better cache use.** If a struct shrinks from 24→16 bytes, more fit per 64-byte cache line, so iteration over an array of them causes fewer cache misses.
- **Hot/cold splitting:** put frequently-accessed fields together (ideally in one cache line) and rarely-used fields in a separate struct.
- **Avoid false sharing** in multithreaded counters/stats: pad each per-thread datum to `hardware_destructive_interference_size`.
- **Packed structs are slower to access** (misaligned loads) — use them only for I/O boundaries, then copy into a natural-layout struct for computation.
- **Alignment enables SIMD:** vectorized loads (`_mm256_load_ps`) require 32-byte alignment; misalignment forces the slower unaligned variant or faults.
- Measure struct sizes at compile time with `static_assert(sizeof(T)==N)` to catch accidental bloat in code review/CI.

---

## 13. Common Mistakes

- **Assuming `sizeof(struct) == sum of member sizes`.** Padding usually makes it larger. Always account for alignment.
- **Serializing a struct with `fwrite(&s, sizeof s, 1, f)`** and expecting portability — padding and endianness differ across ABIs. Fix: serialize field by field, or use a packed/explicit format.
- **Taking the address of a packed member** and dereferencing it → misaligned access (UB, possible fault on ARM). Fix: `memcpy` out.
- **Using `alignas` to try to *reduce* alignment** — not allowed; it can only increase. Use `#pragma pack` to reduce (with caveats).
- **Forgetting arrays need trailing padding** — that's why `sizeof` is a multiple of `alignof`.
- **Ignoring false sharing** in concurrent code — mysterious slowdowns with more threads.
- **`offsetof` on non-standard-layout types** (virtual, mixed access) → UB.
- **Over-aligning wastefully** — `alignas(64)` on every small object bloats memory.

---

## 14. Best Practices & Coding Standards

- **Order struct members from largest alignment to smallest** to minimize padding (unless a spec/readability dictates otherwise).
- Add `static_assert(sizeof(T) == expected)` for layout-critical types so regressions are caught in CI.
- Use `alignas` + `hardware_destructive_interference_size` to prevent **false sharing** in per-thread data.
- Use **packed structs only at I/O boundaries**; convert to natural layout for computation.
- Prefer `[[no_unique_address]]` and EBO to remove overhead from empty members/bases.
- For serialization/networking, define an **explicit wire format** (fixed sizes, defined endianness) — never dump raw structs.
- Don't micro-optimize layout prematurely; do it for types allocated in bulk or on the hot path, guided by measurement.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**

- *"What is `sizeof(struct {char; int; char;})` and why?"* — Expect the padding computation → 12.
- *"Reorder these fields to minimize size."* — The largest-first heuristic.
- *"Why is alignment needed?"* — Hardware access efficiency + correctness on strict ISAs.
- *"What's `alignas`/`alignof` for?"* — Over-aligning (SIMD, cache lines), querying.
- *"Internal vs external fragmentation?"* — Definitions + how each arises + mitigations.
- *"What is false sharing and how do you fix it?"* — Cache-line contention; pad/align per-thread data.
- *"How would you lay out a network packet struct?"* — Packed + fixed-width types + endianness, or field-by-field.

**Real industry usage:**
- **Game engines / HPC**: Structure-of-Arrays and tight structs for cache efficiency; SIMD alignment.
- **Networking / drivers / embedded**: packed structs and bit-fields to match hardware registers and wire protocols exactly.
- **Databases / allocators**: fight fragmentation with size-class allocators and arenas.
- **Concurrent data structures**: cache-line alignment to avoid false sharing in counters, queues, and locks.

---

## 16. FAQs

**Q: Why is my struct bigger than the sum of its members?**
A: Padding. The compiler inserts filler so each member is aligned and the total size is a multiple of the struct's alignment.

**Q: Can the compiler reorder my members to save space?**
A: In C++, no (within one access-specifier section it preserves order). You must reorder manually. (Rust *does* reorder by default.)

**Q: What determines a struct's alignment?**
A: The largest alignment among its members (unless `alignas` raises it or `pack` lowers member alignment).

**Q: Is misaligned access always a crash?**
A: On x86-64, usually just slower for scalars (aligned SIMD can fault). On some ARM/other ISAs it can fault. Forming a misaligned pointer is UB regardless.

**Q: When should I use `#pragma pack`?**
A: Only to match an external byte layout (file format, protocol, memory-mapped hardware). Not for general "save memory" — it hurts access speed and portability.

**Q: What's the difference between internal and external fragmentation?**
A: Internal = wasted space *inside* an allocated block (rounding/padding). External = free space split into holes too small individually for a big request.

**Q: How big is a cache line and why do I care?**
A: Commonly 64 bytes. Two threads writing different variables on the same line cause **false sharing**; align hot per-thread data to its own line.

**Q: Does `alignof(T)` ever exceed `sizeof(T)`?**
A: Not for complete object types — `sizeof` is always a multiple of `alignof`, so `sizeof >= alignof`.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. `alignof(double)` on x86-64 is typically: A)1 B)2 C)4 D)8
2. `sizeof(struct{char;int;})` (int=4) is: A)5 B)6 C)8 D)4
3. A struct's alignment equals: A)1 B)sum of members C)largest member alignment D)8 always
4. Trailing padding exists so that: A)code is faster B)array elements stay aligned C)the heap is happy D)it looks nice
5. `#pragma pack(1)` primarily: A)speeds access B)removes padding C)increases alignment D)adds vtables
6. `alignas(N)` can: A)only reduce alignment B)only increase alignment C)do both D)nothing at runtime
7. Which cannot have its address taken? A)a char member B)a bit-field C)an int D)a pointer
8. Internal fragmentation is waste: A)between blocks B)inside a block C)in the stack D)in code
9. External fragmentation means: A)no free memory B)free memory is non-contiguous C)a leak D)a crash
10. False sharing is caused by: A)two threads sharing a variable B)two variables on one cache line written by different cores C)misaligned SIMD D)packing
11. `offsetof` is well-defined for: A)any type B)standard-layout types C)polymorphic types D)packed only
12. Reordering members largest→smallest tends to: A)increase size B)minimize padding C)break code D)add vtables
13. `sizeof(T)` is always a multiple of: A)8 B)`alignof(T)` C)4 D)`sizeof(int)`
14. A cache line is commonly: A)8B B)16B C)64B D)4KB
15. Packed structs risk: A)larger size B)misaligned access C)more padding D)vtables
16. `alignof(struct alignas(32) X{int i;})` is: A)4 B)8 C)32 D)1
17. Which reduces false sharing? A)pack B)`alignas(64)` per-thread data C)more threads D)smaller cache
18. `[[no_unique_address]]` lets an empty member take: A)8 bytes B)0 bytes C)its natural size D)64 bytes
19. Bit-field layout across boundaries is: A)standardized B)implementation-defined C)always 1 byte D)illegal
20. `std::max_align_t` gives: A)cache line size B)largest scalar alignment C)page size D)struct size

### 17.2 Output Prediction (10)

Assume x86-64 (`char`1, `short`2, `int`4, `double`8, ptr8).

1. `struct A{char a; char b;}; sizeof(A)?`
2. `struct B{char a; int b;}; sizeof(B)?`
3. `struct C{int a; char b;}; sizeof(C)?`
4. `struct D{double a; char b;}; sizeof(D)?`
5. `struct E{char a; double b; char c;}; sizeof(E)?`
6. `alignof(struct{char c; int i;})?`
7. `#pragma pack(1) struct F{char a; int b;}; sizeof(F)?`
8. `struct G{int a; int b; int c;}; sizeof(G)?`
9. `struct alignas(16) H{char c;}; sizeof(H)?`
10. `struct I{char a[5]; char b;}; sizeof(I)?`

### 17.3 Debugging (10)

1. A network struct is `fwrite`-n on Linux and `fread` on a big-endian ARM device; fields are garbage. Two causes?
2. `struct P{char* name; char active; int id;};` is 24 bytes; you need 16. Fix?
3. Taking `&packedStruct.field` and passing it to a function that dereferences it faults on ARM. Why? Fix?
4. Two atomic counters in a struct scale badly with threads. Diagnosis + fix?
5. `offsetof(Poly, x)` where `Poly` has virtual functions gives odd results / warnings. Why?
6. `alignas(2) double d;` fails to compile. Why?
7. A serialized struct grows a field and old files no longer parse. Root cause and robust fix?
8. `struct{unsigned f:1;}; &obj.f;` fails to compile. Why?
9. Using `std::aligned_storage<...>` triggers a deprecation warning in C++23. Modern replacement?
10. A `std::vector<alignas(32) Vec>` crashed pre-C++17 on some platforms. Why is it fine in C++17?

### 17.4 Coding (10)

1. Write a program printing `sizeof` and `alignof` for `char,short,int,long,float,double,void*`.
2. Given `struct{char;double;char;int;}`, print its size, then define a reordered version and print the smaller size.
3. Use `offsetof` to print every member offset of a 4-field struct and identify the padding gaps.
4. Define a packed protocol header (`uint8 type; uint16 flags; uint32 len;`) and assert `sizeof==7`.
5. Define a cache-line-aligned per-thread counter struct and `static_assert` its alignment.
6. Pack 8 booleans into one byte using a bit-field struct; set/read them.
7. Write a `constexpr` function returning the padded size given member sizes/alignments in an array (simulate the algorithm).
8. Show `[[no_unique_address]]` shrinking a wrapper holding an empty comparator + an int.
9. Demonstrate EBO: a class deriving from an empty base has the same size as without it.
10. Write two versions of a hot struct (SoA vs AoS conceptually) and compare `sizeof` per element.

### 17.5 Advanced Coding (5)

1. Implement `constexpr size_t alignUp(size_t n, size_t a)` and use it to compute a struct's layout at compile time; `static_assert` against real `sizeof`.
2. Benchmark iterating over `std::vector<Bad>` vs `std::vector<Good>` (24 vs 16 bytes) summing a field; report timing difference.
3. Demonstrate false sharing: two threads incrementing adjacent counters, then again with `alignas(64)`; time both.
4. Write a serialization routine that writes each field with fixed width + explicit little-endian, and a matching reader; round-trip a struct.
5. Use `alignas`+placement `new` (preview of Ch 17) to construct an object in an over-aligned buffer and verify the address alignment.

### 17.6 Scenario-Based & Company Questions

1. **(Bloomberg/HFT-style)** "We allocate 50M order structs; cut their memory." *Expected: reorder fields, drop/shrink fields, hot/cold split, measure cache impact.*
2. **(NVIDIA/embedded-style)** "Map this hardware register with exact bit layout." *Expected: bit-fields/packed + volatile + fixed-width types, note implementation-defined bit order.*
3. **(Systems-style)** "Adding a thread made our counter slower. Why?" *Expected: false sharing; align to cache line.*
4. **(Networking-style)** "Design a wire header struct portable across x86 and ARM." *Expected: packed + fixed-width + defined endianness, or field-by-field serialize.*
5. **(Google-style)** "Compute `sizeof` of this struct and reorder to minimize it." *Expected: correct padding math + largest-first reorder.*

### 17.7 Answer Key

**MCQ:** 1‑D, 2‑C, 3‑C, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑C, 15‑B, 16‑C, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `2` (both align 1). 2. `8` (char + pad3 + int). 3. `8` (int + char + pad3). 4. `16` (double + char + pad7). 5. `24` (char + pad7 + double + char + pad7). 6. `4` (largest align = int). 7. `5` (packed, no padding). 8. `12` (three ints, no padding). 9. `16` (alignas raises size to multiple of 16). 10. `6` (5 chars + 1 char, align 1, no padding).

**Debugging:**
1. (a) padding differs / raw struct dumped; (b) endianness differs (little vs big). Fix: field-by-field with fixed widths + defined byte order.
2. Reorder: `char* name; int id; char active;` → 16 bytes (pointer 8, int 4, char 1, pad 3).
3. Packed member is misaligned; forming/deref a misaligned pointer is UB and faults on strict ARM. Fix: `memcpy` the field into an aligned local.
4. False sharing — both counters share a cache line. Fix: `alignas(64)` each (or `hardware_destructive_interference_size`).
5. `offsetof` requires standard-layout; polymorphic types (vptr) aren't standard-layout → UB/undefined offset.
6. `alignas` cannot reduce below the natural alignment (8 for `double`). Only increases allowed.
7. Layout/versioning: appending a field changes size/offsets. Fix: versioned, length-prefixed, field-tagged format (don't dump raw structs).
8. You cannot take the address of a bit-field. Use a normal member or masks.
9. `std::aligned_storage` deprecated (C++23). Use `alignas(T) std::byte buf[sizeof(T)];` or an `alignas`-ed member.
10. Pre-C++17 lacked aligned `operator new`, so over-aligned heap objects were UB; C++17 added aligned allocation, honored by allocators.

**Coding (sketches):**
1. Straightforward prints; expect `1,2,4,8,4,8,8`.
2. `{char;double;char;int;}` = 24; reorder `{double;int;char;char;}` = 16.
3. `offsetof` per member reveals gaps where offset jumps more than the previous member's size.
4. `#pragma pack(1)` → `1+2+4=7`.
5. `struct alignas(64) C{long v;}; static_assert(alignof(C)==64);`.
6. `struct{unsigned b0:1,...,b7:1;};` sizeof 1 (typically), set/read bits.
7. Simulate: `off=alignUp(off,align[i]); off+=size[i];` then `alignUp(off, maxAlign)`.
8. `struct W{[[no_unique_address]] Empty e; int i;}; sizeof(W)==4`.
9. `struct D: Empty { int i; }; sizeof(D)==sizeof(int)` (EBO).
10. AoS struct larger per element than splitting arrays; compare `sizeof`.

**Advanced (sketches):**
1. `constexpr size_t alignUp(size_t n,size_t a){return (n+a-1)/a*a;}`; build layout loop; `static_assert` matches `sizeof`.
2. Expect `Good` (16B) iteration faster due to more elements per cache line.
3. Adjacent counters slow; `alignas(64)` versions scale — time both with `<chrono>`.
4. Write `uint32` as 4 explicit bytes LE; reader reconstructs; round-trip equal.
5. `alignas(32) std::byte buf[sizeof(T)]; T* p=new(buf) T{}; assert(addr%32==0);`.

---

## 18. Memory Tricks

- **"Align = start on a multiple; pad = filler to get there."**
- **"Struct alignment = biggest member's alignment; struct size = multiple of that."**
- **"Big to small, save it all"** — order members largest-alignment first.
- **"Internal = inside a block; External = between blocks."**
- **"Same line, different threads = false sharing → give each its own 64."**
- **`pack` = squeeze (I/O only); `alignas` = spread (SIMD/cache).**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** CPUs access memory most efficiently (and on some ISAs, only correctly) when each value sits at an address that is a multiple of its **alignment requirement**. To satisfy this, the compiler inserts **padding** between members (internal) and after the last member (trailing), so a struct is often larger than the sum of its fields, and its size is always a multiple of its alignment (the largest member's alignment). Because padding depends on member order, sorting fields largest-alignment-first minimizes waste — a common interview and real optimization when objects are allocated in bulk. `alignas`/`alignof` let you query and over-align (for SIMD or cache lines), while `#pragma pack` removes padding for I/O layouts at the cost of misaligned, slower, less-portable access. **Fragmentation** is wasted memory: internal (slack inside blocks) or external (free memory split into unusable holes). **False sharing** is a cache-line alignment pitfall in concurrent code, fixed by padding per-thread data to its own line.

**Pointer-based recap:**
- → **Alignment** = required address multiple (`alignof`), a power of two; needed for speed/correctness.
- → **Padding** = filler bytes; **internal** (between members) + **trailing** (after last, to keep arrays aligned).
- → **`sizeof(struct)`** = multiple of its alignment; compute via round-up-then-place algorithm.
- → **Struct alignment** = max member alignment; **reorder largest→smallest** to shrink.
- → **`alignas(N)`** over-aligns (SIMD/cache); **`#pragma pack`** removes padding (I/O only, risky).
- → **Bit-fields** pack sub-byte flags; can't take their address; layout impl-defined.
- → **Internal fragmentation** = waste inside blocks; **external** = non-contiguous free holes.
- → **False sharing** = distinct vars on one cache line written by different cores → pad to 64B.
- → Never serialize raw structs across ABIs; use explicit fixed-width + endianness.

---

## 20. Revision Notes + Cheat Sheet

```text
┌───────────────── ALIGNMENT / PADDING / FRAGMENTATION CHEAT SHEET ─────────────┐
│ ALIGNOF (x86-64): char1 short2 int/float4 long/double/ptr8 longdouble16       │
│ STRUCT align = max(member aligns).  sizeof = multiple of struct align.        │
│                                                                               │
│ LAYOUT ALGO: for each member m: offset=roundUp(offset, alignof(m));           │
│   place m; offset+=sizeof(m). End: sizeof=roundUp(offset, structAlign).       │
│                                                                               │
│ SHRINK: order members LARGEST align → SMALLEST.                               │
│   {char;double;char;int}=24  →  {double;int;char;char}=16                     │
│                                                                               │
│ TOOLS: alignof(T) alignas(N) offsetof(S,m)  #pragma pack(1)  bit-fields        │
│   alignas can only INCREASE; pack can DECREASE (misaligned, I/O only).        │
│                                                                               │
│ FRAGMENTATION: internal=waste INSIDE block; external=free split into holes.   │
│ FALSE SHARING: 2 vars, 1 cache line (64B), 2 cores writing → align/pad each.  │
│   alignas(std::hardware_destructive_interference_size)                        │
│                                                                               │
│ C++17+: aligned operator new (std::align_val_t), std::aligned_alloc,          │
│   [[no_unique_address]], EBO for empty members/bases.                         │
│ NEVER dump raw structs to disk/wire (padding+endianness). Serialize fields.   │
└───────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Padding* makes `sizeof` ≥ sum of members and a multiple of alignment.
- *Reorder largest→smallest* to minimize struct size.
- *`alignas`* increases alignment; *`pack`* removes padding (risky, I/O only).
- *Internal* frag = inside blocks; *external* = between blocks.
- *False sharing* = one cache line, two cores → pad to 64 bytes.

---

*End of Chapter 16. Next: [Chapter 17 — `new`/`delete`, `malloc`/`free`, Placement New & Allocators](ch17-new-delete-allocators.md).*
