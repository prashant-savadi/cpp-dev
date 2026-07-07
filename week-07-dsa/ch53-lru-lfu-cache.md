# Chapter 53 — LRU / LFU Cache

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 25–40 min | **Importance:** 10/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 45 (Doubly Linked Lists), Ch 47 (Hash Tables), Ch 48 (BST — for comparison), Ch 49 (Heaps — for comparison)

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

- Explain what a **cache** is, why it needs an **eviction policy**, and define **LRU** (Least Recently Used) and **LFU** (Least Frequently Used).
- Design and implement an **LRU cache with O(1) `get` and `put`** using a **hash map + doubly linked list**, and articulate exactly why each piece is needed.
- Implement the same LRU with `std::list` + `std::unordered_map<key, list::iterator>` and with `std::list::splice`.
- Design and implement an **LFU cache with O(1) `get` and `put`** using **frequency buckets** (hash map + per-frequency doubly linked lists + a `minFreq` pointer).
- Compare LRU, LFU, FIFO, and other policies, and reason about **hit rate**, **thrashing**, and workload fit.
- Discuss real-world caching (CPU caches, CDNs, databases, `memcached`/Redis) and thread-safety considerations.

---

## 2. Prerequisites

- **Chapter 45 — Doubly Linked Lists:** O(1) insertion/removal given a node; sentinel/dummy nodes.
- **Chapter 47 — Hash Tables:** average O(1) `find`/`insert`/`erase`, and the crucial fact that `unordered_map` **references/iterators to elements stay valid** across other insertions/erasures.
- **Chapter 48 / 49 (for comparison):** balanced BSTs and heaps as alternative (slower) eviction structures.

All caching terms (eviction, hit/miss, recency, frequency, capacity) are defined here.

---

## 3. Intuition & Real-World Analogy

### The problem caches solve

Fast memory is small and expensive; slow storage is big and cheap. A **cache** keeps a small set of recently/frequently useful items in fast storage so most requests are served quickly (a **hit**) instead of hitting slow storage (a **miss**). Because the cache is **bounded**, when it fills up you must **evict** something to make room — and *which* item you evict (the **eviction policy**) determines your hit rate.

### Analogy 1 — Your desk (LRU)

Your desk holds only a few books. When you need a new one and the desk is full, you put away the book you **haven't touched in the longest time** — the least recently used. Every time you use a book, you move it to the top of the pile so it's "freshly used." That "move to top on use, discard the bottom when full" behavior is **LRU**.

### Analogy 2 — A vending machine restock (LFU)

A vending machine has limited slots. To decide what to remove when adding a new product, the operator drops the item that **sells least often** — the least frequently used — regardless of when it last sold. That "count uses, evict the rarest" behavior is **LFU**. (Tie-break among equally-rare items by recency.)

### Analogy 3 — Why hash map + doubly linked list (the LRU engine)

To make LRU O(1) you need two abilities at once:
1. **Find any item instantly by key** → a **hash map**.
2. **Reorder "most/least recently used" instantly, and remove the least recent in O(1)** → a **doubly linked list** (move a known node to the front, pop from the back — both O(1) because a DLL node knows its neighbors).

Neither structure alone suffices: a hash map has no order; a linked list has no fast lookup. The map stores `key → node pointer`, so you can jump to the exact list node and splice it in O(1). This map+DLL combo is *the* classic systems-design data structure and one of the most-asked interview problems.

> **Why this exists:** caching is everywhere (CPU, OS, web, DB), and the map+DLL LRU is the canonical way to get O(1) recency management. LFU generalizes it to frequency, and both are staples of both coding and system-design rounds.

---

## 4. Complete Explanation (Theory)

### 4.1 Caches and eviction policies

A **cache** maps keys to values with a fixed **capacity**. Operations:
- **`get(key)`**: return the value if present (a **hit**) or signal absence (a **miss**).
- **`put(key, value)`**: insert/update; if inserting exceeds capacity, **evict** one item per the policy.

Common eviction policies:

| Policy | Evicts | Good when |
|--------|--------|-----------|
| **LRU** (Least Recently Used) | the item unused for the longest time | recent access predicts future access (temporal locality) — the common case |
| **LFU** (Least Frequently Used) | the item with the fewest accesses | popularity is stable over time |
| **FIFO** (First In First Out) | the oldest inserted item | simple; ignores access pattern |
| **MRU** (Most Recently Used) | the most recently used | cyclic scans where recent items won't be reused |
| **Random** | a random item | cheap, surprisingly decent, no metadata |
| **TTL** (time-based) | expired items | data has a natural freshness window |

LRU is the default choice because most workloads exhibit **temporal locality** (recently used → likely used again).

### 4.2 LRU with hash map + doubly linked list (O(1))

**Structure:**
- A **doubly linked list** of nodes, each holding `{key, value}`. The **front** = most recently used (MRU); the **back** = least recently used (LRU). Use **head and tail sentinel (dummy) nodes** to avoid null-checks.
- A **hash map** `key → pointer/iterator to that node`.

**Operations (all O(1)):**
- **`get(key)`**: if the key isn't in the map → miss (return sentinel). If present, **move its node to the front** (mark as most recently used) and return its value.
- **`put(key, value)`**: if the key exists, update its value and move to front. Otherwise create a node at the front and add to the map; if size now exceeds capacity, **remove the back node** (the LRU item) and erase its key from the map.

Every operation is a constant number of hash-map lookups and DLL splices → **O(1)** average.

**Why the DLL (not a singly linked list)?** Removing a node from the middle (to move it to the front) needs O(1) access to its *predecessor*; a doubly linked node stores `prev`, so `node->prev->next = node->next; node->next->prev = node->prev` is O(1). A singly linked list would need O(n) to find the predecessor.

**Why the hash map?** Without it, finding the node for a key is O(n). The map stores the node pointer so lookup is O(1).

### 4.3 Using `std::list` + `std::unordered_map` + `splice`

`std::list` is a doubly linked list. `std::list::splice` moves a node from one position to another in **O(1)** without invalidating the node's iterator (a key property!). So a clean LRU is:
- `std::list<pair<Key,Value>> order;` (front = MRU).
- `std::unordered_map<Key, list::iterator> map;`.
- `get`: `map.find`; if hit, `order.splice(order.begin(), order, it->second)` to move the node to front; return value.
- `put`: update or insert at front; on overflow, erase `order.back()`'s key from the map and `pop_back`.

