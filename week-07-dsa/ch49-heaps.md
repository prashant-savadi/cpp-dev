# Chapter 49 — Heaps & Priority Queues

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–30 min | **Importance:** 9/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 45 (Arrays), Ch 48 (Trees — complete binary tree), Ch 25 (Container Adaptors)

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

- Define a **binary heap**, the **heap property** (max-heap / min-heap), and the **complete-binary-tree** shape invariant.
- Explain the **array representation** of a heap and the parent/child index formulas.
- Implement `push` (sift-up) and `pop` (sift-down) in O(log n), and **build-heap** in **O(n)** (not O(n log n)).
- Implement **heapsort** in O(n log n) with O(1) extra space, and explain its trade-offs vs quicksort/mergesort.
- Use `std::priority_queue` and the `<algorithm>` heap functions (`make_heap`, `push_heap`, `pop_heap`, `sort_heap`), including **min-heaps** and heaps of custom types.
- Solve the canonical heap problems: **kth largest/smallest**, **top-k frequent**, **merge k sorted lists**, **median of a stream (two heaps)**, and **Dijkstra's** relaxation queue (preview of Ch 52).
- Compare heaps with balanced BSTs and know when each wins.

---

## 2. Prerequisites

- **Chapter 45:** arrays/`std::vector` and O(1) index access (the heap lives in an array).
- **Chapter 48:** complete binary trees, tree height O(log n).
- **Chapter 25 — Container Adaptors:** you have seen `std::priority_queue` at a usage level.
- Comfort with **comparators** (`std::less`, `std::greater`, custom functors/lambdas).

All heap-specific terms (sift-up/down, heapify, complete tree) are defined here.

---

## 3. Intuition & Real-World Analogy

### The problem heaps solve

You repeatedly need the **most important** item — the max (or min) — and the set keeps changing (items arrive and get removed). Sorting the whole set each time is wasteful (O(n log n) per query). A **heap** maintains just enough order to hand you the extreme element in **O(1)** and to insert/remove in **O(log n)** — without keeping everything fully sorted.

### Analogy 1 — A hospital emergency room (priority queue)

Patients aren't treated first-come-first-served; the **most critical** is seen first. New patients arrive continuously; each is slotted by severity. You always want instant access to "who is most critical right now" and cheap insertion of new arrivals. That is exactly a **priority queue**, and a heap is its efficient engine.

### Analogy 2 — A corporate pyramid where the boss is always the best

In a **max-heap**, every manager (parent) is "greater than or equal to" their direct reports (children). The CEO (root) is the maximum of the entire company. You don't need a total ranking of all employees — just the local rule "parent ≥ children" — and the top is guaranteed to be the global max. When the CEO leaves, you promote by comparing along one path down the pyramid (O(log n)), not by re-ranking everyone.

### Analogy 3 — A tournament bracket, but only the winner matters

The heap is like a single-elimination bracket where the champion sits at the top. Removing the champion means re-running only the matches along one path to find the new champion — O(log n) matches, not a whole new tournament.

> **Why heaps exist:** they give the best possible trade-off for the "repeatedly get and remove the extreme" workload — O(1) peek, O(log n) insert/remove — using a **contiguous array** (great cache locality), far cheaper than keeping a fully sorted structure.

---

## 4. Complete Explanation (Theory)

### 4.1 The two invariants

A **binary heap** is a binary tree with two invariants:

1. **Shape (complete tree):** every level is completely filled except possibly the last, which is filled **left to right**. This lets us store it in a contiguous array with no gaps.
2. **Heap order:**
   - **Max-heap:** every node's key ≥ both children's keys → the **maximum** is at the root.
   - **Min-heap:** every node's key ≤ both children's keys → the **minimum** is at the root.

Note: a heap is **partially ordered** — it does *not* keep everything sorted (siblings and cousins are unordered). It only guarantees the root is the extreme. That weaker promise is why insertion/removal are cheap.

### 4.2 Array representation (the key trick)

Because the tree is *complete*, we can pack it into an array `a[0..n-1]` level by level, and navigate with arithmetic instead of pointers. Using **0-based** indexing:

```
parent(i)      = (i - 1) / 2
leftChild(i)   = 2*i + 1
rightChild(i)  = 2*i + 2
```

