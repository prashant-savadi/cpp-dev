# Chapter 51 — Segment Trees & Fenwick (BIT) Trees

> **Frequency:** ⭐⭐ (Occasionally Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–35 min | **Importance:** 7/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 45 (Arrays), Ch 48 (Trees), Ch 59 (Bit Manipulation — for Fenwick), basic prefix sums

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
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

- Explain the **range-query + point-update** problem and why naive arrays (O(1) update / O(n) query) and prefix sums (O(n) update / O(1) query) are both inadequate when *both* operations are frequent.
- Build and query a **segment tree** for range sum / min / max in **O(log n)** per operation, and generalize to any associative operation.
- Implement **lazy propagation** for **range updates** in O(log n).
- Build and use a **Fenwick tree / Binary Indexed Tree (BIT)** for prefix sums with point updates in O(log n), and explain the `i & -i` lowbit trick.
- Compare segment trees vs Fenwick trees vs prefix sums and pick the right one instantly.
- Solve canonical problems: range sum/min queries, count of smaller elements after self, range assignment, and inversion counting.

---

## 2. Prerequisites

- **Chapter 45:** arrays and `std::vector`.
- **Chapter 48:** binary trees and O(log n) height intuition.
- **Chapter 59 — Bit Manipulation:** two's complement and `i & -i` (lowest set bit) for the Fenwick tree; we re-explain it here.
- **Prefix sums:** `pre[i] = a[0] + … + a[i-1]`, so `sum(l, r) = pre[r+1] − pre[l]`.

All structure-specific terms (segment node, lazy tag, lowbit) are defined here.

---

## 3. Intuition & Real-World Analogy

### The problem these solve

You have an array and must repeatedly answer **range queries** — "sum of elements from index l to r," "minimum in [l, r]" — *while the array also keeps changing* (point or range updates). Two obvious approaches each fail on one side:

| Approach | Range query | Update |
|----------|-------------|--------|
| Plain array (compute on demand) | O(n) | O(1) |
| Prefix-sum array | O(1) | **O(n)** (rebuild prefixes) |

When **both** queries and updates are frequent, you need something that makes *both* O(log n). Segment trees and Fenwick trees do exactly that.

### Analogy 1 — Nested budget summaries (segment tree)

Imagine a company where each department reports its total spend, each division sums its departments, and the CEO sees the grand total — a hierarchy of running totals. To answer "total spend of departments 3 through 9," you don't add nine numbers; you combine a few pre-summed blocks that exactly cover the range. When one department's spend changes, you only update the O(log n) summaries on the path from that department up to the CEO. That hierarchy of range summaries **is** a segment tree.

### Analogy 2 — An odometer of partial sums (Fenwick tree)

A Fenwick tree is a clever array where each slot stores the sum of a **specific power-of-two-sized block** ending at its index, chosen so that any prefix sum is assembled by hopping across a few blocks — and the hops are dictated by the binary representation of the index (strip off one set bit at a time). It's the same O(log n) power as a segment tree for sums, in far less code and memory, using bit tricks.

### Analogy 3 — Lazy propagation = "I'll tell my kids later"

When you add 5 to an entire range, instead of touching every leaf, a segment-tree node records "everyone below me owes +5" as a **lazy tag** and defers pushing it down until someone actually queries that subtree. Like a manager announcing a company-wide bonus by memo rather than visiting each employee — the update stays O(log n).

> **Why they exist:** they hit the sweet spot for **dynamic range queries** — logarithmic time for *both* updates and queries — which prefix sums (static) and plain arrays (slow one side) cannot.

---

## 4. Complete Explanation (Theory)

### 4.1 The segment tree

A **segment tree** over an array of size `n` is a binary tree where:
- Each **leaf** corresponds to one array element.
- Each **internal node** stores the **combined value** (sum/min/max/…) of the contiguous range covered by its two children.
- The **root** covers the whole array `[0, n−1]`.

The tree has O(n) nodes and height O(log n). It is usually stored in a flat array `tree[]` of size ~`4n` (a safe bound for the recursive layout), with node `1` as the root and children of node `v` at `2v` and `2v+1`.

**The operation must be associative** (and, for the standard layout, have an identity): sum, min, max, gcd, bitwise AND/OR, matrix product, etc. Associativity is what lets us pre-combine sub-ranges and merge partial results.

### 4.2 Build, query, update

- **Build:** recursively combine children bottom-up. O(n).
- **Point update** (`a[i] = v`): update the leaf, then re-combine each ancestor up to the root. O(log n).
- **Range query** (`[l, r]`): recurse from the root; a node whose range is fully inside `[l, r]` returns its stored value directly; a node fully outside returns the identity; a partially overlapping node recurses into both children and merges. Only O(log n) nodes are visited because the query range decomposes into O(log n) "canonical" segments.

### 4.3 Why range query is O(log n)

At each level of the tree, the query range `[l, r]` can "cut through" at most **two** nodes (one near the left boundary, one near the right). Interior nodes are either fully inside (returned wholesale) or fully outside (skipped). With O(log n) levels and ≤ 2 boundary nodes per level, total visited nodes are O(log n).

### 4.4 Lazy propagation (range updates)

To support **range updates** (e.g., "add x to all elements in [l, r]") in O(log n), we cannot touch every leaf. Instead each node holds a **lazy tag**: a pending update that applies to its whole subtree but hasn't been pushed to children yet.

- **Apply update to a node:** if the node's range is fully inside the update range, modify the node's aggregate and set/accumulate its lazy tag, then return (don't descend).
- **Push down:** before recursing into children (for a query or a partial update), first "push" the node's lazy tag to its children (apply it to them and set their tags), then clear the node's tag.

This defers work until it's actually needed, keeping every operation O(log n). Lazy propagation is essential for range-add / range-assign / range-min problems.

### 4.5 The Fenwick tree (Binary Indexed Tree / BIT)

A **Fenwick tree** supports **prefix sums with point updates**, both in O(log n), using a single array `bit[1..n]` (1-indexed) and the **lowbit** trick.

**Lowbit:** `lowbit(i) = i & (-i)` isolates the lowest set bit of `i` (thanks to two's complement, `-i = ~i + 1`). Example: `i = 12 = 1100₂`, `-i = …0100₂`, `i & -i = 0100₂ = 4`.

**Responsibility ranges:** `bit[i]` stores the sum of the array elements in the index range `(i − lowbit(i), i]` — i.e., a block of `lowbit(i)` elements ending at `i`.

- **prefixSum(i)** = sum of `a[1..i]`:
  ```
  s = 0; while (i > 0) { s += bit[i]; i -= lowbit(i); }   // strip lowest set bit each step
  ```
- **update(i, delta)** (add `delta` to `a[i]`):
  ```
  while (i <= n) { bit[i] += delta; i += lowbit(i); }     // climb to all covering blocks
  ```
- **rangeSum(l, r)** = `prefixSum(r) − prefixSum(l − 1)`.

Both loops run O(log n) times because adding/subtracting the lowbit changes O(log n) bits total.

A Fenwick tree is smaller (n ints, not 4n), faster by a constant factor, and shorter to code than a segment tree — but it natively supports only **invertible, prefix-decomposable** operations (sums, XOR; not min/max in general, because you can't subtract a min).

### 4.6 Segment tree vs Fenwick vs prefix sums

| Need | Best structure |
|------|----------------|
| Static array, range sum only | **Prefix sums** (O(1) query, O(n) build) |
| Point update + range **sum/XOR** | **Fenwick tree** (simplest, fastest, n memory) |
| Point update + range **min/max/gcd** | **Segment tree** (Fenwick can't subtract) |
| **Range** update + range query | **Segment tree with lazy propagation** |
| Range update + range sum only | Fenwick tree (two-BIT range trick) or lazy segment tree |

**Rule of thumb:** Fenwick for *sums with point updates* (shortest code); segment tree for *anything else* (min/max, range updates, custom merges). Prefix sums when the array never changes.

### 4.7 Complexity summary

| Operation | Segment tree | Fenwick (BIT) | Prefix sums |
|-----------|-------------|---------------|-------------|
| Build | O(n) | O(n) (or O(n log n) naive) | O(n) |
| Point update | O(log n) | O(log n) | O(n) |
| Range query | O(log n) | O(log n) (sum/XOR) | O(1) |
| Range update | O(log n) (lazy) | O(log n) (range trick) | O(n) |
| Memory | ~4n | n | n |
| Ops supported | any associative | invertible (sum/XOR) | static sum |

### 4.8 Variants (awareness)

- **Iterative (bottom-up) segment tree:** a shorter, cache-friendlier non-recursive form for point-update + range-query.
- **Persistent segment tree:** keeps every past version (functional updates) for "query the array as of time t" / kth-smallest-in-range.
- **2D Fenwick / 2D segment tree:** range queries over grids in O(log²n).
- **Merge-sort tree / wavelet tree:** answer "count of elements ≤ x in [l,r]" queries.
- **Sparse table:** O(1) *idempotent* range queries (min/max/gcd) on a **static** array (no updates), O(n log n) build.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Segment tree for range sum over [1,3,5,7,9,11]

```text
 array index:   0  1  2  3  4  5
 array value:   1  3  5  7  9 11

                       [0..5]=36
                      /          \
              [0..2]=9            [3..5]=27
              /      \            /       \
        [0..1]=4    [2..2]=5  [3..4]=16  [5..5]=11
        /   \                 /    \
    [0]=1  [1]=3          [3]=7  [4]=9

 query sum(1,4): combine [1..1]=3 + [2..2]=5 + [3..4]=16 = 24   (O(log n) nodes)
```

### 5.2 Point update propagation

```text
 update a[2] from 5 to 10 (delta +5): fix leaf, then every ancestor

        [0..5] 36→41
          /
   [0..2] 9→14
        \
      [2..2] 5→10   ← changed leaf
 Only the path leaf→root (O(log n) nodes) is updated.
```

### 5.3 Fenwick tree responsibility ranges (n = 8)

```text
 index i:  1    2    3    4    5    6    7    8
 lowbit :  1    2    1    4    1    2    1    8
 covers : (0,1](0,2](2,3](0,4](4,5](4,6](6,7](0,8]
          [1]  [1-2][3]  [1-4][5]  [5-6][7]  [1-8]

 bit[4] holds a[1]+a[2]+a[3]+a[4];  bit[6] holds a[5]+a[6];  bit[8] holds a[1..8].
```

### 5.4 prefixSum(7) hops (strip lowest set bit)

```text
 7 = 111₂
   s += bit[7]  (covers a[7]);        7 - lowbit(7=1) = 6
   s += bit[6]  (covers a[5..6]);     6 - lowbit(6=2) = 4
   s += bit[4]  (covers a[1..4]);     4 - lowbit(4=4) = 0  → stop
 total = a[7] + a[5..6] + a[1..4] = a[1..7]   (3 hops = O(log n))
```

### 5.5 update(5, +3) climb (add lowest set bit)

```text
 5 = 101₂
   bit[5] += 3;   5 + lowbit(5=1) = 6
   bit[6] += 3;   6 + lowbit(6=2) = 8
   bit[8] += 3;   8 + lowbit(8=8) = 16 > n(=8) → stop
 Updates every block that includes index 5.
```

### 5.6 Lazy propagation (range add +5 to [0,3])

```text
        [0..5]                       push tag down only when needed
        /     \
   [0..2]+? ← node [0..3] doesn't align, so we tag [0..2] fully (+5, lazy)
   ...        and recurse right into [3..3] leaf (+5)
 A queried subtree first PUSHES its pending +5 to children, then answers.
```

---

## 6. Syntax Reference

```cpp
// ---- Segment tree (range sum, point update), 1-indexed nodes ----
struct SegTree {
    int n;
    std::vector<long long> t;             // size 4n
    void build(const std::vector<int>& a, int v, int lo, int hi);
    long long query(int v, int lo, int hi, int l, int r);  // sum on [l,r]
    void update(int v, int lo, int hi, int pos, int val);  // a[pos] = val
};

// ---- Fenwick tree (prefix sum, point update), 1-indexed ----
struct Fenwick {
    int n;
    std::vector<long long> bit;           // size n+1, all 0
    explicit Fenwick(int n_) : n(n_), bit(n_ + 1, 0) {}
    void update(int i, long long delta) { for (; i <= n; i += i & -i) bit[i] += delta; }
    long long prefix(int i) const { long long s = 0; for (; i > 0; i -= i & -i) s += bit[i]; return s; }
    long long range(int l, int r) const { return prefix(r) - prefix(l - 1); }  // 1-indexed [l,r]
};

// lowbit trick: i & (-i)  → lowest set bit (uses two's complement)
```

The C++ standard library has **no** segment/Fenwick tree; you implement them. (`std::partial_sum` computes static prefix sums.)

---

## 7. Worked Examples (Copyable, Compilable)

> Compile all with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — Fenwick tree: prefix sums with point updates

```cpp
// fenwick.cpp
#include <iostream>
#include <vector>

struct Fenwick {
    int n;
    std::vector<long long> bit;
    explicit Fenwick(int n_) : n(n_), bit(n_ + 1, 0) {}
    void update(int i, long long delta) {           // add delta at index i (1-indexed)
        for (; i <= n; i += i & -i) bit[i] += delta;
    }
    long long prefix(int i) const {                 // sum a[1..i]
        long long s = 0;
        for (; i > 0; i -= i & -i) s += bit[i];
        return s;
    }
    long long range(int l, int r) const { return prefix(r) - prefix(l - 1); }
};

int main() {
    std::vector<int> a = {0, 1, 3, 5, 7, 9, 11};   // a[1..6], index 0 unused
    Fenwick fen(6);
    for (int i = 1; i <= 6; ++i) fen.update(i, a[i]);

    std::cout << "sum(1,6) = " << fen.range(1, 6) << '\n';   // 36
    std::cout << "sum(2,5) = " << fen.range(2, 5) << '\n';   // 3+5+7+9 = 24
    fen.update(3, 5);                                        // a[3] += 5 (5 -> 10)
    std::cout << "after a[3]+=5, sum(2,5) = " << fen.range(2, 5) << '\n';  // 29
    return 0;
}
```

Expected output:

```text
sum(1,6) = 36
sum(2,5) = 24
after a[3]+=5, sum(2,5) = 29
```

### Example 2 — Segment tree: range sum + point update

```cpp
// segtree_sum.cpp
#include <iostream>
#include <vector>

class SegTree {
    int n;
    std::vector<long long> t;
    void build(const std::vector<int>& a, int v, int lo, int hi) {
        if (lo == hi) { t[v] = a[lo]; return; }
        int mid = (lo + hi) / 2;
        build(a, 2*v, lo, mid);
        build(a, 2*v+1, mid+1, hi);
        t[v] = t[2*v] + t[2*v+1];
    }
    long long query(int v, int lo, int hi, int l, int r) const {
        if (r < lo || hi < l) return 0;             // fully outside → identity
        if (l <= lo && hi <= r) return t[v];        // fully inside → stored value
        int mid = (lo + hi) / 2;
        return query(2*v, lo, mid, l, r) + query(2*v+1, mid+1, hi, l, r);
    }
    void update(int v, int lo, int hi, int pos, int val) {
        if (lo == hi) { t[v] = val; return; }
        int mid = (lo + hi) / 2;
        if (pos <= mid) update(2*v, lo, mid, pos, val);
        else            update(2*v+1, mid+1, hi, pos, val);
        t[v] = t[2*v] + t[2*v+1];
    }
public:
    explicit SegTree(const std::vector<int>& a) : n((int)a.size()), t(4 * a.size(), 0) {
        build(a, 1, 0, n - 1);
    }
    long long query(int l, int r) const { return query(1, 0, n - 1, l, r); }
    void update(int pos, int val) { update(1, 0, n - 1, pos, val); }
};

int main() {
    std::vector<int> a = {1, 3, 5, 7, 9, 11};       // 0-indexed
    SegTree st(a);
    std::cout << "sum[1,3] = " << st.query(1, 3) << '\n';   // 3+5+7 = 15
    st.update(2, 10);                                       // a[2] = 10
    std::cout << "after a[2]=10, sum[1,3] = " << st.query(1, 3) << '\n';  // 3+10+7 = 20
    std::cout << "sum[0,5] = " << st.query(0, 5) << '\n';   // 1+3+10+7+9+11 = 41
    return 0;
}
```

Expected output:

```text
sum[1,3] = 15
after a[2]=10, sum[1,3] = 20
sum[0,5] = 41
```

### Example 3 — Segment tree for range minimum

```cpp
// segtree_min.cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>

class MinSeg {
    int n;
    std::vector<int> t;
    void build(const std::vector<int>& a, int v, int lo, int hi) {
        if (lo == hi) { t[v] = a[lo]; return; }
        int mid = (lo + hi) / 2;
        build(a, 2*v, lo, mid); build(a, 2*v+1, mid+1, hi);
        t[v] = std::min(t[2*v], t[2*v+1]);
    }
    int query(int v, int lo, int hi, int l, int r) const {
        if (r < lo || hi < l) return INT_MAX;        // identity for min
        if (l <= lo && hi <= r) return t[v];
        int mid = (lo + hi) / 2;
        return std::min(query(2*v, lo, mid, l, r), query(2*v+1, mid+1, hi, l, r));
    }
    void update(int v, int lo, int hi, int pos, int val) {
        if (lo == hi) { t[v] = val; return; }
        int mid = (lo + hi) / 2;
        if (pos <= mid) update(2*v, lo, mid, pos, val); else update(2*v+1, mid+1, hi, pos, val);
        t[v] = std::min(t[2*v], t[2*v+1]);
    }
public:
    explicit MinSeg(const std::vector<int>& a) : n((int)a.size()), t(4*a.size(), INT_MAX) {
        build(a, 1, 0, n-1);
    }
    int query(int l, int r) const { return query(1, 0, n-1, l, r); }
    void update(int pos, int val) { update(1, 0, n-1, pos, val); }
};

int main() {
    std::vector<int> a = {5, 2, 8, 1, 9, 3};
    MinSeg st(a);
    std::cout << "min[0,5] = " << st.query(0, 5) << '\n';   // 1
    std::cout << "min[0,2] = " << st.query(0, 2) << '\n';   // 2
    st.update(3, 10);                                       // remove the 1
    std::cout << "after a[3]=10, min[0,5] = " << st.query(0, 5) << '\n';  // 2
    return 0;
}
```

Expected output:

```text
min[0,5] = 1
min[0,2] = 2
after a[3]=10, min[0,5] = 2
```

### Example 4 — Segment tree with lazy propagation (range add + range sum)

```cpp
// segtree_lazy.cpp
#include <iostream>
#include <vector>

class LazySeg {
    int n;
    std::vector<long long> t, lazy;
    void push(int v, int lo, int hi) {
        if (lazy[v] != 0) {
            int mid = (lo + hi) / 2;
            apply(2*v, lo, mid, lazy[v]);
            apply(2*v+1, mid+1, hi, lazy[v]);
            lazy[v] = 0;
        }
    }
    void apply(int v, int lo, int hi, long long add) {
        t[v] += (long long)(hi - lo + 1) * add;   // sum over the covered length
        lazy[v] += add;
    }
    void update(int v, int lo, int hi, int l, int r, long long add) {
        if (r < lo || hi < l) return;
        if (l <= lo && hi <= r) { apply(v, lo, hi, add); return; }
        push(v, lo, hi);
        int mid = (lo + hi) / 2;
        update(2*v, lo, mid, l, r, add);
        update(2*v+1, mid+1, hi, l, r, add);
        t[v] = t[2*v] + t[2*v+1];
    }
    long long query(int v, int lo, int hi, int l, int r) {
        if (r < lo || hi < l) return 0;
        if (l <= lo && hi <= r) return t[v];
        push(v, lo, hi);
        int mid = (lo + hi) / 2;
        return query(2*v, lo, mid, l, r) + query(2*v+1, mid+1, hi, l, r);
    }
public:
    explicit LazySeg(int n_) : n(n_), t(4*n_, 0), lazy(4*n_, 0) {}
    void rangeAdd(int l, int r, long long add) { update(1, 0, n-1, l, r, add); }
    long long rangeSum(int l, int r) { return query(1, 0, n-1, l, r); }
};

int main() {
    LazySeg st(6);                       // all zeros, indices 0..5
    st.rangeAdd(0, 3, 5);                // add 5 to [0..3]
    st.rangeAdd(2, 5, 3);                // add 3 to [2..5]
    std::cout << "sum[0,5] = " << st.rangeSum(0, 5) << '\n';   // 4*5 + 4*3 = 32
    std::cout << "sum[2,3] = " << st.rangeSum(2, 3) << '\n';   // (5+3)*2 = 16
    std::cout << "sum[0,0] = " << st.rangeSum(0, 0) << '\n';   // 5
    return 0;
}
```

Expected output:

```text
sum[0,5] = 32
sum[2,3] = 16
sum[0,0] = 5
```

### Example 5 — Count of smaller numbers after self (Fenwick over ranks)

```cpp
// count_smaller.cpp
#include <iostream>
#include <vector>
#include <algorithm>

struct Fenwick {
    int n; std::vector<int> bit;
    explicit Fenwick(int n_) : n(n_), bit(n_ + 1, 0) {}
    void update(int i, int d) { for (; i <= n; i += i & -i) bit[i] += d; }
    int prefix(int i) const { int s = 0; for (; i > 0; i -= i & -i) s += bit[i]; return s; }
};

std::vector<int> countSmallerAfter(const std::vector<int>& a) {
    // Coordinate-compress values into ranks 1..m
    std::vector<int> sorted(a.begin(), a.end());
    std::sort(sorted.begin(), sorted.end());
    sorted.erase(std::unique(sorted.begin(), sorted.end()), sorted.end());
    auto rank = [&](int x){ return int(std::lower_bound(sorted.begin(), sorted.end(), x)
                                       - sorted.begin()) + 1; };
    Fenwick fen((int)sorted.size());
    std::vector<int> res(a.size());
    for (int i = (int)a.size() - 1; i >= 0; --i) {   // scan right to left
        int r = rank(a[i]);
        res[i] = fen.prefix(r - 1);                  // count already-seen values < a[i]
        fen.update(r, 1);
    }
    return res;
}

int main() {
    std::vector<int> a = {5, 2, 6, 1};
    for (int x : countSmallerAfter(a)) std::cout << x << ' ';  // 2 1 1 0
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
2 1 1 0 
```

---

## 8. Step-by-Step Walkthrough

**Part A — Trace `Fenwick prefix(6)`** on `bit` built from `a[1..6] = [1,3,5,7,9,11]` (Example 1).

Recall `bit[i]` covers `(i − lowbit(i), i]`. After building, `bit[6] = a[5]+a[6] = 20`, `bit[4] = a[1..4] = 16`.

`prefix(6)`:
1. `i = 6`: `s += bit[6] = 20`. `lowbit(6) = 6 & -6 = 2`. `i = 6 − 2 = 4`.
2. `i = 4`: `s += bit[4] = 16` → `s = 36`. `lowbit(4) = 4`. `i = 4 − 4 = 0`.
3. `i = 0`: stop. Return `36 = 1+3+5+7+9+11`. ✓ Two hops = O(log n).

**Part B — Trace `Fenwick update(3, +5)`:**
1. `i = 3`: `bit[3] += 5`. `lowbit(3) = 1`. `i = 3 + 1 = 4`.
2. `i = 4`: `bit[4] += 5`. `lowbit(4) = 4`. `i = 4 + 4 = 8`.
3. `i = 8 > n(6)`: stop.

So `bit[3]` and `bit[4]` (the blocks that include index 3) each gain +5. Now `range(2,5) = prefix(5) − prefix(1) = 34 − 1 = 33`? Let's verify with the example: originally `sum(2,5) = 24`; after `a[3] += 5`, `a[3]` goes 5→10 so the sum rises by 5 → **29**, matching the program. (My arithmetic sketch above just illustrates which cells change.)

**Part C — Trace segment-tree `query(1, 3)`** on `a = [1,3,5,7,9,11]` (Example 2), root covers `[0,5]`.

1. Node `[0,5]`: partial overlap with `[1,3]` → push into children.
2. Left `[0,2]`: partial → children.
   - `[0,1]`: partial → children. `[0,0]` fully outside `[1,3]`? `0 < 1` yes → return 0. `[1,1]` fully inside → return `a[1]=3`.
   - `[2,2]` fully inside → return `a[2]=5`.
   - `[0,2]` returns 0+3+5 = 8.
3. Right `[3,5]`: partial → children. `[3,4]`: partial → `[3,3]` fully inside → 7; `[4,4]` fully outside (`4 > 3`) → 0 → returns 7. `[5,5]` fully outside → 0. `[3,5]` returns 7.
4. Root returns 8 + 7 = **15** = 3+5+7. ✓ Only O(log n) nodes contributed; boundary nodes split, interior nodes returned wholesale.

**Part D — Why lazy keeps range-add O(log n)** (Example 4). `rangeAdd(0,3,5)` recurses from the root; when it reaches a node whose range lies **entirely** within `[0,3]`, it calls `apply` (updates that node's sum by `length×5` and stores `+5` in its lazy tag) and **returns without touching children**. Only O(log n) such maximal covering nodes exist (the canonical decomposition of `[0,3]`), so the update touches O(log n) nodes. A later query into that region first `push`es the pending `+5` down one level before reading, so correctness is preserved while work stays logarithmic and deferred.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Storage | C arrays + manual sizing | `std::vector` (RAII, `4*n` sized) |
| lowbit | `i & (-i)` (same) | same; can `std::countr_zero`/`std::bit_floor` (C++20 `<bit>`) for bit ops |
| Prefix sums (static) | manual loop | `std::partial_sum` / `std::inclusive_scan` (C++17) |
| Build init | manual loops | list-init, range constructors |
| Recursion helpers | free functions | member functions / lambdas |
| Integer overflow | easy to hit with `int` | use `long long`/`std::int64_t`; `[[nodiscard]]` on query |

Modern static prefix sums for comparison:

```cpp
#include <numeric>
#include <vector>
std::vector<int> a = {1,3,5,7};
std::vector<int> pre(a.size()+1, 0);
std::inclusive_scan(a.begin(), a.end(), pre.begin()+1);  // pre = {0,1,4,9,16}
int sum_l_r = pre[r+1] - pre[l];                          // O(1) static range sum
```

C++20 `<bit>` utilities (useful around Fenwick/bit logic):

```cpp
#include <bit>
int lb = x & -x;                 // classic lowbit
int tz = std::countr_zero(4u);   // 2  (trailing zeros)
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Built-in seg/Fenwick | none | none | none | none | none |
| Static prefix sums | `partial_sum`/`inclusive_scan` | manual | streams / manual | `iter().scan()` | `itertools.accumulate` |
| Typical use | competitive/eng | manual | competitive | competitive | competitive (slow; use arrays) |
| lowbit idiom | `i & -i` | `i & -i` | `i & -i` | `i & i.wrapping_neg()` | `i & -i` |
| Big-int safety | `long long` needed | `long long` | `long`/`BigInteger` | `i64`/`i128` | arbitrary precision (no overflow) |

**Notes:** none of the standard libraries ship a segment/Fenwick tree — they're hand-rolled everywhere, most commonly in competitive programming and in specialized engineering (databases' range aggregates, time-series). Python has no fixed-width overflow (its ints are arbitrary precision), which removes a common C++/Java/Rust bug but makes Python far slower for these tight loops. Rust must use `wrapping_neg()` for `-i` on unsigned types to get the lowbit.

---

## 11. Compiler Behavior & Memory Implications

- **Segment tree memory ≈ 4n** elements. The `4n` bound is a safe upper bound for the recursive `[2v, 2v+1]` layout when `n` isn't a power of two (an exact tight tree needs `2·next_pow2(n)`; `4n` avoids off-by-one). Using `long long` doubles the bytes vs `int` — necessary to avoid overflow on summed ranges.
- **Fenwick memory = n+1** ints — 4× smaller than a segment tree and contiguous, so it is markedly **more cache-friendly** and has a smaller constant factor. This is why Fenwick is preferred whenever it suffices (sums/XOR).
- **Recursion vs iteration.** The recursive segment tree makes O(log n) calls per op; the **iterative bottom-up** variant avoids call overhead and stack usage and is cache-friendlier — a common competitive optimization.
- **`i & -i` on signed `int`.** Relies on two's-complement negation (guaranteed for `int` in C++20; effectively universal). For very large `n`, ensure the index type is wide enough; watch signed-overflow UB near `INT_MIN` (not an issue for positive Fenwick indices).
- **Overflow.** Summing a range of large values overflows `int` silently; use `long long`/`int64_t` for the aggregates. Interviewers probe this.
- **Branch prediction.** Segment-tree queries have data-dependent branches (inside/outside/partial); the iterative Fenwick loop is branch-light, another reason for its speed.

---

## 12. Performance Considerations

- **Choose Fenwick for sum/XOR with point updates** — smallest memory, best constant factor, least code.
- **Use a segment tree for min/max/gcd or custom associative merges**, and **lazy propagation** for range updates.
- **Static array? Use prefix sums / sparse table** — O(1) queries, no per-op logarithm.
- **Prefer the iterative segment tree** in hot paths (no recursion overhead, better locality) when you only need point-update + range-query.
- **Coordinate-compress** large/sparse value ranges into `1..m` before indexing a Fenwick/segment tree (as in Example 5) to bound memory.
- **Sparse table** beats both for **static idempotent** range min/max: O(1) query after O(n log n) build.
- **Batch builds** in O(n) (bottom-up), never by n point-updates (O(n log n)).
- **2D structures** cost O(log²n) per op and O(n²)-ish memory — use only when truly needed.

---

## 13. Common Mistakes

- **Integer overflow** in sums — use `long long`/`int64_t` for aggregates, not `int`.
- **`4n` sizing error** — a segment tree array smaller than `4n` can index out of bounds for non-power-of-two `n`.
- **Off-by-one indexing** — Fenwick is 1-indexed (index 0 unused); mixing with 0-indexed arrays causes subtle bugs.
- **Using a Fenwick for min/max** naively — you cannot "subtract" a min, so prefix-min with point *decreases* works but point *increases* need a segment tree (or a special BIT).
- **Forgetting to push lazy tags** before recursing into children — yields stale query results.
- **Applying a lazy tag without scaling by range length** for sums (`t[v] += len * add`, not just `+= add`).
- **Wrong identity** in the query base case — 0 for sum, `+∞` for min, `−∞` for max, all-ones for AND, etc.
- **Assuming the operation is associative when it isn't** (e.g., subtraction) — segment trees require associativity.
- **`i & -i` on unsigned in other languages** without wrapping negation.
- **Rebuilding the whole tree on each update** instead of updating the O(log n) path.

---

## 14. Best Practices & Coding Standards

- **Pick the simplest tool:** prefix sums (static) → Fenwick (point update, sum) → segment tree (everything else) → lazy segment tree (range update).
- **Use `long long`/`int64_t`** for aggregates by default in these structures.
- **Size segment-tree arrays as `4n`** (or `2·next_pow2(n)` if you compute it precisely).
- **Keep Fenwick 1-indexed** and document the convention; convert at the boundary.
- **Encapsulate** the tree in a class with clear `update`/`query` methods; keep the recursion helpers private.
- **Define the identity element explicitly** and match it to the merge operation.
- **For range updates, always `push` before descending** and scale lazy tags correctly.
- **Coordinate-compress** before indexing when values are large/sparse.
- **Prefer iterative implementations** in performance-critical code; recursive for clarity.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Support range sum queries with point updates efficiently." — Fenwick or segment tree; explain why prefix sums fail under updates.
- "Range minimum query with updates." — segment tree (Fenwick can't do general min with updates).
- "Range update + range query." — segment tree with **lazy propagation**.
- "Explain the Fenwick `i & -i` trick." — lowbit, responsibility ranges, O(log n) hops.
- "Count of smaller elements to the right / count inversions." — Fenwick over compressed ranks.
- "Segment tree vs Fenwick vs prefix sums — when each?" — the decision table.
- "Why `long long`?" — overflow on summed ranges.

*(These appear more in competitive-programming-flavored interviews and at quant/HFT and systems firms than in standard product-company loops, hence the ⭐⭐ frequency — but they're strong differentiators.)*

**Real industry usage:**

- **Databases / analytics:** range aggregates (sum/min/max over time windows), materialized aggregate indexes; segment-tree-like structures underlie some interval and range-aggregate engines.
- **Time-series & monitoring:** rolling range statistics over updatable series.
- **Computational geometry:** sweep-line algorithms use segment trees for interval coverage/stabbing.
- **Competitive programming / quant research:** ubiquitous for dynamic range queries; Fenwick for inversion counts, order statistics.
- **Graphics / games:** range queries over spatial buckets, LODs.

---

## 16. FAQs

**Q: When do I use a Fenwick tree vs a segment tree?**
A: Fenwick for **prefix/range sums (or XOR) with point updates** — less memory, less code, faster constant. Segment tree for **min/max/gcd/custom merges** or **range updates** (with lazy propagation), which Fenwick can't do generally.

**Q: Why can't a Fenwick tree do range min with updates?**
A: Prefix decomposition for sums works because sums are **invertible** (`range = prefix(r) − prefix(l−1)`). Min has no inverse (you can't "un-min"), so you can't subtract one prefix-min from another. Segment trees don't rely on inversion.

**Q: What does `i & -i` compute?**
A: The **lowest set bit** of `i` (via two's complement `-i = ~i + 1`). It's the size of the block `bit[i]` is responsible for, and it drives the O(log n) update/query hops.

**Q: Why size the segment tree array `4n`?**
A: The recursive `2v/2v+1` node layout can index up to nearly `4n` for non-power-of-two `n`; `4n` is a safe over-allocation. A tight tree needs `2·next_pow2(n)`.

**Q: What is lazy propagation for?**
A: To support **range updates** in O(log n) by storing a pending update ("lazy tag") on a node and pushing it to children only when needed, instead of touching every leaf.

**Q: Do I always need `long long`?**
A: For **sum** aggregates over many/large values, yes — `int` overflows silently. Min/max may be fine with `int`, but summed ranges should use 64-bit.

**Q: Prefix sums vs Fenwick?**
A: Prefix sums give O(1) queries but O(n) updates (static). Fenwick gives O(log n) for both — use it when the array changes.

**Q: Is there a standard-library segment/Fenwick tree in C++?**
A: No. You implement them. Use `std::inclusive_scan`/`partial_sum` for static prefix sums.

**Q: What's a sparse table and when is it better?**
A: For **static** arrays and **idempotent** ops (min/max/gcd), a sparse table answers queries in **O(1)** after O(n log n) build — faster than a segment tree, but it can't handle updates.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. Prefix sums give range query / update of:
   A) O(1)/O(1) B) O(1)/O(n) C) O(n)/O(1) D) O(log n)/O(log n)
2. A segment tree gives range query and point update in:
   A) O(1) B) O(log n) C) O(n) D) O(√n)
3. A Fenwick tree natively supports:
   A) range min B) prefix sums with point updates C) sorting D) range gcd
4. `i & -i` returns:
   A) the highest set bit B) the lowest set bit C) i/2 D) parity
5. Segment tree array is sized about:
   A) n B) 2n C) 4n D) n log n
6. Fenwick tree memory is:
   A) 4n B) n+1 C) 2n D) n log n
7. Lazy propagation enables:
   A) range updates in O(log n) B) O(1) queries C) sorting D) hashing
8. The operation in a segment tree must be:
   A) commutative only B) associative C) invertible D) idempotent
9. Fenwick can't do range min with updates because min is not:
   A) associative B) invertible C) commutative D) defined
10. Building a segment tree is:
    A) O(n) B) O(n log n) C) O(log n) D) O(n²)
11. Fenwick prefix(i) loop uses:
    A) i += lowbit B) i -= lowbit C) i *= 2 D) i /= 2
12. Fenwick update(i) loop uses:
    A) i += lowbit B) i -= lowbit C) i /= 2 D) i ^= 1
13. Identity for a min segment tree query is:
    A) 0 B) +∞ C) −∞ D) 1
14. Sparse table answers static min queries in:
    A) O(log n) B) O(1) C) O(n) D) O(√n)
15. For range update + range sum, best is:
    A) prefix sums B) lazy segment tree C) plain array D) hash map
16. Counting inversions is done with:
    A) a stack B) a Fenwick tree over ranks C) a heap D) a trie
17. Which needs 64-bit aggregates most?
    A) range min B) range sum of large values C) range gcd D) parity
18. Coordinate compression maps values to:
    A) hashes B) ranks 1..m C) primes D) bits
19. Which is fastest for a STATIC range sum?
    A) segment tree B) Fenwick C) prefix sums D) BST
20. Node v's children in a segment tree are at:
    A) v-1, v+1 B) 2v, 2v+1 C) v/2 D) v², v²+1

### 17.2 Output Prediction (10)

Assume `a = [1,3,5,7,9,11]` (0-indexed) unless noted.

1. Segment-tree `sum(0,5)` → ?
2. Segment-tree `sum(2,4)` → ?
3. After `update(0, 10)`, `sum(0,2)` → ?
4. Min segment tree of `[5,2,8,1,9,3]`, `min(0,3)` → ?
5. Min segment tree, `min(4,5)` → ?
6. Fenwick over `a[1..6]=[1,3,5,7,9,11]`, `prefix(4)` → ?
7. Fenwick `range(3,5)` → ?
8. `lowbit(12)` → ?
9. `lowbit(6)` → ?
10. Lazy seg (all zero, size 6): `rangeAdd(1,4,2)` then `rangeSum(0,5)` → ?

### 17.3 Debugging (10)

1. `int` segment-tree sums overflow on large inputs. Fix?
2. `std::vector<long long> t(2*n)` sized `2n` crashes for n=6. Fix?
3. Fenwick uses index 0; `prefix(0)` loops forever / wrong. Fix?
4. Range query returns wrong values because the "fully outside" base returns 0 for a **min** tree. Fix?
5. Lazy tree returns stale sums; you never call `push`. Fix?
6. Lazy `apply` does `t[v] += add` (not `len*add`) for a sum tree. Fix?
7. Fenwick `update` uses `i -= i & -i` (wrong direction). Symptom & fix?
8. Trying to use a Fenwick for range max with point updates gives wrong answers. Why & alternative?
9. Coordinate compression forgets to `unique`, so ranks skip. Fix?
10. Segment tree built with `build(a,1,0,n)` (hi=n) over-runs. Fix?

### 17.4 Coding (10)

1. Implement a Fenwick tree (`update`, `prefix`, `range`).
2. Implement a segment tree for range sum + point update.
3. Implement a segment tree for range min + point update.
4. Implement lazy propagation for range-add + range-sum.
5. Count inversions in an array using a Fenwick tree over ranks.
6. Count of smaller numbers after self (Example 5 — reimplement).
7. Range assignment (set [l,r] = v) + range sum with lazy propagation.
8. Range sum with **range updates** using two Fenwick trees (the range-update/range-query BIT trick).
9. Build a sparse table for static range minimum in O(1) query.
10. Given point updates and range-max queries, implement a segment tree for max.

### 17.5 Advanced Coding (5)

1. Implement an **iterative (bottom-up) segment tree** for point-update + range-query and benchmark vs the recursive version.
2. Implement a **persistent segment tree** supporting "query the array as it was after the k-th update."
3. Implement a **2D Fenwick tree** for point update + rectangle sum on a grid.
4. Implement a **segment tree beats** structure supporting range-min-assign (`a[i]=min(a[i],x)`) and range sum (advanced).
5. Implement a **merge-sort tree** to answer "how many elements in [l,r] are ≤ x" in O(log²n).

### 17.6 Scenario-Based & Company Questions

1. **(Quant/HFT-style)** "Maintain a rolling range-sum and range-max over a live price series with frequent point updates. Which structures?" *(Fenwick for sum, segment tree for max.)*
2. **(Google-style)** "Given many `add x to [l,r]` operations and `sum [l,r]` queries interleaved, design an O(log n) solution." *(Lazy segment tree or two-BIT range trick.)*
3. **(Competitive-style)** "Count inversions in a stream of a million integers." *(Fenwick over compressed ranks, O(n log n).)*
4. **(Analytics-style)** "Time-series service: query the min value in any time window with occasional corrections." *(Segment tree with point updates; sparse table if static.)*
5. **(Systems-style)** "Why not just use prefix sums?" *(They're O(n) to update; fine only for static data.)*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑C, 6‑B, 7‑A, 8‑B, 9‑B, 10‑A, 11‑B, 12‑A, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑C, 20‑B.

**Output Prediction:**
1. `36`.
2. `5+7+9 = 21`.
3. `10+3+5 = 18`.
4. `1`.
5. `min(9,3) = 3`.
6. `1+3+5+7 = 16`.
7. `5+7+9 = 21`.
8. `lowbit(12=1100₂) = 4`.
9. `lowbit(6=110₂) = 2`.
10. `rangeAdd(1,4,2)` adds 2 to 4 elements → `rangeSum(0,5) = 8`.

**Debugging:**
1. Use `long long`/`int64_t` for the tree aggregates.
2. Size `4*n` (or `2*next_pow2(n)`); `2n` is too small for non-power-of-two n.
3. Fenwick is 1-indexed; `prefix(0)` should return 0 immediately (loop `while(i>0)`), and never store at index 0.
4. Return the correct identity: `INT_MAX` for min (not 0).
5. Call `push(v,lo,hi)` before recursing into children in both query and partial update.
6. For a sum tree, `apply` must add `(hi-lo+1)*add` to `t[v]` and accumulate `add` into `lazy[v]`.
7. `update` must climb with `i += i & -i`; using `-=` corrupts the tree. Symptom: prefix sums wrong after updates.
8. Fenwick can't subtract a max; for range max with point updates use a **segment tree** (or a specialized max-BIT that only supports prefix-max with increasing updates).
9. After sorting, `erase(unique(...))` to dedupe so ranks are contiguous `1..m`.
10. Build over `[0, n-1]`; passing `hi=n` reads out of bounds.

**Coding (reference sketches):**
1. See Example 1.
2. See Example 2.
3. See Example 3.
4. See Example 4.
5. Scan left→right; for each `a[i]`, inversions += (count of already-inserted values with rank > rank(a[i])) = `i_seen − prefix(rank)`; then `update(rank, 1)`. (Or scan right→left counting smaller, summing.)
6. See Example 5.
7. Range assign lazy: store an "assigned value" tag (with a sentinel "no tag"); `apply` sets `t[v] = len*val`, tag = val; `push` propagates the assignment.
8. Two BITs `B1`, `B2`: range-add(l,r,x) does `B1.update(l,x); B1.update(r+1,-x); B2.update(l,x*(l-1)); B2.update(r+1,-x*r)`; prefix(i) = `B1.prefix(i)*i − B2.prefix(i)`.
9. Sparse table: `sp[k][i] = min(sp[k-1][i], sp[k-1][i+2^(k-1)])`; query `[l,r]`: `k=log2(r-l+1); min(sp[k][l], sp[k][r-2^k+1])`.
10. Max segment tree: identical to Example 3 with `std::max` and identity `INT_MIN`.

**Advanced (sketches):**
1. Iterative seg tree: store leaves at `t[n..2n-1]`; build with `for(i=n-1;i>0;--i) t[i]=op(t[2i],t[2i+1])`; point update walks up; range query walks `l+=n, r+=n` inward combining boundary nodes.
2. Persistent: each update creates O(log n) new nodes on the path, sharing the rest; keep an array of roots (one per version).
3. 2D Fenwick: `update(x,y)` nested lowbit loops on both dims; `sum(x,y)` likewise; rectangle sum via inclusion-exclusion of 4 prefix rectangles.
4. Segment tree beats: track max, second-max, and count of max per node; range-min-assign recurses only where it changes the max; amortized O(log²n).
5. Merge-sort tree: each node stores its range's sorted values; query counts ≤ x via binary search in the O(log n) covering nodes → O(log²n).

---

## 18. Memory Tricks

- **"Prefix sums: fast read, slow write. Fenwick/Segment: both O(log n)."**
- **"Fenwick = sums (invertible); Segment = anything (associative)."**
- **"`i & -i` = lowest set bit."** query strips it (`i -= lowbit`), update adds it (`i += lowbit`).
- **"Segment array = 4n; Fenwick array = n+1 (1-indexed)."**
- **"Lazy = 'tell the kids later'"** — range updates in O(log n).
- **"Fully inside → return; fully outside → identity; partial → recurse."**
- **"long long or lose"** — sums overflow `int`.
- **"Can't un-min"** — that's why Fenwick can't do range min with updates.

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** When you must answer **range queries** on an array that **keeps changing**, plain arrays (O(1) update, O(n) query) and prefix sums (O(1) query, O(n) update) each fail on one side; segment trees and Fenwick trees make **both** operations O(log n). A **segment tree** is a binary tree of range aggregates: leaves are elements, internal nodes hold the combined value (sum/min/max/any associative op) of their children, stored in a ~`4n` array. Point updates fix the O(log n) nodes on the leaf-to-root path; range queries decompose the range into O(log n) canonical nodes (fully-inside nodes return their value, fully-outside return the identity, partial nodes recurse). **Lazy propagation** adds range updates in O(log n) by tagging a node with a pending update and pushing it to children only when needed. A **Fenwick tree (BIT)** is a compact `n+1` array that answers prefix sums with point updates in O(log n) via the `i & -i` lowbit trick — each `bit[i]` stores a power-of-two block ending at `i`; queries strip the lowbit, updates add it. Fenwick is smaller, faster, and shorter but works only for **invertible** operations (sums/XOR); use a **segment tree** for min/max/gcd or range updates, **prefix sums/sparse tables** for static data. These structures power dynamic range aggregates in databases, time-series/monitoring, computational geometry, and inversion-counting.

**Pointer-based recap:**
- → **Problem:** dynamic range queries — need O(log n) for *both* query and update.
- → **Segment tree:** binary tree of range aggregates; `~4n` array; children at `2v, 2v+1`.
- → **Query:** fully-inside → return; fully-outside → identity; partial → recurse (O(log n) nodes).
- → **Point update:** fix leaf + ancestors (O(log n)).
- → **Lazy propagation:** pending tag pushed down on demand → **range updates** O(log n).
- → **Operation must be associative** (sum/min/max/gcd/…); segment trees don't need inversion.
- → **Fenwick (BIT):** `n+1` array; `bit[i]` covers `(i−lowbit(i), i]`; **`lowbit = i & -i`**.
- → **prefix:** `i -= lowbit`; **update:** `i += lowbit`; both O(log n).
- → **Fenwick only for invertible ops** (sums/XOR); can't do general range min/max with updates.
- → **Pick:** prefix sums (static) → Fenwick (sum + point update) → segment tree (min/max/custom) → lazy segment tree (range update).
- → Use **`long long`** for sums; size segment array **`4n`**; Fenwick is **1-indexed**.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── SEGMENT TREE & FENWICK (BIT) CHEAT SHEET ────────────────┐
│ WHY: dynamic range queries → O(log n) for BOTH query and update          │
│   (prefix sums = O(1) query but O(n) update, static only)                │
│                                                                          │
│ SEGMENT TREE (array ~4n, node v → children 2v, 2v+1):                     │
│   build O(n); point update O(log n); range query O(log n)                │
│   query: fully-in → return t[v]; fully-out → identity; partial → recurse │
│   ANY ASSOCIATIVE op (sum/min/max/gcd/…). identity: 0(sum) +∞(min) -∞(max)│
│   LAZY PROPAGATION → range updates O(log n) (tag node, push down on need) │
│     sum apply: t[v] += (hi-lo+1)*add; lazy[v] += add                     │
│                                                                          │
│ FENWICK / BIT (array n+1, 1-indexed):  lowbit = i & -i                    │
│   update(i,d): for(; i<=n; i += i&-i) bit[i]+=d;                          │
│   prefix(i)  : for(s=0; i>0; i -= i&-i) s+=bit[i]; return s;              │
│   range(l,r) = prefix(r) - prefix(l-1)                                    │
│   ONLY invertible ops (sum/XOR) — can't do general min/max with updates  │
│                                                                          │
│ PICK: static sum → prefix sums / sparse table(min,O(1))                   │
│       point update + sum → FENWICK (smallest, fastest)                    │
│       min/max/gcd or custom → SEGMENT TREE                                │
│       range update + range query → LAZY SEGMENT TREE                      │
│ GOTCHAS: use long long (overflow); seg array = 4n; Fenwick 1-indexed;     │
│          coordinate-compress large values; correct identity element      │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Segment/Fenwick* = O(log n) range query **and** update.
- *Fenwick* = sums/XOR (invertible), `n+1` array, `i & -i` lowbit.
- *Segment tree* = any associative op, `4n` array, lazy for range updates.
- *prefix strips lowbit* (`i -= i&-i`); *update adds it* (`i += i&-i`).
- *Lazy propagation* = O(log n) range updates.
- *Prefix sums* = static only (O(n) update).
- *Use `long long`* for summed ranges.

---

*End of Chapter 51. Next: [Chapter 52 — Graphs & Union-Find (DSU)](ch52-graphs-union-find.md).*
