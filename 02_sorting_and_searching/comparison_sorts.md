# Comparison Sorts

> Merge sort, quicksort, heapsort, lower bounds

---

### Q1. What is a comparison sort?

**Answer:**

A comparison sort determines the order of elements solely by comparing pairs of elements using a comparison operator (e.g., ≤). It cannot inspect the values of elements directly. Examples include merge sort, quicksort, heapsort, and insertion sort.

The key theoretical result is that **any comparison sort must make Ω(n log n) comparisons** in the worst case.

---

### Q2. Prove the Ω(n log n) lower bound for comparison-based sorting.

**Answer:**

A comparison sort can be modelled as a **decision tree** where each internal node is a comparison and each leaf is a permutation of the input.

- There are n! possible permutations, so the tree needs at least n! leaves.
- A binary tree of height h has at most 2^h leaves.
- Therefore 2^h ≥ n!, so h ≥ log₂(n!).
- By Stirling's approximation: log₂(n!) = Θ(n log n).

**Any comparison sort requires Ω(n log n) comparisons.**

---

### Q3. Explain merge sort and its complexity.

**Answer:**

Merge sort divides the array in half, recursively sorts each half, then merges the two sorted halves.

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

| Case | Time | Space |
|------|------|-------|
| Best | O(n log n) | O(n) |
| Average | O(n log n) | O(n) |
| Worst | O(n log n) | O(n) |

Merge sort is **stable** and **not in-place** (requires O(n) auxiliary space).

---

### Q4. Explain quicksort and analyse its complexity.

**Answer:**

Quicksort picks a pivot, partitions the array so elements less than the pivot come before it and elements greater come after, then recursively sorts each partition.

```python
def quicksort(arr, lo=0, hi=None):
    if hi is None:
        hi = len(arr) - 1
    if lo < hi:
        pivot_idx = partition(arr, lo, hi)
        quicksort(arr, lo, pivot_idx - 1)
        quicksort(arr, pivot_idx + 1, hi)

def partition(arr, lo, hi):
    pivot = arr[hi]
    i = lo
    for j in range(lo, hi):
        if arr[j] < pivot:
            arr[i], arr[j] = arr[j], arr[i]
            i += 1
    arr[i], arr[hi] = arr[hi], arr[i]
    return i
```

| Case | Time | Space |
|------|------|-------|
| Best | O(n log n) | O(log n) |
| Average | O(n log n) | O(log n) |
| Worst | O(n²) | O(n) |

Worst case occurs when the pivot is always the minimum or maximum. Randomised pivot selection gives O(n log n) expected time.

---

### Q5. What is the Lomuto partition scheme vs the Hoare partition scheme?

**Answer:**

**Lomuto** (shown in Q4): Uses the last element as pivot. Maintains one pointer scanning left to right. Simpler but makes more swaps.

**Hoare**: Uses two pointers starting from opposite ends, moving inward until they find elements on the wrong side and swapping them. More efficient in practice (about 3x fewer swaps on average).

```python
def hoare_partition(arr, lo, hi):
    pivot = arr[lo]
    i, j = lo - 1, hi + 1
    while True:
        i += 1
        while arr[i] < pivot:
            i += 1
        j -= 1
        while arr[j] > pivot:
            j -= 1
        if i >= j:
            return j
        arr[i], arr[j] = arr[j], arr[i]
```

---

### Q6. How does heapsort work?

**Answer:**

1. Build a max-heap from the array in O(n) time.
2. Repeatedly extract the maximum (swap root with last element, reduce heap size, sift down).

```python
def heapsort(arr):
    n = len(arr)
    # Build max heap
    for i in range(n // 2 - 1, -1, -1):
        sift_down(arr, i, n)
    # Extract elements
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        sift_down(arr, 0, i)

def sift_down(arr, i, size):
    largest = i
    left, right = 2 * i + 1, 2 * i + 2
    if left < size and arr[left] > arr[largest]:
        largest = left
    if right < size and arr[right] > arr[largest]:
        largest = right
    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        sift_down(arr, largest, size)
```

| Case | Time | Space |
|------|------|-------|
| All cases | O(n log n) | O(1) |

Heapsort is **in-place** but **not stable**.

---

### Q7. Compare merge sort, quicksort, and heapsort.

**Answer:**

| Property | Merge sort | Quicksort | Heapsort |
|----------|-----------|-----------|----------|
| Best case | O(n log n) | O(n log n) | O(n log n) |
| Average case | O(n log n) | O(n log n) | O(n log n) |
| Worst case | O(n log n) | O(n²) | O(n log n) |
| Space | O(n) | O(log n) | O(1) |
| Stable | Yes | No (typically) | No |
| In-place | No | Yes | Yes |
| Cache performance | Good (sequential) | Excellent | Poor (jumps around heap) |