(With 1-based indexing it's the tidier `parent = i/2`, `left = 2i`, `right = 2i+1`.)

No node pointers, no allocation per node — just a `std::vector`. This is why heaps are cache-friendly and why `std::priority_queue` defaults to a `std::vector` backing.

### 4.3 push (insert) — sift-up / bubble-up

1. Append the new element at the end of the array (keeps the complete shape).
2. **Sift up:** while it is larger than its parent (max-heap), swap with the parent. Repeat until the heap order holds or it becomes the root.

Cost: O(height) = **O(log n)**.

### 4.4 pop (extract-max) — sift-down / bubble-down

1. The root (`a[0]`) is the max; save it to return.
2. Move the **last** element to the root and shrink the array by one (keeps the shape).
3. **Sift down:** while the node is smaller than its largest child, swap with that largest child. Repeat until heap order holds or it reaches a leaf.

Cost: **O(log n)**. `top()`/peek is **O(1)** (just read `a[0]`).

### 4.5 build-heap in O(n) — the surprising bound

Given an arbitrary array, you can turn it into a heap in **O(n)**, not O(n log n). Call **sift-down** on every non-leaf node, from the last non-leaf (index `n/2 - 1`) up to the root:

```
for i from n/2 - 1 down to 0: siftDown(i)
```

**Why O(n)?** Nodes near the bottom (the majority) have tiny sift-down cost; only the few nodes near the top can sift down far. Summing height·(count at that height): `Σ (n / 2^{h+1}) · h` converges to O(n). Inserting one-by-one instead would be O(n log n). This O(n) build is a favorite interview subtlety.

### 4.6 Heapsort

1. Build a **max-heap** from the array in O(n).
2. Repeatedly swap the root (max) with the last element, shrink the heap by one, and sift-down the new root.
3. After n−1 extractions the array is sorted **ascending**, in place.

Cost: **O(n log n)** worst case (unlike quicksort's O(n²) worst case), **O(1)** extra space, but **not stable** and typically slower than quicksort in practice due to poor cache locality (it jumps around the array). `std::sort` uses **introsort** (quicksort + heapsort fallback) to get quicksort's speed with heapsort's worst-case guarantee.

### 4.7 Complexity summary

| Operation | Binary heap |
|-----------|-------------|
| peek (top/min/max) | **O(1)** |
| push (insert) | O(log n) |
| pop (extract extreme) | O(log n) |
| build from n elements | **O(n)** |
| decrease-key / increase-key (with index) | O(log n) |
| search arbitrary element | O(n) |
| heapsort | O(n log n), O(1) space |

**Heap vs balanced BST:** a heap gives O(1) peek-extreme and O(n) build but O(n) arbitrary search and no sorted iteration. A BST gives O(log n) search and sorted iteration but O(log n) (not O(1)) min/max and O(n log n) build. Use a heap when you only ever need the extreme; use a BST when you need order/search too.

### 4.8 `std::priority_queue`

`std::priority_queue<T, Container, Compare>` is a **container adaptor** (like stack/queue, Ch 46) over a random-access container (default `std::vector`), using the `<algorithm>` heap functions internally.

- Default `Compare = std::less<T>` → a **max-heap** (`top()` is the largest).
- For a **min-heap**, use `std::greater<T>`: `priority_queue<int, vector<int>, greater<int>>`.
- Custom priority: supply a comparator functor or lambda.
- `top()` O(1), `push`/`pop` O(log n). Like stack/queue, **`pop()` returns `void`** — read with `top()` first.

> **Comparator confusion (the #1 gotcha):** the comparator defines "less important." `std::less` makes the *greatest* element float to the top (max-heap). To get a min-heap you pass `std::greater`. It feels backwards — memorize it.

### 4.9 Variants (awareness)

- **d-ary heap:** each node has d children → shallower tree, faster decrease-key (used to tune Dijkstra).
- **Binomial / Fibonacci heaps:** support O(1) amortized decrease-key and O(1) merge; Fibonacci heaps give Dijkstra its theoretical O(E + V log V), but high constants make binary heaps win in practice.
- **Indexed priority queue:** a binary heap plus a position map so you can **decrease-key** a specific element in O(log n) — needed for clean Dijkstra/Prim.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Max-heap as a tree and as an array

```text
           tree                       array (level order)
              9(0)                     index: 0  1  2  3  4  5
            /     \                    value: 9  7  8  3  6  5
         7(1)     8(2)
        /  \      /                    parent(i)=(i-1)/2
     3(3) 6(4)  5(5)                   left(i) = 2i+1, right(i)=2i+2

 Check: a[0]=9 ≥ a[1]=7, a[2]=8 ✓ ; a[1]=7 ≥ a[3]=3, a[4]=6 ✓ ; a[2]=8 ≥ a[5]=5 ✓
```

### 5.2 Index math

```text
 index:   0    1    2    3    4    5    6
        ┌────┬────┬────┬────┬────┬────┬────┐
        │ 9  │ 7  │ 8  │ 3  │ 6  │ 5  │ 4  │
        └────┴────┴────┴────┴────┴────┴────┘
 node 1 (value 7): parent=(1-1)/2=0 (val 9); left=2*1+1=3 (val 3); right=4 (val 6)
 node 2 (value 8): parent=0; left=5 (val 5); right=6 (val 4)
```

### 5.3 push(10) — sift-up

```text
 append 10 at index 6:          sift up: 10 > parent 8 → swap
        9                             9                       10
      /   \                         /   \                    /   \
     7     8       append         7     8      swap        7     9
    / \   / \      ─────►        / \   / \     ─────►      / \   / \
   3   6 5  [10]                3   6 5  10... wait                ...
 (10 at index 2's child) 10 > 8 swap → 10 rises; 10 > 9 swap → 10 is new root
 result root = 10 (O(log n) swaps up one path)
```

### 5.4 pop() — extract max, sift-down

```text
 root 9 is max. Move last (say 6) to root, shrink, sift down:

      9                6                8
    /   \    move    /   \   sift     /   \
   7     8   last   7     8   down   7     6
  / \   /   ─────►  / \        ───►  / \
 3   6 5           3  (6 gone)      3
 pop returns 9. New root 6 sinks: 6 < max child 8 → swap → heap order restored.
```

### 5.5 build-heap in O(n)

```text
 array [3, 9, 2, 1, 4, 5]  (arbitrary), n=6, last non-leaf = n/2-1 = 2

 siftDown(2): node 2=2, child 5=5 → swap → [3,9,5,1,4,2]
 siftDown(1): node 9 ≥ children 1,4 → ok
 siftDown(0): node 3 < max child 9 → swap → [9,3,5,1,4,2];
              3 < max child 4 → swap → [9,4,5,1,3,2]  ✓ max-heap

 Total work is O(n): most nodes are near the bottom and barely move.
```

### 5.6 Two heaps for streaming median

```text
   maxHeap (lower half)        minHeap (upper half)
   holds smaller values        holds larger values
        [.. ≤ median]   <—  median  —>   [median ≤ ..]
             top = largest of low        top = smallest of high

 balance sizes within 1; median = top of larger heap (or avg of both tops).
```

---

## 6. Syntax Reference

```cpp
// ---- std::priority_queue (adaptor; default MAX-heap over std::vector) ----
#include <queue>
#include <vector>
#include <functional>

std::priority_queue<int> maxpq;                 // top() = largest
maxpq.push(3); maxpq.push(1); maxpq.push(4);
int hi = maxpq.top();   // 4  (O(1))
maxpq.pop();            // removes 4 (returns void)

// MIN-heap: pass std::greater
std::priority_queue<int, std::vector<int>, std::greater<int>> minpq;
minpq.push(3); minpq.push(1); int lo = minpq.top();  // 1

// custom comparator (lambda): min-heap by absolute value
auto cmp = [](int a, int b){ return std::abs(a) > std::abs(b); };
std::priority_queue<int, std::vector<int>, decltype(cmp)> pq(cmp);

// pairs / structs: default compares first, then second
std::priority_queue<std::pair<int,int>> pairpq;  // max by first, then second

// ---- <algorithm> heap functions on a std::vector (in place) ----
#include <algorithm>
std::vector<int> v = {3, 1, 4, 1, 5, 9};
std::make_heap(v.begin(), v.end());              // O(n) build (max-heap)
v.push_back(7); std::push_heap(v.begin(), v.end());  // sift up new last
std::pop_heap(v.begin(), v.end());               // move max to back
int mx = v.back(); v.pop_back();                 // then remove it
std::sort_heap(v.begin(), v.end());              // O(n log n), now sorted asc
bool ok = std::is_heap(v.begin(), v.end());      // check heap property
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile all with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — `std::priority_queue`: max-heap and min-heap

```cpp
// pq_basic.cpp
#include <iostream>
#include <queue>
#include <vector>
#include <functional>

int main() {
    std::priority_queue<int> maxpq;                                  // max-heap
    std::priority_queue<int, std::vector<int>, std::greater<int>> minpq;  // min-heap
    for (int x : {5, 1, 8, 3, 9, 2}) { maxpq.push(x); minpq.push(x); }

    std::cout << "max-heap pops: ";
    while (!maxpq.empty()) { std::cout << maxpq.top() << ' '; maxpq.pop(); }
    std::cout << "\nmin-heap pops: ";
    while (!minpq.empty()) { std::cout << minpq.top() << ' '; minpq.pop(); }
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
max-heap pops: 9 8 5 3 2 1 
min-heap pops: 1 2 3 5 8 9 
```

### Example 2 — A max-heap from scratch (array-backed)

```cpp
// heap_scratch.cpp
#include <iostream>
#include <vector>
#include <utility>

class MaxHeap {
    std::vector<int> a;
    void siftUp(std::size_t i) {
        while (i > 0) {
            std::size_t p = (i - 1) / 2;
            if (a[i] <= a[p]) break;
            std::swap(a[i], a[p]);
            i = p;
        }
    }
    void siftDown(std::size_t i) {
        std::size_t n = a.size();
        while (true) {
            std::size_t l = 2*i + 1, r = 2*i + 2, largest = i;
            if (l < n && a[l] > a[largest]) largest = l;
            if (r < n && a[r] > a[largest]) largest = r;
            if (largest == i) break;
            std::swap(a[i], a[largest]);
            i = largest;
        }
    }
public:
    void push(int x) { a.push_back(x); siftUp(a.size() - 1); }
    int  top() const { return a.front(); }
    void pop() {
        a.front() = a.back();
        a.pop_back();
        if (!a.empty()) siftDown(0);
    }
    bool empty() const { return a.empty(); }
    std::size_t size() const { return a.size(); }
};

int main() {
    MaxHeap h;
    for (int x : {5, 1, 8, 3, 9, 2}) h.push(x);
    std::cout << "size=" << h.size() << " top=" << h.top() << '\n';
    std::cout << "sorted desc: ";
    while (!h.empty()) { std::cout << h.top() << ' '; h.pop(); }
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
size=6 top=9
sorted desc: 9 8 5 3 2 1 
```

### Example 3 — build-heap O(n) and heapsort

```cpp
// heapsort.cpp
#include <iostream>
#include <vector>
#include <utility>

void siftDown(std::vector<int>& a, std::size_t i, std::size_t n) {
    while (true) {
        std::size_t l = 2*i+1, r = 2*i+2, largest = i;
        if (l < n && a[l] > a[largest]) largest = l;
        if (r < n && a[r] > a[largest]) largest = r;
        if (largest == i) break;
        std::swap(a[i], a[largest]); i = largest;
    }
}

void heapsort(std::vector<int>& a) {
    std::size_t n = a.size();
    for (std::size_t i = n/2; i-- > 0; ) siftDown(a, i, n);  // build-heap O(n)
    for (std::size_t end = n; end-- > 1; ) {                 // extract max repeatedly
        std::swap(a[0], a[end]);
        siftDown(a, 0, end);
    }
}

int main() {
    std::vector<int> a = {5, 1, 8, 3, 9, 2, 7};
    heapsort(a);
    for (int x : a) std::cout << x << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
1 2 3 5 7 8 9 
```

### Example 4 — Kth largest element

```cpp
// kth_largest.cpp
#include <iostream>
#include <queue>
#include <vector>
#include <functional>

int kthLargest(const std::vector<int>& nums, int k) {
    // Min-heap of size k: keep the k largest seen; top is the kth largest.
    std::priority_queue<int, std::vector<int>, std::greater<int>> minpq;
    for (int x : nums) {
        minpq.push(x);
        if (static_cast<int>(minpq.size()) > k) minpq.pop();  // drop smallest
    }
    return minpq.top();
}

int main() {
    std::cout << kthLargest({3,2,1,5,6,4}, 2) << '\n';   // 5
    std::cout << kthLargest({3,2,3,1,2,4,5,5,6}, 4) << '\n';  // 4
    return 0;
}
```

Expected output:

```text
5
4
```

### Example 5 — Top-k frequent elements (hash map + heap)

```cpp
// top_k_frequent.cpp
#include <iostream>
#include <queue>
#include <vector>
#include <unordered_map>

std::vector<int> topKFrequent(const std::vector<int>& nums, int k) {
    std::unordered_map<int,int> freq;
    for (int x : nums) freq[x]++;
    // min-heap of {count, value}, keep k most frequent
    using P = std::pair<int,int>;
    std::priority_queue<P, std::vector<P>, std::greater<P>> pq;
    for (auto& [val, cnt] : freq) {
        pq.push({cnt, val});
        if (static_cast<int>(pq.size()) > k) pq.pop();
    }
    std::vector<int> out;
    while (!pq.empty()) { out.push_back(pq.top().second); pq.pop(); }
    return out;   // ascending frequency order
}

int main() {
    auto r = topKFrequent({1,1,1,2,2,3}, 2);
    for (int x : r) std::cout << x << ' ';   // 2 1 (least-to-most frequent of the top-2)
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
2 1 
```

### Example 6 — Merge k sorted lists (vectors) with a min-heap

```cpp
// merge_k.cpp
#include <iostream>
#include <queue>
#include <vector>
#include <tuple>

std::vector<int> mergeK(const std::vector<std::vector<int>>& lists) {
    // heap holds (value, listIndex, elementIndex)
    using T = std::tuple<int,int,int>;
    std::priority_queue<T, std::vector<T>, std::greater<T>> pq;
    for (int i = 0; i < static_cast<int>(lists.size()); ++i)
        if (!lists[i].empty()) pq.push({lists[i][0], i, 0});

    std::vector<int> out;
    while (!pq.empty()) {
        auto [val, li, ei] = pq.top(); pq.pop();
        out.push_back(val);
        if (ei + 1 < static_cast<int>(lists[li].size()))
            pq.push({lists[li][ei+1], li, ei+1});
    }
    return out;
}

int main() {
    std::vector<std::vector<int>> lists = {{1,4,5},{1,3,4},{2,6}};
    for (int x : mergeK(lists)) std::cout << x << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
1 1 2 3 4 4 5 6 
```

### Example 7 — Median of a data stream (two heaps)

```cpp
// median_stream.cpp
#include <iostream>
#include <queue>
#include <vector>
#include <functional>

class MedianFinder {
    std::priority_queue<int> lo;                                   // max-heap (lower half)
    std::priority_queue<int, std::vector<int>, std::greater<int>> hi; // min-heap (upper half)
public:
    void add(int x) {
        lo.push(x);
        hi.push(lo.top()); lo.pop();            // move largest of lo to hi
        if (hi.size() > lo.size()) { lo.push(hi.top()); hi.pop(); } // rebalance
    }
    double median() const {
        if (lo.size() > hi.size()) return lo.top();
        return (lo.top() + hi.top()) / 2.0;
    }
};

int main() {
    MedianFinder m;
    for (int x : {5, 15, 1, 3}) { m.add(x); }
    std::cout << "median = " << m.median() << '\n';   // sorted 1 3 5 15 → (3+5)/2 = 4
    m.add(8);                                          // 1 3 5 8 15 → 5
    std::cout << "median = " << m.median() << '\n';
    return 0;
}
```

Expected output:

```text
median = 4
median = 5
```

### Example 8 — `<algorithm>` heap functions directly on a vector

```cpp
// algo_heap.cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6};
    std::make_heap(v.begin(), v.end());          // O(n) max-heap
    std::cout << "max = " << v.front() << '\n';  // 9

    v.push_back(8);
    std::push_heap(v.begin(), v.end());          // restore heap after append
    std::cout << "max = " << v.front() << '\n';  // 9

    std::pop_heap(v.begin(), v.end());           // max moved to back
    int biggest = v.back(); v.pop_back();
    std::cout << "popped = " << biggest << '\n'; // 9

    std::sort_heap(v.begin(), v.end());          // O(n log n) ascending
    for (int x : v) std::cout << x << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
max = 9
max = 9
popped = 9
1 1 2 3 4 5 6 8 
```

---

## 8. Step-by-Step Walkthrough

**Part A — Trace `push(10)` into the max-heap `[9, 7, 8, 3, 6, 5]`** (Example 2 logic).

1. Append 10 → `[9, 7, 8, 3, 6, 5, 10]`, at index 6.
2. `siftUp(6)`: parent = (6−1)/2 = 2, `a[2]=8`. `10 > 8` → swap → `[9, 7, 10, 3, 6, 5, 8]`, now at index 2.
3. parent = (2−1)/2 = 0, `a[0]=9`. `10 > 9` → swap → `[10, 7, 9, 3, 6, 5, 8]`, now at index 0.
4. Index 0 is the root → stop. 10 rose along **one path**, 2 swaps = O(log n).

**Part B — Trace `pop()` on `[10, 7, 9, 3, 6, 5, 8]`:**

1. Save max = `a[0] = 10` to return.
2. Move last (`8`) to root, shrink → `[8, 7, 9, 3, 6, 5]`.
3. `siftDown(0)`: children of 0 are index 1 (`7`) and 2 (`9`). Largest child = 9 (index 2). `8 < 9` → swap → `[9, 7, 8, 3, 6, 5]`, now at index 2.
4. Children of index 2 are index 5 (`5`) and index 6 (out of range). Largest child = 5. `8 > 5` → stop.
5. Result heap `[9, 7, 8, 3, 6, 5]`; returned 10. One path down, O(log n).

**Part C — Why build-heap is O(n)** (Example 3). Sift-down cost is proportional to a node's *height*, not depth. In a heap of n nodes:
- ~n/2 nodes are leaves (height 0) → 0 work.
- ~n/4 nodes at height 1 → ≤ 1 swap each.
- ~n/8 at height 2 → ≤ 2 swaps each.
- …

Total ≤ `Σ_{h≥0} (n / 2^{h+1}) · h = n · Σ (h / 2^{h+1})`. The series `Σ h/2^{h+1}` converges to 1, so the total is **O(n)**. Contrast: inserting elements one-by-one calls sift-**up** (cost ∝ depth), and the many bottom nodes have *large* depth → O(n log n). The direction matters: **build bottom-up with sift-down for O(n)**.

**Part D — Two-heaps median (Example 7)** after adding 5, 15, 1, 3:
- add 5: lo=[5]; push top(5) to hi → hi=[5], lo=[]; hi>lo → move back → lo=[5], hi=[].
- add 15: lo=[15,5]... push 15, top=15 to hi → lo=[5], hi=[15]. balanced.
- add 1: lo=[5,1] push 1, move top(5)→hi=[5,15], lo=[1]; hi(2)>lo(1) → move 5 back → lo=[5,1], hi=[15].
- add 3: lo push 3 → move top(5)→hi; lo=[3,1], hi=[5,15]; balanced (2,2).
- median: sizes equal → (lo.top 3 + hi.top 5)/2 = **4**. Matches sorted `[1,3,5,15]`.

Invariant maintained: `lo` (max-heap) holds the smaller half, `hi` (min-heap) the larger half, sizes differ by ≤1, so the median is always at the tops. Each add is O(log n).

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Priority queue | `std::priority_queue` (since C++98) | same + `emplace`, move semantics |
| Min-heap | functor `std::greater<T>()` | same, or a **lambda** comparator with `decltype` |
| Heap algorithms | `make_heap`/`push_heap`/`pop_heap`/`sort_heap` | same + `is_heap`, `is_heap_until` (C++11) |
| Custom compare | write a struct with `operator()` | lambda + `decltype(cmp)` in the template |
| Insert struct | `push(T(...))` (copy) | `emplace(args...)` (in-place) |
| Ranges | index-based | C++20 `std::ranges::make_heap`, `std::ranges::sort_heap` |

Modern lambda-comparator heap:

```cpp
#include <queue>
#include <vector>
auto cmp = [](const auto& a, const auto& b){ return a.priority > b.priority; };
std::priority_queue<Task, std::vector<Task>, decltype(cmp)> pq(cmp);  // min by priority
```

C++20 ranges:

```cpp
#include <algorithm>
#include <vector>
std::vector<int> v{3,1,4,1,5};
std::ranges::make_heap(v);
std::ranges::sort_heap(v);   // sorted ascending
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Priority queue type | `std::priority_queue` | roll your own | `PriorityQueue<T>` | `BinaryHeap<T>` | `heapq` (functions on a list) |
| Default order | **max-heap** | your choice | **min-heap** | **max-heap** | **min-heap** |
| Min vs max switch | `std::greater` comparator | comparator | `Comparator.reverseOrder()` | `Reverse` wrapper | negate values / `heapq` is min only |
| Build from array | `make_heap` O(n) | manual | constructor O(n) | `from_iter`/`BinaryHeap::from` O(n) | `heapify` O(n) |
| Heap algorithms exposed | yes (`<algorithm>`) | no | no | limited | `heapq.heappush/heappop/nlargest` |
| Decrease-key | not built in | manual | not built in (remove+add) | not built in | not built in |

**Notes:** the biggest cross-language trap is **default direction**: C++, Rust default to **max**-heaps; Java, Python default to **min**-heaps. Python's `heapq` is min-only, so a max-heap is done by pushing negated values. None of the stdlibs offer a clean **decrease-key**; competitive/graph code uses the "push duplicate with new priority, skip stale entries on pop" trick (shown for Dijkstra in Ch 52).

---

## 11. Compiler Behavior & Memory Implications

- **Contiguous array = great locality.** A heap is a `std::vector` under the hood; parent/child navigation is index arithmetic, so there is **no pointer chasing** and no per-node allocation — a major advantage over a pointer-based tree (Ch 48).
- **`std::priority_queue` layout.** It holds one underlying container (default `std::vector<T>`) plus the comparator; `sizeof` is roughly `sizeof(vector) + sizeof(Compare)`. Stateless comparators (empty functors) cost 0 bytes via **empty base optimization**.
- **`push` may reallocate** the underlying vector when it grows past capacity (amortized O(1) growth, Ch 45), which is why individual `push` is *amortized* O(log n) counting the occasional reallocation.
- **Cache behavior of sift-down** is decent near the top but the last-to-root move and long sift-downs can jump across cache lines — this (plus lack of locality vs sequential access) is why **heapsort is slower than quicksort in practice** despite equal Big-O.
- **Comparator inlining.** With a lambda/functor comparator, the compiler inlines the comparison into `sift`; a `std::function` comparator would **not** inline and adds indirection — avoid `std::function` in hot heaps.
- **No iterator into the heap ordering.** `priority_queue` exposes only `top`; you cannot iterate elements in sorted order without popping.

---

## 12. Performance Considerations

- **Use build-heap (`make_heap`) for a batch**, O(n), instead of n inserts (O(n log n)).
- **Bounded top-k with a size-k heap** is O(n log k) time and O(k) space — far better than sorting everything (O(n log n)) when k ≪ n.
- **`reserve` the underlying vector** if you know the size, to avoid reallocations during pushes. With `priority_queue` you can construct from a pre-reserved vector or build with `make_heap` on a reserved vector.
- **Prefer stateless comparators or lambdas** over `std::function` for inlining.
- **For Dijkstra/Prim**, either use an **indexed heap** (true decrease-key, O(log n)) or the **lazy-deletion** trick (push duplicates, skip stale pops) — the latter is simpler and usually fast enough.
- **Heapsort** when you need **guaranteed O(n log n) and O(1) space** (e.g., worst-case-bounded environments); otherwise `std::sort` (introsort) is faster on average.
- **Heap vs multiset:** `std::multiset` (balanced BST) supports arbitrary erase and ordered iteration but is slower and heavier; use a heap when you only need the extreme.

---

## 13. Common Mistakes

- **Comparator backwards.** `std::priority_queue<int>` is a **max**-heap; use `std::greater<int>` for a **min**-heap. This trips up nearly everyone once.
- **Calling `top()`/`pop()` on an empty queue** → UB. Check `empty()`.
- **Expecting `pop()` to return the value** — it returns `void`. Read `top()` first.
- **Assuming a heap is fully sorted** — it is only partially ordered; iterating the underlying array is *not* sorted order.
- **Building by inserting one-by-one when a batch is available** — use `make_heap` for O(n).
- **Searching a heap for an arbitrary element** expecting speed — it's O(n); heaps aren't for membership queries.
- **Wrong custom comparator for structs** — the comparator must define a **strict weak ordering**; returning `<=` (non-strict) is UB.
- **Trying to decrease-key directly** in `std::priority_queue` — unsupported; use an indexed heap or lazy deletion.
- **Using `std::function` as the comparator** in a hot loop — kills inlining.
- **Two-heaps median without rebalancing** — sizes must stay within 1 or the median tops become wrong.

---

## 14. Best Practices & Coding Standards

- **Reach for `std::priority_queue`** for scheduling/"repeatedly get the extreme" tasks; use `make_heap`/`pop_heap` when you need in-place control over an existing vector.
- **Be explicit about direction:** comment whether it's a min- or max-heap; use `std::greater` for min-heaps.
- **Use a size-k heap for top-k** to get O(n log k).
- **Prefer `emplace`** for non-trivial element types.
- **Use lambda/functor comparators (not `std::function`)** and ensure a **strict weak ordering**.
- **Guard `top()`/`pop()`** with `empty()`.
- **For decrease-key workloads (Dijkstra/Prim), use an indexed heap or lazy deletion**, and document which.
- **Build heaps bottom-up** (sift-down) for O(n).
- Prefer `std::sort` over hand-rolled heapsort unless you specifically need O(1) space and worst-case O(n log n).

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Implement a heap / explain push and pop" — sift-up/sift-down and the index math.
- "Why is build-heap O(n)?" — the height-sum argument (a classic subtlety).
- "Kth largest / smallest" — size-k heap, O(n log k).
- "Top-k frequent" — hash map + heap.
- "Merge k sorted lists" — min-heap of heads, O(N log k).
- "Find the median of a data stream" — the two-heaps technique.
- "How do you make a min-heap in C++?" — `std::greater` comparator.
- "Heap vs BST — when each?" — extreme-only vs search/order.
- "Heapsort — complexity, stability, why `std::sort` doesn't use it alone?" — O(n log n)/O(1) space, unstable, cache-unfriendly, introsort fallback.

**Real industry usage:**

- **Schedulers & event loops:** OS task priority, discrete-event simulation, timer wheels, game engines (next event by timestamp).
- **Graph algorithms:** **Dijkstra** and **Prim's MST** use a priority queue to pick the next closest/cheapest node (Ch 52).
- **Streaming analytics:** top-k trending items, running median/percentiles, rate limiting.
- **Data systems:** external merge sort merges runs with a heap; **k-way merge** in log-structured merge trees (LSM, used by RocksDB/Cassandra).
- **Huffman coding** builds an optimal prefix code with a min-heap.
- **Load balancing / job queues:** pick the least-loaded worker.

---

## 16. FAQs

**Q: Is `std::priority_queue` a min- or max-heap by default?**
A: **Max-heap** (`std::less` comparator → `top()` is the largest). For a min-heap, use `std::priority_queue<T, std::vector<T>, std::greater<T>>`.

**Q: Why is building a heap O(n) but sorting O(n log n)?**
A: Build-heap uses sift-**down** from the bottom; most nodes are near the bottom with tiny height, so the total work sums to O(n). Sorting requires ordering everything, which is Ω(n log n) for comparison sorts.

**Q: Can I iterate a heap in sorted order?**
A: Not without removing elements. The underlying array is only partially ordered. Pop repeatedly (that's heapsort) or copy and sort.

**Q: Does `priority_queue::pop()` return the element?**
A: No — it returns `void` (exception-safety, like stack/queue). Read `top()` first.

**Q: How do I do decrease-key for Dijkstra?**
A: `std::priority_queue` has no decrease-key. Either use an indexed binary heap (position map) or the lazy trick: push the improved (distance, node), and on pop skip entries whose stored distance is stale.

**Q: Heap or balanced BST for a priority queue?**
A: Heap — O(1) peek, O(n) build, contiguous/cache-friendly. Use a BST/multiset only if you also need arbitrary search, deletion of non-extreme elements, or ordered iteration.

**Q: Is heapsort stable?**
A: No. Equal elements can be reordered. Use a stable sort (e.g., `std::stable_sort`) if stability matters.

**Q: What's the last non-leaf index for build-heap?**
A: `n/2 - 1` (0-based). Iterate from there down to 0 calling sift-down.

**Q: Why does `std::sort` use introsort instead of heapsort?**
A: Quicksort is faster on average (better locality), but has O(n²) worst case; introsort switches to heapsort when recursion goes too deep, getting quicksort's speed with heapsort's O(n log n) guarantee.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. In a max-heap the maximum is at:
   A) a leaf B) the root C) the last index D) the middle
2. `top()`/peek on a heap is:
   A) O(log n) B) O(n) C) O(1) D) O(n log n)
3. `push` and `pop` on a binary heap are:
   A) O(1) B) O(log n) C) O(n) D) O(n log n)
