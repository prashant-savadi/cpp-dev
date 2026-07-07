# Chapter 56 — Greedy & Dynamic Programming

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 25–45 min | **Importance:** 10/10
>
> **Section:** S13 Algorithms | **Week:** 7 | **Prerequisites:** [Ch 55 Recursion & Backtracking](ch55-recursion-backtracking.md), [Ch 54 Sorting & Searching](ch54-sorting-searching.md), [Ch 49 Heaps & Priority Queues](ch49-heaps-priority-queues.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Optimization problems & optimal substructure
   - 4.2 Greedy: the greedy-choice property
   - 4.3 When greedy works (and how to prove it)
   - 4.4 Classic greedy algorithms
   - 4.5 Dynamic programming: overlapping subproblems + optimal substructure
   - 4.6 Top-down (memoization) vs bottom-up (tabulation)
   - 4.7 The DP design recipe (state, transition, base, order, answer)
   - 4.8 The canonical DP families
   - 4.9 Space optimization (rolling arrays)
   - 4.10 Reconstructing the solution (not just its value)
   - 4.11 Greedy vs DP: how to tell them apart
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

- Define **optimal substructure** and **overlapping subproblems**, the two properties that decide the technique.
- Recognize when a **greedy** algorithm is correct, and **prove** it (exchange argument, matroids intuition) — and recognize when greedy *fails*.
- Implement the classic greedy algorithms: activity selection, interval scheduling, fractional knapsack, Huffman coding, coin change (canonical systems), Dijkstra/Prim/Kruskal (cross-ref [Ch 58](ch58-graph-tree-algorithms.md)).
- Design **dynamic programming** solutions with a reliable 5-step recipe: define the **state**, the **transition**, the **base case**, the **evaluation order**, and how to **read the answer**.
- Convert any recursion with overlapping subproblems into **top-down memoization** and then **bottom-up tabulation**.
- Implement the canonical DP families: 0/1 knapsack, coin change, LIS, LCS/edit distance, matrix-chain, subset-sum/partition, DP-on-grids, DP-on-intervals, DP-on-trees, and bitmask DP.
- **Optimize space** with rolling arrays and **reconstruct** the actual optimal solution.
- Distinguish greedy from DP under interview pressure.

---

## 2. Prerequisites

- **Recursion & memoization** — [Ch 55](ch55-recursion-backtracking.md). DP *is* recursion + caching; we build directly on that.
- **Sorting** — many greedy algorithms sort first ([Ch 54](ch54-sorting-searching.md)).
- **Priority queues / heaps** — Huffman, Dijkstra ([Ch 49](ch49-heaps-priority-queues.md)).
- **Big-O** — [Ch 29](../week-04-stl/ch29-complexity-reference.md).
- **2D vectors** (`std::vector<std::vector<int>>`) for DP tables.

Every term is defined here on first use.

---

## 3. Intuition & Real-World Analogy

### The problem these solve

Both greedy and DP attack **optimization problems**: "find the best (max/min) among exponentially many options." Brute force is `O(2^n)` or worse. Greedy and DP are two disciplined ways to avoid trying everything.

- **Greedy** makes the locally-best choice at each step and *never reconsiders*. Fast (`O(n log n)`), but only correct for special problems.
- **DP** breaks the problem into subproblems, solves each **once**, and combines — trading memory for the guarantee of optimality when greedy would be wrong.

### Analogy: crossing a river on stepping stones to reach the far bank cheaply

- **Greedy hiker:** at each stone, always jump to the nearest reachable stone. Fast, but might strand you where the only next jump is huge — locally optimal, globally bad.
- **DP planner:** computes the cheapest way to reach *every* stone, building on the cheapest ways to reach earlier stones. More bookkeeping, but guarantees the true cheapest crossing.

### Analogy: making change

To make 63¢ with US coins (1,5,10,25), greedily grab the largest coin ≤ remaining: 25+25+10+1+1+1 = 6 coins — and that's optimal *for US coins*. But with coins {1,3,4} making 6: greedy gives 4+1+1 = 3 coins, while optimal is 3+3 = 2 coins. **Same greedy idea, correct for one coin system, wrong for another.** That single example is the whole lesson: *greedy needs proof; DP always works (if the recurrence is right).*

---

## 4. Complete Explanation (Theory)

### 4.1 Optimization problems & optimal substructure

An **optimization problem** asks for a solution that maximizes or minimizes an objective. **Optimal substructure** means an optimal solution to the problem *contains within it* optimal solutions to subproblems. Example: the shortest path from A to C through B contains the shortest path from A to B. Optimal substructure is **required by both greedy and DP** — it's what lets you build big solutions from smaller ones.

### 4.2 Greedy: the greedy-choice property

A **greedy algorithm** builds a solution step by step, at each step making the choice that looks best *right now* (by some local criterion), and **commits to it forever** (no backtracking, no reconsideration).

Greedy is correct only when the problem has the **greedy-choice property**: *a globally optimal solution can be reached by making locally optimal choices.* Formally, there exists an optimal solution that agrees with the greedy choice at each step.

Greedy = **optimal substructure + greedy-choice property.** DP = **optimal substructure + overlapping subproblems.** The distinguishing extra ingredient for greedy is that the greedy choice is *provably safe*.

### 4.3 When greedy works (and how to prove it)

The standard proof technique is the **exchange argument**:

1. Assume an optimal solution `OPT` that differs from the greedy solution `G`.
2. Find the first place they differ, and show you can **swap** `OPT`'s choice for `G`'s greedy choice **without making `OPT` worse** (and without violating constraints).
3. Repeating the swap transforms `OPT` into `G` while keeping it optimal ⇒ `G` is optimal.

If you *can't* make the exchange (the swap hurts), greedy is probably wrong → use DP. (Deeper theory: greedy is provably optimal on **matroids**; you don't need matroid theory for interviews, but the exchange argument is essential.)

### 4.4 Classic greedy algorithms

| Problem | Greedy criterion | Complexity | Why correct |
|---------|------------------|-----------|-------------|
| **Activity selection / interval scheduling** | Pick the activity that **finishes earliest** among compatible ones | O(n log n) | Earliest finish leaves the most room; exchange argument |
| **Fractional knapsack** | Take items by **value/weight ratio**, split the last | O(n log n) | Fractions allow perfect ratio use |
| **Huffman coding** | Merge the two **least frequent** nodes repeatedly | O(n log n) | Least frequent belong deepest; exchange argument |
| **Coin change (canonical systems)** | Take the **largest coin** ≤ remaining | O(amount/denoms) | Only for canonical systems (e.g., US coins) |
| **Job sequencing w/ deadlines** | Sort by profit desc; place each in latest free slot ≤ deadline | O(n log n) | Exchange argument |
| **Minimum spanning tree (Kruskal/Prim)** | Add cheapest safe edge | O(E log V) | Cut property (see [Ch 58](ch58-graph-tree-algorithms.md)) |
| **Dijkstra** | Expand the closest unfinalized vertex | O(E log V) | Non-negative weights (see [Ch 58](ch58-graph-tree-algorithms.md)) |

