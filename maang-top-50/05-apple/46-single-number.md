# 46. Single Number

**Asked at:** Apple, Amazon, Google  
**Difficulty:** Easy  
**Pattern:** Bit Manipulation (XOR)

---

## Problem Statement

Given a non-empty array of integers `nums`, every element appears **twice** except for **one**. Find that single one in $O(n)$ time and $O(1)$ space.

### Example
```text
Input:  nums = [4, 1, 2, 1, 2]
Output: 4
```

---

## Explanation While Solving

`a ^ a = 0` and `a ^ 0 = a`, and XOR is commutative & associative.  
XORing every number in `nums` cancels out all pairs, leaving only the unique number!

---

## C# Solution

```csharp
public class Solution
{
    public int SingleNumber(int[] nums)
    {
        int result = 0;
        foreach (int num in nums)
        {
            result ^= num;
        }
        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$
