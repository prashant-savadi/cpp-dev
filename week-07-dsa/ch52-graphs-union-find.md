# Chapter 52 — Graphs & Union-Find (DSU)

> **Frequency:** ⭐⭐⭐⭐ (Very Frequently Asked) | **Difficulty:** Medium→Hard | **Expected interview time:** 20–40 min | **Importance:** 10/10
>
> **Section:** S12 Data Structures | **Week:** 7 | **Prerequisites:** Ch 45 (Lists/Vectors), Ch 46 (Stacks/Queues), Ch 47 (Hash Tables), Ch 49 (Heaps)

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

- Define a **graph** (vertices, edges, directed/undirected, weighted, cyclic/acyclic) and choose between **adjacency list** and **adjacency matrix** representations.
- Implement **BFS** and **DFS** (iterative and recursive) and use them for connectivity, shortest path in unweighted graphs, cycle detection, and topological sort.
- Implement **Dijkstra's** shortest path (with a priority queue) and know when to use **Bellman-Ford** (negative edges) and **Floyd-Warshall** (all pairs).
- Implement a **Union-Find / Disjoint Set Union (DSU)** with **path compression** and **union by rank/size**, achieving near-O(1) (inverse-Ackermann) amortized operations.
- Apply DSU to **connected components**, **cycle detection in undirected graphs**, and **Kruskal's MST**.
- Analyze complexities in terms of **V** (vertices) and **E** (edges) and pick the right algorithm instantly.

---

## 2. Prerequisites

- **Chapter 45:** `std::vector` (adjacency lists) and arrays.
- **Chapter 46:** **queue** (BFS) and **stack** (iterative DFS).
- **Chapter 47:** hash maps/sets (visited sets, non-integer vertex labels).
- **Chapter 49:** **priority queue / min-heap** (Dijkstra, Prim).

All graph and DSU terms (vertex, edge, degree, component, spanning tree, parent array) are defined here.

---

## 3. Intuition & Real-World Analogy

### The problem graphs solve

Many real systems are **networks of things connected to other things**: cities linked by roads, people by friendships, web pages by links, tasks by dependencies, computers by cables. A **graph** is the universal model for "entities + relationships," and graph algorithms answer the natural questions: *Are two things connected? What's the shortest route? Is there a cycle? In what order can I schedule tasks?*

### Analogy 1 — A road map (graph)

Cities are **vertices**; roads are **edges**. A one-way street is a **directed** edge; a two-way street is **undirected**. Distances/tolls are **weights**. "Shortest drive from A to B" is a shortest-path query; "can I reach B from A at all?" is connectivity.

### Analogy 2 — BFS vs DFS: ripples vs a maze-runner

**BFS** is a stone dropped in a pond: it explores outward in expanding rings, visiting all vertices at distance 1, then 2, then 3 — which is exactly why it finds the **fewest-edges** path in an unweighted graph. **DFS** is a maze-runner who follows one corridor as far as possible, backtracking only at dead ends — ideal for exploring structure, detecting cycles, and ordering dependencies.

### Analogy 3 — Union-Find: merging friend circles

Imagine tracking friend groups. Everyone starts alone. When two people become friends, you **union** their groups. To ask "are X and Y in the same group?" you **find** each one's group leader and compare. The clever part: after asking, you **re-point** everyone you touched directly to the leader (**path compression**), so future questions are answered almost instantly.

### Analogy 4 — Dijkstra: a cautious traveler with a priority queue

Dijkstra always expands the **closest-so-far** unfinalized city next (using a min-heap), locking in its shortest distance, then relaxing its neighbors. Like exploring a city map by always stepping to the nearest reachable place you haven't finalized — guaranteeing correct shortest distances when all roads have non-negative length.

> **Why these exist:** graphs model connectivity and relationships that trees/arrays can't; the algorithms turn "explore the network" into concrete O(V+E) or O(E log V) procedures. Union-Find is the specialized, blazing-fast tool for **dynamic connectivity** ("are these merged yet?").

---

## 4. Complete Explanation (Theory)

### 4.1 Graph terminology

- **Graph G = (V, E):** a set of **vertices** V and **edges** E (pairs of vertices).
- **Directed** (edges have direction, `u → v`) vs **undirected** (`u — v`, symmetric).
- **Weighted** (each edge has a cost) vs **unweighted**.
- **Degree:** number of incident edges (in-degree/out-degree for directed).
- **Path:** a sequence of vertices connected by edges. **Cycle:** a path returning to its start.
- **Connected** (undirected: every pair reachable) / **strongly connected** (directed: every pair mutually reachable).
- **DAG:** Directed Acyclic Graph — no directed cycles (models dependencies; enables topological sort).
- **Tree:** a connected undirected acyclic graph with exactly `V−1` edges. **Spanning tree:** a subset of edges connecting all vertices with no cycle; **MST** = minimum-weight spanning tree.
- **Dense** (E ≈ V²) vs **sparse** (E ≈ V).

### 4.2 Representations

| Representation | Space | Edge exists? | Iterate neighbors | Best for |
|----------------|-------|--------------|-------------------|----------|
| **Adjacency list** (`vector<vector<int>>` or of pairs) | O(V + E) | O(degree) | O(degree) | **sparse** graphs (the default) |
| **Adjacency matrix** (`V×V` of 0/1 or weights) | O(V²) | **O(1)** | O(V) | **dense** graphs, fast edge lookup |
| **Edge list** (`vector<{u,v,w}>`) | O(E) | O(E) | — | Kruskal / Bellman-Ford |

Use an **adjacency list** by default (most graphs are sparse). Use a **matrix** when the graph is dense or you need O(1) "is there an edge?" and V is small (≤ ~few thousand).

### 4.3 BFS (Breadth-First Search)

BFS explores level by level using a **queue** and a **visited** marker. Applications:
- **Reachability / connected components** in O(V+E).
- **Shortest path (fewest edges)** in an **unweighted** graph — the level number is the distance.
- Bipartite check (2-coloring), "shortest transformation" puzzles.

```
enqueue start, mark visited
while queue not empty:
    u = dequeue
    for each neighbor v of u:
        if not visited: mark, record dist/parent, enqueue v
```

Time **O(V+E)**, space O(V).

### 4.4 DFS (Depth-First Search)

DFS goes deep first, via recursion (implicit stack) or an explicit stack. Applications:
- **Connected components**, flood fill.
- **Cycle detection** (undirected: a visited non-parent neighbor; directed: a back edge to a vertex on the current recursion stack — track "in progress" / gray state).
- **Topological sort** (DAG): push a vertex after exploring all its descendants; reverse the finish order.
- Bridges/articulation points, strongly connected components (Tarjan/Kosaraju).