**Greedy failures to remember:** coin change for arbitrary systems, 0/1 knapsack (can't split items), longest path — these need DP.

### 4.5 Dynamic programming: overlapping subproblems + optimal substructure

**Dynamic programming (DP)** solves a problem by combining solutions to **overlapping subproblems**, each computed **once** and stored (memoized/tabulated). Two required properties:

1. **Optimal substructure** (as above).
2. **Overlapping subproblems:** the naive recursion solves the *same* subproblem many times (like `fib`). DP eliminates the recomputation.

If subproblems *don't* overlap, plain divide-and-conquer suffices (Ch 55). If they overlap → DP.

### 4.6 Top-down (memoization) vs bottom-up (tabulation)

Two implementations of the same recurrence:

- **Top-down (memoization):** write the natural recursion, add a cache; compute a subproblem lazily the first time it's needed. Pros: only computes reachable states, mirrors the recurrence, easy to write. Cons: recursion overhead + stack depth.
- **Bottom-up (tabulation):** iterate over subproblems in dependency order, filling a table. Pros: no recursion (no stack overflow), often faster, enables space optimization. Cons: you must figure out the evaluation order, and may compute unreachable states.

They have the **same time complexity** (`states × transition cost`). Convert top-down → bottom-up once you're confident of the recurrence.

### 4.7 The DP design recipe (state, transition, base, order, answer)

The reliable 5 steps for *any* DP:

1. **State:** What does `dp[i]` / `dp[i][j]` **mean**? (e.g., "`dp[i]` = length of the LIS ending at index `i`.") Getting a precise definition is 80% of the work.
2. **Transition:** How is a state computed from smaller states? (the recurrence).
3. **Base case(s):** the smallest states solved directly.
4. **Evaluation order:** the order that guarantees dependencies are ready (for bottom-up).
5. **Answer:** which state (or aggregate of states) is the final result.

Write these five things down *before* coding. Interviewers love hearing them explicitly.

### 4.8 The canonical DP families

Know these cold — most DP interview questions are variations:

- **1-D linear DP:** climbing stairs, house robber, max subarray (Kadane), decode ways.
- **0/1 Knapsack:** `dp[i][w]` = best value using first `i` items with capacity `w`. Transition: take or skip item `i`. → subset-sum, partition-equal-subset, target-sum.
- **Unbounded knapsack / coin change:** items reusable → coin change (min coins / #ways), rod cutting.
- **LIS (Longest Increasing Subsequence):** `O(n²)` DP or `O(n log n)` with patience sorting + binary search (bridge to [Ch 57](ch57-sliding-window-two-pointers-binary-search.md)).
- **Two-sequence DP:** LCS (longest common subsequence), edit distance (Levenshtein), sequence alignment. `dp[i][j]` over prefixes of two strings.
- **Interval DP:** matrix-chain multiplication, burst balloons, palindrome partitioning min-cuts. `dp[i][j]` over a subarray, split at `k`.
- **Grid DP:** unique paths, min path sum, dungeon game. `dp[i][j]` from `dp[i-1][j]`, `dp[i][j-1]`.
- **Tree DP:** subtree aggregates (house robber III, tree diameter, independent set on trees). DFS returning per-node states.
- **Bitmask DP:** TSP (`dp[mask][i]`), assignment problems. State encodes a subset in an integer (see [Ch 59](ch59-bit-manipulation.md)).
- **Digit DP / probability DP:** advanced; awareness level.

### 4.9 Space optimization (rolling arrays)

If `dp[i]` depends only on `dp[i-1]` (and maybe `dp[i-2]`), you don't need the whole table — keep only the last row(s). Fibonacci needs two variables, not `n`. 0/1 knapsack collapses from `O(nW)` to `O(W)` by iterating capacity **downward** (to avoid reusing an item). This turns `O(n·m)` memory into `O(m)`.

```cpp
// Fibonacci, O(1) space
long long a = 0, b = 1;
for (int i = 2; i <= n; ++i) { long long c = a + b; a = b; b = c; }
```

### 4.10 Reconstructing the solution (not just its value)

DP often computes the optimal *value*; interviews frequently also want the *actual solution* (which items, which subsequence). Two ways:

1. **Parent/choice table:** store, for each state, which transition was chosen; walk it backward from the answer.
2. **Backtrack through the DP table:** re-derive choices by checking which predecessor produced the stored value.

Example (0/1 knapsack): after filling `dp`, walk from `dp[n][W]`; if `dp[i][w] != dp[i-1][w]`, item `i` was taken → subtract its weight and continue.

### 4.11 Greedy vs DP: how to tell them apart

| Signal | Greedy | DP |
|--------|--------|-----|
| Can a local choice be proven globally safe? | Yes (exchange argument) | No — need to compare options |
| Do subproblems overlap? | Irrelevant | Yes |
| Do you ever need to "undo"/reconsider? | No | Effectively yes (compares alternatives) |
| Typical complexity | O(n log n) | O(states × transition) — often O(n²), O(nW) |
| Classic tell | "pick largest/smallest/earliest" works | "take or skip", "min over all splits" |

**Decision procedure:** Try greedy; construct a small counterexample. If you find one → DP. If you can prove the exchange argument → greedy. When unsure in an interview, state "greedy is tempting but here's a counterexample, so I'll use DP."

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Activity selection (earliest finish time)

```
activities (sorted by finish):
  A [1,4)   B [3,5)   C [0,6)   D [5,7)   E [3,9)   F [5,9)   G [6,10) H [8,11)
time: 0 1 2 3 4 5 6 7 8 9 10 11
A:      [====)
B:          [====)
C:  [==========)
D:              [====)
E:          [========)
F:              [====)
G:                [====)
H:                    [===)
Greedy pick earliest finish, skip overlaps: A(finish4) -> D(start5>=4,finish7) -> H(start8>=7)
Chosen: A, D, H  (3 activities)
```

### 5.2 0/1 Knapsack DP table (items: (w,v)=(1,1),(3,4),(4,5),(5,7); W=7)

```
        w=0  1  2  3  4  5  6  7
 none    0   0  0  0  0  0  0  0
 (1,1)   0   1  1  1  1  1  1  1
 (3,4)   0   1  1  4  5  5  5  5
 (4,5)   0   1  1  4  5  6  6  9
 (5,7)   0   1  1  4  5  7  8  9      <- dp[4][7]=9  (items (3,4)+(4,5))
transition dp[i][w] = max( dp[i-1][w], v_i + dp[i-1][w-w_i] )
```

### 5.3 LCS table for "ABCBDAB" vs "BDCAB" (answer length 4, e.g. "BCAB")

```
        ""  B  D  C  A  B
    ""   0  0  0  0  0  0
    A    0  0  0  0  1  1
    B    0  1  1  1  1  2
    C    0  1  1  2  2  2
    B    0  1  1  2  2  3
    D    0  1  2  2  2  3
    A    0  1  2  2  3  3
    B    0  1  2  2  3  4   <- LCS length = 4
match: dp[i][j]=dp[i-1][j-1]+1 ; mismatch: max(dp[i-1][j], dp[i][j-1])
```

### 5.4 Top-down vs bottom-up (same recurrence, opposite direction)

```
TOP-DOWN (memo)                     BOTTOM-UP (tabulation)
  solve(n)                            for i in 0..n:
   ├─ solve(n-1)  (cache)               dp[i] = f(dp[i-1], dp[i-2], ...)
   └─ solve(n-2)  (cache)             answer = dp[n]
  lazy, recursive, may overflow       eager, iterative, space-optimizable
```

### 5.5 Greedy fails on coins {1,3,4}, amount 6

```
greedy: 6 -> take 4 -> 2 -> take 1 -> 1 -> take 1 -> 0     = 4,1,1  (3 coins)
DP:     dp[6]=min over coins: dp[6-1]+1, dp[6-3]+1, dp[6-4]+1
        = min(dp5, dp3, dp2)+1 = min(2,1,1)+1 = 2           = 3,3    (2 coins)  OPTIMAL
```

---

## 6. Syntax Reference

```cpp
#include <vector>
#include <algorithm>
#include <queue>       // priority_queue for Huffman/greedy
#include <climits>     // INT_MAX / INT_MIN sentinels

// --- Greedy: sort then scan ---
std::sort(items.begin(), items.end(), byFinishTime);
for (auto& it : items) if (compatible(it)) choose(it);

// --- Top-down DP (memoization) ---
std::vector<int> memo(n + 1, -1);
std::function<int(int)> solve = [&](int i) -> int {
    if (i <= 0) return base(i);
    int& m = memo[i];
    if (m != -1) return m;
    return m = /* min/max over transitions using solve(smaller) */;
};

// --- Bottom-up DP (1-D) ---
std::vector<int> dp(n + 1, 0);
dp[0] = base;
for (int i = 1; i <= n; ++i)
    dp[i] = /* combine dp[i-1], dp[i-2], ... */;
int answer = dp[n];

// --- Bottom-up DP (2-D) ---
std::vector<std::vector<int>> dp(n + 1, std::vector<int>(m + 1, 0));
for (int i = 1; i <= n; ++i)
    for (int j = 1; j <= m; ++j)
        dp[i][j] = /* recurrence */;

// --- Rolling array (space optimization) ---
std::vector<int> prev(m + 1), cur(m + 1);
for (int i = 1; i <= n; ++i) { /* fill cur from prev */ std::swap(prev, cur); }
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Activity selection (greedy, earliest finish)

```cpp
// activity_selection.cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<std::pair<int,int>> acts = // {start, finish}
        {{1,4},{3,5},{0,6},{5,7},{3,9},{5,9},{6,10},{8,11}};
    std::sort(acts.begin(), acts.end(),
              [](auto& a, auto& b){ return a.second < b.second; }); // by finish time

    int count = 0, lastFinish = -1;
    for (auto& [s, f] : acts)
        if (s >= lastFinish) { ++count; lastFinish = f; }           // greedy pick

    std::cout << "max non-overlapping activities = " << count << '\n';
}
```

Expected output:

```text
max non-overlapping activities = 4
```

### Example 2 — Coin change: greedy vs DP (shows greedy failing)

```cpp
// coin_change.cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>

int greedyCoins(std::vector<int> coins, int amount) {
    std::sort(coins.rbegin(), coins.rend());   // largest first
    int cnt = 0;
    for (int c : coins) while (amount >= c) { amount -= c; ++cnt; }
    return amount == 0 ? cnt : -1;             // may fail to be optimal / valid
}

int dpCoins(const std::vector<int>& coins, int amount) {   // min coins, always optimal
    std::vector<int> dp(amount + 1, INT_MAX);
    dp[0] = 0;
    for (int a = 1; a <= amount; ++a)
        for (int c : coins)
            if (c <= a && dp[a - c] != INT_MAX)
                dp[a] = std::min(dp[a], dp[a - c] + 1);
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}

int main() {
    std::vector<int> coins = {1, 3, 4};
    std::cout << "greedy(6) = " << greedyCoins(coins, 6) << '\n';  // 3 (suboptimal)
    std::cout << "dp(6)     = " << dpCoins(coins, 6)     << '\n';  // 2 (optimal)
}
```

Expected output:

```text
greedy(6) = 3
dp(6)     = 2
```

### Example 3 — 0/1 Knapsack (2-D table, then reconstruct items)

```cpp
// knapsack.cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> w = {1, 3, 4, 5};
    std::vector<int> v = {1, 4, 5, 7};
    int n = static_cast<int>(w.size()), W = 7;

    std::vector<std::vector<int>> dp(n + 1, std::vector<int>(W + 1, 0));
    for (int i = 1; i <= n; ++i)
        for (int cap = 0; cap <= W; ++cap) {
            dp[i][cap] = dp[i-1][cap];                       // skip item i
            if (w[i-1] <= cap)
                dp[i][cap] = std::max(dp[i][cap],
                                      v[i-1] + dp[i-1][cap - w[i-1]]); // take item i
        }
    std::cout << "max value = " << dp[n][W] << '\n';

    // reconstruct chosen items
    std::cout << "items (1-indexed):";
    for (int i = n, cap = W; i > 0; --i)
        if (dp[i][cap] != dp[i-1][cap]) { std::cout << ' ' << i; cap -= w[i-1]; }
    std::cout << '\n';
}
```

Expected output:

```text
max value = 9
items (1-indexed): 3 2
```

### Example 4 — Longest Common Subsequence (2-D DP + reconstruct)

```cpp
// lcs.cpp
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>