4. Building a heap from n elements (bottom-up) is:
   A) O(n log n) B) O(n) C) O(log n) D) O(n²)
5. For 0-based indexing, the left child of i is:
   A) 2i B) 2i+1 C) i/2 D) 2i+2
6. For 0-based indexing, the parent of i is:
   A) 2i+1 B) (i-1)/2 C) i/2 D) 2i
7. `std::priority_queue<int>` by default is a:
   A) min-heap B) max-heap C) sorted list D) BST
8. To make a min-heap in C++ use:
   A) `std::less` B) `std::greater` C) `std::sort` D) negate keys only
9. Heapsort time / space is:
   A) O(n log n) / O(n) B) O(n log n) / O(1) C) O(n²)/O(1) D) O(n)/O(n)
10. Is heapsort stable?
    A) yes B) no C) sometimes D) only min-heaps
11. A heap is:
    A) fully sorted B) partially ordered (parent vs children only) C) unordered D) a hash table
12. Kth largest with a size-k min-heap costs:
    A) O(n) B) O(n log k) C) O(n log n) D) O(k)
13. Merge k sorted lists (total N) with a heap costs:
    A) O(N) B) O(N log k) C) O(Nk) D) O(N²)
14. Searching a heap for an arbitrary value is:
    A) O(1) B) O(log n) C) O(n) D) O(n log n)
