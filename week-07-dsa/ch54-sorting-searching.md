# Chapter 54 — Sorting & Searching

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 15–30 min | **Importance:** 10/10
>
> **Section:** S13 Algorithms | **Week:** 7 | **Prerequisites:** [Ch 23 Sequence Containers](../week-04-stl/ch23-sequence-containers.md), [Ch 26 Algorithms](../week-04-stl/ch26-algorithms.md), [Ch 45 Arrays, Strings & Linked Lists](ch45-arrays-strings-linked-lists.md), basic recursion

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What "sorting" actually means (order, keys, stability)
   - 4.2 Comparison sorts vs non-comparison sorts
   - 4.3 The quadratic sorts (bubble, selection, insertion)
   - 4.4 Merge sort
   - 4.5 Quicksort
   - 4.6 Heapsort
   - 4.7 Introsort — what `std::sort` really is
   - 4.8 Counting, radix, bucket sort (linear-time)
   - 4.9 The Ω(n log n) lower bound for comparison sorts
   - 4.10 Stability, in-place, adaptivity — the property matrix
   - 4.11 Linear search
   - 4.12 Binary search (the core)
   - 4.13 Lower bound, upper bound, and equal range
   - 4.14 The STL sorting & searching toolbox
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

- Explain and implement **every core sorting algorithm** (bubble, selection, insertion, merge, quick, heap, counting, radix, bucket) from scratch, with correct time/space complexity.
- State precisely what **stable**, **in-place**, and **adaptive** mean, and classify each algorithm.
- Prove the **Ω(n log n) lower bound** for comparison-based sorting using the decision-tree argument.
- Choose the right sort for a given constraint (nearly sorted? small keys? external? stability required?).
- Implement **binary search** correctly — including the notorious off-by-one and overflow bugs — and its variants **lower_bound**, **upper_bound**, and **binary search on the answer**.
- Use the STL toolbox fluently: `std::sort`, `std::stable_sort`, `std::partial_sort`, `std::nth_element`, `std::lower_bound`, `std::upper_bound`, `std::binary_search`, `std::equal_range`, and C++20 ranges equivalents.
- Recognize, in an interview, *which* sorting/searching pattern a problem is secretly asking for.

---

## 2. Prerequisites

- **Arrays & vectors** — indexing, iteration ([Ch 23](../week-04-stl/ch23-sequence-containers.md)).
- **Big-O notation** — you should be comfortable reading `O(n log n)`. A refresher is in [Ch 29](../week-04-stl/ch29-complexity-reference.md).
- **Basic recursion** — merge sort and quicksort are recursive. A full treatment is in [Ch 55](ch55-recursion-backtracking.md), but we explain what we need inline.
- **`std::vector`, iterators, lambdas** — used throughout ([Ch 27](../week-05-templates-modern/ch27-lambdas.md) for lambdas).

Everything else is defined here the first time it appears.

---

## 3. Intuition & Real-World Analogy

### The problem sorting solves

A huge amount of computing is *"find things fast."* The single most powerful trick for fast lookup is **order**: if data is sorted, you can find any element in `O(log n)` by binary search instead of `O(n)` by scanning. Sorting is the one-time investment (`O(n log n)`) that makes an unbounded number of later queries cheap (`O(log n)` each). Sorting is also a preprocessing step for countless algorithms: deduplication, finding medians, detecting duplicates, interval scheduling, and more.

### Analogy: a deck of playing cards

- **Insertion sort** is exactly how most people sort a hand of cards: pick up cards one at a time and slide each into its correct place among the cards already in your hand.
- **Selection sort** is: scan the whole table, grab the smallest card, put it down first; repeat.
- **Merge sort** is: split the deck in half, have two friends each sort their half, then *merge* the two sorted halves by repeatedly taking the smaller top card.
- **Quicksort** is: pick one card (the "pivot"), throw all smaller cards to its left and all larger to its right, then recursively fix each side.

### Analogy: finding a word in a dictionary

You don't read a dictionary front-to-back (linear search). You open near the middle, see whether your word is before or after, and repeat — halving the search space each time. That is **binary search**, and it *only works because the dictionary is sorted*. This is the fundamental pairing: **sort once, then binary-search many times.**

---

## 4. Complete Explanation (Theory)

### 4.1 What "sorting" actually means (order, keys, stability)

**Sorting** rearranges a sequence so its elements follow a **total order** defined by a comparison. In C++ the default order is `operator<` (ascending), but you supply any *strict weak ordering* via a comparator.

- A **key** is the part of an element used for comparison (e.g., sort employees by `age`).
- A **strict weak ordering** is a comparator `comp(a,b)` meaning "a goes before b" that satisfies: irreflexive (`comp(a,a)` is false), asymmetric, transitive, and transitivity of equivalence. Violating it (e.g., a `<=` comparator) is **undefined behavior** in `std::sort` — a classic production crash.
- **Stability**: a sort is *stable* if elements that compare *equal* keep their original relative order. Stability matters when you sort by multiple keys in passes (sort by name, then stably by department → grouped by department, alphabetical within each).

### 4.2 Comparison sorts vs non-comparison sorts

- **Comparison sorts** decide order purely by comparing pairs of elements (`a < b?`). Bubble, selection, insertion, merge, quick, heap are all comparison sorts. They are bounded below by **Ω(n log n)** (§4.9).
- **Non-comparison sorts** (counting, radix, bucket) exploit the *structure* of keys (e.g., they are small integers) to beat `n log n`, reaching `O(n + k)` or `O(n·d)`. They are not general — they need assumptions about the keys.

### 4.3 The quadratic sorts (bubble, selection, insertion)

