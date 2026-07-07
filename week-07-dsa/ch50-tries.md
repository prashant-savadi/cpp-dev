# Chapter 50 — Tries

> **Frequency:** ⭐⭐⭐ (Frequently Asked) | **Difficulty:** Medium | **Expected interview time:** 15–25 min | **Importance:** 8/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 45 (Strings & Linked Lists), Ch 47 (Hash Tables), Ch 48 (Trees)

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

- Define a **trie** (prefix tree), explain how it stores a set of strings by **shared prefixes**, and why lookup is **O(L)** in the key length — independent of the number of keys.
- Implement a trie with `insert`, `search` (exact), and `startsWith` (prefix), using both an **array-of-children** and a **hash-map-of-children** node layout.
- Implement **prefix autocomplete** (collect all words under a prefix) and **word count / deletion**.
- Compare a trie against a **hash set** and a **balanced BST** for string workloads, and articulate the memory trade-off.
- Explain and implement variants: **compressed trie (radix/PATRICIA)**, **ternary search tree**, and a **bitwise trie** for the "maximum XOR" problem.
- Solve canonical trie interview problems: implement `Trie`, word search / word break, replace-words, and maximum-XOR-of-two-numbers.

---

## 2. Prerequisites

- **Chapter 45:** strings (characters, null terminator) and node/pointer manipulation.
- **Chapter 47:** hash tables — the main alternative for string membership, compared throughout.
- **Chapter 48:** trees and recursion (a trie is a multi-way tree).
- Familiarity with `char`-to-index mapping (`c - 'a'`). All trie-specific terms (node, edge label, terminal flag, prefix) are defined here.

---

## 3. Intuition & Real-World Analogy

### The problem tries solve

A hash set answers "is this exact word present?" in O(1) average, but it **cannot answer prefix questions** ("which words start with `pre`?") without scanning everything, and it stores each key independently even when thousands share long prefixes. A **trie** organizes strings by their **shared prefixes** so that:
- looking up a word takes time proportional to the **word's length**, not the number of words, and
- **prefix queries** (autocomplete, spell-check, IP routing) are natural and fast.

### Analogy 1 — A dictionary's thumb-index tabs

A physical dictionary has tabs: A, B, C, … Under "C" you find "Ca", "Ce", "Ch", … and under "Ch" you find "Cha", "Che", … Each step narrows by **one more letter**. A trie is exactly this nested tabbing carried to every character: to find "cat" you follow the `c` edge, then `a`, then `t`. Words sharing a prefix share the same early path.

### Analogy 2 — A phone contact search

When you type "Jo" into contacts, the app instantly shows "John," "Joanna," "Jordan." It walks down the `J → o` path and lists everything beneath. That live prefix autocomplete is the trie's signature feature — the reason search boxes and IDEs use them.

### Analogy 3 — A family surname tree

Everyone whose name starts with "Mc" branches off one "Mc" node; "McDonald" and "McDowell" share the `M → c → D → o` path and only diverge at the 5th letter. Storing the shared prefix **once** is the trie's memory idea (and compressed tries push this further by collapsing single-child chains).

> **Why tries exist:** they make **prefix** the first-class operation. When your problem is about *beginnings of strings* — autocomplete, dictionaries, routing tables, longest-prefix match — a trie turns awkward O(N·L) scans into clean O(L) walks.

---

## 4. Complete Explanation (Theory)

### 4.1 Structure

A **trie** (from re**trie**val; often pronounced "try" to distinguish from "tree") is a **multi-way tree** where:
- The **root** represents the empty prefix `""`.
- Each **edge** is labeled with a single character.
- The path from the root to a node spells out a **prefix**.
- A node carries a boolean **`isEnd`** (terminal) flag marking that the prefix spelled so far is a **complete inserted word**.

Crucially, **characters live on the edges/positions, not stored in nodes as keys**; a node's identity is the prefix that reaches it. Words that share a prefix share the same nodes for that prefix.

### 4.2 Node layouts

Two common ways to store a node's children:

1. **Fixed array** `children[ALPHABET]` (e.g., `Node* children[26]` for lowercase English). O(1) child access by `c - 'a'`, but **wastes memory** (26 pointers per node even if only a couple are used) — poor for large/sparse alphabets (Unicode).
2. **Hash map** `unordered_map<char, Node*>` (or a small sorted vector) per node. Memory proportional to actual children; slightly slower access; scales to any alphabet.

The array layout is fastest for small fixed alphabets; the map layout is the general-purpose choice.

### 4.3 Core operations & complexity

Let **L** = length of the key, **Σ** = alphabet size, **N** = number of keys.

| Operation | Cost | Notes |
|-----------|------|-------|
| `insert(word)` | O(L) | create missing child nodes along the path; mark `isEnd` |
| `search(word)` (exact) | O(L) | walk the path; success iff path exists **and** `isEnd` |
| `startsWith(prefix)` | O(L) | walk the path; success iff the path exists (ignore `isEnd`) |
| collect all words under a prefix | O(L + total chars of matches) | walk to prefix node, then DFS |
| `erase(word)` | O(L) | unset `isEnd`; prune now-empty nodes bottom-up |
| space | O(N·L·Σ) worst (array) / O(total chars) shared | shared prefixes save space |

**Key insight:** search cost depends on **L only**, *not* on N. A trie with a million words still finds "cat" in 3 steps. A hash set is also O(L) (it must hash the whole key), so the *speed* is comparable; the trie's advantage is **prefix operations and ordering**, not raw exact-match speed.

### 4.4 Trie vs hash set vs balanced BST (for strings)