In practice, quicksort is usually fastest due to cache efficiency and low constant factors.

---

### Q8. What is insertion sort and when is it preferred?

**Answer:**

Insertion sort builds the sorted array one element at a time by inserting each element into its correct position.

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
```

- **Best case**: O(n) when the array is already sorted.
- **Worst case**: O(n²).
- **Preferred when**: n is small (< ~50), or the array is nearly sorted. Often used as the base case for merge sort or quicksort (Timsort uses it).

---

### Q9. What is Timsort?

**Answer:**

Timsort is a hybrid sorting algorithm (used by Python's `sorted()` and `list.sort()`) that combines:

1. **Insertion sort** for small subsequences (called "runs").
2. **Merge sort** to combine runs.

Key features:
- Detects and exploits existing order in the data (natural runs).
- Guarantees O(n log n) worst case with O(n) space.
- Stable.
- Empirically very fast on real-world data.

---

### Q10. What is the three-way partition (Dutch National Flag)?

**Answer:**

Partitions an array into three groups: elements less than, equal to, and greater than the pivot. Useful when there are many duplicate keys.

```python
def three_way_partition(arr, lo, hi):
    pivot = arr[lo]
    lt, i, gt = lo, lo, hi
    while i <= gt:
        if arr[i] < pivot:
            arr[lt], arr[i] = arr[i], arr[lt]
            lt += 1
            i += 1
        elif arr[i] > pivot:
            arr[i], arr[gt] = arr[gt], arr[i]
            gt -= 1
        else:
            i += 1
    return lt, gt
```

This makes quicksort O(n log n) even with many duplicates (avoids the O(n²) trap).

---

### Q11. What is an in-place sorting algorithm?

**Answer:**

An in-place sort uses only O(1) auxiliary space (or O(log n) for the recursion stack). It rearranges elements within the input array.

- **In-place**: Quicksort, heapsort, insertion sort, selection sort.
- **Not in-place**: Merge sort (standard), counting sort.

Note: Some define "in-place" as O(log n) auxiliary space to allow for recursion stacks.

---

### Q12. What is a stable sort and why does it matter?

**Answer:**

A stable sort preserves the **relative order of elements with equal keys**. If two elements have the same sort key, they appear in the same order in the output as in the input.

This matters when sorting by multiple criteria (e.g., sort by name then by age — stability ensures people with the same age remain sorted by name).

**Stable**: Merge sort, insertion sort, Timsort, bubble sort.
**Unstable**: Quicksort, heapsort, selection sort.

---

### Q13. Implement quickselect to find the k-th smallest element.

**Answer:**

Quickselect uses the partition step of quicksort but only recurses into one side.

```python
import random

def quickselect(arr, k):
    """Find the k-th smallest element (0-indexed)."""
    if len(arr) == 1:
        return arr[0]
    pivot = random.choice(arr)
    lows = [x for x in arr if x < pivot]
    highs = [x for x in arr if x > pivot]
    pivots = [x for x in arr if x == pivot]
    if k < len(lows):
        return quickselect(lows, k)
    elif k < len(lows) + len(pivots):
        return pivot
    else:
        return quickselect(highs, k - len(lows) - len(pivots))
```

- **Average case**: O(n).
- **Worst case**: O(n²), but O(n) with median-of-medians pivot.

---

### Q14. What is the median-of-medians algorithm?

**Answer:**

A deterministic O(n) algorithm for finding the k-th smallest element:

1. Divide the array into groups of 5.
2. Find the median of each group (O(n)).
3. Recursively find the median of these medians.
4. Use this "pivot" to partition and recurse.

The pivot guarantees that at least 30% of elements are on each side, giving the recurrence T(n) = T(n/5) + T(7n/10) + O(n), which solves to **O(n)**.

---

### Q15. How does Shell sort work?

**Answer:**

Shell sort generalises insertion sort by comparing elements that are far apart, then progressively reducing the gap.

```python
def shell_sort(arr):
    n = len(arr)
    gap = n // 2
    while gap > 0:
        for i in range(gap, n):
            temp = arr[i]
            j = i
            while j >= gap and arr[j - gap] > temp:
                arr[j] = arr[j - gap]
                j -= gap
            arr[j] = temp
        gap //= 2