These are `O(n²)` in the average/worst case. You must know them because they appear in interviews, and **insertion sort is genuinely useful** for tiny or nearly-sorted arrays (it's the base case inside `std::sort`).

**Bubble sort** — repeatedly walk the array, swapping adjacent out-of-order pairs. After pass `k`, the largest `k` elements have "bubbled" to the end. With an early-exit flag it is `O(n)` on already-sorted input.

**Selection sort** — repeatedly select the minimum of the unsorted suffix and swap it to the front. Always `O(n²)` comparisons, but only `O(n)` swaps — useful when swaps are expensive (e.g., large records). **Not stable** in its usual swap form.

**Insertion sort** — grow a sorted prefix; take the next element and shift it left past larger elements into place. `O(n²)` worst case, but `O(n)` on nearly-sorted data (**adaptive**), **stable**, in-place, and has tiny constants → the go-to for `n ≤ ~16`.

### 4.4 Merge sort

**Divide and conquer.** Split the array in half, recursively sort each half, then **merge** the two sorted halves into one sorted array.

```
mergeSort(A):
  if size <= 1: return
  mid = size/2
  mergeSort(left half); mergeSort(right half)
  merge(left, right) -> A
```

- **Time:** `T(n) = 2T(n/2) + O(n)` = **`O(n log n)`** in *all* cases (best/avg/worst) by the Master Theorem (see [Ch 55](ch55-recursion-backtracking.md)).
- **Space:** `O(n)` auxiliary for the merge buffer (the main downside).
- **Stable:** yes, if the merge takes the left element on ties.
- **Not in-place** (standard version). In-place merge exists but is complex/slow.
- **Shines** for **linked lists** (merge with O(1) extra space, no random access needed) and **external sorting** (data too big for RAM — merge sorted runs from disk). This is what `std::stable_sort` uses.

### 4.5 Quicksort

**Divide and conquer, but the work is in the partition, not the merge.** Pick a **pivot**; **partition** the array so everything `< pivot` is left, everything `> pivot` is right; recurse on both sides. No merge step — the array is sorted in place.

- **Average time:** `O(n log n)` with excellent constants → usually the *fastest* comparison sort in practice due to cache-friendly, in-place partitioning.
- **Worst time:** `O(n²)` when partitions are maximally unbalanced (e.g., already-sorted input with a naive first/last pivot). Mitigated by **randomized** or **median-of-three** pivots.
- **Space:** `O(log n)` average stack (recursion); `O(n)` worst without tail-call/smaller-side-first optimization.
- **Not stable** (partitioning swaps distant elements).
- **Partition schemes:** *Lomuto* (simple, one pointer, pivot at end) and *Hoare* (two pointers converging, fewer swaps, faster). Know both.

### 4.6 Heapsort

Build a **max-heap** ([Ch 49](ch49-heaps-priority-queues.md)) from the array in `O(n)`, then repeatedly swap the max (root) to the end and sift down, shrinking the heap.

- **Time:** `O(n log n)` **worst case guaranteed** — no bad inputs.
- **Space:** `O(1)` — truly in-place.
- **Not stable**, and **cache-unfriendly** (heap indexing jumps around memory) → typically slower than quicksort in practice despite the same asymptotics.
- **Value:** worst-case guarantee + O(1) space. Introsort falls back to it to escape quicksort's `O(n²)`.

### 4.7 Introsort — what `std::sort` really is

`std::sort` is **introspective sort (introsort)**: start with **quicksort** (fast average case), but track recursion depth; if it exceeds `~2·log₂(n)` (a sign of bad pivots heading toward `O(n²)`), **switch to heapsort** for that subrange (guaranteeing `O(n log n)`). For small subranges (`≤ 16`), use **insertion sort** (tiny constants). This hybrid gives: average-case quicksort speed, worst-case `O(n log n)` guarantee, and great small-array behavior. **This is the answer to "how is `std::sort` implemented?"**

### 4.8 Counting, radix, bucket sort (linear-time)

When keys are constrained, you can beat `n log n`:

- **Counting sort** — keys are integers in a known small range `[0, k)`. Count occurrences of each key, then compute prefix sums to place each element directly. **`O(n + k)`** time, `O(n + k)` space, **stable** if done right. Useless if `k` is huge (e.g., 64-bit keys).
- **Radix sort** — sort by digits from least-significant to most-significant (LSD), using a stable counting sort per digit. **`O(d·(n + b))`** where `d` = number of digits, `b` = base. Great for fixed-width integers/strings.
- **Bucket sort** — distribute elements into buckets by range, sort each bucket (often insertion sort), concatenate. **`O(n)`** average for uniformly distributed data; degrades to `O(n²)` if everything lands in one bucket.

### 4.9 The Ω(n log n) lower bound for comparison sorts

Any comparison sort can be modeled as a **binary decision tree**: each internal node is a comparison (`a < b?`) with two outcomes, each leaf is one possible permutation output. To sort correctly, the tree must have **at least `n!` leaves** (one per possible ordering). A binary tree with `n!` leaves has height ≥ `log₂(n!)`. By Stirling's approximation, `log₂(n!) = Θ(n log n)`. The height equals the **worst-case number of comparisons**, so **every comparison sort needs Ω(n log n) comparisons in the worst case.** This is *why* counting/radix (which don't compare) can be faster — they sidestep the model.

### 4.10 Stability, in-place, adaptivity — the property matrix

| Algorithm | Best | Average | Worst | Space | Stable | Adaptive | In-place |
|-----------|------|---------|-------|-------|:------:|:--------:|:--------:|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ | ✅ |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ❌ | ❌ | ✅ |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ | ✅ |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | ❌ | ❌ |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | ❌ | ✅ |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | ❌ | ✅ |
| Introsort (`std::sort`) | O(n log n) | O(n log n) | O(n log n) | O(log n) | ❌ | partly | ✅ |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(n+k) | ✅ | ❌ | ❌ |
| Radix (LSD) | O(d(n+b)) | O(d(n+b)) | O(d(n+b)) | O(n+b) | ✅ | ❌ | ❌ |
| Bucket | O(n+k) | O(n+k) | O(n²) | O(n) | ✅* | ❌ | ❌ |

\* Bucket sort stability depends on the per-bucket sort.

### 4.11 Linear search

Scan elements one by one until you find the target (or hit the end). **`O(n)`**, works on **unsorted** data, no preprocessing. It's the right choice when data is unsorted and you only query once, or the container is tiny. Don't dismiss it: for `n < ~50` a linear scan can beat binary search due to cache/branch-prediction friendliness.

### 4.12 Binary search (the core)

On a **sorted** range, maintain a window `[lo, hi]` known to contain the target if present. Compare the target to the middle element and discard half the window each step → **`O(log n)`**.

The two infamous bugs:

1. **Overflow:** `mid = (lo + hi) / 2` can overflow when `lo + hi > INT_MAX`. Use **`mid = lo + (hi - lo) / 2`**.
2. **Off-by-one / infinite loop:** the loop condition and the update of `lo`/`hi` must shrink the window every iteration. Pick one convention and be rigorous.

**Canonical closed-interval `[lo, hi]` template:**

```
lo = 0, hi = n - 1
while lo <= hi:
    mid = lo + (hi - lo)/2
    if a[mid] == target: return mid
    else if a[mid] < target: lo = mid + 1
    else: hi = mid - 1
return NOT_FOUND
```

### 4.13 Lower bound, upper bound, and equal range

Real interview binary search is usually a **boundary** search, not exact match:

- **`lower_bound(x)`** — the first position where `a[i] >= x` (leftmost insertion point that keeps order). If `x` is present, it's the index of its first occurrence.
- **`upper_bound(x)`** — the first position where `a[i] > x` (rightmost insertion point).
- **`equal_range(x)`** = `[lower_bound(x), upper_bound(x))` — the whole block of elements equal to `x`; its length is the count of `x`.

These are implemented with the **half-open `[lo, hi)`** template, which avoids most off-by-one errors:

```
lower_bound: lo=0, hi=n
  while lo < hi:
    mid = lo + (hi-lo)/2
    if a[mid] < x: lo = mid + 1
    else: hi = mid
  return lo   // first index with a[mid] >= x
```

### 4.14 The STL sorting & searching toolbox

| Function | Does | Complexity |
|----------|------|-----------|
| `std::sort(f,l[,cmp])` | Introsort, not stable | O(n log n) |
| `std::stable_sort(f,l[,cmp])` | Stable merge sort | O(n log n), O(n) mem (or O(n log²n) if no mem) |
| `std::partial_sort(f,m,l)` | Smallest `m-f` elements sorted at front | O(n log m) |
| `std::nth_element(f,nth,l)` | Puts nth element in place (quickselect) | O(n) average |
| `std::is_sorted(f,l)` | Check sortedness | O(n) |
| `std::lower_bound(f,l,x)` | First `>= x` (needs sorted) | O(log n) |
| `std::upper_bound(f,l,x)` | First `> x` (needs sorted) | O(log n) |
| `std::binary_search(f,l,x)` | Membership test (needs sorted) | O(log n) |
| `std::equal_range(f,l,x)` | `{lower,upper}` (needs sorted) | O(log n) |
| `std::ranges::sort(r)` etc. | C++20 range overloads + projections | same |

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Insertion sort — growing the sorted prefix

```
Start:  [5 | 2  4  6  1  3]     "|" separates sorted prefix from rest
take 2: [2  5 | 4  6  1  3]     shift 5 right, drop 2 in
take 4: [2  4  5 | 6  1  3]     shift 5, drop 4
take 6: [2  4  5  6 | 1  3]     6 already in place
take 1: [1  2  4  5  6 | 3]     shift 2,4,5,6 right, drop 1
take 3: [1  2  3  4  5  6 |]    shift 4,5,6, drop 3   -> sorted
```

