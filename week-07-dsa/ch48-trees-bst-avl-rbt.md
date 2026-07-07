# Chapter 48 — Trees, BST, AVL & Red-Black Trees

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–35 min | **Importance:** 10/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 45 (Linked Lists), Ch 46 (Stacks/Queues), Ch 47 (Hash Tables — for comparison)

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

- Define **tree**, **binary tree**, **binary search tree (BST)**, **height**, **depth**, and **balance**, and state the complexity of each operation.
- Implement all four **traversals** (inorder, preorder, postorder, level-order) both recursively and iteratively.
- Implement BST **insert, search, delete** (including the three delete cases with the inorder-successor trick).
- Explain **why an unbalanced BST degrades to O(n)** and how **self-balancing** trees restore O(log n).
- Describe **AVL trees** (height-balanced, the four rotation cases) and **red-black trees** (the five color invariants) and compare them.
- Explain how `std::map`/`std::set` are red-black trees and when to choose them over `std::unordered_map` (Ch 47).
- Solve canonical interview problems: validate a BST, lowest common ancestor, height/diameter, level-order, kth smallest, and BST↔sorted-array.

---

## 2. Prerequisites

- **Chapter 45:** linked-list nodes and pointer manipulation; recursion basics.
- **Chapter 46:** stacks (iterative traversal) and queues (level-order/BFS).
- **Chapter 47:** hash tables — we contrast trees (ordered, O(log n) worst case) with hashing (unordered, O(1) average).
- **Recursion** comfort (base case + recursive case). All tree-specific terms are defined here.

---

## 3. Intuition & Real-World Analogy

### The problem trees solve

Arrays give O(1) access but O(n) insert; hash tables give O(1) average lookup but **no order** and O(n) worst case. What if you need **fast lookup that also keeps data sorted** — so you can ask "what's the smallest key ≥ 50?", iterate in order, or find ranges? That is the job of a **binary search tree**. Trees also model inherently hierarchical data (file systems, org charts, parse trees, DOM).

### Analogy 1 — A guessing game ("higher or lower")

A BST is the "guess my number" game frozen into a structure. At each node you ask "is your key less or greater than this one?" and go left or right, halving the search space each step. A **balanced** tree keeps the game to ~log₂n questions; an **unbalanced** tree is like a bad player who always guesses the extreme, turning the game into a linear scan.

### Analogy 2 — A family tree / org chart

Every node (person) has one **parent** and some **children**. There are no cycles and exactly one path from the root to any node. "Height" is how many levels deep the deepest descendant is; "depth" is how far a node is from the root (the CEO).

### Analogy 3 — A well-organized filing cabinet vs a toppling pile

An **AVL tree** is an obsessive librarian who re-shelves (rotates) after *every* insertion to keep both sides within one unit of height — lookups are the fastest possible, but re-shelving is frequent. A **red-black tree** is a pragmatic librarian who allows a bit more imbalance (up to 2×) but re-shelves less often — slightly slower lookups, much cheaper insert/delete. That trade-off is exactly why `std::map` uses red-black trees and databases use B-trees (a generalization).

> **Why these exist:** BSTs give **ordered O(log n)** operations; self-balancing (AVL/red-black) *guarantees* the O(log n) by preventing the degenerate linked-list shape that a plain BST can fall into.

---

## 4. Complete Explanation (Theory)

### 4.1 Tree terminology

- **Tree:** a connected, acyclic graph of **nodes**; one node is the **root**. Every non-root node has exactly one **parent**; nodes below it are **children**. Nodes with no children are **leaves**.
- **Edge:** a parent–child link. A tree with `n` nodes has exactly `n − 1` edges.
- **Depth of a node:** number of edges from the root to it (root depth 0).
- **Height of a node:** number of edges on the longest path from it down to a leaf (leaf height 0). **Height of the tree** = height of the root.
- **Subtree:** a node together with all its descendants.
- **Binary tree:** every node has at most **two** children (`left`, `right`).
- **Full binary tree:** every node has 0 or 2 children. **Complete:** all levels full except possibly the last, filled left-to-right (heaps, Ch 49). **Perfect:** all leaves at the same depth.
- **Balanced:** height is O(log n). A tree of n nodes has height between `⌊log₂n⌋` (perfectly balanced) and `n − 1` (a degenerate "stick").

### 4.2 Binary Search Tree (BST) invariant

A **BST** is a binary tree where, for **every** node `x`:
- all keys in `x`'s **left** subtree are **< x.key**, and
- all keys in `x`'s **right** subtree are **> x.key**.

(Duplicates are handled by a policy: disallow, keep counts, or send to one side consistently.)

**Consequence:** an **inorder traversal** (left, node, right) visits keys in **sorted ascending order**. This single fact powers "validate BST," "kth smallest," and "BST → sorted array."

**Operations (height h):**
- **Search:** compare, go left/right → O(h).
- **Insert:** search for the spot, attach a leaf → O(h).
- **Delete:** three cases (below) → O(h).
- **Min/Max:** walk all-left / all-right → O(h).
- **Successor/Predecessor:** next/previous in sorted order → O(h).

If the tree is balanced, `h = O(log n)`; if degenerate, `h = O(n)`.

### 4.3 BST deletion — the three cases

To delete node `z`:
1. **No children (leaf):** just remove it (unlink from parent).
2. **One child:** replace `z` with its single child.
3. **Two children:** find `z`'s **inorder successor** `y` (the minimum of `z`'s right subtree — the smallest key greater than `z`). Copy `y`'s key into `z`, then delete `y` from the right subtree (`y` has at most one child, so it reduces to case 1 or 2).

The successor trick preserves the BST invariant because `y` is exactly the key that can replace `z` without reordering anything.

### 4.4 Traversals

- **Inorder (L, N, R):** sorted order for a BST.
- **Preorder (N, L, R):** root first — used to **copy/serialize** a tree (rebuild by inserting in preorder).
- **Postorder (L, R, N):** children before parent — used to **delete/free** a tree or evaluate expression trees.
- **Level-order (BFS):** visit level by level using a **queue** (Ch 46).

Recursive traversals use the **call stack** (O(h) space). Iterative versions use an explicit **stack** (in/pre/post) or **queue** (level). **Morris traversal** achieves inorder in O(1) extra space by temporarily threading the tree.

### 4.5 Why balance matters

Insert `1, 2, 3, 4, 5` into an empty BST in that order → each new key goes to the right → a right-leaning **stick** of height 4. Search is now O(n), no better than a linked list. Real-world sorted or nearly-sorted insertion order is common, so **self-balancing** is essential for guaranteed performance.

### 4.6 Rotations — the balancing primitive

A **rotation** locally restructures three nodes to change height while **preserving the BST invariant** and the inorder order. There are two mirror-image rotations:

- **Right rotation** (fix left-heavy):
  ```
      y            x
     / \          / \
    x   C   -->  A   y
   / \              / \
  A   B            B   C
  ```
- **Left rotation** (fix right-heavy): the mirror.

Rotations are O(1) (a few pointer swaps). Both AVL and red-black trees are built entirely from rotations plus bookkeeping.

### 4.7 AVL trees (strictly height-balanced)

An **AVL tree** (Adelson-Velsky & Landis, 1962) is a BST where, for every node, the **balance factor** = height(left) − height(right) is in **{−1, 0, +1}**. After each insert/delete, if a node's balance factor becomes ±2, one of four rotation cases restores balance:

| Case | Condition | Fix |
|------|-----------|-----|
| **LL** | left-heavy, inserted in left-left | single **right** rotation |
| **RR** | right-heavy, inserted in right-right | single **left** rotation |
| **LR** | left-heavy, inserted in left-right | **left** on child, then **right** on node |
| **RL** | right-heavy, inserted in right-left | **right** on child, then **left** on node |

AVL trees are **more rigidly balanced** (height ≤ ~1.44·log₂n), so **lookups are faster**, but they may do more rotations on insert/delete. Great for **lookup-heavy** workloads.

### 4.8 Red-Black trees (loosely balanced)

A **red-black tree** is a BST where each node is colored **red** or **black**, obeying five invariants:
1. Every node is red or black.
2. The **root is black**.
3. Every leaf (the null/`NIL` sentinel) is black.
4. **No red node has a red child** (no two reds in a row).
5. Every root-to-leaf path has the **same number of black nodes** (the "black-height").

These guarantee the longest path is at most **twice** the shortest, so height ≤ 2·log₂(n+1) = **O(log n)**. Insert/delete restore the invariants using **recoloring** (cheap) and at most a **constant number of rotations** (≤ 2 for insert, ≤ 3 for delete). This makes red-black trees **cheaper to modify** than AVL — the reason the C++ standard library uses them for `std::map`/`std::set`/`std::multimap`/`std::multiset`.

### 4.9 AVL vs Red-Black vs Hash

| Property | AVL | Red-Black | Hash (`unordered_map`) |
|----------|-----|-----------|------------------------|
| Lookup | O(log n), fastest of trees | O(log n) | **O(1) avg**, O(n) worst |
| Insert/Delete | O(log n), more rotations | O(log n), ≤ few rotations | O(1) avg |
| Balance strictness | strict (±1) | loose (≤ 2×) | n/a |
| Ordered iteration / range | **yes** | **yes** | no |
| Worst-case bound | O(log n) | O(log n) | O(n) |
| Used by | DB indexes (some), lookup-heavy | `std::map`/`set`, Linux CFS scheduler, Java `TreeMap` | `std::unordered_map` |

**Rule of thumb:** need order/range/worst-case → tree (`std::map`); need raw average speed, no order → hash (`std::unordered_map`). AVL when reads ≫ writes; red-black for general balanced use.

### 4.10 B-trees (why databases differ) — brief

For **disk/SSD**-resident data, node access (a random I/O) dominates. **B-trees / B+ trees** are multi-way balanced trees where each node holds many keys (matching a disk page), so height is tiny (3–4 levels for billions of keys) and each level is one I/O. Databases and filesystems (MySQL InnoDB, PostgreSQL, NTFS, ext4) use B+ trees, not binary trees, precisely to minimize I/O. Binary BSTs are the in-memory story; B-trees are the on-disk story.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 A binary search tree

```text
                 8            depth 0, height 3
               /   \
              3     10        depth 1
             / \      \
            1   6      14     depth 2
               / \     /
              4   7   13      depth 3 (leaves)

 BST invariant: everything left of a node < node < everything right.
 Inorder (L,N,R): 1 3 4 6 7 8 10 13 14   ← sorted!
```

### 5.2 The four traversals on the tree above

```text
 Inorder   (L N R): 1 3 4 6 7 8 10 13 14     (sorted)
 Preorder  (N L R): 8 3 1 6 4 7 10 14 13     (root first → serialize)
 Postorder (L R N): 1 4 7 6 3 13 14 10 8     (children first → free)
 Levelorder(BFS)  : 8 3 10 1 6 14 4 7 13     (queue, level by level)
```

### 5.3 Balanced vs degenerate

```text
 BALANCED (h≈log n)          DEGENERATE "stick" (h = n-1)
        4                     1
       / \                     \
      2   6                     2
     / \ / \                     \
    1  3 5  7                     3
                                   \
   search = O(log n)               4   → search = O(n) (like a linked list)
```

### 5.4 BST delete — two-children case (successor)

```text
 delete 8 (has two children):        successor = min of right subtree = 10
                 8                                 10
               /   \             copy 10 up      /    \
              3     10      =====>              3      14
             / \      \                        / \     /
            1   6      14                      1  6   13
               / \     /                         / \
              4   7   13                         4  7
 (then delete the old 10 node from the right subtree — it had one child, 14... 
  actually 10's right child 14 takes its place)
```

### 5.5 Rotations (BST-invariant-preserving)

```text
 RIGHT rotation about y (left-heavy):     LEFT rotation about x (right-heavy):

       y                x                     x                  y
      / \              / \                   / \                / \
     x   C   ──►      A   y                 A   y     ──►       x   C
    / \                  / \                   / \             / \
   A   B                B   C                 B   C           A   B

 Inorder stays A x B y C in both — order preserved, height changed.
```

### 5.6 AVL rebalance cases

```text
  LL (right rotate):        RR (left rotate):
       z                        z
      /                          \
     y      ──►  y                y   ──►   y
    /          / \                 \       / \
   x          x   z                  x     z   x

  LR (left then right):     RL (right then left):
     z              z            z            z
    /              /              \            \
   y     ──►      x    ──► x       y   ──►      x   ──►  x
    \            /        / \       \          /       / \
     x          y        y   z       x        y       z   y
```

### 5.7 Red-black tree (colors & black-height)

```text
              13(B)
            /       \
         8(R)       17(R)
        /   \       /   \
      1(B)  11(B) 15(B) 25(B)
        \                 /
       6(R)            22(R)

 Invariants: root black; no red-red; every path root→NIL has equal black count.
 Longest path (via reds) ≤ 2 × shortest path ⇒ height = O(log n).
```

---

## 6. Syntax Reference

