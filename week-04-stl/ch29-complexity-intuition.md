# Chapter 29 — Complexity Reference & Implementation Intuition

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 10/10
>
> **Section:** S6 STL | **Week:** 4 | **Prerequisites:** Ch 22–28 (all of Week 4). This is the synthesis/reference chapter.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Big-O, amortized, and why constants matter
   - 4.2 The master complexity table (all containers)
   - 4.3 Implementation intuition per container
   - 4.4 Cache locality: the hidden constant
   - 4.5 Algorithm complexity reference
   - 4.6 Iterator invalidation master table
   - 4.7 Container selection decision tree
   - 4.8 Memory overhead per container
   - 4.9 When Big-O lies (and how to reason correctly)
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

- Recite the **time complexity of every operation on every STL container** from memory.
- Explain **amortized** vs **worst-case** complexity and why **constant factors and cache locality** decide real performance among Big-O ties.
- Explain the **implementation** behind each container's complexity (contiguous array, block map, red-black tree, hash table, heap) — the "why."
- State the **iterator/reference invalidation rules** for all containers in one table.
- Apply a **container-selection decision tree** to pick the right container for any access pattern in an interview.
- Quantify **memory overhead per element** per container.
- Recognize **when Big-O misleads** (vector vs list, map vs unordered_map) and reason with constants/cache instead.
- Recite the **complexity of core `<algorithm>`/`<numeric>` functions**.

---

## 2. Prerequisites

- **Ch 22–28:** this chapter synthesizes everything. You should already understand iterators/categories (Ch 22), sequence containers (Ch 23), associative/unordered (Ch 24), adaptors (Ch 25), algorithms (Ch 26), and ranges (Ch 28).
- **Big-O notation:** informal familiarity (O(1), O(log n), O(n), O(n log n)); we recap amortized analysis in 4.1.
- **Memory hierarchy basics** (Ch 15–16): cache lines (~64 bytes), the cost of a cache miss vs a hit — central to 4.4.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

The Week-4 exit milestone is *"I pick the right container instantly and know every complexity."* Interviewers routinely ask "what's the complexity of X on a Y?" and "which container would you use here?" You need this as **reflex knowledge**, not derivation. This chapter is the **single reference** that consolidates the numbers and — crucially — the **intuition** so you can *reconstruct* any answer from how the data structure is built, not just memorize a table.

### Analogy: choosing a vehicle for a trip

Big-O is like a vehicle's **top speed on paper**. But the *right* vehicle depends on the trip:

- **Vector** = a **sports car on a highway** — blazing fast in a straight line (contiguous memory, cache-friendly), but terrible for squeezing into a tight parking spot mid-block (middle insertion).
- **List** = a **bicycle in a crowded market** — can weave in and insert anywhere instantly (O(1) splice), but slow to cross town (no random access, cache misses).
- **Map (tree)** = a **train on tracks** — always in sorted order, predictable schedule (O(log n) guaranteed), supports "all stops between A and B" (range queries).
- **Unordered_map (hash)** = a **teleporter** — instant point-to-point (O(1) average), but no sense of "nearby" (no ordering) and occasionally jams (worst-case O(n) on collisions).

Two cars with the same top speed (same Big-O) can arrive at wildly different times depending on the road (cache behavior). **Big-O tells you the trend; constants and cache tell you the clock time.**

### Why intuition beats memorization

If you *understand* that a vector is one contiguous block, you can **derive** that indexing is O(1), middle-insert is O(n) (shift), and append is amortized O(1) (occasional regrow). If you understand a hash table is buckets + chains, you derive average O(1) and worst O(n). Memorized tables fade under interview pressure; **structural intuition regenerates the answer** every time.

---

## 4. Complete Explanation (Theory)

### 4.1 Big-O, amortized, and why constants matter

- **Big-O** describes how cost **grows** with input size `n`, ignoring constants: O(1) constant, O(log n) logarithmic, O(n) linear, O(n log n) linearithmic, O(n²) quadratic.
- **Worst-case** = the guaranteed upper bound for any single operation. **Average-case** = expected over typical inputs. **Amortized** = the average cost **per operation over a sequence**, even if individual ops occasionally spike.
- **Amortized O(1) example — `vector::push_back`:** most appends are O(1); occasionally the vector regrows (O(n) copy/move), but because growth is **geometric** (×2), the total work over `n` appends is ≈ `2n`, so the **average is O(1)** even though one op was O(n). (Full proof in Ch 23.)
- **Constants and cache matter enormously.** Two O(n) operations can differ by 10–50× in wall-clock time depending on memory layout. Big-O is necessary but **not sufficient** for choosing; you must also weigh constant factors and **cache locality** (4.4).

### 4.2 The master complexity table (all containers)

**Sequence containers:**

| Operation | `array` | `vector` | `deque` | `list` | `forward_list` |
|-----------|:-------:|:--------:|:-------:|:------:|:--------------:|
| Random access `[i]` | O(1) | O(1) | O(1) | ✗ | ✗ |
| Insert/erase at **back** | ✗ | O(1) amortized / O(1) | O(1) | O(1) | ✗ |
| Insert/erase at **front** | ✗ | O(n) | O(1) | O(1) | O(1) |
| Insert/erase **middle** (have iterator) | ✗ | O(n) | O(n) | **O(1)** | **O(1)** |
| Find (unsorted) | O(n) | O(n) | O(n) | O(n) | O(n) |
| `splice` (move nodes) | ✗ | ✗ | ✗ | **O(1)** | **O(1)** |
| Memory overhead / element | none | none | small (block) | ~2 ptrs + hdr | ~1 ptr + hdr |
| Cache locality | best | best | medium | poor | poor |

**Associative (ordered = tree) vs unordered (hash):**

| Operation | `map`/`set` (ordered) | `unordered_map`/`set` |
|-----------|:---------------------:|:---------------------:|
| Insert | O(log n) | O(1) avg, O(n) worst |
| Erase (by key) | O(log n) | O(1) avg, O(n) worst |
| Find / count / contains | O(log n) | O(1) avg, O(n) worst |
| `lower_bound` / range query | **O(log n)** | ✗ (unsupported) |
| Ordered iteration | **yes** (O(n)) | no |
| Iterator category | bidirectional | forward |
| Memory overhead / element | 3 ptrs + color | node + bucket slot |

**Container adaptors:**

| Operation | `stack` | `queue` | `priority_queue` |
|-----------|:-------:|:-------:|:----------------:|
| push | O(1) | O(1) | **O(log n)** |
| pop | O(1) | O(1) | **O(log n)** |
| top/front | O(1) | O(1) | O(1) (top) |
| build from n elems | O(n) | O(n) | **O(n)** (heapify) |

### 4.3 Implementation intuition per container

The complexity *falls out of* the structure. Learn the structure and you never memorize the numbers.

