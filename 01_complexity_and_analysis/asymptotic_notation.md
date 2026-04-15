# Asymptotic Notation

> Big-O, Big-Theta, Big-Omega, amortised analysis

---

### Q1. What is Big-O notation and what does it formally mean?

**Answer:**

Big-O notation describes an **upper bound** on the growth rate of a function. Formally:

> f(n) = O(g(n)) if there exist positive constants c and n₀ such that f(n) ≤ c·g(n) for all n ≥ n₀.

It tells us that f grows **no faster** than g, up to a constant factor, for sufficiently large inputs.

```python
# Example: 3n² + 5n + 2 is O(n²)
# Choose c = 4, n₀ = 6 → 3n² + 5n + 2 ≤ 4n² for all n ≥ 6
```

---

### Q2. What is the difference between Big-O, Big-Omega, and Big-Theta?

**Answer:**

| Notation | Meaning | Bound type |
|----------|---------|------------|
| O(g(n)) | f(n) ≤ c·g(n) | Upper bound |
| Ω(g(n)) | f(n) ≥ c·g(n) | Lower bound |
| Θ(g(n)) | c₁·g(n) ≤ f(n) ≤ c₂·g(n) | Tight bound |

Big-Theta means the function grows at **exactly** the rate of g(n), up to constant factors. If f(n) = Θ(g(n)), then f(n) = O(g(n)) **and** f(n) = Ω(g(n)).

---

### Q3. Rank the following growth rates from slowest to fastest: O(n!), O(2ⁿ), O(n²), O(n log n), O(n), O(log n), O(1), O(n³), O(√n).

**Answer:**

O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)

---

### Q4. What is the time complexity of the following code?

```python
def example(n):
    count = 0
    for i in range(n):
        for j in range(i, n):
            count += 1
    return count
```

**Answer:**

The inner loop runs (n - i) times for each value of i. Total iterations:

∑(i=0 to n-1) (n - i) = n + (n-1) + (n-2) + ... + 1 = n(n+1)/2

This is **Θ(n²)**.

---

### Q5. What is amortised analysis? How does it differ from average-case analysis?

**Answer:**

Amortised analysis gives the **average cost per operation over a worst-case sequence** of operations. It does not involve probability — it guarantees that the total cost of n operations is bounded, so the per-operation cost averages out.

Average-case analysis uses a **probability distribution** over inputs and computes the expected cost.

Example: `list.append()` in Python is O(1) amortised. Most appends are O(1), but occasionally the underlying array must be resized at O(n) cost. Over n appends the total cost is O(n), so each append is O(1) amortised.

---

### Q6. Explain the three methods of amortised analysis.

**Answer:**

1. **Aggregate method** — Compute the total cost of n operations and divide by n.

2. **Accounting method** — Assign an amortised cost to each operation. Some operations are "overcharged" and the surplus is stored as credit. Later expensive operations consume the credit. The amortised cost is valid if the total credit never goes negative.

3. **Potential method** — Define a potential function Φ mapping states to non-negative reals. Amortised cost = actual cost + ΔΦ. If Φ starts at 0 and never goes negative, the sum of amortised costs upper-bounds the sum of actual costs.

---

### Q7. Prove that dynamic array doubling gives O(1) amortised append using the aggregate method.

**Answer:**

Starting with an array of size 1, after n appends the resizes happen at sizes 1, 2, 4, 8, ..., 2^k where 2^k ≤ n.

Total copy cost across all resizes: 1 + 2 + 4 + ... + 2^k = 2^(k+1) - 1 < 2n.

Total cost for n appends = n (for the appends themselves) + 2n (copies) = 3n.

Amortised cost per append = 3n / n = **O(1)**.

---

### Q8. What is the time complexity of the following recursive function?

```python
def foo(n):
    if n <= 1:
        return 1
    return foo(n - 1) + foo(n - 1)
```

**Answer:**

At each level the function makes 2 recursive calls, reducing n by 1. The recursion tree has depth n and 2^k nodes at level k.

Total nodes = 2⁰ + 2¹ + ... + 2^(n-1) = 2ⁿ - 1.

Time complexity: **O(2ⁿ)**.

---

### Q9. What is the difference between worst-case and expected-case complexity?

**Answer:**

- **Worst-case**: The maximum time over all inputs of size n. Provides a guarantee.
- **Expected-case (average-case)**: The expected time over some probability distribution of inputs. For randomised algorithms, it is the expected time over the algorithm's random choices (for any input).

Example: Quicksort is O(n²) worst-case but O(n log n) expected-case with random pivot selection.

---

### Q10. Simplify the following: O(3n² + 7n log n + 100n + 5000).

**Answer:**

Drop lower-order terms and constant factors:

- 3n² dominates 7n log n, 100n, and 5000.
- Drop the coefficient 3.

Result: **O(n²)**.

---

### Q11. Is 2^(n+1) = O(2ⁿ)? Is 2^(2n) = O(2ⁿ)?

**Answer:**

