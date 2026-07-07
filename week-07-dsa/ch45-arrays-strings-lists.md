# Chapter 45 — Arrays, Strings & Linked Lists

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 15–30 min | **Importance:** 10/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 15 (Memory Model), Ch 20 (Pointers), Ch 23 (Sequence Containers)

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

- Explain the **contiguous-memory** model of arrays and why it gives **O(1) random access**.
- Distinguish a **C-style array**, `std::array`, and `std::vector`, and pick the right one instantly.
- Reason precisely about **pointer/array decay**, indexing (`a[i] == *(a+i)`), and out-of-bounds behavior.
- Explain how `std::string` stores characters, what the **Small String Optimization (SSO)** is, and how it interacts with the null terminator.
- Implement, from scratch, a **singly linked list**, a **doubly linked list**, and the classic interview manipulations: reverse, detect/remove a cycle, find the middle, merge two sorted lists, and remove the *n*-th node from the end.
- Analyze the **time and space complexity** of every operation on arrays vs linked lists, and articulate the **cache-locality** trade-off that makes arrays win in practice far more often than Big-O alone suggests.
- Avoid the classic memory bugs (dangling `next`, double-free, losing the head, off-by-one) using **RAII** and modern C++.

---

## 2. Prerequisites

- **Chapter 15 — Memory Model:** you know stack vs heap and that objects live at addresses.
- **Chapter 20 — Pointers:** you can dereference (`*p`), take addresses (`&x`), and do pointer arithmetic.
- **Chapter 18 — Smart Pointers:** we use `std::unique_ptr` for owning links in modern implementations.
- **Chapter 23 — Sequence Containers:** you have seen `std::vector` and `std::string` at a usage level.

Everything else — nodes, cycles, sentinels — is defined here the first time it appears.

---

## 3. Intuition & Real-World Analogy

### The problem these structures solve

Programs must store **collections** of things (numbers, characters, records) and then read, insert, and delete elements. The two most fundamental ways to lay a collection out in memory are:

1. **All elements packed side-by-side** → an **array**.
2. **Each element in its own box, boxes linked by addresses** → a **linked list**.

Every other linear data structure (stack, queue, hash bucket chain, adjacency list) is built from one of these two ideas, so this chapter is the foundation of the entire week.

### Analogy 1 — Arrays are a row of numbered mailboxes

Picture an apartment building's mailbox wall: identical boxes in a single row, numbered `0, 1, 2, …`. Because they are the same size and adjacent, you can jump to box 47 **instantly** — its position is `start + 47 × box_size`. That is **O(1) random access**. But to *insert* a new box in the middle, every later box must physically shift down one slot → **O(n)**.

### Analogy 2 — Linked lists are a treasure hunt

Each clue (node) holds a **value** plus **directions to the next clue** (a pointer). To insert a new clue between two existing ones, you only rewrite two slips of paper — you don't move anyone else → **O(1) insert** *if you already stand at the spot*. But to reach the 47th clue you must follow 47 clues one by one → **O(n) access**. There is no formula to teleport to clue 47.

### Analogy 3 — A string is an array of characters that ends with a "STOP" sign

A C-style string is a row of mailboxes holding letters, and the very last mailbox holds a special `'\0'` (the null terminator) meaning "the word ends here." `std::string` wraps this idea safely, tracking the length so it never has to *scan* for the STOP sign.

> **Why both exist:** arrays optimize for *reading by position* and *cache-friendly scanning*; linked lists optimize for *cheap splicing* when you already hold a pointer to the spot. Knowing which cost you are paying is the entire game.

---

## 4. Complete Explanation (Theory)

### 4.1 Arrays: definition and the addressing formula

An **array** is a fixed number of elements of the *same type* stored in **contiguous** memory (no gaps). If the array starts at address `B` and each element occupies `S` bytes, element `i` lives at:

```
address(i) = B + i * S
```

Because this is a constant-time arithmetic expression, `a[i]` is **O(1)** regardless of `i` or the array's size. This single formula is the reason arrays are the workhorse of computing.

**Indexing identity.** In C and C++, `a[i]` is *defined* as `*(a + i)`. Addition is commutative, so bizarrely `a[i] == *(a+i) == *(i+a) == i[a]` — `5[a]` compiles and means `a[5]` (a fun interview trick, never production code).

**Bounds.** C++ does **not** check array bounds for `a[i]` or `vec[i]`. Reading/writing out of bounds is **undefined behavior (UB)**: it may crash, corrupt data, or silently "work." (`std::vector::at()` and `std::array::at()` *do* check and throw `std::out_of_range`.)

### 4.2 The three array-like types in C++

| Type | Size known | Lives on | Knows its size? | Bounds-checked option | Use when |
|------|-----------|----------|-----------------|----------------------|----------|
| C-style `T a[N]` | compile time | stack (or static) | no (decays to `T*`) | no | interop / tiny fixed local buffers |
| `std::array<T,N>` | compile time | stack | yes (`.size()`) | `.at()` | fixed-size, want value semantics + safety |
| `std::vector<T>` | run time | heap | yes | `.at()` | **default choice**; size changes |

**Array decay.** When you pass a C-style array to a function or assign it to a pointer, it silently converts ("decays") to a pointer to its first element, **losing the length**:

```cpp
void f(int arr[]);   // LIE: really means void f(int* arr);
int a[10];
f(a);                // 'a' decays to &a[0]; sizeof info is gone inside f
```

This is the #1 source of "how big is this array inside the function?" bugs. `std::array`/`std::vector` do not decay — they carry their size.

### 4.3 `std::vector` internals — capacity vs size

A `vector` owns a heap buffer and tracks three pointers (conceptually): `begin`, `end` (one past the last element = `size`), and `end_of_storage` (= `capacity`).

- **`size()`** = number of live elements.
- **`capacity()`** = how many it can hold before it must reallocate.
- **`push_back`** when `size == capacity` allocates a bigger buffer (typically **2×**, sometimes 1.5×), **moves/copies** all elements, and frees the old buffer.

Because growth is geometric, `push_back` is **amortized O(1)**: n pushes cost O(n) *total*, even though individual pushes occasionally cost O(n).

> **Iterator/pointer invalidation:** any reallocation invalidates *all* iterators, pointers, and references into the vector. `reserve(n)` up front avoids reallocations and their invalidation.

### 4.4 Strings

A `std::string` is essentially a `vector<char>` specialized for text, with two extra facts:

1. It maintains a **null terminator** (`'\0'`) just past the last character so that `.c_str()` can hand a C API a valid C string in O(1).
2. Most implementations use the **Small String Optimization (SSO)**: short strings (typically ≤ 15 bytes on 64-bit libstdc++/libc++) are stored **inline inside the string object itself**, with *no heap allocation*. Only longer strings allocate on the heap. This makes short-string handling extremely fast and allocation-free.

