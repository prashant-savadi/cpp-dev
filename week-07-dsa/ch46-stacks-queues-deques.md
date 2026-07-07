# Chapter 46 — Stacks, Queues & Deques

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Easy→Medium | **Expected interview time:** 15–25 min | **Importance:** 9/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 45 (Arrays & Linked Lists), Ch 25 (Container Adaptors)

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

- Define **stack (LIFO)**, **queue (FIFO)**, and **deque (double-ended)** and state the exact operations and complexities of each.
- Explain how `std::stack`, `std::queue`, and `std::priority_queue` are **container adaptors** built on top of an underlying container, and choose the right underlying container.
- Implement a stack and a queue from scratch using both an **array/ring buffer** and a **linked list**, achieving O(1) amortized operations.
- Implement a **circular buffer (ring buffer)** and explain why it is the industry-standard bounded queue.
- Explain what a **`std::deque`** is internally (a segmented array of fixed-size blocks) and why it offers O(1) push/pop at *both* ends.
- Apply stacks and queues to canonical interview problems: **balanced parentheses**, **expression evaluation (infix→postfix, RPN)**, **min-stack in O(1)**, **queue-from-two-stacks**, **stack-from-two-queues**, **sliding-window maximum (monotonic deque)**, and **BFS**.
- Reason about **amortized analysis** for the two-stacks queue.

---

## 2. Prerequisites

- **Chapter 45:** arrays, `std::vector`, singly/doubly linked lists, and their complexities.
- **Chapter 25 — Container Adaptors:** you have seen `std::stack`/`std::queue` at a usage level.
- Basic understanding of **amortized cost** (from `vector::push_back`, Ch 45 §4.3).

All structure-specific terms (LIFO, FIFO, ring buffer, monotonic deque, sentinel) are defined here.

---

## 3. Intuition & Real-World Analogy

### The problem these solve

Very often the *order* in which you remove items matters as much as storing them:

- Sometimes you want the **most recently added** item first (undo, function calls, backtracking) → a **stack**.
- Sometimes you want the **oldest** item first (print jobs, task scheduling, breadth-first search) → a **queue**.
- Sometimes you need **both ends** cheap (sliding windows, work-stealing schedulers) → a **deque**.

These three define *access discipline* on top of the linear storage from Chapter 45.

### Analogy 1 — Stack = a stack of plates (LIFO)

You add a plate on **top** and take a plate from the **top**. The last plate you put on is the first one you take off — **Last-In, First-Out**. You physically cannot grab a plate from the middle without removing the ones above it. `push` = put a plate on top; `pop` = take the top plate; `top` = look at the top plate.

### Analogy 2 — Queue = a line at a ticket counter (FIFO)

People join at the **back** and are served from the **front**. First to arrive is first served — **First-In, First-Out**. `enqueue`/`push` = join the back; `dequeue`/`pop` = serve the front; `front` = who's next.

### Analogy 3 — Deque = a double-ended lunch counter

A deque (**d**ouble-**e**nded **que**ue, pronounced "deck") lets you add or remove at **either** end cheaply. Think of a train platform where passengers can board or leave from both the front and rear doors.

### Analogy 4 — Ring buffer = a circular parking garage

A bounded queue implemented as a circle of slots with a `head` and `tail` that wrap around. When `tail` reaches the last slot, it loops back to slot 0 (modulo arithmetic). No shifting, no reallocation — the backbone of audio buffers, network rings, and lock-free queues.

> **Why they exist:** they encode a *policy* (LIFO/FIFO/both-ends) directly into the data type, so the compiler and readers can trust the discipline and you get O(1) operations tailored to that policy.

---

## 4. Complete Explanation (Theory)

### 4.1 Stack (LIFO)

A **stack** supports:

| Op | Meaning | Complexity |
|----|---------|-----------|
| `push(x)` | add `x` to the top | O(1) |
| `pop()` | remove the top | O(1) |
| `top()` / `peek()` | read the top without removing | O(1) |
| `empty()` / `size()` | state queries | O(1) |

Only the **top** is accessible. Implementations:
- **Array/vector-backed:** the "top" is the last element; `push_back`/`pop_back` are O(1) amortized. This is `std::stack`'s default via `std::deque`, but `std::vector` also works well.
- **Linked-list-backed:** push/pop at the head, O(1) each, no reallocation but pointer overhead.

**Where stacks appear:** the **call stack** (function calls/returns, local variables), expression evaluation, undo/redo, DFS, backtracking, matching brackets, the browser back button.

### 4.2 Queue (FIFO)

A **queue** supports:

| Op | Meaning | Complexity |
|----|---------|-----------|
| `push`/`enqueue(x)` | add to the back | O(1) |
| `pop`/`dequeue()` | remove from the front | O(1) |
| `front()` | read the front | O(1) |
| `back()` | read the back | O(1) |
| `empty()`/`size()` | state | O(1) |

Naively implementing a queue on a plain array is bad: removing from the front (`erase(begin())`) is O(n) because everything shifts. Two good implementations:
- **Linked list with head + tail pointers:** enqueue at tail, dequeue at head, both O(1).
- **Circular buffer (ring buffer):** a fixed array with `head`/`tail` indices that wrap modulo capacity → O(1) both, no shifting. This is the go-to for bounded queues.

`std::queue` is an adaptor over `std::deque` by default.

### 4.3 Deque (double-ended queue)

A **deque** supports O(1) `push_front`, `push_back`, `pop_front`, `pop_back`, *and* O(1) random access `[]`. `std::deque<T>` is a standalone container (not an adaptor).

**Internal structure (typical):** a **map (array) of pointers to fixed-size blocks** ("chunks"). Elements are contiguous *within* a block but blocks are scattered. This gives:
- O(1) push/pop at both ends (allocate/free a block at the end when needed),
- O(1) indexing (compute block + offset),
- but **weaker locality** than `vector` and it does **not** guarantee full contiguity, so `deque` has no `.data()` and you cannot hand it to a C API as one buffer.

**Key invalidation rule:** inserting at either *end* of a `deque` does **not** invalidate references to existing elements (unlike `vector`), though it may invalidate iterators. This is a subtle but frequently tested property.

### 4.4 Container adaptors

`std::stack`, `std::queue`, and `std::priority_queue` are **adaptors**: thin wrappers that restrict a fuller container's interface to enforce a policy.

