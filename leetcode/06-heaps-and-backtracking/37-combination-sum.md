# 37. Combination Sum

**Difficulty:** Medium  
**Pattern:** Backtracking (Unbounded Reuse without Duplicate Combinations)

---

## Problem Statement

Given an array of **distinct** positive integers `candidates` and a `target` integer, return all unique combinations of `candidates` where the chosen numbers sum to `target`. The **same number** may be chosen an **unlimited** number of times.

### Example
```text
Input:  candidates = [2, 3, 6, 7], target = 7
Output: [[2, 2, 3], [7]]
```

---

## Intuition: Avoiding Duplicate Permutations (`[2, 2, 3]` vs `[2, 3, 2]`)

If we loop over *all* candidates at every step, we would generate `[2, 2, 3]`, `[2, 3, 2]`, and `[3, 2, 2]` as separate results!

How do we prevent duplicates while still allowing reuse of the same number?
Pass a `startIndex`!
- At step `index`, we can either:
  1. **Pick `candidates[index]` again** -> stay at **`index`** (not `index + 1`!) and subtract `candidates[index]` from `remaining`.
  2. **Skip `candidates[index]` forever** -> move to **`index + 1`**.

Because we never look backward at elements before `index`, combinations are always generated in non-decreasing index order — zero duplicates!

---

## Step-by-Step Dry Run

`candidates = [2, 3]`, `target = 5`
- Start `(index=0, remaining=5, current=[])`
  - Pick `2` -> `(0, 3, [2])`
    - Pick `2` -> `(0, 1, [2, 2])`
      - Pick `2` -> `remaining = -1` -> prune!
      - Skip `2` -> `(1, 1, [2, 2])` -> pick `3` -> `-2` -> prune!
    - Skip `2` -> `(1, 3, [2])`
      - Pick `3` -> `(1, 0, [2, 3])` -> **`remaining == 0` -> SAVE `[2, 3]`!**

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> CombinationSum(int[] candidates, int target)
    {
        IList<IList<int>> result = new List<IList<int>>();
        Backtrack(candidates, 0, target, new List<int>(), result);
        return result;
    }

    private void Backtrack(int[] candidates, int index, int remaining, List<int> current, IList<IList<int>> result)
    {
        if (remaining == 0)
        {
            result.Add(new List<int>(current));
            return;
        }

        if (remaining < 0 || index >= candidates.Length)
        {
            return;
        }

        // Choice 1: Reuse candidates[index] (stay on same index)
        current.Add(candidates[index]);
        Backtrack(candidates, index, remaining - candidates[index], current, result);
        current.RemoveAt(current.Count - 1);

        // Choice 2: Move on to the next candidate
        Backtrack(candidates, index + 1, remaining, current, result);
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(2^{T/M})$ in the worst case, where $T$ is `target` and $M$ is the smallest candidate value (maximum recursion depth is $T/M$).
- **Space Complexity:** $O(T/M)$ recursion stack depth.

---

## Edge Cases & Interview Tips
- **Optional Optimization:** Sorting `candidates` first lets you `break` early as soon as `candidates[i] > remaining` when using a `for` loop.