`std::string_view` (C++17) is a **non-owning** `{pointer, length}` view into existing character data — great for read-only parameters to avoid copies, but you must ensure the underlying data outlives the view.

### 4.5 Linked lists: nodes and links

A **node** bundles a value with one or more **links** (pointers to other nodes).

- **Singly linked list (SLL):** each node has `next`. Traversal is one-directional. The list is identified by a pointer to the first node, the **head**.
- **Doubly linked list (DLL):** each node has `next` *and* `prev`, enabling backward traversal and O(1) deletion when you hold the node. `std::list` is a DLL.
- **Circular list:** the last node's `next` points back to the head.

A **sentinel** (or **dummy**) node is a fake node that has no real value; it removes special-casing of the head/tail. It is one of the most useful interview tricks (e.g., "merge two lists," "remove nth from end").

**Ownership in modern C++.** In a hand-rolled list, each node owns the next via `std::unique_ptr<Node>`. Destroying the head then recursively frees the whole list — no manual `delete` loop, no leaks. (Beware: deep recursive destruction can overflow the stack for very long lists; an iterative destructor avoids that — shown in §7.)

### 4.6 The core linked-list operations (and why interviews love them)

- **Insert at head:** O(1). New node's `next` = old head; head = new node.
- **Insert after a known node p:** O(1).
- **Delete a known node (DLL):** O(1) by relinking `prev`/`next`.
- **Delete in an SLL:** O(1) *if you hold the previous node*; otherwise O(n) to find it.
- **Search / access by index:** O(n) — you must walk.
- **Reverse:** O(n) time, O(1) space — the canonical three-pointer dance.
- **Cycle detection (Floyd's tortoise & hare):** O(n) time, O(1) space — two pointers at different speeds meet iff there is a cycle.
- **Find middle:** slow/fast pointers; when fast reaches the end, slow is at the middle.

### 4.7 Complexity summary

| Operation | Array / `vector` | Singly LL | Doubly LL |
|-----------|------------------|-----------|-----------|
| Access by index | **O(1)** | O(n) | O(n) |
| Search (unsorted) | O(n) | O(n) | O(n) |
| Insert at front | O(n) | **O(1)** | **O(1)** |
| Insert at back | O(1)* amortized (vector) | O(1) with tail | O(1) with tail |
| Insert in middle (given position ptr) | O(n) (shift) | **O(1)** | **O(1)** |
| Delete at front | O(n) | **O(1)** | **O(1)** |
| Delete given node | O(n) | O(n)† | **O(1)** |
| Memory per element | value only | value + 1 ptr | value + 2 ptrs |
| Cache locality | **excellent** | poor | poor |

\* `vector` insert/delete at the *back* is amortized O(1); at front/middle it is O(n).
† O(1) is possible with the "copy next node's value" hack if it isn't the tail.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Array in memory (contiguous)

```text
int a[5] = {10, 20, 30, 40, 50};   // each int = 4 bytes, base B = 0x1000

 index:     0      1      2      3      4
          ┌──────┬──────┬──────┬──────┬──────┐
  value:  │  10  │  20  │  30  │  40  │  50  │
          └──────┴──────┴──────┴──────┴──────┘
 address: 0x1000 0x1004 0x1008 0x100C 0x1010
                    ▲
        a[3] lives at B + 3*4 = 0x1000 + 12 = 0x100C   (one multiply-add → O(1))
```

### 5.2 Vector: size vs capacity

```text
 vector<int> v; v.reserve(8); v = {1,2,3};

        begin                     end (=size)          end_of_storage(=capacity)
          │                        │                         │
          ▼                        ▼                         ▼
        ┌────┬────┬────┬─────┬─────┬─────┬─────┬─────┐
        │  1 │  2 │  3 │  ?  │  ?  │  ?  │  ?  │  ?  │   heap buffer, capacity 8
        └────┴────┴────┴─────┴─────┴─────┴─────┴─────┘
          used = size (3)      unused capacity (5)

 push_back when size==capacity → allocate 2x buffer, move elements, free old.
```

### 5.3 C-string layout with the null terminator

```text
 char s[] = "cat";     // 4 bytes, NOT 3!

          ┌─────┬─────┬─────┬──────┐
   value: │ 'c' │ 'a' │ 't' │ '\0' │
          └─────┴─────┴─────┴──────┘
 index:      0     1     2     3
 strlen(s) = 3   (stops at '\0'),   sizeof(s) = 4  (counts the terminator)
```

### 5.4 Singly linked list

```text
 head
  │
  ▼
┌─────┬───┐   ┌─────┬───┐   ┌─────┬───┐
│  1  │ ●─┼──►│  2  │ ●─┼──►│  3  │ ✗ │   ✗ = nullptr
└─────┴───┘   └─────┴───┘   └─────┴───┘
  node          node          node
 [val|next]   [val|next]    [val|next]
```

### 5.5 Doubly linked list

```text
        ┌──────────┐        ┌──────────┐        ┌──────────┐
 head ─►│prev✗│1│●─┼──────► │●─│2│●─────┼──────► │●─│3│next✗│◄─ tail
        └──────────┘◄───────┼──────────┼◄───────┼──────────┘
                     each node stores prev AND next → walk both directions
```

### 5.6 Reversing a singly linked list (three-pointer dance)

```text
 Goal: 1 → 2 → 3 → ∅   becomes   3 → 2 → 1 → ∅

 prev=∅  curr=1→2→3→∅
 step: save next; point curr->next back to prev; advance prev, curr

  prev  curr  next
   ∅ ─── 1 ─── 2 ─── 3 ─── ∅
        (1) next=2; 1->∅; prev=1; curr=2
  ∅◄─1   2 ─── 3 ─── ∅
        (2) next=3; 2->1; prev=2; curr=3
  ∅◄─1◄─2   3 ─── ∅
        (3) next=∅; 3->2; prev=3; curr=∅   → stop, new head = prev = 3
  ∅◄─1◄─2◄─3   (curr==∅)
 result: 3 → 2 → 1 → ∅
```

### 5.7 Floyd's cycle detection (tortoise & hare)

```text
 slow moves 1 step, fast moves 2 steps.

 1 → 2 → 3 → 4 → 5
             ▲       │
             └───────┘   (5 points back to 3 → cycle)

 If a cycle exists, fast eventually "laps" slow and they land on the SAME node.
 If fast reaches ∅, there is NO cycle.
```

---

## 6. Syntax Reference

```cpp
// ---- C-style arrays ----
int a[5];                       // uninitialized (indeterminate values)
int b[5] = {1, 2, 3};           // {1,2,3,0,0}  (rest zero-initialized)
int c[]  = {1, 2, 3};           // size deduced = 3
int m[2][3] = {{1,2,3},{4,5,6}};// 2D array (row-major)
constexpr std::size_t n = std::size(b);   // C++17: size WITHOUT decay

// ---- std::array (fixed size, value semantics) ----
#include <array>
std::array<int, 4> arr = {1, 2, 3, 4};
arr.size();  arr[0];  arr.at(0);  arr.front();  arr.back();  arr.data();

// ---- std::vector (dynamic) ----
#include <vector>
std::vector<int> v;             // empty
std::vector<int> w(5, 7);       // {7,7,7,7,7}
v.push_back(1);  v.emplace_back(2);
v.pop_back();
v.reserve(100);                 // pre-allocate capacity (no size change)
v.resize(10);                   // change size (fills with 0)
v.insert(v.begin()+1, 99);      // O(n)
v.erase(v.begin());             // O(n)
v.size();  v.capacity();  v.empty();  v.clear();

// ---- std::string ----
#include <string>
std::string s = "hello";
s.size();  s.length();  s += " world";  s.substr(0, 5);
s.find("wor");  s.c_str();  s[0];  s.at(0);
#include <string_view>
std::string_view sv = s;        // non-owning view (C++17)

// ---- std::list (doubly linked) & forward_list (singly) ----
#include <list>
std::list<int> dl = {1,2,3};    dl.push_front(0);  dl.push_back(4);
#include <forward_list>
std::forward_list<int> fl = {1,2,3};  fl.push_front(0);
```

---

## 7. Worked Examples (Copyable, Compilable)

> Unless noted, compile every example with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — Array addressing and the `a[i] == *(a+i)` identity

```cpp
// arr_identity.cpp
#include <iostream>

int main() {
    int a[5] = {10, 20, 30, 40, 50};
    std::cout << "a[3]      = " << a[3]      << '\n';
    std::cout << "*(a + 3)  = " << *(a + 3)  << '\n';
    std::cout << "3[a]      = " << 3[a]      << '\n';   // legal, == a[3]
    std::cout << "byte gap  = " << reinterpret_cast<char*>(&a[1])
                                  - reinterpret_cast<char*>(&a[0]) << '\n';
    return 0;
}
```

Expected output:

```text
a[3]      = 40
*(a + 3)  = 40
3[a]      = 40
byte gap  = 4
```

### Example 2 — Array decay loses the size; `std::array`/`std::vector` do not

```cpp
// decay.cpp
#include <iostream>
#include <array>
#include <vector>

void takesArray(int arr[]) {                 // really int*
    std::cout << "inside fn, sizeof(arr) = " << sizeof(arr)
              << " (a pointer, size LOST)\n";
}

int main() {
    int a[10];
    std::cout << "in main, sizeof(a) = " << sizeof(a) << " bytes\n"; // 40
    takesArray(a);

    std::array<int, 10> sa{};
    std::vector<int> v(10);
    std::cout << "std::array knows size:  " << sa.size() << '\n';
    std::cout << "std::vector knows size: " << v.size() << '\n';
    return 0;
}
```

Expected output (64-bit, pointer = 8 bytes):

```text
in main, sizeof(a) = 40 bytes
inside fn, sizeof(arr) = 8 (a pointer, size LOST)
std::array knows size:  10
std::vector knows size: 10
```

### Example 3 — Vector growth: watch capacity double

```cpp
// vector_growth.cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v;
    std::size_t lastCap = 0;
    for (int i = 0; i < 10; ++i) {
        v.push_back(i);
        if (v.capacity() != lastCap) {
            std::cout << "size=" << v.size()
                      << "  capacity=" << v.capacity() << "  (grew)\n";
            lastCap = v.capacity();
        }
    }
    return 0;
}
```

Expected output (libstdc++ doubles; exact steps may vary by library but the *doubling shape* is universal):

```text
size=1  capacity=1  (grew)
size=2  capacity=2  (grew)
size=3  capacity=4  (grew)
size=5  capacity=8  (grew)
size=9  capacity=16  (grew)
```

### Example 4 — `std::string`, SSO, and `string_view`

```cpp
// strings.cpp
#include <iostream>
#include <string>
#include <string_view>

static void report(const std::string& s) {
    std::cout << '"' << s << "\" size=" << s.size()
              << " capacity=" << s.capacity() << '\n';
}

int main() {
    std::string small = "cat";                    // fits in SSO buffer
    std::string big   = "a very long string that will not fit inline!!";
    report(small);
    report(big);

    std::string_view sv{big};                     // no copy, no allocation
    std::cout << "view of first word: " << sv.substr(0, 6) << '\n';
    return 0;
}
```

Expected output (capacities are library-defined; small string's capacity is the SSO buffer size, e.g. 15 on libstdc++):

```text
"cat" size=3 capacity=15
"a very long string that will not fit inline!!" size=45 capacity=45
view of first word: a very
```

### Example 5 — A complete singly linked list with RAII (`unique_ptr`)

```cpp
// sll.cpp
#include <iostream>
#include <memory>
#include <utility>

struct Node {
    int value;
    std::unique_ptr<Node> next;   // owns the rest of the list
    explicit Node(int v) : value(v), next(nullptr) {}
};

class SinglyList {
    std::unique_ptr<Node> head;
    Node* tail = nullptr;         // non-owning, for O(1) push_back
    std::size_t count = 0;
public:
    void push_front(int v) {
        auto n = std::make_unique<Node>(v);
        if (!head) tail = n.get();
        n->next = std::move(head);
        head = std::move(n);
        ++count;
    }
    void push_back(int v) {
        auto n = std::make_unique<Node>(v);
        Node* raw = n.get();
        if (!head) { head = std::move(n); tail = raw; }
        else       { tail->next = std::move(n); tail = raw; }
        ++count;
    }
    std::size_t size() const { return count; }

    void print() const {
        for (const Node* p = head.get(); p; p = p->next.get())
            std::cout << p->value << " -> ";
        std::cout << "null\n";
    }

    // Iterative destruction avoids deep recursion (stack overflow) on long lists.
    ~SinglyList() {
        while (head) head = std::move(head->next);
    }
};

int main() {
    SinglyList list;
    list.push_back(1);
    list.push_back(2);
    list.push_front(0);
    list.print();
    std::cout << "size = " << list.size() << '\n';
    return 0;
}
```

Expected output:

```text
0 -> 1 -> 2 -> null
size = 3
```

### Example 6 — Reverse a linked list (raw-pointer core, the interview classic)

```cpp
// reverse_list.cpp
#include <iostream>

struct Node { int val; Node* next; };

Node* reverse(Node* head) {
    Node* prev = nullptr;
    Node* curr = head;
    while (curr) {
        Node* nxt = curr->next;   // 1. remember the rest
        curr->next = prev;        // 2. flip the link
        prev = curr;              // 3. advance prev
        curr = nxt;               // 4. advance curr
    }
    return prev;                  // new head
}

int main() {
    Node c{3, nullptr}, b{2, &c}, a{1, &b};   // 1 -> 2 -> 3
    Node* h = reverse(&a);
    for (Node* p = h; p; p = p->next) std::cout << p->val << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
3 2 1
```

### Example 7 — Cycle detection + middle + merge (Floyd + sentinel)

```cpp
// list_algos.cpp
#include <iostream>

struct Node { int val; Node* next; };

bool hasCycle(Node* head) {
    Node* slow = head;
    Node* fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return true;
    }
    return false;
}

Node* middle(Node* head) {
    Node* slow = head;
    Node* fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next; }
    return slow;                       // for even length, returns second middle
}

// Merge two sorted lists using a dummy (sentinel) node to avoid head special-casing.
Node* mergeSorted(Node* a, Node* b) {
    Node dummy{0, nullptr};
    Node* tail = &dummy;
    while (a && b) {
        if (a->val <= b->val) { tail->next = a; a = a->next; }
        else                  { tail->next = b; b = b->next; }
        tail = tail->next;
    }
    tail->next = a ? a : b;            // attach whatever remains
    return dummy.next;
}

int main() {
    // list A: 1 -> 3 -> 5 ; list B: 2 -> 4 -> 6
    Node a3{5,nullptr}, a2{3,&a3}, a1{1,&a2};
    Node b3{6,nullptr}, b2{4,&b3}, b1{2,&b2};

    std::cout << "A has cycle? " << std::boolalpha << hasCycle(&a1) << '\n';
    std::cout << "middle of A = " << middle(&a1)->val << '\n';

    Node* m = mergeSorted(&a1, &b1);
    for (Node* p = m; p; p = p->next) std::cout << p->val << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
A has cycle? false
middle of A = 3
1 2 3 4 5 6
```

### Example 8 — Remove the N-th node from the end (two-pointer gap)

```cpp
// remove_nth.cpp
#include <iostream>

struct Node { int val; Node* next; };

Node* removeNthFromEnd(Node* head, int n) {
    Node dummy{0, head};
    Node* fast = &dummy;
    Node* slow = &dummy;
    for (int i = 0; i < n; ++i) fast = fast->next;   // open a gap of n
    while (fast->next) { fast = fast->next; slow = slow->next; }
    slow->next = slow->next->next;                   // unlink target
    return dummy.next;
}

int main() {
    Node e{5,nullptr}, d{4,&e}, c{3,&d}, b{2,&c}, a{1,&b}; // 1..5
    Node* h = removeNthFromEnd(&a, 2);                     // remove '4'
    for (Node* p = h; p; p = p->next) std::cout << p->val << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
1 2 3 5
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 6 — `reverse`** on `1 → 2 → 3 → ∅`.

Initial: `prev = ∅`, `curr = 1`.

| Iter | Before | `nxt = curr->next` | `curr->next = prev` | `prev = curr` | `curr = nxt` |
|------|--------|--------------------|---------------------|---------------|--------------|
| 1 | prev=∅, curr=1 | nxt=2 | 1→∅ | prev=1 | curr=2 |
| 2 | prev=1, curr=2 | nxt=3 | 2→1 | prev=2 | curr=3 |
| 3 | prev=2, curr=3 | nxt=∅ | 3→2 | prev=3 | curr=∅ |

Loop condition `while(curr)` is now false (`curr==∅`). Return `prev = 3`. Following links from 3: `3→2→1→∅`. Reversed correctly, **O(n)** time (each node visited once), **O(1)** space (three pointers only).

**Why the `nxt` save is mandatory:** the moment we execute `curr->next = prev`, the original link to the *next* node is destroyed. Without saving it first into `nxt`, we would lose the rest of the list — a classic bug interviewers watch for.

Now trace **Example 8 — `removeNthFromEnd(head, 2)`** on `1→2→3→4→5` (remove the 2nd-from-end = node `4`):

1. `dummy → 1→2→3→4→5`. `fast=slow=dummy`.
2. Advance `fast` **n=2** steps: `fast` now at node `2`. Gap between `fast` and `slow` is 2 nodes.
3. Move both until `fast->next == ∅`:
   - fast:2→3, slow:dummy→1
   - fast:3→4, slow:1→2
   - fast:4→5, slow:2→3  → `fast->next` is ∅, stop.
4. `slow` is at node `3`, whose `next` is the target `4`. `slow->next = slow->next->next` skips `4`, linking `3→5`.
5. Return `dummy.next = 1`. Result `1→2→3→5`.

The invariant "the gap is exactly n" guarantees that when `fast` hits the last node, `slow` sits **just before** the target — no length computation needed. That is the elegance of the two-pointer gap.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++17/20) |
|--------|-------------------|-------------------|
| Dynamic array | `new int[n]` + manual `delete[]` | `std::vector<int>` (RAII, no leaks) |
| Fixed array size query | `sizeof(a)/sizeof(a[0])` (breaks on decay) | `std::size(a)` / `std::ssize(a)` (C++17/20) |
| Node ownership | raw `Node*` + manual `delete` loop | `std::unique_ptr<Node> next` (auto-free) |
| String param (read-only) | `const std::string&` (may still copy from `const char*`) | `std::string_view` (zero-copy) |
| Iterate | index `for(int i=0;i<n;++i)` | range-`for`: `for (auto& x : v)` |
| Null | `NULL` (often `0`) | `nullptr` (typed) |
| Erase-remove | `v.erase(std::remove(...), v.end())` | C++20 `std::erase`/`std::erase_if(v, pred)` |
| Bounds safety | none | `.at()`, and C++20/23 `std::span` for safe views |

Modern one-liner that used to be a two-liner:

```cpp
#include <vector>
std::vector<int> v = {1,2,3,2,1};
std::erase(v, 2);          // C++20: v == {1,3,1}
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Dynamic array | `std::vector<T>` | manual `malloc`/`realloc` | `ArrayList<T>` | `Vec<T>` | `list` |
| Fixed array | `std::array<T,N>` / `T[N]` | `T[N]` | `T[]` | `[T; N]` | (use `array` module / `list`) |
| Bounds checking | no (`[]`), yes (`.at()`) | no | **yes** (throws) | **yes** (panics), `get()` returns `Option` | **yes** (IndexError) |
| String | `std::string` (mutable) | `char*` + `'\0'` | `String` (immutable) | `String`/`&str` | `str` (immutable) |
| Linked list | `std::list` / `forward_list` | hand-rolled | `LinkedList<T>` | `std::collections::LinkedList` (rarely used) | `collections.deque` |
| Ownership of nodes | `unique_ptr` / raw | manual | GC | ownership + `Box`/`Rc` | GC |
| Contiguity guaranteed | `vector`/`array`: yes | array: yes | `ArrayList`: yes | `Vec`: yes | `list` stores pointers to objects (not contiguous values) |

**Big picture:** C++ gives you the raw contiguous model *and* safe wrappers, and makes you choose. Java/Python favor safety and hide the pointers; Rust enforces ownership at compile time so its safe wrappers cost nothing. Python's `list` is an array **of object pointers**, not of packed values — which is why numeric work uses NumPy arrays (contiguous, C-like) instead.

---

## 11. Compiler Behavior & Memory Implications

- **`sizeof` an array** = `N * sizeof(T)`; **`sizeof` a pointer** = 8 (64-bit). This difference *is* array decay in one line.
- **Node size & padding:** `struct Node { int value; Node* next; };` on a 64-bit system is typically **16 bytes**, not 12: the `int` (4 bytes) is followed by **4 bytes of padding** so the 8-byte pointer is 8-byte aligned (see Ch 16). A DLL node with two pointers is ~24 bytes to hold one `int` — huge overhead vs an array's 4 bytes/element.
- **Cache lines.** Memory is fetched in 64-byte **cache lines**. An array of ints packs 16 ints per line, so scanning is nearly free after the first miss. Linked-list nodes are scattered across the heap → each `->next` is likely a **cache miss** (tens to hundreds of cycles). This is why "O(1) insert" lists routinely lose to "O(n) insert" vectors in real benchmarks.
- **`std::string` layout** (libstdc++): a pointer, a size, and a 16-byte union that is either the SSO buffer or the heap capacity → `sizeof(std::string)` is typically **32 bytes**.
- **`std::vector` layout:** three pointers → typically **24 bytes** on the stack, with the data on the heap.
- **`unique_ptr<Node>` recursion:** the default (compiler-generated) destructor destroys the chain recursively (`~Node` destroys `next`, which destroys *its* `next`, …). For a million-node list this can overflow the stack — hence the **iterative destructor** in Example 5.

---

## 12. Performance Considerations

- **Prefer `std::vector` by default.** Its contiguity makes it faster than `std::list` for almost all workloads, including many "lots of insertions" cases, because cache locality dominates constant factors.
- **`reserve()` when the size is known.** It converts N reallocations into one, and eliminates iterator invalidation during the fill.
- **`emplace_back` vs `push_back`:** `emplace_back` constructs in place from the arguments, avoiding a temporary; use it when constructing non-trivial elements.
- **Avoid `vector<bool>`** when you need real `bool&` — it is a space-optimized bitset proxy, not a normal container of `bool`.
- **String concatenation in a loop:** `s += piece` is amortized fine, but building with `std::string`'s `reserve` or `std::ostringstream` avoids repeated growth; never do `s = s + piece` in a hot loop (creates a new string each time).
- **`std::list` is justified** only when you need *stable* iterators/pointers that survive insertions/deletions, or O(1) splicing of sublists (`splice`), or O(1) erase mid-sequence *while iterating*.
- **Measure.** Use `-O2`, and time with `<chrono>`; Big-O predicts scaling, not constant factors that cache effects dominate.

---

## 13. Common Mistakes

- **Out-of-bounds access** (`a[n]` where valid indices are `0..n-1`). Off-by-one is the #1 bug. Use `.at()` while debugging.
- **Assuming `sizeof` works after decay.** Inside a function taking `int arr[]`, `sizeof(arr)` is a pointer size. Pass the length or use `std::span`/containers.
- **Losing the head** of a linked list during manipulation (forgetting to save `next` before rewiring). Always save the pointer you are about to overwrite.
- **Dangling pointers after `vector` reallocation.** A pointer/iterator taken before `push_back` may dangle after growth. Re-fetch after modifications, or `reserve` first.
- **Forgetting the null terminator** when sizing C-string buffers (`char buf[strlen(s)]` overflows by one — needs `+1`).
- **Deleting a node in an SLL without the predecessor**, or deleting while iterating and then using the freed pointer (use-after-free).
- **Recursive linked-list destruction** overflowing the stack on long lists (use iterative teardown).
- **Comparing C-strings with `==`** (`s1 == s2` compares *pointers*, not contents; use `std::string` or `strcmp`).
- **Mixing signed/unsigned** in loops: `for (int i = 0; i < v.size(); ...)` warns and can misbehave; use `std::size_t` or `std::ssize(v)`.
- **Modifying a container while range-iterating it** (invalidates the loop).

---

## 14. Best Practices & Coding Standards

- **Default to `std::vector`/`std::string`;** reach for `std::array` when the size is a compile-time constant; use raw arrays only for C interop.
- **Pass ranges safely:** `std::span<T>` (C++20) for a non-owning contiguous view carrying its length; `std::string_view` for read-only strings.
- **Own with smart pointers:** `unique_ptr` for single-owner node chains; never hand-manage `new`/`delete` in new code (Core Guidelines **R.11**, **C.149**).
- **Prefer range-`for`** and algorithms (`std::find`, `std::sort`) over manual index loops (Core Guidelines **ES.71**).
- **Use `.at()` in code paths where an out-of-range index would be a logic bug** you want surfaced.
- **Reserve capacity** when the final size is predictable.
- **Keep node structs minimal and const-correct;** traverse with `const Node*` when not mutating.
- **Prefer `nullptr`** over `NULL`/`0` for pointer literals.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "What's the difference between an array and a linked list? When would you pick each?" — They want the **access vs insert** trade-off *and* the **cache-locality** insight (a strong signal of seniority).
- "Reverse a linked list" — expected in-place, O(1) space, with the three-pointer explanation. Often followed by "now do it recursively."
- "Detect a cycle" / "find where the cycle begins" — Floyd's algorithm; the cycle-start proof is a bonus.
- "Find the middle," "remove nth from end," "merge two sorted lists" — two-pointer and sentinel techniques.
- "Why is `push_back` O(1) if it sometimes reallocates?" — amortized analysis / geometric growth.
- "What is the small string optimization?" — signals you understand real `std::string` internals.

**Real industry usage:**

- **Vectors/arrays** are the default aggregate everywhere — buffers, matrices, batches. Game engines and HFT code obsess over contiguous layouts (**data-oriented design**) precisely for cache reasons.
- **Linked lists** appear inside allocators (free lists), OS kernels (intrusive lists for tasks), hash-table bucket chains, and LRU caches (Ch 53).
- **`string_view`/`span`** are now the idiomatic way to pass data without copying in modern C++ codebases.

---

## 16. FAQs

**Q: Is `std::vector` guaranteed contiguous?**
A: Yes since C++03/11 — `&v[0] + i == &v[i]`, so you can hand `v.data()` to C APIs.

**Q: Does `std::string` include the null terminator in `size()`?**
A: No. `size()` counts characters; the `'\0'` is stored *past* the end so `c_str()` is O(1), but it is not counted.

**Q: When does a `vector` invalidate iterators?**
A: On reallocation (any growth past `capacity()`), and `insert`/`erase` invalidate iterators at/after the modification point. `push_back` without reallocation invalidates only the `end()` iterator.

**Q: `std::list` vs `std::vector` — which is faster for many insertions?**
A: Usually still `vector`, unless you already hold the position *and* elements are expensive to move *and* you need stable references. Benchmark; cache locality almost always favors `vector`.

**Q: Why not always use `std::list` since inserts are O(1)?**
A: Each node is a separate heap allocation with pointer overhead and poor locality. The O(1) is real but the constant factor and cache misses make it slower in practice for most tasks.

**Q: How do I find where a cycle *begins* (not just detect it)?**
A: After tortoise/hare meet, reset one pointer to the head and advance both one step at a time; they meet at the cycle's entry (Floyd's second phase).

**Q: `char*` vs `std::string` — which should a function take?**
A: For read-only, take `std::string_view` (accepts both). For ownership/mutation, take `std::string`. Avoid raw `char*` in new C++ except for C interop.

**Q: Is recursion or iteration better to reverse a list?**
A: Iteration: O(1) space. Recursion is elegant but O(n) stack space and risks overflow on long lists.

---

## 17. Exercises

> Solutions are in [§17.7 Answer Key](#177-answer-key). Attempt them before peeking.

### 17.1 Multiple Choice (20)

1. Random access `a[i]` on an array is:
   A) O(n) B) O(log n) C) O(1) D) O(n log n)