```cpp
// ---- Node ----
struct Node {
    int key;
    Node* left  = nullptr;
    Node* right = nullptr;
    explicit Node(int k) : key(k) {}
};

// ---- std::set / std::map are RED-BLACK TREES (ordered, O(log n)) ----
#include <set>
#include <map>
std::set<int> s = {5, 1, 3};        // stored sorted: 1 3 5
s.insert(2); s.erase(1);
s.count(3); s.contains(3);          // C++20 contains
auto it = s.lower_bound(3);         // first element >= 3
auto jt = s.upper_bound(3);         // first element > 3

std::map<std::string, int> m;
m["a"] = 1; m["b"] = 2;
for (const auto& [k, v] : m) { /* iterates in KEY-SORTED order */ }
m.lower_bound("a");                 // ordered range queries
auto next = m.find("a"); ++next;    // predecessor/successor via iterators

// multiset / multimap allow duplicate keys
#include <set>
std::multiset<int> ms = {1, 1, 2};  // keeps both 1s

// ---- ordered operations unique to trees (not in unordered_*) ----
// begin() = smallest, rbegin() = largest, in-order iteration, range [lo,hi)
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile all with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — BST insert, search, and inorder (sorted output)

```cpp
// bst_basic.cpp
#include <iostream>

struct Node {
    int key; Node* left = nullptr; Node* right = nullptr;
    explicit Node(int k) : key(k) {}
};

Node* insert(Node* root, int key) {
    if (!root) return new Node(key);
    if (key < root->key)      root->left  = insert(root->left, key);
    else if (key > root->key) root->right = insert(root->right, key);
    return root;                       // duplicates ignored
}

bool search(Node* root, int key) {
    while (root) {
        if (key == root->key) return true;
        root = (key < root->key) ? root->left : root->right;
    }
    return false;
}

void inorder(Node* root) {
    if (!root) return;
    inorder(root->left);
    std::cout << root->key << ' ';
    inorder(root->right);
}

void freeTree(Node* root) {            // postorder free
    if (!root) return;
    freeTree(root->left); freeTree(root->right); delete root;
}

int main() {
    Node* root = nullptr;
    for (int k : {8, 3, 10, 1, 6, 14, 4, 7, 13}) root = insert(root, k);
    std::cout << "inorder: "; inorder(root); std::cout << '\n';
    std::cout << "search 7:  " << std::boolalpha << search(root, 7)  << '\n';
    std::cout << "search 9:  " << search(root, 9)  << '\n';
    freeTree(root);
    return 0;
}
```

Expected output:

```text
inorder: 1 3 4 6 7 8 10 13 14 
search 7:  true
search 9:  false
```

### Example 2 — All four traversals (recursive + iterative + level-order)

```cpp
// traversals.cpp
#include <iostream>
#include <stack>
#include <queue>

struct Node {
    int key; Node* left = nullptr; Node* right = nullptr;
    explicit Node(int k) : key(k) {}
};
Node* ins(Node* r, int k) {
    if (!r) return new Node(k);
    if (k < r->key) r->left = ins(r->left, k); else r->right = ins(r->right, k);
    return r;
}
void freeTree(Node* r){ if(!r) return; freeTree(r->left); freeTree(r->right); delete r; }

void inorderIterative(Node* root) {
    std::stack<Node*> st; Node* cur = root;
    while (cur || !st.empty()) {
        while (cur) { st.push(cur); cur = cur->left; }   // go far left
        cur = st.top(); st.pop();
        std::cout << cur->key << ' ';
        cur = cur->right;
    }
}
void levelOrder(Node* root) {
    if (!root) return;
    std::queue<Node*> q; q.push(root);
    while (!q.empty()) {
        Node* n = q.front(); q.pop();
        std::cout << n->key << ' ';
        if (n->left)  q.push(n->left);
        if (n->right) q.push(n->right);
    }
}

int main() {
    Node* root = nullptr;
    for (int k : {8, 3, 10, 1, 6, 14, 4, 7, 13}) root = ins(root, k);
    std::cout << "inorder (iter): "; inorderIterative(root); std::cout << '\n';
    std::cout << "level order   : "; levelOrder(root);        std::cout << '\n';
    freeTree(root);
    return 0;
}
```

Expected output:

```text
inorder (iter): 1 3 4 6 7 8 10 13 14 
level order   : 8 3 10 1 6 14 4 7 13 
```

### Example 3 — BST deletion (all three cases)

```cpp
// bst_delete.cpp
#include <iostream>

struct Node { int key; Node* left=nullptr; Node* right=nullptr; explicit Node(int k):key(k){} };
Node* ins(Node* r,int k){ if(!r) return new Node(k);
    if(k<r->key) r->left=ins(r->left,k); else if(k>r->key) r->right=ins(r->right,k); return r; }
Node* minNode(Node* r){ while(r&&r->left) r=r->left; return r; }

Node* deleteKey(Node* root, int key) {
    if (!root) return nullptr;
    if (key < root->key)      root->left  = deleteKey(root->left, key);
    else if (key > root->key) root->right = deleteKey(root->right, key);
    else {
        if (!root->left)  { Node* r = root->right; delete root; return r; }  // case 1/2
        if (!root->right) { Node* l = root->left;  delete root; return l; }  // case 2
        Node* succ = minNode(root->right);        // case 3: two children
        root->key = succ->key;                    // copy successor key up
        root->right = deleteKey(root->right, succ->key);  // delete successor
    }
    return root;
}
void inorder(Node* r){ if(!r) return; inorder(r->left); std::cout<<r->key<<' '; inorder(r->right); }
void freeTree(Node* r){ if(!r) return; freeTree(r->left); freeTree(r->right); delete r; }

int main() {
    Node* root=nullptr;
    for(int k:{8,3,10,1,6,14,4,7,13}) root=ins(root,k);
    root=deleteKey(root,1);   // leaf
    root=deleteKey(root,14);  // one child (13)
    root=deleteKey(root,3);   // two children (successor = 4)
    std::cout<<"after deletes: "; inorder(root); std::cout<<'\n';
    freeTree(root);
    return 0;
}
```

Expected output:

```text
after deletes: 4 6 7 8 10 13 
```

### Example 4 — Validate a BST (bounds method)

```cpp
// validate_bst.cpp
#include <iostream>
#include <climits>

struct Node { long key; Node* left=nullptr; Node* right=nullptr; explicit Node(long k):key(k){} };

bool isBST(Node* n, long lo, long hi) {
    if (!n) return true;
    if (n->key <= lo || n->key >= hi) return false;   // must be strictly within (lo,hi)
    return isBST(n->left, lo, n->key) && isBST(n->right, n->key, hi);
}

int main() {
    // valid:      5            invalid: swap 1 and 6 under-node to break order
    Node* a=new Node(5); a->left=new Node(3); a->right=new Node(8);
    a->left->left=new Node(1); a->left->right=new Node(4);
    std::cout << "valid tree? " << std::boolalpha
              << isBST(a, LONG_MIN, LONG_MAX) << '\n';

    Node* b=new Node(5); b->left=new Node(3); b->right=new Node(8);
    b->left->right=new Node(6);   // 6 > 5 but is in LEFT subtree → invalid
    std::cout << "valid tree? " << isBST(b, LONG_MIN, LONG_MAX) << '\n';
    return 0;
}
```

Expected output:

```text
valid tree? true
valid tree? false
```

### Example 5 — Height, diameter, lowest common ancestor

```cpp
// tree_metrics.cpp
#include <iostream>
#include <algorithm>

