# 15. Longest Increasing Path in a Matrix

**Asked at:** Google, Meta, Amazon  
**Difficulty:** Hard  
**Pattern:** Matrix DFS + Memoization (Top-Down DP)

---

## Problem Statement

Given an `m x n` integer `matrix`, return the length of the **longest strictly increasing path** in the matrix. From each cell you can move in 4 directions (up, down, left, right).

### Example
```text
Input:  [[9,9,4],
         [6,6,8],
         [2,1,1]]
Output: 4  (1 -> 2 -> 6 -> 9)
```

---

## Explanation While Solving

- Because paths must be **strictly increasing**, you can **never revisit a cell** in the same path (no cycles!).
- Plain DFS from every cell repeats work exponentially.
- **Add Memoization (`int[m, n] memo`):**
  - `memo[r, c]` caches the longest increasing path starting at `(r, c)`.
  - Once computed, any neighbor that reaches `(r, c)` reuses `memo[r, c]` in $O(1)$!

---

## C# Solution

```csharp
using System;

public class Solution
{
    private static readonly (int dr, int dc)[] Dirs = { (1, 0), (-1, 0), (0, 1), (0, -1) };

    public int LongestIncreasingPath(int[][] matrix)
    {
        int rows = matrix.Length;
        int cols = matrix[0].Length;
        int[,] memo = new int[rows, cols];
        int longest = 0;

        for (int r = 0; r < rows; r++)
        {
            for (int c = 0; c < cols; c++)
            {
                longest = Math.Max(longest, Dfs(matrix, r, c, memo));
            }
        }

        return longest;
    }

    private int Dfs(int[][] matrix, int r, int c, int[,] memo)
    {
        if (memo[r, c] != 0) return memo[r, c];

        int best = 1;
        foreach ((int dr, int dc) in Dirs)
        {
            int nr = r + dr;
            int nc = c + dc;

            if (nr >= 0 && nr < matrix.Length &&
                nc >= 0 && nc < matrix[0].Length &&
                matrix[nr][nc] > matrix[r][c])
            {
                best = Math.Max(best, 1 + Dfs(matrix, nr, nc, memo));
            }
        }

        memo[r, c] = best;
        return best;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(m \cdot n)$ — each cell's DFS result is computed once.
- **Space Complexity:** $O(m \cdot n)$ for `memo` and recursion depth.