2. `a[i]` is defined in C++ as:
   A) `a.at(i)` B) `*(a + i)` C) `a + i` D) `&a[i]`
3. Passing `int a[10]` to `void f(int a[])` inside `f`, `sizeof(a)` is:
   A) 40 B) 10 C) size of a pointer (e.g. 8) D) 1
4. `std::vector::push_back` is:
   A) always O(1) B) always O(n) C) amortized O(1) D) O(log n)
5. Reversing a singly linked list in place uses:
   A) O(n) extra space B) O(1) extra space C) O(log n) D) recursion only
6. Floyd's cycle detection uses:
   A) a hash set B) two pointers at different speeds C) sorting D) a stack
7. Which knows its own size?
   A) C-style array after decay B) `std::array` C) `int*` D) none
8. `std::string`'s SSO stores short strings:
   A) always on the heap B) inline in the object (no heap) C) in static memory D) in a global pool
9. `sizeof("cat")` equals:
   A) 3 B) 4 C) 1 D) implementation-defined
10. Deleting a known node in a **doubly** linked list is:
    A) O(n) B) O(1) C) O(log n) D) impossible
11. Deleting a known node in a **singly** linked list without the predecessor is generally:
    A) O(1) always B) O(n) to find prev (or O(1) copy-next hack if not tail) C) O(log n) D) impossible