### 5.2 Merge sort — the divide/merge tree

```
              [38 27 43 3 9 82 10]
                 /            \
        [38 27 43]          [3 9 82 10]
         /     \             /       \
     [38]   [27 43]      [3 9]     [82 10]
             /   \        / \        /  \
          [27]  [43]    [3] [9]   [82] [10]
             \   /        \ /        \  /
           [27 43]       [3 9]     [10 82]      <- merge upward
             \   /          \        /
          [27 38 43]        [3 9 10 82]
                 \            /
             [3 9 10 27 38 43 82]               <- final merge
```

### 5.3 Quicksort — Lomuto partition (pivot = last element = 4)

```
arr = [3  7  8  5  2  1  9 | 4=pivot]   i points to boundary of "<pivot" region
i=-1, scan j:
 3<4 -> i=0 swap(0,0): [3 ...]
 7<4? no
 8<4? no
 5<4? no
 2<4 -> i=1 swap(1,4): [3 2 8 5 7 1 9|4]
 1<4 -> i=2 swap(2,5): [3 2 1 5 7 8 9|4]
 9<4? no
place pivot: swap(i+1=3, end): [3 2 1 | 4 | 7 8 9 5]
                              < pivot   pivot   >= pivot
recurse left [3 2 1] and right [7 8 9 5]
```

### 5.4 Binary search — halving the decision space (find 23)

```
index:  0   1   2   3   4   5   6   7   8
value:  2   5   8  12  16  23  38  56  72
                     lo          hi
step1: lo=0 hi=8 mid=4 a[4]=16 <23 -> lo=5
                                 lo      hi
step2: lo=5 hi=8 mid=6 a[6]=38 >23 -> hi=5
                                 lo=hi=5
step3: lo=5 hi=5 mid=5 a[5]=23 ==23 -> FOUND at index 5
```

### 5.5 lower_bound vs upper_bound on duplicates

```
value:  1  2  2  2  5  7
index:  0  1  2  3  4  5
                 ^        ^
 lower_bound(2)=1 (first >=2)
 upper_bound(2)=4 (first >2)
 equal_range(2)=[1,4)  count of 2 = 4-1 = 3
```

---

## 6. Syntax Reference

```cpp
#include <algorithm>   // sort, stable_sort, partial_sort, nth_element,
                       // lower_bound, upper_bound, binary_search, equal_range
#include <vector>
#include <functional>  // std::greater, std::less
#include <ranges>      // std::ranges::sort (C++20)

std::vector<int> v = {5,2,4,1,3};

// --- Sorting ---
std::sort(v.begin(), v.end());                       // ascending
std::sort(v.begin(), v.end(), std::greater<int>());  // descending
std::sort(v.begin(), v.end(), [](int a,int b){ return a > b; }); // custom
std::stable_sort(v.begin(), v.end());                // stable
std::partial_sort(v.begin(), v.begin()+3, v.end());  // top-3 smallest sorted
std::nth_element(v.begin(), v.begin()+2, v.end());    // median-ish in O(n)

// --- Searching (range MUST be sorted w.r.t. the same comparator) ---
bool found = std::binary_search(v.begin(), v.end(), 3);
auto lo = std::lower_bound(v.begin(), v.end(), 3);    // first >= 3
auto hi = std::upper_bound(v.begin(), v.end(), 3);    // first > 3
auto [a, b] = std::equal_range(v.begin(), v.end(), 3);// {lo, hi}

// --- C++20 ranges + projection ---
struct P { int id; std::string name; };
std::vector<P> people = /*...*/;
std::ranges::sort(people, {}, &P::name);   // sort by name (projection)

// --- Index from iterator ---
int idx = static_cast<int>(lo - v.begin());
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile every example with:
> `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Insertion, selection, and bubble sort from scratch

```cpp
// quad_sorts.cpp
#include <iostream>
#include <vector>

void insertionSort(std::vector<int>& a) {
    for (std::size_t i = 1; i < a.size(); ++i) {
        int key = a[i];
        std::size_t j = i;                 // shift larger elements right
        while (j > 0 && a[j - 1] > key) {
            a[j] = a[j - 1];
            --j;
        }
        a[j] = key;
    }
}

void selectionSort(std::vector<int>& a) {
    for (std::size_t i = 0; i < a.size(); ++i) {
        std::size_t min = i;
        for (std::size_t j = i + 1; j < a.size(); ++j)
            if (a[j] < a[min]) min = j;
        std::swap(a[i], a[min]);
    }
}

void bubbleSort(std::vector<int>& a) {
    for (std::size_t pass = 0; pass + 1 < a.size(); ++pass) {
        bool swapped = false;              // early exit if already sorted
        for (std::size_t j = 0; j + 1 < a.size() - pass; ++j)
            if (a[j] > a[j + 1]) { std::swap(a[j], a[j + 1]); swapped = true; }
        if (!swapped) break;
    }
}

static void print(const std::vector<int>& a) {
    for (int x : a) std::cout << x << ' ';
    std::cout << '\n';
}

int main() {
    std::vector<int> a = {5, 2, 4, 6, 1, 3};
    std::vector<int> b = a, c = a;
    insertionSort(a); print(a);
    selectionSort(b); print(b);
    bubbleSort(c);    print(c);
}
```

Expected output:

```text
1 2 3 4 5 6
1 2 3 4 5 6
1 2 3 4 5 6
```

### Example 2 — Merge sort (stable, O(n log n))

```cpp
// merge_sort.cpp
#include <iostream>
#include <vector>

void merge(std::vector<int>& a, int lo, int mid, int hi, std::vector<int>& buf) {
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi)
        buf[k++] = (a[j] < a[i]) ? a[j++] : a[i++];  // '<' (not <=) keeps stability
    while (i <= mid) buf[k++] = a[i++];
    while (j <= hi)  buf[k++] = a[j++];
    for (int t = lo; t <= hi; ++t) a[t] = buf[t];
}

void mergeSort(std::vector<int>& a, int lo, int hi, std::vector<int>& buf) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;
    mergeSort(a, lo, mid, buf);
    mergeSort(a, mid + 1, hi, buf);
    merge(a, lo, mid, hi, buf);
}

int main() {
    std::vector<int> a = {38, 27, 43, 3, 9, 82, 10};
    std::vector<int> buf(a.size());
    mergeSort(a, 0, static_cast<int>(a.size()) - 1, buf);
    for (int x : a) std::cout << x << ' ';
    std::cout << '\n';
}
```

Expected output:

```text
3 9 10 27 38 43 82
```

### Example 3 — Quicksort with Lomuto partition and randomized pivot

```cpp
// quick_sort.cpp
#include <iostream>
#include <vector>
#include <random>

static std::mt19937 rng(12345);  // fixed seed -> deterministic output

int partition(std::vector<int>& a, int lo, int hi) {
    std::uniform_int_distribution<int> dist(lo, hi);
    std::swap(a[dist(rng)], a[hi]);      // randomized pivot -> avoids O(n^2) on sorted input
    int pivot = a[hi], i = lo - 1;
    for (int j = lo; j < hi; ++j)
        if (a[j] < pivot) std::swap(a[++i], a[j]);
    std::swap(a[i + 1], a[hi]);
    return i + 1;
}

void quickSort(std::vector<int>& a, int lo, int hi) {
    while (lo < hi) {                    // tail-call elimination on larger side
        int p = partition(a, lo, hi);
        if (p - lo < hi - p) { quickSort(a, lo, p - 1); lo = p + 1; }
        else                 { quickSort(a, p + 1, hi); hi = p - 1; }
    }
}

int main() {
    std::vector<int> a = {9, 3, 7, 1, 8, 2, 5, 4, 6};
    quickSort(a, 0, static_cast<int>(a.size()) - 1);
    for (int x : a) std::cout << x << ' ';
    std::cout << '\n';
}
```