Time **O(V+E)**, space O(V) (recursion stack or explicit).

### 4.5 Topological sort

A **topological order** of a DAG lists vertices so every edge `u → v` has `u` before `v` — a valid schedule respecting dependencies. Two methods:
- **DFS-based:** DFS, push each vertex on finish, reverse the result.
- **Kahn's (BFS-based):** repeatedly remove vertices with in-degree 0. If you can't remove all V, the graph has a **cycle** (no valid order).

Both O(V+E). Used for build systems, course prerequisites, task scheduling, dependency resolution.

### 4.6 Weighted shortest paths

| Algorithm | Handles | Complexity | Idea |
|-----------|---------|-----------|------|
| **BFS** | unweighted | O(V+E) | level = distance |
| **Dijkstra** | non-negative weights | O((V+E) log V) with a heap | greedily finalize the closest unvisited vertex; relax neighbors |
| **Bellman-Ford** | negative weights; detects negative cycles | O(V·E) | relax all edges V−1 times |
| **Floyd-Warshall** | all-pairs, negative ok (no neg cycle) | O(V³) | DP over intermediate vertices |
| **A\*** | non-negative + heuristic | ≤ Dijkstra in practice | Dijkstra guided by a heuristic |

**Dijkstra's core loop** with a min-heap of `(distance, vertex)`:
```
dist[src]=0; push (0, src)
while heap not empty:
    (d, u) = pop min
    if d > dist[u]: continue           # stale entry (lazy deletion)
    for each (v, w) in adj[u]:
        if dist[u] + w < dist[v]:
            dist[v] = dist[u] + w; push (dist[v], v)
```
Dijkstra **fails with negative edges** (a later cheaper path can undermine a finalized vertex) — use Bellman-Ford then.

### 4.7 Minimum Spanning Tree (MST)

Connect all vertices with minimum total edge weight, no cycle:
- **Kruskal's:** sort edges ascending; add an edge if it connects two different components (checked with **Union-Find**); skip if it would form a cycle. O(E log E).
- **Prim's:** grow a tree from a start vertex, always adding the cheapest edge crossing the frontier (min-heap). O(E log V).

### 4.8 Union-Find / Disjoint Set Union (DSU)

A **DSU** maintains a partition of `n` elements into disjoint sets and supports:
- **`find(x)`:** return the **representative** (root) of x's set.
- **`union(x, y)`:** merge the two sets containing x and y.

Implementation: a **parent array** where each element points toward its set's root (a forest of trees). Two optimizations make it nearly constant time:

1. **Path compression** (in `find`): after finding the root, re-point every node on the path directly to the root, flattening the tree.
2. **Union by rank/size:** attach the smaller/shorter tree under the larger/taller one, keeping trees shallow.

With **both**, `m` operations on `n` elements run in **O(m · α(n))**, where α is the **inverse Ackermann** function — ≤ 4 for any conceivable n, i.e., effectively **O(1) amortized** per operation.

DSU applications: dynamic connectivity, Kruskal's MST, cycle detection in undirected graphs, connected components, "number of islands" variants, account merging, image segmentation.

### 4.9 Complexity summary

| Task | Algorithm | Complexity |
|------|-----------|-----------|
| Traverse / components | BFS/DFS | O(V+E) |
| Unweighted shortest path | BFS | O(V+E) |
| Weighted shortest path (≥0) | Dijkstra + heap | O((V+E) log V) |
| Weighted, negative edges | Bellman-Ford | O(V·E) |
| All-pairs shortest path | Floyd-Warshall | O(V³) |
| Topological sort | DFS / Kahn | O(V+E) |
| MST | Kruskal (DSU) / Prim (heap) | O(E log E) / O(E log V) |
| Dynamic connectivity | Union-Find | O(α(n)) ≈ O(1) amortized |

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 A graph and its two representations

```text
   Undirected graph:            Adjacency list:        Adjacency matrix:
        0 ─── 1                  0: 1, 2                  0 1 2 3
        │   / │                  1: 0, 2, 3             0[0 1 1 0]
        │  /  │                  2: 0, 1, 3             1[1 0 1 1]
        2 ─── 3                  3: 1, 2                2[1 1 0 1]
                                                         3[0 1 1 0]
   Space O(V+E) (list)                              Space O(V^2) (matrix)
```

### 5.2 BFS vs DFS order from vertex 0

```text
 Graph: 0-1, 0-2, 1-3, 2-3, 3-4

 BFS (queue, level by level):  0 | 1 2 | 3 | 4      → 0 1 2 3 4
   dist: 0:0, 1:1, 2:1, 3:2, 4:3   (fewest-edges distances)

 DFS (stack/recursion, go deep): 0 → 1 → 3 → 2 (back) ... → 4
   e.g. order 0 1 3 2 4 (depends on neighbor order)
```

### 5.3 Dijkstra relaxation

```text
 weighted:  (0)--4-->(1)--1-->(3)
             |        ^         ^
             2        |11       |3
             v        |         |
            (2)--3-->(...)------┘

 dist[0]=0; pop 0 → relax: dist[1]=4, dist[2]=2
 pop 2 (closest=2) → relax neighbors ... always expand the smallest dist first
 finalized distances are never improved later (needs non-negative weights)
```

### 5.4 Topological sort (Kahn's)

```text
 DAG (course prereqs):  A → B → D
                         \→ C ↗

 in-degree: A:0 B:1 C:1 D:2
 queue [A] → output A, drop edges → B:0 C:0 → queue [B,C]
 output B → D:1 ; output C → D:0 → queue [D] → output D
 order: A B C D   (every edge points forward)
 (if some vertices never reach in-degree 0 → a CYCLE exists)
```

### 5.5 Union-Find forest with path compression

```text
 union(1,2), union(2,3), union(4,5), union(3,5):

 before compression                 find(1) with path compression
   3            5                       5
   │           ┌┴┐                    ┌─┼─┬───┐
   2           4 3(now child of 5)    1 2 3   4
   │             │                    (all re-pointed directly to root 5)
   1             2
                 │
                 1
 union by size keeps trees shallow; find flattens them.
```

### 5.6 Kruskal's MST with DSU

```text
 edges sorted by weight: (a,b,1)(b,c,2)(a,c,3)(c,d,4)...

 take (a,b,1): a,b different sets → union, add    tree: a-b
 take (b,c,2): b,c different sets → union, add    tree: a-b-c
 take (a,c,3): a,c SAME set now → skip (cycle!)
 take (c,d,4): different → union, add             tree: a-b-c-d
 DSU answers "same set?" in ~O(1), turning cycle-check into O(α).
```

---

## 6. Syntax Reference

