# Recurrence Relations

> Master theorem, recursion trees, substitution method

---

### Q1. What is a recurrence relation in the context of algorithm analysis?

**Answer:**

A recurrence relation expresses the running time of a recursive algorithm in terms of the running time on smaller inputs. It has two parts:

1. **Base case**: T(1) = O(1) (or some small constant-size input).
2. **Recursive case**: T(n) defined in terms of T on smaller arguments plus the work done at the current level.

Example — merge sort: T(n) = 2T(n/2) + O(n), which solves to T(n) = O(n log n).

---

### Q2. State the Master Theorem for recurrences of the form T(n) = aT(n/b) + O(n^d).

**Answer:**

For T(n) = aT(n/b) + O(n^d) where a ≥ 1, b > 1, d ≥ 0:

| Condition | Solution |
|-----------|----------|
| d > log_b(a) | T(n) = O(n^d) |
| d = log_b(a) | T(n) = O(n^d log n) |
| d < log_b(a) | T(n) = O(n^(log_b(a))) |

The key comparison is between n^d (the work at each level) and n^(log_b(a)) (the number of leaves).

---

### Q3. Use the Master Theorem to solve T(n) = 2T(n/2) + n.

**Answer:**

Here a = 2, b = 2, d = 1.

log_b(a) = log₂(2) = 1 = d.

This is Case 2: **T(n) = O(n log n)**.

This is the recurrence for merge sort.

---

### Q4. Use the Master Theorem to solve T(n) = 4T(n/2) + n.

**Answer:**

a = 4, b = 2, d = 1.

log_b(a) = log₂(4) = 2 > d = 1.

Case 3: **T(n) = O(n^(log₂ 4)) = O(n²)**.

The recursion dominates; the leaves do most of the work.

---

### Q5. Use the Master Theorem to solve T(n) = 2T(n/2) + n².

**Answer:**

a = 2, b = 2, d = 2.

log_b(a) = log₂(2) = 1 < d = 2.

Case 1: **T(n) = O(n²)**.

The top-level work dominates.

---

### Q6. What is the recursion tree method? Walk through T(n) = 3T(n/4) + cn².

**Answer:**

Build a tree where each node represents the non-recursive work at that level:

- **Level 0**: cn² (one problem of size n)
- **Level 1**: 3 · c(n/4)² = 3cn²/16 (three problems of size n/4)
- **Level 2**: 9 · c(n/16)² = 9cn²/256 (nine problems of size n/16)
- **Level k**: 3^k · c(n/4^k)² = cn² · (3/16)^k

The tree has depth log₄ n. Total work:

cn² · ∑(k=0 to log₄ n) (3/16)^k < cn² · ∑(k=0 to ∞) (3/16)^k = cn² · 16/13

Since 3/16 < 1, the series converges. **T(n) = O(n²)**.

---

### Q7. What is the substitution method?

**Answer:**

1. **Guess** the form of the solution (e.g., T(n) = O(n log n)).
2. **Assume** the bound holds for smaller values: T(k) ≤ ck log k for k < n.
3. **Substitute** into the recurrence and prove T(n) ≤ cn log n.

Example for T(n) = 2T(n/2) + n:

Assume T(n/2) ≤ c(n/2) log(n/2).

T(n) ≤ 2 · c(n/2) log(n/2) + n = cn log(n/2) + n = cn log n - cn log 2 + n = cn log n - cn + n.

For c ≥ 1: T(n) ≤ cn log n. The bound holds. **T(n) = O(n log n)**.

---

### Q8. Solve T(n) = T(n/2) + 1 (binary search).

**Answer:**

Using the Master Theorem: a = 1, b = 2, d = 0.

log_b(a) = log₂(1) = 0 = d.

Case 2: **T(n) = O(n⁰ log n) = O(log n)**.

Alternatively via unrolling: T(n) = T(n/2) + 1 = T(n/4) + 2 = ... = T(1) + log₂ n = O(log n).

