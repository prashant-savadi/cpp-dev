# Chapter 25 — Container Adaptors (`stack`, `queue`, `priority_queue`)

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 10–20 min | **Importance:** 8/10
>
> **Section:** S6 STL | **Week:** 4 | **Prerequisites:** Ch 22 (Iterators), Ch 23 (Sequence containers, esp. `deque`/`vector`), basic templates. Heap internals get full DSA treatment in Ch 49.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What a "container adaptor" is
   - 4.2 `std::stack` (LIFO)
   - 4.3 `std::queue` (FIFO)
   - 4.4 `std::priority_queue` (heap)
   - 4.5 Choosing the underlying container
   - 4.6 Why no iterators
   - 4.7 Custom comparators & min-heaps
   - 4.8 Complexity tables
   - 4.9 `flat_map`/`flat_set` note (C++23) & `std::priority_queue` vs `set`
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

- Define a **container adaptor** and explain how it wraps and restricts an underlying container.
- Use **`std::stack`** (LIFO), **`std::queue`** (FIFO), and **`std::priority_queue`** (heap) correctly, including their exact member functions.
- Explain the **default underlying container** for each and how/why to change it.
- Explain why adaptors **do not expose iterators** and what that implies (no traversal, no range-for, no algorithms directly).
- Build a **min-heap** and a **custom-priority** `priority_queue` with a comparator.
- Recite the **complexity** of every adaptor operation and the underlying heap operations.
- Distinguish `priority_queue` from `std::set`/`multiset` for "ordered access" problems.
- Avoid the classic pitfalls: `top()`/`pop()` returning `void`, empty-container UB, and comparator direction confusion.

---

## 2. Prerequisites

- **Ch 23 (Sequence containers):** adaptors are built *on top of* `deque` (default for stack/queue) or `vector` (default for priority_queue). Understanding those containers' complexity explains the adaptors'.
- **Ch 22 (Iterators):** you must understand that adaptors deliberately hide iterators.
- **Heap basics** (recapped in 4.4; full treatment in Ch 49): a binary heap is a complete binary tree stored in an array where each parent compares "before" its children.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Sometimes you don't want the *full* power of a container — you want a **restricted interface that enforces a discipline**. A stack should only let you touch the top; a queue only the front and back; a priority queue only the "most important" element. Exposing `operator[]` or arbitrary insertion on these would let callers violate the very invariant that makes them useful. **Container adaptors** provide these disciplined interfaces by *wrapping* a general container and exposing only the allowed operations.

### Analogy: three ways people leave a room

- **`std::stack` (LIFO)** = a **stack of plates**. You add and remove only from the **top**. The last plate you put on is the first you take off (**L**ast **I**n, **F**irst **O**ut). You can't grab a plate from the middle without removing the ones above.
- **`std::queue` (FIFO)** = a **line at a coffee shop**. People join at the **back** and are served from the **front**. First to arrive is first served (**F**irst **I**n, **F**irst **O**ut).
- **`std::priority_queue`** = a **hospital emergency room**. Patients are seen not by arrival order but by **severity**. The most critical patient is always next, regardless of when they arrived — a **heap** keeps the highest-priority element instantly available.

### Why adaptors instead of just using a `deque`

You *could* use a `deque` and only call `push_back`/`pop_back` to simulate a stack. But the adaptor **documents intent** ("this is a stack") and **prevents mistakes** (no one can accidentally index into the middle). It's the *interface-segregation* principle applied to data structures: expose only what the abstraction needs.

---

## 4. Complete Explanation (Theory)

### 4.1 What a "container adaptor" is

A **container adaptor** is a class template that **wraps an existing container** and presents a **different, restricted interface**. It is *not* a new data structure — it delegates storage to an underlying container (held as a protected member `c`). The three standard adaptors:

| Adaptor | Discipline | Header | Default underlying container |
|---------|-----------|--------|------------------------------|
| `std::stack<T>` | LIFO | `<stack>` | `std::deque<T>` |
| `std::queue<T>` | FIFO | `<queue>` | `std::deque<T>` |
| `std::priority_queue<T>` | max-heap by default | `<queue>` | `std::vector<T>` |

The template signatures reveal the design:

```cpp
template<class T, class Container = std::deque<T>>          class stack;
template<class T, class Container = std::deque<T>>          class queue;
template<class T, class Container = std::vector<T>,
         class Compare = std::less<typename Container::value_type>>
class priority_queue;
```

You can swap the underlying container as long as it supports the operations the adaptor needs.

### 4.2 `std::stack` (LIFO)

A **stack** exposes only the top. Core members:

| Member | Meaning | Complexity |
|--------|---------|:----------:|
| `push(x)` / `emplace(args...)` | add to top | O(1) |
| `pop()` | remove top (**returns `void`!**) | O(1) |
| `top()` | access top element (reference) | O(1) |
| `empty()` | is it empty? | O(1) |
| `size()` | number of elements | O(1) |

**Critical detail:** `pop()` returns **`void`** — it does *not* return the removed element. To use-and-remove you must `top()` **then** `pop()`. This design avoids an exception-safety problem: if `pop` returned by value and the copy threw, the element would be lost.

Requirements on the underlying container: `back()`, `push_back`, `pop_back`, `empty`, `size`. Valid choices: `deque` (default), `vector`, `list`.

### 4.3 `std::queue` (FIFO)

A **queue** exposes both ends but with FIFO discipline: push at back, pop from front. Core members:

| Member | Meaning | Complexity |
|--------|---------|:----------:|
| `push(x)` / `emplace(...)` | add to **back** | O(1) |
| `pop()` | remove from **front** (`void`) | O(1) |
| `front()` | access front (next to be removed) | O(1) |
| `back()` | access back (most recently added) | O(1) |
| `empty()` / `size()` | state | O(1) |

Like stack, `pop()` returns `void`. Requirements on the underlying container: `front`, `back`, `push_back`, `pop_front`, `empty`, `size`. This is why the default is **`deque`** (O(1) `pop_front`) and why **`vector` is *not* allowed** (no `pop_front`). `list` also works.

### 4.4 `std::priority_queue` (heap)

A **priority queue** always gives O(1) access to the **largest** element (by default, using `std::less` → a **max-heap**). Internally it's a **binary heap** stored in a `vector`.

