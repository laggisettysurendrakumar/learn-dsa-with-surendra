# 41. Longest Palindromic Substring

**Asked at:** Apple, Amazon, Microsoft  
**Difficulty:** Medium  
**Pattern:** Expand Around Center

---

## Problem Statement

Given a string `s`, return the **longest palindromic substring** in `s`.

### Example
```text
Input:  s = "babad"
Output: "bab" (or "aba")
```

---

## Explanation While Solving

Checking all $O(n^2)$ substrings takes $O(n^3)$ time.  
Instead, notice every palindrome mirrors outward from a **center**:
- Odd-length palindrome: center at `(i, i)` (e.g., `"aba"`).
- Even-length palindrome: center at `(i, i + 1)` (e.g., `"abba"`).

For each index `i`, expand outward as long as `left >= 0 && right < s.Length && s[left] == s[right]` and track the longest `(bestStart, bestLength)`!

---

## C# Solution

```csharp
public class Solution
{
    public string LongestPalindrome(string s)
    {
        if (s.Length < 2) return s;

        int bestStart = 0;
        int bestLen = 1;

        for (int i = 0; i < s.Length; i++)
        {
            Expand(s, i, i, ref bestStart, ref bestLen);     // Odd length
            Expand(s, i, i + 1, ref bestStart, ref bestLen); // Even length
        }

        return s.Substring(bestStart, bestLen);
    }

    private void Expand(string s, int left, int right, ref int bestStart, ref int bestLen)
    {
        while (left >= 0 && right < s.Length && s[left] == s[right])
        {
            left--;
            right++;
        }

        int len = right - left - 1;
        if (len > bestLen)
        {
            bestLen = len;
            bestStart = left + 1;
        }
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n^2)$
- **Space Complexity:** $O(1)$ auxiliary space.