```cpp
// ---- Adjacency list ----
#include <vector>
int V = 5;
std::vector<std::vector<int>> adj(V);            // unweighted
adj[u].push_back(v); adj[v].push_back(u);        // undirected edge
std::vector<std::vector<std::pair<int,int>>> wadj(V);  // weighted: (neighbor, weight)
wadj[u].push_back({v, w});

// ---- BFS ----
#include <queue>
std::queue<int> q; std::vector<bool> seen(V,false);
q.push(s); seen[s]=true;
while(!q.empty()){ int u=q.front(); q.pop(); /*...*/ for(int v:adj[u]) if(!seen[v]){seen[v]=true; q.push(v);} }

// ---- DFS (recursive) ----
void dfs(int u, std::vector<std::vector<int>>& adj, std::vector<bool>& seen){
    seen[u]=true; for(int v:adj[u]) if(!seen[v]) dfs(v,adj,seen);
}

// ---- Dijkstra (min-heap) ----
#include <queue>
using P = std::pair<long long,int>;              // (dist, vertex)
std::priority_queue<P, std::vector<P>, std::greater<P>> pq;

// ---- Union-Find ----
struct DSU {
    std::vector<int> parent, rank_;
    explicit DSU(int n): parent(n), rank_(n,0) { for(int i=0;i<n;++i) parent[i]=i; }
    int find(int x){ return parent[x]==x ? x : parent[x]=find(parent[x]); } // path compression
    bool unite(int a,int b){
        a=find(a); b=find(b); if(a==b) return false;
        if(rank_[a]<rank_[b]) std::swap(a,b);
        parent[b]=a; if(rank_[a]==rank_[b]) ++rank_[a];
        return true;
    }
};
```

C++ has **no** standard graph library or DSU — implement them (or use Boost.Graph for heavy use).

---

## 7. Worked Examples (Copyable, Compilable)

> Compile all with:
> ```bash
> g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
> ```

### Example 1 — Build a graph; BFS and DFS traversal

```cpp
// bfs_dfs.cpp
#include <iostream>
#include <vector>
#include <queue>

void bfs(int s, const std::vector<std::vector<int>>& adj) {
    std::vector<bool> seen(adj.size(), false);
    std::queue<int> q; q.push(s); seen[s] = true;
    std::cout << "BFS: ";
    while (!q.empty()) {
        int u = q.front(); q.pop();
        std::cout << u << ' ';
        for (int v : adj[u]) if (!seen[v]) { seen[v] = true; q.push(v); }
    }
    std::cout << '\n';
}

void dfs(int u, const std::vector<std::vector<int>>& adj, std::vector<bool>& seen) {
    seen[u] = true;
    std::cout << u << ' ';
    for (int v : adj[u]) if (!seen[v]) dfs(v, adj, seen);
}

int main() {
    std::vector<std::vector<int>> adj = {{1,2},{0,3},{0,3},{1,2,4},{3}};
    bfs(0, adj);
    std::vector<bool> seen(adj.size(), false);
    std::cout << "DFS: "; dfs(0, adj, seen); std::cout << '\n';
    return 0;
}
```

Expected output:

```text
BFS: 0 1 2 3 4 
DFS: 0 1 3 2 4 
```

### Example 2 — Shortest path (fewest edges) with BFS

```cpp
// bfs_shortest.cpp
#include <iostream>
#include <vector>
#include <queue>

int shortestUnweighted(int s, int t, const std::vector<std::vector<int>>& adj) {
    std::vector<int> dist(adj.size(), -1);
    std::queue<int> q; q.push(s); dist[s] = 0;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        if (u == t) return dist[t];
        for (int v : adj[u]) if (dist[v] == -1) { dist[v] = dist[u] + 1; q.push(v); }
    }
    return dist[t];
}

int main() {
    std::vector<std::vector<int>> adj = {{1,2},{0,3},{0,3},{1,2,4},{3}};
    std::cout << "dist 0->4 = " << shortestUnweighted(0, 4, adj) << '\n';  // 3
    std::cout << "dist 0->3 = " << shortestUnweighted(0, 3, adj) << '\n';  // 2
    return 0;
}
```

Expected output:

```text
dist 0->4 = 3
dist 0->3 = 2
```

### Example 3 — Union-Find with path compression & union by rank

```cpp
// dsu.cpp
#include <iostream>
#include <vector>
#include <numeric>
#include <utility>

struct DSU {
    std::vector<int> parent, rank_;
    int components;
    explicit DSU(int n) : parent(n), rank_(n, 0), components(n) {
        std::iota(parent.begin(), parent.end(), 0);   // parent[i] = i
    }
    int find(int x) { return parent[x] == x ? x : parent[x] = find(parent[x]); }
    bool unite(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;                      // already connected
        if (rank_[a] < rank_[b]) std::swap(a, b);
        parent[b] = a;
        if (rank_[a] == rank_[b]) ++rank_[a];
        --components;
        return true;
    }
    bool connected(int a, int b) { return find(a) == find(b); }
};

int main() {
    DSU dsu(6);
    dsu.unite(0, 1); dsu.unite(1, 2); dsu.unite(3, 4);
    std::cout << std::boolalpha;
    std::cout << "connected(0,2) = " << dsu.connected(0, 2) << '\n';  // true
    std::cout << "connected(0,3) = " << dsu.connected(0, 3) << '\n';  // false
    std::cout << "components = " << dsu.components << '\n';           // 3: {0,1,2}{3,4}{5}
    dsu.unite(2, 3);
    std::cout << "after unite(2,3): connected(0,4) = " << dsu.connected(0, 4) << '\n'; // true
    std::cout << "components = " << dsu.components << '\n';           // 2
    return 0;
}
```

Expected output:

```text
connected(0,2) = true
connected(0,3) = false
components = 3
after unite(2,3): connected(0,4) = true
components = 2
```

### Example 4 — Dijkstra's shortest path (min-heap)

```cpp
// dijkstra.cpp
#include <iostream>
#include <vector>
#include <queue>
#include <climits>

std::vector<long long> dijkstra(int src, const std::vector<std::vector<std::pair<int,int>>>& adj) {
    const long long INF = LLONG_MAX;
    std::vector<long long> dist(adj.size(), INF);
    using P = std::pair<long long,int>;               // (distance, vertex)
    std::priority_queue<P, std::vector<P>, std::greater<P>> pq;
    dist[src] = 0; pq.push({0, src});
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;                    // stale entry, skip
        for (auto [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}

int main() {
    // 5 vertices; edges (u -> v, weight)
    std::vector<std::vector<std::pair<int,int>>> adj(5);
    auto add = [&](int u,int v,int w){ adj[u].push_back({v,w}); adj[v].push_back({u,w}); };
    add(0,1,4); add(0,2,1); add(2,1,2); add(1,3,1); add(2,3,5); add(3,4,3);

    auto dist = dijkstra(0, adj);
    for (int i = 0; i < 5; ++i) std::cout << "dist[" << i << "] = " << dist[i] << '\n';
    return 0;
}
```

