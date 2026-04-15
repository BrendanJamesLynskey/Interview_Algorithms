# Quiz — Complexity, Sorting, and Searching

> Test your knowledge of asymptotic analysis, recurrences, sorting algorithms, and searching techniques.

**Instructions:** Answer each question before revealing the solution. Time yourself — aim for 1-2 minutes per question.

---

### Q1. What is the time complexity of the following code?

```python
for i in range(n):
    for j in range(n):
        for k in range(n):
            print(i, j, k)
```

<details>
<summary>Answer</summary>

**O(n³)**. Three nested loops, each running n times.

</details>

---

### Q2. True or False: O(2n) = O(n).

<details>
<summary>Answer</summary>

**True.** Big-O ignores constant factors. 2n ≤ 2n for all n, so with c = 2, the definition is satisfied.

</details>

---

### Q3. Solve T(n) = 4T(n/2) + n² using the Master Theorem.

<details>
<summary>Answer</summary>

a = 4, b = 2, d = 2. log₂(4) = 2 = d.

Case 2: **T(n) = O(n² log n)**.

</details>

---

### Q4. Which sorting algorithm is used by Python's `sorted()` function?

<details>
<summary>Answer</summary>

**Timsort** — a hybrid of merge sort and insertion sort. It is stable, adaptive, and has O(n log n) worst-case time.

</details>

---

### Q5. What is the best-case time complexity of quicksort?

<details>
<summary>Answer</summary>

**O(n log n)** — when the pivot always divides the array into two roughly equal halves.

</details>

---

### Q6. Is heapsort stable? Is it in-place?

<details>
<summary>Answer</summary>

Heapsort is **not stable** but is **in-place** (O(1) auxiliary space).

</details>

---

### Q7. What is the amortised time complexity of `list.append()` in Python?

<details>
<summary>Answer</summary>

**O(1) amortised.** Most appends are O(1). Occasionally the array is resized (doubled), costing O(n), but this averages out to O(1) per append over n operations.

</details>

---

### Q8. Can counting sort handle floating-point numbers directly?

<details>
<summary>Answer</summary>

**No.** Counting sort requires discrete, bounded integer keys. For floating-point numbers, use **bucket sort** instead.

</details>

---

### Q9. What is the time complexity of radix sort for n 32-bit integers using base 256?

<details>
<summary>Answer</summary>

**O(n).** With base 256, there are 4 digits (32/8). Each pass is O(n + 256) = O(n). Total: 4 · O(n) = O(n).

</details>

---

### Q10. What is the worst-case time complexity of binary search?

<details>
<summary>Answer</summary>

**O(log n).** The search space is halved each step. After log₂ n steps, one element remains.

</details>

---

### Q11. In a rotated sorted array [4, 5, 6, 7, 0, 1, 2], how do you find the minimum element?

<details>
<summary>Answer</summary>

Use binary search. Compare `arr[mid]` with `arr[hi]`:
- If `arr[mid] > arr[hi]`, the minimum is in the right half.
- Otherwise, the minimum is at `mid` or to the left.

Result: **O(log n)** time. The minimum is 0 at index 4.

</details>

---

### Q12. What is the lower bound for comparison-based sorting?

<details>
<summary>Answer</summary>

**Ω(n log n).** Any comparison sort can be modelled as a decision tree with n! leaves. The tree height must be at least log₂(n!) = Θ(n log n).

</details>

---

### Q13. You have a nearly sorted array where each element is at most 5 positions from its sorted position. What algorithm would you use?

<details>
<summary>Answer</summary>

**Insertion sort** runs in O(n · k) = O(5n) = O(n) for this case.

Alternatively, a **min-heap of size 6** can sort in O(n log 6) = O(n) time.

</details>

---

### Q14. Simplify: O(n² + n log n + 3n + 1000).

<details>
<summary>Answer</summary>

**O(n²).** The n² term dominates all others.

</details>

---

### Q15. What is the recurrence for binary search and what does it solve to?

<details>
<summary>Answer</summary>

T(n) = T(n/2) + O(1).

Master Theorem: a=1, b=2, d=0. log₂(1) = 0 = d. Case 2: **T(n) = O(log n)**.

</details>

---

### Q16. Rank these sorting algorithms by average-case performance: bubble sort, quicksort, insertion sort, merge sort.

<details>
<summary>Answer</summary>

1. Quicksort — O(n log n) with small constants
2. Merge sort — O(n log n)
3. Insertion sort — O(n²) average, but O(n) for small/nearly sorted
4. Bubble sort — O(n²) with larger constants than insertion sort

In practice: quicksort ≈ merge sort >> insertion sort > bubble sort for large n.

</details>

---

### Q17. What is interpolation search's average time complexity on uniformly distributed data?

<details>
<summary>Answer</summary>

**O(log log n)** — significantly better than binary search's O(log n) for uniformly distributed data. Worst case is O(n).

</details>

---

### Q18. True or False: 2^(2n) = O(2ⁿ).

<details>
<summary>Answer</summary>

**False.** 2^(2n) = (2ⁿ)² = 4ⁿ, which grows much faster than 2ⁿ. No constant c can make 4ⁿ ≤ c · 2ⁿ for all large n.

</details>

---

### Q19. What is the space complexity of merge sort?

<details>
<summary>Answer</summary>

**O(n)** auxiliary space for the merge step. The recursion stack adds O(log n), but the O(n) merge buffer dominates.

</details>

---

### Q20. How many comparisons does binary search make in the worst case for an array of 1 million elements?

<details>
<summary>Answer</summary>

⌈log₂(1,000,000)⌉ = ⌈19.93⌉ = **20 comparisons**.

</details>

---

### Q21. What is the difference between `bisect_left` and `bisect_right` for the value 5 in [1, 3, 5, 5, 5, 7, 9]?

<details>
<summary>Answer</summary>

- `bisect_left([1, 3, 5, 5, 5, 7, 9], 5)` = **2** (index of first 5).
- `bisect_right([1, 3, 5, 5, 5, 7, 9], 5)` = **5** (index after last 5).

The count of 5s is 5 - 2 = **3**.

</details>

---

### Q22. What is the time complexity of building a max-heap from an unsorted array?

<details>
<summary>Answer</summary>

**O(n)**, not O(n log n). The sift-down approach starting from the last non-leaf node costs:

∑(h=0 to log n) n/(2^(h+1)) · O(h) = O(n · ∑ h/2^h) = O(n).

</details>

---

### Q23. Solve T(n) = 3T(n/3) + n.

<details>
<summary>Answer</summary>

a = 3, b = 3, d = 1. log₃(3) = 1 = d.

Case 2: **T(n) = O(n log n)**.

</details>

---

### Q24. You need to sort 10 million records by a 10-digit ID. What sorting algorithm would you choose?

<details>
<summary>Answer</summary>

**Radix sort** with base 10 (or a larger base like 1000). With base 1000: 4 passes of counting sort, each O(n). Total: O(n). Much faster than O(n log n) comparison sort for n = 10⁷.

</details>

---

### Q25. What is the key insight that makes quickselect O(n) on average while quicksort is O(n log n)?

<details>
<summary>Answer</summary>

Quickselect only **recurses into one partition** (the one containing the k-th element), while quicksort recurses into both. This gives:

- Quickselect: T(n) = T(n/2) + O(n) = O(n)
- Quicksort: T(n) = 2T(n/2) + O(n) = O(n log n)

The extra factor of log n comes from recursing into both halves.

</details>