```cpp
template <class T, class Container = std::deque<T>> class stack;   // uses back()
template <class T, class Container = std::deque<T>> class queue;   // uses front()+back()
template <class T, class Container = std::vector<T>,
          class Compare = std::less<T>> class priority_queue;      // a heap (see Ch 49)
```

You can swap the underlying container:

```cpp
std::stack<int, std::vector<int>> s;         // vector-backed stack
std::queue<int, std::list<int>>   q;         // list-backed queue
```

Requirements: a `stack` needs `back()`, `push_back()`, `pop_back()` (so `vector`, `deque`, `list` all qualify). A `queue` needs `front()`, `back()`, `push_back()`, `pop_front()` — `vector` has **no** `pop_front`, so `queue` cannot use `vector` (must use `deque` or `list`).

> **Interview gotcha:** `std::stack::pop()` returns **`void`**, not the popped value. This is deliberate — returning by value while removing could throw *after* the element is gone (exception-safety). Read with `top()` first, then `pop()`.

### 4.5 The circular buffer in detail

A ring buffer of capacity `C` uses an array `buf[C]` plus indices. Two common designs:

1. **head + tail + size counter:** unambiguous full/empty (full when `size == C`, empty when `size == 0`).
2. **head + tail, leave one slot empty:** full when `(tail+1)%C == head`; wastes one slot but avoids a counter.

Enqueue: `buf[tail] = x; tail = (tail+1) % C; ++size;`
Dequeue: `x = buf[head]; head = (head+1) % C; --size;`

The modulo makes indices wrap around, so the "logical" front/back move through the physical array cyclically. No element ever moves — hence its use in real-time systems.

### 4.6 Monotonic stack / monotonic deque

A **monotonic stack** keeps its elements sorted (increasing or decreasing); pushing a new element pops all elements that violate the order first. It solves "next greater element," "largest rectangle in histogram," and "daily temperatures" in **O(n)** total (amortized O(1) per element, since each is pushed and popped at most once).

A **monotonic deque** generalizes this for the **sliding-window maximum/minimum**: maintain a deque of indices whose values are monotonic; the window max is always at the front. O(n) total.

### 4.7 Building one structure from another (classic interview)

- **Queue from two stacks:** an `in` stack and an `out` stack. Push onto `in`. To pop/front, if `out` is empty, pour all of `in` into `out` (reversing order), then pop from `out`. **Amortized O(1)** per operation — each element is moved between stacks at most once.
- **Stack from two queues:** either make `push` O(n) (rotate) or `pop` O(n). No amortized O(1) both — a good discussion point.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 Stack (LIFO) — grows upward

```text
        push(30)                pop() -> 30
   top ─► ┌────┐            top ─► ┌────┐
          │ 30 │                   │ 20 │
          ├────┤                   ├────┤
          │ 20 │                   │ 10 │
          ├────┤                   └────┘
          │ 10 │
          └────┘
   Last In (30) is First Out.
```

### 5.2 Queue (FIFO)

```text
 enqueue at BACK ─────────────────────► dequeue from FRONT
                 ┌────┬────┬────┬────┐
   push 40 ───►  │ 10 │ 20 │ 30 │ 40 │  ───► pop returns 10
                 └────┴────┴────┴────┘
   front            ▲                 ▲  back
   First In (10) is First Out.
```

### 5.3 Circular (ring) buffer

```text
 capacity C = 6, head=1, tail=4, size=3   (elements at indices 1,2,3)

   index:  0     1     2     3     4     5
         ┌─────┬─────┬─────┬─────┬─────┬─────┐
         │  .  │  A  │  B  │  C  │  .  │  .  │
         └─────┴─────┴─────┴─────┴─────┴─────┘
                 ▲(head)             ▲(tail = next free)

 enqueue(D): buf[4]=D; tail=(4+1)%6=5; size=4
 dequeue():  x=buf[1]=A; head=(1+1)%6=2; size=3

 When tail passes 5 it WRAPS to 0:   tail=(5+1)%6 = 0
```

### 5.4 Deque internal (map of blocks)

```text
 std::deque<int>: a "map" (array) of pointers to fixed-size blocks

   map:  [ ●  ●  ●  ● ]
           │  │  │  └────────► block3: [ _ _ _ _ ]   (room to push_back)
           │  │  └───────────► block2: [ 5 6 7 8 ]
           │  └──────────────► block1: [ 1 2 3 4 ]
           └─────────────────► block0: [ _ _ _ 0 ]   (room to push_front)

 push_front / push_back → grow into the spare ends or allocate a new block.
 index i → (block = i / blocksize, offset = i % blocksize) → O(1) access.
```

### 5.5 Queue from two stacks

```text
  in-stack        out-stack
  (for push)      (for pop/front)

  push 1,2,3:
     in: [1,2,3]top   out: []
  pop():  out empty → pour in→out (reverses):
     in: []           out: [3,2,1]top   → pop top = 1  (correct FIFO!)
  next pop(): out=[3,2]top → pop = 2
```

### 5.6 Balanced parentheses via stack

```text
  input:  ( [ { } ] )
  push (   stack: (
  push [   stack: ( [
  push {   stack: ( [ {
  '}' matches top '{' → pop        stack: ( [
  ']' matches top '[' → pop        stack: (
  ')' matches top '(' → pop        stack: (empty)
  end + empty stack ⇒ BALANCED ✓
```

---

## 6. Syntax Reference

```cpp
// ---- std::stack (adaptor; default underlying std::deque) ----
#include <stack>
std::stack<int> s;
s.push(10); s.emplace(20);
int t = s.top();     // read top (does NOT remove)
s.pop();             // remove top, returns void
s.empty(); s.size();
std::stack<int, std::vector<int>> sv;   // vector-backed

// ---- std::queue (adaptor; default std::deque) ----
#include <queue>
std::queue<int> q;
q.push(1); q.emplace(2);
int f = q.front();   // next to be removed
int b = q.back();    // most recently added
q.pop();             // remove front, returns void
q.empty(); q.size();

// ---- std::deque (full container) ----
#include <deque>
std::deque<int> d = {1,2,3};
d.push_front(0); d.push_back(4);
d.pop_front();   d.pop_back();
d[2]; d.front(); d.back(); d.size();

// ---- std::priority_queue (max-heap by default; see Ch 49) ----
#include <queue>
std::priority_queue<int> maxpq;             // largest on top
std::priority_queue<int, std::vector<int>, std::greater<int>> minpq;  // smallest on top
maxpq.push(3); maxpq.top(); maxpq.pop();
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile all with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — Using `std::stack` and the `top()`-then-`pop()` idiom

```cpp
// stack_basic.cpp
#include <iostream>
#include <stack>

