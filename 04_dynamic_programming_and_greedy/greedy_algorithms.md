# Greedy Algorithms

> Greedy choice property, interval scheduling, Huffman coding

---

### Q1. What defines a greedy algorithm?

**Answer:**

A greedy algorithm makes the **locally optimal choice** at each step, hoping to find the **globally optimal solution**. It never reconsiders past choices.

Two properties must hold for greedy to be correct:

1. **Greedy choice property**: A globally optimal solution can be arrived at by making locally optimal choices.
2. **Optimal substructure**: An optimal solution contains optimal solutions to subproblems.

---

### Q2. How do you prove a greedy algorithm is correct?

**Answer:**

Two common proof techniques:

1. **Exchange argument**: Show that any optimal solution can be transformed into the greedy solution without worsening it. Start with an arbitrary optimal solution, find the first difference from the greedy solution, and show you can "swap" to match the greedy choice.

2. **Greedy stays ahead**: Show by induction that after each step, the greedy solution is at least as good as any other solution.

---

### Q3. Solve the activity/interval scheduling problem.

**Answer:**

Given intervals with start and end times, find the maximum number of non-overlapping intervals.

**Greedy strategy**: Always pick the interval that **finishes earliest**.

```python
def max_non_overlapping(intervals):
    """intervals = [(start, end), ...]"""
    intervals.sort(key=lambda x: x[1])  # sort by end time
    count = 0
    last_end = float('-inf')
    for start, end in intervals:
        if start >= last_end:
            count += 1
            last_end = end
    return count
```

Time: O(n log n). Proof: exchange argument — replacing any interval in OPT with the earliest-finishing one never reduces the number of intervals.

---

### Q4. Solve the interval partitioning problem (minimum rooms).

**Answer:**

Schedule all intervals using the minimum number of rooms (classrooms, meeting rooms).

```python
import heapq

def min_rooms(intervals):
    """intervals = [(start, end), ...]"""
    if not intervals:
        return 0
    intervals.sort()
    heap = [intervals[0][1]]  # end times of rooms in use

    for start, end in intervals[1:]:
        if start >= heap[0]:
            heapq.heappop(heap)  # reuse room
        heapq.heappush(heap, end)

    return len(heap)
```

Time: O(n log n). The number of rooms equals the maximum number of overlapping intervals at any point.

---

### Q5. Explain Huffman coding.

**Answer:**

Huffman coding produces an optimal **prefix-free** binary code that minimises the expected code length based on character frequencies.

```python
import heapq

def huffman_coding(freq):
    """freq = {'a': 5, 'b': 9, 'c': 12, ...}"""
    heap = [(f, i, char) for i, (char, f) in enumerate(freq.items())]
    heapq.heapify(heap)
    counter = len(freq)

    while len(heap) > 1:
        f1, _, left = heapq.heappop(heap)
        f2, _, right = heapq.heappop(heap)
        heapq.heappush(heap, (f1 + f2, counter, (left, right)))
        counter += 1

    def build_codes(node, prefix="", codes=None):
        if codes is None:
            codes = {}
        if isinstance(node, str):
            codes[node] = prefix or "0"
            return codes
        build_codes(node[0], prefix + "0", codes)
        build_codes(node[1], prefix + "1", codes)
        return codes

    _, _, root = heap[0]
    return build_codes(root)
```

Time: O(n log n). Huffman coding is optimal for symbol-by-symbol encoding.

---

### Q6. Solve the fractional knapsack problem.

**Answer:**

Unlike 0/1 knapsack, you can take fractions of items. Greedy works by sorting by **value/weight ratio**.

```python
def fractional_knapsack(items, capacity):
    """items = [(value, weight), ...]"""
    items.sort(key=lambda x: x[0] / x[1], reverse=True)
    total_value = 0

    for value, weight in items:
        if capacity >= weight:
            total_value += value
            capacity -= weight
        else:
            total_value += value * (capacity / weight)
            break

    return total_value
```

Time: O(n log n).

Note: Greedy does NOT work for 0/1 knapsack — that requires DP.

---

### Q7. When does greedy fail? Give an example.

**Answer:**

Greedy fails for **0/1 knapsack**:

Items: [(value=60, weight=10), (value=100, weight=20), (value=120, weight=30)], capacity=50.

Greedy by value/weight ratio: Take item 1 (ratio 6), item 2 (ratio 5). Value = 160, weight = 30.

Optimal: Take items 2 and 3. Value = 220, weight = 50.

Greedy fails because you cannot take fractions — the locally optimal choice (highest ratio) prevents picking a better combination.

---

### Q8. Solve the job scheduling problem with deadlines and profits.

**Answer:**

Given n jobs, each with a deadline and profit, schedule at most one job per time slot to maximise profit.

