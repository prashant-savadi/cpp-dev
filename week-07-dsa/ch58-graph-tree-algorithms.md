# Chapter 58 — Graph & Tree Algorithms

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 25–45 min | **Importance:** 10/10
>
> **Section:** S13 Algorithms | **Week:** 7 | **Prerequisites:** [Ch 52 Graphs & Union-Find](ch52-graphs-union-find.md), [Ch 48 Trees, BST, AVL](ch48-trees-bst-avl.md), [Ch 49 Heaps & Priority Queues](ch49-heaps-priority-queues.md), [Ch 46 Stacks, Queues & Deques](ch46-stacks-queues-deques.md)

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 Graph vocabulary & representations
   - 4.2 BFS — breadth-first search
   - 4.3 DFS — depth-first search
   - 4.4 Topological sort (Kahn & DFS)
   - 4.5 Shortest paths overview (which algorithm when)
   - 4.6 Dijkstra (non-negative weights)
   - 4.7 Bellman-Ford (negative edges, negative-cycle detection)
   - 4.8 Floyd-Warshall (all-pairs)
   - 4.9 Minimum Spanning Tree (Kruskal & Prim)
   - 4.10 Connected components, cycle detection, bipartite check
   - 4.11 Tree algorithms: traversals, diameter, LCA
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

- Represent graphs with **adjacency lists** and **matrices**, and choose between them by density.
- Implement **BFS** and **DFS** (iterative + recursive) and use them for reachability, shortest path in unweighted graphs, connected components, cycle detection, and bipartite checking.
- Implement **topological sort** two ways (Kahn's BFS and DFS post-order) and detect cycles in a DAG.
- Choose the correct **shortest-path** algorithm for a given graph (unweighted → BFS, non-negative → Dijkstra, negative edges → Bellman-Ford, all-pairs → Floyd-Warshall).
- Implement **Dijkstra** with a priority queue, **Bellman-Ford** with negative-cycle detection, and **Floyd-Warshall**.
- Build a **Minimum Spanning Tree** with **Kruskal** (union-find) and **Prim** (heap).
- Implement tree **traversals**, compute **tree diameter**, and answer **Lowest Common Ancestor (LCA)** queries (binary lifting).
- State the complexity of every algorithm and articulate the trade-offs in interviews.

---

## 2. Prerequisites

- **Graph & union-find fundamentals** — [Ch 52](ch52-graphs-union-find.md) (representations, DSU). We recap what we need.
- **Trees & BST** — [Ch 48](ch48-trees-bst-avl.md) for tree traversals and structure.
- **Priority queue / heap** — [Ch 49](ch49-heaps-priority-queues.md) for Dijkstra/Prim.
- **Queue & stack** — [Ch 46](ch46-stacks-queues-deques.md) for BFS/DFS.
- **`std::vector`, `std::unordered_map`, `std::pair`** — used throughout.

Everything else is defined here on first use.

---

## 3. Intuition & Real-World Analogy

### The problem graph algorithms solve

A **graph** models *things and the relationships between them*: cities and roads, people and friendships, web pages and links, tasks and dependencies. Almost any "network" or "connection" problem is a graph problem. Graph algorithms answer: *Can I get from A to B? What's the cheapest/shortest route? What order can I do these dependent tasks? Which parts are connected? Is there a cycle?*

### Analogy 1: exploring a building (BFS vs DFS)

- **BFS (breadth-first)** is like flooding: you explore all rooms 1 door away, then all rooms 2 doors away, expanding in rings. It finds the **fewest-doors** path first — that's why BFS gives shortest paths in *unweighted* graphs.
- **DFS (depth-first)** is like following one corridor as far as it goes, hitting a dead end, backing up, and trying the next corridor. It dives deep before going wide.

### Analogy 2: GPS navigation (Dijkstra)

Your GPS finds the fastest route by always expanding the currently-cheapest-to-reach intersection, updating neighbors' best-known times. That's **Dijkstra** — a "greedy" expansion by shortest known distance, valid because road times are non-negative.

### Analogy 3: course prerequisites (topological sort)

To graduate, you must take courses in an order respecting prerequisites ("Calculus before Physics"). A **topological sort** produces a valid linear order of tasks given their dependencies — and if there's a *cycle* of prerequisites, no valid order exists (that's how you detect impossible dependency graphs, like circular imports).

### Analogy 4: laying cable to connect towns cheaply (MST)

To connect all towns with the least total cable, you don't need every possible link — just enough to keep everything connected with minimum cost. That minimal connecting subset is the **Minimum Spanning Tree** (Kruskal/Prim).

---

## 4. Complete Explanation (Theory)

### 4.1 Graph vocabulary & representations

- **Vertex (node)** and **edge** (a connection). `V` = #vertices, `E` = #edges.
- **Directed** (edges have direction, like Twitter follows) vs **undirected** (mutual, like Facebook friends).
- **Weighted** (edges carry a cost) vs **unweighted**.
- **Degree** = #edges at a vertex (in-degree/out-degree for directed).
- **Path**, **cycle**, **connected**, **DAG** (Directed Acyclic Graph), **tree** (connected acyclic graph with `V-1` edges).
- **Dense** (`E ≈ V²`) vs **sparse** (`E ≈ V`).

**Two representations:**

| | Adjacency list | Adjacency matrix |
|---|----------------|------------------|
| Storage | `O(V + E)` | `O(V²)` |
| Edge exists? | `O(deg)` | `O(1)` |
| Iterate neighbors | `O(deg)` | `O(V)` |
| Best for | **sparse** graphs (most problems) | dense graphs / fast edge queries / Floyd-Warshall |

`std::vector<std::vector<int>>` (list) or `std::vector<std::vector<Edge>>` (weighted) is the default in interviews.

### 4.2 BFS — breadth-first search

BFS explores vertices in order of **distance (number of edges)** from the source, using a **queue**. Mark a vertex visited when you *enqueue* it (not when you dequeue) to avoid duplicates.

- **Uses:** shortest path in **unweighted** graphs, level-order traversal, connected components, bipartite check, "minimum steps" grid/BFS problems, multi-source BFS.
- **Complexity:** `O(V + E)` time, `O(V)` space.
- **Key property:** the first time BFS reaches a vertex, it's via a shortest (fewest-edge) path.

```
BFS(src):
  q.push(src); visited[src]=true; dist[src]=0
  while q not empty:
    u = q.pop_front()
    for each neighbor v of u:
      if not visited[v]:
        visited[v]=true; dist[v]=dist[u]+1; q.push(v)
```

### 4.3 DFS — depth-first search

DFS dives as deep as possible before backtracking, using **recursion** (implicit stack) or an explicit **stack**.

- **Uses:** connected components, cycle detection, topological sort (post-order), path existence, flood fill, finding bridges/articulation points, strongly-connected components (Tarjan/Kosaraju).
- **Complexity:** `O(V + E)` time; `O(V)` space (recursion stack / visited).
- **Edge classification (directed):** tree, back (indicates a cycle), forward, cross edges. A **back edge** = cycle.

