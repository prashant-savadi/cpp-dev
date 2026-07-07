# Chapter 22 — STL Architecture & Iterators

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S6 STL | **Week:** 4 | **Prerequisites:** Ch 06 (Classes), Ch 11 (Copy/Move), Ch 14 (References), Ch 18 (Smart pointers), Ch 20 (Pointers). Basic templates (Ch 30 gives the full treatment).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What the STL actually is
   - 4.2 The four pillars: containers, iterators, algorithms, function objects
   - 4.3 The generic-programming decoupling idea
   - 4.4 Iterators: the universal cursor
   - 4.5 The five (six) iterator categories
   - 4.6 Iterator operations and `std::` helpers
   - 4.7 Ranges are half-open `[begin, end)`
   - 4.8 `begin()/end()`, `cbegin`, `rbegin`, and free functions
   - 4.9 Iterator traits and tag dispatch
   - 4.10 Iterator invalidation (overview)
   - 4.11 Allocators (the fifth wheel)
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

- Explain what the **Standard Template Library (STL)** is and its **four/five pillars**: containers, iterators, algorithms, function objects, and allocators.
- Articulate the **generic-programming insight** that makes `N` containers × `M` algorithms cost `N + M` instead of `N × M` implementations.
- Define an **iterator** as a generalized pointer, and name the **five iterator categories** (input, output, forward, bidirectional, random-access) plus C++20's **contiguous** refinement.
- State exactly which **operations** each iterator category supports, and predict which algorithms compile with which iterators.
- Use **half-open ranges** `[begin, end)` correctly and explain why the STL chose them.
- Pick between `begin/end`, `cbegin/cend`, `rbegin/rend`, and the free functions `std::begin`, `std::size`, `std::data`, `std::ssize`.
- Explain **iterator traits** and **tag dispatch**, and how `std::advance`/`std::distance` specialize on category.
- Describe **iterator invalidation** at a high level and why it is the #1 STL bug.
- Explain where **allocators** fit and why you rarely touch them.

---

## 2. Prerequisites

- **Classes & operator overloading (Ch 06, Ch 10):** iterators are objects that overload `*`, `->`, `++`, `==`.
- **References (Ch 14):** `operator*` usually returns a reference; understanding lvalue/rvalue matters.
- **Pointers (Ch 20):** a raw pointer *is* a random-access iterator; the mental model transfers directly.
- **Templates (intro):** the STL is templates all the way down. You do **not** need to write templates yet — Ch 30 covers that — but you must be comfortable reading `template<class T>` and `std::vector<int>`.

Everything else is defined here the first time it appears.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Before the STL, every C++ project reinvented dynamic arrays, linked lists, hash maps, and the algorithms over them (sort, search, unique, merge). Worse, an algorithm written for arrays could not be reused for a linked list — the code was hard-wired to one data structure. If you had **N** containers and **M** algorithms, you faced writing up to **N × M** hand-tuned combinations. That is a combinatorial explosion of duplicated, buggy code.

Alexander Stepanov's insight (which became the STL, standardized in C++98) was to insert a thin, uniform layer — **iterators** — between containers and algorithms. Algorithms are written against iterators, not containers. Containers expose iterators. Now `sort` works on anything that provides random-access iterators, and you write **N + M** pieces instead of **N × M**.

### Analogy: power sockets and appliances

Think of a wall **power socket** as a standard interface.

- **Containers** are like different **power stations** (coal, solar, hydro) — wildly different internals.
- **Algorithms** are like **appliances** (kettle, laptop charger, lamp) — they don't care how electricity was generated.
- **Iterators** are the **standard plug/socket** in between. Because everyone agrees on the socket shape (voltage, pin layout), any appliance works with any power source.

You never rewire your kettle for a different power plant. Likewise, `std::sort` never gets rewritten for `vector` vs `deque` — it just needs the "random-access socket."

### Analogy: a cursor in a document

An **iterator** is a cursor. `*it` reads the character under the cursor; `++it` moves it one position right. A range `[begin, end)` is "from the first character up to, but not including, one past the last." The "one past the last" position (`end`) is like the blinking cursor sitting *after* the final character — a valid place to *point*, never a place to *read*.

---

## 4. Complete Explanation (Theory)

### 4.1 What the STL actually is

The **STL** is the portion of the C++ Standard Library built on **generic programming** with templates. Historically "STL" refers to the containers/iterators/algorithms/functors framework (Stepanov & Lee, HP, 1994). Colloquially people say "STL" to mean "the standard library," but strictly it is these cooperating components. In this book we use **STL** for the container/iterator/algorithm/functor/allocator framework.

Key property: **it is a library, not a language feature.** Everything is ordinary templated C++ that you could (in principle) write yourself. There is no compiler magic — which is exactly why understanding it deeply pays off.

### 4.2 The four pillars: containers, iterators, algorithms, function objects

| Pillar | What it is | Examples |
|--------|-----------|----------|
| **Containers** | Objects that own and manage a collection of elements | `vector`, `deque`, `list`, `map`, `unordered_map`, `set` |
| **Iterators** | Generalized pointers that traverse a container's elements | `vector<int>::iterator`, `list<int>::const_iterator` |
| **Algorithms** | Free function templates that operate on iterator ranges | `sort`, `find`, `accumulate`, `transform`, `copy` |
| **Function objects (functors)** | Callable objects passed to algorithms to customize behavior | lambdas, `std::less<>`, `std::plus<>`, `std::function` |

A fifth pillar, **allocators**, controls how containers obtain raw memory (see 4.11). You almost never touch it directly, but it is part of the architecture.

The glue is the iterator. **Algorithms talk to iterators; containers produce iterators; functors customize algorithms.**

```text
  CONTAINERS  ──produce──►  ITERATORS  ──consumed by──►  ALGORITHMS
                                                              ▲
                              FUNCTION OBJECTS ──customize────┘
       ▲
   ALLOCATORS supply raw memory to containers
```

### 4.3 The generic-programming decoupling idea

Consider finding a value. A naive design would need `find_in_vector`, `find_in_list`, `find_in_deque`, … The STL writes **one** `std::find`:

```cpp
template <class InputIt, class T>
InputIt find(InputIt first, InputIt last, const T& value) {
    for (; first != last; ++first)
        if (*first == value)
            return first;
    return last;
}
```

Notice: `find` mentions **no container**. It only uses `!=`, `++`, and `*` on the iterators, plus `==` on the elements. Any type providing those operations works — `vector` iterators, `list` iterators, even raw pointers into a C array. This is **generic programming**: writing algorithms against the *minimal set of operations* (a **concept**) rather than concrete types.

The formalization of "the minimal set of operations" is exactly the **iterator categories** (4.5), and in C++20 they became first-class **concepts** (`std::input_iterator`, etc.).

### 4.4 Iterators: the universal cursor

An **iterator** is any object that behaves like a pointer for the operations an algorithm needs:

- **Dereference** `*it` — read (and possibly write) the current element.
- **Member access** `it->m` — shorthand for `(*it).m`.
- **Increment** `++it` — advance to the next element.
- **Comparison** `it == jt`, `it != jt` — are two iterators at the same position?

Not all iterators support all operations. A network input stream can be read forward once (`++`, `*` to read) but you cannot go backwards or index into it. A `list` iterator can go forward and backward (`++`, `--`) but cannot jump 100 elements in O(1). A `vector` iterator can do `it + 100` in O(1). These differences are captured by **categories**.

