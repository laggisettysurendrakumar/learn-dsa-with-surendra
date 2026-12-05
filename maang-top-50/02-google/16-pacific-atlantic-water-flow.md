# 16. Pacific Atlantic Water Flow

**Asked at:** Google, Meta, Amazon  
**Difficulty:** Medium  
**Pattern:** Reverse Multi-Source Graph DFS

---

## Problem Statement

Given an `m x n` matrix `heights` where the **Pacific Ocean** touches the top and left edges, and the **Atlantic Ocean** touches the bottom and right edges, water can flow to an adjacent cell with height `<=` current height. Return all coordinates `[r, c]` from which water can flow to **both** oceans.

---

## Explanation While Solving

### Think Backward! (Oceans → Uphill)
Running DFS from every cell `(r, c)` to check if it reaches both oceans repeats tons of work ($O((m \cdot n)^2)$).
Instead, **start from the oceans and flow uphill** (`heights[nr][nc] >= heights[r][c]`)!
1. Run DFS from all **Pacific** border cells (top row + left col) -> mark `pacific[r, c] = true`.
2. Run DFS from all **Atlantic** border cells (bottom row + right col) -> mark `atlantic[r, c] = true`.
3. Any cell where `pacific[r, c] && atlantic[r, c]` is in our answer!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    private static readonly (int dr, int dc)[] Dirs = { (1, 0), (-1, 0), (0, 1), (0, -1) };

    public IList<IList<int>> PacificAtlantic(int[][] heights)
    {
        int rows = heights.Length;
        int cols = heights[0].Length;
        bool[,] pacific = new bool[rows, cols];
        bool[,] atlantic = new bool[rows, cols];

        for (int r = 0; r < rows; r++)
        {
            Dfs(heights, r, 0, pacific);
            Dfs(heights, r, cols - 1, atlantic);
        }

        for (int c = 0; c < cols; c++)
        {
            Dfs(heights, 0, c, pacific);
            Dfs(heights, rows - 1, c, atlantic);
        }

        IList<IList<int>> result = new List<IList<int>>();
        for (int r = 0; r < rows; r++)
        {
            for (int c = 0; c < cols; c++)
            {
                if (pacific[r, c] && atlantic[r, c])
                {
                    result.Add(new List<int> { r, c });
                }
            }
        }

        return result;
    }

    private void Dfs(int[][] heights, int r, int c, bool[,] reachable)
    {
        reachable[r, c] = true;

        foreach ((int dr, int dc) in Dirs)
        {
            int nr = r + dr;
            int nc = c + dc;

            if (nr >= 0 && nr < heights.Length &&
                nc >= 0 && nc < heights[0].Length &&
                !reachable[nr, nc] &&
                heights[nr][nc] >= heights[r][c])
            {
                Dfs(heights, nr, nc, reachable);
            }
        }
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(m \cdot n)$ — each cell is visited at most twice (once per ocean).
- **Space Complexity:** $O(m \cdot n)$
