# Chapter 28 — Ranges & Views (C++20)

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 15–20 min | **Importance:** 8/10
>
> **Section:** S6 STL | **Week:** 4 | **Prerequisites:** Ch 22 (Iterators & categories), Ch 26 (Algorithms), Ch 27 (Lambdas). Concepts get full treatment in Ch 33.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 What ranges are and why they exist
   - 4.2 A range = `begin()` + a sentinel `end()`
   - 4.3 Range algorithms (`std::ranges::`)
   - 4.4 Views: lazy, non-owning, composable
   - 4.5 The pipe operator and composition
   - 4.6 The view catalog (filter, transform, take, drop, …)
   - 4.7 Lazy evaluation & why it's efficient
   - 4.8 Range concepts (input_range, viewable_range, …)
   - 4.9 Projections
   - 4.10 Owning vs borrowing; dangling protection
   - 4.11 `std::ranges::to` and materializing (C++23)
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

- Explain what the **Ranges library (C++20)** adds over classic iterator-based algorithms and why.
- Use **range algorithms** (`std::ranges::sort(v)`, `std::ranges::find(v, x)`) that take a whole range instead of iterator pairs.
- Define a **view** as a **lazy, non-owning, composable** adaptor over a range, and contrast it with a container.
- Compose pipelines with the **pipe operator `|`** (`v | filter | transform | take`).
- Use the core views: `filter`, `transform`, `take`, `drop`, `reverse`, `iota`, `keys`/`values`, `split`, `join`, `elements`.
- Explain **lazy evaluation** — that views compute on demand and fuse into a single pass, avoiding intermediate containers.
- Explain **range concepts** and **projections**, and how sentinels generalize `end()`.
- Identify **dangling-view** hazards (a view over a temporary) and how borrowed-range rules protect you.
- Materialize a view into a container with `std::ranges::to` (C++23) or a manual copy.

---

## 2. Prerequisites

- **Ch 22 (Iterators & categories):** views are ranges producing iterators; a range now is `begin()` + a **sentinel** (which need not be the same type as the iterator).
- **Ch 26 (Algorithms):** range algorithms are the same algorithms taking whole ranges; you must know `sort`/`find`/`transform` semantics.
- **Ch 27 (Lambdas):** view adaptors take lambdas as predicates/transforms.
- **Concepts (Ch 33) — light touch:** we mention `std::ranges::input_range` etc.; you only need the intuition ("a compile-time requirement a type must satisfy") here.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Classic STL algorithms have two ergonomic pains: (1) you always pass **two iterators** (`v.begin(), v.end()`), which is verbose and lets you accidentally mix iterators from different containers; and (2) chaining operations forces **intermediate containers** — to filter-then-transform-then-take you copy into temp vectors at each step, wasting memory and passes. **Ranges** fix both: algorithms take a **whole range** (`sort(v)`), and **views** let you build **lazy pipelines** that fuse multiple operations into a single pass with **no intermediate storage**.

### Analogy: an assembly line vs stockpiling parts

Old way (eager): you filter all parts into **bin A**, then transform everything in bin A into **bin B**, then take the first 10 from bin B. Three full passes, two temporary bins.

Ranges (lazy views): you set up a **conveyor belt** — a filter station, then a transform station, then a "stop after 10" gate. A part only moves to the next station **when pulled** at the end. Nothing is stockpiled; each part flows through all stations in **one pass**, and the belt stops as soon as 10 finished parts emerge. That's **lazy evaluation with operation fusion**.

### Why `|` (the pipe)

Unix pipes (`cat file | grep foo | sort | head`) let you compose small tools left-to-right into a readable pipeline. C++20 ranges bring the **same readable left-to-right composition** to data: `data | filter(pred) | transform(f) | take(10)` reads exactly like the Unix pipeline and behaves lazily like one.

---

## 4. Complete Explanation (Theory)

### 4.1 What ranges are and why they exist

The **Ranges library** (`<ranges>`, C++20) is a modernization of the STL built on **concepts**. It provides:

1. **`std::ranges::` algorithm overloads** that accept a whole range (no more `begin()/end()` pairs) and support **projections**.
2. **Views** (`std::ranges::views::` / `std::views::`) — lazy, composable range adaptors.
3. **Range concepts** that precisely constrain what a "range" is at compile time (better errors than SFINAE).

It doesn't replace the old algorithms; it layers cleaner, safer, composable APIs on top.

### 4.2 A range = `begin()` + a sentinel `end()`

Classically, `begin()` and `end()` had the **same type** (both iterators). Ranges generalize `end()` to a **sentinel** — an object that merely answers "are we done?" via `iterator == sentinel`, and **need not be the same type** as the iterator.

Why this matters: a sentinel can encode "stop at the null terminator" or "stop after a condition" without knowing the end position in advance. This enables efficient views over C strings, infinite sequences with a stop condition, and lazy generators. Formally, a **range** is anything with `ranges::begin(r)` and `ranges::end(r)` where `end` returns a sentinel for `begin`'s iterator.

### 4.3 Range algorithms (`std::ranges::`)

For nearly every `<algorithm>` function there's a `std::ranges::` version taking a range:

```cpp
std::vector<int> v{3,1,2};
std::ranges::sort(v);                       // instead of sort(v.begin(), v.end())
auto it = std::ranges::find(v, 2);          // whole range + value
auto n  = std::ranges::count_if(v, [](int x){ return x > 1; });
```

Benefits over classic:
- **No iterator pairs** → less boilerplate, no mismatched-iterator bugs.
- **Projections** (4.9) → sort/search "by a field" without a full comparator.
- **Constrained by concepts** → clearer compile errors and safer overloads.
- Return **`borrowed_iterator`** types that protect against dangling (4.10).

### 4.4 Views: lazy, non-owning, composable

A **view** is a lightweight range that:
- **Does not own** its elements — it refers to an underlying range (like a pointer/iterator pair). Copying a view is **O(1)** (cheap), unlike copying a container.
- Is **lazy** — it computes elements **on demand** as you iterate, not up front.
- Is **composable** — you chain views to build pipelines.

Views live in `std::ranges::views` (alias `std::views`). Examples: `views::filter`, `views::transform`, `views::take`, `views::drop`, `views::reverse`, `views::iota`.

Because a view is non-owning and cheap to copy, it satisfies the `std::ranges::view` concept (O(1) move/copy/destroy). Think "a recipe for producing elements," not "a box holding elements."

### 4.5 The pipe operator and composition

View adaptors overload `operator|` so you can compose left-to-right:

```cpp
namespace rv = std::views;
auto pipeline = v | rv::filter([](int x){ return x % 2 == 0; })
                  | rv::transform([](int x){ return x * x; })
                  | rv::take(3);
```

`a | adaptor` is equivalent to `adaptor(a)`. Each stage wraps the previous view, producing a new view type. **Nothing runs yet** — `pipeline` is just a (nested) view object. Iterating it (e.g., in a range-for or passing to an algorithm) pulls elements through all stages one at a time.

### 4.6 The view catalog

Most-used views (all in `std::views`):

| View | Purpose |
|------|---------|
| `filter(pred)` | keep elements where `pred` is true |
| `transform(f)` | apply `f` to each element (map) |
| `take(n)` | first `n` elements |
| `take_while(pred)` | leading elements while `pred` holds |
| `drop(n)` | skip first `n` |
| `drop_while(pred)` | skip leading while `pred` holds |
| `reverse` | iterate backwards (needs bidirectional) |
| `iota(a[, b])` | generate `a, a+1, ...` (unbounded if no `b`) |
| `keys` / `values` | first/second of each pair (for maps) |
| `elements<N>` | the Nth element of each tuple |
| `join` | flatten a range of ranges |
| `split(delim)` | split a range into subranges |
| `common` | adapt to a common-iterator range (for legacy APIs) |
| `zip` (C++23) | pair up multiple ranges elementwise |
| `enumerate` (C++23) | pair each element with its index |
| `chunk` / `slide` (C++23) | fixed windows |

### 4.7 Lazy evaluation & why it's efficient

**Eager** (classic): each step materializes a full intermediate container. `filter` → temp vector; `transform` → another temp vector; `take(3)` → slice. Three passes, two allocations, and you compute *all* elements even though you only wanted 3.

**Lazy** (views): the pipeline computes **one element at a time, end to end**, only as many as consumed:

```text
   for (int x : v | filter(even) | transform(square) | take(3))
   → pull 1st: advance filter until an even, square it, deliver → count 1
   → ... until take has delivered 3, then STOP (remaining elements never touched)
```

Consequences:
- **No intermediate containers / allocations** — huge for large data.
- **Short-circuiting** — `take(3)` stops early; infinite views (`iota(1)`) work because only consumed elements are produced.
- **Single fused pass** — better cache behavior.

Trade-off: laziness has per-element indirection; for tiny data or when you need the result multiple times, materializing once can be better (4.11, §12).

### 4.8 Range concepts

Ranges formalize categories as **concepts** (compile-time predicates):

| Concept | Meaning |
|---------|---------|
| `std::ranges::range` | has `begin`/`end` |
| `std::ranges::input_range` … `random_access_range`, `contiguous_range` | mirror iterator categories |
| `std::ranges::sized_range` | `size()` in O(1) |
| `std::ranges::view` | O(1) copy/move/destroy (lightweight) |
| `std::ranges::viewable_range` | can be safely adapted into a view |
| `std::ranges::borrowed_range` | iterators remain valid even if the range expires |

These give **readable errors** ("constraints not satisfied: T is not an input_range") instead of pages of template noise, and let algorithms state exactly what they need.

### 4.9 Projections

Range algorithms accept an optional **projection** — a callable applied to each element **before** the comparison/predicate. This lets you sort/search "by a field" without writing a full comparator:

```cpp
struct Person { std::string name; int age; };
std::vector<Person> people = /*...*/;

// Sort by age using a projection (no comparator needed):
std::ranges::sort(people, {}, &Person::age);      // {} = default less, project age
// Find by name:
auto it = std::ranges::find(people, "Alice", &Person::name);
```

The projection (`&Person::age`, a pointer-to-member, or any callable) is applied to each element; the algorithm then compares the *projected* values. This is cleaner than `[](a,b){ return a.age < b.age; }` and composes with the default comparator `{}`.

### 4.10 Owning vs borrowing; dangling protection

A view **doesn't own** its data, so a view over a **temporary** would dangle. Ranges defend against this:

- **`borrowed_range`:** a range whose iterators stay valid independent of the range object's lifetime (e.g., `std::string_view`, `std::span`, a `ref_view` of an lvalue container). Algorithms return `borrowed_iterator_t`, which becomes `std::ranges::dangling` (a compile error if you try to use it) when you pass a **temporary** non-borrowed range:

```cpp
auto it = std::ranges::find(std::vector{1,2,3}, 2);  // temp vector!
// *it;  // COMPILE ERROR: it is std::ranges::dangling — protects you
```

- **`owning_view`** (for rvalue ranges) and **`ref_view`** (for lvalue ranges) are how `views::all` adapts a range: an lvalue container becomes a non-owning `ref_view`; an rvalue becomes an `owning_view` that *takes ownership* so it doesn't dangle.

Rule: **don't store a view over a temporary** unless it's an owning view; keep the underlying container alive as long as the view is used.

### 4.11 `std::ranges::to` and materializing (C++23)

Views are lazy; to get a concrete container, **materialize**:

```cpp
// C++23:
auto evens = v | std::views::filter(isEven) | std::ranges::to<std::vector>();

// Portable (C++20): manual copy
std::vector<int> out;
for (int x : v | std::views::filter(isEven)) out.push_back(x);
// or std::ranges::copy(view, std::back_inserter(out));
```

Materialize when you need to iterate the result **multiple times**, need **random access**, or must **store/return** a container. Otherwise, keep it lazy.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Eager (temp containers) vs lazy (fused single pass)

```text
   EAGER (classic):
     v ─filter→ [temp1] ─transform→ [temp2] ─take(3)→ [result]
        pass1        pass2              pass3
        (2 allocations, computes ALL elements)

   LAZY (views):
     v | filter | transform | take(3)
     ┌──────────── single pass, one element at a time ───────────┐
     │  pull → skip odds → square → count; stop after 3 delivered │
     └───────────────────────────────────────────────────────────┘
        (0 allocations, computes only ~needed elements)
```

### 5.2 Pipe composition = nested views

```text
   v | filter(f) | transform(g) | take(3)
   ≡ take(transform(filter(v, f), g), 3)

   type nesting:
   take_view< transform_view< filter_view< ref_view<vector> > > >
   (each stage wraps the previous; all O(1) to construct/copy)
```

### 5.3 Iterator + sentinel (end need not match begin's type)

```text
   classic:  [begin ......... end]   begin and end are the SAME iterator type
   ranges:   [begin .........> (sentinel)]   sentinel just answers it==sentinel?
   e.g. "stop at '\0'":  iterator walks chars, sentinel = null-terminator checker
   enables infinite/lazy sources with a stop condition.
```