| Property | Trie | Hash set (`unordered_set<string>`) | BST set (`set<string>`) |
|----------|------|-----------------------------------|-------------------------|
| Exact search | O(L) | O(L) avg (hash the key) | O(L·log N) (compares strings) |
| Prefix query / autocomplete | **O(L + matches)** natural | ✗ O(N·L) scan | ✗ awkward (range on prefix works partially) |
| Sorted iteration | **yes** (DFS in edge order) | no | yes |
| Longest-prefix match | **yes** (routing) | no | no |
| Worst-case bound | O(L) | O(N·L) (all collide) | O(L·log N) |
| Memory | high (many nodes/pointers) | compact | moderate |
| No hashing / no collisions | ✓ | relies on good hash | ✓ |

**Rule of thumb:** use a **trie when prefixes matter** (autocomplete, dictionary, routing, XOR tricks); use a **hash set** for plain membership; use a **BST/`set`** when you need sorted order but not prefixes.

### 4.5 Deletion (prune carefully)

To delete a word:
1. Walk to its terminal node; if the path doesn't exist or `isEnd` is false, the word isn't present.
2. Set `isEnd = false`.
3. Walk back up, **pruning** each node that (a) is not a terminal for another word **and** (b) has no children. Stop pruning at the first node that is still needed (a prefix of another word or a shared branch point).

Do **not** delete a node that other words still traverse.

### 4.6 Variants

- **Compressed trie / Radix tree / PATRICIA trie:** collapse chains of single-child nodes into one edge labeled with a **string** (not a single char). Saves nodes for sparse data; used in IP routing tables (**longest-prefix match**) and in-memory indexes.
- **Ternary Search Tree (TST):** each node has three children (`<`, `=`, `>`) like a BST on characters; far less memory than a 26-way array trie, with O(L + log Σ)-ish lookups. A good middle ground.
- **Bitwise / binary trie:** the "alphabet" is `{0, 1}` and keys are the bits of integers (fixed width, e.g., 32 bits). Enables **maximum-XOR** queries: to maximize XOR with a query, at each bit greedily follow the **opposite** bit if it exists.
- **Suffix trie / suffix tree / suffix automaton:** store all suffixes of a string for substring search (advanced; awareness level).
- **DAWG (directed acyclic word graph):** merges common suffixes too, further compressing a dictionary.

### 4.7 Why the terminal flag matters

Without `isEnd`, you cannot distinguish a stored word from a mere prefix. If you insert "car" and "card", the node after "car" must be marked terminal (car is a word) even though it continues to "card". `search("car")` returns true only because `isEnd` is set there; `search("ca")` returns false because that node exists but `isEnd` is false; `startsWith("ca")` returns true (path exists). This three-way distinction is the crux of trie correctness.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 A trie storing {"cat", "car", "card", "dog", "do"}

```text
                     (root)
                    /      \
                 c /        \ d
                  ●          ●
               a /          o● (isEnd: "do")
                ●            \ g
             t / \ r          ●  (isEnd: "dog")
    (isEnd)  ●   ●  (isEnd: "car")
    "cat"        \ d
                  ●  (isEnd: "card")

 Nodes marked (isEnd) are complete words. "ca" exists as a path but is NOT a word.
 "car" shares c→a→r with "card"; "cat" shares c→a with them.
```

### 5.2 Node with array-of-children (lowercase)

```text
 struct Node {
   bool isEnd;
   Node* children[26];   // index = c - 'a'
 };

  children[]:  a  b  c  d ... o ... t ... z
              [∅][∅][●][∅]...[∅]...[●]...[∅]
                     │            │
                     ▼            ▼
                  next 'c' node  next 't' node
 → O(1) access, but 26 pointer slots per node (mostly empty = wasted memory).
```

### 5.3 search vs startsWith

```text
 Trie has {"car","card"}:

 search("car")     → walk c→a→r, node exists AND isEnd=true  → TRUE
 search("ca")      → walk c→a, node exists but isEnd=false    → FALSE (prefix only)
 startsWith("ca")  → walk c→a, node exists (ignore isEnd)     → TRUE
 search("care")    → walk c→a→r→e, 'e' child missing          → FALSE
```

### 5.4 Autocomplete: collect words under "ca"

```text
 walk to node("ca"), then DFS collecting isEnd nodes:

        ca●
        / \
     t /   \ r
      ●("cat")  ●("car")
                 \ d
                  ●("card")

 DFS in edge order → ["car", "card", "cat"]  (sorted if children visited a..z)
```

### 5.5 Bitwise trie for maximum XOR

```text
 Insert 3 (011) and 5 (101) as 3-bit numbers (MSB first):

           root
          0/   \1
          ●     ●          bit2
        1/       \0
        ●         ●        bit1
      1/           \1
      ●             ●      bit0
    (=3: 011)     (=5: 101)

 query maxXOR(4=100): at each bit, go to the OPPOSITE bit if available:
   bit2: want opposite of 1 → 0 branch exists (→3's path) ...greedy MSB-first
   → picks the number maximizing the XOR.
```

---

## 6. Syntax Reference

```cpp
// ---- Array-of-children trie (lowercase a-z) ----
struct TrieNode {
    bool isEnd = false;
    TrieNode* children[26] = {};   // all nullptr initially
};

// child access: node->children[c - 'a']

// ---- Hash-map-of-children (any char) ----
#include <unordered_map>
struct MapNode {
    bool isEnd = false;
    std::unordered_map<char, MapNode*> children;
};

// ---- Insert pattern ----
// cur = root; for each ch: if (!cur->children[i]) cur->children[i] = new Node;
//                          cur = cur->children[i];
// cur->isEnd = true;

// ---- Search pattern ----
// cur = root; for each ch: if (!cur->children[i]) return false; cur = child;
// return cur->isEnd;         // exact
// return true;               // startsWith (ignore isEnd)
```

There is no standard-library trie in C++; you implement one (or use `std::map`/`std::unordered_map` keyed by full strings for non-prefix needs).