- **`array<T,N>`** = a fixed C array `T[N]`, no heap. Indexing = pointer + offset → **O(1)**. No insertion (fixed size).
- **`vector<T>`** = one contiguous heap block + (begin, end, cap) pointers. `[i]` = base + i·sizeof(T) → **O(1)**. `push_back` writes at `end`, occasionally regrows geometrically → **amortized O(1)**. Middle insert/erase shifts all following elements → **O(n)**. Contiguity → **cache-friendly**.
- **`deque<T>`** = array of pointers (**map**) to fixed-size **blocks**. `[i]` = find block (i / block_size) then offset → **O(1)** (two indirections). `push_front`/`push_back` add a block + update map → **O(1)**. Not contiguous.
- **`list<T>`** = doubly linked nodes (value + prev + next). Insert/erase = relink 4 pointers → **O(1)** with an iterator; but reaching position k walks k nodes → **O(k)**, no `[i]`. `splice` = pointer surgery → **O(1)**. Scattered nodes → **cache-hostile**.
- **`forward_list<T>`** = singly linked (value + next). Like list but forward-only, uses `_after` ops, no `size()`. Minimal memory.
- **`map`/`set`** = **red-black tree** (balanced BST). Height guaranteed O(log n) via coloring/rotations → find/insert/erase **O(log n)**. In-order walk = sorted → ordered iteration and `lower_bound` in O(log n). Node-based → cache-hostile.
- **`unordered_map`/`set`** = **hash table** (bucket array + chains). Hash → bucket → compare within chain → **O(1) average**; all collide → **O(n) worst**. Exceed load factor → **rehash** (O(n), grows buckets). No order.
- **`priority_queue`** = **binary heap** in a `vector`. Parent-before-child invariant; push = append + sift up (O(log n)); pop = swap root/last + sift down (O(log n)); top = root (O(1)). Contiguous → cache-friendly.

### 4.4 Cache locality: the hidden constant

Modern CPUs read memory in **cache lines** (~64 bytes) and prefetch sequential access. This makes **contiguous** containers dramatically faster than **node-based** ones for the same Big-O:

- **`vector`/`array`:** elements are adjacent → iterating streams through cache lines, the prefetcher stays ahead → few cache misses. A cache **hit** is ~1–4 cycles.
- **`list`/`map`/`unordered_map`:** each element is a separately-allocated node scattered in the heap → each `++it` may **miss the cache** (~100–300 cycles, a trip to main memory). Pointer chasing defeats the prefetcher.

Real-world consequence: summing 10 million ints in a `vector` can be **10–50× faster** than in a `list`, despite both being O(n). **This is why `vector` is the default** and why "O(1) list insertion" rarely beats "O(n) vector insertion" for small/medium n — you pay for the traversal to find the position and for cache misses. Big-O is blind to this; you must not be.

### 4.5 Algorithm complexity reference

| Algorithm | Complexity | Notes |
|-----------|:----------:|-------|
| `find`, `count`, `for_each`, `copy`, `transform` | O(n) | single pass |
| `sort` | **O(n log n)** avg & worst | introsort |
| `stable_sort` | O(n log n) (O(n log²n) w/o buffer) | stable |
| `partial_sort` | O(n log k) | top-k sorted |
| `nth_element` | **O(n)** average | one position |
| `partition` | O(n) | reorder |
| `binary_search`/`lower_bound`/`upper_bound` | **O(log n)** | sorted range (random-access) |
| `set_union`/`intersection`/`difference` | O(n+m) | sorted inputs |
| `merge`/`inplace_merge` | O(n) | sorted inputs |
| `accumulate`/`reduce`/`inner_product` | O(n) | reductions |
| `make_heap` | **O(n)** | heapify |
| `push_heap`/`pop_heap` | O(log n) | |
| `sort_heap` | O(n log n) | |
| `next_permutation` | O(n) per call | |
| `min_element`/`max_element` | O(n) | |
| `rotate` | O(n) | |
| `unique` | O(n) | consecutive dups |

### 4.6 Iterator invalidation master table

| Operation | `vector` | `deque` | `list`/`forward_list` | `map`/`set` | `unordered_*` |
|-----------|----------|---------|-----------------------|-------------|---------------|
| **insert / emplace** | iters+refs invalid **if realloc**; else those at/after point | iters invalid; **refs valid** | none (only new node) | none | iters invalid **on rehash**; **refs valid** |
| **erase** | iters+refs at/after erase point | all except at ends | only erased element | only erased element | only erased element |
| **reserve / rehash** | all invalid if capacity grows | N/A | N/A | N/A | all iters invalid; **refs valid** |
| **clear** | all | all | all | all | all |

Mnemonic: **contiguous (vector) → fragile; node-based (list/map/set) → stable; deque/unordered → iterators fragile but references survive.**

### 4.7 Container selection decision tree

```text
START: what's the dominant access pattern?

1. Fixed size known at compile time, no heap?           → std::array
2. Key→value lookups the main operation?
   a. Need sorted order / range queries / worst-case?   → std::map / std::set
   b. Just fast lookups, order irrelevant?              → std::unordered_map / _set
3. Sequence, index + append heavy, cache matters?       → std::vector   (DEFAULT)
4. Need O(1) at BOTH ends (queue-like)?                 → std::deque
5. Need O(1) splice / stable iterators / mid-insert
   with an iterator in hand, rarely random-access?      → std::list (or forward_list if fwd-only & memory-tight)
6. LIFO discipline?  → std::stack   FIFO? → std::queue   Always-max/min? → std::priority_queue
```

**Default to `vector`.** Deviate only with a concrete, measured reason.

### 4.8 Memory overhead per container

Approximate 64-bit overhead beyond the raw element bytes:

| Container | Per-element overhead | Fixed overhead |
|-----------|----------------------|----------------|
| `array<T,N>` | 0 | 0 (inline) |
| `vector<T>` | 0 (up to unused capacity) | 3 pointers (24 B) |
| `deque<T>` | small (partial blocks) | map + bookkeeping (~few blocks) |
| `list<T>` | 2 pointers + alloc header (~16–32 B) | 1–2 pointers |
| `forward_list<T>` | 1 pointer + alloc header (~8–16 B) | 1 pointer |
| `map`/`set` | 3 pointers + color bit + header (~32–40 B) | root/size |
| `unordered_map`/`set` | node ptr + maybe cached hash + bucket slot (~16–24 B) | bucket array |

Example: a `list<int>` may use **40 bytes to store 4 bytes** of data (10× overhead) — another reason node-based containers lose for large simple data.

### 4.9 When Big-O lies (and how to reason correctly)

Cases where the lower-Big-O choice is *worse* in practice:

1. **`list` "O(1) insert" vs `vector` "O(n) insert":** for small/medium n, `vector` wins because (a) you must O(n)-traverse `list` to find the position anyway, and (b) `vector`'s shift is cache-friendly memmove while `list` chases scattered pointers. Rule: `list` only wins when you *already hold* the iterator *and* n is large *and* you splice.
2. **`unordered_map` "O(1)" vs `map` "O(log n)":** for small n, `map`'s tree walk (a few cache-warm comparisons) can beat hashing a string (which scans the whole string) + chasing a bucket chain. Also `unordered_map`'s O(n) worst case can blow latency SLAs.
3. **`std::set` vs sorted `vector` (flat set):** both "logarithmic-ish," but a sorted `vector` + `binary_search` is far faster (contiguous) for read-mostly data; `set` wins only with frequent arbitrary insert/erase needing stable iterators.
4. **Small-n everything:** for n < ~32, linear scan of a `vector` often beats any fancy structure due to cache + no allocation.

**How to reason correctly:** state the Big-O, then adjust for **(1) constant factors, (2) cache locality, (3) allocation count, (4) worst-case vs average, (5) actual n.** Then **measure** with realistic data. This layered reasoning is exactly what senior interviewers want to hear.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The five layouts side by side

```text
  vector (contiguous):      [a][b][c][d][e]         [i]=O(1), append amortized O(1)
  deque (block map):        map→[a b][c d][e _]     [i]=O(1) (2 hops), both ends O(1)
  list (doubly linked):     a⇄b⇄c⇄d⇄e               splice/insert O(1), no [i]
  map (red-black tree):        (c)                   O(log n), sorted
                              /   \
                           (b)    (d)
  unordered_map (hash):     buckets[.][a].[c,e][b]   O(1) avg, no order
```

### 5.2 Cache locality: contiguous vs pointer-chasing

```text
  vector sum:   [a|b|c|d|e|f|g|h] ── one cache line loads 8+ ints, prefetch ahead
                └──── ~1-4 cycles/access (mostly hits) ────┘

  list sum:     a → (jump) → b → (jump) → c → ...
                heap: a@0x100  b@0x9F0  c@0x044  (scattered)
                └── ~100-300 cycles per miss ──┘   often 10-50× slower same O(n)
```

### 5.3 Amortized push_back (geometric growth)

```text
  cap: 1  2   4       8               16
       │  │   │       │               │
  cost:1  1+1 1+2   1+4            1+8   (regrow copies previous size)
  total moves to size n ≈ 2n  →  O(1) amortized per push_back
```

### 5.4 Decision tree (compressed)

```text
  fixed size? ──yes──► array
      │no
  key lookup? ──yes──► sorted/range? ─yes► map/set   ─no► unordered_map/set
      │no
  both ends O(1)? ─yes► deque
      │no
  O(1) splice/stable iters? ─yes► list
      │no
  ─────────────────► vector (DEFAULT)
```

### 5.5 Invalidation at a glance

```text
  vector  : [========] realloc → 💥 ALL iters+refs die
  deque   : ends → iters 💥, refs ✅ ; middle → 💥 all
  list/map/set : only the erased node 💥, rest ✅ (rock solid)
  unordered_* : rehash → iters 💥, refs ✅
```

---

## 6. Syntax Reference

```cpp
// This chapter is a reference; here are the "measure it yourself" tools.
#include <chrono>
#include <iostream>

template <class F>
double time_ms(F&& f) {                       // simple micro-benchmark helper
    auto start = std::chrono::steady_clock::now();
    f();
    auto end = std::chrono::steady_clock::now();
    return std::chrono::duration<double, std::milli>(end - start).count();
}

// Query container properties:
#include <vector>
#include <unordered_map>
std::vector<int> v;      v.size(); v.capacity();          // elements vs allocated
std::unordered_map<int,int> m;
m.size(); m.bucket_count(); m.load_factor(); m.max_load_factor();

// Reserve to avoid reallocation/rehash (both O(n) events):
v.reserve(1000);
m.reserve(1000);

// Complexity-aware choices:
#include <algorithm>
std::nth_element(v.begin(), v.begin()+k, v.end());  // O(n) median/percentile
std::partial_sort(v.begin(), v.begin()+k, v.end()); // O(n log k) top-k
std::lower_bound(v.begin(), v.end(), x);            // O(log n) on SORTED vector
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -O2 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`
> (Use `-O2` here — micro-benchmarks are meaningless without optimization.)

### Example 1 — Cache locality: vector vs list (same O(n), very different time)

```cpp
// ex1_cache.cpp
#include <vector>
#include <list>
#include <numeric>
#include <chrono>
#include <iostream>

template <class F> double time_ms(F&& f){
    auto s=std::chrono::steady_clock::now(); f();
    auto e=std::chrono::steady_clock::now();
    return std::chrono::duration<double,std::milli>(e-s).count();
}

int main() {
    const int N = 5'000'000;
    std::vector<int> v(N, 1);
    std::list<int>   l(N, 1);

    long long sv=0, sl=0;
    double tv = time_ms([&]{ sv = std::accumulate(v.begin(), v.end(), 0LL); });
    double tl = time_ms([&]{ sl = std::accumulate(l.begin(), l.end(), 0LL); });

    std::cout << "vector sum " << sv << " in " << tv << " ms\n";
    std::cout << "list   sum " << sl << " in " << tl << " ms\n";
    std::cout << "list/vector time ratio ~ " << (tl / tv) << "x\n";
}
```

Representative output (varies by machine):

```text
vector sum 5000000 in 3.1 ms
list   sum 5000000 in 42.7 ms
list/vector time ratio ~ 13.8x
```

Same O(n), same element count — the `list` is ~14× slower purely from cache misses (pointer chasing). This is the single most important practical lesson of Week 4.

### Example 2 — Amortized push_back: measuring geometric growth

```cpp
// ex2_amortized.cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v;
    std::size_t last = v.capacity(), grows = 0;
    for (int i = 0; i < 1'000'000; ++i) {
        v.push_back(i);
        if (v.capacity() != last) { ++grows; last = v.capacity(); }
    }
    std::cout << "1,000,000 push_backs caused only " << grows
              << " reallocations\n";
    std::cout << "final capacity = " << v.capacity() << '\n';
}
```

```text
1,000,000 push_backs caused only 20 reallocations
final capacity = 1048576
```

Only ~20 regrowths for a million appends (≈log₂(10⁶)) → the O(n) events are so rare the average is O(1). That's amortization made visible.

### Example 3 — Right algorithm beats brute force: top-k

