# Chapter 57 — Sliding Window, Two Pointers & Binary Search Patterns

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 20–35 min | **Importance:** 10/10
>
> **Section:** S13 Algorithms | **Week:** 7 | **Prerequisites:** [Ch 45 Arrays, Strings & Linked Lists](ch45-arrays-strings-linked-lists.md), [Ch 47 Hash Tables](ch47-hash-tables.md), [Ch 54 Sorting & Searching](ch54-sorting-searching.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The core idea: avoid recomputation by moving pointers
   - 4.2 Two pointers — the three sub-patterns
   - 4.3 Fixed-size sliding window
   - 4.4 Variable-size (dynamic) sliding window
   - 4.5 The window state (counts, sums, monotonic deque)
   - 4.6 Fast & slow pointers (cycle detection)
   - 4.7 Binary search recap & the "monotonic predicate" lens
   - 4.8 Binary search on the answer
   - 4.9 Binary search in rotated / 2D / unbounded spaces
   - 4.10 Pattern recognition: which technique when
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

- Explain the unifying idea behind two pointers and sliding window: **reuse work as a boundary moves**, turning `O(n²)`/`O(n³)` brute force into `O(n)`.
- Implement all three **two-pointer** sub-patterns: opposite-ends, same-direction (fast/slow), and two-sequence merge.
- Implement **fixed-size** and **variable-size** sliding windows with the right window state (running sum, hash-map counts, or **monotonic deque**).
- Detect cycles in linked lists and find cycle starts with **Floyd's tortoise & hare**.
- Recognize **binary search** in disguise: **binary search on the answer** over a monotonic predicate.
- Binary-search **rotated sorted arrays**, **2D matrices**, and **unbounded/implicit** search spaces.
- Instantly classify a problem into the correct pattern from its wording.

---

## 2. Prerequisites

- **Arrays, strings, `std::vector`, `std::string`** — [Ch 45](ch45-arrays-strings-linked-lists.md).
- **Hash maps/sets** (`std::unordered_map`/`set`) for window state — [Ch 47](ch47-hash-tables.md).
- **`std::deque`** for monotonic-window problems — [Ch 46](ch46-stacks-queues-deques.md).
- **Binary search foundations** — [Ch 54](ch54-sorting-searching.md) (`lower_bound`/`upper_bound`, overflow-safe mid).
- **Linked lists** for fast/slow pointers — [Ch 45](ch45-arrays-strings-linked-lists.md).

Every technique is explained from scratch here.

---

## 3. Intuition & Real-World Analogy

### The problem these patterns solve

Many array/string problems ask about **contiguous ranges** ("longest substring with...", "subarray summing to...") or **pairs** ("two numbers that add to..."). The brute-force approach re-examines overlapping ranges again and again — `O(n²)` or worse. **Two pointers** and **sliding window** exploit the fact that when you move a boundary by one, *most* of the previous computation is still valid — so you update incrementally instead of recomputing. Binary search exploits **monotonicity** to discard half the search space each step.

### Analogy 1: reading with two bookmarks (two pointers)

To find two pages that together have exactly 100 words in a sorted-by-length book, put one bookmark at the start and one at the end. If the sum is too big, move the right bookmark left (smaller); too small, move the left bookmark right (bigger). You never re-check pairs you've ruled out — each bookmark moves in one direction only.

### Analogy 2: a train window sliding past scenery (sliding window)

Imagine a fixed-length window on a train sliding along the track. As the front enters a new tree, the back leaves an old one — you don't recount every tree in view, you just add the new one and subtract the one that left. That incremental "add front, remove back" is the sliding window.

### Analogy 3: guessing a number in a range (binary search on the answer)

"I'm thinking of a number 1–1000; you guess, I say higher/lower." You guess 500, then 250 or 750, halving each time. Many optimization problems are secretly this game: *"what's the smallest capacity/speed/size that still works?"* — if "works" is monotonic (once it works, bigger always works), binary-search the answer.

---

## 4. Complete Explanation (Theory)

### 4.1 The core idea: avoid recomputation by moving pointers

All three techniques share one insight: **maintain an invariant with one or two indices and advance them monotonically, updating state in `O(1)` amortized per move.** Because each pointer traverses the array at most once, total work is `O(n)` (two pointers/window) or `O(log n)` (binary search) instead of the brute-force `O(n²)`/`O(n)`.

### 4.2 Two pointers — the three sub-patterns

**(a) Opposite-ends (converging):** `left` starts at 0, `right` at `n-1`; they move toward each other based on a condition. Requires the array to be **sorted** (or have some order property). Uses: two-sum on sorted array, container-with-most-water, valid palindrome, reverse in place, 3-sum (fix one, two-pointer the rest).

**(b) Same-direction (slow/fast):** both start near the front; `fast` scans ahead while `slow` marks a boundary. Uses: remove duplicates in place, move zeroes, partition, and (on linked lists) cycle detection & finding the middle.

**(c) Two-sequence:** one pointer per array, advancing whichever is behind. Uses: merge two sorted arrays, intersection of sorted arrays, merge step of merge sort.

### 4.3 Fixed-size sliding window

When the window length `k` is fixed, slide it across the array: add the entering element, remove the leaving element, and read off the answer per position.

```
for r in 0..n-1:
    add a[r] to window
    if r >= k-1:
        record answer for window [r-k+1, r]
        remove a[r-k+1] from window
```

Cost: `O(n)` with `O(1)` update per step. Classic: max/min/sum/average of every window of size `k`, "max points in any k consecutive".

### 4.4 Variable-size (dynamic) sliding window

When the window grows/shrinks based on a condition, use the **expand-then-shrink** template:

```
left = 0
for right in 0..n-1:
    add a[right] to window            # EXPAND
    while (window violates constraint):
        remove a[left] from window    # SHRINK
        left++
    update answer with window [left, right]   # window is now valid
```

Two flavors:
- **Longest valid window:** shrink only when *invalid*; record the max length whenever valid ("longest substring without repeating characters", "longest substring with at most k distinct").
- **Shortest valid window:** expand until *valid*, then shrink while *still valid*, recording the min length ("minimum window substring", "smallest subarray with sum ≥ target").

Each element is added once and removed at most once → **`O(n)` amortized** even though there's a nested `while`.

### 4.5 The window state (counts, sums, monotonic deque)

The window needs a summary you can update in `O(1)`:

- **Running sum / count** — for sum/average/at-most-k-of-something.
- **Hash map of frequencies** — for "distinct characters", "anagram", "at most/exactly k distinct" (an "exactly k" often = "at most k" − "at most k−1").
- **Monotonic deque** — for **sliding window maximum/minimum** in `O(n)`. Keep a deque of indices whose values are monotonic; the front is always the window's max (or min). Pop from the back elements that can never be the max again; pop from the front indices that fell out of the window.

The monotonic deque is the key data structure for `O(n)` window extrema — a very common "hard" interview trick.

### 4.6 Fast & slow pointers (cycle detection)

**Floyd's tortoise & hare:** advance `slow` by 1 and `fast` by 2 each step. If there's a **cycle**, they must eventually meet inside it (the fast pointer laps the slow). If `fast` reaches the end (`nullptr`), there's no cycle.

To find the **cycle start**: after they meet, reset one pointer to the head and advance both by 1; they meet again exactly at the cycle's entry (provable with modular arithmetic on the distances). Uses: linked-list cycle detection, finding a duplicate number (array-as-functional-graph), happy-number detection. Space: **`O(1)`** — beats the hash-set approach.

### 4.7 Binary search recap & the "monotonic predicate" lens

From [Ch 54](ch54-sorting-searching.md): on sorted data, halve the search space each step → `O(log n)`. The deeper mental model that unlocks harder problems: **binary search works on any monotonic boolean predicate.** Imagine a sequence `F F F F T T T T` — binary search finds the boundary (first `T` or last `F`). "Sorted array" is just the special case where the predicate is `a[i] >= x`. Reframing a problem as *"find the boundary of a monotone predicate"* is the master skill.

### 4.8 Binary search on the answer

When the answer is a number in a known range `[lo, hi]` and there's a **monotone feasibility predicate** `feasible(x)` (if `x` works, every larger/smaller `x` also works), binary-search the smallest/largest feasible `x` — even though the input isn't "sorted."

**Template (minimize x such that feasible):**

```
lo = min possible answer, hi = max possible answer
while lo < hi:
    mid = lo + (hi - lo)/2
    if feasible(mid): hi = mid        # mid works, try smaller
    else:             lo = mid + 1    # mid too small, go bigger
return lo
```

Classic problems: **Koko eating bananas** (min eating speed), **capacity to ship packages in D days**, **split array largest sum**, **minimize max distance / aggressive cows**, **smallest divisor**, **median of two sorted arrays** (partition binary search). The trick is designing `feasible(mid)` (usually an `O(n)` greedy check) — total `O(n log(range))`.

### 4.9 Binary search in rotated / 2D / unbounded spaces

- **Rotated sorted array:** one half of `[lo, mid]` or `[mid, hi]` is always sorted; determine which, check if the target lies in the sorted half, and recurse there → `O(log n)`.
- **2D matrix** (sorted row-wise and column-wise): start at the top-right corner; if too big go left, if too small go down → `O(m + n)` "staircase." For a fully sorted matrix (each row's first > previous row's last), treat it as a 1-D array of `m*n` and binary-search → `O(log(mn))`.
- **Unbounded / implicit space:** when the size is unknown (e.g., an API `get(i)` that returns `∞` past the end), first **exponentially expand** `hi` (1, 2, 4, 8, ...) until `get(hi) >= target`, then binary-search `[hi/2, hi]` → `O(log pos)`. Same trick for searching in an infinite sorted stream.

### 4.10 Pattern recognition: which technique when

| Problem wording clue | Technique |
|----------------------|-----------|
| "contiguous subarray/substring" + size k | Fixed sliding window |
| "longest/shortest subarray/substring with condition" | Variable sliding window |
| "at most/exactly k distinct/…" | Window + hash-map counts |
| "max/min in every window of size k" | Monotonic deque |
| sorted array + "pair/triple summing to…" | Opposite-ends two pointers |
| "remove/move/partition in place" | Slow/fast two pointers |
| "cycle" / "find duplicate (values in [1,n])" | Floyd fast/slow |
| "sorted" + "find/first/last/count" | Binary search (lower/upper bound) |
| "minimize the maximum" / "max feasible / min capacity/speed" | Binary search on the answer |
| "rotated sorted" | Modified binary search |
| sorted 2D matrix | Staircase or 1-D binary search |

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Opposite-ends two pointers (two-sum on sorted array, target 10)

```
value:  2  3  4  6  8  11
index:  L              R
2+11=13 >10 -> move R left
        L           R
2+8 =10 == target -> FOUND (indices 0,4)
```

### 5.2 Variable sliding window (longest substring w/o repeat) on "abcabcbb"

```
s = a b c a b c b b
    [a]                 window "a"      len1
    [a b]               "ab"            len2
    [a b c]             "abc"           len3  (best)
      shrink: 'a' repeats -> move left past first 'a'
      [b c a]           "bca"           len3
        [c a b]         "cab"           len3
          ...           each step add right, shrink until valid
best length = 3
```

### 5.3 Monotonic deque for sliding window maximum (k=3) on [1,3,-1,-3,5,3]

```
window [1,3,-1]  deque(idx by value desc): [3,-1] front=3  -> max 3
window [3,-1,-3] deque: [3,-1,-3] front=3            -> max 3
window [-1,-3,5] 5 pops all smaller -> deque:[5]      -> max 5
window [-3,5,3]  3 < 5 stays behind -> deque:[5,3]    -> max 5
maxes = 3 3 5 5
```

### 5.4 Floyd's cycle detection

```
1 -> 2 -> 3 -> 4 -> 5
          ^         |
          |_________|        (5 points back to 3)

slow +1, fast +2:
 step1 slow=2 fast=3
 step2 slow=3 fast=5
 step3 slow=4 fast=4   <- MEET inside cycle -> cycle exists
find start: reset one to head, move both +1 -> meet at node 3 (entry)
```

### 5.5 Binary search on the answer (Koko: min speed to eat piles in H hours)

```
speeds:   1 2 3 4 5 6 7 8 ...        feasible(speed)= hours_needed <= H ?
feasible: F F F T T T T T ...        (monotone: faster -> fewer hours -> still feasible)
                ^ boundary = answer (smallest speed that finishes in time)
binary search the first T.
```

---

## 6. Syntax Reference

```cpp
#include <vector>
#include <string>
#include <deque>
#include <unordered_map>
#include <algorithm>

// --- Opposite-ends two pointers (sorted) ---
int l = 0, r = (int)a.size() - 1;
while (l < r) {
    int s = a[l] + a[r];
    if (s == target) { /* found */ break; }
    else if (s < target) ++l; else --r;
}

// --- Slow/fast in-place (remove duplicates from sorted vector) ---
int slow = 0;
for (int fast = 1; fast < (int)a.size(); ++fast)
    if (a[fast] != a[slow]) a[++slow] = a[fast];
// new length = slow + 1

// --- Fixed-size window sum ---
long long sum = 0; int k = 3;
for (int r = 0; r < (int)a.size(); ++r) {
    sum += a[r];
    if (r >= k - 1) { /* use sum for window [r-k+1, r] */ sum -= a[r - k + 1]; }
}

// --- Variable window (longest with constraint) ---
int left = 0; std::unordered_map<char,int> cnt; int best = 0;
for (int right = 0; right < (int)s.size(); ++right) {
    ++cnt[s[right]];
    while (/* window invalid */ cnt[s[right]] > 1) { --cnt[s[left]]; ++left; }
    best = std::max(best, right - left + 1);
}

// --- Monotonic deque (window maximum) ---
std::deque<int> dq;   // stores indices, values decreasing
for (int i = 0; i < (int)a.size(); ++i) {
    while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back();
    dq.push_back(i);
    if (dq.front() <= i - k) dq.pop_front();
    if (i >= k - 1) { /* a[dq.front()] is window max */ }
}

// --- Binary search on the answer ---
int lo = MIN_ANS, hi = MAX_ANS;
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (feasible(mid)) hi = mid; else lo = mid + 1;
}
// lo == smallest feasible answer
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Two-sum on a sorted array (opposite-ends two pointers)

```cpp
// two_sum_sorted.cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> a = {2, 3, 4, 6, 8, 11};
    int target = 10, l = 0, r = static_cast<int>(a.size()) - 1;
    while (l < r) {
        int s = a[l] + a[r];
        if (s == target) { std::cout << "indices " << l << "," << r
                                     << " values " << a[l] << "+" << a[r] << '\n'; break; }
        else if (s < target) ++l;   // need a bigger sum
        else --r;                    // need a smaller sum
    }
}
```

Expected output:

```text
indices 0,4 values 2+8
```

### Example 2 — Longest substring without repeating characters (variable window)

```cpp
// longest_unique.cpp
#include <iostream>
#include <string>
#include <unordered_map>
#include <algorithm>

