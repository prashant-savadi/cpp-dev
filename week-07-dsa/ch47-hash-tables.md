# Chapter 47 — Hash Tables

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 20–30 min | **Importance:** 10/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 45 (Arrays & Linked Lists), Ch 24 (Associative & Unordered Containers)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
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

- Explain what a **hash function** is, the properties of a good one, and how it maps arbitrary keys to bucket indices.
- Describe the two major **collision-resolution** strategies — **separate chaining** and **open addressing** (linear/quadratic probing, double hashing) — with their trade-offs.
- Define **load factor**, explain **rehashing**, and prove why hash-table operations are **amortized O(1)** average but **O(n) worst case**.
- Use `std::unordered_map`/`std::unordered_set` fluently, and write a **custom hash** and **equality** for user-defined key types.
- Implement a hash map **from scratch** with separate chaining, including insert/find/erase and automatic rehashing.
- Explain **hash flooding / DoS** attacks and why production hashers are randomized.
- Choose correctly between `unordered_map` (hash) and `map` (balanced tree, Ch 48) for a given problem.
- Solve canonical interview problems with hashing: two-sum, group anagrams, first unique character, subarray-sum-equals-k, and deduplication.

---

## 2. Prerequisites

- **Chapter 45:** arrays (`std::vector`) and singly linked lists (used for bucket chains).
- **Chapter 24 — Associative & Unordered Containers:** usage-level familiarity with `std::unordered_map`.
- **Chapter 48 (forward reference):** balanced BSTs back `std::map`; we compare against them here and cross-link.
- Basic modular arithmetic (`index = hash % bucketCount`).

Every hashing term (bucket, collision, load factor, probing, rehash) is defined here.

---

## 3. Intuition & Real-World Analogy

### The problem hash tables solve

You want a **dictionary**: store `key → value` and later look a key up **fast**. With an unsorted array, lookup is O(n) (scan everything). With a sorted array or balanced tree, lookup is O(log n). Hash tables aim for the holy grail: **O(1) average** insert, find, and erase.

### Analogy 1 — A coat check with numbered hooks

Imagine a coat check with 100 numbered hooks. Instead of searching every hook for your coat, the attendant computes a number from your ticket (say, `ticket mod 100`) and goes **directly** to that hook. Computing the hook number is the **hash function**; the hook is the **bucket**; going straight there is **O(1)**.

But two tickets can map to the same hook — a **collision**. Then that hook holds a little pile (a linked list) of coats, and the attendant checks each — that's **separate chaining**.

### Analogy 2 — A library with a "shelf formula"

A library could place each book at `shelf = (sum of letters in title) mod numShelves`. Finding a book is instant *if* the formula spreads books evenly. If everyone's title hashes to shelf 7, that shelf becomes a huge pile and lookups degrade to scanning — a **bad hash function** or an **adversarial** input.

### Analogy 3 — Rehashing = moving to a bigger building

When the coat check gets too crowded (too many coats per hook — high **load factor**), the manager rents a building with more hooks and **re-computes every coat's hook** for the new count. That expensive one-time move is **rehashing**; because it happens rarely and doubles capacity, its cost *amortizes* to nothing per insert.

> **Why hash tables exist:** they trade *ordering* and *worst-case guarantees* for blazing **average O(1)** key lookup — the single most useful performance property in day-to-day programming. When you need order or worst-case bounds, you use a tree (Ch 48) instead.

---

## 4. Complete Explanation (Theory)

### 4.1 Hash function

A **hash function** `h(key)` maps a key of arbitrary type to a large integer (the **hash code**). To index a table of `B` buckets, we reduce it: `index = h(key) mod B` (or, when `B` is a power of two, `h(key) & (B-1)`).

**Properties of a good hash function:**
1. **Deterministic** — same key → same hash, always.
2. **Uniform** — spreads keys evenly across buckets (minimizes collisions).
3. **Fast** — O(key size) to compute.
4. **Avalanche** — a tiny change in the key changes many bits of the hash (avoids clustering).

Equal keys **must** produce equal hashes (`a == b ⇒ h(a) == h(b)`). The converse need not hold: different keys may share a hash (a **collision**) — that's unavoidable by the **pigeonhole principle** (infinitely many keys, finitely many hash values).

### 4.2 Collisions are inevitable

By pigeonhole, if you have more possible keys than buckets, at least two keys collide. The **birthday paradox** makes collisions common even at low load: with just ~23 random keys into 365 buckets, a collision is >50% likely. So a hash table's design is fundamentally about **handling collisions gracefully**, not avoiding them.

### 4.3 Collision resolution — Separate Chaining

Each bucket holds a **container** (classically a singly linked list, sometimes a vector or even a tree) of all entries whose keys hash to that bucket.

- **Insert:** compute bucket, append/prepend to its chain (check for existing key first if keys must be unique).
- **Find:** compute bucket, walk its chain comparing keys with `==`.
- **Erase:** compute bucket, unlink the matching node.

Cost per operation = O(1 + chain length). With a good hash and load factor α, the average chain length is α, so operations are **O(1 + α)** average. This is how `std::unordered_map` is implemented (the standard mandates chaining-like behavior: it provides bucket iteration and `local_iterator`s).

### 4.4 Collision resolution — Open Addressing

All entries live **in the bucket array itself** (no external chains). On collision, **probe** for another slot following a fixed sequence:

- **Linear probing:** try `h, h+1, h+2, …` (mod B). Simple, cache-friendly, but suffers **primary clustering** (long runs of full slots).
- **Quadratic probing:** try `h, h+1², h+2², …`. Reduces primary clustering but has **secondary clustering** and requires care so probing visits enough slots.
- **Double hashing:** step size comes from a second hash: `h1 + i·h2(key)`. Best distribution, minimal clustering.