```cpp
// ex3_topk.cpp
#include <vector>
#include <algorithm>
#include <random>
#include <chrono>
#include <iostream>

template <class F> double time_ms(F&& f){
    auto s=std::chrono::steady_clock::now(); f();
    auto e=std::chrono::steady_clock::now();
    return std::chrono::duration<double,std::milli>(e-s).count();
}

int main() {
    const int N = 2'000'000, K = 10;
    std::vector<int> base(N);
    std::mt19937 rng(42);
    for (int& x : base) x = static_cast<int>(rng());

    auto a = base, b = base;
    double tsort = time_ms([&]{ std::sort(a.begin(), a.end(), std::greater<>{}); });
    double tpart = time_ms([&]{ std::partial_sort(b.begin(), b.begin()+K, b.end(),
                                                   std::greater<>{}); });

    std::cout << "full sort:    " << tsort << " ms (O(n log n))\n";
    std::cout << "partial_sort: " << tpart << " ms (O(n log k))\n";
    std::cout << "top 10 (same): " << (std::equal(a.begin(), a.begin()+K, b.begin())
                                       ? "yes" : "no") << '\n';
}
```

Representative output:

```text
full sort:    180.4 ms (O(n log n))
partial_sort: 12.9 ms (O(n log k))
top 10 (same): yes
```

For top-k, `partial_sort` (O(n log k)) crushes a full `sort` (O(n log n)) — the right complexity choice is a >10× win.

### Example 4 — map vs unordered_map lookup

```cpp
// ex4_map_vs_umap.cpp
#include <map>
#include <unordered_map>
#include <chrono>
#include <iostream>

template <class F> double time_ms(F&& f){
    auto s=std::chrono::steady_clock::now(); f();
    auto e=std::chrono::steady_clock::now();
    return std::chrono::duration<double,std::milli>(e-s).count();
}

int main() {
    const int N = 1'000'000;
    std::map<int,int> om;
    std::unordered_map<int,int> um;
    um.reserve(N);
    for (int i = 0; i < N; ++i) { om[i]=i; um[i]=i; }

    long long s1=0, s2=0;
    double to = time_ms([&]{ for(int i=0;i<N;++i) s1 += om.find(i)->second; });
    double tu = time_ms([&]{ for(int i=0;i<N;++i) s2 += um.find(i)->second; });

    std::cout << "map      lookups: " << to << " ms (O(log n) each)\n";
    std::cout << "unordered lookups: " << tu << " ms (O(1) avg each)\n";
    std::cout << "checks: " << (s1==s2) << '\n';
}
```

Representative output:

```text
map      lookups: 95.3 ms (O(log n) each)
unordered lookups: 38.1 ms (O(1) avg each)
```

`unordered_map` wins on average lookup, as its O(1) predicts — but recall it lacks ordering/range queries and has an O(n) worst case.

### Example 5 — reserve eliminates the O(n) growth/rehash tax

```cpp
// ex5_reserve.cpp
#include <vector>
#include <chrono>
#include <iostream>

template <class F> double time_ms(F&& f){
    auto s=std::chrono::steady_clock::now(); f();
    auto e=std::chrono::steady_clock::now();
    return std::chrono::duration<double,std::milli>(e-s).count();
}

int main() {
    const int N = 10'000'000;
    double t1 = time_ms([&]{
        std::vector<int> v;
        for (int i=0;i<N;++i) v.push_back(i);         // repeated reallocations
    });
    double t2 = time_ms([&]{
        std::vector<int> v; v.reserve(N);             // one allocation
        for (int i=0;i<N;++i) v.push_back(i);
    });
    std::cout << "without reserve: " << t1 << " ms\n";
    std::cout << "with reserve:    " << t2 << " ms\n";
}
```

Representative output:

```text
without reserve: 41.7 ms
with reserve:    18.2 ms
```

`reserve` removes the amortized-but-real reallocation cost (and the invalidation windows), a routine 2×+ speedup for known-size fills.

---

## 8. Step-by-Step Walkthrough

Let's reason through a classic interview prompt end-to-end, showing the layered analysis you should verbalize:

> *"You receive a stream of ~1M events. You must (a) append each event, (b) frequently look up an event by its ID, and (c) periodically list all events in ID order. Choose containers and justify complexity."*

**Step 1 — Enumerate the operations and their frequencies.**
- (a) Append: very frequent (1M times).
- (b) Lookup by ID: frequent (random-access by key).
- (c) Ordered listing: periodic (needs sorted-by-ID traversal).

**Step 2 — Map each op to structural needs.**
- Append → any container with cheap append.
- Lookup by ID → keyed access → associative container (or index).
- Ordered listing → sorted order → *ordered* associative container, or sort-on-demand.

**Step 3 — Candidate analysis.**
- **`unordered_map<ID, Event>`:** append/insert O(1) avg, lookup O(1) avg — great for (a),(b). But (c) ordered listing requires copying keys and sorting: O(n log n) each time. Good if (c) is rare.
- **`map<ID, Event>`:** insert O(log n), lookup O(log n), **ordered iteration free** (already sorted) — great for (c), acceptable for (a),(b). Best if (c) is frequent or you need range queries ("events with ID in [x,y]").
- **`vector<Event>` + separate index:** append amortized O(1), but lookup-by-ID needs an index (else O(n)). If IDs are dense integers, a `vector` indexed by ID gives O(1) everything and sorted iteration for free — the fastest if applicable.

**Step 4 — Decide with the decision tree + constants.**
- If IDs are **dense small integers** → `std::vector<Event>` indexed by ID: O(1) append (push or direct index), O(1) lookup, O(n) ordered scan (already in order), best cache locality. **Winner if applicable.**
- If IDs are **sparse/large/non-integer** and **ordered listing is frequent or ranges needed** → `std::map<ID, Event>`: O(log n) ops, free ordered iteration.
- If **ordered listing is rare** and lookup speed dominates → `std::unordered_map<ID, Event>` with `reserve(1M)` to avoid rehashes; sort keys only when listing.

**Step 5 — State the final answer with numbers.**
> "Assuming sparse IDs and frequent ordered listing, I'd use `std::map<ID, Event>`: O(log n) insert/lookup and free sorted iteration; ~20 comparisons per op at 1M elements. If ordered listing were rare, I'd switch to `unordered_map` with `reserve` for O(1) average insert/lookup, sorting on demand. If IDs are dense integers, a `vector` indexed by ID beats both — O(1) everything, best cache behavior."

**Why this scores well:** you enumerated operations, tied each to structure, quantified complexity, considered constants/cache and the special-case `vector` win, and gave a decision that adapts to the data. That layered reasoning — not a memorized "use unordered_map" — is what senior interviewers reward.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|-----------------------|
| Hash containers | none (nonstandard `hash_map`) | `unordered_*` O(1) avg (C++11) |
| Avoiding regrow/rehash | manual | `reserve` (vector & unordered) |
| Move on growth | copies | **moves** if `noexcept` (C++11) → cheaper regrow |
| Top-k / median | manual | `nth_element` O(n), `partial_sort` O(n log k) |
| Bulk erase | erase–remove idiom | `std::erase`/`erase_if` O(n) (C++20) |
| Flat containers | roll your own sorted vector | `std::flat_map`/`flat_set` (C++23) — cache-friendly |
| Complexity guarantees | mostly same since C++98 | tightened (e.g., `list::size` O(1) since C++11) |
| Signed size | `size()` unsigned pitfalls | `std::ssize` (C++20) |

