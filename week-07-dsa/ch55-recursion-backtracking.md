# Chapter 55 — Recursion, Backtracking & Divide-and-Conquer

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 20–40 min | **Importance:** 10/10
>
> **Section:** S13 Algorithms | **Week:** 7 | **Prerequisites:** [Ch 15 Memory Model (stack)](../week-03-memory-pointers/ch15-memory-model.md), [Ch 04 Control Flow & Functions](../week-01-foundations/ch04-control-flow-functions.md), [Ch 54 Sorting & Searching](ch54-sorting-searching.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What recursion is (and the call stack)
   - 4.2 Base case & recursive case — the two mandatory parts
   - 4.3 The recursion tree & how to read complexity from it
   - 4.4 Recurrences & the Master Theorem
   - 4.5 Head vs tail recursion; recursion → iteration
   - 4.6 Types of recursion (linear, binary, multiple, mutual, nested)
   - 4.7 Backtracking — the systematic search template
   - 4.8 Pruning & constraint propagation
   - 4.9 Divide and conquer — the paradigm
   - 4.10 Recursion vs memoization vs DP (the bridge to Ch 56)
   - 4.11 Stack depth, tail-call optimization, and stack overflow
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

- Explain **exactly what happens on the call stack** when a recursive function runs, including how stack frames are created and destroyed.
- Write correct recursion by always defining the **base case** and the **recursive case**, and prove termination.
- Draw a **recursion tree** and read time/space complexity directly from it.
- Solve **recurrence relations** with the **Master Theorem**, the recursion-tree method, and substitution.
- Convert recursion to iteration (and back), and explain **tail recursion**.
- Apply the universal **backtracking template** to permutations, combinations, subsets, N-Queens, Sudoku, word search, and constraint problems — with **pruning**.
- Apply **divide and conquer** (merge sort, quickselect, binary search, closest pair, fast exponentiation, Karatsuba) and analyze it.
- Recognize when recursion overlaps subproblems and needs **memoization** (bridge to [Ch 56](ch56-greedy-dp.md)).
- Diagnose and prevent **stack overflow**.

---

## 2. Prerequisites

- **The call stack and stack frames** — from [Ch 15](../week-03-memory-pointers/ch15-memory-model.md). We re-explain the essentials here.
- **Functions, parameters, return values** — [Ch 04](../week-01-foundations/ch04-control-flow-functions.md).
- **Basic complexity (Big-O)** — [Ch 29](../week-04-stl/ch29-complexity-reference.md).
- **`std::vector`, references, `std::string`** — used throughout.

All algorithmic terms are defined inline the first time they appear.

---

## 3. Intuition & Real-World Analogy

### The problem recursion solves

Some problems are **self-similar**: a big instance is defined in terms of smaller instances of the *same* problem. "The factorial of `n` is `n` times the factorial of `n-1`." "To explore a folder, explore each subfolder the same way." Recursion lets you write the solution the way the problem is *defined*, without manually managing loops and stacks.

### Analogy 1: Russian nesting dolls (Matryoshka)

To find the smallest doll: open the current doll. If it's solid (no doll inside) → that's the smallest (**base case**). Otherwise, there's a smaller doll inside → repeat the exact same procedure on it (**recursive case**). Each "open one doll" is a stack frame; the innermost solid doll stops the process.

### Analogy 2: exploring a maze by leaving breadcrumbs (backtracking)

At each junction, pick a direction and drop a breadcrumb. If you hit a dead end, **walk back** to the last junction (remove the breadcrumb) and try a different direction. That "make a choice → explore → if it fails, undo the choice and try the next" loop is exactly **backtracking**.

### Analogy 3: a manager delegating work (divide and conquer)

A manager given a huge task splits it into two halves, hands each half to a subordinate (who does the same recursively), then **combines** the two results. Sorting a pile of papers: split, let two people sort halves, merge. This is **divide and conquer**: *divide, conquer (recurse), combine.*

---

## 4. Complete Explanation (Theory)

### 4.1 What recursion is (and the call stack)

**Recursion** is a function calling itself (directly or through other functions) to solve a smaller instance of the same problem. Each call gets its own **stack frame** (also *activation record*): a region of the **call stack** holding that call's parameters, local variables, and the **return address** (where to resume in the caller).

When `f` calls `f`, a *new* frame is pushed — the caller's frame is preserved untouched beneath it. When a call returns, its frame is **popped**, and control resumes in the caller. So a recursion of depth `d` uses `d` frames of stack **simultaneously**. This is why recursion depth translates directly into memory use and can cause **stack overflow**.

```cpp
int fact(int n) {
    if (n <= 1) return 1;      // base case
    return n * fact(n - 1);    // recursive case
}
```

### 4.2 Base case & recursive case — the two mandatory parts

Every correct recursion has:

1. **Base case(s):** the smallest input(s) solved directly, *without* recursing. This *stops* the recursion.
2. **Recursive case(s):** solve the problem assuming a solution to a **strictly smaller** subproblem exists ("recursive leap of faith"), and combine.

**Termination proof obligation:** each recursive call must move *strictly closer* to a base case (e.g., `n → n-1`, or a range that shrinks). If it doesn't, you get **infinite recursion → stack overflow**. Missing or unreachable base cases are the #1 recursion bug.

### 4.3 The recursion tree & how to read complexity from it

A **recursion tree** draws each call as a node, with edges to the calls it makes. Complexity = (number of nodes) × (work per node), or sum of work across levels.

- **Linear recursion** (`fact`): each call makes one call → a *chain* of `n` nodes → `O(n)` time, `O(n)` stack depth.
- **Binary recursion** (naive Fibonacci): each call makes two → a tree of ~`2^n` nodes → `O(2^n)` time. This exponential blow-up is *the* motivation for memoization.
- **Divide and conquer** (merge sort): each call splits into 2 halves and does `O(n)` merge work → `log n` levels × `O(n)` per level → `O(n log n)`.

### 4.4 Recurrences & the Master Theorem

A **recurrence relation** expresses a function's running time in terms of itself, e.g. `T(n) = 2T(n/2) + O(n)`. The **Master Theorem** solves recurrences of the form:

```
T(n) = a·T(n/b) + f(n)      (a ≥ 1, b > 1)
```

Compare `f(n)` with `n^(log_b a)` (call the latter the "watershed"):

| Case | Condition | Result |
|------|-----------|--------|
| 1 | `f(n) = O(n^(log_b a − ε))` (work dominated by leaves) | `T(n) = Θ(n^(log_b a))` |
| 2 | `f(n) = Θ(n^(log_b a) · log^k n)` (balanced) | `T(n) = Θ(n^(log_b a) · log^(k+1) n)` |
| 3 | `f(n) = Ω(n^(log_b a + ε))` (work dominated by root) + regularity | `T(n) = Θ(f(n))` |

Examples:
- **Merge sort:** `a=2, b=2, f=n`. `n^(log₂2)=n^1=n`. Case 2 (`k=0`) → `Θ(n log n)`. ✅
- **Binary search:** `a=1, b=2, f=1`. `n^(log₂1)=n^0=1`. Case 2 → `Θ(log n)`. ✅
- **Naive matrix mult (divide):** `a=8, b=2, f=n²`. `n^(log₂8)=n³`. Case 1 → `Θ(n³)`.
- **Karatsuba:** `a=3, b=2, f=n`. `n^(log₂3)≈n^1.585`. Case 1 → `Θ(n^1.585)`.

For recurrences that don't fit (unequal splits like quicksort `T(n)=T(n-1)+O(n)` → `O(n²)`), use the **recursion-tree** or **substitution** method.

### 4.5 Head vs tail recursion; recursion → iteration

- **Tail recursion:** the recursive call is the **last** operation — nothing happens after it returns. `return f(n-1, acc*n);`. A compiler *can* reuse the current frame (tail-call optimization, TCO) turning it into a loop → `O(1)` stack.
- **Head/body recursion:** work happens *after* the recursive call returns (`return n * fact(n-1)` — the multiply happens after). Cannot be trivially TCO'd.

**Every recursion can be rewritten iteratively** using an explicit stack (that's literally what the call stack is). Tail recursions become simple loops; tree recursions become loops with an explicit `std::stack`.

```cpp
// tail-recursive factorial (accumulator)
int factTail(int n, int acc = 1) {
    if (n <= 1) return acc;
    return factTail(n - 1, acc * n);   // last action -> TCO-able
}
```

### 4.6 Types of recursion (linear, binary, multiple, mutual, nested)

- **Linear:** one recursive call per invocation (`fact`).
- **Binary:** two calls (`fib`, merge sort).
- **Multiple / k-ary:** many calls (permutations: `n` branches per level).
- **Mutual (indirect):** `isEven` calls `isOdd` calls `isEven`.
- **Nested:** the argument itself is a recursive call (Ackermann: `A(m, A(m-1, n))`).

### 4.7 Backtracking — the systematic search template

**Backtracking** is depth-first search over the space of *partial solutions*. At each step you **choose** an option, **recurse** to extend the partial solution, then **un-choose** (undo) to try the next option. It systematically enumerates candidates while abandoning ("pruning") any partial candidate that cannot possibly complete to a valid solution.

**Universal template:**

```
backtrack(state):
    if state is a complete solution:
        record it
        return
    for each choice in options(state):
        if choice is valid (constraints hold):
            apply(choice)          # make the move
            backtrack(state')      # explore
            undo(choice)           # UNDO -- the "back" in backtracking
```

The **undo** step is what distinguishes backtracking from plain recursion: you mutate a shared state (a path, a board, a `used[]` array), explore, then restore it so sibling branches see a clean state. This gives `O(1)`-ish per-step memory instead of copying the whole state each call.

Classic backtracking problems: **subsets** (`2^n`), **permutations** (`n!`), **combinations** (`C(n,k)`), **N-Queens**, **Sudoku**, **word search**, **generate parentheses**, **palindrome partitioning**, **combination sum**, **graph coloring**.

### 4.8 Pruning & constraint propagation

Naive backtracking explores the whole tree; **pruning** cuts branches early using constraints, turning intractable searches into feasible ones:

- **Feasibility pruning:** stop as soon as a partial solution violates a constraint (N-Queens: don't place a queen on an attacked square).
- **Bound pruning (branch & bound):** if the best possible completion of this branch can't beat the current best, abandon it.
- **Symmetry breaking:** avoid exploring symmetric duplicates (e.g., only place the first queen in the left half).
- **Ordering:** try the most-constrained choice first (Sudoku: fill the cell with fewest candidates) → fail fast, prune more.

Good pruning is often the difference between `O(n!)` and something that finishes.

### 4.9 Divide and conquer — the paradigm

**Divide and conquer (D&C)** solves a problem in three steps:

1. **Divide** the problem into smaller subproblems (usually of the same type).
2. **Conquer** each subproblem by recursing (base case solves directly).
3. **Combine** the sub-results into the answer.

The *work* can be in the divide step (quicksort's partition), the combine step (merge sort's merge), or both. Canonical D&C algorithms:

| Algorithm | Divide | Combine | Complexity |
|-----------|--------|---------|-----------|
| Merge sort | split in half | merge | `O(n log n)` |
| Quicksort | partition by pivot | (none) | `O(n log n)` avg |
| Quickselect | partition | recurse one side | `O(n)` avg |
| Binary search | pick middle | (none) | `O(log n)` |
| Fast power `x^n` | `x^(n/2)` squared | multiply | `O(log n)` |
| Karatsuba multiply | 3 half-size mults | shifts + adds | `O(n^1.585)` |
| Closest pair of points | split by x | strip check | `O(n log n)` |
| Maximum subarray (D&C) | left/right/cross | max of three | `O(n log n)` |

**D&C vs plain recursion:** all D&C is recursion, but D&C specifically *splits into multiple subproblems and combines*. **D&C vs DP:** D&C subproblems are usually **independent** (no overlap); when subproblems **overlap**, you want DP/memoization (Ch 56).

### 4.10 Recursion vs memoization vs DP (the bridge to Ch 56)

Naive `fib(n)` is `O(2^n)` because it **recomputes** the same subproblems (`fib(3)` is computed many times). **Memoization** caches each subproblem's result the first time it's computed; subsequent calls return the cached value → each of the `n` distinct subproblems is computed once → `O(n)`. This is **top-down DP**. Rewriting it as a bottom-up loop is **tabulation**. The trigger to switch from recursion to memoization is **overlapping subproblems** — covered fully in [Ch 56](ch56-greedy-dp.md).

```cpp
long long fibMemo(int n, std::vector<long long>& memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];         // cache hit
    return memo[n] = fibMemo(n-1, memo) + fibMemo(n-2, memo);
}
```

### 4.11 Stack depth, tail-call optimization, and stack overflow

The call stack is finite (typically ~1–8 MB). A recursion of depth `d` with frame size `s` uses `d·s` bytes. Deep recursion (`d ≈ 10^5`–`10^6`) can exceed the stack and crash with **stack overflow** (a segfault, not a catchable C++ exception on most platforms).

- **Guaranteed TCO?** No — C++ does **not** guarantee tail-call optimization (unlike Scheme). Compilers *may* do it at `-O2`, but don't rely on it for correctness.
- **Fixes for deep recursion:** convert to iteration with an explicit stack; increase the stack size (thread stack size / `ulimit`); or use an algorithm with shallower recursion (e.g., recurse on the smaller half first — quicksort's `O(log n)` stack trick).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Call stack growing and shrinking for `fact(4)`

```
call fact(4)                 stack (top at bottom)
  push fact(4)               [fact(4)]
  call fact(3)               [fact(4)][fact(3)]
    call fact(2)             [fact(4)][fact(3)][fact(2)]
      call fact(1)           [fact(4)][fact(3)][fact(2)][fact(1)]
      fact(1)=1  return -----pop fact(1)-> returns 1
    fact(2)=2*1=2 return ----pop fact(2)-> returns 2
  fact(3)=3*2=6 return ------pop fact(3)-> returns 6
fact(4)=4*6=24 return --------pop fact(4)-> returns 24
```

### 5.2 Recursion tree for naive `fib(5)` (exponential, overlapping)

```
                      fib(5)
              /                   \
          fib(4)                 fib(3)
         /      \               /      \
     fib(3)    fib(2)       fib(2)    fib(1)
     /   \     /   \        /   \
  fib(2) f(1) f(1) f(0)  f(1)  f(0)
   / \
 f(1) f(0)

fib(3) computed 2x, fib(2) computed 3x  ->  wasted work -> memoize!
```

### 5.3 Backtracking tree for subsets of {1,2,3}

```
                         []                    each level: include or skip the next element
              include1 /    \ skip1
                    [1]        []
           inc2 /   \       /    \
             [1,2]   [1]  [2]      []
          / \     / \   / \      /  \
     [1,2,3][1,2][1,3][1][2,3][2][3][]     <- 2^3 = 8 leaves = 8 subsets
```

### 5.4 N-Queens pruning (4x4): a diagonal conflict cuts a branch

```
place Q at (row0,col0):    . Q . .     try row1:
  col0 -> same column (X)  Q . . .        col0: X (column)
  col1 -> diagonal   (X)   . Q . .        col1: X (diagonal from (0,1))
  col2 -> OK, recurse      . . Q .        col2: OK -> go deeper
  col3 -> ...              . . . Q        (branch pruned as soon as attack found)
```

### 5.5 Divide and conquer control flow (merge sort)

```
DIVIDE  ────────────►  CONQUER (recurse) ────────────►  COMBINE
[whole array]           sort left half                   merge halves
   split                sort right half                  into sorted whole
```

---

## 6. Syntax Reference

```cpp
// --- Basic recursion ---
int f(int n) {
    if (base_condition) return base_value;   // base case FIRST
    return /* combine */ f(smaller);         // recursive case
}

// --- Backtracking skeleton (subsets) ---
void backtrack(int start, std::vector<int>& path,
               const std::vector<int>& nums, std::vector<std::vector<int>>& out) {
    out.push_back(path);                       // record current partial solution
    for (int i = start; i < (int)nums.size(); ++i) {
        path.push_back(nums[i]);               // choose
        backtrack(i + 1, path, nums, out);     // explore
        path.pop_back();                       // un-choose (undo)
    }
}

// --- Divide and conquer skeleton ---
Result solve(range r) {
    if (small(r)) return base(r);              // conquer base
    auto [a, b] = divide(r);                    // divide
    return combine(solve(a), solve(b));         // combine
}

// --- Memoized recursion (top-down DP) ---
int rec(int state, std::vector<int>& memo) {
    if (is_base(state)) return base_val;
    int& m = memo[state];
    if (m != UNSET) return m;                   // cache hit
    return m = /* combine over transitions */;  // compute + store
}
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Factorial, Fibonacci (naive vs memoized), power

```cpp
// basics.cpp
#include <iostream>
#include <vector>

long long fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }

long long fibNaive(int n) { return n <= 1 ? n : fibNaive(n-1) + fibNaive(n-2); }

long long fibMemo(int n, std::vector<long long>& memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];
    return memo[n] = fibMemo(n-1, memo) + fibMemo(n-2, memo);
}

long long fastPow(long long base, int exp) {   // O(log exp) divide & conquer
    if (exp == 0) return 1;
    long long half = fastPow(base, exp / 2);
    return (exp % 2 == 0) ? half * half : half * half * base;
}

int main() {
    std::cout << "5! = " << fact(5) << '\n';
    std::cout << "fibNaive(10) = " << fibNaive(10) << '\n';
    std::vector<long long> memo(21, -1);
    std::cout << "fibMemo(20) = " << fibMemo(20, memo) << '\n';
    std::cout << "2^10 = " << fastPow(2, 10) << '\n';
}
```

Expected output:

```text
5! = 120
fibNaive(10) = 55
fibMemo(20) = 6765
2^10 = 1024
```

### Example 2 — Subsets (the power set) via backtracking

```cpp
// subsets.cpp
#include <iostream>
#include <vector>

void backtrack(int start, std::vector<int>& path,
               const std::vector<int>& nums,
               std::vector<std::vector<int>>& out) {
    out.push_back(path);                        // every node is a valid subset
    for (int i = start; i < (int)nums.size(); ++i) {
        path.push_back(nums[i]);                // choose nums[i]
        backtrack(i + 1, path, nums, out);      // explore with it
        path.pop_back();                        // undo
    }
}

int main() {
    std::vector<int> nums = {1, 2, 3};
    std::vector<std::vector<int>> out;
    std::vector<int> path;
    backtrack(0, path, nums, out);
    for (auto& s : out) {
        std::cout << '[';
        for (std::size_t i = 0; i < s.size(); ++i)
            std::cout << s[i] << (i + 1 < s.size() ? "," : "");
        std::cout << "]\n";
    }
}
```

Expected output:

```text
[]
[1]
[1,2]
[1,2,3]
[1,3]
[2]
[2,3]
[3]
```

### Example 3 — Permutations via backtracking with a `used[]` array

```cpp
// permutations.cpp
#include <iostream>
#include <vector>

void permute(std::vector<int>& nums, std::vector<int>& path,
             std::vector<bool>& used, std::vector<std::vector<int>>& out) {
    if (path.size() == nums.size()) { out.push_back(path); return; }
    for (std::size_t i = 0; i < nums.size(); ++i) {
        if (used[i]) continue;                  // skip already-used elements
        used[i] = true; path.push_back(nums[i]);      // choose
        permute(nums, path, used, out);               // explore
        path.pop_back(); used[i] = false;             // undo
    }
}

int main() {
    std::vector<int> nums = {1, 2, 3};
    std::vector<int> path; std::vector<bool> used(nums.size(), false);
    std::vector<std::vector<int>> out;
    permute(nums, path, used, out);
    for (auto& p : out) {
        for (int x : p) std::cout << x;
        std::cout << ' ';
    }
    std::cout << '\n';
    std::cout << "count = " << out.size() << '\n';
}
```

Expected output:

```text
123 132 213 231 312 321
count = 6
```

### Example 4 — N-Queens (count solutions) with pruning

```cpp
// nqueens.cpp
#include <iostream>
#include <vector>
#include <cmath>

bool safe(const std::vector<int>& pos, int row, int col) {
    for (int r = 0; r < row; ++r) {
        int c = pos[r];
        if (c == col) return false;                       // same column
        if (std::abs(c - col) == std::abs(r - row)) return false; // diagonal
    }
    return true;
}

int solve(int n, int row, std::vector<int>& pos) {
    if (row == n) return 1;                               // placed all queens
    int count = 0;
    for (int col = 0; col < n; ++col)
        if (safe(pos, row, col)) {                        // prune attacked squares
            pos[row] = col;                               // choose
            count += solve(n, row + 1, pos);              // explore
            // implicit undo: pos[row] overwritten next iteration
        }
    return count;
}

int main() {
    for (int n = 4; n <= 8; ++n) {
        std::vector<int> pos(n, -1);
        std::cout << n << "-queens solutions: " << solve(n, 0, pos) << '\n';
    }
}
```

Expected output:

```text
4-queens solutions: 2
5-queens solutions: 10
6-queens solutions: 4
7-queens solutions: 40
8-queens solutions: 92
```

### Example 5 — Recursion → iteration (Tower of Hanoi) and mutual recursion

```cpp
// hanoi_mutual.cpp
#include <iostream>

int moves = 0;
void hanoi(int n, char from, char to, char aux) {
    if (n == 0) return;
    hanoi(n - 1, from, aux, to);     // move n-1 out of the way
    ++moves;                          // move disk n: from -> to
    hanoi(n - 1, aux, to, from);     // bring n-1 onto the target
}

bool isOdd(int n);                    // mutual recursion needs a forward declaration
bool isEven(int n) { return n == 0 ? true  : isOdd(n - 1); }
bool isOdd(int n)  { return n == 0 ? false : isEven(n - 1); }

int main() {
    hanoi(4, 'A', 'C', 'B');
    std::cout << "Hanoi(4) moves = " << moves << '\n';   // 2^4 - 1 = 15
    std::cout << std::boolalpha << "isEven(10) = " << isEven(10)
              << ", isOdd(7) = " << isOdd(7) << '\n';
}
```

Expected output:

```text
Hanoi(4) moves = 15
isEven(10) = true, isOdd(7) = true
```

### Example 6 — Divide and conquer: maximum subarray sum

```cpp
// max_subarray_dc.cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>

int crossSum(const std::vector<int>& a, int lo, int mid, int hi) {
    int left = INT_MIN, sum = 0;
    for (int i = mid; i >= lo; --i) { sum += a[i]; left = std::max(left, sum); }
    int right = INT_MIN; sum = 0;
    for (int i = mid + 1; i <= hi; ++i) { sum += a[i]; right = std::max(right, sum); }
    return left + right;
}

int maxSub(const std::vector<int>& a, int lo, int hi) {
    if (lo == hi) return a[lo];                          // base case
    int mid = lo + (hi - lo) / 2;
    return std::max({ maxSub(a, lo, mid),                // best in left
                      maxSub(a, mid + 1, hi),            // best in right
                      crossSum(a, lo, mid, hi) });       // best crossing middle
}

int main() {
    std::vector<int> a = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    std::cout << "max subarray sum = "
              << maxSub(a, 0, static_cast<int>(a.size()) - 1) << '\n';   // [4,-1,2,1]=6
}
```

Expected output:

```text
max subarray sum = 6
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 2's subset generation** for `nums = {1,2,3}` and understand the choose/explore/undo dance. Notation: `path` is the current partial subset; `start` is the next index we may add.

```
backtrack(start=0, path=[])
  record []                                  -> out: []
  i=0: choose 1 -> path=[1]
       backtrack(1, [1])
         record [1]                          -> out: [1]
         i=1: choose 2 -> path=[1,2]
              backtrack(2, [1,2])
                record [1,2]                 -> out: [1,2]
                i=2: choose 3 -> path=[1,2,3]
                     backtrack(3, [1,2,3])
                       record [1,2,3]        -> out: [1,2,3]
                       (loop range empty)
                     undo 3 -> path=[1,2]
                (loop ends)
              undo 2 -> path=[1]
         i=2: choose 3 -> path=[1,3]
              backtrack(3, [1,3])
                record [1,3]                 -> out: [1,3]
              undo 3 -> path=[1]
         (loop ends)
       undo 1 -> path=[]
  i=1: choose 2 -> path=[2] ...              -> out: [2], [2,3]
  i=2: choose 3 -> path=[3] ...              -> out: [3]
```

Key observations:
- **Every node** (not just leaves) is recorded — that's why we get all `2³ = 8` subsets.
- The **`push_back` / `pop_back` pair** is the choose/undo. After `backtrack` returns, `path` is exactly what it was before — so the next `i` starts from a clean state. This shared-mutable-state-plus-undo is what makes backtracking memory-efficient (we never copy the whole path per branch, only record snapshots when we store into `out`).
- **Time complexity:** there are `2^n` subsets, and copying each into `out` costs up to `O(n)`, so `O(n · 2^n)` total — optimal for *generating* all subsets.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++17/20) |
|--------|-------------------|-------------------|
| Recursive lambdas | Not possible directly | `std::function` self-capture, or C++23 `this` deducing; often use a helper struct or `auto&& self` (Y-combinator style) |
| Passing state | Raw arrays + length | `std::vector`, `std::span` (C++20) |
| Memo table | C-array or `std::map` | `std::vector`, `std::unordered_map`, `std::optional` for "unset" |
| Multiple returns | Out-params | Structured bindings `auto [a,b] = divide(...)` |
| `constexpr` recursion | Limited (C++11 single-return) | Full `constexpr` recursion (compile-time factorials, etc.) |

Recursive lambda in modern C++ (generic-lambda "self" trick):

```cpp
auto fact = [](auto&& self, int n) -> long long {
    return n <= 1 ? 1 : n * self(self, n - 1);
};
long long f5 = fact(fact, 5);   // 120
```

`constexpr` compile-time recursion:

```cpp
constexpr long long cfact(int n) { return n <= 1 ? 1 : n * cfact(n - 1); }
static_assert(cfact(5) == 120);   // computed by the compiler
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Recursion supported | Yes | Yes | Yes | Yes | Yes |
| Guaranteed tail-call opt | ❌ | ❌ | ❌ | ❌ (planned, `become` RFC) | ❌ |
| Default recursion limit | Stack size (~1–8 MB) | Stack size | Stack size (~512 KB) | Stack size | **`sys.setrecursionlimit`, default 1000** |
| Stack overflow behavior | Segfault (uncatchable) | Segfault | `StackOverflowError` (catchable) | Abort | `RecursionError` (catchable exception) |
| Idiomatic for deep loops | Prefer iteration | Prefer iteration | Prefer iteration | Prefer iteration | Prefer iteration (low limit) |

**Big picture:** Recursion semantics are nearly identical across languages, but **failure modes differ**: Python and Java turn deep recursion into a catchable error; C/C++/Rust crash the process. None guarantees TCO, so for very deep recursion, convert to iteration in every language. Python's low default limit (1000) makes recursion depth a practical constraint far sooner than in C++.

---

## 11. Compiler Behavior & Memory Implications

- **Frame layout.** Each call pushes a frame: saved registers, return address, parameters, locals, alignment padding. Frame size depends on how many locals/large objects the function has — a recursive function with a big `std::array<int, 1000>` local uses ~4 KB **per level**, exhausting the stack fast.
- **Tail-call optimization (TCO).** At `-O2`, GCC/Clang *may* convert a tail call into a jump (reusing the frame), making tail recursion `O(1)` stack. But it's **not guaranteed** — a debug build (`-O0`) won't, and even at `-O2` non-trivial destructors after the call can block it. Never depend on TCO for correctness.
- **Inlining recursion.** Compilers can partially inline/unroll shallow recursion but cannot fully inline unbounded recursion. `constexpr` recursion is evaluated entirely at compile time (no runtime stack).
- **Passing large state by value** copies it into each frame — pass by **reference** (`std::vector<int>&`) to share one copy across the recursion (this is why backtracking passes `path` by reference and undoes it).
- **Stack size.** Default main-thread stack: Linux ~8 MB, Windows ~1 MB, typical thread ~1 MB. Depth `d` × frame size `s` must stay under this. `ulimit -s` (Linux) or thread attributes can raise it.

---

## 12. Performance Considerations

- **Overlapping subproblems ⇒ memoize.** Naive `fib` is `O(2^n)`; memoized is `O(n)`. Any recursion whose recursion tree repeats subproblems is begging for a cache (top-down DP).
- **Recursion overhead.** Each call has call/return + frame setup cost. For hot inner loops, an iterative version (or TCO) avoids this. But don't prematurely convert — clarity often wins, and the compiler optimizes well.
- **Prune aggressively in backtracking.** The exponential base shrinks dramatically with good pruning; N-Queens with constraint checks solves `n=12+` quickly, brute force does not.
- **Recurse on the smaller half first** (quicksort/quickselect) to bound stack depth to `O(log n)` even in bad cases; combine with a loop on the larger half.
- **Prefer iteration for very deep linear recursion** (e.g., processing a `10^6`-node linked list) to avoid stack overflow.
- **Cache locality:** D&C on contiguous arrays (merge/quick sort) is cache-friendly; recursion over pointer-chasing structures (trees, graphs) is not — the algorithm, not recursion itself, dictates locality.
- **`std::function` in recursive lambdas** adds indirection/allocation; the `auto&& self` trick is zero-overhead.

---

## 13. Common Mistakes

- **Missing or unreachable base case** → infinite recursion → stack overflow. Always write the base case first and prove each call shrinks the input.
- **Base case that never triggers** (e.g., `n != 0` guard but you decrement past 0 for negative input). Use `<=` guards defensively.
- **Forgetting to undo in backtracking** — not doing `path.pop_back()` / `used[i]=false` corrupts sibling branches. Every "choose" needs a matching "un-choose."
- **Copying state instead of sharing+undo** — passing `path` by value works but is `O(n)` per call; pass by reference and undo.
- **Recomputing overlapping subproblems** without memoization → exponential blowup.
- **Off-by-one in the `start` index** of combination/subset backtracking → duplicates or missing cases. Use `i+1` (not `start+1`) to advance.
- **Integer overflow** in `fact`/`fib` for moderate `n` — use `long long` or big integers.
- **Assuming TCO** — deep tail recursion still overflows at `-O0` and often at `-O2`.
- **Mutating a container while iterating it recursively** — leads to iterator invalidation/UB.
- **Deep recursion on adversarial input** (sorted array + naive quicksort pivot) → `O(n)` depth → overflow. Randomize / recurse smaller-side-first.

---

## 14. Best Practices & Coding Standards

- **Write the base case(s) first**, then the recursive case; verify termination (strictly smaller argument).
- **Pass large state by reference** and use explicit choose/undo in backtracking.
- **Add pruning early** — check constraints *before* recursing, not after.
- **Memoize** the moment you see overlapping subproblems (or move to bottom-up DP, Ch 56).
- **Bound recursion depth**: for potentially deep recursion, prefer iteration or an explicit stack; recurse on the smaller subproblem first.
- **Use `constexpr`** for compile-time-computable recursions.
- **Name the recursion by its invariant** (what `solve(i, j)` means) and document it — this is the single biggest clarity win.
- **Core Guidelines:** F.6/F.7 (pass by reference for large objects), ES.107 (don't rely on UB), prefer standard algorithms when they express the same intent (e.g., `std::next_permutation` instead of hand-rolled permutations when order suffices).
- Test with sanitizers: `-fsanitize=address` catches stack overflow and out-of-bounds in memo tables.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"Generate all subsets/permutations/combinations."* — The backtracking template with correct choose/explore/undo and complexity (`2^n`, `n!`, `C(n,k)`).
- *"Solve N-Queens / Sudoku / word search."* — Backtracking **with pruning**; they want to see you cut invalid branches early.
- *"Analyze this recurrence."* — Master Theorem application, or recursion-tree reasoning.
- *"Convert this recursion to iteration"* / *"why might this recursion crash?"* — Stack depth, TCO, explicit stack.
- *"Naive recursion is slow — optimize it."* — Recognize overlapping subproblems → memoize → often then convert to bottom-up DP.
- *"Implement `pow(x, n)` in O(log n)"* / *"merge sort"* / *"quickselect"* — D&C fluency.

**Real industry usage:** compilers and interpreters use recursion for parsing (recursive descent parsers) and AST traversal; filesystems and UIs recurse over trees; divide-and-conquer underpins parallel frameworks (fork/join, MapReduce), FFT (signal processing), and computational geometry; backtracking powers constraint solvers, regex engines, SAT solvers, and puzzle/AI search. Understanding stack depth is critical in embedded/kernel code where stacks are tiny.

---

## 16. FAQs

**Q: When should I use recursion vs iteration?**
A: Use recursion when the problem is naturally self-similar (trees, D&C, backtracking) and depth is bounded/logarithmic. Use iteration when depth could be large/linear (avoid stack overflow) or in hot performance paths.

**Q: Does C++ optimize tail recursion?**
A: It *may* at `-O2`, but it is **not guaranteed** by the standard. Don't rely on it; convert to a loop if you need `O(1)` stack.

**Q: What's the difference between recursion, backtracking, and divide-and-conquer?**
A: Backtracking and D&C are both *kinds of recursion*. Backtracking explores partial solutions with undo (search/enumeration). D&C splits into independent subproblems and combines results.

**Q: How is backtracking different from brute force?**
A: Backtracking *is* a brute-force search, but it **prunes** invalid partial solutions early instead of generating all candidates and filtering at the end — often exponentially faster.

**Q: When do I add memoization?**
A: When the recursion tree recomputes the same subproblem. If subproblems are all distinct (like merge sort), memoization won't help.

**Q: How deep can C++ recursion go?**
A: Until the stack (≈1–8 MB) is exhausted — often ~10^4–10^5 frames depending on frame size. Beyond that, use iteration.

**Q: Why pass the path by reference in backtracking and then undo, instead of by value?**
A: By-value copies the whole path each call (`O(n)` extra per node → much more memory/time). Share one path by reference and restore it (undo) so it stays correct across branches.

**Q: Can a recursion have multiple base cases?**
A: Yes — e.g., Fibonacci has two (`n==0`, `n==1`); some problems need several boundary conditions. Handle all of them before recursing.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. Every correct recursion must have: A) A loop B) A base case C) Two parameters D) A global variable
2. Naive Fibonacci runs in: A) O(n) B) O(n log n) C) O(2^n) D) O(n²)
3. The Master Theorem solves recurrences of the form: A) T(n)=T(n-1)+c B) T(n)=aT(n/b)+f(n) C) T(n)=T(n/2)+T(n/3) D) any recurrence
4. For `T(n)=2T(n/2)+O(n)`, T(n) is: A) O(n) B) O(n log n) C) O(n²) D) O(log n)
5. Tail recursion is when the recursive call is: A) First B) Last operation C) Inside a loop D) In the base case
6. The "undo" step is essential in: A) Divide and conquer B) Backtracking C) Memoization D) Tail recursion
7. Number of subsets of an n-element set: A) n! B) 2^n C) n² D) C(n,2)
8. Number of permutations of n distinct elements: A) 2^n B) n² C) n! D) n log n
9. C++ guarantees tail-call optimization: A) Always B) At -O2 C) Never guaranteed D) Only for constexpr
10. Binary search recurrence `T(n)=T(n/2)+O(1)` gives: A) O(1) B) O(log n) C) O(n) D) O(n log n)
11. Which is NOT typically divide and conquer? A) Merge sort B) Quickselect C) Linear search D) Karatsuba
12. Stack overflow in C++ usually results in: A) Catchable exception B) Segfault C) Compile error D) Warning
13. Memoization helps when subproblems are: A) Independent B) Overlapping C) Sorted D) Unique
14. Karatsuba multiplication complexity: A) O(n) B) O(n log n) C) O(n^1.585) D) O(n²)
15. `pow(x,n)` by squaring is: A) O(n) B) O(log n) C) O(n log n) D) O(1)
16. Mutual recursion means: A) Two functions call each other B) A function calls itself twice C) Nested calls D) Tail calls
17. Pruning in backtracking aims to: A) Sort branches B) Cut infeasible branches early C) Add memoization D) Reduce base cases
18. Depth of recursion equals max: A) Number of calls total B) Simultaneous stack frames C) Base cases D) Return values
19. To avoid quicksort's O(n) recursion depth, recurse first on the: A) Larger half B) Smaller half C) Left always D) Right always
20. Passing backtracking state by reference (vs value) mainly saves: A) Time only B) Memory/time (avoids copies) C) Nothing D) Stack depth

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
int f(int n){ if(n==0) return 0; return n + f(n-1); }
int main(){ std::cout << f(5); }
```
2.
```cpp
#include <iostream>
int g(int n){ if(n<=1) return 1; return g(n/2)+1; }
int main(){ std::cout << g(16); }
```
3.
```cpp
#include <iostream>
void p(int n){ if(n==0) return; std::cout<<n; p(n-1); }
int main(){ p(4); }
```
4.
```cpp
#include <iostream>
void p(int n){ if(n==0) return; p(n-1); std::cout<<n; }
int main(){ p(4); }
```
5.
```cpp
#include <iostream>
int m(int a,int b){ return b==0? a : m(b, a%b); }
int main(){ std::cout << m(48,36); }
```
6.
```cpp
#include <iostream>
int c=0; int fib(int n){ ++c; if(n<=1) return n; return fib(n-1)+fib(n-2);}
int main(){ fib(5); std::cout<<c; }
```
7.
```cpp
#include <iostream>
int a(int n){ if(n==0) return 1; return 2*a(n-1); }
int main(){ std::cout << a(5); }
```
8.
```cpp
#include <iostream>
int h(int n){ if(n<0) return 0; return n + h(n-2); }
int main(){ std::cout << h(6); }
```
9.
```cpp
#include <iostream>
void r(int n){ if(n>3) return; std::cout<<n<<' '; r(n+1); }
int main(){ r(1); }
```
10.
```cpp
#include <iostream>
int f(int n){ return n==0? 0 : f(n-1)+n*n; }
int main(){ std::cout << f(3); }
```

### 17.3 Debugging (10)

1.
```cpp
int fact(int n){ return n * fact(n-1); }   // crashes
```
2.
```cpp
int fib(int n){ if(n==1) return 1; return fib(n-1)+fib(n-2); } // fib(0)?
```
3.
```cpp
void subsets(int i, std::vector<int>& path, std::vector<int>& nums){
  out.push_back(path);
  for(int j=i;j<nums.size();++j){ path.push_back(nums[j]);
    subsets(i+1,path,nums); }   // two bugs
}
```
4.
```cpp
void permute(std::vector<int>& nums, std::vector<int>& path, std::vector<bool>& used){
  if(path.size()==nums.size()){ out.push_back(path); return; }
  for(size_t i=0;i<nums.size();++i){ path.push_back(nums[i]);
    permute(nums,path,used); path.pop_back(); }  // missing used handling
}
```
5.
```cpp
int pow2(int x,int n){ int h=pow2(x,n/2); return n==0?1:h*h; } // order bug
```
6.
```cpp
long long fibMemo(int n, std::vector<long long>& memo){
  if(n<=1) return n;
  return fibMemo(n-1,memo)+fibMemo(n-2,memo);  // memo never used
}
```
7.
```cpp
void hanoi(int n,char a,char b,char c){
  hanoi(n-1,a,c,b); move(a,b); hanoi(n-1,c,b,a); } // no base case
```
8.
```cpp
// deep recursion on 1,000,000 elements
long long sumList(Node* p){ return p? p->val + sumList(p->next) : 0; } // risk?
```
9.
```cpp
int solve(std::vector<int>& a,int i){ if(i==a.size()) return 0;
  return std::max(solve(a,i+1), a[i]+solve(a,i+1)); } // exponential
```
10.
```cpp
void backtrack(std::string& s){
  if(done(s)){ record(s); }        // missing return -> keeps going
  for(char c:options()){ s.push_back(c); backtrack(s); s.pop_back(); }
}
```

### 17.4 Coding (10)

1. Reverse a string using recursion (no loops).
2. Compute the sum of digits of an integer recursively.
3. Generate all combinations `C(n, k)` via backtracking.
4. Solve the "generate all valid parentheses" problem for `n` pairs.
5. Implement recursive binary search returning the index (or -1).
6. Count paths from top-left to bottom-right of an `m×n` grid moving only right/down (recursion, then memoized).
7. Implement Tower of Hanoi printing every move for `n` disks.
8. Word search in a 2D board: does a given word exist along 4-directional paths? (backtracking with `visited`).
9. Palindrome partitioning: return all ways to split a string into palindromic substrings.
10. Implement quickselect (k-th smallest) using recursion.

### 17.5 Advanced Coding (5)

1. Solve a full 9×9 Sudoku with backtracking + most-constrained-cell ordering; explain the pruning.
2. Implement the closest-pair-of-points algorithm in `O(n log n)` via divide and conquer.
3. Karatsuba multiplication of two big integers represented as digit strings; verify against naive `O(n²)`.
4. Combination sum: given candidates (with unlimited reuse) find all subsets summing to a target; then the variant with each element used at most once and duplicate candidates (dedupe branches).
5. Convert a deeply recursive tree traversal into an iterative one using an explicit `std::stack`, and show both produce identical output for a 10^6-node degenerate tree without overflow.

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Given a phone keypad, return all letter combinations of a digit string." *Expected: backtracking over digit→letters, `O(4^n)`.*
2. **(Amazon)** "Restore all valid IP addresses from a digit string." *Expected: backtracking with 4 segments + validity pruning.*
3. **(Meta)** "Your recursive JSON/tree parser stack-overflows on deeply nested input. Fix it." *Expected: iterative parse with explicit stack, or depth limit.*
4. **(Microsoft)** "Explain and derive the complexity of merge sort using a recursion tree." *Expected: log n levels × O(n) = O(n log n).*
5. **(Bloomberg)** "Implement `pow(x, n)` handling negative n in O(log n)." *Expected: fast exponentiation + reciprocal for negatives + overflow care.*
6. **(Apple)** "Generate the Gray code sequence for n bits recursively." *Expected: reflect-and-prefix recursion, 2^n codes.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑C, 9‑C, 10‑B, 11‑C, 12‑B, 13‑B, 14‑C, 15‑B, 16‑A, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `15` (5+4+3+2+1).
2. `5` (16→8→4→2→1, +1 each: g(16)=g(8)+1=...=5). Trace: g(1)=1,g(2)=2,g(4)=3,g(8)=4,g(16)=5.
3. `4321`.
4. `1234`.
5. `12` (gcd(48,36)=12).
6. `15` (number of calls to compute fib(5): 2*fib(5+1)-1 = 15; count = 15).
7. `32` (2^5).
8. `12` (6+4+2+0 then h(-... ) ; 6+4+2+0=12; h(0)=0+h(-2)=0).
9. `1 2 3` (stops when n>3).
10. `14` (1+4+9 = f(3)=f(2)+9=f(1)+4+9=f(0)+1+4+9=14).

**Debugging:**
1. No base case → infinite recursion. Add `if(n<=1) return 1;`.
2. Missing `n==0` base → `fib(0)` recurses to negative infinity. Use `if(n<=1) return n;`.
3. Two bugs: (a) `subsets(i+1,...)` should be `subsets(j+1,...)`; (b) missing `path.pop_back()` after the recursive call. Fix both.
4. `used[]` never set/checked → elements repeat. Add `if(used[i])continue; used[i]=true; ... used[i]=false;`.
5. `pow2` recurses **before** checking the base case → infinite recursion (and n/2 for n=0 loops). Put the base case first: `if(n==0)return 1; int h=pow2(x,n/2); return n%2? h*h*x : h*h;`.
6. Never reads/writes `memo` → still `O(2^n)`. Add `if(memo[n]!=-1)return memo[n]; return memo[n]=...;`.
7. No base case (`if(n==0) return;`) → infinite recursion.
8. Depth = 1,000,000 stack frames → **stack overflow**. Convert to an iterative loop.
9. `solve(a,i+1)` is called twice and recomputed → exponential. Memoize on `i`, or note both branches share `solve(i+1)` (compute once).
10. Missing `return` after `record(s)` → continues extending a complete solution. Add `return;`.

**Coding (reference sketches):**
1. `void rev(string&s,int i,int j){ if(i>=j)return; swap(s[i],s[j]); rev(s,i+1,j-1);}`
2. `int ds(int n){ return n==0?0:n%10+ds(n/10);}` (use `abs` for negatives).
3. Backtrack with `start`, stop when `path.size()==k`, `for(i=start..n) choose i, recurse(i+1), undo`.
4. Track `open`/`close` counts; add `'('` if `open<n`, `')'` if `close<open`; record when length `2n`.
5. `int bs(a,lo,hi,x){ if(lo>hi)return -1; int m=lo+(hi-lo)/2; if(a[m]==x)return m; return a[m]<x? bs(a,m+1,hi,x):bs(a,lo,m-1,x);}`
6. `paths(i,j)= (i==0||j==0)?1: paths(i-1,j)+paths(i,j-1)`; memoize on `(i,j)` → `O(mn)`.
7. `void hanoi(int n,char f,char t,char a){ if(n==0)return; hanoi(n-1,f,a,t); cout<<f<<"->"<<t<<"\n"; hanoi(n-1,a,t,f);}`
8. DFS from each cell matching `word[k]`, mark visited, explore 4 dirs for `word[k+1]`, unmark on return.
9. For each prefix that is a palindrome, recurse on the suffix; collect partitions; base case: empty string → record current partition.
10. Partition (Ch 54); if pivot index `== k` return; else recurse into the side containing `k`.

**Advanced (sketches):**
1. Represent board as `9×9`; find the empty cell with the fewest candidates (MRV heuristic); try each candidate, recurse, undo; prune via row/col/box sets. MRV drastically reduces branching.
2. Sort by x; recursively solve left/right halves for min distance `d`; build a "strip" of points within `d` of the split line, sort by y, check each against the next ≤7 points → `O(n log n)`.
3. Split each number into high/low halves; `z0=lo·lo`, `z2=hi·hi`, `z1=(hi+lo)(hi+lo)-z2-z0`; result `= z2·B² + z1·B + z0`. Three half-size multiplications → `Θ(n^1.585)`.
4. Backtrack with `start` to allow reuse (don't advance) or `i+1` (no reuse); for the dedupe variant, sort and `if(i>start && a[i]==a[i-1]) continue;` to skip duplicate siblings.
5. Replace recursion with a `std::stack<Node*>`; push root; pop, process, push children; identical visitation order (adjust push order for pre/post). No frames → no overflow.

---

## 18. Memory Tricks

- **"BRC" = Base case, Recursive case, Closer-to-base** — the three things every recursion needs.
- **Backtracking = "Choose, Explore, Un-choose."** The un-choose is the *back*.
- **D&C = "DCC" = Divide, Conquer, Combine.**
- **Master Theorem: "compare f(n) to n^(log_b a)"** — leaves win (case 1), tie with log (case 2), root wins (case 3).
- **"Overlap → memo; independent → plain D&C."**
- **Stack overflow mnemonic: "deep + heavy frames = crash"** — reduce depth or frame size.
- **Tail recursion = "nothing after the call"** (compiler *may* loop-ify it, never guaranteed).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Recursion expresses self-similar problems as a base case plus a recursive case that shrinks toward the base; each call uses a stack frame, so depth = simultaneous memory. Read complexity from the recursion tree, or solve the recurrence with the Master Theorem. Tail recursion *may* be optimized to a loop but never guaranteed in C++, so convert deep recursion to iteration to avoid stack overflow. Backtracking is DFS over partial solutions with a choose/explore/undo pattern and aggressive pruning; it powers permutations, subsets, N-Queens, Sudoku, and constraint search. Divide and conquer splits into independent subproblems and combines them (merge sort, quickselect, binary search, fast power, Karatsuba, closest pair). When a recursion's subproblems overlap, memoization collapses exponential time to polynomial — the bridge to dynamic programming.

**Pointer-based recap:**
- → **Recursion = base case + recursive case**, each call strictly closer to base.
- → **Each call = one stack frame**; depth `d` uses `d` frames → deep recursion overflows.
- → **Recursion tree** gives complexity; **Master Theorem** solves `T(n)=aT(n/b)+f(n)`.
- → **Tail recursion** *may* be loop-ified (not guaranteed in C++).
- → **Backtracking = choose → explore → un-choose**, with pruning; sizes `2^n`, `n!`, `C(n,k)`.
- → **Pass state by reference + undo**, don't copy per branch.
- → **Divide & conquer = divide, conquer, combine**; subproblems independent.
- → **Overlapping subproblems ⇒ memoize** (top-down DP) → often then tabulate (Ch 56).
- → **Prevent overflow:** iterate, explicit stack, recurse smaller-side first.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────── RECURSION / BACKTRACKING / D&C CHEAT SHEET ────────────────────┐
│ RECURSION = base case (stop) + recursive case (shrink toward base)                  │
│   every call = 1 stack frame ; depth d -> d frames -> risk of stack overflow        │
│                                                                                     │
│ MASTER THEOREM  T(n)=a·T(n/b)+f(n) , w = n^(log_b a)                                 │
│   f << w (case1) -> Θ(w) | f ≍ w·log^k (case2) -> Θ(w·log^{k+1}) | f >> w -> Θ(f)   │
│   merge sort a=2,b=2,f=n -> Θ(n log n) ; binary search a=1,b=2,f=1 -> Θ(log n)       │
│                                                                                     │
│ BACKTRACKING TEMPLATE                                                                │
│   solve(state): if complete -> record;return                                        │
│                 for choice in options: if valid: apply; solve(next); undo           │
│   subsets 2^n | permutations n! | combos C(n,k) | prune early = huge speedup        │
│                                                                                     │
│ DIVIDE & CONQUER = Divide -> Conquer(recurse) -> Combine                             │
│   merge sort, quicksort/select, binary search, fast pow O(log n), Karatsuba n^1.585  │
│                                                                                     │
│ OPTIMIZE: overlapping subproblems -> MEMOIZE (top-down DP) -> O(states·transitions)  │
│ DEEP RECURSION: convert to iteration / explicit stack / recurse smaller side first   │
│ C++ does NOT guarantee tail-call optimization.                                       │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Backtracking* = DFS over partial solutions with choose/explore/**undo** + pruning.
- *Divide & conquer* = split into independent subproblems, recurse, combine.
- *Master Theorem* solves `T(n)=aT(n/b)+f(n)` by comparing `f(n)` to `n^(log_b a)`.
- *Naive fib* = `O(2^n)`; *memoized* = `O(n)` (overlapping subproblems).
- *C++ TCO* is **not guaranteed** — convert deep recursion to iteration.

---

*End of Chapter 55. Next: [Chapter 56 — Greedy & Dynamic Programming](ch56-greedy-dp.md).*