Expected output:

```text
dist[0] = 0
dist[1] = 3
dist[2] = 1
dist[3] = 4
dist[4] = 7
```

### Example 5 — Topological sort (Kahn's algorithm) + cycle detection

```cpp
// toposort.cpp
#include <iostream>
#include <vector>
#include <queue>

std::vector<int> topoSort(int V, const std::vector<std::vector<int>>& adj) {
    std::vector<int> indeg(V, 0);
    for (int u = 0; u < V; ++u) for (int v : adj[u]) ++indeg[v];
    std::queue<int> q;
    for (int i = 0; i < V; ++i) if (indeg[i] == 0) q.push(i);
    std::vector<int> order;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int v : adj[u]) if (--indeg[v] == 0) q.push(v);
    }
    return order;   // size < V means a cycle exists
}

int main() {
    // 0->1, 0->2, 1->3, 2->3, 3->4  (a DAG)
    std::vector<std::vector<int>> adj = {{1,2},{3},{3},{4},{}};
    auto order = topoSort(5, adj);
    std::cout << "topo order: ";
    for (int x : order) std::cout << x << ' ';
    std::cout << "\nhas cycle? " << std::boolalpha << (order.size() < 5) << '\n';
    return 0;
}
```

Expected output:

```text
topo order: 0 1 2 3 4 
has cycle? false
```

### Example 6 — Kruskal's MST using Union-Find

```cpp
// kruskal.cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>
#include <tuple>
#include <utility>

struct DSU {
    std::vector<int> p, r;
    explicit DSU(int n): p(n), r(n,0){ std::iota(p.begin(),p.end(),0); }
    int find(int x){ return p[x]==x?x:p[x]=find(p[x]); }
    bool unite(int a,int b){ a=find(a);b=find(b); if(a==b) return false;
        if(r[a]<r[b]) std::swap(a,b); p[b]=a; if(r[a]==r[b])++r[a]; return true; }
};

int mstWeight(int V, std::vector<std::tuple<int,int,int>> edges) {  // (w,u,v)
    std::sort(edges.begin(), edges.end());
    DSU dsu(V);
    int total = 0, used = 0;
    for (auto [w, u, v] : edges) {
        if (dsu.unite(u, v)) { total += w; if (++used == V - 1) break; }
    }
    return total;
}

int main() {
    // edges (weight, u, v)
    std::vector<std::tuple<int,int,int>> edges = {
        {1,0,1},{3,0,2},{2,1,2},{4,2,3},{5,1,3}
    };
    std::cout << "MST weight = " << mstWeight(4, edges) << '\n';  // 1 + 2 + 4 = 7
    return 0;
}
```

Expected output:

```text
MST weight = 7
```

### Example 7 — Number of connected components / islands (DSU on a grid)

```cpp
// num_islands.cpp
#include <iostream>
#include <vector>
#include <numeric>
#include <utility>

struct DSU {
    std::vector<int> p; int comps;
    explicit DSU(int n): p(n), comps(n){ std::iota(p.begin(),p.end(),0); }
    int find(int x){ return p[x]==x?x:p[x]=find(p[x]); }
    void unite(int a,int b){ a=find(a);b=find(b); if(a!=b){ p[b]=a; --comps; } }
};

int numIslands(const std::vector<std::vector<int>>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    DSU dsu(rows * cols);
    int water = 0;
    auto id = [&](int r,int c){ return r*cols + c; };
    for (int r = 0; r < rows; ++r)
        for (int c = 0; c < cols; ++c) {
            if (grid[r][c] == 0) { ++water; continue; }
            if (r+1 < rows && grid[r+1][c]) dsu.unite(id(r,c), id(r+1,c));
            if (c+1 < cols && grid[r][c+1]) dsu.unite(id(r,c), id(r,c+1));
        }
    return dsu.comps - water;   // subtract water cells (each is its own trivial comp)
}

int main() {
    std::vector<std::vector<int>> grid = {
        {1,1,0,0},
        {1,0,0,1},
        {0,0,1,1}
    };
    std::cout << "islands = " << numIslands(grid) << '\n';   // 2
    return 0;
}
```

Expected output:

```text
islands = 2
```

---

## 8. Step-by-Step Walkthrough

**Part A — Trace BFS from 0** on `adj = {0:[1,2], 1:[0,3], 2:[0,3], 3:[1,2,4], 4:[3]}` (Example 1).

Queue and `seen` evolve:
1. push 0, seen{0}. Queue [0].
2. pop 0 → print **0**. Neighbors 1,2 unseen → mark, push. seen{0,1,2}, Queue [1,2].
3. pop 1 → print **1**. Neighbors 0(seen),3(new) → push 3. seen{0,1,2,3}, Queue [2,3].
4. pop 2 → print **2**. Neighbors 0(seen),3(seen). Queue [3].
5. pop 3 → print **3**. Neighbors 1,2(seen),4(new) → push 4. seen{0..4}, Queue [4].
6. pop 4 → print **4**. Queue empty. Done.

Order `0 1 2 3 4`. Because BFS drains one "ring" before the next, the first time we reach a vertex is via a fewest-edges path — that's why BFS gives unweighted shortest distances (dist 4 = 3).

**Part B — Trace DSU** `unite(0,1), unite(1,2), unite(3,4)` then `connected(0,2)` (Example 3), starting `parent=[0,1,2,3,4,5]`, `rank=0`.

1. `unite(0,1)`: find(0)=0, find(1)=1, ranks equal → parent[1]=0, rank[0]=1. parent=[0,0,2,3,4,5].
2. `unite(1,2)`: find(1): parent[1]=0 → root 0. find(2)=2. rank[0]=1 > rank[2]=0 → attach 2 under 0: parent[2]=0. parent=[0,0,0,3,4,5].
3. `unite(3,4)`: parent[4]=3, rank[3]=1. parent=[0,0,0,3,3,5].
4. `connected(0,2)`: find(0)=0, find(2)=0 → **true**. `connected(0,3)`: 0 vs 3 → **false**. components counted down from 6 by 3 unions = **3** ({0,1,2},{3,4},{5}).