12. `std::vector` invalidates all iterators when:
    A) you read it B) it reallocates on growth C) you call `size()` D) never
13. To pass a read-only string without copying, prefer:
    A) `std::string` by value B) `char*` C) `std::string_view` D) `std::vector<char>`
14. `std::list` is implemented as a:
    A) dynamic array B) doubly linked list C) hash table D) tree
15. Which is cache-friendliest to scan?
    A) `std::list` B) `std::forward_list` C) `std::vector` D) a tree
16. `v.reserve(100)` changes:
    A) size to 100 B) capacity to ≥100, size unchanged C) both to 100 D) nothing
17. The dummy/sentinel node technique is used to:
    A) save memory B) avoid special-casing the head C) speed up access D) sort faster
18. Finding the middle of a list with two pointers works because:
    A) fast moves 2× slow, so slow is at half when fast ends B) it sorts first C) it uses a hash D) recursion
19. `std::size(arr)` (C++17) on a real array returns:
    A) pointer size B) the element count without decay C) bytes D) 1
20. Which container guarantees contiguous storage?
    A) `std::list` B) `std::forward_list` C) `std::vector` D) `std::map`

### 17.2 Output Prediction (10)

State the output (or the error).

1.
```cpp
#include <iostream>
int main(){ int a[3]={1,2,3}; std::cout << a[2] << *(a+0) << 1[a]; }
```
2.
```cpp
#include <iostream>
int main(){ int a[5]={1,2}; std::cout << a[3]; }   // note the value's origin
```
3.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> v{1,2,3}; v.push_back(4); std::cout << v.size() << v[3]; }
```
4.
```cpp
#include <iostream>
#include <cstring>
int main(){ char s[]="hello"; std::cout << sizeof(s) << ' ' << std::strlen(s); }
```
5.
```cpp
#include <iostream>
#include <string>
int main(){ std::string s="ab"; s+="cd"; std::cout << s << s.size(); }
```
6.
```cpp
#include <iostream>
struct N{int v;N*n;};
int main(){ N c{3,nullptr},b{2,&c},a{1,&b}; N*p=&a; int s=0; while(p){s+=p->v;p=p->n;} std::cout<<s; }
```
7.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> v(3,7); std::cout << v[0] << v[1] << v[2] << v.size(); }
```
8.
```cpp
#include <iostream>
int main(){ const char* a="hi"; const char* b="hi"; std::cout << (a==b); } // may vary
```
9.
```cpp
#include <iostream>
#include <string>
int main(){ std::string s="hello"; std::cout << s.substr(1,3); }
```
10.
```cpp
#include <iostream>
#include <vector>
int main(){ std::vector<int> v{1,2,3,4,5}; v.erase(v.begin()+2); for(int x:v)std::cout<<x; }
```

