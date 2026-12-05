# 36. Subsets

**Difficulty:** Medium  
**Pattern:** Backtracking (Include / Exclude Decision Tree)

---

## Problem Statement

Given an integer array `nums` of **unique** elements, return all possible subsets (the power set). The solution set must not contain duplicate subsets.

### Example
```text
Input:  nums = [1, 2, 3]
Output: [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```

---

## Intuition: The Decision Tree

For each number in `nums`, you have exactly **two choices**:
1. **Include** it in the current subset.
2. **Exclude** it from the current subset.

With `n` elements, that creates $2^n$ leaves in a binary decision tree.  
Using **Backtracking**:
- Maintain a `current` list representing the subset built so far.
- At index `i`:
  - **Include `nums[i]`**: `current.Add(nums[i])`, recurse to `i + 1`.
  - **Backtrack (undo)**: `current.RemoveAt(current.Count - 1)`.
  - **Exclude `nums[i]`**: recurse to `i + 1`.
- When `i == nums.Length`, save a **copy** (`new List<int>(current)`) into `result`!

---

## Step-by-Step Dry Run

`nums = [1, 2]`
- `i=0`, `current=[]`
  - Include `1`: `i=1`, `current=[1]`
    - Include `2`: `i=2`, `current=[1, 2]` -> save `[1, 2]`
    - Exclude `2`: `i=2`, `current=[1]` -> save `[1]`
  - Exclude `1`: `i=1`, `current=[]`
    - Include `2`: `i=2`, `current=[2]` -> save `[2]`
    - Exclude `2`: `i=2`, `current=[]` -> save `[]`

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> Subsets(int[] nums)
    {
        IList<IList<int>> result = new List<IList<int>>();
        Backtrack(nums, 0, new List<int>(), result);
        return result;
    }

    private void Backtrack(int[] nums, int index, List<int> current, IList<IList<int>> result)
    {
        if (index == nums.Length)
        {
            result.Add(new List<int>(current));
            return;
        }

        // Choice 1: Include nums[index]
        current.Add(nums[index]);
        Backtrack(nums, index + 1, current, result);

        // Undo choice (backtrack)
        current.RemoveAt(current.Count - 1);

        // Choice 2: Exclude nums[index]
        Backtrack(nums, index + 1, current, result);
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n \cdot 2^n)$ — there are $2^n$ subsets, and copying each subset takes up to $O(n)$.
- **Space Complexity:** $O(n)$ recursion stack + $O(n \cdot 2^n)$ for the output list.

---

## Edge Cases & Interview Tips
- **Always copy `current` (`new List<int>(current)`):** If you write `result.Add(current)`, every entry in `result` will point to the same mutated list and end up empty!