int main() {
    std::stack<int> s;
    for (int x : {10, 20, 30}) s.push(x);
    std::cout << "size = " << s.size() << '\n';
    while (!s.empty()) {
        std::cout << s.top() << ' ';   // read
        s.pop();                       // then remove (pop returns void)
    }
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
size = 3
30 20 10
```

### Example 2 — Balanced parentheses

```cpp
// balanced.cpp
#include <iostream>
#include <stack>
#include <string>

bool isBalanced(const std::string& s) {
    std::stack<char> st;
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            st.push(c);
        } else if (c == ')' || c == ']' || c == '}') {
            if (st.empty()) return false;
            char open = st.top(); st.pop();
            if ((c == ')' && open != '(') ||
                (c == ']' && open != '[') ||
                (c == '}' && open != '{')) return false;
        }
    }
    return st.empty();
}

int main() {
    for (std::string t : {"([]{})", "([)]", "(((", ""}) {
        std::cout << '"' << t << "\" -> "
                  << std::boolalpha << isBalanced(t) << '\n';
    }
    return 0;
}
```

Expected output:

```text
"([]{})" -> true
"([)]" -> false
"(((" -> false
"" -> true
```

### Example 3 — Evaluate Reverse Polish Notation (postfix) with a stack

```cpp
// rpn.cpp
#include <iostream>
#include <stack>
#include <string>
#include <vector>

int evalRPN(const std::vector<std::string>& tokens) {
    std::stack<int> st;
    for (const auto& tok : tokens) {
        if (tok == "+" || tok == "-" || tok == "*" || tok == "/") {
            int b = st.top(); st.pop();
            int a = st.top(); st.pop();
            if      (tok == "+") st.push(a + b);
            else if (tok == "-") st.push(a - b);
            else if (tok == "*") st.push(a * b);
            else                 st.push(a / b);
        } else {
            st.push(std::stoi(tok));
        }
    }
    return st.top();
}

int main() {
    // (2 + 1) * 3  written in postfix as: 2 1 + 3 *
    std::cout << evalRPN({"2","1","+","3","*"}) << '\n';   // 9
    // 4 13 5 / +  == 4 + (13/5) == 4 + 2 == 6
    std::cout << evalRPN({"4","13","5","/","+"}) << '\n';   // 6
    return 0;
}
```

Expected output:

```text
9
6
```

### Example 4 — Circular buffer (bounded queue) from scratch

```cpp
// ring_buffer.cpp
#include <iostream>
#include <vector>
#include <stdexcept>

class RingBuffer {
    std::vector<int> buf;
    std::size_t head = 0, tail = 0, count = 0;
public:
    explicit RingBuffer(std::size_t cap) : buf(cap) {}
    bool full()  const { return count == buf.size(); }
    bool empty() const { return count == 0; }
    std::size_t size() const { return count; }

    void enqueue(int x) {
        if (full()) throw std::overflow_error("buffer full");
        buf[tail] = x;
        tail = (tail + 1) % buf.size();
        ++count;
    }
    int dequeue() {
        if (empty()) throw std::underflow_error("buffer empty");
        int x = buf[head];
        head = (head + 1) % buf.size();
        --count;
        return x;
    }
};

