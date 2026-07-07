# Chapter 26 — Algorithms (`<algorithm>` and `<numeric>`)

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S6 STL | **Week:** 4 | **Prerequisites:** Ch 22 (Iterators & categories), Ch 23–25 (Containers), Ch 27 (Lambdas — used heavily; introduced inline here). Ranges versions in Ch 28.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What the algorithms library is
   - 4.2 The iterator-range calling convention
   - 4.3 Non-modifying sequence algorithms
   - 4.4 Modifying sequence algorithms
   - 4.5 Partitioning, sorting & sorted-range algorithms
   - 4.6 Binary search on sorted ranges
   - 4.7 Set operations on sorted ranges
   - 4.8 Min/max, heap, permutation algorithms
   - 4.9 The `<numeric>` header (accumulate, reduce, scan, iota, gcd)
   - 4.10 Predicates, comparators & the `_if`/`_n`/`_copy` naming scheme
   - 4.11 Execution policies (parallel algorithms, C++17)
   - 4.12 The erase–remove idiom (why algorithms can't resize)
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

- Explain the **algorithms library** design: free function templates over **iterator ranges**, decoupled from containers.
- Fluently use the core algorithms: `find`, `count`, `for_each`, `copy`, `transform`, `sort`, `stable_sort`, `partition`, `unique`, `remove`, `reverse`, `rotate`, `accumulate`, `reduce`, `inner_product`, `partial_sum`, `iota`, and more.
- Correctly use **binary search** on sorted ranges: `binary_search`, `lower_bound`, `upper_bound`, `equal_range`.
- Use **set operations** on sorted ranges: `set_union`, `set_intersection`, `set_difference`.
- Pass **predicates and comparators** (lambdas, function objects) and understand the `_if`/`_copy`/`_n` naming conventions.
- Apply the **erase–remove idiom** and explain why algorithms can't change a container's size.
- Use `<numeric>` reductions and the C++17 `reduce`/`transform_reduce`/scans.
- Use **execution policies** (`std::execution::par`) for parallel algorithms and know their caveats.
- State the **complexity** of every major algorithm and choose the right one.

---

## 2. Prerequisites

- **Ch 22 (Iterators):** algorithms are written against iterator ranges `[first, last)` and demand a minimum **iterator category** (e.g., `sort` needs random-access). This is the single most important prerequisite.
- **Ch 23–25 (Containers):** you call algorithms on container iterators; you must know invalidation and which containers give which iterator category.
- **Lambdas (Ch 27):** predicates/comparators are usually lambdas. We introduce the minimal lambda syntax inline; full treatment in Ch 27.
- **Big-O:** to reason about `sort` (O(n log n)), `find` (O(n)), `binary_search` (O(log n)).

---

## 3. Intuition & Real-World Analogy

### The problem this solves

You constantly need to *do things to sequences*: search, count, sort, deduplicate, sum, transform. Writing these by hand every time is error-prone (off-by-one, edge cases) and non-reusable (a loop hard-wired to `vector` won't work on `list`). The **algorithms library** gives you ~100 battle-tested, optimally-implemented operations that work on **any** container via iterators — you express *what* you want, not *how* to loop.

### Analogy: a workshop of specialized tools

Imagine a fully-stocked workshop. You don't carve every part with a pocket knife; you grab the **right tool**: a saw to cut (`partition`), a sieve to filter (`remove_if`/`copy_if`), a scale to sum (`accumulate`), a sorter to order (`sort`), a lookup index to find (`lower_bound`). Each tool is sharp, tested, and works on any material that fits its jig (the **iterator category**). Your skill is **knowing which tool** and reaching for it — not reinventing the saw.

### The "algorithms over raw loops" principle

Sean Parent's famous talk "No Raw Loops" captures it: almost every hand-written loop is a *worse* version of an existing algorithm. Using named algorithms makes code **shorter, correct, self-documenting, and often faster** (the standard library uses tuned implementations, sometimes vectorized). When an interviewer sees `std::partition` instead of a hand-rolled two-pointer loop, they see someone who knows the toolbox.

---

## 4. Complete Explanation (Theory)

### 4.1 What the algorithms library is

`<algorithm>` and `<numeric>` contain **free function templates** operating on **iterator ranges**. They contain no data; they *act on* data owned by containers (or arrays, or streams). Because they speak "iterator," one implementation of `sort` serves `vector`, `deque`, `array`, and raw arrays alike (Ch 22's N+M principle).

There are ~100+ algorithms grouped as: non-modifying (search/count), modifying (copy/transform/remove), partitioning, sorting, binary search, merge/set operations, heap, min/max, permutation, and numeric.

### 4.2 The iterator-range calling convention

Almost every algorithm takes a **half-open range** `[first, last)`:

```cpp
std::sort(v.begin(), v.end());                 // whole container
std::sort(v.begin(), v.begin() + 5);           // first 5 elements
std::find(v.begin(), v.end(), 42);             // returns iterator or end()
```

Common shapes:
- **Single range:** `algo(first, last, ...)`.
- **Range + output:** `algo(first, last, out_first, ...)` — you must ensure the output has room (or use an inserter like `back_inserter`).
- **Two input ranges:** `algo(first1, last1, first2, ...)` — the second is often given by just its start (you must ensure it's long enough).
- **Return values:** searches return an iterator (`last`/`end()` = not found); transforms/copies return the one-past-last output iterator; counts return a number.

The **minimum iterator category** each algorithm requires is part of its contract (Ch 22). Passing weaker iterators fails to compile (e.g., `sort` on `list`).

### 4.3 Non-modifying sequence algorithms

These read but don't alter elements:

| Algorithm | Purpose | Complexity |
|-----------|---------|:----------:|
| `find`, `find_if`, `find_if_not` | first element (equal / matching predicate) | O(n) |
| `count`, `count_if` | how many equal / match | O(n) |
| `all_of`, `any_of`, `none_of` | quantifiers over a predicate | O(n) |
| `for_each` | apply a function to each | O(n) |
| `equal` | are two ranges elementwise equal? | O(n) |
| `mismatch` | first position two ranges differ | O(n) |
| `search` | find a subrange (substring-like) | O(n·m) |
| `adjacent_find` | first equal adjacent pair | O(n) |
| `find_first_of` | first element present in another set | O(n·m) |

### 4.4 Modifying sequence algorithms

These write to elements or to an output range:

| Algorithm | Purpose | Complexity |
|-----------|---------|:----------:|
| `copy`, `copy_if`, `copy_n`, `copy_backward` | copy a range | O(n) |
| `move` | move elements | O(n) |
| `transform` | apply a function, write results (1 or 2 inputs) | O(n) |
| `fill`, `fill_n`, `generate`, `generate_n` | write values / results of a generator | O(n) |
| `replace`, `replace_if`, `replace_copy` | replace matching values | O(n) |
| `remove`, `remove_if` | **compact out** matching (doesn't resize!) | O(n) |
| `unique` | collapse *consecutive* duplicates (doesn't resize) | O(n) |
| `reverse`, `reverse_copy` | reverse order | O(n) |
| `rotate` | cyclically rotate so `middle` becomes first | O(n) |
| `shuffle` | random permutation (needs a URBG) | O(n) |
| `swap_ranges` | swap two ranges elementwise | O(n) |
| `iter_swap` | swap two elements by iterator | O(1) |

Crucial: **`remove`/`unique` do NOT erase elements** — they can't; algorithms only have iterators, not the container. They move "kept" elements to the front and return the new logical end; you then call the container's `erase` (see 4.12).

### 4.5 Partitioning, sorting & sorted-range algorithms

| Algorithm | Purpose | Complexity |
|-----------|---------|:----------:|
| `partition` | reorder so predicate-true come first (unstable) | O(n) |
| `stable_partition` | same, preserving relative order | O(n log n) or O(n) w/ buffer |
| `is_partitioned` | test the partition property | O(n) |
| `sort` | sort ascending (introsort: quicksort+heapsort+insertion) | **O(n log n)** avg & worst |
| `stable_sort` | sort, keeping equal elements' relative order | O(n log n) (O(n log²n) w/o buffer) |
| `partial_sort` | put the smallest k in order, rest unspecified | O(n log k) |
| `nth_element` | place the nth element as if sorted; partition around it | **O(n)** average |
| `is_sorted`, `is_sorted_until` | test sortedness | O(n) |
| `merge`, `inplace_merge` | merge two sorted ranges | O(n) |

`sort` uses **introsort** (quicksort with a heapsort fallback to guarantee worst-case O(n log n), plus insertion sort for small ranges). `sort` is **not stable** (equal elements may be reordered); use `stable_sort` when order among equals matters.

### 4.6 Binary search on sorted ranges

These require the range to be **already sorted** (by the same comparator). All O(log n) *comparisons* — but only O(log n) *total* on random-access iterators; on non-random-access (e.g., `set` via `std::` free functions) they still do O(log n) comparisons but O(n) iterator steps.

| Algorithm | Returns |
|-----------|---------|
| `binary_search(f,l,v)` | `bool`: does `v` exist? |
| `lower_bound(f,l,v)` | first position where `v` could be inserted keeping sorted = first element **≥ v** |
| `upper_bound(f,l,v)` | last such position = first element **> v** |
| `equal_range(f,l,v)` | `{lower_bound, upper_bound}` = the subrange equal to `v` |

`lower_bound`/`upper_bound` are the workhorses — they give you insertion points and range boundaries, not just yes/no.

### 4.7 Set operations on sorted ranges

Operate on two **sorted** ranges, writing to an output:

| Algorithm | Result |
|-----------|--------|
| `set_union` | elements in either (deduplicated across the two) |
| `set_intersection` | elements in both |
| `set_difference` | in first but not second |
| `set_symmetric_difference` | in exactly one |
| `includes` | is one range a subset of another? |
| `merge` | all elements of both, sorted (keeps duplicates) |

All are **O(n+m)** given sorted inputs — far cheaper than sorting again.

### 4.8 Min/max, heap, permutation algorithms

| Algorithm | Purpose | Complexity |
|-----------|---------|:----------:|
| `min`, `max`, `minmax` | of two values or an initializer list | O(1)/O(n) |
| `min_element`, `max_element`, `minmax_element` | extremes of a range | O(n) |
| `clamp` | bound a value to `[lo,hi]` (C++17) | O(1) |
| `make_heap`, `push_heap`, `pop_heap`, `sort_heap` | manual heap ops on a range | O(n)/O(log n)/O(n log n) |
| `is_heap`, `is_heap_until` | test heap property | O(n) |
| `next_permutation`, `prev_permutation` | lexicographic permutations | O(n) per step |
| `lexicographical_compare` | dictionary-order comparison | O(n) |

### 4.9 The `<numeric>` header

Reductions and numeric sequence ops:

| Algorithm | Purpose | Notes |
|-----------|---------|-------|
| `accumulate(f,l,init[,op])` | left fold (sum by default) | **sequential**, ordered |
| `reduce(f,l[,init[,op]])` | fold, **may reorder/parallelize** (C++17) | op must be associative/commutative |
| `transform_reduce` | map then reduce (dot product etc.) (C++17) | parallel-friendly |
| `inner_product(f,l,f2,init)` | dot product / generalized | sequential |
| `partial_sum` | running totals (prefix sum) | O(n) |
| `inclusive_scan`/`exclusive_scan` | prefix sums, parallel-friendly (C++17) | |
| `adjacent_difference` | differences of consecutive elements | O(n) |
| `iota(f,l,start)` | fill with `start, start+1, ...` | O(n) |
| `gcd`, `lcm` | (C++17, `<numeric>`) | O(log) |

**`accumulate` vs `reduce`:** `accumulate` is strictly left-to-right (deterministic, works with non-associative ops and even string concatenation). `reduce` may reorder and parallelize, so its operation must be **associative and commutative** (or results are unspecified). Also beware `accumulate`'s init type: `accumulate(v.begin(), v.end(), 0)` on `double`s sums as `int` — pass `0.0`.

### 4.10 Predicates, comparators & the `_if`/`_n`/`_copy` naming scheme

- A **predicate** is a callable returning `bool` (e.g., `[](int x){ return x % 2 == 0; }`). Used by `_if` variants and quantifiers.
- A **comparator** is a callable returning `bool` modeling `<` (strict weak ordering), passed to `sort`, `lower_bound`, `min_element`, etc. Default is `std::less<>`.
- **Naming conventions** compose predictably:
  - `find` (by value) → `find_if` (by predicate).
  - `copy` → `copy_if` (filter), `copy_n` (count), `copy_backward` (direction).
  - `replace` → `replace_if`, `replace_copy`, `replace_copy_if`.
  - `_if` = takes a predicate; `_n` = takes a count instead of an end iterator; `_copy` = writes to an output range instead of in place.

### 4.11 Execution policies (parallel algorithms, C++17)

Many algorithms accept a first **execution policy** argument:

| Policy | Meaning |
|--------|---------|
| `std::execution::seq` | sequential (default behavior) |
| `std::execution::par` | parallel (multiple threads) |
| `std::execution::par_unseq` | parallel + vectorized (SIMD); most restrictive |
| `std::execution::unseq` | vectorized only (C++20) |

```cpp
#include <execution>
std::sort(std::execution::par, v.begin(), v.end());   // parallel sort
```

Caveats: element operations must be **safe to run concurrently / out of order** (no data races, no order dependence, no exceptions-that-must-propagate-in-order). Parallelism helps only for large n and cheap synchronization; it can be *slower* for small ranges. Toolchain support varies (needs TBB on some libstdc++ setups). `reduce`/`transform_reduce` are the parallel-friendly reductions (vs `accumulate`).

### 4.12 The erase–remove idiom (why algorithms can't resize)

Algorithms operate on **iterators**, which cannot change a container's size (they don't know the container). So `remove`/`remove_if`/`unique` **rearrange** elements and return an iterator to the new logical end; the junk beyond it still exists until *you* erase it:

```cpp
// remove all 2s from a vector
v.erase(std::remove(v.begin(), v.end(), 2), v.end());        // classic (O(n))
v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());  // by predicate

// C++20 free functions do both in one call:
std::erase(v, 2);
std::erase_if(v, pred);
```

`unique` similarly needs a following `erase` and requires the range **sorted** first if you want *global* uniqueness (it only collapses *consecutive* equals).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Algorithm = function over an iterator range

```text
   container ──begin()/end()──►  [first ............... last)
                                      │
                            std::algorithm(first, last, args)
                                      │
                       reads/writes via *it, ++it (category-limited)
                                      ▼
                        returns iterator / count / bool
```

### 5.2 `remove` doesn't resize — it compacts (then you erase)

```text
   remove(v.begin(), v.end(), 2) on [1,2,3,2,4]:
     step: keep non-2, overwrite forward
     [1,3,4,?,?]  returns new_end here ──┐   (last two are leftover junk)
                              ^new_end ───┘
   v.erase(new_end, v.end()) → [1,3,4]
```

### 5.3 `partition` vs `sort` vs `nth_element`

```text
   input: [5,2,8,1,9,3]

   partition(isEven):  [2,8 | 5,1,9,3]   (evens first; order within unspecified) O(n)
   nth_element(3rd):   [.. , x , ..]  x = element that WOULD be at index 3 if sorted;
                        left all <= x, right all >= x, but each side UNSORTED. O(n) avg
   sort:               [1,2,3,5,8,9]      fully ordered  O(n log n)
```

### 5.4 `lower_bound` vs `upper_bound`

```text
   sorted: [10, 20, 20, 20, 30]   search value = 20
                ^lower_bound        ^upper_bound
            first >=20            first >20
   equal_range(20) = [lower_bound, upper_bound) = the three 20s
   count of 20 = upper_bound - lower_bound = 3
```

### 5.5 `accumulate` (left fold) vs `reduce` (may reorder)

```text
   accumulate: ((((init + a) + b) + c) + d)   strictly left-to-right, ordered
   reduce:     (init + a) + (b + c) + d  ... any grouping/order (parallel!)
               ⇒ op MUST be associative & commutative for a defined result
```

---

## 6. Syntax Reference

```cpp
#include <algorithm>
#include <numeric>
#include <vector>
#include <iterator>   // back_inserter, ostream_iterator
#include <execution>  // execution policies (C++17)

std::vector<int> v{5,3,1,4,2}, w;

// --- non-modifying ---
auto it = std::find(v.begin(), v.end(), 4);        // iterator or end()
auto n  = std::count_if(v.begin(), v.end(), [](int x){return x>2;});
bool all= std::all_of(v.begin(), v.end(), [](int x){return x>0;});
std::for_each(v.begin(), v.end(), [](int x){ /* use x */ (void)x; });

// --- modifying ---
std::transform(v.begin(), v.end(), std::back_inserter(w),
               [](int x){ return x*x; });           // squares into w
std::copy_if(v.begin(), v.end(), std::back_inserter(w),
             [](int x){ return x%2==0; });          // filter evens
std::replace(v.begin(), v.end(), 1, 100);           // replace 1 -> 100
std::fill(w.begin(), w.end(), 0);
std::reverse(v.begin(), v.end());
std::rotate(v.begin(), v.begin()+2, v.end());       // rotate left by 2

// --- remove / erase idiom ---
v.erase(std::remove(v.begin(), v.end(), 100), v.end());
std::erase_if(v, [](int x){ return x<0; });         // C++20

// --- sort family ---
std::sort(v.begin(), v.end());                       // ascending
std::sort(v.begin(), v.end(), std::greater<int>{});  // descending
std::stable_sort(v.begin(), v.end());                // keep equal order
std::partial_sort(v.begin(), v.begin()+3, v.end());  // smallest 3 sorted
std::nth_element(v.begin(), v.begin()+2, v.end());    // 3rd smallest in place

// --- binary search (sorted range) ---
bool has = std::binary_search(v.begin(), v.end(), 4);
auto lo  = std::lower_bound(v.begin(), v.end(), 4);   // first >= 4
auto hi  = std::upper_bound(v.begin(), v.end(), 4);   // first > 4
auto [a,b] = std::equal_range(v.begin(), v.end(), 4);

// --- min/max ---
auto mn = *std::min_element(v.begin(), v.end());
auto [lo2,hi2] = std::minmax_element(v.begin(), v.end());
int c = std::clamp(15, 0, 10);                        // 10 (C++17)

// --- numeric ---
int sum = std::accumulate(v.begin(), v.end(), 0);
double avg = std::accumulate(v.begin(), v.end(), 0.0) / v.size();
int prod = std::accumulate(v.begin(), v.end(), 1, std::multiplies<int>{});
int dot = std::inner_product(v.begin(), v.end(), w.begin(), 0);
std::vector<int> pre(v.size());
std::partial_sum(v.begin(), v.end(), pre.begin());    // prefix sums
std::vector<int> ids(5);
std::iota(ids.begin(), ids.end(), 1);                 // 1,2,3,4,5
int r = std::reduce(v.begin(), v.end());              // C++17 (parallel-friendly)

// --- parallel (C++17) ---
std::sort(std::execution::par, v.begin(), v.end());
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`
> (Parallel policies may need `-ltbb` on some libstdc++ installs.)

### Example 1 — Search, count, and quantifiers

```cpp
// ex1_search.cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v{4, 8, 15, 16, 23, 42};

    auto it = std::find(v.begin(), v.end(), 16);
    std::cout << "found 16 at index "
              << std::distance(v.begin(), it) << '\n';

    auto evens = std::count_if(v.begin(), v.end(),
                               [](int x){ return x % 2 == 0; });
    std::cout << "evens = " << evens << '\n';

    std::cout << "all positive? "
              << std::all_of(v.begin(), v.end(), [](int x){ return x > 0; }) << '\n';
    std::cout << "any > 40?    "
              << std::any_of(v.begin(), v.end(), [](int x){ return x > 40; }) << '\n';
}
```

```text
found 16 at index 3
evens = 4
all positive? 1
any > 40?    1
```

### Example 2 — `transform` and `copy_if` with `back_inserter`

```cpp
// ex2_transform.cpp
#include <algorithm>
#include <vector>
#include <iterator>
#include <iostream>

int main() {
    std::vector<int> v{1,2,3,4,5};
    std::vector<int> squares, evens;

    std::transform(v.begin(), v.end(), std::back_inserter(squares),
                   [](int x){ return x * x; });
    std::copy_if(v.begin(), v.end(), std::back_inserter(evens),
                 [](int x){ return x % 2 == 0; });

    std::cout << "squares:"; for (int x : squares) std::cout << ' ' << x;
    std::cout << "\nevens:  "; for (int x : evens)  std::cout << ' ' << x;
    std::cout << '\n';
}
```

```text
squares: 1 4 9 16 25
evens:   2 4
```

`back_inserter` turns "write to output iterator" into `push_back`, so you don't need to pre-size the destination.

### Example 3 — `sort` (custom comparator) and `stable_sort`

```cpp
// ex3_sort.cpp
#include <algorithm>
#include <vector>
#include <string>
#include <iostream>

struct Person { std::string name; int age; };

int main() {
    std::vector<Person> people{
        {"Alice",30},{"Bob",25},{"Carol",30},{"Dave",25}};

    // Sort by age ascending; stable_sort keeps name order among equal ages.
    std::stable_sort(people.begin(), people.end(),
                     [](const Person& a, const Person& b){ return a.age < b.age; });

    for (auto& p : people)
        std::cout << p.age << ' ' << p.name << '\n';
}
```

```text
25 Bob
25 Dave
30 Alice
30 Carol
```

Because `stable_sort` preserves input order among equal ages, Bob stays before Dave and Alice before Carol.

### Example 4 — Erase–remove idiom vs C++20 `std::erase_if`

```cpp
// ex4_eraseremove.cpp
#include <algorithm>
#include <vector>
#include <iostream>

void print(const std::vector<int>& v){ for(int x:v) std::cout<<x<<' '; std::cout<<'\n'; }

int main() {
    std::vector<int> a{1,2,3,4,5,6};
    a.erase(std::remove_if(a.begin(), a.end(),
            [](int x){ return x % 2 == 0; }), a.end());   // drop evens
    std::cout << "erase-remove: "; print(a);

    std::vector<int> b{1,2,3,4,5,6};
    std::erase_if(b, [](int x){ return x % 2 == 0; });    // C++20
    std::cout << "erase_if:     "; print(b);
}
```

```text
erase-remove: 1 3 5
erase_if:     1 3 5
```

### Example 5 — Binary search: `lower_bound`/`upper_bound`/`equal_range`

```cpp
// ex5_binsearch.cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v{1,3,3,3,5,7,9};   // sorted, with duplicates

    std::cout << "contains 5? " << std::binary_search(v.begin(), v.end(), 5) << '\n';

    auto lo = std::lower_bound(v.begin(), v.end(), 3);  // first >= 3
    auto hi = std::upper_bound(v.begin(), v.end(), 3);  // first > 3
    std::cout << "count of 3 = " << (hi - lo) << '\n';
    std::cout << "insert pos for 4 = "
              << std::distance(v.begin(), std::lower_bound(v.begin(), v.end(), 4)) << '\n';

    auto [a,b] = std::equal_range(v.begin(), v.end(), 3);
    std::cout << "equal_range(3) size = " << (b - a) << '\n';
}
```

```text
contains 5? 1
count of 3 = 3
insert pos for 4 = 4
equal_range(3) size = 3
```

Counting occurrences in a sorted range via `upper_bound - lower_bound` is O(log n) — much faster than `count` (O(n)).

### Example 6 — `<numeric>`: accumulate, reduce, inner_product, partial_sum, iota

```cpp
// ex6_numeric.cpp
#include <numeric>
#include <vector>
#include <functional>
#include <iostream>

int main() {
    std::vector<int> v{1,2,3,4,5};

    int sum  = std::accumulate(v.begin(), v.end(), 0);
    int prod = std::accumulate(v.begin(), v.end(), 1, std::multiplies<int>{});
    double mean = std::accumulate(v.begin(), v.end(), 0.0) / v.size(); // 0.0 -> double!

    std::vector<int> w{10,20,30,40,50};
    int dot = std::inner_product(v.begin(), v.end(), w.begin(), 0);

    std::vector<int> prefix(v.size());
    std::partial_sum(v.begin(), v.end(), prefix.begin());

    std::vector<int> ids(5);
    std::iota(ids.begin(), ids.end(), 1);

    std::cout << "sum="<<sum<<" prod="<<prod<<" mean="<<mean
              <<" dot="<<dot<<'\n';
    std::cout << "prefix:"; for(int x:prefix) std::cout<<' '<<x;
    std::cout << "\nids:   "; for(int x:ids)   std::cout<<' '<<x;
    std::cout << '\n';
}
```

```text
sum=15 prod=120 mean=3 dot=550
prefix: 1 3 6 10 15
dot=550
ids:    1 2 3 4 5
```

Note `mean=3`: even though we used `0.0`, integer division isn't the issue here — `15/5.0 = 3.0` prints as `3`. The `0.0` init matters when the sum itself would overflow/round as `int`.

### Example 7 — `partition` and `nth_element` (partial ordering)

```cpp
// ex7_partition.cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v{5,2,8,1,9,3,7};

    auto mid = std::partition(v.begin(), v.end(),
                              [](int x){ return x % 2 == 0; });  // evens first
    std::cout << "evens count = " << std::distance(v.begin(), mid) << '\n';

    std::vector<int> u{5,2,8,1,9,3,7};
    std::nth_element(u.begin(), u.begin()+3, u.end());  // 4th smallest in place
    std::cout << "median-ish (index 3) = " << u[3] << '\n';  // the value that belongs at idx 3 when sorted
}
```

```text
evens count = 3
median-ish (index 3) = 5
```

`nth_element` places the correct value at index 3 in **O(n) average** without fully sorting — ideal for medians/percentiles.

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 4's** `a.erase(std::remove_if(a.begin(), a.end(), isEven), a.end());` on `a = [1,2,3,4,5,6]`.

**Phase 1 — `std::remove_if` (the algorithm, O(n)):**

`remove_if` walks the range keeping a "write" position for elements that *survive* (predicate false = odd). It reads each element; if it's odd, it moves it to the write position and advances write.

```text
   read →                          write position tracked

   [1,2,3,4,5,6]   read 1 (odd)  → keep at pos0; write=1
   [1,2,3,4,5,6]   read 2 (even) → skip
   [1,2,3,4,5,6]   read 3 (odd)  → write pos1 = 3; write=2  → [1,3,3,4,5,6]
   read 4 (even)   → skip
   read 5 (odd)    → write pos2 = 5; write=3  → [1,3,5,4,5,6]
   read 6 (even)   → skip
   end. returns iterator at index 3 (the new logical end).
```

State: `a = [1,3,5, 4,5,6]` where positions 0–2 are the kept elements and 3–5 are **leftover junk** (old values, unspecified). `remove_if` **returned an iterator pointing at index 3**. Crucially, `a.size()` is still **6** — the algorithm couldn't shrink it.

**Phase 2 — `a.erase(new_end, a.end())` (the container, O(n)):**

`erase` physically destroys elements from index 3 to the end and reduces `size()`:

```text
   a.erase(a.begin()+3, a.end())  → a = [1,3,5]   size now 3
```

**Result:** `a = [1,3,5]`.

**Why two steps?** `remove_if` only has iterators — it can rearrange but not deallocate or change `size()`. Only the container knows how to erase. This is the whole reason the "erase–remove idiom" exists, and why C++20's `std::erase_if(a, isEven)` (which *does* know the container) collapses it into one call.

**Complexity:** `remove_if` is O(n) (one pass), `erase` is O(n) (destroy tail + adjust size) → O(n) total, single logical pass over the data.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|-----------------------|
| Predicates/comparators | hand-written functor structs or `std::bind1st` | **lambdas** (C++11) — inline, readable |
| Removing elements | erase–remove idiom (2 calls) | `std::erase`/`std::erase_if` (C++20) |
| Reductions | `accumulate` only (sequential) | `reduce`, `transform_reduce`, scans (C++17, parallel-friendly) |
| Parallelism | none (manual threads) | **execution policies** `par`/`par_unseq` (C++17) |
| Clamping | `std::max(lo, std::min(x, hi))` | `std::clamp(x, lo, hi)` (C++17) |
| Calling on whole container | `algo(c.begin(), c.end())` | **ranges**: `std::ranges::sort(c)` (C++20, Ch 28) |
| `for_each` return | discards | still; prefer range-for or ranges |
| gcd/lcm | hand-written | `std::gcd`/`std::lcm` (C++17) |

```cpp
// Legacy predicate:
struct IsOdd { bool operator()(int x) const { return x % 2; } };
std::count_if(v.begin(), v.end(), IsOdd());

// Modern:
std::count_if(v.begin(), v.end(), [](int x){ return x % 2; });
// C++20 ranges:
std::ranges::count_if(v, [](int x){ return x % 2; });
```

C++20 **ranges** (Ch 28) let you pass the container directly (`std::ranges::sort(v)`), eliminating begin/end boilerplate and mismatched-iterator bugs — but the classic iterator-pair algorithms remain the foundation.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Generic algorithms | `<algorithm>`/`<numeric>` over iterators | `qsort`/`bsearch` (void*) | `Collections`/Streams | iterator adapters + `Itertools` | `sorted`, `map`, `filter`, `functools` |
| Sort | `std::sort` (introsort, O(n log n)) | `qsort` | `Collections.sort` (Timsort) | `slice::sort` (Timsort-like) / `sort_unstable` | `sorted`/`list.sort` (Timsort) |
| Stable sort | `stable_sort` | no | stable by default | `sort` (stable) vs `sort_unstable` | stable by default |
| Filter/map | `copy_if`/`transform` | manual | `stream().filter().map()` | `.filter().map()` | `filter`/`map`/comprehensions |
| Reduce | `accumulate`/`reduce` | manual | `stream().reduce()` | `.fold()`/`.sum()` | `functools.reduce`/`sum` |
| Binary search | `lower_bound`/`upper_bound` | `bsearch` | `Collections.binarySearch` | `slice::binary_search` | `bisect` module |
| Parallel | execution policies (C++17) | manual/OpenMP | parallel streams | `rayon` (3rd-party) | `multiprocessing` |
| Lazy pipelines | ranges/views (C++20) | no | Streams (lazy) | iterators (lazy) | generators (lazy) |

**Big picture:** C++'s algorithms are the ancestor of Java Streams, Rust iterator adapters, and Python's functional tools — but uniquely **eager by default** (until C++20 ranges/views add laziness) and **iterator-based** rather than method-chaining. `std::sort`'s introsort guarantees O(n log n) worst case, whereas Java/Python/Rust-stable use Timsort (great on partially-sorted data).

---

## 11. Compiler Behavior & Memory Implications

- **Everything is templates → per-type instantiation.** `std::sort<vector<int>::iterator>` and `std::sort<int*>` are distinct generated functions. This gives full **inlining** (the comparator lambda is inlined into the sort's inner loop) — hand-written-loop speed with no indirection.
- **No allocations in most algorithms.** `sort`, `find`, `transform` (in place), `remove` allocate nothing. Exceptions: `stable_sort`/`stable_partition`/`inplace_merge` may allocate a **temporary buffer** for O(n log n) performance (falling back to slower in-place if allocation fails).
- **Output iterators & sizing.** Writing algorithms (`copy`, `transform`) assume the destination has room; use `back_inserter`/`front_inserter`/`inserter` to grow the target, or pre-`resize`. Writing past the end is UB.
- **`std::sort` internals (introsort):** quicksort for the average case, switches to **heapsort** when recursion depth exceeds ~2·log₂n (guaranteeing O(n log n) worst case), and **insertion sort** for small subranges (cache-friendly). This is why `std::sort` has no O(n²) worst case (unlike naive quicksort).
- **Comparator must be a strict weak ordering.** A broken comparator (e.g., using `<=`) is **UB** and can crash or corrupt (out-of-bounds in the sort) — not merely give wrong order.
- **`accumulate` init type controls the accumulator type** — `accumulate(f,l,0)` accumulates in `int` (overflow/truncation risk); use `0.0`/`0LL` as appropriate. This is a *type* decision made at the call site.
- **Parallel policies** may spawn threads and require thread-safe element ops; they can allocate scheduling structures and depend on a backend (e.g., Intel TBB with libstdc++).

---

## 12. Performance Considerations

- **Prefer algorithms over raw loops** — they're tuned (introsort, insertion-sort thresholds, sometimes SIMD) and inline the comparator. "No raw loops" often means faster *and* clearer.
- **Use the cheapest algorithm that solves the problem:**
  - Need only the k smallest? `partial_sort` (O(n log k)) or `nth_element` (O(n)) beats full `sort` (O(n log n)).
  - Need just the max? `max_element` (O(n)) beats `sort` then `back()`.
  - Counting occurrences in a **sorted** range? `upper_bound - lower_bound` (O(log n)) beats `count` (O(n)).
- **Binary search needs a sorted range** — sorting once (O(n log n)) then many O(log n) lookups beats repeated O(n) `find`s.
- **`reduce`/`transform_reduce`** enable parallel/vectorized reductions; `accumulate` is strictly sequential. Use `reduce` for large associative reductions.
- **Execution policies** help only for **large n** and **cheap, independent** element ops; for small ranges the threading overhead dominates — measure. `par_unseq` adds SIMD but forbids synchronization in the callable.
- **`stable_sort` costs more** (extra buffer, sometimes O(n log²n) without it) — use plain `sort` unless you need stability.
- **Avoid erasing one-by-one**; the erase–remove idiom / `erase_if` does it in a single O(n) pass instead of O(n²).
- **`transform` in place** avoids a second buffer; use `back_inserter` only when you need a new container.

---

## 13. Common Mistakes

- **Expecting `remove`/`unique` to shrink the container** — they don't; follow with `erase` (or use `std::erase`/`erase_if`, C++20).
- **Using `unique` without sorting first** when you want global uniqueness — it only removes *consecutive* duplicates.
- **`std::sort` on a `list`/`set`** — needs random-access iterators; use member `list::sort`; `set` is already sorted.
- **Binary search on an unsorted range** — `lower_bound`/`binary_search` give wrong/UB results; the range must be sorted by the same comparator.
- **A comparator that isn't a strict weak ordering** (e.g., returns `<=`) — UB, can crash `sort`.
- **`accumulate(v.begin(), v.end(), 0)` over `double`s** — accumulates as `int`, truncating. Use `0.0`.
- **Writing past the output range** in `copy`/`transform` when the destination is too small — UB. Use `back_inserter` or pre-`resize`.
- **Forgetting the return value** of `remove`/`unique`/`transform` (the new end / one-past-last output) — you need it.
- **Mismatched second-range length** in two-range algorithms (`equal`, `transform`, `inner_product`) — the second range must be at least as long.
- **Assuming `reduce` == `accumulate`** — `reduce` may reorder; requires associative/commutative ops, and its result can differ for floating-point.
- **Using `par` with element ops that have data races or throw** — UB / `terminate`.
- **Using `nth_element`/`partition` output as if fully sorted** — only the pivot/partition property holds.

---

## 14. Best Practices & Coding Standards

- **"No raw loops": reach for a named algorithm** first (Sean Parent / Core Guidelines). It's clearer and usually faster.
- **Use lambdas for predicates/comparators**; keep them small and pure (no side effects for parallel policies).
- **Match the algorithm to the need:** `nth_element`/`partial_sort` for top-k, `min_element`/`max_element` for extremes, `lower_bound` for sorted lookups.
- **Keep ranges sorted** when you'll do many searches; document the invariant.
- **Use `std::erase`/`std::erase_if` (C++20)** or the erase–remove idiom; never loop-erase.
- **Pick correct `accumulate` init type** (`0.0`, `0LL`) to avoid overflow/truncation; prefer `reduce`/`transform_reduce` for parallel-safe associative reductions.
- **Prefer `stable_sort` only when stability matters**; otherwise `sort`.
- **Use C++20 ranges** (`std::ranges::sort(v)`) to avoid begin/end boilerplate and mismatched-iterator bugs (Ch 28).
- **Ensure comparators model a strict weak ordering** (irreflexive: `comp(a,a)==false`).
- **Only reach for execution policies after measuring**; ensure element ops are thread-safe and order-independent.
- **Use `back_inserter`/`inserter`** for growing outputs instead of pre-guessing sizes.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"How would you remove all X from a vector?"* — Erase–remove idiom / `std::erase`; explain why `remove` alone doesn't resize.
- *"Difference between `sort`, `stable_sort`, `partial_sort`, `nth_element`?"* — Full vs stable vs top-k-sorted vs single-position O(n).
- *"How does `std::sort` guarantee O(n log n)?"* — Introsort (quicksort + heapsort fallback + insertion sort).
- *"Find/count occurrences in a sorted array efficiently."* — `lower_bound`/`upper_bound`, O(log n).
- *"`accumulate` vs `reduce`?"* — Sequential ordered vs reorderable/parallel; associativity requirement; init type.
- *"Implement top-K / median."* — `nth_element` (O(n)) / `partial_sort` / heap.
- *"What's wrong with a `<=` comparator?"* — Not a strict weak ordering → UB in `sort`.
- *"How do you filter+map a collection?"* — `copy_if` + `transform`, or C++20 ranges pipeline.

**Real industry usage:**

- The algorithms library is the **default vocabulary** for data manipulation in professional C++; reviewers expect `std::sort`/`transform`/`accumulate` over hand loops.
- **`nth_element`** powers percentile/median computation in analytics and monitoring (p50/p99) in O(n).
- **`lower_bound`** underlies range indexes, time-series lookups, and interval logic.
- **Set operations** on sorted ranges implement joins, diffs, and merges in data pipelines.
- **Execution policies** are used in data-parallel workloads (numeric processing, ETL) where n is large and ops independent.
- **`transform_reduce`** is the idiomatic dot-product / weighted-sum for numeric/ML-adjacent code.

---

## 16. FAQs

**Q: Why doesn't `std::remove` actually remove elements?**
A: Algorithms only have **iterators**, not the container, so they can't change `size()` or deallocate. `remove` compacts kept elements to the front and returns the new logical end; you call `container.erase(new_end, end())` to finish. C++20's `std::erase`/`erase_if` do both.

**Q: `sort` vs `stable_sort`?**
A: `sort` (introsort, O(n log n)) may reorder equal elements; `stable_sort` preserves their relative order (costs an extra buffer / higher constant). Use `stable_sort` only when equal-element order matters.

**Q: How do I get the k smallest elements?**
A: `partial_sort(first, first+k, last)` sorts the smallest k (O(n log k)); or `nth_element(first, first+k, last)` partitions so the first k are the smallest (unsorted) in O(n) average.

**Q: How do I count how many times a value appears?**
A: Unsorted: `std::count` (O(n)). Sorted: `upper_bound - lower_bound` (O(log n)), or `equal_range`.

**Q: When is `binary_search` valid?**
A: Only on a range **sorted** by the same comparator you pass. On an unsorted range the result is unspecified.

**Q: What's the difference between `accumulate` and `reduce`?**
A: `accumulate` folds strictly left-to-right (deterministic, works with non-associative ops like subtraction or string concat). `reduce` may reorder/parallelize, so its op must be associative and commutative; use it for large parallel-friendly sums.

**Q: Why did my `accumulate` truncate to an integer?**
A: The **init value's type** is the accumulator type. `accumulate(v.begin(), v.end(), 0)` sums in `int`; pass `0.0` (double) or `0LL` (long long) to avoid truncation/overflow.

**Q: Can I use these algorithms on `std::map`/`set`?**
A: Read-only ones (`find_if`, `count_if`, `for_each`, `accumulate`) work via their bidirectional iterators. But not `sort` (already sorted; and non-random-access). Modifying element order is disallowed (keys are const).

**Q: Do parallel algorithms always speed things up?**
A: No. They help only for large n with cheap, independent element ops; thread overhead can make small ranges slower. Element operations must be thread-safe and order-independent. Measure.

**Q: What's `iota`?**
A: `std::iota(first, last, start)` fills the range with `start, start+1, start+2, ...` — handy for generating index sequences.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt first.

### 17.1 Multiple Choice (20)

1. `std::sort` average and worst-case complexity:
   A) O(n)/O(n²) B) O(n log n)/O(n²) C) O(n log n)/O(n log n) D) O(n²)/O(n²)
2. `std::remove` returns:
   A) void B) count removed C) iterator to new logical end D) bool