---

### Q9. Solve T(n) = T(n-1) + n.

**Answer:**

This is not in the form for the Master Theorem (it uses n-1, not n/b). Unroll:

T(n) = T(n-1) + n = T(n-2) + (n-1) + n = ... = T(1) + 2 + 3 + ... + n = n(n+1)/2 - 1

**T(n) = O(n²)**.

---

### Q10. Solve T(n) = T(n-1) + 1.

**Answer:**

T(n) = T(n-1) + 1 = T(n-2) + 2 = ... = T(1) + (n-1) = O(n).

This is the recurrence for linear scan or a simple single-branch recursion.

---

### Q11. Solve T(n) = 2T(n-1) + 1.

**Answer:**

Unroll: T(n) = 2T(n-1) + 1 = 2(2T(n-2) + 1) + 1 = 4T(n-2) + 3 = ... = 2^k T(n-k) + (2^k - 1).

When k = n-1: T(n) = 2^(n-1) T(1) + 2^(n-1) - 1 = **O(2ⁿ)**.

This is the recurrence for the Tower of Hanoi.

---

### Q12. What is the Akra-Bazzi theorem and when is it useful?

**Answer:**

The Akra-Bazzi theorem generalises the Master Theorem to recurrences of the form:

T(n) = ∑(i=1 to k) a_i T(b_i n) + g(n)

where the subproblems may have **different sizes**. Find p such that ∑ a_i · b_i^p = 1, then:

T(n) = Θ(n^p (1 + ∫₁ⁿ g(u)/u^(p+1) du))

It handles cases like T(n) = T(n/3) + T(2n/3) + n, which the Master Theorem cannot.

---

### Q13. Solve T(n) = T(n/3) + T(2n/3) + n using a recursion tree.

**Answer:**

At each level the total work is n (the subproblems partition the input). The tree is unbalanced:

- Shortest path: n → n/3 → n/9 → ... reaches 1 after log₃ n levels.
- Longest path: n → 2n/3 → 4n/9 → ... reaches 1 after log_{3/2} n levels.

At every complete level, total work = n. There are at most log_{3/2} n levels.

**T(n) = O(n log n)** (and Θ(n log n) since every level contributes at least some work).

---

### Q14. What recurrence describes the Strassen matrix multiplication algorithm?

**Answer:**

Strassen: T(n) = 7T(n/2) + O(n²).

a = 7, b = 2, d = 2. log₂(7) ≈ 2.807 > 2 = d.

Case 3 of Master Theorem: **T(n) = O(n^(log₂ 7)) ≈ O(n^2.807)**.

This beats the naive O(n³) algorithm.

---

### Q15. Solve the recurrence T(n) = √n · T(√n) + n.

**Answer:**

Substitute m = log n, so n = 2^m and √n = 2^(m/2).

Let S(m) = T(2^m). Then S(m) = 2^(m/2) · S(m/2) + 2^m.

Divide both sides by 2^m: S(m)/2^m = S(m/2)/2^(m/2) + 1.

Let R(m) = S(m)/2^m. Then R(m) = R(m/2) + 1 = O(log m).

So S(m) = O(2^m · log m), and T(n) = **O(n log log n)**.

---

### Q16. How do you handle floors and ceilings in recurrences?

**Answer:**

In practice, floors and ceilings do not affect the asymptotic solution. For example:

T(n) = T(⌊n/2⌋) + T(⌈n/2⌉) + n

is asymptotically the same as T(n) = 2T(n/2) + n = O(n log n).

This can be proven rigorously by showing the bound holds for both ⌊n/2⌋ and ⌈n/2⌉ in the substitution method.

---

### Q17. What is the recurrence for Karatsuba multiplication and what does it solve to?

**Answer:**

Karatsuba: T(n) = 3T(n/2) + O(n).

a = 3, b = 2, d = 1. log₂(3) ≈ 1.585 > 1 = d.

Case 3: **T(n) = O(n^(log₂ 3)) ≈ O(n^1.585)**.