15. Streaming median uses:
    A) one heap B) two heaps (max + min) C) a stack D) a queue
16. `std::pop_heap(b,e)` does what:
    A) removes the max B) moves the max to the back (then you pop_back) C) sorts D) builds heap
17. `make_heap` produces a:
    A) sorted array B) max-heap (default) C) min-heap D) BST
18. Last non-leaf index (0-based, n nodes):
    A) n-1 B) n/2 - 1 C) n/2 D) 0
19. Which needs decrease-key?
    A) heapsort B) Dijkstra/Prim C) top-k D) median
20. `priority_queue::pop()` returns:
    A) the top B) an iterator C) void D) bool

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <queue>
int main(){ std::priority_queue<int> pq; for(int x:{3,1,4,1,5}) pq.push(x); std::cout<<pq.top(); }
```
2.
```cpp
#include <iostream>
#include <queue>
#include <functional>
int main(){ std::priority_queue<int,std::vector<int>,std::greater<int>> pq; for(int x:{3,1,4}) pq.push(x); std::cout<<pq.top(); }
```
3.
```cpp
#include <iostream>
#include <queue>
int main(){ std::priority_queue<int> pq; pq.push(5);pq.push(2);pq.push(8); std::cout<<pq.top();pq.pop();std::cout<<pq.top(); }
```
4.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> v{1,5,2,8,3}; std::make_heap(v.begin(),v.end()); std::cout<<v.front(); }
```
5.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> v{4,1,3,2}; std::make_heap(v.begin(),v.end()); std::sort_heap(v.begin(),v.end()); for(int x:v)std::cout<<x; }
```
6.
```cpp
#include <iostream>
#include <queue>
int main(){ std::priority_queue<int> pq; std::cout<<pq.empty(); pq.push(1); std::cout<<pq.empty()<<pq.size(); }
```
7.
```cpp
#include <iostream>
#include <queue>
int main(){ std::priority_queue<std::pair<int,int>> pq; pq.push({1,9}); pq.push({2,3}); std::cout<<pq.top().first<<pq.top().second; }
```
8.
```cpp
// size-k(=2) min-heap over {3,2,1,5,6,4}; what is the kth largest (top after processing)?
```
9.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> v{2,7,1}; std::cout<<std::is_heap(v.begin(),v.end()); }
```
10.
```cpp
// two-heaps median after adding 1,2,3,4 — print the median
```