---

## 7. Worked Examples (Copyable, Compilable)

> Compile all with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — A trie (array children) with insert / search / startsWith

```cpp
// trie_array.cpp
#include <iostream>
#include <string>

class Trie {
    struct Node {
        bool isEnd = false;
        Node* children[26] = {};
    };
    Node* root = new Node();

    void freeNode(Node* n) {
        for (Node* c : n->children) if (c) freeNode(c);
        delete n;
    }
public:
    ~Trie() { freeNode(root); }

    void insert(const std::string& word) {
        Node* cur = root;
        for (char ch : word) {
            int i = ch - 'a';
            if (!cur->children[i]) cur->children[i] = new Node();
            cur = cur->children[i];
        }
        cur->isEnd = true;
    }
    bool search(const std::string& word) const {
        const Node* cur = walk(word);
        return cur && cur->isEnd;
    }
    bool startsWith(const std::string& prefix) const {
        return walk(prefix) != nullptr;
    }
private:
    const Node* walk(const std::string& s) const {
        const Node* cur = root;
        for (char ch : s) {
            int i = ch - 'a';
            if (!cur->children[i]) return nullptr;
            cur = cur->children[i];
        }
        return cur;
    }
};

int main() {
    Trie t;
    for (std::string w : {"cat", "car", "card", "dog", "do"}) t.insert(w);
    std::cout << std::boolalpha;
    std::cout << "search car   = " << t.search("car")      << '\n';  // true
    std::cout << "search ca    = " << t.search("ca")       << '\n';  // false
    std::cout << "startsWith ca= " << t.startsWith("ca")   << '\n';  // true
    std::cout << "search care  = " << t.search("care")     << '\n';  // false
    std::cout << "search do    = " << t.search("do")       << '\n';  // true
    return 0;
}
```

Expected output:

```text
search car   = true
search ca    = false
startsWith ca= true
search care  = false
search do    = true
```

### Example 2 — Autocomplete: collect all words with a prefix (sorted)

```cpp
// trie_autocomplete.cpp
#include <iostream>
#include <string>
#include <vector>

class Trie {
    struct Node { bool isEnd = false; Node* ch[26] = {}; };
    Node* root = new Node();
    void freeNode(Node* n){ for(Node* c:n->ch) if(c) freeNode(c); delete n; }
    void dfs(const Node* n, std::string& path, std::vector<std::string>& out) const {
        if (n->isEnd) out.push_back(path);
        for (int i = 0; i < 26; ++i)
            if (n->ch[i]) {
                path.push_back(static_cast<char>('a' + i));
                dfs(n->ch[i], path, out);
                path.pop_back();
            }
    }
public:
    ~Trie(){ freeNode(root); }
    void insert(const std::string& w){
        Node* c = root;
        for(char x : w){ int i=x-'a'; if(!c->ch[i]) c->ch[i]=new Node(); c=c->ch[i]; }
        c->isEnd = true;
    }
    std::vector<std::string> autocomplete(const std::string& prefix) const {
        const Node* c = root;
        for(char x : prefix){ int i=x-'a'; if(!c->ch[i]) return {}; c=c->ch[i]; }
        std::vector<std::string> out; std::string path = prefix;
        dfs(c, path, out);
        return out;
    }
};

int main() {
    Trie t;
    for (std::string w : {"cat","car","card","care","dog","do"}) t.insert(w);
    std::cout << "words with 'car': ";
    for (const auto& w : t.autocomplete("car")) std::cout << w << ' ';
    std::cout << '\n';
    std::cout << "words with 'do': ";
    for (const auto& w : t.autocomplete("do")) std::cout << w << ' ';
    std::cout << '\n';
    return 0;
}
```

Expected output (DFS in a→z edge order gives sorted results):

```text
words with 'car': car card care 
words with 'do': do dog 
```

### Example 3 — Trie with hash-map children (any alphabet) + word count

```cpp
// trie_map.cpp
#include <iostream>
#include <string>
#include <unordered_map>
#include <memory>

class Trie {
    struct Node {
        bool isEnd = false;
        int count = 0;   // how many words end here (supports duplicates)
        std::unordered_map<char, std::unique_ptr<Node>> ch;
    };
    Node root;
public:
    void insert(const std::string& w) {
        Node* c = &root;
        for (char x : w) {
            auto& next = c->ch[x];
            if (!next) next = std::make_unique<Node>();
            c = next.get();
        }
        c->isEnd = true; c->count++;
    }
    int countWord(const std::string& w) const {
        const Node* c = &root;
        for (char x : w) {
            auto it = c->ch.find(x);
            if (it == c->ch.end()) return 0;
            c = it->second.get();
        }
        return c->isEnd ? c->count : 0;
    }
};

int main() {
    Trie t;
    t.insert("apple"); t.insert("app"); t.insert("apple");
    std::cout << "count apple = " << t.countWord("apple") << '\n';  // 2
    std::cout << "count app   = " << t.countWord("app")   << '\n';  // 1
    std::cout << "count ap    = " << t.countWord("ap")    << '\n';  // 0
    return 0;
}
```

Expected output:

```text
count apple = 2
count app   = 1
count ap    = 0
```

### Example 4 — Trie deletion with pruning