### 5.4 Lazy pull for `iota(1) | filter(even) | take(3)`

```text
   iota(1) is INFINITE: 1,2,3,4,5,6,...
   take(3) pulls:
     want #1: filter pulls 1(odd,skip),2(even) → deliver 2
     want #2: filter pulls 3(skip),4(even)     → deliver 4
     want #3: filter pulls 5(skip),6(even)     → deliver 6
     take satisfied → STOP (7,8,... never generated)
   result: 2 4 6   (works despite infinite source, because lazy)
```

### 5.5 Dangling protection

```text
   std::ranges::find(std::vector{1,2,3}, 2)
       └─ temporary (non-borrowed) range → returns std::ranges::dangling
          → using the result is a COMPILE ERROR (safe by design)

   std::string_view is a borrowed_range → find over it returns a usable iterator
```

---

## 6. Syntax Reference

```cpp
#include <ranges>
#include <algorithm>
#include <vector>
#include <string>
#include <iostream>

namespace rng = std::ranges;
namespace rv  = std::views;   // alias for std::ranges::views

std::vector<int> v{5,3,8,1,9,2,7};

// --- range algorithms (whole range) ---
rng::sort(v);                             // ascending
rng::sort(v, std::greater<>{});          // descending
auto it = rng::find(v, 8);
auto c  = rng::count_if(v, [](int x){ return x > 4; });
bool ok = rng::all_of(v, [](int x){ return x > 0; });
auto mx = rng::max_element(v);

// --- projections ---
struct Person{ std::string name; int age; };
std::vector<Person> people{{"Bob",25},{"Al",30}};
rng::sort(people, {}, &Person::age);     // sort by age, default comparator
auto p = rng::find(people, "Al", &Person::name);

// --- views (lazy) ---
auto evens = v | rv::filter([](int x){ return x%2==0; });
auto sq    = v | rv::transform([](int x){ return x*x; });
auto first3= v | rv::take(3);
auto rest  = v | rv::drop(2);
auto rev   = v | rv::reverse;

// --- composition pipeline ---
auto pipe = v | rv::filter([](int x){ return x%2; })
              | rv::transform([](int x){ return x*10; })
              | rv::take(2);
for (int x : pipe) std::cout << x << ' ';
std::cout << '\n';

// --- generators ---
for (int i : rv::iota(1, 6)) std::cout << i;        // 12345
auto inf = rv::iota(1) | rv::take(5);               // 1..5 from infinite

// --- map keys/values ---
#include <map>
std::map<std::string,int> m{{"a",1},{"b",2}};
for (auto& k : m | rv::keys)   std::cout << k;       // ab
for (auto& val : m | rv::values) std::cout << val;   // 12

// --- string split/join ---
std::string csv = "a,b,c";
for (auto part : csv | rv::split(','))
    std::cout << std::string(part.begin(), part.end()) << ' ';

// --- materialize ---
std::vector<int> out;
rng::copy(v | rv::filter([](int x){return x>3;}), std::back_inserter(out));
// C++23: auto out = v | rv::filter(...) | rng::to<std::vector>();
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`
> (Requires GCC 10+/Clang 15+/MSVC 19.29+ for `<ranges>`.)

### Example 1 — Range algorithms replace iterator pairs

```cpp
// ex1_range_algos.cpp
#include <ranges>
#include <algorithm>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v{5, 3, 8, 1, 9, 2};

    std::ranges::sort(v);                       // no begin()/end()
    std::cout << "sorted:"; for (int x : v) std::cout << ' ' << x; std::cout << '\n';

    auto it = std::ranges::find(v, 8);
    std::cout << "index of 8: " << std::distance(v.begin(), it) << '\n';

    std::cout << "count > 4: " << std::ranges::count_if(v, [](int x){ return x > 4; }) << '\n';
    std::cout << "max: " << *std::ranges::max_element(v) << '\n';
}
```

```text
sorted: 1 2 3 5 8 9
index of 8: 4
count > 4: 2
max: 9
```

### Example 2 — A lazy filter/transform/take pipeline

```cpp
// ex2_pipeline.cpp
#include <ranges>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v{1,2,3,4,5,6,7,8,9,10};
    namespace rv = std::views;

    auto pipeline = v | rv::filter([](int x){ return x % 2 == 0; })  // evens
                      | rv::transform([](int x){ return x * x; })     // square
                      | rv::take(3);                                  // first 3

    std::cout << "first 3 even squares:";
    for (int x : pipeline) std::cout << ' ' << x;   // 4 16 36
    std::cout << '\n';
}
```

```text
first 3 even squares: 4 16 36
```

Only 6 elements of `v` are ever examined (to produce 3 even squares); the pipeline stops early and allocates nothing.

### Example 3 — Infinite range made finite by `take`

```cpp
// ex3_infinite.cpp
#include <ranges>
#include <iostream>

int main() {
    namespace rv = std::views;
    // iota(1) is an INFINITE sequence 1,2,3,...
    auto firstFiveSquares = rv::iota(1)
                          | rv::transform([](int x){ return x * x; })
                          | rv::take(5);

    for (int x : firstFiveSquares) std::cout << x << ' ';   // 1 4 9 16 25
    std::cout << '\n';
}
```

```text
1 4 9 16 25
```

Laziness makes an infinite source usable — only the 5 consumed elements are computed.

### Example 4 — Projections: sort/find by a field

```cpp
// ex4_projections.cpp
#include <ranges>
#include <algorithm>
#include <vector>
#include <string>
#include <iostream>

struct Person { std::string name; int age; };

int main() {
    std::vector<Person> people{
        {"Carol",30},{"Alice",25},{"Bob",35}};

    std::ranges::sort(people, {}, &Person::age);   // by age, ascending
    std::cout << "by age:";
    for (auto& p : people) std::cout << ' ' << p.name << '(' << p.age << ')';
    std::cout << '\n';

    auto it = std::ranges::find(people, std::string("Bob"), &Person::name);
    if (it != people.end())
        std::cout << "found Bob, age " << it->age << '\n';
}
```

```text
by age: Alice(25) Carol(30) Bob(35)
by age: Alice(25) Carol(30) Bob(35)
found Bob, age 35
```

The projection `&Person::age` tells `sort` to compare ages without writing a comparator lambda.

### Example 5 — Map keys/values and split a string

