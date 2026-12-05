# 01. Spiral Matrix

**Asked at:** Microsoft, Amazon, Apple  
**Difficulty:** Medium  
**Pattern:** 2D Matrix Traversal (Four Boundaries)

---

## Problem Statement

Given an `m x n` matrix, return all elements of the matrix in **spiral order** (clockwise from the outside inward).

### Example
```text
Input:  [[1,2,3],
         [4,5,6],
         [7,8,9]]
Output: [1, 2, 3, 6, 9, 8, 7, 4, 5]
```

---

## Explanation While Solving

### How to Think About It
Instead of tracking a `visited` matrix (which wastes $O(m \cdot n)$ space), notice that a spiral is just **peeling off the outer rectangle layer by layer**.
Maintain 4 shrinking boundaries:
- `top = 0`, `bottom = rows - 1`
- `left = 0`, `right = cols - 1`

In each loop iteration while `top <= bottom && left <= right`:
1. **Left -> Right** along `top` row, then `top++`.
2. **Top -> Bottom** along `right` column, then `right--`.
3. **Right -> Left** along `bottom` row (only if `top <= bottom` still holds!), then `bottom--`.
4. **Bottom -> Top** along `left` column (only if `left <= right` still holds!), then `left++`.

**Why the `if (top <= bottom)` and `if (left <= right)` guards?**  
On a non-square matrix (like a single row `[[1, 2, 3]]` or single column), Step 1 increments `top` past `bottom`, so without the guard Step 3 would re-read the same row backward!

---

## Step-by-Step Dry Run

`[[1,2,3],[4,5,6],[7,8,9]]`
- `top=0, bottom=2, left=0, right=2`
- Top row: `1, 2, 3` (`top=1`)
- Right col: `6, 9` (`right=1`)
- Bottom row (`1 <= 2`): `8, 7` (`bottom=1`)
- Left col (`0 <= 1`): `4` (`left=1`)
- Next loop (`top=1, bottom=1, left=1, right=1`):
  - Top row: `5` (`top=2`). `top > bottom`, so Steps 3 & 4 are skipped!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public IList<int> SpiralOrder(int[][] matrix)
    {
        List<int> result = new List<int>();
        int top = 0, bottom = matrix.Length - 1;
        int left = 0, right = matrix[0].Length - 1;

        while (top <= bottom && left <= right)
        {
            for (int c = left; c <= right; c++)
                result.Add(matrix[top][c]);
            top++;

            for (int r = top; r <= bottom; r++)
                result.Add(matrix[r][right]);
            right--;

            if (top <= bottom)
            {
                for (int c = right; c >= left; c--)
                    result.Add(matrix[bottom][c]);
                bottom--;
            }

            if (left <= right)
            {
                for (int r = bottom; r >= top; r--)
                    result.Add(matrix[r][left]);
                left++;
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(m \cdot n)$ — every cell is visited once.
- **Space Complexity:** $O(1)$ auxiliary space (excluding the output list).

## Interviewer Follow-Ups
- *"What if the matrix is 1xN or Nx1?"* — The `if (top <= bottom)` and `if (left <= right)` guards handle 1D matrices cleanly without duplicates.