int main() {
    std::string s = "abcabcbb";
    std::unordered_map<char,int> last;   // char -> last index seen
    int left = 0, best = 0;
    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        auto it = last.find(s[right]);
        if (it != last.end() && it->second >= left)
            left = it->second + 1;        // jump left past the previous occurrence
        last[s[right]] = right;
        best = std::max(best, right - left + 1);
    }
    std::cout << "longest = " << best << '\n';   // "abc" -> 3
}
```

Expected output:

```text
longest = 3
```

### Example 3 — Minimum window that sums to at least target (shortest variable window)

```cpp
// min_subarray_sum.cpp
#include <iostream>
#include <vector>
#include <climits>

int main() {
    std::vector<int> a = {2, 3, 1, 2, 4, 3};
    int target = 7, left = 0, best = INT_MAX;
    long long sum = 0;
    for (int right = 0; right < static_cast<int>(a.size()); ++right) {
        sum += a[right];
        while (sum >= target) {              // shrink while still valid
            best = std::min(best, right - left + 1);
            sum -= a[left++];
        }
    }
    std::cout << "min length = " << (best == INT_MAX ? 0 : best) << '\n'; // [4,3] -> 2
}
```

Expected output:

```text
min length = 2
```

### Example 4 — Sliding window maximum (monotonic deque, O(n))

```cpp
// window_max.cpp
#include <iostream>
#include <vector>
#include <deque>

