# Backtracking

> Constraint satisfaction, pruning, N-queens, subset generation

---

### Q1. What is backtracking?

**Answer:**

Backtracking is a systematic way to explore all possible solutions by building candidates incrementally and **abandoning** a candidate ("backtracking") as soon as it is determined that it cannot lead to a valid solution.

It is essentially DFS on the solution space tree with **pruning**: branches that violate constraints are cut early, avoiding unnecessary exploration.

General template:

```python
def backtrack(state, choices):
    if is_solution(state):
        process_solution(state)
        return
    for choice in choices:
        if is_valid(state, choice):
            make_choice(state, choice)
            backtrack(state, remaining_choices)
            undo_choice(state, choice)  # backtrack
```

---

### Q2. Solve the N-Queens problem.

**Answer:**

Place n queens on an n x n chessboard so that no two queens threaten each other.

```python
def solve_n_queens(n):
    solutions = []
    board = [-1] * n  # board[row] = column of queen in that row

    def is_valid(row, col):
        for r in range(row):
            c = board[r]
            if c == col or abs(c - col) == abs(r - row):
                return False
        return True

    def backtrack(row):
        if row == n:
            solutions.append(board[:])
            return
        for col in range(n):
            if is_valid(row, col):
                board[row] = col
                backtrack(row + 1)
                board[row] = -1

    backtrack(0)
    return solutions
```

Optimised with sets for O(1) conflict checking:

```python
def solve_n_queens_fast(n):
    solutions = []
    cols = set()
    diag1 = set()  # row - col
    diag2 = set()  # row + col

    def backtrack(row, placement):
        if row == n:
            solutions.append(placement[:])
            return
        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)
            placement.append(col)
            backtrack(row + 1, placement)
            placement.pop()
            cols.discard(col)
            diag1.discard(row - col)
            diag2.discard(row + col)

    backtrack(0, [])
    return solutions
```

---

### Q3. Generate all subsets of a set.

**Answer:**

```python
def subsets(nums):
    result = []

    def backtrack(start, current):
        result.append(current[:])
        for i in range(start, len(nums)):
            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()

    backtrack(0, [])
    return result
```

Time: O(n · 2ⁿ). There are 2ⁿ subsets, and copying each takes O(n).

**Iterative approach:**

```python
def subsets_iterative(nums):
    result = [[]]
    for num in nums:
        result += [subset + [num] for subset in result]
    return result
```

**Bitmask approach:**

```python
def subsets_bitmask(nums):
    n = len(nums)
    return [[nums[j] for j in range(n) if i & (1 << j)] for i in range(1 << n)]
```

---

### Q4. Generate all permutations of a list.

**Answer:**

```python
def permutations(nums):
    result = []

    def backtrack(start):
        if start == len(nums):
            result.append(nums[:])
            return
        for i in range(start, len(nums)):
            nums[start], nums[i] = nums[i], nums[start]
            backtrack(start + 1)
            nums[start], nums[i] = nums[i], nums[start]

    backtrack(0)
    return result
```

Time: O(n! · n). There are n! permutations, each requiring O(n) to copy.

---

### Q5. Generate all permutations when the input has duplicates.

**Answer:**

```python
def permutations_unique(nums):
    result = []
    nums.sort()

    def backtrack(current, remaining):
        if not remaining:
            result.append(current[:])
            return
        for i in range(len(remaining)):
            if i > 0 and remaining[i] == remaining[i - 1]:
                continue  # skip duplicates
            current.append(remaining[i])
            backtrack(current, remaining[:i] + remaining[i + 1:])
            current.pop()

    backtrack([], nums)
    return result
```

---

### Q6. Solve the combination sum problem.

**Answer:**

Find all unique combinations of candidates that sum to a target. Each number can be used unlimited times.

```python
def combination_sum(candidates, target):
    result = []
    candidates.sort()

    def backtrack(start, current, remaining):
        if remaining == 0:
            result.append(current[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                break  # pruning
            current.append(candidates[i])
            backtrack(i, current, remaining - candidates[i])  # i, not i+1: reuse allowed
            current.pop()

    backtrack(0, [], target)
    return result
```

---

### Q7. What is constraint satisfaction and how does backtracking solve it?

**Answer:**

