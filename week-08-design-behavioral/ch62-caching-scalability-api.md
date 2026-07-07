# Chapter 62 — Caching, Scalability & API Design

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 25–40 min | **Importance:** 9/10
>
> **Section:** S14 System Design Fundamentals | **Week:** 8 | **Prerequisites:** Ch 47 (hash tables), Ch 53 (LRU/LFU cache), Ch 44 (networking/REST), Ch 60–61 (LLD, patterns)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference](#6-syntax-reference)
7. [Worked Examples (Copyable, Compilable)](#7-worked-examples-copyable-compilable)
8. [Step-by-Step Walkthroughs](#8-step-by-step-walkthroughs)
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

- Explain **why caching works** (locality), the cache **hierarchy** (CPU → app → distributed → CDN), and core metrics (hit rate, latency).
- Describe and implement **eviction policies**: LRU, LFU, FIFO, and know when each wins.
- Reason about **write policies** (write-through, write-back, write-around) and **cache invalidation / consistency** (TTL, versioning, the "two hard problems").
- Explain **scalability**: vertical vs horizontal, stateless services, load balancing, sharding/partitioning, replication, and **consistent hashing**.
- Apply the **CAP theorem** and the latency/throughput vocabulary (QPS, p99, back-of-envelope estimation).
- Design a clean **API**: REST resource modeling, HTTP verbs/status codes, idempotency, pagination, versioning, rate limiting, and error contracts; contrast REST vs gRPC vs GraphQL.
- Implement a compiling **LRU cache** and a **consistent-hashing ring** in modern C++.

---

## 2. Prerequisites

- **Hash tables** (Ch 47) — the backbone of caches and hash-based sharding.
- **LRU/LFU** (Ch 53) — data-structure mechanics (we reinforce and productionize here).
- **Networking/REST** (Ch 44) — HTTP verbs, status codes, TCP.
- **LLD & patterns** (Ch 60–61) — interfaces for pluggable eviction/storage.
- Basic **concurrency** (Ch 38–41) for thread-safe caches.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Fetching data is often **slow and expensive** — a database query, a network round-trip, a disk read. But the same data is requested **over and over**. A **cache** keeps a small, fast copy of the hot data close to where it's needed so repeated reads are cheap. **Scalability** is the flip side: when one machine can't keep up, how do you add more machines without falling over? **API design** is the contract that lets clients use your service correctly and lets you evolve it without breaking them.

### Analogy: a kitchen

- **Cache** = the countertop next to the chef. The pantry (database) has everything, but it's far. The chef keeps the ingredients used most on the counter (fast). When the counter fills, they put back the least-recently-used jar (**LRU eviction**).
- **Scalability** = when one chef can't cook for 500 diners, you add more chefs (**horizontal scaling**) and a host who seats diners at free chefs (**load balancer**). If all chefs share one cutting board, that board is the bottleneck (**shared state**) — so give each chef their own (**stateless / sharding**).
- **API** = the menu. It's a stable contract: diners order by name, not by walking into the kitchen. A good menu is clear, versioned ("2024 winter menu"), and returns sensible responses ("sold out" = a clear status, not silence).

### Why these exist

Caching buys **latency and throughput** for cheap. Scalability turns "works on my laptop" into "serves millions." API design lets independent teams and clients integrate without reading your source. All three are daily SDE-II concerns and staple interview topics.

---

## 4. Complete Explanation (Theory)

### 4.1 Why caching works: locality

- **Temporal locality:** data used now is likely used again soon (a user's profile during their session).
- **Spatial locality:** data near recently-used data is likely used soon (adjacent array elements, next page).

Caches exploit both. The **cache hierarchy** spans levels, each larger and slower:

```text
CPU registers → L1 → L2 → L3 → RAM → app cache → distributed cache (Redis) → DB → disk → CDN(edge)
   ~1 cycle                 ~100ns    ~µs           ~ms                    ~ms+
```

### 4.2 Key metrics

- **Hit rate** = hits / (hits + misses). The single most important cache metric.
- **Miss penalty** = cost to fetch on a miss (DB/network).
- **Effective latency** ≈ hit_rate × hit_latency + (1 − hit_rate) × miss_latency.
- **Throughput (QPS)** = queries per second. **p99 latency** = 99th-percentile latency (tail matters more than average).

### 4.3 Eviction policies

When the cache is full, which entry do you evict?

| Policy | Evicts | Good when | Cost |
|---|---|---|---|
| **LRU** (Least Recently Used) | the entry unused longest | temporal locality (most workloads) | O(1) with hashmap + doubly linked list |
| **LFU** (Least Frequently Used) | the entry with fewest accesses | some items are permanently hot | O(1) with freq buckets, more bookkeeping |
| **FIFO** | the oldest inserted | simple; order-of-arrival matters | O(1), cheap, ignores usage |
| **Random** | a random entry | surprisingly OK, trivial | O(1) |
| **TTL-based** | expired entries | data that goes stale on a clock | needs expiry tracking |

**LRU** is the default answer in interviews. Implement it with a hash map (key → list node) + a doubly linked list ordered most-recent → least-recent: `get`/`put` are O(1).

### 4.4 Write policies

- **Write-through:** write to cache **and** DB synchronously. Simple, consistent, slower writes.
- **Write-back (write-behind):** write to cache now, flush to DB later (async/batched). Fast writes, risk of data loss on crash.
- **Write-around:** write straight to DB, skip cache; cache fills on read. Good when written data isn't read soon.

### 4.5 Cache invalidation & consistency

*"There are only two hard things in CS: cache invalidation and naming things."*

Strategies to keep cache and source in sync:
- **TTL (time-to-live):** entries expire after N seconds; simple, eventually consistent.
- **Write-through invalidation:** update/delete the cache entry on every write.
- **Versioning / cache-busting:** key includes a version (`user:42:v7`); bump version to invalidate.
- **Cache-aside (lazy loading):** app checks cache; on miss, loads from DB and populates cache. Most common pattern.

**Failure modes to name:**
- **Thundering herd / cache stampede:** many misses hit the DB simultaneously when a hot key expires. Fix: request coalescing (single-flight), staggered TTLs, or locks.
- **Cache penetration:** queries for keys that don't exist bypass the cache every time. Fix: cache negative results / bloom filter.
- **Hot key:** one key gets disproportionate traffic. Fix: replicate the key across nodes.

### 4.6 Scalability fundamentals

- **Vertical scaling (scale up):** bigger machine (more CPU/RAM). Simple, but a ceiling and a single point of failure.
- **Horizontal scaling (scale out):** more machines. Requires the service to be **stateless** (no per-request state on a specific node) so any node can serve any request; session state moves to a shared store.
- **Load balancer:** distributes requests across nodes (round-robin, least-connections, hashing).
- **Replication:** copies of data for read scaling + fault tolerance (primary/replica).
- **Sharding / partitioning:** split data across nodes by key (e.g., `userId % N`). Scales writes and storage. Downside: cross-shard queries are hard; re-sharding on `% N` moves almost everything → use **consistent hashing**.

### 4.7 Consistent hashing

Naïve `hash(key) % N` remaps ~all keys when N changes (adding/removing a node). **Consistent hashing** places nodes and keys on a **ring** [0, 2^32); a key belongs to the first node clockwise. Adding/removing a node only moves the keys between it and its neighbor — **≈ K/N keys move**, not all. **Virtual nodes** (each physical node placed at many ring positions) smooth out load imbalance.

### 4.8 CAP theorem & consistency models

In a distributed system facing a network **P**artition, you can guarantee at most one of **C**onsistency or **A**vailability:
- **CP** (e.g., strongly-consistent DBs): refuse/stall during partition to stay consistent.
- **AP** (e.g., Dynamo-style stores): stay available, accept temporary inconsistency (**eventual consistency**).
- **C** here means *linearizability* (every read sees the latest write). Many systems choose **eventual consistency** for availability and pair it with cache TTLs.

### 4.9 Back-of-envelope estimation

Interviewers love quick math. Memorize:
- 1 request/user/sec × 1M active users = **1M QPS** (huge — you'll shard/cache).
- Memory: 1M entries × 1 KB = **1 GB**.
- Latency ladders: L1 ~1 ns, main memory ~100 ns, SSD ~100 µs, network round-trip within DC ~0.5 ms, cross-continent ~100+ ms.
- 1 day ≈ **86,400 s**; so 1B events/day ≈ **~11,600 QPS** average (peak is higher).

### 4.10 API design

**REST** models the domain as **resources** (nouns) manipulated with HTTP **verbs**:

| Verb | Meaning | Idempotent? | Typical success code |
|---|---|---|---|
| GET | read | yes | 200 |
| POST | create | no | 201 |
| PUT | replace/create at id | yes | 200/201 |
| PATCH | partial update | not necessarily | 200 |
| DELETE | remove | yes | 204 |

**Status codes:** 2xx success, 3xx redirect, 4xx client error (400 bad request, 401 unauth, 403 forbidden, 404 not found, 409 conflict, 429 too many requests), 5xx server error (500, 503).

**Design principles:**
- **Nouns, not verbs, in URLs:** `GET /users/42/orders`, not `/getUserOrders?id=42`.
- **Idempotency:** repeating a PUT/DELETE yields the same result; use idempotency keys for POST (safe retries).
- **Pagination:** offset/limit or cursor-based (`?cursor=...&limit=50`) — cursor scales better.
- **Versioning:** `/v1/...` in the path or an `Accept` header; never break v1 clients.
- **Filtering/sorting:** query params (`?status=open&sort=-createdAt`).
- **Error contract:** consistent JSON `{ "error": { "code", "message", "details" } }`.
- **Rate limiting:** return **429** with `Retry-After`; enforce with a token bucket (Ch 60 §7.4).
- **HATEOAS / discoverability** (optional), **statelessness** (each request carries its auth/context).

**REST vs gRPC vs GraphQL:**
- **REST/JSON:** ubiquitous, human-readable, cache-friendly (HTTP caching), chatty for nested data.
- **gRPC (HTTP/2 + protobuf):** binary, fast, strongly-typed, streaming; great for internal service-to-service; less browser-friendly.
- **GraphQL:** client picks exactly the fields (no over/under-fetching); complex caching, potential expensive queries.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 LRU cache internals

```text
HashMap:  key ─▶ node*                Doubly Linked List (MRU ... LRU)
  A ─────────────┐        ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
  B ───────────┐ └──────▶ │  A   │◀▶│  C   │◀▶│  B   │◀▶│  D   │
  C ─────────┐ └────────▶ └──────┘  └──────┘  └──────┘  └──────┘
  D ───────┐ └──────────▶   head(MRU)                     tail(LRU→evict)
           └────────────────────────────────────────────────┘
get(B): unlink B, move to head. put(new) when full: remove tail (D), insert at head.
All O(1): hashmap lookup + constant pointer splices.
```

### 5.2 Consistent hashing ring

```text
                 0 / 2^32
                    ●  NodeA (vnode)
        keyK1 →    ╱ ╲
      NodeC ●     ╱   ╲     ● NodeB
             ╲   ╱     ╲   ╱
              ╲ ╱ keyK2 ╲ ╱
   key belongs to first node CLOCKWISE from its hash.
   Add NodeD between B and C -> only keys in (B, D] move to D.
```

### 5.3 Scaling: stateless services behind a load balancer

```text
                 ┌──────────────┐
   clients ─────▶│ Load Balancer │
                 └──────┬───────┘
          ┌─────────────┼─────────────┐
     ┌─────────┐   ┌─────────┐   ┌─────────┐   (stateless: any node serves any request)
     │  App 1  │   │  App 2  │   │  App 3  │
     └────┬────┘   └────┬────┘   └────┬────┘
          └──────┬──────┴──────┬──────┘
            ┌──────────┐  ┌──────────────┐
            │  Redis   │  │  DB (sharded  │
            │ (cache)  │  │  + replicas)  │
            └──────────┘  └──────────────┘
```

### 5.4 Cache-aside read path

```text
  read(key)
     │
     ▼
  in cache? ──yes──▶ return value (HIT)
     │no
     ▼
  load from DB ──▶ put in cache (with TTL) ──▶ return value (MISS)
```

---

## 6. Syntax Reference

```cpp
// Doubly linked list + hashmap for O(1) LRU
#include <list>
#include <unordered_map>
std::list<std::pair<int,int>> items;              // front = MRU, back = LRU
std::unordered_map<int, std::list<std::pair<int,int>>::iterator> index;
items.splice(items.begin(), items, it);            // move node to front in O(1)

// std::optional for cache lookups
std::optional<int> get(int key);

// Hashing keys onto a ring
#include <functional>
uint32_t h = static_cast<uint32_t>(std::hash<std::string>{}("node:1"));
std::map<uint32_t, std::string> ring;              // sorted -> upper_bound = clockwise node
```

---

## 7. Worked Examples (Copyable, Compilable)

### 7.1 Production-style LRU cache (O(1), pluggable capacity)

```cpp
// file: lru.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic lru.cpp -o lru && ./lru
#include <iostream>
#include <list>
#include <optional>
#include <unordered_map>

template <typename K, typename V>
class LRUCache {
    size_t cap_;
    std::list<std::pair<K, V>> items_;                          // front = MRU
    std::unordered_map<K, typename std::list<std::pair<K, V>>::iterator> index_;
    size_t hits_ = 0, misses_ = 0;
public:
    explicit LRUCache(size_t cap) : cap_(cap) {}

    std::optional<V> get(const K& key) {
        auto it = index_.find(key);
        if (it == index_.end()) { ++misses_; return std::nullopt; }
        ++hits_;
        items_.splice(items_.begin(), items_, it->second);      // move to front, O(1)
        return it->second->second;
    }

    void put(const K& key, V value) {
        auto it = index_.find(key);
        if (it != index_.end()) {                               // update existing
            it->second->second = std::move(value);
            items_.splice(items_.begin(), items_, it->second);
            return;
        }
        if (items_.size() == cap_) {                            // evict LRU (back)
            auto& lru = items_.back();
            std::cout << "  evict " << lru.first << '\n';
            index_.erase(lru.first);
            items_.pop_back();
        }
        items_.emplace_front(key, std::move(value));
        index_[key] = items_.begin();
    }

    double hitRate() const {
        size_t total = hits_ + misses_;
        return total ? static_cast<double>(hits_) / static_cast<double>(total) : 0.0;
    }
};

int main() {
    LRUCache<int, std::string> cache(2);
    cache.put(1, "one");
    cache.put(2, "two");
    std::cout << "get(1) = " << cache.get(1).value_or("MISS") << '\n';  // hit, 1 now MRU
    cache.put(3, "three");                                              // evicts 2 (LRU)
    std::cout << "get(2) = " << cache.get(2).value_or("MISS") << '\n';  // miss
    std::cout << "get(3) = " << cache.get(3).value_or("MISS") << '\n';  // hit
    std::cout << "hit rate = " << cache.hitRate() << '\n';
    return 0;
}
```

Expected output:

```text
get(1) = one
  evict 2
get(2) = MISS
get(3) = three
hit rate = 0.666667
```

### 7.2 Consistent hashing ring (with virtual nodes)

```cpp
// file: consistent_hash.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic consistent_hash.cpp -o ch && ./ch
#include <cstdint>
#include <functional>
#include <iostream>
#include <map>
#include <string>
#include <vector>

class ConsistentHashRing {
    std::map<uint32_t, std::string> ring_;   // hash position -> physical node
    int vnodes_;
    static uint32_t hashKey(const std::string& s) {
        return static_cast<uint32_t>(std::hash<std::string>{}(s));
    }
public:
    explicit ConsistentHashRing(int vnodes = 3) : vnodes_(vnodes) {}

    void addNode(const std::string& node) {
        for (int i = 0; i < vnodes_; ++i)
            ring_[hashKey(node + "#" + std::to_string(i))] = node;
    }
    void removeNode(const std::string& node) {
        for (int i = 0; i < vnodes_; ++i)
            ring_.erase(hashKey(node + "#" + std::to_string(i)));
    }
    // First node clockwise from the key's hash.
    std::string getNode(const std::string& key) const {
        if (ring_.empty()) return "";
        uint32_t h = hashKey(key);
        auto it = ring_.upper_bound(h);
        if (it == ring_.end()) it = ring_.begin();   // wrap around the ring
        return it->second;
    }
};

int main() {
    ConsistentHashRing ring(100);   // 100 vnodes per node -> even spread
    ring.addNode("A"); ring.addNode("B"); ring.addNode("C");

    std::vector<std::string> keys = {"user1", "user2", "user3", "photo42", "cart99"};
    for (const auto& k : keys) std::cout << k << " -> " << ring.getNode(k) << '\n';

    std::cout << "-- add node D --\n";
    ring.addNode("D");
    for (const auto& k : keys) std::cout << k << " -> " << ring.getNode(k) << '\n';
    return 0;
}
```

Expected output (exact node letters depend on the standard-library `std::hash`; the point is that **most keys keep their node after adding D**, only a minority move):

```text
user1 -> B
user2 -> A
user3 -> C
photo42 -> A
cart99 -> C
-- add node D --
user1 -> B
user2 -> A
user3 -> D
photo42 -> A
cart99 -> C
```

*(Your letters may differ by platform; the invariant to verify: adding D reassigns only a fraction of keys, not all.)*

### 7.3 Thread-safe cache wrapper (monitor object)

```cpp
// file: ts_cache.cpp
// build: g++ -std=c++20 -Wall -Wextra -Wpedantic -pthread ts_cache.cpp -o ts && ./ts
#include <iostream>
#include <mutex>
#include <optional>
#include <shared_mutex>
#include <string>
#include <thread>
#include <unordered_map>
#include <vector>

// Read/write-locked key-value cache: many concurrent readers, exclusive writers.
template <typename K, typename V>
class ConcurrentCache {
    mutable std::shared_mutex m_;
    std::unordered_map<K, V> map_;
public:
    std::optional<V> get(const K& k) const {
        std::shared_lock lk(m_);                 // shared (read) lock
        auto it = map_.find(k);
        if (it == map_.end()) return std::nullopt;
        return it->second;
    }
    void put(const K& k, V v) {
        std::unique_lock lk(m_);                 // exclusive (write) lock
        map_[k] = std::move(v);
    }
};

int main() {
    ConcurrentCache<int, int> cache;
    std::vector<std::thread> writers;
    for (int t = 0; t < 4; ++t)
        writers.emplace_back([&, t]{ for (int i = 0; i < 25; ++i) cache.put(t * 25 + i, (t * 25 + i) * 2); });
    for (auto& w : writers) w.join();

    int found = 0;
    for (int i = 0; i < 100; ++i) if (cache.get(i)) ++found;
    std::cout << "entries present: " << found << '\n';
    std::cout << "value at 42: " << cache.get(42).value_or(-1) << '\n';
    return 0;
}
```

Expected output:

```text
entries present: 100
value at 42: 84
```

---

## 8. Step-by-Step Walkthroughs

### 8.1 LRU trace (§7.1), capacity 2

```text
put(1,"one")   list: [1]            index:{1}
put(2,"two")   list: [2,1]          index:{1,2}
get(1)=one     list: [1,2]          (1 moved to front)  hit
put(3,"three") full -> evict back=2 list: [3,1]  index:{1,3}   "evict 2"
get(2)=MISS    miss (2 evicted)
get(3)=three   list:[3,1] hit
hits=2 misses=1 -> hit rate 2/3 = 0.6667
```

The `splice` moves an existing node to the front in O(1) without invalidating the iterator stored in the map — that's the trick that makes both `get` and `put` O(1).

### 8.2 Consistent hashing: why only K/N keys move

Before adding D, each key maps to the first node clockwise. When D is inserted at ring positions, it only "captures" the keys that lie in the arc between D's positions and the previous node (counter-clockwise). All other keys' clockwise-nearest node is unchanged. With V virtual nodes, D captures roughly `1/(N+1)` of the space — so ≈ K/(N+1) keys move, versus ~all keys under `hash % N`.

### 8.3 Back-of-envelope: sizing a cache

*"Design a cache for 10M users, 1 KB profile each, 80% served from cache."*
1. Working set if we cached everyone: 10M × 1 KB = **10 GB**. Too big for one box's hot set? Maybe fine for RAM, but we only need the *hot* subset.
2. Assume 20% are active daily → 2M × 1 KB = **2 GB** hot set → fits comfortably in a Redis node.
3. At 100k QPS with 80% hit rate: 20k QPS reach the DB. Ensure the DB (with replicas) handles 20k QPS or raise hit rate / add nodes.
4. Add TTL + cache-aside; guard hot keys against stampede with single-flight.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++17/20) |
|---|---|---|
| Cache miss return | sentinel / out-param `bool found` | `std::optional<V>` |
| O(1) LRU move | manual node relinking | `std::list::splice` |
| Hash map | `std::map` (O(log n)) or custom | `std::unordered_map` (avg O(1)) |
| Thread-safe cache | manual pthread mutex | `std::shared_mutex` + `shared_lock`/`unique_lock` |
| Ring lookup | hand-coded binary search | `std::map::upper_bound` |
| String hashing | custom hash | `std::hash<std::string>` |

---

## 10. Cross-Language Comparison

| Aspect | C++ | Java | Rust | Python | Go |
|---|---|---|---|---|---|
| Built-in LRU | none (build it) | `LinkedHashMap` (accessOrder) | crates (`lru`) | `functools.lru_cache` | container/list + map |
| Hash map | `unordered_map` | `HashMap` | `HashMap` | `dict` | `map` |
| Distributed cache | Redis/memcached client libs | same | same | same | same |
| RW lock | `shared_mutex` | `ReentrantReadWriteLock` | `RwLock` | `threading` (GIL limits) | `sync.RWMutex` |
| REST framework | Drogon/Crow/Pistache | Spring | actix/axum | FastAPI/Flask | net/http |

**Note:** C++ rarely serves public REST directly at scale; it's common for latency-critical internal services (often via gRPC) and for the cache/DB layer itself. Interviews still expect you to reason about REST design.

---

## 11. Compiler Behavior & Memory Implications

- **`std::list` node** = value + two pointers (prev/next), each node a separate heap allocation → poor locality but O(1) splice. That's the classic LRU trade-off (pointer-chasing vs O(1) reorder).
- **`std::unordered_map`** stores a bucket array + heap-allocated nodes; iterators/pointers to nodes stay **stable** across insert (crucial: we store list iterators in the map).
- **`std::optional<V>`** stores `V` inline plus a bool; no heap allocation for the optional itself.
- **`std::shared_mutex`** is larger and slightly slower to lock than a plain `mutex`; worth it only when reads vastly outnumber writes.
- **`std::map` (ring)** is a red-black tree: `upper_bound` is O(log n); nodes are heap-allocated and ordered.

---

## 12. Performance Considerations

- **Hit rate dominates.** Doubling hit rate often beats micro-optimizing the cache internals. Instrument it.
- **LRU cost:** O(1) per op but cache-unfriendly (linked list). For CPU caches / very hot in-process caches, consider array-based or sharded designs.
- **Lock contention:** a single mutex around a hot cache becomes the bottleneck. **Shard the cache** (N independent maps keyed by `hash(key) % N`, each with its own lock) or use `shared_mutex` for read-heavy loads.
- **Consistent hashing:** more virtual nodes = smoother load but larger ring / slower lookup; 100–200 vnodes/node is typical.
- **Serialization** (JSON) often dominates API latency; prefer compact formats (protobuf) for internal hot paths.
- **Tail latency (p99)** is driven by cache misses, GC pauses (other languages), and lock waits — design for the tail, not the average.

---

## 13. Common Mistakes

- **No eviction policy / unbounded cache** → memory blowup. Always cap and evict.
- **Storing iterators/pointers that get invalidated** — works with `list`+`unordered_map` because both keep node stability; would break with `vector`.
- **Ignoring invalidation** → serving stale data. Choose TTL / write-through / versioning deliberately.
- **`hash(key) % N` sharding** → re-sharding moves everything. Use consistent hashing.
- **Stateful services** that pin sessions to a node → can't scale/failover. Externalize state.
- **Thundering herd** on hot-key expiry → DB meltdown. Add single-flight / jittered TTL.
- **Verbs in REST URLs** (`/getUser`) and misusing status codes (200 for errors). Use nouns + correct codes.
- **Non-idempotent retries** duplicating charges/orders. Use idempotency keys.
- **Unbounded queries** (no pagination) returning millions of rows.
- **Breaking API changes without versioning.**

---

## 14. Best Practices & Coding Standards

- **Cache-aside + TTL** as the default; add write-through only where strong freshness matters.
- **Bound every cache**; pick LRU unless you have a reason (LFU for skewed permanent hotness).
- **Instrument** hit rate, evictions, latency; alert on hit-rate drops.
- **Shard locks** for concurrency; use `shared_mutex` for read-heavy caches.
- **Design APIs resource-first**; use correct verbs/status codes; version from day one (`/v1`).
- **Make writes idempotent** (or use idempotency keys); paginate all list endpoints (prefer cursors).
- **Return structured errors** and rate-limit with **429 + Retry-After**.
- **Prefer statelessness**; push session/state to Redis/DB.
- For internal service calls prefer **gRPC/protobuf**; expose **REST/JSON** at the edge for browsers.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe:**
- Implement an **O(1) LRU** live (very common coding+design hybrid).
- Explain **eviction/write/invalidation** policies and pick correctly for a scenario.
- Reason about **scaling**: stateless services, sharding, replication, consistent hashing, CAP.
- Do **back-of-envelope** capacity math confidently.
- Design a **clean REST API** for a given domain; discuss idempotency, pagination, versioning, rate limiting.
- Discuss **trade-offs** (consistency vs availability, write-through vs write-back).

**Real usage:** every large system has caches (Redis/memcached, CDN), horizontal scaling behind load balancers, sharded/replicated databases, and versioned APIs. Consistent hashing underlies distributed caches and databases (Cassandra, DynamoDB). This chapter is the "systems literacy" an SDE-II is expected to have even in a C++-heavy role.

---

## 16. FAQs

- **Q:** LRU or LFU?
  **A:** LRU by default (matches temporal locality, simpler, O(1)). LFU when a stable set of items is permanently hot and recency misleads (LFU keeps the perennial favorites; LRU might evict them during a burst of one-off requests).

- **Q:** Write-through vs write-back?
  **A:** Write-through for consistency/durability (banking); write-back for write-heavy, loss-tolerant workloads (metrics, counters) where you batch flushes.

- **Q:** How do I keep cache consistent with the DB?
  **A:** No perfect answer. Common: cache-aside with TTL (eventual), plus explicit invalidation on writes. Accept a small staleness window or use versioned keys.

- **Q:** Why consistent hashing over `mod N`?
  **A:** `mod N` remaps almost all keys when N changes; consistent hashing moves only ≈ K/N keys, so adding/removing nodes is cheap. Virtual nodes balance load.

- **Q:** What does CAP really force?
  **A:** During a network partition you must choose consistency **or** availability. Without a partition you can have both. Most web systems pick AP + eventual consistency, DBs needing correctness pick CP.

- **Q:** REST vs gRPC vs GraphQL?
  **A:** REST for public/browser APIs (cache-friendly, simple); gRPC for fast typed internal microservices (protobuf, HTTP/2, streaming); GraphQL when clients need flexible field selection and you want to avoid over/under-fetching.

- **Q:** How do I make POST idempotent?
  **A:** Client sends an **idempotency key**; server records it and returns the same result for retries with that key, so a retried "create order" doesn't double-charge.

- **Q:** How big should my cache be?
  **A:** Size it to the **hot working set**, not the whole dataset. Measure hit rate vs size and pick the knee of the curve.

---

## 17. Exercises

### 17.1 Multiple Choice (20)

1. The most important cache metric is: A) size B) hit rate C) key length D) TTL
2. LRU evicts: A) oldest inserted B) least recently used C) least frequently used D) random
3. O(1) LRU uses: A) vector+map B) list+unordered_map C) two stacks D) heap
4. Write-back means: A) write cache+DB sync B) write cache now, DB later C) skip cache D) write DB only
5. Cache-aside on a miss: A) errors B) loads from DB and populates cache C) blocks writes D) evicts all
6. Thundering herd is triggered by: A) low traffic B) many misses on a hot key expiring C) large keys D) TTL=∞
7. Horizontal scaling requires services to be: A) stateful B) stateless C) single-threaded D) cached
8. `hash % N` sharding's problem on adding a node: A) nothing B) remaps ~all keys C) slower hash D) uses more RAM
9. Consistent hashing moves ~how many keys when adding a node? A) all B) none C) ≈K/N D) half
10. Virtual nodes are used to: A) save memory B) balance load across nodes C) speed hashing D) reduce TTL
11. CAP: during a partition you pick between: A) speed/space B) consistency/availability C) read/write D) TCP/UDP
12. Eventual consistency is typical of: A) CP systems B) AP systems C) single-node D) caches only
13. Which HTTP verb is NOT idempotent (typically)? A) GET B) PUT C) DELETE D) POST
14. 429 means: A) not found B) too many requests C) server error D) created
15. 201 is returned for: A) delete B) successful create C) redirect D) unauthorized
16. Cursor pagination beats offset because: A) simpler B) stable under inserts / scales C) fewer bytes D) cache-friendly
17. Idempotency keys make safe: A) GET B) retried POSTs C) DNS D) TLS
18. gRPC uses: A) JSON/HTTP1 B) protobuf/HTTP2 C) XML D) GraphQL
19. Effective latency with 90% hits (1ms) and 10% misses (50ms) ≈: A) 1ms B) 5.9ms C) 50ms D) 25ms
20. Sharding primarily scales: A) reads only B) writes + storage C) latency D) TTL