This beats the naive O(n²) multiplication of two n-digit numbers.

---

### Q18. Write Python code to empirically verify that T(n) = 2T(n/2) + n is O(n log n).

**Answer:**

```python
import math

def T(n):
    if n <= 1:
        return 1
    return 2 * T(n // 2) + n

# Verify T(n) / (n * log2(n)) approaches a constant
for n in [100, 1000, 10000, 100000]:
    ratio = T(n) / (n * math.log2(n))
    print(f"n={n:>6}, T(n)={T(n):>12}, T(n)/(n log n)={ratio:.4f}")
```

Expected output: the ratio stabilises around a constant, confirming O(n log n) growth.

---

### Q19. Solve T(n) = T(n/2) + n using the Master Theorem.

**Answer:**

a = 1, b = 2, d = 1. log₂(1) = 0 < d = 1.

Case 1: **T(n) = O(n)**.

The work at the top level dominates. Unrolling confirms: T(n) = n + n/2 + n/4 + ... < 2n = O(n).

---

### Q20. What happens when the Master Theorem does not apply?

**Answer:**

The Master Theorem does not apply when:

1. The subproblems are **different sizes** (use Akra-Bazzi instead).
2. The recurrence uses **subtraction** instead of division: T(n) = T(n-1) + f(n) (use direct unrolling).
3. The non-recursive term is not polynomial, e.g., T(n) = 2T(n/2) + n/log n (falls in the "gap" between cases).

In such cases, use recursion trees, substitution, or the Akra-Bazzi theorem.

---

### Q21. Solve T(n) = 2T(n/4) + √n.

**Answer:**

a = 2, b = 4, d = 1/2 (since √n = n^(1/2)).

log_b(a) = log₄(2) = 1/2 = d.

Case 2: **T(n) = O(√n · log n)**.

---

### Q22. Given a recursive algorithm that makes 3 calls on n/3 of the data and does O(1) work per call, what is the complexity?

**Answer:**

T(n) = 3T(n/3) + O(1).

a = 3, b = 3, d = 0. log₃(3) = 1 > 0 = d.

Case 3: **T(n) = O(n^1) = O(n)**.

---

### Q23. What is the "brick wall" lower bound for sorting and how does it relate to recurrences?

**Answer:**

Any comparison-based sort must make Ω(n log n) comparisons. This is because:

- There are n! possible orderings.
- Each comparison eliminates at most half the remaining possibilities.
- The decision tree needs height ≥ log₂(n!) = Θ(n log n) (by Stirling's approximation).

Merge sort's recurrence T(n) = 2T(n/2) + n = O(n log n) matches this lower bound, making it **asymptotically optimal**.

---

### Q24. How do you solve a linear recurrence like T(n) = T(n-1) + T(n-2)?

**Answer:**

This is the Fibonacci recurrence. Use the characteristic equation method:

Assume T(n) = r^n. Substituting: r^n = r^(n-1) + r^(n-2) → r² = r + 1 → r² - r - 1 = 0.

Roots: r = (1 ± √5) / 2. The golden ratio φ = (1 + √5)/2 ≈ 1.618.

General solution: T(n) = Aφⁿ + B((1-√5)/2)ⁿ.

Since |(1-√5)/2| < 1, the second term vanishes. **T(n) = Θ(φⁿ) ≈ Θ(1.618ⁿ)**.

---

### Q25. Summarise which method to use for which type of recurrence.

**Answer:**

| Recurrence form | Recommended method |
|---|---|
| T(n) = aT(n/b) + O(n^d) | Master Theorem |
| T(n) = a₁T(b₁n) + a₂T(b₂n) + g(n) | Akra-Bazzi theorem |
| T(n) = T(n-1) + f(n) | Direct unrolling / telescoping |
| T(n) = aT(n-1) + bT(n-2) + ... | Characteristic equation |
| Complex / non-standard | Recursion tree + substitution to verify |