A **Constraint Satisfaction Problem (CSP)** consists of:
- **Variables**: X₁, X₂, ..., Xₙ
- **Domains**: Each variable has a set of possible values.
- **Constraints**: Restrictions on which combinations of values are allowed.

Backtracking solves CSPs by:
1. Assigning values to variables one at a time.
2. Checking constraints after each assignment.
3. If a constraint is violated, backtrack and try the next value.
4. If all values are exhausted, backtrack further.

Examples: Sudoku, graph colouring, N-queens, crossword puzzles.

---

### Q8. Solve Sudoku using backtracking.

**Answer:**

```python
def solve_sudoku(board):
    def is_valid(row, col, num):
        for i in range(9):
            if board[row][i] == num or board[i][col] == num:
                return False
        box_r, box_c = 3 * (row // 3), 3 * (col // 3)
        for i in range(box_r, box_r + 3):
            for j in range(box_c, box_c + 3):
                if board[i][j] == num:
                    return False
        return True

    def backtrack():
        for i in range(9):
            for j in range(9):
                if board[i][j] == 0:
                    for num in range(1, 10):
                        if is_valid(i, j, num):
                            board[i][j] = num
                            if backtrack():
                                return True
                            board[i][j] = 0
                    return False  # no valid number, backtrack
        return True  # all cells filled

    backtrack()
    return board
```

Optimisation: track possible values per cell using sets for faster constraint checking.

---

### Q9. What are the different pruning strategies in backtracking?

**Answer:**

1. **Constraint checking**: Immediately reject choices that violate constraints (most common).

2. **Bound pruning**: For optimisation problems, compute a bound on the best possible solution from the current state. Prune if the bound is worse than the best solution found so far (branch and bound).

3. **Symmetry breaking**: Avoid exploring equivalent configurations. E.g., in N-queens, only explore half the first-row positions and mirror.

4. **Forward checking**: After making a choice, reduce the domains of future variables. If any domain becomes empty, backtrack immediately.

5. **Arc consistency**: Propagate constraints more aggressively (e.g., AC-3 in CSPs).

6. **Ordering heuristics**: Try the most constrained variable first (MRV) or the least constraining value first.

---

### Q10. Solve the word search problem.

**Answer:**

Given a 2D grid of characters, find if a word exists by following adjacent cells (no cell reused).

```python
def word_search(board, word):
    rows, cols = len(board), len(board[0])

    def backtrack(r, c, idx):
        if idx == len(word):
            return True
        if r < 0 or r >= rows or c < 0 or c >= cols or board[r][c] != word[idx]:
            return False
        temp = board[r][c]
        board[r][c] = '#'  # mark visited
        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            if backtrack(r + dr, c + dc, idx + 1):
                return True
        board[r][c] = temp  # unmark
        return False

    for r in range(rows):
        for c in range(cols):
            if backtrack(r, c, 0):
                return True
    return False
```

Time: O(m · n · 4^L) where L is the word length.

---

### Q11. Generate all valid parentheses combinations.

**Answer:**

```python
def generate_parentheses(n):
    result = []

    def backtrack(current, open_count, close_count):
        if len(current) == 2 * n:
            result.append(current)
            return
        if open_count < n:
            backtrack(current + '(', open_count + 1, close_count)
        if close_count < open_count:
            backtrack(current + ')', open_count, close_count + 1)

    backtrack('', 0, 0)
    return result
```

Time: O(4ⁿ/√n) — the nth Catalan number.

---

### Q12. Solve the graph colouring problem.

**Answer:**

Assign colours to vertices of a graph such that no two adjacent vertices share a colour, using at most k colours.

```python
def graph_colouring(graph, k, vertices):
    colour = {v: 0 for v in vertices}

    def is_valid(node, c):
        return all(colour[neighbour] != c for neighbour in graph.get(node, []))

    def backtrack(idx):
        if idx == len(vertices):
            return True
        node = vertices[idx]
        for c in range(1, k + 1):
            if is_valid(node, c):
                colour[node] = c
                if backtrack(idx + 1):
                    return True
                colour[node] = 0
        return False

    return backtrack(0), colour
```

---

### Q13. What is the difference between backtracking and brute force?

**Answer:**

| Aspect | Brute Force | Backtracking |
|--------|------------|--------------|
| Exploration | Generates all candidates | Prunes invalid branches early |
| Efficiency | Always explores full space | Often much faster due to pruning |
| Strategy | Enumerate then validate | Build incrementally, validate as you go |

