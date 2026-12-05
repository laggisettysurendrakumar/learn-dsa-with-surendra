# 45. Climbing Stairs

**Difficulty:** Easy  
**Pattern:** Dynamic Programming (1D Fibonacci / Space-Optimized)

---

## Problem Statement

You are climbing a staircase with `n` steps. Each time you can climb either `1` or `2` steps. In how many distinct ways can you climb to the top?

### Example
```text
Input:  n = 3
Output: 3  (1+1+1, 1+2, 2+1)
```

---

## Intuition: Brute Force to Optimal

### 1. Brute Force Recursion ($O(2^n)$)
To reach step `n`, your last move was either a 1-step jump from `n - 1` or a 2-step jump from `n - 2`.  
So `ways(n) = ways(n - 1) + ways(n - 2)`!  
Pure recursion recomputes the same subproblems exponentially many times.

### 2. Optimal: Bottom-Up DP in $O(1)$ Space
Since `ways(i)` only depends on the **previous two** values (`ways(i - 1)` and `ways(i - 2)`), we don't even need an array — just two variables (`prev2`, `prev1`)!

---

## Step-by-Step Dry Run

`n = 5`:
- `n = 1` -> `1` way
- `n = 2` -> `2` ways
- `n = 3` -> `1 + 2 = 3` ways
- `n = 4` -> `2 + 3 = 5` ways
- `n = 5` -> `3 + 5 = 8` ways

---

## C# Solution

```csharp
public class Solution
{
    public int ClimbStairs(int n)
    {
        if (n <= 2) return n;

        int prev2 = 1; // ways(1)
        int prev1 = 2; // ways(2)

        for (int step = 3; step <= n; step++)
        {
            int current = prev1 + prev2;
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — single loop from `3` to `n`.
- **Space Complexity:** $O(1)$ — constant variables.

---

## Edge Cases & Interview Tips
- **Base cases:** `n = 1` returns `1`, `n = 2` returns `2`.
- This is the gateway problem to **1D Dynamic Programming** — always notice when `dp[i]` only depends on the last 1 or 2 states so you can optimize space to $O(1)$.