int main() {
    RingBuffer rb(3);
    rb.enqueue(1); rb.enqueue(2); rb.enqueue(3);   // full now
    std::cout << rb.dequeue() << ' ';              // 1
    rb.enqueue(4);                                 // wraps into slot 0
    while (!rb.empty()) std::cout << rb.dequeue() << ' ';  // 2 3 4
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
1 2 3 4
```

### Example 5 — Queue implemented with two stacks (amortized O(1))

```cpp
// queue_two_stacks.cpp
#include <iostream>
#include <stack>

class MyQueue {
    std::stack<int> in, out;
    void shift() { while (!in.empty()) { out.push(in.top()); in.pop(); } }
public:
    void push(int x) { in.push(x); }
    int  front()     { if (out.empty()) shift(); return out.top(); }
    int  pop()       { if (out.empty()) shift(); int v = out.top(); out.pop(); return v; }
    bool empty() const { return in.empty() && out.empty(); }
};

int main() {
    MyQueue q;
    q.push(1); q.push(2); q.push(3);
    std::cout << q.pop() << ' ';    // 1 (FIFO)
    q.push(4);
    while (!q.empty()) std::cout << q.pop() << ' ';   // 2 3 4
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
1 2 3 4
```

### Example 6 — Min-stack: O(1) push/pop/top **and** getMin

```cpp
// min_stack.cpp
#include <iostream>
#include <stack>

class MinStack {
    std::stack<int> data;
    std::stack<int> mins;   // parallel stack of running minima
public:
    void push(int x) {
        data.push(x);
        mins.push(mins.empty() ? x : std::min(x, mins.top()));
    }
    void pop()      { data.pop(); mins.pop(); }
    int  top()      { return data.top(); }
    int  getMin()   { return mins.top(); }
};

int main() {
    MinStack s;
    s.push(5); s.push(2); s.push(7); s.push(1);
    std::cout << "min=" << s.getMin() << '\n';  // 1
    s.pop();
    std::cout << "min=" << s.getMin() << '\n';  // 2
    return 0;
}
```

Expected output:

```text
min=1
min=2
```

### Example 7 — Sliding-window maximum with a monotonic deque

```cpp
// sliding_max.cpp
#include <iostream>
#include <deque>
#include <vector>

std::vector<int> maxSlidingWindow(const std::vector<int>& a, int k) {
    std::deque<int> dq;              // stores INDICES, values decreasing front→back
    std::vector<int> out;
    for (int i = 0; i < static_cast<int>(a.size()); ++i) {
        if (!dq.empty() && dq.front() <= i - k) dq.pop_front();   // drop out-of-window
        while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back(); // drop smaller
        dq.push_back(i);
        if (i >= k - 1) out.push_back(a[dq.front()]);              // front = window max
    }
    return out;
}

int main() {
    std::vector<int> a = {1, 3, -1, -3, 5, 3, 6, 7};
    for (int x : maxSlidingWindow(a, 3)) std::cout << x << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
3 3 5 5 6 7
```

### Example 8 — BFS on a graph using a queue (preview of Ch 52)

```cpp
// bfs_queue.cpp
#include <iostream>
#include <queue>
#include <vector>

int main() {
    // adjacency list: 0-1, 0-2, 1-3, 2-3, 3-4
    std::vector<std::vector<int>> adj = {{1,2},{0,3},{0,3},{1,2,4},{3}};
    std::vector<bool> seen(adj.size(), false);
    std::queue<int> q;
    q.push(0); seen[0] = true;
    std::cout << "BFS order: ";
    while (!q.empty()) {
        int u = q.front(); q.pop();
        std::cout << u << ' ';
        for (int v : adj[u]) if (!seen[v]) { seen[v] = true; q.push(v); }
    }
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
BFS order: 0 1 2 3 4
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 5 — queue from two stacks** for the sequence `push 1, push 2, push 3, pop, push 4, pop, pop, pop`.

State notation: `in=[…]` (top on right), `out=[…]` (top on right).

1. `push 1` → `in=[1]`, `out=[]`.
2. `push 2` → `in=[1,2]`, `out=[]`.
3. `push 3` → `in=[1,2,3]`, `out=[]`.
4. `pop`: `out` empty → **shift**: pour `in` into `out`. Popping `in` yields 3,2,1 and pushing gives `out=[3,2,1]` (top is 1). Now `in=[]`. Pop top of `out` = **1**. `out=[3,2]`.
5. `push 4` → `in=[4]`, `out=[3,2]`.
6. `pop`: `out` not empty → pop top = **2**. `out=[3]`.
7. `pop`: `out` not empty → pop top = **3**. `out=[]`.
8. `pop`: `out` empty → shift `in=[4]` into `out=[4]`. Pop = **4**.

Output order: `1 2 3 4` — exactly FIFO. 

**Amortized analysis:** each element is pushed to `in` once, moved to `out` at most once, and popped from `out` once — **3 operations per element total**, so N operations cost O(N), i.e., **amortized O(1)** per queue operation, even though a single `pop` can cost O(k) when it triggers a shift.

Now trace **Example 7 — sliding max** on `a = [1,3,-1,-3,5,3,6,7]`, `k=3` (deque holds indices; I show values in brackets):

| i | a[i] | pop front? (idx ≤ i-k) | pop backs (a[back] ≤ a[i]) | dq (indices→values) | output (i≥2) |
|---|------|------------------------|----------------------------|---------------------|--------------|
| 0 | 1 | no | — | [0→1] | — |
| 1 | 3 | no | pop 0(1≤3) | [1→3] | — |
| 2 | -1 | no | — | [1→3, 2→-1] | **3** |
| 3 | -3 | no | — | [1→3, 2→-1, 3→-3] | **3** |
| 4 | 5 | front idx1 ≤ 1? yes pop | pop 3(-3),2(-1),1(3) all ≤5 | [4→5] | **5** |
| 5 | 3 | no | — | [4→5, 5→3] | **5** |
| 6 | 6 | no | pop 5(3),4(5) ≤6 | [6→6] | **6** |
| 7 | 7 | no | pop 6(6) ≤7 | [7→7] | **7** |

Output: `3 3 5 5 6 7`. The front of the deque is always the max of the current window, because we (a) drop indices that fell out of the window and (b) keep the deque's values strictly decreasing so smaller old values can never shadow a larger new one. Each index is pushed and popped once → **O(n)**.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Build a stack/queue | hand-rolled or `std::stack`/`std::queue` | same adaptors + `emplace()` (in-place construction) |
| Insert element | `push(T)` (copy) | `emplace(args...)` (construct in place, no temp) |
| Bounded queue | manual array + indices | still manual; C++ has no stdlib fixed ring buffer (use Boost.CircularBuffer or roll your own) |
| Null / empty checks | `if (!s.empty())` | same; plus `[[nodiscard]]` on `empty()` in modern stdlibs |
| Iterating a deque | index loop | range-`for` (`for (int x : d)`) |
| Move-only elements | awkward (`pop` copies) | move semantics: `emplace`, move into containers |

Modern in-place construction:

```cpp
#include <stack>
#include <string>
std::stack<std::string> s;
s.emplace(5, 'a');     // constructs std::string("aaaaa") in place — no temporary
```

Note: `std::stack::pop()` still returns `void` in all standards (exception-safety design), so the `top()`+`pop()` idiom persists.

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Stack | `std::stack` (adaptor) | roll your own | `Deque`/`ArrayDeque` (prefer over legacy `Stack`) | `Vec` (`push`/`pop`) | `list` (`append`/`pop`) or `collections.deque` |
| Queue | `std::queue` | roll your own | `Queue`/`ArrayDeque`/`LinkedList` | `VecDeque` | `collections.deque` (`popleft`) |
| Deque | `std::deque` | roll your own | `ArrayDeque` | `VecDeque` | `collections.deque` |
| Priority queue | `std::priority_queue` | roll your own | `PriorityQueue` | `BinaryHeap` | `heapq` (functions on a list) |
| `pop` returns value? | **no** (`void`) | n/a | **yes** | **yes** (`Option<T>`) | **yes** |
| Bounded ring buffer | manual/Boost | manual | manual/`ArrayBlockingQueue` | `VecDeque` (not fixed) | `deque(maxlen=N)` (auto-drops!) |

**Notes:** Python's `collections.deque(maxlen=N)` is a rare stdlib bounded ring buffer that silently discards the opposite end when full. Java's old `java.util.Stack` extends `Vector` and is discouraged; `ArrayDeque` is the modern choice for both stack and queue. Rust's `VecDeque` is a growable ring buffer used for both.

---

## 11. Compiler Behavior & Memory Implications

- **`std::stack`/`std::queue` are zero-overhead wrappers:** they hold one underlying container member and forward calls; the compiler inlines everything, so there is no runtime cost versus using the container directly.
- **Default underlying container is `std::deque`** for both `stack` and `queue`. A `deque` allocates in blocks (e.g., 512 bytes / `4096/sizeof(T)` elements per block in libstdc++), so even an empty-then-filled deque does a few small allocations rather than one big one.
- **`vector`-backed stack** is often *faster* than the default `deque`-backed one for `int`/`double` because of tighter locality and one contiguous buffer — a common micro-optimization: `std::stack<int, std::vector<int>>`.
- **Ring buffer** uses a single contiguous array with **no per-element allocation** and **no shifting** — the most cache- and allocation-friendly queue, which is why real-time/embedded/HFT code favors it.
- **`deque` reference stability:** push/pop at the ends do not invalidate references to other elements (only iterators may be invalidated). This differs from `vector`, where growth invalidates everything.
- **`sizeof`:** a `std::stack<int>` is basically `sizeof(std::deque<int>)` (the wrapped member), typically ~40–80 bytes of bookkeeping on the stack with data on the heap.

---

## 12. Performance Considerations

- **Pick the underlying container deliberately.** For a stack of trivially-copyable types, `std::vector` backing usually beats `deque` (locality, fewer allocations). For a queue you need `deque` or `list` (no `vector` `pop_front`).
- **Prefer a ring buffer for bounded, high-throughput queues** (audio, networking, producer/consumer). O(1), allocation-free, cache-friendly.
- **Reserve** if using a `vector`-backed stack with a known max depth to avoid reallocations.
- **Two-stacks queue is amortized O(1)** but has occasional O(k) spikes; for latency-sensitive code, a ring buffer gives *worst-case* O(1).
- **Monotonic stack/deque turns O(n²) brute force into O(n)** for next-greater-element and sliding-window problems — a huge, frequently-tested win.
- **`emplace` over `push`** for non-trivial element types to avoid a temporary construction + move.
- **`std::deque` random access is slightly slower than `vector`** (two indirections: map lookup then block offset); prefer `vector` when you only need back-insertion.

---

## 13. Common Mistakes

- **Assuming `pop()` returns the value.** `std::stack`/`std::queue` `pop()` return `void`. Read with `top()`/`front()` **before** popping.
- **Calling `top()`/`front()`/`pop()` on an empty adaptor** → undefined behavior. Always check `empty()` first.
- **Using `std::vector` for a queue** and doing `erase(begin())` → O(n) per dequeue; the whole loop becomes O(n²). Use `deque`/`list`/ring buffer.
- **Off-by-one in ring buffer full/empty detection.** Decide up front: counter approach *or* leave-one-slot-empty; don't mix.
- **Forgetting to wrap indices** (`(i+1) % C`) in a ring buffer → out-of-bounds.
- **Monotonic deque storing values instead of indices** → cannot detect when an element leaves the window. Store **indices**.
- **Min-stack recomputing the min by scanning** → O(n) `getMin`. Use the parallel-min-stack trick for O(1).
- **Mismatched brackets logic** that only counts (`+1`/`-1`) — that fails for `([)]`; you must check the *type* of the matching open bracket with a stack.
- **Modifying a `deque` mid-iteration** and relying on iterators (they may be invalidated).

---

## 14. Best Practices & Coding Standards

- **Use the adaptors** (`std::stack`, `std::queue`) to *communicate intent* — they document the LIFO/FIFO discipline and prevent accidental misuse (no random access).
- **Choose the underlying container** consciously: `vector`-backed `stack` for locality; `deque` default for queues; ring buffer for bounded real-time queues.
- **Guard every `top()`/`front()`/`pop()`** with an `empty()` check (or ensure by invariant).
- **Prefer `emplace`** for complex element types.
- **Encapsulate ring-buffer index math** in one class; never sprinkle `% capacity` throughout code.
- **Store indices, not values, in monotonic deques** for window problems.
- **Name things by role:** `in`/`out` stacks, `head`/`tail` indices — improves readability of these classic patterns.
- Follow Core Guidelines on avoiding hand-rolled containers when a standard one fits (**SL.con**), and prefer standard adaptors for clarity.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Implement a queue using two stacks" (and analyze the amortized cost) — extremely common.
- "Design a MinStack with O(1) getMin" — tests the auxiliary-structure insight.
- "Valid parentheses / valid expression" — the canonical stack warm-up.
- "Evaluate an expression / convert infix to postfix" — stack of operators + precedence.
- "Sliding window maximum" — monotonic deque, O(n) is the expected optimum.
- "Next greater element / daily temperatures / largest rectangle in histogram" — monotonic stack.
- "Implement a circular buffer" — systems/embedded/HFT favorite.
- "Why does `std::stack::pop` return void?" — exception-safety design question.

**Real industry usage:**

- **Call stacks & undo systems** are literal stacks.
- **Task/message queues** (job schedulers, thread pools, network packet queues) are FIFO queues; bounded versions are **ring buffers** (Linux kernel `kfifo`, audio `ALSA`, lock-free SPSC/MPMC queues in HFT).
- **BFS** (shortest path in unweighted graphs, level-order traversal, web crawling) uses a queue.
- **Deques** power **work-stealing schedulers** (e.g., Intel TBB, Go/Java fork-join): each worker pushes/pops its own end, thieves steal from the other end.
- **Monotonic stacks/deques** appear in streaming analytics (rolling max/min) and stock-span calculations.

---

## 16. FAQs

**Q: Why doesn't `std::stack::pop()` return the popped element?**
A: Exception safety. Returning by value could throw during the copy *after* the element was removed, losing it. Separating `top()` (read) from `pop()` (remove) keeps both operations exception-safe.

**Q: What underlying container does `std::stack`/`std::queue` use by default?**
A: `std::deque<T>`. You can override it (`std::stack<int, std::vector<int>>`), subject to the required member functions.

**Q: Can I use `std::vector` for `std::queue`?**
A: No — `queue` needs `pop_front()`, which `vector` lacks. Use `deque` (default) or `list`.

**Q: `std::deque` vs `std::vector` — when deque?**
A: When you need O(1) push/pop at *both* ends, or stable references to existing elements across end-insertions. Otherwise prefer `vector` for locality.

**Q: Is the two-stacks queue truly O(1)?**
A: **Amortized** O(1). Individual `pop`s can be O(k) when they trigger a transfer, but the total over N operations is O(N).

**Q: How do I detect full vs empty in a ring buffer when head == tail?**
A: Either keep a `size` counter (full when `size==capacity`), or intentionally leave one slot empty (full when `(tail+1)%C==head`).

**Q: Priority queue — is that a queue?**
A: Not a FIFO queue; it's a heap that returns the highest-priority element (Ch 49). It's grouped with queues because it "serves" elements in a policy order.

**Q: Monotonic stack vs monotonic deque?**
A: A monotonic *stack* answers next-greater/previous-smaller queries (single-ended). A monotonic *deque* handles sliding windows because it must also evict from the front when elements leave the window.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A stack is:
   A) FIFO B) LIFO C) random access D) sorted