**Part C — Path compression in action.** Suppose a chain `1→2→3→4→root 5` formed. Calling `find(1)` recurses to 5, then on the way back sets `parent[1]=parent[2]=parent[3]=5` (each `parent[x]=find(parent[x])`). Now all four point directly at 5, so any future `find` on them is O(1). Combined with union-by-rank keeping trees shallow to begin with, the amortized cost is O(α(n)) — effectively constant.

**Part D — Trace Dijkstra from 0** on Example 4's graph. `dist=[0,∞,∞,∞,∞]`, heap `{(0,0)}`.
1. Pop (0,0). Relax: 1 via 4 → dist[1]=4 push (4,1); 2 via 1 → dist[2]=1 push (1,2).
2. Pop (1,2) — the **closest** unfinalized. Relax from 2: 1 via 1+2=3 < 4 → dist[1]=3 push (3,1); 3 via 1+5=6 → dist[3]=6 push (6,3).
3. Pop (3,1). Relax: 3 via 3+1=4 < 6 → dist[3]=4 push (4,3).
4. Pop (4,3). Relax: 4 via 4+3=7 → dist[4]=7 push (7,4).
5. Pop (4,1) — stale (`4 > dist[1]=3`) → skip. Pop (6,3) — stale → skip. Pop (7,4) — final.

Final `dist=[0,3,1,4,7]`. The "always expand the smallest tentative distance" order, plus skipping stale heap entries, gives correct shortest paths — but only because all weights are non-negative (a finalized vertex can never be improved later).

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy (C++98/03) | Modern (C++11/17/20) |
|--------|-------------------|----------------------|
| Adjacency list | `vector<vector<int> >` (space needed) | `vector<vector<int>>`, `vector<pair<int,int>>` |
| Init parent array | manual loop | `std::iota(parent.begin(), parent.end(), 0)` |
| Dijkstra pair unpack | `p.first`, `p.second` | structured bindings `auto [d,u] = pq.top();` |
| Min-heap | functor `greater<pair<…>>()` | same, or lambda + `decltype` |
| Recursion | free functions | lambdas / member fns; `std::function` (avoid in hot loops) |
| Visited set for non-int labels | `map<T,bool>` | `unordered_map`/`unordered_set` (C++11) |
| Ranges over neighbors | index loop | range-`for` (`for (auto [v,w] : adj[u])`) |

Modern DSU `find` with path compression is a one-liner:

```cpp
int find(int x){ return parent[x]==x ? x : parent[x]=find(parent[x]); }
```

---

## 10. Cross-Language Comparison

| Aspect | C++ | C | Java | Rust | Python |
|--------|-----|---|------|------|--------|
| Graph in stdlib | none (Boost.Graph 3rd-party) | none | none (build with `List`/`Map`) | none (`petgraph` crate) | none (`networkx` 3rd-party) |
| Adjacency list | `vector<vector<int>>` | manual | `List<List<Integer>>` | `Vec<Vec<usize>>` | `list`/`dict` of lists |
| Priority queue (Dijkstra) | `priority_queue` (min via `greater`) | manual heap | `PriorityQueue` | `BinaryHeap<Reverse<…>>` | `heapq` |
| DSU | roll your own | roll your own | roll your own | roll your own / `union-find` crate | roll your own |
| Recursion depth (DFS) | large stack ok; watch overflow | same | default ~10k frames | configurable | **low default (~1000)** → prefer iterative |
| Typical performance | fast | fastest | fast | fast | slow (use iterative + arrays) |

**Notes:** no mainstream standard library ships graphs or DSU — they're built from primitives or pulled from libraries (Boost.Graph in C++, `networkx` in Python, `petgraph` in Rust). Python's shallow default recursion limit makes **iterative** DFS/BFS important there. Everyone implements DSU by hand; it's ~15 lines and identical in spirit across languages.

---

## 11. Compiler Behavior & Memory Implications

- **Adjacency list memory** = O(V + E): a `vector<vector<int>>` has V small vectors, each with its own heap buffer — many small allocations. For huge graphs, a **CSR (compressed sparse row)** layout (two flat arrays: neighbor list + offsets) is far more cache-friendly and is how production graph engines store edges.
- **Adjacency matrix** = O(V²) memory — a `1000×1000` matrix of `int` is ~4 MB; `100k×100k` is impossible (40 GB). Only for small/dense graphs.
- **DSU parent array** = O(n) ints, contiguous → excellent locality; `find` with path compression flattens trees so accesses stay shallow. Union-by-**size** vs **rank** both work; size is slightly easier to reason about and lets you query component sizes.
- **Recursion depth in DFS.** A DFS on a graph shaped like a long chain recurses V deep; for V in the millions this **overflows the stack**. Use an **explicit stack** (iterative DFS) for large/adversarial graphs.
- **Dijkstra heap entries.** The lazy-deletion approach pushes a new entry per relaxation, so the heap can hold O(E) entries; the `if (d > dist[u]) continue;` guard skips stale ones. An **indexed heap** (decrease-key) keeps it O(V) but is more code.
- **`long long` for distances** to avoid overflow when summing many edge weights.

---

## 12. Performance Considerations

- **Default to adjacency lists** (O(V+E)); use a matrix only for dense/small graphs or O(1) edge queries.
- **BFS for unweighted shortest paths** (O(V+E)) — never run Dijkstra when all weights are equal.
- **Dijkstra with a binary heap** is O((V+E) log V); for very dense graphs a simple O(V²) array-based Dijkstra can be faster (no heap overhead).
- **Union-Find with both optimizations** is effectively O(1) per op — use it for any dynamic-connectivity or Kruskal workload; without path compression it degrades toward O(log n) or worse.
- **Prefer iterative DFS/BFS** for large graphs to avoid stack overflow.
- **Use CSR layout** for massive static graphs (cache locality, fewer allocations).
- **Bellman-Ford only when negatives exist**; it's O(V·E), far slower than Dijkstra.
- **Floyd-Warshall (O(V³))** only for small V (≤ ~500) when you need all pairs.
- **Reserve** adjacency-list capacity if degrees are known to cut reallocations.

---

## 13. Common Mistakes