3. To physically delete removed elements you call:
   A) nothing B) container.erase C) clear D) shrink_to_fit
4. `std::lower_bound` returns the first element:
   A) > value B) >= value C) == value D) < value
5. `std::binary_search` requires the range to be:
   A) reversed B) unique C) sorted D) contiguous
6. `std::stable_sort` differs from `sort` by:
   A) being faster B) preserving equal-element order C) needing random access D) sorting descending
7. `std::accumulate(v.begin(),v.end(),0)` over doubles:
   A) sums as double B) sums as int (truncates) C) errors D) sums as float
8. Which finds the median value in O(n) average?
   A) sort B) partial_sort C) nth_element D) stable_sort
9. `std::transform` writes results to:
   A) nowhere B) an output iterator C) always in place D) a new vector automatically
10. `std::unique` removes:
    A) all duplicates B) consecutive duplicates C) the max D) nothing
11. `std::iota(b,e,5)` fills with:
    A) 5,5,5,... B) 5,6,7,... C) 0,1,2,... D) 5,10,15,...
12. To make a min via algorithm on a range:
    A) std::min B) std::min_element C) std::sort D) std::minmax
13. `reduce` differs from `accumulate` by:
    A) being sequential B) may reorder/parallelize C) requiring sorted input D) returning void