int main() {
    std::string a = "ABCBDAB", b = "BDCAB";
    int n = a.size(), m = b.size();
    std::vector<std::vector<int>> dp(n + 1, std::vector<int>(m + 1, 0));
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            dp[i][j] = (a[i-1] == b[j-1]) ? dp[i-1][j-1] + 1
                                          : std::max(dp[i-1][j], dp[i][j-1]);
    std::cout << "LCS length = " << dp[n][m] << '\n';

    std::string lcs;                                    // reconstruct
    for (int i = n, j = m; i > 0 && j > 0; )
        if (a[i-1] == b[j-1]) { lcs += a[i-1]; --i; --j; }
        else if (dp[i-1][j] >= dp[i][j-1]) --i; else --j;
    std::reverse(lcs.begin(), lcs.end());
    std::cout << "one LCS = " << lcs << '\n';
}
```

Expected output:

```text
LCS length = 4
one LCS = BCAB
```

### Example 5 — Longest Increasing Subsequence: O(n²) DP and O(n log n)

```cpp
// lis.cpp
#include <iostream>
#include <vector>
#include <algorithm>

int lisN2(const std::vector<int>& a) {
    int n = a.size(), best = 0;
    std::vector<int> dp(n, 1);                    // dp[i]=LIS ending at i
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < i; ++j)
            if (a[j] < a[i]) dp[i] = std::max(dp[i], dp[j] + 1);
        best = std::max(best, dp[i]);
    }
    return best;
}