int main() {
    std::vector<int> a = {1, 3, -1, -3, 5, 3, 6, 7};
    int k = 3;
    std::deque<int> dq;                       // indices, a[] decreasing front->back
    std::vector<int> out;
    for (int i = 0; i < static_cast<int>(a.size()); ++i) {
        while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back(); // maintain decreasing
        dq.push_back(i);
        if (dq.front() <= i - k) dq.pop_front();                   // drop out-of-window
        if (i >= k - 1) out.push_back(a[dq.front()]);              // front is the max
    }
    for (int x : out) std::cout << x << ' ';
    std::cout << '\n';
}
```

Expected output:

```text
3 3 5 5 6 7
```

### Example 5 — Linked-list cycle detection & start (Floyd)

```cpp
// floyd_cycle.cpp
#include <iostream>

struct Node { int val; Node* next; };

Node* detectCycleStart(Node* head) {
    Node* slow = head; Node* fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {                    // meeting point -> cycle exists
            Node* p = head;
            while (p != slow) { p = p->next; slow = slow->next; }
            return p;                          // cycle entry
        }
    }
    return nullptr;                            // no cycle
}

int main() {
    Node n5{5,nullptr}, n4{4,&n5}, n3{3,&n4}, n2{2,&n3}, n1{1,&n2};
    n5.next = &n3;                             // create cycle: 5 -> 3
    Node* start = detectCycleStart(&n1);
    std::cout << (start ? "cycle starts at value " : "no cycle")
              << (start ? std::to_string(start->val) : "") << '\n';
}
```

Expected output:

```text
cycle starts at value 3
```

### Example 6 — Binary search on the answer (Koko eating bananas)

```cpp
// koko.cpp
#include <iostream>
#include <vector>
#include <algorithm>

