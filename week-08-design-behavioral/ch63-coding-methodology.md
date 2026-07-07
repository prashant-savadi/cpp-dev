# Chapter 63 — Coding Interview Methodology

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 35–45 min (per problem) | **Importance:** 10/10
>
> **Section:** S16 Coding Interview Preparation | **Week:** 8 | **Prerequisites:** Week 7 DSA (Ch 45–59), Ch 29 (complexity)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference (Methodology Templates)](#6-syntax-reference-methodology-templates)
7. [Worked Examples (Copyable, Compilable)](#7-worked-examples-copyable-compilable)
8. [Step-by-Step Walkthroughs](#8-step-by-step-walkthroughs)
9. [Legacy Approach vs Modern Approach](#9-legacy-approach-vs-modern-approach)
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

- Run a repeatable **7-phase methodology** for any coding interview: **Understand → Examples → Brute force → Optimize → Plan → Code → Test**.
- **Clarify** a problem with the right questions and restate it to confirm understanding.
- Derive a **brute-force** solution first, state its complexity, then **optimize** it using pattern recognition (hashing, two pointers, sliding window, sorting, binary search, DP, greedy, graph).
- Analyze **time and space complexity** precisely (Big-O) and justify it out loud.
- Enumerate **edge cases** systematically and write tests before/while coding.
- **Communicate** continuously: think aloud, narrate trade-offs, take hints gracefully.
- Recover from being **stuck** with concrete unsticking techniques.
- Write clean, compilable C++ under time pressure and dry-run it.

---

## 2. Prerequisites

- **Data structures & algorithms** (Week 7, Ch 45–59): arrays, hash maps, trees, graphs, heaps, DP, two pointers, sliding window, binary search.
- **Complexity analysis** (Ch 29): Big-O for time and space.
- Comfort writing C++ with STL containers/algorithms (Week 4).

This chapter is about **process**, not new algorithms — it's the meta-skill that turns algorithm knowledge into interview passes.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Most candidates fail coding interviews not from lack of knowledge but from **poor process**: they jump straight to code, misread the problem, freeze when stuck, produce buggy solutions, and stay silent. Interviewers are evaluating **how you think and collaborate**, not just whether you reach the optimal answer. A disciplined methodology makes you look senior, buys you partial credit even if you don't finish, and dramatically reduces bugs.

### Analogy: a doctor diagnosing a patient

A good doctor doesn't prescribe surgery the moment you walk in. They:
1. **Ask questions** (symptoms, history) — *clarify the problem*.
2. **Examine / run tests** — *work through examples*.
3. **Form a hypothesis** — *brute-force idea*.
4. **Refine the diagnosis** — *optimize*.
5. **Explain the plan** before acting — *communicate approach*.
6. **Treat** — *code*.
7. **Follow up** — *test and verify*.

A doctor who cuts first and asks later is dangerous. So is a candidate who codes first and reads the problem later.

### Why methodology exists

Under stress, structure is a lifeline. Following the same 7 phases every time means you never blank on "what do I do now?" — you always know the next step. It also externalizes your reasoning so the interviewer can help you and score your thinking.

---

## 4. Complete Explanation (Theory)

### 4.1 The 7-phase methodology (memorize it)

```text
1. UNDERSTAND   Restate the problem. Clarify inputs, outputs, constraints, assumptions.
2. EXAMPLES     Walk a concrete example. Add edge cases (empty, one, dup, negative, overflow).
3. BRUTE FORCE  State the naive solution + its time/space complexity. Get SOMETHING correct.
4. OPTIMIZE     Find the bottleneck; apply a pattern to beat it. State the new complexity.
5. PLAN         Outline the algorithm in words/pseudocode; agree with interviewer before coding.
6. CODE         Write clean, compilable code, narrating as you go.
7. TEST         Dry-run on your examples + edge cases; fix bugs; state final complexity.
```

Mnemonic: **"U-E-B-O-P-C-T"** → *"Understand Examples Before Optimizing, Plan, Code, Test."*

### 4.2 Phase 1 — Understand & clarify

Never assume. Ask about:
- **Input domain:** sizes (n up to 10^3? 10^9?), value ranges, negatives, duplicates, sorted?
- **Output:** exact format, ties, multiple answers, in-place vs new.
- **Constraints:** memory limit, time limit — these hint the target complexity (n=10^5 ⇒ O(n log n); n=20 ⇒ maybe exponential/bitmask DP).
- **Edge behavior:** empty input, one element, all equal, invalid input.
- **Restate:** "So I'm given ... and I need to return ... — is that right?"

The constraint size is a **complexity oracle**:

| n up to | Likely target complexity |
|---|---|
| ≤ 20 | O(2^n), O(n!) (brute/backtracking/bitmask) |
| ≤ 500 | O(n^3) |
| ≤ 5,000 | O(n^2) |
| ≤ 10^6 | O(n log n) or O(n) |
| ≤ 10^9 | O(log n) or O(1) (binary search / math) |

### 4.3 Phase 2 — Examples & edge cases

Write 1–2 concrete examples and trace the expected output by hand. Then list edge cases up front:
- Empty / null input, single element.
- Duplicates, all-equal, already sorted / reverse sorted.
- Negatives, zero, overflow (large sums), extremes of the range.
- Cycles (for graphs/lists), disconnected components.

### 4.4 Phase 3 — Brute force first

Always get **a** correct solution, even if slow. It (1) proves you understand the problem, (2) gives a baseline to optimize, (3) yields partial credit. State its complexity explicitly: "This is O(n²) time, O(1) space — let's improve it."

### 4.5 Phase 4 — Optimize via pattern recognition

Find the **bottleneck** (the dominating term) and attack it with a known pattern:

| Symptom / clue | Try this pattern |
|---|---|
| "find pair / seen before / count" | **Hash map / set** (trade space for O(1) lookup) |
| sorted array / pair-sum / partition | **Two pointers** |
| contiguous subarray/substring with a constraint | **Sliding window** |
| "kth largest/smallest", streaming top-k | **Heap** (priority_queue) |
| search in sorted / "min max" / monotonic predicate | **Binary search** (even on the answer) |
| overlapping subproblems / optimal substructure | **Dynamic programming** |
| local optimal ⇒ global optimal | **Greedy** |
| shortest path / connectivity / levels | **BFS/DFS/Dijkstra/Union-Find** |
| ranges / prefix queries | **Prefix sums / segment tree / BIT** |
| next greater / matching / undo | **Stack** |
| permutations / combinations / subsets | **Backtracking** |

Common **time-space trade-off**: precompute or memoize (use memory) to cut repeated work (save time).

### 4.6 Phase 5 — Plan (pseudocode, get buy-in)

Before typing real C++, outline the steps in plain words or pseudocode and confirm with the interviewer. This catches design flaws before you sink 15 minutes into code, and shows collaboration.

### 4.7 Phase 6 — Code cleanly

- Use meaningful names; small helper functions.
- Prefer STL (`unordered_map`, `sort`, `priority_queue`) over reinventing.
- Handle edge cases you listed.
- Narrate: "I'll use a hash map from value to index..."
- Write compilable, warning-clean code.

### 4.8 Phase 7 — Test & verify

- **Dry-run** your main example line by line, tracking variable state.
- Run the **edge cases** you enumerated.
- Check off-by-one, integer overflow, empty containers, iterator invalidation.
- State final **time and space complexity** and any further improvements.

### 4.9 Communication throughout

- **Think aloud**: silence is the enemy; the interviewer scores your reasoning.
- **Signpost**: "First I'll clarify... now the brute force... now optimizing the lookup..."
- **Take hints gracefully**: a hint is not a failure; acknowledge and integrate it.
- **State assumptions** explicitly when you make them.
- **Manage time**: don't spend 20 min on the perfect solution; get brute force coded if optimization stalls.

### 4.10 Getting unstuck (recovery toolkit)

When you freeze:
1. **Re-read** the problem and your examples.
2. **Simplify**: solve a smaller/easier version first.
3. **Brute force** it and look for repeated work to cut.
4. **Try patterns** from the table (§4.5) one by one.
5. **Change the data structure** ("what if this were sorted / in a hash set / a heap?").
6. **Work backwards** from the output.
7. **Say what you're thinking** — interviewers often nudge you when you externalize.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 The methodology funnel

```text
  PROBLEM (vague)
      │  Phase 1: Understand & clarify
      ▼
  PRECISE SPEC
      │  Phase 2: Examples + edge cases
      ▼
  TEST CASES
      │  Phase 3: Brute force (correct, slow)  ── baseline complexity
      ▼
  WORKING SOLUTION
      │  Phase 4: Optimize (find bottleneck, apply pattern)
      ▼
  EFFICIENT ALGORITHM
      │  Phase 5: Plan (pseudocode, get buy-in)
      ▼
  Phase 6: Code  ─────▶  Phase 7: Test/verify  ─────▶  DONE
        ▲                        │
        └──── fix bugs ◀─────────┘
```

### 5.2 Time budget for a 45-minute round

```text
| 0────5 | 5──────────15 | 15────────30 | 30──────40 | 40───45 |
  clarify   brute+optimize    code           test        wrap/
  +examples  (talk it out)    cleanly        + edge       Q&A
```

### 5.3 Two Sum optimization: brute vs hash

```text
BRUTE  O(n^2):  for i: for j>i: if a[i]+a[j]==target -> pair
                (check every pair — n(n-1)/2 comparisons)

HASH   O(n):    seen = {}
                for i, x in a:
                    need = target - x
                    if need in seen -> answer (seen[need], i)
                    seen[x] = i
                (one pass, O(1) lookups; trade space for time)
```

---

## 6. Syntax Reference (Methodology Templates)

```cpp
// Clarify checklist (say out loud): size? range? negatives? dups? sorted?
//                                   empty/one? output format? in-place?

// Hash-map lookup template
std::unordered_map<int,int> seen;
for (int i = 0; i < (int)a.size(); ++i) {
    if (auto it = seen.find(target - a[i]); it != seen.end()) { /* found */ }
    seen[a[i]] = i;
}

// Two-pointer template (sorted)
int lo = 0, hi = (int)a.size() - 1;
while (lo < hi) { int s = a[lo] + a[hi]; if (s == t) {/*..*/} else if (s < t) ++lo; else --hi; }

// Sliding window template
int l = 0; long sum = 0;
for (int r = 0; r < n; ++r) { sum += a[r]; while (/*invalid*/) { sum -= a[l++]; } /* update answer */ }

// Binary search template
int lo = 0, hi = n - 1;
while (lo <= hi) { int mid = lo + (hi - lo) / 2; if (ok(mid)) hi = mid - 1; else lo = mid + 1; }

// Quick assert-based testing
#include <cassert>
assert(func(input) == expected);
```

---

## 7. Worked Examples (Copyable, Compilable)

### 7.1 Full methodology on Two Sum (brute → optimized, both implemented)

```cpp
// file: two_sum.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic two_sum.cpp -o two_sum && ./two_sum
#include <cassert>
#include <iostream>
#include <unordered_map>
#include <utility>
#include <vector>

// Brute force: O(n^2) time, O(1) space. Correct baseline.
std::pair<int,int> twoSumBrute(const std::vector<int>& a, int target) {
    for (int i = 0; i < (int)a.size(); ++i)
        for (int j = i + 1; j < (int)a.size(); ++j)
            if (a[i] + a[j] == target) return {i, j};
    return {-1, -1};
}

// Optimized: O(n) time, O(n) space. One pass + hash map.
std::pair<int,int> twoSumHash(const std::vector<int>& a, int target) {
    std::unordered_map<int,int> seen;                 // value -> index
    for (int i = 0; i < (int)a.size(); ++i) {
        int need = target - a[i];
        if (auto it = seen.find(need); it != seen.end())
            return {it->second, i};
        seen[a[i]] = i;
    }
    return {-1, -1};
}

int main() {
    std::vector<int> a = {2, 7, 11, 15};
    auto [i, j] = twoSumHash(a, 9);
    std::cout << "hash:  indices " << i << "," << j << " -> " << a[i] << "+" << a[j] << '\n';
    auto [bi, bj] = twoSumBrute(a, 26);
    std::cout << "brute: indices " << bi << "," << bj << " -> " << a[bi] << "+" << a[bj] << '\n';

    // Phase 7: tests, including edge cases
    assert((twoSumHash({3,3}, 6) == std::pair<int,int>(0,1)));   // duplicates
    assert((twoSumHash({1,2,3}, 100) == std::pair<int,int>(-1,-1))); // no answer
    assert(twoSumHash({}, 5).first == -1);                       // empty
    std::cout << "all tests passed\n";
    return 0;
}
```

Expected output:

```text
hash:  indices 0,1 -> 2+7
brute: indices 2,3 -> 11+15
all tests passed
```

### 7.2 Optimize a subarray-sum problem (brute O(n²) → sliding window O(n))

```cpp
// file: min_subarray.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic min_subarray.cpp -o msa && ./msa
#include <cassert>
#include <climits>
#include <iostream>
#include <vector>

// Smallest length of a contiguous subarray with sum >= target (positive ints).
// Brute: O(n^2). Try every start, extend until >= target.
int minLenBrute(const std::vector<int>& a, int target) {
    int n = (int)a.size(), best = INT_MAX;
    for (int i = 0; i < n; ++i) {
        int sum = 0;
        for (int j = i; j < n; ++j) {
            sum += a[j];
            if (sum >= target) { best = std::min(best, j - i + 1); break; }
        }
    }
    return best == INT_MAX ? 0 : best;
}

// Optimized sliding window: O(n). Grow right, shrink left while window still valid.
int minLenWindow(const std::vector<int>& a, int target) {
    int n = (int)a.size(), best = INT_MAX, l = 0, sum = 0;
    for (int r = 0; r < n; ++r) {
        sum += a[r];
        while (sum >= target) {                     // shrink from left
            best = std::min(best, r - l + 1);
            sum -= a[l++];
        }
    }
    return best == INT_MAX ? 0 : best;
}

int main() {
    std::vector<int> a = {2, 3, 1, 2, 4, 3};
    std::cout << "brute:  " << minLenBrute(a, 7)  << '\n';   // subarray [4,3] len 2
    std::cout << "window: " << minLenWindow(a, 7) << '\n';
    assert(minLenWindow({1,1,1}, 10) == 0);                 // impossible
    assert(minLenWindow({5}, 5) == 1);                      // single element
    std::cout << "all tests passed\n";
    return 0;
}
```

Expected output:

```text
brute:  2
window: 2
all tests passed
```

### 7.3 Edge-case driven testing harness

```cpp
// file: test_harness.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic test_harness.cpp -o th && ./th
#include <iostream>
#include <string>
#include <vector>

// Reverse words in a sentence, collapsing extra spaces. We design tests FIRST.
std::string reverseWords(const std::string& s) {
    std::vector<std::string> words;
    std::string cur;
    for (char c : s) {
        if (c == ' ') { if (!cur.empty()) { words.push_back(cur); cur.clear(); } }
        else cur += c;
    }
    if (!cur.empty()) words.push_back(cur);
    std::string out;
    for (int i = (int)words.size() - 1; i >= 0; --i) {
        out += words[i];
        if (i) out += ' ';
    }
    return out;
}

int main() {
    struct Case { std::string in, out; };
    std::vector<Case> cases = {
        {"the sky is blue", "blue is sky the"},
        {"  hello world  ", "world hello"},   // leading/trailing spaces
        {"single", "single"},                 // one word
        {"", ""},                             // empty
        {"a  b   c", "c b a"},                // multiple spaces
    };
    int passed = 0;
    for (const auto& c : cases) {
        std::string got = reverseWords(c.in);
        bool ok = (got == c.out);
        std::cout << (ok ? "PASS" : "FAIL") << " \"" << c.in << "\" -> \"" << got << "\"\n";
        passed += ok;
    }
    std::cout << passed << "/" << cases.size() << " passed\n";
    return 0;
}
```

Expected output:

```text
PASS "the sky is blue" -> "blue is sky the"
PASS "  hello world  " -> "world hello"
PASS "single" -> "single"
PASS "" -> ""
PASS "a  b   c" -> "c b a"
5/5 passed
```

---

## 8. Step-by-Step Walkthroughs

### 8.1 Full transcript: solving "Two Sum" the right way

This is what strong candidates literally say out loud.

1. **Understand:** "Given an array and a target, return indices of two numbers that sum to target. Can values be negative? Are there duplicates? Is exactly one solution guaranteed? Can I use the same element twice?" → *(Interviewer: negatives allowed, one solution, no reuse.)* "So I return the two distinct indices."
2. **Examples:** `a=[2,7,11,15], target=9 → [0,1]` because 2+7=9. Edge: `[3,3], target=6 → [0,1]` (duplicates). Empty → no answer.
3. **Brute force:** "Check every pair — O(n²) time, O(1) space. Correct but slow." (Write `twoSumBrute`.)
4. **Optimize:** "The bottleneck is the inner search for `target - a[i]`. If I remember values I've seen in a hash map, that lookup becomes O(1). One pass → O(n) time, O(n) space." (Pattern: *hash map for 'seen before'*.)
5. **Plan:** "Iterate; for each `x`, compute `need = target - x`; if `need` is in the map, return its index and `i`; else store `x → i`."
6. **Code:** write `twoSumHash` cleanly, narrating.
7. **Test:** dry-run `[2,7,11,15]`: i=0 store 2; i=1 need=2 found at 0 → return (0,1). Run edge cases: `[3,3]` → i=0 store 3; i=1 need=3 found → (0,1). Empty → returns (-1,-1). "Final: O(n)/O(n)."

### 8.2 Dry-running the sliding window (§7.2) on `[2,3,1,2,4,3], target=7`

```text
r=0 sum=2                      (<7)
r=1 sum=5                      (<7)
r=2 sum=6                      (<7)
r=3 sum=8 >=7 -> best=4(len [0..3]); sum-=2 ->6, l=1  (<7)
r=4 sum=10>=7 -> best=min(4,4)=4; sum-=3 ->7, l=2
        still >=7 -> best=min(4,3)=3; sum-=1 ->6, l=3 (<7)
r=5 sum=9 >=7 -> best=min(3,3)=3; sum-=2 ->7, l=4
        still >=7 -> best=min(3,2)=2 (window [4,5]=4+3); sum-=4 ->3,l=5 (<7)
answer = 2
```

Each element enters the window once (r++) and leaves once (l++) → total work O(n), not O(n²).

### 8.3 Recovering when stuck (worked)

Problem: "Longest substring without repeating characters." You blank.
1. **Simplify:** brute force — for each start, extend while chars unique using a set → O(n²).
2. **Find repeated work:** when a duplicate appears, we restart from start+1 and recheck — wasteful.
3. **Change structure:** keep a **sliding window** with a set/last-index map; when a duplicate enters, move `l` past its previous occurrence → each char processed O(1) amortized → O(n).
4. **Verbalize** each step so the interviewer sees the reasoning and can nudge.

---

## 9. Legacy Approach vs Modern Approach

| Aspect | Weak/legacy interview approach | Strong/modern approach |
|---|---|---|
| Start | jump straight to code | clarify + examples first |
| First solution | try to nail optimal immediately | brute force, then optimize |
| Communication | silent coding | continuous think-aloud |
| Complexity | mentioned vaguely at end | stated at each stage |
| Testing | "looks right" | dry-run + explicit edge cases |
| Stuck behavior | freeze silently | use unsticking toolkit, verbalize |
| C++ style | raw loops, C-isms | STL algorithms, `auto`, structured bindings |
| Hints | defensive/ignore | integrate gracefully |

---

## 10. Cross-Language Comparison

| Aspect | C++ | Java | Python | Go |
|---|---|---|---|---|
| Hash map | `unordered_map` | `HashMap` | `dict` | `map` |
| Sort | `std::sort` | `Arrays.sort` | `sorted()`/`.sort()` | `sort.Slice` |
| Heap | `priority_queue` | `PriorityQueue` | `heapq` | `container/heap` |
| Big-int / overflow | watch `int` overflow, use `long long`/`__int128` | `long`/`BigInteger` | arbitrary precision (safe) | `int64`/`math/big` |
| Speed for tight loops | fastest, but verbose | fast | slower (fine for logic) | fast |
| Interview verbosity | medium (STL helps) | high | lowest | medium |

**Note:** In C++ interviews, watch **integer overflow** (sums exceeding `int`), use `long long` when in doubt, and lean on STL to stay concise. Python is terser but C++ signals systems depth for C++ roles.

---

## 11. Compiler Behavior & Memory Implications

- **`unordered_map` lookups** are average O(1) but hash + node indirection has constant overhead; for tiny n, a sorted `vector` + binary search or even linear scan can be faster (cache-friendly).
- **`int` overflow is UB** in C++; a sum of large ints silently wraps. Use `long long` for sums/products in interviews and mention it.
- **`reserve()`** on vectors/maps you'll fill avoids reallocation churn — a good detail to mention for performance.
- **Structured bindings** (`auto [i, j] = ...`) and `if`-with-initializer (`if (auto it = m.find(k); it != m.end())`) make interview code concise and warning-clean.
- **Recursion depth**: deep recursion (e.g., DFS on 10^6 nodes) can overflow the stack; mention converting to iterative + explicit stack.

---

## 12. Performance Considerations

- **Match complexity to constraints** (the size oracle in §4.2). Don't over-optimize below the required bound, and don't ship an O(n²) when n=10^6.
- **Space matters too**: a hash-map solution trades O(n) space for O(1) lookups — say so; sometimes an O(1)-space two-pointer is preferred.
- **Constant factors**: `unordered_map` vs sorted array; recursion vs iteration; `std::endl` (flushes!) vs `'\n'`.
- **Early exit / pruning** in backtracking dramatically cuts real runtime even when worst-case is exponential.
- **Amortized analysis**: sliding window / two pointers are O(n) because each element is touched a constant number of times — articulate this.

---

## 13. Common Mistakes

- **Coding before understanding** → solving the wrong problem. Restate first.
- **Not clarifying constraints** → wrong target complexity or missed overflow.
- **Skipping brute force** → freezing when the clever idea doesn't come; no partial credit.
- **Silent coding** → interviewer can't help or score your reasoning.
- **No edge cases** → failing on empty/one/duplicate/overflow.
- **Off-by-one and integer overflow** → the two most common bug classes; dry-run to catch them.
- **`std::endl` in loops** → needless flushes (minor, but shows awareness to use `'\n'`).
- **Ignoring hints** or getting defensive.
- **Poor time management** → 25 minutes on optimization with no code written.
- **Not testing** → "it compiles" ≠ "it's correct." Always dry-run.

---

## 14. Best Practices & Coding Standards

- **Always** follow the 7 phases; make them visible to the interviewer.
- **State complexity** (time and space) at every stage.
- **Get a correct brute force** on the board before optimizing.
- **Narrate**: signpost each phase; state assumptions.
- **Write clean code**: meaningful names, STL, small functions, handle edge cases.
- **Use `long long`** for sums/products where overflow is possible; mention it.
- **Test explicitly**: dry-run the main example + enumerated edge cases.
- **Manage the clock**: brute force coded by mid-point if optimization stalls.
- **Take hints gracefully**: "Good point — that suggests a heap here."

---

## 15. Interview Expectations & Real Industry Usage

**Interviewers evaluate (rubric):**
- **Problem-solving:** did you reach a correct, efficient solution methodically?
- **Communication:** did you think aloud, clarify, and collaborate?
- **Coding:** clean, correct, idiomatic C++; handled edge cases.
- **Testing:** did you verify with examples and edge cases?
- **Complexity:** can you analyze and justify time/space?
- **Coachability:** did you use hints well?

Even without the optimal solution, a clear brute force + strong communication + good tests often **passes**. The optimal-but-silent-and-buggy candidate frequently **fails**.

**Real usage:** the same discipline applies daily — clarify a ticket, reproduce with examples, get a working fix, optimize if needed, add tests, review-ready clean code, and communicate in the PR. Interviews are a compressed proxy for how you work.

---

## 16. FAQs

- **Q:** Should I really write brute force if I already see the optimal?
  **A:** Briefly *mention* it and its complexity ("naive is O(n²)"), then go straight to the optimal — but always state the baseline. If you *don't* see the optimal, code the brute force; it's your safety net.

- **Q:** How much should I talk?
  **A:** Continuously, but purposefully — narrate decisions and trade-offs, not every keystroke. Pause to think, but say "let me think about the data structure here" rather than going silent.

- **Q:** What if I'm completely stuck?
  **A:** Use the unsticking toolkit (§4.10): simplify, brute force, try patterns, change data structure, work backwards — out loud. Ask a clarifying question. Interviewers reward structured struggle.

- **Q:** Should I ask for hints?
  **A:** Don't beg, but it's fine to say "I'm considering X and Y; do you have a preference?" Take offered hints gracefully.

- **Q:** How do I handle multiple follow-ups?
  **A:** Expect them ("now handle streaming input," "now make it thread-safe"). Keep your solution modular so extensions are easy; that's why clean structure matters.

- **Q:** Whiteboard vs editor?
  **A:** Same methodology. On a whiteboard, leave space and write legibly; in an editor, compile/run mentally (or actually) and use tests.

- **Q:** How do I manage 45 minutes?
  **A:** ~5 clarify, ~10 brute+optimize discussion, ~15 code, ~10 test/edge, ~5 wrap. Adjust, but never leave without tested code.

- **Q:** Is the optimal solution required to pass?
  **A:** Often not. A correct, well-tested, clearly-communicated solution with reasonable complexity frequently passes; signal and collaboration matter enormously.

---

## 17. Exercises

### 17.1 Multiple Choice (20)

1. The first phase of the methodology is: A) code B) understand/clarify C) optimize D) test
2. Constraint n ≤ 20 hints at: A) O(n) B) O(n log n) C) exponential/backtracking D) O(1)
3. "Find if a pair sums to target" in unsorted array → best pattern: A) two pointers B) hash set C) heap D) DP
4. Contiguous subarray with a constraint → pattern: A) sliding window B) binary search C) DFS D) greedy
5. "kth largest" → pattern: A) sort only B) heap C) hash D) two pointers
6. Search space is monotonic on a predicate → pattern: A) DP B) binary search on answer C) BFS D) stack
7. Brute force is written primarily to: A) waste time B) get a correct baseline + partial credit C) confuse interviewer D) skip testing
8. `std::endl` in a hot loop is bad because: A) wrong output B) it flushes each time C) it's illegal D) it's slower to type
9. Which is UB in C++? A) unsigned overflow B) signed int overflow C) vector resize D) map insert
10. Best complexity to target when n ≤ 10^6: A) O(n²) B) O(n log n)/O(n) C) O(2^n) D) O(n³)
11. Sliding window / two pointers are O(n) because: A) magic B) each element touched O(1) times C) they sort D) recursion
12. When stuck you should first: A) give up B) re-read + simplify + verbalize C) ask for the answer D) code randomly
13. Structured bindings `auto [a,b]=p;` improve: A) speed B) readability/conciseness C) memory D) safety only
14. Overflow-safe sum type: A) `int` B) `short` C) `long long` D) `char`
15. Which shows seniority most? A) silent optimal buggy code B) clear brute→optimize + tests C) fastest typing D) most STL
16. Edge cases to always consider include: A) empty/one/dup/negative/overflow B) only large inputs C) none D) only sorted
17. A hint from the interviewer should be: A) ignored B) integrated gracefully C) argued against D) a source of panic
18. Two Sum optimized complexity: A) O(n²)/O(1) B) O(n)/O(n) C) O(n log n)/O(1) D) O(1)/O(1)
19. Best time split (45m) leaves testing at: A) 0 min B) ~10 min C) 30 min D) skip it
20. Precomputing/memoizing is a: A) space-for-time trade B) time-for-space trade C) no trade D) bug