Expected output:

```text
1 2 3 4 5 6 7 8 9
```

### Example 4 — Counting sort (linear time for small integer keys)

```cpp
// counting_sort.cpp
#include <iostream>
#include <vector>

std::vector<int> countingSort(const std::vector<int>& a, int maxVal) {
    std::vector<int> count(maxVal + 1, 0);
    for (int x : a) ++count[x];                 // tally
    for (int i = 1; i <= maxVal; ++i)
        count[i] += count[i - 1];               // prefix sums = end positions
    std::vector<int> out(a.size());
    for (int i = static_cast<int>(a.size()) - 1; i >= 0; --i) // right-to-left = stable
        out[--count[a[i]]] = a[i];
    return out;
}

int main() {
    std::vector<int> a = {4, 2, 2, 8, 3, 3, 1};
    auto sorted = countingSort(a, 8);
    for (int x : sorted) std::cout << x << ' ';
    std::cout << '\n';
}
```

Expected output:

```text
1 2 2 3 3 4 8
```

### Example 5 — Binary search + lower/upper bound by hand

```cpp
// binary_search.cpp
#include <iostream>
#include <vector>

int binarySearch(const std::vector<int>& a, int target) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;           // overflow-safe midpoint
        if (a[mid] == target) return mid;
        else if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

int lowerBound(const std::vector<int>& a, int x) { // first index with a[i] >= x
    int lo = 0, hi = static_cast<int>(a.size());   // half-open [lo, hi)
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < x) lo = mid + 1; else hi = mid;
    }
    return lo;
}

int main() {
    std::vector<int> a = {2, 5, 8, 12, 16, 23, 38, 56, 72};
    std::cout << "index of 23: " << binarySearch(a, 23) << '\n';
    std::cout << "index of 17: " << binarySearch(a, 17) << '\n';
    std::vector<int> b = {1, 2, 2, 2, 5, 7};
    std::cout << "lower_bound(2): " << lowerBound(b, 2) << '\n';
}
```

Expected output:

```text
index of 23: 5
index of 17: -1
lower_bound(2): 1
```

### Example 6 — The STL toolbox in action

```cpp
// stl_sort_search.cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <string>

struct Person { std::string name; int age; };

int main() {
    std::vector<int> v = {5, 3, 9, 1, 7, 3, 8};
    std::sort(v.begin(), v.end());
    std::cout << "sorted: ";
    for (int x : v) std::cout << x << ' ';
    std::cout << '\n';

    std::cout << "binary_search(7): " << std::boolalpha
              << std::binary_search(v.begin(), v.end(), 7) << '\n';
    auto [lo, hi] = std::equal_range(v.begin(), v.end(), 3);
    std::cout << "count of 3: " << (hi - lo) << '\n';

    // top-3 smallest without full sort
    std::vector<int> w = {9, 4, 7, 1, 8, 2, 6};
    std::nth_element(w.begin(), w.begin() + 2, w.end());
    std::cout << "3rd smallest: " << w[2] << '\n';

    // stable multi-key sort: by age, ties keep name order
    std::vector<Person> people = {{"Zoe",30},{"Al",25},{"Mia",30},{"Bob",25}};
    std::stable_sort(people.begin(), people.end(),
                     [](const Person& a, const Person& b){ return a.age < b.age; });
    for (auto& p : people) std::cout << p.name << '(' << p.age << ") ";
    std::cout << '\n';
}
```

Expected output:

```text
sorted: 1 3 3 5 7 8 9
binary_search(7): true
count of 3: 2
3rd smallest: 4
Al(25) Bob(25) Zoe(30) Mia(30)
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 5's `lowerBound`** on `b = {1, 2, 2, 2, 5, 7}` looking for `x = 2`. The invariant of the half-open template is: *`a[i] < x` for all `i < lo`, and `a[i] >= x` for all `i >= hi`.* When `lo == hi`, that index is the answer.

```
n = 6, lo = 0, hi = 6

Iter 1: lo=0 hi=6  mid = 0 + (6-0)/2 = 3   a[3]=2   is a[3] < 2? no  -> hi = 3
        window now [0,3): we know a[3..] >= 2
Iter 2: lo=0 hi=3  mid = 0 + (3-0)/2 = 1   a[1]=2   is a[1] < 2? no  -> hi = 1
        window now [0,1)
Iter 3: lo=0 hi=1  mid = 0 + (1-0)/2 = 0   a[0]=1   is a[0] < 2? yes -> lo = 1
        window now [1,1)  -> lo == hi, loop ends
Return lo = 1
```

`a[1] = 2` is indeed the **first** element `>= 2`. Notice the loop *always* shrinks the window (`hi = mid` with `mid < hi`, or `lo = mid + 1 > mid >= lo`), so it can never infinite-loop — the key correctness property. It runs `⌈log₂ 6⌉ = 3` iterations, matching `O(log n)`.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++17/20) |
|--------|-------------------|-------------------|
| Comparator | Function pointer or hand-written functor struct | **Lambda** (`[](auto a, auto b){...}`) |
| Descending sort | `std::greater<int>()` functor | `std::ranges::sort(v, std::greater{})` or lambda |
| Iterating results | Index loops | Range-for `for (int x : v)` |
| Range API | Iterator pairs only | **`std::ranges::sort(v)`**, projections `&T::field` |
| Parallel sort | Not available | `std::sort(std::execution::par, ...)` (C++17) |
| `qsort` (C) | Common, `void*` + comparator, no type safety | **Never use in C++** — `std::sort` is type-safe & faster (inlined comparator) |

Legacy comparator functor (still valid, verbose):

```cpp
struct ByLen { bool operator()(const std::string& a, const std::string& b) const {
    return a.size() < b.size(); } };