```python
def job_scheduling(jobs):
    """jobs = [(profit, deadline), ...], 1-indexed deadlines."""
    jobs.sort(key=lambda x: x[0], reverse=True)  # sort by profit descending
    max_deadline = max(d for _, d in jobs)
    slots = [None] * (max_deadline + 1)
    total_profit = 0

    for profit, deadline in jobs:
        for t in range(deadline, 0, -1):
            if slots[t] is None:
                slots[t] = profit
                total_profit += profit
                break

    return total_profit
```

Time: O(n²) naive, O(n log n) with Union-Find for slot finding.

---

### Q9. Explain the coin change problem — when does greedy work?

**Answer:**

Greedy (always pick the largest coin) works for **canonical coin systems** like US coins {1, 5, 10, 25}. But it fails for arbitrary denominations.

Example where greedy fails: coins = {1, 3, 4}, amount = 6.
- Greedy: 4 + 1 + 1 = 3 coins.
- Optimal: 3 + 3 = 2 coins.

For arbitrary coin systems, use DP.

---

### Q10. Solve the minimum number of platforms problem.

**Answer:**

Given arrival and departure times of trains, find the minimum number of platforms needed.

```python
def min_platforms(arrivals, departures):
    events = []
    for a in arrivals:
        events.append((a, 1))   # arrival
    for d in departures:
        events.append((d, -1))  # departure

    events.sort()
    current = max_platforms = 0
    for _, event_type in events:
        current += event_type
        max_platforms = max(max_platforms, current)

    return max_platforms
```

Time: O(n log n). This is the sweep line technique.

---

### Q11. What is the greedy algorithm for the minimum spanning tree?

**Answer:**

Both MST algorithms (Kruskal and Prim) are greedy:

- **Kruskal**: Greedily pick the lightest edge that doesn't form a cycle.
- **Prim**: Greedily pick the lightest edge connecting the tree to a non-tree vertex.

The greedy choice property is guaranteed by the **cut property**: the minimum-weight edge crossing any cut must be in the MST.

---

### Q12. Solve the jump game problem.

**Answer:**

Given an array where `nums[i]` is the max jump length from position i, determine if you can reach the last index.

```python
def can_jump(nums):
    max_reach = 0
    for i in range(len(nums)):
        if i > max_reach:
            return False
        max_reach = max(max_reach, i + nums[i])
    return True
```

Time: O(n). Space: O(1).

**Minimum jumps variant:**

```python
def min_jumps(nums):
    jumps = 0
    current_end = 0
    farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest
    return jumps
```

---

### Q13. Solve the task scheduler problem.

**Answer:**

Given tasks with a cooldown period n between identical tasks, find the minimum time.

```python
from collections import Counter

def least_interval(tasks, n):
    freq = Counter(tasks)
    max_freq = max(freq.values())
    max_count = sum(1 for f in freq.values() if f == max_freq)

    # (max_freq - 1) full blocks of size (n + 1) + max_count tasks in the last partial block
    result = (max_freq - 1) * (n + 1) + max_count
    return max(result, len(tasks))
```

Time: O(n). The greedy insight: schedule the most frequent tasks first, filling gaps with less frequent tasks.

---

### Q14. Implement a greedy algorithm for the gas station problem.

**Answer:**

Given gas stations in a circle with gas and cost arrays, find the starting station for a full circuit.

```python
def can_complete_circuit(gas, cost):
    total_surplus = 0
    current_surplus = 0
    start = 0

    for i in range(len(gas)):
        total_surplus += gas[i] - cost[i]
        current_surplus += gas[i] - cost[i]
        if current_surplus < 0:
            start = i + 1
            current_surplus = 0

    return start if total_surplus >= 0 else -1
```

Time: O(n). If `total_surplus >= 0`, a valid start exists and it is the one found by the greedy scan.

---

### Q15. Solve the minimum number of arrows to burst balloons.

**Answer:**

```python
def find_min_arrows(points):
    """points = [(start, end), ...] — balloon positions."""
    if not points:
        return 0
    points.sort(key=lambda x: x[1])
    arrows = 1
    last_end = points[0][1]

    for start, end in points[1:]:
        if start > last_end:
            arrows += 1
            last_end = end

    return arrows
```

This is essentially the interval scheduling problem. Each arrow covers overlapping balloons.

---

### Q16. Explain the greedy approach to Dijkstra's algorithm.

**Answer:**

Dijkstra's is greedy: at each step, it selects the unvisited vertex with the **smallest tentative distance** and finalizes it.

The greedy choice property holds because all edge weights are non-negative. If we finalize vertex u with distance d, no other path to u can be shorter — any alternative path must go through an unvisited vertex with distance ≥ d and add non-negative weight.

This is why Dijkstra fails with negative edges — the greedy choice property breaks.

---

### Q17. Solve the problem of removing k digits from a number to minimise the result.

**Answer:**

```python
def remove_k_digits(num, k):
    stack = []
    for digit in num:
        while k > 0 and stack and stack[-1] > digit:
            stack.pop()
            k -= 1
        stack.append(digit)
    # Remove remaining k digits from the end
    stack = stack[:len(stack) - k]
    result = ''.join(stack).lstrip('0')
    return result or '0'
```