```cpp
// trie_delete.cpp
#include <iostream>
#include <string>

class Trie {
    struct Node { bool isEnd=false; Node* ch[26]={}; };
    Node* root = new Node();
    void freeNode(Node* n){ for(Node* c:n->ch) if(c) freeNode(c); delete n; }
    bool empty(const Node* n) const {
        for (const Node* c : n->ch) if (c) return false;
        return true;
    }
    // returns true if the child node should be deleted (pruned)
    bool remove(Node* n, const std::string& w, std::size_t depth) {
        if (depth == w.size()) {
            if (!n->isEnd) return false;   // word not present
            n->isEnd = false;
            return empty(n);               // prune if now a childless non-terminal
        }
        int i = w[depth] - 'a';
        Node* child = n->ch[i];
        if (!child) return false;
        if (remove(child, w, depth + 1)) {
            delete child;
            n->ch[i] = nullptr;
            return !n->isEnd && empty(n);   // continue pruning upward if safe
        }
        return false;
    }
public:
    ~Trie(){ freeNode(root); }
    void insert(const std::string& w){ Node* c=root;
        for(char x:w){int i=x-'a'; if(!c->ch[i]) c->ch[i]=new Node(); c=c->ch[i];} c->isEnd=true; }
    bool search(const std::string& w) const { const Node* c=root;
        for(char x:w){int i=x-'a'; if(!c->ch[i]) return false; c=c->ch[i];} return c->isEnd; }
    void erase(const std::string& w){ remove(root, w, 0); }
};

int main() {
    Trie t;
    t.insert("car"); t.insert("card");
    std::cout << std::boolalpha;
    std::cout << "before: car=" << t.search("car") << " card=" << t.search("card") << '\n';
    t.erase("car");                                  // "card" must survive
    std::cout << "after erase car: car=" << t.search("car")
              << " card=" << t.search("card") << '\n';
    t.erase("card");
    std::cout << "after erase card: card=" << t.search("card") << '\n';
    return 0;
}
```

Expected output:

```text
before: car=true card=true
after erase car: car=false card=true
after erase card: card=false
```

### Example 5 — Maximum XOR of two numbers (bitwise trie)

```cpp
// max_xor.cpp
#include <iostream>
#include <vector>

class BitTrie {
    struct Node { Node* ch[2] = {}; };
    Node* root = new Node();
    static constexpr int BITS = 31;   // for non-negative ints
    void freeNode(Node* n){ for(Node* c:n->ch) if(c) freeNode(c); delete n; }
public:
    ~BitTrie(){ freeNode(root); }
    void insert(int x) {
        Node* c = root;
        for (int b = BITS; b >= 0; --b) {
            int bit = (x >> b) & 1;
            if (!c->ch[bit]) c->ch[bit] = new Node();
            c = c->ch[bit];
        }
    }
    int maxXorWith(int x) const {
        const Node* c = root; int best = 0;
        for (int b = BITS; b >= 0; --b) {
            int bit = (x >> b) & 1;
            int want = bit ^ 1;                 // prefer the opposite bit
            if (c->ch[want]) { best |= (1 << b); c = c->ch[want]; }
            else             { c = c->ch[bit]; }
        }
        return best;
    }
};

int main() {
    std::vector<int> nums = {3, 10, 5, 25, 2, 8};
    BitTrie t; int best = 0;
    for (int x : nums) t.insert(x);
    for (int x : nums) best = std::max(best, t.maxXorWith(x));
    std::cout << "max XOR = " << best << '\n';   // 5 ^ 25 = 28
    return 0;
}
```

Expected output:

```text
max XOR = 28
```

---

## 8. Step-by-Step Walkthrough

**Part A — Trace `insert("card")` into a trie already holding "car"** (Example 1).

Start at `root`. Word = `c a r d`.
1. `c` (index 2): `root->children[2]` already exists (from "car"). Move there. Node = "c".
2. `a` (index 0): exists. Move. Node = "ca".
3. `r` (index 17): exists (end of "car", `isEnd=true`). Move. Node = "car".
4. `d` (index 3): does **not** exist → allocate a new node, link it. Move. Node = "card".
5. End of word → set `cur->isEnd = true` on the "card" node.