Because `list` iterators remain valid across splices and other operations, the map's stored iterators stay correct — this is the idiomatic C++ LRU.

### 4.4 LFU with O(1) get/put (frequency buckets)

LFU is harder because you must evict the **least frequently used**, breaking ties by **least recently used** among equal frequencies. The O(1) design:

- **`keyToNode`**: `key → node {key, value, freq}`.
- **`freqToList`**: `frequency → doubly linked list of nodes` with that frequency (front = most recently used at that frequency, back = least recently used).
- **`minFreq`**: the current minimum frequency present (so eviction is O(1)).

**Operations (all O(1)):**
- **`get(key)`**: if absent → miss. If present, remove the node from `freqToList[freq]`, increment its `freq`, append it to `freqToList[freq+1]`. If the old list became empty **and** `freq == minFreq`, increment `minFreq`. Return value.
- **`put(key, value)`**: if present, update value and do the same freq-bump as `get`. If absent and at capacity, evict the **back** of `freqToList[minFreq]` (least frequent, and among those least recent). Insert the new node with `freq = 1`, add to `freqToList[1]`, set `minFreq = 1`.

The `minFreq` pointer + per-frequency lists make both the frequency bump and the eviction O(1). This is a well-known "hard" interview design (LeetCode 460).

### 4.5 Complexity and comparison

| Structure | get | put | eviction | notes |
|-----------|-----|-----|----------|-------|
| **LRU (map + DLL)** | O(1) | O(1) | O(1) (pop back) | canonical |
| **LFU (map + freq buckets + minFreq)** | O(1) | O(1) | O(1) (back of minFreq list) | more state |
| LRU via balanced BST/timestamp | O(log n) | O(log n) | O(log n) | simpler to code, slower |
| LFU via min-heap of counts | O(log n) | O(log n) | O(log n) | heap can't O(1) update-key cleanly |

**Why not a heap for LFU?** A min-heap gives O(log n) get/put and awkward "increase-key," and O(n) to find an arbitrary node. The frequency-bucket design achieves O(1) by exploiting that frequencies increase by exactly 1 and ties break by recency (a per-frequency LRU list).

### 4.6 Hit rate, thrashing, and workload fit

- **Hit rate** = hits / (hits + misses). The whole point of a good policy is to maximize it.
- **Thrashing:** when the working set exceeds capacity and every access misses (e.g., a sequential scan larger than the cache under LRU) — LRU degrades badly here; policies like **MRU** or scan-resistant variants (**LRU-K**, **ARC**, **2Q**, **LIRS**) help.
- **LRU vs LFU:** LRU adapts fast to changing hot sets but can be fooled by one-off scans; LFU protects long-term-popular items but adapts slowly and can keep stale-but-once-popular items (mitigated by **aging**/decay — **LFU with dynamic aging**).
- **Real caches** often use approximations: CPU caches use pseudo-LRU (tree-PLRU) because true LRU is expensive in hardware; databases and CDNs use ARC/2Q/LFU variants.

### 4.7 Thread safety (awareness)

The structures above are **not** thread-safe. Concurrent caches use a lock (coarse mutex), **sharding** (split the key space into N independently-locked caches to reduce contention), or lock-free/segmented designs (e.g., Caffeine's async LRU with ring buffers, `memcached`'s item locks). Interviewers may ask "how would you make this thread-safe?" — sharding + per-shard mutex is a strong answer.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 LRU: hash map + doubly linked list

```text
        MRU (front)                              LRU (back)
   head ⇄ [k2|v2] ⇄ [k5|v5] ⇄ [k1|v1] ⇄ [k9|v9] ⇄ tail   (sentinels head/tail)

   hash map:  k1 → •───────────────────┐
              k2 → •──┐                 │
              k5 → •──┼──┐              │
              k9 → •──┼──┼──────────────┼───┐
                      ▼  ▼              ▼   ▼
                   (points directly at each list node → O(1) jump)

 get(k1): map finds node, splice it to FRONT (now MRU). Return v1.
 put new when full: remove tail's predecessor (LRU), erase its key from map.
```

### 5.2 LRU `get(k1)` — move to front

```text
 before:  head ⇄ k2 ⇄ k5 ⇄ [k1] ⇄ k9 ⇄ tail
 unlink k1: k5.next=k9, k9.prev=k5
 insert k1 after head:
 after:   head ⇄ [k1] ⇄ k2 ⇄ k5 ⇄ k9 ⇄ tail    (k1 is now MRU; O(1) splices)
```

### 5.3 LRU eviction on `put` when full

```text
 capacity 3, cache full: head ⇄ C ⇄ B ⇄ A ⇄ tail   (A = LRU)
 put(D):  evict A → head ⇄ C ⇄ B ⇄ tail, erase key A from map
          insert D at front → head ⇄ D ⇄ C ⇄ B ⇄ tail
```

### 5.4 LFU: frequency buckets + minFreq

```text
 freqToList:
   freq 1: head ⇄ [k7] ⇄ [k3] ⇄ tail        ← minFreq = 1; back (k3) is evicted first
   freq 2: head ⇄ [k1] ⇄ tail
   freq 4: head ⇄ [k9] ⇄ tail

 keyToNode: k7→•(freq1)  k3→•(freq1)  k1→•(freq2)  k9→•(freq4)

 get(k7): remove from freq1 list, freq→2, append to freq2 list.
          freq1 still has k3 → minFreq stays 1.
 put(new) when full: evict BACK of freqToList[minFreq=1] = k3 (least freq, least recent).
```

### 5.5 LFU frequency bump raising minFreq

```text
 freq1: head ⇄ [k3] ⇄ tail    (only k3)      minFreq=1
 get(k3): remove k3 from freq1 (now empty), freq→2, append to freq2.
          freq1 empty AND freq==minFreq → minFreq becomes 2.
 freq2: head ⇄ [k3] ⇄ tail                    minFreq=2
```

### 5.6 LRU vs LFU on the same trace

```text
 capacity 2; access: A A B C  (C causes eviction)

 LRU:  after A A → {A};  B → {A,B};  C evicts A (A least recently used) → {B,C}
 LFU:  after A A → A.freq=2;  B.freq=1;  C: evict B (freq1 < A freq2) → {A,C}
 → LRU keeps recent B; LFU keeps popular A. Different survivors!
```

---

## 6. Syntax Reference