std::sort(v.begin(), v.end(), ByLen{});
```

Modern equivalent:

```cpp
std::ranges::sort(v, {}, [](const std::string& s){ return s.size(); }); // projection
```

> **Why `std::sort` beats C's `qsort`:** `qsort` calls the comparator through a function pointer (not inlinable) and passes `void*`, forcing casts. `std::sort` receives the comparator as a template type, so the comparison is **inlined** — often 2–3× faster.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Default sort | `std::sort` (introsort, unstable) | `qsort` (impl-defined, unstable) | `Arrays.sort` primitives=dual-pivot quicksort; objects=Timsort (stable) | `slice::sort` (stable, Timsort-like); `sort_unstable` (pdqsort) | `sorted()`/`.sort()` = **Timsort** (stable) |
| Stability of default | ❌ (`stable_sort` for stable) | ❌ | primitives ❌ / objects ✅ | ✅ default / ❌ unstable | ✅ |
| Comparator | lambda / functor | function pointer | `Comparator` | closure / `Ord` | `key=` function |
| Binary search | `lower_bound`/`upper_bound`/`binary_search` | `bsearch` | `Arrays.binarySearch` / `Collections.binarySearch` | `slice::binary_search` | `bisect` module |
| Worst case | O(n log n) (introsort) | impl-defined | O(n log n) | O(n log n) | O(n log n) |

**Big picture:** C++ optimizes for raw speed (unstable introsort by default; opt into stability). Python/Java-objects/Rust default to **stable** Timsort variants that are adaptive on real-world partially-ordered data. C's `qsort` is the least safe/fast because of the `void*` + function-pointer interface.

---

## 11. Compiler Behavior & Memory Implications

- **Comparator inlining.** Because `std::sort`'s comparator is a template parameter, the compiler can inline a lambda/functor directly into the sort's inner loop. A function *pointer* comparator (or `std::function`) defeats this — measurably slower. Prefer passing lambdas/functors by value.
- **`std::sort` code bloat.** Each distinct (iterator type, comparator type) pair instantiates a new copy of the sort template. Sorting `vector<int>` with two different lambdas → two instantiations. Usually negligible, but relevant in embedded/binary-size-sensitive contexts.
- **Cache behavior dominates real speed.** Quicksort/introsort partitions contiguous memory sequentially → cache-friendly. Heapsort's parent/child jumps (`2i+1`, `2i+2`) thrash the cache → same big-O, slower wall clock. Merge sort streams linearly (cache-friendly) but needs an `O(n)` buffer, adding allocation + memory-bandwidth cost.
- **`std::stable_sort` memory.** It tries to allocate an `O(n)` temporary buffer for a fast merge; if allocation fails, it falls back to an in-place merge that is `O(n log²n)`. So stability can cost either memory or a log factor.
- **Iterator category.** `std::sort` requires **random-access iterators** (it computes `mid` via arithmetic). You *cannot* `std::sort` a `std::list` — use `list::sort` (a merge sort designed for linked nodes) instead.

---

## 12. Performance Considerations

- **Pick insertion sort for tiny/nearly-sorted arrays** (`n ≤ ~16`). It's what introsort itself switches to.
- **`std::sort` is almost always the right default.** Only hand-roll a sort for a reason (external sorting, radix on integers, GPU, etc.).
- **Avoid re-sorting.** If you query membership many times, sort once and `binary_search`, or use a hash set (`O(1)` average) if order isn't needed.
- **`nth_element` for medians / top-k** is `O(n)` average — don't full-sort just to grab the median (`O(n log n)` wasted).
- **`partial_sort` for "top k sorted"** is `O(n log k)` — cheaper than sorting all `n`.
- **Reserve and avoid copies.** Sorting large objects moves them repeatedly; sort **indices or pointers** if elements are big, or ensure cheap moves (Rule of 5, [Ch 11](../week-02-oop/ch11-copy-move.md)).
- **Radix/counting** beat `std::sort` for large arrays of small integers (no comparisons, linear passes), but only when key assumptions hold.
- **Parallel sort:** `std::sort(std::execution::par, b, e)` can use multiple cores for large `n` (needs `<execution>` and often TBB linkage).
- **Measure.** Asymptotics tie (quick vs heap vs merge all `n log n`); constants + cache decide. Benchmark on representative data.

---

## 13. Common Mistakes

- **Non-strict-weak-ordering comparator** — using `<=`/`>=` (or an inconsistent comparator) → **undefined behavior**, often an out-of-bounds crash inside `std::sort`. Comparator must model `<` (strict).
- **`mid = (lo + hi) / 2` overflow** for large indices → use `lo + (hi - lo) / 2`.
- **Binary search on unsorted data** → garbage/UB. `binary_search`/`lower_bound` *require* the range sorted by the same comparator.
- **Off-by-one infinite loop** — mixing a `[lo, hi]` closed loop with `hi = mid` (should be `hi = mid - 1`), or a `[lo, hi)` loop with `hi = mid - 1`. Pick one template, don't improvise.
- **Assuming `std::sort` is stable** — it isn't. Use `std::stable_sort` when equal elements' order matters.
- **`std::sort` on a `std::list`** — compile error (needs random access). Use `list::sort`.
- **Counting sort with huge key range** — `k` dominates; allocating a `count[10^9]` array blows memory.
- **Forgetting duplicates in binary search** — `binary_search` finds *some* occurrence, not the first/last. Use `lower_bound`/`upper_bound` for boundaries.
- **Comparator captures by reference to a temporary** — dangling capture UB in lambdas.
- **Sorting a subrange but binary-searching the whole range** (or different comparators for sort vs search) → wrong results silently.

---

## 14. Best Practices & Coding Standards

- **Default to `std::sort`**; reach for `stable_sort`, `partial_sort`, `nth_element` when the problem specifically calls for them.
- **Use `lower_bound`/`upper_bound`** instead of hand-rolled binary search in production — fewer bugs.
- **Keep comparators consistent** between the sort and any subsequent search.
- **Prefer projections (C++20)** for "sort by field" — clearer than boilerplate comparators.
- **Sort indices/pointers** when elements are expensive to move.
- **Use half-open `[lo, hi)`** when writing binary search by hand — it generalizes cleanly to boundary searches.
- **Guard the empty range** — hand-rolled binary search must handle `n == 0`.
- **Core Guidelines:** prefer standard algorithms over hand-written loops (SL.con, ES.1); pass comparators as invocables, not `std::function` in hot paths.
- Compile with `-Wall -Wextra -Wpedantic`, and for comparator/UB bugs use sanitizers: `-fsanitize=address,undefined`.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"Implement merge sort / quicksort."* — Expect correct recursion, the merge/partition detail, and complexity with justification. Bonus: randomized pivot, why quicksort is `O(n²)` worst case, how to avoid it.
- *"How is `std::sort` implemented?"* — **Introsort** (quicksort → heapsort on deep recursion, insertion sort for small ranges). This single answer signals seniority.
- *"Sort is stable/unstable — which and why does it matter?"* — Multi-key sorting, `stable_sort`.
- *"Write binary search."* — They watch for the overflow-safe mid and correct loop bounds. Then: *"find the first/last occurrence"* (lower/upper bound), *"search in a rotated sorted array,"* *"binary search on the answer"* (see [Ch 57](ch57-sliding-window-two-pointers-binary-search.md)).
- *"Beat O(n log n)."* — Counting/radix/bucket when keys are bounded; know the lower-bound argument for *why* comparison sorts can't.
- *"Find the k-th largest element."* — `nth_element`/quickselect (`O(n)` average).

**Real industry usage:** databases sort for `ORDER BY`, joins, and index builds (often external merge sort); big-data frameworks (Spark, MapReduce) sort petabytes with external/distributed merge sort; search engines rank via partial sorts (top-k); language runtimes ship Timsort (adaptive stable) because real data is often partially ordered. Binary search underlies every ordered index (`std::map`, B-trees, `lower_bound` on sorted arrays for range queries).

---

## 16. FAQs

**Q: Why is quicksort usually faster than merge sort despite the same big-O?**
A: In-place partitioning is extremely cache-friendly and needs no `O(n)` buffer or extra memory traffic. Merge sort's separate buffer and copy-back cost bandwidth. Constants + cache win.

**Q: When would I ever choose merge sort over quicksort?**
A: When you need **stability**, are sorting a **linked list** (no random access, O(1) merge), or doing **external sorting** (data doesn't fit in RAM). Also when you need a *guaranteed* `O(n log n)` and can afford `O(n)` memory.

**Q: Is `std::sort` stable?**
A: No. Use `std::stable_sort` if equal elements must keep their relative order.

**Q: How do I find the first/last occurrence of a value?**
A: `std::lower_bound` (first `>= x`; if `*it == x` it's the first occurrence) and `std::upper_bound - 1` (last occurrence). `std::binary_search` only tells you *whether* it exists.

**Q: What's the difference between `nth_element` and `partial_sort`?**
A: `nth_element` puts just the k-th element in its final sorted position (`O(n)` average) with everything smaller before it (unordered). `partial_sort` fully sorts the first `k` elements (`O(n log k)`).

**Q: Can counting/radix sort beat the `n log n` lower bound?**
A: Yes — that bound applies only to *comparison* sorts. Counting/radix don't compare elements; they exploit key structure, achieving linear time under assumptions.

**Q: Why does my `std::sort` crash randomly?**
A: Almost certainly an invalid comparator (not a strict weak ordering — e.g., you used `<=`). That's UB and can read out of bounds. Fix the comparator to model `<`.

**Q: `std::sort` won't compile on my `std::list` — why?**
A: `std::sort` needs random-access iterators; `list` has bidirectional. Use the member `list::sort`.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Try before peeking.

### 17.1 Multiple Choice (20)

1. The average time complexity of quicksort is: A) O(n) B) O(n log n) C) O(n²) D) O(log n)
2. Which sort is guaranteed O(n log n) worst case **and** O(1) space? A) Quick B) Merge C) Heap D) Insertion
3. `std::sort` is implemented as: A) Merge sort B) Heapsort C) Introsort D) Bubble sort
4. Which sort is stable? A) Selection B) Quick C) Heap D) Merge
5. The lower bound for comparison-based sorting is: A) Ω(n) B) Ω(n log n) C) Ω(n²) D) Ω(log n)
6. Binary search requires the data to be: A) Unique B) Sorted C) Positive D) Contiguous
7. `mid = (lo + hi) / 2` is risky because of: A) Underflow B) Integer overflow C) Rounding D) Division by zero
8. Counting sort runs in O(n + k). `k` is: A) Number of elements B) Range of key values C) Number of digits D) Number of buckets
9. `std::lower_bound` returns the first element that is: A) `> x` B) `>= x` C) `== x` D) `< x`
10. Which is NOT a comparison sort? A) Heap B) Merge C) Radix D) Quick
11. Worst case of quicksort with a naive last-element pivot on sorted input: A) O(n) B) O(n log n) C) O(n²) D) O(log n)
12. `std::nth_element` average complexity: A) O(log n) B) O(n) C) O(n log n) D) O(n²)
13. Which sort is best for a nearly-sorted array? A) Selection B) Insertion C) Heap D) Quick
14. `std::stable_sort` may use extra memory of: A) O(1) B) O(log n) C) O(n) D) O(n²)
15. To sort a `std::list` you should call: A) `std::sort` B) `list::sort` C) `std::stable_sort` D) `std::partial_sort`
16. `equal_range(x)` length equals: A) Index of x B) Count of x C) Position of x D) Always 1
17. Which pivot strategy avoids quicksort's worst case on sorted data? A) Always first B) Always last C) Randomized/median-of-three D) Always middle only
18. Radix sort processes keys by: A) Comparing pairs B) Digits/positions C) Hashing D) Recursion on halves
19. Heapsort's poor real-world speed vs quicksort is mainly due to: A) More comparisons B) Cache-unfriendly access C) Extra memory D) Instability
20. `std::binary_search` returns: A) An iterator B) An index C) A bool D) A pair

### 17.2 Output Prediction (10)

State the output (or error) for each.

1.
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
int main(){ std::vector<int> v{4,1,3,2};
  std::sort(v.begin(),v.end(),std::greater<int>());
  for(int x:v) std::cout<<x; }
```
2.
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
int main(){ std::vector<int> v{1,2,2,2,3};
  std::cout << (std::upper_bound(v.begin(),v.end(),2)-v.begin()); }
