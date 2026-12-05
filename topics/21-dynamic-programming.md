# Topic 21: Dynamic Programming (Memoization & Tabulation)

## 1. Plain-English Intuition ("Remember Past Work So You Never Recompute It")
If I ask you `1+1+1+1+1 = ?`, you count `5`. If I add `+1` at the end, you don't recount from zero—you remember `5` and say `6`!  
**Dynamic Programming (DP)** is simply **Recursion + Caching** (Memoization = Top-Down, Tabulation = Bottom-Up) when a problem has:
1. **Overlapping Subproblems** (same sub-calculation repeats)
2. **Optimal Substructure** (best answer builds from best sub-answers)

---

## 2. C# Example: House Robber (`O(n)` Time, `O(1)` Space)
```csharp
static int Rob(int[] nums) {
    int prev2 = 0, prev1 = 0;
    foreach (int money in nums) {
        int curr = Math.Max(prev1, prev2 + money);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

---

## 3. Practice Problems
1. **Easy:** Climbing Stairs; Min Cost Climbing Stairs.
2. **Medium:** Coin Change (minimum coins); Longest Increasing Subsequence (`O(n²)` DP / `O(n log n)` Binary Search); 0/1 Knapsack.
3. **Hard:** Edit Distance (Levenshtein); Longest Common Subsequence (2D DP).