2. A queue is:
   A) FIFO B) LIFO C) random access D) sorted
3. `std::stack::pop()` returns:
   A) the top value B) an iterator C) `void` D) `bool`
4. Default underlying container of `std::stack` is:
   A) `vector` B) `list` C) `deque` D) `array`
5. Which cannot back a `std::queue`?
   A) `deque` B) `list` C) `vector` D) all can
6. Enqueue/dequeue on a ring buffer are:
   A) O(n)/O(1) B) O(1)/O(1) C) O(log n) D) O(n)/O(n)
7. Two-stacks queue has amortized cost per op:
   A) O(n) B) O(log n) C) O(1) D) O(n log n)
8. A `std::deque` supports O(1):
   A) only back insert B) push/pop at both ends C) middle insert D) sorting
9. Sliding-window maximum optimally uses:
   A) a max-heap only B) a monotonic deque C) sorting each window D) a stack
10. To check `([)]`, you must:
    A) count brackets B) match types with a stack C) sort D) use a queue
11. `std::deque` end-insertion invalidates:
    A) all references B) iterators (but not references to other elements) C) nothing D) only size
12. MinStack achieves O(1) getMin by:
    A) scanning B) sorting C) a parallel stack of minima D) a heap
13. Which uses a queue?
    A) DFS B) BFS C) undo D) call stack
