# 21. Valid Palindrome II

**Asked at:** Meta (very high frequency), Amazon  
**Difficulty:** Easy  
**Pattern:** Two Pointers (One-Deletion Branch)

---

## Problem Statement

Given a string `s`, return `true` if `s` can become a **palindrome after deleting at most one character**.

### Example
```text
Input:  s = "abca"
Output: true  (delete 'b' or 'c')
```

---

## Explanation While Solving

Meta interviewers love this problem for its clean two-pointer logic:
1. Move `left = 0` and `right = s.Length - 1` inward while `s[left] == s[right]`.
2. The **first time** `s[left] != s[right]`, we have **one deletion left** — so either:
   - Skip `left` and check if `s[left + 1 .. right]` is a strict palindrome, **OR**
   - Skip `right` and check if `s[left .. right - 1]` is a strict palindrome!

---

## C# Solution

```csharp
public class Solution
{
    public bool ValidPalindrome(string s)
    {
        int left = 0, right = s.Length - 1;

        while (left < right)
        {
            if (s[left] != s[right])
            {
                return IsPalindrome(s, left + 1, right) || IsPalindrome(s, left, right - 1);
            }
            left++;
            right--;
        }

        return true;
    }

    private bool IsPalindrome(string s, int left, int right)
    {
        while (left < right)
        {
            if (s[left++] != s[right--]) return false;
        }
        return true;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$ — at most two linear scans after the first mismatch.
- **Space Complexity:** $O(1)$