### 17.3 Debugging (10)

1. `std::priority_queue<int> pq;` used expecting the smallest on top; wrong results. Fix?
2. `int m = pq.pop();` — compile error. Fix?
3. `while(k--) pq.pop();` then `pq.top()` on an emptied queue → crash. Fix?
4. Building a heap via `for x: v: pq.push(x)` is O(n log n); interviewer wanted O(n). Fix?
5. Custom struct comparator returns `a.p <= b.p` (non-strict) → occasional crash/UB. Fix?
6. Two-heaps median never rebalances sizes → wrong median. Fix?
7. siftDown compares only the left child, ignoring the right → heap property broken. Fix?
8. Kth largest keeps a **max**-heap of size k and pops → returns wrong element. Fix?
9. `std::function<bool(int,int)>` comparator makes the heap slow. Fix?
10. Heapsort loop uses `siftDown(a,0,n)` (full n) after each swap instead of shrinking → doesn't sort. Fix?

### 17.4 Coding (10)

1. Implement `siftUp` and `siftDown` for a min-heap.
2. Implement `buildHeap` in O(n) and assert `is_heap`.
3. Implement heapsort producing ascending order.
4. Kth smallest element using a size-k max-heap.
5. Merge k sorted vectors into one sorted vector.
6. Given a stream, maintain the running median (two heaps).
7. Find the k closest points to the origin using a heap.
8. Implement a min-heap of `(distance, node)` pairs for Dijkstra's relaxation (structure only).
9. Convert a max-heap array into a sorted array in place (heapsort steps).
10. Given an "almost sorted" array where each element is at most k positions from its sorted spot, sort it in O(n log k) using a size-(k+1) min-heap.

