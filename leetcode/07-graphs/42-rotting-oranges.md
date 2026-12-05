# 42. Rotting Oranges

**Difficulty:** Medium  
**Pattern:** Graphs (Multi-Source Breadth-First Search)

---

## Problem Statement

You are given an `m x n` grid where:
- `0` = empty cell
- `1` = fresh orange
- `2` = rotten orange

Every minute, any fresh orange adjacent (4-directionally) to a rotten orange becomes rotten. Return the **minimum number of minutes** until no fresh oranges remain, or `-1` if impossible.

### Example
```text
grid = [
  [2,1,1],
  [1,1,0],
  [0,1,1]
]
Output: 4
```

---

## Intuition: Why Multi-Source BFS (Not DFS)?

All rotten oranges spread rot **simultaneously** at minute 0, minute 1, minute 2, etc. That's a classic **shortest-distance / simultaneous wave** problem, which calls for **Multi-Source BFS**:
1. Scan the grid once:
   - Enqueue **all** initially rotten oranges `(r, c)` into the `Queue` (all at minute 0!).
   - Count total `freshCount`.
2. If `freshCount == 0`, return `0` immediately.
3. Run BFS level by level:
   - Each full level (`levelSize = queue.Count`) represents **1 minute**.
   - Only increment `minutes` if at least one fresh orange rotted during that wave (or check `while (queue.Count > 0 && freshCount > 0)`!).
   - Whenever a fresh neighbor `1` is reached, mark it `2` immediately (so it isn't enqueued twice), decrement `freshCount`, and enqueue it.
4. At the end, return `freshCount == 0 ? minutes : -1`.

---

## Step-by-Step Dry Run

`[[2,1,1],[1,1,0],[0,1,1]]`, `freshCount = 6`, queue `[(0,0)]`:
- **Minute 1:** `(0,1)` and `(1,0)` rot (`freshCount = 4`).
- **Minute 2:** `(0,2)` and `(1,1)` rot (`freshCount = 2`).
- **Minute 3:** `(2,1)` rots (`freshCount = 1`).
- **Minute 4:** `(2,2)` rots (`freshCount = 0`).
Loop ends (`freshCount == 0`) -> return `4`!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    private static readonly (int dr, int dc)[] Directions =
    {
        (1, 0), (-1, 0), (0, 1), (0, -1)
    };

    public int OrangesRotting(int[][] grid)
    {
        int rows = grid.Length;
        int cols = grid[0].Length;
        Queue<(int r, int c)> queue = new Queue<(int r, int c)>();
        int freshCount = 0;

        for (int r = 0; r < rows; r++)
        {
            for (int c = 0; c < cols; c++)
            {
                if (grid[r][c] == 2)
                {
                    queue.Enqueue((r, c));
                }
                else if (grid[r][c] == 1)
                {
                    freshCount++;
                }
            }
        }

        int minutes = 0;
        while (queue.Count > 0 && freshCount > 0)
        {
            int waveSize = queue.Count;
            for (int i = 0; i < waveSize; i++)
            {
                (int r, int c) = queue.Dequeue();
                foreach ((int dr, int dc) in Directions)
                {
                    int nr = r + dr;
                    int nc = c + dc;

                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1)
                    {
                        grid[nr][nc] = 2;
                        freshCount--;
                        queue.Enqueue((nr, nc));
                    }
                }
            }
            minutes++;
        }

        return freshCount == 0 ? minutes : -1;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(m \cdot n)$ — each cell is enqueued at most once.
- **Space Complexity:** $O(m \cdot n)$ — queue size in the worst case.

---

## Edge Cases & Interview Tips
- **No fresh oranges at start:** `while (queue.Count > 0 && freshCount > 0)` never runs, `minutes = 0`, returns `0`!
- **Isolated fresh orange:** `queue` empties while `freshCount > 0`, returns `-1`.
