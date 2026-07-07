# Chapter 23 — Sequence Containers (`vector`, `deque`, `list`, `array`, `forward_list`)

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 20–30 min | **Importance:** 10/10
>
> **Section:** S6 STL | **Week:** 4 | **Prerequisites:** Ch 22 (STL Architecture & Iterators), Ch 11 (Copy/Move), Ch 15–17 (Memory/heap/allocators), Ch 18 (smart pointers helpful).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What "sequence container" means
   - 4.2 `std::array` — fixed-size stack array
   - 4.3 `std::vector` — the dynamic array (default choice)
   - 4.4 Vector growth, capacity, amortized O(1)
   - 4.5 `std::deque` — double-ended queue
   - 4.6 `std::list` — doubly linked list
   - 4.7 `std::forward_list` — singly linked list
   - 4.8 Iterator/reference invalidation rules
   - 4.9 Complexity tables per container
   - 4.10 Choosing the right sequence container
   - 4.11 Special members: `emplace`, `insert`, `erase`, `resize`, `assign`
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

- Define **sequence container** and list the five: `array`, `vector`, `deque`, `list`, `forward_list`.
- Explain **`std::vector`** internals: contiguous storage, `size` vs `capacity`, geometric growth, and why `push_back` is **amortized O(1)**.
- Prove the amortized analysis of vector growth and explain why growth factor matters.
- Explain **`std::deque`**'s block/map structure and why front/back insert is O(1) but the layout is *not* contiguous.
- Explain **`std::list`** and **`std::forward_list`** node layouts, O(1) splice, and their cache-unfriendliness.
- State the **exact iterator/reference invalidation rules** for every operation on every sequence container.
- Recite **complexity tables** for all core operations per container.
- **Choose the correct container** for a given access pattern and justify it in an interview.
- Use `emplace_back`, `insert`, `erase` (incl. the erase–remove idiom), `resize`, `reserve`, `shrink_to_fit` correctly.

---

## 2. Prerequisites

- **Ch 22 (Iterators):** categories and invalidation overview. Vectors/arrays/deques give random-access iterators; lists give bidirectional; forward_list gives forward.
- **Ch 11 (Copy/Move):** growth relocates elements — move semantics (and `noexcept` move) determine whether relocation moves or copies.
- **Ch 15–17 (Memory):** heap allocation, contiguous vs node allocation, cache lines. Vector = one heap block; list = many small blocks.
- **Big-O notation:** amortized vs worst-case (recapped inline in 4.4).

---

## 3. Intuition & Real-World Analogy

### The problem this solves

