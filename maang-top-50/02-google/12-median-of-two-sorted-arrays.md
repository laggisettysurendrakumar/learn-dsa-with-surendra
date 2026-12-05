# 12. Median of Two Sorted Arrays

**Asked at:** Google, Microsoft, Meta, Amazon  
**Difficulty:** Hard  
**Pattern:** Binary Search on Partition

---

## Problem Statement

Given two sorted arrays `nums1` and `nums2` of sizes `m` and `n`, return the **median** of the two sorted arrays in **$O(\log(\min(m, n)))$** time.

### Example
```text
Input:  nums1 = [1, 3], nums2 = [2]       -> Output: 2.0
Input:  nums1 = [1, 2], nums2 = [3, 4]    -> Output: 2.5
```

---

## Explanation While Solving

Merging the two arrays takes $O(m + n)$. To hit **$O(\log(\min(m, n)))$**, we binary search on **how many elements to take from the smaller array `A`** into the left half of the combined sorted array!

- Total elements in left half: `half = (m + n + 1) / 2`.
- If we take `i` elements from `A` (`nums1`), we must take `j = half - i` elements from `B` (`nums2`).
- Valid partition condition:
  - `A[i - 1] <= B[j]` **AND** `B[j - 1] <= A[i]` (using `-infinity` / `+infinity` when `i` or `j` hits `0` or array length).
- If `A[i - 1] > B[j]`, we took too many from `A` -> move `high = i - 1`.
- Else if `B[j - 1] > A[i]`, we took too few from `A` -> move `low = i + 1`.
- Once valid:
  - If `(m + n)` is odd -> `max(leftA, leftB)`.
  - If even -> `(max(leftA, leftB) + min(rightA, rightB)) / 2.0`.

---

## C# Solution

```csharp
using System;

public class Solution
{
    public double FindMedianSortedArrays(int[] nums1, int[] nums2)
    {
        if (nums1.Length > nums2.Length)
        {
            return FindMedianSortedArrays(nums2, nums1);
        }

        int m = nums1.Length, n = nums2.Length;
        int half = (m + n + 1) / 2;
        int low = 0, high = m;

        while (low <= high)
        {
            int i = low + (high - low) / 2;
            int j = half - i;

            int leftA = i > 0 ? nums1[i - 1] : int.MinValue;
            int rightA = i < m ? nums1[i] : int.MaxValue;
            int leftB = j > 0 ? nums2[j - 1] : int.MinValue;
            int rightB = j < n ? nums2[j] : int.MaxValue;

            if (leftA <= rightB && leftB <= rightA)
            {
                if ((m + n) % 2 == 1)
                {
                    return Math.Max(leftA, leftB);
                }
                return (Math.Max(leftA, leftB) + Math.Min(rightA, rightB)) / 2.0;
            }
            else if (leftA > rightB)
            {
                high = i - 1;
            }
            else
            {
                low = i + 1;
            }
        }

        return 0.0;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(\log(\min(m, n)))$
- **Space Complexity:** $O(1)$
