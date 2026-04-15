# Non-Comparison Sorts

> Counting sort, radix sort, bucket sort

---

### Q1. How can we sort faster than O(n log n)?

**Answer:**

The Ω(n log n) lower bound applies only to **comparison-based** sorts. If we know something about the structure of the keys (e.g., they are integers in a bounded range), we can use **non-comparison sorts** that run in O(n) or O(nk) time.

These algorithms examine the digits or values of elements directly rather than only comparing pairs.

---

### Q2. Explain counting sort and implement it.

**Answer:**

Counting sort works for integers in a known range [0, k). It counts the occurrences of each value, then uses prefix sums to place elements in the correct positions.

```python
def counting_sort(arr, k=None):
    """Sort non-negative integers. k is the upper bound (exclusive)."""
    if not arr:
        return arr
    if k is None:
        k = max(arr) + 1
    count = [0] * k
    for x in arr:
        count[x] += 1
    # Prefix sums
    for i in range(1, k):
        count[i] += count[i - 1]
    # Build output (iterate backwards for stability)
    output = [0] * len(arr)
    for x in reversed(arr):
        count[x] -= 1
        output[count[x]] = x
    return output
```

| Property | Value |
|----------|-------|
| Time | O(n + k) |
| Space | O(n + k) |
| Stable | Yes |
| In-place | No |

---

### Q3. Why is stability important for counting sort?

**Answer:**

Stability (preserving relative order of equal keys) is critical because counting sort is often used as a **subroutine of radix sort**. Radix sort sorts by one digit at a time; if the per-digit sort is not stable, earlier digit orderings are destroyed.

The backwards iteration in the placement loop ensures stability.

---

### Q4. What are the limitations of counting sort?

**Answer:**

1. **Range dependency**: If k (the range of values) is much larger than n, the O(n + k) time and space become impractical. E.g., sorting 100 integers in range [0, 10⁹) wastes memory.

2. **Only works for discrete keys**: Cannot directly sort floating-point numbers or strings (though it can be adapted for fixed-length strings).

3. **Not in-place**: Requires O(n + k) auxiliary space.

---

### Q5. Explain radix sort and implement it.

**Answer:**

Radix sort sorts integers digit by digit, from least significant digit (LSD) to most significant digit (MSD), using a stable sort (typically counting sort) as a subroutine.

```python
def radix_sort(arr):
    if not arr:
        return arr
    max_val = max(arr)
    exp = 1
    while max_val // exp > 0:
        arr = counting_sort_by_digit(arr, exp)
        exp *= 10
    return arr

def counting_sort_by_digit(arr, exp):
    n = len(arr)
    output = [0] * n
    count = [0] * 10
    for x in arr:
        digit = (x // exp) % 10
        count[digit] += 1
    for i in range(1, 10):
        count[i] += count[i - 1]
    for x in reversed(arr):
        digit = (x // exp) % 10
        count[digit] -= 1
        output[count[digit]] = x
    return output
```

| Property | Value |
|----------|-------|
| Time | O(d · (n + b)) where d = digits, b = base |
| Space | O(n + b) |
| Stable | Yes |

---

### Q6. What is the difference between LSD and MSD radix sort?

**Answer:**

**LSD (Least Significant Digit first)**:
- Processes digits from right to left.
- Uses a stable sort at each step.
- All numbers are processed at every digit position.
- Simpler to implement.

**MSD (Most Significant Digit first)**:
- Processes digits from left to right.
- Recursively sorts each bucket by the next digit.
- Can short-circuit (no need to process further if a bucket has 0 or 1 element).
- Better for variable-length strings.
- Similar to a trie-based sort.

---

### Q7. When is radix sort faster than comparison sorts?

**Answer:**

Radix sort is O(d(n + b)) where d is the number of digits and b is the base.

For n integers in range [0, n^c) with base n: d = c digits, b = n, so time = O(c · n) = O(n) when c is constant.

Radix sort beats O(n log n) comparison sorts when:
- The number of digits d is small (constant or O(log n / log log n)).
- The base b is chosen appropriately (often b = n).

For 32-bit integers with base 256: d = 4, time = O(4 · (n + 256)) = O(n).

---

### Q8. Explain bucket sort and implement it.

**Answer:**

Bucket sort distributes elements into buckets, sorts each bucket individually, then concatenates.

```python
def bucket_sort(arr):
    """Sort floats uniformly distributed in [0, 1)."""
    if not arr:
        return arr
    n = len(arr)
    buckets = [[] for _ in range(n)]
    for x in arr:
        bucket_idx = int(n * x)
        buckets[bucket_idx].append(x)
    for bucket in buckets:
        bucket.sort()  # insertion sort is typical for small buckets
    result = []
    for bucket in buckets:
        result.extend(bucket)
    return result
```