```

Complexity depends on the gap sequence. With the Knuth sequence (1, 4, 13, ...), it is O(n^(3/2)). Best known gap sequences achieve O(n log² n).

---

### Q16. What is an external sort?

**Answer:**

External sorting is used when data is too large to fit in memory. The standard approach is **external merge sort**:

1. Read chunks that fit in memory, sort each chunk, write sorted chunks to disk.
2. Merge sorted chunks using a k-way merge (often with a min-heap).

Complexity: O(n/B · log_{M/B}(n/B)) I/O operations, where B is the block size and M is the memory size.

---

### Q17. What sorting algorithm does Python use internally?

**Answer:**

Python uses **Timsort** (since Python 2.3). Key facts:

- Worst-case: O(n log n) time, O(n) space.
- Stable.
- Adaptive: O(n) on nearly sorted data.
- Minimum run length is typically 32-64; uses binary insertion sort for small runs.
- Merging strategy ensures the merge tree is balanced.

---

### Q18. How would you sort a linked list efficiently?

**Answer:**

**Merge sort** is ideal for linked lists because:
- It doesn't require random access (unlike quicksort's partition).
- The merge step can be done in O(1) space for linked lists (no auxiliary array needed).

```python
def sort_list(head):
    if not head or not head.next:
        return head
    # Split in half using slow/fast pointers
    slow, fast = head, head.next
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    mid = slow.next
    slow.next = None
    left = sort_list(head)
    right = sort_list(mid)
    return merge_lists(left, right)
```

Time: O(n log n). Space: O(log n) for recursion stack.

---

### Q19. What is the best sorting algorithm for nearly sorted data?

**Answer:**

**Insertion sort** runs in O(nk) time when each element is at most k positions from its sorted position. For small k, this is O(n).

**Timsort** also excels on nearly sorted data because it detects existing runs.

For data where each element is at most k positions away, a **min-heap of size k+1** can sort in O(n log k) time.

---

### Q20. Explain counting inversions using merge sort.

**Answer:**

An **inversion** is a pair (i, j) where i < j but arr[i] > arr[j]. Modified merge sort counts inversions during the merge step.

```python
def count_inversions(arr):
    if len(arr) <= 1:
        return arr, 0
    mid = len(arr) // 2
    left, left_inv = count_inversions(arr[:mid])
    right, right_inv = count_inversions(arr[mid:])
    merged, split_inv = merge_count(left, right)
    return merged, left_inv + right_inv + split_inv

def merge_count(left, right):
    result = []
    inversions = 0
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            inversions += len(left) - i  # all remaining left elements are inversions
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result, inversions
```

Time: O(n log n).

---

### Q21. How do you sort when memory is extremely limited?

**Answer:**

Use an **in-place** algorithm with O(1) auxiliary space:

- **Heapsort**: O(n log n) guaranteed, O(1) space.
- **In-place merge sort**: Possible but complex, with higher constant factors.
- **Block sort** (WikiSort): In-place, stable, O(n log n). Combines insertion sort with merge sort using internal buffering.

---

### Q22. What is introsort?

**Answer:**

Introsort (introspective sort) is a hybrid:

1. Start with **quicksort**.
2. If recursion depth exceeds 2·log₂(n), switch to **heapsort** (to guarantee O(n log n) worst case).
3. For small subarrays (typically n < 16), switch to **insertion sort**.

Used by C++ `std::sort`. Guarantees O(n log n) worst case with quicksort's practical speed.

---

### Q23. Can you sort in O(n log n) time and O(1) space while maintaining stability?

**Answer:**

This is a difficult open problem in practice:

- Merge sort is stable but uses O(n) space.
- Heapsort is O(1) space but unstable.
- **Block merge sort** (e.g., WikiSort, GrailSort) achieves O(n log n) time, O(1) space, and stability, but with high constant factors.

In practice, Timsort (O(n) space, stable) is preferred.

---

### Q24. What is the best, average, and worst case for bubble sort?

**Answer:**

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:
            break
```

| Case | Time |
|------|------|
| Best (already sorted) | O(n) |
| Average | O(n²) |
| Worst (reverse sorted) | O(n²) |

Bubble sort is stable and in-place but almost never used in practice.

---

### Q25. What is the difference between adaptive and non-adaptive sorting algorithms?

**Answer:**

- **Adaptive**: Takes advantage of existing order. Runs faster on partially sorted inputs. Examples: Insertion sort (O(n) on sorted data), Timsort, natural merge sort.

- **Non-adaptive**: Performance is independent of initial order. Examples: Heapsort, standard merge sort (always O(n log n) regardless of input order).

Adaptive algorithms are preferred when inputs are likely to be partially sorted.
