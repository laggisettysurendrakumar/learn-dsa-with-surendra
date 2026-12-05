# 19. Edit Distance

**Asked at:** Google, Amazon, Microsoft  
**Difficulty:** Hard  
**Pattern:** 2D Dynamic Programming (Levenshtein Distance)

---

## Problem Statement

Given two strings `word1` and `word2`, return the **minimum number of operations** required to convert `word1` to `word2`. Allowed operations on a character: **Insert**, **Delete**, or **Replace**.

### Example
```text
Input:  word1 = "horse", word2 = "ros"
Output: 3  (horse -> rorse -> rose -> ros)
```

---

## Explanation While Solving

Define `dp[i, j]` = minimum edits to convert `word1[0..i-1]` into `word2[0..j-1]`:
- **Base cases:**
  - `dp[i, 0] = i` (delete all `i` characters)
  - `dp[0, j] = j` (insert all `j` characters)
- **Transition:**
  - If `word1[i - 1] == word2[j - 1]`: no edit needed -> `dp[i, j] = dp[i - 1, j - 1]`.
  - Otherwise, take `1 + min(...)` of:
    1. **Replace:** `dp[i - 1, j - 1]`
    2. **Delete** from `word1`: `dp[i - 1, j]`
    3. **Insert** into `word1`: `dp[i, j - 1]`

---

## C# Solution

```csharp
using System;

public class Solution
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
                {
                    dp[i, j] = dp[i - 1, j - 1];
                }
                else
                {
                    int replace = dp[i - 1, j - 1];
                    int delete = dp[i - 1, j];
                    int insert = dp[i, j - 1];
                    dp[i, j] = 1 + Math.Min(replace, Math.Min(delete, insert));
                }
            }
        }

        return dp[m, n];
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(m \cdot n)$
- **Space Complexity:** $O(m \cdot n)$ (can be reduced to $O(\min(m, n))$ using two 1D rows).