Notable guarantee change: **`std::list::size()` became O(1)** (guaranteed) in C++11 (previously some implementations were O(n)). And **`unordered_*`** brought hash-table O(1) average to the standard. C++23's **flat containers** finally standardize the "sorted vector beats `set`/`map` for cache" pattern this chapter emphasizes.

---

## 10. Cross-Language Comparison

| Structure | C++ | Java | Rust | Python | Typical complexity |
|-----------|-----|------|------|--------|--------------------|
| Dynamic array | `vector` | `ArrayList` | `Vec` | `list` | index O(1), append amortized O(1) |
| Hash map | `unordered_map` | `HashMap` | `HashMap` | `dict` | avg O(1), worst O(n) |
| Tree map | `map` | `TreeMap` | `BTreeMap` | `sortedcontainers` | O(log n), ordered |
| Linked list | `list` | `LinkedList` | `LinkedList` | (deque) | insert w/ node O(1), index O(n) |
| Deque | `deque` | `ArrayDeque` | `VecDeque` | `deque` | both ends O(1) |
| Heap/PQ | `priority_queue` | `PriorityQueue` | `BinaryHeap` | `heapq` | push/pop O(log n) |
| Cache-friendliness | explicit (contiguous vs node) | JVM-managed, boxing hurts | explicit, no boxing | everything boxed (pointers) | — |

**Big picture:** the **complexities are essentially universal** across languages (same data structures underneath). The differences are in **constants**: C++ and Rust store elements **inline** in contiguous containers (best cache behavior, no boxing), while Java (boxed `Integer` in generics) and Python (`list` of pointers to objects) add indirection that hurts the constant factor even when Big-O matches. This is why the cache-locality reasoning (4.4) is especially potent in C++.

---

## 11. Compiler Behavior & Memory Implications

- **Complexity is a *library guarantee*, not a compiler feature** — the standard mandates the Big-O of each operation; implementations (libstdc++, libc++, MSVC STL) must meet it, though constants differ (growth factor 1.5 vs 2, hash functions, node layouts).
- **Element inlining:** contiguous containers store `T` **inline**; node containers store `T` inside a heap node. `sizeof(vector<T>)` = 3 pointers regardless of n; `sizeof(list<T>)` = a couple pointers, with n nodes elsewhere.
- **Move vs copy on regrow:** vector growth uses `move_if_noexcept` — **mark move constructors `noexcept`** or growth silently copies (Ch 23), degrading the amortized constant.
- **Allocation count** is a first-order performance factor Big-O ignores: `vector` = O(log n) allocations over its life (geometric growth); `list`/`map` = **one allocation per element** — allocation is expensive, so node containers pay a heavy hidden tax.
- **Debug builds** (checked iterators, no inlining) can be 10–100× slower and change constants; **always benchmark with `-O2`/`-O3` and `NDEBUG`.**
- **`std::hash` quality** affects `unordered_*` constants and worst-case risk; `std::hash<int>` is often identity, which can cluster certain integer key patterns.
- **Cache lines (~64B)** and prefetching are hardware, not language — but the container's memory layout (which the standard fixes) determines whether you exploit them.

---

## 12. Performance Considerations

- **Default to `vector`/`array`** for cache locality; only use node-based containers when their specific guarantees (O(1) splice, stable iterators, ordered iteration, range queries) are required.
- **`reserve` for known sizes** on both `vector` and `unordered_*` to eliminate O(n) regrow/rehash events and invalidation windows.
- **Pick the algorithm with the right complexity:** `nth_element` (O(n)) for medians/percentiles, `partial_sort` (O(n log k)) for top-k, `lower_bound` (O(log n)) for sorted-range counts — don't full-`sort` when you don't need to.
- **Mind worst cases for latency SLAs:** `unordered_map` O(n) worst case can spike p99; `map`'s guaranteed O(log n) is sometimes safer.
- **Consider flat containers** (sorted `vector` / `std::flat_map` C++23 / `absl::flat_hash_map` / `folly::F14`) for read-mostly or cache-critical maps.
- **Batch mutations** to avoid O(n²): use erase–remove/`erase_if` instead of one-by-one erasing; build then sort instead of inserting into a sorted structure repeatedly.
- **Measure with realistic n and data**, at `-O2`, ignoring the first (warm-up) run. Big-O ties are decided empirically.
- **Prefer moving over copying** into containers (`emplace_back`, `noexcept` moves) to lower constants.

---

## 13. Common Mistakes

- **Choosing `list` for "fast insertion"** without accounting for the O(n) traversal to find the position and cache misses — `vector` usually wins.
- **Assuming `unordered_map` is always faster than `map`** — for small n, hashing cost + cache misses can lose; and it forfeits ordering, ranges, and worst-case guarantees.
- **Forgetting `reserve`** → repeated reallocations (vector) / rehashes (unordered) turn a fill into unnecessary O(n) events.
- **Full-`sort`ing when you need only top-k or a median** — use `partial_sort`/`nth_element`.
- **Benchmarking in debug mode** (no `-O2`) — results are meaningless and misleading.
- **Ignoring allocation count** — node-per-element allocation dominates for large collections.
- **Trusting Big-O alone** for container choice — constants and cache locality flip the answer for ties.
- **Using `binary_search`/`lower_bound` on an unsorted range** — wrong results; O(log n) only holds on sorted random-access ranges.
- **Not marking move constructors `noexcept`** → vector growth copies (worse constant).
- **Holding iterators across a growth/rehash** → invalidation UB (see 4.6).
- **Using `std::distance`/`advance` in a hot loop over a `list`** — O(n) each.

---

## 14. Best Practices & Coding Standards

