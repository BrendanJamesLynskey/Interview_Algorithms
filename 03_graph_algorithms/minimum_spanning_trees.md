# Minimum Spanning Trees

> Kruskal, Prim, cut property, union-find

---

### Q1. What is a minimum spanning tree (MST)?

**Answer:**

A minimum spanning tree of a connected, weighted, undirected graph is a subset of edges that:

1. Connects all vertices (spanning).
2. Forms a tree (no cycles, exactly V - 1 edges).
3. Has the minimum possible total edge weight.

An MST always exists for connected graphs and is unique if all edge weights are distinct.

---

### Q2. State the cut property and explain its significance.

**Answer:**

**Cut property**: For any cut (partition of vertices into two non-empty sets S and V - S), the minimum-weight edge crossing the cut is in every MST (assuming unique edge weights).

This is the foundation of both Kruskal's and Prim's algorithms:
- **Prim** repeatedly adds the minimum-weight edge crossing the cut between the tree and non-tree vertices.
- **Kruskal** processes edges in weight order; an edge is added if it crosses a cut (i.e., its endpoints are in different components).

---

### Q3. What is the cycle property of MSTs?

**Answer:**

**Cycle property**: For any cycle in the graph, the maximum-weight edge in the cycle is **not** in any MST (assuming unique edge weights).

Proof: If the maximum edge e were in an MST, removing e splits the tree into two components. Another edge in the cycle connects these components with less weight, contradicting minimality.

---

### Q4. Implement Kruskal's algorithm.

**Answer:**

```python
def kruskal(vertices, edges):
    """edges = [(weight, u, v), ...], returns MST edges and total weight."""
    edges.sort()  # sort by weight
    uf = UnionFind(vertices)
    mst = []
    total_weight = 0

    for weight, u, v in edges:
        if uf.find(u) != uf.find(v):
            uf.union(u, v)
            mst.append((u, v, weight))
            total_weight += weight
            if len(mst) == len(vertices) - 1:
                break

    return mst, total_weight
```

Time: O(E log E) for sorting + O(E · α(V)) for union-find operations ≈ **O(E log E)**.

---

### Q5. Implement the Union-Find (Disjoint Set Union) data structure.

**Answer:**

```python
class UnionFind:
    def __init__(self, elements):
        self.parent = {x: x for x in elements}
        self.rank = {x: 0 for x in elements}

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False
        # Union by rank
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        return True
```

With **path compression** and **union by rank**, both `find` and `union` run in **O(α(n))** amortised time, where α is the inverse Ackermann function (effectively constant, ≤ 4 for all practical inputs).

---

### Q6. Implement Prim's algorithm.

**Answer:**

```python
import heapq

def prim(graph, start):
    """graph[u] = [(v, weight), ...], returns MST edges and total weight."""
    visited = {start}
    edges = [(weight, start, v) for v, weight in graph[start]]
    heapq.heapify(edges)
    mst = []
    total_weight = 0

    while edges and len(visited) < len(graph):
        weight, u, v = heapq.heappop(edges)
        if v in visited:
            continue
        visited.add(v)
        mst.append((u, v, weight))
        total_weight += weight
        for neighbour, w in graph[v]:
            if neighbour not in visited:
                heapq.heappush(edges, (w, v, neighbour))

    return mst, total_weight
```

Time: O((V + E) log V) with a binary heap. O(V² + E) with an array (better for dense graphs).

---

### Q7. When should you use Kruskal vs Prim?

**Answer:**

| Factor | Kruskal | Prim |
|--------|---------|------|
| Graph type | Sparse (E ≈ V) | Dense (E ≈ V²) |
| Time | O(E log E) | O((V+E) log V) or O(V²) |
| Data structure | Union-Find | Priority queue |
| Edge list | Needs all edges upfront | Works with adjacency list |
| Disconnected graph | Finds MSF (minimum spanning forest) | Must start from each component |

For sparse graphs, Kruskal is typically preferred. For dense graphs, Prim with an array is O(V²).

---

### Q8. What is a minimum spanning forest?

**Answer:**

For a disconnected graph, there is no spanning tree. Instead, we find a **minimum spanning forest**: a minimum spanning tree for each connected component.

Kruskal's algorithm naturally produces a minimum spanning forest — it simply terminates with fewer than V - 1 edges if the graph is disconnected.

---

### Q9. Prove that Kruskal's algorithm is correct.

**Answer:**

**Proof by the cut property:**

