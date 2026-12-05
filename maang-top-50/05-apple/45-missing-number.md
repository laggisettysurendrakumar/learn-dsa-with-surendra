# 45. Missing Number

**Asked at:** Apple, Amazon, Microsoft  
**Difficulty:** Easy  
**Pattern:** Bit Manipulation (XOR) / Gauss Sum

---

## Problem Statement

Given an array `nums` containing `n` distinct numbers in the range `[0, n]`, return the **only number** in the range that is missing from the array.

### Example
```text
Input:  nums = [3, 0, 1]
Output: 2
```

---

## Explanation While Solving

Using **XOR (`^`)** avoids any integer overflow:
- Recall: `a ^ a = 0` and `a ^ 0 = a`.
- XOR all indices `0..n` together with all elements `nums[0..n-1]`.
- Every present number cancels out with its matching index, leaving **only the missing number**!

---

## C# Solution

```csharp
public class Solution
{
    public int MissingNumber(int[] nums)
    {
        int xor = nums.Length;
        for (int i = 0; i < nums.Length; i++)
        {
            xor ^= i ^ nums[i];
        }
        return xor;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$
