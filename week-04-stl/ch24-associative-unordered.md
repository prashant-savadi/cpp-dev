# Chapter 24 — Associative & Unordered Containers

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–30 min | **Importance:** 10/10
>
> **Section:** S6 STL | **Week:** 4 | **Prerequisites:** Ch 22 (Iterators), Ch 23 (Sequence containers), Ch 06/10 (Classes/operators), Ch 15–17 (Memory). Hash tables & BSTs get full DSA treatment in Ch 47–48.

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The associative family: eight containers
   - 4.2 Ordered associative containers (`map`, `set`, `multimap`, `multiset`)
   - 4.3 Red-black tree intuition (why O(log n))
   - 4.4 Unordered containers (`unordered_map`, etc.)
   - 4.5 Hashing, buckets, load factor, rehashing
   - 4.6 Ordered vs unordered: the decision
   - 4.7 Requirements on keys (comparator vs hash+equality)
   - 4.8 `map` access: `[]` vs `at` vs `find` vs `insert` vs `emplace`
   - 4.9 `insert_or_assign`, `try_emplace`, node handles, `extract`/`merge`
   - 4.10 Custom keys: writing a comparator and a hash
   - 4.11 Complexity & invalidation tables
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

- Name the **eight associative containers** (four ordered + four unordered) and their differences.
- Explain that ordered containers are **balanced binary search trees** (red-black trees) giving **O(log n)** sorted operations, and unordered containers are **hash tables** giving **average O(1)** operations.
- Explain **hashing, buckets, load factor, and rehashing**, and why unordered lookups are amortized O(1) but O(n) worst case.
- Choose between `map` and `unordered_map` (and `set`/`unordered_set`) correctly, citing ordering, latency, and iteration guarantees.
- State the exact **requirements on key types**: `operator<` / comparator for ordered; hash + `operator==` for unordered.
- Use `map` access idioms precisely — `operator[]` (inserts!), `at`, `find`, `count`, `contains`, `insert`, `emplace`, `try_emplace`, `insert_or_assign`.
- Write a **custom comparator** and a **custom hash + equality** for user-defined key types.
- Recite **complexity and iterator-invalidation** tables for the whole family.
- Use C++17 **node handles** (`extract`/`merge`) and C++20 **`contains`**.

---

## 2. Prerequisites

- **Ch 22 (Iterators):** ordered containers give **bidirectional** iterators (sorted traversal); unordered give **forward** iterators (arbitrary order). Invalidation differs (4.11).
- **Ch 23 (Sequence containers):** contrast with position-based storage; here elements are located by **key**, not index.
- **Ch 06/10 (Classes/operators):** custom keys need `operator<` or a comparator, or a hash functor + `operator==`.
- **Big-O & hashing basics** — recapped inline. Deep tree/hash implementation is Ch 47–48; here we cover the *intuition* needed to choose and use them.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Sequence containers answer "what's at position *i*?" But most real problems ask "**do we have a record for key K, and what is it?**" — look up a user by ID, count word frequencies, deduplicate a stream, map a symbol to its address. Scanning a vector for a key is O(n). **Associative containers** store data *by key* so that lookup, insertion, and deletion are fast — **O(log n)** (ordered) or **average O(1)** (unordered) — without you writing a tree or hash table by hand.

### Analogy: two kinds of dictionaries

- **Ordered `map` = a printed dictionary.** Words are kept in **sorted order**. To find "kernel" you binary-search the alphabetical pages: a handful of comparisons (**O(log n)**). Bonus: you can read entries **in order**, and ask "give me all words between 'kai' and 'kbz'" (range queries). Cost: keeping it sorted requires a balanced tree.
- **Unordered `unordered_map` = a coat check.** You hand over your coat (key) and get a numbered hook computed by a formula (**hash**). To retrieve, the same formula sends you **straight to the hook** — no searching (**average O(1)**). Cost: coats are in **no meaningful order**, and if two coats hash to the same hook (**collision**) you rummage through that hook's small pile.

### Why both exist

Hashing (`unordered_map`) is usually **faster per lookup** (constant vs logarithmic) but gives up ordering, range queries, and worst-case guarantees (a bad hash or adversarial keys can degrade to O(n)). Trees (`map`) are a bit slower per op but keep keys **sorted**, support **range/nearest queries** (`lower_bound`), and give a **stable O(log n) worst case**. The right choice depends on whether you need order — this is a top interview discriminator.

---

## 4. Complete Explanation (Theory)

### 4.1 The associative family: eight containers

There are **two axes**: *ordered vs unordered*, and *unique vs multi* (duplicate keys allowed), and *set vs map* (key-only vs key→value). That yields:

| | Unique keys | Duplicate keys |
|---|-------------|----------------|
| **Ordered, key only** | `std::set` | `std::multiset` |
| **Ordered, key→value** | `std::map` | `std::multimap` |
| **Unordered, key only** | `std::unordered_set` | `std::unordered_multiset` |
| **Unordered, key→value** | `std::unordered_map` | `std::unordered_multimap` |

- **set** = collection of unique keys (the key *is* the value). **map** = keys each mapped to a value (`pair<const Key, Value>`).
- **multi\*** = allows duplicate keys.
- **ordered** (`<map>`, `<set>`) = sorted by key via a comparator → tree.
- **unordered** (`<unordered_map>`, `<unordered_set>`) = organized by hash → hash table.

### 4.2 Ordered associative containers (`map`, `set`, `multimap`, `multiset`)

Ordered containers keep elements **sorted by key** at all times, using a comparator (default `std::less<Key>`, i.e. `operator<`). They are implemented as **self-balancing binary search trees** — in practice **red-black trees**.

Guarantees:
- **`find`, `insert`, `erase`, `count`, `lower_bound`, `upper_bound`** are **O(log n)** worst case.
- **Iteration is in sorted order** (ascending by key). Iterators are **bidirectional** (`++`/`--`), so you can walk forward/backward and use `rbegin`.
- **Range queries**: `lower_bound(k)` = first element with key ≥ k; `upper_bound(k)` = first with key > k; `equal_range(k)` = both. These enable "all keys in [a, b)" efficiently — a thing hash tables cannot do.
- **Iterators/references are stable**: insertion never invalidates existing iterators; erasure invalidates only the erased element (like `list`).

`map` element type is `std::pair<const Key, Value>` — **the key is `const`**; you cannot mutate a key in place (it would break sortedness). To "change a key," erase and re-insert.

### 4.3 Red-black tree intuition (why O(log n))

A **binary search tree (BST)** keeps, at each node, all smaller keys in the left subtree and larger in the right. Lookup walks down comparing — depth determines cost. A *degenerate* BST (inserting sorted data into a naive BST) becomes a linked list → O(n). To prevent this, ordered containers use a **balanced** BST.

A **red-black tree** is a BST with coloring rules (each node red/black; no two red in a row; every root-to-leaf path has the same number of black nodes) that guarantee the tree's **height stays O(log n)**. Insert/erase perform O(1) rotations + recoloring to restore balance, so every operation is **O(log n) worst case** — no degeneration. You don't implement this (Ch 48 does); you *rely* on the O(log n) guarantee and sorted iteration.

```text
   Balanced BST (height ~log n)        Degenerate BST (height n) — what RB-trees PREVENT
          30                                 10
        /    \                                 \
      20      40                                20
     /  \    /  \                                 \
    10  25  35  50                                 30  ...  (like a list, O(n))
   lookup: ~log2(7)=3 comparisons          lookup: up to n comparisons
```

### 4.4 Unordered containers (`unordered_map`, etc.)