- **Forgetting the visited set** → infinite loops in cyclic graphs (revisiting vertices forever).
- **Marking visited at dequeue instead of enqueue** in BFS → a vertex can be enqueued multiple times (still correct but wasteful, and can break distance logic). Mark when enqueuing.
- **Running Dijkstra with negative edges** → wrong answers. Use Bellman-Ford.
- **Not skipping stale heap entries** in Dijkstra (`if (d > dist[u]) continue;`) → correctness usually holds but wasted work; forgetting the guard with an indexed heap can be a bug.
- **Undirected edge added once** — must push both `adj[u].push_back(v)` **and** `adj[v].push_back(u)`.
- **DSU without path compression / union by rank** → trees degenerate to O(n) chains.
- **Comparing `find(x)` results by variable staleness** — always call `find` fresh; don't cache roots across unions.
- **Directed vs undirected cycle detection confusion** — undirected uses "visited non-parent neighbor"; directed uses "back edge to a vertex on the recursion stack."
- **Topological sort on a graph with a cycle** — detect it (Kahn's: fewer than V vertices output).
- **Integer overflow** in path/MST weights — use `long long`.
- **Stack overflow** from deep recursive DFS on large graphs.

---

## 14. Best Practices & Coding Standards

- **Use adjacency lists** by default; document whether the graph is directed and weighted.
- **Add both directions** for undirected edges; encapsulate edge insertion in a helper.
- **Mark visited on enqueue** (BFS) and guard neighbors before pushing.
- **Implement DSU with path compression + union by rank/size**; track component count and (optionally) sizes.
- **Use `long long` for distances/weights**; initialize with a large sentinel (`LLONG_MAX`), and guard against overflow when relaxing.
- **Prefer iterative DFS** for large or untrusted graphs.
- **Pick the shortest-path algorithm by constraints:** BFS (unweighted), Dijkstra (non-negative), Bellman-Ford (negative), Floyd-Warshall (all-pairs small V).
- **Use structured bindings** and range-`for` for readable neighbor loops.
- For heavy production graph work, consider **Boost.Graph** or a CSR-backed engine rather than ad-hoc structures.

---

## 15. Interview Expectations & Real Industry Usage

**What interviewers probe (SDE-II):**

- "Implement BFS/DFS" and "number of islands / connected components" — the bread-and-butter graph warm-ups.
- "Shortest path" — clarify weighted vs unweighted; BFS vs Dijkstra, and *why*.
- "Detect a cycle" — directed (recursion-stack/color) vs undirected (DSU or parent-aware DFS).
- "Topological sort / course schedule" — Kahn's or DFS; detect impossibility (cycle).
- "Implement Union-Find" and "why is it nearly O(1)?" — path compression + union by rank, inverse Ackermann.
- "Kruskal vs Prim for MST" — DSU-based vs heap-based; trade-offs.
- "Dijkstra with negative edges — what breaks?" — a finalized node can be improved later; use Bellman-Ford.
- "Clone a graph / word ladder / rotting oranges" — BFS/DFS pattern recognition.

**Real industry usage:**

- **Maps & navigation** (Google Maps, Uber): Dijkstra/A\* on road networks (with contraction hierarchies at scale).
- **Social networks** (Meta, LinkedIn): friend graphs, BFS for "degrees of separation," community detection.
- **Build systems & package managers** (Bazel, npm, cargo): topological sort of dependency DAGs; cycle detection.
- **Networking** (routers): shortest-path routing (OSPF uses Dijkstra), spanning trees (STP).
- **Distributed systems / databases:** DSU for connected components in deduplication, clustering, image segmentation, Kruskal for network design.
- **Compilers:** control-flow and dependency graphs, SCCs, scheduling.
- **Recommendation & fraud:** graph traversal and connectivity over entity graphs.

---

## 16. FAQs

**Q: BFS or DFS for shortest path?**
A: **BFS** for **unweighted** graphs (level = distance). DFS does *not* find shortest paths. For weighted non-negative graphs use **Dijkstra**.

**Q: Adjacency list or matrix?**
A: **List** for sparse graphs (O(V+E) space, the usual case). **Matrix** for dense graphs or O(1) edge-existence checks with small V (O(V²) space).

**Q: Why does Dijkstra fail with negative edges?**
A: It finalizes a vertex's distance when popped, assuming no cheaper path can appear later — but a negative edge can create one. Use **Bellman-Ford** (and it detects negative cycles).

**Q: What makes Union-Find nearly O(1)?**
A: **Path compression** flattens trees during `find`, and **union by rank/size** keeps them shallow. Together, m operations cost O(m·α(n)), where α (inverse Ackermann) is ≤ 4 for any real n.

**Q: How do I detect a cycle?**
A: **Undirected:** DFS finds a visited neighbor that isn't the parent, or a DSU `unite` returns "already connected." **Directed:** DFS finds a back edge to a vertex currently on the recursion stack (gray), or Kahn's outputs fewer than V vertices.

**Q: Kruskal vs Prim?**
A: **Kruskal** sorts edges and uses DSU to avoid cycles — great for sparse/edge-list graphs, O(E log E). **Prim** grows from a vertex with a min-heap — good for dense graphs, O(E log V).

**Q: Union by rank vs union by size?**
A: Both keep trees shallow with the same asymptotics. Size also lets you query the number of elements in a component; rank tracks tree height (an upper bound after compression).

**Q: How do I handle non-integer vertices (strings)?**
A: Map labels to indices with an `unordered_map<string,int>` (or use the hash map directly as visited/adjacency), then run the standard integer-based algorithms.

**Q: Recursive or iterative DFS?**
A: Recursive is cleaner; **iterative** (explicit stack) avoids stack overflow on very deep/large graphs — prefer it for big inputs.

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. BFS uses a:
   A) stack B) queue C) heap D) DSU
2. DFS (recursive) uses:
   A) a queue B) the call stack C) a heap D) a matrix
3. Adjacency list space is:
   A) O(V²) B) O(V+E) C) O(E²) D) O(V)
4. Adjacency matrix edge-existence check is:
   A) O(V) B) O(1) C) O(E) D) O(log V)
5. Unweighted shortest path is best found by:
   A) DFS B) BFS C) Dijkstra D) Bellman-Ford
6. Dijkstra requires:
   A) negative weights B) non-negative weights C) a DAG D) unweighted edges
7. Bellman-Ford time is:
   A) O(V+E) B) O(V·E) C) O(E log V) D) O(V³)
8. Floyd-Warshall time is:
   A) O(V²) B) O(V³) C) O(V+E) D) O(E log V)
9. Topological sort applies to:
   A) any graph B) a DAG C) undirected graphs D) weighted only
10. Kahn's algorithm detects a cycle when:
    A) a vertex repeats B) output size < V C) in-degree > 0 D) DSU fails
11. Union-Find near-O(1) comes from:
    A) sorting B) path compression + union by rank C) hashing D) recursion
12. α(n) (inverse Ackermann) is:
    A) O(log n) B) ≤ 4 for all practical n C) O(n) D) O(√n)
13. Kruskal's MST uses:
    A) a heap only B) Union-Find C) a matrix D) BFS
14. Prim's MST uses:
    A) DSU B) a min-heap / frontier C) DFS D) topological sort
15. A tree with V vertices has how many edges:
    A) V B) V−1 C) V+1 D) 2V