### 4.5 The five (six) iterator categories

Categories form a **hierarchy of capability** — each stronger one supports everything the weaker ones do, plus more.

```text
                 (weakest)                                   (strongest)
  Input ──┐
          ├──► Forward ──► Bidirectional ──► Random-Access ──► Contiguous (C++20)
  Output ─┘
```

| Category | New capabilities | Multi-pass? | Canonical source |
|----------|------------------|:-----------:|------------------|
| **Input** | read `*it` (once), `++`, `==`/`!=` | No | `istream_iterator`, single-pass streams |
| **Output** | write `*it = v`, `++` | No | `ostream_iterator`, `back_inserter` |
| **Forward** | read/write, multi-pass over same range | Yes | `forward_list`, `unordered_*` |
| **Bidirectional** | adds `--it` | Yes | `list`, `set`, `map` |
| **Random-Access** | adds `it + n`, `it - n`, `it[n]`, `it < jt`, `jt - it` in O(1) | Yes | `vector`, `deque`, `array` |
| **Contiguous** (C++20) | random-access **and** elements are physically adjacent in memory (`&*(it+n) == &*it + n`) | Yes | `vector`, `array`, `string`, raw pointers |

Definitions of key terms:

- **Multi-pass:** you may traverse the same range more than once and get the same elements. Input/output iterators are **single-pass** — once consumed, gone (think: reading from a socket).
- **Random-access:** you can jump `n` steps in **O(1)** and subtract two iterators to get a distance in **O(1)**.
- **Contiguous:** a C++20 refinement of random-access guaranteeing the elements sit in one unbroken block of memory (so `&*it` gives a usable pointer to a real array — important for C APIs and SIMD).

**Why this matters for algorithms:** each algorithm documents the *minimum* category it needs.

| Algorithm | Minimum iterator category | Why |
|-----------|---------------------------|-----|
| `std::find`, `std::copy` | Input / Output | single forward pass |
| `std::replace`, `std::for_each` | Forward | may re-read |
| `std::reverse`, `std::next_permutation` | Bidirectional | needs `--` |
| `std::sort`, `std::nth_element`, `binary_search` | Random-Access | needs O(1) jumps / midpoints |

This is why `std::sort(myList.begin(), myList.end())` **fails to compile**: `list` gives bidirectional iterators, but `sort` demands random-access. The fix is the member `myList.sort()`.

### 4.6 Iterator operations and `std::` helpers

Because not every iterator supports `+ n`, the STL provides **category-aware** helper functions that do the right thing efficiently:

| Helper | Purpose | Cost |
|--------|---------|------|
| `std::advance(it, n)` | move `it` by `n` (may be negative for bidirectional) | O(1) random-access, O(n) otherwise |
| `std::next(it, n=1)` | return `it` advanced by `n` (non-mutating) | same as advance |
| `std::prev(it, n=1)` | return `it` moved back by `n` | needs bidirectional |
| `std::distance(a, b)` | number of steps from `a` to `b` | O(1) random-access, O(n) otherwise |

These use **tag dispatch** (4.9) to select the O(1) path when possible. Prefer them over hand-written loops when writing generic code — they document intent and stay efficient across categories.

### 4.7 Ranges are half-open `[begin, end)`

Every STL range is **half-open**: it includes `begin` but **excludes** `end`. `end` points **one past the last** element.

Why half-open is brilliant:

1. **Empty range is natural:** `begin == end` means "empty." No special-casing.
2. **Size is a subtraction:** `end - begin` (for random-access) is exactly the number of elements — no off-by-one.
3. **Loop condition is clean:** `for (it = begin; it != end; ++it)` visits every element exactly once and stops correctly.
4. **Composability:** splitting `[b, e)` at `m` gives `[b, m)` and `[m, e)` with no overlap and no gap.
5. **"Not found" has a home:** algorithms return `end` to mean "no result," which is always a valid, comparable iterator.

```text
   vector: [ 10 | 20 | 30 | 40 ]
             ^                    ^
           begin()              end()  (one past 40 — do NOT dereference)
   Range [begin, end) = {10, 20, 30, 40}
```

**Never dereference `end()`** — it does not point to an element. It is a *sentinel*.

### 4.8 `begin()/end()`, `cbegin`, `rbegin`, and free functions

Containers expose several iterator-pair accessors:

| Accessor | Returns | Direction | Const? |
|----------|---------|-----------|--------|
| `begin() / end()` | `iterator` (or `const_iterator` on a const object) | forward | mutable if object non-const |
| `cbegin() / cend()` | `const_iterator` always | forward | read-only |
| `rbegin() / rend()` | `reverse_iterator` | backward | mutable |
| `crbegin() / crend()` | `const_reverse_iterator` | backward | read-only |

A **`const_iterator`** lets you read but not modify elements. A **`reverse_iterator`** wraps a normal iterator so that `++` moves *backward*; `rbegin()` points at the last element and `rend()` is one-before-first.

C++11 added **free functions** `std::begin(c)`/`std::end(c)` that also work on **raw C arrays** (`int a[5];` → `std::begin(a)` is `a`, `std::end(a)` is `a+5`). Prefer these in generic code. C++17/20 added `std::size(c)`, `std::empty(c)`, `std::data(c)`, and `std::ssize(c)` (signed size — avoids unsigned pitfalls).

### 4.9 Iterator traits and tag dispatch

How does `std::advance` know whether it can jump in O(1)? Through **`std::iterator_traits<It>`**, a trait class that exposes, for any iterator type:

- `value_type` — the element type,
- `difference_type` — the signed integer type for distances (`ptrdiff_t`),
- `pointer`, `reference`,
- `iterator_category` — a **tag type** like `std::random_access_iterator_tag`.

The category is an empty struct used purely for overload resolution. `advance` is written with overloads keyed on the tag; the compiler picks the O(1) version for random-access, the loop version otherwise. This technique — choosing an implementation at compile time based on a trait's tag type — is **tag dispatch**, and it is one of the most important idioms in generic C++.

```cpp
// Simplified sketch of the tag-dispatch mechanism
template <class It, class Dist>
void advance_impl(It& it, Dist n, std::random_access_iterator_tag) {
    it += n;                       // O(1)
}
template <class It, class Dist>
void advance_impl(It& it, Dist n, std::bidirectional_iterator_tag) {
    if (n >= 0) while (n--) ++it;  // O(n)
    else        while (n++) --it;
}
template <class It, class Dist>
void advance(It& it, Dist n) {
    advance_impl(it, n,
        typename std::iterator_traits<It>::iterator_category{});
}
```

C++20 reframes categories as **concepts** (`std::random_access_iterator<It>`) but the traits still exist and underpin them. Interviewers love asking "how does `distance` become O(1) for vectors but O(n) for lists?" — the answer is iterator traits + tag dispatch.

### 4.10 Iterator invalidation (overview)

An iterator (also pointers and references to elements) can become **invalid** — pointing at freed or moved memory — when the container mutates. Using an invalidated iterator is **undefined behavior** and a top source of crashes. The rules differ per container; here is the architectural summary (per-container detail in Ch 23–24):