You need to store an ordered collection of elements and access them by position or by walking through them. But different jobs have different needs: sometimes you index randomly (give me element #4,721), sometimes you insert/remove at the ends constantly, sometimes in the middle. No single memory layout is optimal for all of these. **Sequence containers** give you a menu of layouts, each optimized for a different access pattern, behind a mostly-uniform interface.

### Analogy: ways to organize a line of people

- **`std::array`** = a fixed row of numbered chairs bolted to the floor. Exactly N seats, decided at build time. Instant "who's in seat 4?" but you can't add a 6th chair.
- **`std::vector`** = a row of chairs you can extend, but when you run out you must **move everyone to a bigger room** (reallocation). Instant seat lookup; cheap to add at the back; expensive to insert in the middle (everyone shuffles down).
- **`std::deque`** = several **separate rows** in different rooms, with a directory (map) saying "row 1 is here, row 2 is there." Cheap to add people at either end (open a new room), instant-ish lookup via the directory, but rows aren't one continuous block.
- **`std::list`** = people in a **conga line holding hands both ways** (each knows the person ahead and behind). To find person #4,721 you walk the line (slow). But you can splice two conga lines together instantly, and inserting someone mid-line is just re-joining four hands.
- **`std::forward_list`** = a conga line holding hands **one way only** (each knows only the next person). Lighter (one hand each), but you can't walk backward.

### Why this menu exists

Because **memory layout dictates performance**, and access patterns vary. Contiguous memory (array/vector) is cache-friendly and index-friendly but rigid for middle-insertion. Node-based memory (list) is flexible for splicing but murder on the cache. The STL refuses to pretend one size fits all; it hands you the trade-offs explicitly. Your #1 job as an SDE-II is picking correctly — that is *the* Week-4 exit milestone.

---

## 4. Complete Explanation (Theory)

### 4.1 What "sequence container" means

A **sequence container** stores elements in a **linear order** that *you* control by position (as opposed to associative containers, which order by key/hash — Ch 24). The order of elements is the order you inserted them; there is a well-defined "first" and "last." The five standard sequence containers:

| Container | Header | Memory layout | Iterator category |
|-----------|--------|---------------|-------------------|
| `std::array<T,N>` | `<array>` | fixed contiguous (on stack/inline) | contiguous / random-access |
| `std::vector<T>` | `<vector>` | dynamic contiguous (one heap block) | contiguous / random-access |
| `std::deque<T>` | `<deque>` | segmented (blocks + index map) | random-access (not contiguous) |
| `std::list<T>` | `<list>` | doubly linked nodes | bidirectional |
| `std::forward_list<T>` | `<forward_list>` | singly linked nodes | forward |

### 4.2 `std::array` — fixed-size stack array

`std::array<T, N>` is a **zero-overhead wrapper around a C array** `T[N]`. Its size `N` is a **compile-time constant** — part of the type. It does **not** allocate on the heap; storage lives wherever the array object lives (stack, static, or inside another object).

Why prefer it over a raw `T[N]`?

- It **knows its size** (`a.size()`), doesn't decay to a pointer when passed around, supports `begin()/end()`, works with algorithms and range-for, and can be copied/assigned/compared as a value.
- `std::array<int,3> a{1,2,3};` — `sizeof(a) == 3*sizeof(int)`; no pointer, no capacity field, no heap.

Limitations: size is fixed at compile time; no `push_back`. Use it when the count is known and small-to-moderate and you want value semantics without heap cost (coordinates, RGBA, fixed lookup tables).

### 4.3 `std::vector` — the dynamic array (default choice)

`std::vector<T>` is a **contiguous, growable array**. Internally it holds three pointers (conceptually):

```text
   struct vector {
       T* begin_;      // start of the element block
       T* end_;        // one-past-last element        (size    = end_ - begin_)
       T* cap_;        // one-past-last allocated slot  (capacity = cap_ - begin_)
   };
```

- **`size()`** = number of constructed elements = `end_ - begin_`.
- **`capacity()`** = number of slots currently allocated = `cap_ - begin_`.
- Elements occupy **one contiguous heap block**, so `&v[i] == &v[0] + i` — it's a real C array under the hood (`v.data()` gives the pointer; safe for C APIs).

Because storage is contiguous:
- **Random access `v[i]`** is O(1) pointer arithmetic and cache-friendly.
- **`push_back`** is amortized O(1) (see 4.4).
- **Insert/erase in the middle** is O(n) — all following elements must shift.
- Iterators are **contiguous** (essentially pointers).

`std::vector<bool>` is a **special-case space optimization** (bit-packed) — it is *not* a real container of `bool` and does not give real references; avoid it when you need `bool&` or `data()` (use `std::vector<char>` or `std::deque<bool>` / `std::bitset`).

### 4.4 Vector growth, capacity, amortized O(1)

When `push_back` is called and `size == capacity`, the vector must **grow**:

1. Allocate a **new, larger block** (typically `capacity * growth_factor`, factor ≈ 1.5 on MSVC, 2 on libstdc++/libc++).
2. **Move (or copy)** every existing element into the new block.
3. Destroy the old elements and free the old block.
4. Append the new element.

This single `push_back` is O(n) — but it happens rarely. **Amortized analysis** proves the *average* cost per `push_back` over many operations is O(1):

> Suppose growth factor 2, starting capacity 1. To reach size `n`, reallocations happen at sizes 1, 2, 4, 8, …, n, copying `1 + 2 + 4 + … + n ≈ 2n` elements *total*. Spread across `n` push_backs, that's ≈ 2 copies each → **O(1) amortized**.

Key consequences:
- **`reserve(k)`** pre-allocates capacity for `k` elements, eliminating reallocations (and the invalidation they cause) during a known-size fill. Use it whenever you know the final size.
- **Growth factor trade-off:** factor 2 wastes up to ~50% memory but reallocates less; factor 1.5 wastes less and can reuse freed blocks better (a subtle allocator interaction). Both are amortized O(1).
- **`shrink_to_fit()`** *requests* (non-binding) that capacity be reduced to size.
- **Reallocation invalidates ALL iterators, pointers, and references** into the vector — the #1 vector bug.
- Whether relocation **moves or copies** depends on the element's move constructor being `noexcept`. If move can throw, vector **copies** for the strong exception guarantee (see Ch 11 / §11 here). Mark your move constructors `noexcept`.

### 4.5 `std::deque` — double-ended queue

`std::deque<T>` (pronounced "deck") supports **O(1) insertion/removal at both front and back**, plus O(1) random access — but it is **not contiguous**. Typical implementation:

- Elements live in fixed-size **chunks/blocks** (e.g., 512 bytes worth).
- A **map** (an array of pointers) indexes the blocks in order.
- Growing at either end allocates a new block and updates the map; existing blocks don't move.

```text
   map (array of block pointers)
   [ * ][ * ][ * ][ * ]
     │    │    │    │
     ▼    ▼    ▼    ▼
   [b0] [b1] [b2] [b3]     each block holds a contiguous run of elements
```

Consequences:
- **`push_front`/`push_back`** are O(1) (no shifting; maybe a new block + map update).
- **`operator[]`** is O(1) but slightly slower than vector: compute block index, then offset within block (two indirections).
- **Not contiguous:** `deque` has **no `data()`** and you can't hand it to a C array API.
- **Insert/erase in the middle** is O(n) (shift within, up to half the deque).
- **Iterator invalidation is nastier**: inserting at the ends invalidates *iterators* (map may reallocate) but keeps *references/pointers* to existing elements valid; middle operations invalidate everything. (See 4.8.)

Use `deque` when you need a **FIFO queue** with fast both-ends operations, or a growable sequence where you don't need contiguity/`data()`.

### 4.6 `std::list` — doubly linked list

`std::list<T>` is a **doubly linked list**: each element sits in its own heap-allocated **node** holding the value plus **two pointers** (`prev`, `next`).

```text
   nullptr ◄─┐        ┌───────┐        ┌───────┐        ┌───────┐
             prev ◄───┤ prev  │◄───────┤ prev  │◄───────┤ prev  │
   [head]───►│ 10    │────────►│ 20    │────────►│ 30    │───►nullptr
             │ next  ├───────► │ next  ├───────► │ next  │
             └───────┘         └───────┘         └───────┘
```

Properties:
- **O(1) insert/erase anywhere** *given an iterator to the position* — just relink four pointers; no shifting.
- **O(1) `splice`** — move a range of nodes from one list to another by pointer surgery, **without copying or moving elements**. This is `list`'s superpower.
- **No random access** — reaching element `k` is O(k) (bidirectional iterators only; no `v[i]`, no `std::sort` — use member `list::sort`).
- **Iterators/references never invalidated** by insert or by erasing *other* elements; only the erased element's iterator is invalidated.
- **Cache-hostile**: nodes scattered across the heap → pointer chasing → frequent cache misses; ~3× memory overhead per element (two pointers + allocation header).

Special members: `splice`, `merge`, `remove`/`remove_if`, `unique`, `reverse`, `sort` — all node-pointer operations that don't invalidate other iterators.

Use `list` only when you **frequently splice/insert/erase in the middle with an iterator already in hand**, and you rarely traverse randomly. In practice this is **rare** — `vector` usually wins even for middle insertion at small/medium sizes due to cache locality.

### 4.7 `std::forward_list` — singly linked list

`std::forward_list<T>` is a **singly linked list**: each node holds the value + **one** `next` pointer. It's the most memory-frugal node container.

- **Forward iterators only** — no `--`, no `rbegin`, no `size()` in O(1) (it deliberately omits `size()` to stay minimal; `std::distance` is O(n)).
- Insert/erase use **`_after` variants** (`insert_after`, `erase_after`, `emplace_after`) plus a **`before_begin()`** iterator, because you can only relink the *next* pointer.
- Same O(1) splice/insert-with-iterator benefits as `list`, at lower memory cost, but even less convenient.

Use `forward_list` only in memory-constrained scenarios where you need a singly linked list and never traverse backward. It's niche.

### 4.8 Iterator/reference invalidation rules

This is the single most-tested topic. Learn the table cold.

| Operation | `vector` | `deque` | `list` / `forward_list` | `array` |
|-----------|----------|---------|-------------------------|---------|
| `push_back`/`emplace_back` | **iters+refs invalid if realloc**; else end iter only | **iters invalid**; refs stay valid | no invalidation | N/A |
| `push_front` | N/A (no push_front) | **iters invalid**; refs stay valid | no invalidation | N/A |
| `insert` (middle) | all at/after point (and all if realloc) | **all invalid** | no invalidation (except none) | N/A |
| `erase` (middle) | iters+refs at/after erase point | **all invalid** (except at ends) | only the erased element | N/A |
| `pop_back` | end/erased only | erased only | erased only | N/A |
| `pop_front` | N/A | front iters/refs of erased only | erased only | N/A |
| `reserve`/`shrink_to_fit` | **all invalid if capacity changes** | N/A | N/A | N/A |
| `clear` | all invalid | all invalid | all invalid | N/A |
| `resize` (grow beyond cap) | **all invalid** (realloc) | iters invalid | no (only affects added/removed) | N/A |

Memory rule of thumb:
- **`vector`**: reallocation is the danger — any growth past `capacity()` invalidates everything.
- **`deque`**: end insertion keeps **references** valid but invalidates **iterators**; middle ops invalidate all.
- **`list`/`forward_list`/node-based**: rock-solid stability — only the erased node dies.

### 4.9 Complexity tables per container

**Random access `[i]`:**

| Container | `operator[]` |
|-----------|:------------:|
| `array` | O(1) |
| `vector` | O(1) |
| `deque` | O(1) (2 indirections) |
| `list` | ✗ (O(n) via traversal) |
| `forward_list` | ✗ (O(n) via traversal) |

**Insert / erase costs:**

| Operation | `array` | `vector` | `deque` | `list` | `forward_list` |
|-----------|:-------:|:--------:|:-------:|:------:|:--------------:|
| `push_back` | ✗ | O(1) amortized | O(1) | O(1) | ✗ (use after) |
| `push_front` | ✗ | O(n) | O(1) | O(1) | O(1) (`push_front`) |
| insert middle (have iter) | ✗ | O(n) | O(n) | **O(1)** | **O(1)** (`_after`) |
| erase middle (have iter) | ✗ | O(n) | O(n) | **O(1)** | **O(1)** (`_after`) |
| erase by value (search+erase) | ✗ | O(n) | O(n) | O(n) | O(n) |
| `pop_back` | ✗ | O(1) | O(1) | O(1) | ✗ |
| `pop_front` | ✗ | O(n) | O(1) | O(1) | O(1) |
| find (unsorted) | O(n) | O(n) | O(n) | O(n) | O(n) |
| `splice` | ✗ | ✗ | ✗ | **O(1)** | **O(1)** |
| memory overhead / element | none | none (amortized) | small (block) | ~2 ptrs + header | ~1 ptr + header |
| contiguous / cache | best | best | medium | poor | poor |

**Space:** `array` = exactly N·sizeof(T); `vector` = size·sizeof(T) up to capacity·sizeof(T); `list` ≈ N·(sizeof(T)+2 pointers+alloc header).

### 4.10 Choosing the right sequence container

Decision guide (memorize the flow):

```text
Need fixed compile-time size, no heap?           → std::array
Default / need index + cache + push_back?         → std::vector   (90% of the time)
Need O(1) push/pop at BOTH ends (a queue)?        → std::deque
Need O(1) splice / stable iterators / mid-insert
   with an iterator already in hand, rare random? → std::list
Same but memory-critical & only forward traversal?→ std::forward_list
```

**Default to `vector`.** Only deviate with a concrete reason. Even "lots of middle insertions" often favors `vector` for small/medium N because contiguous shifts beat cache-missing node walks. Measure.

### 4.11 Special members: `emplace`, `insert`, `erase`, `resize`, `assign`

- **`emplace_back(args...)`** constructs the element **in place** from constructor arguments — avoids a temporary + move that `push_back(T(args...))` would incur. Prefer `emplace_back` when constructing from arguments; `push_back` when you already have an object (or for clarity/implicit-conversion safety).
- **`insert(pos, value)`** / range / count overloads — returns an iterator to the first inserted element.
- **`erase(pos)`** / `erase(first,last)` — returns iterator to the element after the removed range. Use `it = c.erase(it);` in loops.
- **Erase–remove idiom** (pre-C++20) to delete all matching elements from a vector/deque in O(n):
  ```cpp
  v.erase(std::remove(v.begin(), v.end(), value), v.end());       // remove value
  v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());     // remove by predicate
  ```
  C++20 adds free functions `std::erase(v, value)` and `std::erase_if(v, pred)` that do this in one call.
- **`resize(n)`** grows (default-constructing new elements) or shrinks (destroying tail). **`reserve(n)`** only changes capacity, not size.
- **`assign(...)`** replaces all contents (from count+value, a range, or an initializer list).
- **`front()`/`back()`** access ends (UB if empty); **`at(i)`** is bounds-checked (throws `std::out_of_range`), `operator[]` is not.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Vector growth (size vs capacity, reallocation)

```text
  push_back until full, then grow (factor 2):

  cap=2  [a][b]                     size=2 cap=2  (FULL)
  push_back(c):
     1) allocate new block cap=4
     2) MOVE a,b into it, append c
     3) free old block
  cap=4  [a][b][c][ ]              size=3 cap=4

  push_back(d):
  cap=4  [a][b][c][d]              size=4 cap=4  (FULL)
  push_back(e): grow to cap=8, move 4 elems, append e
  cap=8  [a][b][c][d][e][ ][ ][ ]  size=5 cap=8

  Total elements MOVED to reach size n ≈ 2n  → amortized O(1) per push_back.
  ⚠ Every grow reallocates → ALL iterators/pointers/refs invalidated.
```

### 5.2 Vector memory (contiguous, 3 pointers)

```text
   vector object (24 bytes on 64-bit, three pointers)
   ┌────────┬────────┬────────┐
   │ begin_ │ end_   │ cap_   │
   └───┬────┴───┬────┴───┬────┘
       │        │        │
       ▼        ▼        ▼
   heap: [ 10 ][ 20 ][ 30 ][ // ][ // ]
          ^begin       ^end        ^cap
   size = end_-begin_ = 3 ; capacity = cap_-begin_ = 5
```

### 5.3 Deque block map

```text
   deque: push_front/back add blocks at the ends; map indexes blocks.

     front                                         back
       │                                             │
   map [ • ][ • ][ • ][ • ]      (array of block pointers)
        │    │    │    │
        ▼    ▼    ▼    ▼
      [_ _ 7 8][1 2 3 4][5 6 _ _][ ...]   fixed-size blocks
             ^front elem                 ^back elem
   operator[] = pick block (i / block_size), then offset (i % block_size)
   push_front/back = O(1); NOT contiguous → no data().
```

### 5.4 Doubly vs singly linked node

```text
  std::list node (doubly linked):        std::forward_list node (singly linked):
  ┌──────┬───────┬──────┐                ┌───────┬──────┐
  │ prev │ value │ next │                │ value │ next │
  └──────┴───────┴──────┘                └───────┴──────┘
  insert/erase = relink 4 pointers       insert/erase = relink via _after ops
  O(1) with iterator; refs stable        O(1); forward only, no size()
```

### 5.5 Erase–remove idiom (why it's two steps)

```text
  remove(v, 2):  std::remove shifts kept elements left, returns "new logical end"
     before: [1][2][3][2][4]
     after remove: [1][3][4][?][?]   returns iterator here ─┘  (junk tail)
                             ^new_end
  then v.erase(new_end, v.end()) physically drops the tail:
     result: [1][3][4]
  (C++20: std::erase(v,2) does both.)
```

---

## 6. Syntax Reference

```cpp
#include <array>
#include <vector>
#include <deque>
#include <list>
#include <forward_list>
#include <algorithm>   // remove, remove_if
#include <iterator>

// ---------- std::array ----------
std::array<int,3> a{1,2,3};
a[0]=10; a.at(2); a.front(); a.back(); a.size(); a.data();

// ---------- std::vector ----------
std::vector<int> v{1,2,3};
v.push_back(4);            // amortized O(1)
v.emplace_back(5);         // construct in place
v.reserve(100);            // pre-allocate capacity (no size change)
v.resize(10);              // change SIZE (default-inits new)
v.capacity(); v.size(); v.shrink_to_fit();
v.insert(v.begin()+1, 99); // O(n)
v.erase(v.begin());        // O(n); returns next iterator
v[2]; v.at(2);             // [] unchecked, at() throws if OOB
v.front(); v.back(); v.data();
std::erase(v, 99);              // C++20 remove all == 99
std::erase_if(v, [](int x){return x%2==0;}); // C++20
// pre-C++20 erase-remove:
v.erase(std::remove(v.begin(), v.end(), 3), v.end());

// ---------- std::deque ----------
std::deque<int> dq{1,2,3};
dq.push_front(0);          // O(1)
dq.push_back(4);           // O(1)
dq.pop_front(); dq.pop_back();
dq[2];                     // O(1), no data()

// ---------- std::list ----------
std::list<int> l{3,1,2};
l.push_front(0); l.push_back(9);
l.sort();                  // member sort (no std::sort!)
l.unique(); l.reverse(); l.remove(9);
std::list<int> other{7,8};
l.splice(l.end(), other);  // O(1) move all nodes of `other` into l

// ---------- std::forward_list ----------
std::forward_list<int> f{1,2,3};
f.push_front(0);
auto it = f.before_begin();
f.insert_after(it, 42);    // insert at front via before_begin
f.erase_after(f.begin());  // erase the element AFTER begin
// note: no size(), no push_back, no operator[]
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Vector size vs capacity and growth

```cpp
// ex1_growth.cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v;
    std::size_t last = v.capacity();
    std::cout << "start size=" << v.size() << " cap=" << v.capacity() << '\n';
    for (int i = 0; i < 10; ++i) {
        v.push_back(i);
        if (v.capacity() != last) {
            std::cout << "grew at size " << v.size()
                      << " -> capacity " << v.capacity() << '\n';
            last = v.capacity();
        }
    }
    std::cout << "final size=" << v.size() << " cap=" << v.capacity() << '\n';
}
```

Possible output (growth factor is implementation-defined; libstdc++ doubles):

```text
start size=0 cap=0
grew at size 1 -> capacity 1
grew at size 2 -> capacity 2
grew at size 3 -> capacity 4
grew at size 5 -> capacity 8
grew at size 9 -> capacity 16
final size=10 cap=16
```

Each "grew" line is a reallocation that moved all elements and invalidated iterators.

### Example 2 — `reserve` eliminates reallocations (and invalidation)

```cpp
// ex2_reserve.cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v;
    v.reserve(10);                    // one allocation up front
    const int* base = v.data();       // pointer to storage
    bool moved = false;
    for (int i = 0; i < 10; ++i) {
        v.push_back(i);
        if (v.data() != base) moved = true;
    }
    std::cout << "reallocated during fill? " << (moved ? "yes" : "no") << '\n';
    std::cout << "size=" << v.size() << " cap=" << v.capacity() << '\n';
}
```

```text
reallocated during fill? no
size=10 cap=10
```

With `reserve`, `data()` never changed — no reallocation, so any pointers taken after `reserve` stay valid through the fill.

### Example 3 — `push_back` vs `emplace_back` (avoiding a temporary)

```cpp
// ex3_emplace.cpp
#include <vector>
#include <string>
#include <iostream>