### 17.3 Debugging (10)

Find the bug, name the failure, and fix it.

1. `for (std::size_t i = 0; i <= v.size(); ++i) sum += v[i];` — reads garbage/crashes. Why?
2. `int* p = &v[0]; v.push_back(x); std::cout << *p;` — sometimes wrong. Why?
3. Reversing: `while(curr){curr->next=prev;prev=curr;curr=curr->next;}` — infinite loop / lost list. Fix?
4. `char buf[strlen(s)]; strcpy(buf, s);` — buffer overflow. Fix?
5. `if (s1 == s2)` where both are `char*` — compares wrong thing. Fix?
6. Node struct `struct N{int v; unique_ptr<N> next;};` with a 1,000,000-node list crashes on destruction. Why & fix?
7. `Node* n = new Node; /* use */ ` in an SLL delete loop `while(head){delete head; head=head->next;}` — use-after-free. Fix?
8. `std::vector<int> v; v[0]=5;` — UB. Fix?
9. `for (auto x : v) if (x==2) v.push_back(9);` — crash/UB. Why?
10. `std::string_view sv = std::string("temp"); std::cout << sv;` — dangling. Why & fix?

### 17.4 Coding (10)

1. Implement `int getWithBounds(const std::vector<int>&, int i)` returning the element or throwing on bad index (use `.at`).
2. Write `bool isPalindrome(std::string_view)` using two pointers, O(1) extra space.
3. Implement in-place array reversal for a `std::vector<int>` (two-pointer swap).
4. Merge two sorted `std::vector<int>` into a new sorted vector, O(n+m).
5. Implement `Node* reverse(Node*)` recursively.
6. Find the cycle *start* node (return `nullptr` if none) using Floyd phase 2.
7. Remove all nodes with a given value from an SLL using a dummy head.
8. Implement `push_front`, `pop_front`, and `front` on a minimal SLL with correct size tracking.
9. Rotate a `std::vector<int>` right by `k` (handle `k > n`) using `std::rotate` and also by reversal.
10. Detect if two singly linked lists **intersect** (share a suffix) and return the intersection node.