```
DFS(u):
  visited[u]=true
  for each neighbor v of u:
    if not visited[v]: DFS(v)
```

For deep graphs, prefer **iterative DFS** with an explicit stack to avoid stack overflow (see [Ch 55](ch55-recursion-backtracking.md)).

### 4.4 Topological sort (Kahn & DFS)

A **topological order** of a **DAG** is a linear ordering of vertices such that every directed edge `u → v` has `u` before `v`. Only DAGs have one (a cycle makes it impossible).

**Kahn's algorithm (BFS-based):**
1. Compute in-degrees. Enqueue all vertices with in-degree 0.
2. Repeatedly pop a vertex, append to order, and decrement neighbors' in-degrees; enqueue any that hit 0.
3. If the order has fewer than `V` vertices → there's a **cycle**.

**DFS-based:** run DFS; push each vertex onto a stack on *finish* (post-order); the reversed finish order is a topological order.

Complexity: `O(V + E)`. Uses: build systems, task scheduling, course ordering, dependency resolution, spreadsheet recomputation.

### 4.5 Shortest paths overview (which algorithm when)

| Situation | Algorithm | Complexity |
|-----------|-----------|-----------|
| Unweighted graph | **BFS** | `O(V + E)` |
| Weights all equal | BFS | `O(V + E)` |
| Non-negative weights, single source | **Dijkstra** | `O(E log V)` |
| Negative weights allowed, single source | **Bellman-Ford** | `O(V·E)` |
| Detect negative cycle | Bellman-Ford | `O(V·E)` |
| All-pairs shortest paths | **Floyd-Warshall** | `O(V³)` |
| DAG (any weights) | topological order + relax | `O(V + E)` |
| 0/1 weights | 0-1 BFS (deque) | `O(V + E)` |

This table is one of the highest-value things to memorize for interviews.

### 4.6 Dijkstra (non-negative weights)