| Container | Insertion invalidates | Erasure invalidates |
|-----------|-----------------------|---------------------|
| `vector` | **all** iterators if reallocation; else those at/after insert point | those at/after erase point |
| `deque` | all iterators (usually); refs stay valid only for ends | those in the middle |
| `list` / `forward_list` | none (only the erased one) | only the erased element |
| `set/map` (trees) | none | only the erased element |
| `unordered_*` | iterators invalidated on **rehash**; refs survive | only the erased element |

The takeaway now: **node-based containers (`list`, `map`, `set`) keep iterators/references stable across insert; `vector` does not.** This alone drives many container choices.

### 4.11 Allocators (the fifth wheel)

An **allocator** is the policy object a container uses to acquire and release raw memory (and, historically, construct/destroy objects). Every container has a defaulted allocator template parameter:

```cpp
template<class T, class Allocator = std::allocator<T>>
class vector;
```

`std::allocator<T>` just wraps `::operator new`/`::operator delete`. You supply a custom allocator only for special needs: arena/pool allocation, shared memory, tracking, or embedded systems without a heap. C++17 added **polymorphic memory resources** (`std::pmr`) so allocation strategy can be chosen at *runtime* without changing the container's type. For interviews at SDE-II level, know that allocators exist, decouple memory policy from data structure, and that `std::pmr` is the modern ergonomic path. Deep custom-allocator writing is rarely required.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The decoupling: N + M, not N × M

```text
    WITHOUT ITERATORS (N containers × M algorithms)      WITH ITERATORS (N + M)

    sort_vector   find_vector   ...                       vector ─┐
    sort_list     find_list     ...                       list   ─┤
    sort_deque    find_deque    ...                       deque  ─┤──► [iterators] ──► sort
       (N × M hand-written combinations)                  array  ─┘                    find
                                                                                       copy ...
    every new container OR algorithm                      add a container: +1
    multiplies the work                                   add an algorithm: +1
```

### 5.2 Iterator category hierarchy (capabilities accumulate)

```text
                         can do:  *read  ++  ==   *write  multipass  --   +n/[n]/<  contiguous&
   Input        ────────────────►   Y    Y   Y      .        .       .       .          .
   Output       ────────────────►   .    Y   .      Y        .       .       .          .
   Forward      ────────────────►   Y    Y   Y     (Y)       Y       .       .          .
   Bidirectional ───────────────►   Y    Y   Y     (Y)       Y       Y       .          .
   Random-Access ───────────────►   Y    Y   Y     (Y)       Y       Y       Y          .
   Contiguous   ────────────────►   Y    Y   Y     (Y)       Y       Y       Y          Y
   (Y) = writable for mutable (non-const) iterators
```

### 5.3 Half-open range and the sentinel `end()`

```text
   Elements:      A     B     C     D
   Positions:  [  *  ][ *  ][ *  ][ *  ][    ]
                 ^                          ^
               begin()                    end()  (one-past-last, sentinel)

   Loop:  for (it = begin; it != end; ++it)  visits A,B,C,D then stops.
   Empty: begin == end.
   Find miss returns end().  NEVER do *end().
```

### 5.4 A raw pointer IS a random-access iterator

```text
   int a[4] = {10,20,30,40};
   int* p = a;      // p is begin()
   int* q = a + 4;  // q is end()

   Memory:  [10][20][30][40][ ?? ]
             ^p                ^q
   *p == 10;  *(p+2) == 30;  q - p == 4;  p < q == true
   This is exactly the contract std::sort(a, a+4) relies on.
```

### 5.5 Reverse iterator wraps a base iterator (offset by one)

```text
   forward:   begin ─────────────────► end
              [ A ][ B ][ C ][ D ][   ]
   rbegin points "logically" at D, but its BASE points one past D:
              rend                         rbegin
               ^                              ^
   *rbegin == D,  ++rbegin -> C ... ,  rend == one-before-A (not dereferenceable)
   Key identity:  &*ri  ==  &*(ri.base() - 1)
```

---

## 6. Syntax Reference

```cpp
#include <vector>
#include <list>
#include <iterator>   // std::advance, next, prev, distance, back_inserter, *stream_iterator
#include <algorithm>  // std::find, std::copy, ...

std::vector<int> v{1,2,3,4,5};

// --- getting iterators ---
auto b  = v.begin();     // iterator
auto e  = v.end();       // one-past-last
auto cb = v.cbegin();    // const_iterator (read-only)
auto rb = v.rbegin();    // reverse iterator (last element)
auto re = v.rend();      // reverse end (before first)

// --- free functions (also work on C arrays) ---
int arr[3]{7,8,9};
auto ab = std::begin(arr);      // == arr
auto ae = std::end(arr);        // == arr + 3
auto n  = std::size(v);         // 5 (unsigned)
auto sn = std::ssize(v);        // 5 (signed, C++20)
auto p  = std::data(v);         // pointer to first element (contiguous only)

// --- category-aware movement ---
auto it = v.begin();
std::advance(it, 2);            // it now at v[2]
auto nx = std::next(v.begin()); // v[1], leaves original unchanged
auto pv = std::prev(v.end());   // last element
auto d  = std::distance(v.begin(), v.end());  // 5

// --- traits ---
using It = std::vector<int>::iterator;
static_assert(std::is_same_v<std::iterator_traits<It>::value_type, int>);

// --- output iterators for inserting ---
std::vector<int> out;
std::copy(v.begin(), v.end(), std::back_inserter(out)); // push_back each

// --- stream iterators ---
#include <sstream>
std::istringstream in{"1 2 3"};
std::vector<int> nums(std::istream_iterator<int>{in},
                      std::istream_iterator<int>{});     // range ctor

// --- range-for (uses begin()/end() under the hood) ---
for (int x : v) { /* ... */ }
for (auto it = v.begin(); it != v.end(); ++it) { /* ... */ }

// --- C++20 concepts on iterators ---
#include <iterator>
static_assert(std::random_access_iterator<It>);
static_assert(std::contiguous_iterator<It>);
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile every example with:
> `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — One algorithm, many containers (the whole point)

```cpp
// ex1_generic_find.cpp
#include <vector>
#include <list>
#include <set>
#include <algorithm>
#include <iostream>

template <class Container>
void report(const Container& c, int target) {
    auto it = std::find(c.begin(), c.end(), target);
    if (it != c.end())
        std::cout << "found " << target << '\n';
    else
        std::cout << target << " not found\n";
}

int main() {
    std::vector<int> v{1, 2, 3};
    std::list<int>   l{4, 5, 6};
    std::set<int>    s{7, 8, 9};
    report(v, 2);   // found 2
    report(l, 99);  // 99 not found
    report(s, 8);   // found 8
}
```

```text
found 2
99 not found
found 8
```

The *same* `std::find` served three completely different data structures. That is the STL thesis in five lines.

### Example 2 — Category matters: why `std::sort` rejects a `list`

```cpp
// ex2_sort_category.cpp
#include <vector>
#include <list>
#include <algorithm>
#include <iostream>

int main() {
    std::vector<int> v{3, 1, 2};
    std::sort(v.begin(), v.end());          // OK: random-access iterators
    for (int x : v) std::cout << x << ' ';
    std::cout << '\n';

    std::list<int> l{3, 1, 2};
    // std::sort(l.begin(), l.end());       // COMPILE ERROR: needs random-access
    l.sort();                                // member sort: O(n log n), no random access
    for (int x : l) std::cout << x << ' ';
    std::cout << '\n';
}
```