```cpp
// ---- Idiomatic LRU: std::list + unordered_map + splice ----
#include <list>
#include <unordered_map>
#include <utility>

class LRUCache {
    int cap;
    std::list<std::pair<int,int>> items;                     // front = MRU; (key,value)
    std::unordered_map<int, std::list<std::pair<int,int>>::iterator> map;
public:
    explicit LRUCache(int capacity) : cap(capacity) {}
    int get(int key);
    void put(int key, int value);
};

// key operations:
// items.splice(items.begin(), items, it);   // move node it to front, O(1), iterator stays valid
// items.push_front({key, value});
// map[items.back().first]; items.pop_back(); // evict LRU

// ---- LFU sketch ----
#include <list>
#include <unordered_map>
struct LFUNode { int key, value, freq; };
// std::unordered_map<int, std::list<LFUNode>::iterator> keyToNode;
// std::unordered_map<int, std::list<LFUNode>> freqToList;
// int minFreq;
```

The C++ standard library has **no** built-in LRU/LFU cache; you build one from `list` + `unordered_map`.

---

## 7. Worked Examples (Copyable, Compilable)

> Compile all with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — LRU cache with `std::list` + `unordered_map` + `splice`

```cpp
// lru_stl.cpp
#include <iostream>
#include <list>
#include <unordered_map>
#include <utility>

class LRUCache {
    int cap;
    std::list<std::pair<int,int>> items;                       // front = MRU
    std::unordered_map<int, std::list<std::pair<int,int>>::iterator> map;
public:
    explicit LRUCache(int capacity) : cap(capacity) {}

    int get(int key) {
        auto it = map.find(key);
        if (it == map.end()) return -1;                        // miss
        items.splice(items.begin(), items, it->second);        // move to front (O(1))
        return it->second->second;
    }
    void put(int key, int value) {
        auto it = map.find(key);
        if (it != map.end()) {                                 // update existing
            it->second->second = value;
            items.splice(items.begin(), items, it->second);
            return;
        }
        if (static_cast<int>(items.size()) == cap) {           // evict LRU (back)
            map.erase(items.back().first);
            items.pop_back();
        }
        items.push_front({key, value});
        map[key] = items.begin();
    }
};

int main() {
    LRUCache c(2);
    c.put(1, 10);
    c.put(2, 20);
    std::cout << c.get(1) << '\n';   // 10 (1 becomes MRU)
    c.put(3, 30);                    // capacity 2 → evict LRU (key 2)
    std::cout << c.get(2) << '\n';   // -1 (evicted)
    c.put(4, 40);                    // evict LRU (key 1)
    std::cout << c.get(1) << '\n';   // -1
    std::cout << c.get(3) << '\n';   // 30
    std::cout << c.get(4) << '\n';   // 40
    return 0;
}
```

Expected output:

```text
10
-1
-1
30
40
```

### Example 2 — LRU cache from scratch (hand-rolled doubly linked list + sentinels)

```cpp
// lru_scratch.cpp
#include <iostream>
#include <unordered_map>

class LRUCache {
    struct Node {
        int key, value;
        Node* prev = nullptr;
        Node* next = nullptr;
        Node(int k, int v) : key(k), value(v) {}
    };
    int cap;
    Node* head;   // sentinel: head->next = MRU
    Node* tail;   // sentinel: tail->prev = LRU
    std::unordered_map<int, Node*> map;

    void remove(Node* n) { n->prev->next = n->next; n->next->prev = n->prev; }
    void addFront(Node* n) {
        n->next = head->next; n->prev = head;
        head->next->prev = n; head->next = n;
    }
public:
    explicit LRUCache(int capacity) : cap(capacity) {
        head = new Node(0, 0);
        tail = new Node(0, 0);
        head->next = tail; tail->prev = head;
    }
    ~LRUCache() {
        Node* p = head;
        while (p) { Node* nxt = p->next; delete p; p = nxt; }
    }
    int get(int key) {
        auto it = map.find(key);
        if (it == map.end()) return -1;
        Node* n = it->second;
        remove(n); addFront(n);                 // mark most recently used
        return n->value;
    }
    void put(int key, int value) {
        auto it = map.find(key);
        if (it != map.end()) {
            it->second->value = value;
            remove(it->second); addFront(it->second);
            return;
        }
        if (static_cast<int>(map.size()) == cap) {
            Node* lru = tail->prev;             // least recently used
            remove(lru); map.erase(lru->key); delete lru;
        }
        Node* n = new Node(key, value);
        addFront(n); map[key] = n;
    }
};

int main() {
    LRUCache c(2);
    c.put(1, 1);
    c.put(2, 2);
    std::cout << c.get(1) << '\n';   // 1
    c.put(3, 3);                     // evicts key 2
    std::cout << c.get(2) << '\n';   // -1
    c.put(4, 4);                     // evicts key 1
    std::cout << c.get(1) << '\n';   // -1
    std::cout << c.get(3) << '\n';   // 3
    std::cout << c.get(4) << '\n';   // 4
    return 0;
}
```

Expected output:

```text
1
-1
-1
3
4
```

### Example 3 — LFU cache with O(1) get/put (frequency buckets)

```cpp
// lfu.cpp
#include <iostream>
#include <list>
#include <unordered_map>

class LFUCache {
    struct Node { int key, value, freq; };
    int cap;
    int minFreq = 0;
    std::unordered_map<int, std::list<Node>::iterator> keyToNode;
    std::unordered_map<int, std::list<Node>> freqToList;   // freq → LRU list (front=recent)

    void touch(std::list<Node>::iterator it) {             // bump frequency by 1
        int key = it->key, val = it->value, f = it->freq;
        freqToList[f].erase(it);
        if (freqToList[f].empty()) {
            freqToList.erase(f);
            if (minFreq == f) ++minFreq;
        }
        freqToList[f + 1].push_front({key, val, f + 1});
        keyToNode[key] = freqToList[f + 1].begin();
    }
public:
    explicit LFUCache(int capacity) : cap(capacity) {}

    int get(int key) {
        auto it = keyToNode.find(key);
        if (it == keyToNode.end()) return -1;
        int val = it->second->value;
        touch(it->second);
        return val;
    }
    void put(int key, int value) {
        if (cap <= 0) return;
        auto it = keyToNode.find(key);
        if (it != keyToNode.end()) {
            it->second->value = value;
            touch(it->second);
            return;
        }
        if (static_cast<int>(keyToNode.size()) == cap) {   // evict least-freq, least-recent
            auto& lst = freqToList[minFreq];
            keyToNode.erase(lst.back().key);
            lst.pop_back();
            if (lst.empty()) freqToList.erase(minFreq);
        }
        minFreq = 1;
        freqToList[1].push_front({key, value, 1});
        keyToNode[key] = freqToList[1].begin();
    }
};

int main() {
    LFUCache c(2);
    c.put(1, 1);
    c.put(2, 2);
    std::cout << c.get(1) << '\n';   // 1  (freq of 1 → 2)
    c.put(3, 3);                     // capacity 2: evict key 2 (freq 1) not key 1 (freq 2)
    std::cout << c.get(2) << '\n';   // -1 (evicted)
    std::cout << c.get(3) << '\n';   // 3  (freq of 3 → 2)
    c.put(4, 4);                     // tie freq: keys 1 and 3 both freq 2; evict LRU among them = 1
    std::cout << c.get(1) << '\n';   // -1
    std::cout << c.get(3) << '\n';   // 3
    std::cout << c.get(4) << '\n';   // 4
    return 0;
}
```

