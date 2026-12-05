# Week 5: Dynamic Programming (1D Intro)

**Difficulty:** Medium  
**Key Concepts:** Memoization (Top-Down), Tabulation (Bottom-Up)  
**Practice Problems:** Climbing Stairs, House Robber  
**Focus Notes:** Start with 1D DP

---

## 1. Key Concepts Explained

### Memoization vs. Tabulation
Dynamic Programming = **Recursion + Caching** so you never solve the same subproblem twice:
1. **Memoization (Top-Down):** Start at `f(n)`, recurse to `f(n-1)` / `f(n-2)`, and store results in `Dictionary` or `int[] memo`.
2. **Tabulation (Bottom-Up):** Build `dp[0]`, `dp[1]`, ..., `dp[n]` iteratively in a loop. Whenever `dp[i]` only depends on the last 1–2 values, you can compress `dp[]` down to **two variables ($O(1)$ space)**!

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Climbing Stairs
**Goal:** Count distinct ways to climb `n` stairs taking `1` or `2` steps at a time.

#### Explanation While Solving
- To land on step `i`, your last jump came from `i - 1` (1 step) or `i - 2` (2 steps).
- So `ways(i) = ways(i - 1) + ways(i - 2)` — Fibonacci!
- Keep `prev2 = 1`, `prev1 = 2`, and roll forward to `n`.

```csharp
public class ClimbStairsSolution
{
    public int ClimbStairs(int n)
    {
        if (n <= 2) return n;
        int prev2 = 1, prev1 = 2;

        for (int i = 3; i <= n; i++)
        {
            int curr = prev1 + prev2;
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```
- **Complexity:** $O(n)$ Time, $O(1)$ Space.

---

### Problem 2: House Robber
**Goal:** Maximize money robbed from `nums` without robbing two adjacent houses.

#### Explanation While Solving
At house `i`, you have two choices:
1. **Rob `i`:** `nums[i] + rob2` (best up to `i - 2`).
2. **Skip `i`:** `rob1` (best up to `i - 1`).
Take `Math.Max(rob1, money + rob2)` and roll `rob2 = rob1; rob1 = curr;`.

```csharp
using System;

public class HouseRobberSolution
{
    public int Rob(int[] nums)
    {
        int rob2 = 0, rob1 = 0;
        foreach (int money in nums)
        {
            int curr = Math.Max(rob1, money + rob2);
            rob2 = rob1;
            rob1 = curr;
        }
        return rob1;
    }
}
```
- **Complexity:** $O(n)$ Time, $O(1)$ Space.

---

## 3. Tips for Remembering the Pattern
- **3-Step 1D DP Recipe:**
  1. Define what `dp[i]` means in English.
  2. Write the recurrence (`dp[i]` in terms of `dp[i-1]`, `dp[i-2]`).
  3. Compress to `prev1, prev2` if only the last 2 states are needed!
- **"Can't pick adjacent elements"** $\rightarrow$ `max(skip = prev1, pick = val + prev2)`.