struct Widget {
    std::string name;
    int id;
    Widget(std::string n, int i) : name(std::move(n)), id(i) {
        std::cout << "construct " << name << '\n';
    }
    Widget(const Widget& o) : name(o.name), id(o.id) {
        std::cout << "COPY " << name << '\n';
    }
    Widget(Widget&& o) noexcept : name(std::move(o.name)), id(o.id) {
        std::cout << "move " << name << '\n';
    }
};

int main() {
    std::vector<Widget> v;
    v.reserve(2);                      // avoid growth noise
    std::cout << "-- push_back(temp) --\n";
    v.push_back(Widget("A", 1));       // construct temp, then move into vector
    std::cout << "-- emplace_back(args) --\n";
    v.emplace_back("B", 2);            // construct directly in the vector
}
```

```text
-- push_back(temp) --
construct A
move A
-- emplace_back(args) --
construct B
```

`emplace_back` skipped the extra move by constructing in place.

### Example 4 — Erase–remove idiom and C++20 `std::erase`

```cpp
// ex4_erase.cpp
#include <vector>
#include <algorithm>
#include <iostream>

void print(const std::vector<int>& v){
    for(int x : v) std::cout << x << ' ';
    std::cout << '\n';
}

int main() {
    std::vector<int> v{1,2,3,2,4,2,5};

    // Classic erase-remove: delete all 2s
    std::vector<int> a = v;
    a.erase(std::remove(a.begin(), a.end(), 2), a.end());
    std::cout << "erase-remove: "; print(a);

    // C++20 one-liner
    std::vector<int> b = v;
    std::erase(b, 2);
    std::cout << "std::erase:   "; print(b);

    // Remove by predicate (evens)
    std::vector<int> c = v;
    std::erase_if(c, [](int x){ return x % 2 == 0; });
    std::cout << "erase_if even:"; print(c);
}
```

```text
erase-remove: 1 3 4 5
std::erase:   1 3 4 5
erase_if even:1 3 5
```

### Example 5 — Deque as a double-ended structure

```cpp
// ex5_deque.cpp
#include <deque>
#include <iostream>