Expected output:

```text
1
-1
3
-1
3
4
```

### Example 4 — Measuring hit rate: LRU vs FIFO on a trace

```cpp
// hit_rate.cpp
#include <iostream>
#include <list>
#include <unordered_map>
#include <unordered_set>
#include <vector>
#include <utility>

struct LRU {
    int cap; std::list<int> order; std::unordered_map<int, std::list<int>::iterator> pos;
    explicit LRU(int c): cap(c) {}
    bool access(int k) {                       // returns true on HIT
        auto it = pos.find(k);
        if (it != pos.end()) { order.splice(order.begin(), order, it->second); return true; }
        if ((int)order.size() == cap) { pos.erase(order.back()); order.pop_back(); }
        order.push_front(k); pos[k] = order.begin();
        return false;
    }
};

struct FIFO {
    int cap; std::list<int> order; std::unordered_set<int> in;
    explicit FIFO(int c): cap(c) {}
    bool access(int k) {
        if (in.count(k)) return true;          // hit (no reordering in FIFO)
        if ((int)order.size() == cap) { in.erase(order.back()); order.pop_back(); }
        order.push_front(k); in.insert(k);
        return false;
    }
};

int main() {
    std::vector<int> trace = {1,2,3,1,2,4,1,2,5,1,2};
    LRU lru(3); FIFO fifo(3);
    int lh = 0, fh = 0;
    for (int k : trace) { lh += lru.access(k); fh += fifo.access(k); }
    std::cout << "trace size " << trace.size() << '\n';
    std::cout << "LRU hits  = " << lh << '\n';
    std::cout << "FIFO hits = " << fh << '\n';
    return 0;
}
```

Expected output:

```text
trace size 11
LRU hits  = 5
FIFO hits = 4
```

*(The exact counts depend on the trace; LRU keeps the hot set {1,2} and beats FIFO here.)*

---

## 8. Step-by-Step Walkthrough

**Part A — Trace the LRU (Example 1), capacity 2:** `put(1,10), put(2,20), get(1), put(3,30), get(2)`.

List front = MRU. Map = `key → list-iterator`.
1. `put(1,10)`: not present, size 0 < 2. push_front → list `[1]`, map{1}. 
2. `put(2,20)`: push_front → list `[2, 1]`, map{1,2}. (2 is MRU, 1 is LRU.)
3. `get(1)`: hit. `splice` node 1 to front → list `[1, 2]`. Return **10**. (Now 1 is MRU, 2 is LRU.)
4. `put(3,30)`: not present, size 2 == cap → evict `items.back()` = key **2** (LRU), erase from map, pop_back → list `[1]`. push_front 3 → list `[3, 1]`, map{1,3}.
5. `get(2)`: `map.find(2)` fails (evicted) → **-1**.

Every step touched a constant number of map ops and DLL splices → O(1). Notice the crucial moment at step 4: because step 3 promoted key 1 to MRU, the LRU victim was **2**, not 1.

**Part B — Trace the LFU (Example 3), capacity 2:** `put(1,1), put(2,2), get(1), put(3,3)`.

`freqToList`: freq → list; `minFreq`; `keyToNode`.
1. `put(1,1)`: new, minFreq=1. freq1: `[1]`. 
2. `put(2,2)`: new, minFreq=1. freq1: `[2, 1]` (2 front = more recent). 
3. `get(1)`: hit. `touch`: remove 1 from freq1 (now `[2]`), freq1 not empty so minFreq stays 1; push 1 into freq2 → freq2: `[1(freq2)]`. Return **1**. State: freq1 `[2]`, freq2 `[1]`, minFreq=1.
4. `put(3,3)`: new, at capacity 2 → evict back of `freqToList[minFreq=1]` = key **2** (least frequent). Erase; freq1 becomes empty → erase bucket. Insert 3 at freq1, minFreq=1. State: freq1 `[3]`, freq2 `[1]`.

So `get(2)` → -1 (evicted), matching the output. The `minFreq` pointer let eviction go straight to the correct bucket in O(1), and the per-frequency list's **back** correctly identified the least-recently-used among the least-frequent.

**Part C — Why `std::list::splice` is the trick.** `splice(dest, src_list, it)` relinks the node pointed to by `it` into `dest` — it changes only a few `prev`/`next` pointers, so it's **O(1)**, and critically **does not invalidate `it`** or any other iterator. That's why the `unordered_map<key, list::iterator>` remains valid after moving nodes around: the iterators keep pointing at the same nodes. Without this guarantee, we'd have to update the map on every move.

**Part D — Why not just a timestamp + BST?** You could store a "last used time" and keep entries in a `std::map` keyed by timestamp to find the oldest. But that makes `get`/`put` **O(log n)** (tree operations) instead of O(1), and requires updating the tree on every access. The map+DLL design achieves O(1) because the DLL encodes recency *order* directly (front-to-back) without storing or comparing timestamps.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Hash map | non-standard `hash_map` | `std::unordered_map` (C++11) |
| Node ownership | raw `new`/`delete` + manual DLL | `std::list` (owns nodes) or `unique_ptr` |
| Move node to front | manual pointer surgery | `std::list::splice` (O(1), iterator-stable) |
| Store value+key | separate arrays | `std::pair` / structured bindings on iteration |
| Iterator as map value | `list<T>::iterator` typedef | `auto`, cleaner templates |
| Membership check | `map.find(k) != end()` | `map.contains(k)` (C++20) |