```cpp
// ex5_keys_split.cpp
#include <ranges>
#include <map>
#include <string>
#include <iostream>

int main() {
    namespace rv = std::views;
    std::map<std::string,int> scores{{"alice",90},{"bob",75},{"carol",85}};

    std::cout << "names:";
    for (auto& name : scores | rv::keys) std::cout << ' ' << name;
    std::cout << "\nscores:";
    for (int s : scores | rv::values) std::cout << ' ' << s;
    std::cout << '\n';

    std::string csv = "red,green,blue";
    std::cout << "colors:";
    for (auto part : csv | rv::split(',')) {
        std::string s(part.begin(), part.end());
        std::cout << ' ' << s;
    }
    std::cout << '\n';
}
```

```text
names: alice bob carol
scores: 90 75 85
colors: red green blue
```

### Example 6 — Materializing a view into a vector

```cpp
// ex6_materialize.cpp
#include <ranges>
#include <algorithm>
#include <vector>
#include <iostream>

int main() {
    namespace rv = std::views;
    std::vector<int> v{1,2,3,4,5,6,7,8};

    // Lazy view of squared odds:
    auto view = v | rv::filter([](int x){ return x % 2; })
                  | rv::transform([](int x){ return x * x; });

    // Materialize into a concrete vector (portable C++20 way):
    std::vector<int> result;
    std::ranges::copy(view, std::back_inserter(result));
    // C++23: auto result = view | std::ranges::to<std::vector>();

    std::cout << "materialized:";
    for (int x : result) std::cout << ' ' << x;   // 1 9 25 49
    std::cout << '\n';
    std::cout << "size = " << result.size() << " (now random-access & reusable)\n";
}
```

```text
materialized: 1 9 25 49
size = 4 (now random-access & reusable)
```

Once materialized, `result` can be indexed, reused, and returned — unlike the lazy view.

### Example 7 — Dangling protection in action

```cpp
// ex7_dangling.cpp
#include <ranges>
#include <algorithm>
#include <vector>
#include <string_view>
#include <iostream>

int main() {
    // Safe: string_view is a borrowed_range → returned iterator is usable.
    std::string_view sv = "hello";
    auto it = std::ranges::find(sv, 'l');
    std::cout << "found 'l' at index " << (it - sv.begin()) << '\n';

    // The following would be a COMPILE ERROR (search over a temporary vector):
    // auto bad = std::ranges::find(std::vector{1,2,3}, 2);
    // *bad;   // bad is std::ranges::dangling → compiler rejects use

    std::cout << "ranges protect against dangling temporaries at compile time\n";
}
```

```text
found 'l' at index 2
ranges protect against dangling temporaries at compile time
```

The commented lines show how the library turns a would-be use-after-free into a **compile error**.

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 2's** `v | filter(even) | transform(square) | take(3)` over `v = {1,...,10}`, showing that it's a **single lazy pass**.

**Setup (no computation yet).** Constructing the pipeline builds nested view objects:

```text
   take_view(3) wraps transform_view(square) wraps filter_view(even) wraps ref_view(v)
```

No elements have been touched; each stage just stored a reference to the previous and the lambda. All O(1).

**Range-for begins.** `for (int x : pipeline)` calls `begin()` on `take_view`, which cascades to set up the chain and pulls the **first** element.

**Producing element #1 (target: 1st even, squared):**
1. `take`'s counter = 0 (< 3), so it asks `transform` for a value.
2. `transform` asks `filter` for a value.
3. `filter` asks `ref_view(v)` for elements: reads `1` → `even(1)`? no → skip; reads `2` → `even(2)`? yes → yield `2`.
4. `transform` receives `2`, applies `square` → `4`.
5. `take` delivers `4`, increments counter to 1. Loop body prints `4`.

**Producing element #2:**
1. `take` (1 < 3) asks again → `transform` → `filter`.
2. `filter` continues from where it left off: reads `3` (skip), `4` (even) → yield `4`.
3. `transform`: `4` → `16`. `take` delivers `16` (counter 2). Prints `16`.

**Producing element #3:**
1. `filter` reads `5` (skip), `6` (even) → yield `6`; `transform` → `36`; `take` delivers (counter 3). Prints `36`.

**Termination:**
1. `take`'s counter is now 3 (not < 3) → `begin != end` becomes false → loop ends.
2. **Elements 7, 8, 9, 10 are never read.** The pipeline short-circuited.

**Key observations:**
- Each element flowed through **filter → transform → take in one pass**; there was **no temp vector** for evens or for squares.
- `take(3)` **short-circuited** — only the first 6 elements of `v` were touched.
- The whole thing is driven by **pulling from the end** (the consumer), the opposite of the eager "push everything forward" model. This is why infinite sources (Example 3) work.
- If we needed the result twice or by index, we'd **materialize** (Example 6); as a one-shot iteration, the lazy view is optimal.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98–17) | Modern (C++20/23) |
|--------|-------------------|--------------------|
| Calling algorithms | `sort(v.begin(), v.end())` | `std::ranges::sort(v)` |
| Sort/search by field | full comparator lambda | **projection** `sort(v, {}, &T::field)` |
| Chaining ops | intermediate temp containers (eager) | **lazy views** `v | filter | transform` (fused, no temps) |
| Composition syntax | nested function calls | **pipe** `|` (left-to-right) |
| Infinite/generated sequences | manual generators | `views::iota`, lazy views + `take` |
| Constraint errors | cryptic SFINAE walls | **concepts** ("not an input_range") |
| Dangling from temporaries | silent UB | **`std::ranges::dangling`** → compile error |
| Materializing a pipeline | manual copy loops | `std::ranges::to<Container>()` (C++23) |

```cpp
// Legacy: filter+transform needs temp vectors
std::vector<int> tmp;
std::copy_if(v.begin(), v.end(), std::back_inserter(tmp), isEven);
std::vector<int> out;
std::transform(tmp.begin(), tmp.end(), std::back_inserter(out), square);

// Modern: one lazy pipeline, no temps
auto out = v | std::views::filter(isEven) | std::views::transform(square);
```

