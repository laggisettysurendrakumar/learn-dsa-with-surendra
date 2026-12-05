# 48. Longest Increasing Subsequence

**Difficulty:** Medium  
**Pattern:** Dynamic Programming (DP / Patience Sorting with Binary Search)

---

## Problem Statement

Given an integer array `nums`, return the length of the **longest strictly increasing subsequence** (elements do not need to be contiguous, just in left-to-right order).

### Example
```text
Input:  nums = [10, 9, 2, 5, 3, 7, 101, 18]
Output: 4  ([2, 3, 7, 101])
```

---

## Intuition: Two Approaches ($O(n^2)$ DP and $O(n \log n)$ Binary Search)

### 1. Classic DP ($O(n^2)$)
Let `dp[i]` be the length of the longest increasing subsequence **ending at index `i`**.
- Every element is at least length `1` by itself (`dp[i] = 1`).
- For each `j < i`: if `nums[j] < nums[i]`, we can extend `j`'s subsequence -> `dp[i] = max(dp[i], dp[j] + 1)`.
- Answer is `max(dp)`.

### 2. Optimal: Greedy Tails + Binary Search ($O(n \log n)$)
Maintain a list `tails` where `tails[k]` is the **smallest possible ending value** of an increasing subsequence of length `k + 1`.
For each `num` in `nums`:
- If `tails` is empty or `num > tails[^1]`, append `num` (we extended the longest subsequence!).
- Otherwise, use **Binary Search** to find the first element in `tails` that is `>= num` and **replace** it with `num` (keeping the tail as small as possible so future numbers have a better chance to extend it!).
- The final `tails.Count` is the exact LIS length! *(Note: `tails` itself is not the actual subsequence, only its length is guaranteed.)*

---

## Step-by-Step Dry Run ($O(n \log n)$)

`nums = [10, 9, 2, 5, 3, 7, 101, 18]`
- `10` -> `[10]`
- `9`  -> replace `10` -> `[9]`
- `2`  -> replace `9`  -> `[2]`
- `5`  -> append -> `[2, 5]`
- `3`  -> replace `5`  -> `[2, 3]`
- `7`  -> append -> `[2, 3, 7]`
- `101` -> append -> `[2, 3, 7, 101]`
- `18` -> replace `101` -> `[2, 3, 7, 18]`

`tails.Count` = `4`!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public int LengthOfLIS(int[] nums)
    {
        List<int> tails = new List<int>();

        foreach (int num in nums)
        {
            int left = 0;
            int right = tails.Count;

            // Lower-bound binary search: first index where tails[idx] >= num
            while (left < right)
            {
                int mid = left + (right - left) / 2;
                if (tails[mid] < num)
                {
                    left = mid + 1;
                }
                else
                {
                    right = mid;
                }
            }

            if (left == tails.Count)
            {
                tails.Add(num);
            }
            else
            {
                tails[left] = num;
            }
        }

        return tails.Count;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n \log n)$ — binary search for each of the $n$ elements.
- **Space Complexity:** $O(n)$ for `tails`.

---

## Edge Cases & Interview Tips
- **Strictly increasing:** Notice `tails[mid] < num` (not `<=`) so equal values replace an existing tail instead of extending the subsequence length.
- Explaining the $O(n^2)$ DP first and then upgrading to $O(n \log n)$ is a great way to impress interviewers!