int lisNlogN(const std::vector<int>& a) {
    std::vector<int> tails;                        // tails[k]=smallest tail of an LIS of length k+1
    for (int x : a) {
        auto it = std::lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x); // extend
        else *it = x;                              // replace to keep tails minimal
    }
    return static_cast<int>(tails.size());
}

int main() {
    std::vector<int> a = {10, 9, 2, 5, 3, 7, 101, 18};
    std::cout << "LIS (n^2)     = " << lisN2(a)     << '\n';   // 4  (2,3,7,101 / 2,5,7,18)
    std::cout << "LIS (n log n) = " << lisNlogN(a)  << '\n';   // 4
}
```

Expected output:

```text
LIS (n^2)     = 4
LIS (n log n) = 4
```

### Example 6 — Top-down vs bottom-up + rolling array (climbing stairs / house robber)

```cpp
// stairs_rob.cpp
#include <iostream>
#include <vector>
#include <functional>
#include <algorithm>

int main() {
    int n = 10;
    // Climbing stairs: ways to reach step n taking 1 or 2 steps -> Fibonacci
    std::vector<int> memo(n + 1, -1);
    std::function<int(int)> ways = [&](int k) -> int {
        if (k <= 1) return 1;
        int& m = memo[k];
        if (m != -1) return m;
        return m = ways(k - 1) + ways(k - 2);       // top-down
    };
    std::cout << "climb(10) top-down = " << ways(10) << '\n';

    // House robber: max sum of non-adjacent elements, rolling array O(1) space
    std::vector<int> houses = {2, 7, 9, 3, 1};
    int prev2 = 0, prev1 = 0;
    for (int money : houses) {
        int cur = std::max(prev1, prev2 + money);   // rob or skip this house
        prev2 = prev1; prev1 = cur;
    }
    std::cout << "house robber max = " << prev1 << '\n';   // 2+9+1 = 12
}
```

Expected output:

```text
climb(10) top-down = 89
house robber max = 12
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 3's 0/1 knapsack** for the last, most instructive column `cap = 7`, and then the reconstruction. Items are 1-indexed: item1=(w1,v1)=(1,1), item2=(3,4), item3=(4,5), item4=(5,7). `dp[i][cap]` = best value using the first `i` items within capacity `cap`.

**Filling `dp[i][7]`:**

```
dp[0][7] = 0                              (no items)

i=1 item(1,1): skip=dp[0][7]=0; take= 1 + dp[0][6]=1 -> dp[1][7]=max(0,1)=1
i=2 item(3,4): skip=dp[1][7]=1; take= 4 + dp[1][4]=4+1=5 -> dp[2][7]=max(1,5)=5
i=3 item(4,5): skip=dp[2][7]=5; take= 5 + dp[2][3]=5+4=9 -> dp[3][7]=max(5,9)=9
i=4 item(5,7): skip=dp[3][7]=9; take= 7 + dp[3][2]=7+1=8 -> dp[4][7]=max(9,8)=9
```

So the optimal value is **9**. Notice item4 (value 7) was *not* taken even though it's the most valuable single item — DP compared "take item4 (7 + best of remaining capacity 2 = 1) = 8" vs "skip item4 = 9" and correctly kept 9. This is exactly why greedy-by-value fails on 0/1 knapsack.

**Reconstruction** (walk from `dp[4][7]`):

```
i=4 cap=7: dp[4][7]=9 == dp[3][7]=9  -> item4 NOT taken
i=3 cap=7: dp[3][7]=9 != dp[2][7]=5  -> item3 TAKEN; cap = 7 - 4 = 3
i=2 cap=3: dp[2][3]=4 != dp[1][3]=1  -> item2 TAKEN; cap = 3 - 3 = 0
i=1 cap=0: dp[1][0]=0 == dp[0][0]=0  -> item1 NOT taken
=> chosen items {3, 2}, weights 4+3=7, values 5+4=9  ✓
```

The reconstruction rule — *"if `dp[i][cap] != dp[i-1][cap]`, item `i` was used"* — reads the choices back out of the table without any extra storage. Time to fill: `O(nW) = O(4·8) = 32` cells; reconstruction: `O(n)`.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++17/20) |
|--------|-------------------|-------------------|
| DP table | C arrays `int dp[N][M]` (fixed size, stack risk) | `std::vector<std::vector<int>>` (heap, sized at runtime) |
| Memo recursion | Free function + global cache | Recursive lambda via `std::function` or `auto&& self` |
| Sentinels | `#define INF 0x3f3f3f3f` | `INT_MAX`/`std::numeric_limits`, `std::optional` for "unset" |
| Init | Manual loops | `std::vector<int> dp(n+1, INF);` one-liner |
| min/max of many | Nested `std::max` | `std::max({a, b, c})` initializer-list overload |
| Structured results | Out-params | Structured bindings `auto [val, choice] = ...` |

Modern memoized lambda:

```cpp
std::vector<std::vector<int>> memo(n + 1, std::vector<int>(W + 1, -1));
std::function<int(int,int)> ks = [&](int i, int cap) -> int {
    if (i == 0) return 0;
    int& m = memo[i][cap];
    if (m != -1) return m;
    int best = ks(i - 1, cap);
    if (w[i-1] <= cap) best = std::max(best, v[i-1] + ks(i - 1, cap - w[i-1]));
    return m = best;
};
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| DP table type | `vector<vector<int>>` | manual `malloc`/VLA | `int[][]` | `vec![vec![0;m];n]` | `[[0]*m for _ in range(n)]` |
| Memoization sugar | recursive lambda / manual | manual | `HashMap` / array | `HashMap` / array | **`@lru_cache` / `@cache`** decorator |
| Big-int (knapsack counts) | need library (`__int128`/boost) | none | `BigInteger` | `num-bigint` | native arbitrary precision |
| Typical speed | fastest | fastest | fast | fastest | slow (mitigate w/ arrays, PyPy) |
| Recursion depth for top-down | ~10^4–10^5 | similar | ~10^4 | similar | ~1000 (raise limit) |

**Big picture:** the DP *algorithm* is identical everywhere; ergonomics differ. Python's `@lru_cache` makes top-down DP a one-line decorator (great for prototyping), but Python's recursion limit and speed push you to bottom-up for large inputs. C++/Rust give the best constant factors; Java's `BigInteger` and Python's native big-ints simplify counting DPs that overflow 64-bit.

---

## 11. Compiler Behavior & Memory Implications

- **Table memory.** A `vector<vector<int>>` of size `n×m` allocates `n` separate heap blocks (one per row) plus the outer vector — pointer-chasing and poor locality. For hot DPs, prefer a **single flat `vector<int>(n*m)`** indexed as `dp[i*m + j]` for contiguous, cache-friendly access.
- **Stack vs heap for tables.** `int dp[100000][100000]` on the stack overflows instantly; large tables must be on the heap (`std::vector`). Even top-down recursion risks stack overflow at depth ~10^5.
- **Sentinel arithmetic overflow.** Using `INT_MAX` as "infinity" then doing `dp[a-c] + 1` overflows if `dp[a-c] == INT_MAX`. Guard with a check, or use a smaller sentinel like `1e9` that tolerates additions.
- **Rolling arrays cut memory and improve locality** — `O(m)` instead of `O(nm)`, and the working set fits in cache.
- **`std::function` overhead** in memoized lambdas: type erasure adds an indirect call + possible heap allocation. In tight DPs, a plain bottom-up loop or a template/`auto&& self` lambda avoids it.
- **Move semantics** matter when DP states are non-trivial (e.g., `dp[i]` is a `vector` or `string`): ensure transitions move rather than copy (Ch 11).

---

## 12. Performance Considerations

- **Complexity = states × transition cost.** Always compute both. 0/1 knapsack: `O(nW)` states × `O(1)` = `O(nW)` (pseudo-polynomial). LCS: `O(nm)`. Interval DP: `O(n²)` states × `O(n)` split = `O(n³)`.
- **Prefer bottom-up for large inputs** — no recursion overhead, no stack overflow, and you can space-optimize.
- **Flatten 2-D tables** to 1-D for cache locality; iterate in the memory-contiguous direction.
- **Space-optimize** with rolling arrays whenever `dp[i]` depends only on a few previous rows.
- **LIS in `O(n log n)`** (patience sorting) beats the `O(n²)` DP for large `n`.
- **Greedy is `O(n log n)`** vs DP's polynomial/pseudo-polynomial — when greedy is *provably* correct, prefer it.
- **Avoid recomputation in transitions** — precompute prefix sums, ranges, or use monotonic-queue/convex-hull optimizations for advanced DP (awareness level).
- **Beware pseudo-polynomial traps:** knapsack `O(nW)` is exponential in the *bit-length* of `W`; if `W` is huge, DP is infeasible → need approximation or a different model.

---

## 13. Common Mistakes

- **Applying greedy without proof** — the #1 DP mistake. Always test a small counterexample (coins {1,3,4}, amount 6).
- **Vague state definition** — if you can't state precisely what `dp[i][j]` means, the recurrence will be wrong. Write it in English first.
- **Wrong evaluation order** (bottom-up) — computing `dp[i]` before its dependencies are ready → garbage.
- **0/1 knapsack space optimization iterating capacity upward** — reuses the same item (that's *unbounded* knapsack). Iterate capacity **downward** for 0/1.
- **Sentinel overflow** — `INT_MAX + 1`. Guard or use `~0/2` / `1e9`.
- **Off-by-one in table sizes** — indexing prefixes needs `n+1` × `m+1` and careful 1-based vs 0-based mapping.
- **Forgetting base cases** — `dp[0]`, empty-string rows/cols, etc.
- **Recomputing overlapping subproblems** (no memo) → exponential.
- **Confusing subsequence vs substring** — LCS (subsequence, non-contiguous) vs longest common substring (contiguous) are different recurrences.
- **Top-down stack overflow** for deep states — convert to bottom-up.
- **Mutating `coins`/inputs** inside a function that the caller reuses (pass by value or const-ref deliberately).

---

## 14. Best Practices & Coding Standards

- **State the 5-tuple explicitly**: state meaning, transition, base, order, answer — before coding.
- **Start top-down** (mirrors the recurrence, easy to verify), then convert to bottom-up if you need speed/space.
- **Use a clear sentinel** for "impossible"/infinity that won't overflow on `+1`.
- **Flatten large tables** and iterate cache-friendly; **roll** arrays when possible.
- **Prove greedy** with an exchange argument or find a counterexample — never assert greedy silently.
- **Reconstruct** via a parent table or table walk when the problem asks for the actual solution.
- **Name your DP dimensions** meaningfully (`dp[item][cap]` not `dp[i][j]` when it aids clarity).
- **Test edge cases:** empty input, single element, all-equal, target unreachable.
- **Core Guidelines:** prefer `std::vector` over raw arrays (SL.con.1), pass large tables by reference, avoid magic numbers.
- Validate with sanitizers (`-fsanitize=address,undefined`) to catch table-index and overflow bugs.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"Is this greedy or DP? Prove it."* — The single most important skill. Show the exchange argument or a counterexample.
- *"Design the DP: what's your state and transition?"* — They want the 5-step recipe articulated aloud.
- *"Optimize the space."* — Rolling arrays; `O(nW) → O(W)`.
- *"Reconstruct the actual solution, not just the value."* — Parent table / table walk.
- Canonical problems: coin change, knapsack (0/1 & unbounded), LIS, LCS, edit distance, word break, house robber, unique paths, matrix chain, partition-equal-subset, decode ways, burst balloons.
- *"Complexity?"* — states × transition; recognize pseudo-polynomial (`O(nW)`).

**Real industry usage:** DP powers **diff tools & version control** (edit distance / LCS underlie `git diff`), **bioinformatics** (sequence alignment: Needleman–Wunsch, Smith–Waterman), **spell-checkers/autocorrect** (edit distance), **compilers** (optimal register allocation, instruction scheduling), **networking** (Viterbi/Bellman-Ford), **NLP** (CYK parsing, Viterbi decoding), and **finance/operations** (resource allocation, scheduling). Greedy underlies **Huffman compression** (ZIP, JPEG, MP3), **scheduling**, **routing** (Dijkstra in maps/routers), and **MST** (network design).

---

## 16. FAQs

**Q: How do I know whether to use greedy or DP?**
A: Try greedy and hunt for a counterexample. If a locally-optimal choice can be proven globally safe (exchange argument), use greedy (`O(n log n)`). If choices interact and you must compare alternatives, use DP.

**Q: Top-down or bottom-up — which should I write?**
A: Top-down first (it mirrors the recurrence and is easy to get right). Convert to bottom-up for speed, to avoid stack overflow, or to space-optimize.

**Q: They have the same complexity — why prefer one?**
A: Top-down only computes reachable states and is easier to write; bottom-up avoids recursion overhead/stack limits and enables rolling-array space optimization.

**Q: What's "pseudo-polynomial"?**
A: Complexity polynomial in the *numeric value* of an input (like knapsack's `W`), not in its bit-length. If `W` can be astronomically large, `O(nW)` is effectively exponential.

**Q: LCS vs longest common substring?**
A: LCS is a *subsequence* (characters in order but not necessarily contiguous). Substring is contiguous. Different recurrences: substring resets to 0 on mismatch.

**Q: Why does 0/1 knapsack space optimization iterate capacity downward?**
A: Downward ensures `dp[cap - w]` still refers to the *previous* item's row (item not yet reused). Upward would let the same item be taken multiple times (that's unbounded knapsack).

**Q: How do I recover the actual items/subsequence?**
A: Store a parent/choice per state, or walk the table backward comparing `dp[i]` to its predecessors to infer which transition was used.

**Q: Can greedy and DP give the same answer?**
A: Yes — when a problem has the greedy-choice property, greedy matches the DP optimum but faster. (US coin change is an example.)

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. DP requires which two properties? A) Sorting + recursion B) Optimal substructure + overlapping subproblems C) Greedy choice + sorting D) Divide + combine
2. Greedy requires: A) Overlapping subproblems B) Optimal substructure + greedy-choice property C) A DP table D) Memoization
3. Coin change with coins {1,3,4}, amount 6, greedy gives ___ but optimal is ___: A) 2,3 B) 3,2 C) 2,2 D) 3,3
4. 0/1 knapsack DP complexity: A) O(n) B) O(n log n) C) O(nW) D) O(2^n)
5. LCS of two strings length n,m: A) O(n+m) B) O(nm) C) O(n log m) D) O(2^n)
6. LIS can be solved in: A) O(n) B) O(n log n) C) O(n²) only D) O(2^n)
7. Top-down DP is also called: A) Tabulation B) Memoization C) Greedy D) Backtracking
8. Which iterates capacity downward for correctness? A) Unbounded knapsack B) 0/1 knapsack space-optimized C) LCS D) LIS
9. Activity selection greedily picks by: A) Earliest start B) Earliest finish C) Longest D) Shortest
10. Fractional knapsack is solved by: A) DP B) Greedy (value/weight) C) Backtracking D) BFS
11. Huffman coding merges the two ___ nodes: A) largest B) smallest frequency C) leftmost D) deepest
12. Edit distance is a: A) Greedy B) Two-sequence DP C) Interval DP D) Tree DP
13. "Pseudo-polynomial" means polynomial in: A) n B) log n C) the numeric value of an input D) number of states
14. Matrix chain multiplication DP is: A) O(n) B) O(n²) C) O(n³) D) O(2^n)
15. Which problem does greedy FAIL on? A) Fractional knapsack B) 0/1 knapsack C) Activity selection D) Huffman
16. Rolling array optimization reduces: A) Time B) Space C) Both always D) Neither
17. The exchange argument proves: A) DP correctness B) Greedy correctness C) Sorting stability D) Recursion depth
18. Bottom-up DP avoids: A) Optimal substructure B) Recursion stack overflow C) Overlapping subproblems D) Base cases
19. Subset-sum / partition problems reduce to: A) LIS B) 0/1 knapsack DP C) Activity selection D) Dijkstra
20. Bitmask DP typically has state: A) dp[i] B) dp[i][j] C) dp[mask][i] D) dp[i][j][k]

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> c{1,2,5}; int amt=11;
  std::vector<int> dp(amt+1,1e9); dp[0]=0;
  for(int a=1;a<=amt;++a) for(int x:c) if(x<=a) dp[a]=std::min(dp[a],dp[a-x]+1);
  std::cout<<dp[amt]; }
```
2.
```cpp
#include <iostream>
#include <algorithm>
int main(){ int p2=0,p1=0; int h[]={2,7,9,3,1};
  for(int m:h){ int c=std::max(p1,p2+m); p2=p1; p1=c; } std::cout<<p1; }
```
3.
```cpp
#include <iostream>
int main(){ int a=1,b=1; for(int i=2;i<=6;++i){int c=a+b;a=b;b=c;} std::cout<<b; }
```
4.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> a{3,1,2,1,8};
  int s=0,best=a[0]; for(int x:a){ s=std::max(x,s+x); best=std::max(best,s);} std::cout<<best; }