### 17.5 Advanced Coding (5)

1. Implement an **indexed min-heap** (binary heap + position map) supporting `push`, `pop`, and `decreaseKey(id, newVal)` in O(log n).
2. Implement a **d-ary heap** (configurable d) and compare push/pop costs to a binary heap.
3. Implement **Huffman coding**: build the optimal prefix tree using a min-heap of frequencies; output code lengths.
4. Implement **external k-way merge** simulation: given k sorted "runs" too large to fit together, merge them with a min-heap streaming one element at a time.
5. Implement a **median-maintenance** structure that also supports removing an arbitrary previously-added value (two heaps + lazy deletion with a delayed-removal map).

### 17.6 Scenario-Based & Company Questions

1. **(Amazon-style)** "Find the top 100 most-frequent search queries from a stream of a billion queries with limited memory." *(Hash count + size-100 min-heap; discuss approximate/count-min if memory is tight.)*
2. **(Google-style)** "Merge 1000 sorted files into one sorted output; files don't fit in RAM." *(k-way merge with a min-heap, stream in/out.)*
3. **(Meta-style)** "Design a data structure returning the running median of a live metric." *(Two heaps; O(log n) add, O(1) query.)*
4. **(Bloomberg/HFT-style)** "You need a timer/event queue processing the earliest-deadline event; millions of events. What structure?" *(Min-heap by deadline, or a hierarchical timing wheel for O(1) if deadlines are bounded/bucketed.)*
5. **(Uber-style)** "Match riders to the k nearest drivers repeatedly." *(Heap of distances / partial selection; discuss re-computation vs incremental updates.)*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑C, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. `5` — max on top.
2. `1` — min-heap top is smallest.
3. `8` then `5` → `85`.
4. `8` — max at front after make_heap.
5. `1234` — make_heap then sort_heap → ascending.
6. `1` (empty), then `0` (not empty) and `1` (size) → `101`.
7. `19` — pair compares by first then second; {2,3} vs {1,9}: 2>1 so top is {2,3}? Wait max by first → {2,3} is top → prints `2` `3` = **`23`**. *(Correction: output is `23`.)*
8. `5` — size-2 min-heap keeps two largest {5,6}; top (kth=2nd largest) = 5.
9. `0` — `{2,7,1}` is not a max-heap (2 < 7). Prints 0 (false).
10. Sorted `[1,2,3,4]` → median (2+3)/2 = **2.5**.