Modern idiomatic move-to-front:

```cpp
items.splice(items.begin(), items, it->second);  // O(1), it->second still valid
```

Legacy hand-rolled equivalent required manually unlinking (`n->prev->next=n->next; ...`) and relinking at the head — exactly what `splice` does for you.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Built-in LRU | none (build from `list`+`unordered_map`) | none | **`LinkedHashMap`** (accessOrder=true) | none (`lru` crates) | **`functools.lru_cache`** decorator; `OrderedDict.move_to_end` |
| DLL container | `std::list` | manual | `LinkedList`/`LinkedHashMap` | `LinkedList`/`VecDeque` | `collections.OrderedDict` |
| Hash map | `unordered_map` | manual | `HashMap` | `HashMap` | `dict` |
| LFU built-in | none | none | none | none | none |
| Production libs | Caffeine-style (custom), Folly `EvictingCacheMap` | — | **Caffeine**, Guava `CacheBuilder` | `lru`, `moka` | `cachetools` (LRU/LFU/TTL) |

**Notes:** Java's `LinkedHashMap(accessOrder=true)` + overriding `removeEldestEntry` gives an LRU almost for free; Guava/Caffeine provide production-grade caches (Caffeine uses a scan-resistant **W-TinyLFU** policy). Python's `functools.lru_cache` memoizes function results with LRU eviction, and `OrderedDict.move_to_end` mirrors the map+DLL idea. C++ has no built-in cache — the map+`std::list` implementation in this chapter *is* the idiom. `cachetools` (Python) and `moka` (Rust) offer LRU/LFU/TTL out of the box.

---

## 11. Compiler Behavior & Memory Implications

- **Per-entry memory** in the map+DLL LRU: each entry is a `std::list` node (value + two pointers) **plus** an `unordered_map` node (key + value-iterator + bucket bookkeeping) → roughly **2 allocations and ~64–96 bytes per entry**. Caches trade memory for speed by design.
- **`std::list` iterators are stable** across `splice`/insert/erase of other elements — the property the map relies on. `std::vector` would **not** work here (reallocation invalidates iterators/pointers), which is why a contiguous container can't back this design directly.
- **`unordered_map` reference/iterator stability**: references to the map's *values* (the stored list-iterators) stay valid across other insertions/erasures (nodes don't move), so cached iterators remain usable — another reason both containers fit.
- **Hand-rolled DLL** avoids `std::list`'s per-node allocation only if you pool nodes; otherwise it has the same allocation profile. Sentinels cost two extra nodes but remove all null-checks (fewer branches).
- **Cache-locality caveat:** both LRU structures are pointer-heavy (list nodes + map nodes scattered on the heap), so each `get`/`put` chases pointers → cache misses. High-performance caches use **arena/slab allocation** and **open-addressing** maps to improve locality (e.g., Folly, `memcached` slabs).
- **LFU** adds a second map (`freqToList`) and more nodes; memory overhead per entry is higher than LRU.

---

## 12. Performance Considerations

- **Map+DLL LRU is O(1) get/put** — the target; don't accept O(log n) (BST/heap) unless simplicity outweighs speed for small caches.
- **Prefer `std::list` + `splice`** for correctness and brevity; hand-roll a DLL only when you need node pooling or intrusive nodes for max performance.
- **Reserve the `unordered_map`** to the capacity to avoid rehashing during warm-up.
- **Avoid `std::vector` for the recency list** — reallocation invalidates the map's stored iterators/pointers.
- **For high throughput, pool/arena-allocate nodes** and consider an open-addressing hash map to cut allocation and improve locality.
- **Concurrency:** a single global mutex serializes all access; **shard** the cache (N sub-caches by `hash(key) % N`, each with its own lock) to scale; or use a purpose-built concurrent cache (Caffeine-style).
- **Policy fit matters more than micro-optimizations:** the right policy (LRU vs LFU vs ARC/2Q) for your access pattern changes hit rate far more than constant factors. Scan-heavy workloads thrash LRU — consider scan-resistant policies.
- **LFU aging:** without decay, once-popular items linger; add periodic frequency decay for shifting workloads.

---

## 13. Common Mistakes