### 17.2 Output Prediction (10)

1. §7.1: output line after `get(1)`.
2. §7.1: which key is evicted on `put(3,...)` and what is printed?
3. §7.1: `get(2)` result after eviction.
4. §7.1: final hit rate printed.
5. §7.3: "entries present" count.
6. §7.3: "value at 42".
7. LRU cap=3, ops: put A,B,C; get A; put D → which key evicted? (B)
8. LFU vs LRU: keys A(hit 100×), B(hit 1×), cap forces one eviction on inserting C — which does LFU evict? (B)
9. With 80% hit @2ms and 20% miss @20ms, effective latency? (5.6ms)
10. `ring.getNode("x")` on an empty ring returns? (empty string)

### 17.3 Debugging (10)

1. LRU stores values in a `vector` and keeps indices in a map — indices shift on erase. Fix (use `list`).
2. LRU never evicts (missing size check) → unbounded memory. Add capacity check.
3. `get` doesn't move the node to front → not truly LRU. Add `splice`.
4. Sharding with `hash % N`; adding a node breaks everything. Switch to consistent hashing.
5. Thread-unsafe cache accessed by many threads → data race. Add `shared_mutex`.
6. Using `unique_lock` for reads kills read concurrency. Use `shared_lock` for reads.
7. Cache with no TTL serves stale data forever. Add expiry/invalidation.
8. Consistent-hash `getNode` doesn't wrap at ring end → keys past the last node get no node. Add wrap to `begin()`.
9. REST endpoint uses GET to delete a resource (unsafe/cached). Use DELETE.
10. POST create is retried and double-creates. Add idempotency key handling.