bool canFinish(const std::vector<int>& piles, int speed, int H) {
    long long hours = 0;
    for (int p : piles) hours += (p + speed - 1) / speed;  // ceil(p/speed)
    return hours <= H;
}

int minSpeed(const std::vector<int>& piles, int H) {
    int lo = 1, hi = *std::max_element(piles.begin(), piles.end());
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canFinish(piles, mid, H)) hi = mid;   // feasible -> try slower
        else lo = mid + 1;                         // too slow -> speed up
    }
    return lo;                                     // smallest feasible speed
}

int main() {
    std::vector<int> piles = {3, 6, 7, 11};
    std::cout << "min speed (H=8) = " << minSpeed(piles, 8) << '\n';   // 4
}
```

Expected output:

```text
min speed (H=8) = 4
```

### Example 7 — Search in a rotated sorted array

```cpp
// rotated_search.cpp
#include <iostream>
#include <vector>

int search(const std::vector<int>& a, int target) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                       // left half sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                     // right half sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}

int main() {
    std::vector<int> a = {4, 5, 6, 7, 0, 1, 2};
    std::cout << "index of 0 = " << search(a, 0) << '\n';   // 4
    std::cout << "index of 3 = " << search(a, 3) << '\n';   // -1
}
```

Expected output:

```text
index of 0 = 4
index of 3 = -1
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 3's minimum-window** on `a = {2,3,1,2,4,3}`, `target = 7`. Invariant: `sum` always equals the sum of `a[left..right]`; whenever `sum >= target`, the window is *valid* and we try to shrink it to find the shortest valid window.

```
right=0 a=2: sum=2                 (2<7, no shrink)
right=1 a=3: sum=5                 (5<7)
right=2 a=1: sum=6                 (6<7)
right=3 a=2: sum=8  >=7 VALID
        window [0,3] len4 -> best=4
        shrink: sum-=a[0]=2 -> sum=6, left=1   (6<7 stop)
right=4 a=4: sum=10 >=7 VALID
        window [1,4] len4 -> best stays 4
        shrink: sum-=a[1]=3 -> sum=7, left=2   (7>=7 still valid!)
        window [2,4] len3 -> best=3
        shrink: sum-=a[2]=1 -> sum=6, left=3   (6<7 stop)
right=5 a=3: sum=9  >=7 VALID
        window [3,5] len3 -> best stays 3
        shrink: sum-=a[3]=2 -> sum=7, left=4   (7>=7 valid)
        window [4,5] len2 -> best=2
        shrink: sum-=a[4]=4 -> sum=3, left=5   (3<7 stop)
end -> best = 2  (subarray [4,3])
```

Why is this `O(n)` despite the inner `while`? `left` only ever *increases*, and it can increase at most `n` times total across the whole run. `right` also advances `n` times. So the combined pointer movement is at most `2n` steps → **`O(n)` amortized**. Each element is added to `sum` once and subtracted once. This amortized argument is the heart of why sliding window beats the `O(n²)` brute force of trying every subarray.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++17/20) |
|--------|-------------------|-------------------|
| Window state map | `std::map<char,int>` (O(log n) ops) | `std::unordered_map` (O(1) avg) |
| Deque | `std::deque` (available) | same, plus `ranges` helpers |
| Structured pairs | `std::pair` + `.first/.second` | structured bindings `auto [l,r]` |
| Binary search boundary | hand-written | `std::lower_bound`/`ranges::lower_bound` |
| `max_element` for range | iterator | `std::ranges::max(piles)` |
| Fixed-size char count | `int cnt[256]` | still great (fastest); or `std::array<int,256>` |

Modern flavor of a fixed-alphabet window (fastest, cache-friendly):

```cpp
std::array<int, 128> cnt{};   // ASCII counts, zero-initialized
// ... update cnt[s[right]]++ / cnt[s[left]]-- ...
```

`std::array<int,128>` beats `unordered_map<char,int>` for ASCII windows — no hashing, contiguous memory.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Window map | `unordered_map`/`array` | manual array | `HashMap`/`int[]` | `HashMap`/`[i32;N]` | `dict`/`collections.Counter` |
| Deque | `std::deque` | manual ring buffer | `ArrayDeque` | `VecDeque` | `collections.deque` |
| Binary search | `lower_bound`/`upper_bound` | `bsearch` | `Arrays.binarySearch`/`Collections` | `binary_search`/`partition_point` | `bisect_left`/`bisect_right` |
| Two-pointer idioms | index or iterators | indices | indices | indices/slices | indices |
| Typical speed | fastest | fastest | fast | fastest | slower (use arrays, avoid per-char dict) |

**Big picture:** the patterns are language-agnostic; only the container names change. Python's `collections.Counter`/`deque` and `bisect` make these idioms terse; C++/Rust give the best constants. For fixed alphabets everyone falls back to a plain integer array for speed.

---

## 11. Compiler Behavior & Memory Implications

- **`unordered_map` cost** in windows: each insert/erase may hash + allocate a node. For ASCII/fixed alphabets, a stack `std::array<int,128>` avoids all allocation and hashing — often 3–5× faster and cache-resident.
- **`std::deque` layout:** a deque is a sequence of fixed-size chunks with a map of pointers; `push_back`/`pop_front` are `O(1)` amortized without moving other elements. Good for monotonic windows, but has more overhead than a `vector`; for very hot code a manual ring buffer can win.
- **Iterator vs index:** both compile to essentially the same code with `-O2`; indices are simplest for two-pointer arithmetic.
- **Overflow in sums:** window sums can exceed `int`; use `long long` for the running sum (a frequent silent bug).
- **Binary-search mid overflow:** `lo + (hi-lo)/2` (never `(lo+hi)/2`), especially for "binary search on the answer" where `hi` can be large (e.g., sum of an array).
- **Branch prediction:** two-pointer/window loops are highly predictable and vectorizable; monotonic-deque loops less so due to the inner `while`, but still `O(n)`.