Example: For N-queens on 8x8 board:
- Brute force: Check all 8⁸ = 16.7M placements.
- Backtracking: Typically explores only ~15,000 nodes.

---

### Q14. Solve the partition problem: divide an array into k subsets with equal sum.

**Answer:**

```python
def can_partition_k(nums, k):
    total = sum(nums)
    if total % k != 0:
        return False
    target = total // k
    nums.sort(reverse=True)
    buckets = [0] * k

    def backtrack(idx):
        if idx == len(nums):
            return all(b == target for b in buckets)
        for i in range(k):
            if buckets[i] + nums[idx] <= target:
                buckets[i] += nums[idx]
                if backtrack(idx + 1):
                    return True
                buckets[i] -= nums[idx]
                if buckets[i] == 0:
                    break  # pruning: empty buckets are interchangeable
        return False

    return backtrack(0)
```

Key optimisation: sorting in descending order and breaking on empty buckets avoids exploring equivalent states.

---

### Q15. Solve the palindrome partitioning problem.

**Answer:**

Partition a string such that every substring is a palindrome.

```python
def palindrome_partition(s):
    result = []

    def is_palindrome(sub):
        return sub == sub[::-1]

    def backtrack(start, current):
        if start == len(s):
            result.append(current[:])
            return
        for end in range(start + 1, len(s) + 1):
            if is_palindrome(s[start:end]):
                current.append(s[start:end])
                backtrack(end, current)
                current.pop()

    backtrack(0, [])
    return result
```

Optimisation: precompute a palindrome table using DP for O(1) palindrome checks.

---

### Q16. Solve the letter combinations of a phone number.

**Answer:**

```python
def letter_combinations(digits):
    if not digits:
        return []
    phone = {
        '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
        '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz'
    }
    result = []

    def backtrack(idx, current):
        if idx == len(digits):
            result.append(current)
            return
        for letter in phone[digits[idx]]:
            backtrack(idx + 1, current + letter)

    backtrack(0, '')
    return result
```

Time: O(4ⁿ · n) where n is the number of digits.

---

### Q17. What is branch and bound?

**Answer:**

Branch and bound is backtracking enhanced with **bounding**: at each node, compute a bound on the best possible solution achievable from that state. If the bound is worse than the best solution found so far, prune that branch.

```python
def branch_and_bound_knapsack(weights, values, capacity):
    n = len(weights)
    best = [0]
    # Sort by value/weight ratio for better bounds
    items = sorted(range(n), key=lambda i: values[i]/weights[i], reverse=True)

    def bound(idx, weight, value):
        """Upper bound using fractional knapsack relaxation."""
        b = value
        w = weight
        for i in range(idx, n):
            j = items[i]
            if w + weights[j] <= capacity:
                w += weights[j]
                b += values[j]
            else:
                b += values[j] * (capacity - w) / weights[j]
                break
        return b

    def solve(idx, weight, value):
        if value > best[0]:
            best[0] = value
        if idx == n:
            return
        j = items[idx]
        # Branch: include item
        if weight + weights[j] <= capacity:
            solve(idx + 1, weight + weights[j], value + values[j])
        # Bound: check if excluding can beat current best
        if bound(idx + 1, weight, value) > best[0]:
            solve(idx + 1, weight, value)

    solve(0, 0, 0)
    return best[0]
```

---

### Q18. Generate all combinations of k elements from n elements.

**Answer:**

```python
def combinations(n, k):
    result = []

    def backtrack(start, current):
        if len(current) == k:
            result.append(current[:])
            return
        # Pruning: need k - len(current) more elements, so don't go past n - remaining + 1
        for i in range(start, n - (k - len(current)) + 2):
            current.append(i)
            backtrack(i + 1, current)
            current.pop()

    backtrack(1, [])
    return result
```

Time: O(C(n,k) · k). The pruning condition avoids exploring branches that cannot produce enough elements.

---

### Q19. Solve the rat in a maze problem.

**Answer:**