### 17.4 Coding (10)

1. Add **TTL** to the LRU: entries expire after N ms (store insert time; lazily evict on `get`).
2. Implement an **LFU cache** with O(1) `get`/`put` using frequency buckets.
3. Add **sharding**: `ShardedCache<N>` holding N `LRUCache` shards, each with its own mutex.
4. Add cache **statistics**: hits, misses, evictions, current size; print a report.
5. Implement **single-flight**: concurrent misses for the same key trigger only one loader call.
6. Implement a **write-through** cache that also updates a mock DB map.
7. Extend the consistent-hash ring to return **N replicas** (next N distinct nodes clockwise).
8. Implement **cursor pagination** over an in-memory list (return items + next cursor).
9. Implement a **token-bucket rate limiter** middleware returning allow/deny + Retry-After (reuse Ch 60).
10. Design (headers + method signatures) a REST-like C++ service interface for a URL shortener (`shorten`, `resolve`).

### 17.5 Advanced Coding (5)

1. Build a **sharded, thread-safe LRU** with per-shard locks; benchmark throughput vs a single-lock LRU under 8 threads.
2. Implement a **consistent-hashing distributed cache simulator**: add/remove nodes and report the fraction of keys that move (should be ≈ 1/N).
3. Implement an **ARC-style (or 2Q) cache** that adapts between recency and frequency; compare hit rate with plain LRU on a skewed access trace.
4. Implement **request coalescing (single-flight)** with `std::future`/`std::shared_future` so N concurrent misses share one load.
5. Design and implement a small **in-memory key-value store** with TTL, LRU eviction, and a REST-like command interface (`SET k v [ttl]`, `GET k`, `DEL k`), parsing text commands and printing responses.

