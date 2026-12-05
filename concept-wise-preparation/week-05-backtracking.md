# Week 5: Backtracking

**Difficulty:** Medium  
**Key Concepts:** Recursion + Pruning, Decision Trees  
**Practice Problems:** Subsets, Permutations  

---

## 1. Key Concepts Explained

### The Backtracking Template ("Choose → Explore → Undo")
Backtracking explores a **decision tree** of all valid configurations:
1. **Base Case:** If we reached a complete solution, save a **copy** (`new List<int>(current)`).
2. **Loop over choices:**
   - **Choose:** Add choice to `current` / mark `used[i] = true`.
   - **Explore:** Recurse.
   - **Undo (Backtrack):** Remove last item / reset `used[i] = false` so the next branch starts clean!

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Subsets
**Goal:** Return all $2^n$ subsets of distinct `nums`.

#### Explanation While Solving
For each element at `index`, either **Include** it (`current.Add(nums[index])`) or **Exclude** it (`index + 1` without adding).

```csharp
using System.Collections.Generic;

public class SubsetsSolution
{
    public IList<IList<int>> Subsets(int[] nums)
    {
        IList<IList<int>> result = new List<IList<int>>();
        Dfs(nums, 0, new List<int>(), result);
        return result;
    }

    private void Dfs(int[] nums, int index, List<int> current, IList<IList<int>> result)
    {
        if (index == nums.Length)
        {
            result.Add(new List<int>(current));
            return;
        }

        current.Add(nums[index]);
        Dfs(nums, index + 1, current, result);
        current.RemoveAt(current.Count - 1);

        Dfs(nums, index + 1, current, result);
    }
}
```
- **Complexity:** $O(n \cdot 2^n)$ Time, $O(n)$ Stack Space.

---

### Problem 2: Permutations
**Goal:** Return all $n!$ orderings of distinct `nums`.

#### Explanation While Solving
Order matters here (`[1,2]` $\neq$ `[2,1]`), so at every slot we loop `i = 0..n-1` and skip any index where `used[i]` is `true`!

```csharp
using System.Collections.Generic;

public class PermutationsSolution
{
    public IList<IList<int>> Permute(int[] nums)
    {
        IList<IList<int>> result = new List<IList<int>>();
        Dfs(nums, new bool[nums.Length], new List<int>(), result);
        return result;
    }

    private void Dfs(int[] nums, bool[] used, List<int> current, IList<IList<int>> result)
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
            Dfs(nums, used, current, result);
            current.RemoveAt(current.Count - 1);
            used[i] = false;
        }
    }
}
```
- **Complexity:** $O(n \cdot n!)$ Time, $O(n)$ Stack Space.

---

## 3. Tips for Remembering the Pattern
- **Subsets / Combinations** (order doesn't matter) $\rightarrow$ Move **forward only** (`index + 1`).
- **Permutations** (order matters) $\rightarrow$ Loop `0..n-1` with a **`bool[] used`** array.
- **Never forget `new List<int>(current)`** when saving — otherwise all saved lists point to the same empty list at the end!
