# 38. Permutations

**Difficulty:** Medium  
**Pattern:** Backtracking (Order Matters + `used[]` Tracking)

---

## Problem Statement

Given an array `nums` of **distinct** integers, return all possible permutations in any order.

### Example
```text
Input:  nums = [1, 2, 3]
Output: [[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]]
```

---

## Intuition: Permutations vs. Subsets

In **Subsets/Combinations**, order didn't matter (`[1, 2]` == `[2, 1]`), so we only moved forward.  
In **Permutations**, order **does** matter (`[1, 2]` != `[2, 1]`), so at every position we can pick **any** number from `nums` that hasn't been used yet in the current path!

We track which indices are already in `current` using a `bool[] used` array:
1. If `current.Count == nums.Length`, save a copy of `current` and return.
2. Loop `i` from `0` to `nums.Length - 1`:
   - If `used[i]` is `true`, skip it.
   - Mark `used[i] = true` and `current.Add(nums[i])`.
   - Recurse.
   - **Backtrack:** `current.RemoveAt(current.Count - 1)` and `used[i] = false`.

---

## Step-by-Step Dry Run

`nums = [1, 2]`
- `current = []`:
  - Pick `1` (`used=[T, F]`):
    - Pick `2` (`used=[T, T]`): `current=[1, 2]` -> **save `[1, 2]`**!
    - Backtrack `2`, backtrack `1`.
  - Pick `2` (`used=[F, T]`):
    - Pick `1` (`used=[T, T]`): `current=[2, 1]` -> **save `[2, 1]`**!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> Permute(int[] nums)
    {
        IList<IList<int>> result = new List<IList<int>>();
        bool[] used = new bool[nums.Length];
        Backtrack(nums, used, new List<int>(), result);
        return result;
    }

    private void Backtrack(int[] nums, bool[] used, List<int> current, IList<IList<int>> result)
    {
        if (current.Count == nums.Length)
        {
            result.Add(new List<int>(current));
            return;
        }

        for (int i = 0; i < nums.Length; i++)
        {
            if (used[i]) continue;

            used[i] = true;
            current.Add(nums[i]);

            Backtrack(nums, used, current, result);

            current.RemoveAt(current.Count - 1);
            used[i] = false;
        }
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n \cdot n!)$ — there are $n!$ permutations, and copying each takes $O(n)$.
- **Space Complexity:** $O(n)$ for `used` and recursion depth (excluding output).

---

## Edge Cases & Interview Tips
- **Using `bool[] used` vs `current.Contains(nums[i])`:** `used[i]` is $O(1)$ lookup, whereas `List.Contains` is $O(n)$ on every step. Always use `bool[] used`!