- **Using a singly linked list** — you can't remove a middle node in O(1) without its predecessor; use a **doubly** linked list.
- **Forgetting to update the map on eviction** — evicting a node but leaving its key in the map causes phantom hits pointing at freed nodes (use-after-free).
- **Not moving to front on `get`** — then `get` doesn't count as "recent use" and LRU order is wrong.
- **Backing the recency list with `std::vector`** — reallocation invalidates stored iterators/pointers → UB.
- **LFU: forgetting to update `minFreq`** when the minimum-frequency bucket becomes empty → wrong evictions.
- **LFU: wrong tie-break** — among equal frequencies you must evict the **least recently used** (the back of that frequency's list); losing the per-frequency recency order breaks correctness.
- **Not handling `put` on an existing key** (update value + refresh recency/frequency) — a common bug.
- **Capacity 0 / edge cases** — guard against zero capacity (LFU especially).
- **Memory leaks** in the hand-rolled DLL — free evicted nodes and all nodes (including sentinels) in the destructor.
- **Assuming thread safety** — these caches need external synchronization for concurrent use.

---

## 14. Best Practices & Coding Standards

- **Default to the map + doubly linked list** design for O(1) LRU; use `std::list` + `unordered_map` + `splice` for clean, correct code.
- **Use sentinel head/tail nodes** in a hand-rolled DLL to eliminate null-checks and edge cases.
- **Always: on `get` and `put`-hit, refresh recency (LRU) or frequency (LFU); on overflow, evict then insert.**
- **Keep the map and list in sync** — every list mutation that removes a node must erase its key from the map.
- **`reserve` the map** to capacity.
- **For LFU, maintain `minFreq` carefully** and keep per-frequency LRU lists for correct tie-breaking.
- **Encapsulate** the cache behind a small interface (`get`/`put`), returning a clear "miss" sentinel or `std::optional`.
- **For concurrency, shard** and lock per shard; document that the base cache is single-threaded.
- **Own nodes with RAII** (`std::list`, or `unique_ptr` / explicit destructor for hand-rolled).

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Design an LRU cache with O(1) `get` and `put`" (LeetCode 146) — the single most-asked data-structure design question. Expected: hash map + doubly linked list, with a crisp explanation of *why each is needed*.
- "Now make it LFU" (LeetCode 460) — frequency buckets + `minFreq`, O(1); a strong differentiator.
- "Why a doubly (not singly) linked list?" — O(1) middle removal needs the predecessor.
- "Why not a heap or BST?" — those are O(log n); the map+DLL is O(1).
- "How do you make it thread-safe?" — mutex, then sharding for scalability.
- "What if the working set exceeds capacity (scans)?" — thrashing; scan-resistant policies (ARC/2Q/LRU-K).
- "LRU vs LFU trade-offs?" — recency vs frequency; adaptation speed; stale-popular items.

**Real industry usage:**

- **CPU caches** (L1/L2/L3) use hardware pseudo-LRU (tree-PLRU) for line replacement.
- **Operating systems** use LRU-approximations (clock/second-chance) for page replacement.
- **Databases** (buffer pools): PostgreSQL uses clock-sweep; many use ARC/2Q/LRU-K for scan resistance; MySQL InnoDB uses a segmented LRU.
- **Web / CDN / app caches:** `memcached` (LRU with slabs + LRU crawler), Redis (`allkeys-lru`, `allkeys-lfu`, TTL policies), Varnish, Nginx.
- **Application libraries:** Guava/Caffeine (Java, W-TinyLFU), Python `functools.lru_cache`/`cachetools`, Go `groupcache`, Rust `moka`.
- **Memoization**: LRU caches wrap expensive pure functions to avoid recomputation.

---

## 16. FAQs

**Q: Why a hash map *and* a doubly linked list?**
A: The hash map gives O(1) lookup of a key's node; the doubly linked list gives O(1) reordering (move-to-front) and O(1) eviction (pop-back). Each covers the other's weakness.

**Q: Why doubly, not singly, linked?**
A: To remove a node from the middle (to promote it) in O(1) you need its predecessor; a DLL node stores `prev`. A singly linked list would need O(n) to find the predecessor.

**Q: Why does the idiomatic C++ version use `std::list::splice`?**
A: `splice` moves a node in O(1) **without invalidating iterators**, so the `unordered_map<key, list::iterator>` stays valid — exactly what LRU needs.

**Q: Can I use a `std::vector` for the recency order?**
A: No — reallocation and mid-vector erase invalidate iterators/pointers the map stores, and mid-vector removal is O(n). Use `std::list` or a hand-rolled DLL.

**Q: How does LFU stay O(1)?**
A: A `freq → doubly-linked-list` map buckets items by frequency, `keyToNode` finds any node in O(1), and a `minFreq` pointer makes eviction O(1). Frequencies increase by exactly 1, so bumping is O(1); ties break by the per-frequency list's recency order.

**Q: LRU or LFU — which is better?**
A: Depends on the workload. LRU tracks **recency** (great for temporal locality, adapts fast, but scans can thrash it). LFU tracks **frequency** (protects long-term-popular items, but adapts slowly and can keep stale-popular items unless aged).

**Q: How do I make the cache thread-safe?**
A: Wrap operations in a mutex (simple), or **shard** the cache into N independently-locked sub-caches to reduce contention (scalable), or use a purpose-built concurrent cache.

**Q: What is thrashing?**
A: When the working set exceeds capacity so nearly every access misses (e.g., a sequential scan larger than the cache under LRU). Scan-resistant policies (ARC, 2Q, LRU-K, W-TinyLFU) mitigate it.

**Q: Does `get` change the cache state?**
A: Yes — in LRU it moves the item to most-recently-used; in LFU it increments the item's frequency. Both are required for correctness.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. LRU evicts the item that is:
   A) most recently used B) least recently used C) least frequently used D) oldest inserted
2. LFU evicts the item that is:
   A) least recently used B) least frequently used C) newest D) random
3. O(1) LRU uses:
   A) array + heap B) hash map + doubly linked list C) BST D) queue only
4. The hash map in an LRU stores:
   A) values only B) key → node/iterator C) frequencies D) timestamps
5. Why doubly (not singly) linked list?
   A) less memory B) O(1) middle removal (needs predecessor) C) sorting D) hashing
6. `std::list::splice` complexity:
   A) O(n) B) O(log n) C) O(1) D) O(n log n)
7. On a `get` hit, LRU must:
   A) do nothing B) move the node to front (MRU) C) evict D) increment minFreq
8. LFU keeps O(1) eviction using:
   A) a heap B) a `minFreq` pointer + per-freq lists C) sorting D) a BST
9. Which container invalidates iterators on growth (bad for LRU)?
   A) std::list B) std::unordered_map values C) std::vector D) sentinels
10. Backing the recency list with `std::vector` is:
    A) fine B) wrong (iterator invalidation) C) faster D) required
11. Both `get` and `put` in the map+DLL LRU are:
    A) O(log n) B) O(1) C) O(n) D) O(√n)
12. In LFU, ties among equal frequencies break by:
    A) key value B) recency (LRU within the freq) C) random D) insertion order only
13. Java's built-in LRU is:
    A) TreeMap B) LinkedHashMap(accessOrder) C) HashSet D) ArrayList
14. Python's function memoization LRU is:
    A) functools.lru_cache B) list C) set D) heapq
15. Thrashing happens when:
    A) cache is empty B) working set > capacity (e.g., scans) C) capacity is huge D) all hits
16. Sentinel head/tail nodes are used to:
    A) save memory B) avoid null-checks/edge cases C) sort D) hash
17. On eviction you must also:
    A) sort the list B) erase the key from the map C) increment capacity D) nothing
18. A scan-resistant policy is:
    A) FIFO B) ARC / 2Q / LRU-K C) plain LRU D) random
19. To scale a cache to many threads:
    A) one big mutex only B) shard + per-shard lock C) remove locks D) use a vector
20. `get` in LFU changes state by:
    A) nothing B) incrementing the item's frequency C) evicting D) resizing

### 17.2 Output Prediction (10)

LRU capacity 2 unless noted; `get` returns -1 on miss.