Open addressing needs **tombstones** (special "deleted" markers) so that erase doesn't break probe chains, and it must keep the load factor lower (≤ ~0.7) or performance collapses. It is more cache-friendly than chaining (no pointer chasing), which is why high-performance libraries (Google's `absl::flat_hash_map`, `robin_hood`, `ankerl::unordered_dense`) use open addressing variants — but `std::unordered_map` itself does **not** (it's chaining, with stable node addresses).

### 4.5 Load factor and rehashing

The **load factor** α = (number of elements) / (number of buckets). It measures how full the table is.

- As α grows, chains lengthen / probe sequences lengthen → operations slow.
- When α exceeds `max_load_factor` (default **1.0** for `std::unordered_map`), the table **rehashes**: allocate more buckets (roughly doubling, often to a prime or power-of-two count) and **redistribute every element** into new buckets.

Rehashing is **O(n)**, but because capacity grows geometrically, it happens O(log n) times over n inserts, contributing O(n) total → **amortized O(1)** per insert. This is the same amortization argument as `vector` growth (Ch 45).

> **Reserve to avoid rehashes:** `m.reserve(n)` (or `m.rehash(buckets)`) pre-sizes the table so inserting n known elements triggers no rehash — a common performance tweak.

### 4.6 Complexity summary

| Operation | Average | Worst case |
|-----------|---------|-----------|
| insert | **O(1)** amortized | O(n) (all collide / rehash) |
| find | **O(1)** | O(n) |
| erase | **O(1)** | O(n) |
| iteration | O(n + buckets) | O(n + buckets) |

Worst case O(n) occurs when every key hashes to the same bucket (bad hash or adversarial input) — the chain becomes a linear list. Balanced trees (Ch 48) guarantee O(log n) *worst case* and keep keys **sorted**; that's their advantage over hashing.

### 4.7 `std::unordered_map` guarantees & iterator invalidation

- **Element order is unspecified** and can change on rehash.
- **References and pointers to elements are stable** — never invalidated by insert/erase (nodes are separately allocated). This is a key `unordered_map` property (unlike `vector`).
- **Iterators are invalidated by rehashing** (which insert can trigger); erase invalidates only the erased element's iterator.
- Average O(1); provides `bucket_count()`, `load_factor()`, `max_load_factor()`, `reserve()`, `rehash()`.

### 4.8 Custom keys: hashing user types

To use a user-defined type as a key you must provide:
1. **`operator==`** (or an `Equal` functor) — to compare keys in a bucket.
2. **A hash functor** — usually a specialization of `std::hash<Key>` or a custom type passed as the template's `Hash` parameter.

A robust way to combine field hashes is a **hash-combine** (as in Boost): `seed ^= h(field) + 0x9e3779b97f4a7c15 + (seed<<6) + (seed>>2)`. Never just add or XOR raw hashes (that collides badly).

### 4.9 Security: hash flooding

If the hash function is public and un-randomized, an attacker can craft many keys that all collide, forcing O(n) chains and turning O(1) operations into O(n²) — a **denial-of-service (DoS)** ("hash flooding"). Production runtimes (Python's `str` hash, Rust's default `SipHash`, Java's tree-ification of long buckets in `HashMap`) defend by **randomizing** the hash per process or degrading collisions to O(log n). `std::unordered_map`'s hash is *not* randomized by default — a known consideration for internet-facing C++ services.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Hashing a key to a bucket

```text
   key "cat"
      │  h("cat") = 7714829... (some large integer)
      ▼
   hash code  7714829
      │  index = hashcode % B      (B = number of buckets, here 8)
      ▼
   bucket index = 5
      │
      ▼
   buckets[5]  ← store here
```

### 5.2 Separate chaining

```text
 B = 8 buckets, each holds a linked list of {key,value} nodes

 index
   0 │ → (nullptr)
   1 │ → [ "sun" | 1 ] → (nullptr)
   2 │ → (nullptr)
   3 │ → [ "cat" | 9 ] → [ "dog" | 4 ] → (nullptr)   ← collision: both hash to 3
   4 │ → (nullptr)
   5 │ → [ "map" | 7 ] → (nullptr)
   6 │ → (nullptr)
   7 │ → [ "key" | 2 ] → (nullptr)

 find("dog"): index=3 → walk chain → compare "cat"(no) → "dog"(yes) → value 4
```

### 5.3 Open addressing (linear probing)

```text
 h("A")=2, h("B")=2 (collision), h("C")=3 (collision with B's probe)

 index:  0    1    2    3    4    5
       ┌────┬────┬────┬────┬────┬────┐
       │    │    │ A  │ B  │ C  │    │
       └────┴────┴────┴────┴────┴────┘
                   ▲    ▲    ▲
             A at 2   B wanted 2, taken → probe 3
                      C wanted 3, taken → probe 4
 → PRIMARY CLUSTERING: a full run makes later inserts probe farther.
```

### 5.4 Load factor & rehashing

```text
 Before (B=4, n=4, α=1.0)          After rehash (B=8, n=4, α=0.5)
   0 → [k0]                           0 → [k4]
   1 → [k1] → [k5]                    1 → [k1]
   2 → [k2]                           2 → [k2] → [k6]
   3 → [k3]                           3 →
                                      4 → [k0]
   insert k?  α would exceed 1.0      5 → [k5]
   → allocate 8 buckets, recompute    6 →
     EVERY key's index, redistribute  7 → [k3]
   (O(n) once; amortizes to O(1))
```

### 5.5 Hash table vs balanced tree (decision)

```text
        Need average O(1) lookup, no ordering?  ── yes ──► unordered_map (HASH)
                        │
                        no
                        ▼
        Need sorted order / range queries / worst-case O(log n)?
                        │
                       yes ──► map / set (BALANCED BST, Ch 48)
```

---

## 6. Syntax Reference

```cpp
#include <unordered_map>
#include <unordered_set>
#include <string>

// ---- unordered_map ----
std::unordered_map<std::string, int> m;
m["apple"] = 3;                 // insert-or-assign via operator[]
m.insert({"pear", 5});
m.emplace("plum", 7);
m.try_emplace("kiwi", 2);       // C++17: only inserts if absent (no temp value)
m.insert_or_assign("apple", 4); // C++17

if (auto it = m.find("pear"); it != m.end())   // C++17 init-statement
    std::cout << it->second;
bool has = m.contains("plum");  // C++20
m.count("kiwi");                // 0 or 1 (unique keys)
m.at("apple");                  // throws std::out_of_range if missing
m.erase("pear");
m.size(); m.empty();

// bucket / load-factor introspection
m.bucket_count(); m.load_factor(); m.max_load_factor();
m.reserve(1000);                // pre-size to avoid rehashes
m.rehash(2048);                 // set bucket count directly

// ---- unordered_set ----
std::unordered_set<int> s = {1, 2, 3};
s.insert(4); s.contains(2); s.erase(1);

// ---- custom key type ----
struct Point { int x, y; };
struct PointEq { bool operator()(const Point& a, const Point& b) const {
    return a.x == b.x && a.y == b.y; } };
struct PointHash { std::size_t operator()(const Point& p) const {
    std::size_t h = std::hash<int>{}(p.x);
    h ^= std::hash<int>{}(p.y) + 0x9e3779b97f4a7c15ULL + (h<<6) + (h>>2);
    return h; } };
std::unordered_map<Point, int, PointHash, PointEq> pm;
```

Alternatively, specialize `std::hash` so the default works:

```cpp
template <> struct std::hash<Point> {
    std::size_t operator()(const Point& p) const noexcept {
        std::size_t h = std::hash<int>{}(p.x);
        h ^= std::hash<int>{}(p.y) + 0x9e3779b97f4a7c15ULL + (h<<6) + (h>>2);
        return h;
    }
};
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile all with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — Basic `unordered_map` usage & the `find` idiom

```cpp
// umap_basic.cpp
#include <iostream>
#include <unordered_map>
#include <string>

int main() {
    std::unordered_map<std::string, int> age;
    age["Alice"] = 30;
    age.emplace("Bob", 25);
    age["Alice"] = 31;                    // update

    if (auto it = age.find("Bob"); it != age.end())
        std::cout << "Bob is " << it->second << '\n';

    std::cout << "contains Carol? " << std::boolalpha
              << age.contains("Carol") << '\n';    // C++20
    std::cout << "Alice is " << age.at("Alice") << '\n';
    std::cout << "size = " << age.size() << '\n';
    return 0;
}
```

Expected output:

```text
Bob is 25
contains Carol? false
Alice is 31
size = 2
```

### Example 2 — The `operator[]` insertion trap

```cpp
// umap_trap.cpp
#include <iostream>
#include <unordered_map>
#include <string>

int main() {
    std::unordered_map<std::string, int> m;
    // operator[] INSERTS a default (0) if the key is absent!
    if (m["ghost"] == 0)   // this just created "ghost" -> 0
        std::cout << "checked ghost; size now = " << m.size() << '\n';

    // Correct read-only check uses find/contains (no insertion):
    std::cout << "contains real? " << std::boolalpha
              << m.contains("real") << " size = " << m.size() << '\n';
    return 0;
}
```

Expected output:

```text
checked ghost; size now = 1
contains real? false size = 1
```

### Example 3 — Two-Sum in O(n) with a hash map

```cpp
// two_sum.cpp
#include <iostream>
#include <unordered_map>
#include <vector>

std::vector<int> twoSum(const std::vector<int>& nums, int target) {
    std::unordered_map<int, int> seen;      // value -> index
    for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
        int need = target - nums[i];
        if (auto it = seen.find(need); it != seen.end())
            return {it->second, i};
        seen[nums[i]] = i;
    }
    return {};
}

int main() {
    auto r = twoSum({2, 7, 11, 15}, 9);
    std::cout << r[0] << ' ' << r[1] << '\n';   // indices of 2 and 7
    return 0;
}
```

Expected output:

```text
0 1
```

### Example 4 — Group anagrams (hashing a sorted-key signature)

```cpp
// anagrams.cpp
#include <iostream>
#include <unordered_map>
#include <vector>
#include <string>
#include <algorithm>

int main() {
    std::vector<std::string> words = {"eat","tea","tan","ate","nat","bat"};
    std::unordered_map<std::string, std::vector<std::string>> groups;
    for (const auto& w : words) {
        std::string key = w;
        std::sort(key.begin(), key.end());   // anagrams share a sorted key
        groups[key].push_back(w);
    }
    for (const auto& [key, vec] : groups) {
        std::cout << "[";
        for (std::size_t i = 0; i < vec.size(); ++i)
            std::cout << vec[i] << (i + 1 < vec.size() ? "," : "");
        std::cout << "] ";
    }
    std::cout << '\n';
    return 0;
}
```

Expected output (group order is unspecified; contents are what matter — one possible order):

```text
[eat,tea,ate] [tan,nat] [bat] 
```

### Example 5 — Custom key type with a custom hash

```cpp
// custom_hash.cpp
#include <iostream>
#include <unordered_map>
#include <cstddef>

struct Point { int x, y; };
bool operator==(const Point& a, const Point& b) { return a.x == b.x && a.y == b.y; }

struct PointHash {
    std::size_t operator()(const Point& p) const noexcept {
        std::size_t h = std::hash<int>{}(p.x);
        h ^= std::hash<int>{}(p.y) + 0x9e3779b97f4a7c15ULL + (h << 6) + (h >> 2);
        return h;
    }
};

int main() {
    std::unordered_map<Point, std::string, PointHash> grid;
    grid[{0, 0}] = "origin";
    grid[{3, 4}] = "target";
    std::cout << grid.at({0, 0}) << ' ' << grid.at({3, 4}) << '\n';
    std::cout << "found (3,4)? " << std::boolalpha
              << grid.contains({3, 4}) << '\n';
    return 0;
}
```

Expected output:

```text
origin target
found (3,4)? true
```

### Example 6 — A hash map from scratch (separate chaining + rehash)

```cpp
// hashmap_scratch.cpp
#include <iostream>
#include <vector>
#include <list>
#include <utility>
#include <functional>

template <class K, class V, class Hash = std::hash<K>>
class HashMap {
    using Bucket = std::list<std::pair<K, V>>;
    std::vector<Bucket> buckets;
    std::size_t count = 0;
    Hash hasher;
    static constexpr double kMaxLoad = 1.0;

    std::size_t indexFor(const K& key, std::size_t nbuckets) const {
        return hasher(key) % nbuckets;
    }
    void rehashIfNeeded() {
        if (static_cast<double>(count) / buckets.size() <= kMaxLoad) return;
        std::vector<Bucket> fresh(buckets.size() * 2);
        for (auto& b : buckets)
            for (auto& kv : b)
                fresh[indexFor(kv.first, fresh.size())].push_back(std::move(kv));
        buckets.swap(fresh);
    }
public:
    explicit HashMap(std::size_t initial = 8) : buckets(initial) {}

    void put(const K& key, const V& value) {
        auto& chain = buckets[indexFor(key, buckets.size())];
        for (auto& kv : chain)
            if (kv.first == key) { kv.second = value; return; }   // update
        chain.emplace_back(key, value);
        ++count;
        rehashIfNeeded();
    }
    V* get(const K& key) {
        auto& chain = buckets[indexFor(key, buckets.size())];
        for (auto& kv : chain) if (kv.first == key) return &kv.second;
        return nullptr;
    }
    bool erase(const K& key) {
        auto& chain = buckets[indexFor(key, buckets.size())];
        for (auto it = chain.begin(); it != chain.end(); ++it)
            if (it->first == key) { chain.erase(it); --count; return true; }
        return false;
    }
    std::size_t size() const { return count; }
    std::size_t bucketCount() const { return buckets.size(); }
};

int main() {
    HashMap<std::string, int> m;
    m.put("a", 1); m.put("b", 2); m.put("c", 3);
    m.put("a", 10);                       // update
    std::cout << "a=" << *m.get("a") << " size=" << m.size() << '\n';
    std::cout << "missing? " << (m.get("z") == nullptr) << '\n';
    for (int i = 0; i < 50; ++i) m.put("k" + std::to_string(i), i);
    std::cout << "after 50 inserts: size=" << m.size()
              << " buckets=" << m.bucketCount() << " (rehashed)\n";
    m.erase("a");
    std::cout << "after erase a: get(a) null? " << (m.get("a") == nullptr) << '\n';
    return 0;
}
```

Expected output (bucket count is implementation-timing dependent but will have grown from 8 by doubling, e.g. 64):

```text
a=10 size=3
missing? 1
after 50 inserts: size=53 buckets=64 (rehashed)
after erase a: get(a) null? 1
```

### Example 7 — Introspecting load factor and rehashing on `std::unordered_map`

```cpp
// load_factor.cpp
#include <iostream>
#include <unordered_map>

int main() {
    std::unordered_map<int, int> m;
    std::cout << "start buckets=" << m.bucket_count()
              << " max_load=" << m.max_load_factor() << '\n';
    std::size_t lastBuckets = m.bucket_count();
    for (int i = 0; i < 100; ++i) {
        m[i] = i;
        if (m.bucket_count() != lastBuckets) {
            std::cout << "size=" << m.size()
                      << " -> rehash to buckets=" << m.bucket_count()
                      << " (load=" << m.load_factor() << ")\n";
            lastBuckets = m.bucket_count();
        }
    }
    return 0;
}
```

Expected output (exact bucket counts are library-specific; libstdc++ uses primes — the *shape* is a growing bucket count each time load nears 1.0):

```text
start buckets=1 max_load=1
size=2 -> rehash to buckets=3 (load=0.666667)
size=4 -> rehash to buckets=7 (load=0.571429)
size=8 -> rehash to buckets=13 (load=0.615385)
size=14 -> rehash to buckets=29 (load=0.482759)
size=30 -> rehash to buckets=59 (load=0.508475)
size=60 -> rehash to buckets=127 (load=0.472441)
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 3 — twoSum** on `nums = [2, 7, 11, 15]`, `target = 9`.

`seen` starts empty (`value → index`).

| i | nums[i] | need = 9 - nums[i] | `seen.find(need)`? | action | seen after |
|---|---------|--------------------|--------------------|--------|-----------|
| 0 | 2 | 7 | not found | insert 2→0 | {2:0} |
| 1 | 7 | 2 | **found** (2→0) | return {0, 1} | — |

Result `{0, 1}` — indices of 2 and 7, whose sum is 9. 

**Why O(n):** we make a single pass; each `find` and `insert` is average O(1); no nested loop. The brute-force check-all-pairs is O(n²). The hash map lets us ask "have I already seen the complement?" in constant time — the essence of the hashing speedup.

Now trace the **scratch HashMap** (`Example 6`) rehash logic with `initial = 8`, inserting keys until `count/buckets > 1.0`.

1. Buckets = 8, `kMaxLoad = 1.0`. Rehash triggers when `count > 8`.
2. After inserting the 9th distinct key, `count = 9`, `9/8 = 1.125 > 1.0` → rehash.
3. `rehashIfNeeded` allocates `fresh` with `8*2 = 16` buckets, recomputes `indexFor(key, 16)` for **every** existing key, moves each node into `fresh`, then `buckets.swap(fresh)`.
4. Now `9/16 = 0.5625 ≤ 1.0` → no immediate re-trigger. The table grew geometrically; the O(9) move cost is spread over the inserts, i.e., amortized O(1) each.
5. Continues doubling (16 → 32 → 64) as more keys arrive; by 53 elements the bucket count is 64 (`53/64 ≈ 0.83 ≤ 1.0`).

**Key invariant:** after every `put`, `count / buckets.size() ≤ kMaxLoad`, so the *average* chain length stays ≤ 1 and lookups stay O(1) on average.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (pre-C++11) | Modern (C++11/17/20) |
|--------|--------------------|----------------------|
| Hash container | none in standard (`std::map` = tree, O(log n)); vendor `hash_map` (non-standard) | `std::unordered_map`/`set`/`multimap`/`multiset` (C++11) |
| Membership test | `m.find(k) != m.end()` | `m.contains(k)` (C++20) |
| Insert without overwriting | `insert` (awkward with `[]`) | `try_emplace` (C++17, no temp value), `insert_or_assign` |
| Structured access | `it->first`, `it->second` | structured bindings: `for (auto& [k, v] : m)` (C++17) |
| Custom hash | function object typedef | lambda-in-decltype or `std::hash` specialization; `noexcept` hashers |
| Reserve | `rehash` | `reserve(n)` (element-count based) |

Modern idioms:

```cpp
#include <unordered_map>
std::unordered_map<int, int> m;
m.try_emplace(42, compute());   // compute() NOT called if 42 already present? (value still evaluated at call; but no temp pair built)
if (m.contains(42)) { /* ... */ }              // C++20
for (const auto& [key, value] : m) { /* ... */ } // C++17 structured bindings
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Hash map type | `std::unordered_map` | roll your own | `HashMap` | `std::collections::HashMap` | `dict` |
| Collision strategy | separate chaining | your choice | chaining + tree-ify long buckets (Java 8+) | open addressing (SwissTable-like) | open addressing |
| Default hash randomized? | **no** | n/a | partially (String hash fixed) | **yes** (SipHash) | **yes** (per-process seed) |
| Ordered variant | `std::map` (tree) | — | `TreeMap` | `BTreeMap` | `dict` preserves *insertion* order (3.7+) |
| Custom key needs | `hash` + `operator==` | — | `hashCode()` + `equals()` | `Hash` + `Eq` derive | `__hash__` + `__eq__` |
| Worst case | O(n) | — | O(log n) (tree-ified) | O(n) | O(n) |
| Reference stability | **stable** (nodes) | — | not guaranteed | not (moves on rehash) | not (values move) |

**Notes:** Java's `HashMap` converts a bucket to a red-black tree once it grows past 8 entries, capping worst case at O(log n). Rust and Python use open addressing (cache-friendly) with randomized hashing for DoS resistance. C++'s `unordered_map` prioritizes **reference stability** (nodes never move), which forces chaining and precludes the faster open-addressing layout — a reason many C++ shops use third-party flat hash maps.

---

## 11. Compiler Behavior & Memory Implications

- **Node-based layout.** `std::unordered_map` allocates each `{key,value}` pair in its own node (like a list node) plus a bucket array of pointers. This gives **stable references** but means **pointer chasing** (a cache miss per lookup step) and **many small allocations** — slower than a flat (open-addressing) map.
- **`sizeof`:** the map object itself is small (~56 bytes: bucket pointer, size, load factor, etc.); the data and bucket array live on the heap.
- **Bucket array growth:** on rehash, libstdc++ picks the next prime ≥ requested; libc++ uses a different policy. The prime helps distribute poorly-designed hashes (`% prime` mixes bits better than `% power-of-two`).
- **`std::hash` for integers is often the identity** (`hash(x) == x`) in libstdc++ — fast but means sequential integer keys can cluster; the prime bucket count compensates.
- **Custom hashers should be `noexcept`** where possible; a throwing hash complicates the strong exception guarantee and can pessimize the container.
- **False sharing & concurrency:** `std::unordered_map` is **not** thread-safe for concurrent writes; concurrent hash maps (e.g., `folly::ConcurrentHashMap`, `tbb::concurrent_hash_map`) shard buckets across locks/atomics.

---

## 12. Performance Considerations

- **`reserve(n)` before bulk inserts** eliminates all intermediate rehashes → often a 2–3× speedup for large fills.
- **Prefer a good hash.** A poor custom hash (e.g., returning a constant, or only XORing fields) collapses to O(n). Use hash-combine; make hashes depend on all fields with good mixing.
- **`unordered_map` vs `map`:** hashing wins for pure lookup workloads; `map` (tree) wins when you need sorted iteration, range queries, or predictable O(log n) worst case.
- **Consider open-addressing third-party maps** (`absl::flat_hash_map`, `ankerl::unordered_dense::map`, `robin_hood`) for hot paths — they store entries inline (no node allocation), giving far better cache behavior, at the cost of reference stability.
- **Avoid `operator[]` for lookups** — it inserts a default on miss (and needs a default-constructible value). Use `find`/`contains`/`at`.
- **Small maps:** for a handful of entries, a sorted `vector` of pairs (linear or binary search) can beat a hash map due to locality and zero allocation.
- **Measure `load_factor()`** in production if lookups are slow; a runaway load factor or degenerate hashing shows up here.

---

## 13. Common Mistakes

- **`operator[]` silently inserts.** `if (m["k"] == 0)` creates `"k"` with value 0. Use `find`/`contains` for read-only checks.
- **Bad custom hash** (constant, or naive `x ^ y`) → mass collisions → O(n). Use proper mixing; test the distribution.
- **`operator==` and hash disagree** — two "equal" keys hashing differently breaks the table (elements become unfindable). Ensure `a == b ⇒ hash(a) == hash(b)`.
- **Mutating a key after insertion** (via pointers/`const_cast`) changes its hash bucket → the element is lost. Keys must be immutable while stored.
- **Relying on iteration order** — it is unspecified and changes on rehash. Never depend on it.
- **Holding iterators across an insert** that triggers a rehash → invalidated iterators (UB). References/pointers survive, iterators don't.
- **Forgetting worst-case O(n)** in adversarial/DoS contexts (hash flooding) on internet-facing services.
- **Using a hash map when order matters** — then you need `std::map` and sorted iteration.
- **Assuming thread safety** — concurrent writes to `unordered_map` are data races.

---

## 14. Best Practices & Coding Standards

- **Default to `std::unordered_map`/`set`** for associative lookup unless you need ordering or worst-case guarantees (then `std::map`/`set`).
- **`reserve()`** when you know the size.
- **Use `find`/`contains`/`at`, not `operator[]`, for lookups**; reserve `operator[]` for insert-or-update.
- **Write hashers as `noexcept` functors** and combine fields with a proper hash-combine; keep `operator==` consistent with the hash.
- **Keep keys immutable** while they live in the table.
- **Prefer `try_emplace`/`insert_or_assign`** (C++17) to express intent precisely and avoid extra constructions.
- **For hot paths / large tables**, evaluate open-addressing hash maps (Abseil, `unordered_dense`).
- **For untrusted input**, use a randomized/keyed hash (SipHash) to resist flooding, or cap chain length.
- Follow Core Guidelines: prefer standard containers, and provide symmetric `hash`/`==` for custom keys.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "How does a hash table work?" — hash function → bucket → collision resolution → load factor → rehash → amortized O(1). Be able to draw §5.2.
- "What's the worst-case complexity and when does it happen?" — O(n) with all-collide or adversarial input; contrast with tree's O(log n).
- "Chaining vs open addressing — trade-offs?" — memory/locality/tombstones/load factor sensitivity.
- "Design a hash function for [type]" — combine fields, discuss distribution and avalanche.
- "Implement a hash map" — separate chaining with rehash (Example 6).
- "unordered_map vs map — when each?" — ordering, worst case, iteration.
- "Two-sum / group anagrams / subarray sum = k" — hashing to turn O(n²) into O(n).
- "What is hash flooding?" — DoS via crafted collisions; mitigation by randomized hashing.

**Real industry usage:**

- **Everywhere:** symbol tables in compilers, routing tables, caches, deduplication, database indexes (hash indexes), in-memory key-value stores (Redis hashes, Memcached).
- **Databases** use hash joins and hash aggregation; **networking** uses hash tables for connection tracking and flow lookup (often with DoS-hardened hashing).
- **High-performance C++** (search, ads, trading) frequently replaces `std::unordered_map` with open-addressing maps for cache efficiency.
- **Security:** TLS session caches, rate limiters, and any user-key-indexed structure must consider hash flooding.

---

## 16. FAQs

**Q: Is `std::unordered_map` always O(1)?**
A: **Average** O(1) with a good hash and bounded load factor. **Worst case** O(n) when many keys collide (bad hash or adversarial input).

**Q: Chaining or open addressing — which does `std::unordered_map` use?**
A: Effectively **separate chaining** (the standard requires bucket interfaces and stable node addresses). Open addressing is used by third-party flat maps.

**Q: Why does `operator[]` sometimes create entries?**
A: It returns a reference to the value, default-constructing one if the key is absent — so even a read like `m[k]` inserts. Use `find`/`contains` to avoid this.

**Q: What is the load factor and its default max?**
A: Load factor = elements / buckets. `max_load_factor()` defaults to **1.0**; exceeding it triggers a rehash.

**Q: Are references into an `unordered_map` stable?**
A: **Yes** — insert/erase never invalidate references/pointers to *other* elements (nodes don't move). Iterators can be invalidated by rehash.

**Q: How do I make my struct a hash-map key?**
A: Provide `operator==` and a hash functor (as the `Hash` template argument, or specialize `std::hash`). Combine field hashes with a proper mixing function.

**Q: `unordered_map` vs `map`?**
A: `unordered_map` (hash): average O(1), unordered. `map` (red-black tree, Ch 48): O(log n), sorted, supports range queries and ordered iteration.

**Q: What causes a hash-flooding DoS and how do I defend?**
A: An attacker sends keys crafted to collide, forcing O(n) chains → O(n²) overall. Defend with a randomized/keyed hash (SipHash) or by tree-ifying/capping long buckets.

**Q: Why prime bucket counts?**
A: `hash % prime` mixes bits better than `% power-of-two` (which just takes low bits), reducing clustering for weak hashes like the integer identity hash.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. Average time for `unordered_map::find` is:
   A) O(log n) B) O(1) C) O(n) D) O(n log n)
2. Worst-case time for `unordered_map::find` is:
   A) O(1) B) O(log n) C) O(n) D) O(√n)
3. Load factor is defined as:
   A) buckets/elements B) elements/buckets C) collisions/elements D) buckets²
4. Default `max_load_factor` for `std::unordered_map` is:
   A) 0.5 B) 0.75 C) 1.0 D) 2.0
5. Separate chaining stores collisions in:
   A) the next free slot B) a per-bucket list/container C) a second table D) tombstones
6. Linear probing suffers from:
   A) secondary clustering only B) primary clustering C) no clustering D) tombstone leaks
7. Rehashing is:
   A) O(1) B) O(log n) C) O(n) D) O(n²)
8. Which invalidates `unordered_map` iterators?
   A) reading B) a rehash (possibly on insert) C) `size()` D) nothing ever
9. References to `unordered_map` elements are:
   A) always invalidated on insert B) stable across insert/erase of others C) invalid after find D) never usable
10. `operator[]` on a missing key:
    A) throws B) returns end() C) inserts a default value D) is UB
11. `a == b` must imply:
    A) `hash(a) != hash(b)` B) `hash(a) == hash(b)` C) nothing D) same bucket count
12. Two different keys with the same hash is a:
    A) rehash B) collision C) tombstone D) bug
13. Open addressing needs tombstones to:
    A) save memory B) keep probe chains valid after erase C) speed up insert D) sort keys
14. `std::map` differs from `unordered_map` by being:
    A) faster always B) sorted, O(log n), tree-based C) hash-based D) unordered
15. `reserve(n)` on a hash map:
    A) sets size to n B) pre-sizes buckets to avoid rehash C) clears it D) sorts it
16. Hash flooding is a:
    A) memory leak B) DoS via crafted collisions C) rehash bug D) integer overflow
17. Best structure when you need ordered range queries:
    A) unordered_map B) map C) vector D) stack
18. `contains` was added in:
    A) C++11 B) C++14 C) C++17 D) C++20
19. A good hash function should be:
    A) slow and complex B) deterministic, uniform, fast C) random each call D) constant
20. `try_emplace` (C++17) differs from `emplace` by:
    A) always inserting B) not constructing the value if key exists C) returning void D) sorting

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<int,int> m; std::cout<<m["x"]; std::cout<<m.size(); }
```
2.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<char,int> m; for(char c:std::string("aabbbc")) m[c]++; std::cout<<m['b']; }
```
3.
```cpp
#include <iostream>
#include <unordered_set>
int main(){ std::unordered_set<int> s{1,2,2,3,3,3}; std::cout<<s.size(); }
```
4.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<int,int> m{{1,10}}; std::cout<<m.count(1)<<m.count(2); }
```
5.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<std::string,int> m; m["a"]=1; m.insert({"a",99}); std::cout<<m["a"]; }
```
6.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<std::string,int> m; m.insert_or_assign("a",1); m.insert_or_assign("a",2); std::cout<<m["a"]; }
```
7.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<int,int> m; m.try_emplace(1,5); m.try_emplace(1,9); std::cout<<m.at(1); }
```
8.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<int,int> m{{1,1},{2,2}}; std::cout<<m.contains(1)<<m.contains(3); }
```
9.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<int,int> m; m[1]=1;m[2]=2;m.erase(1); std::cout<<m.count(1)<<m.size(); }
```
10.
```cpp
#include <iostream>
#include <unordered_map>
int main(){ std::unordered_map<std::string,int> f; std::string s="banana";
  for(char c:s) f[std::string(1,c)]++; std::cout<<f["a"]<<f["n"]<<f["b"]; }
