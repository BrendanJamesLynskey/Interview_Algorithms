# Shortest Paths

> Dijkstra, Bellman-Ford, Floyd-Warshall, A*

---

### Q1. What is the single-source shortest path problem?

**Answer:**

Given a weighted graph and a source vertex, find the shortest path (minimum total weight) from the source to every other vertex.

Key algorithms:
- **Dijkstra**: Non-negative weights, O((V + E) log V) with a min-heap.
- **Bellman-Ford**: Handles negative weights, O(VE).
- **BFS**: Unweighted graphs, O(V + E).
- **DAG relaxation**: DAGs only, O(V + E).

---

### Q2. Implement Dijkstra's algorithm.

**Answer:**

```python
import heapq

def dijkstra(graph, start):
    """graph[u] = [(v, weight), ...]"""
    dist = {start: 0}
    heap = [(0, start)]
    parent = {start: None}

    while heap:
        d, u = heapq.heappop(heap)
        if d > dist.get(u, float('inf')):
            continue  # stale entry
        for v, weight in graph.get(u, []):
            new_dist = d + weight
            if new_dist < dist.get(v, float('inf')):
                dist[v] = new_dist
                parent[v] = u
                heapq.heappush(heap, (new_dist, v))

    return dist, parent
```

Time: O((V + E) log V) with a binary heap. O(V² + E) with a simple array (better for dense graphs).

---

### Q3. Why does Dijkstra's algorithm fail with negative edge weights?

**Answer:**

Dijkstra is a **greedy** algorithm: once a vertex is finalized (popped from the priority queue), its distance is never updated. With negative edges, a later path through a negative edge might yield a shorter distance to an already-finalized vertex.

Example:
```
A --1--> B --(-3)--> C
A --2--> C
```
Dijkstra finalizes C with distance 2 (via A→C), but the actual shortest path is A→B→C with distance 1 + (-3) = -2.

---

### Q4. Implement Bellman-Ford algorithm.

**Answer:**

```python
def bellman_ford(vertices, edges, start):
    """edges = [(u, v, weight), ...]"""
    dist = {v: float('inf') for v in vertices}
    dist[start] = 0
    parent = {v: None for v in vertices}

    # Relax all edges V-1 times
    for _ in range(len(vertices) - 1):
        for u, v, w in edges:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u

    # Check for negative cycles
    for u, v, w in edges:
        if dist[u] + w < dist[v]:
            raise ValueError("Graph contains a negative-weight cycle")

    return dist, parent
```

Time: O(VE). Space: O(V).

Bellman-Ford can detect **negative-weight cycles** (the V-th relaxation pass finds further improvements).

---

### Q5. Implement Floyd-Warshall algorithm.

**Answer:**

Floyd-Warshall solves the **all-pairs shortest path** problem.

```python
def floyd_warshall(n, edges):
    """n vertices numbered 0..n-1, edges = [(u, v, w), ...]"""
    dist = [[float('inf')] * n for _ in range(n)]
    nxt = [[None] * n for _ in range(n)]

    for i in range(n):
        dist[i][i] = 0

    for u, v, w in edges:
        dist[u][v] = w
        nxt[u][v] = v

    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]
                    nxt[i][j] = nxt[i][k]

    return dist, nxt

def reconstruct_path(nxt, u, v):
    if nxt[u][v] is None:
        return None
    path = [u]
    while u != v:
        u = nxt[u][v]
        path.append(u)
    return path
```

Time: O(V³). Space: O(V²).

---

### Q6. When should you use each shortest path algorithm?

**Answer:**

| Algorithm | Graph type | Weights | Time | Use case |
|-----------|-----------|---------|------|----------|
| BFS | Any | Unweighted | O(V + E) | Unweighted shortest path |
| Dijkstra | Any | Non-negative | O((V+E) log V) | Single-source, non-negative |
| Bellman-Ford | Any | Any | O(VE) | Negative weights, cycle detection |
| Floyd-Warshall | Any | Any | O(V³) | All-pairs |
| DAG relaxation | DAG | Any | O(V + E) | DAGs |
| 0-1 BFS | Any | {0, 1} | O(V + E) | Binary weights |

---

### Q7. Explain the A* algorithm.