int main() {
    std::deque<int> dq;
    dq.push_back(2);
    dq.push_back(3);
    dq.push_front(1);   // O(1) at the front — vector can't do this cheaply
    dq.push_front(0);
    for (std::size_t i = 0; i < dq.size(); ++i)
        std::cout << dq[i] << ' ';   // O(1) random access
    std::cout << '\n';
    dq.pop_front();
    dq.pop_back();
    std::cout << "front=" << dq.front() << " back=" << dq.back() << '\n';
}
```

```text
0 1 2 3
front=1 back=2
```

### Example 6 — `list::splice` (O(1) transfer, no element moves)

```cpp
// ex6_splice.cpp
#include <list>
#include <iostream>

void print(const std::list<int>& l){
    for(int x : l) std::cout << x << ' ';
    std::cout << '\n';
}

int main() {
    std::list<int> a{1,2,3};
    std::list<int> b{10,20,30};

    auto it = a.begin();
    std::advance(it, 2);            // point before '3'
    a.splice(it, b);                // move ALL of b into a before '3', O(1)

    std::cout << "a: "; print(a);   // 1 2 10 20 30 3
    std::cout << "b empty? " << (b.empty() ? "yes" : "no") << '\n';
}
```

```text
a: 1 2 10 20 30 3
b empty? yes
```

No integers were copied or moved — only node pointers were rewired. That's `list`'s unique O(1) splice.

### Example 7 — Iterator invalidation caught in the act

```cpp
// ex7_invalidation.cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v{1,2,3};
    v.reserve(3);                       // capacity exactly 3, full
    int* p = &v[0];
    std::cout << "before: *p=" << *p << " data=" << (void*)v.data() << '\n';
    v.push_back(4);                     // FORCES reallocation -> p dangles
    std::cout << "after : data=" << (void*)v.data()
              << " (p is now dangling; reading *p is UB)\n";
    std::cout << "correct value via v[0]=" << v[0] << '\n';
}
```

```text
before: *p=1 data=0x...aaa
after : data=0x...bbb (p is now dangling; reading *p is UB)
correct value via v[0]=1
```

The `data()` address changed → the saved pointer `p` no longer points at live storage. Never keep raw pointers/iterators across a potential reallocation.

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 1** (`push_back` growth) with growth factor 2, focusing on what memory does.

**State: `size=0, cap=0`.** No allocation yet.

**`push_back(0)`:** `size(0) == cap(0)` → must grow. Allocate block of **cap 1**. Construct `0` at index 0. Now `size=1, cap=1`.

```text
   [0]           size=1 cap=1  (FULL)
```

**`push_back(1)`:** full → grow to **cap 2**. Allocate new block, **move** `0` over, free old, append `1`. `size=2, cap=2`.

```text
   [0][1]        size=2 cap=2  (FULL)   (1 element moved)
```

**`push_back(2)`:** full → grow to **cap 4**. Move `0,1`, append `2`. `size=3, cap=4`.

```text
   [0][1][2][ ]  size=3 cap=4          (2 elements moved)