Only **one** new node was created (for `d`); "c→a→r" was reused. This prefix sharing is the trie's whole point. Note "car"'s node keeps `isEnd=true` (it's still a word) while also being an internal node on the path to "card".

**Part B — Trace `search("ca")` vs `startsWith("ca")`:**
- Walk `c` (exists) → `a` (exists). Reached node "ca".
- `search`: return `node && node->isEnd`. The "ca" node has `isEnd=false` (we never inserted "ca") → **false**.
- `startsWith`: return `node != nullptr`. Node exists → **true**.

The difference is entirely the `isEnd` check — the single most important correctness detail in tries.

**Part C — Trace `erase("car")` with "card" present** (Example 4).

Recursion `remove(root, "car", 0)`:
1. depth 0..2 descend c→a→r reaching the "car" node at depth 3 (== word length).
2. At the "car" node: `isEnd` is true → set `isEnd = false`. Is it empty (no children)? **No** — it has child `d` (for "card"). Return `false` (do not prune).
3. Unwinding: since the child ("car" node) returned `false`, we do **not** delete anything above. "card" remains fully intact.

Result: `search("car")` now false (isEnd cleared), `search("card")` still true (path and its terminal untouched). Pruning correctly stopped because the node is still needed by another word. Had "card" not existed, the recursion would have pruned r, then a, then c bottom-up until reaching a node still in use.

**Part D — Why max-XOR is greedy MSB-first** (Example 5). XOR is maximized by setting the **highest** possible bit. At each bit position from MSB down, if the trie contains a number whose bit is the **opposite** of the query's bit, taking that branch sets this XOR bit to 1 (the maximum contribution at this position), and higher bits dominate all lower ones combined. So greedily preferring the opposite bit at every level yields the global maximum XOR — each decision is locally and globally optimal because of positional weight.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Node children | raw `Node* children[26]` + manual `delete` | `std::unique_ptr<Node>` children (auto-free) |
| Map children | `std::map<char, Node*>` | `std::unordered_map<char, std::unique_ptr<Node>>` |
| Init array | manual loop to null | `Node* children[26] = {};` (value-init to null) |
| Iterate results | index loops | range-`for`, structured bindings on the map |
| String param | `const std::string&` | `std::string_view` for read-only walks (C++17) |
| Null | `NULL`/`0` | `nullptr` |

Modern RAII node (no manual destructor needed):

```cpp
struct Node {
    bool isEnd = false;
    std::unordered_map<char, std::unique_ptr<Node>> ch;  // destroying root frees all
};
```

Using `string_view` to avoid copies when only reading:

```cpp
bool startsWith(std::string_view prefix) const;  // callers pass literals/substrings copy-free
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Built-in trie | none (roll your own) | none | none | none | none |
| Typical children store | `Node*[26]` or `unordered_map` | array of pointers | `Node[26]` or `HashMap<Character,Node>` | `[Option<Box<Node>>; 26]` or `HashMap` | `dict` per node |
| Common alternative | `unordered_set<string>` | hash table | `HashSet<String>` / `TreeMap` | `HashSet<String>` / `BTreeMap` | `set` / `dict` |
| Prefix support out of box | no | no | `TreeMap` (via range on prefix, clumsy) | `BTreeMap` range | `bisect` on sorted list (clumsy) |
| Popular libraries | `marisa-trie`, `tsl::htrie` | — | Apache Commons `PatriciaTrie` | `trie-rs`, `fst` | `pygtrie`, `marisa-trie` |

**Notes:** no mainstream standard library ships a trie — it's a "build it when you need prefixes" structure. When you *don't* need prefixes, everyone reaches for a hash set/dict (C++ `unordered_set`, Python `set`, Java `HashSet`). Specialized high-compression tries (MARISA, FST) are used in search engines and spell-checkers across languages.

---

## 11. Compiler Behavior & Memory Implications

- **Memory is the trie's Achilles' heel.** An array-of-26-children node is `bool + 26 pointers` = ~**208 bytes** on 64-bit (with padding), even for a node with one child. A trie of many short, diverse strings can dwarf a hash set in RAM.
- **Map-of-children nodes** allocate proportional to actual children (a few pointers + hash-table overhead per node) — less waste for sparse alphabets, but each node still carries `unordered_map` bookkeeping (~56 bytes) plus per-entry nodes.
- **Pointer chasing.** Like all node-based trees (Ch 48), each character step follows a pointer to a heap-scattered node → potential cache miss per character. Compressed tries (fewer nodes) and array-in-one-block layouts (arena allocation) mitigate this.
- **`unique_ptr` destruction recurses** down the trie; extremely deep tries (very long keys) could overflow the stack — rare for words, relevant for long binary keys; use an iterative teardown if needed.
- **Arena / pool allocation** is a common optimization: store all nodes in one `std::vector<Node>` and use **integer indices** instead of pointers, improving locality and cutting allocation overhead — production tries do this.
- **`sizeof` awareness:** interviewers like "how much memory does your trie use?" — be ready to estimate `nodes × per-node size`.

---

## 12. Performance Considerations

- **Exact membership: a hash set is usually simpler and just as fast** (both O(L)); choose a trie only when you need **prefixes, ordering, or longest-prefix match**.
- **Prefer map/small-vector children for large or sparse alphabets** (Unicode, DNA-plus-symbols); reserve the 26-array for known small lowercase alphabets where speed matters.
- **Use arena allocation (indices, not pointers)** for large tries to improve locality and reduce `new`/`delete` overhead.
- **Compress single-child chains (radix tree)** when many keys share long unique tails — massively fewer nodes.
- **Bitwise tries** give O(WORD_BITS) per query for max-XOR / prefix-count problems — a fixed, predictable cost.
- **Autocomplete**: cache or precompute the DFS results for hot prefixes; a bare DFS is O(matches) each call.
- **Memory-bound?** Consider a TST (ternary search tree) or a succinct trie (MARISA/FST) which store the same set in a fraction of the space.

---

## 13. Common Mistakes

- **Forgetting the `isEnd` flag** — then you can't tell a stored word from a prefix; `search("ca")` wrongly returns true when only "cat"/"car" were inserted.
- **Confusing `search` and `startsWith`** — `search` requires `isEnd`; `startsWith` does not.
- **Wrong char-to-index** — `c - 'a'` only for lowercase; mixed case/digits/Unicode overflow the 26-array (out-of-bounds UB). Validate or use a map.
- **Deleting nodes still used by other words** — prune only childless, non-terminal nodes, bottom-up.
- **Memory leaks** — not freeing nodes (use `unique_ptr` or a recursive/iterative free).
- **Assuming a trie beats a hash set for exact lookup** — it usually doesn't; its edge is prefix operations.
- **Underestimating memory** — the 26-pointer node layout is huge for sparse data.
- **Not handling the empty string** — inserting "" marks the root as terminal; handle it deliberately.
- **Off-by-one in the bitwise trie** — iterate bits from MSB to LSB consistently for both insert and query, using the same bit width.

---

## 14. Best Practices & Coding Standards

- **Choose the node layout for your alphabet:** fixed array for small known alphabets; hash map (or sorted small vector) otherwise.
- **Always store `isEnd`** (and optionally a `count` for multiplicities) and keep `search`/`startsWith` distinct.
- **Own nodes with `unique_ptr`** (map children) or provide a clean recursive free (array children).
- **Validate input characters** or map them safely; never index a fixed array with an unchecked `char`.
- **Prune on delete** but never remove shared nodes.
- **For large/production tries**, use arena allocation with indices, and consider a compressed (radix) or succinct trie.
- **Use `std::string_view`** for read-only walk parameters to avoid copies.
- **Prefer a hash set** unless a prefix/order/longest-match feature justifies the trie's memory.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Implement a `Trie` with `insert`, `search`, `startsWith`" — the canonical LeetCode 208; know it cold, including the `isEnd` distinction.
- "Add wildcard search (`.` matches any char)" — DFS/backtracking over children (LeetCode 211).
- "Autocomplete / return all words with a prefix" — walk + DFS in sorted edge order.
- "Word break / replace words with roots" — trie of dictionary + scanning.
- "Maximum XOR of two numbers" — bitwise trie, greedy MSB-first.
- "Trie vs hash set — when and why?" — prefixes/order vs raw membership; memory trade-off.
- "How would you save memory in a huge trie?" — compressed/radix trie, TST, arena allocation, succinct structures.

**Real industry usage:**

- **Autocomplete & search suggestions** (search engines, IDEs, phone keyboards) — prefix queries at scale.
- **Spell-checkers and dictionaries** — fast membership + prefix/edit-distance search.
- **IP routing tables** — **longest-prefix match** on address bits uses (compressed) tries / PATRICIA tries in routers and the Linux kernel FIB.
- **Word games / bioinformatics** — dictionary lookup, k-mer indexing.
- **Full-text search / autocomplete indices** — succinct tries (FST) power Lucene/Elasticsearch term dictionaries.
- **T9 / predictive text** and URL/path routers (web frameworks match routes with prefix trees).

---

## 16. FAQs

**Q: How is a trie different from a binary search tree?**
A: A BST branches by comparing whole keys; a trie branches **one character at a time**, so nodes represent *prefixes* and lookup is O(L) regardless of how many keys exist.

**Q: Is a trie faster than a hash set for lookup?**
A: Roughly the same (both O(L)). The trie's advantage is **prefix queries, sorted iteration, and longest-prefix match**, not raw exact-match speed. Its disadvantage is memory.

**Q: Why do I need the `isEnd` flag?**
A: To distinguish an inserted word from a mere prefix. Inserting "card" creates a path through "car"; without `isEnd`, you couldn't tell whether "car" itself was inserted.

**Q: Array children or hash-map children?**
A: Array (`[Σ]`) for small fixed alphabets (fast, but memory-heavy); hash map for large/sparse alphabets (memory-proportional, slightly slower).

**Q: How do I delete from a trie safely?**
A: Clear `isEnd` at the word's terminal node, then prune upward any node that is childless and non-terminal, stopping at the first node still in use.

**Q: What is a compressed / radix trie?**
A: A trie that collapses chains of single-child nodes into one edge labeled with a substring, drastically reducing node count for sparse data; used in IP routing (longest-prefix match).

**Q: How does the bitwise trie solve maximum XOR?**
A: Insert numbers as fixed-width bit strings (MSB first). For a query, greedily follow the **opposite** bit at each level when available — maximizing high-order XOR bits, which dominate.

**Q: How much memory does a trie use?**
A: Up to O(N·L·Σ) in the array layout worst case; in practice, shared prefixes and map/compressed layouts reduce it. It's typically heavier than a hash set.

**Q: Does the standard library have a trie?**
A: No. You implement one, or use `std::unordered_set<std::string>` / `std::map` when prefixes aren't needed.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. A trie stores strings organized by:
   A) hash codes B) shared prefixes C) length D) frequency
2. Trie search for a key of length L is:
   A) O(N) B) O(L) C) O(L log N) D) O(1)
3. The `isEnd` flag marks:
   A) the root B) a complete inserted word C) a leaf only D) a deleted node
4. `startsWith(p)` differs from `search(p)` by:
   A) speed B) ignoring the `isEnd` check C) alphabet D) direction
5. An array-of-children node for lowercase uses how many child slots:
   A) 1 B) 2 C) 26 D) 256
6. Tries are best when the problem involves:
   A) prefixes / autocomplete B) exact membership only C) sorting numbers D) hashing
7. For a large/sparse alphabet, node children are best stored as:
   A) fixed array B) hash map C) stack D) heap
8. A compressed trie (radix tree) collapses:
   A) leaves B) chains of single-child nodes C) the root D) terminals
9. Deleting a word requires:
   A) removing the root B) clearing isEnd + pruning safely C) rehashing D) rebalancing
10. A trie's main disadvantage vs a hash set is:
    A) speed B) memory usage C) correctness D) it can't store strings
11. Longest-prefix match (IP routing) uses a:
    A) hash set B) (compressed) trie C) heap D) queue
12. Maximum-XOR uses a:
    A) hash map B) bitwise (binary) trie C) BST D) heap
13. In the bitwise trie you greedily follow:
    A) the same bit B) the opposite bit if available C) always 0 D) always 1
14. Collecting all words under a prefix costs:
    A) O(1) B) O(L + total matched chars) C) O(N) always D) O(log N)
15. A ternary search tree has how many child pointers per node:
    A) 2 B) 3 C) 26 D) 256
16. Which does a plain hash set NOT support well?
    A) exact lookup B) prefix queries C) insert D) erase
17. Char-to-index `c - 'a'` is valid for:
    A) any char B) lowercase a-z C) digits D) Unicode
18. Sorted iteration of a trie is done by DFS visiting children in:
    A) random order B) alphabetical (edge) order C) reverse D) BFS only
19. Inserting the empty string ""marks:
    A) a leaf B) the root as terminal C) nothing D) an error
20. Trie space worst case (array layout) is:
    A) O(N) B) O(N·L·Σ) C) O(log N) D) O(1)

### 17.2 Output Prediction (10)

Assume a trie with {"cat","car","card","dog","do"} unless stated.

1. `search("car")` → ?
2. `search("ca")` → ?
3. `startsWith("ca")` → ?
4. `startsWith("do")` → ?
5. `search("dog")` → ?
6. After `insert("do")` twice with a `count`, `countWord("do")` → ?
7. `autocomplete("car")` (a→z DFS) → ?
8. `autocomplete("z")` → ?
9. After `erase("car")`, `search("card")` → ?
10. In a bitwise trie of {3,10,5,25,2,8}, `maxXOR overall` → ?

### 17.3 Debugging (10)

1. `search` returns true for "ca" though only "cat" was inserted. Cause & fix?
2. `search` and `startsWith` behave identically. Cause & fix?
3. Indexing `children[c - 'a']` crashes on input "Cat" (capital C). Fix?
4. Deleting "car" also makes "card" disappear. Fix?
5. The trie leaks memory on destruction. Fix?
6. `children[26]` isn't zeroed → random crashes on child access. Fix?
7. Bitwise trie gives wrong max XOR; bits inserted LSB-first but queried MSB-first. Fix?
8. Autocomplete returns unsorted words. Cause & fix?
9. Using `std::map<char,Node*>` but never freeing child nodes. Fix?
10. Inserting a very long key (100k chars) overflows the stack on `unique_ptr` destruction. Fix?

### 17.4 Coding (10)

1. Implement `Trie` with `insert`, `search`, `startsWith` (LeetCode 208).
2. Add `erase(word)` with correct pruning.
3. Implement wildcard `search` where `.` matches any single character (LeetCode 211).
4. Count words that start with a given prefix (store a `prefixCount` per node).
5. Return the longest common prefix of all inserted words via the trie.
6. Implement autocomplete returning at most k suggestions for a prefix.
7. Word break: given a dictionary trie, determine if a string can be segmented.
8. Replace words: given roots in a trie, replace each word in a sentence by its shortest root.
9. Build a bitwise trie and answer maximum XOR of two numbers in an array.
10. Implement a trie using an **arena** (`std::vector<Node>` + integer indices) instead of pointers.

### 17.5 Advanced Coding (5)

1. Implement a **compressed (radix) trie** with string-labeled edges supporting insert and search; split edges on partial matches.
2. Implement a **ternary search tree** (insert/search) and compare memory to a 26-array trie for a word list.
3. Implement **longest-prefix match** for IP addresses (binary radix trie over 32-bit prefixes with lengths).
4. Implement **count of pairs with XOR less than a limit** using a bitwise trie with subtree counts.
5. Implement **autocomplete with ranking**: store a frequency at each terminal and return the top-k most frequent completions of a prefix (trie DFS + heap).

### 17.6 Scenario-Based & Company Questions

1. **(Google-style)** "Design the backend for a search autocomplete serving millions of queries; return the top-5 completions per prefix with sub-millisecond latency." *(Trie with cached top-k per node, or FST; discuss memory.)*
2. **(Amazon-style)** "Given 10M product names, support prefix search. Trie or hash set? Memory budget matters." *(Trie/compressed trie for prefixes; estimate node memory; consider succinct trie.)*
3. **(Networking/Cisco-style)** "Implement an IP forwarding table with longest-prefix match." *(Binary/compressed trie / LC-trie.)*
4. **(Bloomberg-style)** "Maximum XOR pair in a large integer array — beat O(n²)." *(Bitwise trie, O(n·32).)*
5. **(Meta-style)** "Spell-check with suggestions within edit distance 1 of a prefix." *(Trie DFS with a bounded edit budget.)*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑C, 6‑A, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑B, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `true`.
2. `false` ("ca" is a prefix, not a word).
3. `true`.
4. `true`.
5. `true`.
6. `2` (count tracks multiplicity).
7. `car card` (and only those two; "care" wasn't in this set) → `car card`.
8. `[]` (empty — no words start with "z").
9. `true` ("card" survives; only isEnd of "car" cleared).
10. `28` (5 ^ 25 = 28).

**Debugging:**
1. Missing/incorrect `isEnd` handling — `search` must return `node && node->isEnd`.
2. `search` is not checking `isEnd`; add the terminal check (only `startsWith` ignores it).
3. `'C' - 'a'` is negative → out-of-bounds. Lowercase the input or use a map; validate the range.
4. Deletion pruned a shared node; only prune childless, non-terminal nodes and stop at nodes still used by other words.
5. Add a recursive/iterative free (or use `unique_ptr` children).
6. Initialize `Node* children[26] = {};` (value-init to nullptr).
7. Use the **same** bit order (MSB→LSB) for both insert and query.
8. DFS must visit children in a→z order; iterate indices 0..25 (array) or sort keys (map).
9. Free child nodes recursively, or store `unique_ptr` values in the map.
10. Replace recursive destruction with an iterative teardown (explicit stack), or use an arena.

**Coding (reference sketches):**
1. See Example 1.
2. See Example 4.
3.
```cpp
bool dfs(const Node* n, const std::string& w, std::size_t i){
  if(i==w.size()) return n->isEnd;
  char c=w[i];
  if(c=='.'){ for(auto* ch:n->children) if(ch && dfs(ch,w,i+1)) return true; return false; }
  const Node* ch=n->children[c-'a']; return ch && dfs(ch,w,i+1);
}
```
4. Increment a `prefixCount` on every node along an insert; `countPrefix(p)` walks to p and returns its `prefixCount`.
5. Walk from the root while the current node has exactly one child and is not terminal; accumulate those chars.
6. Walk to the prefix node, DFS collecting up to k terminals (stop early once k found).
7. `wordBreak`: DP over positions; from position i, walk the trie matching chars; whenever `isEnd`, mark `dp[j]` reachable; answer `dp[n]`.
8. For each word, walk the trie; if a terminal (root) is reached, output that root; else output the whole word.
9. See Example 5.
10. Arena: `struct Node{bool isEnd; int ch[26];};` with `int` = index into `std::vector<Node> pool` (−1 = none); allocate by `pool.push_back`. No per-node `new`.

**Advanced (sketches):**
1. Radix trie: edges hold strings; on insert, find the longest common prefix with an existing edge; if partial, **split** that edge into a shared node + two children. Search matches edge strings segment by segment.
2. TST: node `{char c; bool isEnd; Node *lo,*eq,*hi;}`; compare query char to `c`: `<` go lo, `>` go hi, `==` advance to next char via eq. Typically far less memory than a 26-array trie.
3. IP LPM: binary trie over address bits; store the prefix's next-hop at the node ending each prefix; on lookup, walk address bits and remember the **deepest** node carrying a next-hop (longest prefix).
4. Insert numbers with subtree counts; for each query number and limit, traverse counting how many stored numbers XOR below the limit using bit decisions.
5. Ranked autocomplete: terminal stores frequency; DFS under the prefix pushing (freq, word) into a size-k min-heap; return the heap contents (top-k by frequency).

---

## 18. Memory Tricks

- **"Trie = reTRIEval by prefix."** Prefix is the superpower.
- **"Nodes are prefixes; edges are letters."**
- **"`isEnd` = 'a real word ends here.'"** No flag ⇒ can't tell word from prefix.
- **"search checks isEnd; startsWith doesn't."**
- **"O(L), not O(N)"** — length matters, count doesn't.
- **"Prefix? Trie. Just membership? Hash set."**
- **"Max-XOR = go opposite, MSB first."**
- **"Delete: clear the flag, prune the childless."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A trie (prefix tree) stores a set of strings as a multi-way tree where each edge is a character and each root-to-node path spells a prefix; a boolean `isEnd` flag marks which prefixes are complete inserted words. Because branching is per-character, `insert`, `search`, and `startsWith` all cost **O(L)** in the key length — independent of how many keys are stored — and words sharing a prefix share nodes, saving space. The critical correctness detail is the `isEnd` distinction: `search` requires it, `startsWith` ignores it. Nodes store children either as a **fixed array** (`Node*[Σ]`, fast but memory-heavy for sparse alphabets) or a **hash map** (memory-proportional, general-purpose). Deletion clears `isEnd` and prunes childless, non-terminal nodes bottom-up, never removing nodes shared by other words. The trie's real advantage over a hash set (which is also O(L) for exact lookup) is **prefix operations, sorted iteration, and longest-prefix match**; its cost is **memory**. Variants extend the idea: **compressed/radix tries** collapse single-child chains (used in IP routing's longest-prefix match), **ternary search trees** trade a little speed for much less memory, and **bitwise tries** solve maximum-XOR by greedily following the opposite bit MSB-first. Reach for a trie when the problem is about *beginnings of strings* — autocomplete, dictionaries, routing, XOR tricks.

**Pointer-based recap:**
- → **Trie** = multi-way tree; edges = chars; path = prefix; **`isEnd`** = complete word.
- → **insert/search/startsWith = O(L)** (length), independent of key count N.
- → **`search` needs `isEnd`; `startsWith` doesn't.**
- → **Children:** fixed array `[Σ]` (fast, memory-heavy) or hash map (sparse-friendly).
- → **Delete** = clear `isEnd` + prune childless non-terminal nodes bottom-up (keep shared nodes).
- → **Trie vs hash set:** prefixes/order/longest-match vs raw membership; trie costs **memory**.
- → **Variants:** radix/PATRICIA (routing LPM), TST (memory), bitwise trie (max-XOR, opposite bit MSB-first).
- → **Uses:** autocomplete, spell-check, dictionaries, IP routing, word games, term indexes.
- → Own nodes with **unique_ptr** or arena (indices) for large tries; watch memory.

---

## 20. Revision Notes + Cheat Sheet

```text
┌───────────────────────────── TRIES CHEAT SHEET ─────────────────────────────┐
│ TRIE = prefix tree: edges are characters, node path = a prefix,              │
│        isEnd flag = "a complete word ends here"                              │
│ COST: insert / search / startsWith = O(L)  (L = key length, NOT N keys)      │
│                                                                              │
│ search(w)     : walk path; TRUE iff path exists AND node.isEnd               │
│ startsWith(p) : walk path; TRUE iff path exists (ignore isEnd)               │
│ insert(w)     : create missing children along path; set last node.isEnd      │
│ erase(w)      : clear isEnd; prune childless, non-terminal nodes bottom-up   │
│                (never remove nodes shared by other words)                    │
│                                                                              │
│ NODE CHILDREN: array Node*[Σ] (fast, memory-heavy) | unordered_map (sparse)  │
│ AUTOCOMPLETE : walk to prefix node, DFS (a→z order) collecting isEnd nodes   │
│                                                                              │
│ TRIE vs HASH SET: both O(L) exact; trie WINS on prefixes/order/LPM,          │
│                   LOSES on memory. Use hash set for plain membership.        │
│ VARIANTS: radix/PATRICIA (IP longest-prefix match), TST (less memory),       │
│           bitwise trie (max-XOR: follow OPPOSITE bit, MSB→LSB)               │
│ MEMORY: array node ≈ bool + 26 ptrs (~208B) → huge; use map/arena/compress   │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *Trie* = prefix tree; insert/search/startsWith = O(L).
- *`isEnd`* distinguishes word from prefix (`search` needs it, `startsWith` doesn't).
- *Children* = array (fast) or map (sparse).
- *Delete* = clear flag + prune childless non-terminal nodes.
- *Trie vs hash set* = prefixes/order vs raw membership; trie costs memory.
- *Radix trie* = IP longest-prefix match.
- *Bitwise trie* = max-XOR (opposite bit, MSB first).

---

*End of Chapter 50. Next: [Chapter 51 — Segment Trees & Fenwick (BIT) Trees](ch51-segment-fenwick.md).*
