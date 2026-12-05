# 44. Majority Element

**Asked at:** Apple, Amazon, Google  
**Difficulty:** Easy  
**Pattern:** Boyer-Moore Voting Algorithm ($O(1)$ Space)

---

## Problem Statement

Given an array `nums` of size `n`, return the **majority element** — the element that appears **more than `n / 2` times** (guaranteed to exist).

---

## Explanation While Solving

A `Dictionary<int, int>` takes $O(n)$ space.  
**Boyer-Moore Voting Algorithm** solves it in **$O(1)$ space**:
- Maintain `candidate` and `count = 0`.
- When `count == 0`, adopt the current number as `candidate`.
- If `num == candidate`, `count++`; else `count--`.
- Since the true majority appears $> n / 2$ times, every non-majority element can at best cancel out one occurrence of the majority, leaving the majority as `candidate` at the end!

---

## C# Solution

```csharp
public class Solution
{
    public int MajorityElement(int[] nums)
    {
        int candidate = 0;
        int count = 0;

        foreach (int num in nums)
        {
            if (count == 0)
            {
                candidate = num;
            }

            count += (num == candidate) ? 1 : -1;
        }

        return candidate;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$
