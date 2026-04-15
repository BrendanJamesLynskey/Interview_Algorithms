# Quiz — Graphs, DP, and Greedy

> Test your knowledge of graph algorithms, dynamic programming, greedy strategies, and backtracking.

**Instructions:** Answer each question before revealing the solution. Time yourself — aim for 1-2 minutes per question.

---

### Q1. What data structure does BFS use? What about DFS?

<details>
<summary>Answer</summary>

- **BFS**: Queue (FIFO).
- **DFS**: Stack (LIFO) or recursion (implicit stack).

</details>

---

### Q2. Can BFS find the shortest path in a weighted graph?

<details>
<summary>Answer</summary>

**No** — BFS finds shortest paths only in **unweighted** graphs (or graphs where all edges have the same weight). For weighted graphs, use Dijkstra's algorithm.

Exception: **0-1 BFS** works for graphs with edge weights of 0 or 1.

</details>

---

### Q3. What is the time complexity of Dijkstra's algorithm with a binary heap?

<details>
<summary>Answer</summary>

**O((V + E) log V).** Each vertex is extracted from the heap once (O(V log V)) and each edge may cause a heap insertion (O(E log V)).

</details>

---

### Q4. True or False: Dijkstra's algorithm works with negative edge weights.

<details>
<summary>Answer</summary>

**False.** Dijkstra's algorithm requires all edge weights to be non-negative. Use Bellman-Ford for graphs with negative edges.

</details>

---

### Q5. What is the time complexity of Floyd-Warshall?

<details>
<summary>Answer</summary>

**O(V³)** time, **O(V²)** space. It solves the all-pairs shortest path problem.

</details>

---

### Q6. What conditions must hold for a topological sort to exist?

<details>
<summary>Answer</summary>

The graph must be a **Directed Acyclic Graph (DAG)** — directed and cycle-free. A cycle in a directed graph makes topological ordering impossible.

</details>

---

### Q7. How do you detect a cycle in an undirected graph?

<details>
<summary>Answer</summary>

Use **DFS** with parent tracking: if you visit a neighbour that is already visited and is not the parent, a cycle exists.

Alternatively, use **Union-Find**: if adding an edge connects two vertices already in the same component, a cycle exists.

</details>

---

### Q8. What is the recurrence for the 0/1 knapsack problem?

<details>
<summary>Answer</summary>

`dp[i][w] = max(dp[i-1][w], dp[i-1][w - weight[i]] + value[i])`

- Skip item i: `dp[i-1][w]`
- Take item i: `dp[i-1][w - weight[i]] + value[i]` (if `weight[i] ≤ w`)

Base case: `dp[0][w] = 0` for all w.

</details>

---

### Q9. What is the time complexity of the Longest Common Subsequence (LCS) algorithm?

<details>
<summary>Answer</summary>

**O(mn)** where m and n are the lengths of the two strings. Space can be optimised from O(mn) to O(min(m,n)).

</details>

---

### Q10. What is the greedy strategy for the interval scheduling problem?

<details>
<summary>Answer</summary>