- **Know the master tables (4.2, 4.6) cold** — this is reflex knowledge for interviews and code review.
- **Default to `vector`; justify deviations** with the decision tree (4.7) and a concrete reason (Core Guidelines SL.con.2).
- **`reserve` known sizes**; **`emplace`/`noexcept` moves** to lower constants.
- **Match algorithm complexity to the task** (`nth_element`, `partial_sort`, `lower_bound`).
- **Reason in layers:** Big-O → constants → cache → allocations → worst-case → actual n → **measure**.
- **Prefer contiguous/flat structures** for read-mostly or cache-critical data.
- **Choose `map` over `unordered_map` when you need ordering, ranges, or worst-case guarantees** (latency-sensitive/untrusted input).
- **Benchmark at `-O2`/`-O3` with `NDEBUG`, realistic data, discard warm-up** — never trust intuition alone on ties.
- **Document the invalidation assumptions** your code relies on (which container keeps iterators/refs stable).

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"Complexity of \<operation\> on \<container\>?"* — Instant recall from the master table (4.2).
- *"vector vs list — which and why?"* — Cache locality; `list` only for O(1) splice/stable iterators with iterator in hand.
- *"map vs unordered_map?"* — Ordered/ranges/worst-case vs average O(1) speed.
- *"Why amortized O(1) for push_back?"* — Geometric growth, ≈2n total moves.
- *"Which container for [scenario]?"* — Walk the decision tree, quantify, consider constants (the §8 method).
- *"When does Big-O mislead?"* — The cases in 4.9; constants + cache decide ties.
- *"Iterator invalidation for X?"* — The master table (4.6).
- *"How would you compute a median / top-k efficiently?"* — `nth_element` O(n) / `partial_sort` O(n log k).

**Real industry usage:**

- Container/algorithm selection is a **daily design decision**; getting it wrong causes latency regressions, memory bloat, and invalidation crashes seen in production.
- **HFT/game/database engines** obsess over cache locality → contiguous/flat containers, custom allocators, avoiding node-based structures in hot paths.
- **Latency-critical services** prefer `map` or hardened hashing over naive `unordered_map` to avoid worst-case spikes and hash-flooding.
- **`reserve`, `emplace`, `noexcept` moves, and flat maps** are standard performance hygiene in serious C++ codebases.
- The **layered reasoning** (Big-O + constants + cache + measurement) is a hallmark that distinguishes senior engineers in design reviews.

---

## 16. FAQs

**Q: Why is `vector` the default when `list` has O(1) insertion?**
A: Because `list`'s O(1) insertion requires you to already have the iterator, and reaching a position is O(n); plus node containers suffer cache misses (pointer chasing) and one allocation per element. For small/medium n, `vector`'s cache-friendly O(n) shift usually beats `list` in wall-clock time. `list` wins only for O(1) `splice` or guaranteed iterator/reference stability.

**Q: Is `unordered_map` always faster than `map`?**
A: On average lookup, usually yes (O(1) vs O(log n)). But for small n, or when hashing is expensive (long strings), or when you need ordering/range queries, or when worst-case latency matters (its O(n) worst case), `map` can be the better choice.

**Q: What does "amortized O(1)" really mean for `push_back`?**
A: Individual appends are O(1) except when the vector regrows (O(n)). Because growth is geometric, the total work over n appends is ≈2n, so the **average per append is O(1)** even though some are O(n).

**Q: Why do two O(n) operations differ so much in speed?**
A: Constant factors and **cache locality**. Contiguous access (vector) streams through cache lines; node access (list) causes cache misses (~100–300 cycles each). Big-O ignores this; wall-clock doesn't.

**Q: How do I compute a median without sorting?**
A: `std::nth_element(v.begin(), v.begin()+n/2, v.end())` — O(n) average, places the median at the middle index without fully sorting.

**Q: Which containers keep iterators valid across insertion?**
A: Node-based ones: `list`, `forward_list`, `map`, `set` (only the erased element is ever invalidated). `unordered_*` keep references but invalidate iterators on rehash. `vector` invalidates all on reallocation.

**Q: When should I use a sorted `vector` instead of `set`/`map`?**
A: For read-mostly data where you build once and query many times: a sorted `vector` + `lower_bound` is far more cache-friendly than a tree. Use `set`/`map` (or `flat_map`, C++23) when you need frequent arbitrary insert/erase with ordering.

**Q: Does `reserve` change complexity?**
A: It doesn't change the Big-O, but it removes the O(n) reallocation/rehash *events* and their invalidation, lowering the real constant and stabilizing pointers — often a 2×+ speedup for known-size fills.

**Q: Why must I benchmark with `-O2`?**
A: Unoptimized builds don't inline templates or iterators, add checked-iterator overhead, and produce constants 10–100× off from release — completely misleading for these comparisons.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt first.

### 17.1 Multiple Choice (20)

1. `vector::operator[]` complexity:
   A) O(1) B) O(log n) C) O(n) D) O(n log n)
2. `list` random access `[i]`:
   A) O(1) B) O(log n) C) O(n) / unsupported D) O(n log n)
3. `map::find` complexity:
   A) O(1) B) O(log n) C) O(n) D) amortized O(1)
4. `unordered_map::find` average / worst:
   A) O(1)/O(1) B) O(1)/O(n) C) O(log n)/O(n) D) O(n)/O(n)
5. `vector::push_back` is:
   A) O(n) always B) amortized O(1) C) O(log n) D) O(1) worst always
6. `deque` insertion at front:
   A) O(n) B) O(1) C) O(log n) D) unsupported
7. `list::splice`:
   A) O(n) B) O(1) C) O(log n) D) O(n log n)
8. `priority_queue::push`:
   A) O(1) B) O(log n) C) O(n) D) O(n log n)
9. `std::sort` worst case:
   A) O(n²) B) O(n log n) C) O(n) D) O(log n)
10. `std::nth_element` average:
    A) O(n log n) B) O(n) C) O(log n) D) O(n²)
11. Which has best cache locality?
    A) list B) map C) vector D) unordered_map
12. Which invalidates all iterators on reallocation?
    A) list B) map C) vector D) set
13. `make_heap` complexity:
    A) O(n log n) B) O(n) C) O(log n) D) O(1)
14. Counting occurrences in a sorted vector is best via:
    A) count O(n) B) upper_bound - lower_bound O(log n) C) sort D) find loop
15. `map` iteration order:
    A) unspecified B) sorted C) insertion D) reverse
16. Memory overhead per `list<int>` element is roughly:
    A) 0 B) 4 bytes C) ~16–32 bytes D) 1 byte
17. Which container gives O(1) at BOTH ends?
    A) vector B) deque C) list only D) array
18. `partial_sort` for top-k:
    A) O(n) B) O(n log k) C) O(n log n) D) O(k)
19. `reserve` on a vector:
    A) changes size B) removes reallocation events C) sorts D) shrinks
20. When Big-O ties, the deciding factor is usually:
    A) the standard B) constants + cache locality C) compiler version D) nothing

### 17.2 Output Prediction (10)

1.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3}; std::cout<<v[2]; }
```
2.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v; v.reserve(100);
  std::cout<<v.size()<<' '<<(v.capacity()>=100); }
```
3.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<int,int> m{{3,0},{1,0},{2,0}};
  for(auto&[k,v]:m) std::cout<<k; }
```
4.
```cpp
#include <deque>
#include <iostream>
int main(){ std::deque<int> d{2}; d.push_front(1); d.push_back(3);
  for(int x:d) std::cout<<x; }