struct Node { int key; Node* left=nullptr; Node* right=nullptr; explicit Node(int k):key(k){} };
Node* ins(Node* r,int k){ if(!r) return new Node(k);
    if(k<r->key) r->left=ins(r->left,k); else r->right=ins(r->right,k); return r; }
void freeTree(Node* r){ if(!r) return; freeTree(r->left); freeTree(r->right); delete r; }

int height(Node* n){ return n ? 1 + std::max(height(n->left), height(n->right)) : 0; }

int diameter(Node* n, int& best) {          // longest path between any two nodes (edges)
    if (!n) return 0;
    int l = diameter(n->left, best);
    int r = diameter(n->right, best);
    best = std::max(best, l + r);            // path through n uses l + r edges
    return 1 + std::max(l, r);
}

// LCA in a BST: split point where keys diverge.
Node* lca(Node* root, int a, int b) {
    while (root) {
        if (a < root->key && b < root->key)      root = root->left;
        else if (a > root->key && b > root->key) root = root->right;
        else return root;                    // diverges here → LCA
    }
    return nullptr;
}

int main() {
    Node* root=nullptr;
    for(int k:{8,3,10,1,6,14,4,7,13}) root=ins(root,k);
    std::cout << "height   = " << height(root) << '\n';
    int best=0; diameter(root,best);
    std::cout << "diameter = " << best << " edges\n";
    std::cout << "LCA(4,7) = " << lca(root,4,7)->key << '\n';
    std::cout << "LCA(1,7) = " << lca(root,1,7)->key << '\n';
    freeTree(root);
    return 0;
}
```

Expected output:

```text
height   = 4
diameter = 5 edges
LCA(4,7) = 6
LCA(1,7) = 3
```

### Example 6 — `std::map`/`std::set`: ordered operations & range queries

```cpp
// std_map_set.cpp
#include <iostream>
#include <map>
#include <set>