14. `std::priority_queue` default returns:
    A) minimum B) maximum C) front-inserted D) random
15. RPN `3 4 + 2 *` evaluates to:
    A) 14 B) 11 C) 10 D) 24
16. `emplace` differs from `push` by:
    A) being slower B) constructing in place (no temporary) C) returning a value D) checking bounds
17. A monotonic deque for max stores:
    A) values only B) indices, values decreasing C) sorted values D) pointers
18. Balanced string with an empty stack at end is:
    A) unbalanced B) balanced C) error D) undefined
19. Stack from two queues can be:
    A) O(1) both ops B) O(n) on push OR pop C) impossible D) O(log n)
20. Which is best for a bounded high-throughput producer/consumer buffer?
    A) `vector` with erase(begin) B) `list` C) ring buffer D) `map`

### 17.2 Output Prediction (10)

1.
```cpp
#include <iostream>
#include <stack>
int main(){ std::stack<int> s; s.push(1); s.push(2); s.push(3); std::cout<<s.top(); s.pop(); std::cout<<s.top(); }
```
2.
```cpp
#include <iostream>
#include <queue>
int main(){ std::queue<int> q; q.push(1); q.push(2); std::cout<<q.front()<<q.back(); q.pop(); std::cout<<q.front(); }
```
3.
```cpp
#include <iostream>
#include <deque>
int main(){ std::deque<int> d{2,3}; d.push_front(1); d.push_back(4); std::cout<<d.front()<<d.back()<<d.size(); }
```
4.
```cpp
#include <iostream>
#include <queue>
int main(){ std::priority_queue<int> pq; for(int x:{3,1,4,1,5}) pq.push(x); std::cout<<pq.top(); pq.pop(); std::cout<<pq.top(); }
```
5.
```cpp
#include <iostream>
#include <queue>
#include <functional>
int main(){ std::priority_queue<int,std::vector<int>,std::greater<int>> pq; for(int x:{3,1,4}) pq.push(x); std::cout<<pq.top(); }
```
6.
```cpp
#include <iostream>
#include <stack>
int main(){ std::stack<int> s; std::cout<<s.empty(); s.push(9); std::cout<<s.empty()<<s.size(); }
```
7.
```cpp
#include <iostream>
#include <deque>
int main(){ std::deque<int> d{1,2,3,4}; d.pop_front(); d.pop_back(); std::cout<<d.front()<<d.back(); }
```
8.
```cpp
// two-stacks queue: push 1,2,3; pop; push 4; pop; pop
// what is the output order of pops? (write the three popped values)
```
9.
```cpp
#include <iostream>
#include <stack>
#include <string>
int main(){ std::string r; std::stack<char> s; for(char c:std::string("abc")) s.push(c);
            while(!s.empty()){ r+=s.top(); s.pop(); } std::cout<<r; }
```
10.
```cpp
#include <iostream>
#include <vector>
#include <deque>
int main(){ std::deque<int> dq; std::vector<int> a{1,3,2}; // monotonic decreasing indices
  for(int i=0;i<(int)a.size();++i){ while(!dq.empty()&&a[dq.back()]<=a[i]) dq.pop_back(); dq.push_back(i);} 
  std::cout<<a[dq.front()]; }
```

### 17.3 Debugging (10)

1. `int v = s.pop();` on a `std::stack<int>` — compile error. Why & fix?
2. `while (n--) { process(q.front()); }` never removes — fix?
3. Queue via `std::vector` uses `v.erase(v.begin())` per dequeue; profiler shows O(n²). Fix?
4. Ring buffer: `tail = tail + 1;` (no modulo) → out of bounds. Fix?
5. Ring buffer treats `head==tail` as empty but it's actually full after wrap. Fix (two options)?
6. Bracket checker only does `if(c=='(')cnt++; else cnt--;` and passes `([)]`. Fix?
7. `MinStack::getMin` loops over all elements each call → O(n). Fix to O(1)?
8. `std::stack<int> s; s.top();` on empty stack → crash. Fix?
9. Monotonic deque stores values; when window slides you can't tell what to evict. Fix?
10. Two-stacks queue calls `shift()` on **every** pop (even when `out` non-empty) → wrong order/extra cost. Fix?

### 17.4 Coding (10)

1. Implement a stack using a singly linked list (push/pop/top/empty, all O(1)).
2. Implement a queue using a singly linked list with head+tail pointers.
3. Reverse a `std::string` using a stack.
4. Check balanced parentheses for `()[]{}` (done in text — reimplement without peeking).
5. Convert infix `a+b*c` (single-char operands, operators `+ - * /`, parentheses) to postfix.
6. Evaluate a postfix expression of single-digit operands.
7. Implement `MyStack` using two `std::queue`s (choose which op is O(n) and justify).
8. Given daily temperatures, output for each day how many days until a warmer day (monotonic stack).
9. Implement a fixed-capacity circular deque (`push_front/back`, `pop_front/back`).
10. Level-order traversal (BFS) of a binary tree returning a vector of levels.