Ranges/views are pre-shadowed by **Boost.Range** and **range-v3** (Eric Niebler's library, the direct ancestor); the standard adopted a subset in C++20 and expanded it (zip, enumerate, `to`) in C++23.

---

## 10. Cross-Language Comparison

| Aspect | C++ (ranges/views) | C | Java (Streams) | Rust (iterators) | Python |
|--------|--------------------|---|----------------|------------------|--------|
| Lazy pipelines | **yes** (views) | no | yes (Streams) | yes (iterator adapters) | yes (generators/itertools) |
| Composition syntax | pipe `|` | manual | method chaining `.filter().map()` | method chaining `.filter().map()` | comprehensions / chained gens |
| No intermediate containers | yes (fused) | manual | yes | yes | yes (generators) |
| Infinite sequences | `views::iota` + `take` | manual | `Stream.iterate` + `limit` | `(0..).filter()...` | `itertools.count` |
| Sort by field | projection | qsort + comparator | `sorted(comparing(...))` | `sort_by_key` | `sorted(key=...)` |
| Dangling safety | `ranges::dangling` (compile) | none | GC | borrow checker | GC |
| Materialize | `ranges::to` (C++23) | manual | `collect(toList())` | `.collect()` | `list(...)` |
| Parallel | not in views (use exec policies on algos) | manual | `parallelStream()` | `rayon` | `multiprocessing` |

**Big picture:** C++20 ranges bring the **lazy, composable pipeline** model — long standard in Java Streams, Rust iterators, and Python generators — to C++, with the distinctive **pipe `|`** syntax and **compile-time dangling protection** that GC/borrow-checker languages get differently. Rust's iterator adapters are the closest analog (lazy, zero-cost, method-chained); C++ chose `|` to echo Unix pipes.

---

## 11. Compiler Behavior & Memory Implications

- **Views are tiny objects.** A `filter_view`/`transform_view` typically stores a reference/pointer to the underlying range plus the lambda (often empty) — a few pointers. `sizeof` is small and copying is O(1). They allocate **nothing** on the heap.
- **Deep template nesting.** A 3-stage pipeline is a type like `take_view<transform_view<filter_view<ref_view<vector<int>>>>>`. This is why you almost always store pipelines with `auto` — the type is unspellable. It also means **heavier compile times** and **very long error messages** if a stage's constraints aren't met (mitigated by concept diagnostics).
- **Inlining & fusion.** Because every stage's `operator++`/`operator*` is a concrete templated function, the optimizer typically **inlines the entire pipeline** into a single loop — the lazy abstraction compiles down to roughly the hand-written fused loop, with **zero intermediate storage**. This is the "zero-overhead" promise, though it depends on the optimizer and can be imperfect for complex chains.
- **Iterator/sentinel machinery.** Ranges may use **different types** for iterator and sentinel; some views are not `common_range` (begin/end differ), which is why legacy APIs needing same-type iterators require `views::common`.
- **Concept checks at compile time.** Range concepts (`input_range`, `view`, `borrowed_range`) are evaluated during overload resolution; they add no runtime cost and improve diagnostics.
- **`filter_view` caches its begin.** For correctness/performance, `filter_view` caches the first satisfying element's position on first `begin()` — a subtle point: calling `begin()` has side effects/cost the first time, and `filter_view` is only an `input`/`forward` range (not random-access).

### Complexity of common views

| View | Per-element cost | Category preserved? |
|------|:----------------:|---------------------|
| `transform` | O(1) × f | up to random-access (if source is) |
| `filter` | O(1) amortized (skips) | at most bidirectional |
| `take`/`drop` | O(1) | preserves source category |
| `reverse` | O(1) per step | needs bidirectional |
| `iota` | O(1) | random-access |
| `join` | O(1) amortized | input/forward |

## 12. Performance Considerations

- **Laziness avoids intermediate allocations and extra passes** — the main performance win for multi-stage transformations over large data. `filter | transform | take` is one fused pass with no temp vectors.
- **Short-circuiting** (`take`, `take_while`, `find`) means you compute only what you consume — essential with `iota`/infinite or expensive generators.
- **But views add per-element indirection.** For a single simple operation on small data, a plain loop or classic algorithm may be as fast or faster; the optimizer usually fuses well but not always. Measure hot paths.
- **Don't re-iterate a lazy view repeatedly** if each pass recomputes expensive transforms — **materialize once** (`ranges::to`/copy) if you'll traverse multiple times or need random access.
- **`filter_view` isn't random-access** — algorithms needing random access (e.g., `sort`) can't run on it directly; materialize first.
- **Copying a view is cheap (O(1))**, but copying the **materialized container** is O(n) — choose based on reuse.
- **Compile-time cost** grows with pipeline depth; deeply nested view types can slow builds.
- **Prefer projections over comparator lambdas** for sort/find-by-field — they're clean and let the library optimize.

---

## 13. Common Mistakes

- **Storing a view over a temporary** (`auto view = getVector() | filter(...)`) → the temporary dies, view dangles. Keep the container alive, or use an owning view / materialize. (Range *algorithms* protect you via `dangling`, but you can still misuse *views*.)
- **Expecting a view to be a container** — views don't own elements, aren't (usually) random-access, and recompute lazily. Materialize when you need container semantics.
- **Re-traversing an expensive lazy pipeline multiple times** — each pass recomputes. Materialize once.
- **Trying to `sort` a `filter_view`** — not random-access. Copy to a vector first.
- **Modifying the underlying container while iterating a view** — same invalidation rules as the container; a view doesn't protect you.
- **Assuming `begin()` of a `filter_view` is cheap/repeatable** — it caches and does work on first call.
- **Spelling the view type by hand** — nearly impossible; use `auto`.
- **Forgetting to materialize before returning** — returning a view referencing a local container → dangling. Return a materialized container.
- **Overusing pipelines for trivial one-step ops** — adds compile time/complexity with no benefit.
- **Confusing `std::views::iota(1)` (infinite) without a `take`** — iterating it fully never terminates.

---

## 14. Best Practices & Coding Standards

- **Prefer `std::ranges::` algorithms** over iterator-pair versions — less boilerplate, no mismatched-iterator bugs, projections available.
- **Use views for multi-stage transformations** to avoid intermediate containers; keep pipelines readable with the pipe `|`.
- **Store pipelines with `auto`**; don't try to name view types.
- **Use projections** (`sort(v, {}, &T::field)`) instead of full comparator lambdas when sorting/searching by a field.
- **Never store a view over a temporary**; ensure the underlying range outlives the view, or materialize.
- **Materialize (`ranges::to` / copy)** when you need random access, multiple passes, or to store/return a result.
- **Reserve laziness for large data / short-circuiting / infinite sources**; for tiny data a plain loop can be clearer and equally fast.
- **Lean on concept diagnostics** — when a pipeline won't compile, read the "constraints not satisfied" message; it names the missing capability.
- **Keep transform/filter lambdas pure and cheap** — they may be invoked per element, possibly multiple times across passes.
- **Guard against dangling in returns** — return materialized containers, not views over locals.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"What do ranges add over classic algorithms?"* — Whole-range calls, projections, composable **lazy views**, concept-based errors, dangling protection.
- *"What is a view? How does it differ from a container?"* — Lazy, non-owning, O(1) copy, composable; doesn't store elements.
- *"Explain lazy evaluation with `filter | transform | take`."* — Single fused pass, no temps, short-circuits; walk the pull model (§8).
- *"How can an infinite range work?"* — Laziness: `iota(1) | take(n)` computes only consumed elements.
- *"What's a projection?"* — Callable applied before comparison; `sort(v, {}, &T::field)`.
- *"What's the dangling hazard and how do ranges help?"* — Views over temporaries dangle; algorithms return `std::ranges::dangling` (compile error) for non-borrowed temporaries.
- *"When do you materialize?"* — Multiple passes, random access, storing/returning.

**Real industry usage:**

- Ranges are increasingly standard in **modern C++20+ codebases** for data transformation pipelines — clearer than nested algorithm calls, fewer allocations.
- **range-v3** (the predecessor) is widely used where teams are pre-C++20 or want more views than the standard offers.
- Common uses: parsing/tokenizing (`split`/`transform`), ETL-style filter/map/reduce over records (with projections), lazy generation of sequences, and adapting map keys/values.
- **Adoption caveat:** toolchain maturity and compile-time/error-message ergonomics mean some performance-critical or older codebases still prefer classic algorithms; senior engineers weigh readability vs build cost and know the dangling pitfalls.

---

## 16. FAQs

**Q: What's the difference between a range and a view?**
A: A **range** is anything with `begin()`/`end()` (containers included). A **view** is a special lightweight range that is **non-owning, O(1) to copy, and lazy** — a "recipe" adapting another range, not a container of elements.

**Q: Are views eager or lazy?**
A: **Lazy.** Building a pipeline computes nothing; elements are produced on demand as you iterate, fused into a single pass, and computation stops as soon as the consumer stops (e.g., `take(3)`).

**Q: Do views allocate memory?**
A: No. A view stores references/iterators to its source plus small state (lambdas). Copying a view is O(1). Only **materializing** (into a `vector`, etc.) allocates.

**Q: How do I turn a view into a `vector`?**
A: C++23: `view | std::ranges::to<std::vector>()`. C++20: `std::ranges::copy(view, std::back_inserter(vec))` or a range-for push loop.

**Q: Why does `std::ranges::find(std::vector{1,2,3}, 2)` not compile to a usable iterator?**
A: The vector is a **temporary** (non-borrowed range); returning an iterator into it would dangle, so the library returns `std::ranges::dangling`, making misuse a **compile error**.

**Q: Can I `std::ranges::sort` a `filter_view`?**
A: No — `filter_view` isn't random-access. Materialize into a vector first, then sort.

**Q: What is a projection and why is it nice?**
A: A callable applied to each element before comparison/predicate. `sort(people, {}, &Person::age)` sorts by age without a comparator lambda — cleaner and composable with the default comparator.

**Q: Why do I have to use `auto` for pipelines?**
A: Each view stage wraps the previous, producing a deeply nested, effectively unspellable type. `auto` lets the compiler name it.

**Q: Are ranges zero-overhead?**
A: Usually the optimizer inlines and fuses a pipeline into a single loop matching hand-written code. It's not guaranteed for every complex chain — measure hot paths.

**Q: Ranges vs range-v3?**
A: range-v3 is Eric Niebler's library that pioneered this design; C++20 standardized a subset (and C++23 added `zip`, `enumerate`, `to`). If you're pre-C++20 or need more views, range-v3 fills the gap.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt first.

### 17.1 Multiple Choice (20)

1. A view is:
   A) an owning container B) a lazy, non-owning range adaptor C) an iterator D) an allocator
