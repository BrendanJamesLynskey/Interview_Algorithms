# Graph Traversal

> BFS, DFS, topological sort, connected components

---

### Q1. What are the two main ways to represent a graph?

**Answer:**

**Adjacency list**: Each vertex stores a list of its neighbours. Space: O(V + E).

```python
# Using a dictionary
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D'],
    'C': ['A', 'D'],
    'D': ['B', 'C']
}
```

**Adjacency matrix**: A V x V matrix where `matrix[i][j] = 1` if edge (i, j) exists. Space: O(V²).

```python
# 0-indexed vertices
matrix = [
    [0, 1, 1, 0],
    [1, 0, 0, 1],
    [1, 0, 0, 1],
    [0, 1, 1, 0]
]
```

| Operation | Adj. List | Adj. Matrix |
|-----------|-----------|-------------|
| Check edge exists | O(degree) | O(1) |
| List neighbours | O(degree) | O(V) |
| Space | O(V + E) | O(V²) |
| Add edge | O(1) | O(1) |

Use adjacency lists for sparse graphs, matrices for dense graphs.

---

### Q2. Implement BFS (Breadth-First Search).

**Answer:**

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbour in graph[node]:
            if neighbour not in visited:
                visited.add(neighbour)
                queue.append(neighbour)
    return order
```

Time: O(V + E). Space: O(V).

BFS explores all vertices at distance d before exploring vertices at distance d + 1. It finds **shortest paths** in unweighted graphs.

---

### Q3. Implement DFS (Depth-First Search) iteratively and recursively.

**Answer:**

**Recursive:**

```python
def dfs_recursive(graph, node, visited=None):
    if visited is None:
        visited = set()
    visited.add(node)
    for neighbour in graph[node]:
        if neighbour not in visited:
            dfs_recursive(graph, neighbour, visited)
    return visited
```

**Iterative:**

```python
def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    order = []
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)
        for neighbour in graph[node]:
            if neighbour not in visited:
                stack.append(neighbour)
    return order
```

Time: O(V + E). Space: O(V).

---

### Q4. What is the difference between BFS and DFS?

**Answer:**

| Property | BFS | DFS |
|----------|-----|-----|
| Data structure | Queue (FIFO) | Stack (LIFO) / recursion |
| Exploration | Level by level | As deep as possible first |
| Shortest path | Yes (unweighted) | No |
| Space | O(V) — can be O(branching^depth) | O(V) — depth of recursion |
| Cycle detection | Yes | Yes |
| Topological sort | Kahn's algorithm | Post-order |
| Use case | Shortest path, level-order | Backtracking, cycle detection, topological sort |

---

### Q5. Find the shortest path in an unweighted graph using BFS.

**Answer:**

```python
from collections import deque

def shortest_path_bfs(graph, start, end):
    if start == end:
        return [start]
    visited = {start}
    queue = deque([(start, [start])])
    while queue:
        node, path = queue.popleft()
        for neighbour in graph[node]:
            if neighbour == end:
                return path + [neighbour]
            if neighbour not in visited:
                visited.add(neighbour)
                queue.append((neighbour, path + [neighbour]))
    return None  # no path exists
```

For memory efficiency, store parent pointers instead of full paths:

```python
def shortest_path_bfs_parents(graph, start, end):
    visited = {start}
    parent = {start: None}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        if node == end:
            path = []
            while node is not None:
                path.append(node)
                node = parent[node]
            return path[::-1]
        for neighbour in graph[node]:
            if neighbour not in visited:
                visited.add(neighbour)
                parent[neighbour] = node
                queue.append(neighbour)
    return None
```

---

### Q6. What is topological sort?

**Answer:**

A topological ordering of a **directed acyclic graph (DAG)** is a linear ordering of vertices such that for every directed edge (u, v), u comes before v.

Used for: dependency resolution, build systems, course prerequisites, task scheduling.

A topological sort exists **if and only if** the graph has no cycles.

---

### Q7. Implement topological sort using DFS.

**Answer:**

```python
def topological_sort_dfs(graph):
    visited = set()
    order = []

    def dfs(node):
        visited.add(node)
        for neighbour in graph.get(node, []):
            if neighbour not in visited:
                dfs(neighbour)
        order.append(node)  # post-order

    for node in graph:
        if node not in visited:
            dfs(node)
    return order[::-1]  # reverse post-order
```

Time: O(V + E).

---

### Q8. Implement topological sort using Kahn's algorithm (BFS).

**Answer:**

```python
from collections import deque

def topological_sort_kahn(graph, vertices):
    in_degree = {v: 0 for v in vertices}
    for u in graph:
        for v in graph[u]:
            in_degree[v] += 1
    queue = deque([v for v in vertices if in_degree[v] == 0])
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbour in graph.get(node, []):
            in_degree[neighbour] -= 1
            if in_degree[neighbour] == 0:
                queue.append(neighbour)
    if len(order) != len(vertices):
        raise ValueError("Graph has a cycle — no topological order exists")
    return order