Time: O(n). Greedy: whenever a digit is smaller than the previous one, remove the previous one (it contributes more to the number's value).

---

### Q18. What is a matroid and how does it relate to greedy algorithms?

**Answer:**

A **matroid** is a combinatorial structure (S, I) where S is a finite set and I is a family of "independent" sets satisfying:

1. Empty set is independent.
2. Subsets of independent sets are independent (hereditary).
3. Exchange property: if A, B are independent and |A| < |B|, there exists x in B - A such that A ∪ {x} is independent.

**Key theorem**: A greedy algorithm finds the optimal solution for any optimisation problem on a matroid.

Examples:
- **Graphic matroid**: S = edges, independent = acyclic. Kruskal's algorithm is greedy on this matroid.
- **Uniform matroid**: Any subset of size ≤ k is independent.

---

### Q19. Solve the partition labels problem.

**Answer:**

Partition a string so that each character appears in at most one part, and minimise the number of parts.

```python
def partition_labels(s):
    last = {c: i for i, c in enumerate(s)}
    partitions = []
    start = end = 0

    for i, c in enumerate(s):
        end = max(end, last[c])
        if i == end:
            partitions.append(end - start + 1)
            start = i + 1

    return partitions
```

Time: O(n). Greedy: extend the current partition until all characters within it have their last occurrence covered.

---

### Q20. Solve the candy distribution problem.

**Answer:**

Each child must get at least 1 candy. Children with higher ratings than neighbours get more candies.

```python
def candy(ratings):
    n = len(ratings)
    candies = [1] * n

    # Left to right pass
    for i in range(1, n):
        if ratings[i] > ratings[i - 1]:
            candies[i] = candies[i - 1] + 1

    # Right to left pass
    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i + 1]:
            candies[i] = max(candies[i], candies[i + 1] + 1)

    return sum(candies)
```

Time: O(n). Two greedy passes ensure both left and right neighbour constraints.

---

### Q21. What is the greedy approach to set cover?

**Answer:**

**Set cover**: Given a universe U and a collection of subsets, find the minimum number of subsets that cover all elements.

Greedy: Always pick the subset that covers the most uncovered elements.

```python
def greedy_set_cover(universe, subsets):
    uncovered = set(universe)
    cover = []

    while uncovered:
        best = max(subsets, key=lambda s: len(s & uncovered))
        cover.append(best)
        uncovered -= best

    return cover
```

This is an O(log n)-approximation: the greedy solution uses at most O(log n) times the optimal number of sets. This is the best possible approximation ratio unless P = NP.

---

### Q22. Solve the boats to save people problem.

**Answer:**

Each boat holds at most 2 people with a weight limit.

```python
def num_boats(people, limit):
    people.sort()
    lo, hi = 0, len(people) - 1
    boats = 0

    while lo <= hi:
        if people[lo] + people[hi] <= limit:
            lo += 1
        hi -= 1
        boats += 1

    return boats
```

Time: O(n log n). Greedy: pair the lightest with the heaviest.

---

### Q23. Explain the greedy approach to the optimal merge pattern.

**Answer:**

Merge n sorted files into one. The cost of merging two files of sizes a and b is a + b. Minimise total merge cost.

This is equivalent to Huffman coding: always merge the two smallest files first.

```python
import heapq

def optimal_merge(sizes):
    heapq.heapify(sizes)
    total_cost = 0
    while len(sizes) > 1:
        a = heapq.heappop(sizes)
        b = heapq.heappop(sizes)
        cost = a + b
        total_cost += cost
        heapq.heappush(sizes, cost)
    return total_cost
```

Time: O(n log n).

---

### Q24. When should you suspect a problem has a greedy solution?

**Answer:**

Look for these clues:

1. **Sorting** is a natural first step.
2. The problem asks for a **maximum/minimum** count or value.
3. Making the "obviously best" local choice seems to work on examples.
4. The problem involves **intervals, deadlines, or scheduling**.
5. The problem has a **matroid structure**.
6. The problem is a known greedy problem (MST, shortest path with non-negative weights, Huffman).

Always verify with a proof (exchange argument or greedy stays ahead) — intuition alone is unreliable.

---

### Q25. Compare greedy algorithms with dynamic programming.

**Answer:**

| Aspect | Greedy | Dynamic Programming |
|--------|--------|-------------------|
| Choices | Make one locally optimal choice | Consider all choices |
| Subproblems | Solve one subproblem | Solve overlapping subproblems |
| Correctness | Requires proof of greedy property | Requires optimal substructure |
| Efficiency | Usually O(n log n) or O(n) | Usually O(n²) or O(n·W) |
| Implementation | Often simpler | Often more complex |
| Revisiting | Never revisits decisions | Stores all subproblem results |

Many problems that seem greedy actually require DP (e.g., 0/1 knapsack). If greedy gives wrong answers on small examples, use DP.