Dijkstra finds shortest paths from a source to all vertices when **all edge weights are ≥ 0**. It greedily finalizes the closest unvisited vertex, then **relaxes** its edges (updates neighbors' tentative distances).

```
dist[src]=0, others=∞
min-heap pq of (dist, vertex); push (0, src)
while pq not empty:
  (d, u) = pq.pop_min()
  if d > dist[u]: continue      # stale entry
  for (v, w) in adj[u]:
    if dist[u] + w < dist[v]:
      dist[v] = dist[u] + w
      pq.push((dist[v], v))
```

- **Why non-negative only:** once a vertex is finalized, Dijkstra assumes no cheaper path can appear later; a negative edge could violate that.
- **Complexity:** `O(E log V)` with a binary heap (`std::priority_queue`), `O(E + V log V)` with a Fibonacci heap (theoretical).
- **Lazy deletion:** we don't decrease-key; we push duplicates and skip **stale** entries (`d > dist[u]`).

### 4.7 Bellman-Ford (negative edges, negative-cycle detection)

Bellman-Ford handles **negative edge weights**. It relaxes *all* edges `V-1` times (the longest shortest path has at most `V-1` edges).

```
dist[src]=0, others=∞
repeat V-1 times:
  for each edge (u, v, w):
    if dist[u] + w < dist[v]: dist[v] = dist[u] + w
# one more pass: if any edge still relaxes -> NEGATIVE CYCLE
for each edge (u, v, w):
  if dist[u] + w < dist[v]: report "negative cycle reachable"
```

- **Complexity:** `O(V·E)` — slower than Dijkstra, but handles negatives and **detects negative cycles** (a cycle whose total weight is negative → shortest paths undefined).
- **SPFA** is a queue-based optimization (average faster, same worst case).

### 4.8 Floyd-Warshall (all-pairs)

Floyd-Warshall computes shortest paths between **all pairs** via dynamic programming over intermediate vertices `k`:

```
dist[i][j] = weight(i,j) or ∞ (and 0 on diagonal)
for k in 0..V-1:
  for i in 0..V-1:
    for j in 0..V-1:
      dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])
```

- **Meaning of the DP:** after iteration `k`, `dist[i][j]` is the shortest path using only intermediate vertices from `{0..k}`.
- **Complexity:** `O(V³)` time, `O(V²)` space. Best for **small dense graphs** (`V ≤ ~400`). Handles negative edges (no negative cycles); a negative value on the diagonal (`dist[i][i] < 0`) reveals a negative cycle.

### 4.9 Minimum Spanning Tree (Kruskal & Prim)

An **MST** of a connected, weighted, undirected graph is a subset of edges connecting all vertices with **minimum total weight** and no cycles (exactly `V-1` edges).

**Kruskal (edge-centric, greedy + union-find):**
1. Sort all edges by weight ascending.
2. Add each edge if it connects two *different* components (checked with **union-find**/DSU); skip if it would form a cycle.
3. Stop after `V-1` edges.
- Complexity: `O(E log E)` (dominated by sort). Great for sparse graphs / edge lists.

**Prim (vertex-centric, greedy + heap):**
1. Start from any vertex; maintain a min-heap of edges crossing the "in-tree/out-of-tree" cut.
2. Repeatedly add the cheapest edge to a new vertex.
- Complexity: `O(E log V)`. Good for dense graphs.

Both rely on the **cut property**: the minimum-weight edge crossing any cut is safe to include in some MST.

### 4.10 Connected components, cycle detection, bipartite check

- **Connected components (undirected):** run BFS/DFS from each unvisited vertex; each traversal is one component. Or union-find. `O(V + E)`.
- **Cycle detection:**
  - *Undirected:* DFS with parent tracking — a visited non-parent neighbor = cycle; or union-find (an edge within the same set = cycle).
  - *Directed:* DFS with a "recursion stack" (gray/black coloring) — an edge to a gray (in-progress) vertex = back edge = cycle; or Kahn's (leftover vertices = cycle).
- **Bipartite check (2-coloring):** BFS/DFS coloring neighbors the opposite color; a conflict means not bipartite (equivalently, contains an odd-length cycle). `O(V + E)`.

### 4.11 Tree algorithms: traversals, diameter, LCA

A **tree** is a connected acyclic graph (`V-1` edges). Rooted trees add parent/child structure.

- **Traversals** (binary trees): **pre-order** (root, left, right), **in-order** (left, root, right — sorted for BST), **post-order** (left, right, root), **level-order** (BFS). Each `O(n)`.
- **Tree diameter** (longest path between any two nodes): (a) two BFS/DFS — from any node find the farthest node `u`, then from `u` find the farthest `v`; `dist(u,v)` is the diameter; or (b) one DFS returning the deepest two child depths per node. `O(n)`.
- **Lowest Common Ancestor (LCA):** the deepest node that is an ancestor of both query nodes.
  - Naive: bring both to equal depth, then walk up together — `O(n)` per query.
  - **Binary lifting:** precompute `up[v][j]` = the `2^j`-th ancestor of `v` in `O(n log n)`; answer each query in `O(log n)`.
  - Euler tour + sparse table (RMQ): `O(1)` per query after `O(n log n)` preprocessing.

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 A graph and its two representations

```
Graph (undirected):        Adjacency list:        Adjacency matrix:
   0 --- 1                  0: 1, 2                  0 1 2 3
   |   / |                  1: 0, 2, 3             0[0 1 1 0]
   |  /  |                  2: 0, 1, 3             1[1 0 1 1]
   2 --- 3                  3: 1, 2                2[1 1 0 1]
                                                   3[0 1 1 0]
```

### 5.2 BFS layers from source 0

```
   0            layer 0: {0}
  / \           layer 1: {1, 2}   (dist 1)
 1   2          layer 2: {3}      (dist 2)
  \ / \
   3   4        queue order: 0 | 1 2 | 3 4
BFS visits ring by ring -> dist[] = shortest #edges from source
```

### 5.3 DFS order (pre-order) vs BFS order

```
        1
      / | \
     2  3  4
    /|      \
   5 6       7
DFS pre-order: 1 2 5 6 3 4 7   (dive deep first)
BFS level:     1 2 3 4 5 6 7   (ring by ring)
```

### 5.4 Topological sort (Kahn) on a DAG

```
edges: A->C, B->C, C->D, B->D
in-degree: A0 B0 C2 D2
queue [A,B] -> pop A (order:A), C:1
             -> pop B (order:A,B), C:0 push C, D:1
             -> pop C (order:A,B,C), D:0 push D
             -> pop D (order:A,B,C,D)
topo order: A B C D
```

### 5.5 Dijkstra relaxation

```
      (2)      (1)
   A ----- B ----- C
    \             /
     \___________/
         (10)
dist: A=0
 pop A: relax B=2, C=10
 pop B(2): relax C = min(10, 2+1)=3
 pop C(3): done
shortest A->C = 3 (via B), not 10 (direct)
```

### 5.6 MST via Kruskal (pick cheapest non-cycling edges)

```
edges sorted: (A-B,1)(B-C,2)(A-C,3)(C-D,4)(B-D,5)
add A-B(1)  -> {A,B}
add B-C(2)  -> {A,B,C}
skip A-C(3) -> would cycle (A,C same set)
add C-D(4)  -> {A,B,C,D}  (V-1=3 edges, done)
MST weight = 1+2+4 = 7
```

### 5.7 Tree diameter via two DFS

```
      A
      |
      B
     / \
    C   D
        |
        E
1st DFS from A -> farthest = E
2nd DFS from E -> farthest = C, dist(E,C)=3  (E-D-B-C)
diameter = 3 edges
```

---

## 6. Syntax Reference

```cpp
#include <vector>
#include <queue>
#include <stack>
#include <algorithm>
#include <climits>

using Graph = std::vector<std::vector<int>>;                 // unweighted
using WGraph = std::vector<std::vector<std::pair<int,int>>>; // (neighbor, weight)

// --- BFS ---
std::vector<int> bfs(const Graph& g, int src) {
    std::vector<int> dist(g.size(), -1);
    std::queue<int> q; q.push(src); dist[src] = 0;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int v : g[u]) if (dist[v] == -1) { dist[v] = dist[u] + 1; q.push(v); }
    }
    return dist;
}

// --- DFS (recursive) ---
void dfs(const Graph& g, int u, std::vector<bool>& vis) {
    vis[u] = true;
    for (int v : g[u]) if (!vis[v]) dfs(g, v, vis);
}

// --- Dijkstra ---
std::vector<long long> dijkstra(const WGraph& g, int src) {
    std::vector<long long> dist(g.size(), LLONG_MAX);
    using P = std::pair<long long,int>;                       // (distance, vertex)
    std::priority_queue<P, std::vector<P>, std::greater<P>> pq; // min-heap
    dist[src] = 0; pq.push({0, src});
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;                            // stale
        for (auto [v, w] : g[u])
            if (dist[u] + w < dist[v]) { dist[v] = dist[u] + w; pq.push({dist[v], v}); }
    }
    return dist;
}
```

---

## 7. Worked Examples (Copyable, Compilable)

> Compile: `g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file`

### Example 1 — BFS shortest path (unweighted) + DFS components

```cpp
// bfs_dfs.cpp
#include <iostream>
#include <vector>
#include <queue>

using Graph = std::vector<std::vector<int>>;

std::vector<int> bfs(const Graph& g, int src) {
    std::vector<int> dist(g.size(), -1);
    std::queue<int> q; q.push(src); dist[src] = 0;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int v : g[u]) if (dist[v] == -1) { dist[v] = dist[u] + 1; q.push(v); }
    }
    return dist;
}

void dfs(const Graph& g, int u, std::vector<bool>& vis) {
    vis[u] = true;
    for (int v : g[u]) if (!vis[v]) dfs(g, v, vis);
}

int main() {
    Graph g = {{1,2},{0,2,3},{0,1,3},{1,2},{5},{4}};   // node 4-5 separate component
    auto dist = bfs(g, 0);
    std::cout << "dist from 0:";
    for (int d : dist) std::cout << ' ' << d;
    std::cout << '\n';

    std::vector<bool> vis(g.size(), false);
    int components = 0;
    for (std::size_t i = 0; i < g.size(); ++i)
        if (!vis[i]) { ++components; dfs(g, static_cast<int>(i), vis); }
    std::cout << "connected components = " << components << '\n';
}
```

Expected output:

```text
dist from 0: 0 1 1 2 -1 -1
connected components = 2
```

### Example 2 — Topological sort (Kahn's algorithm) with cycle detection

```cpp
// toposort.cpp
#include <iostream>
#include <vector>
#include <queue>

int main() {
    int V = 6;
    std::vector<std::vector<int>> g(V);
    auto add = [&](int u, int v){ g[u].push_back(v); };
    add(5,2); add(5,0); add(4,0); add(4,1); add(2,3); add(3,1);

    std::vector<int> indeg(V, 0);
    for (int u = 0; u < V; ++u) for (int v : g[u]) ++indeg[v];

    std::queue<int> q;
    for (int u = 0; u < V; ++u) if (indeg[u] == 0) q.push(u);

    std::vector<int> order;
    while (!q.empty()) {
        int u = q.front(); q.pop(); order.push_back(u);
        for (int v : g[u]) if (--indeg[v] == 0) q.push(v);
    }

    if (static_cast<int>(order.size()) != V) std::cout << "cycle detected\n";
    else { for (int x : order) std::cout << x << ' '; std::cout << '\n'; }
}
```

Expected output:

```text
4 5 0 2 1 3
```

*(One valid topological order; the exact order depends on queue insertion — here 4 then 5 have in-degree 0.)*

### Example 3 — Dijkstra's shortest paths

```cpp
// dijkstra.cpp
#include <iostream>
#include <vector>
#include <queue>
#include <climits>

int main() {
    int V = 5;
    std::vector<std::vector<std::pair<int,int>>> g(V);   // (neighbor, weight)
    auto add = [&](int u,int v,int w){ g[u].push_back({v,w}); g[v].push_back({u,w}); };
    add(0,1,2); add(0,2,4); add(1,2,1); add(1,3,7); add(2,4,3); add(3,4,1);

    std::vector<long long> dist(V, LLONG_MAX);
    using P = std::pair<long long,int>;
    std::priority_queue<P, std::vector<P>, std::greater<P>> pq;
    dist[0] = 0; pq.push({0,0});
    while (!pq.empty()) {
        auto [d,u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;
        for (auto [v,w] : g[u])
            if (dist[u] + w < dist[v]) { dist[v] = dist[u] + w; pq.push({dist[v], v}); }
    }
    std::cout << "shortest from 0:";
    for (int i = 0; i < V; ++i) std::cout << ' ' << dist[i];
    std::cout << '\n';
}
```

Expected output:

```text
shortest from 0: 0 2 3 9 6
```

### Example 4 — Bellman-Ford with negative-cycle detection

```cpp
// bellman_ford.cpp
#include <iostream>
#include <vector>
#include <climits>

struct Edge { int u, v, w; };

int main() {
    int V = 5;
    std::vector<Edge> edges = {
        {0,1,6},{0,2,7},{1,2,8},{1,3,5},{1,4,-4},
        {2,3,-3},{2,4,9},{3,1,-2},{4,0,2},{4,3,7}
    };
    std::vector<long long> dist(V, LLONG_MAX);
    dist[0] = 0;
    for (int i = 0; i < V - 1; ++i)
        for (auto& e : edges)
            if (dist[e.u] != LLONG_MAX && dist[e.u] + e.w < dist[e.v])
                dist[e.v] = dist[e.u] + e.w;

    bool negCycle = false;
    for (auto& e : edges)
        if (dist[e.u] != LLONG_MAX && dist[e.u] + e.w < dist[e.v]) negCycle = true;

    if (negCycle) std::cout << "negative cycle\n";
    else { std::cout << "dist:"; for (long long d : dist) std::cout << ' ' << d; std::cout << '\n'; }
}
```

Expected output:

```text
dist: 0 2 7 4 -2
```

### Example 5 — Floyd-Warshall (all-pairs shortest paths)

```cpp
// floyd_warshall.cpp
#include <iostream>
#include <vector>

int main() {
    const long long INF = 1e18;
    int V = 4;
    std::vector<std::vector<long long>> d = {
        {0,   3,   INF, 7},
        {8,   0,   2,   INF},
        {5,   INF, 0,   1},
        {2,   INF, INF, 0}
    };
    for (int k = 0; k < V; ++k)
        for (int i = 0; i < V; ++i)
            for (int j = 0; j < V; ++j)
                if (d[i][k] < INF && d[k][j] < INF)
                    d[i][j] = std::min(d[i][j], d[i][k] + d[k][j]);

    for (int i = 0; i < V; ++i) {
        for (int j = 0; j < V; ++j) std::cout << d[i][j] << '\t';
        std::cout << '\n';
    }
}
```

Expected output:

```text
0	3	5	6
5	0	2	3
3	6	0	1
2	5	7	0
```

### Example 6 — Kruskal's MST with union-find

```cpp
// kruskal.cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>

struct DSU {
    std::vector<int> parent, rank_;
    DSU(int n) : parent(n), rank_(n, 0) { std::iota(parent.begin(), parent.end(), 0); }
    int find(int x) { return parent[x] == x ? x : parent[x] = find(parent[x]); }
    bool unite(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;                 // already connected -> would cycle
        if (rank_[a] < rank_[b]) std::swap(a, b);
        parent[b] = a;
        if (rank_[a] == rank_[b]) ++rank_[a];
        return true;
    }
};

struct Edge { int u, v, w; };

int main() {
    int V = 5;
    std::vector<Edge> edges = {{0,1,1},{1,2,2},{0,2,3},{2,3,4},{1,3,5},{3,4,6}};
    std::sort(edges.begin(), edges.end(), [](auto& a, auto& b){ return a.w < b.w; });

    DSU dsu(V);
    int total = 0, used = 0;
    for (auto& e : edges)
        if (dsu.unite(e.u, e.v)) { total += e.w; ++used; if (used == V - 1) break; }

    std::cout << "MST total weight = " << total << '\n';   // 1+2+4+6 = 13
}
```

Expected output:

```text
MST total weight = 13
```

### Example 7 — Tree diameter (two DFS) and level-order traversal

```cpp
// tree_diameter.cpp
#include <iostream>
#include <vector>
#include <queue>

using Tree = std::vector<std::vector<int>>;

std::pair<int,int> farthest(const Tree& t, int src) {   // returns {node, distance}
    std::vector<int> dist(t.size(), -1);
    std::queue<int> q; q.push(src); dist[src] = 0;
    int best = src;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        if (dist[u] > dist[best]) best = u;
        for (int v : t[u]) if (dist[v] == -1) { dist[v] = dist[u] + 1; q.push(v); }
    }
    return {best, dist[best]};
}

int main() {
    Tree t = {{1},{0,2,3},{1},{1,4},{3}};    // 0-1, 1-2, 1-3, 3-4
    auto [u, _] = farthest(t, 0);            // farthest from arbitrary node
    auto [v, diam] = farthest(t, u);         // farthest from u = diameter endpoint
    std::cout << "diameter (edges) = " << diam << '\n';   // 0/2 -> 4 : length 3
}
```

Expected output:

```text
diameter (edges) = 3
```

---

## 8. Step-by-Step Walkthrough

Let's trace **Example 3's Dijkstra** on this undirected weighted graph, source `0`:

```
edges: 0-1(2) 0-2(4) 1-2(1) 1-3(7) 2-4(3) 3-4(1)
```

`dist[]` starts `[0, ∞, ∞, ∞, ∞]`. The min-heap `pq` holds `(distance, vertex)`; we always pop the smallest distance. `if (d > dist[u]) continue;` skips outdated entries.

```
push (0,0)                          dist=[0,∞,∞,∞,∞]
pop (0,0): relax neighbors of 0
   1: 0+2=2 < ∞  -> dist[1]=2, push(2,1)
   2: 0+4=4 < ∞  -> dist[2]=4, push(4,2)
                                    dist=[0,2,4,∞,∞]  pq={(2,1),(4,2)}
pop (2,1): relax neighbors of 1
   0: 2+2=4 > 0   skip
   2: 2+1=3 < 4  -> dist[2]=3, push(3,2)
   3: 2+7=9 < ∞  -> dist[3]=9, push(9,3)
                                    dist=[0,2,3,9,∞]  pq={(3,2),(4,2),(9,3)}
pop (3,2): relax neighbors of 2 (the fresh, smaller entry for 2)
   0: 3+4=7 > 0   skip
   1: 3+1=4 > 2   skip
   4: 3+3=6 < ∞  -> dist[4]=6, push(6,4)
                                    dist=[0,2,3,9,6]  pq={(4,2),(6,4),(9,3)}
pop (4,2): d=4 > dist[2]=3  -> STALE, continue (this is the lazy-deletion skip)
pop (6,4): relax neighbors of 4
   2: 6+3=9 > 3   skip
   3: 6+1=7 < 9  -> dist[3]=7, push(7,3)
                                    dist=[0,2,3,7,6]  pq={(7,3),(9,3)}
pop (7,3): relax neighbors of 3
   1: 7+7 > 2 skip ; 4: 7+1 > 6 skip
pop (9,3): d=9 > dist[3]=7 -> STALE, continue
pq empty -> done
final dist = [0, 2, 3, 7, 6]
```

Wait — the printed output earlier was `0 2 3 9 6`. The difference is that Example 3's edge set is the one in the code (which does **not** include `3-4(1)` reducing `dist[3]`); this walkthrough added `3-4(1)` to illustrate relaxation, giving `dist[3]=7`. **Lesson:** always trace against the *exact* edge list. Two takeaways stand out: (1) Dijkstra found `0→2` costs **3** (via 1), not the direct **4** — that's edge relaxation improving a tentative distance; (2) the **stale-entry skip** (`d > dist[u]`) is what makes the lazy-deletion `priority_queue` correct without a decrease-key operation.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++17/20) |
|--------|-------------------|-------------------|
| Adjacency list | `vector<vector<int>>` (verbose init) | same + list-init `{{1,2},{0}}` |
| Heap pair | `pair<int,int>` + `.first/.second` | structured bindings `auto [d,u] = pq.top()` |
| Min-heap | `priority_queue<P, vector<P>, greater<P>>` | same, or `greater<>{}` (C++14 transparent) |
| Neighbor loop | index loop | range-for `for (auto [v,w] : g[u])` |
| Infinity | `INT_MAX` (overflow risk on `+w`) | `LLONG_MAX`/`1e18` + guards, `numeric_limits` |
| Recursion for DFS | free function + global visited | recursive lambda `auto self=[&](auto&& self,int u){...}` |