A **binary heap** is a *complete binary tree* (all levels full except possibly the last, filled left-to-right) with the **heap property**: every parent compares "not less than" its children (max-heap). Stored in an array, for a node at index `i`: children are at `2i+1` and `2i+2`, parent at `(i-1)/2`. No pointers needed — the tree structure is implicit in the indices.

Core members:

| Member | Meaning | Complexity |
|--------|---------|:----------:|
| `push(x)` / `emplace(...)` | insert, sift up | **O(log n)** |
| `pop()` | remove the top (largest); sift down (`void`) | **O(log n)** |
| `top()` | access the largest (const reference) | O(1) |
| `empty()` / `size()` | state | O(1) |

- **`push`**: append at the end of the vector, then "**sift up**" (swap with parent while it violates the heap property) — O(log n).
- **`pop`**: move the last element to the root, shrink, then "**sift down**" (swap with the larger child while violating) — O(log n).
- **`top`**: root of the heap = `vector[0]` — O(1).
- **No iteration, no removal of arbitrary elements, no search** — only the top is accessible.

Building a heap from n elements at construction is **O(n)** (via `std::make_heap`), better than n pushes (O(n log n)).

### 4.5 Choosing the underlying container

You can override the default:

```cpp
std::stack<int, std::vector<int>> s;   // vector-backed stack (contiguous)
std::queue<int, std::list<int>> q;      // list-backed queue
std::priority_queue<int, std::deque<int>> pq;  // deque-backed heap
```

Guidance:
- **`stack`**: default `deque` is fine; `vector` gives better cache locality and is a common choice for perf. `vector` supports all stack ops (`back`/`push_back`/`pop_back`).
- **`queue`**: needs `pop_front` → **`deque` (default) or `list`**; **not `vector`**.
- **`priority_queue`**: default `vector` is best (contiguous, heap algorithms operate on it). `deque` works but is slower.

### 4.6 Why no iterators

Container adaptors **deliberately provide no `begin()`/`end()`**. Consequences:

- **No range-for**, no `std::sort`/`std::find` directly, no traversal. You can only reach the top/front/back.
- This is **intentional** — the whole point is to *restrict* access to preserve the discipline. Iterating a heap in sorted order, for instance, isn't a cheap or well-defined operation.
- To inspect all elements you must **drain** the adaptor (pop until empty), which destroys it, or copy it first. If you need to iterate, you probably wanted the underlying container (or a `set`) instead.

### 4.7 Custom comparators & min-heaps

By default `priority_queue<T>` is a **max-heap** (`std::less<T>` → largest on top). This confuses everyone: the comparator `Compare(a,b)` returning `a < b` puts the **greatest** on top. To get a **min-heap** (smallest on top), use `std::greater<T>`:

```cpp
// Max-heap (default): top() is the largest
std::priority_queue<int> maxHeap;

// Min-heap: top() is the smallest
std::priority_queue<int, std::vector<int>, std::greater<int>> minHeap;

// Custom: e.g., tasks ordered by ascending priority number
struct Task { int prio; std::string name; };
auto cmp = [](const Task& a, const Task& b) { return a.prio > b.prio; }; // min-prio on top
std::priority_queue<Task, std::vector<Task>, decltype(cmp)> pq(cmp);
```

**Mnemonic for direction:** the comparator defines "less important." The element that is **greatest** according to the comparator ends up on top. `std::greater` inverts the meaning of "greatest," yielding a min-heap. (When passing a lambda comparator pre-C++20 you must pass an instance to the constructor; from C++20, if the lambda is default-constructible/stateless it can be defaulted, but passing it is always safe.)

### 4.8 Complexity tables

| Operation | `stack` | `queue` | `priority_queue` |
|-----------|:-------:|:-------:|:----------------:|
| `push`/`emplace` | O(1) | O(1) | **O(log n)** |
| `pop` | O(1) | O(1) | **O(log n)** |
| `top`/`front` | O(1) | O(1) | O(1) (`top`) |
| `back` | — | O(1) | — |
| `empty`/`size` | O(1) | O(1) | O(1) |
| construct from n elems | O(n) | O(n) | **O(n)** (heapify) |
| find arbitrary / iterate | ✗ | ✗ | ✗ |

Underlying-container note: `stack`/`queue` inherit their ops' O(1) from `deque`'s amortized-O(1) ends. `priority_queue`'s log factor is the heap sift.

### 4.9 `flat_map`/`flat_set` note (C++23) & `priority_queue` vs `set`

- **C++23 added `std::flat_map`/`flat_set`/`flat_multimap`/`flat_multiset`** — these are *also container adaptors* (over sorted `vector`s) providing associative interfaces with better cache locality and O(log n) lookup but O(n) insert. Mentioned for completeness; toolchain support is still maturing in 2026. They're the standardized "flat map" from §12 of Ch 24.
- **`priority_queue` vs `std::multiset`:** both give ordered access. `priority_queue` gives O(1) top + O(log n) push/pop but *only* the extreme element. `multiset` gives O(log n) access to *both* extremes (`begin`/`rbegin`), supports iteration, arbitrary erase, and range queries — at higher constant factors and memory. Use `priority_queue` for classic "always take the best next" (Dijkstra, scheduling); use `multiset` when you also need to remove arbitrary elements or iterate.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Stack (LIFO) — push/pop at one end

```text
   push(1) push(2) push(3)          pop()  → removes 3
   ┌───┐                            ┌───┐
   │ 3 │ ← top()                    │ 2 │ ← top() now
   ├───┤                            ├───┤
   │ 2 │                            │ 1 │
   ├───┤                            └───┘
   │ 1 │
   └───┘
   Last In (3) is First Out.  Only the top is reachable.
```

### 5.2 Queue (FIFO) — push back, pop front

```text
   push(1) push(2) push(3)     pop() removes 1 (front)
   front ──► [1][2][3] ◄── back        front ──► [2][3] ◄── back
   front()=1  back()=3                 front()=2  back()=3
   First In (1) is First Out.
```

### 5.3 Priority queue = binary max-heap in an array