14. `std::partial_sort(b, b+k, e)`:
    A) sorts everything B) sorts smallest k in order C) sorts largest k D) partitions
15. `std::execution::par` requires element ops to be:
    A) sorted B) thread-safe/order-independent C) noexcept D) const
16. `std::clamp(15, 0, 10)` returns:
    A) 15 B) 0 C) 10 D) error
17. `std::inner_product` computes by default:
    A) sum B) product C) dot product D) max
18. `std::partition` complexity:
    A) O(1) B) O(n) C) O(n log n) D) O(log n)
19. Counting occurrences of x in a sorted range is best via:
    A) count B) find in loop C) upper_bound - lower_bound D) sort
20. A comparator for `sort` must model:
    A) equality B) a strict weak ordering C) a total order with `<=` D) hashing

### 17.2 Output Prediction (10)

1.
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{3,1,2}; std::sort(v.begin(),v.end());
  for(int x:v) std::cout<<x; }
```
2.
```cpp
#include <numeric>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,4};
  std::cout<<std::accumulate(v.begin(),v.end(),0); }
```
3.
```cpp
#include <numeric>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,4};
  std::cout<<std::accumulate(v.begin(),v.end(),1,std::multiplies<int>{}); }
```
4.
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,2,1};
  auto e=std::remove(v.begin(),v.end(),2);
  std::cout<<std::distance(v.begin(),e)<<' '<<v.size(); }
```
5.
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,1,2,2,3};
  auto e=std::unique(v.begin(),v.end());
  v.erase(e,v.end()); for(int x:v)std::cout<<x; }