Added in **C++11**, unordered containers are **hash tables**. Instead of comparing keys down a tree, they compute a **hash** of the key to jump directly to a **bucket** holding candidate elements.

Guarantees:
- **`find`, `insert`, `erase`** are **average O(1)**, **worst case O(n)** (all keys collide into one bucket).
- **No ordering** — iteration visits elements in an unspecified, hash-dependent order. Iterators are **forward** only.
- **Requirements:** the key needs a **hash function** (`std::hash<Key>`) and an **equality** (`operator==` / `std::equal_to<Key>`), not `operator<`.
- **Standard mandates separate chaining** semantics (buckets are, conceptually, linked lists of nodes), so **references/pointers to elements are stable**, but **iterators are invalidated on rehash**.

### 4.5 Hashing, buckets, load factor, rehashing

The machinery you must understand:

- **Hash function** `h(key)` → a `size_t`. A good hash spreads keys uniformly.
- **Bucket**: the table is an array of `B` buckets. An element with hash `h` lands in bucket `h % B` (implementations use fancier reductions). Each bucket is a small list of elements (**separate chaining**).
- **Load factor** = `size / bucket_count` = average elements per bucket. Low load factor → short chains → fast. Default max load factor is **1.0**.
- **Rehashing**: when `load_factor > max_load_factor` after an insert, the table **grows the bucket array** (e.g., doubles) and **re-distributes all elements** into new buckets — an **O(n)** operation that **invalidates all iterators** (references stay valid). Amortized over inserts, this keeps average insert O(1).
- **`reserve(n)`** / **`rehash(b)`**: pre-size the table to avoid rehashes during a known-size fill (analogous to `vector::reserve`).

```text
   HASH TABLE (separate chaining), bucket_count = 8, max_load_factor = 1.0

   bucket:  0    1    2    3    4    5    6    7
           [ ]  [•]  [ ]  [•]  [ ]  [ ]  [•]  [ ]
                 │         │              │
                 ▼         ▼              ▼
               ("cat")   ("dog")       ("fox")→("owl")   <- collision chain
   lookup("dog"): h("dog")%8 = 3 → go to bucket 3 → compare keys → found. O(1) avg.
   insert past load factor → rehash → bigger array → all iterators invalid.
```

**Worst case O(n):** if every key hashes to the same bucket (bad hash or adversarial input), lookup degrades to scanning one long chain. This is why hash-flooding is a real DoS concern and why `map`'s guaranteed O(log n) is sometimes preferred.

### 4.6 Ordered vs unordered: the decision

| Question | If YES → | 
|----------|----------|
| Do you need keys in **sorted order** / ordered iteration? | `map`/`set` |
| Do you need **range queries** (`lower_bound`, "keys between a and b")? | `map`/`set` |
| Do you need a **worst-case latency guarantee** (no O(n) spikes)? | `map`/`set` |
| Is the key hard to hash but easy to order? | `map`/`set` |
| Do you want the **fastest average lookup** and don't care about order? | `unordered_map`/`unordered_set` |
| Huge dataset, point lookups dominate, hashing is cheap? | `unordered_map`/`unordered_set` |

Rule of thumb: **`unordered_map` for raw lookup speed; `map` when you need ordering, ranges, or predictable worst case.** Interviewers love "map vs unordered_map" — lead with *ordering + worst-case* vs *average speed*.

### 4.7 Requirements on keys (comparator vs hash+equality)

