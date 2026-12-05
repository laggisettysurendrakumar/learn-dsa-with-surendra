# Week 1: Arrays

**Difficulty:** Easy  
**Key Concepts:** Traversal, Sorting, Binary Search  
**Practice Problems:** Two Sum, Rotate Array  
**Focus Notes:** Focus on in-place operations ($O(1)$ extra space)

---

## 1. Key Concepts Explained

### A. Array Traversal & In-Place Operations
Arrays store elements in **contiguous memory**, giving $O(1)$ random access `arr[i]`. An **in-place** algorithm modifies the array directly using swaps or two pointers without allocating a second array.

```csharp
// Reverse a slice of an array in-place: O(n) time, O(1) space
public static void ReverseRange(int[] nums, int left, int right)
{
    while (left < right)
    {
        (nums[left], nums[right]) = (nums[right], nums[left]);
        left++;
        right--;
    }
}
```

### B. Sorting
Sorting (`Array.Sort(nums)`) takes $O(n \log n)$ time and unlocks **Two Pointers**, **Binary Search**, and **Duplicate Grouping**.

### C. Binary Search
When an array is **sorted**, check the midpoint `mid = left + (right - left) / 2` to cut the search space in half each step ($O(\log n)$ time).

```csharp
public static int BinarySearch(int[] nums, int target)
{
    int left = 0, right = nums.Length - 1;
    while (left <= right)
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Two Sum
**Goal:** Return indices `[i, j]` of two numbers in `nums` that add up to `target`.

#### Explanation While Solving
- **Brute Force:** Nested loops checking every `(i, j)` pair take $O(n^2)$.
- **Key Insight:** As we walk through `nums`, for each `nums[i]` we only need to ask: *"Have we already seen `complement = target - nums[i]`?"*
- Store `value -> index` in a `Dictionary<int, int>` so checking `complement` is **$O(1)$**!

```csharp
using System.Collections.Generic;

public class TwoSumSolution
{
    public int[] TwoSum(int[] nums, int target)
    {
        Dictionary<int, int> seen = new Dictionary<int, int>();

        for (int i = 0; i < nums.Length; i++)
        {
            int complement = target - nums[i];
            if (seen.TryGetValue(complement, out int prevIndex))
            {
                return new[] { prevIndex, i };
            }
            seen[nums[i]] = i;
        }

        return System.Array.Empty<int>();
    }
}
```
- **Complexity:** $O(n)$ Time, $O(n)$ Space.

---

### Problem 2: Rotate Array (In-Place!)
**Goal:** Rotate `nums` to the right by `k` steps **in-place** (`[1,2,3,4,5,6,7], k = 3` -> `[5,6,7,1,2,3,4]`).

#### Explanation While Solving
- Copying into a second array takes $O(n)$ space. How do we do it in **$O(1)$ space**?
- Normalize `k %= nums.Length` (rotating by `n` brings the array back to itself!).
- **The 3-Reverse Trick:**
  1. Reverse the **entire** array: `[7,6,5,4,3,2,1]`
  2. Reverse the **first `k`** elements: `[5,6,7,4,3,2,1]`
  3. Reverse the **remaining `n - k`** elements: `[5,6,7,1,2,3,4]`!

```csharp
public class RotateArraySolution
{
    public void Rotate(int[] nums, int k)
    {
        int n = nums.Length;
        k %= n;
        if (k == 0) return;

        Reverse(nums, 0, n - 1);
        Reverse(nums, 0, k - 1);
        Reverse(nums, k, n - 1);
    }

    private void Reverse(int[] nums, int left, int right)
    {
        while (left < right)
        {
            (nums[left], nums[right]) = (nums[right], nums[left]);
            left++;
            right--;
        }
    }
}
```
- **Complexity:** $O(n)$ Time, $O(1)$ Space.

---

## 3. Tips for Remembering the Pattern
- **"In-place array shift/rotation"** $\rightarrow$ Think **"Reverse All, Reverse Part 1, Reverse Part 2"**!
- **"Need a pair summing to `target` in an unsorted array"** $\rightarrow$ Store seen values in a `Dictionary` and look up `target - current`.
- **Always watch `k %= n`** on circular/rotation problems when `k >= nums.Length`.