```
5.
```cpp
#include <queue>
#include <iostream>
int main(){ std::priority_queue<int> p; p.push(1);p.push(3);p.push(2);
  std::cout<<p.top(); }
```
6.
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{5,3,1,4,2};
  std::nth_element(v.begin(),v.begin()+2,v.end());
  std::cout<<v[2]; }
```
7.
```cpp
#include <list>
#include <iostream>
int main(){ std::list<int> l{1,2,3}; std::cout<<l.size(); }
```
8.
```cpp
#include <unordered_map>
#include <iostream>
int main(){ std::unordered_map<int,int> m; m.reserve(10);
  std::cout<<(m.bucket_count()>=10); }
```
9.
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,2,2,3};
  std::cout<<(std::upper_bound(v.begin(),v.end(),2)
            -std::lower_bound(v.begin(),v.end(),2)); }
```
10.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v; auto c0=v.capacity();
  for(int i=0;i<5;++i) v.push_back(i);
  std::cout<<(v.capacity()>=5); }
```

### 17.3 Debugging (10)

1. Code uses `list` for a hot inner loop summing 10M ints and it's slow. Why/fix?
2. `unordered_map` fills slowly with 1M inserts. What's missing?
3. Full `std::sort` used just to get the top 5. Better?
4. `binary_search` on a vector returns wrong answers. Likely cause?
5. Benchmark shows vector and list "the same speed." Suspicious — why?
6. `map` chosen but code never uses ordering; lookups are the bottleneck. Better?
7. Class with a non-`noexcept` move; vector growth is slow. Fix?
8. One-by-one erase in a loop is O(n²). Better?
9. Holding an iterator across `unordered_map::insert` then dereferencing — crash. Why?
10. Median computed via full sort of 5M elements each frame. Better?

### 17.4 Coding (10)

1. Write a function returning the complexity class (as a string) for a given (container, operation) pair — a lookup table.
2. Benchmark vector vs list traversal for N=1e6 and print the ratio.
3. Use `nth_element` to find the median of a vector.
4. Use `partial_sort` to get the 10 smallest of a large vector.
5. Count occurrences of a value in a sorted vector in O(log n).
6. Measure reallocation count of `push_back` to 1e6 with and without `reserve`.
7. Compare `map` vs `unordered_map` insert time for 1e6 keys.
8. Implement a flat set (sorted vector + `binary_search`) and time lookups vs `std::set`.
9. Show iterator invalidation: capture `&v[0]`, force growth, print addresses.
10. Pick containers for a described scenario and print your justification.

### 17.5 Advanced Coding (5)

1. Empirically derive the vector growth factor by logging capacities across many pushes.
2. Build a micro-benchmark harness (warm-up + multiple runs + median time) and use it to compare `map` vs `unordered_map` lookups across sizes 10..1e7; plot the crossover.
3. Implement and benchmark a `std::flat_map`-like structure vs `std::map` for read-mostly workloads.
4. Demonstrate `unordered_map` worst-case O(n) with a pathological hash and measure the degradation vs a good hash.
5. Compare cache-miss impact: sum a `vector<int>` vs a `vector<int*>` (pointers to scattered ints) of equal length; explain the difference.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "1M events: append, lookup by ID, periodic ordered listing. Choose containers, justify complexity + constants." *Expected: the §8 layered analysis — map vs unordered_map vs indexed vector.*
2. **(Bloomberg/HFT-style)** "A hot path uses `std::map`; p99 latency is high. Diagnose and propose alternatives." *Expected: node-based cache misses + O(log n); consider flat_map/unordered/vector-index; measure.*
3. **(Amazon-style)** "Compute p50/p99 latency over a large sample fast." *Expected: nth_element O(n) per percentile; avoid full sort.*
4. **(Meta-style)** "Why did switching from `vector` to `list` for 'frequent middle inserts' make things slower?" *Expected: O(n) traversal to find position + cache misses; Big-O ≠ wall-clock.*
5. **(Systems-style)** "Choose between `unordered_map` and `map` for a cache with untrusted keys and strict latency." *Expected: map (guaranteed O(log n)) or hardened hash to avoid worst-case/hash-flooding.*

### 17.7 Answer Key

**MCQ:** 1‑A, 2‑C, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑C, 12‑C, 13‑B, 14‑B, 15‑B, 16‑C, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `3` — v[2].
2. `0 1` — size 0, capacity ≥ 100 true.
3. `123` — map sorted.
4. `123` — deque front/back.
5. `3` — max-heap top.
6. `3` — nth_element places the 3rd-smallest (value 3) at index 2.
7. `3` — list size (O(1) since C++11).
8. `1` — bucket_count ≥ 10 after reserve.
9. `3` — three 2s (upper-lower).
10. `1` — capacity grows to ≥ 5.

**Debugging:**
1. `list` = pointer chasing → cache misses; use `vector` for contiguous cache-friendly summation.
2. Missing `reserve(1'000'000)` → repeated rehashes (each O(n)). Reserve up front.
3. Use `partial_sort(b, b+5, e)` (O(n log k)) or a size-5 heap, not full sort.
4. The vector isn't sorted (or not by the same comparator); `binary_search` requires a sorted range.
5. Likely compiled in **debug mode** (no `-O2`) — inlining/prefetch effects vanish; rebuild with `-O2`.
6. Switch to `unordered_map` (O(1) avg) with `reserve`; you don't need ordering.
7. Mark the move constructor `noexcept` so growth moves instead of copies.
8. Use erase–remove idiom / `std::erase_if` — single O(n) pass instead of O(n²).
9. `insert` may rehash → iterators invalidated (references survive). Re-`find` or use the returned iterator.
10. Use `nth_element` (O(n)) for the median instead of a full O(n log n) sort each frame.

**Coding (sketches):**
1. A `map<pair<string,string>, string>` of ("vector","push_back")→"amortized O(1)", etc.
2. Time `accumulate` over vector vs list; ratio typically 10–50×.
3. `std::nth_element(v.begin(), v.begin()+v.size()/2, v.end()); median=v[v.size()/2];`
4. `std::partial_sort(v.begin(), v.begin()+10, v.end());`
5. `upper_bound(...) - lower_bound(...)`.
6. Count capacity changes with/without `reserve` (≈20 vs 0).
7. Time inserts; `unordered_map` (with reserve) usually faster on average.
8. Sorted vector + `binary_search` vs `set`; flat wins for read-mostly.
9. Print `(void*)v.data()` before/after growth; a saved `&v[0]` now dangles.
10. E.g., "dense int IDs → vector index (O(1) all); else map if ordered listing frequent."