```

**`push_back(3)`:** space available (`3 < 4`) → just construct `3`. **No move, no realloc.** `size=4, cap=4`.

**`push_back(4)`:** full → grow to **cap 8**. Move `0,1,2,3`, append `4`. `size=5, cap=8`. (4 elements moved.)

**Counting moves to reach size 5:** 1 + 2 + 4 = 7 moves total over 5 push_backs ≈ 1.4 moves each. As `n` grows the ratio approaches a constant (≈2 for factor-2 growth) → **amortized O(1)**.

**Invalidation checkpoint:** at each "grow" step the block address changed, so any iterator/pointer/reference obtained before that push_back is now dangling. This is precisely why Example 7 crashes conceptually and why `reserve` (Example 2) fixes it — it pre-pays all the growth so the address is stable.

**Move vs copy checkpoint:** the "move" steps only *move* (not copy) because `int` is trivially movable. For a class type, the vector moves **only if** the move constructor is `noexcept`; otherwise it *copies* to preserve the strong exception guarantee (see §11). This is why `noexcept` move constructors matter for performance.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03/11) | Modern (C++17/20) |
|--------|----------------------|-------------------|
| Fixed array with size | raw `T[N]` (decays to pointer) | `std::array<T,N>` (knows size, value semantics) |
| Adding constructed element | `push_back(T(args))` (temp + copy/move) | `emplace_back(args)` (in-place, C++11+) |
| Removing all matches | erase–remove idiom (two calls) | `std::erase(v,val)` / `std::erase_if(v,pred)` (C++20) |
| Growth relocation | copies elements | **moves** if move ctor is `noexcept` (C++11+) |
| Init | `push_back` in a loop | braced init lists `{1,2,3}` (C++11) |
| Iterating | index or explicit iterators | range-for; C++20 ranges algorithms |
| Getting raw pointer | `&v[0]` (UB if empty) | `v.data()` (safe, returns valid ptr even if empty in C++11+) |
| Size type mishaps | unsigned `size()` pitfalls | `std::ssize(v)` (signed, C++20) |
| `list` sort | `l.sort()` | same, plus ranges/`std::ranges` for other containers |

```cpp
// Modern removal (C++20) vs legacy
std::erase_if(v, [](int x){ return x < 0; });          // modern
v.erase(std::remove_if(v.begin(), v.end(),             // legacy
        [](int x){ return x < 0; }), v.end());