**Sort by end time** and always pick the interval that finishes earliest (that doesn't overlap with the last selected interval).

This maximises the number of non-overlapping intervals.

</details>

---

### Q11. What algorithm finds strongly connected components?

<details>
<summary>Answer</summary>

- **Kosaraju's algorithm**: Two DFS passes (one on original, one on transposed graph). O(V + E).
- **Tarjan's algorithm**: One DFS pass with low-link values. O(V + E).

</details>

---

### Q12. What is the O(n log n) algorithm for the Longest Increasing Subsequence?

<details>
<summary>Answer</summary>

Maintain a `tails` array where `tails[i]` is the smallest tail element of all increasing subsequences of length i+1. For each element, use **binary search** (`bisect_left`) to find where it belongs in `tails`.

```python
import bisect
def lis(arr):
    tails = []
    for x in arr:
        pos = bisect.bisect_left(tails, x)
        if pos == len(tails):
            tails.append(x)
        else:
            tails[pos] = x
    return len(tails)
```

</details>

---

### Q13. When does the greedy approach for coin change work?

<details>
<summary>Answer</summary>

Greedy (always take the largest coin) works for **canonical coin systems** (e.g., US coins: 1, 5, 10, 25). It fails for arbitrary denominations.

Counterexample: coins = {1, 3, 4}, amount = 6. Greedy gives 4+1+1 (3 coins), optimal is 3+3 (2 coins).

Use **DP** for the general case.

</details>

---

### Q14. What is the time complexity of Kruskal's algorithm?

<details>
<summary>Answer</summary>

**O(E log E)** — dominated by sorting the edges. The Union-Find operations are nearly O(1) amortised (O(α(V)) per operation).

Since E ≤ V², this is also O(E log V).

</details>

---

### Q15. What is Kadane's algorithm and what does it solve?

<details>
<summary>Answer</summary>

Kadane's algorithm finds the **maximum subarray sum** in O(n) time and O(1) space.

`dp[i] = max(nums[i], dp[i-1] + nums[i])` — either start a new subarray or extend the current one.

</details>

---

### Q16. A bipartite graph has no ___ length cycles.

<details>
<summary>Answer</summary>

**Odd** length cycles. A graph is bipartite if and only if it contains no odd-length cycles.

</details>

---

### Q17. What is the difference between memoisation and tabulation?

<details>
<summary>Answer</summary>

- **Memoisation** (top-down): Recursive + cache. Solves subproblems on demand.
- **Tabulation** (bottom-up): Iterative. Fills a table from base cases to the desired answer.

Both avoid recomputing subproblems. Tabulation avoids recursion overhead; memoisation may skip unreachable subproblems.

</details>

---

### Q18. What is the cut property for MSTs?

<details>
<summary>Answer</summary>

For any cut (partition of vertices into two sets), the **minimum-weight edge crossing the cut** must be in the MST (assuming unique edge weights).

This property is the foundation for both Kruskal's and Prim's algorithms.

</details>

---

### Q19. How many solutions does the 8-queens problem have?

<details>
<summary>Answer</summary>

**92** distinct solutions (12 fundamental solutions, expanded to 92 by rotations and reflections).

</details>

---

### Q20. What is the time complexity of the N-queens backtracking solution?

<details>
<summary>Answer</summary>

**O(n!)** in the worst case. At level 1 we try n columns, at level 2 roughly n-1, etc. With good pruning, the actual explored nodes are much fewer.

</details>

---

### Q21. What is the recurrence for the edit distance problem?

<details>
<summary>Answer</summary>

```
if s1[i-1] == s2[j-1]:
    dp[i][j] = dp[i-1][j-1]
else:
    dp[i][j] = 1 + min(dp[i-1][j],      # delete
                       dp[i][j-1],      # insert
                       dp[i-1][j-1])    # replace
```

Base cases: `dp[i][0] = i`, `dp[0][j] = j`.

</details>

---

### Q22. True or False: Bellman-Ford can detect negative-weight cycles.

<details>
<summary>Answer</summary>

**True.** After V-1 relaxation passes, run one more pass. If any distance can still be reduced, a negative-weight cycle is reachable from the source.

</details>

---

### Q23. What is the difference between the 0/1 knapsack and the unbounded knapsack in terms of DP implementation?

<details>
<summary>Answer</summary>

- **0/1 knapsack**: Iterate weights in **reverse** (high to low) to prevent using an item more than once.
- **Unbounded knapsack**: Iterate weights **forward** (low to high) to allow reusing items.

Both use a 1D DP array of size W+1.

</details>

---

### Q24. What heuristic makes A* optimal?

<details>
<summary>Answer</summary>

An **admissible** heuristic — one that **never overestimates** the true cost to the goal. Common examples for grid search:

- Manhattan distance (4-directional movement)
- Euclidean distance (any direction)

A **consistent** (monotone) heuristic additionally ensures A* never re-opens closed nodes.

</details>

---

### Q25. You need to find the shortest path from vertex A to all other vertices in a graph with non-negative edge weights. Which algorithm do you use?

<details>
<summary>Answer</summary>

**Dijkstra's algorithm.** It is the most efficient single-source shortest path algorithm for non-negative weights:

- O((V + E) log V) with a binary heap.
- O(V log V + E) with a Fibonacci heap.

If the graph is a DAG, topological sort + relaxation is even faster at O(V + E).

</details>