```

Kahn's algorithm also detects cycles: if the output has fewer vertices than the graph, a cycle exists.

---

### Q9. How do you detect a cycle in a directed graph?

**Answer:**

Use DFS with three states: unvisited, in-progress, and completed.

```python
def has_cycle_directed(graph, vertices):
    WHITE, GRAY, BLACK = 0, 1, 2
    color = {v: WHITE for v in vertices}

    def dfs(node):
        color[node] = GRAY
        for neighbour in graph.get(node, []):
            if color[neighbour] == GRAY:
                return True  # back edge = cycle
            if color[neighbour] == WHITE and dfs(neighbour):
                return True
        color[node] = BLACK
        return False

    return any(color[v] == WHITE and dfs(v) for v in vertices)
```

A back edge (edge to a GRAY node) indicates a cycle.

---

### Q10. How do you detect a cycle in an undirected graph?

**Answer:**

Use DFS or BFS, tracking the parent of each node. If we reach a visited node that is not the parent, a cycle exists.

```python
def has_cycle_undirected(graph):
    visited = set()

    def dfs(node, parent):
        visited.add(node)
        for neighbour in graph[node]:
            if neighbour not in visited:
                if dfs(neighbour, node):
                    return True
            elif neighbour != parent:
                return True  # cycle
        return False

    for node in graph:
        if node not in visited:
            if dfs(node, None):
                return True
    return False
```

Alternatively, use **Union-Find** for O(E · α(V)) cycle detection.

---

### Q11. Find all connected components in an undirected graph.

**Answer:**

```python
def connected_components(graph, vertices):
    visited = set()
    components = []

    def dfs(node, component):
        visited.add(node)
        component.append(node)
        for neighbour in graph.get(node, []):
            if neighbour not in visited:
                dfs(neighbour, component)

    for v in vertices:
        if v not in visited:
            component = []
            dfs(v, component)
            components.append(component)
    return components
```

Time: O(V + E). Each vertex and edge is visited exactly once.

---

### Q12. What are strongly connected components (SCCs)?

**Answer:**

In a **directed graph**, an SCC is a maximal set of vertices where every vertex is reachable from every other vertex in the set.

Algorithms to find SCCs:
- **Kosaraju's**: Two DFS passes — one on the original graph, one on the transposed graph.
- **Tarjan's**: One DFS pass using a stack and low-link values.

---

### Q13. Implement Kosaraju's algorithm for SCCs.

**Answer:**

```python
def kosaraju(graph, vertices):
    # Step 1: DFS on original graph, record finish order
    visited = set()
    order = []

    def dfs1(node):
        visited.add(node)
        for neighbour in graph.get(node, []):
            if neighbour not in visited:
                dfs1(neighbour)
        order.append(node)

    for v in vertices:
        if v not in visited:
            dfs1(v)

    # Step 2: Build transposed graph
    transposed = {v: [] for v in vertices}
    for u in graph:
        for v in graph[u]:
            transposed[v].append(u)

    # Step 3: DFS on transposed graph in reverse finish order
    visited.clear()
    sccs = []

    def dfs2(node, component):
        visited.add(node)
        component.append(node)
        for neighbour in transposed.get(node, []):
            if neighbour not in visited:
                dfs2(neighbour, component)

    for v in reversed(order):
        if v not in visited:
            component = []
            dfs2(v, component)
            sccs.append(component)
    return sccs
```

Time: O(V + E).

---

### Q14. What is a bipartite graph and how do you check for one?

**Answer:**

A graph is bipartite if its vertices can be divided into two disjoint sets such that every edge connects a vertex in one set to a vertex in the other. Equivalently, a graph is bipartite **if and only if it has no odd-length cycles**.

```python
from collections import deque

def is_bipartite(graph, vertices):
    color = {}
    for start in vertices:
        if start in color:
            continue
        color[start] = 0
        queue = deque([start])
        while queue:
            node = queue.popleft()
            for neighbour in graph.get(node, []):
                if neighbour not in color:
                    color[neighbour] = 1 - color[node]
                    queue.append(neighbour)
                elif color[neighbour] == color[node]:
                    return False
    return True
```

Time: O(V + E).

---

### Q15. What are articulation points and bridges?

**Answer:**

- **Articulation point (cut vertex)**: A vertex whose removal disconnects the graph.
- **Bridge (cut edge)**: An edge whose removal disconnects the graph.

Found using DFS with discovery times and low values:

```python
def find_bridges(graph, vertices):
    disc = {}
    low = {}
    bridges = []
    timer = [0]

    def dfs(node, parent):
        disc[node] = low[node] = timer[0]
        timer[0] += 1
        for neighbour in graph.get(node, []):
            if neighbour == parent:
                continue
            if neighbour in disc:
                low[node] = min(low[node], disc[neighbour])
            else:
                dfs(neighbour, node)
                low[node] = min(low[node], low[neighbour])
                if low[neighbour] > disc[node]:
                    bridges.append((node, neighbour))

    for v in vertices:
        if v not in disc:
            dfs(v, None)
    return bridges
