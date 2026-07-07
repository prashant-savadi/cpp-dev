# Week 7 Revision — Data Structures & Algorithms

> **Scope:** Chapters 45–59 (S12 Data Structures + S13 Algorithms) · **Exit milestone:** *"I solve mediums cleanly under time pressure."*
>
> This is your last-mile review for Week 7: a Revision Sheet, Formula Sheet, Cheat Sheet (complexity tables + pattern-recognition guide), Flash Cards, Common Mistakes, Top 50 Interview Questions (with brief answers), Top Coding Questions, and a full Mock Interview. Use it the day before an interview. For depth, jump back to the chapter linked beside each topic.

---

## Table of Contents
1. [Revision Sheet (per-topic quick recall)](#1-revision-sheet)
2. [Formula Sheet](#2-formula-sheet)
3. [Cheat Sheet — Complexity Tables + Pattern Recognition](#3-cheat-sheet)
4. [Flash Cards](#4-flash-cards)
5. [Common Mistakes (whole week)](#5-common-mistakes)
6. [Top 50 Interview Questions (with brief answers)](#6-top-50-interview-questions)
7. [Top Coding Questions](#7-top-coding-questions)
8. [Mock Interview — Week 7](#8-mock-interview--week-7)

---

## 1. Revision Sheet

### Data Structures (Ch 45–53)

- **Arrays & Strings** ([Ch 45](ch45-arrays-strings-linked-lists.md)) — contiguous, `O(1)` random access, `O(n)` insert/delete in the middle. `std::vector` amortized `O(1)` `push_back` (doubling). Strings are char arrays; watch for SSO (small string optimization).
- **Linked Lists** ([Ch 45](ch45-arrays-strings-linked-lists.md)) — `O(1)` insert/delete given the node, `O(n)` search. Singly vs doubly. Master reverse, cycle detection, merge, middle (fast/slow).
- **Stacks & Queues & Deques** ([Ch 46](ch46-stacks-queues-deques.md)) — LIFO / FIFO / double-ended. Uses: parsing, undo, BFS (queue), monotonic stack/deque.
- **Hash Tables** ([Ch 47](ch47-hash-tables.md)) — `O(1)` average insert/find/erase; collisions via chaining/open addressing; load factor & rehashing. `unordered_map`/`unordered_set`.
- **Trees, BST, AVL, Red-Black** ([Ch 48](ch48-trees-bst-avl.md)) — BST search/insert `O(h)`; balanced trees keep `h = O(log n)`. In-order of a BST is sorted. `std::map`/`std::set` are red-black trees.
- **Heaps & Priority Queues** ([Ch 49](ch49-heaps-priority-queues.md)) — complete binary tree; `O(log n)` push/pop, `O(1)` top; build-heap `O(n)`. `std::priority_queue` (max by default).
- **Tries** ([Ch 50](ch50-tries.md)) — prefix trees; `O(L)` insert/search by key length `L`; autocomplete, dictionaries.
- **Segment / Fenwick Trees** ([Ch 51](ch51-segment-fenwick-trees.md)) — range queries + point/range updates in `O(log n)`; Fenwick (BIT) uses `x & -x`.
- **Graphs & Union-Find** ([Ch 52](ch52-graphs-union-find.md)) — adjacency list/matrix; DSU with path compression + union by rank ≈ `O(α(n))`.
- **LRU / LFU Cache** ([Ch 53](ch53-lru-lfu-cache.md)) — hashmap + doubly linked list for `O(1)` `get`/`put`.

### Algorithms (Ch 54–59)

- **Sorting & Searching** ([Ch 54](ch54-sorting-searching.md)) — `std::sort` = introsort (`O(n log n)`); merge (stable), quick (fast avg), heap (worst-case guarantee); counting/radix (linear, bounded keys). Binary search `O(log n)`; `lower_bound`/`upper_bound`.
- **Recursion, Backtracking & D&C** ([Ch 55](ch55-recursion-backtracking.md)) — base + recursive case; recursion tree/Master Theorem; backtracking = choose/explore/undo + prune; D&C = divide/conquer/combine.
- **Greedy & DP** ([Ch 56](ch56-greedy-dp.md)) — greedy needs greedy-choice (prove by exchange); DP needs optimal substructure + overlapping subproblems (memoize/tabulate); families: knapsack, coin change, LIS, LCS/edit, interval, grid, tree, bitmask.
- **Sliding Window, Two Pointers & Binary Search Patterns** ([Ch 57](ch57-sliding-window-two-pointers-binary-search.md)) — amortized `O(n)` window; opposite-ends/slow-fast/two-sequence pointers; Floyd cycle; binary search on the answer.
- **Graph & Tree Algorithms** ([Ch 58](ch58-graph-tree-algorithms.md)) — BFS/DFS; topo sort; Dijkstra/Bellman-Ford/Floyd-Warshall; MST (Kruskal/Prim); diameter; LCA (binary lifting).
- **Bit Manipulation** ([Ch 59](ch59-bit-manipulation.md)) — test/set/clear/toggle; `x&(x-1)`, `x&-x`; XOR tricks; bitmask sets; C++20 `<bit>`.

---

## 2. Formula Sheet

```text
GEOMETRIC / SERIES
  1 + 2 + 4 + ... + 2^(k)      = 2^(k+1) - 1
  1 + 2 + 3 + ... + n          = n(n+1)/2
  sum_{i=0}^{n} i^2            = n(n+1)(2n+1)/6
  log2(n!)                     = Θ(n log n)          (comparison-sort lower bound)

RECURRENCES (Master Theorem)  T(n) = a·T(n/b) + f(n),  w = n^(log_b a)
  f(n) = O(w^(1-ε))   -> Θ(w)                 (leaf-dominated)   [merge? no]
  f(n) = Θ(w·log^k n) -> Θ(w·log^(k+1) n)     (balanced)         [merge sort: Θ(n log n)]
  f(n) = Ω(w^(1+ε))   -> Θ(f(n)) (+regularity)(root-dominated)
  examples: merge a=2,b=2,f=n -> n log n ; binary search a=1,b=2,f=1 -> log n
            Karatsuba a=3,b=2,f=n -> n^1.585

HEAP INDEXING (0-based)
  parent(i) = (i-1)/2 ;  left(i) = 2i+1 ;  right(i) = 2i+2
  build-heap = O(n) ; push/pop = O(log n)

BINARY SEARCH
  mid = lo + (hi - lo)/2                       (overflow-safe)
  lower_bound: first index with a[i] >= x
  upper_bound: first index with a[i] >  x
  count(x)   = upper_bound - lower_bound

GRAPH SIZES
  tree edges = V - 1 ; MST edges = V - 1
  longest shortest-path length <= V - 1 edges (Bellman-Ford runs V-1 relaxations)

DP TRANSITIONS (memorize)
  0/1 knapsack : dp[i][w] = max(dp[i-1][w], v_i + dp[i-1][w-w_i])
  coin change  : dp[a]    = min(dp[a-c] + 1)          (unbounded, cap loop UP)
  LIS (n^2)    : dp[i]    = 1 + max(dp[j] : j<i, a[j]<a[i])
  LCS          : dp[i][j] = match ? dp[i-1][j-1]+1 : max(dp[i-1][j], dp[i][j-1])
  edit distance: dp[i][j] = match ? dp[i-1][j-1] : 1 + min(ins, del, replace)
  grid paths   : dp[i][j] = dp[i-1][j] + dp[i][j-1]
  interval     : dp[i][j] = opt over k of dp[i][k] (+) dp[k+1][j] (+) cost

BIT IDENTITIES
  -x = ~x + 1
  clear lowest set bit : x & (x-1)
  isolate lowest set bit: x & -x
  power of two         : x > 0 && (x & (x-1)) == 0
  low k bits mask      : (1u << k) - 1
```

---

## 3. Cheat Sheet

### 3.1 Data-structure operation complexities

| Structure | Access | Search | Insert | Delete | Notes |
|-----------|:------:|:------:|:------:|:------:|-------|
| Array / `vector` | O(1) | O(n) | O(n)* | O(n) | *push_back amortized O(1) |
| Linked list | O(n) | O(n) | O(1)† | O(1)† | †given the node |
| Stack / Queue | — | — | O(1) | O(1) | LIFO / FIFO |
| Hash table | — | O(1) avg | O(1) avg | O(1) avg | O(n) worst (collisions) |
| Balanced BST (`map`/`set`) | — | O(log n) | O(log n) | O(log n) | ordered, in-order sorted |
| Heap (`priority_queue`) | O(1) top | O(n) | O(log n) | O(log n) | build O(n) |
| Trie | — | O(L) | O(L) | O(L) | L = key length |
| Segment / Fenwick tree | — | O(log n) | O(log n) | O(log n) | range queries |
| Union-Find (DSU) | — | O(α(n)) | O(α(n)) | — | near-constant |

### 3.2 Sorting algorithms

| Algorithm | Best | Avg | Worst | Space | Stable | Note |
|-----------|------|-----|-------|-------|:------:|------|
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✅ | small/nearly-sorted |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | lists/external |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | fastest avg |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | worst-case guarantee |
| `std::sort` (introsort) | O(n log n) | O(n log n) | O(n log n) | O(log n) | ❌ | quick+heap+insertion |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(n+k) | ✅ | small int keys |
| Radix | O(d(n+b)) | " | " | O(n+b) | ✅ | fixed-width keys |

### 3.3 Shortest-path & graph algorithm picker

| Need | Algorithm | Complexity |
|------|-----------|-----------|
| Unweighted shortest path | BFS | O(V+E) |
| Non-negative weights (single src) | Dijkstra | O(E log V) |
| Negative edges / neg-cycle detect | Bellman-Ford | O(V·E) |
| All-pairs shortest paths | Floyd-Warshall | O(V³) |
| Order tasks with dependencies | Topological sort | O(V+E) |
| Min cost to connect all nodes | MST (Kruskal/Prim) | O(E log V) |
| Connectivity / cycle (undirected) | Union-Find or DFS | O(E α) / O(V+E) |
| LCA (many queries) | Binary lifting | O(n log n)/O(log n) |

### 3.4 Pattern-recognition guide ("when to use which")

| Problem clue | Technique | Chapter |
|--------------|-----------|:-------:|
| "sorted array" + find/first/last/count | Binary search / lower_bound | 54/57 |
| "contiguous subarray/substring" + size k | Fixed sliding window | 57 |
| "longest/shortest subarray with condition" | Variable sliding window | 57 |
| "max/min in every window of size k" | Monotonic deque | 57 |
| sorted array + "pair/triplet sum" | Opposite-ends two pointers | 57 |
| "remove/partition in place" | Slow/fast pointers | 57 |
| "cycle" / "find duplicate in [1,n]" | Floyd fast/slow | 57 |
| "minimize the max / max feasible / min speed" | Binary search on the answer | 57 |
| "all subsets/permutations/combinations" | Backtracking | 55 |
| "N-Queens / Sudoku / word search" | Backtracking + pruning | 55 |
| "count ways / min cost / can we reach" + overlap | Dynamic programming | 56 |
| "pick largest/earliest works" (provable) | Greedy | 56 |
| "shortest path / connected / order tasks" | BFS/DFS/topo/Dijkstra | 58 |
| "connect all / min spanning cost" | MST | 58 |
| "top-k / median / merge k lists" | Heap | 49/54 |
| "prefix / autocomplete" | Trie | 50 |
| "range sum/min with updates" | Segment/Fenwick tree | 51 |
| "O(1) get/put with eviction" | LRU (hashmap + DLL) | 53 |
| "unique element / power of two / flags / subsets" | Bit manipulation | 59 |

---

## 4. Flash Cards

> Cover the answer; recall it, then check.

**Q:** How is `std::sort` implemented?
**A:** Introsort — quicksort, switching to heapsort at deep recursion, insertion sort for small ranges. `O(n log n)` worst case, unstable.

**Q:** Overflow-safe binary-search midpoint?
**A:** `mid = lo + (hi - lo) / 2`.

**Q:** `lower_bound` vs `upper_bound`?
**A:** First index `>= x` vs first index `> x`. Count of x = `upper - lower`.

**Q:** Which sorts are stable?
**A:** Merge, insertion, bubble, counting, radix. (Not quick/heap/selection.)

**Q:** Backtracking's three steps?
**A:** Choose → explore (recurse) → un-choose (undo). Plus pruning.

**Q:** When memoize a recursion?
**A:** When subproblems overlap (recursion tree repeats). Turns exponential into polynomial.

**Q:** Master Theorem for `T(n)=2T(n/2)+O(n)`?
**A:** `Θ(n log n)` (case 2). It's merge sort.

**Q:** Greedy vs DP — deciding factor?
**A:** Greedy if a local choice is provably globally safe (exchange argument); else DP (compare all options).

**Q:** 0/1 knapsack space-optimized loop direction?
**A:** Iterate capacity **downward** (upward = unbounded knapsack).

**Q:** LIS in `O(n log n)`?
**A:** Maintain `tails[]`; for each x, `lower_bound` and replace/extend; answer = `tails.size()`.

**Q:** Why is sliding window `O(n)` despite an inner while?
**A:** Each pointer only moves forward, at most n times total → amortized O(n).

**Q:** Longest vs shortest window shrink rule?
**A:** Longest: shrink while **invalid**. Shortest: shrink while **still valid**.

**Q:** Monotonic deque for window max — order & contents?
**A:** Store **indices**; keep values **decreasing**; front is the max.

**Q:** Floyd cycle detection — steps & space?
**A:** slow+1, fast+2; meeting ⇒ cycle; reset one to head, +1 each ⇒ entry. O(1) space.

**Q:** Binary search on the answer — requirement?
**A:** A **monotone** feasibility predicate (F…FT…T); binary-search the boundary.

**Q:** BFS gives shortest paths when?
**A:** In unweighted graphs (mark visited on **enqueue**).

**Q:** Why can't Dijkstra handle negative edges?
**A:** It finalizes vertices greedily; a later negative edge could undercut a finalized distance.

**Q:** Bellman-Ford negative-cycle detection?
**A:** After V−1 relaxations, one more pass; any further relaxation ⇒ negative cycle.

**Q:** Floyd-Warshall loop order?
**A:** `k` (intermediate) is the **outermost** loop. `O(V³)`.

**Q:** Kruskal vs Prim?
**A:** Kruskal = sort edges + union-find (sparse); Prim = grow tree with a heap (dense). Both give MST.

**Q:** Tree diameter algorithm?
**A:** BFS/DFS from any node → farthest u; BFS/DFS from u → farthest distance = diameter.

**Q:** `x & (x-1)` and `x & -x`?
**A:** Clears the lowest set bit; isolates the lowest set bit.

**Q:** Power-of-two test?
**A:** `x > 0 && (x & (x-1)) == 0`.

**Q:** Find the unique element (others twice)?
**A:** XOR everything; pairs cancel.

**Q:** Bitmask precedence trap?
**A:** `(x & 1) == 0` — parenthesize; `==` binds tighter than `&`.

---

## 5. Common Mistakes

- **Non-strict-weak-ordering comparator** in `std::sort` (`<=`) → UB/crash. Use `<`.
- **Binary search on unsorted data** or `mid=(lo+hi)/2` overflow. Sort first; use `lo+(hi-lo)/2`.
- **Assuming `std::sort` is stable** — use `std::stable_sort`.
- **Missing/unreachable base case** in recursion → stack overflow.
- **Forgetting to undo** in backtracking → corrupted sibling branches.
- **No memoization** on overlapping subproblems → exponential blowup.
- **Applying greedy without proof** — test coins {1,3,4}, amount 6.
- **0/1 knapsack space-opt iterating capacity upward** (that's unbounded).
- **Sentinel overflow** — `INT_MAX + 1`; use `1e9`/guarded checks.
- **Window sum overflow** — use `long long`; window length is `right-left+1`.
- **Wrong window shrink condition** (longest vs shortest).
- **Monotonic deque storing values not indices** (can't drop out-of-window).
- **BFS marking visited at dequeue** → duplicate enqueues.
- **Dijkstra with negative edges** → wrong answers; use Bellman-Ford.
- **Floyd-Warshall wrong loop order** (`k` must be outermost).
- **Directed vs undirected edge** mistakes; forgetting `V-1` edges check for MST.
- **Recursive DFS on 10^6-node graph** → stack overflow; go iterative.
- **Bitwise precedence:** `x & 1 == 0` bug; **shifting ≥ width** and `1<<31` on signed int (UB); **use unsigned**.
- **`__builtin_ctz/clz(0)`** is UB — guard zero or use C++20 `<bit>`.

---

## 6. Top 50 Interview Questions

> Concise answers; follow the chapter link for full treatment.

1. **How does `std::sort` work?** Introsort: quicksort → heapsort (deep) + insertion sort (small); `O(n log n)`, unstable.
2. **Merge sort vs quicksort?** Merge: stable, `O(n log n)` always, `O(n)` space. Quick: in-place, fastest avg, `O(n²)` worst (fix with random pivot).
3. **Why is comparison sorting Ω(n log n)?** Decision tree needs `n!` leaves → height ≥ `log(n!) = Θ(n log n)`.
4. **When beat n log n?** Counting/radix/bucket for bounded/structured keys (no comparisons).
5. **Write binary search correctly.** `mid=lo+(hi-lo)/2`; pick `[lo,hi]` or `[lo,hi)` consistently; data must be sorted.
6. **lower_bound vs upper_bound?** First `>= x` vs first `> x`; count = difference.
7. **Find k-th largest?** `nth_element`/quickselect `O(n)` avg, or a size-k heap `O(n log k)`.
8. **Stable vs unstable sort — why care?** Multi-key sorting; use `stable_sort` to preserve equal-element order.
9. **Base vs recursive case?** Base stops recursion; recursive case shrinks toward base — required for termination.
10. **Solve `T(n)=2T(n/2)+O(n)`.** `Θ(n log n)` via Master Theorem case 2.
11. **What is backtracking?** DFS over partial solutions with choose/explore/undo + pruning.
12. **Subsets/permutations/combinations counts?** `2^n`, `n!`, `C(n,k)`.
13. **Convert recursion to iteration — why?** Avoid stack overflow; C++ doesn't guarantee tail-call optimization.
14. **Divide and conquer vs DP?** D&C: independent subproblems. DP: overlapping subproblems (cache them).
15. **When memoize?** When the recursion tree recomputes the same subproblem.
16. **Top-down vs bottom-up DP?** Same complexity; top-down lazy/recursive, bottom-up iterative/space-optimizable.
17. **DP design recipe?** State, Transition, Base, Order, Answer.
18. **0/1 knapsack recurrence?** `dp[i][w]=max(dp[i-1][w], v+dp[i-1][w-w])`; `O(nW)`.
19. **Coin change min coins?** `dp[a]=min(dp[a-c]+1)`; unbounded, cap loop upward.
20. **LIS in O(n log n)?** `tails[]` + `lower_bound`.
21. **LCS vs longest common substring?** Subsequence (gaps allowed) vs contiguous.
22. **Edit distance recurrence?** match → diagonal; else `1 + min(insert, delete, replace)`.
23. **Greedy vs DP — decide?** Prove greedy-choice (exchange) or find counterexample → DP.
24. **Greedy that fails?** Coin change {1,3,4} amount 6 (greedy 3, optimal 2); 0/1 knapsack.
25. **Activity selection greedy?** Sort by earliest finish; pick compatible.
26. **Huffman coding idea?** Repeatedly merge two least-frequent nodes (min-heap).
27. **Sliding window — why O(n)?** Pointers only move forward → amortized O(n).
28. **Longest substring without repeats?** Variable window + last-seen map; jump left past repeats.
29. **Minimum window substring?** Expand to satisfy need/have counts, shrink while valid.
30. **Sliding window maximum O(n)?** Monotonic decreasing deque of indices.
31. **Two-sum sorted vs unsorted?** Sorted: opposite-ends pointers. Unsorted: hash map.
32. **Detect a linked-list cycle?** Floyd tortoise+hare, O(1) space; reset to head for entry.
33. **Binary search on the answer — when?** Monotone feasibility predicate; find min/max feasible.
34. **Search rotated sorted array?** One half is sorted; search the half containing the target.
35. **Median of two sorted arrays?** Partition binary search, `O(log(min(m,n)))`.
36. **BFS vs DFS?** BFS: shortest unweighted paths, levels (queue). DFS: components, cycles, topo (stack/recursion).
37. **Topological sort + cycle detect?** Kahn (in-degree 0 queue); leftover vertices ⇒ cycle.
38. **Dijkstra — constraint & complexity?** Non-negative weights; `O(E log V)` with a min-heap.
39. **Bellman-Ford — when & complexity?** Negative edges / cycle detection; `O(VE)`.
40. **Floyd-Warshall?** All-pairs `O(V³)` DP; `k` outermost.
41. **MST algorithms?** Kruskal (union-find), Prim (heap); `V-1` edges via the cut property.
42. **Union-Find optimizations?** Path compression + union by rank ≈ `O(α(n))`.
43. **Tree diameter?** Two BFS/DFS (farthest, then farthest again).
44. **LCA fast queries?** Binary lifting: `O(n log n)` prep, `O(log n)` query.
45. **Bipartite check?** 2-coloring via BFS/DFS; conflict = odd cycle = not bipartite.
46. **Count set bits?** Kernighan `x&=x-1` loop or `std::popcount`.
47. **Power of two?** `x>0 && (x&(x-1))==0`.
48. **XOR uses?** Unique element, missing number, swap-no-temp, two uniques (via `x&-x`).
49. **Bitmask as a set?** union `|`, intersect `&`, diff `&~`; enumerate subsets `for(m<1<<n)`.
50. **Heap operations & build cost?** push/pop `O(log n)`, top `O(1)`, build-heap `O(n)`.

---

## 7. Top Coding Questions

> The highest-value problems to have solved cold before the interview. Each maps to a Week-7 technique.

**Arrays / Strings / Two Pointers / Window**
1. Two Sum (hash) / Two Sum II (sorted, two pointers).
2. Longest Substring Without Repeating Characters (variable window).
3. Minimum Window Substring (window + counts).
4. Sliding Window Maximum (monotonic deque).
5. 3Sum / Container With Most Water (two pointers).
6. Product of Array Except Self / Maximum Subarray (Kadane).
7. Merge Intervals / Insert Interval (sort + sweep).

**Binary Search**
8. Search in Rotated Sorted Array.
9. Find First/Last Position (lower/upper bound).
10. Koko Eating Bananas / Capacity to Ship Packages (binary search on the answer).
11. Median of Two Sorted Arrays.

**Linked List / Stack / Heap**
12. Reverse Linked List / Detect Cycle (Floyd).
13. Merge k Sorted Lists (heap).
14. LRU Cache (hashmap + DLL).
15. Kth Largest Element (heap / quickselect).
16. Valid Parentheses / Daily Temperatures (monotonic stack).

**Trees / Tries**
17. Binary Tree Level Order / Diameter of Binary Tree.
18. Validate BST / Lowest Common Ancestor.
19. Serialize/Deserialize Binary Tree.
20. Implement Trie / Word Search II.

**Recursion / Backtracking**
21. Subsets / Permutations / Combination Sum.
22. Generate Parentheses / Palindrome Partitioning.
23. N-Queens / Sudoku Solver.
24. Word Search.

**Dynamic Programming**
25. Climbing Stairs / House Robber.
26. Coin Change (min & #ways).
27. 0/1 Knapsack / Partition Equal Subset Sum.
28. Longest Increasing Subsequence.
29. Longest Common Subsequence / Edit Distance.
30. Unique Paths / Min Path Sum.
31. Word Break / Decode Ways.
32. Best Time to Buy/Sell Stock (with k transactions).

**Graphs**
33. Number of Islands (BFS/DFS flood fill).
34. Course Schedule I/II (topo sort).
35. Clone Graph.
36. Network Delay Time (Dijkstra).
37. Cheapest Flights Within K Stops (Bellman-Ford / BFS layers).
38. Number of Connected Components / Redundant Connection (union-find).
39. Word Ladder (BFS).
40. Min Cost to Connect All Points (MST).

**Bit Manipulation**
41. Single Number I/II/III (XOR / bit-count mod 3).
42. Number of 1 Bits / Counting Bits (DP).
43. Reverse Bits / Sum of Two Integers (no `+`).
44. Subsets via bitmask enumeration.

---

## 8. Mock Interview — Week 7

> Simulate a 45-minute loop: two mediums, think aloud, state complexity. Time yourself. Solutions follow.

### Problem 1 (≈20 min) — "Course Schedule II" (Graph + Topo Sort)

*There are `numCourses` labeled `0..n-1` and a list of prerequisite pairs `[a, b]` meaning you must take `b` before `a`. Return any valid order to finish all courses, or an empty array if impossible.*

**Expected approach:** Build a directed graph, compute in-degrees, run Kahn's BFS topological sort; if the produced order has fewer than `numCourses` vertices, a cycle exists → return empty. Complexity `O(V + E)`.

**Narration checklist:** identify it as a dependency-ordering problem → topo sort; mention cycle detection via `order.size() < n`; state `O(V+E)`.

```cpp
// mock_courses.cpp
#include <iostream>
#include <vector>
#include <queue>

std::vector<int> findOrder(int n, const std::vector<std::pair<int,int>>& prereq) {
    std::vector<std::vector<int>> g(n);
    std::vector<int> indeg(n, 0);
    for (auto& [a, b] : prereq) { g[b].push_back(a); ++indeg[a]; } // b -> a

    std::queue<int> q;
    for (int i = 0; i < n; ++i) if (indeg[i] == 0) q.push(i);

    std::vector<int> order;
    while (!q.empty()) {
        int u = q.front(); q.pop(); order.push_back(u);
        for (int v : g[u]) if (--indeg[v] == 0) q.push(v);
    }
    if (static_cast<int>(order.size()) != n) return {};   // cycle -> impossible
    return order;
}

int main() {
    auto order = findOrder(4, {{1,0},{2,0},{3,1},{3,2}});
    if (order.empty()) std::cout << "impossible\n";
    else { for (int c : order) std::cout << c << ' '; std::cout << '\n'; }
}
```

Compile & run:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic mock_courses.cpp -o mock_courses && ./mock_courses
```

Expected output (one valid order):

```text
0 1 2 3
```

### Problem 2 (≈20 min) — "Coin Change" (Dynamic Programming)

*Given coin denominations and an `amount`, return the fewest coins needed to make `amount`, or `-1` if impossible. Coins are unlimited.*

**Expected approach:** Bottom-up DP; `dp[a]` = min coins for amount `a`; `dp[0]=0`; `dp[a] = min(dp[a-c]+1)` over coins `c ≤ a`. Note greedy fails for arbitrary coin systems (mention the {1,3,4} counterexample). Complexity `O(amount × #coins)`.

**Narration checklist:** state why greedy is unsafe; define `dp` precisely; give the transition, base case, and answer; handle unreachable amounts with a sentinel.

```cpp
// mock_coin.cpp
#include <iostream>
#include <vector>
#include <algorithm>

int coinChange(const std::vector<int>& coins, int amount) {
    const int INF = 1e9;
    std::vector<int> dp(amount + 1, INF);
    dp[0] = 0;
    for (int a = 1; a <= amount; ++a)
        for (int c : coins)
            if (c <= a && dp[a - c] != INF)
                dp[a] = std::min(dp[a], dp[a - c] + 1);
    return dp[amount] == INF ? -1 : dp[amount];
}

int main() {
    std::cout << coinChange({1, 3, 4}, 6)  << '\n';   // 2  (3+3) -- greedy would say 3
    std::cout << coinChange({2}, 3)        << '\n';   // -1 (impossible)
    std::cout << coinChange({1, 2, 5}, 11) << '\n';   // 3  (5+5+1)
}
```

Compile & run:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic mock_coin.cpp -o mock_coin && ./mock_coin
```

Expected output:

```text
2
-1
3
```

### Bonus rapid-fire (≈5 min, verbal)

1. *"Detect a cycle in a linked list in O(1) space."* → Floyd's tortoise & hare.
2. *"Find the k-th largest without sorting."* → `nth_element`/quickselect, `O(n)` avg.
3. *"Shortest path with non-negative weights?"* → Dijkstra, `O(E log V)`.
4. *"Is 1024 a power of two — one expression?"* → `x>0 && (x&(x-1))==0` → true.
5. *"Longest substring with at most k distinct chars?"* → variable window + hash counts, `O(n)`.

### Self-assessment rubric

- [ ] Identified the correct technique within ~2 minutes for each problem.
- [ ] Stated time & space complexity correctly and justified it.
- [ ] Handled edge cases (empty input, impossible/unreachable, cycle).
- [ ] Wrote compiling, idiomatic C++20 with correct types (`long long` where needed).
- [ ] Communicated the approach *before* coding and traced a small example after.

> **Checkpoint (from the Week 7 README):** solve 2 mediums in 45 minutes with correct complexity; implement BFS, DFS, Dijkstra, and a DP from scratch; implement an LRU cache with O(1) operations. If you can do all three, you've hit the Week 7 exit milestone: *"I solve mediums cleanly under time pressure."*

---

*End of Week 7 Revision. Back to [Week 7 overview](README.md) · Next week: [Week 8 — System Design, Behavioral & Company Prep](../week-08-design-behavioral/README.md).*
