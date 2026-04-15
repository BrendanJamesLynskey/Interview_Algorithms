# Searching

> Binary search, interpolation search, search in rotated arrays

---

### Q1. Implement binary search iteratively.

**Answer:**

```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2  # avoid overflow
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

Time: O(log n). Space: O(1).

The expression `lo + (hi - lo) // 2` avoids integer overflow that `(lo + hi) // 2` can cause in languages with fixed-width integers.

---

### Q2. Implement binary search recursively.

**Answer:**

```python
def binary_search_recursive(arr, target, lo=0, hi=None):
    if hi is None:
        hi = len(arr) - 1
    if lo > hi:
        return -1
    mid = lo + (hi - lo) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, hi)
    else:
        return binary_search_recursive(arr, target, lo, mid - 1)
```

Time: O(log n). Space: O(log n) for the call stack.

---

### Q3. What are the common pitfalls in implementing binary search?

**Answer:**

1. **Off-by-one errors**: Using `lo < hi` vs `lo <= hi` — the correct choice depends on the invariant.
2. **Integer overflow**: `(lo + hi)` can overflow; use `lo + (hi - lo) // 2`.
3. **Infinite loops**: Forgetting to update `lo` or `hi`, or setting `hi = mid` when it should be `mid - 1`.
4. **Wrong boundary updates**: `lo = mid` can cause infinite loops when `hi - lo == 1`.
5. **Not checking preconditions**: The array must be sorted.

---

### Q4. Find the first occurrence of a target in a sorted array.

**Answer:**

```python
def first_occurrence(arr, target):
    lo, hi = 0, len(arr) - 1
    result = -1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] == target:
            result = mid
            hi = mid - 1  # keep searching left
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return result
```

When we find the target, we record it and continue searching the left half for an earlier occurrence.

---

### Q5. Find the last occurrence of a target in a sorted array.

**Answer:**

```python
def last_occurrence(arr, target):
    lo, hi = 0, len(arr) - 1
    result = -1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] == target:
            result = mid
            lo = mid + 1  # keep searching right
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return result
```

---

### Q6. Implement `bisect_left` and `bisect_right` (lower and upper bound).

**Answer:**

