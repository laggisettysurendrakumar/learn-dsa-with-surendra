# 03. Rotate Image

**Asked at:** Microsoft, Amazon, Apple, Meta  
**Difficulty:** Medium  
**Pattern:** 2D Matrix (Transpose + Row Reverse)

---

## Problem Statement

You are given an `n x n` 2D matrix representing an image. Rotate the image by **90 degrees clockwise** **in-place** (without allocating another 2D matrix).

### Example
```text
Input:  [[1,2,3],       Output: [[7,4,1],
         [4,5,6],                [8,5,2],
         [7,8,9]]                [9,6,3]]
```

---

## Explanation While Solving

Rotating 4 corners in a ring works, **but** keeping track of 4-way index swaps (`[r][c]`, `[c][n-1-r]`, etc.) is error-prone under interview pressure.

### The Cleanest Trick: Transpose + Reverse Each Row!
1. **Transpose** the matrix across its main diagonal (`swap(matrix[r][c], matrix[c][r])` for `c > r`):
   - `[[1,2,3],[4,5,6],[7,8,9]]` → `[[1,4,7],[2,5,8],[3,6,9]]`
2. **Reverse each row**:
   - `[1,4,7]` → `[7,4,1]`
   - `[2,5,8]` → `[8,5,2]`
   - `[3,6,9]` → `[9,6,3]`

That's an exact **90° clockwise rotation** in 10 lines of bug-free code!

---

## C# Solution

```csharp
using System;

public class Solution
{
    public void Rotate(int[][] matrix)
    {
        int n = matrix.Length;

        // Step 1: Transpose (swap upper triangle with lower triangle)
        for (int r = 0; r < n; r++)
        {
            for (int c = r + 1; c < n; c++)
            {
                (matrix[r][c], matrix[c][r]) = (matrix[c][r], matrix[r][c]);
            }
        }

        // Step 2: Reverse each row
        for (int r = 0; r < n; r++)
        {
            Array.Reverse(matrix[r]);
        }
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n^2)$
- **Space Complexity:** $O(1)$

## Interviewer Follow-Ups
- **How to rotate 90° counter-clockwise?** Reverse each row *first*, then transpose (or transpose, then reverse each column)!