```

### 17.3 Debugging (10)

1. `if (m["key"] > 0) use();` unexpectedly grows the map. Why & fix?
2. Custom hash returns `0` always; the table is O(n). Fix?
3. Struct key uses a hash on `x` only, but `operator==` compares `x` and `y`; lookups miss. Why & fix?
4. Code stores an iterator, then inserts 10k elements, then dereferences it → crash. Why & fix?
5. `unordered_map<Point,int>` won't compile ("no matching hash"). Fix?
6. Two threads insert into one `unordered_map`; occasional corruption. Fix?
7. `for (auto [k,v] : m) v = 0;` doesn't change the map. Why & fix?
8. Program depends on iterating `unordered_map` in sorted order; breaks. Fix?
9. Bulk-loading 1M entries is slow with many rehashes. Fix?
10. Mutating a stored key via a non-const reference then failing to find it. Why & fix?

### 17.4 Coding (10)

1. Count word frequencies in a text and print the most frequent word.
2. First non-repeating character in a string (hash counts + second pass).
3. Detect if an array contains any duplicates using a hash set.
4. Intersection of two arrays (unique elements) using a hash set.
5. `subarraySumEqualsK`: count subarrays summing to k using a prefix-sum hash map.
6. Group anagrams (reimplement; use a count-signature key of length 26 instead of sorting).
7. Check if two strings are isomorphic using two hash maps.
8. LRU-cache lookup structure: a hash map from key to list-iterator (foundation for Ch 53).
9. Find the longest consecutive sequence in an unsorted array in O(n) using a hash set.
10. Implement `unordered_multiset<int>` behavior (counts) using `unordered_map<int,int>`.

### 17.5 Advanced Coding (5)

1. Implement an open-addressing hash map (linear probing) with tombstones, supporting `put`, `get`, `erase`, and rehash at load 0.7.
2. Implement a **consistent hashing** ring (for distributing keys across N nodes with minimal reshuffling when a node joins/leaves).
3. Implement a **Bloom filter** (k hash functions, m bits) with `add` and `possiblyContains`; discuss false positives.
4. Implement `HashMap` with **Robin Hood hashing** (track probe distance, swap on insert to equalize).
5. Build a fixed-size **hash-based LRU cache** combining `unordered_map` + intrusive doubly linked list, O(1) `get`/`put` (bridge to Ch 53).

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Design a URL-shortening key store handling 100k lookups/sec. Which structure, and how do you keep tail latency low?" *(Hash map + reserve + open-addressing; discuss worst-case & DoS.)*
2. **(Amazon-style)** "Deduplicate a stream of a billion events with limited memory. Exact vs approximate?" *(Bloom filter / HyperLogLog trade-offs vs exact hash set.)*
3. **(Meta-style)** "Two-sum, then k-sum. How does hashing help and where does it stop helping?"
4. **(Bloomberg/HFT-style)** "Your `std::unordered_map<int,Order>` lookups are a latency hotspot. What do you change?" *(Flat/open-addressing map, reserve, better hash, or a direct-indexed array if key space is dense.)*
5. **(Security-style)** "An attacker is sending crafted keys and your service slows to a crawl. Diagnose and fix." *(Hash flooding; switch to keyed/randomized hash or cap bucket length.)*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑C, 3‑B, 4‑C, 5‑B, 6‑B, 7‑C, 8‑B, 9‑B, 10‑C, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑D, 19‑B, 20‑B.

**Output Prediction:**
1. `01` — `m["x"]` default-inserts 0 (prints 0), size becomes 1.
2. `3` — three 'b's.
3. `3` — set keeps unique {1,2,3}.
4. `10` — count(1)=1, count(2)=0.
5. `1` — `insert` does **not** overwrite an existing key; value stays 1.
6. `2` — `insert_or_assign` overwrites.
7. `5` — `try_emplace` doesn't overwrite existing key 1.
8. `10` — contains(1)=true(1), contains(3)=false(0).
9. `01` — count(1)=0 after erase, size=1.
10. `312` — 'a' appears 3, 'n' 2, 'b' 1.

**Debugging:**
1. `operator[]` inserts a default 0 for a missing key. Use `if (auto it=m.find("key"); it!=m.end() && it->second>0)`.
2. Constant hash → all keys in one bucket. Implement a real mixing hash.
3. Hash must be consistent with equality: equal keys must hash equal, but here `(1,2)` and `(1,9)` hash the same yet `==` differs — that's fine; the bug is the *reverse*: keys equal under `==` must hash equal. If hash ignores `y` that's actually OK for correctness (just more collisions). The real miss bug is usually the opposite: hash uses `y` but `==` ignores it, or vice versa. Fix: make hash and `==` use the **same** fields.
4. Insertion triggered a rehash, invalidating the stored **iterator**. Re-`find` after inserts, or store a **reference/pointer** (those stay valid), or `reserve` up front.
5. No `std::hash<Point>`. Provide a `PointHash` functor (3rd template arg) or specialize `std::hash<Point>`, plus `operator==`.
6. Data race — `unordered_map` isn't thread-safe for concurrent writes. Use a mutex or a concurrent hash map.
7. Structured binding `auto [k,v]` copies; use `auto& [k,v]` to modify in place.
8. `unordered_map` has no order. Use `std::map`, or copy to a vector and sort.
9. Rehashes on every growth. Call `m.reserve(1'000'000)` before loading.
10. Mutating the key changes its hash/bucket, so `find` looks in the wrong bucket. Keys must be immutable while stored; erase + re-insert to change a key.

**Coding (reference sketches):**
1. `unordered_map<string,int> freq; for(w) freq[w]++;` then scan for max.
2.
```cpp
char firstUniq(const std::string& s){ std::unordered_map<char,int> c; for(char ch:s)c[ch]++;
  for(char ch:s) if(c[ch]==1) return ch; return '\0'; }