```
5.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<std::pair<int,int>> v{{1,3},{2,5},{4,6}};
  std::sort(v.begin(),v.end(),[](auto&a,auto&b){return a.second<b.second;});
  int cnt=0,last=-1; for(auto&[s,f]:v) if(s>=last){++cnt;last=f;} std::cout<<cnt; }
```
6.
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main(){ std::vector<int> a{10,9,2,5,3,7,101,18}; std::vector<int> t;
  for(int x:a){ auto it=std::lower_bound(t.begin(),t.end(),x);
    if(it==t.end()) t.push_back(x); else *it=x; } std::cout<<t.size(); }
```
7.
```cpp
#include <iostream>
#include <vector>
int main(){ int W=5; std::vector<int> w{1,2,3},v{6,10,12};
  std::vector<int> dp(W+1,0);
  for(int i=0;i<3;++i) for(int c=W;c>=w[i];--c) dp[c]=std::max(dp[c],dp[c-w[i]]+v[i]);
  std::cout<<dp[W]; }
```
8.
```cpp
#include <iostream>
int uniquePaths(int m,int n){ // grid paths
  static int memo[10][10]={};
  if(m==1||n==1) return 1;
  if(memo[m][n]) return memo[m][n];
  return memo[m][n]=uniquePaths(m-1,n)+uniquePaths(m,n-1); }
int main(){ std::cout<<uniquePaths(3,3); }
```
9.
```cpp
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>
int main(){ std::string a="abcde",b="ace"; int n=a.size(),m=b.size();
  std::vector<std::vector<int>> dp(n+1,std::vector<int>(m+1,0));
  for(int i=1;i<=n;++i)for(int j=1;j<=m;++j)
    dp[i][j]=a[i-1]==b[j-1]?dp[i-1][j-1]+1:std::max(dp[i-1][j],dp[i][j-1]);
  std::cout<<dp[n][m]; }
```
10.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> nums{1,5,11,5}; int sum=22, half=11;
  std::vector<bool> dp(half+1,false); dp[0]=true;
  for(int x:nums) for(int c=half;c>=x;--c) dp[c]=dp[c]||dp[c-x];
  std::cout<<std::boolalpha<<dp[half]; }
```

### 17.3 Debugging (10)

