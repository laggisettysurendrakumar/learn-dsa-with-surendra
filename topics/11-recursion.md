# Topic 11: Recursion

## 1. Plain-English Intuition ("Russian Nesting Dolls")
A **recursive** function solves a big problem by solving a **smaller version of itself**—until it hits a **Base Case** (the smallest doll that stops recursion!).

Every recursive function needs **2 parts**:
1. **Base Case:** When to stop (without it → `StackOverflowException`!).
2. **Recursive Case:** Shrink the problem toward the base case.

---

## 2. C# Example: Power `x^n` in `O(log n)` (Binary Exponentiation)
```csharp
static double FastPow(double x, long n) {
    if (n == 0) return 1;
    if (n < 0) return 1 / FastPow(x, -n);
    double half = FastPow(x, n / 2);
    return (n % 2 == 0) ? half * half : half * half * x;
}
```

---

## 3. Practice Problems
1. **Easy:** Factorial `n!` and Fibonacci `Fib(n)`.
2. **Medium:** Generate all Subsets (Power Set) of `[1, 2, 3]`.
   <details><summary><strong>Hint</strong></summary>At each index <code>i</code>, branch twice: <em>Include</em> <code>nums[i]</code> or <em>Exclude</em> <code>nums[i]</code>.</details>
3. **Hard:** Tower of Hanoi / Generate all valid `n` pairs of Parentheses.