| Property | Value |
|----------|-------|
| Average time | O(n) (uniform distribution) |
| Worst time | O(n²) (all in one bucket) |
| Space | O(n) |
| Stable | Yes (if inner sort is stable) |

---

### Q9. What distribution assumption does bucket sort require?

**Answer:**

Bucket sort achieves O(n) average time when the input is **uniformly distributed** (or approximately so). Under uniform distribution, each bucket gets O(1) elements on average, and sorting each bucket is O(1).

If the distribution is highly skewed, most elements land in a few buckets, and the algorithm degrades to O(n²) (or O(n log n) if the inner sort is merge sort).

---

### Q10. How would you sort a large list of strings using radix sort?

**Answer:**

Use **MSD radix sort** on characters from left to right:

1. Group strings by their first character.
2. Recursively sort each group by the second character, and so on.
3. Handle variable-length strings by treating "end of string" as a character smaller than all others.

This is essentially a **trie-based sort**. Time: O(total characters across all strings), which is optimal since every character must be examined.

```python
def msd_radix_sort(strings, depth=0):
    if len(strings) <= 1:
        return strings
    buckets = {}
    done = []
    for s in strings:
        if depth >= len(s):
            done.append(s)
        else:
            buckets.setdefault(s[depth], []).append(s)
    result = done[:]
    for ch in sorted(buckets.keys()):
        result.extend(msd_radix_sort(buckets[ch], depth + 1))
    return result
```

---

### Q11. Can radix sort handle negative numbers?

**Answer:**

Yes, with modifications:

1. **Offset method**: Add the absolute value of the minimum to all elements, radix sort, then subtract back.

2. **Sign-based**: Separate negatives and positives, radix sort each group, then concatenate (reversed negatives first).

```python
def radix_sort_with_negatives(arr):
    negatives = [-x for x in arr if x < 0]
    positives = [x for x in arr if x >= 0]
    sorted_neg = radix_sort(negatives)
    sorted_pos = radix_sort(positives)
    return [-x for x in reversed(sorted_neg)] + sorted_pos
```

---

### Q12. What is pigeonhole sort?

**Answer:**

A variant of counting sort where each "pigeonhole" (bucket) holds elements with the same key. Useful when the range of keys k is approximately equal to n.

```python
def pigeonhole_sort(arr):
    min_val, max_val = min(arr), max(arr)
    size = max_val - min_val + 1
    holes = [[] for _ in range(size)]
    for x in arr:
        holes[x - min_val].append(x)
    result = []
    for hole in holes:
        result.extend(hole)
    return result
```

Time: O(n + k), Space: O(n + k). Stable.

---

### Q13. What is the time complexity of radix sort for sorting n integers, each with d digits in base b?

**Answer:**

Each pass of counting sort (one per digit) is O(n + b). There are d passes.

Total: **O(d(n + b))**.

Optimal choice of b: If integers are in range [0, n^c), set b = n, then d = c, and time = O(cn) = O(n) for constant c.

For w-bit integers with base 2^r: d = w/r passes, each O(n + 2^r). Minimise over r: optimal r ≈ log n, giving O(wn/log n).

---

### Q14. Compare counting sort, radix sort, and bucket sort.

**Answer:**

| Algorithm | Input type | Time | Space | Stable |
|-----------|-----------|------|-------|--------|
| Counting sort | Integers in [0, k) | O(n + k) | O(n + k) | Yes |
| Radix sort | Integers / fixed-width keys | O(d(n + b)) | O(n + b) | Yes |
| Bucket sort | Uniformly distributed values | O(n) avg, O(n²) worst | O(n) | Yes |

- Use **counting sort** for small integer ranges.
- Use **radix sort** for larger integer ranges or fixed-width keys.
- Use **bucket sort** for floating-point values with known distribution.

---

### Q15. Implement a radix sort that uses base 256 to sort 32-bit integers.

**Answer:**

```python
def radix_sort_base256(arr):
    """Sort 32-bit non-negative integers using base-256 radix sort."""
    for byte_idx in range(4):  # 4 bytes in a 32-bit integer
        count = [0] * 256
        for x in arr:
            byte_val = (x >> (8 * byte_idx)) & 0xFF
            count[byte_val] += 1
        # Prefix sums
        for i in range(1, 256):
            count[i] += count[i - 1]
        output = [0] * len(arr)
        for x in reversed(arr):
            byte_val = (x >> (8 * byte_idx)) & 0xFF
            count[byte_val] -= 1
            output[count[byte_val]] = x
        arr = output
    return arr
```

Only 4 passes, each O(n + 256) = O(n). Total: **O(n)** for 32-bit integers.

---

### Q16. Can bucket sort be made worst-case O(n log n)?

**Answer:**

