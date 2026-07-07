# Appendix D — Cheat Sheets

> **How to use this appendix.** Dense, exam-ready reference cards for the last-minute review before an SDE-II C++ interview: complexity tables, STL quick-references, keyword/specifier tables, ASCII memory diagrams, a casting decision guide, and the Rule of 0/3/5. Everything is presented as tables and diagrams — no fluff. All code is valid C++17/20 (`g++ -std=c++20 -Wall -Wextra -Wpedantic`).

## Table of Contents

1. [Complexity Cheat Sheet](#1-complexity-cheat-sheet)
2. [STL Quick-Reference Tables](#2-stl-quick-reference-tables)
3. [Keyword & Specifier Tables](#3-keyword--specifier-tables)
4. [Memory Diagrams (ASCII)](#4-memory-diagrams-ascii)
5. [Casting Cheat Sheet](#5-casting-cheat-sheet)
6. [Rule of 0/3/5 & Special Member Functions](#6-rule-of-035--special-member-functions)

---

## 1. Complexity Cheat Sheet

### 1.1 Big-O growth classes

| Class | Name | n=10 | n=1,000 | n=10⁶ | Typical operation |
|-------|------|:----:|:-------:|:-----:|-------------------|
| **O(1)** | Constant | 1 | 1 | 1 | Hash lookup, array index, `push_back` (amortized) |
| **O(log n)** | Logarithmic | ~3 | ~10 | ~20 | Binary search, balanced-BST insert/find, heap push/pop |
| **O(n)** | Linear | 10 | 10³ | 10⁶ | Single pass, `std::find`, `std::accumulate` |
| **O(n log n)** | Linearithmic | ~33 | ~10⁴ | ~2×10⁷ | `std::sort`, mergesort, heapsort, building a heap by insert |
| **O(n²)** | Quadratic | 100 | 10⁶ | 10¹² | Nested loops, bubble/insertion/selection sort |
| **O(2ⁿ)** | Exponential | 1,024 | ~10³⁰¹ | ✗ | Subset enumeration, naïve recursive Fibonacci |
| **O(n!)** | Factorial | 3.6M | ✗ | ✗ | Permutation enumeration, brute-force TSP |

> **Rule of thumb (1s ≈ 10⁸ simple ops):** n≤10 → O(n!) ok · n≤20 → O(2ⁿ) ok · n≤500 → O(n³) ok · n≤5,000 → O(n²) ok · n≤10⁶ → O(n log n) ok · n≤10⁸ → O(n) ok.

### 1.2 STL container operation complexities

Legend: **A** = amortized, **avg** = average, **wc** = worst case. `n` = element count.

| Container | Random access | Insert front | Insert back | Insert middle | Erase | Find / lookup | Notes |
|-----------|:-------------:|:------------:|:-----------:|:-------------:|:-----:|:-------------:|-------|
| `vector` | O(1) | O(n) | **O(1) A** | O(n) | O(n) | O(n) (O(log n) if sorted) | Contiguous; realloc on grow |
| `deque` | O(1) | **O(1) A** | **O(1) A** | O(n) | O(n) | O(n) | Segmented; refs stable, iters not |
| `list` | ✗ | O(1) | O(1) | O(1)* | O(1)* | O(n) | Doubly linked; `*`given iterator |
| `forward_list` | ✗ | O(1) | ✗ (no back) | O(1)* | O(1)* | O(n) | Singly linked; `insert_after` |
| `array<T,N>` | O(1) | ✗ | ✗ | ✗ | ✗ | O(n) | Fixed size, stack/inline |
| `string` | O(1) | O(n) | **O(1) A** | O(n) | O(n) | O(n·m) `find` | Contiguous like vector; SSO |
| `set` / `map` | ✗ | O(log n) | O(log n) | O(log n) | O(log n) | O(log n) | RB-tree, ordered |
| `multiset` / `multimap` | ✗ | O(log n) | O(log n) | O(log n) | O(log n) | O(log n) | Duplicates allowed |
| `unordered_set/map` | ✗ | O(1) avg / O(n) wc | O(1) avg / O(n) wc | O(1) avg / O(n) wc | O(1) avg / O(n) wc | **O(1) avg / O(n) wc** | Hash; wc on collisions/rehash |
| `stack` | ✗ | ✗ | **O(1) A** (`push`) | ✗ | **O(1)** (`pop`) | ✗ | Adapter (deque default) |
| `queue` | ✗ | ✗ (`pop` front) | **O(1) A** (`push`) | ✗ | O(1) (`pop`) | ✗ | Adapter (deque default) |
| `priority_queue` | top O(1) | — | O(log n) (`push`) | — | O(log n) (`pop`) | ✗ | Binary heap over vector |
| `bitset<N>` | O(1) | ✗ | ✗ | ✗ | ✗ | `count` O(N/word) | Fixed compile-time size |

\* `list`/`forward_list` insert & erase are O(1) **given the position iterator**; finding that position is O(n).

### 1.3 `<algorithm>` / `<numeric>` complexities

| Algorithm | Complexity | Requires sorted? | Notes |
|-----------|:----------:|:----------------:|-------|
| `sort` | O(n log n) | no | Introsort; not stable |
| `stable_sort` | O(n log n) or O(n log²n) if low memory | no | Preserves equal-element order |
| `partial_sort` | O(n log k) | no | Smallest `k` sorted at front |
| `nth_element` | O(n) avg | no | Quickselect; nth in place |
| `lower_bound` / `upper_bound` | O(log n) | **yes** | Binary search on sorted range |
| `binary_search` | O(log n) | **yes** | Returns bool |
| `equal_range` | O(log n) | **yes** | Pair of bounds |
| `find` / `find_if` | O(n) | no | Linear scan |
| `accumulate` / `reduce` | O(n) | no | `reduce` may parallelize/reorder |
| `unique` | O(n) | consecutive dups | Removes adjacent duplicates |
| `rotate` | O(n) | no | Rotates about a pivot |
| `make_heap` | O(n) | no | Floyd build-heap |
| `push_heap` | O(log n) | heap invariant | Sift up |
| `pop_heap` | O(log n) | heap invariant | Sift down, moves max to end |

### 1.4 Classic data-structure operation complexities

| Structure | Access / Search | Insert | Delete | Space | Notes |
|-----------|:---------------:|:------:|:------:|:-----:|-------|
| Dynamic array | O(1) / O(n) | **O(1) A** end | O(n) | O(n) | Doubling growth |
| Singly linked list | O(n) | O(1) head | O(1)* | O(n) | 1 pointer/node |
| Doubly linked list | O(n) | O(1) | O(1)* | O(n) | 2 pointers/node |
| Hash table | — / O(1) avg, O(n) wc | O(1) avg | O(1) avg | O(n) | Load-factor rehash |
| BST (unbalanced) | O(n) wc / O(log n) avg | O(n) wc | O(n) wc | O(n) | Degenerates to list |
| Balanced BST (RB/AVL) | O(log n) | O(log n) | O(log n) | O(n) | Guaranteed height |
| Binary heap | top O(1) / O(n) search | O(log n) | O(log n) | O(n) | Array-backed |
| Trie | O(L) | O(L) | O(L) | O(Σ·N·L) | `L`=key length, `Σ`=alphabet |
| Segment tree | O(log n) query | O(log n) | O(log n) | O(n) | Range query/update |
| Fenwick / BIT | O(log n) prefix | O(log n) | O(log n) | O(n) | Prefix sums, small constant |
| Union-Find (path compression + union by rank) | O(α(n)) ≈ O(1) | O(α(n)) | — | O(n) | α = inverse Ackermann |
| B-tree (order m) | O(log n) | O(log n) | O(log n) | O(n) | Disk-friendly, high fan-out |

\* O(1) delete given a pointer to the node (for singly linked, given the predecessor).

### 1.5 Algorithm / paradigm complexities

Graph: `V` = vertices, `E` = edges. String: `n` = text, `m` = pattern.

| Algorithm | Time | Space | Notes |
|-----------|:----:|:-----:|-------|
| BFS | O(V + E) | O(V) | Unweighted shortest path |
| DFS | O(V + E) | O(V) | Recursion/stack |
| Dijkstra (binary heap) | O((V + E) log V) | O(V) | Non-negative weights |
| Bellman-Ford | O(V·E) | O(V) | Detects negative cycles |
| Floyd-Warshall | O(V³) | O(V²) | All-pairs shortest paths |
| Kruskal | O(E log E) | O(V) | MST via union-find |
| Prim (binary heap) | O((V + E) log V) | O(V) | MST |
| Topological sort | O(V + E) | O(V) | Kahn or DFS; DAG only |
| Binary search | O(log n) | O(1) | Sorted input |
| Quicksort | O(n log n) avg / O(n²) wc | O(log n) | In place, not stable |
| Mergesort | O(n log n) | O(n) | Stable |
| Heapsort | O(n log n) | O(1) | In place, not stable |
| Counting sort | O(n + k) | O(k) | `k` = value range |
| Radix sort | O(d·(n + k)) | O(n + k) | `d` = digits |
| KMP | O(n + m) | O(m) | Prefix-function preprocessing |

### 1.6 Amortized analysis note (`vector::push_back`)

`std::vector` grows by a constant factor (typically ×1.5 or ×2). A single `push_back` that triggers reallocation copies/moves all `n` elements → O(n) **worst case**. But because capacity doubles, reallocations become geometrically rarer: across `n` insertions the total copy work is `1 + 2 + 4 + … + n < 2n`, i.e. **O(n) total ⇒ O(1) amortized** per `push_back`. The occasional expensive operation is "paid for" by the many cheap ones (aggregate/banker's method). Reserve up front (`v.reserve(n)`) to eliminate reallocations entirely and keep iterators/pointers valid.

---

## 2. STL Quick-Reference Tables

### 2.1 Containers overview

| Container | Header | Underlying structure | Ordered? | Key properties | When to use |
|-----------|--------|----------------------|:--------:|----------------|-------------|
| `array` | `<array>` | Fixed C array | insertion | Stack-allocated, size in type | Fixed known size, no alloc |
| `vector` | `<vector>` | Dynamic array | insertion | Contiguous, cache-friendly | Default sequence container |
| `deque` | `<deque>` | Chunked arrays | insertion | Fast push front/back | FIFO/double-ended growth |
| `list` | `<list>` | Doubly linked | insertion | O(1) splice, stable iters | Frequent middle insert/erase |
| `forward_list` | `<forward_list>` | Singly linked | insertion | Minimal overhead | Memory-tight linked list |
| `set` / `map` | `<set>`/`<map>` | Red-black tree | **sorted** | Unique keys, O(log n) | Ordered keys, range queries |
| `multiset`/`multimap` | `<set>`/`<map>` | Red-black tree | **sorted** | Duplicate keys | Ordered with duplicates |
| `unordered_set`/`map` | `<unordered_set>`/`<unordered_map>` | Hash table | no | O(1) avg lookup | Fast membership, no order |
| `stack` | `<stack>` | Adapter (deque) | LIFO | `push`/`pop`/`top` | LIFO discipline |
| `queue` | `<queue>` | Adapter (deque) | FIFO | `push`/`pop`/`front` | FIFO discipline |
| `priority_queue` | `<queue>` | Adapter (heap/vector) | by priority | Max-heap default | Get max/min repeatedly |
| `string` | `<string>` | Dynamic char array | insertion | SSO, contiguous | Text |
| `bitset` | `<bitset>` | Bit-packed words | index | Compile-time size | Fixed flag sets, bit ops |

### 2.2 Iterator categories

| Category | Capabilities | C++20 concept | Containers | Example ops |
|----------|--------------|---------------|-----------|-------------|
| Input | Read, single-pass, `++` | `std::input_iterator` | `istream_iterator` | `*it`, `++it`, `==` |
| Output | Write, single-pass, `++` | `std::output_iterator` | `back_insert_iterator`, `ostream_iterator` | `*it = x`, `++it` |
| Forward | Read/write, multi-pass, `++` | `std::forward_iterator` | `forward_list`, `unordered_*` | above + reusable |
| Bidirectional | `++` and `--` | `std::bidirectional_iterator` | `list`, `set`, `map` | `--it` |
| Random access | `+ n`, `-`, `[]`, `<` | `std::random_access_iterator` | `vector`, `deque`, `array`, `string` | `it + 5`, `it[3]`, `b - a` |
| Contiguous | Elements in contiguous memory | `std::contiguous_iterator` | `vector`, `array`, `string`, `span` | `std::to_address(it)` |

> Hierarchy (each refines the one above): Input/Output → Forward → Bidirectional → Random access → Contiguous.

### 2.3 Common algorithms (`<algorithm>`, `<numeric>`)

| Algorithm | Signature (simplified) | Description | Complexity |
|-----------|------------------------|-------------|:----------:|
| `for_each` | `(first,last,f)` | Apply `f` to each element | O(n) |
| `find` | `(first,last,val)` | First element == `val` | O(n) |
| `find_if` | `(first,last,pred)` | First element matching `pred` | O(n) |
| `count` | `(first,last,val)` | Count of elements == `val` | O(n) |
| `accumulate` | `(first,last,init[,op])` | Left fold sum/reduce (ordered) | O(n) |
| `reduce` | `(first,last,init[,op])` | Fold; may reorder/parallelize | O(n) |
| `transform` | `(first,last,out,f)` | Map `f` into output | O(n) |
| `copy` | `(first,last,out)` | Copy range | O(n) |
| `copy_if` | `(first,last,out,pred)` | Copy matching elements | O(n) |
| `remove` | `(first,last,val)` | Shift out `val`; returns new end | O(n) |
| `remove_if` | `(first,last,pred)` | Shift out matches; new end | O(n) |
| `erase` / `erase_if` | `(cont,val)` / `(cont,pred)` | C++20 container uniform erase | O(n) |
| `unique` | `(first,last)` | Drop consecutive duplicates | O(n) |
| `sort` | `(first,last[,cmp])` | Sort (introsort) | O(n log n) |
| `stable_sort` | `(first,last[,cmp])` | Stable sort | O(n log n) |
| `partial_sort` | `(first,mid,last)` | Smallest `mid-first` sorted | O(n log k) |
| `nth_element` | `(first,nth,last)` | `nth` in sorted position | O(n) avg |
| `lower_bound` | `(first,last,val)` | First `≥ val` (sorted) | O(log n) |
| `upper_bound` | `(first,last,val)` | First `> val` (sorted) | O(log n) |
| `binary_search` | `(first,last,val)` | Membership test (sorted) | O(log n) |
| `equal_range` | `(first,last,val)` | `[lower,upper)` (sorted) | O(log n) |
| `min_element` | `(first,last)` | Iterator to min | O(n) |
| `max_element` | `(first,last)` | Iterator to max | O(n) |
| `minmax_element` | `(first,last)` | Pair {min,max} | O(n) |
| `partition` | `(first,last,pred)` | True's before false's | O(n) |
| `stable_partition` | `(first,last,pred)` | As above, order preserved | O(n log n) |
| `rotate` | `(first,mid,last)` | Rotate so `mid` is new first | O(n) |
| `reverse` | `(first,last)` | Reverse in place | O(n) |
| `next_permutation` | `(first,last)` | Next lexicographic permutation | O(n) |
| `all_of`/`any_of`/`none_of` | `(first,last,pred)` | Quantifiers | O(n) |
| `make_heap` | `(first,last)` | Build max-heap | O(n) |
| `push_heap` | `(first,last)` | Add last element to heap | O(log n) |
| `pop_heap` | `(first,last)` | Move max to `last-1` | O(log n) |
| `merge` | `(a,b,c,d,out)` | Merge two sorted ranges | O(n) |
| `set_intersection` | `(a,b,c,d,out)` | Sorted intersection | O(n) |
| `set_union` | `(a,b,c,d,out)` | Sorted union | O(n) |
| `inclusive_scan` | `(first,last,out)` | Prefix sums (incl. self) | O(n) |
| `exclusive_scan` | `(first,last,out,init)` | Prefix sums (excl. self) | O(n) |
| `iota` | `(first,last,val)` | Fill with `val, val+1, …` | O(n) |

### 2.4 Member-function quick reference

**`std::vector<T>`**

| Method | Effect | Complexity |
|--------|--------|:----------:|
| `push_back(x)` / `emplace_back(args)` | Append | O(1) A |
| `pop_back()` | Remove last | O(1) |
| `insert(pos,x)` | Insert before `pos` | O(n) |
| `erase(pos)` / `erase(first,last)` | Remove | O(n) |
| `at(i)` / `operator[](i)` | Access (bounds-checked / not) | O(1) |
| `front()` / `back()` | Ends | O(1) |
| `size()` / `capacity()` | Counts | O(1) |
| `reserve(n)` / `shrink_to_fit()` | Capacity control | O(n) |
| `clear()` / `data()` | Empty / raw pointer | O(n) / O(1) |

**`std::map<K,V>`**

| Method | Effect | Complexity |
|--------|--------|:----------:|
| `operator[](k)` | Access; **inserts default if absent** | O(log n) |
| `at(k)` | Access; throws if absent | O(log n) |
| `insert({k,v})` / `emplace(k,v)` | Insert if key new | O(log n) |
| `insert_or_assign(k,v)` | Upsert (C++17) | O(log n) |
| `try_emplace(k,args)` | Insert if new, no arg eval otherwise | O(log n) |
| `find(k)` / `count(k)` / `contains(k)` | Lookup (C++20 `contains`) | O(log n) |
| `erase(k)` | Remove key | O(log n) |
| `lower_bound(k)` / `upper_bound(k)` | Ordered navigation | O(log n) |

**`std::unordered_map<K,V>`**

| Method | Effect | Complexity |
|--------|--------|:----------:|
| `operator[]` / `at` | Access (insert default / throw) | O(1) avg |
| `insert` / `emplace` / `try_emplace` | Insert | O(1) avg |
| `find` / `count` / `contains` | Lookup | O(1) avg |
| `erase(k)` | Remove | O(1) avg |
| `bucket_count()` / `load_factor()` | Bucket stats | O(1) |
| `rehash(n)` / `reserve(n)` | Resize bucket array | O(n) |

**`std::string`**

| Method | Effect | Complexity |
|--------|--------|:----------:|
| `size()` / `length()` / `empty()` | Length | O(1) |
| `operator[]` / `at` | Char access | O(1) |
| `append` / `operator+=` / `push_back` | Grow | O(1) A |
| `substr(pos,len)` | Copy sub-range | O(len) |
| `find` / `rfind` / `find_first_of` | Search | O(n·m) |
| `compare` | Lexicographic compare | O(n) |
| `c_str()` / `data()` | Null-terminated buffer | O(1) |
| `replace` / `insert` / `erase` | Modify | O(n) |
| `stoi`/`stol`/`stod` (free fns) | Parse number | O(n) |

---

## 3. Keyword & Specifier Tables

### 3.1 Keywords & specifiers

| Keyword / Specifier | Meaning | Tiny example |
|---------------------|---------|--------------|
| `const` | Immutable binding / read-only | `const int x = 5;` |
| `constexpr` | Usable in constant expressions; evaluated at compile time when possible | `constexpr int sq(int n){return n*n;}` |
| `consteval` | **Immediate** function — must evaluate at compile time (C++20) | `consteval int id(int n){return n;}` |
| `constinit` | Guarantees static/thread-storage init at compile time (no dynamic init), still mutable (C++20) | `constinit int g = f();` |
| `static` (namespace) | Internal linkage (file-local) | `static int counter;` |
| `static` (local) | Single instance, lifetime = program | `void f(){ static int n=0; ++n; }` |
| `static` (member) | Shared across all instances | `struct S{ static int count; };` |
| `mutable` | Member modifiable even in `const` object / lambda | `mutable std::mutex m;` |
| `volatile` | Value may change outside program flow; no caching | `volatile int* reg;` |
| `explicit` | Prevent implicit conversion / copy-init | `explicit Widget(int);` |
| `virtual` | Enable dynamic dispatch | `virtual void draw();` |
| `override` | Assert function overrides a virtual (checked) | `void draw() override;` |
| `final` | Forbid further overriding / derivation | `void draw() final;` / `class S final{};` |
| `noexcept` | Promise not to throw; enables optimizations | `void f() noexcept;` |
| `inline` | Permit multiple definitions; hint to inline | `inline int add(int a,int b){return a+b;}` |
| `extern` | Declares external linkage / defined elsewhere | `extern int g;` |
| `thread_local` | One instance per thread | `thread_local int tls;` |
| `friend` | Grant access to private members | `friend class Builder;` |
| `using` | Alias / bring name into scope | `using Vec = std::vector<int>;` |
| `typename` | Name a type (esp. dependent) | `typename T::value_type v;` |
| `decltype` | Deduce the type of an expression | `decltype(x+y) z;` |
| `auto` | Deduce type from initializer | `auto it = v.begin();` |
| `default` | Request compiler-generated definition | `S() = default;` |
| `delete` | Forbid a function | `S(const S&) = delete;` |
| `new` | Allocate + construct on heap | `int* p = new int(5);` |
| `this` | Pointer to current object | `return *this;` |
| `nullptr` | Typed null pointer constant | `int* p = nullptr;` |
| `operator` | Declare operator overload / conversion | `bool operator<(const S&) const;` |
| `template` | Declare generic code | `template<class T> T max(T,T);` |
| `typedef` | Legacy type alias | `typedef unsigned long ulong;` |
| `register` | (Deprecated/removed C++17) storage hint | `register int i;` |
| `[[nodiscard]]` | Warn if return value ignored | `[[nodiscard]] bool ok();` |
| `[[maybe_unused]]` | Suppress unused warnings | `[[maybe_unused]] int dbg;` |
| `[[likely]]`/`[[unlikely]]` | Branch prediction hint (C++20) | `if (x) [[likely]] {...}` |
| `[[fallthrough]]` | Intentional `switch` fall-through | `case 1: f(); [[fallthrough]];` |
| `[[deprecated]]` | Mark API deprecated | `[[deprecated("use g()")]] void f();` |

### 3.2 `const` positions

| Form | Reads as | Meaning |
|------|----------|---------|
| `const T* p` | pointer to const T | Can't modify `*p`; can repoint `p` |
| `T* const p` | const pointer to T | Can modify `*p`; can't repoint `p` |
| `const T* const p` | const pointer to const T | Neither `*p` nor `p` modifiable |
| `R f() const;` | const member function | Won't modify `*this` (except `mutable`); callable on const objects |
| `const T& r` | reference to const T | Read-only alias; binds to temporaries/rvalues |

> Read pointer declarations **right-to-left**: `int * const p` → "`p` is a const pointer to int". The `const` binds to whatever is immediately to its left (or to the right if it's leftmost).

---

## 4. Memory Diagrams (ASCII)

### 4.1 Process memory layout

```
 High addresses
 ┌────────────────────────────────┐  0x7FFF... (top)
 │  command-line args & environ   │
 ├────────────────────────────────┤
 │            STACK               │  grows ↓ (toward lower addresses)
 │  (locals, params, return addr, │
 │   saved base pointers)         │
 │              │                 │
 │              ▼                 │
 │                                │
 │           (unmapped gap)       │
 │                                │
 │              ▲                 │
 │              │                 │
 │            HEAP                │  grows ↑ (toward higher addresses)
 │  (new / malloc dynamic alloc)  │
 ├────────────────────────────────┤
 │   BSS  (uninitialized globals, │  zero-filled at load
 │        static; e.g. int g;)    │
 ├────────────────────────────────┤
 │   DATA (initialized globals /  │  e.g. int g = 42;
 │         static)                │
 ├────────────────────────────────┤
 │   RODATA (string literals,     │  read-only
 │           const globals)       │
 ├────────────────────────────────┤
 │   TEXT (machine code)          │  read-only, executable
 └────────────────────────────────┘  0x0000... (bottom)
 Low addresses
```

### 4.2 Object layout & padding

```
struct Simple {                     Offsets (x86-64, alignof=8, sizeof=16)
    char  a;   // 1 byte            +0  : a
    int   b;   // 4 bytes           +1  : ─── 3 bytes padding ───
    double c;  // 8 bytes           +4  : b b b b
};                                  +8  : c c c c c c c c
                                    total 16 bytes (already 8-aligned)

struct Base { int x; };                     // sizeof 4
struct Derived : Base {                      // layout below
    char  c;
    double d;
};
  +0  : x x x x        (Base subobject)
  +4  : c              (Derived::c)
  +5  : ─ 3 bytes pad ─
  +8  : d d d d d d d d
  total = 16 bytes  (aligned to alignof(double)=8)
```

> Reorder members largest→smallest to minimize padding. Query with `sizeof`, `alignof`, and `offsetof`.

### 4.3 vtable / vptr layout

```
struct Base    { virtual void f(); virtual void g(); };
struct Derived : Base { void g() override; virtual void h(); };

  Derived object                 Derived vtable (array of fn ptrs)
  ┌──────────────┐   vptr ─────► ┌───────────────────────────────┐
  │ vptr         │──────────────►│ [0] &Base::f    (inherited)   │
  ├──────────────┤               │ [1] &Derived::g (overridden)  │
  │ Base members │               │ [2] &Derived::h (new virtual) │
  ├──────────────┤               └───────────────────────────────┘
  │ Derived mems │
  └──────────────┘
```

A virtual call `p->g()` = load `vptr` → index fixed slot `[1]` → indirect call. One vtable **per class**; each polymorphic object stores one `vptr` (typically first 8 bytes).

### 4.4 shared_ptr control block

```
  shared_ptr sp1 ─┐
  shared_ptr sp2 ─┼──► ┌─────────────────────────┐        ┌───────────────┐
                  │    │  Control Block          │  ─────►│ Managed object│
  weak_ptr   wp1 ─┘    │  strong count = 2       │        │   T { ... }   │
                       │  weak   count = 1        │        └───────────────┘
                       │  deleter / allocator     │
                       └─────────────────────────┘
  Managed object destroyed when strong→0.  Control block freed when strong==0 && weak==0.

  make_shared<T>(...)  → ONE allocation (control block + object contiguous):
       ┌───────────────────────────────────────────┐
       │ strong | weak | deleter │   T object       │   ← single block, cache-friendly
       └───────────────────────────────────────────┘
  shared_ptr<T>(new T) → TWO allocations (object, then control block separately):
       ┌───────────────┐        ┌───────────────┐
       │  T object     │        │ ctrl block    │
       └───────────────┘        └───────────────┘
```

> Trade-off: `make_shared` is one allocation (faster, better locality) but keeps the object's memory alive as long as any `weak_ptr` exists (object storage can't be freed independently of the control block).

### 4.5 Stack frame of a function call

```
int add(int a, int b) { int sum = a + b; return sum; }

  Higher addresses
  ┌───────────────────────────┐
  │  argument b               │  ← pushed by caller (per ABI/convention)
  │  argument a               │
  ├───────────────────────────┤
  │  return address           │  ← pushed by `call` instruction
  ├───────────────────────────┤
  │  saved base pointer (rbp) │  ← prologue: push rbp; mov rbp,rsp   ← rbp
  ├───────────────────────────┤
  │  local: sum               │  ← [rbp - offset]
  │  (other locals / spills)  │
  └───────────────────────────┘  ← rsp (stack top)
  Lower addresses   (stack grows downward ↓)
```

> On x86-64 SysV the first 6 integer args arrive in registers (`rdi,rsi,rdx,rcx,r8,r9`); the diagram shows the classic stack-passing model. Epilogue restores `rsp`/`rbp` and `ret` pops the return address.

---

## 5. Casting Cheat Sheet

| Cast | Purpose | Safe when | Unsafe / undefined when | Example |
|------|---------|-----------|-------------------------|---------|
| `static_cast<T>` | Well-defined conversions: numeric, up/down-cast (no runtime check), `void*`→`T*`, explicit-ctor | Types related by inheritance or convertible | Downcast to wrong dynamic type; casting away const | `static_cast<double>(i)` |
| `dynamic_cast<T>` | Safe polymorphic downcast/cross-cast with runtime check | Base has ≥1 virtual fn; RTTI on | Returns `nullptr` (pointers) or throws `bad_cast` (refs) on failure | `dynamic_cast<Derived*>(base)` |
| `const_cast<T>` | Add/remove `const`/`volatile` | Object was not originally const | Writing through it to a truly const object = UB | `const_cast<int&>(cref) = 5;` |
| `reinterpret_cast<T>` | Bit-level reinterpret: pointer↔integer, unrelated pointer types | Round-trips back to original type | Dereferencing as wrong type violates strict aliasing = UB | `reinterpret_cast<std::uintptr_t>(p)` |
| C-style `(T)x` | Legacy: tries `static`→`const`→`reinterpret` in turn | Never preferred in C++ | Silently does dangerous casts; unsearchable | `(int)3.14` |
| Functional `T(x)` / brace `T{x}` | Construct/convert; `T{x}` forbids narrowing | Explicit construction; `{}` catches narrowing | `T(x)` allows narrowing like C-cast | `int{3}`, `std::string("hi")` |

### 5.1 Cast decision flowchart

```
                     ┌─────────────────────────────┐
                     │   Need to convert a value?  │
                     └──────────────┬──────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            │                       │                        │
   Only add/remove const?   Related by inheritance?   Unrelated bits/ptr↔int?
            │                       │                        │
            ▼                       ▼                        ▼
     const_cast          ┌──── upcast? ────┐        reinterpret_cast
   (avoid mutating       │                 │        (rare; aliasing-aware)
    real const objs)   yes                no (downcast)
                         │                 │
                         ▼                 ▼
                    static_cast     Need runtime safety?
                    (implicit ok)     │           │
                                     yes          no
                                      │           │
                                      ▼           ▼
                                dynamic_cast   static_cast
                              (polymorphic,   (you KNOW the
                               checked)        dynamic type)

  Numeric / explicit-ctor conversion  ─────►  static_cast (or T{x} to reject narrowing)
  NEVER default to C-style (T)x — it silently escalates to reinterpret_cast.
```

---

## 6. Rule of 0/3/5 & Special Member Functions

### 6.1 The six special member functions

| # | Special member | Signature | Implicitly declared when… |
|---|----------------|-----------|---------------------------|
| 1 | Default constructor | `T();` | No other constructor is user-declared |
| 2 | Destructor | `~T();` | Not user-declared (defaulted `noexcept`) |
| 3 | Copy constructor | `T(const T&);` | No move ctor/assign user-declared |
| 4 | Copy assignment | `T& operator=(const T&);` | No move ctor/assign user-declared |
| 5 | Move constructor | `T(T&&) noexcept;` | No copy ctor/assign, copy-assign, dtor, or move-assign user-declared |
| 6 | Move assignment | `T& operator=(T&&) noexcept;` | No copy ctor/assign, copy-ctor, dtor, or move-ctor user-declared |

### 6.2 Rule of 0 / 3 / 5

| Rule | Statement | Use when |
|------|-----------|----------|
| **Rule of Zero** | Declare none of the 5; let RAII members (`vector`, `unique_ptr`, `string`) manage resources. | Preferred default — class owns no raw resource |
| **Rule of Three** | If you define **destructor, copy ctor, or copy assign**, define all three. | Pre-C++11 raw-resource ownership |
| **Rule of Five** | With move semantics: define **dtor, copy ctor, copy assign, move ctor, move assign** together (or `=default`/`=delete` them). | Class manages a raw resource and wants efficient moves |

**Rule of Zero** — the modern default:

```cpp
struct Widget {
    std::string name;
    std::vector<int> data;
    // No user-declared special members: all 6 are correct & efficient.
};
```

**Rule of Three** — pre-C++11 owning class:

```cpp
struct Buf {
    int* p; std::size_t n;
    explicit Buf(std::size_t n) : p(new int[n]), n(n) {}
    ~Buf() { delete[] p; }                                  // 1
    Buf(const Buf& o) : p(new int[o.n]), n(o.n) {           // 2
        std::copy(o.p, o.p + n, p);
    }
    Buf& operator=(const Buf& o) {                          // 3
        if (this != &o) { Buf tmp(o); std::swap(p,tmp.p); std::swap(n,tmp.n); }
        return *this;                                        // copy-and-swap
    }
};
```

**Rule of Five** — add moves for efficiency:

```cpp
struct Buf {
    int* p = nullptr; std::size_t n = 0;
    explicit Buf(std::size_t n) : p(new int[n]), n(n) {}
    ~Buf() { delete[] p; }                                  // 1
    Buf(const Buf& o) : p(new int[o.n]), n(o.n)             // 2
        { std::copy(o.p, o.p + n, p); }
    Buf& operator=(const Buf& o)                            // 3
        { Buf t(o); std::swap(p,t.p); std::swap(n,t.n); return *this; }
    Buf(Buf&& o) noexcept : p(o.p), n(o.n)                  // 4
        { o.p = nullptr; o.n = 0; }
    Buf& operator=(Buf&& o) noexcept {                      // 5
        if (this != &o) { delete[] p; p = o.p; n = o.n; o.p = nullptr; o.n = 0; }
        return *this;
    }
};
```

### 6.3 Implicitly-declared matrix

Rows = what **you declare**. Columns = whether the compiler still **implicitly generates** each member. `✔`=generated, `✗`=not declared, `⚠`=deprecated (still generated for backward compatibility), `—`=that's the one you declared.

| You declare ↓ | Default ctor | Destructor | Copy ctor | Copy assign | Move ctor | Move assign |
|---------------|:-----------:|:----------:|:---------:|:-----------:|:---------:|:-----------:|
| **Nothing** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Any constructor** | ✗ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Default ctor** | — | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Destructor** | ✔ | — | ⚠ | ⚠ | ✗ | ✗ |
| **Copy ctor** | ✗ | ✔ | — | ⚠ | ✗ | ✗ |
| **Copy assign** | ✔ | ✔ | ⚠ | — | ✗ | ✗ |
| **Move ctor** | ✗ | ✔ | =delete | =delete | — | ✗ |
| **Move assign** | ✔ | ✔ | =delete | =delete | ✗ | — |

> Key takeaways: (1) declaring **any** constructor suppresses the default ctor. (2) Declaring a **destructor, copy ctor, or copy assign** suppresses **move** generation (you fall back to copies). (3) Declaring **any move** operation makes copy operations **deleted**. (4) The `⚠` cases (copy still generated after you declare a destructor/other copy op) are deprecated — be explicit with `=default` to avoid surprises.