int main() {
    std::set<int> s = {50, 20, 80, 10, 30, 70, 90};   // stored sorted
    std::cout << "sorted: ";
    for (int x : s) std::cout << x << ' ';
    std::cout << '\n';

    std::cout << "lower_bound(35) = " << *s.lower_bound(35) << '\n';  // 50
    std::cout << "upper_bound(30) = " << *s.upper_bound(30) << '\n';  // 50

    // range query [20, 70): iterate a contiguous ordered slice
    std::cout << "range [20,70): ";
    for (auto it = s.lower_bound(20); it != s.lower_bound(70); ++it)
        std::cout << *it << ' ';
    std::cout << '\n';

    std::map<std::string,int> votes;
    for (std::string name : {"amy","bob","amy","cat","bob","amy"}) votes[name]++;
    for (const auto& [name,count] : votes)          // KEY-SORTED iteration
        std::cout << name << '=' << count << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output:

```text
sorted: 10 20 30 50 70 80 90 
lower_bound(35) = 50
upper_bound(30) = 50
range [20,70): 20 30 50 
amy=3 bob=2 cat=1 
```

### Example 7 — Kth smallest via inorder; build balanced BST from sorted array

```cpp
// kth_and_build.cpp
#include <iostream>
#include <vector>

struct Node { int key; Node* left=nullptr; Node* right=nullptr; explicit Node(int k):key(k){} };
void freeTree(Node* r){ if(!r) return; freeTree(r->left); freeTree(r->right); delete r; }

// Build a HEIGHT-BALANCED BST from a sorted array: pick middle as root, recurse.
Node* buildBalanced(const std::vector<int>& a, int lo, int hi) {
    if (lo > hi) return nullptr;
    int mid = lo + (hi - lo) / 2;
    Node* n = new Node(a[mid]);
    n->left  = buildBalanced(a, lo, mid - 1);
    n->right = buildBalanced(a, mid + 1, hi);
    return n;
}
int height(Node* n){ return n ? 1 + std::max(height(n->left),height(n->right)) : 0; }

void kthInorder(Node* n, int& k, int& result) {
    if (!n || k <= 0) return;
    kthInorder(n->left, k, result);
    if (--k == 0) { result = n->key; return; }
    kthInorder(n->right, k, result);
}

int main() {
    std::vector<int> sorted = {1,2,3,4,5,6,7};
    Node* root = buildBalanced(sorted, 0, static_cast<int>(sorted.size())-1);
    std::cout << "balanced height = " << height(root) << " (n=7)\n";   // 3
    int k=3, res=-1; kthInorder(root, k, res);
    std::cout << "3rd smallest = " << res << '\n';                     // 3
    freeTree(root);
    return 0;
}
```

Expected output:

```text
balanced height = 3 (n=7)
3rd smallest = 3
```

---

## 8. Step-by-Step Walkthrough

**Part A — Trace BST deletion of `3` (two children) in Example 3**, on the tree
`8(3(1,6(4,7)),10(_,14(13,_)))` after the first two deletes have already removed 1 and 14 → subtree under 3 is `3(_, 6(4,7))`... let's trace the general two-children delete of node `3` whose right subtree root is `6`:

1. `key(3) == root->key(3)` and node has **two children** → case 3.
2. `succ = minNode(root->right)`: go to `6`, then all-left → `4`. Successor is **4** (smallest key greater than 3).
3. Copy `succ->key (4)` into the node: the node now holds key `4` (temporarily two 4s exist).
4. Recursively `deleteKey(root->right, 4)`: descend into `6`, `4 < 6` go left to `4`, match; `4` is a **leaf** (case 1) → delete it, return null to `6->left`.
5. BST invariant restored: the node formerly `3` is now `4`, with right subtree `6(_,7)`. Inorder yields `4 6 7 …` — still sorted.

**Why the successor works:** the inorder successor is the *only* key that can sit where `z` was while keeping everything left < it < everything right, because it is the smallest key larger than `z` (all left-subtree keys are smaller; all remaining right-subtree keys are larger).

**Part B — Trace iterative inorder (Example 2)** on `8(3(1,6),10)` (simplified):

1. `cur=8`; push 8, cur=3; push 3, cur=1; push 1, cur=null. Stack `[8,3,1]`.
2. Pop 1 → print **1**; cur = 1->right = null.
3. Pop 3 → print **3**; cur = 3->right = 6; push 6, cur=6->left=null. Stack `[8,6]`.
4. Pop 6 → print **6**; cur=null.
5. Pop 8 → print **8**; cur = 8->right = 10; push 10, cur=null.
6. Pop 10 → print **10**; cur=null. Stack empty, done.

Output `1 3 6 8 10` — sorted. The stack simulates the recursion: "go as far left as possible, visit, then go right." Space is O(h) for the stack.

**Part C — Why balanced build (Example 7) gives height 3 for n=7:** choosing the middle element as the root splits the array into two halves of size 3, each recursively split into 1+1. Heights: 7→(3,3)→(1,1). Height = ⌈log₂(7+1)⌉ = 3. A naive left-to-right insert of `1..7` would produce a stick of height 7.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Node ownership | raw `Node*` + manual `delete` (postorder) | `std::unique_ptr<Node>` children (auto-free) |
| Ordered map/set | `std::map`/`std::set` (already RB-trees) | same + `contains` (C++20), `try_emplace`, `extract`/`merge` (node handles, C++17) |
| Iterate in order | iterator loop | structured bindings `for (auto& [k,v] : m)` |
| Search + insert | two lookups | `try_emplace`, `insert` returns `{it,bool}` |
| Move a node between maps | erase + insert (reallocates) | `map.extract(key)` + `other.insert(std::move(node))` — no realloc (C++17) |
| Null | `NULL`/`0` | `nullptr` |

Modern node-handle move (no reallocation of the node):

```cpp
#include <map>
std::map<int,std::string> a{{1,"x"}}, b;
auto node = a.extract(1);      // detach node from a
b.insert(std::move(node));     // splice into b — the node object is reused
```

RAII tree node:

```cpp
struct Node {
    int key;
    std::unique_ptr<Node> left, right;   // destroying root frees the whole tree
    explicit Node(int k) : key(k) {}
};
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Ordered map | `std::map` (RB-tree) | roll your own | `TreeMap` (RB-tree) | `BTreeMap` (B-tree!) | `sortedcontainers.SortedDict` (3rd-party) |
| Ordered set | `std::set` | — | `TreeSet` | `BTreeSet` | `sortedcontainers.SortedSet` |
| Balanced tree used | red-black | — | red-black | B-tree | (stdlib has none; uses lists/dicts) |
| Range query | `lower_bound`/`upper_bound` | — | `subMap`/`ceilingKey` | `range()` | `irange`/bisect |
| Node ownership | `unique_ptr`/raw | manual | GC | `Box`/ownership | GC |
| Worst-case lookup | O(log n) | — | O(log n) | O(log n) | O(log n) (sorted containers) |

**Notes:** Rust's stdlib deliberately ships a **B-tree** map/set (better cache behavior than pointer-chasing binary trees) rather than a red-black tree. Python's stdlib has no built-in balanced tree — programmers use `dict` (hash) for lookups and the third-party `sortedcontainers` (which uses lists of lists, not a tree) when ordering is needed. C++ and Java both standardize on red-black trees for their ordered containers.

---

## 11. Compiler Behavior & Memory Implications

- **Node size.** A BST node `{int key; Node* left; Node* right;}` is typically **24 bytes** on 64-bit (4-byte int + 4 padding + two 8-byte pointers). A red-black node adds a color bit — usually free (packed into padding or a pointer's low bit), so `std::map` nodes are ~**32–48 bytes** including parent pointer and color.
- **`std::map` node layout.** libstdc++/libc++ `_Rb_tree_node` stores a color, and **three** pointers (parent, left, right) plus the value — the parent pointer enables O(1) `++it`/`--it` iterator movement. This is heavier than a hash node but gives ordered iteration.
- **Pointer chasing & cache misses.** Every tree step follows a pointer to a heap-scattered node → likely cache miss (like linked lists, Ch 45). This is why B-trees (many keys per cache-line-sized node) win on modern hardware and why Rust chose B-trees.
- **Recursion depth.** Recursive traversal/insert/delete use O(h) stack. For a balanced tree h=O(log n) is safe; for a possibly-degenerate hand-rolled BST, deep recursion can overflow — prefer iterative or self-balancing.
- **`unique_ptr` destructor recursion.** As with lists, destroying a very deep `unique_ptr`-owned tree recurses; balanced trees keep depth O(log n) so this is fine.
- **`std::map` reference/iterator stability.** Insert/erase never invalidate references or iterators to *other* elements (nodes don't move) — a strong guarantee that hash maps share for references but not iterators.

---

## 12. Performance Considerations

- **Balanced tree ops are O(log n) guaranteed** — no worst-case cliff like hashing. Use `std::map` when you need predictable latency or ordering.
- **Hash beats tree for pure lookup** (O(1) avg vs O(log n)); tree beats hash when you need **sorted iteration, range queries, floor/ceiling, or worst-case bounds**.
- **`std::map` has poor cache locality** (pointer chasing). For read-mostly, order-needed data that fits in memory, a **sorted `std::vector` + binary search** (`std::lower_bound`) is often *faster* than `std::map` and uses far less memory — a common senior-level optimization.
- **AVL vs red-black:** AVL for lookup-heavy (tighter balance → shorter paths); red-black for update-heavy (fewer rotations). `std::map` (red-black) is the safe general default.
- **Avoid rebuilding;** use `extract`/`merge` (C++17) to move nodes between maps without reallocating.
- **Reserve isn't a thing for trees** (no bucket array); but bulk-constructing from a **sorted range** is faster (`std::map` can build in O(n) from sorted input via range constructor with hints).
- **Measure:** for hot lookup paths, benchmark `unordered_map`, `map`, and sorted-vector; the winner depends on size, key type, and access pattern.

---

## 13. Common Mistakes

- **Validating a BST by only checking immediate children** (`left < node < right` locally) — this is *wrong*; a node deep in the left subtree can still exceed the root. Use the **min/max bounds** method or inorder-monotonicity.
- **Forgetting the two-children delete case** or picking the wrong replacement (must be inorder successor or predecessor).
- **Recursion on a degenerate tree** → stack overflow. Balance, or iterate.
- **Assuming BST operations are O(log n)** without balancing — a plain BST is O(n) worst case (sorted insertion).
- **Memory leaks:** not freeing the tree (use postorder free or `unique_ptr`).
- **Comparing `std::map` and `unordered_map` as interchangeable** — they differ in ordering and worst-case guarantees.
- **Using `map::operator[]` for lookups** — like `unordered_map`, it **inserts** a default on miss. Use `find`/`contains`/`at`.
- **Off-by-one in `lower_bound`/`upper_bound`** — `lower_bound` is `>= x`, `upper_bound` is `> x`.
- **Modifying a key in place** (via `const_cast`) — breaks the tree ordering; keys are `const` in `std::map` for this reason.
- **Confusing height (edges to deepest leaf) with depth (edges from root)** — define them precisely in interviews.

---

## 14. Best Practices & Coding Standards

- **Use `std::map`/`std::set`** for ordered associative needs; **`std::unordered_map`** (Ch 47) when order is irrelevant and average speed matters.
- **Own tree nodes with `unique_ptr`** in hand-rolled trees; free with postorder if using raw pointers.
- **Prefer iterative traversal** (explicit stack/queue) when depth may be large; recursion for balanced trees is clean and fine.
- **Validate BSTs with the bounds/inorder method**, never local-only checks.
- **Use `find`/`contains`/`at`, not `operator[]`, for lookups** on `std::map`.
- **Exploit ordered ops:** `lower_bound`/`upper_bound` for range queries, floor/ceiling; `begin()`/`rbegin()` for min/max.
- **Consider a sorted `vector`** for read-mostly ordered data (better locality than `std::map`).
- **Use `extract`/`merge`** (C++17) to move nodes between trees efficiently.
- **Never hand-roll a balanced tree in production** unless you must — `std::map` is battle-tested; hand-rolled AVL/RB is for interviews/learning.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Implement BST insert/search/delete" — especially the two-children delete with successor.
- "Validate a BST" — the classic trap is the local-only check; they want bounds or inorder.
- "Traversals" — all four, iterative inorder with a stack, level-order with a queue.
- "Lowest common ancestor" — BST version (compare keys) and general binary-tree version (recurse).
- "Height / diameter / balanced check" — recursion returning height while updating a global best.
- "Kth smallest in a BST" — inorder with a counter (or augmented subtree sizes for O(log n)).
- "Why does `std::map` use red-black and not AVL?" — fewer rotations on update; balanced trade-off.
- "map vs unordered_map — when?" — ordering, range, worst-case vs average O(1).
- "Serialize/deserialize a tree" — preorder with null markers.

**Real industry usage:**

- **`std::map`/`std::set`** back countless ordered indexes, interval structures, and "keep sorted" needs in C++ codebases.
- **Red-black trees** run the **Linux CFS scheduler** (tasks keyed by virtual runtime), Java's `TreeMap`, and many language runtimes.
- **B/B+ trees** (generalized balanced trees) are the backbone of **database indexes and filesystems** — the on-disk analog of this chapter.
- **Interval trees / order-statistic trees** (augmented balanced BSTs) power scheduling, computational geometry, and rank/select queries.
- **Parse trees / ASTs** in compilers are trees (Ch 01); the DOM in browsers is a tree.

---

## 16. FAQs

**Q: Why can a BST be O(n) instead of O(log n)?**
A: If keys are inserted in sorted (or reverse-sorted) order, the tree degenerates into a linked list of height n−1. Self-balancing (AVL/red-black) prevents this.

**Q: What makes inorder traversal special for a BST?**
A: It visits keys in **sorted ascending order**, because it processes left subtree (< node), then node, then right subtree (> node). This underlies validate-BST and kth-smallest.

**Q: How do I delete a node with two children?**
A: Replace its key with its **inorder successor** (min of right subtree) or predecessor (max of left subtree), then delete that successor/predecessor (which has ≤ 1 child).

**Q: AVL vs red-black — which is "better"?**
A: AVL is more strictly balanced → faster lookups; red-black does fewer rotations → cheaper inserts/deletes. `std::map` uses red-black as a general-purpose balance. AVL suits read-heavy workloads.

**Q: Why does `std::map` use a tree and `std::unordered_map` a hash table?**
A: `map` guarantees **sorted order and O(log n) worst case**; `unordered_map` gives **average O(1)** but no order and O(n) worst case. Different guarantees for different needs.

**Q: Is `std::map::operator[]` safe for lookups?**
A: No — it inserts a default-constructed value if the key is missing. Use `find`/`contains`/`at`.

**Q: How do I validate a BST correctly?**
A: Track an allowed `(lo, hi)` range as you recurse (each node must lie strictly inside, and it tightens the bound for children), or check that an inorder traversal is strictly increasing.

**Q: What's the difference between height and depth?**
A: **Depth** of a node = edges from the root down to it. **Height** of a node = edges down to its deepest leaf. Tree height = root's height.

**Q: Why do databases use B-trees instead of binary trees?**
A: Disk/SSD access is per-page; B-trees pack many keys per node (one page = one I/O), giving tiny height (few I/Os) for billions of keys, unlike deep binary trees.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. Inorder traversal of a BST yields keys in:
   A) random order B) sorted ascending C) sorted descending D) level order
2. A balanced binary tree of n nodes has height:
   A) O(n) B) O(log n) C) O(1) D) O(n log n)
3. Worst-case height of a plain BST is:
   A) O(log n) B) O(√n) C) O(n) D) O(1)
4. Deleting a node with two children uses its:
   A) parent B) inorder successor/predecessor C) sibling D) root
5. Level-order traversal uses a:
   A) stack B) queue C) heap D) hash map
6. `std::map` is implemented as a:
   A) hash table B) red-black tree C) AVL tree D) B-tree
7. AVL balance factor is kept in:
   A) {−2,0,2} B) {−1,0,1} C) {0,1} D) any range
8. A rotation is:
   A) O(log n) B) O(n) C) O(1) D) O(n log n)
9. Red-black invariant #4 forbids:
   A) black-black B) red-red (red parent with red child) C) any color D) leaves
10. `lower_bound(x)` returns the first element:
    A) > x B) >= x C) < x D) == x only
11. Preorder traversal is useful for:
    A) freeing a tree B) sorted output C) serializing/copying D) BFS
12. Postorder traversal is useful for:
    A) freeing a tree B) sorted output C) BFS D) range query
13. Which guarantees O(log n) worst-case search?
    A) plain BST B) AVL/red-black C) hash table D) array
14. `std::map::operator[]` on a missing key:
    A) throws B) returns end() C) inserts a default D) is UB
15. To validate a BST you should:
    A) check each node vs its children only B) use min/max bounds or inorder C) count nodes D) check height
16. Number of edges in a tree of n nodes:
    A) n B) n−1 C) n+1 D) 2n
17. Red-black trees do at most how many rotations on insert:
    A) O(log n) B) constant (≤2) C) O(n) D) 0
18. Which is best for range queries [lo,hi)?
    A) unordered_map B) map/set C) hash set D) stack
19. The inorder successor of a node with a right subtree is:
    A) its parent B) min of its right subtree C) max of its left subtree D) its right child always
20. `std::set` stores elements:
    A) in insertion order B) sorted C) hashed D) reversed

### 17.2 Output Prediction (10)

1.
```cpp
// BST insert 5,3,7,2,4; print inorder
```
2.
```cpp
// BST insert 5,3,7,2,4; print preorder
```
3.
```cpp
#include <iostream>
#include <set>
int main(){ std::set<int> s{5,3,8,1,3}; for(int x:s) std::cout<<x; }
```
4.
```cpp
#include <iostream>
#include <map>
int main(){ std::map<int,int> m; m[2]=20;m[1]=10;m[3]=30; for(auto&[k,v]:m) std::cout<<k; }
```
5.
```cpp
#include <iostream>
#include <set>
int main(){ std::set<int> s{10,20,30,40}; std::cout<<*s.lower_bound(25)<<*s.upper_bound(30); }
```
6.
```cpp
#include <iostream>
#include <map>
int main(){ std::map<char,int> m; for(char c:std::string("bab")) m[c]++; std::cout<<m['a']<<m['b']; }
```
7.
```cpp
#include <iostream>
#include <set>
int main(){ std::set<int> s{1,2,3}; std::cout<<s.count(2)<<s.count(9)<<s.size(); }
```
8.
```cpp
// tree 4(2(1,3),6(5,7)); print level order
```
9.
```cpp
#include <iostream>
#include <map>
int main(){ std::map<int,int> m{{1,1},{2,2},{3,3}}; auto it=m.find(2); std::cout<<(++it)->first; }
```
10.
```cpp
// height of tree 1(_,2(_,3(_,4))) (a right stick of 4 nodes), print height in edges
```

### 17.3 Debugging (10)

1. `isBST` checks only `node->left->key < node->key && node->right->key > node->key`; passes an invalid tree. Fix?
2. Two-children delete replaces with the **left child** instead of the successor → breaks order. Fix?
3. Recursive inorder on a 1M-node right-stick BST → stack overflow. Fix?
4. `map<string,int> m; if (m["x"]) ...` grows the map unexpectedly. Fix?
5. Tree freed with **preorder** (`delete node; free(left); free(right);`) → use-after-free. Fix?
6. Level-order uses a **stack** instead of a queue → wrong order. Fix?
7. AVL insert doesn't update heights after rotation → wrong balance factors. Fix?
8. `lower_bound` used where `upper_bound` needed for an inclusive-end range. Symptom & fix?
9. Hand-rolled BST leaks because delete only unlinks but never `delete`s the node. Fix?
10. LCA function assumes a BST but is called on a non-BST binary tree → wrong answer. Fix?

### 17.4 Coding (10)

1. Recursive inorder, preorder, postorder printers.
2. Iterative preorder using a stack.
3. Count the number of nodes and the number of leaves.
4. Check whether a binary tree is height-balanced (|left−right| ≤ 1 everywhere) in O(n).
5. Find the min and max key in a BST.
6. Inorder successor of a given key in a BST (with parent pointers or by search).
7. Mirror/invert a binary tree.
8. Level-order returning `vector<vector<int>>` (one inner vector per level).
9. Serialize and deserialize a binary tree (preorder with '#'' for null).
10. Convert a sorted array into a height-balanced BST (as in Example 7).

### 17.5 Advanced Coding (5)

1. Implement a full **AVL tree** with insert + all four rotation cases and height maintenance; verify balance after random inserts.
2. Implement **red-black tree insertion** with recoloring and rotations (root black, no red-red, fix-up loop).
3. Implement an **order-statistic tree** (augment nodes with subtree size) supporting `kthSmallest(k)` and `rank(key)` in O(log n).
4. Lowest common ancestor in a **general** binary tree (no BST property) in O(n).
5. Serialize/deserialize a BST compactly using the BST property (preorder alone suffices — no null markers needed) and rebuild in O(n).

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Design a data structure to support insert, delete, and 'find kth smallest' all in O(log n)." *(Order-statistic tree.)*
2. **(Meta-style)** "Given a stream of numbers, at any time return the median efficiently." *(Two heaps — Ch 49 — or a balanced BST / order-statistic tree.)*
3. **(Amazon-style)** "You have 100M sorted keys queried by range on disk. Which structure and why?" *(B+ tree — page-sized nodes, few I/Os.)*
4. **(Bloomberg-style)** "`std::map` lookups are hot and the data is read-mostly. How would you speed it up?" *(Sorted `vector` + `lower_bound` for locality; or `unordered_map` if order not needed.)*
5. **(Microsoft-style)** "Validate whether a given binary tree is a valid BST and, if not, identify the two swapped nodes." *(Inorder traversal; find the two out-of-order elements.)*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑C, 4‑B, 5‑B, 6‑B, 7‑B, 8‑C, 9‑B, 10‑B, 11‑C, 12‑A, 13‑B, 14‑C, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `2 3 4 5 7` (inorder = sorted).
2. `5 3 2 4 7` (preorder: root, left subtree, right subtree).
3. `1358` — set is sorted & unique: {1,3,5,8}.
4. `123` — map iterates by sorted key.
5. `30` then `40` → `3040` (lower_bound(25)=30, upper_bound(30)=40).
6. `12` — 'a' once, 'b' twice.
7. `1` (count 2), `0` (count 9), `3` (size) → `103`.
8. `4 2 6 1 3 5 7`.
9. `3` — `find(2)` then `++it` points to key 3.
10. `3` edges (4 nodes in a stick → height 3 edges).

**Debugging:**
1. Local check is insufficient; a deep descendant can violate order. Use `isBST(node, lo, hi)` bounds or verify inorder is strictly increasing.
2. Must use inorder **successor** (min of right) or **predecessor** (max of left), not an arbitrary child.
3. Degenerate depth → overflow. Use iterative traversal, or a self-balancing tree so depth is O(log n).
4. `operator[]` inserts a default. Use `if (m.count("x"))` or `m.find`/`m.contains`.
5. Freeing must be **postorder** (free children *before* the parent). Reorder to `free(left); free(right); delete node;`.
6. Use a **queue** for level-order; a stack gives depth-first order.
7. After each rotation and insert, recompute node heights bottom-up before checking balance factors.
8. For an inclusive upper end `[lo, hi]`, iterate to `upper_bound(hi)`; using `lower_bound(hi)` drops elements equal to `hi`. Choose the right bound.
9. Actually `delete` the removed node (or use `unique_ptr`), not just unlink it.
10. The key-comparison LCA only works on BSTs. For a general tree, recurse: if the node is one of the targets or the targets split across subtrees, it's the LCA.

**Coding (reference sketches):**
1. Standard recursive orders (see Example 1/2).
2.
```cpp
void preIter(Node* r){ if(!r)return; std::stack<Node*> st; st.push(r);
  while(!st.empty()){ Node* n=st.top(); st.pop(); std::cout<<n->key<<' ';
    if(n->right) st.push(n->right); if(n->left) st.push(n->left);} }
```
3. `int count(Node* n){return n?1+count(n->left)+count(n->right):0;}`; leaves: `n && !left && !right ? 1 : count(left)+count(right)`.
4.
```cpp
int h(Node* n,bool& ok){ if(!n) return 0; int l=h(n->left,ok),r=h(n->right,ok);
  if(std::abs(l-r)>1) ok=false; return 1+std::max(l,r);} // ok=false ⇒ unbalanced
```
5. min = leftmost, max = rightmost (walk `left`/`right` to null).
6. If node has right subtree → successor = min of right subtree; else climb parents until you come from a left child (needs parent pointers), or track the last "went left" ancestor during search.
7. `swap(n->left, n->right)` recursively (invert).
8. Level-order collecting per-level vectors (see Ch 46 Example 10).
9.
```cpp
void ser(Node* n,std::string& s){ if(!n){s+="# ";return;} s+=std::to_string(n->key)+" "; ser(n->left,s); ser(n->right,s);}
// deser: read tokens; '#'→null; else make node, recurse left then right.
```
10. See Example 7 `buildBalanced`.

**Advanced (sketches):**
1. AVL: node stores `height`; after recursive insert, update height, compute balance; if >1 or <−1 apply LL/LR/RR/RL. Each fix is O(1) rotations; overall O(log n).
2. Red-black insert: insert as red; while parent is red, look at uncle: red → recolor and move up; black → rotate (with the 4 sub-cases) and recolor; finally paint root black.
3. Order-statistic: each node stores `size` = subtree node count; `kthSmallest`: compare k to `size(left)+1` to go left/return/right; `rank`: accumulate left sizes along the search path. Maintain `size` on insert/delete/rotate.
4.
```cpp
Node* lca(Node* r,Node* a,Node* b){ if(!r||r==a||r==b) return r;
  Node* L=lca(r->left,a,b); Node* R=lca(r->right,a,b);
  return (L&&R)?r:(L?L:R); }
```
5. BST serialize = preorder keys only; deserialize with a running upper-bound (or recursion on value ranges) rebuilds uniquely because the BST property fixes structure. O(n).

---

## 18. Memory Tricks

- **"Left less, Right more"** — the BST invariant in three words.
- **"Inorder = In sorted order."**
- **PreOrder = "Print then children" (serialize); PostOrder = "children then Poof/free."**
- **"BFS uses a queue; DFS uses a stack (or recursion)."**
- **Delete two-children = "successor steals the seat"** (min of right subtree).
- **AVL = "±1, rotate a lot"; Red-Black = "≤2× tall, recolor mostly."**
- **"LL→R, RR→L, LR→LR, RL→RL"** for the AVL rotation cases.
- **`lower_bound` = "≥"; `upper_bound` = ">".**
- **"map = tree = sorted; unordered_map = hash = fast."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A binary search tree keeps keys ordered so that at each node all left-subtree keys are smaller and all right-subtree keys are larger; this gives O(h) search/insert/delete and makes **inorder traversal produce sorted output**. Deletion has three cases, the tricky one (two children) replaced by the **inorder successor**. The catch is that a plain BST can degenerate into a height-n "stick" on sorted input, collapsing to O(n). **Self-balancing trees** fix this using O(1) **rotations**: **AVL trees** keep every node's balance factor in {−1,0,+1} (strict balance, fastest lookups, more rotations), while **red-black trees** enforce five color invariants that keep the longest path within 2× the shortest (looser balance, fewer rotations on update). C++'s `std::map`/`std::set` are red-black trees, giving guaranteed O(log n) and **ordered** operations (range queries, `lower_bound`/`upper_bound`, in-order iteration) that hash tables cannot. Choose a tree when you need order, range queries, or worst-case bounds; choose a hash table (Ch 47) for average O(1) unordered lookup. On disk, B/B+ trees generalize this idea to minimize I/O. The essential interview skills are the four traversals (recursive and iterative), correct BST validation via bounds/inorder, deletion, LCA, height/diameter, and building a balanced BST from sorted data.

**Pointer-based recap:**
- → **BST invariant:** left < node < right (recursively) ⇒ **inorder = sorted**.
- → **Search/insert/delete = O(h)**; balanced h=O(log n), degenerate h=O(n).
- → **Delete two children** ⇒ replace with **inorder successor** (min of right subtree).
- → **Traversals:** in (sorted), pre (serialize), post (free), level (BFS/queue); iterative uses explicit stack/queue.
- → **Rotations** = O(1), preserve inorder; the balancing primitive.
- → **AVL** = strict (±1), fastest reads, more rotations; **Red-Black** = loose (≤2×), fewer rotations, used by `std::map`.
- → **`std::map`/`set`** = red-black, O(log n) worst case, **ordered** (range/`lower_bound`).
- → **map vs unordered_map:** ordered+worst-case-bound vs average O(1) unordered.
- → **Validate BST** with min/max bounds or inorder monotonicity (not local-only).
- → **B/B+ trees** for disk (page-sized nodes → few I/Os).
- → Own nodes with **unique_ptr**; free raw trees in **postorder**.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────── TREES · BST · AVL · RED-BLACK CHEAT SHEET ────────────────┐
│ BST INVARIANT: left subtree < node < right subtree (recursively)          │
│   ⇒ INORDER (L,N,R) = SORTED ascending                                    │
│ OPS: search/insert/delete = O(h); balanced O(log n), stick O(n)           │
│ DELETE: leaf→remove; 1 child→splice; 2 children→inorder successor         │
│                                                                           │
│ TRAVERSALS:                                                               │
│   inorder  L N R  → sorted        preorder  N L R  → serialize/copy       │
│   postorder L R N → free/eval     level-order (BFS) → queue               │
│   iterative inorder: push-lefts, pop+visit, go right                      │
│                                                                           │
│ ROTATIONS (O(1), keep inorder): right (left-heavy), left (right-heavy)    │
│ AVL: balance factor ∈{-1,0,1}; cases LL(R), RR(L), LR(L,R), RL(R,L)       │
│      strict balance → fastest lookups, more rotations                     │
│ RED-BLACK (std::map/set): root black; no red-red; equal black-height      │
│      height ≤ 2·log₂n; insert ≤2 rotations, delete ≤3 → cheap updates     │
│                                                                           │
│ ORDERED OPS (trees only): lower_bound(≥), upper_bound(>), range,          │
│    begin=min, rbegin=max, in-order iteration                              │
│ map (tree, O(log n), SORTED, worst-case bound)                            │
│   vs unordered_map (hash, avg O(1), no order, worst O(n))                 │
│ VALIDATE BST: bounds (lo,hi) or strictly-increasing inorder (NOT local)   │
│ DISK: B/B+ trees (many keys/node) → minimal I/O (databases/filesystems)   │
│ map::operator[] INSERTS on miss → use find/contains/at for lookups        │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *BST* = left < node < right; *inorder* = sorted.
- *Two-children delete* → inorder successor.
- *Plain BST worst case* = O(n) (stick); *balanced* = O(log n).
- *AVL* = strict ±1; *Red-Black* = loose, ≤ few rotations (used by `std::map`).
- *Rotation* = O(1), preserves order.
- *map* = tree/sorted/O(log n); *unordered_map* = hash/unordered/avg O(1).
- *Validate BST* = bounds or inorder monotonic.
- *Databases* use B/B+ trees for few disk I/Os.

---

*End of Chapter 48. Next: [Chapter 49 — Heaps & Priority Queues](ch49-heaps.md).*