- **Ordered containers** need a **strict weak ordering** — a comparator `comp(a,b)` behaving like `<` (irreflexive, transitive, and if neither `a<b` nor `b<a`, they're "equivalent"). Default `std::less<Key>` uses `operator<`. Two keys are **equivalent** (treated as the same key) iff `!comp(a,b) && !comp(b,a)`. Note: equivalence uses only `<`, not `==`.
- **Unordered containers** need **two** things: a **hash** functor mapping key→`size_t`, and an **equality** predicate (default `operator==`). Requirement: equal keys **must** hash equal (`a==b ⇒ h(a)==h(b)`). Unequal keys *may* collide (that's fine, just slower).

A custom key type must supply the relevant machinery (4.10) or you'll get a compile error.

### 4.8 `map` access: `[]` vs `at` vs `find` vs `insert` vs `emplace`

This is a minefield; know each precisely:

| Expression | Behavior if key **absent** | Behavior if key **present** | Notes |
|------------|----------------------------|------------------------------|-------|
| `m[k]` | **Inserts** `{k, Value{}}` (default-constructs value), returns ref | returns ref to existing value | **Mutating side effect!** Also requires default-constructible value; not usable on `const map`. |
| `m.at(k)` | **throws** `std::out_of_range` | returns ref | Bounds-checked; works on `const map`. |
| `m.find(k)` | returns `end()` | returns iterator to element | No insertion; the safe lookup. |
| `m.count(k)` | `0` | `1` (map/set) or n (multi) | Use for existence pre-C++20. |
| `m.contains(k)` | `false` | `true` | **C++20**; clearest existence check. |
| `m.insert({k,v})` | inserts, returns `{it,true}` | **no change**, returns `{it,false}` | Value not updated if present. |
| `m.emplace(k,v)` | constructs+inserts | may construct then discard | Like insert; can be wasteful if present. |
| `m.insert_or_assign(k,v)` | inserts | **overwrites** value | C++17; the "upsert." |
| `m.try_emplace(k,args...)` | constructs value in place | **no change**, doesn't construct value | C++17; avoids building value when present. |

The classic trap: **`m[k]` inserts a default element if `k` is missing** — using `m[k]` merely to *check* presence silently grows the map. Use `find`/`contains` to check without inserting.

### 4.9 `insert_or_assign`, `try_emplace`, node handles, `extract`/`merge`

- **`insert_or_assign(k, v)`** (C++17): if `k` exists, assign `v`; else insert. Returns `{iterator, bool inserted}`. The correct "update or insert."
- **`try_emplace(k, args...)`** (C++17): if `k` exists, do nothing (and do **not** construct the value from `args`); else emplace-construct value in place. Avoids needless construction and is friendlier to move-only values than `emplace`.
- **Node handles / `extract`** (C++17): `auto nh = m.extract(k);` unlinks a node **without deallocating**, letting you change its key or move it to another container cheaply. `merge(other)` splices nodes from another compatible container without reallocating them — like `list::splice` for associative containers.

```cpp
auto node = m1.extract(key);      // detach node from m1
node.key() = newKey;              // mutate the (otherwise const) key!
m2.insert(std::move(node));       // re-home into m2, no alloc/copy
m2.merge(m1);                     // move all non-conflicting nodes from m1
```

### 4.10 Custom keys: writing a comparator and a hash

**Ordered — supply a comparator** (or `operator<`):

```cpp
struct Point { int x, y; };

// Option A: member/free operator<
bool operator<(const Point& a, const Point& b) {
    return std::tie(a.x, a.y) < std::tie(b.x, b.y);  // lexicographic
}
std::set<Point> s;  // uses operator< via std::less<Point>

// Option B: custom comparator type
struct ByX { bool operator()(const Point& a, const Point& b) const { return a.x < b.x; } };
std::set<Point, ByX> sx;
```

**Unordered — supply a hash + equality:**

```cpp
struct PointHash {
    std::size_t operator()(const Point& p) const noexcept {
        std::size_t h1 = std::hash<int>{}(p.x);
        std::size_t h2 = std::hash<int>{}(p.y);
        return h1 ^ (h2 << 1);            // simple combine (see note)
    }
};
struct PointEq {
    bool operator()(const Point& a, const Point& b) const noexcept {
        return a.x == b.x && a.y == b.y;
    }
};
std::unordered_set<Point, PointHash, PointEq> us;
```

> **Hash-combine note:** `h1 ^ (h2 << 1)` is serviceable but weak. Prefer a better mix (boost's `hash_combine`: `seed ^= h + 0x9e3779b9 + (seed<<6) + (seed>>2)`), and always make hashes `noexcept`. Equal keys **must** produce equal hashes.

### 4.11 Complexity & invalidation tables

**Complexity (per element):**

| Operation | ordered (`map`/`set`) | unordered (`unordered_map`/`set`) |
|-----------|:---------------------:|:---------------------------------:|
| `find` | O(log n) | **average O(1)**, worst O(n) |
| `insert` | O(log n) | average O(1) amortized, worst O(n) |
| `erase` (by key) | O(log n) | average O(1), worst O(n) |
| `count`/`contains` | O(log n) | average O(1) |
| `lower_bound`/range | **O(log n)** | ✗ (not supported) |
| ordered iteration | **yes, O(n)** | no (unspecified order) |
| iterator category | bidirectional | forward |

**Iterator/reference invalidation:**

| Operation | ordered | unordered |
|-----------|---------|-----------|
| insert | no invalidation | **iterators invalid on rehash**; references/pointers stay valid |
| erase | only erased element | only erased element |
| rehash / `reserve` | N/A | **all iterators invalid**; references/pointers valid |

Key mental model: **ordered = tree = list-like stability**; **unordered = hash = iterators die on rehash, but your references to elements survive** (because chaining keeps nodes put).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Red-black tree (ordered map) vs hash table (unordered map)

```text
   ORDERED map (balanced BST)          UNORDERED map (hash table)

           ("m",_)                     buckets: 0   1   2   3   4   5
          /       \                             [ ] [•] [ ] [•] [•] [ ]
      ("d",_)    ("t",_)                             │       │   │
      /    \      /    \                             ▼       ▼   ▼
  ("a",_)("g",_)("q",_)("z",_)                    ("m")   ("d")("t")→("g")
   sorted iteration a<d<g<m<q<t<z       arbitrary iteration order
   find = walk down, O(log n)           find = hash→bucket→compare, O(1) avg
   supports lower_bound / ranges        NO range queries
```

### 5.2 Load factor & rehash

```text
   bucket_count=4, max_load_factor=1.0
   insert until size>4 → load_factor>1.0 → REHASH to bucket_count=8

   before:  [A,E][B][C,G][D]     load=6/4=1.5 > 1.0  ⇒ grow
   after :  [A][B][C][D][E][ ][G][ ]   load=6/8=0.75, chains shorter
   ⚠ all iterators invalidated by rehash; references to A..G still valid.
```

### 5.3 `map::operator[]` side effect

```text
   m = { "a":1 }
   int x = m["a"];   // present → returns 1, no change      m={"a":1}
   int y = m["b"];   // ABSENT  → INSERTS {"b",0}, returns 0  m={"a":1,"b":0}  (!)
   if (m["c"]) ...   // ABSENT  → INSERTS {"c",0}  (silent growth!)
   Use m.find("c")/m.contains("c") to check without inserting.
```

### 5.4 Collision chain lookup

```text
   h("fox")%8 = 6 , h("owl")%8 = 6   → same bucket (collision)
   bucket[6] ──► [ "fox":3 ] ──► [ "owl":7 ] ──► null
   find("owl"): go to bucket 6, compare "fox"(≠), compare "owl"(=) → found
   good hash keeps chains length ~1 → O(1); bad hash → long chain → O(n)
```

### 5.5 Node extract/merge (C++17)

```text
   m1: {1:a, 2:b, 3:c}          m2: {4:d}
   auto nh = m1.extract(2);     // detach node {2:b} (no dealloc)
   m1: {1:a, 3:c}   nh holds {2:b}
   m2.insert(move(nh));         // re-home node, no allocation/copy
   m2: {2:b, 4:d}
```

---

## 6. Syntax Reference

```cpp
#include <map>
#include <set>
#include <unordered_map>
#include <unordered_set>
#include <string>
#include <tuple>

// ---------- ordered map ----------
std::map<std::string,int> m{{"a",1},{"b",2}};
m["c"] = 3;                       // inserts if absent (default-inits value!)
int v  = m.at("a");               // throws if absent
auto it = m.find("b");            // end() if absent
bool has = m.contains("a");       // C++20
m.insert({"d",4});                // no-op if key exists
m.insert_or_assign("a", 10);      // upsert (C++17)
m.try_emplace("e", 5);            // construct value only if absent (C++17)
m.erase("c");
auto lo = m.lower_bound("a");     // first key >= "a"
auto hi = m.upper_bound("b");     // first key > "b"
for (auto& [k,val] : m) {}        // sorted iteration, structured bindings

// ---------- ordered set ----------
std::set<int> s{3,1,2};           // stored sorted: 1,2,3
s.insert(4); s.erase(2);
auto f = s.find(3);
auto [b,e] = std::pair{s.lower_bound(1), s.upper_bound(3)}; // range

// ---------- unordered map ----------
std::unordered_map<std::string,int> um;
um.reserve(1000);                 // avoid rehashes (like vector::reserve)
um["x"] = 1;                      // same [] semantics (inserts if absent)
um.max_load_factor(0.7f);         // tune before inserts
std::cout << um.bucket_count() << um.load_factor();

// ---------- multi ----------
std::multimap<int,std::string> mm;
mm.emplace(1,"a"); mm.emplace(1,"b");   // duplicate keys allowed
auto [lo2,hi2] = mm.equal_range(1);      // all with key==1

// ---------- custom ordered key ----------
struct P{ int x,y; };
struct Less{ bool operator()(const P&a,const P&b)const{
    return std::tie(a.x,a.y) < std::tie(b.x,b.y);} };
std::set<P,Less> ps;

// ---------- custom unordered key ----------
struct PHash{ std::size_t operator()(const P&p)const noexcept{
    return std::hash<int>{}(p.x) ^ (std::hash<int>{}(p.y)<<1);} };
struct PEq{ bool operator()(const P&a,const P&b)const noexcept{
    return a.x==b.x && a.y==b.y;} };
std::unordered_set<P,PHash,PEq> pu;

// ---------- node handles (C++17) ----------
auto nh = m.extract("a");
if (nh) { /* nh.key(), nh.mapped() */ }
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — Word frequency count (`map` vs `unordered_map`)

```cpp
// ex1_wordcount.cpp
#include <map>
#include <unordered_map>
#include <sstream>
#include <iostream>

int main() {
    std::string text = "the cat sat on the mat the cat";
    std::istringstream in(text);

    std::map<std::string,int> ordered;      // sorted output
    std::unordered_map<std::string,int> fast; // fastest counting

    std::string w;
    while (in >> w) { ++ordered[w]; ++fast[w]; }  // [] default-inits to 0 then ++

    std::cout << "ordered (sorted):\n";
    for (auto& [word, n] : ordered)
        std::cout << "  " << word << " = " << n << '\n';

    std::cout << "fast contains 'cat'? " << fast.contains("cat") << '\n';
}
```

```text
ordered (sorted):
  cat = 2
  mat = 1
  on = 1
  sat = 1
  the = 3
fast contains 'cat'? 1
```

`++m[w]` is the canonical counting idiom: `[]` inserts `0` on first sight, then `++` bumps it.

### Example 2 — The `operator[]` insertion trap

```cpp
// ex2_bracket_trap.cpp
#include <map>
#include <iostream>

int main() {
    std::map<std::string,int> m{{"a",1}};
    std::cout << "size before checks: " << m.size() << '\n';

    if (m["b"] == 0)                     // BUG: [] INSERTS {"b",0}
        std::cout << "b was 'missing' (but we just inserted it!)\n";

    std::cout << "size after m[\"b\"]: " << m.size() << '\n';

    // Correct existence checks (no insertion):
    std::cout << "contains c? " << m.contains("c") << '\n';
    std::cout << "size after contains: " << m.size() << '\n';
}
```

```text
size before checks: 1
b was 'missing' (but we just inserted it!)
size after m["b"]: 2
contains c? 0
size after contains: 2
```

`m["b"]` grew the map. Use `find`/`contains` to check presence.

### Example 3 — `insert` vs `insert_or_assign` vs `try_emplace`

```cpp
// ex3_upsert.cpp
#include <map>
#include <string>
#include <iostream>

int main() {
    std::map<std::string,int> m{{"a",1}};

    auto r1 = m.insert({"a", 99});        // key exists → NOT updated
    std::cout << "insert a: value=" << m["a"] << " inserted=" << r1.second << '\n';

    auto r2 = m.insert_or_assign("a", 99); // exists → OVERWRITE
    std::cout << "upsert a: value=" << m["a"] << " inserted=" << r2.second << '\n';

    auto r3 = m.try_emplace("b", 5);       // absent → construct in place
    std::cout << "try b:    value=" << m["b"] << " inserted=" << r3.second << '\n';

    auto r4 = m.try_emplace("b", 777);     // exists → value NOT constructed
    std::cout << "try b2:   value=" << m["b"] << " inserted=" << r4.second << '\n';
}
```

```text
insert a: value=1 inserted=0
upsert a: value=99 inserted=1
try b:    value=5 inserted=1
try b2:   value=5 inserted=0
```

### Example 4 — Range queries with `lower_bound`/`upper_bound` (ordered only)

```cpp
// ex4_range.cpp
#include <map>
#include <iostream>

int main() {
    std::map<int,std::string> m{
        {10,"a"},{20,"b"},{30,"c"},{40,"d"},{50,"e"}};

    // All entries with key in [20, 40)
    auto lo = m.lower_bound(20);   // first key >= 20  -> 20
    auto hi = m.lower_bound(40);   // first key >= 40  -> 40 (excluded end)
    std::cout << "keys in [20,40): ";
    for (auto it = lo; it != hi; ++it)
        std::cout << it->first << ' ';
    std::cout << '\n';

    // Nearest key >= 25
    auto ge = m.lower_bound(25);
    std::cout << "first key >= 25: " << ge->first << '\n';
}
```

```text
keys in [20,40): 20 30
first key >= 25: 30
```

`unordered_map` cannot do this — hashing destroys order. Range queries are a decisive reason to pick `map`.

### Example 5 — Custom key in both an ordered and unordered container

```cpp
// ex5_custom_key.cpp
#include <set>
#include <unordered_set>
#include <tuple>
#include <iostream>

struct Point { int x, y; };

struct Less {
    bool operator()(const Point& a, const Point& b) const {
        return std::tie(a.x, a.y) < std::tie(b.x, b.y);
    }
};
struct Hash {
    std::size_t operator()(const Point& p) const noexcept {
        return std::hash<int>{}(p.x) ^ (std::hash<int>{}(p.y) << 1);
    }
};
struct Eq {
    bool operator()(const Point& a, const Point& b) const noexcept {
        return a.x == b.x && a.y == b.y;
    }
};

int main() {
    std::set<Point, Less> ordered{{3,1},{1,2},{1,1}};
    std::cout << "ordered set (sorted):";
    for (auto& p : ordered) std::cout << " (" << p.x << ',' << p.y << ')';
    std::cout << '\n';

    std::unordered_set<Point, Hash, Eq> fast{{3,1},{1,2},{1,1},{1,1}};
    std::cout << "unordered set size (dedup): " << fast.size() << '\n';
}
```

```text
ordered set (sorted): (1,1) (1,2) (3,1)
unordered set size (dedup): 3
```

### Example 6 — Load factor, rehash, and `reserve`

```cpp
// ex6_loadfactor.cpp
#include <unordered_map>
#include <iostream>

int main() {
    std::unordered_map<int,int> m;
    std::cout << "start buckets=" << m.bucket_count() << '\n';

    std::size_t rehashes = 0, last = m.bucket_count();
    for (int i = 0; i < 100; ++i) {
        m.emplace(i, i);
        if (m.bucket_count() != last) { ++rehashes; last = m.bucket_count(); }
    }
    std::cout << "without reserve: rehashes=" << rehashes
              << " final buckets=" << m.bucket_count()
              << " load=" << m.load_factor() << '\n';

    std::unordered_map<int,int> m2;
    m2.reserve(100);                       // pre-size
    std::size_t rehashes2 = 0, last2 = m2.bucket_count();
    for (int i = 0; i < 100; ++i) {
        m2.emplace(i, i);
        if (m2.bucket_count() != last2) { ++rehashes2; last2 = m2.bucket_count(); }
    }
    std::cout << "with reserve:    rehashes=" << rehashes2 << '\n';
}
```

Typical output (bucket counts are implementation-defined):

```text
start buckets=1
without reserve: rehashes=7 final buckets=... load=...
with reserve:    rehashes=0
```

`reserve(100)` pre-allocated enough buckets so no rehash happened during the fill — faster and no iterator invalidation.

### Example 7 — `multimap` and `equal_range`

```cpp
// ex7_multimap.cpp
#include <map>
#include <iostream>

int main() {
    std::multimap<int,std::string> mm;
    mm.emplace(1,"apple");
    mm.emplace(1,"apricot");
    mm.emplace(2,"banana");

    auto [lo, hi] = mm.equal_range(1);     // all values with key==1
    std::cout << "key 1 ->";
    for (auto it = lo; it != hi; ++it) std::cout << ' ' << it->second;
    std::cout << '\n';
    std::cout << "count(1)=" << mm.count(1) << '\n';
}
```

```text
key 1 -> apple apricot
count(1)=2
```

---

## 8. Step-by-Step Walkthrough

Let's trace `unordered_map<string,int> fast; ++fast["cat"];` twice from Example 1, following the hash-table machinery.

**Initial state.** `fast` is empty. Say `bucket_count() == 1`, `max_load_factor == 1.0`.

**First `++fast["cat"]`:**
1. `fast["cat"]` computes `h = std::hash<string>{}("cat")` → some `size_t`, e.g. `0x8A3...`.
2. Bucket index = `h % bucket_count` = `... % 1 = 0`. Bucket 0 is empty.
3. Key "cat" not found → `[]` **inserts** `{"cat", 0}` (value default-constructed to `int{}` = 0). This insert makes `size = 1`, `load_factor = 1/1 = 1.0` — not over max, so (maybe) no rehash yet; another insert would trigger one.
4. `[]` returns a reference to that `0`. `++` makes it `1`.

State: `fast = {"cat":1}`.

**Second `++fast["cat"]` (later in the loop):**
1. Compute `h` for "cat" again (same value — hashing is deterministic).
2. Bucket index = `h % bucket_count`. Walk that bucket's chain, compare keys with `operator==`, find "cat".
3. `[]` returns reference to existing value `1` (no insertion this time).
4. `++` makes it `2`.

State: `fast = {"cat":2}`.

**When a rehash happens** (e.g., inserting "sat","on","mat","the" pushes `load_factor` past `1.0`): the table allocates a bigger bucket array (say 1→2→4→8…), recomputes each element's bucket, and re-links them. This is **O(n)** for that one insert, invalidates **all iterators**, but keeps **references** (like the one `[]` returned) valid because the nodes themselves aren't moved — only re-linked. Amortized over all inserts, insertion stays **O(1) average**.

**Contrast with `map`:** the same `++ordered["cat"]` would instead **walk the red-black tree** comparing "cat" against node keys (O(log n)), inserting a new node (with rotations to rebalance) if absent. No hashing, always sorted, always O(log n) — no rehash spikes, no order loss.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/14/17/20) |
|--------|-------------------|--------------------------|
| Hash containers | none (used non-standard `hash_map`) | `unordered_map/set/multimap/multiset` (C++11) |
| Existence check | `m.find(k) != m.end()` or `m.count(k)` | `m.contains(k)` (C++20) — clearest |
| Upsert | manual `find`-then-assign-or-insert | `insert_or_assign` (C++17) |
| Insert-if-absent w/o constructing value | `insert`/`emplace` (may over-construct) | `try_emplace` (C++17) |
| Moving nodes between maps | erase + re-insert (copies) | `extract`/`merge` node handles (C++17) |
| Iterating with key+value | `it->first`, `it->second` | structured bindings `for (auto& [k,v] : m)` (C++17) |
| Mutating a key | erase + insert | `extract` node, mutate `key()`, re-insert (C++17) |
| Value init in `[]` | value-initialized | same; but heterogeneous lookup (`find` with different type) via transparent comparators (C++14) / `unordered` transparent (C++20) |

```cpp
// Modern, clean:
if (auto it = m.find(k); it != m.end())    // C++17 init-statement
    use(it->second);
else
    m.try_emplace(k, make_default());       // C++17, no wasted construction
```

**Heterogeneous lookup:** with a transparent comparator (`std::less<>` and `is_transparent`, C++14 for ordered; C++20 for unordered) you can `find` using a type comparable to the key without constructing a temporary key (e.g., look up a `std::string` key with a `string_view`) — a real performance win.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Hash map | `unordered_map` | manual | `HashMap` | `HashMap` | `dict` |
| Ordered/tree map | `map` (RB-tree) | manual | `TreeMap` (RB-tree) | `BTreeMap` (B-tree) | `sortedcontainers` (3rd-party) |
| Hash set | `unordered_set` | manual | `HashSet` | `HashSet` | `set` |
| Ordered set | `set` | manual | `TreeSet` | `BTreeSet` | — |
| Multi-key | `multimap`/`multiset` | manual | `Multimap` (Guava) | `Vec` values | `defaultdict(list)` |
| Avg lookup | O(1) unordered / O(log n) ordered | — | O(1) / O(log n) | O(1) / O(log n) | O(1) |
| Default iteration order | unordered: unspecified; ordered: sorted | — | HashMap unspecified; TreeMap sorted; LinkedHashMap insertion | HashMap random-seeded; BTreeMap sorted | dict: **insertion order** (3.7+) |
| Hash DoS defense | none by default (fixed hash) | — | randomized in some | **SipHash randomized** by default | randomized (PYTHONHASHSEED) |
| Custom key needs | `operator<` OR hash+`==` | — | `equals`+`hashCode` | `Ord`/`Hash`+`Eq` derive | `__hash__`+`__eq__` |

**Big picture:** C++ `unordered_map`≈Java `HashMap`≈Rust `HashMap`≈Python `dict`; C++ `map`≈Java `TreeMap`≈Rust `BTreeMap`. Notably, Python's `dict` preserves **insertion order** (unlike C++'s `unordered_map`), and Rust/Python randomize hashes to defend against hash-flooding, whereas C++'s standard hashes are deterministic (a security consideration for untrusted input).

---

## 11. Compiler Behavior & Memory Implications

- **Ordered containers are node-based** (like `list`): each element is a separately allocated red-black-tree node holding the value plus 3 pointers (left/right/parent) + a color bit (packed). So `map<int,int>` pays ~32–40 bytes overhead per element — cache-unfriendly pointer chasing on traversal.
- **Unordered containers** allocate a **bucket array** plus a node per element (chaining). Each node holds the value + a `next` pointer (+ often a cached hash). Memory ≈ bucket array + n·(value + pointer + maybe hash). Rehash reallocates the **bucket array** (not the nodes), which is why **references survive rehash but iterators don't**.
- **`map` value type is `pair<const Key, T>`** — the `const` on the key means you cannot assign to a key through an iterator; the compiler enforces it. It also means you can't move-out the key easily (use `extract`).
- **Hash requirements:** `std::hash` is specialized for built-ins, `std::string`, pointers, etc. For custom types you must provide a hash; making it `noexcept` matters (some operations assume/optimize for non-throwing hashes).
- **`std::hash` for integers** is often the identity function on many implementations — meaning poorly distributed integer keys (e.g., all multiples of the bucket count) can collide badly. Real-world code sometimes adds a mixing step.
- **No small-buffer optimization** for these containers — every element is heap-allocated. For tiny maps, a sorted `vector<pair<K,V>>` (flat map) is often faster and more compact (see §12).
- **Iterator sizes:** ordered iterators wrap a node pointer; unordered iterators wrap a node pointer (+ possibly bucket info). Both are small but dereference-chases into scattered heap memory.

---

## 12. Performance Considerations

- **`unordered_map` is usually faster for point lookups** (O(1) vs O(log n)), but the constant factors matter: hashing a `string` costs a full scan of it; comparing in a tree may short-circuit. Benchmark for your key type.
- **`reserve(n)` before bulk inserts** into `unordered_map` to avoid repeated rehashing (O(n) each) and iterator invalidation — the hash-table analog of `vector::reserve`.
- **Tune `max_load_factor`** lower (e.g., 0.5) for speed (shorter chains, more memory) or higher for compactness. Default 1.0.
- **Beware worst-case O(n)** on `unordered_map` with adversarial/poor hashes (hash flooding). For untrusted keys or hard latency SLAs, prefer `map`'s guaranteed O(log n).
- **Cache locality:** both families are node-based and pointer-chasing. For small/medium, read-mostly data, a **flat map** (sorted `std::vector<pair<K,V>>` + binary search) or libraries like `absl::flat_hash_map`/`boost::flat_map` dramatically outperform standard containers due to contiguity.
- **`map` gives range queries for free** (`lower_bound`); emulating them on `unordered_map` requires sorting (O(n log n)) — a big win for `map` when ranges matter.
- **Avoid `operator[]` in hot read paths** — it may insert and it default-constructs; use `find`.
- **Prefer `try_emplace`/`emplace`** to avoid constructing temporaries or values you might discard.
- **Iteration cost:** ordered iteration is O(n) but pointer-chasing; unordered iteration also O(n) but visits buckets (may skip empties). Neither is cache-friendly.

---

## 13. Common Mistakes

- **Using `m[k]` to check existence** — it **inserts** a default element if absent. Use `find`/`contains`.
- **Using `m[k]` on a `const map`** — `operator[]` isn't const (it may insert). Use `at`/`find`.
- **Calling `m.at(k)` expecting a default** — it **throws** `std::out_of_range` if absent.
- **Expecting `unordered_map` iteration to be sorted or stable** — order is unspecified and changes on rehash.
- **Holding an `unordered_map` iterator across an insert** — a rehash invalidates it (references survive, iterators don't).
- **Forgetting a hash/equality for a custom unordered key** → compile error; or providing a hash where equal keys hash differently → lost lookups.
- **Providing an inconsistent comparator** (not a strict weak ordering) → UB / lost or duplicated keys in ordered containers.
- **Mutating a key through an iterator** — key is `const` in `map`; use `extract` to change it.
- **Assuming `insert` overwrites** — it doesn't when the key exists; use `insert_or_assign`.
- **Ignoring worst-case O(n)** for `unordered_map` under adversarial input (security/latency).
- **Using `count` on a `multimap` expecting 0/1** — it can be > 1.
- **Weak hash combines** (`h1 ^ h2` with symmetric fields) causing collisions for `(a,b)` vs `(b,a)`; use a proper combine.

---

## 14. Best Practices & Coding Standards

- **Pick by requirement:** `unordered_*` for fastest average lookup with no ordering needs; `*map`/`*set` when you need sorted order, range queries, or worst-case guarantees.
- **Use `contains` (C++20)** for existence; `find` when you also need the value; never `operator[]` to test presence.
- **`reserve(n)`** unordered containers before bulk inserts.
- **Make custom hashes `noexcept`, well-distributed, and consistent with equality** (`a==b ⇒ hash(a)==hash(b)`); use a real hash-combine.
- **Use `try_emplace`/`insert_or_assign`** for precise insert/upsert semantics (C++17) instead of find-then-modify dances.
- **Prefer structured bindings** `for (auto& [k,v] : m)` for clarity.
- **Use `extract`/`merge`** to move nodes between compatible containers without reallocation.
- **Consider a flat map** (sorted vector) or `absl`/`boost` hash maps for performance-critical, small, or read-mostly data.
- **For untrusted input**, prefer `map` or a hash with randomization/mitigation to avoid hash-flooding DoS.
- **Keep keys immutable in spirit** — never design code that needs to mutate live keys.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"`map` vs `unordered_map` — when do you use each?"* — Lead with **ordering + range queries + worst-case O(log n)** vs **average O(1), no order**. This is the #1 STL question.
- *"How does `unordered_map` achieve O(1)? What's the worst case and why?"* — Hash→bucket; worst O(n) on collisions/bad hash; load factor + rehash.
- *"What's wrong with `if (m[key])`?"* — It inserts a default element; use `find`/`contains`.
- *"What does `map` use internally and why O(log n)?"* — Balanced (red-black) BST; height O(log n).
- *"Write a hash for a custom struct."* — Provide functor, combine field hashes, `noexcept`, consistent with `==`.
- *"How do you update a value or insert if absent in one step?"* — `insert_or_assign`/`try_emplace`.
- *"Iterator invalidation for these containers?"* — Ordered: only erased; unordered: iterators die on rehash, refs survive.
- *"How to get all keys in a range [a,b]?"* — `lower_bound`/`upper_bound` on `map` (not possible on `unordered_map`).

**Real industry usage:**

- **`unordered_map`** is the default for caches, symbol tables, dedup, memoization, counters — anywhere key lookup dominates.
- **`map`** powers ordered indexes, time-series keyed by timestamp (range scans), interval/nearest queries, and anything needing deterministic ordering.
- **Hash flooding** is a documented DoS vector (e.g., HTTP header/param parsers) → randomized hashing in many languages; C++ services handling untrusted keys must mitigate.
- **High-performance shops** frequently replace `std::unordered_map` with `absl::flat_hash_map`/`folly::F14`/`boost::flat_map` for cache locality — knowing *why* (node-based vs flat) is a strong signal.
- **LRU caches** (Ch 53) combine `unordered_map` (O(1) lookup) with a `list` (recency order).

---

## 16. FAQs

**Q: `map` or `unordered_map` — quick rule?**
A: Need sorted order, range queries, or a guaranteed worst case → `map` (O(log n)). Otherwise, for raw average speed → `unordered_map` (O(1) avg). Default to `unordered_map` for pure lookups; `map` when order matters.

**Q: Why is `unordered_map` "O(1) average" but "O(n) worst case"?**
A: Average assumes good hash distribution (short chains). If many keys collide into one bucket (bad hash or adversarial keys), a lookup scans that long chain → O(n).

**Q: Does `map[key]` insert if the key is missing?**
A: Yes — it default-constructs the value and inserts. That's why you must use `find`/`contains` to check presence, and why `operator[]` isn't available on a `const map`.

**Q: What's the difference between `insert` and `insert_or_assign`?**
A: `insert` does nothing if the key exists (keeps old value). `insert_or_assign` overwrites the value if the key exists (a true upsert).

**Q: When is `try_emplace` better than `emplace`?**
A: When the key often already exists and constructing the value is expensive or the value is move-only. `try_emplace` won't construct the value if the key is present; `emplace` might construct then discard.

**Q: Are references into these containers stable?**
A: Ordered: yes, except the erased element. Unordered: references/pointers to elements are stable even across rehash; only **iterators** are invalidated by rehash.

**Q: How do I iterate a `map` in sorted order?**
A: Just iterate it — `map` is always sorted by key. For `unordered_map`, copy keys to a vector and sort, or use a `map`.

**Q: Can I change a key after insertion?**
A: Not directly (it's `const`). Use C++17 `extract` to detach the node, mutate `nh.key()`, then re-insert.

**Q: Why do equal keys need equal hashes but unequal keys can collide?**
A: The container first hashes to a bucket, then compares with `==` within it. If equal keys hashed differently they'd land in different buckets and never be found. Unequal keys colliding just share a bucket (slower, still correct).

**Q: My `unordered_map<int,...>` is slow for certain integer keys — why?**
A: `std::hash<int>` is often identity; if your keys are, say, all multiples of the bucket count, they cluster in few buckets. Add a mixing step or use a better hash map.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key). Attempt first.

### 17.1 Multiple Choice (20)

1. `std::map` is implemented as a:
   A) hash table B) balanced BST (red-black tree) C) skip list D) sorted vector
2. `std::unordered_map` average lookup is:
   A) O(log n) B) O(1) C) O(n) D) O(n log n)
3. `std::unordered_map` worst-case lookup is:
   A) O(1) B) O(log n) C) O(n) D) O(n²)
4. `map` iteration order is:
   A) insertion order B) sorted by key C) unspecified D) reverse
5. `unordered_map` iteration order is:
   A) sorted B) insertion order C) unspecified D) reverse
6. `m["missing"]` on a `std::map`:
   A) throws B) returns garbage C) inserts a default element D) returns end()
7. `m.at("missing")`:
   A) inserts B) throws out_of_range C) returns 0 D) UB
8. Which supports `lower_bound` range queries?
   A) unordered_map B) map C) both equally D) neither
9. A custom key for `unordered_set` requires:
   A) operator< B) hash + operator== C) operator<=> only D) nothing
10. A custom key for `set` requires:
    A) hash B) strict weak ordering (operator< / comparator) C) operator== D) nothing
11. Rehashing an `unordered_map` invalidates:
    A) references B) iterators C) nothing D) the container
12. `insert_or_assign` differs from `insert` by:
    A) being slower B) overwriting existing values C) not returning a bool D) requiring multi
13. `try_emplace` avoids:
    A) hashing B) constructing the value if key exists C) returning iterator D) rehash
14. Iterator category of `map`:
    A) random-access B) bidirectional C) forward D) input
15. Iterator category of `unordered_map`:
    A) random-access B) bidirectional C) forward D) input
16. `multiset` allows:
    A) duplicate keys B) key→value C) O(1) lookup D) random access
17. Load factor is:
    A) buckets/size B) size/bucket_count C) collisions D) memory used
18. Default `max_load_factor` is typically:
    A) 0.5 B) 0.75 C) 1.0 D) 2.0
19. `map`'s value type is:
    A) `pair<Key,T>` B) `pair<const Key,T>` C) `T` D) `Key`
20. Fastest for "count word frequencies, output sorted":
    A) unordered_map B) map C) vector D) set

### 17.2 Output Prediction (10)

1.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<int,int> m; m[1]=10; std::cout<<m.size()<<m[2]<<m.size(); }
```
2.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<int,int> m{{3,0},{1,0},{2,0}};
  for(auto&[k,v]:m) std::cout<<k; }
```
3.
```cpp
#include <unordered_map>
#include <iostream>
int main(){ std::unordered_map<std::string,int> m;
  ++m["a"]; ++m["a"]; ++m["b"]; std::cout<<m["a"]<<m["b"]; }
```
4.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<int,int> m{{1,1}};
  auto r=m.insert({1,99}); std::cout<<m[1]<<r.second; }
```
5.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<int,int> m{{1,1}};
  m.insert_or_assign(1,99); std::cout<<m[1]; }
```
6.
```cpp
#include <set>
#include <iostream>
int main(){ std::set<int> s{5,3,3,1,5}; std::cout<<s.size();
  for(int x:s) std::cout<<x; }
```
7.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<int,char> m{{10,'a'},{20,'b'},{30,'c'}};
  std::cout<<m.lower_bound(15)->first; }
```
8.
```cpp
#include <multimap>
```
(trick — does this header exist?)
9.
```cpp
#include <map>
#include <iostream>
int main(){ std::map<int,int> m{{1,1},{2,2},{3,3}};
  std::cout<<m.count(2)<<m.contains(5); }
```
10.
```cpp
#include <unordered_set>
#include <iostream>
int main(){ std::unordered_set<int> s{1,2,3};
  std::cout<<s.count(2)<<s.count(9); }
```

### 17.3 Debugging (10)

1. `if (m["k"]) do_x();` used only to test presence — what silently happens?
2. `const std::map<int,int> m; int v = m[1];` — compile error. Why?
3. Custom struct key in `unordered_map` won't compile. Missing what?
4. `unordered_map` iterator saved, then `m.insert(...)`, then used — crash. Why?
5. Hash for `(x,y)` uses `hash(x) ^ hash(y)`; `(1,2)` and `(2,1)` collide/behave oddly. Fix?
6. `m.at(missing)` crashes the program with an exception. Expected behavior?
7. Comparator returns `a <= b`; the `set` behaves strangely (lost/dup elements). Why?
8. Expecting `unordered_map` traversal to be sorted; it's random. Fix?
9. `multimap` `count(k)` returns 3 but code assumed 1. Fix?
10. `unordered_map<int>` slow for keys {0, N, 2N, 3N,...} with N=bucket_count. Cause?

### 17.4 Coding (10)

1. Count character frequency of a string using `unordered_map<char,int>`; print sorted by char.
2. Deduplicate a `vector<int>` preserving nothing (just unique set) using `unordered_set`.
3. Given `map<string,int>` prices, print all items with price in [10, 50] using `lower_bound`.
4. Implement a two-sum check using `unordered_map` in O(n).
5. Write `insert_or_add(map, key, delta)` that adds delta to existing or inserts delta.
6. Group words by their sorted-letter signature (anagrams) using `unordered_map<string, vector<string>>`.
7. Use `try_emplace` to build a cache that never overwrites existing entries.
8. Move all entries from `map a` into `map b` without copying using `merge`.
9. Given a `multimap<int,string>`, print all values for a queried key via `equal_range`.
10. Write a custom comparator to store `string` keys in a `set` case-insensitively.

### 17.5 Advanced Coding (5)

1. Implement a good `hash_combine` and a hash for `struct{int a; string b; double c;}`; verify no trivial collisions on swapped fields.
2. Build a flat map: sorted `vector<pair<K,V>>` with `find` via `std::lower_bound`; compare lookup speed to `std::map` for 1M ints.
3. Implement an LRU cache (get/put O(1)) with `unordered_map<key,list::iterator>` + `list`.
4. Demonstrate hash flooding: force many keys into one bucket with a pathological hash; measure lookup degrade to O(n).
5. Use `extract` to change a key in a `map` in place (detach, mutate key, re-insert) and prove no reallocation via node handle.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Design a symbol table for a compiler: fast lookup, but also need to list symbols alphabetically. Which container(s)?" *Expected: unordered_map for lookup + sorted output via map or sort; discuss trade-offs.*
2. **(Amazon-style)** "You need latency SLAs (p99) on key lookups over untrusted input. `unordered_map` or `map`?" *Expected: map (guaranteed O(log n)) or a hardened hash — avoid hash-flooding O(n) spikes.*
3. **(Bloomberg-style)** "Time-series keyed by timestamp; frequent 'all events between t1 and t2'. Container?" *Expected: map with lower_bound/upper_bound range scan; unordered can't do ranges.*
4. **(Meta-style)** "A service's memory doubled after adding `if (cache[id])` checks. Diagnose." *Expected: operator[] inserting default entries on every miss; use find/contains.*
5. **(Systems/HFT-style)** "std::unordered_map is too slow/allocating in our hot path. Alternatives?" *Expected: reserve + max_load_factor tuning; flat_hash_map / F14; custom hash; consider open addressing.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑C, 4‑B, 5‑C, 6‑C, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑C, 16‑A, 17‑B, 18‑C, 19‑B, 20‑B.

**Output Prediction:**
1. `102` — size 1 after `m[1]=10`; `m[2]` inserts 0 (prints `0`); size now 2 → `1`,`0`,`2` → `102`.
2. `123` — map sorted by key.
3. `21` — a counted twice, b once.
4. `10` — insert didn't overwrite (value stays 1), `r.second` is `0` (false).
5. `99` — insert_or_assign overwrote.
6. `31` then `135`? Careful: size is `3` (unique 1,3,5), then prints sorted `135` → `3135`.
7. `20` — lower_bound(15) is first key ≥ 15 → 20.
8. **Compile error** — there is no `<multimap>` header; `multimap` lives in `<map>`.
9. `10` — count(2)=1, contains(5)=false(0).
10. `10` — count(2)=1, count(9)=0.

**Debugging:**
1. `m["k"]` inserts `{"k", 0}` if absent — silently grows the map (and returns 0). Use `find`/`contains`.
2. `operator[]` is non-const (may insert); can't call on a `const map`. Use `at`/`find`.
3. Missing a hash functor and/or `operator==` for the key type. Provide `std::hash` specialization or pass hash+eq template args.
4. `insert` may trigger rehash → all iterators invalid (references survive). Don't hold iterators across inserts; re-`find`.
5. Symmetric XOR makes `(1,2)` and `(2,1)` collide/behave the same. Use an asymmetric combine (`hash_combine`).
6. Yes — `at` throws `std::out_of_range` on missing key; that's by design. Catch it or use `find`.
7. `<=` isn't a strict weak ordering (not irreflexive). Comparator must model `<`. Use `a < b`.
8. `unordered_map` has no order; copy to `map` or sort keys in a `vector`.
9. `multimap` allows duplicates; use `equal_range`/`count` and iterate all matches.
10. `std::hash<int>` is often identity; keys ≡ 0 mod bucket_count all hit the same bucket → O(n). Use a mixing hash or different map.

**Coding (sketches):**
1. `for(char c:s) ++freq[c];` then copy to `map<char,int>` or sort keys; print.
2. `std::unordered_set<int> u(v.begin(), v.end());`
3. `for(auto it=prices.lower_bound(10); it!=prices.upper_bound(50); ++it) print(*it);` (careful: bound is by key value).
4.
```cpp
std::unordered_map<int,int> seen;
for(int i=0;i<n;++i){ if(seen.count(target-a[i])) return true; seen[a[i]]=i; }
```
5. `template<class M> void add(M&m, key k, val d){ m[k]+=d; }` (or `try_emplace` then `+=`).
6. `for(auto& w:words){ auto key=w; std::sort(key.begin(),key.end()); groups[key].push_back(w);}`
7. `cache.try_emplace(id, load(id));` — leaves existing entry untouched.
8. `b.merge(a);` (moves non-conflicting nodes; conflicts stay in `a`).
9. `auto[lo,hi]=mm.equal_range(k); for(auto it=lo;it!=hi;++it) print(it->second);`
10.
```cpp
struct CI{ bool operator()(const std::string&a,const std::string&b)const{
  return std::lexicographical_compare(a.begin(),a.end(),b.begin(),b.end(),
    [](char x,char y){return std::tolower(x)<std::tolower(y);});} };
std::set<std::string,CI> s;
```

**Advanced (sketches):**
1. `hash_combine(seed,v){ seed ^= std::hash<T>{}(v)+0x9e3779b97f4a7c15ULL+(seed<<6)+(seed>>2);}` — combine a,b,c; swapping fields yields different hashes.
2. Flat map: sort once, `lower_bound` to find; for read-mostly 1M ints, ~2–5× faster lookups than `std::map` due to contiguity.
3. LRU as in Ch 53: list front=MRU; map key→list iterator; get splices to front; put evicts back on overflow.
4. Pathological `hash` returning constant → all keys in one bucket → lookup scans chain → timed O(n) growth with size.
5. `auto nh=m.extract(oldk); nh.key()=newk; m.insert(std::move(nh));` — same node reused, no allocation.

---

## 18. Memory Tricks

- **"Ordered = tree = sorted + log n; Unordered = hash = fast + chaos."**
- **"map[] is a mole"** — it *digs in* (inserts) a default when the key is missing.
- **"at() is aggressive"** — it *attacks* (throws) on a missing key.
- **"Hash needs two H's: Hash + (equal) — comparator for trees."**
- **"Load Factor Fills, Rehash Reshuffles (iterators die, refs survive)."**
- **"Need order or ranges? Reach for the RB-tree (`map`)."**
- **"try_emplace tries once; insert_or_assign always writes."**
- **"multi = many; use equal_range."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Associative containers locate elements by **key** rather than position. There are eight, split on three axes: **ordered vs unordered**, **set vs map** (key-only vs key→value), and **unique vs multi**. **Ordered** containers (`map`, `set`, `multimap`, `multiset`) are **balanced binary search trees** (red-black trees) giving **O(log n)** operations, **sorted iteration**, and **range queries** (`lower_bound`/`upper_bound`), with list-like iterator stability. **Unordered** containers (C++11: `unordered_map`, etc.) are **hash tables** giving **average O(1)** operations (worst O(n) on collisions), **no ordering**, and **iterator invalidation on rehash** (references survive). Choose `unordered_*` for raw lookup speed and `*map`/`*set` when you need order, ranges, or a worst-case guarantee. Master `map` access semantics — especially that **`operator[]` inserts a default element** — and the modern tools `contains` (C++20), `insert_or_assign`/`try_emplace`/`extract`/`merge` (C++17). Custom keys need a **strict weak ordering** (ordered) or a **hash + equality** (unordered), with equal keys required to hash equal. Understand hashing/buckets/**load factor**/**rehash**, use `reserve` to avoid rehash churn, and remember the O(n) worst case matters for latency SLAs and security.

**Pointer-based recap:**
- → **8 containers:** {ordered, unordered} × {set, map} × {unique, multi}.
- → **Ordered = red-black tree:** O(log n), sorted iteration, `lower_bound`/range queries, bidirectional iterators, stable iterators.
- → **Unordered = hash table:** average O(1), worst O(n), no order, forward iterators, iterators die on rehash (refs survive).
- → **Choose:** need order/ranges/worst-case → `map`; need fastest average lookup → `unordered_map`.
- → **`m[k]` INSERTS** a default if absent (and needs default-constructible value; not on `const`). Use `find`/`contains` to test presence.
- → **`at`** throws; **`find`** returns `end()`; **`contains`** (C++20) is cleanest existence check.
- → **`insert`** keeps old value; **`insert_or_assign`** overwrites; **`try_emplace`** won't construct value if key exists.
- → **Hashing:** hash→bucket; **load factor** = size/buckets; exceed **max_load_factor** → **rehash** (O(n), grows buckets). `reserve` to avoid.
- → **Custom keys:** ordered needs strict-weak-ordering `<`/comparator; unordered needs **hash + `==`**, equal ⇒ equal hash, make hash `noexcept`.
- → **Node handles** (`extract`/`merge`, C++17) move nodes between maps without realloc; also let you mutate an otherwise-`const` key.
- → **Perf:** node-based & cache-unfriendly; consider flat maps / `absl`/`F14`; watch hash-flooding worst case.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── ASSOCIATIVE & UNORDERED CONTAINERS CHEAT SHEET ───────────────────┐
│ FAMILY: {set|map} × {ordered|unordered} × {unique|multi}                            │
│   set  = keys only ;  map = pair<const Key,Value>                                   │
│                                                                                    │
│ ORDERED (map/set/multimap/multiset) = balanced BST (red-black tree):               │
│   find/insert/erase = O(log n) WORST CASE ; sorted iteration ; bidirectional iters │
│   lower_bound/upper_bound/equal_range → RANGE QUERIES ; iterators stable            │
│                                                                                    │
│ UNORDERED (unordered_*) = hash table (C++11):                                       │
│   find/insert/erase = O(1) AVERAGE, O(n) worst ; NO order ; forward iterators       │
│   rehash INVALIDATES iterators (references/pointers survive)                        │
│                                                                                    │
│ HASHING: h(key)→bucket ; load_factor=size/bucket_count ; default max=1.0            │
│   exceed max → REHASH (grow buckets, redistribute, O(n)).  reserve(n) to avoid.     │
│                                                                                    │
│ map ACCESS:                                                                         │
│   m[k]   → INSERTS default if absent (side effect!); not on const map               │
│   m.at(k)→ throws out_of_range if absent                                            │
│   m.find(k) → end() if absent (safe lookup)                                         │
│   m.contains(k) [C++20] → bool ; m.count(k) → 0/1 (multi: n)                        │
│   insert → keep old ; insert_or_assign → overwrite ; try_emplace → no value ctor    │
│     if key present ; extract/merge → move nodes, no realloc (C++17)                 │
│                                                                                    │
│ CUSTOM KEYS:                                                                        │
│   ordered   → strict weak ordering (operator< or comparator functor)               │
│   unordered → hash functor + operator== ; equal keys MUST hash equal ; noexcept     │
│                                                                                    │
│ CHOOSE: order/range/worst-case → map ; fastest avg lookup → unordered_map           │
│ INVALIDATION: ordered=only erased ; unordered=iters die on rehash, refs survive     │
│ PERF: node-based/cache-unfriendly → consider flat map / absl / F14 ; watch DoS      │
└───────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers to memorize:**
- *map* = red-black tree, O(log n), sorted, range queries.
- *unordered_map* = hash table, avg O(1), worst O(n), no order.
- *`m[k]`* = inserts a default if the key is absent.
- *Existence check* = `find`/`contains`, never `[]`.
- *Rehash* = O(n), invalidates iterators, keeps references.
- *Custom unordered key* = hash + `operator==`, equal ⇒ equal hash.
- *Upsert* = `insert_or_assign`; *insert-if-absent* = `try_emplace`.

---

*End of Chapter 24. Next: [Chapter 25 — Container Adaptors](ch25-container-adaptors.md).*