### 17.5 Advanced Coding (5)

1. Implement a **thread-safe bounded blocking queue** (ring buffer + `std::mutex` + two `std::condition_variable`s) with `put`/`take`. *(Ties to Week 6.)*
2. Largest rectangle in a histogram in O(n) using a monotonic stack of indices.
3. Implement a **max-queue**: a FIFO queue with O(1) amortized `getMax()` (use an auxiliary monotonic deque).
4. Evaluate a full arithmetic expression with `+ - * /`, parentheses, and multi-digit numbers using two stacks (values + operators) honoring precedence.
5. Implement a **double-ended priority queue** (min *and* max in O(log n)) — describe using two heaps or an interval heap; implement the two-heaps version with lazy deletion.

### 17.6 Scenario-Based & Company Questions

1. **(Amazon-style)** "Design the data structure behind an editor's Undo/Redo. Which structures and why?" *(Two stacks: undo and redo.)*
2. **(Google-style)** "Sliding window maximum over a stream of a billion numbers with window k. Memory and time?" *(Monotonic deque, O(n) time, O(k) space.)*
3. **(HFT/Bloomberg-style)** "You need a single-producer/single-consumer message queue with the lowest possible latency and no allocation in steady state. Design it." *(Fixed ring buffer, power-of-two capacity for `& (C-1)` masking, cache-line padding to avoid false sharing.)*
4. **(Microsoft-style)** "Implement a queue with `push`, `pop`, and `getMin`/`getMax` all amortized O(1)." *(Two-stacks queue where each stack is a MinStack, or a max-queue with monotonic deque.)*
5. **(Meta-style)** "Given a nested expression with brackets and function calls, validate it and report the position of the first mismatch." *(Stack storing positions; report index on mismatch/leftover.)*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑A, 3‑C, 4‑C, 5‑C, 6‑B, 7‑C, 8‑B, 9‑B, 10‑B, 11‑B, 12‑C, 13‑B, 14‑B, 15‑A, 16‑B, 17‑B, 18‑B, 19‑B, 20‑C.

*(15: `3 4 +`=7, `7 2 *`=14 → A.)*

**Output Prediction:**
1. `32` — top is 3, pop, then top is 2.
2. `1` then `2` then `2`: prints `front=1`,`back=2` → `12`, pop removes 1, `front=2` → total `122`.
3. `142` — front 1, back 4, size 4 → `1` `4` `4`? Wait: front=1, back=4, size=4 → prints `1`,`4`,`4` = **`144`**.
4. `5` then `4` — max is 5; pop; next max is 4 → `54`.
5. `1` — min-heap top is smallest = 1.
6. `1` (empty true), then `0` (not empty) and `1` (size) → `101`.
7. after pop_front (removes 1) and pop_back (removes 4): front=2, back=3 → `23`.
8. Pops in order **1, 2, 3** (FIFO): push1,2,3; pop→1; push4; pop→2; pop→3. Output `1 2 3`.
9. `cba` — stack reverses.
10. Deque keeps indices with decreasing values; for `[1,3,2]`: i0 push→[0]; i1 a[0]=1≤3 pop, push→[1]; i2 a[1]=3≤2? no, push→[1,2]; front index1 value **3**. Output `3`.