```

`noexcept` move constructors became a performance contract: without them, `vector` growth silently copies. Always mark moves `noexcept` when they truly can't throw.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Dynamic array | `std::vector` | manual `malloc`/`realloc` | `ArrayList` | `Vec<T>` | `list` |
| Fixed array | `std::array<T,N>` | `T[N]` | `T[]` | `[T; N]` | `array` module / `tuple` |
| Double-ended | `std::deque` | manual | `ArrayDeque` | `VecDeque` | `collections.deque` |
| Doubly linked list | `std::list` | manual | `LinkedList` | `LinkedList` | (rare; use deque) |
| Growth strategy | geometric (×1.5–2), amortized O(1) | manual `realloc` | ×1.5 amortized | ×2 amortized | over-allocates, amortized O(1) |
| Contiguous guarantee | vector/array yes; deque no | array yes | array yes; ArrayList yes | Vec yes | CPython list = array of pointers (not values) |
| Invalidation model | explicit UB footgun | dangling pointers | fail-fast iterators | borrow checker prevents | RuntimeError on resize-during-iter |
| `emplace`-style in-place | `emplace_back` | N/A | N/A | `push` (moves) | `append` |
| Bounds checking | `at()` throws; `[]` UB | none | throws `IndexOutOfBounds` | panics on `[]`; `get()` returns Option | raises IndexError |

**Big picture:** C++'s `vector` ≈ Java `ArrayList` ≈ Rust `Vec` ≈ Python `list` (with the caveat that a CPython `list` stores *pointers* to objects, not values inline, so it's less cache-friendly than a C++ `vector<int>`). C++ uniquely exposes `capacity`/`reserve` and the invalidation footgun that Rust's borrow checker and Java's fail-fast iterators guard against.

---

## 11. Compiler Behavior & Memory Implications

- **`sizeof(std::vector<T>)`** is typically **3 pointers = 24 bytes** on 64-bit (begin/end/cap), regardless of how many elements it holds — the elements live on the heap.
- **`sizeof(std::array<T,N>) == N*sizeof(T)`** exactly (plus possible padding) — no pointers, no heap; it can live entirely on the stack. A `std::array<int,4>` is 16 bytes, just like `int[4]`.
- **`sizeof(std::deque<T>)`** is larger (map pointer, size, block bookkeeping — often ~40–80 bytes), and each block is a separate allocation.
- **`std::list` node** = `sizeof(T)` + 2 pointers + allocator/heap header (often 16–32 bytes overhead per element on 64-bit). For `list<int>` you might pay 40 bytes to store 4 bytes of data — 10× overhead.
- **Growth relocation & `noexcept`:** during reallocation, `vector` uses `std::move_if_noexcept` — it **moves** elements only if `T`'s move constructor is `noexcept` (or `T` isn't copyable); otherwise it **copies** to keep the strong exception guarantee. Mark move constructors `noexcept`.
- **`std::vector<bool>`** is bit-packed (1 bit/element) and returns a **proxy reference**, not `bool&`. It breaks generic code expecting `T&` and has no `data()`. It's a historical mistake baked into the standard.
- **Empty-base / no allocation for empty containers:** a default-constructed `vector` allocates nothing (cap 0); the first `push_back` triggers the first allocation.
- **Cache lines (~64 bytes):** vector/array traversal streams through contiguous cache lines (prefetcher-friendly). List/forward_list scatter nodes → each `++it` may miss the cache → often an order of magnitude slower in practice despite matching Big-O.

---

## 12. Performance Considerations

- **Default to `vector`.** Contiguity gives cache locality that dominates Big-O ties. A `vector` "O(n) middle insert" often beats a `list` "O(1) insert" once you count the O(n) traversal to *find* the position plus cache misses.
- **`reserve` before bulk inserts.** Turns N reallocations into 1; also prevents mid-loop invalidation. Huge win for known sizes.
- **`emplace_back` over `push_back(T(...))`** to skip a temporary; but for existing objects, `push_back(std::move(obj))`.
- **Mark move constructors `noexcept`** so vector growth moves instead of copies.
- **`shrink_to_fit`** to release excess capacity after a big shrink (non-binding request).
- **Avoid `vector::insert/erase` in the middle in hot loops** — O(n) shifts. Batch operations, or use the erase–remove idiom (single O(n) pass) instead of erasing one-by-one (O(n²)).
- **`deque`** for FIFO/queue workloads (fast both ends) but remember: no `data()`, slightly slower `[]`, and messier iterator invalidation.
- **`list`** only when O(1) splice or guaranteed iterator/reference stability across inserts is a hard requirement; otherwise it usually loses.
- **`forward_list`** for extreme memory frugality with forward-only traversal.
- **Measure** with realistic sizes and access patterns; micro-benchmarks and Big-O both mislead in isolation.

---

## 13. Common Mistakes

- **Holding an iterator/pointer/reference across a `vector` reallocation** (`push_back`, `insert`, `reserve`, `resize`) → dangling → UB. Re-fetch after mutation or `reserve` first.
- **`erase` in a loop then `++it`** → UB. Use `it = v.erase(it);` and don't increment on that branch.
- **Erasing one-by-one in a loop** (O(n²)) instead of the erase–remove idiom / `std::erase_if` (O(n)).
- **Using `operator[]` out of bounds** (UB, no check). Use `at()` when you want an exception.
- **Calling `std::sort` on a `list`** — bidirectional iterators. Use member `l.sort()`.
- **Expecting `deque` to be contiguous** — it isn't; there's no `data()`.
- **Assuming `reserve` changes `size()`** — it changes only `capacity()`. Use `resize` to change size.
- **Relying on `vector<bool>` giving `bool&`** — it returns a proxy; breaks `auto&`/`data()`/generic code.
- **Forgetting `noexcept` on move constructors** → vector growth copies instead of moves (silent perf loss).
- **Using `forward_list` and expecting `size()`/`push_back`/`operator[]`** — it has none; use `_after` operations and `before_begin()`.
- **`push_front` on a `vector`** — no such member (and would be O(n)); use `deque` or `insert(begin(),...)` sparingly.
- **Reference to `front()/back()` of an empty container** — UB; check `empty()` first.

---

## 14. Best Practices & Coding Standards

- **`vector` is the default sequence container** (Core Guidelines SL.con.2). Justify any other choice.
- **Use `std::array` for fixed-size** collections instead of C arrays (SL.con.1) — it keeps value semantics and size info.
- **`reserve` when the final size is known**; it removes reallocations and invalidation windows.
- **Prefer `emplace_back`** when building from constructor args; `push_back(std::move(x))` for existing objects.
- **Use `std::erase`/`std::erase_if`** (C++20) or the erase–remove idiom; never erase element-by-element in a loop.
- **Mark move constructors/assignment `noexcept`** when they can't throw (Core Guidelines C.66).
- **Use `at()` in code where an out-of-range index is a real possibility**; `[]` in hot, index-verified loops.
- **Don't cache iterators/pointers across mutations**; use return values of `insert`/`erase`.
- **Prefer `list::splice`/`merge`** over manual node juggling; that's the only reason to pick `list`.
- **Use signed sizes (`std::ssize`)** in index arithmetic to avoid unsigned wrap.
- **Pass sequences to functions as `std::span<T>` (C++20)** or iterator pairs for container-agnostic APIs.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"vector vs list — when each?"* — Want: vector by default (cache locality), list only for O(1) splice / stable iterators; and the insight that list often loses even for middle insertion.
- *"Why is `push_back` amortized O(1)? Prove it."* — Geometric growth, sum of moves ≈ 2n.
- *"What does `reserve` do vs `resize`?"* — capacity vs size; reserve prevents reallocation/invalidation.
- *"Iterator invalidation rules for vector/deque/list?"* — The table in 4.8, cold.
- *"How does deque get O(1) at both ends and O(1) indexing without contiguity?"* — Block map structure.
- *"Difference between `emplace_back` and `push_back`?"* — In-place construction vs temporary + move.
- *"Why mark move constructors `noexcept`?"* — Vector growth moves only if noexcept, else copies.
- *"What's wrong with `vector<bool>`?"* — Proxy references, not a real container.

**Real industry usage:**

- **`vector`** is the workhorse of virtually all C++ codebases (game engines, browsers, databases, HFT) precisely for cache performance.
- **`deque`** underlies `std::queue`/`std::stack` defaults and is used for work queues.
- **`list`/`forward_list`** appear in intrusive-list-heavy kernels and allocators, LRU caches (list + hash map, Ch 53), and places needing splice or pointer stability — but plain `std::list` is comparatively rare in perf-critical code (intrusive lists are preferred).
- **`array`** is ubiquitous for small fixed data (matrices, RGBA, protocol headers) with zero heap cost.

---

## 16. FAQs

**Q: Is `std::vector` guaranteed contiguous?**
A: Yes. `&v[i] == v.data() + i` for all valid `i`. That's why it interoperates with C APIs via `v.data()`. `deque` is *not* contiguous.

**Q: What's the difference between `size()` and `capacity()`?**
A: `size()` = number of elements you can access; `capacity()` = number of slots allocated before the next reallocation. `capacity() >= size()` always.

**Q: Does `reserve` construct elements?**
A: No. `reserve(n)` only ensures capacity ≥ n; `size()` is unchanged and no elements are constructed. `resize(n)` changes `size()` and constructs/destroys elements.

**Q: When exactly are vector iterators invalidated?**
A: On any reallocation (growth past capacity via `push_back`/`insert`/`resize`/`reserve`), and for `insert`/`erase` the iterators at/after the modification point. If no reallocation, `push_back` invalidates only `end()`.

**Q: Why can't I `std::sort` a `std::list`?**
A: `std::sort` needs random-access iterators; `list` provides bidirectional. Use the member `list::sort` (a merge sort that relinks nodes).

**Q: `emplace_back` vs `push_back` — always use emplace?**
A: Use `emplace_back` when constructing from arguments (avoids a temporary). Use `push_back` when you already have the object, or to avoid surprising implicit conversions (`emplace_back` can call explicit constructors you didn't intend).

**Q: Is `std::list` faster for insertion than `std::vector`?**
A: Only if you already hold an iterator at the position. If you must *find* the position first, both are O(n), and vector usually wins due to cache locality. `list` wins clearly for O(1) `splice`.

**Q: What container backs `std::stack`/`std::queue`?**
A: By default `std::deque` (Ch 25). `std::stack` can also use `vector`; `std::priority_queue` uses `vector`.

**Q: How do I remove elements while iterating safely?**
A: Use `it = c.erase(it);` (advances past the removed element) for node/vector containers, or better, `std::erase_if(c, pred)` (C++20) for a single clean pass.

**Q: Why does my class get copied instead of moved during vector growth?**
A: Your move constructor isn't `noexcept`. Vector uses `move_if_noexcept` and falls back to copying to preserve exception safety. Add `noexcept`.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt first.

### 17.1 Multiple Choice (20)

1. Which sequence container has a compile-time fixed size?
   A) vector B) deque C) array D) list
2. `std::vector` stores elements:
   A) In linked nodes B) Contiguously C) In blocks with a map D) In a tree
3. Amortized complexity of `vector::push_back`:
   A) O(n) B) O(log n) C) O(1) D) O(n log n)
4. `reserve(100)` changes:
   A) size B) capacity C) both D) neither
5. Which invalidates ALL vector iterators?
   A) `operator[]` B) reallocation on growth C) `at()` D) `front()`
6. Which container gives O(1) `push_front`?
   A) vector B) array C) deque D) none
7. `std::list` provides which iterator category?
   A) random-access B) bidirectional C) forward D) input
8. O(1) transfer of nodes between lists is:
   A) merge B) splice C) copy D) assign
9. `std::forward_list` lacks which member?
   A) `push_front` B) `insert_after` C) `size()` in O(1) D) `before_begin()`
10. `deque` is NOT:
    A) double-ended B) random-access C) contiguous D) resizable
11. `emplace_back` differs from `push_back` by:
    A) being slower B) constructing in place from args C) returning void always D) invalidating less
12. Which fixes copying-instead-of-moving during vector growth?
    A) `const` move ctor B) `noexcept` move ctor C) `explicit` ctor D) `virtual` dtor
13. The erase–remove idiom removes matching elements in:
    A) O(1) B) O(log n) C) O(n) D) O(n²)
14. `std::array<int,4>` size in bytes (typical 64-bit):
    A) 8 B) 16 C) 24 D) 32
15. `sizeof(std::vector<int>)` typically:
    A) equals number of elements × 4 B) 24 (three pointers) C) 8 D) 0
16. Which container should back a FIFO queue?
    A) vector B) deque C) list D) array
17. `vector<bool>` returns from `operator[]`:
    A) `bool&` B) `const bool&` C) a proxy reference D) `bool*`
18. Erasing a middle element of a `list` invalidates:
    A) all iterators B) only the erased one C) all after it D) none
19. `resize(n)` where n > size grows by:
    A) leaving new slots uninitialized B) default-constructing new elements C) copying element 0 D) throwing
20. Best default sequence container:
    A) list B) deque C) vector D) forward_list

### 17.2 Output Prediction (10)

1.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3};
  std::cout<<v.size()<<' '<<(v.capacity()>=3); }
```
2.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v; v.reserve(5);
  std::cout<<v.size()<<' '<<v.capacity(); }