At each step, Kruskal considers the minimum-weight edge that has not been processed. If the edge connects two different components, it crosses the cut between those components. By the cut property, this edge must be in the MST (it is the lightest edge crossing that cut at this point).

If the edge connects vertices in the same component, adding it would create a cycle, so it is correctly rejected.

Since we always add edges required by the cut property, the result is an MST.

---

### Q10. What is the time complexity of building a Union-Find with n elements and performing m operations?

**Answer:**

- **Initialisation**: O(n).
- **m operations** (find + union): O(m · α(n)) with path compression and union by rank.

α(n) is the inverse Ackermann function:
- α(1) = 0
- α(2^(2^(2^65536))) = 4

For all practical purposes, α(n) ≤ 4, so the amortised cost per operation is effectively O(1).

---

### Q11. What are the optimisations for Union-Find?

**Answer:**

1. **Path compression** (in `find`): Make every node on the path point directly to the root. Flattens the tree.

2. **Union by rank**: Attach the shorter tree under the root of the taller tree. Keeps trees balanced.

3. **Union by size**: Alternative to union by rank — attach the smaller tree under the larger one.

Without optimisations: O(n) per operation.
With only path compression: O(log n) amortised.
With both: O(α(n)) amortised.

---

### Q12. How do you find the second-best MST?

**Answer:**

1. Find the MST.
2. For each non-MST edge (u, v), find the maximum-weight edge on the MST path from u to v.
3. The second-best MST is obtained by swapping the non-MST edge with the maximum MST-path edge that gives the smallest increase.

Time: O(V² + E) with preprocessing of maximum path edges using DFS/LCA.

---

### Q13. How do you check if an MST is unique?

**Answer:**

An MST is unique if and only if for every non-MST edge (u, v) with weight w, the maximum-weight edge on the MST path from u to v has weight **strictly less** than w.

If any non-MST edge has the same weight as the maximum path edge it would replace, there exists an alternative MST.

Alternatively, an MST is unique if all edge weights are distinct (sufficient but not necessary condition).

---

### Q14. What is Boruvka's algorithm?

**Answer:**

Boruvka's algorithm (1926, the oldest MST algorithm):

1. Start with each vertex as its own component.
2. For each component, find the minimum-weight edge leaving it.
3. Add all such edges (handling duplicates).
4. Repeat until only one component remains.

```python
def boruvka(vertices, edges):
    uf = UnionFind(vertices)
    mst_weight = 0
    num_components = len(vertices)

    while num_components > 1:
        cheapest = {}  # component -> (weight, u, v)
        for w, u, v in edges:
            cu, cv = uf.find(u), uf.find(v)
            if cu == cv:
                continue
            if cu not in cheapest or w < cheapest[cu][0]:
                cheapest[cu] = (w, u, v)
            if cv not in cheapest or w < cheapest[cv][0]:
                cheapest[cv] = (w, u, v)

        for w, u, v in cheapest.values():
            if uf.find(u) != uf.find(v):
                uf.union(u, v)
                mst_weight += w
                num_components -= 1

    return mst_weight
```

Time: O(E log V) — each iteration halves the number of components. Parallelises well.

---

### Q15. Implement a function to verify whether a given set of edges forms an MST.

**Answer:**

```python
def is_mst(vertices, all_edges, mst_edges):
    # Check 1: Exactly V-1 edges
    if len(mst_edges) != len(vertices) - 1:
        return False

    # Check 2: All vertices connected (forms a spanning tree)
    adj = {v: [] for v in vertices}
    mst_set = set()
    mst_weight = 0
    for u, v, w in mst_edges:
        adj[u].append(v)
        adj[v].append(u)
        mst_set.add((min(u, v), max(u, v)))
        mst_weight += w

    visited = set()
    stack = [vertices[0]]
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        for neighbour in adj[node]:
            stack.append(neighbour)
    if len(visited) != len(vertices):
        return False

    # Check 3: Cut property — no non-MST edge has weight less than
    # the max edge on the MST path between its endpoints
    # (simplified: just compare weights using Kruskal)
    actual_mst_weight = kruskal(vertices, [(w, u, v) for u, v, w in all_edges])[1]
    return mst_weight == actual_mst_weight
```

---

### Q16. What are some applications of MSTs?

**Answer:**

1. **Network design**: Minimum-cost wiring, pipelines, roads.
2. **Approximation algorithms**: 2-approximation for TSP on metric spaces.
3. **Clustering**: Remove the k-1 heaviest MST edges to get k clusters (single-linkage clustering).
4. **Image segmentation**: Pixels as vertices, edge weights as colour differences.
5. **Taxonomy**: Phylogenetic trees in biology.
6. **Maze generation**: Random MST on a grid produces a random maze.