### 17.5 Advanced Coding (5)

1. Implement a templated, RAII singly linked list `List<T>` with `push_front`, `push_back` (O(1) tail), `size`, iterator support (`begin`/`end`) so `for (auto& x : list)` works, and an **iterative** destructor.
2. Reverse a linked list in **groups of k** (leave a trailing remainder < k unchanged), O(n) time, O(1) space.
3. Implement an LRU-friendly building block: a doubly linked list supporting O(1) `moveToFront(node)` and `removeTail()` (foundation for Ch 53).
4. Given a linked list, reorder it as `L0 → Ln → L1 → Ln-1 → …` in O(n) time, O(1) space (find middle, reverse second half, weave).
5. Implement `std::vector`-like `MyVector<T>` with `push_back` (geometric growth), `operator[]`, `size`, `capacity`, correct copy/move (Rule of Five), using `::operator new`/placement-new.

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "You must store 10 million integers and mostly do random reads plus occasional appends. Array or list? Justify with memory *and* cache reasoning."
2. **(Meta-style)** "Given the head of a linked list, detect a cycle and return the node where it starts. Walk me through the math of Floyd's algorithm."
3. **(Amazon-style)** "Merge k sorted linked lists efficiently." *(Expected: min-heap or divide-and-conquer; ties into Ch 49.)*
4. **(Bloomberg/HFT-style)** "Our tick buffer uses `std::list`. Latency is bad. What would you change and why?" *(Expected: switch to contiguous `vector`/ring buffer for cache locality.)*
5. **(Microsoft-style)** "Implement a text editor's line buffer supporting fast insert/delete at the cursor. Which structure?" *(Discuss gap buffer / doubly linked list of lines / rope trade-offs.)*