```
6.
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,3,5,7};
  std::cout<<std::binary_search(v.begin(),v.end(),4); }
```
7.
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,2,2,3};
  std::cout<<(std::upper_bound(v.begin(),v.end(),2)
            -std::lower_bound(v.begin(),v.end(),2)); }
```
8.
```cpp
#include <numeric>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v(5); std::iota(v.begin(),v.end(),10);
  for(int x:v) std::cout<<x<<' '; }
```
9.
```cpp
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{5,2,8,1};
  std::cout<<*std::max_element(v.begin(),v.end())
           <<*std::min_element(v.begin(),v.end()); }
```
10.
```cpp
#include <numeric>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,4}, p(4);
  std::partial_sum(v.begin(),v.end(),p.begin());
  for(int x:p) std::cout<<x<<' '; }
```

### 17.3 Debugging (10)

1. `std::remove(v.begin(), v.end(), 2);` — the 2s are still there. Why?
2. `std::sort(l.begin(), l.end());` where `l` is a `list`. Fix?
3. `std::binary_search(v.begin(), v.end(), x);` on an unsorted vector — unreliable. Fix?
4. `std::accumulate(v.begin(), v.end(), 0)` over `double`s gives a truncated sum. Fix?
5. Comparator `[](int a,int b){return a<=b;}` passed to `sort` — crashes. Why?
6. `std::copy(v.begin(), v.end(), out.begin());` where `out` is empty — UB. Fix?
7. `std::unique` on unsorted data leaves duplicates. Why/fix?
8. `std::transform(a.begin(), a.end(), b.begin(), out.begin(), op);` where `b` shorter than `a` — UB. Fix?
9. Using `std::reduce` with subtraction expecting left-fold result — wrong. Why?
10. `nth_element(v.begin(), v.begin()+k, v.end());` then treating whole `v` as sorted — bug. Explain.

### 17.4 Coding (10)

1. Remove all whitespace characters from a `std::string` using erase–remove.
2. Compute the average of a `vector<double>` with `accumulate`.
3. Given a sorted vector, count elements in `[lo, hi]` using `lower_bound`/`upper_bound`.
4. Find the 2 largest elements using `partial_sort` (or `nth_element`).
5. Deduplicate a vector (global) via `sort` + `unique` + `erase`.
6. Compute a dot product of two vectors with `inner_product`.
7. Filter a vector to positives and square them (`copy_if` + `transform`).
8. Rotate an array left by k using `std::rotate`.
9. Compute prefix sums and use them to answer range-sum queries.
10. Check if one sorted vector is a subset of another with `std::includes`.

### 17.5 Advanced Coding (5)

1. Implement k-way merge of sorted vectors using repeated `std::merge` and compare to a heap-based merge.
2. Compute the running median incrementally, then verify against `nth_element` on each prefix.
3. Use `transform_reduce` to compute a weighted average in one pass; compare to `inner_product`.
4. Parallelize a large sum with `std::reduce(std::execution::par, ...)` and benchmark vs `accumulate`; explain when it wins.
5. Implement `stable_partition` semantics by hand and compare output order to `std::partition` on the same data.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Given 1M records, return the 10 with the highest score. Most efficient approach?" *Expected: partial_sort/nth_element (O(n log k)/O(n)) or a size-10 heap — not a full sort.*
2. **(Bloomberg-style)** "Compute p50/p99 latency from a large sample fast." *Expected: nth_element O(n) per percentile; avoid full sort.*
3. **(Amazon-style)** "Deduplicate and merge two large sorted customer lists." *Expected: set_union (O(n+m)) since inputs are sorted; no re-sort.*
4. **(Meta-style)** "A code review shows a hand-written filter+transform loop. Rewrite idiomatically and argue why." *Expected: copy_if+transform or ranges pipeline; clarity + tuned impl.*
5. **(HPC/Numeric-style)** "Speed up a huge elementwise reduction. Options and caveats?" *Expected: reduce/transform_reduce + execution::par; associativity, thread-safety, measure.*

### 17.7 Answer Key

**MCQ:** 1‑C, 2‑C, 3‑B, 4‑B, 5‑C, 6‑B, 7‑B, 8‑C, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑C, 17‑C, 18‑B, 19‑C, 20‑B.

**Output Prediction:**
1. `123` — sorted ascending.
2. `10` — 1+2+3+4.
3. `24` — product 1·2·3·4.
4. `3 5` — new end at index 3 (kept 1,3,1 → three elements), but size still 5. Output `3 5`.
5. `123` — unique collapses consecutive dups; here data already grouped → 1,2,3.
6. `0` — 4 not present → false.
7. `3` — three 2s.
8. `10 11 12 13 14 ` — iota from 10.
9. `81` — max 8, min 1.
10. `1 3 6 10 ` — prefix sums.

*(Note #4: `remove` keeps 1,3,1 at front; distance to new end = 3; size unchanged = 5 → `3 5`.)*

**Debugging:**
1. `remove` only compacts and returns the new end; you must `v.erase(remove(...), v.end())` (or `std::erase(v,2)`).
2. `list` isn't random-access; use `l.sort()`.
3. `binary_search` needs a sorted range; sort first or use linear `find`.
4. Use `0.0` as init so accumulation is `double`.
5. `<=` isn't a strict weak ordering (not irreflexive) → UB, can crash. Use `<`.
6. Destination too small; use `std::back_inserter(out)` or pre-`resize(out, v.size())`.
7. `unique` only removes consecutive dups; `sort` first for global uniqueness.
8. Second/third ranges must be ≥ first's length; ensure `b` and `out` are large enough (or use inserter for out).
9. `reduce` may reorder; subtraction isn't associative/commutative → unspecified. Use `accumulate` for ordered folds.
10. `nth_element` only guarantees the element at index k is correct and partitions around it; the rest is unordered.

**Coding (sketches):**
1. `s.erase(std::remove_if(s.begin(),s.end(),[](unsigned char c){return std::isspace(c);}),s.end());`
2. `double avg = std::accumulate(v.begin(),v.end(),0.0)/v.size();`
3. `auto lo=std::lower_bound(v.begin(),v.end(),L); auto hi=std::upper_bound(v.begin(),v.end(),H); count=hi-lo;`
4. `std::partial_sort(v.begin(),v.begin()+2,v.end(),std::greater<>{});` → v[0],v[1] are the two largest.
5. `std::sort(v.begin(),v.end()); v.erase(std::unique(v.begin(),v.end()),v.end());`
6. `int dot=std::inner_product(a.begin(),a.end(),b.begin(),0);`
7. `std::copy_if(...positive...); std::transform(...square...);` (two steps or one with ranges).
8. `std::rotate(v.begin(), v.begin()+k, v.end());`
9. `partial_sum` into `pre`; range sum [i,j] = `pre[j] - (i? pre[i-1]:0)`.
10. `bool sub = std::includes(big.begin(),big.end(),small.begin(),small.end());` (both sorted).

**Advanced (sketches):**
1. Repeated `merge` is O(k·n) worst; heap-based k-way merge is O(n log k) — heap wins for many lists.
2. Two-heap running median; verify each prefix's median equals `nth_element` on a copy.
3. `transform_reduce(a.begin(),a.end(),w.begin(),0.0)` = Σ aᵢwᵢ in one pass; equals `inner_product`.
4. `reduce(par, ...)` beats `accumulate` for large n & cheap op; loses for small n (thread overhead); floating-point result may differ slightly (reordering).
5. Hand `stable_partition` keeps relative order (needs buffer or O(n log n)); `partition` may scramble equal-side order.

---

## 18. Memory Tricks

- **"No raw loops"** — if you're writing a for-loop over a range, an algorithm probably already does it.
- **"remove doesn't remove; it re-shuffles."** Always pair with `erase` (or use `erase_if`).
- **"lower = ≥, upper = >"** for the bounds. (`lower_bound` is the *lowest* index where it fits = first ≥.)
- **"sort = introsort = quick + heap + insertion"** → guaranteed O(n log n).
- **"nth_element for the nth; partial_sort for the top few; sort for everything."**
- **"accumulate walks left; reduce runs wild (parallel)."**
- **"`_if` = predicate, `_n` = count, `_copy` = to output."**
- **"double init (0.0) or you lose the decimals."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** The algorithms library (`<algorithm>` + `<numeric>`) is ~100 free function templates that operate on **iterator ranges** `[first, last)`, decoupled from containers (Ch 22's N+M principle) and customized by **predicates/comparators** (usually lambdas). They split into non-modifying searches (`find`, `count`, `all_of`), modifiers (`copy`, `transform`, `remove`, `reverse`, `rotate`), sorting/partitioning (`sort` = introsort O(n log n), `stable_sort`, `partial_sort`, `nth_element` O(n), `partition`), binary search on sorted ranges (`lower_bound`/`upper_bound`/`equal_range`, O(log n)), sorted set operations (`set_union`/`intersection`/`difference`, O(n+m)), heap/min-max/permutation ops, and numeric reductions (`accumulate` sequential vs `reduce` parallel-friendly, `inner_product`, `partial_sum`, `iota`). The crucial gotcha: **`remove`/`unique` can't resize** — they compact and return the new end, so you follow with `container.erase` (the **erase–remove idiom**, or C++20 `std::erase`/`erase_if`). Choose the cheapest tool (`nth_element` for medians, `partial_sort` for top-k, `lower_bound` for sorted counts), keep comparators as strict weak orderings, mind `accumulate`'s init type, and use **execution policies** only for large, independent workloads.

**Pointer-based recap:**
- → **Algorithms = free templates over iterator ranges** `[first, last)`; one impl serves all containers.
- → **Categories matter:** `sort`/binary search need random-access; passing a `list` fails to compile.
- → **`remove`/`unique` DON'T resize** — they compact + return new end → follow with `erase` (or C++20 `erase_if`).
- → **Sort family:** `sort` (introsort, O(n log n), unstable) · `stable_sort` (keeps equal order) · `partial_sort` (top-k, O(n log k)) · `nth_element` (single position, **O(n)**) · `partition` (O(n)).
- → **Binary search (sorted!):** `binary_search` (bool) · `lower_bound` (first ≥) · `upper_bound` (first >) · `equal_range` (the equal subrange); count = `upper - lower`, O(log n).
- → **Set ops on sorted ranges:** `set_union`/`intersection`/`difference`/`includes`, O(n+m).
- → **Numeric:** `accumulate` (sequential, ordered, any op) vs `reduce` (reorderable/parallel, needs associative+commutative); `inner_product`, `partial_sum`, `iota`, `gcd`/`lcm`. Watch **init type** (`0.0`).
- → **Naming:** `_if` = predicate, `_n` = count, `_copy` = to output range.
- → **Execution policies (C++17):** `seq`/`par`/`par_unseq`; large n + independent ops only; measure.
- → **Comparators must be strict weak orderings** (`<`, not `<=`) — else UB.
- → **Prefer algorithms over raw loops:** clearer, tuned, inlined, often faster.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────────── ALGORITHMS CHEAT SHEET (<algorithm>/<numeric>) ─────────────────────────┐
│ MODEL: algo(first,last,...) over half-open ranges; customized by predicate/comparator (lambda).    │
│        min iterator category is part of the contract (sort needs random-access).                    │
│                                                                                                     │
│ SEARCH (O(n)):  find/find_if · count/count_if · all_of/any_of/none_of · for_each · equal · search   │
│ MODIFY (O(n)):  copy/copy_if · transform · fill/generate · replace · reverse · rotate · swap_ranges │
│ REMOVE:  remove/remove_if/unique COMPACT ONLY (no resize!) → v.erase(remove(...),v.end())           │
│          C++20: std::erase(v,x) / std::erase_if(v,pred)                                              │
│                                                                                                     │
│ SORT:  sort=introsort O(n log n) UNSTABLE · stable_sort (keeps equal order) ·                        │
│        partial_sort(top k) O(n log k) · nth_element(one position) O(n) avg · partition O(n)          │
│                                                                                                     │
│ BINARY SEARCH (range MUST be sorted, O(log n)):                                                      │
│   binary_search→bool · lower_bound→first >= v · upper_bound→first > v · equal_range→[lb,ub)          │
│   count(v) = upper_bound - lower_bound                                                               │
│                                                                                                     │
│ SET OPS (sorted inputs, O(n+m)): set_union · set_intersection · set_difference · includes · merge    │
│ MIN/MAX: min/max/minmax · min_element/max_element/minmax_element · clamp(x,lo,hi) [C++17]            │
│ HEAP: make_heap/push_heap/pop_heap/sort_heap ; PERMUTE: next_permutation/prev_permutation            │
│                                                                                                     │
│ NUMERIC:  accumulate(f,l,init[,op]) = SEQUENTIAL fold (watch init TYPE: use 0.0!)                    │
│           reduce = REORDERABLE/parallel (op must be assoc+commut) · transform_reduce (map+reduce)    │
│           inner_product (dot) · partial_sum (prefix) · iota(start) · gcd/lcm                         │
│                                                                                                     │
│ PARALLEL (C++17): std::sort(std::execution::par, ...) — large n, independent/thread-safe ops only.   │
│ RULES: comparator = strict weak ordering (<, not <=) else UB · outputs need room (back_inserter)     │
│ PRINCIPLE: prefer named algorithms over raw loops (clearer, tuned, inlined).                         │
└────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *`remove` doesn't erase* — compacts + returns new end; pair with `erase`.
- *`sort`* = introsort, O(n log n), unstable; `stable_sort` keeps equal order.
- *Top-k* = `partial_sort`/`nth_element`; *median* = `nth_element` (O(n)).
- *`lower_bound`* = first ≥; *`upper_bound`* = first >; count = their difference (sorted).
- *`accumulate`* sequential; *`reduce`* parallel (associative+commutative); mind init type.
- *Comparator* must model `<` (strict weak ordering), never `<=`.
- *Prefer algorithms over raw loops.*

---

*End of Chapter 26. Next: [Chapter 27 — Lambdas & the Functional Library](ch27-lambdas-functional.md).*