*(Correction to #3: output is `144`. Correction to #2: output is `122`.)*

**Debugging:**
1. `pop()` returns `void`. Use `int v = s.top(); s.pop();`.
2. `q.front()` doesn't remove; add `q.pop();` inside the loop.
3. `erase(begin())` shifts all elements → O(n). Use `std::queue`/`std::deque`/ring buffer with O(1) `pop_front`.
4. Wrap: `tail = (tail + 1) % capacity;`.
5. Add a `size`/`count` field (full when `count==capacity`), **or** leave one slot empty (full when `(tail+1)%C==head`).
6. Counting can't detect type mismatch; use a stack and compare the popped opener to the closer.
7. Keep a parallel `mins` stack; `getMin` returns `mins.top()` in O(1).
8. Check `if (!s.empty())` before `top()`; calling `top()` on empty is UB.
9. Store **indices**; when `dq.front() <= i-k`, `pop_front()` to evict elements leaving the window.
10. Only `shift()` when `out` is empty (`if (out.empty()) shift();`).

**Coding (reference sketches):**
1. Node-based stack: `head` pointer; `push`=insert at head; `pop`=advance head; `top`=`head->val`. All O(1). Own with `unique_ptr` (Ch 45).
2. Queue with `head`/`tail`: enqueue links after `tail` and updates `tail`; dequeue advances `head` (reset `tail` when it empties).
3.
```cpp
std::string rev(const std::string& s){ std::stack<char> st; for(char c:s) st.push(c);
  std::string r; while(!st.empty()){ r+=st.top(); st.pop(); } return r; }
```
4. See Example 2.
5. **Shunting-yard:** scan tokens; operands → output; `(` → push; `)` → pop to output until `(`; operator → pop while top has ≥ precedence, then push. At end, pop the rest.
6.
```cpp
int evalPostfix(const std::string& e){ std::stack<int> s;
  for(char c:e){ if(isdigit(c)) s.push(c-'0');
    else { int b=s.top();s.pop(); int a=s.top();s.pop();
      s.push(c=='+'?a+b:c=='-'?a-b:c=='*'?a*b:a/b);} } return s.top(); }
```
7. `MyStack` via two queues: make `push` O(n) — push to `q2`, move all of `q1` behind it, swap; then `pop`/`top` are O(1). (Or push O(1)/pop O(n).)
8.
```cpp
std::vector<int> warmer(const std::vector<int>& t){ std::vector<int> res(t.size(),0);
  std::stack<int> st; for(int i=0;i<(int)t.size();++i){
    while(!st.empty()&&t[i]>t[st.top()]){ res[st.top()]=i-st.top(); st.pop(); } st.push(i);} return res; }
```
9. Circular deque: array + `head`,`tail`,`count`; `push_front` = `head=(head-1+C)%C; buf[head]=x`; `push_back` = `buf[tail]=x; tail=(tail+1)%C`; symmetric pops. Guard full/empty via `count`.
10.
```cpp
std::vector<std::vector<int>> levelOrder(TreeNode* root){ std::vector<std::vector<int>> out;
  if(!root) return out; std::queue<TreeNode*> q; q.push(root);
  while(!q.empty()){ int n=q.size(); std::vector<int> lvl;
    for(int i=0;i<n;++i){ auto* c=q.front(); q.pop(); lvl.push_back(c->val);
      if(c->left)q.push(c->left); if(c->right)q.push(c->right);} out.push_back(lvl);} return out; }
```

**Advanced (sketches):**
1. Bounded blocking queue: ring buffer + `mutex m`; `not_full`/`not_empty` CVs. `put`: lock, `not_full.wait(lk,[]{return count<C;})`, write, `++count`, `not_empty.notify_one()`. `take`: symmetric. (Detailed treatment in Week 6.)
2. Histogram: push indices with increasing heights; when `h[i] < h[top]`, pop and compute area `h[popped]*(i - newTop - 1)`; use a sentinel 0 at the end. O(n).
3. Max-queue: keep the FIFO `std::queue` plus a `std::deque` of decreasing candidates; on push, pop smaller backs then push; on pop, if front equals deque front, pop it too; `getMax`=deque front.
4. Two-stacks evaluator: `values` and `ops`; on operator, apply while `ops` top has ≥ precedence; `(` pushes, `)` applies down to `(`.
5. Two-heaps min-max: a min-heap and a max-heap holding the same items with a validity map / lazy deletion; `getMin`/`getMax` pop stale entries lazily. Insert O(log n), extreme extraction amortized O(log n).

---

## 18. Memory Tricks

- **Stack = "plates"; Queue = "line"; Deque = "deck of doors on both ends."**
- **LIFO = "Last In, First Out"; FIFO = "First In, First Out."**
- **"top then pop"** — always read before you remove (pop returns void).
- **"Ring = wrap with `% C`."**
- **"Two stacks pour once"** — the queue-from-stacks moves each element at most once → amortized O(1).
- **"Monotonic deque holds indices, values downhill"** for window max.
- **"Parallel mins"** for O(1) MinStack.
- **BFS Breathes wide with a queue; DFS Digs deep with a stack.**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Stacks (LIFO), queues (FIFO), and deques (both ends) impose an *access policy* on linear storage so that the important operations are O(1). A stack exposes only its top (`push`/`pop`/`top`); it powers call stacks, expression parsing, backtracking, and bracket matching. A queue serves oldest-first (`push`/`pop`/`front`/`back`) and powers scheduling and BFS. A deque allows O(1) insertion/removal at both ends and O(1) indexing, implemented as a segmented array of blocks. In C++, `std::stack` and `std::queue` are **adaptors** over an underlying container (default `std::deque`), while `std::deque` is a full container; `std::stack::pop` returns `void` for exception safety, so you read with `top()` then `pop()`. The most important hand-rolled structure is the **circular (ring) buffer**, a bounded queue with O(1), allocation-free, cache-friendly operations that dominates real-time systems. Classic techniques include the two-stacks queue (amortized O(1)), the MinStack with a parallel minima stack, and monotonic stacks/deques that reduce next-greater and sliding-window problems from O(n²) to O(n).

**Pointer-based recap:**
- → **Stack** = LIFO; `push`/`pop`/`top` all O(1); call stack, DFS, brackets, undo.
- → **Queue** = FIFO; `push`/`pop`/`front`/`back` O(1); scheduling, BFS.
- → **Deque** = O(1) both ends + O(1) index; segmented-array internals; stable refs on end-insert.
- → **Adaptors:** `stack`/`queue` wrap `deque` by default; `pop()` returns **void** (read via `top`/`front` first).
- → **Ring buffer** = bounded queue, `% capacity` wrap, no shifting/allocation → real-time favorite.
- → **Two stacks → queue** = amortized O(1) (each element moved once).
- → **MinStack** = parallel stack of running minima → O(1) getMin.
- → **Monotonic stack** = next-greater/prev-smaller in O(n); **monotonic deque** = sliding-window max/min in O(n), store **indices**.
- → **vector-backed stack** often fastest for POD; **queue can't use vector** (no pop_front).

---

## 20. Revision Notes + Cheat Sheet

```text
┌───────────────── STACKS · QUEUES · DEQUES CHEAT SHEET ─────────────────┐
│ STACK (LIFO):  push/pop/top = O(1).  std::stack over std::deque.        │
│    pop() returns VOID → do: x = s.top(); s.pop();                       │
│ QUEUE (FIFO):  push(back)/pop(front)/front/back = O(1). over std::deque │
│    cannot use std::vector (no pop_front).                               │
│ DEQUE:  push/pop BOTH ends O(1); operator[] O(1); segmented blocks.     │
│    end-insert keeps element references valid (iterators may not be).    │
│                                                                         │
│ RING BUFFER (bounded queue):                                            │
│    enqueue: buf[tail]=x; tail=(tail+1)%C; ++count;                      │
│    dequeue: x=buf[head]; head=(head+1)%C; --count;                     │
│    full: count==C   empty: count==0   (or leave-one-slot-empty)         │
│                                                                         │
│ CLASSIC PATTERNS:                                                       │
│    balanced brackets → stack, match TYPES                               │
│    RPN / expression  → stack of values (+ operator stack for infix)     │
│    queue from 2 stacks → in/out; pour in→out when out empty (amort O(1))│
│    MinStack → parallel stack of running minima (O(1) getMin)            │
│    next greater / histogram → MONOTONIC STACK (indices)                 │
│    sliding-window max → MONOTONIC DEQUE (indices, values decreasing)    │
│    BFS / level order → queue                                            │
│                                                                         │
│ PICK: vector-backed stack for POD locality; deque default queue;        │
│       ring buffer for bounded real-time producer/consumer.              │
└──────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Stack* = LIFO; *Queue* = FIFO; *Deque* = both ends O(1).
- *`std::stack::pop`* returns void → `top()` then `pop()`.
- *Queue can't use `vector`* (no `pop_front`).
- *Ring buffer* = O(1) bounded queue via `% capacity`.
- *Two-stacks queue* = amortized O(1).
- *Sliding-window max* = monotonic deque, O(n).
- *Next greater element* = monotonic stack, O(n).

---

*End of Chapter 46. Next: [Chapter 47 — Hash Tables](ch47-hash-tables.md).*
