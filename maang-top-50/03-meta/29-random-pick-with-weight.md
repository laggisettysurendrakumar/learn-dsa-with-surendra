# 29. Random Pick with Weight

**Asked at:** Meta (very high frequency!), Google  
**Difficulty:** Medium  
**Pattern:** Prefix Sum + Binary Search

---

## Problem Statement

Given an array of positive integer weights `w`, implement `PickIndex()` which randomly picks an index `i` with probability `w[i] / sum(w)`.

### Example
```text
w = [1, 3] -> index 0 has 25% chance, index 1 has 75% chance.
```

---

## Explanation While Solving

Imagine laying out the weights as contiguous buckets on a number line:
- `w = [1, 3, 2]` -> Prefix sums: `[1, 4, 6]`.
  - Bucket `0`: `[1]` (length 1)
  - Bucket `1`: `[2, 3, 4]` (length 3)
  - Bucket `2`: `[5, 6]` (length 2)
- Pick a uniform random integer `target` in `[1, totalSum]`.
- Use **Binary Search** to find the **first index** where `prefix[mid] >= target`!

---

## C# Solution

```csharp
using System;

public class Solution
{
    private readonly int[] _prefix;
    private readonly int _total;
    private readonly Random _random = new Random();

    public Solution(int[] w)
    {
        _prefix = new int[w.Length];
        int running = 0;
        for (int i = 0; i < w.Length; i++)
        {
            running += w[i];
            _prefix[i] = running;
        }
        _total = running;
    }

    public int PickIndex()
    {
        int target = _random.Next(1, _total + 1);
        int left = 0, right = _prefix.Length - 1;

        while (left < right)
        {
            int mid = left + (right - left) / 2;
            if (_prefix[mid] < target)
            {
                left = mid + 1;
            }
            else
            {
                right = mid;
            }
        }

        return left;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$ constructor, $O(\log n)$ per `PickIndex()`.
- **Space Complexity:** $O(n)$ for `_prefix`.
