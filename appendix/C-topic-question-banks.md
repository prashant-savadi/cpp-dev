# Appendix C — Topic Question Banks

> **600 focused interview questions with complete answers — 100 each across STL, OOP, Memory Management, Multithreading, System Design, and Behavioral.** Use these banks for rapid-fire self-testing: cover the answer, attempt aloud in ~60–90 seconds, then check. Difficulty is tagged per question as `Easy`, `Medium`, or `Hard`. All C++ code is valid C++17/20 and compiles clean under `-std=c++20 -Wall -Wextra`.

---

## How to Use These Banks

- **Spaced repetition:** cycle through one bank per day; re-test the ones you miss the next morning.
- **Simulate pressure:** set a timer. If you can't answer in ~90 seconds, mark it and move on.
- **Explain out loud.** Interviews reward clear verbal reasoning, not silent recall.
- **Cross-reference** the main chapters for depth, [Appendix D](D-cheat-sheets.md) for complexity/keyword tables, and [Appendix F](F-last-week-last-day-plan.md) for the revision schedule.

| # | Bank | Questions | Focus | Primary Weeks |
|---|------|:---------:|-------|:-------------:|
| 1 | [STL](#1-stl--100-questions) | 100 | Containers, iterators, algorithms, ranges | 4 |
| 2 | [OOP](#2-oop--100-questions) | 100 | Classes, polymorphism, vtables, copy/move, SOLID | 2 |
| 3 | [Memory Management & Pointers](#3-memory-management--pointers--100-questions) | 100 | Stack/heap, smart pointers, RAII, pointer bugs | 3 |
| 4 | [Multithreading & Concurrency](#4-multithreading--concurrency--100-questions) | 100 | Threads, locks, atomics, memory model | 6 |
| 5 | [System Design (LLD + HLD)](#5-system-design-lld--hld--100-questions) | 100 | Patterns, LLD skeletons, scalability | 8 |
| 6 | [Behavioral](#6-behavioral--100-questions) | 100 | STAR stories, leadership principles | 8 |
| | **Total** | **600** | | |

---

## 1. STL — 100 Questions

A focused question bank covering the C++ Standard Template Library: containers, iterators, algorithms, adaptors, and the modern utility vocabulary types every SDE-II should command cold.

**1.** `Easy` — **What is the difference between `std::vector` and `std::array`?**
`std::array<T, N>` is a fixed-size, stack-allocated aggregate whose size `N` is a compile-time constant part of its type. `std::vector<T>` owns a heap-allocated, dynamically resizable buffer and can grow/shrink at runtime. `std::array` has no allocator and never invalidates on "resize" (it can't resize); `std::vector` reallocates and invalidates iterators when it grows past capacity. Use `std::array` for small, fixed collections; `std::vector` for anything dynamic.

```cpp
std::array<int, 3> a{1, 2, 3};   // size baked into the type
std::vector<int> v{1, 2, 3};     // size known only at runtime
v.push_back(4);                  // amortized O(1)
```

**2.** `Easy` — **What are the three broad categories of STL containers?**
Sequence containers (`vector`, `deque`, `list`, `forward_list`, `array`) keep elements in a linear, insertion-defined order. Associative containers (`map`, `set`, `multimap`, `multiset`) keep elements sorted by key using a balanced tree. Unordered associative containers (`unordered_map`, `unordered_set`, and their multi variants) store elements in hash buckets with no meaningful order. Container adaptors (`stack`, `queue`, `priority_queue`) wrap another container to expose a restricted interface.

**3.** `Easy` — **How does `std::vector` achieve amortized O(1) `push_back`?**
It over-allocates: capacity grows geometrically (commonly ×1.5 or ×2) rather than by one element. Most `push_back`s just construct into spare capacity in O(1). Occasionally a `push_back` triggers a reallocation that copies/moves all `n` elements, an O(n) event, but because these expensive events become geometrically rarer, the cost averaged over all insertions is O(1). This amortized analysis relies on geometric growth; linear growth would give O(n) amortized.

**4.** `Easy` — **Explain the difference between `size()` and `capacity()` for `std::vector`.**
`size()` is the number of constructed elements currently in the vector. `capacity()` is the number of elements the currently allocated storage can hold before a reallocation is required. Always `size() <= capacity()`. `reserve(n)` raises capacity without changing size; `resize(n)` changes size (constructing or destroying elements). The gap `capacity() - size()` is spare space that lets `push_back` avoid reallocating.

```cpp
std::vector<int> v;
v.reserve(100);          // capacity() >= 100, size() == 0
v.push_back(1);          // no reallocation
```

**5.** `Medium` — **What does `reserve()` do and when should you call it?**
`reserve(n)` ensures capacity is at least `n`, allocating a single buffer up front. Call it when you know (even approximately) the final element count before a series of `push_back`s: it avoids repeated reallocations and the iterator/reference invalidation they cause, and it can measurably cut runtime. It never reduces capacity and never changes `size()`. It does not construct elements, so it differs from `resize()`.

**6.** `Medium` — **What is `shrink_to_fit()` and what are its caveats?**
`shrink_to_fit()` is a non-binding request to reduce `capacity()` down to `size()`, releasing unused memory. It is *non-binding*: implementations may ignore it. When honored, it typically reallocates into a smaller buffer, which **invalidates all iterators, pointers, and references**. Use it after you've shrunk a large vector and want the memory back. The classic pre-C++11 alternative was the "swap trick": `std::vector<T>(v).swap(v)`.

**7.** `Easy` — **When would you choose `std::deque` over `std::vector`?**
Choose `std::deque` when you need efficient insertion/removal at *both* ends: `push_front`/`pop_front` are O(1), which `vector` lacks. `deque` provides O(1) random access like `vector`, but its elements are not stored in a single contiguous block — they live in fixed-size chunks — so `deque` has no `data()` and is less cache-friendly. Prefer `vector` for contiguous storage and raw-pointer interop; `deque` for double-ended queues.

**8.** `Medium` — **How is `std::deque` typically implemented, and what does that imply about iterators?**
A `deque` is usually a "map" (array) of pointers to fixed-size memory blocks. Random access works by computing which block and offset an index maps to. Because storage is chunked, elements are *not* contiguous, so you can't get a single `data()` pointer. Insertion at either end may allocate a new block but does not move existing elements, so references to existing elements stay valid — though iterators are invalidated by any insertion/erasure that isn't at an end.

**9.** `Easy` — **What is `std::list` and its main trade-off?**
`std::list` is a doubly linked list: O(1) insertion and removal anywhere given an iterator, and stable iterators/references (they survive insertions and other elements' erasures). The trade-offs are no random access (`operator[]` doesn't exist), O(n) traversal to reach a position, one heap node per element (memory overhead), and poor cache locality. Use it when you frequently splice or insert/erase in the middle and hold iterators long-term.

**10.** `Medium` — **How does `std::forward_list` differ from `std::list`?**
`std::forward_list` is a singly linked list: it stores only a forward pointer per node, so it's more memory-efficient than `std::list` but can only be traversed forward. It has no `size()` (to stay zero-overhead), no `back()`/`push_back`, and offers `insert_after`/`erase_after`/`before_begin` because you can only splice relative to a preceding node. Use it when you need a minimal-footprint singly linked list and never traverse backward.

**11.** `Medium` — **Why do `std::list` and `std::forward_list` provide member `sort`, `unique`, `merge`, and `remove`?**
The generic `std::sort` requires random-access iterators, which lists don't provide, so lists supply a member `sort` (a merge sort that relinks nodes) that works with bidirectional/forward iterators. Similarly, list member `remove`/`unique`/`merge`/`splice` operate by relinking nodes rather than moving elements, which is both correct for node-based storage and cheaper (no element moves, no iterator invalidation for untouched nodes). The free `std::remove` only reorders values and can't actually delete nodes.

**12.** `Easy` — **What is `std::string` fundamentally?**
`std::string` is `std::basic_string<char>`: a dynamically sized, contiguous, null-terminated (since C++11, `data()` is guaranteed null-terminated) sequence of characters that owns its buffer. It behaves much like a `vector<char>` with string-specific operations (`substr`, `find`, `+`, `c_str`). It manages capacity/reallocation the same way as `vector`, and most implementations add the small-string optimization for short strings.

**13.** `Medium` — **What is the Small String Optimization (SSO)?**
SSO stores short strings directly inside the `std::string` object (in a small inline buffer, typically 15–22 bytes depending on implementation) instead of on the heap, avoiding an allocation for common short strings. When the string exceeds the inline capacity, it switches to heap storage. Benefits: fewer allocations, better locality for small strings. Consequence: moving a small string may copy bytes rather than steal a pointer, and `capacity()` starts at the inline size, not 0.

**14.** `Medium` — **What is `std::string_view` and what problem does it solve?**
`std::string_view` (C++17) is a non-owning, read-only view over a contiguous character sequence: a `{const char*, size_t}` pair. It lets functions accept "any string-like thing" (`std::string`, string literal, char buffer) without copying or forcing a `std::string` construction. Passing `string_view` by value is cheap. It's ideal for read-only parameters like `parse(std::string_view)`.

```cpp
size_t count_a(std::string_view s) {           // no copy, no allocation
    return std::count(s.begin(), s.end(), 'a');
}
```

**15.** `Hard` — **What are the lifetime dangers of `std::string_view`?**
A `string_view` does not own or extend the lifetime of the data it points to; it's a borrowed pointer+length. Dangling arises when the underlying buffer dies while the view lives: returning a `string_view` to a local `std::string`, viewing a temporary (`std::string_view sv = std::string("x") + "y";` — the temporary dies at the end of the full expression), or storing a view of a string that later reallocates. Also, `string_view` is not guaranteed null-terminated, so never pass `.data()` to C APIs expecting NUL termination.

**16.** `Easy` — **What is the difference between `std::map` and `std::unordered_map`?**
`std::map` is an ordered associative container (a balanced binary search tree, typically red-black) keeping keys sorted by a comparator; lookup/insert/erase are O(log n), and iteration yields keys in sorted order. `std::unordered_map` is a hash table: average O(1) lookup/insert/erase but O(n) worst case, no ordering, and it needs a hash function. Choose `map` when you need ordering or range queries; `unordered_map` when you just need fast key lookup.

**17.** `Medium` — **On what data structure is `std::map` based, and why?**
`std::map` (and `set`, `multimap`, `multiset`) is based on a self-balancing binary search tree, almost universally a red-black tree in practice. The standard doesn't mandate red-black specifically but requires the complexity guarantees a balanced BST provides: O(log n) search/insert/erase and sorted, in-order traversal. Balancing keeps height O(log n) so operations don't degrade to O(n) as an unbalanced BST could.

**18.** `Medium` — **What guarantees do `std::map` iterators have across insert and erase?**
For node-based associative containers, insertion never invalidates any iterators or references, and erasure invalidates only iterators/references to the erased element. Elements are stable nodes; rebalancing rearranges tree pointers but does not move the stored objects. This is a key advantage over `vector`, and it's why you can safely erase-while-iterating using the `it = m.erase(it)` idiom (C++11) without invalidating the rest.

**19.** `Easy` — **Explain `operator[]` vs `.at()` vs `.find()` on `std::map`.**
`operator[]` returns a reference to the mapped value, **default-inserting** a value-initialized element if the key is absent (so it can't be used on a `const map` and silently mutates). `.at(key)` returns a reference but throws `std::out_of_range` if the key is missing; it works on const maps and never inserts. `.find(key)` returns an iterator (`end()` if absent) and never inserts — the correct tool for "does this key exist?" checks.

```cpp
if (auto it = m.find(k); it != m.end()) use(it->second);  // no insertion
```

**20.** `Easy` — **What is the difference between `std::set` and `std::multiset`?**
`std::set` stores unique keys; inserting a duplicate is a no-op and `insert` reports failure. `std::multiset` allows duplicate equivalent keys, storing each occurrence. Both keep elements sorted and offer O(log n) operations. On `multiset`, `count(k)` can exceed 1, and `equal_range`/`lower_bound`/`upper_bound` are the tools to address the whole run of equal keys.

**21.** `Medium` — **How do `lower_bound`, `upper_bound`, and `equal_range` work on ordered associative containers?**
`lower_bound(k)` returns an iterator to the first element not less than `k` (first `>= k`); `upper_bound(k)` returns the first element strictly greater than `k` (first `> k`); `equal_range(k)` returns the pair `{lower_bound, upper_bound}` — the half-open range of all elements equivalent to `k`. All are O(log n) as members. They rely on the container's comparator, so prefer the member functions over the free `std::lower_bound` on trees (the free versions would be O(n) because tree iterators aren't random-access).

**22.** `Hard` — **What is a "transparent comparator" and why does it matter (`std::less<>`)?**
By default `std::map<std::string, V>::find` takes a `const std::string&`, so calling `find("literal")` constructs a temporary `std::string`. Declaring the map with a transparent comparator, `std::map<std::string, V, std::less<>>`, enables heterogeneous lookup: `find`, `count`, `lower_bound`, etc. accept any type comparable with the key (e.g. `std::string_view` or `const char*`) without constructing a `std::string`. It's opt-in because it can change overload resolution.

```cpp
std::map<std::string, int, std::less<>> m;
m.find(std::string_view{"key"});   // no temporary std::string
```

**23.** `Hard` — **How does `std::unordered_map` handle collisions, and what is the load factor?**
`std::unordered_map` uses separate chaining: each bucket holds a linked list (or equivalent) of elements whose hashes map to that bucket. The **load factor** is `size() / bucket_count()` — the average elements per bucket. When it exceeds `max_load_factor()` (default 1.0), the table rehashes: it allocates more buckets and redistributes elements, keeping average O(1) operations. High load factor means longer chains and slower lookups; too many buckets wastes memory.

**24.** `Medium` — **What is rehashing and what does it invalidate?**
Rehashing rebuilds the bucket array (more buckets) and redistributes all elements, triggered when insertion would push the load factor past `max_load_factor()`, or explicitly via `rehash(n)`/`reserve(n)`. Rehashing **invalidates all iterators** and changes bucket ordering, but — crucially — it does **not** invalidate pointers or references to elements, because the elements themselves are stable nodes that are merely re-linked into different buckets.

**25.** `Medium` — **How do you avoid repeated rehashing when bulk-inserting into an `unordered_map`?**
Call `reserve(n)` before inserting `n` elements. `unordered_map::reserve(n)` sets the bucket count so that `n` elements fit without exceeding `max_load_factor()`, so the whole batch inserts without any intermediate rehash. This mirrors `vector::reserve` and is one of the most effective, easily missed optimizations for hash-heavy code.

```cpp
std::unordered_map<int, int> m;
m.reserve(1'000'000);   // one allocation strategy, no repeated rehashing
```

**26.** `Hard` — **What makes a good hash function, and how do you provide one for a custom key?**
A good hash spreads keys uniformly across the output range to minimize collisions and is fast to compute; it must be consistent with `operator==` (equal keys hash equal). For a custom type, specialize `std::hash` or pass a hash functor as a template argument. Combine field hashes carefully (don't just XOR, which loses information on symmetric fields); a common pattern is a boost-style `hash_combine`.

```cpp
struct Point { int x, y; };
struct PointHash {
    size_t operator()(const Point& p) const noexcept {
        size_t h = std::hash<int>{}(p.x);
        h ^= std::hash<int>{}(p.y) + 0x9e3779b9 + (h << 6) + (h >> 2);
        return h;
    }
};
std::unordered_set<Point, PointHash> s;
```

**27.** `Easy` — **What are the STL container adaptors?**
`std::stack` (LIFO), `std::queue` (FIFO), and `std::priority_queue` (largest-first by default). They are *adaptors*, not containers: they wrap an underlying container and expose a restricted interface. `stack` and `queue` default to `std::deque`; `priority_queue` defaults to `std::vector` plus heap algorithms. They deliberately hide iterators to enforce their access discipline.

**28.** `Medium` — **How is `std::priority_queue` implemented and what is its default ordering?**
`std::priority_queue` is a binary heap built on top of a random-access container (default `std::vector`) using `std::make_heap`/`push_heap`/`pop_heap`. By default it uses `std::less`, producing a **max-heap**: `top()` is the greatest element. `push` and `pop` are O(log n); `top` is O(1). For a min-heap, use `std::priority_queue<T, std::vector<T>, std::greater<T>>`.

```cpp
std::priority_queue<int, std::vector<int>, std::greater<>> minHeap;
minHeap.push(5); minHeap.push(1);
int smallest = minHeap.top();   // 1
```

**29.** `Easy` — **Why can't you iterate over a `std::stack` or `std::queue`?**
Because adaptors deliberately restrict the interface to their access discipline: a stack exposes only `push`/`pop`/`top`, a queue only `push`/`pop`/`front`/`back`. Exposing iterators would let callers bypass LIFO/FIFO semantics, defeating the abstraction's purpose. If you need iteration, use the underlying container directly (e.g. a `std::deque` or `std::vector`) instead of an adaptor.

**30.** `Medium` — **What are the five iterator categories and how do they relate?**
Input, Output, Forward, Bidirectional, and Random-Access (C++20 adds Contiguous). They form a hierarchy of increasing capability: Forward refines Input; Bidirectional refines Forward (adds `--`); Random-Access refines Bidirectional (adds `+ n`, `[]`, ordering); Contiguous refines Random-Access (elements physically adjacent in memory). Input/Output are single-pass; Forward and up are multi-pass. Algorithms state the weakest category they require.

**31.** `Medium` — **Which iterator category does each major container provide?**
`vector`, `array`, and `std::string` provide contiguous (hence random-access) iterators. `deque` provides random-access iterators (but *not* contiguous). `list`, `set`, `map`, `multiset`, `multimap` provide bidirectional iterators. `forward_list` and the unordered containers provide forward iterators. This directly determines which algorithms work: e.g. `std::sort` needs random-access, so it works on `vector`/`deque` but not `list`.

**32.** `Hard` — **State the iterator invalidation rules for `std::vector`.**
Any operation that reallocates (a `push_back`/`insert`/`emplace_back`/`resize` that exceeds capacity, or `shrink_to_fit`) invalidates **all** iterators, pointers, and references. `insert`/`erase` without reallocation invalidate everything **at or after** the modification point (erase invalidates from the erased element onward; insert from the insertion point onward if no realloc). `reserve` invalidates all if it reallocates. `clear` invalidates all but keeps capacity. Elements before an insertion point (with no realloc) remain valid.

**33.** `Hard` — **Contrast iterator invalidation across `vector`, `deque`, `list`, and node-based associative containers.**
`vector`: reallocation invalidates all; otherwise everything from the modification point on. `deque`: insert/erase at either **end** keeps element references valid but invalidates all *iterators*; insert/erase in the middle invalidates all. `list`/`forward_list`: only iterators/references to the *erased* element are invalidated; everything else survives (including across insertions). Node-based `map`/`set`: same as list — insert invalidates nothing, erase invalidates only the erased node. Unordered containers: rehash invalidates iterators but not references; erase invalidates only the erased element.

**34.** `Easy` — **What is the erase-remove idiom and why is it needed?**
`std::remove`/`std::remove_if` can't actually delete elements — they only shift the "kept" elements to the front and return an iterator to the new logical end, leaving the tail in an unspecified state; the container's size is unchanged. You must follow up with the container's `erase` to physically drop the tail. That two-step is the erase-remove idiom.

```cpp
v.erase(std::remove(v.begin(), v.end(), 0), v.end());   // removes all 0s
```

**35.** `Medium` — **Why can't `std::remove` change the container's size, and what replaced the idiom in C++20?**
`std::remove` operates only through iterators; it has no knowledge of the container, so it physically cannot resize it — hence the mandatory `erase` step. C++20 added free functions `std::erase(container, value)` and `std::erase_if(container, pred)` that do both steps in one call and return the number removed, making the classic idiom largely obsolete for standard containers.

```cpp
std::erase_if(v, [](int x){ return x % 2 == 0; });   // C++20
```

**36.** `Easy` — **What does `std::sort` require and what is its complexity?**
`std::sort` requires random-access iterators and sorts in O(n log n) comparisons on average and worst case (typically introsort: quicksort with a heapsort fallback to guarantee the worst-case bound, plus insertion sort for small ranges). It is **not stable** — equal elements may be reordered. It sorts in place. Works on `vector`, `deque`, `array`, raw arrays; not on `list` (use `list::sort`).

**37.** `Medium` — **What is the difference between `std::sort` and `std::stable_sort`?**
`std::stable_sort` preserves the relative order of elements that compare equal; `std::sort` does not guarantee this. Stability matters when sorting by a secondary key after a primary, or when equal elements carry distinguishing payloads. The cost: `stable_sort` is O(n log n) with enough memory, or O(n log² n) if it must operate with limited additional memory, and it typically allocates a temporary buffer.

**38.** `Medium` — **When would you use `std::partial_sort` or `std::nth_element` instead of `std::sort`?**
Use `std::partial_sort(first, middle, last)` when you need only the top-`k` elements in sorted order (e.g. top 10 of a million): it's O(n log k), cheaper than a full sort. Use `std::nth_element(first, nth, last)` when you need the element that *would* be at position `nth` in sorted order (e.g. the median) plus a partition around it, in O(n) average — but the two partitions are otherwise unordered. `nth_element` is the fastest when you don't need full ordering.

```cpp
std::nth_element(v.begin(), v.begin() + v.size()/2, v.end());
int median = v[v.size()/2];   // O(n) average, no full sort
```

**39.** `Medium` — **How do `std::lower_bound`/`std::upper_bound`/`std::binary_search` work, and what's the precondition?**
They perform binary search over a range that **must already be sorted** with respect to the comparator. `lower_bound` returns the first position where the value could be inserted keeping order (first `>= value`); `upper_bound` returns the first element `> value`; `binary_search` returns just a bool. They are O(log n) *comparisons* but require random-access iterators for O(log n) *time* (on forward iterators they still work but do O(n) steps). If the range isn't sorted, behavior is undefined.

**40.** `Easy` — **What does `std::accumulate` do and where does it live?**
`std::accumulate` (in `<numeric>`, not `<algorithm>`) folds a range into a single value using an initial value and a binary operation (default `+`). Watch the initial value's **type**: it dictates the accumulation type, so `std::accumulate(v.begin(), v.end(), 0)` on a vector of doubles accumulates in `int` and truncates — use `0.0`.

```cpp
double sum = std::accumulate(v.begin(), v.end(), 0.0);   // correct type
```

**41.** `Medium` — **What does `std::transform` do, in its unary and binary forms?**
`std::transform` applies a function to each element of one range (unary form) or pairwise to two ranges (binary form), writing results to an output iterator. It's the functional "map". The output can overlap the input for in-place transforms. It does not guarantee order of application, so the functor should be side-effect-free.

```cpp
std::transform(v.begin(), v.end(), v.begin(), [](int x){ return x * x; });
std::transform(a.begin(), a.end(), b.begin(), out.begin(), std::plus<>{});
```

**42.** `Medium` — **What does `std::unique` do, and what's the common mistake?**
`std::unique` removes *consecutive* duplicate elements, shifting kept elements forward and returning the new logical end (like `std::remove`, it doesn't resize). The common mistake is expecting it to remove *all* duplicates — it only collapses adjacent runs, so you must **sort first** to remove all duplicates. And you must pair it with `erase`.

```cpp
std::sort(v.begin(), v.end());
v.erase(std::unique(v.begin(), v.end()), v.end());   // now globally unique
```

**43.** `Medium` — **What does `std::rotate` do and give a use case?**
`std::rotate(first, middle, last)` rotates the range so that the element at `middle` becomes the new first, and returns the iterator to where the old first element ended up. It's a linear-time, in-place operation. Use cases: moving a block of elements within a container, implementing "insert here" by rotating a newly appended element into place, or cyclic shifts.

```cpp
std::vector<int> v{1,2,3,4,5};
std::rotate(v.begin(), v.begin() + 2, v.end());   // {3,4,5,1,2}
```

**44.** `Medium` — **What is the difference between `std::partition` and `std::stable_partition`?**
Both reorder a range so elements satisfying a predicate come before those that don't, returning the partition point. `std::partition` is O(n) but does not preserve relative order within each group. `std::stable_partition` preserves relative order within both groups at the cost of O(n log n) or extra memory. Use `stable_partition` when the original ordering carries meaning.

**45.** `Easy` — **What's the difference between `std::find` and `std::find_if`?**
`std::find(first, last, value)` returns an iterator to the first element equal to `value` (using `operator==`), or `last` if none. `std::find_if(first, last, pred)` returns the first element for which the unary predicate returns true. Both are linear O(n). Use `find` for value equality, `find_if` for arbitrary conditions. For sorted ranges prefer `binary_search`/`lower_bound` instead.

**46.** `Medium` — **When should you use a member `find` instead of `std::find`?**
For associative and unordered containers (`set`, `map`, `unordered_*`), always prefer the **member** `find`: it uses the container's tree (O(log n)) or hash (O(1) average) structure. The free `std::find` ignores that structure and does a linear O(n) scan. The member `count`, `contains` (C++20), `equal_range`, and `lower_bound` are likewise structure-aware and far faster.

**47.** `Easy` — **What is `emplace_back` and how does it differ from `push_back`?**
`push_back` takes an already-constructed object (copying or moving it into the container). `emplace_back` takes constructor arguments and constructs the element **in place** inside the container's storage, perfectly forwarding the arguments, avoiding a temporary and a move/copy. For a `vector<std::string>`, `emplace_back("hi")` constructs the string directly; `push_back("hi")` builds a temporary `std::string` then moves it.

```cpp
v.emplace_back(3, 'a');    // constructs std::string("aaa") in place
v.push_back(std::string(3, 'a'));  // builds temporary, then moves
```

**48.** `Hard` — **Is `emplace` always faster than `insert`? Any pitfalls?**
Not always. For trivially copyable or already-constructed objects the difference is negligible. Pitfalls: `emplace` uses direct-initialization, so it can call `explicit` constructors that `insert` wouldn't, potentially changing behavior. With `vector`, `emplace_back` may still construct a temporary if it has to reallocate (the new element is built, then existing elements moved). And for associative containers, `emplace` may construct the element even when the key already exists and the insert is then discarded — `try_emplace` (C++17) avoids that.

**49.** `Medium` — **What do `try_emplace` and `insert_or_assign` add in C++17?**
`try_emplace(key, args...)` inserts a new element constructed from `args` only if `key` is absent; if the key exists, it does nothing and does **not** construct the mapped value (avoiding wasteful moves and not touching the existing value). `insert_or_assign(key, value)` inserts if absent, otherwise **assigns** the new value to the existing element (unlike `operator[]` + assign, it works with non-default-constructible values and reports whether an insert happened).

```cpp
m.try_emplace(k, expensive());   // expensive() not called if k present? (it is evaluated; ctor of value skipped)
m.insert_or_assign(k, v);        // upsert, returns {iterator, bool}
```

**50.** `Easy` — **What is `std::pair` and how do you build one?**
`std::pair<T1, T2>` is a two-element heterogeneous aggregate with members `first` and `second`. Build it with the constructor, `std::make_pair` (which decays argument types), or brace init. It's the value type of `std::map` (`pair<const Key, Value>`). Structured bindings make access clean.

```cpp
auto p = std::make_pair(1, "one");
auto [num, word] = p;   // structured bindings
```

**51.** `Easy` — **What is `std::tuple` and when do you use it over a struct?**
`std::tuple<Ts...>` is a fixed-size heterogeneous collection generalizing `pair` to any arity. Access via `std::get<I>` or `std::get<Type>`, and unpack with `std::tie` or structured bindings. Prefer a named `struct` for anything with domain meaning (readability, named fields); use `tuple` for quick, ad-hoc multiple return values or generic code where names don't matter.

```cpp
std::tuple<int, double, std::string> t{1, 2.5, "x"};
auto [i, d, s] = t;
```

**52.** `Medium` — **What is `std::optional` and when is it the right tool?**
`std::optional<T>` (C++17) represents a value that may or may not be present, without heap allocation or a sentinel value. Use it for "maybe a result": a lookup that might fail, a parse that might not produce a value, an optional configuration field. Check with `has_value()`/`operator bool`, access with `*`/`->` (UB if empty) or `.value()` (throws `bad_optional_access`) or `.value_or(default)`.

```cpp
std::optional<int> parse(std::string_view s);
if (auto r = parse(s)) use(*r);
```

**53.** `Medium` — **What is `std::variant` and how does it differ from a union?**
`std::variant<Ts...>` (C++17) is a type-safe tagged union: it holds exactly one of its alternative types and *knows which*. Unlike a raw `union`, it manages construction/destruction of non-trivial members and prevents reading the wrong alternative (throws `bad_variant_access`). Access via `std::get<T>`/`std::get_if`, and dispatch with `std::visit`. It's the tool for "one of several known types".

```cpp
std::variant<int, std::string> v = "hi";
std::visit([](auto&& x){ std::cout << x; }, v);
```

**54.** `Hard` — **What is `std::visit` and why is it preferred over chained `get_if`?**
`std::visit(visitor, variant...)` invokes the callable with the currently-held alternative, dispatching at (effectively) O(1) via a jump table. It's preferred because it's **exhaustive**: if you add a new alternative to the variant, a visitor that doesn't handle it fails to compile, whereas chained `if (get_if<...>)` checks silently miss the new case. The common pattern is an overload set built from lambdas (the "overloaded" idiom).

```cpp
template<class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template<class... Ts> overloaded(Ts...) -> overloaded<Ts...>;
std::visit(overloaded{[](int i){}, [](const std::string& s){}}, v);
```

**55.** `Medium` — **What is `std::any` and when would you actually use it?**
`std::any` (C++17) holds a single value of *any* copy-constructible type, with the concrete type known only at runtime; retrieve it with `std::any_cast<T>` (throws `bad_any_cast` on mismatch). Unlike `variant`, the set of types is open/unbounded. Use it sparingly — for genuinely type-erased storage like plugin/config systems or heterogeneous property bags. Prefer `variant` when the type set is known and closed (it's more efficient and type-checked).

**56.** `Medium` — **What is `std::function` and what does it cost?**
`std::function<R(Args...)>` is a type-erased, copyable wrapper that can hold any callable (function pointer, lambda, functor, bound expression) with a matching signature. It enables storing heterogeneous callables in one type. Costs: potential heap allocation for large captures (small callables may fit in an internal buffer via small-object optimization), and an indirect call that usually prevents inlining. For hot paths or single-use callbacks, prefer templates or a lambda directly.

**57.** `Easy` — **What is a lambda, and what does its capture list mean?**
A lambda is an anonymous function object; the compiler generates a closure class with `operator()`. The capture list controls how it accesses enclosing variables: `[x]` copies `x`, `[&x]` captures by reference, `[=]` copies all used variables, `[&]` captures all by reference, `[this]` captures the enclosing object pointer. Mutable state requires `mutable`. Capturing by reference is dangerous if the lambda outlives the referent.

```cpp
int base = 10;
auto add = [base](int x){ return x + base; };   // captures a copy
```

**58.** `Hard` — **What are the dangers of capturing by reference (`[&]`) or `[this]`?**
Reference captures store references/pointers to the enclosing scope; if the lambda outlives that scope (stored in a container, returned, run on another thread later), those references dangle → undefined behavior. `[this]` captures a raw pointer to the object, so an async lambda can outlive the object. Fixes: capture by value what you need, use `[*this]` (C++17) to copy the object, or capture `shared_ptr` copies for lifetime extension.

**59.** `Medium` — **What is `std::bind` and why do lambdas usually replace it?**
`std::bind(f, args...)` creates a callable with some arguments bound and others left as placeholders (`_1`, `_2`). Modern code prefers lambdas: they're clearer, easier to read, avoid `std::placeholders`, compose better, generally optimize better, and don't have `bind`'s surprising nested-bind and by-value argument-copy semantics. `std::bind` is essentially legacy.

```cpp
auto add5 = [](int x){ return x + 5; };            // preferred
auto add5b = std::bind(std::plus<>{}, std::placeholders::_1, 5);  // legacy
```

**60.** `Hard` — **What is an allocator's role in the STL, and what is `std::allocator`?**
An allocator abstracts memory acquisition/release and (historically) object construction for containers, letting you customize where and how a container's storage comes from without changing container code. `std::allocator<T>` is the default, using `::operator new`/`delete`. Containers are templated on the allocator type (`vector<T, Alloc>`), and the allocator is threaded through via `std::allocator_traits`. Custom allocators enable pools, arenas, shared memory, or instrumentation.

**61.** `Hard` — **What problem do polymorphic allocators (`std::pmr`) solve?**
Classic allocators are part of the container's *type*, so `vector<int, A>` and `vector<int, B>` are different types that don't interoperate — painful for APIs. `std::pmr` (C++17) fixes this: `std::pmr::vector<int>` uses a single allocator type (`polymorphic_allocator`) that holds a pointer to a runtime `memory_resource`. You can swap the memory strategy (e.g. `monotonic_buffer_resource`, `unsynchronized_pool_resource`) at runtime without changing the container type.

```cpp
std::array<std::byte, 4096> buf;
std::pmr::monotonic_buffer_resource pool{buf.data(), buf.size()};
std::pmr::vector<int> v{&pool};   // allocates from the stack buffer
```

**62.** `Easy` — **What is `std::span` (C++20)?**
`std::span<T>` is a non-owning view over a contiguous sequence — a `{pointer, size}` pair — that works uniformly over `std::array`, `std::vector`, C arrays, and raw buffers. It's the general (mutable if `T` is non-const) counterpart to `string_view` for arbitrary element types. It lets a function accept any contiguous range without templating or copying, while retaining `size()` and bounds-aware iteration.

```cpp
int sum(std::span<const int> data) {
    int s = 0; for (int x : data) s += x; return s;
}
```

**63.** `Medium` — **How does `std::span` differ from `std::vector` and what are its lifetime caveats?**
`span` owns nothing: it only references memory managed elsewhere, so it never allocates and copying a span is cheap (copies the pointer+size, not elements). Like `string_view`, it dangles if the underlying storage dies or reallocates (e.g. a span over a `vector` becomes invalid after `push_back` reallocates). Its extent may be static (`span<int, N>`) or dynamic. Use it for parameters; don't store it beyond the referent's lifetime.

**64.** `Medium` — **What are C++20 ranges and views, at a high level?**
Ranges (C++20) let algorithms take a *range* object directly instead of an iterator pair (`std::ranges::sort(v)`), improving readability and enabling projections and concepts-based constraints. **Views** are lightweight, lazy, composable range adaptors (`std::views::filter`, `transform`, `take`, `drop`) that don't own data and compute elements on demand. You compose them with the pipe operator to build declarative pipelines with no intermediate containers.

```cpp
auto evens_squared = v | std::views::filter([](int x){ return x % 2 == 0; })
                       | std::views::transform([](int x){ return x * x; });
```

**65.** `Medium` — **What does it mean that views are "lazy," and why does that matter?**
A view performs no work when constructed; it computes elements only as they are iterated (pull-based). This means composing multiple views doesn't create intermediate containers — filtering then transforming a million elements allocates nothing and touches each element once, on demand. It also enables infinite sequences (`std::views::iota`) truncated by `take`. Caveat: because views are lazy and non-owning, they can dangle if their source is a temporary, and re-iterating may recompute.

**66.** `Hard` — **Explain iterator/dangling pitfalls unique to range views over temporaries.**
Because views are non-owning, a view built over a temporary range can dangle. C++20 mitigates this with `std::ranges::dangling`: range algorithms return `dangling` instead of a real iterator when passed an rvalue range whose iterators wouldn't outlive the call, turning a runtime bug into a compile-time error. Still, storing a view (`auto v = get_vector() | views::filter(...)`) that references a temporary is UB. Also note some views (like `filter`) cache `begin()`, so they aren't cheaply re-iterable and can invalidate on source mutation.

**67.** `Medium` — **What is the difference between `std::for_each` and a range-based for loop?**
Both iterate a range. Range-based `for` is simpler syntax and works with `break`/`continue`. `std::for_each(first, last, f)` applies a functor to each element, integrates with the algorithm ecosystem (execution policies for parallelism in C++17: `std::for_each(std::execution::par, ...)`), and returns the functor (useful for stateful accumulation). For plain iteration, prefer the range-for; for parallel or algorithmic contexts, `for_each`.

**68.** `Easy` — **What is `std::back_inserter` and when do you use it?**
`std::back_inserter(c)` returns an output iterator whose assignment calls `c.push_back`. It lets algorithms that write through an output iterator grow a container instead of requiring pre-sized space. Related: `front_inserter` (`push_front`) and `inserter` (`insert` at a position). Without it, `std::copy` into an empty vector would write past the end (UB).

```cpp
std::vector<int> out;
std::copy(src.begin(), src.end(), std::back_inserter(out));
```

**69.** `Medium` — **What are `std::move_iterator` and `std::make_move_iterator` for?**
A `move_iterator` adapts an iterator so that dereferencing yields an rvalue reference, causing algorithms to **move** rather than copy elements. `std::make_move_iterator` builds one. Use it to move a range's elements into another container when the source is about to be discarded, avoiding deep copies.

```cpp
std::vector<std::string> dst;
std::move(src.begin(), src.end(), std::back_inserter(dst));   // or make_move_iterator
```

**70.** `Medium` — **How do reverse iterators work and what's the `base()` gotcha?**
`rbegin()`/`rend()` yield reverse iterators that traverse the container back-to-front; incrementing a reverse iterator moves toward the front. Internally a `reverse_iterator` wraps a base iterator pointing one past the element it logically refers to, so `rit.base()` returns an iterator to the element *after* the one `rit` refers to. This offset matters when converting between reverse and forward iterators, e.g. for `erase`.

**71.** `Easy` — **What does `std::begin`/`std::end` (the free functions) buy you over member `begin()`?**
The free functions work uniformly over both containers *and* raw C arrays (and anything providing `begin`/`end` via ADL), so generic code can iterate `int arr[10]` and `std::vector<int>` with the same syntax. They're what range-based `for` uses under the hood. Prefer `std::begin(x)`/`std::end(x)` (or `using std::begin;`) in templates for maximum genericity.

**72.** `Medium` — **What is `std::distance` and why not just subtract iterators?**
`std::distance(first, last)` returns the number of elements between two iterators. You can only subtract iterators (`last - first`) when they're random-access; for bidirectional/forward iterators (list, map, set) subtraction isn't defined, and `std::distance` handles them by stepping (O(n)). It dispatches on iterator category: O(1) for random-access, O(n) otherwise. Use it in generic code to stay category-agnostic.

**73.** `Medium` — **What is `std::advance` and how does it differ from `it + n`?**
`std::advance(it, n)` moves an iterator `n` positions, working for any iterator category (stepping one at a time for non-random-access, O(1) jump for random-access). `it + n` only compiles for random-access iterators. In generic code targeting arbitrary categories, use `std::advance` (or C++11 `std::next`/`std::prev`, which return a new iterator instead of mutating in place).

**74.** `Medium` — **When is a `std::vector<bool>` a trap?**
`std::vector<bool>` is a specialization that packs bits to save space, so it does **not** hold real `bool` objects: `operator[]` returns a proxy object, not `bool&`, so `auto& b = v[i];` doesn't compile as expected and `&v[i]` isn't a `bool*`. It breaks the container requirements and generic code assuming `T&`. If you need a real container of bools use `std::vector<char>` or `std::deque<bool>`; for a bitset of fixed size use `std::bitset`.

**75.** `Easy` — **What is `std::bitset` and when is it appropriate?**
`std::bitset<N>` is a fixed-size (compile-time `N`) sequence of bits with convenient operations: `set`, `reset`, `flip`, `test`, `count`, bitwise operators, and conversion to/from `unsigned`/string. It's compact and fast for fixed-size flag sets or bit manipulation. For a runtime-sized bit collection, use `std::vector<bool>` (with its caveats) or a dynamic bitset library.

**76.** `Hard` — **Why is `std::map::operator[]` sometimes a subtle bug source?**
Because it **inserts** a default-constructed value when the key is missing. A read-looking expression like `if (m[k] == 0)` silently inserts `k`. It also can't be used on a `const map`. And it requires the mapped type to be default-constructible. For pure lookups use `find`/`at`/`contains`; use `operator[]` only when insert-if-absent is the intended semantics (e.g. counting: `++m[word]`).

**77.** `Medium` — **How do you correctly erase elements from a `std::map` while iterating?**
Use the return value of `erase`, which (since C++11) returns the iterator following the erased element:

```cpp
for (auto it = m.begin(); it != m.end(); ) {
    if (pred(*it)) it = m.erase(it);   // erase returns next valid iterator
    else ++it;
}
```
Do **not** write `m.erase(it++)`-style code carelessly, and never `++it` after erasing the element `it` pointed to. In C++20, `std::erase_if(m, pred)` does this in one call.

**78.** `Easy` — **What's the difference between `std::copy`, `std::copy_if`, and `std::copy_n`?**
`std::copy(first, last, out)` copies every element of a range to an output iterator. `std::copy_if(first, last, out, pred)` copies only elements satisfying the predicate (a functional filter). `std::copy_n(first, n, out)` copies exactly `n` elements starting at `first` (useful when you have a count but no end iterator). All require the destination to have space or use an inserter.

**79.** `Easy` — **What does `std::fill` / `std::iota` do?**
`std::fill(first, last, value)` assigns `value` to every element in the range. `std::iota(first, last, start)` (in `<numeric>`) fills the range with sequentially increasing values `start, start+1, ...` — handy for generating index sequences.

```cpp
std::vector<int> idx(5);
std::iota(idx.begin(), idx.end(), 0);   // {0,1,2,3,4}
```

**80.** `Medium` — **What do `std::min_element`, `std::max_element`, and `std::minmax_element` return?**
They return **iterators** (not values) to the smallest / largest / both extreme elements in a range, using `operator<` or a custom comparator, in O(n). `minmax_element` finds both in a single pass (~1.5n comparisons) and returns a `pair` of iterators. For two values rather than a range, `std::min`/`std::max`/`std::minmax` return values (or a pair of `const&`).

**81.** `Medium` — **What are `std::all_of`, `std::any_of`, and `std::none_of`?**
Predicate-checking algorithms over a range: `all_of` returns true if the predicate holds for every element (vacuously true for an empty range), `any_of` if it holds for at least one, `none_of` if it holds for none. They short-circuit. They express intent more clearly than a manual loop with a flag.

```cpp
bool allPositive = std::all_of(v.begin(), v.end(), [](int x){ return x > 0; });
```

**82.** `Hard` — **What is `std::accumulate` vs `std::reduce`, and why does `reduce` exist?**
`std::accumulate` folds strictly left-to-right and is inherently sequential. `std::reduce` (C++17, `<numeric>`) computes the same fold but is allowed to reorder and parallelize (with an execution policy), requiring the operation to be associative and commutative. Use `reduce` (or `transform_reduce`) for parallel summation; use `accumulate` when order matters or the op isn't commutative (e.g. string concatenation, subtraction).

**83.** `Hard` — **What does `std::partial_sum` / `std::inclusive_scan` / `std::exclusive_scan` compute?**
They compute prefix sums. `std::partial_sum` writes running totals `a0, a0+a1, a0+a1+a2, ...` sequentially. C++17's `std::inclusive_scan` is the parallelizable equivalent (each output includes the current element); `std::exclusive_scan` excludes the current element and takes an initial value (`init, init+a0, init+a0+a1, ...`). The scan variants permit execution policies and reordering (needs associativity), enabling parallel prefix sums.

**84.** `Hard` — **How do you compute a dot product or transform-then-reduce efficiently?**
Use `std::inner_product` (sequential, `<numeric>`) or `std::transform_reduce` (C++17, parallelizable). `inner_product(a.begin(), a.end(), b.begin(), 0.0)` sums pairwise products; you can supply custom combine/transform ops. `transform_reduce` fuses a map and a reduce in one pass and accepts execution policies.

```cpp
double dot = std::transform_reduce(a.begin(), a.end(), b.begin(), 0.0);
```

**85.** `Easy` — **How do you reverse or find in a `std::string`, and what does `find` return on failure?**
`std::string` offers member `find`, `rfind`, `find_first_of`, `substr`, etc. `find` returns the index of the match or `std::string::npos` (a large `size_t` sentinel) if not found — always compare against `npos`, not `-1` or a signed value. Use `std::reverse(s.begin(), s.end())` from `<algorithm>` to reverse in place.

```cpp
if (s.find("needle") != std::string::npos) { /* found */ }
```

**86.** `Medium` — **Why prefer `std::string_view` parameters over `const std::string&`?**
`const std::string&` forces callers passing a string literal or a `char*` to construct a temporary `std::string` (an allocation). `std::string_view` accepts literals, `std::string`, and buffers with no allocation and no copy, and it can cheaply represent substrings. Prefer `string_view` for read-only string parameters — but only when you don't need null-termination and the argument outlives the call.

**87.** `Medium` — **What is the complexity of common `std::vector` operations?**
Random access `operator[]`/`at`: O(1). `push_back`/`pop_back`: amortized O(1). `insert`/`erase` at position `p`: O(n) (elements after `p` shift). `insert`/`erase` at the end without realloc: O(1). `size`/`capacity`/`empty`: O(1). `find` (linear scan): O(n). `clear`: O(n) destructors but keeps capacity. Reallocation on growth: O(n) but amortized away.

**88.** `Medium` — **What is the complexity of `std::map` vs `std::unordered_map` operations?**
`std::map`: insert/find/erase/lower_bound all O(log n) worst case; ordered iteration O(n). `std::unordered_map`: insert/find/erase O(1) average, O(n) worst case (all keys collide or during rehash); no ordering. `unordered_map` is usually faster for point lookups; `map` wins when you need ordering, range queries (`lower_bound`), or predictable worst-case latency.

**89.** `Hard` — **Give a decision framework for choosing a container.**
Start from access pattern: need key lookup? → `map`/`unordered_map` (ordered vs hashed). Need a set of unique items? → `set`/`unordered_set`. Otherwise a sequence: need contiguous storage / C interop / cache locality / index access? → `vector` (the default). Need front and back push/pop? → `deque`. Need stable references and midpoint splicing with held iterators? → `list`. Fixed compile-time size? → `array`. LIFO/FIFO/priority discipline? → the matching adaptor. Default to `vector` and deviate only with a measured reason.

**90.** `Hard` — **When can a `std::list` actually beat a `std::vector` in practice?**
Rarely, but genuinely when: (1) you hold long-lived iterators/references that must survive insertions and other elements' erasures, (2) you splice large sublists between containers in O(1) (`list::splice`), or (3) elements are large/expensive to move and you insert/erase frequently in the middle so `vector`'s shifting dominates. Even then, `vector`'s cache locality often wins for moderate sizes — always measure; the linked-list pointer chasing and per-node allocation are severe real-world costs.

**91.** `Medium` — **What is the difference between `std::move` on a container and `std::swap`?**
`std::move(c)` casts `c` to an rvalue so a move constructor/assignment can steal its internals, leaving `c` in a valid-but-unspecified state. `std::swap(a, b)` exchanges the contents of two containers, typically in O(1) by swapping internal pointers (specialized for standard containers). Both avoid copying elements. Use `swap` to exchange, `move` to transfer ownership out; the old swap-with-temporary trick used `swap` to shrink capacity.

**92.** `Hard` — **How do node handles (`extract`) improve associative containers (C++17)?**
`extract(key/iterator)` detaches a node from a `map`/`set` without deallocating it, returning a `node_handle` that owns the node. You can then change its key (`nh.key()`), move it into another compatible container via `insert(std::move(nh))`, or merge whole containers with `merge`. This enables changing a key without reallocating the node and transferring elements between containers without copying/moving the elements themselves.

```cpp
auto nh = m.extract(oldKey);
nh.key() = newKey;
m.insert(std::move(nh));   // rekey without reallocating the node
```

**93.** `Medium` — **What does `std::sort` need from a custom comparator (strict weak ordering)?**
The comparator must impose a **strict weak ordering**: irreflexive (`comp(a,a)` is false), asymmetric (if `comp(a,b)` then not `comp(b,a)`), transitive, and transitivity of equivalence. A common bug is using `<=` instead of `<`, which violates irreflexivity and causes undefined behavior (potential crashes/out-of-bounds) in `std::sort`. The comparator should return true only when the first argument *strictly* precedes the second.

**94.** `Hard` — **Why must a `std::unordered_map`'s hash and equality be consistent?**
The container groups elements by hash, then within a bucket distinguishes them by the equality predicate. If two keys compare equal but hash differently, they may land in different buckets and the container will treat them as distinct — corrupting lookups. The invariant is: `a == b` ⇒ `hash(a) == hash(b)`. (The converse need not hold; unequal keys may collide.) Custom types must supply both consistently.

**95.** `Hard` — **What is the "iterator + reference" stability guarantee for `unordered_map`, and why is it surprising?**
For `unordered_map`, **references and pointers to elements remain valid across rehashing**, but **iterators are invalidated** by rehash. This surprises people because rehashing physically moves elements between buckets — yet elements are stored as separately allocated nodes that are merely re-linked, so their addresses don't change. Practical upshot: you can cache a `T*` to a value across insertions, but not an iterator; and insertion invalidates iterators only if it triggers a rehash, while erasure invalidates only the erased element.

**96.** `Hard` — **How does `std::vector`'s exception-safety interact with move semantics during reallocation?**
When a `vector` reallocates, it must relocate existing elements to the new buffer. If the element's move constructor is `noexcept`, `vector` moves them (fast). If it's *not* `noexcept`, `vector` **copies** them instead — to preserve the strong exception guarantee (if a move threw midway, the source would be corrupted and unrecoverable). Therefore always mark your move constructor/assignment `noexcept` when it truly can't throw, or you silently pay for copies on every growth.

```cpp
struct S {
    S(S&&) noexcept;             // enables move-on-reallocate
    S& operator=(S&&) noexcept;
};
```

**97.** `Medium` — **What are `std::make_heap`, `push_heap`, and `pop_heap`?**
These `<algorithm>` functions manage a binary heap over a random-access range (the machinery behind `priority_queue`). `make_heap` heapifies a range in O(n). `push_heap` restores the heap property after an element was appended to the range, in O(log n). `pop_heap` moves the max element to the end (so you can `pop_back` it) and re-heaps the rest, O(log n). `sort_heap` then produces a sorted range. They let you use heap semantics directly on your own `vector`.

**98.** `Hard` — **How do execution policies (C++17) parallelize algorithms?**
Many standard algorithms accept an execution policy as the first argument: `std::execution::seq` (sequential), `par` (parallel across threads), `par_unseq` (parallel + vectorized), and `unseq` (C++20, vectorized). Passing `par` allows the implementation to run the algorithm on multiple threads. Requirements: element operations must be safe to run concurrently / reordered (no data races, associativity for reductions), and exceptions escaping element functions call `std::terminate`.

```cpp
std::sort(std::execution::par, v.begin(), v.end());   // parallel sort
```

**99.** `Hard` — **Compare `std::set`-based dedup vs sort+`unique` vs `unordered_set` dedup.**
To remove duplicates from a sequence: (a) **sort + `unique` + `erase`** on a `vector` is O(n log n), cache-friendly, and gives sorted output — usually the fastest and lowest-overhead for one-shot dedup. (b) Insert into a **`std::set`** is O(n log n) but with per-node allocation and pointer chasing (slower constants), giving sorted unique output while preserving nothing else. (c) Insert into an **`unordered_set`** is O(n) average, best for large n when order doesn't matter, but with hashing overhead and no ordering. Choose by whether you need ordering and by n.

**100.** `Hard` — **What subtle bug can arise from storing iterators/pointers into a `std::vector` you later grow, and how do you avoid it?**
If you cache an iterator, pointer, or reference into a `vector` and then `push_back`/`insert`/`resize` past its capacity, the vector reallocates and **all** those handles dangle — dereferencing them is undefined behavior (a classic source of heisenbugs). Avoid it by: `reserve`-ing enough capacity up front so no reallocation occurs, storing **indices** instead of iterators/pointers (indices survive reallocation), or re-fetching handles after any modification. This is the single most common `vector` footgun in interviews and production alike.

---

## 2. OOP — 100 Questions

This bank drills the C++ object model end-to-end—from encapsulation and construction to vtables, value semantics, and SOLID—so you can answer crisply and reason about the machinery underneath.

**1.** `Easy` — **What is encapsulation?**
Encapsulation is bundling data and the functions that operate on it into a single unit (a class) while restricting direct access to internal state via access specifiers. It lets a class enforce invariants because callers must go through a controlled public interface rather than touching representation directly. This decouples interface from implementation, so you can change internals without breaking clients.

**2.** `Easy` — **What is the difference between a class and an object?**
A class is a blueprint that describes state (data members) and behavior (member functions); it is a compile-time construct. An object is a concrete runtime instance of that class occupying storage. One class can produce many independent objects, each with its own copy of non-`static` members.

**3.** `Easy` — **What are the access specifiers in C++ and what do they mean?**
`public` members are accessible anywhere the object is visible; `private` members are accessible only within the class and its `friend`s; `protected` members are accessible within the class, its friends, and derived classes. Access control governs *accessibility*, not *visibility*—private names still participate in name lookup and overload resolution.

**4.** `Easy` — **What is the default access level for `class` versus `struct`?**
Members of a `class` are `private` by default; members of a `struct` are `public` by default. The same rule applies to the default inheritance access: `private` for `class`, `public` for `struct`. Otherwise the two keywords are interchangeable.

**5.** `Easy` — **What is a constructor?**
A constructor is a special member function with the same name as the class and no return type; it runs automatically when an object is created to establish the class invariant. It can be overloaded, and it initializes members (ideally through the member initializer list) before the body executes.

**6.** `Easy` — **What is a default constructor?**
A default constructor is one callable with no arguments. The compiler implicitly declares one only if you declare no other constructors; you can also request it with `= default`. Note `T obj;` calls it while `T obj();` declares a function (the "most vexing parse").

**7.** `Medium` — **What kinds of constructors exist in C++?**
Default (no args), parameterized, copy (`T(const T&)`), move (`T(T&&)`), converting (a non-`explicit` single-argument constructor), and delegating (one constructor calls another). C++11 also adds inheriting constructors via `using Base::Base;`. Each addresses a different construction scenario.

**8.** `Medium` — **What is a member initializer list and why prefer it?**
It initializes members directly in the constructor before the body runs, e.g. `Foo(int x) : value_(x) {}`. It is required for `const` members, references, and members without a default constructor, and it avoids a wasteful default-construct-then-assign for class-type members. Members are initialized in declaration order regardless of the list order.

```cpp
struct Foo {
    const int id_;
    std::string name_;
    Foo(int id, std::string n) : id_(id), name_(std::move(n)) {}
};
```

**9.** `Medium` — **In what order are data members initialized?**
Members are initialized in the order they are declared in the class, not the order they appear in the initializer list. Base subobjects are initialized before members. Relying on list order is a common bug; compile with `-Wreorder` to catch mismatches.

**10.** `Medium` — **What is a delegating constructor?**
A delegating constructor calls another constructor of the same class in its initializer list to avoid duplicated setup logic. The target constructor fully runs first; then the delegating constructor's body executes. You cannot both delegate and initialize members in the same list.

```cpp
struct Widget {
    int w, h;
    Widget(int w, int h) : w(w), h(h) {}
    Widget() : Widget(0, 0) {}   // delegates
};
```

**11.** `Medium` — **What is a converting constructor, and how do you prevent implicit conversion?**
A non-`explicit` constructor callable with one argument allows implicit conversion from that argument type to the class type. Mark it `explicit` to require a direct/cast form and prevent surprising conversions. `explicit` also applies to conversion operators and, in C++11+, to multi-argument constructors used with braced initialization.

```cpp
struct Meters {
    explicit Meters(double v) : v(v) {}
    double v;
};
// Meters m = 3.0;      // error: explicit
Meters m{3.0};          // ok
```

**12.** `Easy` — **What is a destructor and when does it run?**
A destructor `~T()` releases resources and runs automatically when an object's lifetime ends: at scope exit for automatics, on `delete` for dynamic objects, and when a containing object is destroyed. Members and base subobjects are destroyed after the body, in reverse order of construction.

**13.** `Medium` — **Why and when do you need a virtual destructor?**
If you `delete` a derived object through a base pointer and the base destructor is not `virtual`, behavior is undefined and typically only the base part is destroyed, leaking derived resources. Any class intended for polymorphic deletion through a base pointer must give the base a `virtual` destructor.

```cpp
struct Base { virtual ~Base() = default; };
struct Derived : Base { std::vector<int> data; };
Base* p = new Derived;
delete p;   // safe: virtual dtor calls ~Derived then ~Base
```

**14.** `Easy` — **What is inheritance?**
Inheritance lets a derived class reuse and extend a base class, modeling an "is-a" relationship and enabling substitutability and polymorphism. The derived object contains a base subobject. Prefer it only when the derived type is genuinely a kind of the base; otherwise prefer composition.

**15.** `Medium` — **How do public, protected, and private inheritance differ?**
`public` inheritance models "is-a" and preserves base access levels in the derived interface. `protected` inheritance downgrades public base members to protected in the derived class. `private` inheritance makes all inherited members private, modeling "implemented-in-terms-of" rather than "is-a," and blocks implicit derived-to-base conversion for outside code.

**16.** `Medium` — **What is the difference between composition, aggregation, and dependency?**
Composition is a strong "owns-a" relationship where the part's lifetime is tied to the whole (e.g. a member object). Aggregation is a weaker "has-a" where the whole references parts it does not own (e.g. a pointer/reference to an externally owned object). Dependency is a transient "uses-a" relationship, typically a function parameter or local, with no ownership.

**17.** `Easy` — **Why is composition often preferred over inheritance?**
Composition yields looser coupling, avoids fragile base-class problems, and doesn't expose the entire base interface. It composes behavior at runtime and sidesteps multiple-inheritance complications. Inheritance is warranted mainly when you need polymorphic substitutability through a base interface.

**18.** `Easy` — **What is polymorphism?**
Polymorphism lets a single interface operate on many types. C++ offers *compile-time* polymorphism (overloading, templates) resolved statically, and *runtime* polymorphism (virtual functions) resolved via dynamic dispatch through a base pointer or reference.

**19.** `Medium` — **What is the difference between compile-time and runtime polymorphism?**
Compile-time polymorphism (function/operator overloading, templates, CRTP) is resolved during compilation with no per-call indirection, so it is fast and inlinable but requires the type be known statically. Runtime polymorphism (virtual functions) picks the target from the dynamic type at run time via the vtable, adding an indirection but enabling heterogeneous collections behind a base interface.

**20.** `Easy` — **How do virtual functions enable dynamic dispatch?**
Declaring a member `virtual` means calls through a base pointer/reference dispatch to the most-derived override based on the object's dynamic type. The compiler typically implements this with a per-class table of function pointers (vtable) and a per-object pointer to it (vptr). Non-virtual calls bind statically to the static type.

**21.** `Hard` — **What are the vtable and vptr, and how do they work?**
The vtable is a per-class, compiler-generated array of pointers to that class's final virtual function overrides; there is one vtable per polymorphic class, not per object. Each polymorphic object stores a hidden vptr (usually the first member) pointing to its class's vtable, set during construction. A virtual call loads the vptr, indexes the vtable by the function's fixed slot, and calls through the pointer.

**22.** `Hard` — **Describe the memory layout of a polymorphic object.**
A polymorphic object begins (in typical ABIs) with a vptr, followed by base subobjects and then its own members, subject to alignment padding. Under single inheritance the derived layout extends the base layout so a base pointer points at the same address. Multiple inheritance introduces multiple vptrs and pointer adjustments (thunks) when converting between base and derived pointers.

**23.** `Hard` — **When does the vptr get initialized during construction?**
Each constructor sets the object's vptr to *its own* class's vtable before running its body, and the destructor resets it moving up the hierarchy. That is why virtual calls made inside a base constructor or destructor resolve to the base version, not a derived override—the derived part isn't alive yet (or is already gone).

**24.** `Easy` — **What is a pure virtual function?**
A pure virtual function is declared with `= 0` and has no required definition in the declaring class, forcing derived classes to override it. It specifies an interface obligation. You may still provide an out-of-line definition for a pure virtual (e.g. a default implementation callable via qualified name).

```cpp
struct Shape {
    virtual double area() const = 0;
    virtual ~Shape() = default;
};
```

**25.** `Easy` — **What is an abstract class?**
An abstract class has at least one pure virtual function and therefore cannot be instantiated directly; it exists to be a base defining an interface. You can still use pointers and references to it polymorphically. A derived class becomes concrete only when it overrides all pure virtuals.

**26.** `Medium` — **What is the difference between an abstract class and an interface in C++?**
C++ has no dedicated `interface` keyword; an "interface" is conventionally an abstract class with only pure virtual functions (and a virtual destructor), no data, and no implementation. A general abstract class may also carry data members and concrete methods. Both are used polymorphically through base references/pointers.

**27.** `Medium` — **What is RTTI?**
Run-Time Type Information lets a program inspect an object's dynamic type at run time, powering `typeid` and `dynamic_cast`. It requires polymorphic types (a vtable) for dynamic-type queries and can be disabled via compiler flags (e.g. `-fno-rtti`), which then forbids those features. It adds a small amount of per-class metadata.

**28.** `Medium` — **What does `typeid` do?**
`typeid` yields a `std::type_info` describing a type or expression's type; for a glvalue of polymorphic type it reports the *dynamic* type, otherwise the static type. You can compare `type_info` objects for equality and read an implementation-defined `name()`. Applying `typeid` to a null polymorphic pointer dereference throws `std::bad_typeid`.

```cpp
Base* p = new Derived;
std::cout << typeid(*p).name();   // dynamic type -> Derived
```

**29.** `Medium` — **What is `dynamic_cast` used for?**
`dynamic_cast` performs a checked conversion within a polymorphic hierarchy, typically downcasting a base pointer/reference to a derived type. On pointers it returns `nullptr` on failure; on references it throws `std::bad_cast`. It requires the source type be polymorphic and consults RTTI at run time.

```cpp
if (auto* d = dynamic_cast<Derived*>(base_ptr)) {
    d->derivedOnly();
}
```

**30.** `Hard` — **What is the runtime cost of `dynamic_cast`, and what are alternatives?**
A downcast `dynamic_cast` walks RTTI metadata and, for multiple/virtual inheritance, may traverse the hierarchy graph, so it is more expensive than a static call and not constant-time in general. Alternatives include redesigning with a virtual function (preferred), a visitor pattern, or a type tag/`std::variant` when the set of types is closed. Reserve `dynamic_cast` for genuine "which subtype is this?" checks.

**31.** `Medium` — **How does `static_cast` behave in an OOP context?**
`static_cast` performs compile-time conversions, including up- and down-casts within a hierarchy, but a downcast is unchecked—it trusts you and is undefined behavior if the object isn't actually that derived type. Upcasts are always safe. Use it when the dynamic type is known; use `dynamic_cast` when it must be verified.

**32.** `Medium` — **What is `const_cast` and when is it appropriate?**
`const_cast` adds or removes `const`/`volatile` qualifiers. Removing `const` and then writing through the result is undefined behavior if the underlying object is truly `const`. Its legitimate uses are narrow: interfacing with legacy non-const APIs on objects that are actually mutable, or implementing a non-const accessor in terms of a const one.

**33.** `Hard` — **What does `reinterpret_cast` do and why is it dangerous in OOP?**
`reinterpret_cast` reinterprets a bit pattern as another unrelated type without any layout adjustment. In hierarchies with multiple inheritance, converting between base and derived requires an offset that `reinterpret_cast` does not apply, producing an invalid pointer—`static_cast`/`dynamic_cast` do apply it. Reserve `reinterpret_cast` for low-level, well-understood scenarios and never for navigating class hierarchies.

**34.** `Easy` — **What is a friend function?**
A `friend` function is a non-member (or another class's member) granted access to a class's private and protected members. Friendship is declared inside the granting class and is not affected by access specifiers. It is commonly used for symmetric binary operators like `operator<<`.

```cpp
class Vec2 {
    double x, y;
    friend std::ostream& operator<<(std::ostream&, const Vec2&);
};
```

**35.** `Medium` — **What are the properties of friendship?**
Friendship is granted, not taken—only the class itself declares its friends. It is neither symmetric (A friending B doesn't make B friend A), nor transitive (a friend of a friend isn't a friend), nor inherited (a derived class doesn't inherit its base's friends). Use it sparingly since it couples the friend to the class's internals.

**36.** `Medium` — **What is a friend class?**
A `friend class` declaration grants an entire other class access to the granting class's private and protected members, useful for tightly cooperating types like a container and its iterator. As with function friendship, it is one-directional and not inherited. Prefer minimal friendship to limit coupling.

**37.** `Medium` — **What are the categories of overloadable operators?**
You can overload arithmetic, comparison, logical, bitwise, assignment, subscript `[]`, function call `()`, member access `->`, increment/decrement, stream operators, and more. A few cannot be overloaded: `::`, `.`, `.*`, `?:`, `sizeof`, `typeid`, and `co_await`'s companions aside. Overloading should preserve conventional semantics to avoid surprising users.

**38.** `Medium` — **When should an operator be a member versus a non-member?**
Operators that modify the left operand or require an lvalue of the class (e.g. `=`, `+=`, `[]`, `()`, `->`) must be members. Symmetric binary operators (e.g. `+`, `==`) are best as non-members so both operands convert uniformly—often implemented in terms of the compound member version. `operator<<`/`>>` must be non-members because the left operand is the stream.

```cpp
struct Money {
    long cents;
    Money& operator+=(Money r) { cents += r.cents; return *this; }
};
inline Money operator+(Money l, Money r) { return l += r; }
```

**39.** `Hard` — **What is the C++20 spaceship operator `<=>`?**
`operator<=>` (three-way comparison) returns an ordering category (`std::strong_ordering`, `weak_ordering`, or `partial_ordering`) expressing less/equal/greater in one call. Declaring it—often `= default`—lets the compiler synthesize `<`, `>`, `<=`, `>=`, and, together with a defaulted or derived `==`, the equality operators too. This eliminates the boilerplate of writing all six relational operators.

```cpp
struct Point {
    int x, y;
    auto operator<=>(const Point&) const = default;   // all comparisons
};
```

**40.** `Hard` — **Why can defaulting `<=>` still require a separate `==`?**
`<=>` synthesizes the relational operators, and a defaulted `<=>` also implicitly provides a defaulted `==` when you don't declare one—*if* `<=>` is defaulted. But if you write a custom `<=>`, `==` is not derived from it, so you must default or define `==` separately. This split exists because equality can often be computed faster than a full ordering.

**41.** `Easy` — **What is a copy constructor?**
A copy constructor `T(const T&)` initializes a new object as a copy of an existing one. The compiler generates a member-wise one if you don't declare copy/move operations or a destructor (roughly). It is invoked on copy-initialization, pass-by-value, and returning by value when no elision applies.

**42.** `Hard` — **What is the copy assignment operator?**
`T& operator=(const T&)` assigns the state of one existing object to another already-constructed object and returns `*this`. The default performs member-wise assignment. For resource-owning types, implement it to release old resources and duplicate the source, commonly via the copy-and-swap idiom for strong exception safety.

```cpp
T& operator=(T other) {   // copy-and-swap: 'other' is a copy
    swap(*this, other);
    return *this;
}
```

**43.** `Medium` — **What is the difference between a shallow copy and a deep copy?**
A shallow copy duplicates member values as-is, so pointer members end up sharing the same pointee—leading to double frees or aliasing. A deep copy allocates and duplicates the pointed-to resources so each object owns an independent copy. Classes managing raw resources need user-defined copy operations to perform deep copies (or use RAII types that do it for you).

**44.** `Medium` — **What is a move constructor?**
`T(T&&)` transfers ownership of resources from a source rvalue into the new object, typically by stealing pointers/handles and leaving the source in a valid but unspecified state. It avoids expensive deep copies for temporaries and objects passed via `std::move`. Mark it `noexcept` so containers can use it during reallocation.

```cpp
struct Buf {
    char* p{}; size_t n{};
    Buf(Buf&& o) noexcept : p(o.p), n(o.n) { o.p = nullptr; o.n = 0; }
};
```

**45.** `Medium` — **What is the move assignment operator?**
`T& operator=(T&&) noexcept` releases the target's current resources and transfers ownership from the source rvalue, leaving the source valid-but-unspecified. It should handle self-move safely and return `*this`. Making it `noexcept` enables move-based optimizations in the standard library.

**46.** `Easy` — **What is `std::move` and does it move anything?**
`std::move` is an unconditional cast to an rvalue reference; it moves nothing by itself. It merely marks an object as eligible to be moved from, so overload resolution selects move constructors/assignment. After moving from an object you should only assign to it or destroy it unless its class documents otherwise.

**47.** `Easy` — **What is the Rule of Three?**
If a class needs a user-defined destructor, copy constructor, or copy assignment operator, it almost certainly needs all three, because that signals ownership of a resource requiring consistent copy and cleanup semantics. Defining only one leaves the compiler-generated others doing the wrong (shallow) thing. It predates move semantics.

**48.** `Easy` — **What is the Rule of Five?**
With C++11, resource-owning classes should consider all five special members: destructor, copy constructor, copy assignment, move constructor, and move assignment. Declaring copy operations or a destructor suppresses implicit move generation, so you must add move operations explicitly to keep efficiency. Managing them consistently preserves correct value semantics.

**49.** `Easy` — **What is the Rule of Zero?**
The Rule of Zero says design classes so they need none of the special members by delegating ownership to RAII members (e.g. `std::vector`, `std::unique_ptr`). Then the compiler-generated copy/move/destroy operations are correct automatically, and the class stays simple. It is the preferred default for most modern C++ types.

**50.** `Easy` — **What are the six special member functions?**
Default constructor, destructor, copy constructor, copy assignment, move constructor, and move assignment. The compiler can implicitly declare and define each under specific conditions, and you can force or suppress them with `= default` / `= delete`. Together they define a type's construction, copy, move, and cleanup behavior.

**51.** `Hard` — **When does the compiler implicitly generate the move operations?**
Move constructor and move assignment are implicitly declared only if the class declares no copy constructor, no copy assignment, no other move operation, and no destructor. Declaring any of those suppresses implicit move generation, and the type then falls back to copying. This is why adding a destructor to an otherwise movable class can silently make it copy instead of move.

**52.** `Hard` — **When are special member functions implicitly deleted?**
They are defined as deleted when the compiler cannot generate a valid one—for example, a member/base with a deleted, inaccessible, or ambiguous corresponding operation, a reference or `const` member for the default copy-assign, or a non-movable member for move. Declaring copy operations makes move operations *not declared* (not deleted), but an explicitly defaulted move over a non-movable member becomes deleted.

**53.** `Medium` — **What do `= default` and `= delete` do for special members?**
`= default` asks the compiler to generate the standard implementation, restoring one that would otherwise be suppressed while keeping it trivial where possible. `= delete` removes a function from overload resolution; using it is a compile error, useful to forbid copying (`T(const T&) = delete;`) or unwanted conversions. Both make intent explicit.

**54.** `Hard` — **What is CRTP (Curiously Recurring Template Pattern)?**
CRTP is a pattern where a class derives from a template base parameterized on the derived class itself: `class D : Base<D>`. The base can then `static_cast` `this` to `D*` and call derived methods at compile time, achieving polymorphic-style reuse without virtual dispatch (static polymorphism). It is used for mixins, `enable_shared_from_this`, and zero-overhead interfaces.

```cpp
template <class D>
struct Printable {
    void print() const { static_cast<const D&>(*this).repr(); }
};
struct Widget : Printable<Widget> {
    void repr() const { /* ... */ }
};
```

**55.** `Hard` — **What problem does CRTP solve compared to virtual functions?**
CRTP resolves the "polymorphic" call at compile time, so the compiler can inline it and there is no vtable/vptr overhead or indirection. The trade-off is that the type must be known statically—you can't store mixed CRTP types behind a common runtime base pointer. Use it in performance-critical code where the type is fixed at the call site.

**56.** `Medium` — **What is multiple inheritance?**
Multiple inheritance lets a class derive from more than one base class, combining their interfaces and state. It is powerful for mixing in orthogonal capabilities but introduces complications like name ambiguity and the diamond problem. Many designs prefer single inheritance plus composition, reserving multiple inheritance for interface (pure abstract) bases.

**57.** `Hard` — **What is the diamond problem?**
When class `D` inherits from `B` and `C` which both inherit from `A`, non-virtual inheritance gives `D` two separate `A` subobjects, causing ambiguity and duplicated state. References to `A` members from `D` are ambiguous and must be disambiguated. Virtual inheritance solves it by sharing a single `A` subobject.

**58.** `Hard` — **How does virtual inheritance solve the diamond problem?**
Declaring the shared base `virtual` (e.g. `class B : virtual A`) makes all intermediate classes share one common `A` subobject in the most-derived object, removing duplication and ambiguity. The most-derived class becomes responsible for initializing the virtual base, and access requires a runtime offset (often via a vtable/vbase pointer), adding some cost. This is how `std::iostream` unifies `istream` and `ostream` over `ios`.

```cpp
struct A { int a; };
struct B : virtual A {};
struct C : virtual A {};
struct D : B, C {};   // one shared A subobject
```

**59.** `Hard` — **Who initializes a virtual base class?**
The most-derived class initializes a virtual base directly in its member initializer list; the initializers for that virtual base in intermediate classes are ignored. This guarantees the single shared subobject is initialized exactly once. If the most-derived class doesn't mention it, the virtual base's default constructor is used.

**60.** `Hard` — **What is object slicing?**
Slicing happens when a derived object is copied into a base-type variable by value: only the base subobject is copied and derived state (and dynamic type) is lost. This breaks polymorphism because the result behaves as the base. Avoid it by passing/holding polymorphic objects through references, pointers, or smart pointers—not by value.

```cpp
Derived d;
Base b = d;      // sliced: derived part dropped
Base& r = d;     // ok: no slicing, still polymorphic
```

**61.** `Medium` — **What is upcasting?**
Upcasting converts a derived pointer/reference to a base pointer/reference. It is always safe and implicit because a derived object contains a base subobject, and it is the basis of runtime polymorphism through base interfaces. No cast syntax is required.

**62.** `Medium` — **What is downcasting?**
Downcasting converts a base pointer/reference to a derived one. It is not implicit because the base might not actually refer to that derived type; use `dynamic_cast` for a checked conversion or `static_cast` when the type is certain. An incorrect `static_cast` downcast is undefined behavior.

**63.** `Medium` — **What do `override` and `final` do?**
`override` asserts that a member function overrides a virtual from a base; if signatures don't match, the compiler errors—catching silent non-overrides. `final` on a virtual function forbids further overriding, and on a class forbids deriving from it. Both improve safety and can enable devirtualization optimizations.

```cpp
struct Base { virtual void f(); };
struct Derived : Base { void f() override; };
struct Sealed final : Base { void f() final; };
```

**64.** `Medium` — **How can `final` improve performance?**
When a class or virtual function is `final`, the compiler knows no further overrides exist, so a call through a known-final type can be *devirtualized*—resolved statically and inlined—eliminating the vtable indirection. This helps in hot paths where the concrete type is a `final` leaf. It is a hint the optimizer can exploit, not a guarantee.

**65.** `Easy` — **What is the `this` pointer?**
`this` is an implicit pointer available in non-static member functions holding the address of the object the function was called on; its type is `T*` (or `const T*` in a const method). It disambiguates members from parameters and enables returning `*this` for chaining. It does not exist in static members.

**66.** `Easy` — **What is a `const` member function?**
A `const` member function promises not to modify the object's observable state; inside it, `this` is a pointer to const, so non-mutable members can't be written and only other const methods can be called. It lets const objects call the method. Members marked `mutable` remain modifiable within const methods (e.g. caches).

**67.** `Medium` — **What is `mutable` and when is it justified?**
`mutable` allows a data member to be modified even in a `const` member function or on a const object. It is justified for members that don't affect the object's logical/observable state—caches, memoized results, lazy-computed values, or synchronization primitives like a `std::mutex`. Overuse undermines const-correctness.

**68.** `Medium` — **What are static data members and static member functions?**
A `static` data member is shared by all instances (one object per class, not per instance) and must be defined once (or use `inline`/`constexpr` in-class). A `static` member function has no `this` and can access only static members; it is called on the class, not an instance. They model class-wide state and utilities.

```cpp
struct Counter {
    static inline int count = 0;
    Counter() { ++count; }
    static int total() { return count; }
};
```

**69.** `Easy` — **What are the SOLID principles?**
SOLID is five OOP design guidelines: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion. Together they promote cohesive, loosely coupled, extensible designs that are easier to test and change. They guide how to allocate responsibilities and dependencies among classes.

**70.** `Medium` — **Explain the Single Responsibility Principle.**
A class should have one reason to change—that is, one responsibility or axis of change. Mixing concerns (e.g. business logic plus persistence plus formatting) makes the class fragile and hard to reuse. Splitting responsibilities into focused classes improves cohesion and testability.

**71.** `Medium` — **Explain the Open/Closed Principle.**
Software entities should be open for extension but closed for modification: you add behavior by adding new code (new derived types, strategies, templates) rather than editing existing, tested code. In C++ this is achieved via polymorphism, templates, and composition. It limits regression risk when requirements grow.

**72.** `Hard` — **Explain the Liskov Substitution Principle.**
Objects of a derived type must be usable anywhere a base type is expected without breaking correctness—overrides must honor the base's contract (preconditions no stronger, postconditions no weaker, invariants preserved). Violations (e.g. `Square` overriding `Rectangle` setters) cause surprising behavior through base references. It defines when inheritance is behaviorally sound.

**73.** `Medium` — **Explain the Interface Segregation Principle.**
Clients should not be forced to depend on methods they don't use; prefer several small, focused interfaces over one fat interface. In C++ this means splitting large abstract base classes so implementers only override what's relevant. It reduces coupling and needless recompilation.

**74.** `Medium` — **Explain the Dependency Inversion Principle.**
High-level modules should depend on abstractions, not on concrete low-level modules, and abstractions should not depend on details. In C++ you depend on abstract base classes or templated policies and inject concrete implementations. This decouples policy from mechanism and eases testing via substitution.

**75.** `Easy` — **What is an interface class in C++ by convention?**
By convention, an interface is an abstract class containing only pure virtual functions plus a virtual destructor, with no data members and no implementation. It defines a contract that concrete classes implement. Depending on such interfaces (per DIP) yields flexible, testable designs.

**76.** `Easy` — **What is the difference between overloading and overriding?**
Overloading provides multiple functions with the same name but different parameter lists, resolved at compile time by the static argument types. Overriding replaces a base class virtual function with a derived version having the same signature, resolved at run time by dynamic type. Overloading is ad-hoc polymorphism; overriding is subtype polymorphism.

**77.** `Hard` — **What is name hiding in inheritance?**
If a derived class declares a member with the same name as a base member, it hides *all* base overloads of that name, even those with different signatures. Calls then only consider the derived declarations unless you reintroduce the base ones with a `using Base::name;` declaration. This surprises people expecting overload sets to merge across scopes.

```cpp
struct B { void f(int); void f(double); };
struct D : B { using B::f; void f(std::string); };  // keep B's overloads
```

**78.** `Medium` — **What are inheriting constructors?**
`using Base::Base;` in a derived class imports the base's constructors so you can construct the derived type with the base's constructor signatures without rewriting forwarding constructors. The derived class's own members are default-initialized. It reduces boilerplate when a derived class adds no constructor-relevant state.

**79.** `Medium` — **What is the difference between aggregate initialization and a constructor?**
An aggregate (a class/struct with no user-provided/explicit constructors, no private/protected non-static data members, no virtuals, and no base access issues) can be initialized directly from a brace list that fills members in order. A constructor instead runs custom logic. Adding any constructor makes the type a non-aggregate, disabling that brace-member initialization.

**80.** `Medium` — **What is the difference between direct initialization and copy initialization?**
Direct initialization `T a(x);` or `T a{x};` considers all constructors including `explicit` ones. Copy initialization `T a = x;` considers non-`explicit` constructors and conversion sequences and cannot call `explicit` ones. This is why `explicit` blocks the `= value` form but allows the parenthesized/braced forms.

**81.** `Hard` — **How does virtual dispatch interact with default arguments?**
Default argument values are bound *statically* by the static type at the call site, while the function body dispatched to is chosen by the dynamic type. So calling through a base pointer uses the base's default argument even though the derived override runs, which can produce inconsistent results. Best practice: don't redefine default arguments in overrides.

**82.** `Hard` — **Can constructors and destructors be virtual?**
Destructors can and often should be virtual for polymorphic base classes. Constructors cannot be virtual because virtual dispatch needs a completed object with a set vptr, which doesn't exist yet during construction. To create objects polymorphically, use a "virtual constructor" idiom—a virtual `clone()` or a factory function.

```cpp
struct Shape {
    virtual std::unique_ptr<Shape> clone() const = 0;
    virtual ~Shape() = default;
};
```

**83.** `Medium` — **What is the virtual constructor (clone) idiom?**
Since constructors can't be virtual, you provide a virtual `clone()` (and/or `create()`) that each derived class overrides to return a copy of its own dynamic type, usually via a smart pointer. This lets code duplicate polymorphic objects without knowing their concrete type. It's essential for prototype-style copying of heterogeneous collections.

**84.** `Medium` — **What is a factory method / factory pattern in C++?**
A factory encapsulates object creation behind a function or class, returning a base pointer/`unique_ptr` to a concrete type chosen at run time. It decouples clients from concrete constructors, supports the Open/Closed and Dependency Inversion principles, and centralizes construction policy. It's the standard way to build polymorphic objects from configuration or input.

**85.** `Hard` — **What is the cost of a virtual function call?**
A virtual call adds an indirection: load the vptr, index into the vtable, and call through the stored pointer, which usually prevents inlining and can cost a branch/cache miss in cold code. The overhead is small in absolute terms but matters in tight loops. Devirtualization, `final`, CRTP, or type erasure alternatives can eliminate it where profiling shows it matters.

**86.** `Medium` — **Does adding a virtual function change object size?**
Yes—the first virtual function in a previously non-polymorphic class introduces a hidden vptr, increasing each object's size by one pointer (and giving it a vtable). Adding further virtual functions doesn't grow the object again; they just add slots to the shared vtable. Multiple/virtual inheritance can add more vptrs.

**87.** `Medium` — **Can a static member function be virtual? Why or why not?**
No. A static member function has no `this` and isn't associated with an object instance, whereas virtual dispatch requires an object's dynamic type via its vptr. So `static virtual` is ill-formed. To get run-time polymorphism you need a non-static virtual member.

**88.** `Medium` — **What is a pure virtual destructor and when is it useful?**
A pure virtual destructor (`virtual ~T() = 0;`) makes a class abstract even when it has no other pure virtual functions—useful for an interface base that needs no other abstract methods. It still must be *defined* out of line because derived destructors call it. Derived classes remain destructible normally.

```cpp
struct Interface { virtual ~Interface() = 0; };
Interface::~Interface() = default;   // definition required
```

**89.** `Medium` — **What is the difference between `protected` and `private` members regarding derived classes?**
Derived classes can access `protected` members of their base but not `private` members. `private` keeps implementation fully hidden even from subclasses, enforcing stronger encapsulation. `protected` deliberately exposes an extension point to subclasses at the cost of coupling them to base internals.

**90.** `Hard` — **What is the fragile base class problem?**
It's the phenomenon where seemingly safe modifications to a base class break derived classes—because subclasses depend on base implementation details, call order, or protected members. Deep inheritance hierarchies and exposed internals worsen it. Favoring composition, narrow interfaces, and private data mitigates it.

**91.** `Medium` — **How does `dynamic_cast` behave with references versus pointers?**
For pointer targets, a failed `dynamic_cast` returns `nullptr`, letting you test the result. For reference targets, there's no null reference, so a failed cast throws `std::bad_cast`. Choose the pointer form when failure is expected and the reference form when the type is guaranteed.

**92.** `Hard` — **What is a covariant return type?**
An overriding virtual function may return a pointer/reference to a type more derived than the base version's return type, as long as the derived return type is publicly and unambiguously convertible to the base's. This is common with `clone()` returning the exact derived type. It's the only place return types may differ in an override.

```cpp
struct Base { virtual Base* clone() const; };
struct Derived : Base { Derived* clone() const override; };  // covariant
```

**93.** `Hard` — **What is type erasure in C++?**
Type erasure hides a concrete type behind a uniform interface at run time while keeping value semantics—`std::function`, `std::any`, and custom "concept" wrappers are examples. It's typically implemented with a small abstract base plus templated derived holder and an owning pointer, so unrelated types satisfying a duck-typed interface can be stored together. It offers runtime polymorphism without requiring a shared base class.

**94.** `Hard` — **How can you implement polymorphism without inheritance?**
Options include templates/CRTP (static polymorphism), type erasure (`std::function`, custom wrappers), `std::variant` + `std::visit` for closed sets of types, and tag dispatch. These avoid vtables and base classes while still varying behavior by type. The choice depends on whether the type set is open (type erasure) or closed (variant) and on performance needs.

**95.** `Medium` — **What is the difference between association, aggregation, and composition in UML terms as applied to C++?**
Association is a general relationship where objects know about each other (e.g. a pointer/reference member with no ownership). Aggregation is a "has-a" with shared, non-owning lifetime (the part outlives or is shared beyond the whole). Composition is exclusive ownership where destroying the whole destroys the parts (typically a by-value member or `unique_ptr`).

**96.** `Hard` — **Why should you avoid calling virtual functions in constructors and destructors?**
During a base constructor/destructor the object's dynamic type is the base (the vptr points at the base vtable), so virtual calls resolve to base overrides, not derived ones—often not what you intend, and pure virtuals cause undefined behavior. The derived part isn't constructed yet (or already destroyed). Do such polymorphic work after construction via a separate init step or a factory.

**97.** `Hard` — **What is the empty base optimization (EBO)?**
EBO allows a base class with no non-static data members to occupy zero bytes within a derived object, unlike an empty *member* which must have size ≥ 1. This lets stateless policy/allocator/comparator classes be inherited from at no space cost, which is why standard containers often inherit from empties (or use `[[no_unique_address]]` in C++20). It keeps policy-based designs zero-overhead.

**98.** `Hard` — **What is the `[[no_unique_address]]` attribute?**
`[[no_unique_address]]` (C++20) lets a potentially-empty data member share address space with other members, so an empty member consumes no extra size—bringing EBO-like savings to composition. It's ideal for stateless helpers (allocators, comparators, deleters) held as members instead of bases. The compiler may still add size if needed for correctness.

```cpp
template <class T, class Cmp>
struct Sorted {
    [[no_unique_address]] Cmp cmp;   // no size cost if Cmp is empty
    std::vector<T> data;
};
```

**99.** `Hard` — **How do multiple vtables and pointer adjustment work under multiple inheritance?**
When a class inherits from multiple polymorphic bases, the object contains multiple vptrs—one per base subobject—so a pointer to a secondary base points partway into the object. Converting between the derived and a secondary base adjusts the pointer by a fixed offset, and calling a virtual through a secondary base may route through a *thunk* that fixes up `this` before the real override runs. This machinery keeps `this` correct in every override.

**100.** `Hard` — **What is the difference between value semantics and reference/polymorphic semantics, and how do you choose?**
Value semantics means objects are copied/moved independently and compared by value (Rule of Zero types like `std::string`); they're easy to reason about and cache-friendly but don't support runtime substitutability by themselves. Reference/polymorphic semantics use base pointers/references (often heap-allocated) so behavior varies by dynamic type, at the cost of indirection and manual lifetime care. Prefer value semantics by default and reach for polymorphism (or type erasure to regain value semantics) only when you genuinely need runtime-varying behavior behind a common interface.

---

## 3. Memory Management & Pointers — 100 Questions

This bank drills the memory model, allocation machinery, smart pointers, and pointer mechanics that C++ interviews probe hardest — with concise, complete answers and clean C++17/20 snippets.

**1.** `Easy` — **What is the difference between the stack and the heap?**
The *stack* is a region of memory managed automatically for function call frames: local variables and return addresses are pushed on entry and popped on return, so allocation/deallocation is a single register adjustment and effectively free. It is small (typically 1–8 MB), LIFO, and thread-local. The *heap* (free store) is a large pool from which you request memory explicitly at runtime (`new`/`malloc`) and must release explicitly. Heap allocation is slower, can fragment, and its lifetime is under your control rather than tied to scope.

**2.** `Easy` — **What are the main segments of a process's memory layout?**
A typical layout has: the **text (code) segment** (read-only machine instructions), the **data segment** (initialized globals/statics), the **BSS** (zero-initialized globals/statics), the **heap** (grows upward as you allocate dynamically), and the **stack** (grows downward for call frames). Between heap and stack lies unmapped address space; shared libraries and memory-mapped files occupy their own regions in between.

**3.** `Easy` — **What lives in the text segment?**
The text (or code) segment holds the compiled machine instructions of the program and read-only constants like string literals. It is usually marked read-only and executable so the OS can share a single copy across multiple processes running the same binary and can trap accidental writes to code.

**4.** `Easy` — **What is the difference between the `.data` and `.bss` segments?**
`.data` stores globals and statics with a nonzero initializer (e.g. `int g = 5;`) — their values are stored in the executable file. `.bss` ("block started by symbol") holds globals and statics that are zero-initialized or uninitialized (e.g. `int g;`); only the *size* is recorded in the binary, and the OS zero-fills the region at load time, keeping the executable smaller.

**5.** `Medium` — **What are the four storage durations in C++?**
**Automatic** — locals and function parameters; live from declaration to end of enclosing block. **Static** — globals, namespace-scope, and `static` locals; live for the whole program. **Dynamic** — objects created with `new`/allocators; live until explicitly destroyed. **Thread** — objects declared `thread_local`; one instance per thread, living for that thread's duration. Storage duration determines *when* memory is reserved and released, independent of the object's type.

**6.** `Medium` — **What is thread storage duration and when is `thread_local` initialized?**
A `thread_local` object has one distinct instance per thread; each thread gets its own copy. For block-scope `thread_local`, initialization is deferred until first use on that thread; for namespace-scope, it happens before first use, and destructors run at thread exit. It is useful for per-thread caches or state that must avoid synchronization.

```cpp
thread_local int counter = 0; // each thread has its own counter
```

**7.** `Easy` — **What is automatic storage duration?**
Automatic storage duration applies to non-static local variables and function parameters. The object is constructed when control reaches its declaration and destroyed when the enclosing block exits (in reverse order of construction). This scope-bound lifetime is the foundation of RAII and requires no manual cleanup.

**8.** `Easy` — **What is static storage duration?**
Objects with static storage duration exist for the entire program run. This includes namespace-scope variables, `static` data members, and function-local `static` variables. They are allocated once (in `.data`/`.bss`), and local statics are constructed on first control-flow reach in a thread-safe manner (since C++11) and destroyed at program exit.

**9.** `Easy` — **How does the call stack grow and what is a stack frame?**
Each function call pushes a *stack frame* holding its parameters, return address, saved registers, and local variables. On most architectures the stack grows toward lower addresses; the stack pointer is decremented to allocate the frame and restored on return. Because allocation is just pointer arithmetic, stack allocation is extremely fast and automatically reclaimed.

**10.** `Medium` — **What causes a stack overflow?**
A stack overflow occurs when the call stack exceeds its fixed size limit. Common causes: unbounded or excessively deep recursion, and declaring very large local arrays/objects (e.g. `int big[10'000'000];`). It typically triggers a segmentation fault or an OS guard-page trap. Fixes include converting recursion to iteration, allocating large buffers on the heap, or increasing the thread's stack size.

**11.** `Medium` — **What is dynamic storage duration and who manages it?**
Dynamic storage duration applies to objects created via `new`, `operator new`, or allocators. Such objects live until explicitly destroyed with `delete` or the allocator's deallocate. The programmer (or a wrapper like a smart pointer) is responsible for releasing them; failure to do so leaks memory, and releasing twice is undefined behavior.

**12.** `Easy` — **What does "alignment" mean for a type?**
Alignment is a requirement that an object's address be a multiple of some power of two (its *alignment*). For example an `int` with alignment 4 must live at an address divisible by 4. Hardware often requires or strongly prefers aligned accesses; `alignof(T)` yields a type's alignment, and every type's size is a multiple of its alignment.

**13.** `Medium` — **Why does the compiler insert padding into structs?**
Padding bytes are inserted between (and after) members so every member satisfies its alignment requirement and so arrays of the struct keep every element aligned. For example a `char` followed by an `int` needs 3 padding bytes so the `int` lands on a 4-byte boundary. Trailing padding rounds the struct size up to a multiple of its strictest member's alignment.

**14.** `Medium` — **What does `alignof` return?**
`alignof(T)` yields the alignment requirement of type `T` in bytes as a `std::size_t` constant expression. It equals the strictest alignment among the type's members (for classes) or the fundamental alignment for scalars.

```cpp
static_assert(alignof(double) == 8);
struct S { char c; int i; };
static_assert(alignof(S) == alignof(int)); // 4
```

**15.** `Medium` — **What does `alignas` do?**
`alignas(N)` (or `alignas(T)`) strengthens the alignment of a variable or type to at least `N` bytes. It cannot *weaken* alignment below the natural requirement. It is used to satisfy hardware needs (SIMD, cache lines) or to avoid false sharing.

```cpp
struct alignas(64) CacheLine { std::atomic<int> v; }; // one per cache line
```

**16.** `Medium` — **Compute `sizeof` for `struct { char a; double b; char c; };` and explain.**
Assuming `double` has alignment 8: `a` at offset 0, then 7 padding bytes, `b` at offset 8 (size 8), `c` at offset 16, then 7 trailing padding bytes to make the size a multiple of 8 → **24 bytes**. The trailing padding ensures elements in an array of this struct stay 8-byte aligned.

**17.** `Medium` — **How can reordering struct members reduce `sizeof`?**
Ordering members from largest alignment to smallest minimizes interior padding. Rewriting the previous struct as `{ double b; char a; char c; };` gives: `b` at 0 (8 bytes), `a` at 8, `c` at 9, then 6 trailing pad bytes → **16 bytes** instead of 24. Grouping same-sized members together packs them tightly.

**18.** `Hard` — **What is over-alignment and how do you allocate over-aligned objects on the heap?**
An over-aligned type requires alignment stricter than `alignof(std::max_align_t)` (e.g. `alignas(64)` for SIMD/cache lines). Since C++17, `new` for over-aligned types automatically calls the aligned `operator new(size, std::align_val_t)` overload, so `new alignas(64) T;` returns suitably aligned storage. Before C++17 you needed `std::aligned_alloc`, `posix_memalign`, or manual over-allocation and pointer adjustment.

```cpp
struct alignas(64) Wide { float v[16]; };
auto* p = new Wide;                 // 64-byte aligned in C++17
void* q = std::aligned_alloc(64, 64); // C-style alternative
```

**19.** `Hard` — **How does C++17 route aligned allocations through `operator new`?**
C++17 added `operator new(std::size_t, std::align_val_t)` (and matching `delete`). When you allocate an object whose alignment exceeds `__STDCPP_DEFAULT_NEW_ALIGNMENT__`, the compiler selects the aligned overload and passes the alignment as a `std::align_val_t`. The corresponding aligned `operator delete` is called on destruction so the runtime can free correctly. Overriding these overloads lets you supply aligned storage globally or per class.

**20.** `Easy` — **What is internal fragmentation?**
Internal fragmentation is wasted space *inside* an allocated block: you asked for `N` bytes but the allocator gave you a larger rounded-up block (for bookkeeping, alignment, or size-class buckets), so the extra bytes are reserved but unused. Struct padding is another form. It is unavoidable to some degree but bounded per allocation.

**21.** `Medium` — **What is external fragmentation?**
External fragmentation is free memory scattered into many small non-contiguous holes between live allocations. Total free bytes may be plentiful, yet no single hole is large enough to satisfy a big request, so allocation fails or the heap must grow. Long-running programs with mixed allocation sizes are prone to it; arena/pool allocators or compaction mitigate it.

**22.** `Easy` — **What is the difference between `new`/`delete` and `malloc`/`free`?**
`new` allocates memory *and* runs the constructor; `delete` runs the destructor *and* frees memory. `malloc`/`free` only manage raw bytes with no construction or destruction. `new` returns a correctly typed pointer and throws `std::bad_alloc` on failure; `malloc` returns `void*` and returns `nullptr` on failure. In C++ prefer `new`/`delete` (or better, smart pointers) so object lifetimes are handled correctly.

**23.** `Easy` — **What happens if you `free` a pointer obtained from `new`, or `delete` one from `malloc`?**
It is undefined behavior. `new` and `malloc` may use different underlying pools/bookkeeping, and mixing them can corrupt the heap. Additionally `free` never runs destructors and `delete` on `malloc`'d memory runs a destructor on an object that was never constructed. Always pair `new`/`delete`, `new[]`/`delete[]`, and `malloc`/`free`.

**24.** `Medium` — **When must you use `new[]` and `delete[]`?**
Use `new[]` to allocate an array of objects and `delete[]` to release it. `delete[]` destroys every element (calling each destructor) and frees the block; the runtime records the element count in a "cookie" so it knows how many destructors to run. Using plain `delete` on an array-`new` result, or `delete[]` on a scalar-`new` result, is undefined behavior.

```cpp
int* a = new int[5];
delete[] a; // must match new[]
```

**25.** `Hard` — **Why is mismatching `delete` and `delete[]` undefined behavior?**
`new[]` typically stores an element-count cookie ahead of the returned pointer and may allocate a slightly larger block. `delete[]` reads that cookie to run N destructors and passes the *original* (adjusted) pointer to the deallocation function. Plain `delete` neither reads the cookie nor adjusts the pointer, so it runs one (or zero) destructors and frees the wrong address — corrupting the allocator's metadata. The standard leaves this UB precisely because implementations differ in how they encode array bookkeeping.

**26.** `Medium` — **What two steps does a `new` expression perform?**
A `new T(args)` expression does two things: (1) it calls `operator new(sizeof(T))` to obtain raw storage, then (2) it constructs a `T` in that storage by invoking the constructor. If the constructor throws, the runtime automatically calls the matching `operator delete` to release the raw storage, so no leak occurs. `delete` reverses this: destructor then `operator delete`.

**27.** `Medium` — **Distinguish `operator new` from a `new` expression.**
`operator new` is an ordinary (overridable) allocation *function* that returns raw, uninitialized `void*` storage — analogous to `malloc`. A `new` *expression* is language syntax that calls `operator new` **and** constructs the object, returning a typed pointer. You can call `operator new` directly for raw memory, then use placement `new` to construct into it.

**28.** `Hard` — **What is placement `new`?**
Placement `new` constructs an object in memory you already own, without allocating: `new (ptr) T(args)`. It is the standard tool for separating allocation from construction — used by containers, memory pools, and `std::vector`'s growth. Because it does not allocate, you must **not** `delete` it; instead call the destructor explicitly (`p->~T()`) and free the raw storage separately.

```cpp
alignas(T) unsigned char buf[sizeof(T)];
T* p = new (buf) T{args};
// ... use p ...
p->~T(); // explicit destruction; no delete
```

**29.** `Hard` — **How and why do you overload class-level `operator new`/`operator delete`?**
Declaring `static void* operator new(std::size_t)` and `static void operator delete(void*)` as members lets a class control its own allocation — e.g. drawing from a fixed pool for performance or determinism. `new Widget` then calls `Widget::operator new`. You should overload them as a matched pair (and provide the sized/array/aligned variants as needed) so allocation and deallocation stay consistent.

```cpp
struct Node {
  static void* operator new(std::size_t n) { return pool.alloc(n); }
  static void  operator delete(void* p)    { pool.free(p); }
};
```

**30.** `Hard` — **What are the effects and risks of replacing the *global* `operator new`/`delete`?**
Defining a global `void* operator new(std::size_t)` / `void operator delete(void*) noexcept` replaces allocation program-wide, affecting the standard library too. It is a legitimate hook for instrumentation, leak tracking, or custom heaps, but it is easy to get wrong: you must handle failure by throwing `std::bad_alloc` (or provide the `nothrow` overload), keep the functions signal/thread safe, and supply the sized and aligned variants (C++14/17) so the runtime does not silently fall back or mismatch.

**31.** `Medium` — **What is `nothrow` `new`?**
`new (std::nothrow) T` requests allocation via the `operator new(std::size_t, const std::nothrow_t&)` overload, which returns `nullptr` on failure instead of throwing `std::bad_alloc`. It is useful in code that cannot use exceptions, but you must then check the result before use.

```cpp
int* p = new (std::nothrow) int[HUGE];
if (!p) { /* handle failure */ }
```

**32.** `Medium` — **What exception does `new` throw on failure and how is it handled?**
The default throwing `operator new` throws `std::bad_alloc` when it cannot satisfy a request (after invoking any installed `new_handler`). You handle it with a `try/catch` around allocation. You can also install a handler via `std::set_new_handler` to free reserves or log before the throw. `std::bad_alloc` derives from `std::exception`.

**33.** `Hard` — **What is `std::allocator` and what role does it play?**
`std::allocator<T>` is the default *allocator* used by standard containers: it separates raw memory management (`allocate`/`deallocate`, backed by `operator new`/`delete`) from object lifetime (construction/destruction, handled via `allocator_traits`). By parameterizing containers on an allocator type, the STL lets you swap in custom memory strategies (pools, arenas, shared memory) without changing container code.

**34.** `Hard` — **Why do standard containers use `std::allocator_traits` instead of calling the allocator directly?**
`std::allocator_traits<Alloc>` is a uniform interface layer that supplies sensible defaults for any allocator: if an allocator omits `construct`, `destroy`, `max_size`, rebind, or propagation typedefs, the traits provide them. This lets minimal allocators (just `allocate`/`deallocate` plus `value_type`) work with all containers, and it centralizes rules like copy-on-container-copy propagation. Containers therefore always go through `allocator_traits`, never the allocator's members directly.

**35.** `Hard` — **What is the PMR (polymorphic memory resource) library and why does it exist?**
`std::pmr` (C++17) decouples allocation *strategy* from container *type*. Instead of encoding the allocator in the type (`vector<T, MyAlloc>`), PMR containers use `std::pmr::polymorphic_allocator<T>` that holds a pointer to a runtime `std::pmr::memory_resource`. So `std::pmr::vector<int>` is one concrete type whose behavior (arena, pool, monotonic) is chosen at runtime by the resource you pass. This enables allocator flexibility without template-type proliferation and easier ABI boundaries.

```cpp
std::array<std::byte, 4096> buf;
std::pmr::monotonic_buffer_resource res{buf.data(), buf.size()};
std::pmr::vector<int> v{&res}; // allocates from buf, no heap trips
```

**36.** `Hard` — **What is `std::pmr::monotonic_buffer_resource`?**
It is a memory resource that allocates by simply bumping a pointer through a (possibly stack-based) buffer and **never frees individual allocations** — everything is released at once when the resource is destroyed. This makes allocation nearly free and eliminates per-object deallocation cost, ideal for short-lived phase-based workloads (parsing, request handling). When the initial buffer is exhausted it falls back to an upstream resource.

**37.** `Hard` — **How do you use a PMR container with a stack buffer, and what are the lifetime rules?**
Create a `monotonic_buffer_resource` over a local byte array, then pass its address to the container. The container's allocations come from that buffer. Critically, the memory resource **must outlive** the container, and the underlying buffer must outlive the resource — otherwise you get dangling allocations. Declare them in the correct order (buffer, then resource, then container) so destruction happens in reverse.

**38.** `Hard` — **What do `std::pmr::synchronized_pool_resource` and `unsynchronized_pool_resource` provide?**
Both are pool resources that group allocations into size-class pools of fixed-size chunks, reducing fragmentation and speeding repeated same-size allocations (e.g. list/map nodes). `synchronized_pool_resource` is thread-safe (internally locked) for use across threads; `unsynchronized_pool_resource` omits synchronization for single-threaded use and is faster. Both draw large blocks from an upstream resource and hand out sub-allocations.

**39.** `Easy` — **What is RAII?**
RAII — Resource Acquisition Is Initialization — ties a resource's lifetime to an object's lifetime. You acquire the resource in the constructor and release it in the destructor; because the destructor runs automatically when the object goes out of scope (even on exceptions), the resource is always released exactly once. It is the cornerstone of C++ resource safety, underpinning smart pointers, locks, and file wrappers.

**40.** `Medium` — **Give an RAII example using `std::lock_guard`.**
`std::lock_guard` locks a mutex in its constructor and unlocks in its destructor, guaranteeing release on every exit path — normal return, `break`, or exception.

```cpp
std::mutex m;
void safe() {
    std::lock_guard<std::mutex> lock(m); // locks here
    doWork();                            // may throw
} // mutex unlocked automatically, even if doWork threw
```

**41.** `Medium` — **How would you write a minimal RAII wrapper for a C file handle?**
Acquire in the constructor, release in the destructor, delete copies, and (optionally) support moves so ownership transfers cleanly.

```cpp
class File {
    std::FILE* f_;
public:
    explicit File(const char* p) : f_(std::fopen(p, "r")) {}
    ~File() { if (f_) std::fclose(f_); }
    File(const File&) = delete;
    File& operator=(const File&) = delete;
    std::FILE* get() const { return f_; }
};
```

**42.** `Easy` — **What is `std::unique_ptr`?**
`std::unique_ptr<T>` is a smart pointer expressing *exclusive* ownership of a heap object. It is non-copyable but movable; when it is destroyed or reassigned, it deletes the managed object automatically. It has zero runtime overhead versus a raw pointer (with the default deleter) and is the default choice for owning a dynamically allocated resource.

```cpp
auto p = std::make_unique<int>(42); // owns the int; freed on scope exit
```

**43.** `Easy` — **What is `std::shared_ptr`?**
`std::shared_ptr<T>` is a smart pointer with *shared* ownership: multiple `shared_ptr`s can co-own one object via a reference count. When the last owner is destroyed or reset, the count reaches zero and the object is deleted. It is heavier than `unique_ptr` (atomic reference counting plus a control block) and should be used only when ownership is genuinely shared.

**44.** `Medium` — **What is `std::weak_ptr` and what problem does it solve?**
`std::weak_ptr<T>` is a non-owning observer of a `shared_ptr`-managed object: it does not affect the reference count and does not keep the object alive. You call `.lock()` to obtain a `shared_ptr` if the object still exists (or `nullptr` if it was destroyed). Its main uses are breaking reference cycles and safely caching references that may expire.

**45.** `Medium` — **What is the control block of a `shared_ptr`?**
The control block is a separate heap structure that stores the *strong* reference count, the *weak* reference count, the deleter, and the allocator. All `shared_ptr`/`weak_ptr` copies referring to the same object point to one shared control block. The managed object is deleted when the strong count hits zero; the control block itself is freed when the weak count also hits zero.

**46.** `Medium` — **How does reference counting work when copying and destroying `shared_ptr`s?**
Copying a `shared_ptr` atomically increments the strong count; destroying or resetting one atomically decrements it. When the strong count reaches zero, the managed object's destructor runs and its storage is released (via the stored deleter). Moving a `shared_ptr` transfers ownership without touching the count. The atomic operations make count updates thread-safe (though the pointed-to object still needs its own synchronization).

**47.** `Medium` — **What is the difference between `make_shared` and `make_unique`?**
Both construct an object and wrap it, avoiding a bare `new` and being exception-safe. `std::make_unique<T>(args)` returns a `unique_ptr` (one allocation for the object). `std::make_shared<T>(args)` returns a `shared_ptr` and performs a *single* allocation combining the object and its control block, which is faster and more cache-friendly than `shared_ptr<T>(new T)`'s two allocations.

**48.** `Hard` — **What is a subtle downside of `make_shared` regarding memory lifetime?**
Because `make_shared` allocates the object and control block in one block, that block cannot be freed until **both** the strong and weak counts reach zero. So if `weak_ptr`s outlive the last `shared_ptr`, the object's destructor runs but its (possibly large) memory remains reserved until the last `weak_ptr` also dies. With separate allocation (`shared_ptr(new T)`), the object memory is freed when the strong count hits zero, independent of weak observers. For large objects with long-lived weak observers, separate allocation can be preferable.

**49.** `Hard` — **What is `std::enable_shared_from_this` and why is it needed?**
Deriving from `std::enable_shared_from_this<T>` lets a member function obtain a `shared_ptr` to `this` via `shared_from_this()`, correctly sharing the *existing* control block. Without it, writing `shared_ptr<T>(this)` creates a **second, independent** control block, leading to a double-delete when both reach zero. It works only when the object is already owned by a `shared_ptr`; calling it otherwise throws `std::bad_weak_ptr` (C++17).

```cpp
struct Widget : std::enable_shared_from_this<Widget> {
    std::shared_ptr<Widget> self() { return shared_from_this(); }
};
```

**50.** `Hard` — **How does `weak_ptr` break a reference cycle? Give an example.**
Two objects that hold `shared_ptr`s to each other form a cycle: their strong counts never reach zero, so neither is destroyed — a leak. Making one direction a `weak_ptr` breaks the cycle: the weak link does not contribute to the strong count, so when external owners release, the counts can drop to zero.

```cpp
struct Node {
    std::shared_ptr<Node> next;   // owning
    std::weak_ptr<Node>   prev;   // non-owning: breaks the cycle
};
```

**51.** `Medium` — **How do you attach a custom deleter to a `unique_ptr`?**
The deleter is part of the `unique_ptr` type; pass it as the second template argument and supply an instance. It is invoked instead of `delete` when the pointer is destroyed — useful for C APIs (`fclose`, `free`) or arrays.

```cpp
auto closer = [](std::FILE* f){ if (f) std::fclose(f); };
std::unique_ptr<std::FILE, decltype(closer)> fp(std::fopen("x","r"), closer);
```

**52.** `Medium` — **How does a custom deleter differ between `unique_ptr` and `shared_ptr`?**
For `unique_ptr` the deleter is part of the type (`unique_ptr<T, Deleter>`), so different deleters yield different types and stateless deleters add no size. For `shared_ptr` the deleter is *type-erased* and stored in the control block, so `shared_ptr<T>` remains one type regardless of deleter and you pass the deleter at construction. This makes `shared_ptr` deleters more flexible but the storage lives in the control block.

```cpp
std::shared_ptr<FILE> fp(std::fopen("x","r"), [](FILE* f){ if(f) std::fclose(f); });
```

**53.** `Hard` — **How do you manage a dynamic array with `unique_ptr`, and what are the caveats?**
Use the array specialization `std::unique_ptr<T[]>`, which calls `delete[]` and supports `operator[]`. Prefer `std::make_unique<T[]>(n)` (value-initializes elements). Note it does not track the size, provides no bounds checking, and lacks iterators — for most cases `std::vector<T>` is the better container.

```cpp
auto arr = std::make_unique<int[]>(5); // int[5], zero-initialized
arr[0] = 10;                           // delete[] called automatically
```

**54.** `Medium` — **How does the size of `unique_ptr` compare to `shared_ptr`?**
A `unique_ptr` with a stateless (default) deleter is the size of a single raw pointer thanks to the empty base optimization. A `shared_ptr` is typically *two* pointers wide — one to the object and one to the control block — regardless of deleter, and it also carries the cost of the separately allocated control block and atomic counters.

**55.** `Hard` — **What are the thread-safety guarantees of `shared_ptr`?**
The reference-count updates in the control block are atomic, so *different* `shared_ptr` instances pointing to the same object can be copied/destroyed concurrently from multiple threads safely. However, concurrent access to *the same* `shared_ptr` object (e.g. one thread reads while another reassigns it) is a data race unless you use the atomic free functions (`std::atomic_load`/`store` on `shared_ptr`, or `std::atomic<std::shared_ptr>` in C++20). And the *pointed-to object* itself has no automatic synchronization.

**56.** `Hard` — **What is the aliasing constructor of `shared_ptr` and when is it used?**
The aliasing constructor `shared_ptr<U>(shared_ptr<T> owner, U* ptr)` shares ownership (and the control block/refcount) of `owner` but the `get()` returns `ptr`, which typically points to a subobject of the owned object. This keeps the whole owning object alive while exposing a pointer to a member/element. Example: hand out a `shared_ptr<int>` to a field of a shared struct without a separate allocation.

```cpp
auto s = std::make_shared<std::pair<int,int>>(1,2);
std::shared_ptr<int> first(s, &s->first); // shares s's refcount
```

**57.** `Medium` — **How does move semantics affect `unique_ptr` ownership?**
`unique_ptr` is move-only: moving it transfers ownership to the destination and leaves the source null, with no deletion during the move. This models exclusive ownership handoff at zero cost. Copying is deleted, which is what prevents two owners from both deleting the same object.

```cpp
auto a = std::make_unique<int>(1);
auto b = std::move(a); // b owns it; a is now nullptr
```

**58.** `Medium` — **Why can you return a local `unique_ptr` by value from a function?**
Returning a local `unique_ptr` by value works because the return is treated as an rvalue (move), transferring ownership out of the function; compilers also apply (N)RVO to elide the move entirely. This is the idiomatic factory pattern — the caller receives sole ownership with no leaks and no copies.

```cpp
std::unique_ptr<Widget> make() { return std::make_unique<Widget>(); }
```

**59.** `Easy` — **What is a pointer?**
A pointer is a variable that stores the memory address of another object (or function). Through it you can indirectly read/write the pointed-to object (dereferencing with `*`) or navigate memory. A pointer has a type (`int*`, `T*`) that tells the compiler the size/layout of the target and how pointer arithmetic scales.

**60.** `Easy` — **What do the `&` and `*` operators do with pointers?**
The address-of operator `&` yields the address of an object, producing a pointer. The dereference operator `*` accesses the object a pointer points to. They are inverses: `*(&x)` is `x`.

```cpp
int x = 5;
int* p = &x;   // p holds x's address
*p = 10;       // writes through p; x is now 10
```

**61.** `Easy` — **What is pointer arithmetic?**
Pointer arithmetic adjusts a pointer by *elements*, not bytes: `p + n` advances by `n * sizeof(*p)` bytes. It is defined only within a single array (and one-past-the-end). Subtracting two pointers into the same array yields the element distance (`std::ptrdiff_t`). It underlies array indexing, since `a[i]` is `*(a + i)`.

**62.** `Hard` — **What are the rules and undefined-behavior pitfalls of pointer arithmetic?**
Arithmetic is only defined when the pointer stays within a single array object or exactly one-past-the-end; forming a pointer before the start or more than one past the end is undefined behavior, even without dereferencing. Dereferencing the one-past-the-end pointer is UB. Comparing pointers into *different* arrays with `<`/`>` is unspecified. This is why iterators mirror these constraints, and why out-of-range arithmetic is a real (not merely theoretical) hazard under aggressive optimization.

**63.** `Medium` — **What is the difference between a `const` pointer and a pointer to `const`?**
A *pointer to const* (`const int* p`) means you cannot modify the pointee through `p`, but `p` itself can be repointed. A *const pointer* (`int* const p`) means `p` cannot be repointed, but you can modify the pointee. Read the declaration right-to-left. `const int* const p` is both: fixed pointer to an unmodifiable value.

```cpp
int a = 1, b = 2;
const int* p = &a;  p = &b;   // ok: repoint; *p = 3; // error
int* const q = &a;  *q = 3;   // ok: modify; q = &b;  // error
```

**64.** `Medium` — **What does `const int* const` mean and how do you read complex pointer declarations?**
`const int* const p` is a constant pointer to a constant int: neither `p` nor `*p` may change. The reliable technique is the right-to-left / "spiral" reading: start at the identifier, read the nearest `const`/`*` outward. So `p` is a `const` pointer (`* const`) to a `const int`. This same method scales to `int* const*` (pointer to const-pointer to int) and beyond.

**65.** `Easy` — **What is `void*` and what can/can't you do with it?**
`void*` is a generic pointer that can hold the address of any object type — useful for type-erased or C-style interfaces. You cannot dereference it or do pointer arithmetic on it (its target size is unknown); you must first cast it back to a concrete pointer type. In C++ the conversion *to* `void*` is implicit, but converting *from* `void*` requires an explicit cast.

**66.** `Medium` — **What are the casting rules for `void*` in C++?**
Any object pointer converts to `void*` implicitly. Converting back requires an explicit cast (`static_cast<T*>(vp)`), and it is only valid if the stored address actually points to a `T` (or a base subobject handled appropriately). `reinterpret_cast` is used for unrelated conversions but round-tripping `T* → void* → T*` should use `static_cast`. Casting to the wrong type and dereferencing is undefined behavior.

**67.** `Medium` — **What is a pointer-to-pointer and where is it used?**
A pointer-to-pointer (`int**`) stores the address of a pointer. Uses include: modifying a caller's pointer from a function (output parameter), building dynamic 2D arrays / jagged arrays, and representing arrays of pointers (e.g. `char** argv`). Each extra `*` adds a level of indirection.

```cpp
void alloc(int** out) { *out = new int(7); }
int* p = nullptr; alloc(&p); // p now points to a heap int
```

**68.** `Medium` — **What is a function pointer and how do you declare one?**
A function pointer stores the address of a function so you can call it indirectly or pass it as a callback. Its type encodes the signature. `using`/`typedef` aliases greatly improve readability.

```cpp
int add(int a, int b) { return a + b; }
int (*fp)(int,int) = &add;   // or = add;
int r = fp(2, 3);            // calls add
using BinOp = int(*)(int,int);
BinOp op = add;
```

**69.** `Medium` — **How do function pointers compare to `std::function` and lambdas?**
A raw function pointer can point only to free functions (or captureless lambdas, which convert to one) and has no state. `std::function` is a type-erased wrapper that can hold any callable — function pointers, stateful lambdas, functors, bound member functions — at the cost of possible heap allocation and an indirect call. Prefer function pointers or templates for hot paths, `std::function` when you need a uniform callable type with captured state.

**70.** `Hard` — **What is a pointer-to-data-member and how do you use it?**
A pointer-to-member-data stores the *offset* of a member within a class rather than an absolute address; you bind it to an object with `.*` or `->*`. It is not a normal pointer and cannot be dereferenced without an object.

```cpp
struct P { int x; int y; };
int P::* pm = &P::y;    // pointer to member y
P p{1, 2};
int v = p.*pm;          // reads p.y == 2
P* pp = &p; v = pp->*pm;
```

**71.** `Hard` — **What is a pointer-to-member-function and why is it special?**
A pointer-to-member-function stores enough information to call a specific method on a supplied object, handling `this` and (for virtual functions) dynamic dispatch. It is often larger than a regular pointer due to implementation details (e.g. vtable offsets, multiple inheritance thunks). You invoke it with `.*`/`->*`.

```cpp
struct C { int f(int n) { return n * 2; } };
int (C::* mp)(int) = &C::f;
C c;
int r = (c.*mp)(5); // calls c.f(5) -> 10
```

**72.** `Easy` — **What is a dangling pointer?**
A dangling pointer is a pointer that still holds an address whose object has already been destroyed or freed — e.g. after `delete`, after the pointee went out of scope, or after a container reallocated. Dereferencing it is undefined behavior. The fix is to null the pointer after freeing, use smart pointers, or avoid keeping pointers to short-lived objects.

**73.** `Medium` — **What is use-after-free and why is it dangerous?**
Use-after-free is accessing memory through a pointer after that memory has been freed. The bytes may have been reallocated to another object, so reads return garbage and writes corrupt unrelated state — a classic source of crashes and security exploits (attacker-controlled reallocation). It is undefined behavior; detect it with AddressSanitizer/Valgrind and prevent it with RAII and ownership discipline.

**74.** `Medium` — **What is a double delete and how do you prevent it?**
A double delete is calling `delete` twice on the same allocation, corrupting the allocator's free-list metadata and causing crashes or exploitable heap corruption. Prevention: set pointers to `nullptr` after deleting (`delete p; p = nullptr;` — deleting null is a no-op), and, far better, use `unique_ptr`/`shared_ptr` so ownership is singular and deletion happens exactly once.

**75.** `Easy` — **What is a memory leak?**
A memory leak is heap memory that is allocated but never freed and no longer reachable, so it cannot be reused for the program's lifetime. Over time leaks grow the process's memory footprint, potentially exhausting RAM. Common causes: losing the last pointer to an allocation, exceptions skipping `delete`, or reference cycles among `shared_ptr`s. RAII/smart pointers largely eliminate them.

**76.** `Medium` — **How do you detect and diagnose memory leaks?**
Use runtime tools: Valgrind's `memcheck`, AddressSanitizer + LeakSanitizer (`-fsanitize=address`), or platform heap trackers (Visual Studio CRT debug heap, `_CrtDumpMemoryLeaks`). These report allocations that were never freed along with allocation stack traces. Statically, review ownership and prefer smart pointers; you can also override global `operator new`/`delete` to log allocations.

**77.** `Easy` — **What is the difference between `nullptr` and `NULL`?**
`nullptr` is a keyword of type `std::nullptr_t` that represents a null pointer and converts to any pointer type but not to integers. `NULL` is a macro usually defined as `0` (an integer), which causes ambiguity in overload resolution and can silently be treated as an int. Always use `nullptr` in modern C++.

**78.** `Medium` — **Why does `nullptr` improve overload resolution over `NULL`/`0`?**
Because `NULL` is typically the integer literal `0`, calling `f(NULL)` where `f` is overloaded on `f(int)` and `f(char*)` picks `f(int)` — probably not what you meant. `nullptr` has the distinct type `std::nullptr_t`, so it unambiguously selects the pointer overload and never binds to an integer parameter.

```cpp
void f(int); void f(char*);
f(nullptr); // calls f(char*); f(NULL) would call f(int)
```

**79.** `Medium` — **What is a buffer overflow?**
A buffer overflow writes (or reads) past the bounds of an allocated buffer, corrupting adjacent memory. On the stack it can overwrite return addresses (a classic exploit vector); on the heap it corrupts allocator metadata or neighboring objects. It is undefined behavior. Prevent it with bounds-checked containers (`std::vector`, `std::array`, `.at()`), `std::span`, avoiding unbounded C string functions, and running sanitizers.

**80.** `Medium` — **How do stack and heap buffer overflows differ in impact?**
A stack overflow of a buffer can overwrite saved registers and the return address in the current frame, enabling control-flow hijacking; stack canaries and ASLR are mitigations. A heap buffer overflow corrupts adjacent heap objects or allocator bookkeeping, often causing delayed crashes or exploitable metadata corruption. Both are UB; AddressSanitizer detects both by placing red-zones around allocations.

**81.** `Medium` — **What is Valgrind and what does it detect?**
Valgrind (its `memcheck` tool) runs your program on a synthetic CPU, instrumenting every memory access. It detects invalid reads/writes, use of uninitialized memory, use-after-free, double frees, mismatched `new`/`delete[]`, and leaks — reporting stack traces. It needs no recompilation but slows execution ~10–50×, so it is a debugging/CI tool rather than production instrumentation.

**82.** `Medium` — **What is AddressSanitizer (ASan) and how does it compare to Valgrind?**
AddressSanitizer is a compiler instrumentation (`-fsanitize=address`) that adds red-zones around allocations and a shadow-memory map to catch heap/stack/global overflows, use-after-free, use-after-return, and double frees at runtime. It is far faster than Valgrind (roughly 2× slowdown) because it is baked in at compile time, but it requires recompilation and more memory. It is the standard first-line tool for C++ memory bugs.

**83.** `Medium` — **What do LeakSanitizer and UndefinedBehaviorSanitizer add?**
LeakSanitizer (bundled with ASan or standalone) reports memory leaked at program exit with allocation stacks. UndefinedBehaviorSanitizer (`-fsanitize=undefined`) catches other UB: signed overflow, invalid shifts, misaligned/null pointer use, bad casts, and out-of-bounds where detectable. Combining ASan+UBSan (and LSan) in CI catches a large class of pointer and memory errors early.

**84.** `Hard` — **How do move semantics change ownership, and what pitfalls arise with moved-from pointers?**
Move semantics transfer ownership of a resource from source to destination without copying: for owning types like `unique_ptr` the source is left null; for `shared_ptr` the count is untouched and the source becomes null. The pitfall is that a moved-from object is in a *valid but unspecified* state — for smart pointers it is null (safe), but for a hand-written type you must ensure the moved-from object won't double-free (typically by nulling its pointer in the move constructor). Never assume a moved-from object still owns anything.

```cpp
struct Buf {
    int* p;
    Buf(Buf&& o) noexcept : p(o.p) { o.p = nullptr; } // steal + null out
    ~Buf() { delete[] p; }
};
```

**85.** `Medium` — **Why is returning a pointer/reference to a local variable a bug?**
A local has automatic storage duration and is destroyed when the function returns, so any pointer or reference to it immediately dangles; using it is undefined behavior. Return by value instead (letting RVO/move handle it), or allocate with a smart pointer if the object must outlive the call.

```cpp
int* bad()  { int x = 5; return &x; }        // dangling
int  good() { int x = 5; return x; }         // fine (copy)
```

**86.** `Hard` — **Why is dereferencing a null pointer undefined behavior rather than a guaranteed crash?**
The standard says dereferencing null is UB, meaning the compiler may assume it never happens. In practice it often segfaults because low addresses are unmapped, but optimizers can *delete* null checks that occur after a dereference (since the deref "proves" the pointer is non-null), producing surprising behavior far from the original code. That is why relying on "it just crashes" is unsafe — the compiler may transform surrounding logic in ways that mask or move the fault.

**87.** `Hard` — **What goes wrong when you build two `shared_ptr`s from the same raw pointer?**
Constructing two independent `shared_ptr`s from one raw pointer (`shared_ptr<T> a(p); shared_ptr<T> b(p);`) creates **two separate control blocks**, each thinking it is the sole owner. When each count hits zero, both call `delete p` — a double delete. The rule: a raw pointer should be handed to `shared_ptr` exactly once; thereafter copy the `shared_ptr`, or use `make_shared`, or `enable_shared_from_this` for `this`.

**88.** `Easy` — **How do `weak_ptr::lock()` and `weak_ptr::expired()` work?**
`expired()` returns `true` if the referenced object has already been destroyed (strong count is zero). `lock()` atomically returns a `shared_ptr` that owns the object if it still exists, or an empty `shared_ptr` if it has expired. Prefer `lock()` and check the result, since it is race-free — testing `expired()` then accessing is a TOCTOU hazard in multithreaded code.

```cpp
if (auto sp = wp.lock()) { sp->use(); } // safe: sp keeps it alive
```

**89.** `Hard` — **What are the pairing rules when overloading `operator new`/`operator delete` (including sized and array forms)?**
If you provide a custom `operator new(size_t)`, you should provide a matching `operator delete(void*)`; for arrays, add `operator new[]`/`operator delete[]`. Since C++14 there is a *sized* deallocation `operator delete(void*, size_t)`; if present it may be preferred, so keep it consistent with the sizing your allocator uses. If a placement `operator new(size_t, Args...)` can throw during construction, you must supply the matching placement `operator delete(void*, Args...)` so the runtime can release memory when the constructor throws — otherwise that path leaks.

**90.** `Medium` — **How are elements initialized by array `new`, and how do you value-initialize them?**
`new T[n]` default-initializes elements (for scalars, leaving them indeterminate); `new T[n]{}` (or `make_unique<T[]>(n)`) value-initializes them (zero for scalars). For class types with a default constructor, both run it. Reading default-initialized scalars before assignment is undefined behavior.

```cpp
int* a = new int[3];    // indeterminate values
int* b = new int[3]{};  // {0,0,0}
delete[] a; delete[] b;
```

**91.** `Easy` — **What does `reset()` do on a smart pointer?**
`reset()` releases the currently managed object (deleting it via the deleter, or decrementing the shared count) and optionally takes ownership of a new pointer. `p.reset()` makes `p` empty/null; `p.reset(newPtr)` deletes the old object and manages `newPtr`. It is the safe way to change what a smart pointer owns.

```cpp
auto p = std::make_unique<int>(1);
p.reset();          // deletes the int, p is now null
p.reset(new int(2)); // now owns a new int
```

**92.** `Easy` — **What does `release()` do on a `unique_ptr` and how does it differ from `reset()`?**
`release()` relinquishes ownership *without* deleting: it returns the raw pointer and sets the `unique_ptr` to null, transferring the deletion responsibility to you. `reset()` in contrast deletes the managed object. Use `release()` when handing ownership to a legacy API; you must then ensure the raw pointer is eventually freed.

```cpp
auto p = std::make_unique<int>(5);
int* raw = p.release(); // p is null; you must delete raw
delete raw;
```

**93.** `Easy` — **What does `get()` return and when is it appropriate to use?**
`get()` returns the underlying raw pointer *without* transferring ownership; the smart pointer still manages the object. Use it to pass a non-owning pointer to APIs that just observe the object. Never `delete` the result, and do not let it outlive the smart pointer, or you get a dangling pointer / double free.

**94.** `Hard` — **How do you safely share and update a `shared_ptr` across threads (atomic operations)?**
Concurrently reading and writing the *same* `shared_ptr` object is a data race. Before C++20 you use the free functions `std::atomic_load`, `std::atomic_store`, `std::atomic_compare_exchange_*` on `shared_ptr`. C++20 adds `std::atomic<std::shared_ptr<T>>`, a proper atomic specialization with `load`/`store`/`exchange`/`compare_exchange`. These make the pointer swap itself thread-safe (lock-free or lock-based per implementation); the pointed-to object still needs its own synchronization.

```cpp
std::atomic<std::shared_ptr<Cfg>> current;   // C++20
current.store(std::make_shared<Cfg>(next));    // publish new config
auto snap = current.load();                     // readers get a stable snapshot
```

**95.** `Hard` — **How should ownership be modeled in a self-referential structure like a doubly linked list?**
Use owning `shared_ptr` (or `unique_ptr`) for the "forward"/primary links and non-owning `weak_ptr` (or raw pointers) for the "back"/secondary links, so no reference cycle keeps nodes alive forever. In a doubly linked list, `next` owns and `prev` observes. For a tree, parents own children via `unique_ptr`/`shared_ptr` and children hold a `weak_ptr`/raw pointer to the parent. This makes destruction well-defined and leak-free.

**96.** `Hard` — **How does the Empty Base Optimization matter for `unique_ptr` and allocators?**
Many deleters and allocators are *stateless* (empty types). If a `unique_ptr` stored the deleter as a normal member, the empty type would still occupy a byte and inflate the pointer's size. By deriving from (or otherwise applying EBO to) the empty deleter, `unique_ptr<T>` with a stateless deleter stays exactly pointer-sized. The same technique lets containers store stateless allocators at zero cost, which is why stateless custom deleters/allocators are essentially free.

**97.** `Medium` — **Why is stack allocation generally faster than heap allocation?**
Stack allocation is a single adjustment of the stack pointer with no search, no locking, and excellent cache locality (hot, contiguous frames). Heap allocation must search free lists / size classes, may take a lock for thread safety, can trigger fragmentation handling or a syscall to grow the heap, and returns memory that is often cache-cold. Hence prefer automatic storage and containers with contiguous storage when possible.

**98.** `Hard` — **What is false sharing and how does alignment address it?**
False sharing occurs when independent variables used by different threads land on the *same* cache line; each write invalidates the line in the other core's cache, causing expensive coherence traffic even though there is no logical sharing. The fix is to place per-thread data on separate cache lines with `alignas(std::hardware_destructive_interference_size)` (or `alignas(64)`), so each thread's hot data owns its own line.

```cpp
struct alignas(64) Counter { std::atomic<long> n{0}; }; // no false sharing
```

**99.** `Hard` — **Describe the correct placement-new + explicit-destructor pattern for manual lifetime management.**
When you manage storage yourself (e.g. a small-buffer optimization or a memory pool), you: (1) obtain suitably sized and aligned raw storage; (2) construct with placement new; (3) use the object; (4) destroy it with an explicit destructor call; (5) free the raw storage separately — never `delete`. You must call the destructor exactly once, guard against exceptions during construction, and ensure alignment matches the type.

```cpp
alignas(T) std::byte storage[sizeof(T)];
T* obj = new (storage) T{args}; // 2: construct in place
obj->~T();                      // 4: destroy explicitly (no delete)
```

**100.** `Medium` — **Summarize the best practices for memory safety in modern C++.**
Prefer automatic storage and value semantics; reach for the heap only when needed. Use RAII for every resource, and express ownership with smart pointers — `unique_ptr` by default, `shared_ptr` only for true shared ownership, `weak_ptr` to break cycles. Create objects with `make_unique`/`make_shared`, never a naked `new`. Use `std::vector`/`std::array`/`std::span` and bounds-checked access instead of raw arrays and pointer arithmetic. Pass non-owning pointers/references (or `std::span`) for observation. Compile with `-Wall -Wextra` and run AddressSanitizer/UBSan/Valgrind in CI. The result is code with no manual `delete`, no leaks, and no dangling pointers.

---

## 4. Multithreading & Concurrency — 100 Questions

A focused bank covering the C++ threading library, synchronization primitives, the memory model, and lock-free concepts you are expected to reason about at the SDE-II level.

**1.** `Easy` — **What is the difference between a process and a thread?**
A process is an independent execution unit with its own virtual address space, file descriptors, and OS resources. A thread is a unit of execution *within* a process; threads of the same process share the address space (heap, globals, code) but each has its own stack, registers, and program counter. Because threads share memory, inter-thread communication is cheap but requires synchronization; processes are isolated and must use IPC. Context switching between threads is generally cheaper than between processes.

**2.** `Easy` — **How do you create and start a `std::thread`?**
Constructing a `std::thread` with a callable immediately launches the new thread; there is no separate `start()`. The callable and its arguments are copied/moved into thread-owned storage.

```cpp
#include <thread>
void work(int x);
std::thread t(work, 42); // starts running immediately
t.join();                // wait for completion
```

**3.** `Easy` — **What does `join()` do, and what happens if you don't call it?**
`join()` blocks the calling thread until the target thread finishes, then releases the thread's resources. If a joinable `std::thread` is destroyed without `join()` or `detach()` having been called, its destructor calls `std::terminate()`, aborting the program. Every joinable thread must be explicitly joined or detached before destruction.

**4.** `Easy` — **What does `detach()` do?**
`detach()` severs the association between the `std::thread` object and the underlying OS thread, letting it run independently in the background. After detaching, the thread is no longer joinable and you cannot wait for it. The runtime reclaims its resources when it finishes. Detached threads that outlive `main`/objects they reference cause undefined behavior, so detach only when lifetime is clearly managed.

**5.** `Easy` — **What is a "joinable" thread?**
A `std::thread` is joinable if it represents an active thread of execution — i.e., it was given a callable and has not yet been joined or detached. `joinable()` returns `true` in that case. A default-constructed thread, a moved-from thread, or one already joined/detached is not joinable.

**6.** `Medium` — **How do you pass arguments to a thread, and what is the copy semantics gotcha?**
Arguments are *copied* (or moved) into internal storage before being passed by value to the callable — even if the callable declares reference parameters. To pass a genuine reference you must wrap with `std::ref`/`std::cref`; otherwise you get a dangling reference to the internal copy or a compile error.

```cpp
void inc(int& n) { ++n; }
int v = 0;
std::thread t(inc, std::ref(v)); // without std::ref: won't compile / wrong semantics
t.join();
```

**7.** `Medium` — **Why must you be careful passing pointers/references to local variables to a detached thread?**
The thread may outlive the scope where the local lives. Once the enclosing function returns, the local is destroyed and the thread holds a dangling reference/pointer, giving undefined behavior. With detached threads especially, prefer passing by value, using `shared_ptr`, or otherwise guaranteeing the referent outlives the thread.

**8.** `Medium` — **How do you move a `std::thread`, and why is it move-only?**
`std::thread` is move-only (copy operations are deleted) because a thread of execution has unique ownership — two objects cannot both own the same OS thread. You transfer ownership via move:

```cpp
std::thread a(work);
std::thread b = std::move(a); // a is now non-joinable, b owns the thread
```

Moving into a joinable thread object calls `terminate()`, so move only into empty/non-joinable targets.

**9.** `Medium` — **What is `std::jthread` and how does it differ from `std::thread` (C++20)?**
`std::jthread` is an RAII-friendly thread that (a) automatically joins in its destructor if joinable, avoiding accidental `terminate()`, and (b) has built-in cooperative cancellation via an owned `std::stop_source`/`stop_token`. If the callable's first parameter is a `std::stop_token`, `jthread` passes one automatically and requests stop + joins on destruction.

**10.** `Medium` — **How does cooperative cancellation with `std::stop_token` work?**
The thread periodically checks `stop_token::stop_requested()` and returns early when a stop is requested. `jthread::request_stop()` (or `stop_source::request_stop()`) sets the flag; there is no forced kill — the thread must poll cooperatively.

```cpp
std::jthread t([](std::stop_token st){
    while(!st.stop_requested()) { /* do a chunk of work */ }
});
// destructor calls request_stop() then join()
```

**11.** `Hard` — **What is `std::stop_callback` and when is it useful?**
`std::stop_callback` registers a callback that runs when stop is requested on an associated `stop_token` (or immediately, in the requesting thread, if stop was already requested). It is useful to wake up a blocked thread — e.g., to close a socket or notify a condition variable — so it can observe the stop request promptly rather than only at the next poll.

**12.** `Easy` — **What is `std::this_thread::get_id()` used for?**
It returns a `std::thread::id` uniquely identifying the current thread. Thread ids are comparable and hashable, so they're used for logging, keying per-thread data, or asserting that a function runs on the expected thread. `thread::id{}` (default) represents "no thread."

**13.** `Easy` — **What do `std::this_thread::sleep_for` and `sleep_until` do?**
`sleep_for(duration)` blocks the current thread for at least the given duration; `sleep_until(time_point)` blocks until at least the specified clock time. Both may sleep longer due to scheduling. They are not synchronization primitives — never use sleeping to "wait" for another thread's work; use condition variables or futures instead.

**14.** `Medium` — **What is `std::this_thread::yield()` and when would you use it?**
`yield()` hints to the scheduler to run other ready threads, relinquishing the current time slice without blocking. It's occasionally used in spin loops to reduce contention, but overuse hurts performance and it provides no ordering guarantees. Prefer proper blocking primitives; reserve `yield()` for tight, short spin-wait situations.

**15.** `Medium` — **What is `thread_local` storage?**
A `thread_local` variable has a separate instance per thread; each thread sees and mutates its own copy, initialized on first use in that thread and destroyed when the thread exits. It's useful for per-thread caches, random-number generators, or error buffers, avoiding shared-state synchronization.

```cpp
thread_local int errorCode = 0; // one per thread
```

**16.** `Hard` — **What are the lifetime/initialization rules for `thread_local` objects?**
Each thread gets its own instance. For block-scope `thread_local`, initialization is lazy (first pass through the declaration in that thread) with static-like guard semantics; namespace-scope `thread_local` is initialized before first use in the thread (implementations may do it at thread start). Destructors run when the thread exits, in reverse order of construction. Note `thread_local` on the main thread is destroyed at program exit.

**17.** `Easy` — **What is a data race?**
A data race occurs when two or more threads access the same memory location concurrently, at least one access is a write, and the accesses are not ordered by synchronization (not atomic, no happens-before). In C++ a data race is undefined behavior. It is a precise, language-defined condition — distinct from a "race condition."

**18.** `Medium` — **What is the difference between a data race and a race condition?**
A *data race* is the specific UB of unsynchronized conflicting memory access. A *race condition* is a broader logic bug where correctness depends on the relative timing/interleaving of operations. You can have a race condition with no data race (e.g., check-then-act on a properly locked but non-atomic sequence), and you avoid data races with atomics/locks but can still have race conditions if the higher-level protocol is wrong.

**19.** `Easy` — **What is a mutex and what problem does it solve?**
A mutex (mutual exclusion) is a lock that ensures only one thread at a time enters a critical section, preventing concurrent conflicting access to shared data (thus eliminating data races on that data). A thread `lock()`s before accessing shared state and `unlock()`s after. `std::mutex` is non-recursive and must be unlocked by the same thread that locked it.

**20.** `Medium` — **Why prefer `std::lock_guard` / `std::unique_lock` over manual `lock()`/`unlock()`?**
They provide RAII: the lock is released in the destructor, so it is freed on every exit path including exceptions and early returns. Manual `unlock()` is easy to forget or skip on an exception, leaking the lock and causing deadlock. RAII lock wrappers make critical sections exception-safe and less error-prone.

```cpp
std::mutex m;
{
    std::lock_guard<std::mutex> lk(m);
    // critical section; unlocked automatically
}
```

**21.** `Medium` — **How does `std::unique_lock` differ from `std::lock_guard`?**
`std::lock_guard` is minimal: locks on construction, unlocks on destruction, no other operations. `std::unique_lock` is flexible: it supports deferred locking (`std::defer_lock`), timed/try locking, manual `lock()`/`unlock()`/`release()`, adopting an already-held lock (`std::adopt_lock`), and is movable. This flexibility (needed by `condition_variable`) costs a little extra state; use `lock_guard`/`scoped_lock` when you don't need it.

**22.** `Easy` — **What is `std::scoped_lock` and why was it added (C++17)?**
`std::scoped_lock` is an RAII wrapper that can lock *one or more* mutexes at once using a deadlock-avoidance algorithm, and unlocks all in the destructor. With multiple mutexes it replaces the older `std::lock(...)` + `lock_guard(..., adopt_lock)` idiom. For a single mutex it behaves like `lock_guard`. Prefer it as the default RAII lock.

```cpp
std::scoped_lock lk(m1, m2); // locks both without deadlock
```

**23.** `Medium` — **What is `std::recursive_mutex` and when is it appropriate?**
A `recursive_mutex` allows the same thread to lock it multiple times (incrementing a count); it's released only after a matching number of unlocks. It permits a locked function to call another function that locks the same mutex. It's often a design smell — usually better to refactor so the lock is taken once — but useful for certain reentrant APIs. It has higher overhead than a plain mutex.

**24.** `Medium` — **What are `std::timed_mutex` and `try_lock_for`/`try_lock_until`?**
`timed_mutex` adds timed acquisition: `try_lock_for(duration)` and `try_lock_until(time_point)` attempt to lock but give up after the timeout, returning `false` instead of blocking forever. This helps avoid indefinite blocking and enables fallback logic. `recursive_timed_mutex` combines recursion and timeouts.

**25.** `Hard` — **What is `std::shared_mutex` and the reader-writer pattern?**
`std::shared_mutex` supports two lock modes: *shared* (multiple readers concurrently, via `lock_shared`/`std::shared_lock`) and *exclusive* (a single writer, via `lock`/`std::unique_lock`). It suits read-heavy data: many readers proceed in parallel, but a writer gets exclusive access. Beware writer starvation and that the overhead can exceed a plain mutex for short critical sections.

```cpp
std::shared_mutex sm;
void reader(){ std::shared_lock lk(sm); /* read */ }
void writer(){ std::unique_lock lk(sm); /* write */ }
```

**26.** `Medium` — **What is `std::shared_lock`?**
`std::shared_lock` is the RAII wrapper for acquiring a `shared_mutex` in *shared* (read) mode, analogous to `unique_lock` but calling `lock_shared`/`unlock_shared`. Multiple `shared_lock`s can be held simultaneously. It supports the same flexibility (deferred, timed, movable) as `unique_lock`.

**27.** `Easy` — **What is a deadlock?**
A deadlock is a state where two or more threads are each waiting for a resource held by another, so none can proceed. The classic case: thread A holds lock 1 and wants lock 2, while thread B holds lock 2 and wants lock 1. It requires four Coffman conditions simultaneously: mutual exclusion, hold-and-wait, no preemption, and circular wait.

**28.** `Medium` — **How does consistent lock ordering prevent deadlock?**
If every thread always acquires multiple locks in the same global order, no circular-wait cycle can form, breaking one of the Coffman conditions. For example, always lock `m1` before `m2` (e.g., by address or a defined rank). This is the most common practical deadlock-avoidance technique.

**29.** `Medium` — **What does `std::lock` do and how does it avoid deadlock?**
`std::lock(a, b, ...)` locks multiple lockables together using a deadlock-avoidance algorithm (a mix of try-lock and back-off), so it never causes a circular wait regardless of argument order. You then adopt the locks into RAII wrappers, or just use `std::scoped_lock`, which does this internally.

```cpp
std::lock(m1, m2);
std::lock_guard<std::mutex> l1(m1, std::adopt_lock);
std::lock_guard<std::mutex> l2(m2, std::adopt_lock);
```

**30.** `Hard` — **Give a correct implementation of an operation that must lock two objects' mutexes.**
Lock both with `std::scoped_lock` (or `std::lock`) to avoid deadlock, and guard against self-assignment/same-object:

```cpp
struct Account {
    std::mutex m; long balance = 0;
};
void transfer(Account& from, Account& to, long amt){
    if(&from == &to) return;              // avoid double-lock of same mutex
    std::scoped_lock lk(from.m, to.m);    // deadlock-free multi-lock
    from.balance -= amt;
    to.balance   += amt;
}
```

**31.** `Medium` — **What is livelock, and how does it differ from deadlock?**
In livelock, threads are not blocked but keep changing state in response to each other without making progress — e.g., two threads repeatedly backing off and retrying in lockstep, each yielding to the other forever. Unlike deadlock (threads are stuck/blocked), livelocked threads are actively running but accomplish nothing. Randomized back-off often resolves it.

**32.** `Medium` — **What is starvation?**
Starvation is when a thread is perpetually denied the resources it needs to progress because other threads keep acquiring them first — e.g., low-priority threads never scheduled, or readers continuously holding a `shared_mutex` so a writer never gets exclusive access. Fair scheduling/locking policies mitigate it.

**33.** `Easy` — **What is a condition variable and what problem does it solve?**
A `std::condition_variable` lets threads efficiently wait for a condition to become true without busy-waiting. A waiting thread releases the mutex and sleeps until another thread signals (`notify_one`/`notify_all`); it then re-acquires the mutex and rechecks the condition. It solves the "wait for state change" problem cheaply.

**34.** `Medium` — **Why must a condition variable be used with a mutex?**
The mutex protects the shared condition/state and makes the "check condition then wait" step atomic with respect to the "change state then notify" step. `wait()` atomically unlocks the mutex and blocks, then re-locks on wakeup, closing the window where a notification could otherwise be lost (the lost-wakeup race). `condition_variable` requires a `unique_lock<mutex>`.

**35.** `Medium` — **What is a spurious wakeup and how do you handle it?**
A spurious wakeup is when `wait()` returns without any thread having notified. To be robust you must re-check the condition in a loop. The predicate overload does this for you:

```cpp
std::unique_lock<std::mutex> lk(m);
cv.wait(lk, []{ return ready; }); // loops until ready == true
```

Equivalent to `while(!ready) cv.wait(lk);`.

**36.** `Medium` — **What's the difference between `notify_one` and `notify_all`?**
`notify_one` wakes a single waiting thread; `notify_all` wakes all waiters (which then contend for the mutex, re-checking their predicates). Use `notify_one` when any single waiter can handle the event (e.g., one item added, one worker needed) to avoid a thundering herd; use `notify_all` when the state change may satisfy multiple waiters or waiters have different predicates.

**37.** `Hard` — **Why can notifying without holding the lock cause a lost wakeup, and what's the safe pattern?**
If you change the shared state and notify without proper ordering, a waiter may evaluate its predicate as false and be about to block just after your notify fires, missing it. The safe pattern: modify the state under the mutex, then notify (holding or just-released lock). Because waiters re-check the predicate under the mutex, the state change is never missed. You may unlock before `notify_*` for a minor perf gain, but the state must have been set under the lock.

```cpp
{
    std::lock_guard<std::mutex> lk(m);
    ready = true;
}
cv.notify_one();
```

**38.** `Hard` — **What is `condition_variable_any` and when is it needed?**
`std::condition_variable` only works with `std::unique_lock<std::mutex>`. `std::condition_variable_any` works with *any* lock type meeting BasicLockable (e.g., `shared_lock`, a custom lock), at slightly higher cost. It's also the vehicle for the C++20 interruptible wait overloads that take a `stop_token`, letting a wait be cancelled cooperatively.

**39.** `Hard` — **Implement a thread-safe bounded producer-consumer queue.**
Use a mutex, a condition variable for "not empty," and (for bounded) one for "not full":

```cpp
template<class T>
class BoundedQueue {
    std::mutex m; std::condition_variable notEmpty, notFull;
    std::queue<T> q; size_t cap;
public:
    explicit BoundedQueue(size_t c): cap(c) {}
    void push(T v){
        std::unique_lock<std::mutex> lk(m);
        notFull.wait(lk, [&]{ return q.size() < cap; });
        q.push(std::move(v));
        notEmpty.notify_one();
    }
    T pop(){
        std::unique_lock<std::mutex> lk(m);
        notEmpty.wait(lk, [&]{ return !q.empty(); });
        T v = std::move(q.front()); q.pop();
        notFull.notify_one();
        return v;
    }
};
```

**40.** `Easy` — **What is a `std::future`?**
A `std::future<T>` is a handle to a value or exception that will be produced asynchronously. `get()` blocks until the result is ready and returns it (or rethrows a stored exception); `wait()` blocks without retrieving. A future is single-use and move-only; call `get()` once. Futures come from `std::async`, `std::promise`, or `std::packaged_task`.

**41.** `Medium` — **What is a `std::promise` and how does it pair with a future?**
A `std::promise<T>` is the producer side: you call `get_future()` once to obtain the paired `future`, then `set_value(x)` (or `set_exception(...)`) to deliver the result, which unblocks the consumer's `get()`. It's the manual way to bridge a value from one thread to another.

```cpp
std::promise<int> p; auto f = p.get_future();
std::thread t([&]{ p.set_value(42); });
int r = f.get(); // 42
t.join();
```

**42.** `Medium` — **What is `std::packaged_task`?**
`std::packaged_task<Sig>` wraps a callable so that invoking it stores the return value/exception in an associated shared state, retrievable via its `future`. It's handy for building thread pools/task queues: package the work, hand the future to the caller, and run the task later on a worker thread.

```cpp
std::packaged_task<int()> task([]{ return 7; });
auto f = task.get_future();
std::thread(std::move(task)).detach();
int r = f.get();
```

**43.** `Medium` — **What is `std::async` and what does it return?**
`std::async` runs a callable asynchronously (potentially on a new thread) and returns a `std::future` for its result. It packages exceptions too. Depending on the launch policy it may run concurrently or lazily on `get()`.

```cpp
auto f = std::async(std::launch::async, []{ return 21*2; });
int r = f.get(); // 42
```

**44.** `Hard` — **What are the launch policies of `std::async` and their pitfalls?**
`std::launch::async` forces a new thread (runs eagerly). `std::launch::deferred` runs the callable *lazily* in the calling thread on `get()`/`wait()` — never concurrently. The default `async | deferred` lets the implementation choose, which can silently defer, meaning your task might never run in parallel and `wait_for` never becomes `ready`. For guaranteed concurrency, specify `std::launch::async` explicitly.

**45.** `Hard` — **What is the destructor behavior of the future returned by `std::async`?**
The future returned by `std::async` has a special shared state whose destructor *blocks* until the async task completes (effectively an implicit join). So `std::async(...);` as a discarded temporary runs synchronously-ish because the temporary future is destroyed at the end of the statement. Futures from `promise`/`packaged_task` do not block on destruction — this asymmetry is a common surprise.

**46.** `Easy` — **What is `std::shared_future` and why use it?**
A `std::future` is single-consumer and move-only; `std::shared_future<T>` is copyable and allows multiple threads to call `get()` on the same result (each gets a copy/reference). Use it to broadcast one computed value to many waiters, e.g., a shared initialization result.

**47.** `Easy` — **What is `std::atomic` and why use it instead of a mutex for a counter?**
`std::atomic<T>` provides indivisible read/modify/write operations without a data race, using lock-free hardware instructions where possible. For a simple shared counter, `atomic<int>` with `fetch_add` is far cheaper than a mutex (no blocking, no context switches) while remaining correct.

```cpp
std::atomic<int> counter{0};
counter.fetch_add(1); // atomic ++
```

**48.** `Medium` — **Is every `std::atomic<T>` lock-free?**
No. `std::atomic<T>` guarantees atomicity but not that it's lock-free — for large/unusual `T` it may use an internal lock. Small integral/pointer types are typically lock-free. Check with `is_lock_free()` (runtime) or `std::atomic<T>::is_always_lock_free` (compile-time). `std::atomic_flag` is the only type guaranteed always lock-free.

**49.** `Medium` — **What is `compare_exchange` (CAS) and how is it used?**
CAS atomically compares an atomic's value to an `expected` value; if equal it stores `desired` and returns `true`, otherwise it loads the current value into `expected` and returns `false`. It's the foundation of lock-free algorithms, typically in a retry loop:

```cpp
std::atomic<int> x{0};
int expected = x.load();
while(!x.compare_exchange_weak(expected, expected + 1)) { /* expected updated */ }
```

**50.** `Hard` — **What's the difference between `compare_exchange_weak` and `compare_exchange_strong`?**
`compare_exchange_strong` fails only if the value actually differs. `compare_exchange_weak` may fail *spuriously* even when values match (allowing more efficient codegen on LL/SC architectures like ARM). Use `weak` inside a loop where a retry is cheap; use `strong` when you're not looping (a spurious failure would incorrectly bail out).

**51.** `Medium` — **What does `fetch_add` return, and how do `fetch_*` operations behave?**
Atomic RMW operations like `fetch_add`, `fetch_sub`, `fetch_or`, `fetch_and`, `fetch_xor` perform the operation atomically and return the value *before* modification (the old value). Each takes an optional memory-order argument (default `seq_cst`). `exchange` atomically sets a new value and returns the old one.

**52.** `Medium` — **What is `std::atomic_flag` and how do you build a spinlock with it?**
`std::atomic_flag` is a guaranteed-lock-free boolean flag with `test_and_set` and `clear`. A basic spinlock:

```cpp
class Spinlock {
    std::atomic_flag f = ATOMIC_FLAG_INIT;
public:
    void lock(){ while(f.test_and_set(std::memory_order_acquire)){ /* spin */ } }
    void unlock(){ f.clear(std::memory_order_release); }
};
```

Spinlocks suit very short critical sections; they waste CPU under contention.

**53.** `Hard` — **What is the C++ memory model and why does it matter?**
The memory model defines when writes by one thread become visible to reads by another and what reorderings compilers/CPUs may perform. Without it, "obvious" multithreaded code has no guarantees. C++ defines atomic operations with memory orderings that establish *happens-before* relationships; correctly used, they prevent data races and enforce the visibility/ordering your algorithm needs.

**54.** `Hard` — **Explain the memory orderings: relaxed, acquire, release, acq_rel, seq_cst.**
`relaxed`: atomicity only, no ordering/synchronization with other variables. `acquire` (on a load): no reads/writes after it can be reordered before it, and it sees writes released by the matching store. `release` (on a store): no reads/writes before it can move after it; pairs with an acquire to publish data. `acq_rel`: both, for RMW ops. `seq_cst` (default): acquire/release *plus* a single total order across all seq_cst operations — strongest and easiest to reason about, slightly more expensive.

**55.** `Hard` — **What is a happens-before relationship?**
Happens-before is the partial order that determines visibility: if operation A happens-before B, A's effects are visible to B and they don't form a data race. It arises within a thread (sequenced-before) and across threads (e.g., a release store synchronizes-with an acquire load of the same atomic, and this composes transitively). If neither A happens-before B nor vice versa and they conflict, you have a data race.

**56.** `Hard` — **Show the classic acquire/release publication pattern.**
A release store publishes data written before it; a matching acquire load makes that data visible:

```cpp
std::atomic<bool> ready{false};
int data = 0;
// producer
data = 42;
ready.store(true, std::memory_order_release);
// consumer
while(!ready.load(std::memory_order_acquire)) {}
assert(data == 42); // guaranteed: release/acquire established happens-before
```

**57.** `Hard` — **When is `memory_order_relaxed` appropriate?**
When you need atomicity but no ordering relative to other memory operations — the classic example is an independent counter (e.g., statistics, or a reference count *increment*). Relaxed is fine because the count itself is the only shared state and correctness doesn't depend on ordering with other data. (Reference-count *decrement*-to-zero typically needs acquire/release to safely publish/observe destruction.)

**58.** `Hard` — **Why is `memory_order_seq_cst` the default and when might you weaken it?**
`seq_cst` is the default because it gives the most intuitive, sequentially-consistent behavior — a single global order — making reasoning tractable and avoiding subtle bugs. You weaken to acquire/release or relaxed only after profiling shows the barriers matter and you can prove the weaker ordering preserves the required happens-before relationships. Premature weakening is a top source of concurrency bugs.

**59.** `Medium` — **What is `volatile` and why is it NOT a threading tool in C++?**
`volatile` tells the compiler not to optimize away or cache accesses to a variable, intended for memory-mapped I/O and signal handlers. It provides *no* atomicity, *no* inter-thread ordering, and *no* protection against data races. Using `volatile` for thread communication is a common mistake carried over from other languages; use `std::atomic` instead.

**60.** `Medium` — **`volatile` vs `std::atomic`: summarize the distinction.**
`volatile`: prevents compiler optimization of individual accesses; no atomicity or cross-thread ordering; for hardware/signal contexts. `std::atomic`: guarantees atomic operations and configurable memory ordering / happens-before between threads; the correct tool for shared mutable state. They are orthogonal; in rare cases (memory-mapped atomic hardware) one might use `volatile std::atomic`, but generally use `atomic` for threads.

**61.** `Hard` — **What is false sharing and how do you mitigate it?**
False sharing happens when independent variables used by different threads share the same cache line; a write by one thread invalidates the line in others' caches, causing costly cache-coherence traffic even though there's no logical sharing. Mitigate by padding/aligning hot per-thread data to a cache line, e.g., using `alignas(std::hardware_destructive_interference_size)`.

```cpp
struct alignas(64) PaddedCounter { std::atomic<long> v{0}; };
```

**62.** `Medium` — **What is `std::hardware_destructive_interference_size`?**
It's a C++17 constant giving the recommended minimum offset between two objects to avoid false sharing (typically the cache-line size, e.g., 64 bytes). Its counterpart `hardware_constructive_interference_size` is the max size to keep objects on the same line for locality. Use them with `alignas` to lay out concurrent data structures.

**63.** `Easy` — **What is `std::call_once` / `std::once_flag`?**
They guarantee a callable runs exactly once across all threads, even under concurrent calls — ideal for lazy, thread-safe initialization. The first thread runs the function; others block until it completes. If the callable throws, it's considered not-done and another thread may retry.

```cpp
std::once_flag flag;
void init();
void use(){ std::call_once(flag, init); }
```

**64.** `Medium` — **How do function-local static variables provide thread-safe initialization?**
Since C++11, initialization of a block-scope `static` is thread-safe: exactly one thread runs the initializer while others block until it finishes ("magic statics"). This makes the Meyers singleton safe without explicit locks:

```cpp
Singleton& instance(){ static Singleton s; return s; } // thread-safe init
```

It's often the cleanest alternative to `call_once`.

**65.** `Hard` — **What is the double-checked locking pattern and why was it historically broken?**
DCLP tries to avoid locking after initialization: check a flag/pointer without a lock, and only lock+recheck+initialize if unset. In older C++/Java it was broken because the store of the pointer and the store of the constructed object could be reordered, letting another thread see a non-null pointer to a partially constructed object — and the unsynchronized read was a data race (UB).

**66.** `Hard` — **How do you implement double-checked locking correctly in modern C++?**
Use atomics with acquire/release (or just use a local static / `call_once`). The release store publishes the fully constructed object; the acquire load ensures a reader that sees non-null sees the completed construction:

```cpp
std::atomic<Widget*> inst{nullptr};
std::mutex m;
Widget* get(){
    Widget* p = inst.load(std::memory_order_acquire);
    if(!p){
        std::lock_guard<std::mutex> lk(m);
        p = inst.load(std::memory_order_relaxed);
        if(!p){ p = new Widget(); inst.store(p, std::memory_order_release); }
    }
    return p;
}
```

**67.** `Medium` — **What is a `std::latch` (C++20)?**
`std::latch` is a single-use, downward-only counter. Threads call `count_down()` and `wait()`; `wait()` blocks until the count reaches zero, at which point all waiters are released. It's ideal for "wait until N tasks complete" or a one-time start gate. Once it hits zero it can't be reused.

```cpp
std::latch done{3};
// workers: done.count_down();
done.wait(); // proceeds once all 3 finished
```

**68.** `Medium` — **What is a `std::barrier` (C++20) and how does it differ from a latch?**
`std::barrier` is *reusable*: a group of threads each call `arrive_and_wait()`, and all are released once every participant arrives, then the barrier resets for the next phase. It optionally runs a completion function per phase. Unlike a one-shot `latch`, a barrier synchronizes threads repeatedly across phases (e.g., iterative parallel algorithms).

**69.** `Medium` — **What is `std::counting_semaphore` (C++20)?**
`std::counting_semaphore<Max>` maintains a nonnegative count of available "permits." `acquire()` decrements (blocking if zero), `release(n)` increments and wakes waiters. It's a general signaling/resource-count primitive — e.g., limiting concurrent access to N resources.

```cpp
std::counting_semaphore<4> slots{4}; // at most 4 concurrent users
slots.acquire(); /* use resource */ slots.release();
```

**70.** `Easy` — **What is `std::binary_semaphore`?**
`std::binary_semaphore` is an alias for `std::counting_semaphore<1>` — a semaphore whose count is 0 or 1. It works like a lightweight signal/lock and, unlike a mutex, can be released by a different thread than the one that acquired it, making it useful for thread-to-thread signaling (e.g., a simple event).

**71.** `Hard` — **How does a semaphore differ from a mutex conceptually?**
A mutex enforces *ownership*: the thread that locks must unlock, and it protects a critical section (count effectively 0/1 with ownership). A semaphore is an ownerless *counter* of permits; any thread may `release`, and it can allow up to N concurrent holders. Use a mutex for mutual exclusion; use a semaphore for signaling or bounding concurrency to N.

**72.** `Easy` — **What is the producer-consumer problem?**
It's a synchronization pattern where producer threads generate items into a shared buffer and consumer threads remove them. Correctness requires: consumers wait when the buffer is empty, producers wait when it's full (bounded), and buffer access is mutually exclusive. Typically solved with a mutex plus condition variables (or semaphores) for not-empty/not-full.

**73.** `Medium` — **What is a thread pool and why use one?**
A thread pool maintains a fixed set of worker threads that pull tasks from a shared queue. It amortizes thread creation/destruction cost, bounds concurrency (avoiding oversubscription), and improves cache/scheduling behavior. Clients submit tasks (often returning a `future`) instead of spawning threads per task. It's the standard way to run many short tasks efficiently.

**74.** `Hard` — **Sketch a minimal thread pool.**
Workers loop pulling tasks from a mutex+CV-protected queue; `submit` packages a task and returns its future:

```cpp
class ThreadPool {
    std::vector<std::jthread> workers;
    std::queue<std::function<void()>> tasks;
    std::mutex m; std::condition_variable cv; bool stop=false;
public:
    explicit ThreadPool(unsigned n){
        for(unsigned i=0;i<n;++i) workers.emplace_back([this](std::stop_token st){
            for(;;){
                std::function<void()> job;
                {
                    std::unique_lock lk(m);
                    cv.wait(lk, [&]{ return stop || !tasks.empty(); });
                    if(stop && tasks.empty()) return;
                    job = std::move(tasks.front()); tasks.pop();
                }
                job();
            }
        });
    }
    template<class F> void submit(F f){
        { std::lock_guard lk(m); tasks.emplace(std::move(f)); }
        cv.notify_one();
    }
    ~ThreadPool(){ { std::lock_guard lk(m); stop=true; } cv.notify_all(); }
};
```

**75.** `Hard` — **How do you return results from thread-pool tasks?**
Wrap the callable in a `std::packaged_task`, grab its `future` before enqueuing, and hand the future back to the caller. When a worker runs the task, it fulfills the shared state and the caller's `future::get()` unblocks with the result or a propagated exception.

```cpp
template<class F> auto submit(F f) -> std::future<decltype(f())> {
    auto task = std::make_shared<std::packaged_task<decltype(f())()>>(std::move(f));
    auto fut = task->get_future();
    enqueue([task]{ (*task)(); });
    return fut;
}
```

**76.** `Hard` — **What does "lock-free" mean precisely?**
An algorithm is lock-free if, at any point, *some* thread makes progress in a bounded number of steps regardless of the scheduling or stalls of other threads — the system as a whole cannot be blocked by a suspended thread. It's stronger than "obstruction-free" but weaker than "wait-free." Lock-free code typically uses CAS retry loops and avoids mutexes (so a preempted thread can't block others).

**77.** `Hard` — **What is "wait-free" and how does it differ from lock-free?**
Wait-free is the strongest progress guarantee: *every* thread completes its operation in a bounded number of steps, independent of other threads — no starvation and no unbounded retries. Lock-free only guarantees *some* thread progresses; an individual thread could theoretically retry indefinitely. Wait-free algorithms are harder to design and often more expensive but guarantee per-thread latency bounds.

**78.** `Medium` — **Does lock-free mean faster than lock-based?**
Not necessarily. Lock-free avoids blocking and priority inversion and improves worst-case progress/latency, but under high contention CAS retry loops can waste work and cache traffic, sometimes performing worse than a well-designed mutex. Lock-free's main benefits are progress guarantees and behavior when threads may be preempted/killed — measure before assuming it's faster.

**79.** `Hard` — **What is the ABA problem?**
In a CAS loop, a value may change from A to B and back to A between your read and your CAS. The CAS succeeds because it only compares values, but the world changed (e.g., a freed-and-reallocated node), corrupting a lock-free structure. Solutions: tagged/versioned pointers (a monotonically increasing counter alongside the pointer), hazard pointers, or RCU/deferred reclamation.

**80.** `Hard` — **How do tagged pointers or `atomic<T*>` version counters address ABA?**
You pair the pointer with a version stamp in one atomically-updatable word (e.g., a `struct{ Node* ptr; uintptr_t tag; }` used with a double-width CAS, or packing bits). Each successful modification bumps the tag, so even if the pointer returns to a previous value, the tag differs and the CAS fails — detecting the intervening changes that plain value comparison would miss.

**81.** `Medium` — **Why is `std::shared_ptr`'s control block thread-safe but the pointed-to object not?**
`shared_ptr`'s reference count is atomic, so copying/destroying `shared_ptr` instances across threads is safe (control block is synchronized). However, that says nothing about the *managed object*: concurrent non-const access to `*sp` still needs your own synchronization. Also, concurrently mutating the *same* `shared_ptr` instance requires `std::atomic<std::shared_ptr>` or atomic free functions.

**82.** `Hard` — **What thread-safety guarantees does the C++ standard library give for containers?**
The standard guarantee: multiple threads can read the same container concurrently; and different threads may access/modify *different* objects/elements concurrently — but concurrent access where at least one is a write to the *same* element or that invalidates iterators/modifies the container requires external synchronization. `const` member functions are treated as reads. There is no built-in locking; you protect shared containers yourself.

**83.** `Easy` — **What is `std::mutex::try_lock` and a use case?**
`try_lock()` attempts to acquire the mutex and returns immediately: `true` if it got the lock, `false` if it's already held. It never blocks. Use it to do optional/opportunistic work, avoid deadlock in back-off schemes, or skip work if the resource is busy (e.g., "update stats if not contended").

**84.** `Hard` — **What is priority inversion?**
Priority inversion occurs when a high-priority thread is blocked waiting on a lock held by a low-priority thread, while a medium-priority thread preempts the low-priority one — so the high-priority thread is indirectly delayed by a lower-priority task. OS mitigations include priority inheritance (temporarily boosting the lock holder's priority). It's a classic real-time systems hazard (famously, Mars Pathfinder).

**85.** `Medium` — **How do exceptions interact with threads?**
An exception that escapes the top-level function of a `std::thread` calls `std::terminate()` — it cannot cross thread boundaries directly. To propagate errors, capture them: `std::async`/`packaged_task`/`promise::set_exception` store the exception in the shared state and rethrow it at `future::get()`. You can also transport exceptions manually via `std::exception_ptr` / `std::current_exception`.

**86.** `Medium` — **What is `std::exception_ptr` and its role in concurrency?**
`std::exception_ptr` is a copyable handle that can capture and transport an exception (via `std::current_exception()`) between threads or contexts, and rethrow it elsewhere with `std::rethrow_exception()`. It's how futures move exceptions from a worker thread to the consumer, and how you can aggregate/forward errors across thread boundaries.

**87.** `Hard` — **What is a memory fence / `std::atomic_thread_fence`?**
A fence imposes ordering constraints on memory operations without being tied to a specific atomic variable. `atomic_thread_fence(memory_order_release)` prevents preceding memory ops from moving after it; the `acquire` fence prevents following ops from moving before it. Fences let you separate the ordering from the atomic access, sometimes reducing the number of ordered atomics, but they're subtle — prefer per-operation orderings unless you have a specific need.

**88.** `Medium` — **What's the difference between blocking and non-blocking synchronization?**
Blocking synchronization (mutexes, condition variables) puts waiting threads to sleep, relying on the OS scheduler; a stalled lock-holder blocks others. Non-blocking synchronization (lock-free/wait-free using atomics/CAS) guarantees system-wide or per-thread progress without suspending threads, so a preempted thread can't block others — at the cost of more complex code and possible retry overhead.

**89.** `Easy` — **How do you get the number of hardware threads available?**
`std::thread::hardware_concurrency()` returns a hint for the number of concurrent threads the hardware supports (e.g., logical cores). It may return 0 if unknown, so treat it as advisory and provide a sensible fallback when sizing thread pools.

```cpp
unsigned n = std::max(1u, std::thread::hardware_concurrency());
```

**90.** `Medium` — **What is oversubscription and why avoid it?**
Oversubscription is running many more runnable threads than hardware cores. It causes excessive context switching, cache thrashing, and scheduling overhead, degrading throughput and latency. Prefer sizing worker pools near `hardware_concurrency()` for CPU-bound work (I/O-bound work can use more) rather than spawning unbounded threads.

**91.** `Medium` — **What is a spinlock and when is it (in)appropriate?**
A spinlock busy-waits in a loop (often via `atomic_flag`/CAS) instead of sleeping. It's appropriate only for *very* short critical sections on multicore systems where the expected wait is shorter than the cost of a context switch, and ideally when the holder won't be preempted. It's inappropriate for long holds, single-core systems, or oversubscribed environments, where it wastes CPU and can cause livelock/priority inversion.

**92.** `Hard` — **How can you reduce lock contention in a hot data structure?**
Techniques include: finer-grained locking (per-bucket/striped locks instead of one big lock), read-mostly optimizations (`shared_mutex`, RCU, copy-on-write), sharding/partitioning data per thread and aggregating, using atomics/lock-free structures for hot counters, shortening critical sections (do work outside the lock), and reducing false sharing via padding. Measure to find the actual bottleneck first.

**93.** `Hard` — **What is a "sequenced-before", "synchronizes-with", and "happens-before" — how do they relate?**
*Sequenced-before* orders evaluations within a single thread. *Synchronizes-with* is the cross-thread relation created by matching release/acquire (or similar) atomic operations. *Happens-before* is (roughly) the transitive closure of sequenced-before and synchronizes-with; it's the relation that ultimately governs visibility and data-race freedom. Establishing synchronizes-with edges is how you extend ordering across threads.

**94.** `Medium` — **How would you implement a simple thread-safe singleton?**
Prefer the Meyers singleton using a function-local static, which C++11 guarantees is initialized exactly once in a thread-safe way:

```cpp
class Config {
public:
    static Config& instance(){ static Config c; return c; }
private:
    Config() = default;
};
```

No explicit lock or `call_once` needed; avoid the fragile hand-rolled double-checked locking.

**95.** `Hard` — **What are read-copy-update (RCU) and hazard pointers, at a high level?**
Both are techniques for safe memory reclamation in lock-free/read-heavy structures. *RCU* lets readers proceed without locks; writers make a new version and defer freeing the old one until all pre-existing readers have finished (a "grace period"). *Hazard pointers* have readers publish the pointers they're using so a reclaiming thread won't free anything still in use. Both solve the "when is it safe to delete?" problem that plagues lock-free code and the ABA problem.

**96.** `Medium` — **Why can returning by value from a threaded task be safer than sharing via reference?**
Returning by value (e.g., through a `future`) transfers a copy/move of the result with a well-defined happens-before at `get()`, eliminating shared mutable state and the associated data-race/lifetime hazards. Sharing via reference/pointer forces you to manage synchronization and object lifetime manually. Value/future-based designs are easier to reason about and compose.

**97.** `Hard` — **What are the pitfalls of `detach()` in real programs?**
Detached threads can't be joined, so you lose the ability to wait for or observe them; they may reference objects (locals, `this`) that are destroyed before the thread finishes, causing UB; they may still be running at program exit (where static destruction races them); and errors/exceptions in them are hard to surface. Prefer `jthread`/joined threads or a managed pool; detach only with airtight lifetime guarantees.

**98.** `Hard` — **How do relaxed atomics still guarantee a single-variable modification order?**
Even with `memory_order_relaxed`, all modifications to a *single* atomic variable occur in one total "modification order" that all threads agree on, and each thread's reads of that variable are consistent with it (you never see the value go "backwards"). What relaxed does *not* provide is ordering between operations on *different* variables or any happens-before for surrounding non-atomic data.

**99.** `Medium` — **What is `std::atomic_ref` (C++20)?**
`std::atomic_ref<T>` provides atomic operations on an existing non-atomic object referenced through it, without making the object itself `atomic`. It lets you apply atomic access to, say, an element of an array or a member for the duration of the ref's lifetime, provided all concurrent access to that object goes through `atomic_ref`s. It requires suitable alignment and no concurrent non-atomic access.

**100.** `Hard` — **Give a checklist for diagnosing and preventing concurrency bugs in C++.**
Prevent: minimize shared mutable state; protect all shared data with the right primitive; use RAII locks (`scoped_lock`); enforce consistent lock ordering; prefer `atomic`/futures over `volatile`/manual signaling; recheck predicates on CV waits; specify `std::launch::async` when concurrency is required; avoid detach without lifetime guarantees. Diagnose: run under ThreadSanitizer (`-fsanitize=thread`) to catch data races, use stress tests and randomized scheduling, add invariant assertions, and reason explicitly about happens-before edges rather than relying on incidental timing.

---

## 5. System Design (LLD + HLD) — 100 Questions

A focused bank covering object-oriented/low-level design in C++ (SOLID, UML, GoF patterns, concurrency patterns, LLD prompts) and high-level scalability fundamentals (CAP, caching, sharding, replication, load balancing, rate limiting, and estimation) for SDE-II interviews.

**1.** `Easy` — **What is the Single Responsibility Principle (SRP)?**
A class should have exactly one reason to change, i.e. one responsibility/actor it serves. Mixing concerns (e.g. business logic + persistence + formatting) creates fragile classes where an unrelated change breaks other behavior. SRP improves cohesion and makes code easier to test and reuse. In practice, split a `Report` class into `ReportCalculator`, `ReportFormatter`, and `ReportRepository`. The heuristic: if you struggle to name a class without "and", it likely violates SRP.

**2.** `Easy` — **What are the typical steps of a low-level/object-oriented design (OOD) process?**
(1) Clarify requirements and scope (functional + non-functional). (2) Identify actors and use cases. (3) Extract nouns → candidate classes/entities, verbs → methods/interactions. (4) Define class attributes, relationships (association/aggregation/composition/inheritance), and interfaces. (5) Apply SOLID and relevant design patterns. (6) Sketch UML class + sequence diagrams. (7) Handle edge cases, concurrency, and extensibility. (8) Iterate. Always state assumptions explicitly and prefer interfaces over concrete types at boundaries.

**3.** `Easy` — **What is the Open/Closed Principle (OCP)?**
Software entities should be open for extension but closed for modification. You add new behavior by adding new code (new subclasses/strategies) rather than editing existing, tested code. Typically achieved via polymorphism/abstractions: e.g. a `Shape` interface with `area()` lets you add `Triangle` without touching `AreaCalculator`. It reduces regression risk and localizes change.

**4.** `Medium` — **Explain the Liskov Substitution Principle (LSP) with a violation example.**
Subtypes must be substitutable for their base types without altering correctness. A subclass must not strengthen preconditions or weaken postconditions. Classic violation: `Square` extends `Rectangle` but overriding `setWidth`/`setHeight` to keep sides equal breaks code that assumes independent width/height. Fix by not modeling that "is-a" (prefer composition or a common `Shape` abstraction). Signs of violation: overrides that throw `NotSupported`, type checks (`dynamic_cast`) before use, or ignored parameters.

**5.** `Easy` — **What is the Interface Segregation Principle (ISP)?**
Clients should not be forced to depend on methods they do not use. Prefer many small, role-specific interfaces over one "fat" interface. Example: instead of a giant `IMachine { print(); scan(); fax(); }`, split into `IPrinter`, `IScanner`, `IFax` so a simple printer need not implement `scan`/`fax`. In C++ this maps to small abstract base classes composed as needed.

**6.** `Medium` — **What is the Dependency Inversion Principle (DIP)?**
High-level modules should not depend on low-level modules; both should depend on abstractions. Abstractions should not depend on details; details depend on abstractions. Concretely, a `OrderService` depends on an `IPaymentGateway` interface, and a `StripeGateway` implements it — the concrete is injected. This decouples policy from mechanism and enables testing with mocks. DIP is the principle; dependency injection is a technique to satisfy it.

**7.** `Easy` — **Describe UML class relationships: association, aggregation, and composition.**
Association is a general "uses/knows" link between classes (plain line). Aggregation is a "has-a" whole/part where parts can outlive the whole (hollow diamond) — e.g. a `Team` aggregates `Player`s. Composition is a stronger whole/part where the part's lifetime is owned by the whole (filled diamond) — e.g. a `House` composes `Room`s; destroy the house, rooms go too. In C++, composition often means a member by value or `unique_ptr`; aggregation a non-owning pointer/reference.

**8.** `Easy` — **In UML, what is the difference between generalization (inheritance) and realization?**
Generalization is an "is-a" relationship between a subclass and a superclass, drawn as a solid line with a hollow triangle arrowhead pointing to the parent. Realization is when a class implements an interface, drawn as a dashed line with a hollow triangle arrowhead. In C++, generalization is inheriting a concrete/abstract base; realization is inheriting a pure-virtual (interface) class and implementing its methods.

**9.** `Easy` — **What is the difference between association and dependency in UML?**
An association is a structural, longer-lived relationship — one object holds a reference/pointer to another as a field (a member). A dependency is a weaker, transient "uses" relationship (dashed arrow) — e.g. a method takes another type as a parameter or returns it, without storing it. Rule of thumb: field = association, method parameter/local = dependency.

**10.** `Easy` — **Define coupling and cohesion, and what you want for each.**
Coupling measures how much one module depends on others; cohesion measures how focused a single module is on one task. Good design aims for low (loose) coupling and high cohesion. Loose coupling (via interfaces, DI, events) lets modules change independently; high cohesion keeps related logic together, improving readability and reuse. Tight coupling + low cohesion produce brittle "spaghetti" designs.

**11.** `Medium` — **Why prefer composition over inheritance?**
Inheritance creates tight, compile-time coupling to a base's implementation and can violate encapsulation (fragile base class problem) and LSP. Composition assembles behavior from parts at runtime, is more flexible (swap strategies), avoids deep hierarchies and the diamond problem, and models "has-a"/"uses-a" relationships accurately. Use inheritance only for genuine "is-a" with substitutability; otherwise delegate to member objects (e.g. Strategy/Decorator instead of subclassing).

**12.** `Easy` — **What is a design pattern, and what are the three GoF categories?**
A design pattern is a reusable, named solution to a recurring design problem in a given context — not code to copy, but a template. The Gang of Four categorize 23 patterns into: Creational (object creation — Singleton, Factory, Builder, Prototype, Abstract Factory), Structural (composition of classes/objects — Adapter, Decorator, Facade, Proxy, Composite, Bridge, Flyweight), and Behavioral (object interaction/responsibility — Observer, Strategy, Command, State, Iterator, Template Method, Visitor, Chain of Responsibility, Mediator, Memento).

**13.** `Easy` — **What is the Singleton pattern and when is it appropriate?**
Singleton ensures a class has exactly one instance and provides a global access point to it. Appropriate for genuinely single resources: a logger, configuration registry, or connection/thread pool. It centralizes shared state but is easily overused as a disguised global — harming testability and coupling. Prefer dependency injection of a single instance where possible.

**14.** `Medium` — **How do you implement a thread-safe Singleton in modern C++ (Meyers Singleton)?**
Use a function-local `static`; the C++11 standard guarantees its initialization is thread-safe (exactly once) and it is lazily created on first use, destroyed at program exit:

```cpp
class Config {
public:
    static Config& instance() {
        static Config inst;   // thread-safe, lazy, C++11 guaranteed
        return inst;
    }
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
private:
    Config() = default;
};
```

This avoids manual `std::mutex`/double-checked locking and their subtle bugs.

**15.** `Medium` — **What are the drawbacks of the Singleton pattern?**
It introduces hidden global state, creating tight coupling and making unit testing hard (cannot easily substitute a mock; state leaks across tests). It can hide dependencies (callers reach in globally instead of declaring them), complicate concurrency, and cause non-deterministic destruction order across translation units ("static init order fiasco"). Often better modeled as a single instance passed via DI so lifetime and substitution are explicit.

**16.** `Medium` — **Explain the Factory Method pattern.**
Factory Method defines an interface for creating an object but lets subclasses decide which concrete class to instantiate, deferring instantiation to a virtual "factory" method. It decouples client code from concrete types and honors OCP.

```cpp
struct Button { virtual void render() = 0; virtual ~Button() = default; };
struct Dialog {
    virtual std::unique_ptr<Button> createButton() = 0;   // factory method
    void render() { auto b = createButton(); b->render(); }
    virtual ~Dialog() = default;
};
struct WinDialog : Dialog { std::unique_ptr<Button> createButton() override; };
```

**17.** `Hard` — **Explain the Abstract Factory pattern and contrast it with Factory Method.**
Abstract Factory provides an interface for creating families of related objects without specifying concrete classes, ensuring products are used together consistently (e.g. a `WinFactory` produces matching `WinButton` + `WinCheckbox`; a `MacFactory` produces the Mac variants). Factory Method uses inheritance and one product per method; Abstract Factory uses object composition and groups multiple related factory methods behind one interface.

```cpp
struct GUIFactory {
    virtual std::unique_ptr<Button> button() = 0;
    virtual std::unique_ptr<Checkbox> checkbox() = 0;
    virtual ~GUIFactory() = default;
};
```

**18.** `Medium` — **When and how do you use the Builder pattern?**
Builder separates construction of a complex object from its representation, letting you build step by step and produce different representations with the same process. Use it when an object has many optional parameters or invariants (avoids telescoping constructors) and when construction is multi-step.

```cpp
class Pizza { /* ... */ };
class PizzaBuilder {
    Pizza p;
public:
    PizzaBuilder& size(int s)      { /*...*/ return *this; }
    PizzaBuilder& cheese(bool c)   { /*...*/ return *this; }
    Pizza build()                  { return std::move(p); }
};
// auto pz = PizzaBuilder{}.size(12).cheese(true).build();
```

**19.** `Medium` — **What is the Prototype pattern?**
Prototype creates new objects by cloning an existing instance (the prototype) rather than instantiating a class directly. Useful when construction is expensive, the concrete type is known only at runtime, or you want to copy configured state. In C++ it's typically a virtual `clone()` returning a smart pointer.

```cpp
struct Shape {
    virtual std::unique_ptr<Shape> clone() const = 0;
    virtual ~Shape() = default;
};
struct Circle : Shape {
    std::unique_ptr<Shape> clone() const override { return std::make_unique<Circle>(*this); }
};
```

**20.** `Medium` — **How do Factory, Abstract Factory, and Builder differ?**
Factory Method: creates one product, subclass chooses concrete type, single step. Abstract Factory: creates families of related products behind one interface, guaranteeing compatibility. Builder: constructs one complex product incrementally over many steps, ideal for many optional fields/invariants and to produce varying representations. Rule of thumb: use Factory to hide "which class"; Abstract Factory to hide "which family"; Builder to manage "how to assemble".

**21.** `Medium` — **Explain the Adapter pattern.**
Adapter converts the interface of a class into another interface clients expect, letting incompatible interfaces work together (a "wrapper"). Common when integrating a third-party/legacy class. Object adapter (preferred in C++) holds an instance of the adaptee and delegates:

```cpp
struct Target { virtual double request() = 0; virtual ~Target() = default; };
struct LegacyTemp { double celsius() { return 25.0; } };
struct TempAdapter : Target {
    LegacyTemp* legacy;
    double request() override { return legacy->celsius() * 9.0/5.0 + 32; }
};
```

**22.** `Medium` — **Explain the Decorator pattern.**
Decorator attaches additional responsibilities to an object dynamically by wrapping it in objects that share the same interface, providing a flexible alternative to subclassing for extending behavior. Each decorator holds a component and adds behavior before/after delegating.

```cpp
struct DataSource { virtual void write(std::string) = 0; virtual ~DataSource() = default; };
struct EncryptDecorator : DataSource {
    std::unique_ptr<DataSource> inner;
    void write(std::string d) override { inner->write(encrypt(d)); }
};
```

Enables stacking (e.g. encrypt + compress) without a class explosion.

**23.** `Easy` — **What is the Facade pattern?**
Facade provides a simplified, unified high-level interface to a complex subsystem, hiding its internal classes and interactions. It reduces coupling between clients and the subsystem and gives a convenient entry point (e.g. a `Compiler` facade over lexer/parser/optimizer/codegen). Clients can still bypass it for advanced use.

**24.** `Medium` — **Explain the Proxy pattern and its variants.**
Proxy provides a surrogate/placeholder controlling access to another object, sharing its interface. Variants: virtual proxy (lazy-load an expensive object), protection proxy (access control), remote proxy (represent an object in another address space/RPC stub), and smart proxy/reference (extra bookkeeping — `std::shared_ptr` is proxy-like). The proxy forwards to the real subject, optionally adding logic before/after.

**25.** `Medium` — **Explain the Composite pattern.**
Composite composes objects into tree structures to represent part-whole hierarchies, letting clients treat individual objects (leaves) and compositions (nodes) uniformly through a common interface. Classic for file systems, UI widgets, graphics.

```cpp
struct Node { virtual int size() const = 0; virtual ~Node() = default; };
struct File : Node { int size() const override { return bytes; } int bytes; };
struct Dir  : Node {
    std::vector<std::unique_ptr<Node>> children;
    int size() const override { int s=0; for (auto& c: children) s+=c->size(); return s; }
};
```

**26.** `Hard` — **Explain the Bridge pattern.**
Bridge decouples an abstraction from its implementation so the two can vary independently, replacing an exploding inheritance matrix with composition. You split into two hierarchies — the abstraction (holds a pointer to an implementor) and the implementor — and bridge them at runtime. Example: `Shape` (abstraction) with a `Renderer` (implementor: OpenGL/DirectX). Without Bridge you'd need `OpenGLCircle`, `DirectXCircle`, etc.; with it you compose any `Shape` × any `Renderer` (m + n classes instead of m × n).

**27.** `Hard` — **Explain the Flyweight pattern.**
Flyweight minimizes memory by sharing common (intrinsic) state across many fine-grained objects, passing per-instance (extrinsic) state as parameters. Classic in text editors (share glyph objects per character) or game entities (share mesh/texture). A factory caches and returns shared flyweights.

```cpp
struct Glyph { char ch; Font font; };  // intrinsic, shared
// extrinsic (position, color) passed at draw time
Glyph& getGlyph(char c);  // returns cached shared instance
```

Trade-off: complexity and indirection for large memory savings.

**28.** `Hard` — **How does Bridge differ from Adapter?**
Intent and timing differ. Adapter is applied after the fact to make two existing, incompatible interfaces work together (it changes an interface you don't control). Bridge is designed up front to let an abstraction and its implementation evolve independently (it separates interfaces you do control). Adapter wraps one existing class; Bridge structures two parallel hierarchies linked by composition.

**29.** `Medium` — **How does Decorator differ from Proxy?**
Both wrap an object with the same interface, but intent differs. Decorator adds/enhances behavior and is meant to be stacked dynamically by the client. Proxy controls access to the subject (lazy creation, security, remoting, caching) and typically manages the subject's lifecycle, often transparently, without the client choosing to add behavior. Decorator = "add responsibilities"; Proxy = "control access".

**30.** `Medium` — **Explain the Observer pattern.**
Observer defines a one-to-many dependency so that when a subject changes state, all registered observers are notified automatically — the basis of event/pub-sub systems and MVC. Subject maintains a list of observers and calls their update method on change.

```cpp
struct Observer { virtual void update(int v) = 0; virtual ~Observer() = default; };
struct Subject {
    std::vector<Observer*> obs;
    void attach(Observer* o){ obs.push_back(o); }
    void notify(int v){ for (auto* o: obs) o->update(v); }
};
```

Beware dangling observers and notification ordering.

**31.** `Medium` — **Explain the Strategy pattern.**
Strategy defines a family of interchangeable algorithms behind a common interface and lets the algorithm vary independently of clients that use it, selectable at runtime. It replaces conditional logic (`if type == ...`) with polymorphism and honors OCP.

```cpp
struct SortStrategy { virtual void sort(std::vector<int>&) = 0; virtual ~SortStrategy()=default; };
struct QuickSort : SortStrategy { void sort(std::vector<int>&) override; };
class Sorter { std::unique_ptr<SortStrategy> s; public: void run(std::vector<int>& v){ s->sort(v); } };
```

In modern C++, `std::function` can serve as a lightweight strategy.

**32.** `Medium` — **Explain the Command pattern.**
Command encapsulates a request as an object, decoupling the invoker from the receiver and enabling queuing, logging, undo/redo, and macro commands. Each command exposes `execute()` (and often `undo()`).

```cpp
struct Command { virtual void execute() = 0; virtual void undo() = 0; virtual ~Command()=default; };
struct Light { void on(); void off(); };
struct LightOnCmd : Command { Light* l; void execute() override { l->on(); } void undo() override { l->off(); } };
```

An invoker stores a history stack to support undo.

**33.** `Hard` — **Explain the State pattern.**
State lets an object alter its behavior when its internal state changes, so it appears to change class. You encapsulate each state as a class implementing a common interface, and the context delegates to the current state, which can transition the context to another state. It removes large `switch(state)` blocks.

```cpp
struct State { virtual void insertCoin(class Machine&) = 0; virtual ~State()=default; };
class Machine {
    std::unique_ptr<State> state;
public:
    void setState(std::unique_ptr<State> s){ state = std::move(s); }
    void insertCoin(){ state->insertCoin(*this); }
};
```

**34.** `Easy` — **What is the Iterator pattern?**
Iterator provides a way to access elements of an aggregate sequentially without exposing its underlying representation. It separates traversal from the container, allowing multiple simultaneous traversals and uniform iteration over different structures. The C++ STL embodies this: containers expose `begin()`/`end()` iterators, and range-based `for` and `<algorithm>` work generically over them.

**35.** `Medium` — **What is the Template Method pattern?**
Template Method defines the skeleton of an algorithm in a base-class method, deferring specific steps to subclasses via overridable (often pure-virtual) hooks, so subclasses customize parts without changing the overall structure. It captures the invariant flow once and enforces the "Hollywood Principle" (don't call us, we'll call you).

```cpp
struct Report {
    void generate(){ fetch(); format(); send(); }   // template method (invariant)
protected:
    virtual void fetch() = 0;
    virtual void format() = 0;
    void send(){ /* common */ }
    virtual ~Report()=default;
};
```

**36.** `Hard` — **Explain the Visitor pattern and when to use it.**
Visitor lets you add new operations to an object structure without modifying its element classes, by moving the operation into a visitor object and using double dispatch (`element->accept(visitor)` calls `visitor->visit(concreteElement)`). Use it when you have a stable class hierarchy but frequently add new operations (e.g. AST traversal: type-check, pretty-print, optimize). Trade-off: adding a new element type forces changes to every visitor, so it favors stable structures with changing operations.

```cpp
struct Circle; struct Square;
struct Visitor { virtual void visit(Circle&)=0; virtual void visit(Square&)=0; };
struct Shape { virtual void accept(Visitor&)=0; virtual ~Shape()=default; };
```

**37.** `Medium` — **Explain the Chain of Responsibility pattern.**
Chain of Responsibility passes a request along a chain of handlers; each handler decides to process it or forward it to the next, decoupling sender from receiver. Great for middleware pipelines, logging levels, event bubbling, and approval workflows.

```cpp
struct Handler {
    Handler* next = nullptr;
    virtual bool handle(Request& r){ return next ? next->handle(r) : false; }
    virtual ~Handler()=default;
};
```

You can dynamically compose/reorder handlers.

**38.** `Medium` — **Explain the Mediator pattern.**
Mediator encapsulates how a set of objects interact, so they refer to a central mediator instead of each other, reducing many-to-many coupling to many-to-one. Colleagues notify the mediator, which coordinates responses. Classic for UI dialogs (widgets coordinate via a controller) or chat rooms (users message via the room). Trade-off: the mediator can become a "god object" if overloaded.

**39.** `Medium` — **Explain the Memento pattern.**
Memento captures and externalizes an object's internal state so it can be restored later, without violating encapsulation. The originator creates a memento (opaque snapshot), a caretaker stores it, and later the originator restores from it. Basis of undo/redo and checkpoints. The memento exposes state only to its originator (in C++ often via `friend` or a nested private type).

**40.** `Hard` — **How do the State and Strategy patterns differ despite identical structure?**
Both delegate to a swappable object behind an interface, but intent differs. Strategy represents interchangeable algorithms chosen (usually by the client) and typically independent of each other; the context isn't aware of transitions. State represents the object's lifecycle: states are aware of and trigger transitions to other states, and the behavior changes as the object moves through states internally. Strategy = "how to do it"; State = "what state I'm in (and where I go next)".

**41.** `Medium` — **How does the Observer pattern relate to publish/subscribe?**
Observer is the OOD-level, in-process version: the subject holds direct references to observers and calls them synchronously. Publish/subscribe generalizes it with a broker/message channel and topics, decoupling publishers and subscribers who don't know each other and often communicating asynchronously across processes/machines (e.g. Kafka, Redis pub/sub). Pub/sub adds delivery guarantees, buffering, and scalability that plain Observer lacks.

**42.** `Medium` — **Describe the thread pool concurrency pattern.**
A thread pool maintains a fixed set of worker threads that pull tasks from a shared, thread-safe queue, amortizing thread-creation cost and bounding concurrency to avoid oversubscription. Clients submit tasks (often returning futures); workers loop: dequeue, execute, repeat. Sizing: CPU-bound ≈ number of cores; I/O-bound can be higher. Key concerns: graceful shutdown, exception handling in tasks, and avoiding deadlock from tasks that submit-and-wait on the same pool.

**43.** `Medium` — **Describe the producer-consumer pattern and how to implement it in C++.**
Producers generate items into a shared bounded buffer/queue; consumers remove and process them, decoupling their rates. Synchronize with a mutex and condition variables (not-empty / not-full):

```cpp
std::mutex m; std::condition_variable cv; std::queue<int> q; const size_t CAP=100;
void produce(int x){
    std::unique_lock lk(m);
    cv.wait(lk, [&]{ return q.size() < CAP; });
    q.push(x); cv.notify_all();
}
```

A bounded buffer applies backpressure so fast producers don't exhaust memory.

**44.** `Hard` — **Explain the Active Object pattern.**
Active Object decouples method invocation from execution by giving an object its own thread of control: client calls are turned into request objects placed on a queue, and a scheduler running in the object's own thread dequeues and executes them, returning results via futures/callbacks. It serializes access to the object's state (no locks needed inside), keeps callers non-blocking, and is the conceptual basis of the actor model. Components: proxy, method request, activation queue, scheduler, servant, future.

**45.** `Medium` — **What is the Monitor pattern?**
A monitor encapsulates shared state together with the synchronization that protects it, so that only one thread executes any of its methods at a time (mutual exclusion) and threads coordinate via condition variables. It puts locking inside the object rather than relying on every caller to lock correctly. In C++ you implement it by holding a `std::mutex` as a member and locking it at the start of each public method, with `std::condition_variable` for waiting/signaling.

**46.** `Hard` — **Explain the Reactor pattern.**
Reactor handles concurrent service requests with a single-threaded (or few-threaded) event loop: a synchronous event demultiplexer (e.g. `epoll`/`kqueue`/`select`) waits on many I/O handles and dispatches ready events to registered handlers (callbacks). It enables high-concurrency I/O without a thread per connection (avoids context-switch/memory overhead). Used by Nginx, Node.js, Redis, and libuv/Netty. Handlers must be non-blocking to keep the loop responsive.

**47.** `Hard` — **How does the Proactor pattern differ from the Reactor?**
Reactor is readiness-based: the demultiplexer tells you a handle is ready, then your handler performs the (non-blocking) I/O. Proactor is completion-based: you initiate an asynchronous I/O operation and the OS performs it, notifying a completion handler when the data transfer is already done (e.g. Windows IOCP, Linux io_uring). Proactor offloads the actual I/O to the OS/kernel and suits platforms with true async I/O; Reactor is simpler and portable via `select`/`epoll`.

**48.** `Medium` — **How does RAII shape good C++ design?**
RAII (Resource Acquisition Is Initialization) ties a resource's lifetime to an object's scope: acquire in the constructor, release in the destructor. This makes resource management deterministic and exception-safe (no leaks on early return/throw) and eliminates manual cleanup. It underpins smart pointers (`unique_ptr`/`shared_ptr`), `std::lock_guard`, file/stream wrappers, and the general design guidance to model every resource (memory, locks, sockets, transactions) as an owning object.

**49.** `Hard` — **What is the PIMPL idiom and why use it?**
PIMPL ("pointer to implementation") hides a class's private data/members behind an opaque pointer to a forward-declared implementation struct defined in the .cpp. Benefits: breaks compilation dependencies (changing private members doesn't force recompiles of clients), gives a stable ABI, and shortens build times.

```cpp
// widget.h
class Widget { public: Widget(); ~Widget(); void draw();
private: struct Impl; std::unique_ptr<Impl> pImpl; };
```

Costs: an extra heap allocation and indirection, and you must define the destructor where `Impl` is complete.

**50.** `Hard` — **What is CRTP and how does it enable static polymorphism?**
The Curiously Recurring Template Pattern has a base class templated on its derived type: `struct Base<Derived>`. The base can call `static_cast<Derived*>(this)->impl()` to dispatch to the derived implementation at compile time — polymorphism with no virtual-call overhead and enabling inlining.

```cpp
template <class D> struct Shape {
    double area() const { return static_cast<const D&>(*this).area_impl(); }
};
struct Circle : Shape<Circle> { double r; double area_impl() const { return 3.14159*r*r; } };
```

Used for mixins, `enable_shared_from_this`, and expression templates. Trade-off: no runtime heterogeneity (can't store in one container of a common base).

**51.** `Medium` — **What is dependency injection and what forms does it take?**
Dependency injection supplies a class's dependencies from outside rather than having it construct them, satisfying DIP and improving testability (inject mocks) and flexibility (swap implementations). Forms: constructor injection (preferred — dependencies are explicit and the object is fully formed), setter/property injection (optional/mutable deps), and interface/method injection. In C++ it's usually done by passing interface pointers/references (often `unique_ptr`/`shared_ptr`) into constructors, sometimes via a factory or DI container.

**52.** `Medium` — **Design an LRU cache: interface and approach.**
Support `get(key)` and `put(key,value)` in O(1) with eviction of the least-recently-used item at capacity. Use a hash map from key → list-iterator plus a doubly linked list ordering items by recency (front = most recent). On access/insert, move the node to the front; on overflow, evict the back and erase from the map.

```cpp
class LRUCache {
    size_t cap;
    std::list<std::pair<int,int>> items;                 // front = MRU
    std::unordered_map<int, std::list<std::pair<int,int>>::iterator> idx;
public:
    explicit LRUCache(size_t c): cap(c) {}
    int get(int key);
    void put(int key, int value);
};
```

`std::list::splice` moves a node to front in O(1).

**53.** `Hard` — **How would you design an LFU cache in O(1)?**
LFU evicts the least-frequently-used item (ties broken by recency). Maintain: a map key → (value, freq, node-iterator); a map freq → doubly linked list of keys at that frequency (ordered by recency); and a `minFreq` tracker. On access, move the key from its freq list to freq+1's list; if the old list empties and equalled `minFreq`, increment `minFreq`. On insert at capacity, evict the LRU key from the `minFreq` list. All operations are O(1) using hash maps + linked lists. It's more complex than LRU and adapts to long-term popularity rather than recency.

**54.** `Hard` — **Design a parking lot system (LLD outline).**
Requirements: multiple levels, spot types (compact/large/handicapped/motorcycle), assign nearest suitable spot, ticketing, and fee calculation. Core classes:

```cpp
enum class SpotType { Motorcycle, Compact, Large };
struct Vehicle { std::string plate; virtual SpotType fits() const = 0; virtual ~Vehicle()=default; };
struct ParkingSpot { int id; SpotType type; bool free=true; Vehicle* v=nullptr; };
struct Level { int floor; std::vector<ParkingSpot> spots; ParkingSpot* findSpot(SpotType); };
struct Ticket { std::string id; int spotId; std::time_t entry; };
class ParkingLot {
    std::vector<Level> levels;
public:
    std::optional<Ticket> park(Vehicle&);
    double unpark(const Ticket&);   // computes fee
};
```

Apply Strategy for pricing, and consider concurrency (lock per level) for real deployments.

**55.** `Hard` — **Design an elevator control system (LLD outline).**
Requirements: multiple elevators, external (floor up/down) and internal (destination) requests, a dispatch algorithm, and directional scheduling (SCAN/LOOK to avoid starvation). Core classes: `Elevator` (current floor, direction, state, sorted request set), `Request` (source floor, direction/destination), `ElevatorController`/`Dispatcher` (selects the best elevator per request — e.g. nearest idle or same-direction en-route), and `Building`/`FloorPanel`. Use the State pattern for elevator states (Idle/MovingUp/MovingDown/DoorsOpen) and a scheduling Strategy so dispatch policy is swappable. Elevators serve requests in the current direction first, then reverse (LOOK), keeping response fair and efficient.

**56.** `Medium` — **Design a single-node rate limiter (LLD).**
Expose `bool allow(clientId)` returning whether a request is permitted. Model with the Strategy pattern so the algorithm (token bucket, leaky bucket, sliding window) is swappable, and keep per-client state in a hash map. Token bucket example:

```cpp
struct TokenBucket {
    double capacity, tokens, refillPerSec;
    std::chrono::steady_clock::time_point last;
    bool allow(double now) {
        tokens = std::min(capacity, tokens + (now - t(last)) * refillPerSec);
        if (tokens >= 1) { tokens -= 1; return true; }
        return false;
    }
};
```

Guard shared state with a mutex; for distributed limiting, back it with Redis + atomic Lua scripts.

**57.** `Medium` — **Design a logging framework (LLD).**
Requirements: levels (DEBUG/INFO/WARN/ERROR), multiple sinks (console/file/network), formatting, and thread safety. Design: a `Logger` with a level filter and a list of `LogSink` (Strategy) implementations; a `Formatter` for layout; optionally async logging via a producer-consumer queue so logging doesn't block callers.

```cpp
enum class Level { Debug, Info, Warn, Error };
struct LogSink { virtual void write(Level, std::string_view) = 0; virtual ~LogSink()=default; };
class Logger {
    Level threshold = Level::Info;
    std::vector<std::unique_ptr<LogSink>> sinks;
public:
    void log(Level lvl, std::string_view msg);   // filter, format, fan-out (locked)
};
```

Chain of Responsibility can route by level; a Singleton/global provides one shared logger.

**58.** `Hard` — **Design a vending machine (LLD).**
Model behavior with the State pattern: states are `Idle`, `HasMoney`, `Dispensing`, `OutOfStock`. The `VendingMachine` context delegates events (`insertCoin`, `selectProduct`, `dispense`, `refund`) to the current state, which validates and transitions.

```cpp
struct State {
    virtual void insertCoin(class VM&, int) = 0;
    virtual void select(class VM&, int code) = 0;
    virtual ~State()=default;
};
class VM {
    std::unique_ptr<State> state;
    std::unordered_map<int,int> inventory;   // code -> qty
    int balance = 0;
public:
    void setState(std::unique_ptr<State> s){ state = std::move(s); }
    // delegates to state->...
};
```

Add inventory management, change/refund calculation, and thread safety if concurrent.

**59.** `Easy` — **Design a deck of cards (LLD).**
Model `Suit` and `Rank` as enums, a `Card` holding both, and a `Deck` owning 52 cards with `shuffle()` and `deal()`.

```cpp
enum class Suit { Hearts, Diamonds, Clubs, Spades };
enum class Rank { Two=2, /* ... */ Ace=14 };
struct Card { Suit suit; Rank rank; };
class Deck {
    std::vector<Card> cards; size_t top = 0;
public:
    Deck();                              // fill 52
    void shuffle();                      // std::shuffle with mt19937
    std::optional<Card> deal();          // returns cards[top++]
};
```

Extend with `Hand`, `Player`, and game-specific rules.

**60.** `Hard` — **Design a chess game (LLD).**
Core entities: `Board` (8×8 of `Cell`), abstract `Piece` with a virtual `bool isValidMove(Board&, Cell from, Cell to)` (each piece — Pawn/Rook/Knight/Bishop/Queen/King — overrides its movement rules, a Strategy-like polymorphism), `Player`, `Move` (Command pattern to support undo/redo and move history), and a `Game` controller managing turns, check/checkmate/stalemate detection, and game state.

```cpp
enum class Color { White, Black };
struct Cell { int row, col; class Piece* piece=nullptr; };
struct Piece { Color color; virtual bool isValidMove(class Board&, Cell, Cell) = 0; virtual ~Piece()=default; };
class Game { /* board, players, turn, status; playMove(); */ };
```

Special rules (castling, en passant, promotion) live in the piece/game logic.

**61.** `Easy` — **Design tic-tac-toe (LLD).**
Entities: `Board` (3×3 grid of an enum cell state), `Player` (mark X/O), and a `Game` controller alternating turns and validating moves. After each move check win conditions (rows, columns, diagonals) and detect a draw when the board fills. Keep the board/state model separate from I/O so it's testable, and generalize the win check to an N×N board with a configurable win length for extensibility.

**62.** `Medium` — **Compare write-through, write-back, and write-around caching.**
Write-through: writes go to cache and backing store synchronously — strong consistency, simple, but higher write latency. Write-back (write-behind): writes go to cache and are flushed to store asynchronously later — low write latency and coalescing, but risk of data loss on crash and added complexity (dirty tracking). Write-around: writes bypass the cache and go straight to store; the cache is populated only on reads — avoids cache churn from write-heavy, rarely-read data at the cost of a read miss after write. Choose based on read/write mix and durability needs.

**63.** `Medium` — **What are common cache eviction policies and their trade-offs?**
LRU (evict least recently used) — good temporal-locality default, cheap with hash + linked list. LFU (least frequently used) — favors long-term popularity but can keep stale hot items and is costlier. FIFO — simple but ignores usage. Random — trivial and surprisingly decent under pressure. TTL/time-based — bounds staleness. MRU — niche (some scan patterns). Advanced adaptive policies (ARC, W-TinyLFU) blend recency and frequency for higher hit rates. Pick per access pattern and overhead budget.

**64.** `Medium` — **When would you choose LRU vs LFU?**
Use LRU when access patterns are recency-driven and shift over time (recently used items are likely to be reused soon) — e.g. user sessions, sliding working sets; it adapts quickly to changing hot sets. Use LFU when popularity is stable and some items are persistently hot regardless of recency (e.g. a few viral videos) — it protects long-term favorites from being evicted by a burst of one-off accesses. LRU is simpler; LFU needs frequency tracking and aging to avoid cache pollution by once-popular items.

**65.** `Medium` — **State and explain the CAP theorem.**
In a distributed data store, during a network Partition you can guarantee at most one of Consistency (every read sees the latest write) or Availability (every request gets a non-error response) — not both. When no partition exists you can have both. So systems choose CP (reject/blocking during partitions to stay consistent — e.g. HBase, ZooKeeper) or AP (stay available, serve possibly stale data — e.g. Cassandra, DynamoDB). CAP is about behavior under partition, which is unavoidable in real networks.

**66.** `Hard` — **Explain consistency models from strong to eventual.**
Strong/linearizable: reads always reflect the most recent write as if there were a single copy — simplest to reason about, highest latency/coordination. Sequential consistency: operations appear in some global order consistent with each process's order. Causal consistency: causally related operations are seen in order by all, concurrent ones may differ. Read-your-writes / monotonic-reads / monotonic-writes: session guarantees offering partial ordering. Eventual consistency: replicas converge if writes stop, but reads may be stale meanwhile — highest availability/lowest latency. Stronger models cost more coordination; choose the weakest model your correctness allows.

**67.** `Hard` — **What is PACELC and how does it extend CAP?**
PACELC states: if there is a Partition (P), trade off between Availability and Consistency (A/C); Else (E), during normal operation, trade off between Latency and Consistency (L/C). It captures what CAP omits — even without partitions, consistency has a latency cost (synchronous replication/quorum). Examples: Dynamo/Cassandra are PA/EL (favor availability and low latency over consistency); fully consistent stores like VoltDB or default Spanner lean PC/EC (favor consistency at the cost of availability/latency).

**68.** `Medium` — **Contrast ACID and BASE.**
ACID (Atomicity, Consistency, Isolation, Durability) is the transactional guarantee model of relational databases — strong consistency and reliability, favoring correctness. BASE (Basically Available, Soft state, Eventual consistency) is the philosophy of many NoSQL/distributed systems — prioritize availability and scale, accept temporary inconsistency that converges over time. ACID suits money/inventory where correctness is non-negotiable; BASE suits high-scale, high-availability workloads (feeds, analytics) tolerant of eventual convergence.

**69.** `Easy` — **What is load balancing and why is it needed?**
Load balancing distributes incoming requests across multiple backend servers to improve throughput, reduce latency, avoid overloading any single node, and provide high availability (route around failed nodes via health checks). It enables horizontal scaling and can also perform SSL termination and sticky sessions. Load balancers themselves must be made redundant (active-passive/active-active) to avoid being a single point of failure.

**70.** `Medium` — **Describe common load-balancing algorithms.**
Round robin: cycle through servers evenly — simple, ignores load/capacity. Weighted round robin: bias toward higher-capacity servers. Least connections: send to the server with fewest active connections — good for long-lived/variable requests. Least response time: factor in latency. IP/consistent hash: map a client/key to a specific server for session affinity or cache locality. Random (with two choices): pick two, choose the less loaded — cheap and near-optimal. Choose based on request duration variance and stickiness needs.

**71.** `Medium` — **What is the difference between L4 and L7 load balancing?**
L4 (transport-layer) balancing routes based on IP/port/TCP-UDP without inspecting payload — very fast, protocol-agnostic, but can't make content-based decisions. L7 (application-layer) balancing understands HTTP/gRPC and can route by URL path, headers, cookies, or method; it enables path-based routing, sticky sessions, TLS termination, and request rewriting, at higher CPU cost. Modern systems often combine both (L4 for raw distribution, L7 for smart routing).

**72.** `Medium` — **What is sharding/partitioning and why do it?**
Sharding splits a dataset horizontally across multiple nodes so each holds a subset, enabling storage and throughput to scale beyond one machine and reducing per-node load and index size. A shard/partition key determines placement. Benefits: horizontal scalability, parallelism, smaller working sets. Costs: cross-shard queries/joins and transactions become hard, rebalancing is complex, and a bad key causes hotspots. Choose a key with high cardinality and even access distribution.

**73.** `Medium` — **Compare range-based, hash-based, and geo/directory partitioning.**
Range-based: contiguous key ranges per shard — efficient range scans but prone to hotspots (e.g. sequential/timestamp keys pile on one shard). Hash-based: hash the key to a shard — even distribution and no hotspots, but loses range-scan efficiency and rebalancing shifts keys (mitigated by consistent hashing). Directory/lookup-based: a lookup service maps keys→shards — flexible placement and easy rebalancing, but the directory is an extra dependency and potential bottleneck/SPOF. Geo-partitioning places data near users for latency/compliance.

**74.** `Hard` — **Explain consistent hashing and why it helps.**
Consistent hashing maps both servers and keys onto a hash ring; a key is owned by the next server clockwise. When a node is added/removed, only the keys in its arc move (≈ K/N keys) instead of nearly all keys remapping as with `hash(key) % N`. This minimizes reshuffling on scaling and node failures — vital for distributed caches and databases (DynamoDB, Cassandra, memcached clients). Virtual nodes (multiple ring positions per physical server) smooth out uneven distribution and let heterogeneous capacities be weighted.

**75.** `Medium` — **Explain leader-follower (primary-replica) replication.**
One node is the leader accepting all writes; it streams its change log to follower replicas that apply them and serve reads. Benefits: read scaling (fan out reads to followers), high availability (promote a follower on leader failure — failover), and data locality. Concerns: replication lag causes stale reads on followers, writes don't scale (single leader), and failover requires leader election and handling of un-replicated writes. It's the default in MySQL/PostgreSQL replication.

**76.** `Medium` — **Contrast synchronous and asynchronous replication.**
Synchronous: the leader waits for replica(s) to acknowledge before confirming the write — no data loss on leader failure and consistent replicas, but higher write latency and reduced availability if a replica is slow/down. Asynchronous: the leader confirms immediately and replicates in the background — low latency and high availability, but recent writes can be lost if the leader crashes before propagation (and followers may lag). Semi-synchronous (wait for at least one replica) is a common middle ground balancing durability and latency.

**77.** `Hard` — **Compare multi-leader and leaderless replication.**
Multi-leader: several nodes accept writes (e.g. per datacenter), replicating to each other — improves write availability/locality but introduces write-write conflicts requiring resolution (last-write-wins, version vectors, CRDTs, or app logic). Leaderless (Dynamo-style, e.g. Cassandra): clients write to and read from multiple replicas directly; consistency is tuned via quorums (W, R) and repaired via read-repair and anti-entropy/hinted handoff. Both trade the simplicity of single-leader ordering for higher availability and are harder to reason about under concurrent writes.

**78.** `Hard` — **What is quorum consensus (W + R > N) in leaderless systems?**
With N replicas, requiring W acknowledgments on writes and R responses on reads such that W + R > N guarantees the read set overlaps the latest write set, so reads see the newest value (given versioning). Tuning: W=N,R=1 favors fast reads; W=1,R=N favors fast writes; W=R=⌈(N+1)/2⌉ balances both. Larger W/R increase consistency and latency and reduce availability during failures. Quorums provide tunable consistency but still need conflict resolution (versions/vector clocks) for concurrent writes.

**79.** `Easy` — **What makes an API RESTful?**
REST is an architectural style over HTTP characterized by: resources identified by URIs (nouns, e.g. `/users/42`), a uniform interface using HTTP methods (GET/POST/PUT/PATCH/DELETE) with appropriate status codes, statelessness (each request carries all needed context — no server session), representations (JSON/XML) decoupled from storage, cacheability, and a layered, client-server separation. Ideally hypermedia (HATEOAS) links guide clients, though this is often relaxed in practice.

**80.** `Medium` — **What is idempotency and why does it matter in APIs?**
An operation is idempotent if performing it multiple times has the same effect as performing it once. It matters because networks are unreliable: clients retry on timeouts, and idempotency prevents duplicate side effects (e.g. double charges). GET, PUT, DELETE are idempotent by definition; POST usually isn't. To make POST safe to retry, use an idempotency key: the client sends a unique key, the server records it and returns the original result for duplicates. Essential for payments, order creation, and message processing.

**81.** `Easy` — **Which HTTP methods are safe and which are idempotent?**
Safe methods don't modify server state: GET, HEAD, OPTIONS (and TRACE). Idempotent methods produce the same result on repeated calls: GET, HEAD, OPTIONS, PUT, DELETE (and safe methods are inherently idempotent). POST is neither safe nor idempotent (it typically creates a new resource each time). PATCH is not guaranteed idempotent (depends on the patch semantics). Knowing this guides safe caching, prefetching, and automatic retries.

**82.** `Medium` — **How do you version a web API and what are the trade-offs?**
Common strategies: URI versioning (`/v1/users`) — simple, visible, cache-friendly, but pollutes URLs and can duplicate routes; header/media-type versioning (`Accept: application/vnd.api.v2+json`) — clean URLs and content negotiation, but less discoverable and harder to test in a browser; query-param versioning (`?version=2`) — easy but easy to omit. Best practices: default to a stable version, deprecate with clear timelines, keep changes backward-compatible where possible (additive), and reserve new versions for breaking changes.

**83.** `Medium` — **How do you design pagination for a list API?**
Offset/limit (`?offset=40&limit=20`) is simple and supports jumping to arbitrary pages, but is slow for deep offsets and can skip/duplicate items when the underlying data changes. Cursor/keyset pagination (`?after=<opaque_cursor>` based on a stable sort key like `(created_at, id)`) is efficient at scale and consistent under inserts, but only supports next/previous, not random pages. For large or real-time datasets prefer cursor-based; include page size limits, total counts only when cheap, and stable ordering.

**84.** `Medium` — **Compare the token bucket and leaky bucket rate-limiting algorithms.**
Token bucket: tokens refill at a fixed rate into a capped bucket; each request consumes a token, and requests are allowed while tokens exist — this permits bursts up to the bucket capacity while bounding the average rate. Leaky bucket: requests enter a fixed-capacity queue and are processed (leak) at a constant rate, overflow is dropped — this smooths output to a steady rate and disallows bursts. Use token bucket when short bursts are acceptable (most API limits); use leaky bucket when you need a strictly constant outflow (traffic shaping).

**85.** `Hard` — **Compare fixed-window, sliding-window-log, and sliding-window-counter rate limiters.**
Fixed window: count requests per fixed interval (e.g. per minute) — O(1) and simple, but allows up to 2× the limit at window boundaries (burst spanning the edge). Sliding window log: store timestamps of each request and count those within the trailing window — exact, but memory grows with request volume. Sliding window counter: interpolate using the current and previous fixed windows' counts weighted by overlap — a good approximation with O(1) memory that smooths the boundary spike. The counter variant is the common production choice (used by Cloudflare-style limiters).

**86.** `Easy` — **What is the difference between vertical and horizontal scaling?**
Vertical scaling (scale up) adds more resources (CPU/RAM/disk) to a single machine — simple, no app changes, but bounded by hardware limits, more expensive at the top end, and a single point of failure. Horizontal scaling (scale out) adds more machines and distributes load across them — near-limitless scalability and better fault tolerance, but requires stateless design, load balancing, and handling of distributed-systems complexity (consistency, coordination). Modern large systems favor horizontal scaling.

**87.** `Medium` — **Why prefer stateless services, and where does state go?**
Stateless services keep no client/session state between requests, so any instance can handle any request. This enables trivial horizontal scaling, simple load balancing (no sticky sessions), painless restarts/failover, and easy autoscaling. Necessary state is externalized to shared stores: sessions in Redis/Memcached, data in databases, files in object storage, and tokens (e.g. JWT) carried by the client. Statelessness is a cornerstone of scalable, resilient architectures.

**88.** `Medium` — **What problems do message queues solve?**
Message queues decouple producers from consumers, allowing asynchronous processing. Benefits: buffering/leveling of load spikes (absorb bursts, process at a steady rate), resilience (messages persist if a consumer is down), independent scaling of producers and consumers, retry/dead-letter handling, and workflow decoupling. They enable patterns like task queues, event-driven architecture, and fan-out. Trade-offs: added infrastructure, eventual consistency, ordering/duplicate-delivery concerns, and monitoring of queue depth/latency.

**89.** `Medium` — **How do Kafka and RabbitMQ differ?**
Kafka is a distributed, partitioned, append-only log optimized for high-throughput streaming and event sourcing: consumers pull and track offsets, messages are retained (replayable) for a configured time, and ordering is per-partition. RabbitMQ is a traditional message broker (AMQP) with flexible routing (exchanges/queues, topic/fanout/direct), push delivery, per-message acks, and priorities — great for complex routing and task distribution. Rule of thumb: Kafka for high-volume streaming/log/replay; RabbitMQ for rich routing, request/task workloads, and lower-latency point-to-point messaging.

**90.** `Hard` — **Explain at-most-once, at-least-once, and exactly-once delivery.**
At-most-once: messages may be lost but never redelivered (fire-and-forget) — simplest, lowest overhead, acceptable when loss is tolerable. At-least-once: messages are retried until acknowledged, so no loss but possible duplicates — consumers must be idempotent (dedupe by message id). Exactly-once: each message effectively processed one time — the hardest; achieved not by magic but by combining at-least-once delivery with idempotent processing or transactional/atomic commit of offset+side-effect (e.g. Kafka transactions, dedup stores). In practice, most systems use at-least-once + idempotency.

**91.** `Easy` — **What is the difference between a database and a cache?**
A database is the durable, authoritative source of truth — persistent, consistent, queryable, and reliable, but comparatively slower. A cache is a fast, usually in-memory, volatile store holding a subset of hot data to reduce latency and offload the database; it can lose data and may be stale. You read from the cache first (cache-aside), fall back to the DB on a miss, and populate the cache. The DB guarantees correctness; the cache optimizes performance.

**92.** `Medium` — **When would you choose SQL vs NoSQL?**
Choose SQL (relational) for structured data with clear relationships, strong consistency, complex queries/joins, and ACID transactions (finance, inventory, anything needing correctness); schema is enforced. Choose NoSQL when you need horizontal scale, flexible/evolving schemas, or specific access patterns: document stores (JSON-like, e.g. MongoDB) for hierarchical data, key-value (Redis/DynamoDB) for simple fast lookups, wide-column (Cassandra) for massive write throughput, and graph DBs for relationship-heavy queries. Many systems use both (polyglot persistence).

**93.** `Easy` — **What is a CDN and when should you use one?**
A Content Delivery Network is a geographically distributed network of edge servers that cache static (and sometimes dynamic) content close to users, reducing latency, offloading origin servers, and improving availability and DDoS resilience. Use it for images, video, CSS/JS, downloads, and any cacheable content served to a broad geographic audience. Key concerns: cache TTLs, invalidation/purging on updates, and cache-key/versioning strategy (e.g. hashed asset filenames).

**94.** `Hard` — **How do you do back-of-the-envelope capacity estimation?**
Break the problem into throughput, storage, and bandwidth. Start from user counts and behavior: e.g. 100M DAU, each making 10 requests/day → 1B requests/day ≈ 1B/86,400 ≈ ~11.6K average QPS; multiply by a peak factor (~2–3×) for peak QPS. Storage: items/day × bytes/item × retention (add replication factor and overhead). Bandwidth: QPS × payload size. Use round numbers and powers of ten, keep the key latency/throughput constants handy, sanity-check against known limits (a server ≈ thousands of QPS, a disk ≈ hundreds of MB/s), and state assumptions clearly.

**95.** `Medium` — **What are the key "latency numbers every programmer should know"?**
Order-of-magnitude figures: L1 cache reference ≈ 1 ns; branch mispredict ≈ 5 ns; L2 cache ≈ 7 ns; mutex lock/unlock ≈ 25 ns; main memory reference ≈ 100 ns; compress 1KB ≈ 3 µs; send 1KB over 1 Gbps ≈ 10 µs; SSD random read ≈ 16–150 µs; round trip within a datacenter ≈ 0.5 ms; read 1 MB sequentially from memory ≈ 0.25 ms, from SSD ≈ 1 ms, from disk ≈ 20 ms; disk seek ≈ 10 ms; round trip CA↔Netherlands ≈ 150 ms. Takeaways: memory ≫ disk ≫ network across geographies; avoid disk seeks and cross-region round trips on hot paths.

**96.** `Hard` — **What is a Bloom filter and where is it used?**
A Bloom filter is a space-efficient probabilistic set membership structure: a bit array with k hash functions. Insert sets k bits; query checks those k bits — if any is 0 the element is definitely absent, if all are 1 it's probably present. It allows false positives but never false negatives, and can't delete (use a counting variant). Uses: skipping disk lookups for absent keys (LSM-tree databases like Cassandra/LevelDB), cache/CDN "have I seen this?", web crawlers dedup, and spam/URL filters. Tune bit-array size m and k for a target false-positive rate given expected n.

**97.** `Hard` — **How do you design a distributed rate limiter?**
Single-node counters don't work when requests spread across many servers, so state must be shared. Common design: a centralized fast store (Redis) holding per-client counters/token buckets, updated atomically via a Lua script (to avoid race conditions) implementing token-bucket or sliding-window-counter. Challenges: the store becomes a hotspot/SPOF (mitigate with sharding by client key and replication), added network latency per check, and clock/skew consistency. Optimizations: local token pre-allocation (each node grabs a batch of tokens to reduce round trips), approximate limits, and graceful degradation (fail-open vs fail-closed) if the store is unreachable.

**98.** `Hard` — **How do you implement idempotency keys server-side?**
The client generates a unique key per logical operation and sends it (e.g. `Idempotency-Key` header). The server, before executing, atomically records the key (e.g. `INSERT ... ON CONFLICT` or Redis `SET NX`) with a status. If the key is new, it processes the request and stores the result keyed by the id; if the key already exists, it returns the previously stored response instead of re-executing. Handle in-flight duplicates (lock/pending state so concurrent retries wait or get a 409), store results with a TTL, and ideally commit the side effect and the key record in one transaction to avoid partial state. Essential for payment/order APIs.

**99.** `Hard` — **How do you design a system for high availability?**
Eliminate single points of failure via redundancy at every tier: multiple stateless app instances behind redundant load balancers, replicated databases with automated failover, and multi-AZ/multi-region deployment. Use health checks and automatic failover/leader election, graceful degradation and circuit breakers to contain failures, and retries with backoff + idempotency. Add autoscaling for load spikes, bulkheads/rate limiting to isolate faults, replicated/durable data with backups, and thorough monitoring/alerting. Quantify with availability targets (e.g. 99.99% ≈ ~52 min downtime/year) and test with chaos engineering. HA always trades cost/consistency for uptime.

**100.** `Hard` — **Compare microservices and a monolith, and when to choose each.**
A monolith is a single deployable unit: simpler to build, test, deploy, and reason about, with easy in-process calls and transactions — but it can become tightly coupled, hard to scale selectively, and risky to deploy as it grows. Microservices split the system into independently deployable, loosely coupled services owning their data: enabling independent scaling/deployment, team autonomy, and tech diversity — at the cost of distributed-systems complexity (network calls, eventual consistency, distributed tracing, deployment/ops overhead). Start with a well-structured monolith (or "modular monolith") for small teams/early products, and extract microservices when scale, team size, or clear bounded contexts justify the operational cost.

---

## 6. Behavioral — 100 Questions

This bank models strong behavioral responses for SDE-II candidates targeting top-tier companies; each answer explains what the interviewer is really probing and how to structure your reply.
Reminder: **STAR = Situation, Task, Action, Result** — set the context, define your responsibility, describe what *you* specifically did, and quantify the outcome.

**1.** `Easy` — **Tell me about yourself.**
Answer: (What it assesses) Communication, self-awareness, and whether your background maps to the role — not your life story. (How to answer) Use a present-past-future arc: current role and scope, one or two signature accomplishments with impact, then why this role is the logical next step. Keep it to 60–90 seconds and steer toward the technical themes you want them to ask about. Sample sketch: "I'm an SDE-II with ~3 years building distributed backend services; most recently I led the migration of our payments pipeline to an event-driven design that cut latency 40%. I'm now looking to work on higher-scale systems, which is why this role interests me."

**2.** `Easy` — **Why do you want to work at this company?**
Answer: (What it assesses) Genuine motivation, cultural fit, and whether you did your homework. (How to answer) Tie specific, verifiable facts about the company (a product, engineering blog post, scale, mission) to your own goals. Avoid generic praise like "you're a great company." Sample sketch: "I've followed your work on X's storage layer; I want to work on systems at that scale, and your emphasis on long-term technical bets matches how I like to build."

**3.** `Easy` — **What are your greatest strengths?**
Answer: (What it assesses) Self-awareness and relevance to the job. (How to answer) Pick two or three role-relevant strengths and prove each with a brief STAR-style example rather than adjectives. Example: "Debugging under pressure — during a Sev1 I isolated a race condition in 30 minutes by systematically bisecting recent deploys."

**4.** `Easy` — **What is your greatest weakness?**
Answer: (What it assesses) Honesty, growth mindset, and whether you're coachable. (How to answer) Name a real weakness, then show the concrete system you built to manage it and evidence of improvement. Avoid humble-brags ("I work too hard"). Example: "I used to over-optimize prematurely; now I set a performance budget upfront and only optimize against measured hotspots."

**5.** `Easy` — **Tell me about a project you're proud of.**
Answer: (What it assesses) What you consider impactful and your role in delivering it. (How to answer) STAR with emphasis on *your* contribution and measurable Result. Clarify the team size and your specific ownership so credit is attributed correctly.

**6.** `Easy` — **Why are you looking to leave your current role?**
Answer: (What it assesses) Professionalism and whether your reasons are constructive. (How to answer) Frame it around what you're moving *toward* (scope, technology, growth), never trash-talking your current employer or manager. Example: "I've learned a lot, but I've plateaued on the technical challenges available; I want larger-scale distributed systems work."

**7.** `Easy` — **Describe a time you worked on a team.**
Answer: (What it assesses) Collaboration and your default team role. (How to answer) Pick an example that shows both individual contribution and lifting the team. Use STAR and highlight communication and shared ownership.

**8.** `Easy` — **How do you handle receiving critical feedback?**
Answer: (What it assesses) Coachability and ego management. (How to answer) Show that you separate the feedback from your identity, ask clarifying questions, and act on it. STAR: describe a specific piece of hard feedback, what you changed, and the improved result.

**9.** `Easy` — **What motivates you at work?**
Answer: (What it assesses) Alignment between your drivers and the role. (How to answer) Be authentic — solving hard problems, user impact, learning, ownership — and connect it to what this role offers. Back it with a moment where that motivation showed up.

**10.** `Easy` — **Where do you see yourself in five years?**
Answer: (What it assesses) Ambition, self-direction, and retention risk. (How to answer) Show a realistic growth trajectory (deeper technical mastery or tech-lead scope) that this company can plausibly provide. Avoid rigid titles; emphasize the *kind* of impact you want.

**11.** `Easy` — **Tell me about a time you learned a new technology quickly.**
Answer: (What it assesses) Learning agility and self-sufficiency. (How to answer) STAR: the deadline/constraint, how you ramped (docs, small prototypes, mentors), and what you shipped. Emphasize a repeatable learning method, not raw luck.

**12.** `Easy` — **How do you prioritize your tasks?**
Answer: (What it assesses) Judgment and time management. (How to answer) Describe a concrete framework (impact vs. effort, deadlines, dependencies, blast radius) and give an example where prioritization changed the outcome.

**13.** `Easy` — **Describe your ideal work environment.**
Answer: (What it assesses) Cultural fit and honesty. (How to answer) Describe conditions where you do your best work (autonomy, clear goals, collaborative reviews) in a way consistent with the company's actual culture. Don't invent an environment just to match.

**14.** `Easy` — **How do you stay current with technology?**
Answer: (What it assesses) Curiosity and initiative. (How to answer) Be specific: papers, RFCs, side projects, particular blogs or talks, and how you've applied something learned recently. Concrete examples beat listing buzzwords.

**15.** `Easy` — **Tell me about a time you helped a teammate.**
Answer: (What it assesses) Collaboration and generosity with your time. (How to answer) STAR: the teammate's problem, how you helped without taking over, and the result for them and the team. Emphasize enabling, not rescuing.

**16.** `Easy` — **What does success look like to you?**
Answer: (What it assesses) Values and maturity. (How to answer) Blend individual growth with team/customer outcomes; show you measure success by impact delivered, not just activity. Ground it with a brief example.

**17.** `Easy` — **How do you handle stress and pressure?**
Answer: (What it assesses) Resilience and self-regulation. (How to answer) Describe concrete coping mechanisms (breaking work down, communicating early, focusing on what you control) and a real high-pressure moment you navigated well.

**18.** `Easy` — **Tell me about a goal you achieved.**
Answer: (What it assesses) Drive and follow-through. (How to answer) STAR with a measurable target, the plan, obstacles overcome, and the quantified result. Choose a goal relevant to engineering impact.

**19.** `Easy` — **Describe a time you had to explain something technical to a non-technical person.**
Answer: (What it assesses) Communication and empathy. (How to answer) STAR: the audience, the analogy or framing you used, and whether they could then make a good decision. Emphasize adapting to the listener.

**20.** `Easy` — **What kind of manager brings out your best work?**
Answer: (What it assesses) Fit and self-awareness. (How to answer) Describe a management style that helps you (clear expectations, autonomy, direct feedback) while showing you can adapt to different styles. Avoid implying you need constant hand-holding.

**21.** `Easy` — **Tell me about a time you took ownership of a problem.**
Answer: (What it assesses) Ownership and initiative. (How to answer) STAR: a problem outside your strict responsibility that you drove to resolution. Highlight that you didn't wait to be asked. This is a lightweight version of the Amazon Ownership principle.

**22.** `Easy` — **How do you approach code reviews as a reviewer?**
Answer: (What it assesses) Rigor, empathy, and standards. (How to answer) Describe checking correctness, readability, tests, and edge cases; giving kind, specific, actionable feedback; and distinguishing blocking issues from nits. Mention you praise good work too.

**23.** `Easy` — **What do you do when you don't know the answer to something?**
Answer: (What it assesses) Humility and resourcefulness. (How to answer) Show you say "I don't know" honestly, then form a plan to find out (docs, experiments, experts). Give a quick example of learning something on the fly.

**24.** `Easy` — **Tell me about a time you met a tight deadline.**
Answer: (What it assesses) Execution and prioritization under time pressure. (How to answer) STAR: the constraint, how you scoped ruthlessly and communicated, and that you shipped on time without hidden quality debt (or with debt you flagged explicitly).

**25.** `Easy` — **How do you make sure your code is high quality?**
Answer: (What it assesses) Engineering discipline. (How to answer) Concrete practices: tests, static analysis, small reviewable PRs, clear naming, and validating against requirements. Tie to an example where these practices caught a bug early.

**26.** `Easy` — **Describe a time you improved a process.**
Answer: (What it assesses) Initiative and Invent-and-Simplify thinking. (How to answer) STAR: an inefficiency you noticed, the change you proposed and drove, and the time/quality savings. Quantify (e.g., "cut CI time from 25 to 8 minutes").

**27.** `Easy` — **What are you looking for in your next role?**
Answer: (What it assesses) Motivation and fit. (How to answer) Name a few concrete things (scale, ownership, mentorship, domain) and connect each to what this role offers. Keep it forward-looking and specific.

**28.** `Easy` — **Tell me about a time you were proud of a decision you made.**
Answer: (What it assesses) Judgment and accountability. (How to answer) STAR: the decision, the trade-offs you weighed, and why the outcome validated it. Show a repeatable decision process, not luck.

**29.** `Easy` — **How do you handle competing priorities from different stakeholders?**
Answer: (What it assesses) Negotiation and prioritization. (How to answer) Describe surfacing the conflict, quantifying impact, and getting alignment from a decision-maker rather than silently overcommitting. Give a brief example.

**30.** `Easy` — **Why should we hire you?**
Answer: (What it assesses) Self-advocacy and fit. (How to answer) Concisely connect your top two or three strengths and proven results to the specific needs of the role. Be confident, specific, and evidence-backed — not generic.

**31.** `Medium` — **Tell me about a time you disagreed with your manager.**
Answer: (What it assesses) Backbone, communication, and professionalism. (How to answer) STAR: describe the disagreement, how you presented data and reasoning respectfully, and the resolution — including whether you disagreed and then committed. Show you can push back *and* stay a team player. Pick a case where the discussion was constructive, not a grudge.

**32.** `Medium` — **Describe a conflict with a coworker and how you resolved it.**
Answer: (What it assesses) Emotional intelligence and conflict resolution. (How to answer) STAR: the substantive (not personal) source of conflict, how you sought to understand their view, and the compromise or data-driven resolution. Emphasize the restored working relationship and outcome.

**33.** `Medium` — **Tell me about a time you failed.**
Answer: (What it assesses) Accountability and learning. (How to answer) STAR: own a real failure (not a disguised success), avoid blaming others, and focus most of your answer on what you learned and how you changed your behavior since. Show the failure didn't repeat.

**34.** `Medium` — **Describe a time you had to work with incomplete information.**
Answer: (What it assesses) Comfort with ambiguity and decision-making. (How to answer) STAR: state the assumptions you made explicit, how you reduced risk (reversible decisions, prototypes), and how you validated as more information arrived. Show a bias for action balanced with prudence.

**35.** `Medium` — **Tell me about a time you influenced a decision without formal authority.**
Answer: (What it assesses) Leadership through influence. (How to answer) STAR: identify the stakeholders, how you built a coalition with data and one-on-one conversations, and the decision that resulted. Emphasize persuasion, not positional power.

**36.** `Medium` — **Describe a time you made a trade-off between speed and quality.**
Answer: (What it assesses) Pragmatism and judgment. (How to answer) STAR: the business context that justified the trade-off, what you deliberately deprioritized, how you contained the risk, and the follow-up plan to pay down debt. Show it was a conscious, communicated decision.

**37.** `Medium` — **Tell me about a time you handled a production incident.**
Answer: (What it assesses) Composure, systematic debugging, and ownership. (How to answer) STAR: detection, how you mitigated first (rollback/failover) before root-causing, communication with stakeholders, and the postmortem actions that prevented recurrence. Emphasize blameless learning.

**38.** `Medium` — **Describe a time you dealt with scope creep.**
Answer: (What it assesses) Boundary-setting and stakeholder management. (How to answer) STAR: how you noticed scope expanding, how you re-negotiated timeline or cut scope transparently, and how you protected the core deliverable. Show you managed expectations rather than silently absorbing extra work.

**39.** `Medium` — **Tell me about a time you had a disagreement during a code review.**
Answer: (What it assesses) Technical humility and collaboration. (How to answer) STAR: the technical point of contention, how you kept it about the code not the person, whether you brought in data/benchmarks or a third opinion, and the resolution. Show you can both concede and hold your ground appropriately.

**40.** `Medium` — **Describe a time you missed a deadline.**
Answer: (What it assesses) Accountability and communication. (How to answer) STAR: why it slipped, how early you raised the risk, the mitigation you offered, and the process change you made so it didn't recur. Never hide a slip until the last minute — early communication is the hero of this story.

**41.** `Medium` — **Tell me about a time you worked with a difficult teammate.**
Answer: (What it assesses) Interpersonal maturity. (How to answer) STAR: describe the behavior (not character assassination), how you adapted your approach, and the improved collaboration. Focus on what you controlled, not on venting.

**42.** `Medium` — **Describe a time you had to give difficult feedback to a peer.**
Answer: (What it assesses) Candor and empathy. (How to answer) STAR: prepare with specifics, deliver privately and kindly (behavior + impact + suggestion), and note how the relationship and their work improved. Show you care personally while challenging directly.

**43.** `Medium` — **Tell me about a time you mentored someone.**
Answer: (What it assesses) Leadership and generosity. (How to answer) STAR: the mentee's goal, how you tailored guidance and delegated stretch work, and their measurable growth. Emphasize building their independence, not dependence on you.

**44.** `Medium` — **Describe a time you took initiative beyond your assigned work.**
Answer: (What it assesses) Ownership and proactivity. (How to answer) STAR: a gap or opportunity nobody owned, how you drove it, and the impact. Show you connect your work to broader goals rather than staying in a narrow lane.

**45.** `Medium` — **Tell me about a time you had to prioritize under conflicting deadlines.**
Answer: (What it assesses) Judgment and stakeholder negotiation. (How to answer) STAR: how you quantified impact, negotiated with stakeholders, and consciously sequenced work. Show you optimized for total impact rather than trying to do everything and burning out.

**46.** `Medium` — **Describe a time you convinced a skeptical stakeholder.**
Answer: (What it assesses) Persuasion and communication. (How to answer) STAR: understand their concern, address it with data and a small proof-of-concept, and secure buy-in. Emphasize listening before persuading.

**47.** `Medium` — **Tell me about a time you improved system performance.**
Answer: (What it assesses) Technical depth and impact. (How to answer) STAR: how you measured to find the bottleneck, the change (algorithm, caching, query, concurrency), and the quantified improvement. Emphasize measurement before and after — no guessing.

**48.** `Medium` — **Describe a time you had to say no to a request.**
Answer: (What it assesses) Prioritization backbone. (How to answer) STAR: why the request conflicted with higher priorities, how you said no respectfully with rationale (or offered an alternative), and the outcome. Show you protect focus without being obstructive.

**49.** `Medium` — **Tell me about a time you dealt with an ambiguous project.**
Answer: (What it assesses) Structured thinking amid uncertainty. (How to answer) STAR: how you broke ambiguity into concrete questions, aligned on scope with stakeholders, and made progress iteratively. Show you create clarity rather than waiting for it.

**50.** `Medium` — **Describe a time your solution didn't work as expected.**
Answer: (What it assesses) Debugging resilience and honesty. (How to answer) STAR: what went wrong in production or testing, how you diagnosed it, and what you changed both technically and in your process. Show you treat setbacks as data.

**51.** `Medium` — **Tell me about a time you had to learn a large unfamiliar codebase.**
Answer: (What it assesses) Ramp-up strategy. (How to answer) STAR: your method (tracing a request end-to-end, reading tests, asking targeted questions, small first PRs) and how quickly you became productive. Show a systematic approach.

**52.** `Medium` — **Describe a time you balanced technical debt against feature work.**
Answer: (What it assesses) Long-term thinking and pragmatism. (How to answer) STAR: how you made the debt visible and quantified its cost, negotiated capacity to address it, and the resulting velocity or reliability improvement. Show you neither ignore debt nor gold-plate.

**53.** `Medium` — **Tell me about a time you handled negative feedback from a customer or user.**
Answer: (What it assesses) Customer empathy and resilience. (How to answer) STAR: how you listened without defensiveness, dug into the real problem, and fixed it, closing the loop with the customer. Emphasize turning a detractor into a satisfied user.

**54.** `Medium` — **Describe a time you had to make a decision quickly.**
Answer: (What it assesses) Bias for action and judgment. (How to answer) STAR: the time constraint, how you gathered just-enough information, made a reversible decision, and monitored the outcome. Distinguish one-way from two-way doors.

**55.** `Medium` — **Tell me about a time you disagreed with a team decision but had to support it.**
Answer: (What it assesses) Disagree-and-commit maturity. (How to answer) STAR: how you voiced your concern clearly, then fully committed once the decision was made — no undermining. Show you can execute wholeheartedly on decisions you didn't win.

**56.** `Medium` — **Describe a time you delivered results despite obstacles.**
Answer: (What it assesses) Grit and resourcefulness. (How to answer) STAR: the obstacles (technical, organizational, resource), how you worked around them, and the delivered result. Emphasize outcome ownership.

**57.** `Medium` — **Tell me about a time you simplified a complex system or process.**
Answer: (What it assesses) Invent-and-Simplify thinking. (How to answer) STAR: the complexity and its cost, the simpler design you drove, and the maintainability/performance gains. Show you fight unnecessary complexity.

**58.** `Medium` — **Describe a time you had to coordinate across multiple teams.**
Answer: (What it assesses) Cross-team leadership. (How to answer) STAR: the shared goal, how you aligned interfaces and timelines, handled dependencies, and communicated status. Emphasize proactive alignment and unblocking.

**59.** `Medium` — **Tell me about a time you received feedback you disagreed with.**
Answer: (What it assesses) Openness and maturity. (How to answer) STAR: how you sought to understand it, evaluated it honestly, and either acted on the valid parts or respectfully discussed the rest. Show you don't dismiss feedback reflexively.

**60.** `Medium` — **Describe a time you advocated for the customer or end user.**
Answer: (What it assesses) Customer Obsession. (How to answer) STAR: a moment you pushed for the user's interest even when it cost effort or was unpopular internally, and the resulting user impact. Anchor decisions in user needs, not internal convenience.

**61.** `Medium` — **Tell me about a time you had to onboard onto a project with little guidance.**
Answer: (What it assesses) Self-direction. (How to answer) STAR: how you created your own ramp plan, found the right people/docs, and delivered value early despite the vacuum. Show you thrive without hand-holding.

**62.** `Medium` — **Describe a time you handled a disagreement between two teammates.**
Answer: (What it assesses) Facilitation and neutrality. (How to answer) STAR: how you helped both sides be heard, refocused on shared goals and data, and reached resolution. Show you can mediate without taking sides prematurely.

**63.** `Medium` — **Tell me about a time you took a calculated risk.**
Answer: (What it assesses) Judgment and bias for action. (How to answer) STAR: the risk, how you bounded the downside (feature flag, canary, rollback), and the outcome. Show risk-taking backed by mitigation, not recklessness.

**64.** `Medium` — **Describe a time you had to deliver bad news to stakeholders.**
Answer: (What it assesses) Candor and communication. (How to answer) STAR: how you delivered it early, honestly, with context and a mitigation plan rather than just the problem. Show you don't sugarcoat or delay hard truths.

**65.** `Medium` — **Tell me about a time you improved team productivity.**
Answer: (What it assesses) Force-multiplier mindset. (How to answer) STAR: the friction you identified (flaky tests, slow builds, unclear ownership), the fix you drove, and the team-wide benefit. Quantify time saved.

**66.** `Medium` — **Describe a time you dealt with shifting requirements.**
Answer: (What it assesses) Adaptability. (How to answer) STAR: how you kept the design flexible, re-prioritized, and communicated impact when requirements changed. Show you stay effective amid change rather than resisting it.

**67.** `Medium` — **Tell me about a time you owned a mistake publicly.**
Answer: (What it assesses) Integrity and accountability. (How to answer) STAR: how you acknowledged the mistake promptly, took responsibility, fixed it, and shared learnings. Show that owning errors builds trust rather than eroding it.

**68.** `Medium` — **Describe a time you had to push back on unrealistic expectations.**
Answer: (What it assesses) Backbone and negotiation. (How to answer) STAR: how you presented the trade-offs with data, offered options (scope, timeline, resources), and reached a realistic plan. Show you protect quality and sustainability respectfully.

**69.** `Medium` — **Tell me about a time you went above and beyond for a project.**
Answer: (What it assesses) Ownership and drive. (How to answer) STAR: a moment you did more than required to ensure success, why it mattered, and the impact. Keep it sustainable — avoid glorifying burnout.

**70.** `Medium` — **Describe a time you had to make a decision with limited data (Dive Deep vs. move fast).**
Answer: (What it assesses) Balancing rigor and speed. (How to answer) STAR: how you dove deep enough on the critical unknowns while not over-analyzing the rest, then acted. Show you calibrate the depth of investigation to the stakes.

**71.** `Medium` — **Tell me about a time you disagreed with the technical direction of a project.**
Answer: (What it assesses) Technical conviction and diplomacy. (How to answer) STAR: how you raised concerns with a proposal or prototype, the discussion, and the resolution — including committing if overruled. Show you argue with evidence, not ego.

**72.** `Medium` — **Describe a time you helped resolve a cross-team dependency conflict.**
Answer: (What it assesses) Cross-team ownership. (How to answer) STAR: the blocking dependency, how you negotiated priorities or found an alternative path, and the unblocked outcome. Show you drive resolution rather than waiting.

**73.** `Medium` — **Tell me about a time you handled a high-pressure launch.**
Answer: (What it assesses) Composure and execution. (How to answer) STAR: the launch stakes, how you prepared (runbooks, monitoring, rollback), managed the moment, and the result. Emphasize preparation reducing pressure.

**74.** `Medium` — **Describe a time you changed your mind after receiving new information.**
Answer: (What it assesses) Intellectual honesty. (How to answer) STAR: your initial position, the new evidence, and how you updated and communicated the change. Show that being right matters more to you than being consistent.

**75.** `Medium` — **Tell me about a time you had to motivate a demoralized team or teammate.**
Answer: (What it assesses) Leadership and empathy. (How to answer) STAR: the situation, how you diagnosed the cause, and the concrete actions (recognition, removing blockers, reframing goals) that restored momentum. Show emotional intelligence.

**76.** `Hard` — **Tell me about the most difficult technical problem you've solved.**
Answer: (What it assesses) Technical depth, tenacity, and how you think. (How to answer) STAR: convey why it was genuinely hard (scale, subtle concurrency, ambiguous root cause), your systematic approach, and the impact. Go deep enough to withstand follow-up "how exactly" questions — vagueness here is fatal. Choose a problem you can whiteboard on demand.

**77.** `Hard` — **Describe a time you had to make an unpopular decision.**
Answer: (What it assesses) Leadership backbone and judgment. (How to answer) STAR: the decision, why it was right despite resistance, how you brought people along or absorbed the friction, and the outcome. Show conviction backed by reasoning, plus empathy for those affected.

**78.** `Hard` — **Tell me about a time you disagreed with senior leadership.**
Answer: (What it assesses) Courage, framing, and political awareness. (How to answer) STAR: how you brought data and framed it in terms of business goals, escalated appropriately, and either changed the decision or committed gracefully. Show you can challenge up the hierarchy professionally without being reckless.

**79.** `Hard` — **Describe your biggest professional failure and what you learned.**
Answer: (What it assesses) Depth of self-reflection and growth. (How to answer) STAR: choose a substantial failure with real consequences, own your role fully, and spend most of the answer on systemic lessons and evidence you applied them. Depth and honesty matter more than damage control.

**80.** `Hard` — **Tell me about a time you had to deliver results with severely constrained resources.**
Answer: (What it assesses) Frugality, creativity, and prioritization. (How to answer) STAR: the constraint (headcount, time, budget, infra), how you found a leaner path or ruthlessly cut scope, and the delivered result. Show resourcefulness rather than complaint.

**81.** `Hard` — **Describe a situation where you had to challenge the status quo.**
Answer: (What it assesses) Invent-and-Simplify and courage. (How to answer) STAR: the entrenched practice, why it was suboptimal, how you built the case and drove change against inertia, and the improvement. Show you can move an organization, not just code.

**82.** `Hard` — **Tell me about a time you had to make a decision that traded short-term pain for long-term gain.**
Answer: (What it assesses) Long-term thinking. (How to answer) STAR: the decision (e.g., a rewrite, a migration, refusing a hack), the short-term cost you absorbed, how you justified it to stakeholders, and the eventual payoff. Show you optimize beyond the current quarter.

**83.** `Hard` — **Describe a time you led a project through significant setbacks.**
Answer: (What it assesses) Resilient leadership. (How to answer) STAR: the setbacks (attrition, tech failure, shifting goals), how you kept the team focused and re-planned, and the eventual delivery. Emphasize steadying others and adapting the plan.

**84.** `Hard` — **Tell me about a time you had to influence a decision across organizational boundaries.**
Answer: (What it assesses) Senior-level influence. (How to answer) STAR: the misaligned incentives across orgs, how you built relationships, framed shared wins, and drove alignment without authority. Show you can operate in political complexity.

**85.** `Hard` — **Describe the hardest feedback you've ever received and how you responded.**
Answer: (What it assesses) Coachability at depth. (How to answer) STAR: the feedback (ideally about a blind spot), your initial reaction, how you genuinely absorbed and acted on it, and the lasting behavioral change. Show real transformation, not a token adjustment.

**86.** `Hard` — **Tell me about a time you had to rebuild trust after a mistake damaged a relationship.**
Answer: (What it assesses) Accountability and interpersonal repair. (How to answer) STAR: the mistake and its relational fallout, how you owned it, the consistent actions that rebuilt trust over time, and the restored relationship. Show patience and integrity.

**87.** `Hard` — **Describe a time you had to make a call with no clear right answer.**
Answer: (What it assesses) Judgment under genuine ambiguity. (How to answer) STAR: the competing valid options, the principles and data you used to decide, how you committed, and how you handled the residual uncertainty. Show a defensible decision process rather than a lucky guess.

**88.** `Hard` — **Tell me about a time you identified a major risk others had missed.**
Answer: (What it assesses) Dive Deep and vigilance. (How to answer) STAR: how you spotted the risk (data, intuition backed by evidence), how you raised and quantified it, and the mitigation that prevented harm. Show you look beneath the surface.

**89.** `Hard` — **Describe a time you had to turn around a failing project.**
Answer: (What it assesses) Turnaround leadership. (How to answer) STAR: the state of the failing project, how you diagnosed root causes, re-scoped or re-staffed, and drove it to a healthy state. Emphasize decisive, structured recovery.

**90.** `Hard` — **Tell me about a time your Customer Obsession conflicted with business or engineering constraints.**
Answer: (What it assesses) Customer Obsession under tension. (How to answer) STAR: the conflict between user needs and cost/timeline, how you found a creative resolution that protected the user experience, and the outcome. Show you fight for users while respecting reality.

**91.** `Hard` — **Describe a time you had to escalate an issue and how you handled it.**
Answer: (What it assesses) Judgment about when and how to escalate. (How to answer) STAR: why escalation was necessary, how you did it constructively (with context and proposed solutions, not just complaints), and the resolution. Show escalation as a tool, not a failure.

**92.** `Hard` — **Tell me about a time you had to balance competing priorities across multiple long-running projects.**
Answer: (What it assesses) Senior-level prioritization and delegation. (How to answer) STAR: how you allocated your attention, delegated, communicated trade-offs to stakeholders, and kept all critical work on track. Show you scale your impact beyond your own hands.

**93.** `Hard` — **Describe a time you disagreed and committed, then the decision proved wrong.**
Answer: (What it assesses) Maturity and follow-through. (How to answer) STAR: your dissent, your full commitment anyway, what happened when it went wrong, and how you helped course-correct without saying "I told you so." Show team-first behavior even when vindicated.

**94.** `Hard` — **Tell me about a time you drove a decision using data others interpreted differently.**
Answer: (What it assesses) Analytical rigor and influence. (How to answer) STAR: the conflicting interpretations, how you clarified the metrics/methodology, and drove alignment on the right conclusion. Show you dig into data quality, not just take numbers at face value.

**95.** `Hard` — **Describe a time you had to sacrifice a personally important feature or approach for the greater good.**
Answer: (What it assesses) Selflessness and prioritization. (How to answer) STAR: your attachment to the approach, why the team/customer was better served otherwise, and how you let go gracefully. Show ego doesn't drive your decisions.

**96.** `Hard` — **Tell me about the biggest impact you've had on your organization.**
Answer: (What it assesses) Scope of impact and self-assessment. (How to answer) STAR: choose something with measurable, org-level impact (a system, a practice, a mentorship program), quantify it, and be honest about your specific role vs. the team's. Aim for impact beyond your immediate tasks.

**97.** `Hard` — **Describe a time you had to hold a teammate accountable.**
Answer: (What it assesses) Peer leadership and courage. (How to answer) STAR: the accountability gap, how you addressed it directly and respectfully (privately first), and the outcome for the person and the work. Show you raise the bar without damaging relationships.

**98.** `Hard` — **Tell me about a time you had to reverse a decision you had strongly advocated for.**
Answer: (What it assesses) Humility and adaptability. (How to answer) STAR: your original strong position, the evidence that changed it, how you publicly reversed and re-communicated, and the result. Show that outcomes matter more to you than saving face.

**99.** `Hard` — **Describe how you handled a situation where doing the right thing was costly or risky to you.**
Answer: (What it assesses) Integrity and Ownership. (How to answer) STAR: the ethical or quality issue, the personal cost of speaking up or doing right, what you did, and the outcome. Show your principles hold under pressure.

**100.** `Hard` — **What are your long-term career goals, and how does this role fit into them?**
Answer: (What it assesses) Self-direction, ambition, and retention fit. (How to answer) Articulate a coherent long-term vision (technical mastery, tech lead, or a domain you want to own), then draw a specific line from this role's scope and challenges to that vision. Show the role is a deliberate, mutually beneficial step — not just any job — and back your ambition with the trajectory you've already demonstrated.