```text
   Logical tree (max-heap):        Array storage (implicit tree):
             9                       index: 0  1  2  3  4
           /   \                     value: 9  7  8  1  3
          7     8                    child(i)=2i+1,2i+2 ; parent=(i-1)/2
         / \                         top() = arr[0] = 9  (O(1))
        1   3
   push(10): append at end, SIFT UP        pop(): move last to root, SIFT DOWN
   [9,7,8,1,3,10] → swap 10 up → [10,7,9,1,3,7...]  (O(log n))
```

### 5.4 Sift-up on push, sift-down on pop

```text
   PUSH 10 into max-heap [9,7,8,1,3]:
     append:      9
                /   \
               7     8
              / \   /
             1   3 10        10 > parent 8 → swap
                                       9
                                     /   \
                                    7     10      10 > parent 9 → swap
                                   / \   /
                                  1   3 8
                                     10
                                    /  \
                                   7    9   ← heap restored, O(log n)

   POP (remove 10): move last leaf to root, then sift down to largest child.
```

### 5.5 Adaptor = wrapper exposing a subset

```text
   std::stack<int>                 underlying std::deque<int> c
   ┌────────────────────┐          ┌──────────────────────────┐
   │ push→ c.push_back  │────────► │  [ .. elements .. ]        │
   │ pop → c.pop_back   │          │                            │
   │ top → c.back       │          │  full deque API hidden     │
   │ (NO begin/end/[])  │          │  from stack users          │
   └────────────────────┘          └──────────────────────────┘
```

---

## 6. Syntax Reference

```cpp
#include <stack>
#include <queue>          // queue AND priority_queue live here
#include <vector>
#include <deque>
#include <functional>     // std::greater

// ---------- stack (LIFO) ----------
std::stack<int> s;
s.push(1); s.emplace(2);
int t = s.top();          // peek (reference)
s.pop();                  // remove top; returns void!
bool e = s.empty();
std::size_t n = s.size();
std::stack<int, std::vector<int>> sv;   // vector-backed

// ---------- queue (FIFO) ----------
std::queue<int> q;
q.push(1); q.emplace(2);
int f = q.front();        // next to be removed
int b = q.back();         // most recently added
q.pop();                  // remove front; void
std::queue<int, std::list<int>> ql;     // list-backed (vector NOT allowed)

// ---------- priority_queue (max-heap by default) ----------
std::priority_queue<int> maxpq;
maxpq.push(3); maxpq.push(1); maxpq.push(2);
int hi = maxpq.top();     // 3 (largest); O(1)
maxpq.pop();              // remove largest; O(log n)

// min-heap
std::priority_queue<int, std::vector<int>, std::greater<int>> minpq;
minpq.push(3); minpq.push(1); minpq.push(2);
int lo = minpq.top();     // 1 (smallest)

// build from a range (heapify O(n))
std::vector<int> data{5,1,4,2,3};
std::priority_queue<int> pq(data.begin(), data.end());

// custom comparator (lambda)
auto cmp = [](int a, int b){ return a > b; };   // min-heap behavior
std::priority_queue<int, std::vector<int>, decltype(cmp)> cpq(cmp);

// use-and-remove pattern (top THEN pop):
while (!q.empty()) { int x = q.front(); q.pop(); /* use x */ (void)x; }
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Stack: balanced-parentheses checker

```cpp
// ex1_balanced.cpp
#include <stack>
#include <string>
#include <iostream>

bool balanced(const std::string& s) {
    std::stack<char> st;
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            st.push(c);
        } else if (c == ')' || c == ']' || c == '}') {
            if (st.empty()) return false;
            char open = st.top(); st.pop();      // top THEN pop
            if ((c == ')' && open != '(') ||
                (c == ']' && open != '[') ||
                (c == '}' && open != '{')) return false;
        }
    }
    return st.empty();
}