1.
```cpp
// 0/1 knapsack space-optimized but iterating UP
for(int i=0;i<n;++i) for(int c=w[i];c<=W;++c) dp[c]=max(dp[c],dp[c-w[i]]+v[i]);
```
2.
```cpp
std::vector<int> dp(amt+1, INT_MAX); dp[0]=0;
for(int a=1;a<=amt;++a) for(int c:coins) if(c<=a) dp[a]=min(dp[a],dp[a-c]+1); // overflow
```
3.
```cpp
// LIS but comparing wrong direction
for(int i=0;i<n;++i)for(int j=0;j<i;++j) if(a[j]>a[i]) dp[i]=max(dp[i],dp[j]+1);
```
4.
```cpp
// climbing stairs missing base
int ways(int n){ return ways(n-1)+ways(n-2); }
```
5.
```cpp
// activity selection: sorted by START not finish
std::sort(v.begin(),v.end()); // sorts by start
int cnt=0,last=-1; for(auto&[s,f]:v) if(s>=last){++cnt;last=f;}
```
6.
```cpp
// greedy coin change assumed optimal for arbitrary coins
int coins(std::vector<int> c,int amt){ sort(c.rbegin(),c.rend());
  int n=0; for(int x:c) while(amt>=x){amt-=x;++n;} return n; }
```
7.
```cpp
// DP table too small
std::vector<std::vector<int>> dp(n, std::vector<int>(m,0)); // prefixes need n+1,m+1
```
8.
```cpp
// memo never stored
int solve(int i,std::vector<int>& memo){ if(i<=1) return i;
  return solve(i-1,memo)+solve(i-2,memo); }
```
9.
```cpp
// house robber allows adjacent
int rob(std::vector<int>& h){ int s=0; for(int x:h) s+=x; return s; }
```
10.
```cpp
// unbounded knapsack but iterating capacity DOWN (should be up)
for(int i=0;i<n;++i) for(int c=W;c>=w[i];--c) dp[c]=max(dp[c],dp[c-w[i]]+v[i]);
```

### 17.4 Coding (10)

1. Min coins to make an amount (DP) and also return one coin combination.
2. Number of ways to make an amount with unlimited coins (counting DP).
3. Edit distance (Levenshtein) between two strings, with the 3 operations.
4. 0/1 knapsack space-optimized to `O(W)`.
5. Longest palindromic subsequence (DP on intervals).
6. Word break: can string `s` be segmented into dictionary words? (DP).
7. Unique paths in an `m×n` grid with obstacles (DP).
8. Maximum sum of non-adjacent elements (house robber) — return the value and indices.
9. Partition array into two subsets with equal sum (subset-sum DP), boolean.
10. Fractional knapsack (greedy) returning the max value (may be fractional).

### 17.5 Advanced Coding (5)

1. Matrix-chain multiplication: minimum scalar multiplications to multiply a chain of matrices, and print the optimal parenthesization.
2. Traveling Salesperson (bitmask DP) for `n ≤ 15` cities: `dp[mask][i]` = min cost to visit `mask` ending at `i`.
3. Burst balloons: max coins from bursting balloons (interval DP), `O(n³)`.
4. Longest Increasing Subsequence in `O(n log n)` **and** reconstruct one actual subsequence.
5. Tree DP: maximum-weight independent set on a tree (house robber III) — DFS returning {rob, skip} per node.

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Given job intervals with profits, maximize profit of non-overlapping jobs." *Expected: weighted interval scheduling DP (sort by finish + binary search) — greedy fails with weights.*
2. **(Amazon)** "Minimum number of platforms/rooms for overlapping meetings." *Expected: greedy sweep with sorted starts/ends or a min-heap of end times.*
3. **(Meta)** "Given prices, best time to buy/sell stock with at most k transactions." *Expected: DP `dp[k][day]`, or space-optimized.*
4. **(Microsoft)** "Decode ways: how many ways to decode a digit string as A–Z?" *Expected: 1-D DP like Fibonacci with validity checks.*
5. **(Bloomberg)** "Cheapest flights within k stops." *Expected: Bellman-Ford-style DP / BFS layers (bridge to Ch 58).*
6. **(Apple)** "Given text width, break paragraph into lines minimizing raggedness." *Expected: DP over word boundaries (Knuth line-breaking).*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑C, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑C, 14‑C, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. `3` (11 = 5+5+1).
2. `12` (rob houses 2+9+1 -> value 2,9,1 = 12).
3. `13` (Fibonacci: a=1,b=1 → after i=2..6, b=13).
4. `11` (Kadane: subarray [3,1,2,1,8]? sum=15? recompute: start s=0; x=3 s=3 best3; x=1 s=4 best4; x=2 s=6 best6; x=1 s=7 best7; x=8 s=15 best15 → **15**).
5. `2` (intervals sorted by finish: [1,3],[2,5],[4,6]; pick [1,3] then [4,6] → 2).
6. `4` (LIS length of the sample = 4).
7. `22` (unbounded knapsack W=5: best value — items (1,6),(2,10),(3,12); e.g. 1+1+1+1+1=30? weight1 value6 ×5 = 30). Recompute: unbounded, so five of item0 = value 30. → **30**.
8. `6` (unique paths 3×3 = 6).
9. `3` (LCS "ace" length 3).
10. `true` (subset {11} or {1,5,5} sums to 11).

> Corrections to watch: #4 answer is **15**, #7 answer is **30** (unbounded knapsack lets you reuse item 0 five times). These illustrate reading the recurrence carefully.

**Debugging:**
1. Iterating capacity **up** reuses each item (becomes unbounded knapsack). For 0/1, iterate `c` from `W` down to `w[i]`.
2. `dp[a-c]` may be `INT_MAX`; `INT_MAX + 1` overflows to negative. Guard `if(dp[a-c]!=INT_MAX)` or use `1e9`.
3. LIS needs `a[j] < a[i]` (increasing). `>` computes the longest *decreasing* subsequence.
4. No base case → infinite recursion. Add `if(n<=1) return 1;`.
5. Must sort by **finish time**, not start. `std::sort(...,[](auto&a,auto&b){return a.second<b.second;})`.
6. Greedy is not optimal for arbitrary coin systems. Use DP for guaranteed minimum.
7. Table must be `(n+1)×(m+1)` to hold empty-prefix base row/column. Resize accordingly.
8. `memo` never read/written → exponential. Add memo check + store.
9. House robber forbids adjacent houses; summing all is wrong. Use the rolling DP `max(prev1, prev2+x)`.
10. Unbounded knapsack should iterate capacity **up** so items can repeat; iterating down makes it 0/1.