### 17.2 Output Prediction (10)

1. §7.1: printed indices for `twoSumHash(a, 9)`.
2. §7.1: printed indices for `twoSumBrute(a, 26)`.
3. §7.1: does `twoSumHash({3,3},6)` assert pass?
4. §7.2: `minLenWindow({2,3,1,2,4,3}, 7)` output.
5. §7.2: `minLenWindow({1,1,1}, 10)` returns?
6. §7.3: result of `reverseWords("  hello world  ")`.
7. §7.3: result of `reverseWords("")`.
8. §7.3: total passed count printed.
9. For `[5], target=5`, `minLenWindow` returns?
10. `reverseWords("a  b   c")` output.

### 17.3 Debugging (10)

Find and fix the methodology/code bug.

1. Candidate codes immediately, then realizes indices should be 1-based. Fix: clarify output format first.
2. `int sum=0; for(...) sum+=a[i];` with large values → overflow. Fix: `long long`.
3. Two-pointer applied to an **unsorted** array. Fix: sort first or use hashing.
4. Sliding window uses `if` to shrink once instead of `while`. Fix: `while`.
5. Binary search `mid=(lo+hi)/2` overflows for large lo+hi. Fix: `lo+(hi-lo)/2`.
6. `for(int i=0;i<=n;i++) a[i]` off-by-one out of bounds. Fix: `i<n`.
7. Recursion on 10^6-deep list → stack overflow. Fix: iterative.
8. Hash solution but never handles "no answer" → returns garbage. Fix: return sentinel.
9. `std::endl` inside a 10^6 loop. Fix: `'\n'`.
10. No test run; ships code that fails on empty input. Fix: dry-run edge cases.