```text
1 2 3
1 2 3
```

Uncommenting the `std::sort(l...)` line yields a template error mentioning `random_access_iterator` / `__cpp` requirements — the category contract is enforced at compile time.

### Example 3 — `advance`/`distance` are O(1) or O(n) depending on category

```cpp
// ex3_advance_distance.cpp
#include <vector>
#include <list>
#include <iterator>
#include <iostream>

int main() {
    std::vector<int> v{10,20,30,40,50};
    std::list<int>   l{10,20,30,40,50};

    auto vit = v.begin();
    std::advance(vit, 3);   // O(1): vit += 3
    std::cout << "vector[3] = " << *vit << '\n';

    auto lit = l.begin();
    std::advance(lit, 3);   // O(n): steps ++ three times
    std::cout << "list 4th  = " << *lit << '\n';

    std::cout << "vec dist  = " << std::distance(v.begin(), v.end()) << '\n'; // O(1)
    std::cout << "list dist = " << std::distance(l.begin(), l.end()) << '\n'; // O(n)
}
```

```text
vector[3] = 40
list 4th  = 40
vec dist  = 5
list dist = 5
```

Same interface, different cost — the traits pick the right implementation.

### Example 4 — Half-open ranges, sub-ranges, and the `end()` sentinel

```cpp
// ex4_ranges.cpp
#include <vector>
#include <numeric>
#include <iostream>

int main() {
    std::vector<int> v{1,2,3,4,5,6};
    auto mid = v.begin() + v.size() / 2;

    int left  = std::accumulate(v.begin(), mid, 0);  // [begin, mid)  = 1+2+3
    int right = std::accumulate(mid, v.end(), 0);     // [mid, end)   = 4+5+6
    std::cout << "left=" << left << " right=" << right
              << " total=" << left + right << '\n';

    // Empty range: begin==begin sums to 0, no special case needed.
    std::cout << "empty sum = "
              << std::accumulate(v.begin(), v.begin(), 0) << '\n';
}
```

```text
left=6 right=15 total=21
empty sum = 0
```

Splitting `[begin,end)` at `mid` gives two ranges with no gap and no overlap — the elegance of half-open ranges.

### Example 5 — Output & stream iterators (adapting I/O to the iterator model)

```cpp
// ex5_stream_iterators.cpp
#include <iostream>
#include <iterator>
#include <vector>
#include <algorithm>
#include <sstream>

int main() {
    std::istringstream in{"5 3 8 1 9"};
    // Build a vector by treating the stream as an INPUT iterator range:
    std::vector<int> data(std::istream_iterator<int>{in},
                          std::istream_iterator<int>{});   // default = end sentinel

    std::sort(data.begin(), data.end());

    // Print by treating cout as an OUTPUT iterator:
    std::copy(data.begin(), data.end(),
              std::ostream_iterator<int>(std::cout, " "));
    std::cout << '\n';
}
```

```text
1 3 5 8 9
```

The same algorithms (`copy`) that work on memory also work on I/O, because streams are wrapped as iterators.

### Example 6 — Writing your own minimal forward iterator

```cpp
// ex6_custom_iterator.cpp
#include <iostream>
#include <iterator>
#include <algorithm>

// A range [0, n) with no storage — iterator generates values on the fly.
class CountIter {
    int value_;
public:
    using iterator_category = std::forward_iterator_tag;
    using value_type        = int;
    using difference_type   = std::ptrdiff_t;
    using pointer           = const int*;
    using reference         = const int&;

    explicit CountIter(int v = 0) : value_(v) {}
    reference operator*() const { return value_; }
    CountIter& operator++()    { ++value_; return *this; }
    CountIter  operator++(int) { auto t = *this; ++value_; return t; }
    bool operator==(const CountIter& o) const { return value_ == o.value_; }
    bool operator!=(const CountIter& o) const { return !(*this == o); }
};

int main() {
    CountIter first{0}, last{5};
    int total = 0;
    for (auto it = first; it != last; ++it) total += *it;   // 0+1+2+3+4
    std::cout << "sum 0..4 = " << total << '\n';

    // Works with a standard algorithm too:
    std::cout << "count    = " << std::distance(first, last) << '\n';
}
```

```text
sum 0..4 = 10
count    = 5
```

By providing the five traits and the required operators, our type plugs straight into the algorithm framework — proof there is no magic.

---

## 8. Step-by-Step Walkthrough

Let's trace `std::find(v.begin(), v.end(), 3)` on `std::vector<int> v{1,2,3,4}` from Example 1's mechanism.

**Setup.** `v` stores `1 2 3 4` contiguously. `v.begin()` is essentially a pointer to the `1`; `v.end()` points one past the `4`.

```text
   addresses:  [0x100][0x104][0x108][0x10c][0x110]
   values:     [  1  ][  2  ][  3  ][  4  ][  ??  ]
                 ^first                       ^last
```

**Iteration 1.** `first != last`? `0x100 != 0x110` → true. `*first == 3`? `1 == 3` → false. `++first` → `0x104`.

**Iteration 2.** `0x104 != 0x110` → true. `*first == 3`? `2 == 3` → false. `++first` → `0x108`.

**Iteration 3.** `0x108 != 0x110` → true. `*first == 3`? `3 == 3` → **true**. `return first` (pointing at `0x108`).

**Caller.** `it != v.end()` → `0x108 != 0x110` → true → prints "found 3".

**Key observations:**
- `find` never mentioned `vector`. It used only `!=`, `*`, `++`. Swap in a `list` and the *only* change is that `++first` follows a `next` pointer instead of adding 4 bytes — the loop is byte-for-byte identical source.
- The comparison `first != last` is why `end()` must be a valid, comparable position (the sentinel) even though it is never dereferenced.
- Had the value been absent, the loop would end with `first == last`, and `find` returns `last` — the caller's `it != end()` check is false → "not found." That's the half-open contract paying off.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03/11) | Modern (C++17/20) |
|--------|----------------------|-------------------|
| Getting iterators generically | member `c.begin()` only | `std::begin(c)`/`std::end(c)` free functions (also for arrays) |
| Const iteration | `const_iterator` via casts/typedefs, verbose | `cbegin()`/`cend()`; `auto`; range-for |
| Iterator boilerplate | derive from deprecated `std::iterator<>` | define the 5 member typedefs directly (`std::iterator` deprecated in C++17) |
| Category enforcement | SFINAE-based, cryptic errors | **concepts** (`std::random_access_iterator`) → readable errors |
| Size / data | `c.size()`, `&c[0]` (UB if empty) | `std::size`, `std::ssize`, `std::data`, `std::empty` |
| Loop style | explicit iterator `for` loops | range-for; ranges algorithms `std::ranges::sort(v)` (Ch 28) |
| Distance/advance | provided, but manual loops common | prefer `std::next/prev/distance`; ranges pass whole containers |

Modern idiom for the same "find and print" as Example 1:

```cpp
#include <ranges>
#include <algorithm>
// C++20: no begin()/end() ceremony
if (auto it = std::ranges::find(v, 3); it != v.end())
    /* found */;
```