```
3.
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
int main(){ std::vector<int> v{1,2,2,2,3};
  std::cout << (std::lower_bound(v.begin(),v.end(),2)-v.begin()); }
```
4.
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
int main(){ std::vector<int> v{5,3,8,1,9,2};
  std::nth_element(v.begin(),v.begin()+0,v.end());
  std::cout << v[0]; }
```
5.
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
int main(){ std::vector<int> v{3,1,2};
  std::cout << std::boolalpha
            << std::binary_search(v.begin(),v.end(),2); }
```
6.
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
int main(){ std::vector<int> v{1,2,3,4,5};
  std::cout << std::boolalpha << std::is_sorted(v.begin(),v.end()); }
```
7.
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
int main(){ std::vector<int> v{4,2,5,1,3};
  std::partial_sort(v.begin(),v.begin()+2,v.end());
  std::cout<<v[0]<<v[1]; }
```
8.
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
int main(){ std::vector<int> v{1,2,3};
  auto p=std::equal_range(v.begin(),v.end(),4);
  std::cout << (p.first==p.second); }
```
9.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> v{2,4,6,8};
  std::cout << (std::lower_bound(v.begin(),v.end(),5)-v.begin()); }
```
10.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> v{1,3,5,7};
  std::cout << (std::lower_bound(v.begin(),v.end(),9)==v.end()); }
```

### 17.3 Debugging (10)

Find the bug, state the failure, and give the fix.

1.
```cpp
int binarySearch(std::vector<int>& a,int t){
  int lo=0,hi=a.size();               // bug?
  while(lo<=hi){ int mid=(lo+hi)/2;
    if(a[mid]==t) return mid;
    else if(a[mid]<t) lo=mid+1; else hi=mid-1; }
  return -1; }
```
2.
```cpp
std::sort(v.begin(), v.end(), [](int a,int b){ return a <= b; }); // crashes sometimes
```
3.
```cpp
// find first occurrence
int lo=0,hi=n-1,ans=-1;
while(lo<hi){ int mid=(lo+hi)/2;
  if(a[mid]>=x) hi=mid; else lo=mid+1; }