---

## 12. Performance Considerations

- **Sliding window turns `O(n²)`/`O(n³)` into `O(n)`** by incremental updates — the biggest win. Always ask "can I move a boundary instead of recomputing?"
- **Amortized `O(n)`** holds even with an inner `while` as long as each pointer only advances (never resets backward).
- **Prefer arrays over hash maps** for bounded key sets (ASCII, small integers).
- **Monotonic deque gives `O(n)` window extrema**; a naive per-window scan is `O(nk)`, and a multiset/heap approach is `O(n log k)` — the deque is strictly better.
- **Floyd's cycle detection is `O(1)` space** vs the hash-set approach's `O(n)` — mention this in interviews.
- **Binary search on the answer** is `O(n log(range))`; keep the `feasible` check tight (usually a single `O(n)` pass). Widen the range only as needed to keep `log(range)` small.
- **Two-pointer requires order** (sorted input, or an invariant); if not sorted, sorting first costs `O(n log n)` — still often better than `O(n²)`.

---

## 13. Common Mistakes

- **Using two pointers on unsorted data** for opposite-ends sum problems — needs sorting or a hash-map approach instead.
- **Window sum overflow** — use `long long`.
- **Wrong shrink condition** — for *longest* window, shrink only while **invalid**; for *shortest*, shrink while **still valid**. Mixing them gives wrong answers.
- **Off-by-one in window length** — it's `right - left + 1`, not `right - left`.
- **Monotonic deque storing values instead of indices** — you need indices to know when an element leaves the window.
- **Forgetting to pop out-of-window front** in the deque (`dq.front() <= i - k`).
- **`feasible` predicate not monotonic** — binary search on the answer is invalid if feasibility isn't monotone; verify the monotonicity first.
- **Binary-search-on-answer wrong direction** — for "minimize", `feasible(mid) → hi=mid`; for "maximize", `feasible(mid) → lo=mid` (and use `mid = lo + (hi-lo+1)/2` to avoid infinite loop).
- **Fast/slow null deref** — check `fast && fast->next` before `fast->next->next`.
- **Resetting a pointer backward** inside a loop — destroys the `O(n)` amortization (accidental `O(n²)`).
- **"Exactly k distinct"** solved directly — use `atMost(k) - atMost(k-1)` instead.

---

## 14. Best Practices & Coding Standards

- **Name the invariant** in a comment: "window `[left,right]` always satisfies X."
- **Pick the right window template** (longest vs shortest) based on whether you shrink on invalid or on valid.
- **Use a fixed-size `array` counter** for bounded alphabets; `unordered_map` otherwise.
- **Store indices, not values, in monotonic deques.**
- **For binary search on the answer, write `feasible(x)` as a clean predicate** and verify monotonicity explicitly.
- **Guard integer types** — `long long` for sums, overflow-safe mid.
- **Prefer `std::lower_bound`/`partition_point`** over hand-rolled binary search when the data is a container.
- **Check the fast pointer** (`fast && fast->next`) to avoid null dereference.
- **Core Guidelines:** ES.107 (no reliance on UB), prefer standard algorithms, keep loop bodies simple and single-responsibility.
- Test edge cases: empty input, all-same elements, `k > n`, target unreachable, single element.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"Longest substring without repeating characters / with at most k distinct."* — Variable window + counts; expect `O(n)` and the amortization explanation.
- *"Minimum window substring."* — Shrink-while-valid window with a need/have counter — a canonical hard-medium.
- *"Sliding window maximum."* — Monotonic deque, `O(n)`; they want you to reject the `O(nk)` and `O(n log k)` versions.
- *"Detect a cycle / find the duplicate number."* — Floyd `O(1)` space; contrast with the hash-set `O(n)` space.
- *"Find min/max X such that a condition holds."* — Recognize **binary search on the answer**; design `feasible`.
- *"Search rotated array / 2D matrix / median of two sorted arrays."* — Modified binary search; median is the hardest (partition search, `O(log(min(m,n)))`).
- *"3-sum / container with most water."* — Two pointers after sorting.

**Real industry usage:** rate limiting and metrics use sliding windows (requests per minute, moving averages); streaming/analytics compute windowed aggregates; networking uses sliding-window flow control (TCP); databases and search use binary search over sorted indexes and "binary search on the answer" for capacity planning (autoscaling to the minimal instance count that meets SLA); log/stream processing uses two pointers for merge and dedup; cycle detection appears in garbage collectors and dependency-graph checks.

---

## 16. FAQs

**Q: When is it two pointers vs sliding window?**
A: Sliding window *is* a two-pointer technique specialized for contiguous ranges with an incremental window state. "Two pointers" more broadly includes opposite-ends and two-sequence patterns that aren't windows.

**Q: How do I know a sliding window is `O(n)` if it has a nested `while`?**
A: Because `left` (and `right`) only move forward and each at most `n` times total — the inner loop's total iterations across the whole run are bounded by `n`. That's amortized `O(n)`.

**Q: "At most k distinct" is easy, but "exactly k distinct"?**
A: `exactly(k) = atMost(k) − atMost(k−1)`. Compute two "at most" windows and subtract.

**Q: When can I binary-search something that isn't sorted?**
A: When there's a **monotone predicate** over the answer space (feasibility only flips once from false to true). Then binary-search the boundary — this is "binary search on the answer."

**Q: Why does Floyd's algorithm's second phase find the cycle start?**
A: Let the distance from head to cycle-entry be `a`, and the meeting point be `b` into the cycle. Math shows the head-to-entry distance equals the meeting-point-to-entry distance (mod cycle length), so advancing both by 1 makes them meet at the entry.