1. `put(1,1),put(2,2),get(1)` → get returns?
2. Continue: `put(3,3)` then `get(2)` → ?
3. Continue: `get(3)` → ?
4. `put(1,1),put(2,2),put(1,10),get(1)` → ?
5. `put(1,1),put(2,2),put(3,3),get(1)` → ?
6. LFU cap 2: `put(1,1),put(2,2),get(1),put(3,3),get(2)` → get(2)?
7. LFU cap 2 (same as 6): `get(3)` → ?
8. LRU cap 1: `put(1,1),put(2,2),get(1)` → ?
9. LRU cap 3: `put(1,1),put(2,2),put(3,3),get(1),put(4,4),get(2)` → get(2)?
10. LFU cap 0: `put(1,1),get(1)` → get(1)?

### 17.3 Debugging (10)

1. LRU uses a singly linked list; `get` is O(n). Fix?
2. After eviction, a later `get` of the evicted key returns a garbage value (use-after-free). Cause & fix?
3. `get` doesn't reorder; LRU evicts the wrong (recently used) item. Fix?
4. The recency list is a `std::vector`; the cache crashes after some inserts. Cause & fix?
5. LFU evicts a high-frequency item because `minFreq` wasn't updated. Fix?
6. LFU tie-break evicts the most-recently-used among equal freq (should be least). Fix?
7. `put` on an existing key adds a duplicate node instead of updating. Fix?
8. Hand-rolled DLL leaks memory. Fix?
9. `unordered_map` stores `list` **values** (copies) instead of iterators; moves don't work. Fix?
10. Capacity 0 LFU crashes on `put`. Fix?

### 17.4 Coding (10)

1. Implement LRU with `std::list` + `unordered_map` + `splice` (LeetCode 146).
2. Implement LRU from scratch with a hand-rolled DLL + sentinels.
3. Implement LFU with O(1) get/put (LeetCode 460).
4. Add a `size()` and `contains(key)` method to your LRU.
5. Implement a FIFO cache and compare eviction with LRU on a trace.
6. Implement an LRU that also supports `erase(key)`.
7. Make the LRU generic: `LRUCache<Key, Value>` template.
8. Implement a TTL cache (entries expire after t; lazily evict expired on access).
9. Wrap an expensive function with an LRU **memoizer**.
10. Implement a thread-safe LRU with a single `std::mutex`.

### 17.5 Advanced Coding (5)

1. Implement a **sharded** thread-safe LRU (N sub-caches by `hash(key) % N`, each with its own mutex) and discuss contention.
2. Implement **LFU with aging/decay** (periodically halve frequencies) to handle shifting hot sets.
3. Implement a simplified **2Q** cache (two queues: a FIFO for one-timers, an LRU for repeats) and show it resists scans better than LRU.
4. Implement an LRU using an **intrusive** doubly linked list with **node pooling** (arena) to avoid per-op allocation.
5. Implement an **LRU with size-based capacity** (each entry has a byte size; evict until total bytes ≤ limit), as real caches do.

### 17.6 Scenario-Based & Company Questions

1. **(Classic FAANG)** "Design an LRU cache with O(1) operations." *(Map + DLL; explain each piece.)*
2. **(Amazon/DB-style)** "Our database buffer pool thrashes during large table scans. Why, and what policy would help?" *(LRU thrashing; ARC/2Q/LRU-K scan resistance.)*
3. **(Meta/Infra-style)** "Design a distributed cache like memcached — eviction, sharding, and consistency." *(Per-node LRU + consistent hashing across nodes; discuss TTL and invalidation.)*
4. **(Systems-style)** "Make this LRU handle a million QPS across 64 cores." *(Shard + per-shard lock; lock-free ring buffers for access recording, Caffeine-style.)*
5. **(Product-style)** "When would you pick LFU over LRU for a content cache?" *(Stable popularity distribution; protect long-term hot items; add aging.)*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑C, 7‑B, 8‑B, 9‑C, 10‑B, 11‑B, 12‑B, 13‑B, 14‑A, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `1` (hit; 1 becomes MRU).
2. `-1` (put(3) evicts LRU key 2).
3. `3`.
4. `10` (put(1,10) updates value and refreshes recency).
5. `-1` (put(3) evicts key 1, the LRU; only 2,3 remain).
6. `-1` — get(1) raised 1's freq to 2; put(3) evicts key 2 (freq 1). So get(2) = -1.
7. `3` (3 is present, freq becomes 2).
8. `-1` — capacity 1: put(2) evicts key 1, so get(1) misses.
9. `2` — capacity 3: after get(1) refreshes 1; put(4) evicts LRU = key 2? Order after put(1,2,3),get(1): recency (MRU→LRU) = 1,3,2. put(4) evicts LRU = **2**. So get(2) = **-1**. *(Correction: answer is -1.)*
10. `-1` — capacity 0 stores nothing.