*(Correction to #7: prints `23`.)*

**Debugging:**
1. Default is a max-heap. Use `std::priority_queue<int, std::vector<int>, std::greater<int>>` for min-on-top.
2. `pop()` returns void. Use `int m = pq.top(); pq.pop();`.
3. Guard: only `pop`/`top` while `!pq.empty()`.
4. Use `std::make_heap(v.begin(), v.end())` (O(n)) or construct the priority_queue from the vector via its range constructor.
5. Comparator must be a **strict weak ordering** (use `<` / `>`, strict). Return `a.p < b.p`, never `<=`.
6. After each add, move an element between heaps so `|lo| - |hi| ≤ 1`.
7. Compare against the **largest of both children**; pick `largest` among i, left, right, then swap.
8. For kth **largest**, keep a **min**-heap of size k (drop the smallest); its top is the kth largest. (Max-heap of size k tracks kth *smallest*.)
9. Replace `std::function` with a stateless functor or lambda + `decltype` so the comparison inlines.
10. Shrink the heap each iteration: `siftDown(a, 0, end)` with decreasing `end` after swapping root to `a[end]`.

**Coding (reference sketches):**
1. Min-heap sift: swap toward parent while smaller than parent (up); swap toward the **smallest** child while larger (down).
2. `for(i=n/2-1; i>=0; --i) siftDown(i)`; then `assert(std::is_heap(...))` for a max-heap.
3. See Example 3.
4. Size-k **max**-heap: push, if size>k pop (removes largest), leaving k smallest; top = kth smallest.
5. See Example 6 (adapt to vectors).
6. See Example 7.
7.
```cpp
// max-heap of size k by distance; keep k closest
using P=std::pair<int,std::pair<int,int>>; std::priority_queue<P> pq;
for(auto&[x,y]:pts){ int d=x*x+y*y; pq.push({d,{x,y}}); if((int)pq.size()>k) pq.pop(); }
```
8. `priority_queue<pair<int,int>, vector<...>, greater<>>` keyed by distance; push `{0,src}`, relax neighbors.
9. Heapsort in place: repeatedly swap `a[0]` with `a[end-1]`, `--end`, siftDown(0,end).
10. Push first k+1 into a min-heap; then for each next element, pop the min into output and push the new element; drain at the end. O(n log k).

**Advanced (sketches):**
1. Indexed heap: arrays `heap[]` (ids), `pos[id]` (index in heap), `key[id]`. `decreaseKey`: update `key[id]`, `siftUp(pos[id])`. Maintain `pos` on every swap.
2. d-ary: children of i are `d*i+1 … d*i+d`, parent `(i-1)/d`. Larger d → shallower (faster decrease-key) but more comparisons per sift-down.
3. Huffman: min-heap of nodes by frequency; pop two smallest, merge into a parent with summed freq, push back; repeat until one node — the tree; DFS to assign code lengths.
4. k-way merge: min-heap of `(value, runId)`; pop min → output, pull next from that run → push; repeat until all runs exhausted. Streams with O(k) memory.
5. Two heaps + `unordered_map<int,int> delayed`; on remove, increment delayed count and adjust size counters; lazily discard heap tops that are marked deleted before reading the median.

---

## 18. Memory Tricks

- **"Heap = array + parent/child math."** `left=2i+1`, `right=2i+2`, `parent=(i-1)/2`.
- **"Max-heap: parent ≥ children; root = max."** (Min-heap: flip.)
- **"Push sifts UP, Pop sifts DOWN."**
- **"Build bottom-up with sift-down → O(n)."** (One-by-one insert → O(n log n).)
- **"C++ default is MAX; `greater` gives MIN."** (Backwards-feeling, memorize.)
- **"Top-k → size-k heap: kth largest ⇒ MIN-heap of k; kth smallest ⇒ MAX-heap of k."**
- **"Two heaps hug the median"** (max-heap below, min-heap above).
- **"Heapsort: O(n log n), O(1), but not stable & cache-cold."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A binary heap is a **complete binary tree** stored in a contiguous **array**, obeying the **heap property** (max-heap: parent ≥ children, so the root is the maximum; min-heap flips it). Because the tree is complete, children/parent are found by index arithmetic (`left=2i+1`, `right=2i+2`, `parent=(i−1)/2`) — no pointers, excellent cache locality. `top()` (the extreme) is O(1); `push` sifts a new last element **up** and `pop` moves the last element to the root and sifts **down**, each O(log n). Building a heap from an arbitrary array is **O(n)** when done bottom-up with sift-down (a classic subtlety), enabling **heapsort** in O(n log n) time and O(1) space (though unstable and cache-unfriendly, so `std::sort` uses introsort instead). In C++, `std::priority_queue` is a container adaptor over a `std::vector`; it is a **max-heap by default**, and you get a **min-heap with `std::greater`** — the single most common gotcha. Heaps shine for "repeatedly get/remove the extreme": kth largest/smallest (size-k heap, O(n log k)), top-k frequent (hash + heap), merge k sorted lists (min-heap of heads), streaming median (two heaps), and Dijkstra/Prim (priority queue, with decrease-key handled by an indexed heap or lazy deletion). Choose a heap over a BST when you only ever need the extreme element.

**Pointer-based recap:**
- → **Heap** = complete binary tree in an array; **partially ordered** (parent vs children only).
- → **Index math:** `left=2i+1`, `right=2i+2`, `parent=(i-1)/2`.
- → **peek O(1)**, **push/pop O(log n)** (sift-up / sift-down).
- → **build-heap = O(n)** bottom-up with sift-down (not O(n log n)).
- → **heapsort** = O(n log n), O(1) space, **not stable**, cache-cold.
- → **`std::priority_queue`** = **max-heap** by default; **`std::greater` ⇒ min-heap**; `pop()` returns void.
- → **kth largest** = size-k **min**-heap; **kth smallest** = size-k **max**-heap; both O(n log k).
- → **merge k lists** = min-heap of heads, O(N log k); **stream median** = two heaps.
- → **Dijkstra/Prim** need decrease-key → indexed heap or lazy-deletion trick.
- → Heap vs BST: **extreme-only, O(1) peek, contiguous** vs **search + ordered iteration**.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── HEAPS & PRIORITY QUEUES CHEAT SHEET ────────────────────┐
│ SHAPE: complete binary tree → stored in an ARRAY (no pointers)               │
│ ORDER: max-heap parent ≥ children (root=max); min-heap flips                 │
│ INDEX (0-based): left=2i+1  right=2i+2  parent=(i-1)/2                        │
│                                                                              │
│ COSTS:  top/peek O(1) | push O(log n) (sift-up) | pop O(log n) (sift-down)   │
│         build-heap O(n) (bottom-up sift-down!) | search arbitrary O(n)       │
│ HEAPSORT: build max-heap O(n); swap root↔last, shrink, sift-down;            │
│           O(n log n) time, O(1) space, NOT stable, cache-cold                │
│                                                                              │
│ std::priority_queue<int>                → MAX-heap (top=largest)             │
│ std::priority_queue<int,vector,greater> → MIN-heap (top=smallest)           │
│   pop() returns VOID → x = pq.top(); pq.pop();                               │
│ <algorithm>: make_heap(O(n)) push_heap pop_heap sort_heap is_heap            │
│                                                                              │
│ PATTERNS:                                                                    │
│   kth LARGEST  → size-k MIN-heap (top = answer)   [O(n log k)]              │
│   kth SMALLEST → size-k MAX-heap                                            │
│   top-k freq   → hash counts + size-k heap                                  │
│   merge k lists→ min-heap of heads               [O(N log k)]              │
│   stream median→ two heaps (max below, min above), balance sizes ≤1         │
│   Dijkstra/Prim→ min-heap; decrease-key via indexed heap or lazy deletion   │
│                                                                              │
│ HEAP vs BST: heap = O(1) extreme + O(n) build + contiguous; BST = search +  │
│              ordered iteration + O(log n) min/max.                          │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Heap* = complete tree in array; parent ≥/≤ children.
- *peek* O(1); *push/pop* O(log n); *build* O(n).
- *`priority_queue`* = max by default; *`greater`* = min.
- *kth largest* = size-k min-heap.
- *heapsort* = O(n log n), O(1), unstable.
- *stream median* = two heaps.
- *build-heap O(n)* via bottom-up sift-down.

---

*End of Chapter 49. Next: [Chapter 50 — Tries](ch50-tries.md).*