```

Time: O(V + E).

---

### Q16. What is the difference between tree edges, back edges, forward edges, and cross edges in DFS?

**Answer:**

| Edge type | Description | Directed graph | Undirected graph |
|-----------|-------------|----------------|------------------|
| Tree edge | Edge in the DFS tree | Yes | Yes |
| Back edge | Edge to an ancestor | Yes (cycle indicator) | Yes (cycle indicator) |
| Forward edge | Edge to a descendant (not tree edge) | Yes | No |
| Cross edge | Edge between unrelated subtrees | Yes | No |

In undirected graphs, DFS only produces tree edges and back edges.

---

### Q17. Implement level-order traversal (BFS on a tree).

**Answer:**

```python
from collections import deque

def level_order(root):
    if not root:
        return []
    result = []
    queue = deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)
    return result
```

---

### Q18. How do you find the shortest path in a graph with edge weights 0 or 1?

**Answer:**

Use **0-1 BFS** with a deque: add to the front for weight-0 edges, to the back for weight-1 edges.

```python
from collections import deque

def bfs_01(graph, start, n):
    """graph[u] = [(v, weight), ...], weight in {0, 1}"""
    dist = [float('inf')] * n
    dist[start] = 0
    dq = deque([start])
    while dq:
        u = dq.popleft()
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                if w == 0:
                    dq.appendleft(v)
                else:
                    dq.append(v)
    return dist
```

Time: O(V + E) — same as BFS.

---

### Q19. What is an Euler path and an Euler circuit?

**Answer:**

- **Euler path**: A path that visits every **edge** exactly once.
- **Euler circuit**: An Euler path that starts and ends at the same vertex.

**Conditions:**
- Euler circuit exists iff the graph is connected and every vertex has even degree.
- Euler path exists iff the graph is connected and exactly 0 or 2 vertices have odd degree.

For directed graphs, replace "even degree" with "in-degree = out-degree".

---

### Q20. Implement iterative deepening depth-first search (IDDFS).

**Answer:**

IDDFS combines BFS's completeness with DFS's space efficiency.

```python
def iddfs(graph, start, target, max_depth):
    for depth in range(max_depth + 1):
        if dls(graph, start, target, depth):
            return True
    return False

def dls(graph, node, target, depth, visited=None):
    """Depth-limited search."""
    if visited is None:
        visited = set()
    if node == target:
        return True
    if depth <= 0:
        return False
    visited.add(node)
    for neighbour in graph.get(node, []):
        if neighbour not in visited:
            if dls(graph, neighbour, target, depth - 1, visited):
                return True
    visited.discard(node)
    return False
```

Time: O(b^d) where b is branching factor and d is depth of target. Space: O(d).

---

### Q21. What is a DAG and why is it important?

**Answer:**

A **Directed Acyclic Graph** (DAG) is a directed graph with no cycles. Important properties:

1. Has at least one topological ordering.
2. Shortest/longest paths can be found in O(V + E) using topological sort.
3. Models dependencies (build systems, prerequisites, data pipelines).
4. Dynamic programming on DAGs: process vertices in topological order.

---

### Q22. Find all paths between two vertices in a graph.

**Answer:**

```python
def find_all_paths(graph, start, end, path=None):
    if path is None:
        path = []
    path = path + [start]
    if start == end:
        return [path]
    paths = []
    for neighbour in graph.get(start, []):
        if neighbour not in path:  # avoid cycles
            new_paths = find_all_paths(graph, neighbour, end, path)
            paths.extend(new_paths)
    return paths
```

Warning: This can be exponential in the number of paths. Only practical for small graphs.

---

### Q23. What is multi-source BFS?

**Answer:**

Start BFS from multiple sources simultaneously. Used to find the minimum distance from any source to every vertex.

```python
from collections import deque

def multi_source_bfs(graph, sources, n):
    dist = [-1] * n
    queue = deque()
    for s in sources:
        dist[s] = 0
        queue.append(s)
    while queue:
        node = queue.popleft()
        for neighbour in graph[node]:
            if dist[neighbour] == -1:
                dist[neighbour] = dist[node] + 1
                queue.append(neighbour)
    return dist
```

Example: In a grid, find the distance from every cell to the nearest "fire" cell.

---

### Q24. How do you reconstruct the DFS/BFS tree?

**Answer:**

Track parent pointers during traversal:

```python
def bfs_tree(graph, start):
    parent = {start: None}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for neighbour in graph[node]:
            if neighbour not in parent:
                parent[neighbour] = node
                queue.append(neighbour)
    return parent
```

To reconstruct a path from `start` to `target`, follow parent pointers backwards from `target`.

---

### Q25. What is the time and space complexity of BFS and DFS on adjacency list vs adjacency matrix representations?

**Answer:**

| Representation | Time | Space |
|---------------|------|-------|
| Adjacency list | O(V + E) | O(V) for visited set |
| Adjacency matrix | O(V²) | O(V) for visited set |

With an adjacency matrix, checking all neighbours of a vertex takes O(V) even if the vertex has few edges, leading to O(V²) total time regardless of E.

For sparse graphs (E << V²), adjacency lists are strongly preferred.
