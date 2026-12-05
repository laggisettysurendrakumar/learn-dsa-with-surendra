# Week 7: Dynamic Programming (Advanced)

**Difficulty:** Hard  
**Key Concepts:** 2D DP, State Transitions  
**Practice Problems:** Longest Increasing Subsequence, Edit Distance  

---

## 1. Key Concepts Explained

### 2D DP & State Transitions
When a problem compares **two sequences** (`word1` and `word2`) or tracks `(index, constraint)`, we use a **2D table `dp[i, j]`**:
- `i` = prefix length of `word1` (`0..m`)
- `j` = prefix length of `word2` (`0..n`)
- Always initialize **row 0** (`dp[0, j]`) and **column 0** (`dp[i, 0]`) as base cases!

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Longest Increasing Subsequence (LIS)
**Goal:** Find the length of the longest strictly increasing subsequence in `nums`.

#### Explanation While Solving
- **DP ($O(n^2)$):** `dp[i]` = LIS ending at `i`. For every `j < i` with `nums[j] < nums[i]`, `dp[i] = max(dp[i], dp[j] + 1)`.
- **Optimal ($O(n \log n)$):** Maintain `tails` (smallest ending value for each subsequence length). For each `num`, binary search the first element `>= num` in `tails` and replace it (or append if `num` is larger than all tails)!

```csharp
using System.Collections.Generic;

public class LisSolution
{
    public int LengthOfLIS(int[] nums)
    {
        List<int> tails = new List<int>();
        foreach (int num in nums)
        {
            int left = 0, right = tails.Count;
            while (left < right)
            {
                int mid = left + (right - left) / 2;
                if (tails[mid] < num) left = mid + 1;
                else right = mid;
            }

            if (left == tails.Count) tails.Add(num);
            else tails[left] = num;
        }
        return tails.Count;
    }
}
```
- **Complexity:** $O(n \log n)$ Time, $O(n)$ Space.

---

### Problem 2: Edit Distance
**Goal:** Minimum operations (**Insert, Delete, Replace**) to convert `word1` to `word2`.

#### Explanation While Solving
Let `dp[i, j]` = min edits to convert `word1[0..i-1]` to `word2[0..j-1]`:
- If `word1[i - 1] == word2[j - 1]`, characters match $\rightarrow$ `dp[i, j] = dp[i - 1, j - 1]`.
- Else take `1 + min(replace: dp[i-1, j-1], delete: dp[i-1, j], insert: dp[i, j-1])`.

```csharp
using System;

public class EditDistanceSolution
{
    public int MinDistance(string word1, string word2)
    {
        int m = word1.Length, n = word2.Length;
        int[,] dp = new int[m + 1, n + 1];

        for (int i = 0; i <= m; i++) dp[i, 0] = i;
        for (int j = 0; j <= n; j++) dp[0, j] = j;

        for (int i = 1; i <= m; i++)
        {
            for (int j = 1; j <= n; j++)
            {
                if (word1[i - 1] == word2[j - 1])
                    dp[i, j] = dp[i - 1, j - 1];
                else
                    dp[i, j] = 1 + Math.Min(dp[i - 1, j - 1], Math.Min(dp[i - 1, j], dp[i, j - 1]));
            }
        }

        return dp[m, n];
    }
}
```
- **Complexity:** $O(m \cdot n)$ Time, $O(m \cdot n)$ Space.

---

## 3. Tips for Remembering the Pattern
- **Two strings compared (`Edit Distance`, `LCS`, `Regex`)** $\rightarrow$ `dp[i, j]` of size `(m + 1) x (n + 1)`!
- **In Edit Distance:**
  - Diagonal (`i-1, j-1`) = **Replace / Match**
  - Up (`i-1, j`) = **Delete**
  - Left (`i, j-1`) = **Insert**