```
3. `unordered_set<int> seen; for(x){ if(!seen.insert(x).second) return true;} return false;`
4. Put array A in a set; for each element of B, if in set, add to result set.
5.
```cpp
int subarraySum(const std::vector<int>& a,int k){ std::unordered_map<int,int> cnt{{0,1}};
  int sum=0,res=0; for(int x:a){ sum+=x; res+=cnt[sum-k]; cnt[sum]++; } return res; }
```
6. Signature = `std::array<int,26>` counts converted to a string key; group by it.
7. Two maps s→t and t→s; each char pair must be consistent both ways.
8. `unordered_map<int, list<pair<int,int>>::iterator>`; see Ch 53 for the full LRU.
9.
```cpp
int longestConsec(const std::vector<int>& a){ std::unordered_set<int> s(a.begin(),a.end()); int best=0;
  for(int x:s){ if(!s.count(x-1)){ int y=x,len=1; while(s.count(y+1)){++y;++len;} best=std::max(best,len);} } return best; }
```
10. `unordered_map<int,int> counts;` insert = `++counts[x]`; erase-one = `if(--counts[x]==0) counts.erase(x)`; `count(x)` = `counts[x]`.

**Advanced (sketches):**
1. Open addressing: arrays of `state{EMPTY,FULL,TOMB}`, `key`, `value`. `put`: probe linearly to a FULL-with-same-key (update) or first EMPTY/TOMB (insert); rehash when `(full+tomb)/cap > 0.7`. `erase`: mark TOMB. `get`: probe until EMPTY.
2. Consistent hashing: place N·V virtual nodes on a `[0, 2³²)` ring (sorted map of hash→node); a key maps to the first node clockwise (`ring.lower_bound(h)`, wrap). Adding a node only remaps keys in its arc.
3. Bloom filter: `vector<bool> bits(m)`; `add`: set `bits[h_i(key)%m]` for i=1..k; `possiblyContains`: all k bits set → "maybe", any unset → "definitely no". False-positive rate ≈ `(1-e^{-kn/m})^k`.
4. Robin Hood: on insert, track each entry's probe distance; if the incoming element's distance exceeds the resident's, swap and continue inserting the poorer one — equalizes variance, bounds worst-case probes.
5. See Chapter 53 for the full O(1) LRU (hash map of key → list iterator + splice to front).

---

## 18. Memory Tricks

- **"Hash → Bucket → Chain."** Compute the hash, mod to a bucket, resolve collisions in the chain.
- **"Load factor = fullness"** (elements ÷ buckets); cross 1.0 → **rehash** (double + redistribute).
- **"Chaining = lists per bucket; Open = probe for a slot."**
- **"Equal keys, equal hash"** — the golden rule of custom hashers.
- **"`[]` inserts, `find` doesn't."**
- **"Average O(1), worst O(n)"** — the two-line complexity answer.
- **"Prime buckets mix bad hashes."**
- **"Randomize the hash to stop flooding."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A hash table stores `key → value` and achieves **average O(1)** insert/find/erase by using a **hash function** to map each key to a **bucket index** (`h(key) mod B`). Because more keys than buckets means collisions are inevitable (pigeonhole/birthday paradox), the table needs a collision strategy: **separate chaining** (each bucket holds a list of entries — what `std::unordered_map` uses, giving stable references) or **open addressing** (entries live in the array; probe on collision — cache-friendly, used by fast third-party maps, needs tombstones and low load). The **load factor** (elements ÷ buckets) governs performance; crossing `max_load_factor` (default 1.0) triggers an O(n) **rehash** that doubles buckets and redistributes everything, amortizing to O(1) per insert. Worst case is O(n) when all keys collide, whether from a poor hash or an adversarial **hash-flooding** attack — hence production hashers randomize. Custom key types need a hash functor and a consistent `operator==` (equal keys must hash equally). Choose `unordered_map` for pure lookup speed and `std::map` (a balanced tree, Ch 48) when you need ordering, range queries, or worst-case O(log n). Hashing turns many O(n²) problems (two-sum, anagrams, subarray-sum) into O(n).

**Pointer-based recap:**
- → **Hash function:** deterministic, uniform, fast, avalanche; `index = h(key) % B`.
- → **Collisions** inevitable (pigeonhole); resolve by **chaining** (lists) or **open addressing** (probing + tombstones).
- → **`std::unordered_map`** = chaining, **stable references**, average O(1), worst O(n).
- → **Load factor** = n/buckets; > max_load (1.0) ⇒ **rehash** (O(n), amortizes to O(1)).
- → **`reserve(n)`** to avoid rehashes on bulk load.
- → **Custom key** needs hash functor + `operator==`; **equal ⇒ equal hash**; combine fields, don't just XOR.
- → **`operator[]` inserts** on miss; use `find`/`contains`/`at` for lookups.
- → **Iterators** invalidated by rehash; **references/pointers stable**.
- → **Hash flooding** = DoS via crafted collisions ⇒ randomized/keyed hashing.
- → **unordered_map (hash)** vs **map (tree)**: speed/unordered vs sorted/worst-case bound.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── HASH TABLES CHEAT SHEET ────────────────────────┐
│ IDEA:  index = hash(key) % buckets  → average O(1) insert/find/erase     │
│ COLLISIONS (inevitable):                                                 │
│   Separate chaining  → bucket holds a list (std::unordered_map)          │
│   Open addressing    → probe: linear / quadratic / double hash + TOMB    │
│ LOAD FACTOR α = n / buckets;  α > max_load_factor(1.0) ⇒ REHASH (O(n))    │
│   rehash = 2x buckets + recompute every key → amortized O(1) per insert  │
│                                                                          │
│ COMPLEXITY:   avg O(1)   |   worst O(n) (all collide / adversarial)      │
│ std::unordered_map: chaining, references STABLE, iterators die on rehash │
│ std::map (Ch48): red-black tree, O(log n), SORTED, range queries         │
│                                                                          │
│ CUSTOM KEY:  provide Hash functor + operator==  (equal ⇒ equal hash)     │
│   combine: h ^= hi + 0x9e3779b97f4a7c15 + (h<<6) + (h>>2)                 │
│ operator[] INSERTS default on miss → use find/contains/at for lookups    │
│ reserve(n) before bulk insert to skip rehashes                           │
│ SECURITY: un-randomized hash → hash-flooding DoS → use keyed/random hash │
│                                                                          │
│ PATTERNS: two-sum, group anagrams, subarray-sum=k, dedup, freq counts    │
│   (hashing turns O(n^2) → O(n) by "have I seen X?" in O(1))              │
└──────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Hash table* = key→bucket via hash, average O(1), worst O(n).
- *Collision* fixes = chaining (lists) or open addressing (probing).
- *Load factor* > max ⇒ rehash (double, O(n), amortized O(1)).
- *`unordered_map`* = chaining, stable refs; *`map`* = sorted tree, O(log n).
- *Custom key* = hash + `==`, equal keys hash equal.
- *`operator[]`* inserts on miss; use `find`.
- *Hash flooding* = collision DoS ⇒ randomize the hash.

---

*End of Chapter 47. Next: [Chapter 48 — Trees, BST, AVL & Red-Black Trees](ch48-trees-bst-avl-rbt.md).*