### 17.7 Answer Key

**MCQ:** 1‑C, 2‑B, 3‑C, 4‑C, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑C, 14‑B, 15‑C, 16‑B, 17‑B, 18‑A, 19‑B, 20‑C.

**Output Prediction:**
1. `311` — `a[2]=3`, `*(a+0)=1`, `1[a]=a[1]=2`? Wait: prints `a[2]`, `*(a+0)`, `1[a]` = `3`,`1`,`2` → **`312`**. *(Correction: output is `312`.)*
2. Prints `a[3]` which is **`0`** — only first two were set; the braced init zero-fills the rest, so `a[3]==0` (defined, not garbage, because of aggregate zero-init).
3. `44` — size is 4, `v[3]` is 4.
4. `6 5` — `sizeof` counts the `'\0'` (6), `strlen` does not (5).
5. `abcd4`.
6. `6` — 1+2+3.
7. `7773` — three 7s, size 3.
8. Implementation-defined: often `1` because identical string literals may be pooled; do **not** rely on it.
9. `ell` — substring starting at index 1, length 3.
10. `1245` — erased the element at index 2 (value 3).

**Debugging:**
1. `i <= size()` reads `v[size()]`, one past the end → UB. Use `i < v.size()`.
2. `push_back` may reallocate, so `p` dangles. Re-fetch `&v[0]` after, or `reserve` first.
3. `curr->next=prev` before saving the next destroys the link → you never advance correctly. Save `Node* nxt=curr->next;` first.
4. Buffer is one byte short (no room for `'\0'`). Use `char buf[strlen(s)+1];` (or better, `std::string`).
5. `char*` `==` compares addresses. Use `std::strcmp(s1,s2)==0` or use `std::string`.
6. Recursive `unique_ptr` destructor overflows the stack. Add an iterative destructor that unlinks nodes in a loop (`while(head) head=std::move(head->next);`).
7. `delete head; head=head->next;` reads freed memory. Save `Node* nxt=head->next;` *before* `delete head;`.
8. Empty vector has no element 0. `push_back`/`resize` first, or use `v.at(0)` to get a thrown exception instead of UB.
9. `push_back` during range-for can reallocate and invalidate the loop's iterators → UB. Collect indices/values first, or iterate a copy.
10. The temporary `std::string` dies at the end of the full expression, leaving `sv` dangling. Bind the string to a named variable that outlives `sv`.

**Coding (reference solutions):**

1.
```cpp
int getWithBounds(const std::vector<int>& v, int i){ return v.at(static_cast<std::size_t>(i)); } // throws std::out_of_range
```
2.
```cpp
bool isPalindrome(std::string_view s){
    for (std::size_t i=0, j=s.size(); i<j; ++i){ --j; if (s[i]!=s[j]) return false; }
    return true;
}
```
3.
```cpp
void reverseVec(std::vector<int>& v){
    for (std::size_t i=0,j=v.size(); i+1<j+1 && i<j; ++i){ --j; std::swap(v[i],v[j]); }
}
// simpler: std::reverse(v.begin(), v.end());
```
4.
```cpp
std::vector<int> mergeSortedVec(const std::vector<int>& a,const std::vector<int>& b){
    std::vector<int> out; out.reserve(a.size()+b.size());
    std::size_t i=0,j=0;
    while(i<a.size()&&j<b.size()) out.push_back(a[i]<=b[j]?a[i++]:b[j++]);
    while(i<a.size()) out.push_back(a[i++]);
    while(j<b.size()) out.push_back(b[j++]);
    return out;
}
```
5.
```cpp
Node* reverseRec(Node* head){
    if(!head||!head->next) return head;
    Node* newHead=reverseRec(head->next);
    head->next->next=head; head->next=nullptr;
    return newHead;
}
```
6.
```cpp
Node* cycleStart(Node* head){
    Node* slow=head; Node* fast=head;
    while(fast&&fast->next){ slow=slow->next; fast=fast->next->next;
        if(slow==fast){ Node* p=head; while(p!=slow){p=p->next;slow=slow->next;} return p; } }
    return nullptr;
}
```
7.
```cpp
Node* removeAll(Node* head,int target){
    Node dummy{0,head}; Node* p=&dummy;
    while(p->next){ if(p->next->val==target) p->next=p->next->next; else p=p->next; }
    return dummy.next;  // (raw-pointer sketch; free nodes if heap-allocated)
}
```
8. Minimal SLL: keep `head` and `count`; `push_front` inserts before head (++count); `pop_front` advances head (--count); `front` returns `head->val` (guard empty). See Example 5 for the RAII version.
9.
```cpp
void rotateRight(std::vector<int>& v,int k){
    if(v.empty()) return; k%= (int)v.size(); if(k<0)k+=v.size();
    std::rotate(v.begin(), v.end()-k, v.end());
}
// by reversal: reverse whole, reverse first k, reverse rest.
```
10.
```cpp
Node* intersection(Node* a, Node* b){        // O(m+n) time, O(1) space
    Node* pa=a; Node* pb=b;
    while(pa!=pb){ pa = pa ? pa->next : b; pb = pb ? pb->next : a; }
    return pa;  // meets at intersection or both become nullptr
}
```