```python
def solve_maze(maze):
    n = len(maze)
    path = [[0] * n for _ in range(n)]

    def is_valid(r, c):
        return 0 <= r < n and 0 <= c < n and maze[r][c] == 1 and path[r][c] == 0

    def backtrack(r, c):
        if r == n - 1 and c == n - 1:
            path[r][c] = 1
            return True
        if is_valid(r, c):
            path[r][c] = 1
            for dr, dc in [(1, 0), (0, 1), (-1, 0), (0, -1)]:
                if backtrack(r + dr, c + dc):
                    return True
            path[r][c] = 0  # backtrack
        return False

    backtrack(0, 0)
    return path
```

---

### Q20. What is the time complexity of backtracking algorithms?

**Answer:**

Backtracking worst-case complexities are often exponential:

| Problem | Time complexity |
|---------|----------------|
| N-queens | O(n!) |
| Subsets | O(2ⁿ) |
| Permutations | O(n!) |
| Sudoku | O(9^(empty cells)) |
| Graph colouring | O(k^n) |
| Hamiltonian path | O(n!) |

The actual running time is usually much better due to pruning. Good pruning strategies can reduce the explored space by orders of magnitude.

---

### Q21. Solve the combination sum problem where each number can only be used once.

**Answer:**

```python
def combination_sum_2(candidates, target):
    result = []
    candidates.sort()

    def backtrack(start, current, remaining):
        if remaining == 0:
            result.append(current[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                break
            if i > start and candidates[i] == candidates[i - 1]:
                continue  # skip duplicates
            current.append(candidates[i])
            backtrack(i + 1, current, remaining - candidates[i])
            current.pop()

    backtrack(0, [], target)
    return result
```

The `i > start` check ensures we skip duplicates only at the same recursion level.

---

### Q22. Solve the Hamiltonian path problem.

**Answer:**

Find a path that visits every vertex exactly once.

```python
def hamiltonian_path(graph, n):
    path = []

    def backtrack(node, visited):
        path.append(node)
        if len(path) == n:
            return True
        for neighbour in graph[node]:
            if neighbour not in visited:
                visited.add(neighbour)
                if backtrack(neighbour, visited):
                    return True
                visited.discard(neighbour)
        path.pop()
        return False

    for start in range(n):
        path.clear()
        if backtrack(start, {start}):
            return path
    return None
```

Time: O(n!). NP-complete problem — no known polynomial-time algorithm.

---

### Q23. What is the difference between backtracking and DFS?

**Answer:**

DFS is a graph traversal strategy. Backtracking is a **problem-solving paradigm** that uses DFS on an implicit solution space tree.

| Aspect | DFS | Backtracking |
|--------|-----|-------------|
| Domain | Explicit graph/tree | Implicit solution space |
| Goal | Visit all nodes | Find valid solutions |
| Pruning | No (visits everything) | Yes (skips invalid branches) |
| State | Visited set | Current partial solution |
| Undo | Not needed | Undo choices (backtrack) |

Backtracking = DFS + pruning + state management.

---

### Q24. Solve the restore IP addresses problem.

**Answer:**

```python
def restore_ip_addresses(s):
    result = []

    def backtrack(start, parts):
        if len(parts) == 4:
            if start == len(s):
                result.append('.'.join(parts))
            return
        for length in range(1, 4):
            if start + length > len(s):
                break
            segment = s[start:start + length]
            if (segment[0] == '0' and len(segment) > 1) or int(segment) > 255:
                continue
            # Pruning: remaining digits must be enough for remaining parts
            remaining = len(s) - start - length
            remaining_parts = 3 - len(parts)
            if remaining < remaining_parts or remaining > remaining_parts * 3:
                continue
            backtrack(start + length, parts + [segment])

    backtrack(0, [])
    return result
```

---

### Q25. How do you convert a backtracking solution to an iterative one?

**Answer:**

Use an explicit stack to simulate the recursion:

```python
def subsets_iterative_stack(nums):
    result = []
    stack = [(0, [])]  # (start_index, current_subset)

    while stack:
        start, current = stack.pop()
        result.append(current[:])
        # Push choices in reverse order so they are processed in forward order
        for i in range(len(nums) - 1, start - 1, -1):
            stack.append((i + 1, current + [nums[i]]))

    return result
```

This is useful when:
- Recursion depth might cause stack overflow.
- You need more control over the traversal order.
- You want to add iterative optimisations (e.g., parallel processing).

The key idea is to push the state `(index, current_solution)` onto the stack instead of making recursive calls.