```
3.
```cpp
#include <vector>
#include <algorithm>
#include <iostream>
int main(){ std::vector<int> v{1,2,2,3,2};
  v.erase(std::remove(v.begin(),v.end(),2),v.end());
  for(int x:v) std::cout<<x; }
```
4.
```cpp
#include <deque>
#include <iostream>
int main(){ std::deque<int> d{2,3}; d.push_front(1); d.push_back(4);
  for(int x:d) std::cout<<x; }
```
5.
```cpp
#include <list>
#include <iostream>
int main(){ std::list<int> l{3,1,2}; l.sort();
  for(int x:l) std::cout<<x; }
```
6.
```cpp
#include <array>
#include <iostream>
int main(){ std::array<int,3> a{1,2,3};
  std::cout<<a.size()<<sizeof(a); }
```
7.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3}; v.resize(5);
  for(int x:v) std::cout<<x<<' '; }
```
8.
```cpp
#include <forward_list>
#include <iostream>
int main(){ std::forward_list<int> f{2,3};
  f.push_front(1); auto it=f.before_begin();
  f.insert_after(it,0); for(int x:f) std::cout<<x; }
```
9.
```cpp
#include <list>
#include <iostream>
int main(){ std::list<int> a{1,2}, b{3,4};
  a.splice(a.end(),b);
  std::cout<<a.size()<<b.size(); }
```
10.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{5,4,3,2,1};
  std::erase_if(v,[](int x){return x>3;});
  for(int x:v) std::cout<<x; }
```

### 17.3 Debugging (10)

1. `for(auto it=v.begin();it!=v.end();++it) if(*it==x) v.erase(it);` — crash. Fix?
2. Saved `int* p=&v[0];` then `v.push_back(...)` in a loop, later use `*p`. Bug?
3. `std::sort(l.begin(), l.end());` where `l` is a `std::list`. Fix?
4. `v.reserve(10);` then expect `v.size()==10`. Why wrong?
5. `std::forward_list<int> f; f.push_back(1);` — compile error. Why?
6. Class with throwing move ctor; vector growth is slow/copies. Fix?
7. `d.data()` on a `std::deque`. Compile error — why, and alternative?
8. Erasing all evens with a loop of single `erase` calls is O(n²). Better?
9. `std::array<int,3> a; a.push_back(4);` — error. Why?
10. `auto& r = v.front();` on possibly-empty vector. Hazard?

### 17.4 Coding (10)

1. Fill a `vector` with 1..1000 using `reserve` + `push_back`; print capacity growth count.
2. Implement the erase–remove idiom to delete negatives from a `vector<int>`.
3. Convert a `std::list<int>` to a sorted `std::vector<int>`.
4. Use a `deque` to implement a sliding-window max naive version (O(nk)).
5. Write a function that returns the k-th element of any sequence container using `std::next`.
6. Merge two sorted `std::list<int>`s with `merge` and print.
7. Use `std::array` for a 3×3 matrix (array of arrays); transpose it.
8. Given `vector<string>`, remove all empty strings with `std::erase`.
9. Implement `rotate_left(vector&, k)` using `std::rotate`.
10. Build a `forward_list<int>` from 1..5 using `push_front` + `reverse`.

### 17.5 Advanced Coding (5)

1. Empirically measure vector growth factor: track `capacity()` across pushes and print ratios.
2. Benchmark summing 10M ints in a `vector` vs `list`; explain the ratio via cache behavior.
3. Implement an LRU cache using `std::list` (recency order) + `std::unordered_map<key, list::iterator>`; O(1) get/put.
4. Write a generic `container_erase_if(c, pred)` that works for vector and list (SFINAE/if constexpr or overloads).
5. Demonstrate `move_if_noexcept`: make a type with a non-noexcept move + counting copy/move ctors; show vector growth copies, then add `noexcept` and show it moves.

### 17.6 Scenario-Based & Company Questions

1. **(Amazon-style)** "You process a stream, frequently appending and occasionally random-accessing by index. Pick a container and justify complexity + memory." *Expected: vector + reserve; O(1) amortized append, O(1) index, cache-friendly.*
2. **(Google-style)** "Prove `push_back` amortized O(1) and explain how growth factor affects memory vs reallocation frequency." *Expected: geometric series ≈2n moves; factor 2 vs 1.5 trade-off.*
3. **(Bloomberg/HFT-style)** "Justify vector over list for a hot inner loop even with frequent middle insertions." *Expected: cache locality; O(n) traversal to find position anyway; measure.*
4. **(Systems-style)** "Design a work queue with fast enqueue/dequeue at both ends. Which container and why?" *Expected: deque; O(1) both ends; note non-contiguity.*
5. **(Meta-style)** "A vector-holding-pointers bug crashes after growth. Root cause and 3 fixes." *Expected: reallocation invalidation; reserve, use indices, or a stable container / store by value.*

### 17.7 Answer Key

**MCQ:** 1‑C, 2‑B, 3‑C, 4‑B, 5‑B, 6‑C, 7‑B, 8‑B, 9‑C, 10‑C, 11‑B, 12‑B, 13‑C, 14‑B, 15‑B, 16‑B, 17‑C, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. `3 1` — size 3, capacity ≥ 3 is true (`1`).
2. `0 5` — reserve sets capacity to (at least) 5, size stays 0.
3. `13` — all 2s removed → `1 3` printed as `13`.
4. `1234` — deque front/back inserts.
5. `123` — member sort orders the list.
6. `312` — size is `3`, `sizeof` is `12` (3 ints) → prints `312`.
7. `1 2 3 0 0 ` — resize to 5 default-inits new ints to 0.
8. `0123` — inserted 1 at front, then 0 before begin.
9. `40` — a has 4 elements, b now 0 → prints `4` then `0`.
10. `321` — removes >3 (5,4), leaves 3,2,1.

**Debugging:**
1. `erase(it)` invalidates `it`; then `++it` is UB. Use `it = v.erase(it);` and only `++it` when not erasing (or use `std::erase(v,x)`).
2. `push_back` may reallocate → `p` dangles. Take pointer after all growth, `reserve` first, or use an index.
3. `list` iterators are bidirectional; use member `l.sort()`.
4. `reserve` changes capacity only, not size. Use `resize(10)` to make size 10.
5. `forward_list` has no `push_back` (singly linked). Use `push_front` or `insert_after`.
6. Mark the move constructor `noexcept` so vector growth moves; a throwing move forces copies.
7. `deque` is non-contiguous → no `data()`. Copy to a `vector` if you need contiguous storage.
8. Use erase–remove idiom / `std::erase_if(v, isEven)` — single O(n) pass instead of O(n²).
9. `std::array` has fixed size, no `push_back`. Use a `vector` if size must grow.
10. `front()` on empty vector is UB. Check `!v.empty()` first.

**Coding (sketches):**
1.
```cpp
std::vector<int> v; v.reserve(1000);
int grows=0; auto cap=v.capacity();
for(int i=1;i<=1000;++i){ v.push_back(i);
  if(v.capacity()!=cap){++grows;cap=v.capacity();} }
std::cout<<"grows="<<grows<<"\n";   // 0 because we reserved
```
2. `v.erase(std::remove_if(v.begin(),v.end(),[](int x){return x<0;}),v.end());`
3.
```cpp
std::vector<int> out(l.begin(), l.end());
std::sort(out.begin(), out.end());
```
4.
```cpp
for(size_t i=0;i+k<=v.size();++i){
  int m=*std::max_element(v.begin()+i, v.begin()+i+k);
  std::cout<<m<<' '; }
