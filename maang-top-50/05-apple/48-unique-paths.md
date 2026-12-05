# 48. Unique Paths

**Asked at:** Apple, Google, Meta, Amazon  
**Difficulty:** Medium  
**Pattern:** 2D / 1D Dynamic Programming

---

## Problem Statement

A robot starts at the top-left corner `(0, 0)` of an `m x n` grid and can only move **right** or **down**. How many unique paths reach the bottom-right corner `(m - 1, n - 1)`?

---

## Explanation While Solving

Every cell `(r, c)` can only be reached from `(r - 1, c)` (above) or `(r, c - 1)` (left):
$$\text{dp}[r, c] = \text{dp}[r - 1, c] + \text{dp}[r, c - 1]$$
With a **1D array `row[n]`** initialized to all `1`s, for each row `1..m-1` we simply update `row[c] += row[c - 1]` in $O(n)$ space!

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int UniquePaths(int m, int n)
    {
        int[] row = new int[n];
        Array.Fill(row, 1);

        for (int r = 1; r < m; r++)
        {
            for (int c = 1; c < n; c++)
            {
                row[c] += row[c - 1];
            }
        }

        return row[n - 1];
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(m \cdot n)$
- **Space Complexity:** $O(n)$