`std::iterator` (the base helper) is **deprecated**; define the five typedefs yourself (as in Example 6). C++20 concepts turn "sort needs random-access" from a wall of template noise into a one-line diagnostic.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Iteration abstraction | Iterators (pointer-like, categories) | Raw pointers / indices | `Iterator<T>` / `Iterable` | `Iterator` trait / `IntoIterator` | `__iter__`/`__next__` protocol |
| Categories / capability tiers | 5–6 formal categories + concepts | none (just pointers) | one-way `hasNext()/next()` | single `Iterator` (fused), `DoubleEndedIterator`, random via indexing | single forward protocol |
| Reverse traversal | `rbegin/rend`, bidirectional iterators | manual index `--` | `ListIterator` (limited) | `.rev()` on `DoubleEndedIterator` | `reversed()` |
| Random access | random-access iterators (`it+n`, O(1)) | pointer arithmetic | index into `List` (not via iterator) | indexing / `nth()` | indexing on sequences |
| Lazy vs eager | algorithms eager; **ranges/views** lazy (C++20) | manual | Streams are lazy | iterator adapters are lazy | generators lazy |
| Invalidation hazard | **yes** — big footgun | yes (dangling pointers) | fail-fast `ConcurrentModificationException` | prevented by borrow checker | RuntimeError on dict/set resize during iter |
| Half-open ranges | `[begin, end)` everywhere | idiomatic `[p, p+n)` | index `[0, size)` | `0..n` (`..` exclusive) | `range(n)` exclusive |

**Big picture:** C++ exposes the richest, most explicit iterator model (categories, arithmetic, contiguity) — powerful and fast, but it hands you the invalidation footgun that Rust's borrow checker and Java's fail-fast checks defend against. Python's protocol is the simplest (forward-only). Rust's iterators are lazy adapters much like C++20 ranges/views.

---

## 11. Compiler Behavior & Memory Implications

- **Iterators are usually zero-overhead.** A `vector<T>::iterator` is, in release builds, typically just a `T*` (or a thin wrapper the optimizer flattens). `sizeof(vector<int>::iterator) == sizeof(int*)` on most implementations. `list<T>::iterator` wraps a node pointer.
- **Templates instantiate per type.** `std::find<vector<int>::iterator,int>` and `std::find<list<int>::iterator,int>` are *different* functions generated at compile time. This is why STL-heavy code can bloat binary size and slow compiles — each instantiation is real emitted code (see Ch 30). It is also why it's fast: no virtual dispatch, everything inlinable.
- **No runtime polymorphism.** Unlike Java's `Iterator` interface (virtual calls), C++ iterator "polymorphism" is **compile-time** (templates). The compiler sees the concrete iterator and can inline `operator++`/`operator*` completely, often reducing a generic algorithm to the same assembly as a hand-written loop.
- **Tag types are empty.** `random_access_iterator_tag` etc. have `sizeof == 1` and vanish after overload resolution — pure compile-time signposts, zero runtime cost.
- **Debug iterators.** Standard libraries offer "checked iterators" (`_GLIBCXX_DEBUG`, MSVC `_ITERATOR_DEBUG_LEVEL`) that carry extra data to catch invalidation/out-of-range at runtime — larger and slower, for debugging only.
- **ABI.** Iterator types are part of a container's type identity; mixing standard-library versions/flags can break ABI — one reason vendors keep iterator layouts stable.

---

## 12. Performance Considerations

- **Prefer contiguous containers (`vector`, `array`) by default.** Their iterators are pointers; traversal is cache-friendly linear memory access — often 10×+ faster than pointer-chasing `list` for the same operation despite equal Big-O, because of cache locality.
- **Use category-appropriate algorithms.** `std::distance`/`advance` are O(1) on random-access but O(n) on list/forward_list — don't call `distance` in a hot loop over a `list`.
- **`reserve()` before bulk `push_back`** to avoid reallocation churn (which also invalidates iterators). See Ch 23.
- **Reverse iteration is not free on singly-linked structures** — `forward_list` has no `rbegin`. Choose the structure to match access pattern.
- **Avoid recomputing `end()` if the container is stable**, but *do* re-fetch `end()` after mutation. Caching `end()` across an insert is a classic invalidation bug.
- **Measure, don't guess.** Big-O ties (e.g., vector vs deque middle-erase both O(n)) are decided by constants and cache behavior; profile with real data.
- **Range-for compiles to the same code** as the explicit iterator loop — use it for clarity with zero cost.

---

## 13. Common Mistakes

- **Dereferencing `end()`** — it's a sentinel, not an element. `*v.end()` is undefined behavior. Always check `it != end()` first.
- **Using an invalidated iterator** after `push_back` (reallocation), `erase`, `insert`, or `clear`. #1 STL crash. Re-obtain iterators after mutation, or use the return value of `erase`/`insert`.
- **`std::sort` on a `list`/`set`** — those aren't random-access. Use member `list::sort`; `set` is already sorted.
- **Mismatched iterator pairs** — passing `a.begin()` and `b.end()` from different containers → UB. Always pair from the same container instance.
- **`erase` in a loop with `++it` afterwards** — `erase` invalidates `it`; use `it = c.erase(it);` and don't `++` on that branch.
- **Comparing iterators with `<` on non-random-access** — only random-access iterators support `<`; use `!=` for loops.
- **Assuming `distance` is cheap** on `list`/streams — it's O(n); for input iterators it also *consumes* the range.
- **Off-by-one with reverse iterators** — `ri.base()` points *one past* the element `ri` refers to. Converting reverse↔forward iterators trips people up.
- **Holding an iterator across a rehash** of an `unordered_map` (insert may rehash) — iterators invalidated (references/pointers survive).
- **Forgetting the five typedefs** when writing a custom iterator → algorithms fail to compile via traits.

---

## 14. Best Practices & Coding Standards

- **Default to `vector`.** Reach for other containers only when the access pattern demands it (Ch 23–24, Ch 29).
- **Use range-based for and C++20 ranges algorithms** (`std::ranges::sort(v)`) to avoid begin/end boilerplate and mismatched pairs (Core Guidelines ES.71, SL.con).
- **Prefer `cbegin`/`cend`/`const&`** when not modifying — const-correctness catches bugs and enables optimizations.
- **Never cache `end()` across a mutation.** Re-query, or use `erase`/`insert` return values.
- **Use `std::begin/std::size/std::ssize/std::data`** in generic code so it also works on arrays and third-party ranges (Core Guidelines SL.con.2).
- **Use `std::next/std::prev/std::advance/std::distance`** instead of hand arithmetic in generic code — correct for every category.
- **When writing an iterator, define the five member typedefs** (`iterator_category`, `value_type`, `difference_type`, `pointer`, `reference`); don't inherit the deprecated `std::iterator`.
- **Prefer `ssize`/signed loop counters** where you subtract, to dodge unsigned wraparound bugs.
- **Document the minimum iterator category** your generic function requires; in C++20, constrain with concepts.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"What is the STL and how are its parts connected?"* — Want: containers/iterators/algorithms/functors(+allocators), glued by iterators; the N+M decoupling.
- *"Name the iterator categories and what each supports."* — Want the hierarchy and one example source per category.
- *"Why can't you `std::sort` a `std::list`?"* — Category mismatch (bidirectional vs random-access); use member `sort`.
- *"How is `std::distance` O(1) for vectors but O(n) for lists?"* — Iterator traits + tag dispatch selecting overloads by `iterator_category`.
- *"What is iterator invalidation? Which containers keep iterators stable?"* — Node-based (`list`,`map`,`set`) stable on insert; `vector` reallocates.
- *"What does `end()` point to?"* — One-past-last sentinel; never dereference; enables half-open ranges and "not found."
- *"Design a custom iterator"* — Provide operators + the five traits (Example 6).

