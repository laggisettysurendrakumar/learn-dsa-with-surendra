# 47. Maximal Square

**Asked at:** Apple, Google, Amazon  
**Difficulty:** Medium  
**Pattern:** 2D Dynamic Programming

---

## Problem Statement

Given an `m x n` binary matrix filled with `'0'` and `'1'`, find the **largest square** containing only `'1'`s and return its **area**.

---

## Explanation While Solving

Let `dp[r, c]` be the **side length** of the largest square whose **bottom-right corner** is `(r, c)`:
- If `matrix[r][c] == '0'`, `dp[r, c] = 0`.
- If `matrix[r][c] == '1'`, it can extend a square only as far as its **smallest** neighbor among top, left, and top-left:
  $$\text{dp}[r, c] = 1 + \min(\text{dp}[r-1, c], \text{dp}[r, c-1], \text{dp}[r-1, c-1])$$
- Track `maxSide`, and return `maxSide * maxSide`!

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int MaximalSquare(char[][] matrix)
    {
        int rows = matrix.Length;
        int cols = matrix[0].Length;
        int[,] dp = new int[rows + 1, cols + 1];
        int maxSide = 0;

        for (int r = 1; r <= rows; r++)
        {
            for (int c = 1; c <= cols; c++)
            {
                if (matrix[r - 1][c - 1] == '1')
                {
                    dp[r, c] = 1 + Math.Min(
                        dp[r - 1, c - 1],
                        Math.Min(dp[r - 1, c], dp[r, c - 1])
                    );
                    maxSide = Math.Max(maxSide, dp[r, c]);
                }
            }
        }

        return maxSide * maxSide;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(m \cdot n)$
- **Space Complexity:** $O(m \cdot n)$ (can be reduced to $O(n)$ with a 1D row).