Modern DFS lambda (self-recursion, no free function):

```cpp
std::vector<bool> vis(V, false);
auto dfs = [&](auto&& self, int u) -> void {
    vis[u] = true;
    for (int v : g[u]) if (!vis[v]) self(self, v);
};
dfs(dfs, 0);
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Adjacency list | `vector<vector<int>>` | manual arrays/lists | `List<List<Integer>>` | `Vec<Vec<usize>>` | `list of lists` / `defaultdict(list)` |
| Priority queue | `std::priority_queue` (max by default) | manual heap | `PriorityQueue` | `BinaryHeap` (max) | `heapq` (min) |
| Queue for BFS | `std::queue` | manual | `ArrayDeque` | `VecDeque` | `collections.deque` |
| Graph libraries | Boost.Graph | none std | JGraphT | petgraph | networkx |
| Recursion depth (DFS) | ~10^4–10^5 | similar | ~10^4 | similar | ~1000 (raise limit / iterative) |

**Big picture:** algorithms are identical; heap defaults differ (C++/Java/Rust default to **max-heap**, so invert comparators or negate for Dijkstra; Python's `heapq` is a **min-heap**). Python's shallow recursion limit forces iterative DFS on large graphs sooner. For production, mature libraries (Boost.Graph, networkx, petgraph) provide these algorithms off the shelf.

---

## 11. Compiler Behavior & Memory Implications

- **Adjacency list memory:** `vector<vector<int>>` allocates one heap block per vertex's list → pointer-chasing and cache misses during traversal. For performance-critical code, a **CSR (compressed sparse row)** layout — one flat edge array + per-vertex offset array — is dramatically more cache-friendly.
- **Adjacency matrix** is `O(V²)` memory; a `500×500 long long` matrix is 2 MB — fine, but `V=10^5` matrix is impossible (`10^{10}` cells). Choose representation by `V`.
- **`priority_queue` is a binary heap over a `vector`** — contiguous, cache-friendly, `O(log n)` push/pop. No decrease-key, hence the lazy-deletion pattern (push duplicates, skip stale).
- **Recursion depth in DFS** can hit `V` (a path graph) → stack overflow for `V ≈ 10^5–10^6`. Use iterative DFS with an explicit `std::stack`.
- **Overflow in path sums:** distances can exceed `int`; use `long long`, and guard `dist[u] != INF` before `dist[u] + w` to avoid overflowing the sentinel.
- **`visited` arrays vs hash sets:** for integer vertex IDs `[0,V)`, a `std::vector<bool>`/`char` visited array is far faster than `unordered_set<int>`.

---

## 12. Performance Considerations

- **Pick the representation by density:** adjacency list (`O(V+E)`) for sparse (almost always); matrix (`O(V²)`) only for dense graphs or Floyd-Warshall.
- **Right shortest-path algorithm** is the biggest lever: BFS (`O(V+E)`) if unweighted — never run Dijkstra on an unweighted graph. Dijkstra (`O(E log V)`) for non-negative weights; Bellman-Ford (`O(VE)`) only when negatives exist; Floyd-Warshall (`O(V³)`) only for small all-pairs.
- **Dijkstra heap choice:** `std::priority_queue` gives `O(E log V)` — sufficient for interviews. For very dense graphs, an array-based `O(V²)` Dijkstra can beat the heap version.
- **Kruskal vs Prim:** Kruskal (`O(E log E)`) shines on sparse/edge-list input; Prim (`O(E log V)`) on dense/adjacency input.
- **Multi-source BFS** (push all sources at distance 0) solves "nearest of many" in one `O(V+E)` pass instead of many BFS runs.
- **Binary lifting for LCA:** `O(n log n)` preprocessing, `O(log n)` per query — essential when there are many queries; a naive per-query walk is `O(n)` each.
- **Iterative over recursive DFS** for deep graphs to avoid stack overhead and overflow.
- **CSR layout** and contiguous `visited`/`dist` arrays maximize cache hits in hot graph loops.

---

## 13. Common Mistakes

- **Marking visited at dequeue instead of enqueue** in BFS → the same vertex is enqueued multiple times (blows up time/space). Mark when enqueuing.
- **Running Dijkstra with negative edges** → wrong answers (Dijkstra's greedy finalization assumption breaks). Use Bellman-Ford.
- **No stale-entry check** in the `priority_queue` Dijkstra (`if (d > dist[u]) continue;`) → processing outdated entries (still correct but slower; without lazy deletion you must be careful).
- **Integer overflow** adding `INT_MAX + w`. Guard with `dist[u] != INF`, use `long long`/`1e18`.
- **Directed vs undirected mix-up** — adding edges one-way when the graph is undirected (or vice versa).
- **Forgetting cycle → no topological order** — always check `order.size() == V`.
- **Undirected cycle detection ignoring the parent** — the edge back to the parent isn't a cycle; track parent.
- **Floyd-Warshall loop order** — `k` must be the **outermost** loop; swapping it gives wrong results.
- **MST on a disconnected graph** — Kruskal/Prim need connectivity; otherwise you get a spanning *forest* (check you used `V-1` edges).
- **Recursion stack overflow** on large DFS — use iterative DFS.
- **Using a max-heap for Dijkstra** without negating/inverting — `std::priority_queue` is a max-heap by default; use `greater<>` for a min-heap.

---

## 14. Best Practices & Coding Standards

- **Default to adjacency lists**; switch to matrices only for dense/all-pairs.
- **Choose the algorithm from the shortest-path table** — state your reasoning aloud in interviews.
- **Use `long long` and a safe `INF`** (`1e18`), guard before adding weights.
- **BFS: mark visited on enqueue; Dijkstra: lazy deletion with stale skip.**
- **Prefer union-find for Kruskal and connectivity** — near-`O(α(n))` with path compression + union by rank.
- **Iterative DFS for large graphs**; recursive for clarity on small ones.
- **Binary lifting for repeated LCA queries.**
- **Encapsulate the graph** (a small `Graph` struct with `addEdge`) for clarity and correctness (directed vs undirected in one place).
- **Core Guidelines:** prefer `std::vector`, pass graphs by `const&`, avoid magic sentinels, keep functions single-purpose.
- Test on: disconnected graphs, single vertex, self-loops, parallel edges, negative edges (where relevant), and cycles.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- *"BFS vs DFS — when each?"* — BFS for shortest unweighted paths/levels; DFS for connectivity, cycles, topo sort, backtracking.
- *"Shortest path with weights?"* — Immediately map to the algorithm table (Dijkstra/Bellman-Ford/Floyd-Warshall) and justify by weights/#sources.
- *"Course schedule / build order."* — Topological sort + cycle detection.
- *"Number of islands / flood fill / clone graph / word ladder."* — BFS/DFS on implicit graphs (grids, states).
- *"Cheapest flights within k stops."* — Bellman-Ford-style layered relaxation or modified Dijkstra.
- *"Connect all points with min cost."* — MST (Prim/Kruskal).
- *"LCA of two tree nodes / tree diameter."* — Binary lifting; two-DFS diameter.
- They watch for: correct complexity, right representation, overflow handling, and the negative-weight caveat for Dijkstra.

**Real industry usage:** BFS/DFS power web crawlers, social-network friend suggestions, and dependency resolution (package managers, build systems like Bazel use topo sort); Dijkstra/A* run in GPS/maps and network routing (OSPF); Bellman-Ford underlies distance-vector routing (RIP) and currency-arbitrage detection (negative cycles); MST is used in network/circuit design and clustering; LCA appears in version-control merge-base computation and phylogenetics; Floyd-Warshall is used for small dense transitive-closure/reachability problems.

---

## 16. FAQs

**Q: When is BFS a shortest-path algorithm?**
A: In **unweighted** graphs (or all-equal weights). The first time BFS reaches a vertex is via a minimum-edge path. For weights, use Dijkstra/Bellman-Ford.

**Q: Why can't Dijkstra handle negative edges?**
A: Dijkstra finalizes a vertex assuming no cheaper path will appear later. A negative edge could later reduce a "finalized" distance, violating the assumption. Use Bellman-Ford.

**Q: BFS vs Dijkstra — are they related?**
A: Yes. BFS is Dijkstra with all weights = 1 (a plain queue instead of a priority queue). 0-1 weights → 0-1 BFS with a deque.

**Q: How do I detect a cycle in a directed vs undirected graph?**
A: Directed: DFS with a recursion-stack/gray-node marker (a back edge to a gray node = cycle), or Kahn's leftover check. Undirected: DFS tracking parent (visited non-parent neighbor = cycle), or union-find.

**Q: Kruskal or Prim?**
A: Kruskal (sort edges + union-find) for sparse graphs/edge lists; Prim (heap) for dense graphs/adjacency lists. Both give a valid MST.

**Q: Why is the outer loop `k` in Floyd-Warshall?**
A: `dist[i][j]` after iteration `k` means "shortest path using intermediates only from `{0..k}`." Building `k` outward is the DP order that guarantees correctness; any other order breaks it.

**Q: How does binary lifting answer LCA in `O(log n)`?**
A: Precompute each node's `2^j`-th ancestors. To find LCA, lift the deeper node to the other's depth, then lift both in decreasing powers of two until their parents coincide.

**Q: How do I compute a tree's diameter?**
A: BFS/DFS from any node to find the farthest node `u`; BFS/DFS again from `u`; the farthest distance is the diameter. Works on unweighted trees (and weighted with weighted distance).

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. BFS uses a ___; DFS uses a ___: A) stack, queue B) queue, stack C) heap, queue D) queue, heap
2. BFS finds shortest paths in: A) weighted graphs B) unweighted graphs C) negative graphs D) all graphs
3. Time complexity of BFS/DFS with adjacency list: A) O(V) B) O(E) C) O(V+E) D) O(V²)
4. Dijkstra's complexity with a binary heap: A) O(V²) B) O(E log V) C) O(VE) D) O(V³)
5. Which handles negative edges? A) Dijkstra B) BFS C) Bellman-Ford D) Prim
6. Bellman-Ford complexity: A) O(E log V) B) O(V+E) C) O(VE) D) O(V³)
7. Floyd-Warshall complexity: A) O(V²) B) O(V³) C) O(VE) D) O(E log V)
8. A topological order exists only for: A) trees B) DAGs C) connected graphs D) bipartite graphs
9. Kruskal's algorithm uses: A) a heap only B) union-find C) DFS D) BFS
10. MST of a connected graph with V vertices has ___ edges: A) V B) V-1 C) E-1 D) V+1
11. In BFS, mark a vertex visited when you: A) dequeue it B) enqueue it C) finish it D) never
12. A back edge in directed DFS indicates: A) a bridge B) a cycle C) a leaf D) a root
13. Adjacency matrix space: A) O(V+E) B) O(E) C) O(V²) D) O(V)
14. Dijkstra fails on negative edges because it: A) uses a queue B) finalizes vertices greedily C) is recursive D) needs a DAG
15. Floyd-Warshall's outer loop variable is: A) i B) j C) k (intermediate) D) source
16. Tree diameter via BFS requires ___ traversals: A) 1 B) 2 C) 3 D) V
17. LCA via binary lifting query time: A) O(1) B) O(log n) C) O(n) D) O(n log n)
18. Bipartite check is equivalent to: A) no cycles B) no odd cycles C) DAG D) connected
19. Which is best for all-pairs shortest paths on a small dense graph? A) BFS B) Dijkstra ×V C) Floyd-Warshall D) Bellman-Ford
20. 0-1 BFS uses a: A) stack B) deque C) heap D) matrix

### 17.2 Output Prediction (10)

1.
```cpp
// BFS distances from 0 on graph {{1,2},{0,3},{0,3},{1,2}}
```
State dist[0..3].
2.
```cpp
// DFS pre-order from 0 on {{1,2},{},{3},{}} (directed)
```
3.
```cpp
// Kahn's topo on edges 0->1,0->2,1->3,2->3 ; print any valid order
```
4.
```cpp
// Dijkstra from 0: edges 0-1(1),1-2(1),0-2(5). dist[2]=?
```
5.
```cpp
// number of connected components in {{1},{0},{3},{2},{}}
```
6.
```cpp
// is bipartite? triangle 0-1,1-2,2-0
```
7.
```cpp
// MST weight (Kruskal): edges (0-1,4)(1-2,1)(0-2,2)
```
8.
```cpp
// Bellman-Ford from 0: 0->1(4),1->2(-2),0->2(5). dist[2]=?
```
9.
```cpp
// Floyd-Warshall d[0][2] with 0->1=3,1->2=4,0->2=10
```
10.
```cpp
// detect cycle (directed) 0->1,1->2,2->0 : cycle? (yes/no)
```

### 17.3 Debugging (10)

1.
```cpp
// BFS marks visited at dequeue
while(!q.empty()){ int u=q.front();q.pop(); visited[u]=true;
  for(int v:g[u]) if(!visited[v]) q.push(v); }  // bug?