- **2^(n+1) = 2 · 2ⁿ = O(2ⁿ)** — Yes, constant factor of 2.
- **2^(2n) = (2ⁿ)² = 4ⁿ** — This grows much faster than 2ⁿ. **No**, 2^(2n) ≠ O(2ⁿ).

---

### Q12. What is the complexity of binary search? Prove it.

**Answer:**

At each step, the search space is halved. After k steps, the remaining space is n/2^k. The search ends when n/2^k = 1, i.e., k = log₂ n.

Time complexity: **O(log n)**.

---

### Q13. What is Little-o notation?

**Answer:**

f(n) = o(g(n)) means f grows **strictly slower** than g:

> For every constant c > 0, there exists n₀ such that f(n) < c·g(n) for all n ≥ n₀.

Equivalently, lim(n→∞) f(n)/g(n) = 0.

Example: n = o(n²) but n² ≠ o(n²).

---

### Q14. Analyse the amortised cost of incrementing a binary counter.

**Answer:**

Consider a k-bit binary counter incremented n times. Bit 0 flips every increment, bit 1 flips every 2 increments, bit i flips every 2^i increments.

Total flips over n increments:

∑(i=0 to k-1) ⌊n / 2^i⌋ < n · ∑(i=0 to ∞) 1/2^i = 2n

Total cost < 2n, so amortised cost per increment is **O(1)**.

---

### Q15. What is the time complexity of the following?

```python
def bar(n):
    i = 1
    while i < n:
        i *= 2
    return i
```

**Answer:**

The variable i takes values 1, 2, 4, 8, ..., 2^k where 2^k ≥ n. The number of iterations is k = ⌈log₂ n⌉.

Time complexity: **O(log n)**.

---

### Q16. Analyse the complexity of the following nested loop.

```python
def nested(n):
    i = 1
    while i <= n:
        j = 1
        while j <= n:
            j *= 2
        i += 1
```

**Answer:**

The outer loop runs n times. The inner loop runs O(log n) times (j doubles each iteration). Total: **O(n log n)**.

---

### Q17. What is the complexity of computing all pairs (i, j) where i < j from a set of n elements?

**Answer:**

The number of such pairs is C(n, 2) = n(n-1)/2 = **Θ(n²)**.

---

### Q18. A function has best-case O(n) and worst-case O(n²). Can we say it is O(n)?

**Answer:**

No. Big-O applied to an algorithm typically refers to the **worst-case** input. Since there exist inputs that cause O(n²) behaviour, we say the algorithm is O(n²). The best-case being O(n) does not override the worst-case bound.

---

### Q19. What is the significance of the phrase "tight bound"?

**Answer:**

A tight bound means that the upper bound and lower bound match (up to constant factors). If an algorithm is Θ(n log n), then:

- It is O(n log n) — it never does worse.
- It is Ω(n log n) — there are inputs that force this much work.

A non-tight bound would be saying merge sort is O(n³) — true but not useful.

---

### Q20. Explain why O(log n) is the same regardless of the logarithm base.

**Answer:**

By the change-of-base formula: log_a(n) = log_b(n) / log_b(a).

Since log_b(a) is a constant, log_a(n) = Θ(log_b(n)). Big-O absorbs constant factors, so the base does not matter.

---

### Q21. What is the space complexity of a recursive function with depth d and O(1) space per frame?

**Answer:**

Each recursive call adds a frame to the call stack. With depth d and O(1) per frame, the space complexity is **O(d)**.

For example, binary search has O(log n) recursion depth, so O(log n) space if implemented recursively.

---

### Q22. Analyse the complexity of the sieve of Eratosthenes for finding all primes up to n.

**Answer:**

For each prime p ≤ √n, we mark off multiples starting from p². The total work is:

∑(p prime, p ≤ n) n/p ≈ n · ln(ln(n))

Time complexity: **O(n log log n)**.
Space complexity: **O(n)**.

---

### Q23. What does it mean for a problem to have a lower bound of Ω(n log n)?

**Answer:**

It means that **any** algorithm solving the problem must use at least Ω(n log n) operations in the worst case. This is an inherent property of the problem, not a specific algorithm.

Example: Comparison-based sorting has a lower bound of Ω(n log n) because the decision tree must have at least n! leaves, requiring height ≥ log₂(n!) = Θ(n log n).

---

### Q24. What is the difference between time complexity and space complexity?

**Answer:**

- **Time complexity**: Measures the number of elementary operations as a function of input size.
- **Space complexity**: Measures the amount of memory used as a function of input size, typically counting **auxiliary** space (excluding the input).

They are often traded off: caching results uses more space to save time (memoisation), while recomputing saves space at the cost of time.

---

### Q25. Given f(n) = n² log n and g(n) = n^2.5, which grows faster?

**Answer:**

Compare f(n)/g(n) = (n² log n) / n^2.5 = log n / n^0.5 = log n / √n.

As n → ∞, log n / √n → 0, so f(n) = o(g(n)).

**g(n) = n^2.5 grows faster** than f(n) = n² log n.