*(Correction to #9: get(2) returns -1.)*

**Debugging:**
1. Use a **doubly** linked list so middle removal is O(1); the map gives O(1) node access.
2. Eviction removed the node but not its key from the map → dangling. Always `map.erase(evictedKey)` (and free the node).
3. On `get` hit, move the node to the front (MRU); otherwise recency is stale and eviction targets the wrong item.
4. `std::vector` reallocation invalidates the iterators/pointers the map stores → UB. Use `std::list` or a hand-rolled DLL.
5. When the `minFreq` bucket empties after a frequency bump, update `minFreq` (to `f+1` on `touch`, or to `1` on insert).
6. Evict the **back** of the min-freq list (least recently used among equal freq), not the front.
7. On existing key, update the node's value and refresh recency/frequency; don't insert a duplicate.
8. Free evicted nodes and, in the destructor, walk the list freeing every node (including sentinels).
9. Store **iterators** (`list::iterator`), not copies of list nodes/values; `splice` then keeps the map valid.
10. Guard `if (cap <= 0) return;` at the top of `put`.

**Coding (reference sketches):**
1. See Example 1.
2. See Example 2.
3. See Example 3.
4. `size()` = `map.size()`; `contains(k)` = `map.count(k) != 0` (no reordering — or document that it doesn't count as use).
5. FIFO: insert at front, evict back, **no** reordering on hit (see Example 4's FIFO).
6. `erase(key)`: `map.find` → `list.erase(it)` + `map.erase(key)`.
7. Template on `<Key, Value>`; replace `int` with `Key`/`Value`; use `-1`→`std::optional<Value>` for misses.
8. TTL: store `{value, expiry}`; on access, if `now > expiry` treat as miss and remove; optionally sweep periodically.
9. Memoizer: `LRUCache<Args, Result>`; on call, return cached result if present else compute, cache, return.
10. Wrap `get`/`put` bodies with `std::lock_guard<std::mutex> lk(m);`.

**Advanced (sketches):**
1. Sharded LRU: `vector<LRUCache> shards(N)` + `vector<mutex>`; route by `hash(key)%N`; each op locks only its shard → less contention. Trade-off: no global LRU order (per-shard approximation).
2. LFU aging: periodically (or every K ops) halve all `freq` values (or use a decayed timestamp); prevents stale-popular items from dominating.
3. 2Q: a small FIFO ("A1in") for first-time keys and an LRU ("Am") for keys seen again; promote on second access; scans pass through A1in without polluting Am.
4. Intrusive LRU: nodes carry their own `prev`/`next`; allocate from a fixed `vector<Node>` pool with a free list → no per-op `new`/`delete`, better locality.
5. Size-aware LRU: track total bytes; on `put`, add entry size; while `total > limit`, evict from the back subtracting sizes.

---

## 18. Memory Tricks

- **"LRU = Least Recently Used → evict the back; touch → move to front."**
- **"LFU = Least Frequently Used → evict the rarest; tie-break by recency."**
- **"Map for lookup, DLL for order"** — the two-part LRU mantra.
- **"Doubly, because you need the predecessor to remove in O(1)."**
- **"`splice` = O(1) move, iterators survive."**
- **"LFU needs a `minFreq` pointer + per-freq LRU lists."**
- **"Never back recency with a vector"** (iterator invalidation).
- **"Evict → also erase the key from the map."**
- **"Shard to scale."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A cache stores a bounded set of key→value entries in fast memory and must **evict** an entry when full; the **eviction policy** decides which. **LRU** evicts the least recently used item and is the default because most workloads have temporal locality. The canonical **O(1)** LRU combines a **hash map** (`key → node`, for O(1) lookup) with a **doubly linked list** ordered most-recently-used at the front and least-recently-used at the back (for O(1) reorder and eviction): `get` moves the found node to the front; `put` inserts at the front and, on overflow, removes the back node and erases its key from the map. A doubly linked list is required so middle nodes can be removed in O(1) (you need the predecessor), and the idiomatic C++ version uses `std::list::splice`, which moves nodes in O(1) without invalidating the iterators the map stores — which is also why a `std::vector` cannot back it. **LFU** evicts the least *frequently* used (ties broken by recency) and achieves O(1) with **frequency buckets**: a `key → node` map, a `frequency → doubly-linked LRU list` map, and a **`minFreq`** pointer so eviction and frequency bumps are constant time. LRU tracks recency and adapts fast but can thrash on scans; LFU protects long-term-popular items but adapts slowly (mitigated by aging); real systems use approximations and scan-resistant policies (pseudo-LRU, ARC, 2Q, LRU-K, W-TinyLFU) and make caches thread-safe via locking or **sharding**. This map+DLL LRU is the single most-asked data-structure design problem and the milestone build of the week.

**Pointer-based recap:**
- → **Cache** = bounded key→value store; full ⇒ **evict** per policy (**hit**/**miss**).
- → **LRU** evicts **least recently used**; **LFU** evicts **least frequently used** (tie → recency).
- → **O(1) LRU = hash map (`key→node`) + doubly linked list (front=MRU, back=LRU).**
- → `get` hit → **move node to front**; `put` → insert front, on overflow **pop back + erase key from map**.
- → **Doubly** linked so middle removal is O(1); `std::list::splice` = O(1), iterator-stable.
- → **Never** back recency order with `std::vector` (iterator/pointer invalidation).
- → **O(1) LFU = `key→node` + `freq→LRU list` + `minFreq`**; bump freq on access, evict back of `minFreq` bucket.
- → **LRU vs LFU:** recency (fast adapt, scan-thrashes) vs frequency (protects popular, adapts slowly, needs aging).
- → **Thread safety:** mutex, then **shard** for scale.
- → **Real use:** CPU/OS pages (pseudo-LRU/clock), DB buffer pools (ARC/2Q), memcached/Redis, Caffeine (W-TinyLFU), `functools.lru_cache`.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── LRU / LFU CACHE CHEAT SHEET ────────────────────────┐
│ CACHE: bounded key→value; full ⇒ EVICT per policy. get=hit/miss; put=insert. │
│ POLICIES: LRU (least recently used) · LFU (least frequently used) ·          │
│           FIFO · MRU · Random · TTL                                          │
│                                                                             │
│ O(1) LRU  = HASH MAP (key→node) + DOUBLY LINKED LIST (front=MRU, back=LRU)   │
│   get(k): miss→-1; hit→move node to FRONT, return value                     │
│   put(k,v): exists→update+move front; else insert front;                    │
│             if size>cap → remove BACK (LRU) + map.erase(that key)           │
│   why DLL: O(1) middle removal (need predecessor).                          │
│   idiom: std::list + unordered_map<key,list::iterator> + splice (O(1),      │
│          iterators stay valid).  NEVER use std::vector (invalidation).      │
│                                                                             │
│ O(1) LFU  = keyToNode + freqToList(freq→LRU list) + minFreq                  │
│   access: remove from freq f list, freq→f+1, push to (f+1) list;            │
│           if list f empty and f==minFreq → ++minFreq                        │
│   evict: back of freqToList[minFreq] (least freq, least recent). new→freq 1 │
│                                                                             │
│ LRU vs LFU: recency (adapts fast, scans THRASH it) vs frequency (protects   │
│   popular, adapts slowly → add AGING). Scan-resistant: ARC / 2Q / LRU-K.    │
│ THREAD-SAFE: mutex (simple) → SHARD by hash(key)%N (scales).                 │
│ REAL: CPU/OS (pseudo-LRU/clock), DB buffer pools (ARC/2Q), memcached/Redis, │
│       Caffeine (W-TinyLFU), Python functools.lru_cache.                     │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *LRU* = evict least recently used; *LFU* = evict least frequently used.
- *O(1) LRU* = hash map + doubly linked list.
- *get hit* → move to front; *put overflow* → pop back + erase key.
- *Doubly linked* → O(1) middle removal; *`splice`* keeps iterators valid.
- *Never* back recency with `std::vector`.
- *O(1) LFU* = key map + freq→LRU lists + `minFreq`.
- *Scale* via sharding; *scan-resistance* via ARC/2Q/LRU-K.

---

*End of Chapter 53. Next: [Chapter 54 — Sorting & Searching](ch54-sorting-searching.md).*