```
5. `template<class C> auto kth(const C& c, size_t k){ return *std::next(c.begin(), k); }`
6. `a.sort(); b.sort(); a.merge(b);` then print `a`.
7.
```cpp
std::array<std::array<int,3>,3> m{{{1,2,3},{4,5,6},{7,8,9}}};
for(int i=0;i<3;++i) for(int j=i+1;j<3;++j) std::swap(m[i][j],m[j][i]);
```
8. `std::erase(vs, std::string{});`
9. `std::rotate(v.begin(), v.begin()+k, v.end());`
10.
```cpp
std::forward_list<int> f;
for(int i=1;i<=5;++i) f.push_front(i); // 5 4 3 2 1
f.reverse();                            // 1 2 3 4 5
```

**Advanced (sketches):**
1. Print `cap[i+1]/cap[i]` each growth; libstdc++ shows ≈2.0, MSVC ≈1.5.
2. Vector sum is far faster (contiguous, prefetch-friendly); list sum thrashes cache (pointer chasing). Ratio often 5–20×.
3. LRU: `list<pair<K,V>>` front=most-recent; `unordered_map<K,list::iterator>`; `get` splices node to front; `put` inserts front and evicts back when over capacity — all O(1). (Full solution in Ch 53.)
4. `if constexpr` on whether `C` has random-access; use `std::erase_if` for vector, `c.remove_if` for list.
5. Counting type: growth copies when move can throw; adding `noexcept` flips it to moves — print the tally to prove it.

---

## 18. Memory Tricks

- **"A-V-D-L-F"** = the five in rough "how contiguous" order: **A**rray, **V**ector, **D**eque, **L**ist, **F**orward_list (contiguity decreasing, flexibility of ends increasing then node-based).
- **"Vector = Victory (default)."** When unsure, `vector`.
- **"Deque = Double-Ended, Directory-indexed."** Fast both ends, block map, not contiguous.
- **"List Loves Linking (splice), Loathes Locality."** O(1) splice, bad cache.
- **"reserve = room; resize = residents."** Reserve changes capacity (room); resize changes size (people).
- **"Grow → Go" (relocation).** Growth relocates → iterators go stale.
- **"noexcept move or you copy."** Vector growth moves only if move is `noexcept`.
- **"forward_list: after-only, no size."** Uses `_after` ops, `before_begin()`, no `size()`.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Sequence containers store elements in caller-controlled linear order, each with a different memory layout tuned to a different access pattern. **`std::array`** is a fixed-size, heap-free wrapper over `T[N]` with value semantics. **`std::vector`** — the default — is a contiguous, growable array holding three pointers (begin/end/cap); it gives O(1) indexing and amortized-O(1) `push_back` via **geometric growth** (moving ≈2n elements total to reach size n), at the cost of O(n) middle insert and **reallocation that invalidates all iterators/pointers/references**. **`std::deque`** is a segmented block+map structure giving O(1) push/pop at *both* ends and O(1) (two-indirection) indexing, but is **not contiguous** (no `data()`). **`std::list`** (doubly linked) and **`std::forward_list`** (singly linked) give O(1) insert/erase/**splice** with an iterator in hand and rock-solid iterator/reference stability, but no random access and poor cache behavior. Choosing correctly — **default to `vector`**, deque for double-ended queues, list only for O(1) splice/stability — is the core Week-4 skill. Remember `reserve` (kills reallocations), `emplace_back` (in-place construction), `noexcept` moves (so growth moves not copies), and the erase–remove idiom / C++20 `std::erase_if` for bulk deletion.

**Pointer-based recap:**
- → **Five:** array (fixed), vector (dynamic contiguous), deque (block map), list (doubly linked), forward_list (singly linked).
- → **vector = default:** contiguous, O(1) `[]`, amortized O(1) `push_back`, O(n) middle insert.
- → **size vs capacity:** size = elements; capacity = allocated slots; `reserve` sets capacity, `resize` sets size.
- → **Amortized O(1)** = geometric growth; total moves ≈ 2n; factor 1.5 (MSVC) / 2 (gcc/clang).
- → **Reallocation invalidates EVERYTHING** in a vector — the #1 bug; `reserve` or use indices.
- → **deque:** O(1) both ends + O(1) index, NOT contiguous, no `data()`, messy invalidation.
- → **list/forward_list:** O(1) splice/insert/erase with iterator; iterators/refs stable; no random access; cache-hostile; ~2 ptrs overhead.
- → **forward_list:** `_after` ops, `before_begin()`, no `size()`, forward only.
- → **emplace_back** constructs in place (no temp); **push_back** for existing objects.
- → **`noexcept` move** → vector growth moves; otherwise copies.
- → **Bulk delete:** erase–remove idiom / `std::erase`/`std::erase_if` (C++20), never one-by-one.
- → **Choose by access pattern; default vector; measure.**

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── SEQUENCE CONTAINERS CHEAT SHEET ─────────────────────────┐
│ LAYOUTS:  array=fixed contiguous · vector=dynamic contiguous · deque=block map    │
│           list=doubly linked · forward_list=singly linked                          │
│                                                                                    │
│ COMPLEXITY (core ops):                                                            │
│              []      push_back  push_front  mid-insert(iter)  splice   cache       │
│   array     O(1)      —          —            —               —        best        │
│   vector    O(1)      O(1)amort  O(n)         O(n)            —        best        │
│   deque     O(1)      O(1)       O(1)         O(n)            —        medium      │
│   list       —        O(1)       O(1)         O(1)           O(1)      poor        │
│   fwd_list   —        — (after)  O(1)         O(1)(after)    O(1)      poor        │
│                                                                                    │
│ VECTOR: size=#elems, capacity=slots.  reserve→capacity, resize→size.               │
│   push_back amortized O(1) via geometric growth (×2 gcc/clang, ×1.5 MSVC).         │
│   REALLOCATION invalidates ALL iters/ptrs/refs.  reserve() to prevent.             │
│   growth MOVES iff move ctor is noexcept, else COPIES.                             │
│                                                                                    │
│ INVALIDATION:                                                                      │
│   vector : realloc→ALL; else insert/erase→at/after point                           │
│   deque  : end-insert→iters invalid, REFS valid; middle→all                        │
│   list/fwd_list/tree: only the erased element                                      │
│   RULE: re-fetch end() after mutation; use erase()/insert() return value.          │
│                                                                                    │
│ IDIOMS: emplace_back(args) in-place · std::erase(v,x)/erase_if(v,p) [C++20]        │
│   legacy: v.erase(remove(b,e,x), e);   list: l.sort()/splice/merge/unique          │
│   fwd_list: before_begin(), insert_after, erase_after; no size()/[]/push_back      │
│                                                                                    │
│ SIZES: sizeof(vector)=3 ptrs=24B · sizeof(array<T,N>)=N*sizeof(T) · list node=T+2p │
│ CHOOSE: default vector · deque=queue(both ends) · list=O(1) splice/stable iters    │
└───────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *Default container* = `vector` (contiguous, cache-friendly).
- *push_back amortized O(1)* = geometric growth, ≈2n total moves.
- *reserve vs resize* = capacity vs size.
- *Vector realloc* = invalidates all iterators/pointers/references.
- *deque* = O(1) both ends + O(1) index, not contiguous.
- *list* = O(1) splice + stable iterators, no random access, cache-hostile.
- *noexcept move* = vector growth moves instead of copies.

---

*End of Chapter 23. Next: [Chapter 24 — Associative & Unordered Containers](ch24-associative-unordered.md).*
