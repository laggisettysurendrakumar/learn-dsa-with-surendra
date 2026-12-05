# 17. Insert Interval

**Asked at:** Google, Meta, Amazon  
**Difficulty:** Medium  
**Pattern:** Intervals (Three-Phase Linear Scan)

---

## Problem Statement

You are given an array of non-overlapping `intervals` sorted by start time, and a `newInterval = [start, end]`. Insert `newInterval` into `intervals` such that `intervals` remains sorted and non-overlapping (merge if necessary).

### Example
```text
Input:  intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]
```

---

## Explanation While Solving

Because `intervals` is **already sorted**, we don't need $O(n \log n)$ sorting! Just walk once in 3 clean phases:
1. **Before overlap:** Add all intervals that end strictly before `newInterval` starts (`intervals[i][1] < newInterval[0]`).
2. **Merge overlap:** While `intervals[i][0] <= newInterval[1]`, expand `newInterval` to `[min(start), max(end)]`. Then add `newInterval`.
3. **After overlap:** Add all remaining intervals.

---

## C# Solution

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int[][] Insert(int[][] intervals, int[] newInterval)
    {
        List<int[]> result = new List<int[]>();
        int i = 0;
        int n = intervals.Length;

        // 1. Add all intervals ending before newInterval starts
        while (i < n && intervals[i][1] < newInterval[0])
        {
            result.Add(intervals[i++]);
        }

        // 2. Merge all overlapping intervals into newInterval
        while (i < n && intervals[i][0] <= newInterval[1])
        {
            newInterval[0] = Math.Min(newInterval[0], intervals[i][0]);
            newInterval[1] = Math.Max(newInterval[1], intervals[i][1]);
            i++;
        }
        result.Add(newInterval);

        // 3. Add remaining intervals
        while (i < n)
        {
            result.Add(intervals[i++]);
        }

        return result.ToArray();
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(n)$ for the output list.