int main() {
    for (auto* t : {"(a[b]{c})", "([)]", "(((", "{[()]}"})
        std::cout << t << " -> " << (balanced(t) ? "yes" : "no") << '\n';
}
```

```text
(a[b]{c}) -> yes
([)] -> no
((( -> no
{[()]} -> yes
```

The stack's LIFO discipline is exactly what nested brackets need.

### Example 2 — Queue: level-order (BFS) style processing

```cpp
// ex2_queue_bfs.cpp
#include <queue>
#include <vector>
#include <iostream>

int main() {
    // Simple graph as adjacency list; BFS from node 0.
    std::vector<std::vector<int>> adj = {{1,2},{0,3},{0,3},{1,2}};
    std::vector<bool> seen(adj.size(), false);
    std::queue<int> q;

    q.push(0); seen[0] = true;
    std::cout << "BFS order:";
    while (!q.empty()) {
        int u = q.front(); q.pop();          // front THEN pop
        std::cout << ' ' << u;
        for (int v : adj[u])
            if (!seen[v]) { seen[v] = true; q.push(v); }
    }
    std::cout << '\n';
}
```

```text
BFS order: 0 1 2 3
```

FIFO order guarantees nodes are visited in increasing distance from the source — the essence of BFS.

### Example 3 — Priority queue: max-heap vs min-heap

```cpp
// ex3_heaps.cpp
#include <queue>
#include <vector>
#include <functional>
#include <iostream>

int main() {
    std::vector<int> data{5, 1, 4, 2, 8, 3};

    std::priority_queue<int> maxHeap(data.begin(), data.end());  // heapify O(n)
    std::cout << "max order:";
    while (!maxHeap.empty()) { std::cout << ' ' << maxHeap.top(); maxHeap.pop(); }
    std::cout << '\n';

    std::priority_queue<int, std::vector<int>, std::greater<int>>
        minHeap(data.begin(), data.end());
    std::cout << "min order:";
    while (!minHeap.empty()) { std::cout << ' ' << minHeap.top(); minHeap.pop(); }
    std::cout << '\n';
}
```

```text
max order: 8 5 4 3 2 1
min order: 1 2 3 4 5 8
```

Popping a heap repeatedly yields sorted order — that's heapsort in disguise.

### Example 4 — Priority queue with a custom struct + comparator

```cpp
// ex4_task_scheduler.cpp
#include <queue>
#include <vector>
#include <string>
#include <iostream>

struct Task {
    int priority;          // smaller number = more urgent
    std::string name;
};

int main() {
    // We want the SMALLEST priority number on top → comparator returns "a is less
    // important than b" i.e. a.priority > b.priority.
    auto cmp = [](const Task& a, const Task& b) { return a.priority > b.priority; };
    std::priority_queue<Task, std::vector<Task>, decltype(cmp)> pq(cmp);

    pq.push({3, "email"});
    pq.push({1, "page-oncall"});
    pq.push({2, "deploy"});

    while (!pq.empty()) {
        const Task& t = pq.top();
        std::cout << "handle [" << t.priority << "] " << t.name << '\n';
        pq.pop();
    }
}
```

```text
handle [1] page-oncall
handle [2] deploy
handle [3] email
```

### Example 5 — Top-K largest using a min-heap of size K

```cpp
// ex5_topk.cpp
#include <queue>
#include <vector>
#include <functional>
#include <iostream>

std::vector<int> topK(const std::vector<int>& nums, int k) {
    std::priority_queue<int, std::vector<int>, std::greater<int>> minHeap; // smallest on top
    for (int x : nums) {
        minHeap.push(x);
        if (static_cast<int>(minHeap.size()) > k) minHeap.pop(); // drop smallest
    }
    std::vector<int> result;
    while (!minHeap.empty()) { result.push_back(minHeap.top()); minHeap.pop(); }
    return result;  // ascending; the k largest
}

int main() {
    std::vector<int> v{7, 2, 9, 4, 1, 8, 5};
    for (int x : topK(v, 3)) std::cout << x << ' ';
    std::cout << '\n';
}
```

```text
7 8 9
```

A size-K min-heap finds the K largest in **O(n log k)** — a classic interview pattern that showcases why `priority_queue` exists.

### Example 6 — Choosing the underlying container for a stack

```cpp
// ex6_underlying.cpp
#include <stack>
#include <vector>
#include <iostream>

int main() {
    std::stack<int, std::vector<int>> s;   // vector-backed: contiguous, cache-friendly
    for (int i = 1; i <= 5; ++i) s.push(i);
    int sum = 0;
    while (!s.empty()) { sum += s.top(); s.pop(); }
    std::cout << "sum popped = " << sum << '\n';   // 15
    std::cout << "empty now?  " << s.empty() << '\n';
}
```

```text
sum popped = 15
empty now?  1
```

The interface is identical to a default `stack`; only the storage strategy changed.

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 3's max-heap** built from `{5,1,4,2,8,3}` and the first two pops.

**Construction (heapify, O(n)).** The `priority_queue` copies the range into its internal `vector` and calls `std::make_heap`, which arranges it into a valid max-heap. One valid result:

```text
   array: [8, 5, 4, 2, 1, 3]
   tree:        8
              /   \
             5     4
            / \   /
           2   1 3
   Check: every parent >= its children. top() = 8.
```

**Pop #1 (remove 8, O(log n)):**
1. Save/output `top() = 8`.
2. Move the **last** element (`3`) to the root; drop the last slot. Array becomes `[3,5,4,2,1]`.
3. **Sift down** from root: children of `3` are `5` and `4`; largest child is `5` (index 1) and `5 > 3` → swap. Array `[5,3,4,2,1]`.
4. Now `3` at index 1; its children are `2` and `1`, both `< 3` → stop.

```text
   after pop 8:      5
                    / \
                   3   4
                  / \
                 2   1
   top() = 5
```

**Pop #2 (remove 5, O(log n)):**
1. Output `top() = 5`.
2. Move last (`1`) to root: `[1,3,4,2]`.
3. Sift down: children `3` and `4`; largest is `4` (index 2), `4 > 1` → swap → `[4,3,1,2]`.
4. `1` now at index 2; it has no children (index 5,6 out of range) → stop.

```text
   after pop 5:      4
                    / \
                   3   1
                  /
                 2
   top() = 4
```

Continuing yields `3, 2, 1` — the descending output `8 5 4 3 2 1` from Example 3. Each pop touched at most tree-height (~log n) nodes → **O(log n)** per pop, **O(n log n)** to drain, and the initial build was **O(n)**.

**Key observations:**
- Only the **root** was ever readable (`top`), matching the "no iteration" restriction.
- `pop()` returned `void`; we read the value via `top()` *before* popping.
- The heap lives in a plain `vector`; the tree is implicit in the indices — no node pointers, cache-friendly.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20/23) |
|--------|-------------------|--------------------------|
| Insertion | `push(T(args))` | `emplace(args...)` (in-place, C++11) |
| Custom comparator type | functor struct required | lambda via `decltype(cmp)` (C++11); cleaner in C++20 |
| Construct from range | manual loop of `push` | range constructor + heapify O(n) |
| Deduction | explicit template args | CTAD in some cases (C++17): `std::stack s{deque}` |
| Flat associative adaptors | none | `std::flat_map`/`flat_set` (C++23) |
| `priority_queue` from iterators + comparator | verbose | still verbose but lambdas help |

```cpp
// Modern: emplace + lambda comparator
auto cmp = [](const Task& a, const Task& b){ return a.priority > b.priority; };
std::priority_queue<Task, std::vector<Task>, decltype(cmp)> pq(cmp);
pq.emplace(1, "urgent");   // constructs Task in place
```

The core adaptor interfaces have been stable since C++98; modern C++ mainly adds `emplace`, lambda comparators, range construction, and (C++23) the flat associative adaptors.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Stack | `std::stack` | manual array | `Deque`/`ArrayDeque` (or legacy `Stack`) | `Vec` (push/pop) | `list` (append/pop) or `deque` |
| Queue | `std::queue` | manual | `Queue`/`ArrayDeque` | `VecDeque` | `collections.deque` |
| Priority queue | `std::priority_queue` (max) | manual heap | `PriorityQueue` (min by default!) | `BinaryHeap` (max) | `heapq` (min, on a list) |
| Default heap type | **max-heap** | — | **min-heap** | **max-heap** | **min-heap** |
| pop returns element? | **no** (`void`; use top+pop) | — | **yes** (`poll`/`pop` returns) | **yes** (`Option`) | **yes** (`heappop` returns) |
| Iterate the adaptor? | **no** | — | yes (Java queues iterable) | yes (heap has `iter`) | yes (list is iterable) |
| Custom priority | comparator template arg | — | `Comparator` | `Ord`/wrapper (`Reverse`) | tuples `(prio, item)` or `Reverse` |

**Big picture & gotchas:** C++'s `priority_queue` is a **max-heap** by default, whereas Java's `PriorityQueue` and Python's `heapq` are **min-heaps** — a frequent source of bugs when porting. C++'s `pop()` returns `void` (unlike Java/Python/Rust which return the element), forcing the `top()`-then-`pop()` idiom. And unlike most languages, C++ adaptors are **not iterable** by design.

---

## 11. Compiler Behavior & Memory Implications

- **Zero-overhead wrapping.** An adaptor holds one member — the underlying container `c` (protected). `sizeof(std::stack<int>) == sizeof(std::deque<int>)` (plus nothing meaningful). All member functions are thin inline forwarders (`push` → `c.push_back`), so the optimizer collapses them to direct calls on the underlying container.
- **Memory profile follows the underlying container:** a `deque`-backed stack/queue allocates in blocks; a `vector`-backed stack/priority_queue is contiguous and grows geometrically (amortized O(1) push, with reallocation invalidating internal pointers — but adaptors expose no iterators, so you can't observe invalidation).
- **`priority_queue` is a `vector` + heap invariant.** No node allocation per element; the "tree" is implicit in array indices → excellent cache locality compared to a `std::set`.
- **`emplace` forwards constructor arguments** to the underlying container's `emplace_back`, avoiding a temporary.
- **The comparator is stored** in `priority_queue` (part of its size if stateful). A stateless lambda/`std::less` is typically empty-base-optimized to zero size.
- **No thread safety.** Adaptors are as (un)safe as any container; concurrent producer/consumer queues need external synchronization (Ch 39) — the standard `std::queue` is *not* a concurrent queue.

---

## 12. Performance Considerations

- **stack/queue ops are O(1)**; `priority_queue` push/pop are **O(log n)**, `top` is O(1). Building a heap from n elements is **O(n)** (use the range constructor), cheaper than n pushes (O(n log n)).
- **Prefer a `vector`-backed `stack`** for cache locality if you push/pop heavily and don't need `deque`'s block behavior. `queue` can't use `vector` (needs `pop_front`); `deque` is the right default.
- **`priority_queue` beats `std::multiset`** for "always take the best" workloads: contiguous storage, O(1) top, smaller constants, better cache behavior. Use `multiset` only when you also need arbitrary erase, iteration, or both extremes.
- **Top-K pattern:** a size-K heap gives **O(n log k)** — far better than sorting everything (O(n log n)) when k ≪ n.
- **No decrease-key.** `std::priority_queue` can't update an element's priority in place (Dijkstra "lazy deletion" pattern: push duplicates and skip stale entries on pop, or use a `set`). Know this trade-off for graph algorithms.
- **`reserve` the underlying vector** for `priority_queue`/`vector`-backed stack when the size is known — but note adaptors don't expose `reserve`; construct from a pre-sized container or use the range constructor.
- **Avoid draining to inspect.** If you find yourself popping everything just to look, you chose the wrong structure — use the underlying container or a `set`.

---

## 13. Common Mistakes

- **Expecting `pop()` to return the removed element** — it returns `void`. Use `top()`/`front()` first, then `pop()`.
- **Calling `top()`/`front()`/`pop()` on an empty adaptor** — UB. Always guard with `!empty()`.
- **Assuming `priority_queue` is a min-heap** — it's a **max-heap** by default. Use `std::greater` for a min-heap.
- **Getting the comparator direction backwards** — the *greatest* element per the comparator ends up on top; `std::greater` → smallest on top.
- **Trying to iterate / index an adaptor** — no `begin()/end()/[]`. Use the underlying container if you need traversal.
- **Using `vector` as a `queue`'s underlying container** — no `pop_front`; compile error. Use `deque` or `list`.
- **Trying to update a priority in place** — no decrease-key; re-push and skip stale entries, or use a `set`.
- **Forgetting to pass the lambda instance** to a `priority_queue` constructor when the comparator is stateful (pre-C++20).
- **Assuming thread safety** for a shared `queue` between threads — it isn't; synchronize externally.
- **Copying a `priority_queue` to "peek all"** repeatedly — expensive; rethink the data structure.

---

## 14. Best Practices & Coding Standards

- **Use adaptors to express intent** — a `stack`/`queue` documents and enforces the discipline better than raw `deque` calls.
- **Always check `empty()`** before `top`/`front`/`back`/`pop`.
- **Remember the `top()`-then-`pop()` idiom**; consider a small helper `T take(stack&)` if you use it a lot.
- **Use `std::greater<T>`** for min-heaps; document comparator direction with a comment (it's easy to misread).
- **Prefer `emplace`** when constructing elements from arguments.
- **Build heaps from a range** (O(n)) instead of looping `push` (O(n log n)) when you have all data upfront.
- **Pick the underlying container deliberately:** `deque` default for stack/queue; `vector` for stack when cache-locality matters; `vector` (default) for priority_queue.
- **Use `priority_queue` for extreme-element workloads; `set`/`multiset` when you need iteration/arbitrary erase/both ends.**
- **For concurrent queues, wrap with a mutex/condition variable** (Ch 39) or use a purpose-built concurrent queue; never share a bare `std::queue`.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"What's a container adaptor? Name the three and their default containers."* — Wrapper restricting interface; stack/queue on `deque`, priority_queue on `vector`.
- *"Why does `pop()` return `void`?"* — Exception safety (a throwing return-by-value copy would lose the element); hence `top()`+`pop()`.
- *"Is `priority_queue` a min- or max-heap? How do you flip it?"* — Max by default; `std::greater` for min.
- *"Implement top-K / a running median / Dijkstra."* — Heap patterns; know O(n log k), two-heaps, and lazy deletion.
- *"Can you iterate a stack/queue?"* — No; explain why and what to use instead.
- *"Why can't `queue` use `vector`?"* — No `pop_front`.
- *"priority_queue vs set for a scheduler?"* — Heap for O(1) top + O(log n) push/pop; set when you need arbitrary erase/iteration.

**Real industry usage:**

- **`queue`** underpins task/work queues, BFS, producer-consumer pipelines (with synchronization), request buffering.
- **`stack`** appears in parsers/expression evaluation, DFS, undo/redo, backtracking, call-stack simulation.
- **`priority_queue`** is everywhere in scheduling (OS run queues, job schedulers), graph algorithms (Dijkstra, Prim, A*), event simulation, top-K/streaming analytics, rate limiting, and merge of k sorted streams.
- Knowing `priority_queue`'s **lack of decrease-key** and the **lazy-deletion** workaround is a common Dijkstra follow-up at product companies.

---

## 16. FAQs

**Q: Why doesn't `pop()` return the popped element?**
A: Exception safety. If `pop` returned by value and the element's copy/move constructor threw, the element would already be removed but lost. Splitting into `top()` (peek) + `pop()` (remove, `void`) makes it safe.

**Q: Is `std::priority_queue` a min-heap or max-heap?**
A: **Max-heap** by default (`std::less` → largest on top). For a min-heap use `std::priority_queue<T, std::vector<T>, std::greater<T>>`.

**Q: How do I remember the comparator direction?**
A: The element that is "greatest" according to the comparator is on top. Default `less` → biggest on top (max-heap). Swap to `greater` → smallest on top (min-heap).

**Q: Can I iterate over a stack/queue/priority_queue?**
A: No — adaptors expose no iterators by design. To traverse, use the underlying container directly, or drain/copy the adaptor.

**Q: What container backs each adaptor by default?**
A: `stack` and `queue` use `std::deque`; `priority_queue` uses `std::vector`.

**Q: Why can't a `queue` be backed by `vector`?**
A: A queue needs `pop_front` (O(1)); `vector` has no `pop_front`. Use `deque` (default) or `list`.

**Q: How do I build a heap efficiently from existing data?**
A: Use the range constructor `priority_queue(first, last)` — it heapifies in O(n), better than n individual O(log n) pushes.

**Q: How do I do Dijkstra without decrease-key?**
A: `std::priority_queue` lacks decrease-key. Push a new (distance, node) entry when you relax an edge, and when you pop, skip entries whose distance is stale (lazy deletion). Alternatively use a `std::set` as an indexed priority queue.

**Q: Is `std::queue` safe to share between threads?**
A: No. Protect it with a mutex + condition variable (Ch 39) or use a concurrent queue implementation.

**Q: What are `flat_map`/`flat_set`?**
A: C++23 container adaptors over sorted `vector`s giving associative interfaces with better cache locality (O(log n) lookup, O(n) insert). The standardized "flat map" idiom.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt first.

### 17.1 Multiple Choice (20)

1. A container adaptor is:
   A) a new data structure B) a wrapper restricting an underlying container's interface C) an iterator D) an allocator
2. Default underlying container for `std::stack`:
   A) vector B) deque C) list D) array
3. Default underlying container for `std::priority_queue`:
   A) vector B) deque C) list D) set
4. `std::stack::pop()` returns:
   A) the top element B) void C) an iterator D) bool
5. `std::priority_queue` is by default a:
   A) min-heap B) max-heap C) FIFO D) LIFO
6. To make a min-heap use:
   A) std::less B) std::greater C) std::equal_to D) std::plus
7. `std::queue` cannot be backed by:
   A) deque B) list C) vector D) any of these
8. Access the next-to-be-removed element of a queue:
   A) top() B) front() C) back() D) begin()
9. Complexity of `priority_queue::push`:
   A) O(1) B) O(log n) C) O(n) D) O(n log n)
10. Complexity of `stack::push` (deque-backed):
    A) O(1) B) O(log n) C) O(n) D) amortized only
11. Can you call `begin()` on a `std::stack`?
    A) yes B) no C) only if const D) only vector-backed
12. `priority_queue::top` complexity:
    A) O(1) B) O(log n) C) O(n) D) depends
13. Building a heap from n elements via range ctor:
    A) O(n) B) O(n log n) C) O(log n) D) O(n²)
14. Which adaptor is LIFO?
    A) queue B) stack C) priority_queue D) deque
15. Which needs `pop_front` from its underlying container?
    A) stack B) queue C) priority_queue D) none
16. `std::stack<int, std::vector<int>>` is:
    A) illegal B) a vector-backed stack C) a min-heap D) a queue
17. To use-and-remove from a stack you:
    A) call pop() and read its return B) top() then pop() C) front() then pop() D) erase(top())
18. Comparator `[](a,b){return a>b;}` in a priority_queue gives:
    A) max-heap B) min-heap C) FIFO D) error
19. Adaptors expose iterators?
    A) yes B) no C) only priority_queue D) only const
20. Java's default `PriorityQueue` vs C++'s:
    A) both max B) both min C) Java min, C++ max D) Java max, C++ min

### 17.2 Output Prediction (10)

1.
```cpp
#include <stack>
#include <iostream>
int main(){ std::stack<int> s; s.push(1); s.push(2); s.push(3);
  std::cout<<s.top(); s.pop(); std::cout<<s.top(); }
```
2.
```cpp
#include <queue>
#include <iostream>
int main(){ std::queue<int> q; q.push(1); q.push(2); q.push(3);
  std::cout<<q.front()<<q.back(); q.pop(); std::cout<<q.front(); }
```
3.
```cpp
#include <queue>
#include <iostream>
int main(){ std::priority_queue<int> p; p.push(1); p.push(5); p.push(3);
  std::cout<<p.top(); }
```
4.
```cpp
#include <queue>
#include <functional>
#include <iostream>
int main(){ std::priority_queue<int,std::vector<int>,std::greater<int>> p;
  p.push(4); p.push(2); p.push(6); std::cout<<p.top(); }
```
5.
```cpp
#include <stack>
#include <iostream>
int main(){ std::stack<int> s; std::cout<<s.empty()<<s.size(); }
```
6.
```cpp
#include <queue>
#include <iostream>
int main(){ std::priority_queue<int> p; for(int x:{3,1,4,1,5})p.push(x);
  int out=0; while(!p.empty()){out=out*10+p.top();p.pop();} std::cout<<out; }
```
7.
```cpp
#include <stack>
#include <iostream>
int main(){ std::stack<int> s; s.push(10);
  std::cout<<s.top(); s.pop(); std::cout<<s.empty(); }
```
8.
```cpp
#include <queue>
#include <iostream>
int main(){ std::queue<int> q; q.push(7); q.pop();
  std::cout<<q.empty(); }
```
9.
```cpp
#include <queue>
#include <vector>
#include <iostream>
int main(){ std::vector<int> d{5,2,8,1};
  std::priority_queue<int> p(d.begin(),d.end());
  std::cout<<p.size()<<p.top(); }
```
10.
```cpp
#include <stack>
#include <iostream>
int main(){ std::stack<int> a; a.push(1); a.push(2);
  std::stack<int> b=a; b.pop(); std::cout<<a.size()<<b.size(); }
```

### 17.3 Debugging (10)

1. `int x = s.pop();` on a `std::stack` — compile error. Fix?
2. `std::cout << s.top();` on an empty stack — what happens?
3. Using `std::priority_queue<int>` expecting the smallest on top — wrong values. Fix?
4. `std::queue<int, std::vector<int>> q;` — compile error. Why?
5. `for (int x : q) ...` on a `std::queue` — compile error. Why?
6. Popping everything to find the max of a `priority_queue`, then it's empty. Better?
7. Custom comparator lambda not passed to constructor (pre-C++20 stateful) — crash/garbage. Fix?
8. Dijkstra using `priority_queue` never terminates / gives wrong dist because of stale entries. Fix?
9. Sharing a `std::queue` between producer/consumer threads without locks — data race. Fix?
10. `priority_queue` of pairs sorts by the wrong field. Fix?

### 17.4 Coding (10)

1. Evaluate a postfix (RPN) expression using a `std::stack`.
2. Implement a queue-based BFS shortest path length on an unweighted grid.
3. Merge k sorted vectors using a min-heap.
4. Find the running median of a stream using two heaps (max-heap + min-heap).
5. Implement `MinStack` supporting push/pop/top/getMin all O(1) (two stacks).
6. Reverse a queue using a stack.
7. Implement a stack using two queues (or a queue using two stacks).
8. K closest points to origin using a max-heap of size k.
9. Sort a nearly-sorted (k-sorted) array using a min-heap in O(n log k).
10. Simulate a task scheduler that always runs the highest-priority ready task.

### 17.5 Advanced Coding (5)

1. Implement a generic `PriorityQueue` wrapper that *does* support `decrease_key` using an index map + sift (indexed heap).
2. Build a bounded thread-safe queue (mutex + two condition variables) around `std::queue` (blocking push/pop).
3. Implement Dijkstra with lazy deletion using `std::priority_queue`; compare node/edge counts vs a `set`-based version.
4. Implement a sliding-window maximum in O(n) using a `std::deque` as a monotonic queue (contrast with `priority_queue` O(n log n)).
5. Write a heapsort that uses `std::priority_queue` and one that uses `std::make_heap`/`std::sort_heap`; compare.

### 17.6 Scenario-Based & Company Questions

1. **(Amazon-style)** "Design a job scheduler that always runs the most urgent job; jobs arrive over time." *Expected: priority_queue keyed by urgency; discuss O(log n) push/pop, ties, starvation.*
2. **(Google-style)** "Find the top 100 search terms from a 1-billion-term stream with limited memory." *Expected: size-100 min-heap → O(n log k), O(k) memory.*
3. **(Meta-style)** "Implement Dijkstra; interviewer notes priority_queue has no decrease-key. How do you handle it?" *Expected: lazy deletion (push duplicates, skip stale) or set-based indexed PQ.*
4. **(Systems-style)** "Producer/consumer between threads — what container and synchronization?" *Expected: queue + mutex + condition_variable; bounded buffer; not a bare std::queue.*
5. **(Bloomberg-style)** "Streaming median of trades." *Expected: two-heap technique; O(log n) per insert, O(1) median.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑A, 4‑B, 5‑B, 6‑B, 7‑C, 8‑B, 9‑B, 10‑A, 11‑B, 12‑A, 13‑A, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. `32` — top 3, pop, top 2.
2. `13` then `2` → `132` (front 1, back 3, then pop → front 2).
3. `5` — max-heap top is largest.
4. `2` — min-heap top is smallest.
5. `10` — empty()=1(true), size()=0 → `1`,`0`.
6. `54311` — popping a max-heap gives descending 5,4,3,1,1 → built as `out=54311`.
7. `10` then `1` → `101` (top 10, pop, empty=1).
8. `1` — after push+pop the queue is empty.
9. `48` — size 4, top 8 → `4`,`8`.
10. `22`? Careful: `a` unchanged (size 2), `b` copied then popped (size 1) → `2`,`1` → `21`.

*(Corrections: #6 output is `54311`; #10 output is `21`.)*

**Debugging:**
1. `pop()` returns void; use `int x = s.top(); s.pop();`.
2. `top()` on empty stack is UB (may crash/garbage). Guard with `!s.empty()`.
3. Default `priority_queue` is a max-heap; use `std::greater<int>` for min-heap.
4. `queue` needs `pop_front`; `vector` lacks it. Use `deque`/`list`.
5. Adaptors have no iterators → no range-for. Use the underlying container.
6. Draining empties and destroys order info. `top()` already gives the max in O(1); don't drain. If you need all sorted, copy first.
7. Pass the comparator instance: `std::priority_queue<...,decltype(cmp)> pq(cmp);`.
8. Stale entries: when you pop `(d,u)`, skip if `d > dist[u]`. Push new entries on relaxation.
9. Data race: guard with a mutex; use a condition variable for blocking; or a concurrent queue.
10. Provide a comparator (or `operator<`) comparing the intended field; default pair compares `.first` then `.second`.

**Coding (sketches):**
1. Push operands; on operator, pop two, apply, push result; final top is the answer.
2. BFS with a `queue<pair<r,c>>` and a distance grid; return dist at target.
3. Min-heap of `(value, list_idx, elem_idx)`; pop smallest, push next from that list.
4. Max-heap (lower half) + min-heap (upper half); rebalance sizes; median from tops.
5.
```cpp
class MinStack{ std::stack<int> s, mn;
public:
 void push(int x){ s.push(x); mn.push(mn.empty()?x:std::min(x,mn.top())); }
 void pop(){ s.pop(); mn.pop(); }
 int top(){ return s.top(); } int getMin(){ return mn.top(); } };
```
6. Pop queue into a stack, then pop stack back into the queue → reversed.
7. Stack via two queues: push to q1; to pop, move all but last from q1 to q2, pop last, swap.
8. Max-heap of size k on distance; pop when size > k; remaining are the k closest.
9. Push first k+1 into min-heap; then for each new element, `top()` is next sorted output, pop, push next.
10. `priority_queue<Task, vector<Task>, ByUrgency>`; loop: pop top, run, add newly-arrived tasks.

**Advanced (sketches):**
1. Indexed heap: array + position map `pos[id]`; `decrease_key` updates value then sift-up, updating `pos`.
2. Bounded queue: `mutex m; condition_variable not_full,not_empty;` push waits while full, pop waits while empty; notify counterparts.
3. Lazy Dijkstra pushes on each relaxation and skips stale pops; set-based decreases in place — compare pop counts.
4. Monotonic deque holds indices of decreasing values; front is window max; pop expired front, pop smaller backs — O(n).
5. `make_heap` + `sort_heap` sorts in place O(n log n); priority_queue drain also O(n log n) but with extra copies.

---

## 18. Memory Tricks

- **"Stack = Stack of plates (LIFO); Queue = Queue at a shop (FIFO)."**
- **"PQ is a max-heap: the LOUDEST (largest) speaks first; use `greater` to hear the quietest."**
- **"pop() is a mute button"** — returns nothing (`void`); `top()`/`front()` to *hear* the value first.
- **"Adaptors are gated communities"** — no wandering (no iterators); only the gate (top/front/back).
- **"Queue can't ride a vector"** — no `pop_front`; needs `deque`/`list`.
- **"Heap builds in O(n), pops in log n."**
- **"greater → smaller on top"** (the counterintuitive but memorable min-heap rule).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Container adaptors wrap an underlying container and expose a **restricted, discipline-enforcing interface** rather than being new data structures. **`std::stack`** is LIFO (push/pop/top at one end, default backed by `deque`); **`std::queue`** is FIFO (push at back, pop at front, default `deque`, cannot use `vector` because it needs `pop_front`); **`std::priority_queue`** is a **binary max-heap** stored in a `vector`, giving O(1) `top` and O(log n) `push`/`pop`. Two universal quirks: `pop()` returns **`void`** (use `top()`/`front()` first, for exception safety), and adaptors provide **no iterators** (you can't traverse or index them — by design). `priority_queue` is a **max-heap by default**; use `std::greater` (or a custom comparator, remembering the "greatest ends up on top" rule) for a min-heap. Heaps beat `std::set` for extreme-element workloads (contiguous, small constants) but lack decrease-key (handle Dijkstra with lazy deletion). These adaptors power parsers/DFS (stack), BFS/work queues (queue), and scheduling/graph algorithms/top-K (priority_queue).

**Pointer-based recap:**
- → **Adaptor** = wrapper restricting an underlying container's interface; not a new structure.
- → **stack** = LIFO; `push/pop/top`; default `deque` (vector/list ok); all O(1).
- → **queue** = FIFO; `push`(back)/`pop`(front)/`front`/`back`; default `deque`; **not vector** (no `pop_front`); all O(1).
- → **priority_queue** = binary **max-heap** in a `vector`; `top` O(1), `push`/`pop` O(log n); build from range O(n).
- → **`pop()` returns `void`** — use `top()`/`front()` then `pop()` (exception safety).
- → **No iterators** on any adaptor — no range-for, no algorithms, no indexing.
- → **Min-heap** = `priority_queue<T, vector<T>, std::greater<T>>`; "greatest per comparator ends up on top."
- → **priority_queue vs set:** heap for O(1) top + cache locality; set for iteration/arbitrary erase/both ends.
- → **No decrease-key** in `priority_queue` → Dijkstra uses lazy deletion.
- → **Cross-language trap:** C++ PQ is max-heap; Java/Python default to min-heap; C++ `pop` returns void.
- → **Not thread-safe:** shared queues need mutex + condition variable.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── CONTAINER ADAPTORS CHEAT SHEET ──────────────────────────┐
│ ADAPTOR = wrapper that RESTRICTS an underlying container's interface (no new DS).  │
│                                                                                    │
│   stack<T>          LIFO   default deque   ops: push/pop/top   all O(1)            │
│   queue<T>          FIFO   default deque   ops: push(back)/pop(front)/front/back   │
│                            (NOT vector — needs pop_front)       all O(1)           │
│   priority_queue<T> HEAP   default vector  ops: push/pop O(log n), top O(1)        │
│                            default = MAX-heap (std::less)                          │
│                                                                                    │
│ pop() RETURNS void  → read with top()/front() FIRST, then pop()  (exception-safe)  │
│ NO iterators on any adaptor → no range-for, no [], no algorithms. By design.       │
│ Always check empty() before top/front/back/pop  (else UB).                         │
│                                                                                    │
│ MIN-HEAP: priority_queue<T, vector<T>, std::greater<T>>                            │
│   rule: the element GREATEST per comparator ends up on top.                        │
│ CUSTOM: priority_queue<T, vector<T>, decltype(cmp)> pq(cmp);                       │
│ BUILD FROM RANGE: pq(first,last) heapifies in O(n) (vs n pushes O(n log n)).       │
│                                                                                    │
│ CHOOSE UNDERLYING: stack→deque(default)/vector(cache) · queue→deque/list           │
│                    priority_queue→vector(default)                                  │
│ PQ vs set/multiset: PQ=O(1) top + contiguous; set=iterate/arbitrary erase/both ends│
│ NO decrease-key in PQ → Dijkstra: lazy deletion (skip stale on pop).               │
│                                                                                    │
│ CROSS-LANG: C++ PQ=MAX-heap; Java/Python default MIN-heap; C++ pop() returns void. │
│ THREADS: std::queue is NOT concurrent → mutex + condition_variable.                │
└───────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *Adaptor* = restricted wrapper over a container (stack/queue/priority_queue).
- *Defaults* = stack/queue on `deque`, priority_queue on `vector`.
- *`pop()`* returns `void`; use `top()`/`front()` first.
- *priority_queue* = max-heap by default; `std::greater` for min-heap.
- *push/pop* = O(1) stack/queue, O(log n) priority_queue; heapify O(n).
- *No iterators* on adaptors.
- *queue can't use vector* (needs `pop_front`).

---

*End of Chapter 25. Next: [Chapter 26 — Algorithms (`<algorithm>` and `<numeric>`)](ch26-algorithms.md).*