return lo; // sometimes wrong when x absent
```
4.
```cpp
std::list<int> l{3,1,2};
std::sort(l.begin(), l.end());        // won't compile
```
5.
```cpp
// merge that loses stability
buf[k++] = (a[i] <= a[j]) ? a[j++] : a[i++]; // wrong element taken
```
6.
```cpp
// counting sort
std::vector<int> count(maxVal); // bug
for(int x:a) count[x]++;
```
7.
```cpp
int mid = lo + (hi - lo)/2;
while(lo<hi){ if(a[mid]<x) lo=mid+1; else hi=mid; } // infinite loop?
```
8.
```cpp
std::vector<int> v{5,1,4,2};
std::sort(v.begin(), v.end()-1);      // last element not sorted?
```
9.
```cpp
// binary search but data was never sorted
std::vector<int> v{5,3,8,1};
bool f = std::binary_search(v.begin(), v.end(), 8);
```
10.
```cpp
// quicksort recursion never terminates on duplicates
int p = partition(a, lo, hi);
quickSort(a, lo, p);      // bug
quickSort(a, p, hi);
```

### 17.4 Coding (10)

1. Implement heapsort in place (build max-heap, then extract).
2. Implement Hoare partition quicksort and explain why it does fewer swaps than Lomuto.
3. Write `firstOccurrence` and `lastOccurrence` of a value in a sorted array with duplicates (binary search).
4. Implement bottom-up (iterative) merge sort (no recursion).
5. Implement LSD radix sort for non-negative 32-bit integers (base 256).
6. Sort an array of strings by (length, then lexicographic) using one `std::sort` call.
7. Count inversions in an array using a modified merge sort (`O(n log n)`).
8. Given two sorted arrays, merge them into one sorted array in `O(n+m)`.
9. Implement quickselect to find the k-th smallest element in `O(n)` average.
10. Binary-search a rotated sorted array (e.g., `[4,5,6,7,0,1,2]`) for a target in `O(log n)`.

### 17.5 Advanced Coding (5)

1. Implement introsort: quicksort with a depth limit that falls back to heapsort, and insertion sort for ranges `≤ 16`. Compare against `std::sort` output on random data.
2. External merge sort simulation: given a stream you can only read sequentially and a memory budget of `M` elements, sort `N > M` elements by producing sorted runs and k-way merging them (use a min-heap).
3. Implement `std::nth_element`-style quickselect with median-of-medians pivot for a **guaranteed** `O(n)` worst case; explain the 5-element grouping.
4. Given `k` sorted lists, merge them into one sorted list in `O(N log k)` using a min-heap (`N` = total elements).
5. Binary search on the answer: given `n` items and a capacity function, find the minimum "size" that satisfies a monotone predicate (e.g., minimum largest-subarray-sum when splitting into `m` parts).

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "You have 10 billion 32-bit integers on disk, 8 GB RAM. Sort them." *Expected: external merge sort (or radix on disk); create sorted runs, k-way merge with a heap.*
2. **(Amazon)** "Return the k most frequent elements." *Expected: hash count + `nth_element`/heap on counts — O(n) or O(n log k), not full sort.*
3. **(Meta)** "Search a 2D matrix sorted row- and column-wise." *Expected: staircase O(m+n), or binary search per row O(m log n).*
4. **(Bloomberg/HFT)** "Why not use `qsort`? Why is `std::sort` faster?" *Expected: inlined comparator vs function pointer + `void*`.*
5. **(Microsoft)** "Find the median of an unsorted array without fully sorting." *Expected: `nth_element`/quickselect O(n) average; median-of-medians for worst case.*
6. **(Apple)** "Given nearly-sorted data (each element ≤ k positions away), sort efficiently." *Expected: min-heap of size k → O(n log k); or insertion sort O(nk).*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑C, 4‑D, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑C, 11‑C, 12‑B, 13‑B, 14‑C, 15‑B, 16‑B, 17‑C, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. `4321` (descending).
2. `4` — `upper_bound(2)` is first index `>2` = index 4.
3. `1` — `lower_bound(2)` = first index `>=2`.
4. `1` — `nth_element` at index 0 puts the minimum there.
5. `false` — the vector `{3,1,2}` is **not sorted**, so `binary_search` is UB/unreliable; on typical libs it returns `false`. (Lesson: sort first!)
6. `true`.
7. `12` — the two smallest, sorted, are 1 and 2.
8. `1` (true) — value 4 absent, empty range, `first==second`.
9. `2` — first index with value `>=5` is index 2 (value 6).
10. `1` (true) — 9 is beyond all elements, `lower_bound == end()`.

**Debugging:**
1. `hi=a.size()` with `lo<=hi` and closed-interval logic reads `a[a.size()]` out of bounds. Fix: `hi=a.size()-1` (and guard empty), or switch to half-open `[0,size)` with `lo<hi` and `hi=mid`.
2. `<=` is **not** a strict weak ordering → UB, can crash. Use `return a < b;`.
3. Logic is actually correct for first occurrence *if* you then check `a[lo]==x`; the "bug" is returning `lo` without verifying presence — if `x` absent it returns the insertion point. Fix: `return (lo<n && a[lo]==x)? lo : -1;`.
4. `std::sort` needs random-access iterators; `std::list` is bidirectional. Fix: `l.sort();`.
5. `<=` takes from the right on ties, breaking stability (and here takes the wrong side). Fix: `(a[j] < a[i]) ? a[j++] : a[i++]` — take left on tie.
6. `count` must have size `maxVal+1` to index `count[maxVal]`. Fix: `std::vector<int> count(maxVal+1);`.
7. `mid` is computed **once** outside the loop, so it never updates → infinite loop. Move `int mid = lo + (hi-lo)/2;` inside the loop.
8. `v.end()-1` excludes the last element from sorting — it stays in place. Fix: sort the full range `v.end()`.
9. Data not sorted → `binary_search` is UB. Sort first, then search.
10. Recursing on `[lo,p]` and `[p,hi]` includes `p` in both → no progress → infinite recursion. Fix (Lomuto): `quickSort(lo,p-1); quickSort(p+1,hi);`. (Hoare uses `[lo,p]` and `[p+1,hi]`.)

**Coding (reference solutions):**

1. Heapsort:
```cpp
void siftDown(std::vector<int>& a,int i,int n){
  while(true){ int l=2*i+1,r=2*i+2,m=i;
    if(l<n&&a[l]>a[m])m=l; if(r<n&&a[r]>a[m])m=r;
    if(m==i)break; std::swap(a[i],a[m]); i=m; } }
void heapSort(std::vector<int>& a){ int n=a.size();
  for(int i=n/2-1;i>=0;--i) siftDown(a,i,n);          // build heap O(n)
  for(int end=n-1;end>0;--end){ std::swap(a[0],a[end]); siftDown(a,0,end);} }
```
2. Hoare partition:
```cpp
int hoare(std::vector<int>& a,int lo,int hi){ int pivot=a[lo+(hi-lo)/2];
  int i=lo-1,j=hi+1;
  while(true){ do ++i; while(a[i]<pivot); do --j; while(a[j]>pivot);
    if(i>=j) return j; std::swap(a[i],a[j]); } }
// call: int p=hoare(a,lo,hi); qs(a,lo,p); qs(a,p+1,hi);
```
Hoare scans from both ends and swaps only genuine out-of-place pairs, doing ~3× fewer swaps than Lomuto (which swaps on every element `< pivot`).
3. First/last occurrence:
```cpp
int firstOcc(std::vector<int>& a,int x){
  int lo=0,hi=a.size(); while(lo<hi){int m=lo+(hi-lo)/2;
    if(a[m]<x)lo=m+1; else hi=m;} return (lo<(int)a.size()&&a[lo]==x)?lo:-1; }
int lastOcc(std::vector<int>& a,int x){
  int lo=0,hi=a.size(); while(lo<hi){int m=lo+(hi-lo)/2;
    if(a[m]<=x)lo=m+1; else hi=m;} return (lo>0&&a[lo-1]==x)?lo-1:-1; }
```
4. Bottom-up merge sort:
```cpp
void mergeSortBU(std::vector<int>& a){ int n=a.size(); std::vector<int> buf(n);
  for(int w=1;w<n;w*=2)
    for(int lo=0;lo<n;lo+=2*w){ int mid=std::min(lo+w,n), hi=std::min(lo+2*w,n);
      int i=lo,j=mid,k=lo;
      while(i<mid&&j<hi) buf[k++]=(a[j]<a[i])?a[j++]:a[i++];
      while(i<mid)buf[k++]=a[i++]; while(j<hi)buf[k++]=a[j++];
      for(int t=lo;t<hi;++t)a[t]=buf[t]; } }
```
5. LSD radix (base 256):
```cpp
void radixSort(std::vector<unsigned>& a){ std::vector<unsigned> out(a.size());
  for(int shift=0;shift<32;shift+=8){ int cnt[256]={0};
    for(unsigned x:a) cnt[(x>>shift)&0xFF]++;
    for(int i=1;i<256;++i) cnt[i]+=cnt[i-1];
    for(int i=a.size()-1;i>=0;--i){ unsigned d=(a[i]>>shift)&0xFF; out[--cnt[d]]=a[i]; }
    a.swap(out); } }
```
6. `std::sort(v.begin(),v.end(),[](auto&x,auto&y){ return x.size()!=y.size()? x.size()<y.size() : x<y; });`
7. Inversion count = merge sort where, when taking from the right half, add `(mid - i + 1)` to the count (all remaining left elements form inversions with the taken right element).
8. Two-pointer merge (same as the `merge` in Example 2, over two separate arrays).
9. Quickselect:
```cpp
int quickselect(std::vector<int> a,int k){ int lo=0,hi=a.size()-1;
  while(lo<hi){ int p=partition(a,lo,hi);       // Lomuto from Example 3
    if(p==k)return a[k]; else if(p<k)lo=p+1; else hi=p-1; } return a[lo]; }