### 17.6 Scenario-Based & Company Questions

1. **Amazon:** "Design a product-catalog read cache for 100M products, 500k QPS reads." Sizing, hit rate, eviction, invalidation on price change?
2. **Meta:** "Design the caching + fanout for a news feed." Where do caches sit; how to handle hot celebrities (hot keys)?
3. **Google:** "Design a URL shortener." Key generation, cache, sharding, read/write ratio, consistency.
4. **Uber:** "Design an API for requesting a ride." Resource modeling, idempotency (don't double-book), rate limiting, versioning.
5. **Microsoft:** "Your cache hit rate dropped from 95% to 60% after a deploy." How do you debug it?
6. **Netflix/CDN:** "Why is a CDN a cache, and what eviction/TTL considerations apply at the edge?"

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-B, 4-B, 5-B, 6-B, 7-B, 8-B, 9-C, 10-B, 11-B, 12-B, 13-D, 14-B, 15-B, 16-B, 17-B, 18-B, 19-B, 20-B.

**Output Prediction:**
1. `get(1) = one`.
2. Key **2** evicted; prints `  evict 2`.
3. `get(2) = MISS`.
4. `hit rate = 0.666667`.
5. **100**.
6. **84**.
7. **B** (A was refreshed by `get A`, B is now LRU).
8. LFU evicts **B** (frequency 1 < 100).
9. 0.8×2 + 0.2×20 = 1.6 + 4.0 = **5.6ms**.
10. Empty string `""`.

**Debugging:**
1. Use `std::list` (stable nodes) + `unordered_map<key, list::iterator>`.
2. Before insert, if `size == cap` evict back.
3. On `get`, `splice` the node to `begin()`.
4. Replace with a consistent-hash ring (`std::map` + `upper_bound`).
5. Wrap map access with `std::shared_mutex`.
6. Use `std::shared_lock` on reads, `std::unique_lock` on writes.
7. Store timestamps + TTL; evict expired lazily on access or via a sweeper.
8. If `upper_bound == end()`, use `ring_.begin()` (wrap).
9. Use the `DELETE` verb (idempotent, not cached).
10. Record idempotency key; return prior result on retry.

**Coding & Advanced:** Reference solutions build on §7. Rubric: correctness (O(1) where required), clean compile under `-Wall -Wextra -Wpedantic`, thread-safety where relevant, and a `main` demonstrating behavior. E.g., **17.5 #2** must print a moved-key fraction near `1/N` (e.g., adding the 4th node moves ≈25% of keys); **17.5 #4** must show that with N concurrent `get(missKey)` the loader lambda is invoked exactly once (use an atomic counter).

**Scenario answers (sketch):**
1. Cache-aside in Redis sized to the hot subset (not all 100M); LRU eviction; invalidate/update on price-change events (write-through for prices); replicas + sharding by productId (consistent hashing) for 500k QPS.
2. Per-user timeline cache; fanout-on-write for normal users, fanout-on-read for celebrities (hot keys) to avoid write amplification; replicate hot keys.
3. Base62 of an incrementing/sharded ID or hash; heavy read:write (100:1) → cache resolves; shard by short-code; eventual consistency fine.
4. `POST /rides` with idempotency key (no double-book); `GET /rides/{id}`; 429 rate limiting; `/v1`; states as resource fields.
5. Compare deploy diff: TTL change? key format change (cache-busting all keys)? new field making keys unique? traffic shift to cold data? Check eviction/OOM and hit-rate by key prefix.
6. CDN caches static/edge content near users; TTL via `Cache-Control`; eviction by LRU + capacity; invalidation via purge/versioned URLs.

---

## 18. Memory Tricks

- **Cache = Countertop.** Small, fast, near the chef; evict the least-used jar (LRU).
- **LRU data structure = "HList":** **H**ashmap + linked **List**.
- **Write policies "T-B-A":** **T**hrough (sync both), **B**ack (later), **A**round (skip cache).
- **CAP = "Pick 2, but P is mandatory":** during Partition, choose **C** or **A**.
- **Consistent hashing = clock:** key walks **clockwise** to the next node; add a node, only its arc moves.
- **REST verbs "GET-POST-PUT-PATCH-DELETE"** = read-create-replace-modify-remove.

---

## 19. Summary + Pointer-Based Recap

Caching exploits locality to keep hot data fast and close; the key knobs are eviction policy (LRU by default), write policy (through/back/around), and invalidation (TTL/versioning/cache-aside), with hit rate as the north-star metric. Scalability means going stateless and horizontal: load balancers spread traffic, replication scales reads, sharding scales writes/storage, and consistent hashing makes membership changes cheap. CAP forces a consistency-vs-availability choice under partition; most systems choose eventual consistency. Good API design models resources with correct HTTP verbs/status codes, is idempotent and paginated, versioned, rate-limited, and returns structured errors — with REST at the edge and gRPC internally.

**Pointer-based recap:**
- Cache works via temporal + spatial locality; measure **hit rate**.
- Eviction: **LRU** (O(1) via list+hashmap) default; LFU for permanent hotness.
- Write: through (consistent), back (fast, lossy), around (skip). Invalidate via TTL/versioning; guard against stampede/penetration/hot keys.
- Scale: stateless + horizontal; LB, replication (reads), sharding (writes); **consistent hashing** + virtual nodes.
- **CAP:** partition ⇒ choose C or A; eventual consistency common.
- Back-of-envelope: QPS, memory, latency ladders.
- API: resources + verbs + status codes; idempotency, pagination (cursor), versioning, 429 rate limiting; REST vs gRPC vs GraphQL.

---

## 20. Revision Notes + Cheat Sheet

```text
CACHING / SCALABILITY / API ONE-SCREEN CHEAT SHEET
──────────────────────────────────────────────────────────
CACHING
  metric: HIT RATE ; eff.latency = hit%·hitLat + miss%·missLat
  eviction: LRU(default,O(1)=list+hashmap) LFU FIFO Random TTL
  write: through(sync) | back(async) | around(skip)
  invalidate: TTL | write-through | versioned keys | cache-aside
  hazards: thundering herd, penetration(neg cache/bloom), hot key
SCALABILITY
  vertical(up) vs horizontal(out, needs STATELESS)
  LB | replication(read scale) | sharding(write/storage scale)
  consistent hashing: key->first node CLOCKWISE; add node moves K/N;
     virtual nodes balance load
  CAP: partition => choose Consistency OR Availability (eventual=AP)
  BOTE: 1 day=86400s; RAM~100ns; SSD~100us; DC RTT~0.5ms
API DESIGN (REST)
  nouns not verbs: GET /users/42/orders
  verbs: GET(read) POST(create) PUT(replace) PATCH(update) DELETE
  codes: 200 201 204 | 400 401 403 404 409 429 | 500 503
  idempotency keys (safe POST retries); cursor pagination; /v1;
  429+Retry-After; structured error JSON
  REST(edge,cacheable) gRPC(internal,protobuf/HTTP2) GraphQL(field-pick)
──────────────────────────────────────────────────────────
```