16. Detecting a cycle in a directed graph via DFS looks for:
    A) any visited node B) a back edge to a node on the recursion stack C) a leaf D) in-degree 0
17. Which finds all-pairs shortest paths?
    A) BFS B) Dijkstra once C) Floyd-Warshall D) DFS
18. For undirected edges you must add:
    A) one direction B) both directions C) a weight D) a self-loop
19. Marking visited in BFS should happen at:
    A) dequeue B) enqueue C) the end D) never
20. Dijkstra's heap holds:
    A) (vertex) B) (distance, vertex) C) (edge) D) (weight only)

### 17.2 Output Prediction (10)

Graph `adj = {0:[1,2],1:[0,3],2:[0,3],3:[1,2,4],4:[3]}` unless noted.

1. BFS order from 0 → ?
2. BFS distance 0→4 → ?
3. DSU: `unite(0,1),unite(2,3)`; `connected(0,3)` → ?
4. DSU (6 elems): after `unite(0,1),unite(1,2),unite(3,4)`, components → ?
5. Topo of `0→1,0→2,1→3,2→3,3→4` → ?
6. Dijkstra from Example 4: `dist[4]` → ?
7. Kruskal on edges {(1,0,1),(2,1,2),(3,0,2),(4,2,3)} for V=4 → MST weight?
8. `lowbit`-style: how many edges in a tree with 7 vertices? → ?
9. Number of islands in `[[1,0],[0,1]]` → ?
10. Is `0→1→2→0` (directed) a DAG? → ?

### 17.3 Debugging (10)

1. BFS never terminates on a cyclic graph. Cause & fix?
2. Undirected graph: path from A to B not found though they're connected. Cause?
3. Dijkstra returns wrong distances on a graph with a −3 edge. Fix?
4. DSU `find` is O(n) per call on a long chain. Fix?
5. Recursive DFS stack-overflows on a 10⁶-vertex path graph. Fix?
6. Topological sort outputs 3 of 5 vertices. What does that mean?
7. Dijkstra's heap grows huge and revisits finalized nodes. Missing guard?
8. MST weight overflows `int`. Fix?
9. `connected(a,b)` sometimes wrong after unions because roots were cached. Fix?
10. Grid island count is too high; you didn't handle water cells. Fix?

### 17.4 Coding (10)

1. Build an adjacency list from an edge list (directed and undirected variants).
2. Iterative DFS using an explicit stack.
3. Count connected components with BFS/DFS.
4. Detect a cycle in an undirected graph (DSU or DFS).
5. Detect a cycle in a directed graph (DFS with colors).
6. Topological sort with DFS (finish-order reversal).
7. Dijkstra returning distances and reconstructing the path via a parent array.
8. Implement DSU with union by size and a `componentSize(x)` query.
9. Kruskal's MST returning the chosen edges.
10. Bipartite check via BFS 2-coloring.

### 17.5 Advanced Coding (5)

1. Implement **Bellman-Ford** with negative-cycle detection.
2. Implement **Floyd-Warshall** all-pairs shortest paths.
3. Implement **Tarjan's / Kosaraju's** strongly connected components.
4. Implement **Prim's MST** with a min-heap.
5. Implement **DSU with rollback** (union by rank without path compression, plus an undo stack) to support offline dynamic connectivity.

### 17.6 Scenario-Based & Company Questions

1. **(Google/Maps-style)** "Shortest driving time across a road network with millions of nodes; weights are travel times. Which algorithm and optimizations?" *(Dijkstra/A\*; contraction hierarchies, bidirectional search.)*
2. **(Meta-style)** "Degrees of separation between two users in a billion-edge social graph." *(Bidirectional BFS.)*
3. **(Amazon/Build-style)** "Detect whether a set of package dependencies can be installed (no cycles) and give an install order." *(Topological sort / cycle detection.)*
4. **(Infra-style)** "Given a stream of 'a is friends with b' events, answer 'are x and y connected?' online." *(Union-Find.)*
5. **(Networking-style)** "Design a minimum-cost network connecting all data centers." *(MST — Kruskal with DSU or Prim.)*

### 17.7 Answer Key

**MCQ:** 1‑B, 2‑B, 3‑B, 4‑B, 5‑B, 6‑B, 7‑B, 8‑B, 9‑B, 10‑B, 11‑B, 12‑B, 13‑B, 14‑B, 15‑B, 16‑B, 17‑C, 18‑B, 19‑B, 20‑B.

**Output Prediction:**
1. `0 1 2 3 4`.
2. `3`.
3. `false` (0's set {0,1}, 3's set {2,3}).
4. `3` ({0,1,2},{3,4},{5}).
5. `0 1 2 3 4`.
6. `7`.
7. `1+2+4 = 7`.
8. `6` (V−1).
9. `2`.
10. **No** — it has a directed cycle, so it's not a DAG.