```python
def bisect_left(arr, target):
    """Index of the first element >= target."""
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return lo

def bisect_right(arr, target):
    """Index of the first element > target."""
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] <= target:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

The number of elements equal to `target` is `bisect_right(arr, target) - bisect_left(arr, target)`.

---

### Q7. Search in a rotated sorted array (no duplicates).

**Answer:**

A rotated sorted array like `[4, 5, 6, 7, 0, 1, 2]` has one inflection point. At each step, one half is always sorted.

```python
def search_rotated(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] == target:
            return mid
        # Left half is sorted
        if arr[lo] <= arr[mid]:
            if arr[lo] <= target < arr[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        # Right half is sorted
        else:
            if arr[mid] < target <= arr[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1
```

Time: O(log n).

---

### Q8. Search in a rotated sorted array with duplicates.

**Answer:**

Duplicates break the `arr[lo] <= arr[mid]` check. When `arr[lo] == arr[mid]`, we cannot determine which half is sorted. Handle this by incrementing `lo`.

```python
def search_rotated_dups(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] == target:
            return mid
        if arr[lo] == arr[mid]:
            lo += 1  # can't determine sorted half
            continue
        if arr[lo] <= arr[mid]:
            if arr[lo] <= target < arr[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:
            if arr[mid] < target <= arr[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1
```

Worst case: O(n) (all duplicates). Average: O(log n).

---

### Q9. Find the minimum element in a rotated sorted array.

**Answer:**

```python
def find_min_rotated(arr):
    lo, hi = 0, len(arr) - 1
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] > arr[hi]:
            lo = mid + 1  # minimum is in right half
        else:
            hi = mid  # minimum is at mid or left of mid
    return arr[lo]
```

Time: O(log n). The key insight is comparing `arr[mid]` with `arr[hi]`.

---

### Q10. What is interpolation search?

**Answer:**

Interpolation search estimates the position of the target using linear interpolation, assuming values are uniformly distributed.

```python
def interpolation_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi and arr[lo] <= target <= arr[hi]:
        if arr[lo] == arr[hi]:
            return lo if arr[lo] == target else -1
        # Estimate position
        pos = lo + ((target - arr[lo]) * (hi - lo)) // (arr[hi] - arr[lo])
        if arr[pos] == target:
            return pos
        elif arr[pos] < target:
            lo = pos + 1
        else:
            hi = pos - 1
    return -1
```

- **Uniform distribution**: O(log log n) average.
- **Worst case**: O(n) (non-uniform distribution).

---

### Q11. Binary search on the answer: find the square root of n (integer).

**Answer:**

```python
def integer_sqrt(n):
    if n < 0:
        raise ValueError("Negative input")
    lo, hi = 0, n
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if mid * mid == n:
            return mid
        elif mid * mid < n:
            lo = mid + 1
        else:
            hi = mid - 1
    return hi  # floor of sqrt(n)
```

Time: O(log n).

---

### Q12. Find the peak element in an array.

**Answer:**

A peak element is greater than its neighbours. Use binary search on the "slope".

```python
def find_peak(arr):
    lo, hi = 0, len(arr) - 1
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] < arr[mid + 1]:
            lo = mid + 1  # peak is to the right
        else:
            hi = mid  # peak is at mid or to the left
    return lo
```

Time: O(log n). Works because if `arr[mid] < arr[mid+1]`, there must be a peak to the right (the array eventually decreases or reaches the boundary).

---

### Q13. Binary search on a 2D sorted matrix.

**Answer:**

Given an m x n matrix where each row is sorted and the first element of each row is greater than the last element of the previous row:

```python
def search_matrix(matrix, target):
    if not matrix:
        return False
    m, n = len(matrix), len(matrix[0])
    lo, hi = 0, m * n - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        val = matrix[mid // n][mid % n]
        if val == target:
            return True
        elif val < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return False
```

Time: O(log(mn)).

---

### Q14. Search in a row-wise and column-wise sorted matrix.

**Answer:**

Each row sorted left to right, each column sorted top to bottom. Start from top-right corner.

```python
def search_sorted_matrix(matrix, target):
    if not matrix:
        return False
    row, col = 0, len(matrix[0]) - 1
    while row < len(matrix) and col >= 0:
        if matrix[row][col] == target:
            return True
        elif matrix[row][col] > target:
            col -= 1
        else:
            row += 1
    return False
```

Time: O(m + n). This is the **staircase search**.

---

### Q15. Find the first bad version (binary search on a predicate).

**Answer:**

Given n versions [1, ..., n] and an API `is_bad(version)`, find the first bad version. Once a version is bad, all subsequent versions are bad.

```python
def first_bad_version(n):
    lo, hi = 1, n
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if is_bad(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

Time: O(log n). This pattern generalises to any monotonic predicate.

---

### Q16. Find the median of two sorted arrays in O(log(min(m, n))).

**Answer:**

```python
def find_median_sorted_arrays(nums1, nums2):
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1
    m, n = len(nums1), len(nums2)
    lo, hi = 0, m
    while lo <= hi:
        i = (lo + hi) // 2
        j = (m + n + 1) // 2 - i
        left1 = nums1[i - 1] if i > 0 else float('-inf')
        right1 = nums1[i] if i < m else float('inf')
        left2 = nums2[j - 1] if j > 0 else float('-inf')
        right2 = nums2[j] if j < n else float('inf')
        if left1 <= right2 and left2 <= right1:
            if (m + n) % 2 == 0:
                return (max(left1, left2) + min(right1, right2)) / 2
            else:
                return max(left1, left2)
        elif left1 > right2:
            hi = i - 1
        else:
            lo = i + 1
```

Time: O(log(min(m, n))).

---

### Q17. Explain exponential search (galloping search).

**Answer:**

Exponential search finds the range where the target lies, then uses binary search within that range. Useful for unbounded or very large sorted arrays.

```python
def exponential_search(arr, target):
    if arr[0] == target:
        return 0
    bound = 1
    while bound < len(arr) and arr[bound] <= target:
        bound *= 2
    lo = bound // 2
    hi = min(bound, len(arr) - 1)
    return binary_search_range(arr, target, lo, hi)
```

Time: O(log i) where i is the position of the target. Better than binary search when the target is near the beginning.

---

### Q18. Implement ternary search for finding the maximum of a unimodal function.

**Answer:**

```python
def ternary_search(f, lo, hi, epsilon=1e-9):
    """Find x that maximises f(x) on [lo, hi] where f is unimodal."""
    while hi - lo > epsilon:
        m1 = lo + (hi - lo) / 3
        m2 = hi - (hi - lo) / 3
        if f(m1) < f(m2):
            lo = m1
        else:
            hi = m2
    return (lo + hi) / 2
```

Time: O(log((hi - lo) / epsilon)). Each iteration reduces the search space by 1/3.

Note: Binary search on the derivative (if available) is more efficient with a factor of log(3/2)/log(2) ≈ 1.58x fewer iterations.

---

### Q19. Find the kth smallest element in a sorted matrix.

**Answer:**

Binary search on the value range, counting how many elements are ≤ mid.

```python
def kth_smallest_matrix(matrix, k):
    n = len(matrix)
    lo, hi = matrix[0][0], matrix[n - 1][n - 1]
    while lo < hi:
        mid = lo + (hi - lo) // 2
        count = count_less_equal(matrix, mid)
        if count < k:
            lo = mid + 1
        else:
            hi = mid
    return lo

def count_less_equal(matrix, target):
    n = len(matrix)
    count = 0
    row, col = n - 1, 0
    while row >= 0 and col < n:
        if matrix[row][col] <= target:
            count += row + 1
            col += 1
        else:
            row -= 1
    return count
```

Time: O(n · log(max - min)).

---

### Q20. What is the difference between binary search and two pointers?

**Answer:**

| Aspect | Binary search | Two pointers |
|--------|--------------|--------------|
| Data | Sorted array or monotonic predicate | Sorted array or sequence |
| Pointers | lo and hi converging to answer | Often start at both ends or same end |
| Reduces by | Half each step | One element each step |
| Complexity | O(log n) | O(n) |
| Use case | Finding a value or threshold | Finding pairs, partitioning |

Example: Finding if two numbers sum to target — two pointers is O(n), while binary search for each element is O(n log n).

---

### Q21. Search in an infinite sorted array.

**Answer:**

Use exponential search: double the search bound until you overshoot, then binary search.

```python
def search_infinite(arr, target):
    """arr is conceptually infinite and sorted."""
    bound = 1
    while arr[bound] < target:
        bound *= 2
    lo, hi = bound // 2, bound
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

Time: O(log p) where p is the position of the target.

---

### Q22. Binary search with floating-point numbers: find the cube root.

**Answer:**

```python
def cube_root(n, epsilon=1e-10):
    lo, hi = 0, max(1, abs(n))
    while hi - lo > epsilon:
        mid = (lo + hi) / 2
        if mid ** 3 < abs(n):
            lo = mid
        else:
            hi = mid
    result = (lo + hi) / 2
    return result if n >= 0 else -result
```

Use a fixed number of iterations (e.g., 100) instead of epsilon comparison to avoid floating-point issues.

---

### Q23. Find the smallest missing positive integer in a sorted array.

**Answer:**

```python
def smallest_missing_positive(arr):
    """arr is sorted and contains positive integers."""
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] > mid + 1:  # gap exists in left half
            hi = mid - 1
        else:
            lo = mid + 1
    return lo + 1
```

Time: O(log n). We compare `arr[mid]` with `mid + 1` (the expected value if no numbers are missing).

---

### Q24. What is fractional cascading?

**Answer:**

A technique for speeding up binary searches across multiple sorted lists. Instead of doing k binary searches (one per list) in O(k log n) time, fractional cascading preprocesses the lists so that after the first binary search in O(log n), each subsequent search takes O(1).

Total: **O(log n + k)** instead of O(k log n).

Used in computational geometry (e.g., layered range trees).

---

### Q25. Implement Python's `bisect` module usage for common patterns.

**Answer:**

```python
import bisect

# Find insertion point (leftmost position)
arr = [1, 3, 5, 5, 5, 7, 9]
idx = bisect.bisect_left(arr, 5)   # 2 (first 5)
idx = bisect.bisect_right(arr, 5)  # 5 (after last 5)

# Count occurrences of value
count = bisect.bisect_right(arr, 5) - bisect.bisect_left(arr, 5)  # 3

# Check if value exists
def contains(arr, target):
    idx = bisect.bisect_left(arr, target)
    return idx < len(arr) and arr[idx] == target

# Insert while maintaining sorted order
bisect.insort_left(arr, 4)  # arr = [1, 3, 4, 5, 5, 5, 7, 9]

# Find closest value
def closest(arr, target):
    idx = bisect.bisect_left(arr, target)
    if idx == 0:
        return arr[0]
    if idx == len(arr):
        return arr[-1]
    if target - arr[idx - 1] <= arr[idx] - target:
        return arr[idx - 1]
    return arr[idx]
```

The `bisect` module is implemented in C for performance. Always prefer it over hand-written binary search in production Python code.
