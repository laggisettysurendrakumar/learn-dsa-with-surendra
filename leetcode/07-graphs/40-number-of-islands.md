# 40. Number of Islands

**Difficulty:** Medium  
**Pattern:** Graphs on Grids (DFS / Flood Fill)

---

## Problem Statement

Given an `m x n` 2D binary grid `grid` where `'1'` represents land and `'0'` represents water, return the number of islands. An island is surrounded by water and formed by connecting adjacent lands horizontally or vertically.

### Example
```text
grid = [
  ['1','1','0','0','0'],
  ['1','1','0','0','0'],
  ['0','0','1','0','0'],
  ['0','0','0','1','1']
]
Output: 3
```

---

## Intuition: "Sink the Island" (Flood Fill)

Scan the grid cell by cell:
- Whenever we hit `'1'` (unvisited land), we found a **new island** -> increment `islands++`.
- Immediately run DFS (or BFS) from that cell to **sink** the entire connected island (turn every connected `'1'` into `'0'`).
- That way, we never count any part of that same island again!

---

## Step-by-Step Dry Run

1. At `(0, 0)` we see `'1'`: `islands = 1`. DFS sinks `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)` to `'0'`.
2. Next `'1'` found at `(2, 2)`: `islands = 2`. DFS sinks `(2,2)`.
3. Next `'1'` found at `(3, 3)`: `islands = 3`. DFS sinks `(3,3)` and `(3,4)`.
4. Scan ends -> return `3`.

---

## C# Solution

```csharp
public class Solution
{
    public int NumIslands(char[][] grid)
    {
        int rows = grid.Length;
        int cols = grid[0].Length;
        int islands = 0;

        for (int r = 0; r < rows; r++)
        {
            for (int c = 0; c < cols; c++)
            {
                if (grid[r][c] == '1')
                {
                    islands++;
                    SinkIsland(grid, r, c);
                }
            }
        }

        return islands;
    }

    private void SinkIsland(char[][] grid, int r, int c)
    {
        if (r < 0 || r >= grid.Length || c < 0 || c >= grid[0].Length || grid[r][c] != '1')
        {
            return;
        }

        grid[r][c] = '0'; // Mark visited by sinking land

        SinkIsland(grid, r + 1, c);
        SinkIsland(grid, r - 1, c);
        SinkIsland(grid, r, c + 1);
        SinkIsland(grid, r, c - 1);
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(m \cdot n)$ — each cell is visited at most a constant number of times.
- **Space Complexity:** $O(m \cdot n)$ in the worst case (a grid completely filled with `'1'`s) for the DFS recursion stack.

---

## Edge Cases & Interview Tips
- **If the interviewer says "do not mutate the input grid":** Keep a `bool[rows, cols] visited` array instead of overwriting `'1'` with `'0'`.
