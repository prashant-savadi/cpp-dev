# Week 4 — STL: Revision, Formula & Cheat Sheets, Flash Cards, Q&A, Mock Interview

> **Scope:** Chapters 22–29 (STL Architecture & Iterators · Sequence Containers · Associative & Unordered · Container Adaptors · Algorithms · Lambdas & Functional · Ranges · Complexity & Intuition).
>
> **Exit milestone:** *"I pick the right container instantly and know every complexity."*
>
> **How to use:** Read the Revision Sheet first, drill the Flash Cards, then self-test with the Top 50 Q&A and the Mock Interview under time pressure. All code compiles with `g++ -std=c++20 -Wall -Wextra -Wpedantic`.

---

## Table of Contents
1. [Revision Sheet (concept-by-concept)](#1-revision-sheet)
2. [Formula Sheet](#2-formula-sheet)
3. [Cheat Sheet (with big complexity tables)](#3-cheat-sheet)
4. [Flash Cards](#4-flash-cards)
5. [Common Mistakes (Week-wide)](#5-common-mistakes-week-wide)
6. [Top 50 Interview Questions (with brief answers)](#6-top-50-interview-questions-with-brief-answers)
7. [Top Coding Questions](#7-top-coding-questions)
8. [Mock Interview — Week 4](#8-mock-interview--week-4)

---

## 1. Revision Sheet

### 1.1 STL Architecture & Iterators (Ch 22)

- **Five pillars:** containers (own elements), **iterators** (glue), algorithms (act on ranges), function objects (customize), allocators (supply memory).
- **N+M not N×M:** algorithms are written against iterators → one `sort` serves all containers.
- **Iterator categories (weak→strong):** input · output · **forward** · **bidirectional** · **random-access** · **contiguous** (C++20). Each adds capability.
  - input/output = single-pass; forward = multi-pass; bidirectional adds `--`; random-access adds `+n`/`[n]`/`<`/`-` in O(1); contiguous = adjacent memory.
- **Algorithm min category:** `find/copy` = input/output; `reverse` = bidirectional; `sort`/binary search = random-access → **can't `std::sort` a `list`/`set`**.
- **Half-open ranges `[begin, end)`:** `end` = one-past-last **sentinel** (never dereference); empty ⇔ `begin==end`; "not found" returns `end`.
- **Traits + tag dispatch:** `iterator_traits<It>::iterator_category` selects impl → `distance`/`advance` O(1) on random-access, O(n) otherwise. C++20 spells this with **concepts**.
- **Invalidation (overview):** node-based (`list`/`map`/`set`) keep iterators stable on insert; `vector` reallocation invalidates all; `unordered_*` invalidate iterators on rehash.
- **Zero overhead:** a `vector` iterator ≈ a pointer; compile-time polymorphism (no vtables) → inlinable.
- **Free functions:** `std::begin/end/size/ssize/data/empty` also work on C arrays.

### 1.2 Sequence Containers (Ch 23)

- **array** = fixed-size contiguous, no heap, value semantics. **vector** = dynamic contiguous (default). **deque** = block+map, O(1) both ends. **list** = doubly linked. **forward_list** = singly linked.
- **vector internals:** 3 pointers (begin/end/cap). `size` = elements, `capacity` = slots. **`push_back` amortized O(1)** via geometric growth (≈2n total moves). **Reallocation invalidates all** iterators/pointers/refs.
- **`reserve` = capacity; `resize` = size.** `reserve` before bulk fill.
- **Growth moves iff move ctor is `noexcept`,** else copies.
- **deque:** O(1) push/pop front+back, O(1) index (2 hops), **no `data()`**, messy invalidation (ends keep refs, invalidate iters).
- **list/forward_list:** O(1) splice/insert/erase with iterator; iterators/refs stable; no random access; cache-hostile; forward_list uses `_after` ops + `before_begin()`, no `size()`.
- **emplace_back** constructs in place; **erase–remove idiom** / C++20 `std::erase`/`erase_if` for bulk delete.

### 1.3 Associative & Unordered (Ch 24)

- **8 containers:** {set|map} × {ordered|unordered} × {unique|multi}. `set` = keys; `map` = `pair<const Key, Value>`.
- **Ordered (map/set)** = red-black tree → **O(log n)**, sorted iteration, **range queries** (`lower_bound`/`upper_bound`/`equal_range`), stable iterators.
- **Unordered (unordered_map/set)** = hash table → **avg O(1), worst O(n)**, no order, forward iterators, **rehash invalidates iterators** (refs survive).
- **`m[k]` INSERTS** a default if absent (and needs default-constructible value; not on `const`). Use `find`/`contains` to test presence.
- **`at`** throws; **`find`** returns `end()`; **`contains`** (C++20) is cleanest.
- **`insert`** keeps old value; **`insert_or_assign`** overwrites; **`try_emplace`** won't construct the value if key exists.
- **Hashing:** hash→bucket; **load factor** = size/buckets; exceed **max_load_factor** → **rehash** (O(n)). `reserve` to avoid.
- **Custom keys:** ordered needs strict weak ordering (`<`/comparator); unordered needs **hash + `==`**, equal ⇒ equal hash, hash `noexcept`.
- **Node handles** (`extract`/`merge`, C++17) move nodes without realloc; also mutate an otherwise-`const` key.

### 1.4 Container Adaptors (Ch 25)

- **Adaptor** = wrapper restricting a container's interface. **stack** (LIFO, default deque), **queue** (FIFO, default deque, can't use vector—needs `pop_front`), **priority_queue** (binary **max-heap** in a vector).
- **`pop()` returns `void`** — use `top()`/`front()` first (exception safety).
- **No iterators** on any adaptor.
- **priority_queue:** `top` O(1), `push`/`pop` O(log n), build from range O(n). **Max-heap by default;** `std::greater` for min-heap ("greatest per comparator ends up on top").
- **No decrease-key** → Dijkstra uses lazy deletion.
- **Cross-lang trap:** C++ PQ = max-heap; Java/Python default min-heap.

### 1.5 Algorithms (Ch 26)

- Free templates over **iterator ranges**; customized by predicates/comparators (lambdas). Min iterator category is part of the contract.
- **`remove`/`unique` DON'T resize** — compact + return new end → follow with `erase` (or C++20 `erase_if`).
- **Sort family:** `sort` = introsort O(n log n) unstable; `stable_sort` keeps equal order; `partial_sort` top-k O(n log k); `nth_element` one position **O(n)**; `partition` O(n).
- **Binary search (sorted!):** `binary_search`(bool), `lower_bound`(first ≥), `upper_bound`(first >), `equal_range`; count = `upper - lower`, O(log n).
- **Set ops on sorted ranges:** union/intersection/difference/includes, O(n+m).
- **Numeric:** `accumulate` (sequential, watch init type `0.0`) vs `reduce` (parallel, associative+commutative); `inner_product`, `partial_sum`, `iota`, `gcd`/`lcm`.
- **Naming:** `_if` = predicate, `_n` = count, `_copy` = to output.
- **Execution policies** (C++17): `seq`/`par`/`par_unseq` — large n + independent ops only.
- **Comparator must model `<`** (strict weak ordering), never `<=` → UB.

### 1.6 Lambdas & Functional (Ch 27)

- **Callables:** function pointer (no state) · functor (state) · lambda (compiler-made functor) · `std::function` (wraps any).
- **Lambda = closure class:** captures → members; body → `operator()` (`const` unless `mutable`).
- **Captures:** `[x]` value(snapshot) · `[&x]` reference(live/dangles) · `[=]`/`[&]` all · `[this]` object ptr · `[*this]` object copy (C++17) · `[x=expr]` init-capture/move (C++14).
- **Each lambda has a unique type** → store with `auto`; unify with `std::function`.
- **`std::function`** = type erasure: possible heap alloc + indirect call (not inlinable); use for callback storage/containers/ABI, not hot loops.
- **`mutable`** lets `operator()` modify by-value captures.
- **Prefer lambdas over `std::bind`.** Transparent `std::less<>` enables heterogeneous lookup.
- **#1 bug = dangling capture** (`[&]`/`this` escaping scope) → capture by value / `[*this]` / weak_ptr.

### 1.7 Ranges & Views (Ch 28)

- **Ranges (C++20):** whole-range algorithms + **views** + concepts.
- **Range algorithm:** `std::ranges::sort(v)`; supports **projections** (`sort(v, {}, &T::field)`).
- **View = lazy, non-owning, O(1)-copy, composable** adaptor (in `std::views`). Compose with pipe `|`.
- **Catalog:** filter, transform, take/drop, take_while/drop_while, reverse, iota, keys/values, split, join; (C++23) zip, enumerate, chunk, to.
- **Lazy:** single fused pass, no temp containers, short-circuits; infinite sources OK with `take`.
- **Dangling protection:** views over temporaries dangle; algorithms return `std::ranges::dangling` (compile error) for non-borrowed temporaries.
- **Materialize** (`std::ranges::to` C++23 / `ranges::copy`) for random access, reuse, or return. `filter_view` isn't random-access.

### 1.8 Complexity & Intuition (Ch 29)

- **Structural intuition** generates complexity: contiguous → O(1) index; tree → O(log n) sorted; hash → O(1) avg.
- **Amortized O(1)** = geometric growth.
- **Cache locality is the hidden constant:** contiguous containers beat node-based ones **10–50×** at equal Big-O.
- **Reason in layers:** Big-O → constants → cache → allocations → worst-case → n → **measure at -O2**.
- **Default to `vector`.**

---

## 2. Formula Sheet

```text
AMORTIZED GROWTH (vector, factor g):
  total element moves to reach size n = n·g/(g-1) ≈ 2n  (g=2)  →  O(1) amortized per push_back
  reallocations to reach size n ≈ log_g(n)

HASH TABLE:
  load_factor      = size / bucket_count
  rehash triggered when load_factor > max_load_factor   (default max = 1.0)
  expected lookup  = O(1 + load_factor)  →  O(1) with bounded load factor

BINARY SEARCH (sorted range of n):
  comparisons ≈ floor(log2(n)) + 1                (O(log n))
  count of value v = upper_bound(v) - lower_bound(v)

HEAP (binary, array-indexed, node i):
  left child  = 2i + 1
  right child = 2i + 2
  parent      = (i - 1) / 2
  push = sift-up  O(log n) ;  pop = sift-down O(log n) ;  top = arr[0] O(1)
  build (make_heap) = O(n)

TOP-K SELECTION:
  full sort         = O(n log n)
  partial_sort(k)   = O(n log k)
  nth_element       = O(n) average
  size-k heap       = O(n log k)

RANGE SPLIT (half-open):
  |[begin, end)| = end - begin        (random-access)
  split at m: [begin, m) ∪ [m, end)   (no gap, no overlap)

MEMORY OVERHEAD PER ELEMENT (64-bit, approx):
  vector = 0 (+unused capacity)   list = ~16-32B   forward_list = ~8-16B
  map/set = ~32-40B (3 ptrs+color)   unordered = ~16-24B (node+bucket slot)
  sizeof(vector) = 3 pointers = 24B   sizeof(array<T,N>) = N*sizeof(T)

DELETION IDIOMS:
  erase-remove:  v.erase(std::remove(b,e,val), e);            // O(n)
  C++20:         std::erase(v,val);  std::erase_if(v,pred);   // O(n)
```

---

## 3. Cheat Sheet

### 3.1 Master complexity — sequence containers

| Operation | `array` | `vector` | `deque` | `list` | `forward_list` |
|-----------|:-------:|:--------:|:-------:|:------:|:--------------:|
| Random access `[i]` | O(1) | O(1) | O(1) | ✗ | ✗ |
| `push_back` | ✗ | O(1) amortized | O(1) | O(1) | ✗ |
| `push_front` | ✗ | O(n) | O(1) | O(1) | O(1) |
| insert/erase middle (iter) | ✗ | O(n) | O(n) | **O(1)** | **O(1)** (`_after`) |
| `pop_back` | ✗ | O(1) | O(1) | O(1) | ✗ |
| `pop_front` | ✗ | O(n) | O(1) | O(1) | O(1) |
| find (unsorted) | O(n) | O(n) | O(n) | O(n) | O(n) |
| `splice` | ✗ | ✗ | ✗ | **O(1)** | **O(1)** |
| contiguous / cache | best | best | medium | poor | poor |
| mem overhead/elem | 0 | 0 | small | ~2 ptr | ~1 ptr |

### 3.2 Master complexity — associative & unordered

| Operation | `map`/`set` (RB-tree) | `unordered_map`/`set` (hash) |
|-----------|:---------------------:|:----------------------------:|
| find / insert / erase | O(log n) | avg O(1), worst O(n) |
| count / contains | O(log n) | avg O(1) |
| `lower_bound` / range | **O(log n)** | ✗ |
| ordered iteration | **yes** | no |
| iterator category | bidirectional | forward |
| invalidation on insert | none | iters on rehash (refs ok) |

### 3.3 Master complexity — adaptors & algorithms

| Adaptor | push | pop | top/front |
|---------|:----:|:---:|:---------:|
| stack | O(1) | O(1) | O(1) |
| queue | O(1) | O(1) | O(1) |
| priority_queue | O(log n) | O(log n) | O(1) |

| Algorithm | Complexity |
|-----------|:----------:|
| find/count/for_each/copy/transform | O(n) |
| sort / stable_sort | O(n log n) |
| partial_sort | O(n log k) |
| nth_element | **O(n)** avg |
| partition | O(n) |
| binary_search/lower_bound/upper_bound | O(log n) |
| set_union/intersection/difference/merge | O(n+m) |
| make_heap | O(n) |
| push_heap/pop_heap | O(log n) |
| accumulate/reduce/inner_product | O(n) |
| min_element/max_element | O(n) |
| next_permutation | O(n)/call |

### 3.4 Iterator invalidation master table

| Operation | vector | deque | list/fwd_list | map/set | unordered_* |
|-----------|--------|-------|---------------|---------|-------------|
| insert | all if realloc, else at/after | iters invalid, **refs ok** | none | none | iters on rehash, **refs ok** |
| erase | at/after erase point | all except ends | only erased | only erased | only erased |
| reserve/rehash | all if grows | N/A | N/A | N/A | all iters, **refs ok** |
| clear | all | all | all | all | all |

### 3.5 Container selection one-liner

```text
fixed size → array | keyed lookup → (need order/range? map : unordered_map)
both ends O(1) → deque | O(1) splice/stable iters → list | LIFO→stack FIFO→queue max/min→priority_queue
otherwise → VECTOR (default)
```

### 3.6 map access decision

```text
check presence      → m.contains(k) [C++20] or m.find(k)!=end()   (NEVER m[k])
read or throw        → m.at(k)
read or default-insert → m[k]          (inserts if absent!)
insert if absent     → m.insert / try_emplace (no value ctor if present)
upsert (overwrite)   → m.insert_or_assign(k, v)
```

### 3.7 Lambda capture quick ref

```text
[x] value(snapshot)  [&x] reference(dangling risk)  [=] all-by-value  [&] all-by-ref
[this] object ptr    [*this] object copy (C++17)    [x=expr] init/move-capture (C++14)
mutable → modify by-value captures ; each lambda = unique type → auto / std::function
escaping lambda ⇒ capture BY VALUE / [*this]
```

---

## 4. Flash Cards

> Cover the answer; recall aloud.

**Q:** What glues containers to algorithms? — **A:** Iterators (→ N+M not N×M).
**Q:** Iterator categories weak→strong? — **A:** input/output → forward → bidirectional → random-access → contiguous.
**Q:** Why can't you `std::sort` a `list`? — **A:** It's bidirectional; `sort` needs random-access. Use `l.sort()`.
**Q:** What does `end()` point to? — **A:** One-past-last sentinel; never dereference.
**Q:** How is `distance` O(1) for vector, O(n) for list? — **A:** iterator_traits + tag dispatch on category.
**Q:** vector `size` vs `capacity`? — **A:** elements vs allocated slots.
**Q:** Why is `push_back` amortized O(1)? — **A:** Geometric growth → ≈2n total moves.
**Q:** What invalidates all vector iterators? — **A:** Reallocation (growth past capacity).
**Q:** `reserve` vs `resize`? — **A:** capacity vs size.
**Q:** When does vector growth move vs copy? — **A:** Moves iff move ctor is `noexcept`, else copies.
**Q:** deque: contiguous? — **A:** No; block+map; no `data()`.
**Q:** list's superpower? — **A:** O(1) `splice` + stable iterators.
**Q:** forward_list quirks? — **A:** `_after` ops, `before_begin()`, no `size()`, forward-only.
**Q:** `emplace_back` vs `push_back`? — **A:** In-place construction vs temporary + move.
**Q:** Remove all X from a vector? — **A:** erase–remove idiom / `std::erase(v,X)`.
**Q:** map internal structure? — **A:** Red-black (balanced BST), O(log n).
**Q:** unordered_map avg/worst lookup? — **A:** O(1) / O(n).
**Q:** What does `m[k]` do if k absent? — **A:** Inserts a default element.
**Q:** Existence check without insert? — **A:** `find`/`contains` (never `[]`).
**Q:** `insert` vs `insert_or_assign`? — **A:** Keep old vs overwrite.
**Q:** `try_emplace` benefit? — **A:** Won't construct the value if key exists.
**Q:** Load factor? — **A:** size / bucket_count.
**Q:** What triggers rehash? — **A:** load_factor > max_load_factor (default 1.0); it's O(n).
**Q:** Custom unordered key needs? — **A:** hash + `operator==` (equal ⇒ equal hash).
**Q:** Custom ordered key needs? — **A:** strict weak ordering (`<`/comparator).
**Q:** unordered invalidation on rehash? — **A:** Iterators die, references survive.
**Q:** Default underlying container of stack/queue? — **A:** deque.
**Q:** priority_queue underlying + type? — **A:** vector; max-heap by default.
**Q:** Min-heap? — **A:** `priority_queue<T, vector<T>, greater<T>>`.
**Q:** Why does `pop()` return void? — **A:** Exception safety; use `top()`/`front()` first.
**Q:** Can you iterate a stack? — **A:** No adaptor exposes iterators.
**Q:** Why can't queue use vector? — **A:** No `pop_front`.
**Q:** Does `remove` erase? — **A:** No; compacts + returns new end; pair with `erase`.
**Q:** sort complexity + algorithm? — **A:** O(n log n), introsort (quick+heap+insertion).
**Q:** Median in O(n)? — **A:** `nth_element`.
**Q:** Top-k? — **A:** `partial_sort` O(n log k) or size-k heap.
**Q:** `lower_bound` vs `upper_bound`? — **A:** first ≥ v vs first > v.
**Q:** Count value in sorted range? — **A:** `upper_bound - lower_bound`, O(log n).
**Q:** `accumulate` vs `reduce`? — **A:** Sequential/ordered vs reorderable/parallel (assoc+commut).
**Q:** `accumulate` truncation fix? — **A:** Use `0.0`/`0LL` init.
**Q:** What is a lambda under the hood? — **A:** A compiler-generated closure class with `operator()`.
**Q:** `[=]` inside a member function captures? — **A:** `this` (not member copies).
**Q:** `mutable` does what? — **A:** Lets `operator()` modify by-value captures.
**Q:** Why `auto` for lambdas? — **A:** Each has a unique unnamable type.
**Q:** `std::function` cost? — **A:** Type erasure: indirect call + maybe heap alloc.
**Q:** Fix a dangling lambda? — **A:** Capture by value / `[*this]` / weak_ptr.
**Q:** What is a view? — **A:** Lazy, non-owning, O(1)-copy composable range adaptor.
**Q:** `std::ranges::sort(v)` vs classic? — **A:** Whole range, no begin/end pair, projections.
**Q:** How can an infinite range work? — **A:** Laziness: `take` pulls only what's consumed.
**Q:** What is a projection? — **A:** Callable applied before comparison (`sort(v, {}, &T::field)`).
**Q:** Ranges dangling protection? — **A:** Algorithms return `std::ranges::dangling` for temporaries.
**Q:** Biggest hidden performance factor? — **A:** Cache locality (contiguous beats node 10–50×).
**Q:** The default container? — **A:** `vector`.

---

## 5. Common Mistakes (Week-wide)

- **Dereferencing `end()`** — it's a sentinel → UB.
- **Using an invalidated iterator** after `vector` growth/`erase`, `unordered` rehash, etc. — the #1 STL crash.
- **`std::sort` on `list`/`set`** — not random-access; use `list::sort` / already sorted.
- **`erase` in a loop then `++it`** — use `it = c.erase(it);` or `erase_if`.
- **Holding a pointer/iterator across `push_back`** without `reserve` — dangling after reallocation.
- **`reserve` expected to change `size`** — it changes capacity only.
- **Forgetting `noexcept` on move ctor** — vector growth silently copies.
- **`vector<bool>` giving `bool&`** — it returns a proxy; breaks generic code.
- **`m[k]` to check existence** — it inserts a default; use `find`/`contains`.
- **`m.at(k)` expecting a default** — it throws.
- **Assuming `unordered_map` iteration is sorted/stable** — unspecified; changes on rehash.
- **Custom unordered key with inconsistent hash/equality** — equal keys must hash equal.
- **Comparator using `<=`** — not a strict weak ordering → UB in `sort`/`set`.
- **`pop()` expected to return the element** — returns `void`; use `top()`/`front()` first.
- **Expecting `priority_queue` to be a min-heap** — it's max by default; use `std::greater`.
- **`remove`/`unique` expected to resize** — they compact; follow with `erase`.
- **`unique` without sorting first** — only removes consecutive duplicates.
- **`binary_search`/`lower_bound` on an unsorted range** — wrong/UB.
- **`accumulate(..., 0)` over doubles** — truncates; use `0.0`.
- **Writing past an output range** in `copy`/`transform` — use `back_inserter`.
- **Dangling lambda capture** (`[&]`/`this` escaping scope) — capture by value / `[*this]`.
- **Overusing `std::function` in hot loops** — use `auto`/templates.
- **Storing a view over a temporary** — dangles; materialize or keep source alive.
- **Trying to `sort` a `filter_view`** — not random-access; materialize first.
- **Choosing `list` for "fast insertion"** ignoring traversal + cache — `vector` usually wins.
- **Benchmarking in debug mode** — always `-O2`.

---

## 6. Top 50 Interview Questions (with brief answers)

1. **What is the STL and its parts?** Containers, iterators, algorithms, function objects, allocators — glued by iterators (N+M design).
2. **Name the iterator categories.** input, output, forward, bidirectional, random-access, contiguous (C++20); each adds capability.
3. **Why can't you `std::sort` a `std::list`?** `sort` needs random-access iterators; `list` is bidirectional. Use `list::sort`.
4. **What does `end()` point to?** One-past-last sentinel; never dereference; enables `[begin,end)` and "not found."
5. **How is `std::distance` O(1) for vector but O(n) for list?** iterator_traits + tag dispatch selects the impl by `iterator_category`.
6. **vector vs list — when each?** Default `vector` (cache locality); `list` only for O(1) splice or guaranteed iterator/reference stability with iterator in hand.
7. **Why is `push_back` amortized O(1)?** Geometric growth → total ≈2n moves over n appends.
8. **`reserve` vs `resize`?** capacity vs size; `reserve` prevents reallocation/invalidation during fill.
9. **When are vector iterators invalidated?** On reallocation (all), and at/after the modification point for insert/erase.
10. **How does `deque` get O(1) at both ends and O(1) index without contiguity?** Fixed-size blocks indexed by a map array.
11. **`emplace_back` vs `push_back`?** In-place construction from args vs temporary + move.
12. **Why mark move constructors `noexcept`?** Vector growth moves only if `noexcept`, else copies.
13. **What's wrong with `vector<bool>`?** Bit-packed proxy; no real `bool&`/`data()`; breaks generic code.
14. **How do you remove all elements equal to X from a vector?** erase–remove idiom / `std::erase(v,X)`.
15. **map vs unordered_map?** map = RB-tree, O(log n), sorted + range queries + worst-case guarantee; unordered_map = hash, avg O(1), no order, worst O(n).
16. **How does unordered_map achieve O(1)? Worst case?** Hash→bucket→compare; worst O(n) on collisions/bad hash.
17. **What is load factor and rehashing?** load = size/buckets; exceeding max_load_factor grows buckets and redistributes (O(n)).
18. **What does `m[key]` do if the key is missing?** Inserts a default-constructed element; use `find`/`contains` to test presence.
19. **`insert` vs `insert_or_assign` vs `try_emplace`?** keep-old vs overwrite vs no-value-construct-if-present.
20. **Custom key for unordered_map — what's needed?** A hash functor + `operator==`, with equal keys hashing equal; make hash `noexcept`.
21. **Custom key for map — what's needed?** A strict weak ordering (`operator<` or comparator).
22. **Iterator invalidation for unordered_map?** Rehash invalidates iterators; references/pointers survive.
23. **How to get all keys in a range [a,b]?** `lower_bound`/`upper_bound` on `map` (impossible on `unordered_map`).
24. **What's a container adaptor?** A wrapper restricting an underlying container's interface: stack/queue/priority_queue.
25. **Default underlying containers?** stack/queue = deque; priority_queue = vector.
26. **Why does `pop()` return void?** Exception safety; split into `top()`/`front()` (peek) + `pop()` (remove).
27. **Is priority_queue a min- or max-heap?** Max by default; `std::greater` for min.
28. **Why can't queue use vector?** No `pop_front`.
29. **How do you implement Dijkstra without decrease-key?** Lazy deletion: push new entries, skip stale on pop.
30. **Does `std::remove` remove elements?** No; it compacts and returns the new end; follow with `erase`.
31. **`sort` vs `stable_sort` vs `partial_sort` vs `nth_element`?** full/unstable vs stable vs top-k-sorted (O(n log k)) vs single-position (O(n)).
32. **How does `std::sort` guarantee O(n log n)?** Introsort: quicksort + heapsort fallback + insertion sort.
33. **Count occurrences in a sorted range efficiently?** `upper_bound - lower_bound`, O(log n).
34. **`accumulate` vs `reduce`?** Sequential/ordered (any op) vs reorderable/parallel (associative+commutative).
35. **Why did my `accumulate` truncate?** Init value's type is the accumulator type; use `0.0`.
36. **What is a lambda under the hood?** A compiler-generated closure class with `operator()`; captures become members.
37. **Capture by value vs reference — when does each dangle?** Value = snapshot (safe); reference/`this` = live link, dangles if lambda outlives source.
38. **What does `[=]` capture in a member function?** `this` (not member copies) — can dangle.
39. **What is `std::function` and its cost?** Type erasure holding any matching callable; indirect call + possible heap alloc; not inlinable.
40. **function pointer vs lambda vs `std::function`?** capture ability / type / inlinability / overhead trade-offs.
41. **What does `mutable` do?** Lets `operator()` modify by-value captures.
42. **`std::bind` vs lambda?** Prefer lambdas (clarity, inlining, move-capture).
43. **What do ranges add over classic algorithms?** Whole-range calls, projections, lazy composable views, concept errors, dangling protection.
44. **What is a view?** Lazy, non-owning, O(1)-copy composable range adaptor.
45. **Explain lazy evaluation in `filter | transform | take`.** Single fused pass, no temp containers, short-circuits.
46. **How can an infinite range work?** Laziness computes only consumed elements; `iota(1) | take(n)`.
47. **What is a projection?** A callable applied before comparison (`sort(v, {}, &T::field)`).
48. **How do ranges prevent use-after-free?** Algorithms return `std::ranges::dangling` for non-borrowed temporaries (compile error).
49. **Why do two O(n) operations differ in speed?** Constant factors and cache locality (contiguous vs pointer-chasing).
50. **What's the deciding factor among Big-O ties?** Constants + cache locality; measure at -O2. Default to `vector`.

---

## 7. Top Coding Questions

> Full solutions are within Ch 22–29 exercise answer keys; here are the canonical problems and one-line approaches.

1. **Word frequency count** — `unordered_map<string,int>`; `++m[word]`; sort for ordered output.
2. **Two-sum** — `unordered_map` of value→index; O(n).
3. **LRU cache (get/put O(1))** — `list<pair<K,V>>` (recency) + `unordered_map<K, list::iterator>`; `splice` to front. (Ch 53 full.)
4. **Top-K largest** — size-K min-heap (`priority_queue<int, vector<int>, greater<>>`), O(n log k); or `partial_sort`/`nth_element`.
5. **Running median** — two heaps (max-heap low half + min-heap high half); O(log n)/insert.
6. **Merge k sorted lists** — min-heap of `(value, list_idx, elem_idx)`; O(N log k).
7. **Balanced parentheses** — `stack<char>`; match on close.
8. **BFS shortest path (unweighted)** — `queue`; distance array.
9. **Dedup + sort** — `sort` then `unique` + `erase`, or `set`.
10. **Anagram groups** — `unordered_map<sorted_string, vector<string>>`.
11. **Remove elements by predicate** — erase–remove / `std::erase_if`.
12. **Count occurrences in sorted array** — `upper_bound - lower_bound`.
13. **Median of array without full sort** — `nth_element`.
14. **Sliding-window maximum** — monotonic `deque` (O(n)) vs `priority_queue` (O(n log n)).
15. **Kth smallest** — `nth_element` (O(n)) or min-heap.
16. **Sort structs by field** — `std::ranges::sort(v, {}, &T::field)` (projection).
17. **Filter+map pipeline** — `v | views::filter | views::transform` (lazy) or `copy_if`+`transform`.
18. **Prefix sums / range-sum queries** — `partial_sum`; answer as `pre[j]-pre[i-1]`.
19. **MinStack (O(1) getMin)** — two stacks (values + running mins).
20. **Stack from two queues / queue from two stacks** — classic transfer trick.
21. **Set intersection of two lists** — sort both + `set_intersection` (O(n+m)), or `unordered_set`.
22. **Dot product** — `inner_product` / `transform_reduce`.
23. **Custom-priority scheduler** — `priority_queue<Task, vector<Task>, cmp>`.
24. **Memoized function** — lambda with init-captured `unordered_map` cache.
25. **First n primes (lazy)** — `iota(2) | filter(is_prime) | take(n)`.

---

## 8. Mock Interview — Week 4

> Simulated 45-minute SDE-II STL round. Try to answer aloud/on paper before reading the model answer. Time-box: warm-up 5 min, container design 15 min, complexity grill 10 min, coding 12 min, follow-ups 3 min.

### Part A — Warm-up (rapid fire, 5 min)

**Interviewer:** "Quick answers. (1) Default container? (2) `map` vs `unordered_map` in one line? (3) Why does `pop()` return void? (4) Is `priority_queue` min or max heap? (5) What does `m[k]` do if `k` is missing?"

**Model answer:**
1. `std::vector`.
2. `map` = ordered RB-tree O(log n) with range queries; `unordered_map` = hash, average O(1), no order.
3. Exception safety — peeking (`top`/`front`) is separate from removing (`pop`), so a throwing copy can't lose the element.
4. Max-heap by default; use `std::greater` for a min-heap.
5. It **inserts** a default-constructed element — so use `find`/`contains` to test presence.

### Part B — Container design (15 min)

**Interviewer:** "Design the data structures for an **autocomplete + recent-searches** service. You must: (a) look up completions for a prefix, (b) return them in sorted order, (c) track the 10 most recently searched terms, (d) O(1) check if a term was ever searched. Millions of terms. Justify complexity, memory, and invalidation."

**Model answer (structured):**
- **(a)+(b) Prefix lookup returning sorted completions:** a **`std::map<std::string, Meta>`** (or a trie — Ch 50 — for true prefix search). With `map`, `lower_bound(prefix)` gives the first candidate; iterate while keys start with `prefix`. This gives **O(log n)** to locate + **O(k)** to emit k sorted completions, and results are **already sorted** (free). `unordered_map` can't do prefix ranges. *(If prefix latency dominates, a trie is better: O(prefix length) per lookup.)*
- **(d) O(1) "ever searched":** a **`std::unordered_set<std::string>`** — average **O(1)** membership; `reserve` to the expected term count to avoid rehashes. (If the `map` already stores every term, membership can also be O(log n) there; the unordered_set is the O(1) path.)
- **(c) 10 most recent:** an **LRU structure** — a **`std::list<std::string>`** (front = most recent) plus a **`std::unordered_map<std::string, list::iterator>`**. On each search: if present, `splice` its node to the front (O(1)); else `push_front` and, if size > 10, `pop_back` (evict). All **O(1)**.
- **Memory:** `unordered_set`/`unordered_map` are node-based (~16–24 B/elem overhead) but give O(1); the `map`/trie carries the sorted index; the recent-list is tiny (≤10). For millions of terms, `reserve` the hash structures and consider a **flat/`absl` hash set** for cache locality.
- **Invalidation:** `list` iterators stay valid across splices (safe to store in the map). `unordered_*` iterators die on rehash but the **stored references** (and the `list::iterator`s I keep) survive — so my design holds `list` iterators, not `unordered` iterators, which is safe.
- **Worst-case note:** if terms are untrusted, `unordered_*` risks O(n) hash-flooding; I'd use a hardened hash or fall back to `map` for the membership check to bound latency.

**What scores:** naming the exact containers, tying each requirement to a structure, quantifying complexity, addressing memory/invalidation/worst-case, and noting the trie alternative.

### Part C — Complexity grill (10 min)

**Interviewer:** "Complexity, fast: (1) `vector` middle insert; (2) `list` splice; (3) `unordered_map` find worst case; (4) `nth_element`; (5) `lower_bound` on a sorted `vector`; (6) `priority_queue` push; (7) building a heap from n elements; (8) `std::sort` worst case; (9) counting a value in a sorted range; (10) why is summing a `vector` faster than a `list` if both are O(n)?"

**Model answer:**
1. O(n) (shift following elements).
2. O(1) (pointer relink).
3. O(n) (all keys collide / bad hash).
4. O(n) average.
5. O(log n).
6. O(log n) (sift up).
7. O(n) (`make_heap`).
8. O(n log n) (introsort's heapsort fallback).
9. O(log n) via `upper_bound - lower_bound`.
10. **Cache locality** — `vector` is contiguous (cache hits, prefetching); `list` chases scattered node pointers (cache misses ~100–300 cycles each), so ~10–50× slower despite equal Big-O.

### Part D — Coding (12 min)

**Interviewer:** "Write a function `topKFrequent(words, k)` returning the k most frequent words, ties broken alphabetically. State complexity."

**Model answer:**

```cpp
#include <vector>
#include <string>
#include <unordered_map>
#include <queue>
#include <algorithm>

std::vector<std::string>
topKFrequent(const std::vector<std::string>& words, int k) {
    // 1) Count frequencies: O(n) average.
    std::unordered_map<std::string,int> freq;
    freq.reserve(words.size());
    for (const auto& w : words) ++freq[w];

    // 2) Order: more frequent first; ties → alphabetically smaller first.
    //    Use a min-heap of size k so we keep the k "best".
    //    Comparator makes the WORST candidate sit on top for eviction.
    auto worse = [](const std::pair<std::string,int>& a,
                    const std::pair<std::string,int>& b) {
        if (a.second != b.second) return a.second > b.second;   // higher freq is "better"
        return a.first < b.first;                                // alpha smaller is "better"
    };
    std::priority_queue<std::pair<std::string,int>,
                        std::vector<std::pair<std::string,int>>,
                        decltype(worse)> heap(worse);

    for (const auto& kv : freq) {                                // O(n log k)
        heap.push(kv);
        if (static_cast<int>(heap.size()) > k) heap.pop();       // drop the worst
    }

    // 3) Extract; heap gives worst→best, so reverse into result. O(k log k)
    std::vector<std::string> result(heap.size());
    for (int i = static_cast<int>(heap.size()) - 1; i >= 0; --i) {
        result[i] = heap.top().first;
        heap.pop();
    }
    return result;
}
```

**Complexity:** counting O(n) average; heap maintenance O(n log k); extraction O(k log k). **Total O(n log k)**, memory O(n) for the map + O(k) for the heap. *(Alternative: put all into a `vector` and `nth_element`/`partial_sort` by the same comparator — O(n log k) or O(n) selection then O(k log k) sort.)*

**Interviewer follow-up:** "Why a size-k heap instead of sorting everything?" — Sorting all m distinct words is O(m log m); a size-k heap is O(m log k), better when k ≪ m, and uses only O(k) extra space.

### Part E — Follow-ups (3 min)

**Interviewer:** "Two rapid ones. (1) In your `topKFrequent`, you used `unordered_map`; the input is untrusted user text — any concern? (2) You stored `list` iterators in a map for the LRU — is that safe across insertions?"

**Model answer:**
1. Yes — untrusted keys risk **hash-flooding** (adversarial keys colliding → O(n) per op → DoS). Mitigate with a randomized/hardened hash or bound worst case; the counting is still correct, just potentially slow. For strict latency I'd consider a `map` or a salted hash.
2. Safe. **`std::list` iterators remain valid** across insertions and across erasures of *other* elements (only the erased node's iterator dies). That stability is exactly why `list` (not `vector`) is the right backbone for an LRU with stored iterators.

**Scoring rubric (what the interviewer marks):**
- Correct container choices with justification (not just "use a map").
- Accurate complexity, including amortized/worst-case distinctions.
- Awareness of **cache locality**, **invalidation**, and **worst-case/security**.
- Clean, compiling code using the right algorithm (heap/`nth_element`) for top-k.
- Mentioning alternatives (trie, flat hash map, `nth_element`) shows depth.

---

*End of Week 4 Revision. Back to [Week 4 Overview](README.md) · Next week: [Week 5 — Templates & Modern C++](../week-05-templates-modern/README.md).*
