# 02. Set Matrix Zeroes

**Asked at:** Microsoft, Amazon, Meta  
**Difficulty:** Medium  
**Pattern:** In-Place Matrix Marking

---

## Problem Statement

Given an `m x n` integer matrix, if an element is `0`, set its **entire row and column** to `0` **in-place**.

### Example
```text
Input:  [[1,1,1],       Output: [[1,0,1],
         [1,0,1],                [0,0,0],
         [1,1,1]]                [1,0,1]]
```

---

## Explanation While Solving

### 1. Why Naive In-Place Fails
If you zero out a row/column *while* scanning, you won't know whether a `0` you encounter later was an **original** `0` or one you just wrote!
Using `bool[m] zeroRow` and `bool[n] zeroCol` works in $O(m + n)$ space, **but Microsoft interviewers will ask: "Can you do it in $O(1)$ extra space?"**

### 2. Optimal $O(1)$ Space: Use Row 0 and Col 0 as Markers!
Use the **first row** and **first column** of the matrix itself as our `zeroRow` and `zeroCol` flags:
- Wait: `matrix[0][0]` belongs to **both** Row 0 and Col 0! So keep one extra boolean `firstColZero` for Column 0, and let `matrix[0][0]` represent Row 0.
- **Pass 1:** Scan the matrix. If `matrix[r][c] == 0`, mark `matrix[r][0] = 0` and (if `c == 0`, `firstColZero = true`, else `matrix[0][c] = 0`).
- **Pass 2 (Inner cells `r >= 1, c >= 1`):** If `matrix[r][0] == 0 || matrix[0][c] == 0`, set `matrix[r][c] = 0`.
- **Pass 3 (Row 0 & Col 0):** If `matrix[0][0] == 0`, zero out Row 0. If `firstColZero`, zero out Col 0.

---

## C# Solution

```csharp
public class Solution
{
    public void SetZeroes(int[][] matrix)
    {
        int rows = matrix.Length;
        int cols = matrix[0].Length;
        bool firstColZero = false;

        // Pass 1: Record which rows and columns need to be zeroed
        for (int r = 0; r < rows; r++)
        {
            if (matrix[r][0] == 0) firstColZero = true;

            for (int c = 1; c < cols; c++)
            {
                if (matrix[r][c] == 0)
                {
                    matrix[r][0] = 0;
                    matrix[0][c] = 0;
                }
            }
        }

        // Pass 2: Zero inner cells based on first row & first column markers
        for (int r = 1; r < rows; r++)
        {
            for (int c = 1; c < cols; c++)
            {
                if (matrix[r][0] == 0 || matrix[0][c] == 0)
                {
                    matrix[r][c] = 0;
                }
            }
        }

        // Pass 3: Zero first row and first column if needed
        if (matrix[0][0] == 0)
        {
            for (int c = 0; c < cols; c++) matrix[0][c] = 0;
        }

        if (firstColZero)
        {
            for (int r = 0; r < rows; r++) matrix[r][0] = 0;
        }
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(m \cdot n)$
- **Space Complexity:** $O(1)$

## Interviewer Follow-Ups
- **Order matters in Pass 3:** Always zero Row 0 *before* Col 0 (or check `matrix[0][0]` before overwriting it with `firstColZero`) so `matrix[0][0]` isn't prematurely clobbered!