2. `std::ranges::sort(v)` replaces:
   A) `v.sort()` B) `sort(v.begin(), v.end())` C) `qsort` D) nothing
3. Views are:
   A) eager B) lazy C) always random-access D) always owning
4. The pipe `a | adaptor` equals:
   A) `a + adaptor` B) `adaptor(a)` C) `a.adaptor()` D) `adaptor | a`
5. `views::iota(1)` is:
   A) empty B) 1 element C) infinite D) 0..1
6. `views::take(3)` on a pipeline:
   A) computes all then slices B) short-circuits after 3 C) errors on infinite D) sorts
7. A projection is applied:
   A) after comparison B) before comparison/predicate C) never D) only to output
8. Copying a view is:
   A) O(n) B) O(1) C) O(log n) D) disallowed
9. `std::ranges::find(std::vector{1,2,3}, 2)` returns:
   A) a usable iterator B) `std::ranges::dangling` C) end() D) nullptr
10. To sort people by age with a projection:
    A) `sort(people, cmp)` B) `sort(people, {}, &Person::age)` C) `sort(&Person::age)` D) impossible
11. Views live in namespace:
    A) std:: B) std::views C) std::algo D) std::seq
12. `filter_view` category is at most:
    A) contiguous B) random-access C) bidirectional D) input
13. A range in C++20 is begin plus a:
    A) size B) sentinel C) pointer D) length
14. To materialize a view (C++23):
    A) `view.to_vector()` B) `view | std::ranges::to<std::vector>()` C) `vector(view)` D) cast
15. Storing a view over a temporary container risks:
    A) slow copy B) dangling C) extra memory D) nothing
16. Which flattens a range of ranges?
    A) split B) join C) take D) drop
17. `views::keys` on a map yields:
    A) values B) keys C) pairs D) sizes
18. Ranges improve error messages via:
    A) macros B) concepts C) RTTI D) exceptions
19. A lazy pipeline over large data mainly saves:
    A) CPU cycles only B) intermediate containers/allocations & passes C) compile time D) nothing
20. `views::reverse` requires the source to be at least:
    A) input B) forward C) bidirectional D) contiguous

### 17.2 Output Prediction (10)