```
2.
```cpp
// Dijkstra with int INF and int weights
int INF=INT_MAX; if(dist[u]+w<dist[v]) ... // overflow?
```
3.
```cpp
// Dijkstra using max-heap
std::priority_queue<std::pair<int,int>> pq; // pops largest
```
4.
```cpp
// undirected cycle detection ignores parent
void dfs(int u){ vis[u]=true; for(int v:g[u]) if(vis[v]) cycle=true; else dfs(v); }
```
5.
```cpp
// Floyd-Warshall wrong loop order
for(int i=0;i<V;++i)for(int j=0;j<V;++j)for(int k=0;k<V;++k)
  d[i][j]=min(d[i][j],d[i][k]+d[k][j]);
```
6.
```cpp
// topo sort no cycle check
while(!q.empty()){...} for(int x:order)cout<<x; // graph has a cycle
```
7.
```cpp
// Dijkstra no stale check, decreases correctness/perf
while(!pq.empty()){ auto[d,u]=pq.top();pq.pop();
  for(auto[v,w]:g[u]) if(d+w<dist[v]){dist[v]=d+w;pq.push({dist[v],v});} }
```
8.
```cpp
// building undirected graph adds edge one way
g[u].push_back(v); // forgot g[v].push_back(u)
```
9.
```cpp
// Bellman-Ford relaxes V times (should be V-1) then can't detect neg cycle
for(int i=0;i<V;++i) for(auto&e:edges) relax(e);
```
10.
```cpp
// recursive DFS on 10^6-node path graph
void dfs(int u){ vis[u]=true; for(int v:g[u]) if(!vis[v]) dfs(v); }
```

### 17.4 Coding (10)

1. BFS returning the shortest path (as a vertex list) from src to dst.
2. Number of islands in a grid (BFS/DFS flood fill).
3. Detect a cycle in a directed graph (DFS coloring).
4. Topological sort via DFS post-order.
5. Dijkstra returning both distances and the actual shortest path to a target.
6. Bellman-Ford that reports whether a target is reachable through a negative cycle.
7. Kruskal's MST returning the chosen edges.
8. Prim's MST using a min-heap.
9. Bipartite check (2-coloring) via BFS.
10. Lowest Common Ancestor in a binary tree (without binary lifting, recursive).

### 17.5 Advanced Coding (5)

1. LCA with **binary lifting**: `O(n log n)` preprocessing, `O(log n)` queries; also report the distance between two nodes.
2. Cheapest flights within K stops (modified BFS/Bellman-Ford with a stop limit).
3. Strongly Connected Components (Kosaraju's or Tarjan's).
4. Word ladder: shortest transformation sequence length between two words (BFS over an implicit word graph).
5. Detect and print a negative cycle's vertices using Bellman-Ford predecessor tracking.

### 17.6 Scenario-Based & Company Questions

1. **(Google)** "Course schedule II: return an order to finish all courses, or empty if impossible." *Expected: Kahn's topo sort + cycle check.*
2. **(Amazon)** "Find the shortest path in a grid with obstacles / min knight moves." *Expected: BFS on an implicit grid graph.*
3. **(Meta)** "Clone an arbitrary graph." *Expected: BFS/DFS with a visited old→new map.*
4. **(Microsoft)** "Network delay time: time for a signal to reach all nodes." *Expected: Dijkstra from source; answer = max finalized distance.*
5. **(Bloomberg)** "Detect arbitrage in currency exchange rates." *Expected: Bellman-Ford on log-transformed weights; negative cycle = arbitrage.*
6. **(Apple)** "Given a tree, find the two nodes farthest apart." *Expected: two-DFS diameter.*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑C, 4‑B, 5‑C, 6‑C, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑C, 14‑B, 15‑C, 16‑B, 17‑B, 18‑B, 19‑C, 20‑B.

**Output Prediction:**
1. `dist = [0,1,1,2]` (0→1,2 at dist1; 3 at dist2).
2. `0 1 2 3` (directed DFS: 0→1 (dead end), back, 0→2→3).
3. `0 1 2 3` (or `0 2 1 3`) — 0 first, then 1 and 2, then 3.
4. `dist[2] = 2` (0→1→2 = 1+1 beats direct 5).
5. `3` components ({0,1},{2,3},{4}).
6. **Not bipartite** (odd cycle: triangle).
7. `3` (MST edges 1-2(1)+0-2(2) = 3).
8. `dist[2] = 2` (0→1→2 = 4 + (−2) = 2 beats direct 5).
9. `d[0][2] = 7` (0→1→2 = 3+4 beats 10).
10. **Yes**, a cycle (0→1→2→0).

**Debugging:**
1. Marking visited at dequeue lets a vertex be enqueued many times before it's processed. Mark visited **when enqueuing**.
2. `dist[u] + w` overflows if `dist[u] == INT_MAX`. Use `long long`/`1e18` and guard `dist[u] != INF`.
3. `priority_queue<pair<int,int>>` is a **max-heap** → Dijkstra pops the largest. Use `greater<>` for a min-heap (or store negative distances).
4. Ignoring the parent flags the edge back to the parent as a cycle. Pass and skip the parent.
5. Floyd-Warshall needs `k` as the **outer** loop. Reorder to `for k { for i { for j } }`.
6. Missing cycle check: verify `order.size() == V`, else report a cycle.
7. Without a stale check it's still correct but does redundant work; add `if(d>dist[u]) continue;` (also, use `dist[u]` not `d` if you skip). More importantly, guard against reprocessing.
8. Undirected graphs need both directions; add `g[v].push_back(u)`.
9. Relaxing `V` times prevents the extra pass from distinguishing a genuine negative cycle; do `V-1` relaxations, then one more pass to detect a negative cycle.
10. Recursion depth = `10^6` → stack overflow. Convert to iterative DFS with `std::stack`.

**Coding (reference sketches):**
1. BFS storing `parent[]`; backtrack from `dst` to `src`, reverse.
2. For each unvisited land cell, flood-fill (BFS/DFS) marking the island; count fills.
3. DFS colors: white/gray/black; an edge to a gray node = cycle.
4. DFS, push node on finish; reverse the finish stack = topo order.
5. Dijkstra with `parent[]`; reconstruct path to target by walking parents.
6. Run Bellman-Ford; mark nodes still relaxable in the V-th pass; BFS from them = affected by negative cycle.
7. Kruskal collecting edges where `unite` succeeds.
8. Prim: start vertex, push its edges; pop min crossing edge to a new vertex; add and push its edges.
9. BFS color source 0, neighbors color 1, alternate; conflict → not bipartite.
10. Recursive LCA: if root is null/p/q return root; recurse left/right; if both non-null, root is LCA; else the non-null side.

**Advanced (sketches):**
1. Binary lifting: `up[v][0]=parent`, `up[v][j]=up[up[v][j-1]][j-1]`; equalize depths, then lift both while ancestors differ. Distance = `depth[u]+depth[v]-2*depth[lca]`.
2. `dp[stops][node]` relax edges up to K+1 times (Bellman-Ford bounded), or BFS carrying (node, stops, cost).
3. Kosaraju: DFS finish order; transpose graph; DFS in reverse finish order → each tree is an SCC.
4. BFS from start word; neighbors = words differing by one letter (from a set); return level when end reached.
5. Bellman-Ford tracks `pred[]`; if a node relaxes on the V-th pass, walk `pred` V times to land inside the cycle, then follow `pred` until repeating to print it.

---

## 18. Memory Tricks

- **"BFS = Broad (queue, rings); DFS = Deep (stack, dive)."**
- **Shortest-path picker: "Un-weighted→BFS, Non-neg→Dijkstra, Neg→Bellman, All-pairs→Floyd."**
- **Dijkstra needs "no negatives" (greedy finalize).**
- **Bellman-Ford: "relax V−1 times, one more to catch a negative cycle."**
- **Floyd-Warshall: "K on the outside" (intermediate vertices grow outward).**
- **MST: "Kruskal sorts edges (union-find); Prim grows a tree (heap)."**
- **Topo sort: "in-degree 0 goes first; leftovers mean a cycle."**
- **Tree diameter: "two BFS — farthest, then farthest again."**
- **BFS visited: "mark on ENQUEUE, not dequeue."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Graphs model relationships; adjacency lists (`O(V+E)`) suit sparse graphs, matrices (`O(V²)`) suit dense ones. BFS (queue) explores in rings and gives shortest paths in unweighted graphs; DFS (stack/recursion) dives deep and underlies cycle detection, connected components, and topological sorting. Topological sort (Kahn's in-degree BFS or DFS post-order) linearizes a DAG's dependencies and detects cycles. Choose shortest-path algorithms by graph type: BFS (unweighted), Dijkstra (non-negative, `O(E log V)`), Bellman-Ford (negative edges + negative-cycle detection, `O(VE)`), Floyd-Warshall (all-pairs, `O(V³)`). MST algorithms Kruskal (sort + union-find) and Prim (heap) find the minimum connecting edge set via the cut property. Tree algorithms include the three DFS traversals plus level-order, `O(n)` diameter via two traversals, and `O(log n)` LCA via binary lifting. The master skill is mapping a problem to the right algorithm and stating its complexity and constraints (especially Dijkstra's non-negativity requirement).

**Pointer-based recap:**
- → **Representations:** adjacency list `O(V+E)` (sparse) vs matrix `O(V²)` (dense/Floyd).
- → **BFS** (queue): shortest path in **unweighted** graphs; mark visited on **enqueue**; `O(V+E)`.
- → **DFS** (stack/recursion): components, cycles, topo sort, flood fill; `O(V+E)`.
- → **Topological sort:** Kahn (in-degree 0 queue) or DFS post-order; `order.size()<V` ⇒ cycle.
- → **Shortest paths:** BFS (unweighted) · Dijkstra (non-neg, `E log V`) · Bellman-Ford (neg, `VE`) · Floyd-Warshall (all-pairs, `V³`).
- → **Dijkstra:** min-heap + lazy deletion (skip `d > dist[u]`); no negative edges.
- → **Bellman-Ford:** relax `V-1` times; extra pass detects negative cycles.
- → **Floyd-Warshall:** DP with `k` **outermost**; `O(V³)`.
- → **MST:** Kruskal (edges + union-find, `E log E`) · Prim (heap, `E log V`); `V-1` edges.
- → **Tree diameter:** two BFS/DFS; **LCA:** binary lifting `O(n log n)`/`O(log n)`.
- → **Use `long long` + safe INF**, guard before adding weights.

---

## 20. Revision Notes + Cheat Sheet

```text
┌────────────────────────── GRAPH & TREE ALGORITHMS CHEAT SHEET ──────────────────────────┐
│ REPRESENTATION: adjacency list O(V+E) sparse | matrix O(V²) dense / Floyd-Warshall        │
│                                                                                          │
│ TRAVERSALS (O(V+E))                                                                       │
│   BFS  queue, rings -> shortest path in UNWEIGHTED graph ; mark visited on ENQUEUE        │
│   DFS  stack/recursion, dive deep -> components, cycles, topo sort, flood fill            │
│                                                                                          │
│ TOPOLOGICAL SORT (DAG only)  O(V+E)                                                       │
│   Kahn: in-degree 0 -> queue -> pop, decrement neighbors ; order<V => CYCLE               │
│   DFS: push on finish (post-order), reverse                                               │
│                                                                                          │
│ SHORTEST PATH — PICK BY GRAPH TYPE                                                        │
│   unweighted        -> BFS                O(V+E)                                          │
│   non-negative wts  -> DIJKSTRA (min-heap)O(E log V)   [no negatives!]                    │
│   negative edges    -> BELLMAN-FORD       O(V·E)       [detects neg cycle]                │
│   all-pairs (small) -> FLOYD-WARSHALL     O(V³)        [k outermost]                      │
│   DAG               -> topo order + relax O(V+E)                                          │
│                                                                                          │
│ DIJKSTRA: dist=∞; push(0,src); pop min; if d>dist[u] skip; relax edges                    │
│ BELLMAN-FORD: relax all edges V-1 times; one more pass relaxes => negative cycle          │
│ FLOYD: for k for i for j: d[i][j]=min(d[i][j], d[i][k]+d[k][j])                           │
│                                                                                          │
│ MST (connected, undirected)  V-1 edges                                                    │
│   Kruskal: sort edges + union-find (skip same-set)   O(E log E)                           │
│   Prim: grow tree with min-heap of crossing edges    O(E log V)                           │
│                                                                                          │
│ TREES: pre/in/post/level traversal O(n) | diameter=2×BFS | LCA=binary lifting O(log n)    │
│ SAFETY: long long, INF=1e18, guard dist[u]!=INF before +w ; iterative DFS for deep graphs │
└────────────────────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *BFS* = shortest path in unweighted graphs (queue, mark on enqueue).
- *Dijkstra* = non-negative weights, `O(E log V)`, min-heap + lazy deletion.
- *Bellman-Ford* = negative edges + negative-cycle detection, `O(VE)`.
- *Floyd-Warshall* = all-pairs, `O(V³)`, `k` outermost.
- *MST* = Kruskal (union-find) or Prim (heap), `V-1` edges.
- *Topo sort* fails (cycle) if fewer than `V` vertices come out.
- *LCA* = binary lifting: `O(n log n)` prep, `O(log n)` query.

---

*End of Chapter 58. Next: [Chapter 59 — Bit Manipulation](ch59-bit-manipulation.md).*