**Debugging:**
1. No visited set → revisits nodes forever. Track and skip visited vertices.
2. Undirected edge added only one way; push both `adj[u]→v` and `adj[v]→u`.
3. Dijkstra can't handle negatives; use Bellman-Ford.
4. Add **path compression** (and union by rank) to `find`.
5. Convert to **iterative DFS** with an explicit stack (or increase stack size).
6. A **cycle** exists; only vertices reachable before the cycle got in-degree 0.
7. Add `if (d > dist[u]) continue;` to skip stale heap entries.
8. Use `long long` for the accumulated weight.
9. Don't cache roots across `unite`; always call `find` fresh.
10. Water cells count as their own trivial components — subtract them (or don't create sets for water).

**Coding (reference sketches):**
1. For each `{u,v}`: `adj[u].push_back(v)`; add `adj[v].push_back(u)` too if undirected.
2.
```cpp
void dfsIter(int s, vector<vector<int>>& adj){ vector<bool> seen(adj.size(),false);
  stack<int> st; st.push(s);
  while(!st.empty()){ int u=st.top(); st.pop(); if(seen[u])continue; seen[u]=true; /*visit*/
    for(int v:adj[u]) if(!seen[v]) st.push(v);} }
```
3. Loop over vertices; each unvisited start increments a counter and BFS/DFS-marks its component.
4. DSU: for each undirected edge, if `unite(u,v)` returns false, a cycle exists. (Or DFS with parent tracking.)
5. Colors WHITE/GRAY/BLACK: on DFS, mark GRAY; if you reach a GRAY neighbor → cycle; mark BLACK on finish.
6. DFS, push to a list on finish, reverse the list.
7. Dijkstra as Example 4 but store `parent[v]=u` on relaxation; reconstruct by walking parents from `t`.
8. DSU with `size[]`; on `unite`, attach smaller under larger and add sizes; `componentSize(x)=size[find(x)]`.
9. Kruskal (Example 6) but collect `{u,v}` when `unite` succeeds.
10. BFS assign color 0/1 alternating; if a neighbor has the same color → not bipartite.

**Advanced (sketches):**
1. Bellman-Ford: relax all E edges V−1 times; one more pass that still relaxes ⇒ negative cycle.
2. Floyd-Warshall: `for k: for i: for j: dist[i][j]=min(dist[i][j], dist[i][k]+dist[k][j])`.
3. Kosaraju: DFS finish order, transpose the graph, DFS in reverse finish order → each tree is an SCC. Tarjan: single DFS with low-link values and a stack.
4. Prim: min-heap of (weight, vertex); pop the cheapest frontier edge, add its vertex, push its edges; skip already-in-tree vertices.
5. DSU rollback: union by rank only (no compression); record each `(child, oldParent, oldRank)` on a stack; `undo()` pops and restores. Enables offline queries / divide-and-conquer on time.

---

## 18. Memory Tricks

- **"BFS Breadth = queue = rings = shortest unweighted path."**
- **"DFS Depth = stack/recursion = go deep, backtrack."**
- **"List for sparse, Matrix for dense."**
- **"Dijkstra needs non-negative; negatives → Bellman-Ford; all-pairs → Floyd-Warshall."**
- **"Topo sort = DAG only; Kahn's leftover ⇒ cycle."**
- **"DSU = find + union; compress the path, unite by rank ⇒ ~O(1) (α)."**
- **"Kruskal sorts edges + DSU; Prim grows with a heap."**
- **"Undirected edge? Add it twice."**
- **"Tree = V−1 edges, connected, acyclic."**

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** A graph models entities (vertices) and relationships (edges), directed or undirected, weighted or not. Store it as an **adjacency list** (O(V+E), the default for sparse graphs) or an **adjacency matrix** (O(V²), O(1) edge lookup, for dense/small graphs). **BFS** (queue) explores level by level and gives fewest-edge shortest paths in unweighted graphs; **DFS** (stack/recursion) goes deep and underlies cycle detection, topological sort, and component/structure analysis — both O(V+E). For weighted shortest paths, **Dijkstra** with a min-heap is O((V+E) log V) but requires **non-negative** weights; **Bellman-Ford** (O(V·E)) handles negatives and detects negative cycles; **Floyd-Warshall** (O(V³)) does all pairs for small V. **Topological sort** (DFS or Kahn's) orders a DAG's vertices consistent with dependencies and detects cycles. **Union-Find / DSU** is the specialized structure for **dynamic connectivity**: a parent-array forest with **path compression** and **union by rank/size** giving effectively O(1) amortized (inverse-Ackermann) `find`/`union`; it powers connected-components, undirected cycle detection, and **Kruskal's MST** (while **Prim's** grows an MST with a heap). Choose the algorithm by the graph's properties — weighted or not, negative or not, one source or all pairs, static or dynamic connectivity.

**Pointer-based recap:**
- → **Graph** = vertices + edges (directed/undirected, weighted/unweighted).
- → **Adjacency list** O(V+E) (sparse, default); **matrix** O(V²) (dense, O(1) edge check).
- → **BFS** = queue, level order, **unweighted shortest path**; **DFS** = stack/recursion, structure/cycles/topo.
- → **Traversal / components / topo** = O(V+E).
- → **Dijkstra** = min-heap, non-negative weights, O((V+E) log V); skip stale heap entries.
- → **Bellman-Ford** = negatives + neg-cycle detection, O(V·E); **Floyd-Warshall** = all-pairs O(V³).
- → **Topological sort** = DAG order (DFS/Kahn); leftover vertices ⇒ **cycle**.
- → **Union-Find** = parent-array forest; **path compression + union by rank/size** ⇒ O(α(n)) ≈ O(1).
- → **DSU uses:** connectivity, undirected cycle detection, **Kruskal MST**; **Prim** = heap-based MST.
- → Add **both directions** for undirected edges; use **`long long`** for weights; **iterative DFS** for huge graphs.

---

## 20. Revision Notes + Cheat Sheet

```text
┌───────────────────── GRAPHS & UNION-FIND CHEAT SHEET ─────────────────────┐
│ REPRESENT: adjacency LIST O(V+E) (sparse) | MATRIX O(V^2) (dense, O(1) edge)│
│ TRAVERSE:  BFS = queue (level order, UNWEIGHTED shortest path)              │
│            DFS = stack/recursion (cycles, topo sort, components)            │
│            both O(V+E); mark visited on ENQUEUE (BFS)                       │
│                                                                            │
│ SHORTEST PATH:                                                             │
│   unweighted        → BFS                O(V+E)                            │
│   weights ≥ 0       → DIJKSTRA (min-heap) O((V+E) log V)                   │
│       skip stale: if (d > dist[u]) continue;                              │
│   negative edges    → BELLMAN-FORD       O(V·E) (+neg-cycle detect)        │
│   all pairs         → FLOYD-WARSHALL     O(V^3)                            │
│ TOPOLOGICAL SORT (DAG): DFS finish-reverse OR Kahn's (in-degree 0 queue)   │
│       Kahn's outputs < V vertices ⇒ CYCLE                                  │
│                                                                            │
│ UNION-FIND (DSU): parent[] forest                                          │
│   find(x): parent[x]==x ? x : parent[x]=find(parent[x])  (path compression)│
│   unite(a,b): attach smaller/shorter under larger (union by rank/size)     │
│   → O(α(n)) ≈ O(1) amortized (α = inverse Ackermann ≤ 4)                    │
│   USES: dynamic connectivity, undirected cycle, KRUSKAL MST                │
│ MST: Kruskal (sort edges + DSU) O(E log E) | Prim (min-heap) O(E log V)     │
│ GOTCHAS: undirected → add edge BOTH ways; long long weights;               │
│          Dijkstra needs ≥0 weights; iterative DFS for huge graphs          │
└────────────────────────────────────────────────────────────────────────────┘
```

**One-line exam answers:**
- *BFS* = queue, unweighted shortest path; *DFS* = stack, cycles/topo.
- *Dijkstra* = non-negative weights, min-heap, O((V+E) log V).
- *Negatives* → Bellman-Ford; *all-pairs* → Floyd-Warshall.
- *Topo sort* = DAG only; leftover ⇒ cycle.
- *Union-Find* = path compression + union by rank ⇒ O(α(n)).
- *Kruskal* = edges + DSU; *Prim* = heap.
- *Undirected edge* = add both directions.

---

*End of Chapter 52. Next: [Chapter 53 — LRU / LFU Cache](ch53-lru-lfu-cache.md).*