**Advanced (sketches):**
1. Template `List<T>` with node `struct Node{T v; std::unique_ptr<Node> next;}`, a raw `Node* tail`, and a forward iterator class exposing `operator++/*/!=`. Iterative destructor as in Example 5. Range-for works once `begin()/end()` return the iterator type.
2. **Reverse in groups of k:** count k nodes ahead; if fewer than k remain, stop. Reverse the k-block with the three-pointer method, recursively/iteratively attach to the reversed tail of the previous block. O(n), O(1).
3. DLL with head/tail sentinels: `moveToFront` = unlink (`node->prev->next=node->next; node->next->prev=node->prev`) then insert after head sentinel; `removeTail` = the node before the tail sentinel. Both O(1). This is the exact backbone of the Ch 53 LRU cache.
4. **Reorder L0→Ln→L1…:** find middle (slow/fast), reverse the second half, then interleave nodes from the two halves one by one. O(n)/O(1).
5. `MyVector<T>`: hold `T* data; size_t sz, cap;`. `push_back` doubles `cap` (allocate via `::operator new`, `std::uninitialized_move`/placement-new elements, destroy + free old). Implement copy ctor (deep), move ctor (steal + null out source), copy/move assignment (copy-and-swap), destructor (destroy each element, free). This is Rule of Five in action.

---

## 18. Memory Tricks

- **"Array = Address arithmetic"** — both start with A; `B + i*S` is the whole idea.
- **"List = Leapfrog"** — you can only hop node-to-node; no teleporting to index i.
- **"Save-Flip-Advance-Advance"** for reversing: save `next`, flip `curr->next`, advance `prev`, advance `curr`.
- **"Tortoise & Hare"** for cycles: slow 1, fast 2; they meet ⇒ cycle.
- **"Gap of n, then walk to the wall"** for remove-nth-from-end.
- **"Dummy dodges the head-case"** — a sentinel removes special code for the first node.
- **"Vector doubles; that's why push_back is amortized O(1)."**
- **"cat is 4"** — a 3-letter C-string is 4 bytes (the `'\0'`).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Arrays store elements contiguously, giving O(1) random access via `B + i*S`, excellent cache locality, but O(n) insertion/deletion in the middle because everything must shift. C++ offers three flavors: raw `T[N]` (decays to a pointer, loses its size), `std::array<T,N>` (fixed, size-aware, stack), and `std::vector<T>` (dynamic, heap, the default) which grows geometrically to make `push_back` amortized O(1). Strings are arrays of characters terminated by `'\0'`; `std::string` tracks length and uses the small-string optimization to avoid heap allocation for short text, while `std::string_view` gives zero-copy read-only access. Linked lists trade random access for cheap splicing: singly linked (one `next`) and doubly linked (`next` + `prev`, e.g. `std::list`) support O(1) insertion/deletion when you hold a pointer to the spot, at the cost of pointer overhead and poor cache locality. The canonical interview techniques — three-pointer reversal, tortoise-and-hare cycle detection, slow/fast middle finding, two-pointer remove-nth-from-end, and the dummy-node merge — all rely on manipulating links carefully while never losing the rest of the list. Modern C++ owns nodes with `unique_ptr` and prefers containers, `span`, and `string_view` over raw pointers.

**Pointer-based recap:**
- → **Array** = contiguous, O(1) index, O(n) middle insert, best cache locality.
- → **Decay:** `T[N]` → `T*` loses size; `std::array`/`vector` keep it.
- → **vector** grows ~2×; `push_back` amortized O(1); reallocation invalidates iterators; `reserve` to avoid.
- → **string**: chars + `'\0'`; SSO stores short strings inline; `string_view` = non-owning view.
- → **SLL**: `next` only, O(1) front ops, O(n) access; **DLL**: `next`+`prev`, O(1) delete-given-node.
- → **Reverse** = save/flip/advance/advance, O(1) space.
- → **Cycle** = tortoise & hare; **middle** = slow/fast; **remove nth** = gap of n; **merge/edge cases** = dummy node.
- → Own nodes with **unique_ptr**; use **iterative destructor** for long lists.
- → **Default to `vector`/`string`;** lists win only for stable refs / O(1) splice.

---

## 20. Revision Notes + Cheat Sheet

```text
┌───────────────── ARRAYS · STRINGS · LINKED LISTS CHEAT SHEET ─────────────────┐
│ ARRAY:  address(i) = base + i*sizeof(T)   → a[i] == *(a+i)   → O(1) access      │
│ TYPES:  T[N] (decays, no size) | std::array<T,N> (fixed, size) | vector (dyn)  │
│ VECTOR: size ≤ capacity; grows ~2x; push_back amortized O(1); reserve() to fix │
│         reallocation invalidates ALL iterators/pointers/refs                   │
│ STRING: chars + '\0'; size() excludes '\0'; SSO = short strings inline (no heap)│
│         string_view = {ptr,len} non-owning (watch lifetimes)                   │
│                                                                                │
│ COMPLEXITY        array/vector      SLL          DLL                           │
│   access[i]         O(1)            O(n)         O(n)                           │
│   push_front        O(n)            O(1)         O(1)                           │
│   push_back    O(1) amort.          O(1)*        O(1)*   (*with tail ptr)       │
│   del given node    O(n)            O(n)         O(1)                           │
│   cache locality    BEST            poor         poor                          │
│                                                                                │
│ LIST PATTERNS:                                                                 │
│   reverse: prev=∅; while(c){n=c->next; c->next=prev; prev=c; c=n;} return prev │
│   cycle:  slow+=1, fast+=2; meet ⇒ cycle; fast hits ∅ ⇒ none                    │
│   middle: slow/fast; slow at middle when fast ends                             │
│   nth-from-end: advance fast n steps, then move both to end; slow->next=skip   │
│   merge/insert edge cases: use a DUMMY (sentinel) node                         │
│                                                                                │
│ SAFETY: .at() checks bounds; std::size(a)/ssize(a); nullptr; unique_ptr nodes; │
│         iterative destructor for very long lists                              │
│ RULE:   default vector/string; array if fixed; list only for stable-ref/splice │
└────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Array access* = O(1) via base + i×size.
- *vector push_back* = amortized O(1) (geometric growth).
- *Reallocation* invalidates all iterators/pointers.
- *SSO* = short strings stored inline, no heap.
- *Reverse list* = three pointers, O(1) space.
- *Cycle* = Floyd's tortoise & hare.
- *DLL delete-given-node* = O(1); *array middle insert* = O(n).

---

*End of Chapter 45. Next: [Chapter 46 — Stacks, Queues & Deques](ch46-stacks-queues-deques.md).*