```
10. Rotated search:
```cpp
int searchRotated(std::vector<int>& a,int t){ int lo=0,hi=a.size()-1;
  while(lo<=hi){ int m=lo+(hi-lo)/2; if(a[m]==t)return m;
    if(a[lo]<=a[m]){ if(a[lo]<=t&&t<a[m])hi=m-1; else lo=m+1; }
    else            { if(a[m]<t&&t<=a[hi])lo=m+1; else hi=m-1; } }
  return -1; }
```

**Advanced (sketches):**
1. Introsort: track `depthLimit = 2*floor(log2(n))`; in the recursive quicksort, when `depthLimit==0` call `heapSort` on `[lo,hi]`; when `hi-lo < 16` return and do a final insertion-sort pass. Output must match `std::sort`.
2. External sort: read `M` elements, sort, write a "run" file; repeat for all `N/M` runs; then k-way merge runs with a min-heap of (value, runIndex), always popping the global minimum and refilling from that run.
3. Median-of-medians: split into groups of 5, sort each (`O(1)` each), take the median of each group, recursively find the median of those medians → pivot guaranteeing a ≥30% split → `O(n)` worst case.
4. Merge k lists: push the head of each list into a min-heap keyed by value; pop the min, append to output, push that node's successor; repeat → `O(N log k)`.
5. Binary search on answer: `lo=max(elements)`, `hi=sum(elements)`; predicate `feasible(cap)` = "can split into ≤ m parts each with sum ≤ cap" (greedy `O(n)`); find the smallest feasible `cap` by binary search → `O(n log(sum))`.

---

## 18. Memory Tricks

- **"Bubbles rise, Selection picks, Insertion slides."** — the three quadratic sorts' core motions.
- **"Merge is Stable & Splits; Quick is Quick but Careless (unstable)."**
- **Introsort = "Quick, then Heap when deep, Insert when small."**
- **Binary search mid: "low plus half the gap"** → `lo + (hi-lo)/2` (never `(lo+hi)/2`).
- **lower_bound = "≥", upper_bound = ">"** → LOwer allows equal, UPper is strictly Up.
- **"Comparison sorts are stuck at n log n; counting/radix cheat by not comparing."**
- **Stability mnemonic: "MIB are stable"** — **M**erge, **I**nsertion, **B**ubble (and counting/radix). The rest (selection, quick, heap) are not.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Sorting imposes order so that later queries (especially binary search) become `O(log n)`. Comparison sorts are bounded below by `Ω(n log n)` (decision-tree argument). The quadratic sorts (bubble/selection/insertion) are simple; insertion sort is genuinely useful for small/nearly-sorted data. Merge sort is stable and `O(n log n)` always but needs `O(n)` memory; quicksort is in-place and fastest on average but `O(n²)` worst case (fixed by randomized/median pivots); heapsort is `O(n log n)` worst case in `O(1)` space but cache-unfriendly. `std::sort` is **introsort**, combining all three. Non-comparison sorts (counting/radix/bucket) beat `n log n` when keys are bounded. Binary search finds elements in `O(log n)` on sorted data; the boundary variants `lower_bound`/`upper_bound`/`equal_range` handle duplicates and insertion points, and "binary search on the answer" solves monotone-predicate optimization problems.

**Pointer-based recap:**
- → **Sort once, binary-search many** — the fundamental pairing.
- → **Comparison-sort lower bound:** `Ω(n log n)` (decision tree with `n!` leaves).
- → **Insertion sort:** `O(n²)` worst, `O(n)` nearly-sorted, stable — base case of introsort.
- → **Merge:** stable, `O(n log n)` always, `O(n)` space, best for lists/external sort.
- → **Quick:** in-place, fastest average, `O(n²)` worst — randomize the pivot.
- → **Heap:** `O(n log n)` worst, `O(1)` space, cache-unfriendly.
- → **`std::sort` = introsort** = quick → heap (deep) + insertion (small).
- → **Counting/radix/bucket:** linear time for bounded/structured keys; not general.
- → **Stability set = {merge, insertion, bubble, counting, radix}.**
- → **Binary search:** `mid = lo + (hi-lo)/2`; data must be sorted; pick one loop template.
- → **`lower_bound` = first `≥ x`; `upper_bound` = first `> x`; `equal_range` = the equal block.**
- → **`nth_element` (O(n)) for median/top-k; `partial_sort` (O(n log k)) for top-k sorted.**

---

## 20. Revision Notes + Cheat Sheet

```text
┌─────────────────────── SORTING & SEARCHING CHEAT SHEET ───────────────────────┐
│ PROPERTY MATRIX (best/avg/worst | space | stable | in-place)                   │
│  Bubble    O(n)/O(n²)/O(n²)   O(1)  stable   in-place  (adaptive w/ flag)       │
│  Selection O(n²)/O(n²)/O(n²)  O(1)  NO       in-place  (min swaps)              │
│  Insertion O(n)/O(n²)/O(n²)   O(1)  stable   in-place  (adaptive; small-n king) │
│  Merge     O(n log n) all     O(n)  stable   NO        (lists/external)         │
│  Quick     O(n logn)/../O(n²) O(logn) NO     in-place  (fastest avg)            │
│  Heap      O(n log n) all     O(1)  NO       in-place  (worst-case guarantee)   │
│  Counting  O(n+k)             O(n+k) stable  NO        (small int keys)         │
│  Radix     O(d(n+b))          O(n+b) stable  NO        (fixed-width keys)       │
│                                                                                │
│ std::sort = INTROSORT  = quicksort -> heapsort(deep) + insertion(small n)       │
│ Comparison-sort lower bound: Ω(n log n)  (decision tree, n! leaves)             │
│ Stable set: Merge, Insertion, Bubble, Counting, Radix                          │
│                                                                                │
│ BINARY SEARCH (sorted data only!)  mid = lo + (hi-lo)/2                         │
│   exact  [lo,hi] : while(lo<=hi){ ==? / <:lo=mid+1 / >:hi=mid-1 }               │
│   lower  [lo,hi) : while(lo<hi){ a[mid]<x ? lo=mid+1 : hi=mid } -> first >=x    │
│   upper  [lo,hi) : while(lo<hi){ a[mid]<=x? lo=mid+1 : hi=mid } -> first >x     │
│   count(x) = upper_bound - lower_bound                                          │
│                                                                                │
│ STL: sort, stable_sort, partial_sort(O(n log k)), nth_element(O(n)),            │
│      lower_bound, upper_bound, binary_search, equal_range, is_sorted            │
│ PICK: default->std::sort | stable needed->stable_sort | median/top-k->nth_elem  │
│       top-k sorted->partial_sort | bounded ints->counting/radix                 │
└────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *`std::sort`* = introsort (quick+heap+insertion), unstable, `O(n log n)`.
- *Stable + guaranteed `n log n`* = merge sort (needs `O(n)` mem).
- *Worst-case `n log n` + `O(1)` space* = heapsort.
- *Overflow-safe mid* = `lo + (hi - lo)/2`.
- *`lower_bound`* = first `≥ x`; *`upper_bound`* = first `> x`.
- *Beat `n log n`* only by not comparing (counting/radix), under key assumptions.

---

*End of Chapter 54. Next: [Chapter 55 — Recursion, Backtracking & Divide-and-Conquer](ch55-recursion-backtracking.md).*