**Q: Monotonic deque — increasing or decreasing?**
A: For window **maximum**, keep values **decreasing** (front = max). For window **minimum**, keep values **increasing** (front = min).

**Q: Two pointers need a sorted array — what if I can't sort?**
A: Use a hash map (e.g., unsorted two-sum via `unordered_map`), or sort if order isn't semantically required and indices can be tracked.

**Q: How do I pick `mid` for "maximize" binary search on the answer?**
A: Use upper mid `mid = lo + (hi - lo + 1)/2` and `feasible(mid) → lo = mid`, else `hi = mid - 1`, to avoid an infinite loop.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. Sliding window typically reduces brute force from O(n²) to: A) O(1) B) O(n) C) O(log n) D) O(n log n)
2. Opposite-ends two pointers require the array to be: A) Unique B) Sorted (or ordered) C) Positive D) Even-length
3. For the *longest* valid window, you shrink while the window is: A) Valid B) Invalid C) Empty D) Full
4. For the *shortest* valid window, you shrink while the window is: A) Valid B) Invalid C) Empty D) Full
5. Sliding window maximum in O(n) uses a: A) Heap B) Monotonic deque C) BST D) Hash map
6. Window length for `[left, right]` is: A) right-left B) right-left+1 C) right+left D) left-right
7. Floyd's cycle detection space complexity: A) O(n) B) O(log n) C) O(1) D) O(n log n)
8. "Find min speed/capacity such that feasible" suggests: A) DP B) Binary search on the answer C) Greedy D) Sliding window
9. A monotonic deque for window MAX stores values in ___ order: A) increasing B) decreasing C) random D) sorted asc
10. Binary search on the answer requires the predicate to be: A) Sorted B) Monotonic C) Convex D) Linear
11. Searching a rotated sorted array is: A) O(n) B) O(log n) C) O(n log n) D) O(1)
12. Two-sum on an UNSORTED array is best done with: A) Two pointers B) Hash map C) Binary search D) Sorting only
13. Staircase search on a row/col-sorted matrix is: A) O(log mn) B) O(m+n) C) O(mn) D) O(m log n)
14. The deque in window-max stores: A) Values B) Indices C) Sums D) Pointers
15. Removing duplicates from a sorted array in place uses: A) Opposite ends B) Slow/fast C) Deque D) Binary search
16. "At most k distinct characters" window state is a: A) Deque B) Hash-map count C) Stack D) Heap
17. Which needs sorting first? A) Longest unique substring B) 3-sum via two pointers C) Window max D) Cycle detection
18. Exactly-k-distinct via windows equals: A) atMost(k)+atMost(k-1) B) atMost(k)-atMost(k-1) C) atMost(k)*2 D) atMost(k-1)
19. Median of two sorted arrays optimal complexity: A) O(m+n) B) O(log(m+n)) C) O(log(min(m,n))) D) O(mn)
20. For "maximize" binary search on the answer, to avoid infinite loop use mid = : A) lo+(hi-lo)/2 B) lo+(hi-lo+1)/2 C) (lo+hi)/2 D) hi-(hi-lo)/2

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> a{1,2,3,4,5}; int k=3; long long s=0,best=0;
  for(int r=0;r<5;++r){ s+=a[r]; if(r>=k-1){ best=std::max(best,s); s-=a[r-k+1]; } }
  std::cout<<best; }
```
2.
```cpp
#include <iostream>
#include <string>
#include <unordered_map>
#include <algorithm>
int main(){ std::string s="aab"; std::unordered_map<char,int> c; int l=0,best=0;
  for(int r=0;r<(int)s.size();++r){ c[s[r]]++;
    while(c[s[r]]>1){ c[s[l]]--; l++; } best=std::max(best,r-l+1);} std::cout<<best; }
```
3.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> a{1,1,2,2,3}; int slow=0;
  for(int f=1;f<5;++f) if(a[f]!=a[slow]) a[++slow]=a[f];
  std::cout<<slow+1; }
```
4.
```cpp
#include <iostream>
#include <vector>
#include <deque>
int main(){ std::vector<int> a{4,2,12,3,8}; int k=2; std::deque<int> dq;
  std::vector<int> o;
  for(int i=0;i<5;++i){ while(!dq.empty()&&a[dq.back()]<=a[i])dq.pop_back();
    dq.push_back(i); if(dq.front()<=i-k)dq.pop_front();
    if(i>=k-1)o.push_back(a[dq.front()]); }
  for(int x:o)std::cout<<x<<' '; }
```
5.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> a{2,3,4,6,8}; int t=10,l=0,r=4;
  while(l<r){ int s=a[l]+a[r]; if(s==t){std::cout<<l<<r;break;}
    else if(s<t)++l; else --r; } }
```
6.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> a{1,2,3,4,5};
  std::cout << (std::lower_bound(a.begin(),a.end(),3)-a.begin()); }
```
7.
```cpp
#include <iostream>
int main(){ int lo=1,hi=8;
  auto feasible=[](int x){ return x>=4; };
  while(lo<hi){ int mid=lo+(hi-lo)/2; if(feasible(mid)) hi=mid; else lo=mid+1; }
  std::cout<<lo; }
```
8.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> a{4,5,6,7,0,1,2}; int t=0,lo=0,hi=6,ans=-1;
  while(lo<=hi){ int m=lo+(hi-lo)/2; if(a[m]==t){ans=m;break;}
    if(a[lo]<=a[m]){ if(a[lo]<=t&&t<a[m])hi=m-1; else lo=m+1; }
    else { if(a[m]<t&&t<=a[hi])lo=m+1; else hi=m-1; } }
  std::cout<<ans; }
```
9.
```cpp
#include <iostream>
#include <vector>
#include <climits>
int main(){ std::vector<int> a{2,3,1,2,4,3}; int t=7,l=0,best=INT_MAX; long long s=0;
  for(int r=0;r<6;++r){ s+=a[r]; while(s>=t){ best=std::min(best,r-l+1); s-=a[l++]; } }
  std::cout<<best; }
