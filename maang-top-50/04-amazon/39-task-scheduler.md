# 39. Task Scheduler

**Asked at:** Amazon, Meta, Microsoft  
**Difficulty:** Medium  
**Pattern:** Greedy + Frequency Math

---

## Problem Statement

Given CPU `tasks` (`'A'`–`'Z'`) and a cooldown `n` between two identical tasks, return the **minimum number of intervals** (including idle slots) needed to finish all tasks.

### Example
```text
Input:  tasks = ['A','A','A','B','B','B'], n = 2
Output: 8  (A -> B -> idle -> A -> B -> idle -> A -> B)
```

---

## Explanation While Solving

The task(s) with the **maximum frequency `maxFreq`** dictate the frame:
- Place the `maxFreq` copies of the most frequent task spaced `n + 1` apart:
  - There are `maxFreq - 1` full chunks of size `n + 1`, plus `countOfMaxFreqTasks` tasks in the final partial chunk!
  - Frame length = `(maxFreq - 1) * (n + 1) + countOfMaxFreqTasks`.
- If there are so many other tasks that no idle slots are needed, the answer is simply `tasks.Length`!
- Therefore: `Math.Max(tasks.Length, (maxFreq - 1) * (n + 1) + countOfMax)`!

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int LeastInterval(char[] tasks, int n)
    {
        int[] freq = new int[26];
        int maxFreq = 0;

        foreach (char t in tasks)
        {
            int count = ++freq[t - 'A'];
            maxFreq = Math.Max(maxFreq, count);
        }

        int maxCount = 0;
        foreach (int f in freq)
        {
            if (f == maxFreq) maxCount++;
        }

        int frameTime = (maxFreq - 1) * (n + 1) + maxCount;
        return Math.Max(tasks.Length, frameTime);
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(T)$ where $T = \text{tasks.Length}$.
- **Space Complexity:** $O(1)$ (fixed 26-element array).