**Real industry usage:**

- The STL is the **baseline vocabulary** of professional C++; code review, APIs, and design discussions assume fluency.
- High-performance domains (HFT, game engines, databases) lean on **contiguous containers + algorithms** for cache locality, and sometimes custom **allocators/`pmr`** for arena allocation.
- Generic library code (Boost, Abseil, folly) is built on the iterator/trait model; understanding tag dispatch is essential to reading and extending it.
- Iterator invalidation bugs are a recurring source of production crashes and CVEs — interviewers test it because it matters.

---

## 16. FAQs

**Q: Is a raw pointer really an iterator?**
A: Yes — a pointer into an array satisfies the **contiguous** (hence random-access) iterator requirements. `std::sort(arr, arr+n)` works precisely because of this. `iterator_traits` has a specialization for pointers.

**Q: What's the difference between `iterator` and `const_iterator`?**
A: `const_iterator` yields `const` references — you can read but not modify elements. Use `cbegin/cend` (or a `const` container) to get them. It's about the *elements'* constness, not the iterator's own.

**Q: Are input and output iterators "lower" than forward?**
A: They're the weakest and are **single-pass**. Forward adds the multi-pass guarantee (re-traverse the same range). Input reads, output writes; forward can do both and repeatedly.

**Q: Why half-open `[begin, end)` instead of `[begin, last]`?**
A: Empty ranges (`begin==end`), sizes as subtraction, clean loop termination, gap-free splitting, and a natural "not found" value (`end`). It removes off-by-one edge cases.

**Q: What actually happens when I write a range-based for loop?**
A: The compiler rewrites `for (x : c)` roughly into `auto b = begin(c); auto e = end(c); for(; b!=e; ++b){ x = *b; ... }`. Same cost as the explicit loop.

**Q: How do C++20 concepts relate to categories?**
A: They're the modern spelling. `std::random_access_iterator<It>` is a concept checking the same requirements the `random_access_iterator_tag` denoted, with far better error messages. Traits still exist underneath.

**Q: Do I need to learn allocators for interviews?**
A: Know they exist, decouple memory policy from containers, default to `std::allocator`, and that `std::pmr` (C++17) lets you swap strategies at runtime. Deep custom allocators are rarely asked at SDE-II.

**Q: What's a "contiguous iterator" and why add it in C++20?**
A: A random-access iterator whose elements are physically adjacent, so `std::to_address(it)` yields a real pointer to a C array. It formalizes what `vector`/`array`/`string` already guaranteed, enabling safe interop with C APIs and SIMD.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt before peeking.

### 17.1 Multiple Choice (20)

1. The STL's core decoupling reduces work from N×M to:
   A) N B) M C) N+M D) N·log M
2. Which is the glue between containers and algorithms?
   A) Allocators B) Iterators C) Functors D) Templates only
3. `std::vector::iterator` is at least which category?
   A) Input B) Forward C) Bidirectional D) Random-access (contiguous)
4. `std::list::iterator` is which category?
   A) Input B) Forward C) Bidirectional D) Random-access
5. Which cannot be done with a forward iterator?
   A) `*it` B) `++it` C) `--it` D) `it == jt`
6. `end()` points to:
   A) The last element B) One past the last element C) The first element D) `nullptr`
7. Which algorithm requires random-access iterators?
   A) `find` B) `copy` C) `sort` D) `for_each`
8. `std::distance` on a `list` is:
   A) O(1) B) O(log n) C) O(n) D) O(n log n)
9. `std::advance(it, 5)` on a `vector` iterator is:
   A) O(1) B) O(5) always a loop C) O(n) D) undefined
10. Which selects an implementation at compile time from `iterator_category`?
    A) Virtual dispatch B) Tag dispatch C) RTTI D) `dynamic_cast`
11. A `const_iterator` prevents:
    A) Advancing the iterator B) Modifying the pointed-to element C) Comparing iterators D) Copying the iterator
12. `std::back_inserter(v)` returns what kind of iterator?
    A) Input B) Output C) Bidirectional D) Random-access
13. Which is single-pass?
    A) Forward B) Bidirectional C) Input D) Random-access
14. Reverse iterator identity: `&*ri ==`
    A) `&*ri.base()` B) `&*(ri.base()-1)` C) `&*(ri.base()+1)` D) `nullptr`
15. `std::begin(arr)` for `int arr[5]` equals:
    A) `arr` B) `arr+5` C) `&arr` D) compile error
16. Inserting into a `vector` that triggers reallocation invalidates:
    A) No iterators B) Only end() C) All iterators D) Only cbegin()
17. Which container keeps iterators valid across insertion?
    A) `vector` B) `deque` C) `list` D) `string`
18. The default allocator wraps:
    A) `malloc` directly B) `::operator new`/`delete` C) `mmap` D) a pool
19. `std::ssize(v)` returns:
    A) unsigned size B) signed size C) capacity D) byte size
20. C++20 `std::contiguous_iterator` guarantees:
    A) O(1) `++` B) elements physically adjacent in memory C) thread safety D) sortedness

### 17.2 Output Prediction (10)

State the output (or the error and its stage).

1.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3};
  auto it=v.begin(); std::cout<<*(it+2); }
```
2.
```cpp
#include <list>
#include <algorithm>
int main(){ std::list<int> l{3,1,2}; std::sort(l.begin(),l.end()); }
```
3.
```cpp
#include <vector>
#include <iterator>
#include <iostream>
int main(){ std::vector<int> v{10,20,30};
  std::cout<<std::distance(v.begin(),v.end()); }
```
4.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,4};
  for(auto it=v.rbegin();it!=v.rend();++it) std::cout<<*it; }
```
5.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3};
  std::cout << (v.begin()==v.end()); }
```
6.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v;
  std::cout << (v.begin()==v.end()); }
```
7.
```cpp
#include <array>
#include <iterator>
#include <iostream>
int main(){ std::array<int,3> a{5,6,7};
  std::cout<<std::size(a)<<*std::prev(std::end(a)); }
```
8.
```cpp
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3};
  auto it=v.begin(); v.push_back(4); std::cout<<*it; } // reallocation likely
```
9.
```cpp
#include <vector>
#include <numeric>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,4};
  std::cout<<std::accumulate(v.begin(),v.begin(),100); }
```
10.
```cpp
#include <forward_list>
#include <iterator>
#include <iostream>
int main(){ std::forward_list<int> f{1,2,3};
  auto it=f.begin(); std::advance(it,2); std::cout<<*it; }
```

### 17.3 Debugging (10)

Find the bug, the stage it manifests, and the fix.

1. `for(auto it=v.begin(); it<=v.end(); ++it) sum+=*it;` — why is this wrong?
2. `std::sort(s.begin(), s.end());` where `s` is a `std::set<int>` — what fails?
3. Erasing while iterating: `for(auto it=v.begin();it!=v.end();++it) if(*it==x) v.erase(it);` — bug?
4. `auto e=v.end(); v.push_back(9); for(auto it=v.begin();it!=e;++it)...` — bug?
5. `int* p=&v[0]; v.reserve(1000); std::cout<<*p;` — bug?
6. Custom iterator compiles as a type but `std::find` fails to instantiate — likely cause?
7. `std::cout << *v.end();` — what's wrong?
8. `std::distance(v.end(), v.begin());` on a vector — result/issue?
9. Mixing: `std::equal(a.begin(), b.end(), c.begin());` — hazard?
10. `for(auto it=l.begin(); it!=l.end(); it+=2)` where `l` is a `list` — why compile error?