---

### Q17. How do you find the MST of a graph that changes dynamically?

**Answer:**

**Edge insertion**: Add the edge. If it creates a cycle, remove the heaviest edge in the cycle (maintaining the MST).

**Edge deletion**: If the deleted edge is not in the MST, no change. If it is, the MST splits into two components. Find the minimum-weight edge connecting them.

Efficient data structures (link-cut trees) support both operations in O(log n) time.

---

### Q18. What is the relationship between MST and shortest path trees?

**Answer:**

They are different structures:

- **MST** minimises the **total weight** of all edges.
- **Shortest path tree** (from Dijkstra) minimises the **path weight** from the source to each vertex.

Example:
```
  A ---1--- B
  |         |
  3         1
  |         |
  C ---1--- D
```
MST: {A-B, B-D, C-D} weight 3.
Shortest path tree from A: {A-B, A-C, B-D} weight 5.

---

### Q19. Implement union-find with path halving instead of path compression.

**Answer:**

Path halving makes each node point to its grandparent during `find`. Same asymptotic complexity, simpler to implement iteratively.

```python
class UnionFindHalving:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]  # path halving
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        return True
```

---

### Q20. What is the maximum weight edge in the MST path between two vertices (minimax path)?

**Answer:**

The MST has a special property: the path between any two vertices u, v in the MST is the **minimax path** — the path that minimises the maximum edge weight.

This is useful for:
- Network reliability (the "widest" path if we maximise instead).
- Bottleneck shortest paths.

To find it: preprocess the MST to answer LCA (Lowest Common Ancestor) queries with maximum edge weight in O(log V) per query.

---

### Q21. How does the MST relate to the travelling salesman problem (TSP)?

**Answer:**

For metric TSP (triangle inequality holds):

1. Find the MST (cost = W).
2. Double every edge to get an Eulerian circuit (cost = 2W).
3. Shortcut repeated vertices to get a Hamiltonian cycle.

This gives a **2-approximation**: the tour cost ≤ 2 * OPT.

**Christofides' algorithm** improves this to 1.5-approximation by adding a minimum-weight perfect matching on odd-degree MST vertices instead of doubling edges.

---

### Q22. Implement Kruskal's algorithm for a grid graph.

**Answer:**

```python
import random

def random_maze(rows, cols):
    """Generate a random maze using MST on a grid."""
    edges = []
    for r in range(rows):
        for c in range(cols):
            if c + 1 < cols:
                edges.append((random.random(), (r, c), (r, c + 1)))
            if r + 1 < rows:
                edges.append((random.random(), (r, c), (r + 1, c)))

    edges.sort()
    vertices = [(r, c) for r in range(rows) for c in range(cols)]
    uf = UnionFind(vertices)
    walls_removed = []

    for w, u, v in edges:
        if uf.find(u) != uf.find(v):
            uf.union(u, v)
            walls_removed.append((u, v))

    return walls_removed
```

---

### Q23. What is the weighted quick-union optimisation?

**Answer:**

Weighted quick-union (union by size) ensures that the smaller tree is always merged into the larger tree. This guarantees tree height ≤ log₂ n.

```python
class WeightedQuickUnion:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        while self.parent[x] != x:
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return
        if self.size[rx] < self.size[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        self.size[rx] += self.size[ry]
```

Without path compression: O(log n) per operation. With path compression: O(α(n)).

---

### Q24. How do you find the MST when some edges must be included?

**Answer:**

**Constrained MST** (some edges are mandatory):

1. Contract all mandatory edges (merge their endpoints).
2. Find the MST of the contracted graph.
3. Expand the contracted vertices and include the mandatory edges.

If mandatory edges form a cycle, no spanning tree exists with all of them.

---

### Q25. Compare the three MST algorithms.

**Answer:**

| Feature | Kruskal | Prim | Boruvka |
|---------|---------|------|---------|
| Strategy | Global (sort all edges) | Local (grow one tree) | Parallel (grow all components) |
| Time | O(E log E) | O((V+E) log V) | O(E log V) |
| Best for | Sparse graphs | Dense graphs | Parallel computing |
| Data structure | Union-Find | Priority queue | Union-Find |
| Handles disconnected | Yes (MSF) | No (one component) | Yes (MSF) |
| Implementation | Simple | Moderate | Moderate |

All three produce correct MSTs. In practice, Kruskal is most commonly used for its simplicity.