Yes. If you use a O(n log n) sort (like merge sort) within each bucket instead of insertion sort, the worst case becomes O(n log n) regardless of distribution.

With uniform distribution, the expected bucket size is O(1), so even insertion sort gives O(n) expected time.

---

### Q17. What is flash sort?

**Answer:**

Flash sort is a distribution sort that:

1. Estimates where each element belongs using its value (like bucket sort).
2. Uses in-place permutation cycles to move elements to their approximate positions.
3. Finishes with insertion sort on the nearly-sorted result.

Average: O(n). Worst: O(n²). Space: O(n) for classification array but O(1) for rearrangement.

---

### Q18. How would you sort 1 million 8-digit phone numbers?

**Answer:**

Use **radix sort** with base 10 (or base 100/1000 for fewer passes):

- 8 digits, base 10: 8 passes of counting sort, each O(n + 10) = O(n).
- Total: O(8n) = O(n).

Alternatively, base 10000: 2 passes of counting sort, each O(n + 10000) = O(n).

Much faster than comparison-based O(n log n) for n = 10⁶.

---

### Q19. Explain the relationship between radix sort and tries.

**Answer:**

MSD radix sort is conceptually equivalent to inserting all keys into a **trie** and then reading them out in order via a depth-first traversal.

- Each level of the trie corresponds to one digit position.
- Each branch corresponds to a digit value.
- In-order traversal of the trie yields the sorted sequence.

Both have O(d · n) time complexity where d is the key length.

---

### Q20. What is a hybrid approach combining comparison and non-comparison sorts?

**Answer:**

1. **Radix sort + insertion sort**: Use radix sort for most digits, then insertion sort for the final pass (exploiting nearly-sorted order).

2. **Bucket sort + comparison sort**: Distribute into buckets, sort each bucket with quicksort or insertion sort.

3. **Spread sort** (Boost library): Chooses between radix sort and comparison sort based on the number of elements and key size.

These hybrids often outperform pure approaches by combining theoretical advantages with practical cache behaviour.

---

### Q21. Can counting sort be done in-place?

**Answer:**

A standard counting sort requires O(n + k) auxiliary space. However, a variant called **cycle sort by counting** can achieve in-place sorting for integer keys:

1. Build the count array.
2. Compute prefix sums to determine final positions.
3. Use cycle-leader iteration to place each element directly.

This is complex to implement and rarely used in practice.

---

### Q22. How does American Flag sort work?

**Answer:**

American Flag sort is an **in-place MSD radix sort**:

1. Count occurrences of each digit value (like counting sort).
2. Compute prefix sums to determine bucket boundaries.
3. Swap elements into their correct bucket positions in-place.
4. Recursively sort each bucket by the next digit.

It avoids the O(n) auxiliary space of standard radix sort. Used in practice for sorting strings.

---

### Q23. What is the space-time trade-off in choosing the radix for radix sort?

**Answer:**

For sorting n w-bit numbers with radix r:
- **Time**: O((w/log r) · (n + r)) — more digits with smaller radix, fewer with larger.
- **Space**: O(n + r) — larger radix needs bigger counting arrays.

The optimal radix balances these: r ≈ n gives O(w · n / log n) time with O(n) space. A very large radix (r = 2^w) degenerates to counting sort with O(2^w) space.

---

### Q24. Sort an array of dates (DD/MM/YYYY) in O(n) time.

**Answer:**

Use radix sort on three keys: year, month, day (LSD order):

```python
def sort_dates(dates):
    """dates is a list of (day, month, year) tuples."""
    # Sort by day first (LSD), then month, then year
    dates = counting_sort_by_key(dates, key=lambda d: d[0], k=32)
    dates = counting_sort_by_key(dates, key=lambda d: d[1], k=13)
    dates = counting_sort_by_key(dates, key=lambda d: d[2], k=10000)
    return dates

def counting_sort_by_key(arr, key, k):
    count = [0] * k
    for x in arr:
        count[key(x)] += 1
    for i in range(1, k):
        count[i] += count[i - 1]
    output = [None] * len(arr)
    for x in reversed(arr):
        count[key(x)] -= 1
        output[count[key(x)]] = x
    return output
```

Three passes, each O(n + k). Total: O(n).

---

### Q25. When should you NOT use non-comparison sorts?

**Answer:**

1. **Unknown key distribution**: Bucket sort needs distribution knowledge.
2. **Very large key space**: Counting sort with k >> n wastes space.
3. **Complex keys**: Objects with complex comparison logic (not easily decomposed into digits).
4. **Small n**: The overhead of non-comparison sorts may exceed comparison sort for small inputs.
5. **Need adaptivity**: Non-comparison sorts don't benefit from partially sorted input.

In most general-purpose libraries, Timsort or introsort (comparison-based) is the default because they handle all cases well.