### 17.4 Coding (10)

For each, apply all 7 phases (write brute force + optimized where applicable, with tests):

1. **Contains Duplicate** (hash set).
2. **Valid Anagram** (count / sort).
3. **Best Time to Buy/Sell Stock** (one pass, track min).
4. **Maximum Subarray** (Kadane's DP).
5. **Move Zeroes** (two pointers, in-place).
6. **Longest Substring Without Repeating Characters** (sliding window).
7. **Merge Intervals** (sort + sweep).
8. **Product of Array Except Self** (prefix/suffix, no division).
9. **Group Anagrams** (hash map of sorted key).
10. **Binary Search** on a rotated sorted array.

### 17.5 Advanced Coding (5)

1. **Median of two sorted arrays** in O(log(min(m,n))) — explain the binary-search-on-partition idea, then code + test.
2. **LRU Cache** design+code (ties to Ch 62): O(1) get/put; narrate the methodology.
3. **Word Ladder** (BFS on implicit graph) — model states as graph nodes; code + test small case.
4. **Trapping Rain Water** — brute O(n²) → two-pointer O(n)/O(1); implement both, verify equal outputs.
5. **Course Schedule** (topological sort / cycle detection) — code + test with a cycle and a DAG.

### 17.6 Scenario-Based & Company Questions

1. **Google:** interviewer stays silent while you struggle. What do you do? (Verbalize, simplify, brute force.)
2. **Meta:** you finish early. What next? (Test more, discuss follow-ups/scale, alternative approaches.)
3. **Amazon:** you realize your approach is wrong 20 min in. How do you recover gracefully?
4. **Microsoft:** interviewer gives a hint you don't understand. How do you respond?
5. **Bloomberg/HFT:** they push on constant factors and cache behavior. How do you adapt your C++?
6. **Startup:** open-ended "build X"; how do you scope and prioritize under ambiguity?

### 17.7 Answer Key

**MCQ:** 1-B, 2-C, 3-B, 4-A, 5-B, 6-B, 7-B, 8-B, 9-B, 10-B, 11-B, 12-B, 13-B, 14-C, 15-B, 16-A, 17-B, 18-B, 19-B, 20-A.

**Output Prediction:**
1. `0,1`.
2. `2,3`.
3. Yes — returns `(0,1)`.
4. `2`.
5. `0` (impossible).
6. `world hello`.
7. `` (empty string).
8. `5`.
9. `1`.
10. `c b a`.

**Debugging:**
1. Ask output indexing (0- vs 1-based) in Phase 1.
2. Use `long long sum = 0;`.
3. Sort the array first (then two pointers) or switch to a hash set.
4. Use `while (sum >= target)` to fully shrink.
5. `int mid = lo + (hi - lo) / 2;`.
6. Loop condition `i < n`.
7. Convert DFS/recursion to an explicit iterative loop/stack.
8. `return {-1,-1};` (or `std::optional`) when not found.
9. Replace `std::endl` with `'\n'`.
10. Dry-run empty/one-element inputs before finishing.

**Coding & Advanced:** Reference solutions apply the 7 phases. Rubric: clarified assumptions, correct brute force where relevant, optimized with the right pattern and stated complexity, clean compile under `-Wall -Wextra -Wpedantic`, and tests covering enumerated edge cases. E.g., **17.4 #4 Kadane's**: O(n)/O(1), handle all-negative arrays (answer is the max element); **17.5 #4 Trapping Rain Water**: verify the O(n²) brute and O(n) two-pointer produce identical results on random inputs.

**Scenario answers (sketch):**
1. Keep narrating your thought process; simplify the problem; write brute force; the interviewer's silence is often a test of independence.
2. Add more tests, discuss follow-ups (scale, concurrency, alternative algorithms), and analyze trade-offs — don't just sit.
3. Acknowledge it calmly ("I see this breaks on case X"), state the corrected approach, and pivot; showing recovery is a positive signal.
4. Ask a clarifying question about the hint; restate it in your words to confirm understanding, then apply it.
5. Prefer contiguous structures, avoid unnecessary allocations, use `reserve`, discuss cache locality and branch prediction; mention `long long` and avoiding virtual in hot loops.
6. Clarify goals/constraints, propose an MVP scope, list assumptions, and prioritize the core path; communicate trade-offs.

---

## 18. Memory Tricks

- **"U-E-B-O-P-C-T"**: **U**nderstand, **E**xamples, **B**rute force, **O**ptimize, **P**lan, **C**ode, **T**est.
- **Constraint size = complexity oracle** (n≤20 → exp; n≤10^5 → n log n; n≤10^9 → log n).
- **Pattern triggers:** "seen before"→hash; "sorted pair"→two pointers; "contiguous"→window; "kth"→heap; "monotonic"→binary search; "overlapping subproblems"→DP.
- **"Brute first, brilliant later."** Always land a correct baseline.
- **"Talk, don't stall."** Silence loses points; narration gains them.
- **"Test like you'll be fired for the bug."** Empty, one, dup, negative, overflow.

---

## 19. Summary + Pointer-Based Recap

Coding interviews reward **process** as much as answers. Use the 7-phase methodology: understand and clarify the problem, work concrete examples and edge cases, produce a correct brute force with stated complexity, optimize by finding the bottleneck and applying a recognizable pattern, plan in pseudocode with buy-in, write clean compilable C++, and test by dry-running examples and edge cases. Communicate continuously, let the constraint sizes guide your target complexity, watch for integer overflow and off-by-one bugs, and use the unsticking toolkit when you freeze. A clear, well-tested, well-communicated solution — even if not optimal — frequently passes.

**Pointer-based recap:**
- Phases: **Understand → Examples → Brute force → Optimize → Plan → Code → Test**.
- Clarify size/range/dups/sorted/empty/output; constraint size ⇒ target complexity.
- Brute force first for correctness + partial credit; state O() at every stage.
- Optimize via patterns: hash, two pointers, sliding window, heap, binary search, DP, greedy, graph, prefix sums, stack, backtracking.
- Communicate aloud; take hints gracefully; manage the clock (test by min ~35).
- Watch overflow (`long long`), off-by-one, recursion depth, `std::endl`.
- Test empty/one/dup/negative/overflow; dry-run before declaring done.

---

## 20. Revision Notes + Cheat Sheet

```text
CODING INTERVIEW METHODOLOGY ONE-SCREEN CHEAT SHEET
──────────────────────────────────────────────────────────
7 PHASES:  Understand -> Examples -> Brute -> Optimize ->
           Plan -> Code -> Test        ("UEBOPCT")
CLARIFY:   size? range? negatives? dups? sorted? empty/one?
           output format? in-place? memory limit?
SIZE ORACLE:
   n<=20     -> 2^n / n!    n<=500 -> n^3   n<=5e3 -> n^2
   n<=1e6    -> n log n / n n<=1e9 -> log n / O(1)
PATTERN TRIGGERS:
   seen-before/count      -> hash map/set
   sorted / pair-sum      -> two pointers
   contiguous window      -> sliding window
   kth / top-k / stream   -> heap
   monotonic predicate    -> binary search (on answer)
   overlapping subproblem -> DP ; local=>global -> greedy
   shortest/levels/connect-> BFS/DFS/Dijkstra/Union-Find
   ranges/prefix          -> prefix sums / segment tree
   next-greater/undo      -> stack ; subsets/perm -> backtracking
COMMUNICATE: think aloud, signpost phases, state assumptions,
             take hints, state O(time)&O(space) each stage
TEST: empty, one, dup, negative, overflow, sorted/reverse, cycle
GOTCHAS: signed overflow=UB (use long long); off-by-one;
         mid=lo+(hi-lo)/2; '\n' not endl; recursion depth
TIME (45m): 5 clarify | 10 brute+optimize | 15 code | 10 test | 5 wrap
──────────────────────────────────────────────────────────
```