1.
```cpp
#include <ranges>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{3,1,2}; std::ranges::sort(v);
  for(int x:v) std::cout<<x; }
```
2.
```cpp
#include <ranges>
#include <iostream>
int main(){ for(int x: std::views::iota(1,5)) std::cout<<x; }
```
3.
```cpp
#include <ranges>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,4,5};
  for(int x: v | std::views::filter([](int n){return n%2;})) std::cout<<x; }
```
4.
```cpp
#include <ranges>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,4,5};
  for(int x: v | std::views::transform([](int n){return n*n;})
                | std::views::take(3)) std::cout<<x<<' '; }
```
5.
```cpp
#include <ranges>
#include <iostream>
int main(){ for(int x: std::views::iota(1)
  | std::views::take(4)) std::cout<<x; }
```
6.
```cpp
#include <ranges>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3,4,5};
  for(int x: v | std::views::drop(2)) std::cout<<x; }
```
7.
```cpp
#include <ranges>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{1,2,3};
  for(int x: v | std::views::reverse) std::cout<<x; }
```
8.
```cpp
#include <ranges>
#include <map>
#include <iostream>
int main(){ std::map<int,char> m{{1,'a'},{2,'b'}};
  for(auto k: m | std::views::keys) std::cout<<k; }
```
9.
```cpp
#include <ranges>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{5,4,3,2,1};
  for(int x: v | std::views::take_while([](int n){return n>2;})) std::cout<<x; }
```
10.
```cpp
#include <ranges>
#include <algorithm>
#include <vector>
#include <iostream>
int main(){ std::vector<int> v{4,2,5,1};
  std::cout<<*std::ranges::min_element(v); }
```

### 17.3 Debugging (10)

1. `auto v = getTemporaryVector() | std::views::filter(pred);` used later — crash. Why?
2. `std::ranges::sort(v | std::views::filter(pred));` — compile error. Why?
3. A lazy pipeline is iterated 3 times; each time an expensive transform reruns. Fix?
4. `auto bad = std::ranges::find(std::vector{1,2,3}, 2); *bad;` — compile error. Why (and is it good)?
5. Trying to index `pipeline[2]` on a filter pipeline — error. Why?
6. Returning a view referencing a local vector from a function — dangling. Fix?
7. Iterating `std::views::iota(1)` without `take` — hangs. Fix?
8. Spelling `filter_view<transform_view<...>>` by hand — unwieldy/error. Better?
9. Modifying the underlying vector (push_back causing realloc) while iterating a view — UB. Why?
10. `views::reverse` on a `forward_list` view — compile error. Why?

### 17.4 Coding (10)

1. Print the squares of the even numbers in a vector using a view pipeline.
2. Get the first 5 multiples of 3 using `iota` + `filter` + `take`.
3. Sort a vector of structs by a member using a projection.
4. Extract all values from a `map` into a `vector` (materialize).
5. Split a CSV string into fields with `views::split`.
6. Sum the first 10 squares using `iota | transform | take` + `accumulate`.
7. Filter strings by length > 3 and uppercase them (transform) into a new vector.
8. Use `views::reverse` to print a vector backwards.
9. Zip two vectors (C++23 `views::zip`) or emulate pairing by index.
10. Use `views::keys`/`values` to print a map as `k=v` pairs.

### 17.5 Advanced Coding (5)

1. Build a lazy prime generator: `iota(2) | filter(is_prime) | take(n)`; verify first n primes.
2. Implement a word-frequency pipeline: split text, transform to lowercase, count into a map.
3. Compare allocations/time: eager filter+transform (temp vectors) vs a lazy view pipeline over 10M ints.
4. Write a function returning a **materialized** result of a pipeline (avoid dangling) and one returning a view over a member container safely.
5. Use `views::chunk`/`slide` (C++23) or emulate a sliding window of size k over a vector.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Rewrite a nested filter/transform/take using ranges and argue the performance difference." *Expected: lazy fused single pass, no temp containers, short-circuit.*
2. **(Meta-style)** "A pipeline stored over a temporary crashes intermittently. Diagnose." *Expected: dangling view over temporary; keep source alive or materialize.*
3. **(Bloomberg-style)** "Stream processing: transform an unbounded feed, take first N matching. Design with ranges." *Expected: iota/generator + filter + take; laziness handles unbounded.*
4. **(Systems-style)** "When would you NOT use ranges/views?" *Expected: tiny data, hot loop where fusion is imperfect, need random access, heavy compile-time/error concerns, pre-C++20.*
5. **(Design-style)** "How do ranges prevent use-after-free that classic algorithms allowed?" *Expected: borrowed_range + std::ranges::dangling on temporaries → compile-time rejection.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑C, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑C, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑C.

**Output Prediction:**
1. `123` — sorted.
2. `1234` — iota(1,5) = 1,2,3,4 (5 excluded).
3. `135` — odd numbers.
4. `1 4 9 ` — squares of first 3 (1,2,3 → 1,4,9).
5. `1234` — first 4 from infinite iota.
6. `345` — drop first 2.
7. `321` — reversed.
8. `12` — keys 1,2.
9. `543` — take while > 2 (stops at 2).
10. `1` — minimum.

**Debugging:**
1. View references a destroyed temporary → dangling. Bind the vector to a named variable (keep it alive) or materialize.
2. `sort` needs random-access; `filter_view` isn't. Materialize to a vector, then sort.
3. Each iteration re-runs the lazy transforms. Materialize once (`ranges::to`/copy) and iterate the container.
4. `find` over a temporary (non-borrowed) returns `std::ranges::dangling`; using it is rejected — this is **good** (prevents UAF).
5. `filter_view` isn't random-access → no `operator[]`. Materialize or iterate.
6. Return a **materialized** container (e.g., `ranges::to<vector>`), not a view over a local.
7. `iota(1)` is infinite; add `| std::views::take(n)` or a bound `iota(1, n)`.
8. Use `auto` for the pipeline type; don't spell it.
9. A view shares the container's storage; reallocation invalidates iterators the view uses → UB. Don't mutate size during iteration.
10. `reverse` needs bidirectional iterators; `forward_list` is forward-only.

**Coding (sketches):**
1. `for(int x: v | vw::filter(even) | vw::transform(sq)) print(x);`
2. `for(int x: vw::iota(1) | vw::filter([](int n){return n%3==0;}) | vw::take(5)) ...`
3. `std::ranges::sort(v, {}, &T::field);`
4. `std::vector<int> vals; std::ranges::copy(m | vw::values, std::back_inserter(vals));`
5. `for(auto f: s | vw::split(',')) use(std::string(f.begin(), f.end()));`
6. `auto sq = vw::iota(1) | vw::transform([](int n){return n*n;}) | vw::take(10); int s=std::accumulate(sq.begin(),sq.end(),0);`
7. `copy_if`+`transform` via views: `strs | vw::filter([](auto&s){return s.size()>3;}) | vw::transform(toUpper)` then materialize.
8. `for(int x: v | vw::reverse) print(x);`
9. C++23: `for(auto [a,b]: vw::zip(v1,v2)) ...;` else index loop.
10. `for(auto [k,val]: m) std::cout<<k<<'='<<val<<' ';` or via keys/values zipped.