**Answer:**

A* is an informed search algorithm that uses a **heuristic** h(n) to guide the search towards the goal. It maintains:

- g(n): Cost from start to n.
- h(n): Estimated cost from n to goal (heuristic).
- f(n) = g(n) + h(n): Estimated total cost through n.

```python
import heapq

def a_star(graph, start, goal, heuristic):
    """graph[u] = [(v, cost), ...], heuristic(node) -> estimated cost to goal"""
    open_set = [(heuristic(start), 0, start)]  # (f, g, node)
    g_score = {start: 0}
    parent = {start: None}

    while open_set:
        f, g, current = heapq.heappop(open_set)
        if current == goal:
            path = []
            while current is not None:
                path.append(current)
                current = parent[current]
            return path[::-1], g

        if g > g_score.get(current, float('inf')):
            continue

        for neighbour, cost in graph.get(current, []):
            new_g = g + cost
            if new_g < g_score.get(neighbour, float('inf')):
                g_score[neighbour] = new_g
                parent[neighbour] = current
                f = new_g + heuristic(neighbour)
                heapq.heappush(open_set, (f, new_g, neighbour))

    return None, float('inf')
```

A* is optimal when the heuristic is **admissible** (never overestimates) and **consistent** (satisfies the triangle inequality).

---

### Q8. What makes a heuristic admissible? What makes it consistent?

**Answer:**

**Admissible**: h(n) ≤ actual cost from n to goal for all n. Guarantees A* finds the optimal solution.

