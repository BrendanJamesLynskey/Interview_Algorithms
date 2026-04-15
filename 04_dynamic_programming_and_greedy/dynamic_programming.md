# Dynamic Programming

> Memoisation, tabulation, common DP patterns, state design

---

### Q1. What is dynamic programming?

**Answer:**

Dynamic programming (DP) is an algorithmic technique for solving problems that have:

1. **Optimal substructure**: The optimal solution contains optimal solutions to subproblems.
2. **Overlapping subproblems**: The same subproblems are solved multiple times.

DP solves each subproblem once and stores the result, avoiding redundant computation. Two approaches:

- **Top-down (memoisation)**: Recursive with caching.
- **Bottom-up (tabulation)**: Iterative, filling a table from base cases.

---

### Q2. Explain memoisation vs tabulation with the Fibonacci example.

**Answer:**

**Memoisation (top-down):**

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_memo(n):
    if n <= 1:
        return n
    return fib_memo(n - 1) + fib_memo(n - 2)
```

**Tabulation (bottom-up):**

```python
def fib_tab(n):
    if n <= 1:
        return n
    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]
```

**Space-optimised:**

```python
def fib_opt(n):
    if n <= 1:
        return n
    a, b = 0, 1
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b
```

| Approach | Time | Space |
|----------|------|-------|
| Naive recursion | O(2ⁿ) | O(n) |
| Memoisation | O(n) | O(n) |
| Tabulation | O(n) | O(n) |
| Space-optimised | O(n) | O(1) |

---

### Q3. Solve the 0/1 Knapsack problem.

**Answer:**

Given n items with weights and values, and a knapsack capacity W, maximise the total value without exceeding W.

```python
def knapsack_01(weights, values, W):
    n = len(weights)
    dp = [[0] * (W + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for w in range(W + 1):
            dp[i][w] = dp[i - 1][w]  # skip item i
            if weights[i - 1] <= w:
                dp[i][w] = max(dp[i][w],
                               dp[i - 1][w - weights[i - 1]] + values[i - 1])

    return dp[n][W]
```

Time: O(nW). Space: O(nW), reducible to O(W) with a 1D array.

**Space-optimised:**

```python
def knapsack_01_opt(weights, values, W):
    dp = [0] * (W + 1)
    for i in range(len(weights)):
        for w in range(W, weights[i] - 1, -1):  # reverse order!
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[W]
```

The reverse iteration prevents using an item more than once.

---

### Q4. Solve the Longest Common Subsequence (LCS) problem.

**Answer:**

```python
def lcs(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    # Reconstruct the LCS
    lcs_str = []
    i, j = m, n
    while i > 0 and j > 0:
        if s1[i - 1] == s2[j - 1]:
            lcs_str.append(s1[i - 1])
            i -= 1
            j -= 1
        elif dp[i - 1][j] > dp[i][j - 1]:
            i -= 1
        else:
            j -= 1

    return dp[m][n], ''.join(reversed(lcs_str))
```

Time: O(mn). Space: O(mn), reducible to O(min(m, n)) without reconstruction.

---

### Q5. Solve the Longest Increasing Subsequence (LIS) problem.

**Answer:**

**O(n²) DP:**

```python
def lis_dp(arr):
    n = len(arr)
    dp = [1] * n
    for i in range(1, n):
        for j in range(i):
            if arr[j] < arr[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)
```

**O(n log n) with binary search:**

```python
import bisect

def lis_binary(arr):
    tails = []  # tails[i] = smallest tail of all increasing subsequences of length i+1
    for x in arr:
        pos = bisect.bisect_left(tails, x)
        if pos == len(tails):
            tails.append(x)
        else:
            tails[pos] = x
    return len(tails)
```

The `tails` array is always sorted, enabling binary search.

---

### Q6. Solve the coin change problem (minimum coins).

**Answer:**

```python
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i and dp[i - coin] + 1 < dp[i]:
                dp[i] = dp[i - coin] + 1
    return dp[amount] if dp[amount] != float('inf') else -1
```

Time: O(amount * len(coins)). Space: O(amount).

---

### Q7. Count the number of ways to make change.

**Answer:**

```python
def count_change(coins, amount):
    dp = [0] * (amount + 1)
    dp[0] = 1
    for coin in coins:  # iterate coins in outer loop to avoid counting permutations
        for i in range(coin, amount + 1):
            dp[i] += dp[i - coin]
    return dp[amount]
```

Key: Iterating over coins in the outer loop counts **combinations** (not permutations).

---

### Q8. Solve the Edit Distance (Levenshtein Distance) problem.

**Answer:**

```python
def edit_distance(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(
                    dp[i - 1][j],      # delete
                    dp[i][j - 1],      # insert
                    dp[i - 1][j - 1]   # replace
                )

    return dp[m][n]
```

Time: O(mn). Space: O(mn), reducible to O(min(m, n)).

---

### Q9. What are the common DP patterns?

**Answer:**

1. **Linear DP**: `dp[i]` depends on previous indices. E.g., Fibonacci, LIS, house robber.

2. **Grid DP**: `dp[i][j]` on a 2D grid. E.g., unique paths, minimum path sum.

3. **String DP**: Two strings, `dp[i][j]`. E.g., LCS, edit distance.

4. **Knapsack**: Select items with weight/value constraints. E.g., 0/1 knapsack, subset sum.

5. **Interval DP**: `dp[i][j]` = optimal for subarray [i..j]. E.g., matrix chain multiplication, burst balloons.

6. **Tree DP**: DP on tree structure. E.g., diameter, independent set.

7. **Bitmask DP**: `dp[mask]` where mask is a subset. E.g., TSP, assignment problem.

8. **Digit DP**: Count numbers with certain digit properties.

---

### Q10. Solve the matrix chain multiplication problem.

**Answer:**

Given a chain of matrices A₁ × A₂ × ... × Aₙ, find the parenthesisation that minimises scalar multiplications.

```python
def matrix_chain(dims):
    """dims[i-1] x dims[i] is the dimension of matrix i."""
    n = len(dims) - 1
    dp = [[0] * n for _ in range(n)]

    for length in range(2, n + 1):  # chain length
        for i in range(n - length + 1):
            j = i + length - 1
            dp[i][j] = float('inf')
            for k in range(i, j):
                cost = dp[i][k] + dp[k + 1][j] + dims[i] * dims[k + 1] * dims[j + 1]
                dp[i][j] = min(dp[i][j], cost)

    return dp[0][n - 1]
```

Time: O(n³). Space: O(n²).

---

### Q11. Solve the house robber problem.

**Answer:**

Cannot rob two adjacent houses. Maximise total loot.

```python
def house_robber(nums):
    if not nums:
        return 0
    if len(nums) <= 2:
        return max(nums)
    prev2, prev1 = nums[0], max(nums[0], nums[1])
    for i in range(2, len(nums)):
        curr = max(prev1, prev2 + nums[i])
        prev2, prev1 = prev1, curr
    return prev1
```

Time: O(n). Space: O(1).

State transition: `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`.

---

### Q12. Solve the subset sum problem.

**Answer:**

```python
def subset_sum(nums, target):
    dp = [False] * (target + 1)
    dp[0] = True
    for num in nums:
        for t in range(target, num - 1, -1):
            if dp[t - num]:
                dp[t] = True
    return dp[target]
```

Time: O(n * target). Space: O(target).

---

### Q13. Find the number of unique paths in a grid.

**Answer:**

```python
def unique_paths(m, n):
    dp = [1] * n
    for i in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]
    return dp[n - 1]
```

Time: O(mn). Space: O(n).

Mathematical solution: C(m+n-2, m-1) = (m+n-2)! / ((m-1)! * (n-1)!).

---

### Q14. Solve the minimum path sum in a grid.

**Answer:**

```python
def min_path_sum(grid):
    m, n = len(grid), len(grid[0])
    dp = [0] * n
    dp[0] = grid[0][0]
    for j in range(1, n):
        dp[j] = dp[j - 1] + grid[0][j]
    for i in range(1, m):
        dp[0] += grid[i][0]
        for j in range(1, n):
            dp[j] = min(dp[j], dp[j - 1]) + grid[i][j]
    return dp[n - 1]
```

Time: O(mn). Space: O(n).

---

### Q15. Solve the word break problem.

**Answer:**

Given a string and a dictionary, determine if the string can be segmented into dictionary words.

```python
def word_break(s, word_dict):
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True
    word_set = set(word_dict)

    for i in range(1, n + 1):
        for j in range(i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break

    return dp[n]
```

Time: O(n² * L) where L is the max word length. Space: O(n).

---

### Q16. What is bitmask DP? Solve the assignment problem.

**Answer:**

Bitmask DP uses a bitmask to represent which elements have been used. Useful for problems with small n (typically n ≤ 20).

```python
def min_cost_assignment(cost):
    """Assign n workers to n jobs, minimising total cost."""
    n = len(cost)
    dp = [float('inf')] * (1 << n)
    dp[0] = 0

    for mask in range(1 << n):
        worker = bin(mask).count('1')  # number of workers assigned so far
        if worker >= n:
            continue
        for job in range(n):
            if mask & (1 << job):
                continue  # job already assigned
            new_mask = mask | (1 << job)
            dp[new_mask] = min(dp[new_mask], dp[mask] + cost[worker][job])

    return dp[(1 << n) - 1]
```

Time: O(n · 2ⁿ). Space: O(2ⁿ).

---

### Q17. Solve the longest palindromic subsequence problem.

**Answer:**

```python
def longest_palindromic_subseq(s):
    n = len(s)
    dp = [[0] * n for _ in range(n)]

    for i in range(n):
        dp[i][i] = 1

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j]:
                dp[i][j] = dp[i + 1][j - 1] + 2
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])

    return dp[0][n - 1]
```

Time: O(n²). Space: O(n²).

Alternative: LPS(s) = LCS(s, reverse(s)).

---

### Q18. Explain how to design a DP state.

**Answer:**

Steps to design a DP solution:

1. **Identify the subproblem**: What changes between subproblems? (index, remaining capacity, etc.)

2. **Define the state**: `dp[i]`, `dp[i][j]`, `dp[mask]`, etc. The state must capture all information needed to make optimal decisions.

3. **Write the recurrence**: Express `dp[state]` in terms of smaller states.

4. **Determine base cases**: What are the trivial subproblems?

5. **Determine iteration order**: Ensure all required subproblems are solved before the current one.

6. **Optimise space**: Can you reduce dimensions? (e.g., 2D → 1D if only previous row needed.)

---

### Q19. Solve the egg drop problem.

**Answer:**

Given k eggs and n floors, find the minimum number of trials to determine the critical floor.

```python
def egg_drop(k, n):
    """k eggs, n floors."""
    # dp[i][j] = max floors we can check with i eggs and j trials
    dp = [[0] * (n + 1) for _ in range(k + 1)]

    for j in range(1, n + 1):
        for i in range(1, k + 1):
            dp[i][j] = dp[i - 1][j - 1] + dp[i][j - 1] + 1
            if dp[i][j] >= n:
                return j

    return n
```

Time: O(k · result). The result is O(n log n) in the worst case, but typically much smaller.

---

### Q20. Solve the maximum subarray sum (Kadane's algorithm).

**Answer:**

```python
def max_subarray(nums):
    max_sum = curr_sum = nums[0]
    for num in nums[1:]:
        curr_sum = max(num, curr_sum + num)
        max_sum = max(max_sum, curr_sum)
    return max_sum
```

Time: O(n). Space: O(1).

DP recurrence: `dp[i] = max(nums[i], dp[i-1] + nums[i])` — either start a new subarray at i or extend the previous one.

---

### Q21. Solve the partition equal subset sum problem.

**Answer:**

Can we partition an array into two subsets with equal sum?

```python
def can_partition(nums):
    total = sum(nums)
    if total % 2 != 0:
        return False
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True
    for num in nums:
        for t in range(target, num - 1, -1):
            dp[t] = dp[t] or dp[t - num]
    return dp[target]
```

This reduces to subset sum with target = total_sum / 2.

---

### Q22. What is the difference between 0/1 knapsack and unbounded knapsack?

**Answer:**

- **0/1 knapsack**: Each item can be used **at most once**. Iterate weights in **reverse**.
- **Unbounded knapsack**: Each item can be used **unlimited times**. Iterate weights **forward**.

```python
# Unbounded knapsack
def unbounded_knapsack(weights, values, W):
    dp = [0] * (W + 1)
    for w in range(1, W + 1):
        for i in range(len(weights)):
            if weights[i] <= w:
                dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[W]
```

The forward iteration allows reusing items.

---

### Q23. Solve the decode ways problem.

**Answer:**

Given a digit string, count the number of ways to decode it (A=1, B=2, ..., Z=26).

```python
def num_decodings(s):
    if not s or s[0] == '0':
        return 0
    n = len(s)
    prev2, prev1 = 1, 1

    for i in range(1, n):
        curr = 0
        if s[i] != '0':
            curr += prev1
        two_digit = int(s[i - 1:i + 1])
        if 10 <= two_digit <= 26:
            curr += prev2
        prev2, prev1 = prev1, curr

    return prev1
```

Time: O(n). Space: O(1).

---

### Q24. When should you use DP vs greedy?

**Answer:**

| Aspect | DP | Greedy |
|--------|-----|--------|
| Subproblems | Overlapping, solved once each | No need to revisit |
| Optimality | Guaranteed (if correct recurrence) | Only if greedy choice property holds |
| Proof | Show optimal substructure | Show greedy choice + optimal substructure |
| Complexity | Usually polynomial but can be exponential in state | Usually efficient |
| Examples | Knapsack, LCS, edit distance | Interval scheduling, Huffman, MST |

Use **greedy** when locally optimal choices lead to globally optimal solutions. Use **DP** when you need to consider multiple choices at each step.

---

### Q25. Solve the longest common substring problem (not subsequence).

**Answer:**

```python
def longest_common_substring(s1, s2):
    m, n = len(s1), len(s2)
    max_len = 0
    end_idx = 0
    dp = [0] * (n + 1)

    for i in range(1, m + 1):
        prev = 0
        for j in range(1, n + 1):
            temp = dp[j]
            if s1[i - 1] == s2[j - 1]:
                dp[j] = prev + 1
                if dp[j] > max_len:
                    max_len = dp[j]
                    end_idx = i
            else:
                dp[j] = 0
            prev = temp

    return s1[end_idx - max_len:end_idx], max_len
```

Time: O(mn). Space: O(n).

Key difference from LCS: when characters don't match, `dp[j] = 0` (the substring must be contiguous).