```
10.
```cpp
#include <iostream>
#include <string>
int main(){ std::string s="abba"; int l=0,r=3; bool pal=true;
  while(l<r){ if(s[l]!=s[r]){pal=false;break;} ++l;--r; }
  std::cout<<std::boolalpha<<pal; }
```

### 17.3 Debugging (10)

1.
```cpp
// window length wrong
best = std::max(best, right - left);   // should be ?
```
2.
```cpp
// two pointers on unsorted array for two-sum
int l=0,r=n-1; while(l<r){ if(a[l]+a[r]==t)... else if(a[l]+a[r]<t)++l; else --r; }
// a is unsorted
```
3.
```cpp
// sliding window sum overflow
int s=0; for(...) s+=a[r]; // a[r] up to 1e9, window large
```
4.
```cpp
// monotonic deque storing values
std::deque<int> dq; // pushes a[i], can't detect out-of-window
```
5.
```cpp
// binary search on answer, wrong direction for "minimize"
if(feasible(mid)) lo=mid+1; else hi=mid;  // returns wrong boundary
```
6.
```cpp
// fast/slow null deref
while(fast->next->next){ slow=slow->next; fast=fast->next->next; }
```
7.
```cpp
// shortest window shrinks on invalid (should be valid)
while(sum < target){ best=min(best,r-l+1); sum-=a[l++]; }
```
8.
```cpp
// mid overflow in binary search on answer (hi = sum of array = 2e9)
int mid=(lo+hi)/2;
```
9.
```cpp
// longest unique substring: left not advanced correctly
if(seen.count(s[r])) left = seen[s[r]]; // should be +1 and bounded
seen[s[r]]=r;
```
10.
```cpp
// window: forgot to remove leaving element (fixed size k)
for(int r=0;r<n;++r){ sum+=a[r]; if(r>=k-1) best=max(best,sum); } // never subtracts
```

### 17.4 Coding (10)

1. Remove duplicates from a sorted array in place; return new length (slow/fast).
2. Move all zeroes to the end while keeping order (slow/fast).
3. Valid palindrome ignoring non-alphanumerics and case (two pointers).
4. Maximum average subarray of fixed length k (fixed window).
5. Longest substring with at most k distinct characters (variable window + map).
6. Minimum window substring containing all chars of a pattern (need/have counters).
7. Sliding window minimum in O(n) (monotonic deque).
8. Find the duplicate number in `[1,n]` array of `n+1` ints using Floyd (O(1) space).
9. 3-sum: all unique triplets summing to zero (sort + two pointers).
10. Capacity to ship packages within D days (binary search on the answer).

### 17.5 Advanced Coding (5)

1. Minimum window substring in `O(n)` returning the actual substring; handle duplicates in the pattern.
2. Median of two sorted arrays in `O(log(min(m,n)))` (partition binary search).
3. Longest substring with at most two distinct characters, then generalize to k; compare complexities.
4. Subarrays with exactly K distinct integers using `atMost(K) - atMost(K-1)`.
5. Aggressive cows / minimize the maximum distance: place `c` cows in `n` stalls to maximize the minimum gap (binary search on the answer, "maximize" variant).

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Longest substring with at most k distinct characters — then exactly k." *Expected: variable window; exactly = atMost(k)-atMost(k-1).*
2. **(Amazon)** "Given daily temperatures, find, for each day, days until a warmer temperature." *Expected: monotonic stack (relative to monotonic deque idea).*
3. **(Meta)** "Detect if a linked list has a cycle and return its length." *Expected: Floyd, then loop once around from the meeting point.*
4. **(Microsoft)** "Split an array into m subarrays minimizing the largest subarray sum." *Expected: binary search on the answer with a greedy feasibility check.*
5. **(Bloomberg)** "Moving average / max over the last k ticks of a price stream." *Expected: fixed window sum + monotonic deque for max.*
6. **(Apple)** "Search a 2D matrix sorted row- and column-wise." *Expected: staircase O(m+n) from top-right.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑A, 5‑B, 6‑B, 7‑C, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑C, 20‑B.

**Output Prediction:**
1. `12` (windows of 3: 1+2+3=6, 2+3+4=9, 3+4+5=12 → max 12).
2. `2` ("aab": longest without repeat is "ab" → 2).
3. `3` (unique values 1,2,3 → new length 3).
4. `4 12 12 8` (window max for k=2 over [4,2,12,3,8]: max(4,2)=4, max(2,12)=12, max(12,3)=12, max(3,8)=8).
5. `04` (indices 0 and 4: 2+8=10).
6. `2` (lower_bound(3) at index 2).
7. `4` (first x with x>=4).
8. `4` (index of 0 in rotated array).
9. `2` (min length subarray summing ≥7 is [4,3] → 2).
10. `true` ("abba" is a palindrome).

**Debugging:**
1. Length is `right - left + 1`.
2. Two pointers need sorted input; sort first (tracking original indices) or use a hash map.
3. `int` sum overflows; use `long long`.
4. Store **indices** in the deque so you can pop when `front <= i - k`.
5. For "minimize", `feasible(mid) → hi = mid; else lo = mid + 1;`. The code has it backwards.
6. `fast->next->next` dereferences without null checks; guard `while(fast && fast->next)`.
7. Shortest window shrinks while **valid** (`sum >= target`), recording min; condition is inverted.
8. `(lo+hi)/2` overflows when `hi ~ 2e9`; use `lo + (hi-lo)/2` and `long long` if needed.
9. `left = max(left, seen[s[r]] + 1)` — must add 1 and never move left backward.
10. Fixed window must subtract the leaving element: `sum -= a[r-k+1]` after recording.

**Coding (reference sketches):**
1. `slow=0; for f=1..n-1: if(a[f]!=a[slow]) a[++slow]=a[f]; return slow+1;`
2. `slow=0; for f: if(a[f]!=0) swap(a[slow++],a[f]);`
3. Two pointers skipping non-alnum, compare `tolower`; advance inward.
4. Fixed window sum; `best = max(best, sum)`; divide by k at the end.
5. Expand right, `cnt[c]++`; while `cnt.size()>k` shrink from left; track max length.
6. `need` = pattern counts, `have` = matched count; expand to satisfy, shrink while valid, track min window.
7. Monotonic **increasing** deque; front is the min.
8. Treat values as `next` pointers; Floyd to find meeting, then reset to entry = duplicate.
9. Sort; for each `i`, two-pointer `l=i+1,r=n-1`; skip duplicates for uniqueness.
10. `lo=max(weights), hi=sum(weights)`; `feasible(cap)` counts days greedily ≤ D; find smallest feasible.

**Advanced (sketches):**
1. Track `formed` vs `required` distinct-with-counts; when all formed, shrink and record `(len, left)`; return the best substring.
2. Binary search partition of the smaller array so left halves have `(m+n+1)/2` elements and `maxLeft ≤ minRight`; median from the boundary values.
3. Same window with `cnt.size() ≤ k`; both are `O(n)`; k just changes the map size bound.
4. Two `atMost` passes; subtract counts.
5. "Maximize the minimum gap": `feasible(gap)` = can place all cows with ≥ gap spacing (greedy); binary-search the largest feasible gap using upper-mid.

---

## 18. Memory Tricks

- **Sliding window = "add front, drop back."**
- **Longest window: "shrink when broken"; Shortest window: "shrink while it still works."**
- **Two pointers converge: "too big → move right in; too small → move left out"** (on sorted data).
- **Deque for window MAX = "keep it DECREASING, front is the boss."** (min → increasing).
- **Floyd = "Tortoise +1, Hare +2; if they meet, there's a loop."**
- **Binary search on answer: "FFFFTTTT — find the flip."**
- **Rotated array: "one half is always sorted — search the half that contains the target."**
- **"Exactly k = atMost(k) − atMost(k−1)."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Two pointers, sliding window, and binary search all avoid brute-force recomputation by moving indices monotonically and updating a small state incrementally. Two pointers come in three flavors: opposite-ends (sorted arrays, pair/triple sums), slow/fast (in-place partition, cycle detection), and two-sequence merges. Sliding window handles contiguous-range problems: fixed-size windows update by adding the entering and removing the leaving element; variable windows expand then shrink — shrinking on *invalid* for longest-window problems and on *still-valid* for shortest-window problems — all in amortized `O(n)`. The window state is a running sum, a hash-map/array of counts, or a monotonic deque for `O(n)` window extrema. Floyd's tortoise-and-hare detects cycles and their start in `O(1)` space. Binary search generalizes beyond sorted arrays to any monotone predicate — "binary search on the answer" finds the minimal/maximal feasible value — and extends to rotated arrays, sorted matrices, and unbounded spaces via exponential expansion.

**Pointer-based recap:**
- → **All three:** advance pointers monotonically, update state in `O(1)` amortized.
- → **Two pointers:** opposite-ends (sorted, sums), slow/fast (in-place, cycles), two-sequence (merge).
- → **Fixed window:** add entering, remove leaving; `O(n)`.
- → **Variable window:** expand-then-shrink; longest → shrink on invalid; shortest → shrink while valid.
- → **Window state:** sum / hash-count / **monotonic deque** (extrema in `O(n)`).
- → **Monotonic deque:** decreasing for max, increasing for min; store **indices**.
- → **Floyd:** slow+1, fast+2; meet ⇒ cycle; reset to head to find entry; `O(1)` space.
- → **Binary search = boundary of a monotone predicate (FFFF|TTTT).**
- → **Binary search on the answer:** minimal/maximal feasible `x`; `O(n log range)`.
- → **Variants:** rotated array (search the sorted half), 2D staircase (`O(m+n)`), unbounded (exponential then binary).

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────── SLIDING WINDOW / TWO POINTERS / BINARY SEARCH CHEAT SHEET ────────────┐
│ TWO POINTERS                                                                        │
│   opposite-ends (SORTED): l=0,r=n-1; sum<t ->l++ ; sum>t ->r--                      │
│   slow/fast in-place: slow marks boundary, fast scans (dedup, move zeros)           │
│   two-sequence: advance the smaller head (merge, intersection)                      │
│                                                                                    │
│ SLIDING WINDOW  (amortized O(n): pointers only move forward)                        │
│   fixed k : add a[r]; if r>=k-1 { use; remove a[r-k+1] }                            │
│   longest : for r: add; while INVALID shrink left; best=max(r-left+1)               │
│   shortest: for r: add; while VALID { best=min(r-left+1); shrink left }             │
│   state: running sum | array<int,128>/hash counts | MONOTONIC DEQUE (extrema)       │
│   window max: deque decreasing, store indices, pop front if <= i-k                  │
│   exactly k distinct = atMost(k) - atMost(k-1)                                      │
│                                                                                    │
│ FLOYD CYCLE: slow+1, fast+2 ; meet => cycle ; reset one to head, +1 each => entry   │
│   O(1) space (beats hash set)                                                       │
│                                                                                    │
│ BINARY SEARCH = find boundary of monotone predicate  F F F | T T T                  │
│   mid = lo + (hi-lo)/2   (overflow-safe)                                            │
│   minimize x: feasible(mid)? hi=mid : lo=mid+1  -> return lo                        │
│   maximize x: mid=lo+(hi-lo+1)/2; feasible? lo=mid : hi=mid-1 -> return lo          │
│   rotated: search the sorted half | 2D staircase O(m+n) | unbounded: expand then bs │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Sliding window* = amortized `O(n)` because pointers only move forward.
- *Longest window* shrinks on **invalid**; *shortest* shrinks while **valid**.
- *Window max in `O(n)`* = monotonic **decreasing** deque of indices.
- *Floyd* = tortoise+hare, `O(1)` space cycle detection.
- *Binary search on the answer* = find the boundary of a monotone `feasible(x)`.
- *Rotated array* = one half is always sorted; search the half containing the target.

---

*End of Chapter 57. Next: [Chapter 58 — Graph & Tree Algorithms](ch58-graph-tree-algorithms.md).*