### 17.4 Coding (10)

1. Write a generic `template<class It> auto my_sum(It b, It e)` that sums a range using only `!=`, `*`, `++`.
2. Implement `my_distance` that is O(1) for random-access and O(n) otherwise (tag dispatch).
3. Write a function printing any container's elements using `std::begin/std::end`.
4. Use `std::istream_iterator` to read all ints from stdin into a `vector`.
5. Use `std::ostream_iterator` + `std::copy` to print a vector comma-separated.
6. Write a range-based reverse print using `rbegin/rend`.
7. Given a `list`, return an iterator to its 3rd element using `std::next`.
8. Write a checked `at`-like function: given `begin,end,index`, return `*(begin+index)` only if in range, else throw.
9. Implement a `count_if_forward` that requires only forward iterators.
10. Write a minimal contiguous "span-like" view holding `T* begin, T* end` with `begin()/end()/size()`.

### 17.5 Advanced Coding (5)

1. Extend Example 6's `CountIter` into a random-access iterator (add `+`, `-`, `[]`, `<`) and `std::sort` a range built from it via a copy into a vector; verify.
2. Write `advance_generic(it, n)` using `if constexpr` and C++20 concepts instead of tag dispatch; compare readability.
3. Implement a `zip_iterator` over two equal-length vectors that dereferences to a `std::pair<const A&, const B&>` (forward category).
4. Build a filtered forward iterator adaptor (skip elements failing a predicate) and use it with `std::accumulate`.
5. Demonstrate iterator invalidation empirically: capture `&v[0]`, force reallocation with `push_back` in a loop, print addresses before/after, and explain.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Explain the STL architecture and why iterators are the right abstraction. What breaks if we removed categories?" *Expected: N+M decoupling; categories let algorithms state minimum requirements and pick optimal impls.*
2. **(Bloomberg/HFT-style)** "We traverse millions of elements per second. Argue `vector` vs `list` purely on the iterator/memory model." *Expected: contiguous iterators = cache locality; list = pointer chasing, cache misses dominate despite same Big-O.*
3. **(Meta-style)** "A service crashes intermittently after adding items to a `vector` while holding pointers to elements. Diagnose." *Expected: reallocation invalidates pointers/iterators/refs; use indices, `reserve`, or a stable container.*
4. **(Systems-style)** "How would you make `std::distance` O(1) for your custom iterator?" *Expected: declare `random_access_iterator_tag`, implement `operator-`; traits/tag dispatch pick the O(1) path.*
5. **(Library-design-style)** "Design an API that accepts 'any sequence of ints.' What do you take as parameters?" *Expected: a pair of iterators (template) or a C++20 range/`span`; document the minimum category.*

### 17.7 Answer Key

**MCQ:** 1‑C, 2‑B, 3‑D, 4‑C, 5‑C, 6‑B, 7‑C, 8‑C, 9‑A, 10‑B, 11‑B, 12‑B, 13‑C, 14‑B, 15‑A, 16‑C, 17‑C, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `3` — `*(begin+2)` is the third element (random-access `+` allowed).
2. **Compile error** — `list` iterators are bidirectional, `std::sort` needs random-access.
3. `3` — three elements, O(1) distance.
4. `4321` — reverse iteration.
5. `0` — non-empty vector, `begin != end`.
6. `1` — empty vector, `begin == end`.
7. `35` — `size` is 3, last element is 7 → prints `3` then `7` → `37`. (Correction: prints `37`.)
8. **Undefined behavior** — `push_back` likely reallocated, invalidating `it`; may print garbage/crash.
9. `100` — empty range `[begin,begin)`, accumulate returns the init value unchanged.
10. `3` — advancing a forward iterator by 2 reaches the third element (O(n)).