**Advanced (sketches):**
1. Log `cap[i+1]/cap[i]`; libstdc++ ≈2.0, MSVC ≈1.5.
2. Harness: warm-up run discarded, median of k runs; find where `unordered_map` overtakes `map` (often small n favors map, large n favors unordered).
3. Flat map (sorted vector + lower_bound) beats `map` on lookups (cache), loses on inserts (O(n) shift).
4. Constant hash → all keys one bucket → find O(n); timing grows linearly with size vs flat for a good hash.
5. `vector<int>` sums fast (contiguous); `vector<int*>` to scattered ints thrashes cache → much slower, isolating the cache-miss cost.

---

## 18. Memory Tricks

- **"Contiguous is king"** — vector/array win on cache; default to them.
- **"List Loves splice, Loathes locality."**
- **"Tree = O(log n) + sorted; Hash = O(1) + chaos."**
- **"Amortized = geometric"** — push_back doubles → ≈2n total work → O(1) average.
- **"Big-O is the plan; cache is the clock."**
- **"reserve = pre-pay the O(n) tax."**
- **"nth for the median, partial for the top-k, full sort for everything."**
- **"Node-based = one alloc each"** (hidden tax Big-O ignores).
- **"Default vector; deviate with a reason and a measurement."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** This chapter consolidates Week 4 into reflex knowledge: the **complexity of every container operation** and the **structural intuition** that generates it. `array`/`vector` are contiguous → **O(1) index**, `vector` **amortized O(1) `push_back`** (geometric growth ≈2n moves), **O(n) middle insert**, best cache. `deque` is a block+map → **O(1) both ends** and **O(1) index** (two hops), not contiguous. `list`/`forward_list` are linked nodes → **O(1) splice/insert/erase with an iterator** and **stable iterators**, but **no random access** and **poor cache** (one allocation per node, pointer chasing). `map`/`set` are **red-black trees** → **O(log n)** ops with **sorted iteration and range queries**; `unordered_*` are **hash tables** → **average O(1)** (worst O(n)) with **no order** and rehash invalidation. Adaptors: `stack`/`queue` O(1), `priority_queue` **O(log n)** push/pop (heap). The decisive practical insight is that **Big-O ties are broken by constant factors and cache locality**: contiguous containers routinely beat node-based ones 10–50× at equal Big-O, so **default to `vector`**, `reserve` known sizes, use `noexcept` moves, pick the right-complexity algorithm (`nth_element` O(n), `partial_sort` O(n log k), `lower_bound` O(log n)), and **reason in layers (Big-O → constants → cache → allocations → worst-case → n) then measure at `-O2`.**

**Pointer-based recap:**
- → **array/vector:** O(1) index; vector `push_back` **amortized O(1)** (geometric ≈2n); middle insert O(n); best cache.
- → **deque:** O(1) both ends + O(1) index (2 hops); not contiguous.
- → **list/forward_list:** O(1) splice/insert/erase with iterator; **stable iterators**; no `[i]`; cache-hostile; one alloc/node.
- → **map/set (RB-tree):** O(log n); sorted iteration + range queries (`lower_bound`).
- → **unordered_* (hash):** avg O(1), worst O(n); no order; rehash invalidates iters (refs survive).
- → **adaptors:** stack/queue O(1); priority_queue push/pop O(log n), top O(1); heapify O(n).
- → **Invalidation:** vector realloc → all; deque ends → iters(refs ok); node containers → only erased; unordered rehash → iters(refs ok).
- → **Algorithms:** sort O(n log n) (introsort); nth_element O(n); partial_sort O(n log k); binary search O(log n); set ops O(n+m); make_heap O(n).
- → **Big-O ties broken by constants + cache locality** → contiguous beats node-based 10–50×.
- → **Practice:** default vector; `reserve`; `noexcept` moves; right-complexity algorithm; **measure at -O2**.
- → **Decision tree:** fixed→array; keyed→(ordered?map:unordered_map); both-ends→deque; splice/stable→list; else **vector**.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────── STL COMPLEXITY & SELECTION MASTER CHEAT SHEET ──────────────────┐
│ SEQUENCE:        []     push_back  push_front  mid-insert(iter)  splice   cache    │
│   array         O(1)     —          —            —               —        best     │
│   vector        O(1)     O(1)amort  O(n)         O(n)            —        best     │
│   deque         O(1)     O(1)       O(1)         O(n)            —        medium   │
│   list           —       O(1)       O(1)         O(1)           O(1)      poor     │
│   forward_list   —       —(after)   O(1)         O(1)(after)    O(1)      poor     │
│                                                                                    │
│ ASSOCIATIVE:            find/insert/erase   ordered?   range?   iter                │
│   map/set (RB-tree)     O(log n)            YES        YES      bidirectional       │
│   unordered_* (hash)    O(1) avg/O(n) worst NO         NO       forward             │
│                                                                                    │
│ ADAPTORS: stack/queue push/pop O(1) · priority_queue push/pop O(log n), top O(1)    │
│           build heap from n = O(n)                                                  │
│                                                                                    │
│ ALGORITHMS: sort O(n log n) · stable_sort O(n log n) · partial_sort O(n log k)      │
│   nth_element O(n) · partition O(n) · binary_search/lower/upper O(log n)            │
│   set ops O(n+m) · make_heap O(n) · accumulate/reduce O(n) · min/max_element O(n)   │
│                                                                                    │
│ INVALIDATION: vector realloc→ALL · deque ends→iters(refs ok),mid→all ·              │
│   list/map/set→only erased · unordered rehash→iters(refs ok)                        │
│                                                                                    │
│ MEMORY/elem: vector 0(+cap) · list ~16-32B · fwd_list ~8-16B · map ~32-40B          │
│                                                                                    │
│ BIG-O TIES broken by CONSTANTS + CACHE LOCALITY → contiguous beats node 10-50×.     │
│ RULES: default vector · reserve known sizes · noexcept moves · right-complexity     │
│   algorithm (nth_element/partial_sort/lower_bound) · MEASURE at -O2.                │
│                                                                                    │
│ DECISION: fixed→array · keyed→(ordered?map:unordered_map) · both-ends→deque ·        │
│   splice/stable-iters→list · LIFO→stack · FIFO→queue · max/min→priority_queue ·      │
│   ELSE → vector                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *vector*: O(1) index, amortized O(1) append, O(n) middle, best cache — the default.
- *map*: O(log n), sorted, range queries; *unordered_map*: avg O(1), no order, worst O(n).
- *list*: O(1) splice/stable iters, no random access, cache-hostile.
- *deque*: O(1) both ends + O(1) index, not contiguous.
- *priority_queue*: push/pop O(log n), top O(1); heapify O(n).
- *median* = `nth_element` O(n); *top-k* = `partial_sort` O(n log k).
- *Big-O ties* → decided by constants + cache; measure at -O2.

---

*End of Chapter 29. Next: [Week 4 Revision Sheet](week-04-revision.md).*