**Advanced (sketches):**
1. `vw::iota(2) | vw::filter(is_prime) | vw::take(n)` — lazily generates primes; materialize to check.
2. Split → `transform(tolower)` → count into `unordered_map`; sort for output.
3. Eager version allocates 2 temp vectors and 3 passes; lazy version 1 pass, 0 temps — measure with `-O2`; lazy wins on allocations, similar CPU when fused.
4. Return `pipeline | std::ranges::to<std::vector>()` for safety; for a member container, return a view only if the object outlives the view (document it).
5. `v | vw::slide(k)` (C++23) yields windows; else manual `for(i..n-k)` subranges.

---

## 18. Memory Tricks

- **"Views are recipes, containers are meals."** A view describes how to produce elements; it doesn't hold them.
- **"Lazy = pull, not push."** Elements flow only when the consumer asks; `take` stops early.
- **"`|` reads like Unix pipes."** `data | filter | transform | take`.
- **"No temps, one pass"** — the core performance promise of view pipelines.
- **"Infinite is fine if you `take`."** `iota(1) | take(n)`.
- **"Project before you compare."** `sort(v, {}, &T::field)`.
- **"Views over temporaries dangle; materialize to keep."**
- **"Spell it `auto`, never by hand."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** The **Ranges library (C++20)** modernizes the STL atop **concepts**, adding three things: **range algorithms** (`std::ranges::sort(v)`) that take a whole range (with optional **projections** like `sort(v, {}, &T::field)`) instead of iterator pairs; **views** — lazy, non-owning, O(1)-copyable adaptors composed with the **pipe `|`** (`v | filter | transform | take`); and **range concepts** for readable errors and dangling protection. A modern **range** is `begin()` plus a **sentinel** (which needn't share the iterator's type), enabling lazy/infinite sources. **Views are lazy**: building a pipeline computes nothing; elements are produced **on demand in a single fused pass** with **no intermediate containers**, and consumption **short-circuits** (`take(3)` stops early, so `iota(1)` infinite sources work). Because views don't own data, a view over a **temporary** dangles — range *algorithms* defend you by returning `std::ranges::dangling` (a compile error) for non-borrowed temporaries, but you must still not store views over dying containers. **Materialize** (`std::ranges::to<vector>()` in C++23, or `ranges::copy`) when you need random access, multiple passes, or to store/return results. Ranges bring Java-Stream/Rust-iterator/Python-generator ergonomics to C++ and usually optimize to hand-written-loop speed, at the cost of heavier compile times and long error messages.

**Pointer-based recap:**
- → **Ranges = concepts-based STL modernization:** whole-range algorithms + views + concepts.
- → **Range algorithm:** `std::ranges::sort(v)`, `find(v, x)` — no begin/end pairs; supports **projections** (`sort(v, {}, &T::field)`).
- → **Range = begin + sentinel** (sentinel type may differ from iterator).
- → **View = lazy, non-owning, O(1)-copy, composable** adaptor (in `std::views`).
- → **Pipe `|`:** `a | adaptor == adaptor(a)`; stages nest into one view type (use `auto`).
- → **Catalog:** filter, transform, take/drop, take_while/drop_while, reverse, iota, keys/values, split, join; (C++23) zip, enumerate, chunk, to.
- → **Lazy evaluation:** single fused pass, no temp containers, **short-circuits**; infinite sources OK with `take`.
- → **Dangling protection:** views over temporaries dangle; algorithms return `std::ranges::dangling` (compile error) for non-borrowed temporaries.
- → **Materialize** (`ranges::to` C++23 / `ranges::copy`) for random access, reuse, or return.
- → **`filter_view` isn't random-access** → can't `sort` it; materialize first.
- → **Cost:** tiny/no-alloc views, usually inlined/fused to loop speed; heavier compile times & long errors.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────────── RANGES & VIEWS (C++20) CHEAT SHEET ───────────────────────────┐
│ THREE PARTS: (1) std::ranges:: algorithms over whole ranges + projections                  │
│              (2) views: lazy, non-owning, composable adaptors (std::views)                  │
│              (3) range concepts (readable errors, dangling protection)                      │
│                                                                                             │
│ RANGE ALGOS:  std::ranges::sort(v) · find(v,x) · count_if(v,pred) · max_element(v)          │
│   PROJECTION: sort(v, {} /*cmp*/, &T::field) — applied BEFORE compare/predicate             │
│   range = begin() + SENTINEL (end may be a different type)                                  │
│                                                                                             │
│ VIEW = recipe, not a container: LAZY · NON-OWNING · O(1) copy · composable                  │
│ PIPE: a | adaptor == adaptor(a) ; stages nest → store with auto                             │
│   v | filter(pred) | transform(f) | take(n)                                                 │
│                                                                                             │
│ CATALOG: filter · transform · take/drop · take_while/drop_while · reverse · iota            │
│          keys/values · elements<N> · split · join · common                                  │
│          C++23: zip · enumerate · chunk · slide · to                                        │
│                                                                                             │
│ LAZY: builds nothing; produces elements ON DEMAND in ONE fused pass; NO temp containers;    │
│       short-circuits (take stops early) → INFINITE sources OK: iota(1) | take(n)            │
│                                                                                             │
│ DANGLING: view over a TEMPORARY dangles. Range algos return std::ranges::dangling           │
│   (COMPILE ERROR) for non-borrowed temporaries. Don't store views over dying containers.    │
│ borrowed_range: string_view, span, ref_view(lvalue) → safe.                                 │
│                                                                                             │
│ MATERIALIZE (need random access / multiple passes / return):                                │
│   C++23: view | std::ranges::to<std::vector>()                                              │
│   C++20: std::ranges::copy(view, std::back_inserter(vec))                                   │
│ filter_view is NOT random-access → can't sort it; materialize first.                        │
│                                                                                             │
│ PERF: no allocations, usually inlined/fused to loop speed; heavier compile times/errors.    │
│ NEED: GCC 10+/Clang 15+/MSVC 19.29+ ; -std=c++20                                            │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *View* = lazy, non-owning, composable range adaptor.
- *Range algo* = `std::ranges::sort(v)` (whole range + projections).
- *Lazy* = single fused pass, no temp containers, short-circuits.
- *Infinite works* because `take` only pulls what's consumed.
- *Projection* = callable applied before comparison (`sort(v, {}, &T::field)`).
- *Dangling temp* → `std::ranges::dangling` (compile error).
- *Materialize* with `std::ranges::to` (C++23) for reuse/random access.

---

*End of Chapter 28. Next: [Chapter 29 — Complexity Reference & Implementation Intuition](ch29-complexity-intuition.md).*