*(Note on #7: `std::size(a)` prints `3`, then `*std::prev(std::end(a))` prints `7`, so output is `37`.)*

**Debugging:**
1. `it<=v.end()` dereferences `end()` on the last iteration (UB) and `<=` also assumes random-access; use `it != v.end()`.
2. `set` iterators are bidirectional and elements are already sorted/immutable-key; `std::sort` won't compile. Don't sort a set.
3. `erase(it)` invalidates `it`; `++it` is then UB. Fix: `it = v.erase(it);` (and skip the `++` that iteration).
4. Cached `e` becomes invalid after `push_back` reallocates. Re-fetch `end()` after mutation; don't cache across inserts.
5. `reserve` reallocates → `p` dangles → UB. Take the pointer *after* reserving, or use an index.
6. Missing the five member typedefs (esp. `iterator_category`/`value_type`), so `iterator_traits` fails → algorithm can't instantiate. Add them.
7. `*v.end()` dereferences the one-past-last sentinel → UB. Never dereference `end()`.
8. Negative distance / UB direction — `distance(a,b)` requires `a` reachable from `b`'s direction; from `end` to `begin` on a vector gives a negative value (defined for random-access as `begin-end` = -size, but logically backwards). Order arguments `begin,end`.
9. Mismatched iterator pair: `a.begin()` with `b.end()` — different containers → UB. Pair from the same container, and ensure equal lengths.
10. `it += 2` needs random-access; `list` is bidirectional → compile error. Use `std::advance(it,2)` (O(n)).

**Coding (sketches):**
1.
```cpp
template<class It> auto my_sum(It b, It e){
  typename std::iterator_traits<It>::value_type s{};
  for(; b!=e; ++b) s += *b; return s; }
```
2.
```cpp
template<class It> auto md(It a, It b, std::random_access_iterator_tag){ return b-a; }
template<class It> auto md(It a, It b, std::input_iterator_tag){
  typename std::iterator_traits<It>::difference_type n=0; for(;a!=b;++a)++n; return n; }
template<class It> auto my_distance(It a, It b){
  return md(a,b, typename std::iterator_traits<It>::iterator_category{}); }
```
3.
```cpp
template<class C> void print(const C& c){
  for(auto it=std::begin(c); it!=std::end(c); ++it) std::cout<<*it<<' ';
  std::cout<<'\n'; }
```
4.
```cpp
std::vector<int> v(std::istream_iterator<int>{std::cin},
                   std::istream_iterator<int>{});
```
5.
```cpp
std::copy(v.begin(), v.end(),
          std::ostream_iterator<int>(std::cout, ","));
```
6.
```cpp
for(auto it=c.rbegin(); it!=c.rend(); ++it) std::cout<<*it<<' ';
```
7.
```cpp
auto it = std::next(l.begin(), 2);   // 3rd element (0-based index 2)
```
8.
```cpp
template<class It> auto checked_at(It b, It e, std::ptrdiff_t i){
  if(i<0 || i>=std::distance(b,e)) throw std::out_of_range("idx");
  return *std::next(b,i); }
```
9.
```cpp
template<class It, class Pred> auto count_if_forward(It b, It e, Pred p){
  long n=0; for(; b!=e; ++b) if(p(*b)) ++n; return n; }   // only ++,*,!=
```
10.
```cpp
template<class T> struct Span {
  T* b; T* e;
  T* begin() const { return b; } T* end() const { return e; }
  std::size_t size() const { return static_cast<std::size_t>(e-b); } };
```

**Advanced (sketches):**
1. Add `difference_type operator-(CountIter)`, `CountIter operator+(int)`, `int operator[](int)`, `operator<`; copy generated values into a `vector` and `std::sort` — proves random-access contract satisfied.
2. `if constexpr (std::random_access_iterator<It>) it += n; else { /* loop */ }` — one function, no overloads; clearer than tag dispatch for many.
3. `zip_iterator` holds two iterators; `operator*` returns `std::pair<const A&,const B&>{*a,*b}`; `++` advances both; `==` compares first. Forward category.
4. Filter adaptor stores current+end+predicate; `++` skips until predicate true or end; `*` returns underlying; usable in `accumulate`.
5. Print `static_cast<void*>(v.data())` before/after a growth loop; the address changes at each reallocation, and any saved pointer/iterator taken before is now dangling — hence UB in #8 above.

---

## 18. Memory Tricks

- **"Containers Cook, Iterators Serve, Algorithms Eat, Functors Season, Allocators Supply."** — the five pillars and their roles.
- **"I-O-F-B-R-C"** for the category ladder: **I**nput, **O**utput, **F**orward, **B**idirectional, **R**andom-access, **C**ontiguous. (*"**I** **O**nly **F**etch **B**ooks, **R**ead **C**arefully."*)
- **"end() is the doorway, not a room."** — you can stand at it (compare) but there's nothing to read.
- **"Half-open = handshake: `[b, e)` — closed hand grabs begin, open hand waves past end."**
- **"List can't leap."** — no random-access → no `std::sort`, no `it + n`.
- **"Traits tell, tags dispatch."** — `iterator_traits` reveals the category; the tag picks the overload.
- **"Vector moves, iterators lose."** — mutating a vector can invalidate everything.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** The STL is a generic-programming framework of five cooperating pillars — **containers** (own elements), **iterators** (generalized pointers that traverse them), **algorithms** (functions over iterator ranges), **function objects** (customize algorithms), and **allocators** (supply memory). The decisive idea is that algorithms are written against **iterators**, not containers, collapsing an `N × M` implementation matrix into `N + M`. Iterators come in a capability hierarchy — **input/output → forward → bidirectional → random-access → contiguous (C++20)** — and each algorithm demands a minimum category, enforced at compile time via **iterator traits** and **tag dispatch** (now also **concepts**). Ranges are **half-open** `[begin, end)`, where `end` is a one-past-last **sentinel** enabling empty ranges, subtraction-based sizes, clean loops, and a natural "not found" value. The chief hazard is **iterator invalidation**: mutating a container (especially `vector` reallocation) can invalidate iterators/pointers/references — node-based containers (`list`, `map`, `set`) are the stable exceptions. Iterators are typically **zero-overhead** (a `vector` iterator is a pointer), and everything is compile-time polymorphism, so generic algorithms optimize to hand-written-loop speed.

**Pointer-based recap:**
- → **5 pillars:** containers, iterators, algorithms, functors, allocators; **iterators are the glue**.
- → **N+M not N×M:** algorithms speak "iterator," not "container."
- → **Categories:** input/output → forward → bidirectional → random-access → contiguous; each adds capability.
- → **Algorithm requirements:** `find/copy`=input/output, `reverse`=bidirectional, `sort/binary_search`=random-access.
- → **`list`/`set` can't `std::sort`** (bidirectional). Use members / already-sorted.
- → **Half-open `[begin,end)`:** `end` is a sentinel — never dereference; empty ⇔ `begin==end`; miss returns `end`.
- → **Traits + tag dispatch** make `distance`/`advance` O(1) on random-access, O(n) otherwise; C++20 spells this with **concepts**.
- → **Invalidation** is the #1 bug: `vector` realloc invalidates all; `list/map/set` keep iterators stable on insert; `unordered_*` invalidate on rehash.
- → **Free functions** `std::begin/end/size/ssize/data` also work on arrays — prefer in generic code.
- → **Zero overhead:** vector iterator ≈ pointer; compile-time polymorphism → inlinable, no vtables.
- → **Allocators** decouple memory policy; default `std::allocator`; `std::pmr` for runtime strategy.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── STL ARCHITECTURE & ITERATORS CHEAT SHEET ────────────────────┐
│ PILLARS: Containers ─produce→ Iterators ─consumed by→ Algorithms                  │
│          Functors customize algorithms;  Allocators feed containers memory        │
│ WIN:     N containers + M algorithms  (not N×M)  because algos use iterators only  │
│                                                                                    │
│ CATEGORIES (weak→strong, capabilities accumulate):                                │
│   Input   : *read(1x) ++ ==            (single-pass)  istream_iterator            │
│   Output  : *write    ++               (single-pass)  ostream/back_inserter       │
│   Forward : read/write, multi-pass                    forward_list, unordered_*   │
│   Bidir   : + --                                      list, set, map              │
│   RandAcc : + it+n, it[n], it<jt, jt-it (all O(1))    vector, deque, array        │
│   Contig  : + physically adjacent memory (C++20)      vector, array, string, T*   │
│                                                                                    │
│ ALGO MIN CATEGORY: find/copy=In/Out · reverse=Bidir · sort/bsearch=RandAcc        │
│ list/set → NO std::sort (use member sort / already sorted)                         │
│                                                                                    │
│ RANGES: half-open [begin,end). end = one-past-last SENTINEL (never *end).          │
│   empty ⇔ begin==end ;  size = end-begin (RandAcc) ;  miss → returns end           │
│                                                                                    │
│ HELPERS: advance(it,n) next/prev(it) distance(a,b)  → O(1) RandAcc, O(n) else      │
│ TRAITS : iterator_traits<It>::{value_type,difference_type,iterator_category,...}   │
│          tag dispatch picks impl by category; C++20 = concepts (random_access_...) │
│                                                                                    │
│ ACCESSORS: begin/end cbegin/cend rbegin/rend crbegin/crend                         │
│ FREE FNS : std::begin/end/size/ssize/empty/data  (also work on C arrays)          │
│                                                                                    │
│ INVALIDATION: vector realloc → ALL invalid; list/map/set stable on insert;        │
│   unordered_* invalid on rehash; erase invalidates the erased (+after for vector)  │
│ RULE: re-fetch end() after mutation; use erase()/insert() return value            │
│                                                                                    │
│ PERF: vector iterators = pointers = cache-friendly; zero-overhead; compile-time    │
│       polymorphism (no vtables). Prefer vector by default.                         │
│ ALLOCATORS: default std::allocator (::operator new); std::pmr for runtime policy   │
└───────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *STL glue* = iterators → N+M not N×M.
- *Categories* = input/output → forward → bidirectional → random-access → contiguous.
- *Can't sort a list* = bidirectional, not random-access.
- *`end()`* = one-past-last sentinel; never dereference.
- *`distance` O(1) vs O(n)* = iterator traits + tag dispatch on category.
- *Invalidation* = vector realloc kills all; node containers stay stable on insert.

---

*End of Chapter 22. Next: [Chapter 23 — Sequence Containers](ch23-sequence-containers.md).*