**Coding (reference sketches):**
1. `dp[a]=min(dp[a],dp[a-c]+1)`; store `parent[a]=c`; walk back from `amt` subtracting `parent`.
2. `ways[0]=1; for c in coins: for a=c..amt: ways[a]+=ways[a-c];` (coin outer loop = combinations, not permutations).
3. `dp[i][j]=` if match `dp[i-1][j-1]` else `1+min(insert dp[i][j-1], delete dp[i-1][j], replace dp[i-1][j-1])`.
4. `vector<int> dp(W+1,0); for i: for c=W..w[i]: dp[c]=max(dp[c],dp[c-w[i]]+v[i]);`
5. `dp[i][j]=` if `s[i]==s[j]` `dp[i+1][j-1]+2` else `max(dp[i+1][j],dp[i][j-1])`; fill by increasing length.
6. `dp[0]=true; for i=1..n: dp[i]= any j<i with dp[j] && s[j..i) in dict.`
7. Grid DP with `dp[i][j]=0` at obstacles, else `dp[i-1][j]+dp[i][j-1]`; base `dp[0][0]=1`.
8. Same rolling DP as house robber; track choices to output indices.
9. `sum` even required; subset-sum for `sum/2` via boolean knapsack.
10. Sort by `v/w` desc; take whole items while capacity allows, then a fraction of the next.

**Advanced (sketches):**
1. `dp[i][j]=min over k of dp[i][k]+dp[k+1][j]+p[i-1]*p[k]*p[j]`; store split `k` to print parentheses.
2. `dp[1<<0][0]=0`; `dp[mask|1<<j][j]=min(dp[mask][i]+dist[i][j])`; answer `min dp[full][i]+dist[i][0]`. `O(2^n · n²)`.
3. Add virtual 1s at both ends; `dp[l][r]=max over k of dp[l][k]+dp[k][r]+a[l]*a[k]*a[r]`; fill by gap length.
4. LIS `O(n log n)` with `tails` + `idx[]` recording position placed, and `parent[]` linking predecessors; reconstruct from the last placed index.
5. DFS returns `{withNode = val + sum(child.skip), withoutNode = sum(max(child.with, child.skip))}`; answer `max` at root.

---

## 18. Memory Tricks

- **"Greedy = Grab & Go" (never look back); "DP = Deliberate Planning" (compare all options).**
- **DP needs "OO": Optimal substructure + Overlapping subproblems.** Greedy needs "OG": Optimal substructure + Greedy-choice.
- **"If greedy has a counterexample, DP is the answer."**
- **Knapsack directions: "0/1 goes Down, Unbounded goes Up"** (capacity loop direction).
- **DP recipe = "STBOA": State, Transition, Base, Order, Answer.**
- **Activity selection = "Earliest Finish First" (EFF).**
- **LCS is a subSEQUENCE (gaps allowed); substring is contiguous.**
- **Exchange argument = "swap OPT toward greedy without loss."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Greedy and DP both solve optimization problems that have **optimal substructure**. Greedy additionally requires the **greedy-choice property** — a locally optimal choice that is provably globally safe (prove it with an exchange argument; disprove it with a counterexample). Greedy is fast (`O(n log n)`) but only correct for special problems (activity selection, fractional knapsack, Huffman, MST, Dijkstra). DP additionally requires **overlapping subproblems**; it solves each subproblem once via **memoization** (top-down) or **tabulation** (bottom-up), trading memory for guaranteed optimality. Design any DP with the 5-step recipe (state, transition, base, order, answer). Master the canonical families (knapsack, coin change, LIS, LCS/edit distance, interval, grid, tree, bitmask), optimize space with rolling arrays, and reconstruct solutions via parent tables. When greedy fails, DP is the fallback; when subproblems don't overlap, plain divide-and-conquer suffices.

**Pointer-based recap:**
- → **Both need optimal substructure.** Greedy adds greedy-choice; DP adds overlapping subproblems.
- → **Greedy:** local choice, no reconsideration, `O(n log n)`, needs proof (exchange argument).
- → **Greedy classics:** activity selection (earliest finish), fractional knapsack (ratio), Huffman, MST, Dijkstra.
- → **Greedy fails:** arbitrary coin change, 0/1 knapsack, longest path → use DP.
- → **DP = recursion + caching.** Top-down (memo) or bottom-up (tabulation), same complexity = states × transition.
- → **DP recipe:** State, Transition, Base, Order, Answer.
- → **Families:** knapsack, coin change, LIS (`O(n log n)`), LCS/edit distance, interval (`O(n³)`), grid, tree, bitmask.
- → **0/1 knapsack space-opt:** iterate capacity **downward**; unbounded: **upward**.
- → **Rolling arrays** cut `O(nm)` → `O(m)`; **reconstruct** via parent table / table walk.
- → **Pseudo-polynomial** (`O(nW)`): polynomial in value, not bit-length.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────────── GREEDY vs DP CHEAT SHEET ──────────────────────────┐
│ OPTIMAL SUBSTRUCTURE: optimal solution built from optimal sub-solutions        │
│ GREEDY  = optimal substructure + GREEDY-CHOICE (locally optimal = safe)         │
│   prove via EXCHANGE ARGUMENT ; disprove via COUNTEREXAMPLE                     │
│   classics: activity(earliest finish), fractional knapsack(ratio), Huffman,     │
│             Kruskal/Prim MST, Dijkstra ; O(n log n)                             │
│   FAILS on: arbitrary coin change, 0/1 knapsack, longest path -> use DP         │
│                                                                                │
│ DP = optimal substructure + OVERLAPPING SUBPROBLEMS ; each solved once          │
│   top-down (memo, lazy) | bottom-up (tabulation, iterative, space-optimizable)  │
│   RECIPE: State, Transition, Base, Order, Answer                                │
│   COMPLEXITY = #states × transition cost                                        │
│                                                                                │
│ FAMILIES                                                                        │
│   1-D: stairs, house robber, Kadane, decode ways                                │
│   knapsack 0/1  dp[i][w]=max(skip, v+dp[i-1][w-wi])   O(nW)  (cap loop DOWN)     │
│   unbounded/coin dp[a]=min(dp[a-c]+1)                 (cap loop UP)              │
│   LIS O(n²) or O(n log n) tails+lower_bound                                      │
│   LCS/edit dp[i][j] over prefixes  O(nm)                                         │
│   interval dp[i][j]=min/max over split k   O(n³)                                 │
│   grid dp[i][j]=dp[i-1][j]+dp[i][j-1] ; tree DP via DFS ; bitmask dp[mask][i]    │
│                                                                                │
│ SPACE: rolling arrays O(nm)->O(m) ; RECONSTRUCT via parent table / table walk    │
│ SENTINEL: use 1e9 not INT_MAX (avoid +1 overflow)                               │
└────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Greedy needs* the greedy-choice property (prove via exchange argument).
- *DP needs* optimal substructure + overlapping subproblems.
- *DP complexity* = #states × transition cost.
- *0/1 knapsack space-opt* iterates capacity **downward**; unbounded **upward**.
- *LIS* in `O(n log n)` via `tails` + `lower_bound`.
- *Greedy fails* on coins {1,3,4} amount 6 (gives 3, optimal 2).

---

*End of Chapter 56. Next: [Chapter 57 — Sliding Window, Two Pointers & Binary Search Patterns](ch57-sliding-window-two-pointers-binary-search.md).*