**Consistent (monotone)**: h(n) ≤ cost(n, n') + h(n') for every edge (n, n'). This is a stronger condition that ensures A* never needs to re-open closed nodes.

Every consistent heuristic is admissible, but not vice versa.

Common heuristics for grid pathfinding:
- **Manhattan distance**: |x₁ - x₂| + |y₁ - y₂| (4-directional movement).
- **Euclidean distance**: √((x₁-x₂)² + (y₁-y₂)²) (any direction).
- **Chebyshev distance**: max(|x₁-x₂|, |y₁-y₂|) (8-directional movement).

---

### Q9. Explain the concept of edge relaxation.

**Answer:**

Relaxation is the fundamental operation in shortest path algorithms. For an edge (u, v) with weight w:

```
if dist[u] + w < dist[v]:
    dist[v] = dist[u] + w
    parent[v] = u
```

It checks whether going through u provides a shorter path to v than the current best known path. If so, it updates the distance.

- Dijkstra relaxes edges of the closest unfinalized vertex.
- Bellman-Ford relaxes all edges V-1 times.
- Floyd-Warshall relaxes all pairs through each intermediate vertex.

---

### Q10. Find the shortest path in a weighted DAG.

**Answer:**

Process vertices in **topological order** and relax edges. Handles negative weights.

```python
def shortest_path_dag(graph, vertices, start):
    topo_order = topological_sort(graph, vertices)
    dist = {v: float('inf') for v in vertices}
    dist[start] = 0

    for u in topo_order:
        if dist[u] == float('inf'):
            continue
        for v, w in graph.get(u, []):
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w

    return dist
```

Time: O(V + E). This is the fastest shortest path algorithm for DAGs.

---

### Q11. What is the difference between shortest path and minimum spanning tree?

**Answer:**

| Aspect | Shortest Path | MST |
|--------|--------------|-----|
| Goal | Minimise path weight from source to each vertex | Minimise total edge weight connecting all vertices |
| Output | Paths (may share no edges) | A tree (V-1 edges) |
| Works on | Directed or undirected | Undirected |
| Algorithm | Dijkstra, Bellman-Ford | Kruskal, Prim |

An MST does **not** necessarily contain shortest paths between pairs of vertices.

---

### Q12. How do you find the shortest path in a graph with constraints (e.g., at most k stops)?

**Answer:**

Use a modified BFS/Dijkstra that tracks extra state. For "at most k edges" (like cheapest flights with k stops):

```python
def cheapest_flights(n, flights, src, dst, k):
    """Find cheapest path from src to dst with at most k stops."""
    dist = [float('inf')] * n
    dist[src] = 0
    for _ in range(k + 1):
        new_dist = dist[:]
        for u, v, w in flights:
            if dist[u] + w < new_dist[v]:
                new_dist[v] = dist[u] + w
        dist = new_dist
    return dist[dst] if dist[dst] != float('inf') else -1
```

This is a modified Bellman-Ford with exactly k+1 relaxation rounds.

---

### Q13. How does bidirectional Dijkstra work?

**Answer:**

Run Dijkstra simultaneously from both the source and the target. Alternate between expanding the frontier of each search. When the two frontiers meet, we have a candidate shortest path.

The algorithm terminates when the sum of the minimum distances in both priority queues exceeds the best path found so far.

**Speedup**: In practice, bidirectional search explores roughly √(nodes explored by unidirectional search), giving a ~2x speedup in road networks.

---

### Q14. What is the SPFA (Shortest Path Faster Algorithm)?

**Answer:**

SPFA is an optimisation of Bellman-Ford using a queue. Instead of relaxing all edges in each pass, only relax edges from vertices whose distances changed.

```python
from collections import deque

def spfa(graph, start, n):
    dist = [float('inf')] * n
    dist[start] = 0
    in_queue = [False] * n
    queue = deque([start])
    in_queue[start] = True

    while queue:
        u = queue.popleft()
        in_queue[u] = False
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                if not in_queue[v]:
                    queue.append(v)
                    in_queue[v] = True

    return dist
```

Average case: O(E). Worst case: O(VE) (same as Bellman-Ford). Can detect negative cycles by counting relaxations per vertex.

---

### Q15. Shortest path on a grid (BFS approach).

**Answer:**

```python
from collections import deque

def shortest_path_grid(grid, start, end):
    rows, cols = len(grid), len(grid[0])
    visited = set()
    visited.add(start)
    queue = deque([(start, 0)])
    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]

    while queue:
        (r, c), dist = queue.popleft()
        if (r, c) == end:
            return dist
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and (nr, nc) not in visited and grid[nr][nc] != 1:
                visited.add((nr, nc))
                queue.append(((nr, nc), dist + 1))
    return -1
```

---

### Q16. What is Johnson's algorithm?

**Answer:**

Johnson's algorithm computes all-pairs shortest paths. It combines Bellman-Ford and Dijkstra:

1. Add a new vertex s connected to all vertices with weight-0 edges.
2. Run Bellman-Ford from s to get h(v) for each vertex (detects negative cycles).
3. **Reweight** edges: w'(u,v) = w(u,v) + h(u) - h(v). All reweighted edges are non-negative.
4. Run Dijkstra from each vertex on the reweighted graph.
5. Convert distances back: dist(u,v) = dist'(u,v) - h(u) + h(v).

Time: O(VE + V(V+E) log V). Better than Floyd-Warshall for sparse graphs.

---

### Q17. How do you find the longest path in a DAG?

**Answer:**

Negate all edge weights and find the shortest path, or use DP in topological order:

```python
def longest_path_dag(graph, vertices, start):
    topo_order = topological_sort(graph, vertices)
    dist = {v: float('-inf') for v in vertices}
    dist[start] = 0

    for u in topo_order:
        if dist[u] == float('-inf'):
            continue
        for v, w in graph.get(u, []):
            if dist[u] + w > dist[v]:
                dist[v] = dist[u] + w

    return dist
```

Note: The longest path problem is NP-hard for general graphs, but O(V + E) for DAGs.

---

### Q18. What is the difference between Dijkstra and Prim's algorithm?

**Answer:**

Both use a priority queue and greedy extraction, but they differ in what they minimise:

- **Dijkstra**: Key = distance from source to vertex. Finds shortest paths.
- **Prim**: Key = weight of lightest edge connecting vertex to the tree. Finds MST.

The code structure is nearly identical; the difference is in the priority queue update:
- Dijkstra: `new_key = dist[u] + w(u,v)`
- Prim: `new_key = w(u,v)`

---

### Q19. How do you handle shortest paths with multiple criteria (e.g., minimise cost, then minimise hops)?

**Answer:**

Use a tuple as the distance: `(cost, hops)`. Python's tuple comparison handles lexicographic ordering naturally.

```python
import heapq

def multi_criteria_dijkstra(graph, start):
    dist = {start: (0, 0)}  # (cost, hops)
    heap = [(0, 0, start)]

    while heap:
        cost, hops, u = heapq.heappop(heap)
        if (cost, hops) > dist.get(u, (float('inf'), float('inf'))):
            continue
        for v, w in graph[u]:
            new_dist = (cost + w, hops + 1)
            if new_dist < dist.get(v, (float('inf'), float('inf'))):
                dist[v] = new_dist
                heapq.heappush(heap, (new_dist[0], new_dist[1], v))

    return dist
```

---

### Q20. What is the shortest path in a graph with both positive and negative edges but no negative cycles?

**Answer:**

Use **Bellman-Ford** (O(VE)) or **Johnson's algorithm** (O(VE + V(V+E) log V) for all pairs). Dijkstra cannot be used directly because it requires non-negative edges.

If you know the graph is a DAG, topological sort + relaxation is O(V + E).

---

### Q21. Detect a negative cycle using Bellman-Ford.

**Answer:**

After V-1 relaxation passes, run one more pass. If any distance can still be reduced, a negative cycle exists.

```python
def has_negative_cycle(vertices, edges):
    dist = {v: float('inf') for v in vertices}
    dist[vertices[0]] = 0

    for _ in range(len(vertices) - 1):
        for u, v, w in edges:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w

    for u, v, w in edges:
        if dist[u] + w < dist[v]:
            return True
    return False
```

To find the actual cycle, track predecessors and follow the chain from any vertex that was updated in the V-th pass.

---

### Q22. What is Dijkstra's time complexity with different priority queue implementations?

**Answer:**

| Priority Queue | Extract-min | Decrease-key | Total |
|---------------|-------------|--------------|-------|
| Array | O(V) | O(1) | O(V² + E) |
| Binary heap | O(log V) | O(log V) | O((V+E) log V) |
| Fibonacci heap | O(log V) amortised | O(1) amortised | O(V log V + E) |

- Dense graphs (E ≈ V²): Array is best → O(V²).
- Sparse graphs (E ≈ V): Binary heap is best → O(V log V).
- Fibonacci heap has the best theoretical bound but higher constant factors.

---

### Q23. Implement Dijkstra on a grid for a robot moving in 4 directions with varying terrain costs.

**Answer:**

```python
import heapq

def dijkstra_grid(grid):
    rows, cols = len(grid), len(grid[0])
    dist = [[float('inf')] * cols for _ in range(rows)]
    dist[0][0] = grid[0][0]
    heap = [(grid[0][0], 0, 0)]
    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]

    while heap:
        d, r, c = heapq.heappop(heap)
        if d > dist[r][c]:
            continue
        if r == rows - 1 and c == cols - 1:
            return d
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                new_dist = d + grid[nr][nc]
                if new_dist < dist[nr][nc]:
                    dist[nr][nc] = new_dist
                    heapq.heappush(heap, (new_dist, nr, nc))

    return dist[rows - 1][cols - 1]
```

---

### Q24. What is the relationship between shortest paths and dynamic programming?

**Answer:**

Shortest path algorithms are essentially DP:

- **Bellman-Ford**: DP over the number of edges. `dist[v][k]` = shortest path to v using at most k edges.
- **Floyd-Warshall**: DP over intermediate vertices. `dist[i][j][k]` = shortest path from i to j using only vertices {0, ..., k} as intermediates.
- **DAG relaxation**: DP in topological order.

The **optimal substructure** property: a subpath of a shortest path is itself a shortest path.

---

### Q25. Compare the four main shortest path algorithms.

**Answer:**

| Feature | Dijkstra | Bellman-Ford | Floyd-Warshall | A* |
|---------|----------|-------------|----------------|-----|
| Type | Single-source | Single-source | All-pairs | Single-pair |
| Negative edges | No | Yes | Yes | No |
| Negative cycle detection | No | Yes | Yes (diagonal < 0) | No |
| Time | O((V+E) log V) | O(VE) | O(V³) | Depends on heuristic |
| Space | O(V) | O(V) | O(V²) | O(V) |
| Graph type | Directed/undirected | Directed/undirected | Directed/undirected | Directed/undirected |
| Optimal | Yes | Yes | Yes | Yes (with admissible h) |
