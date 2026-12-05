# 14. Minimum Window Substring (Hard)

## Problem Summary
Find the shortest substring of `s` that contains every character (with multiplicity) of `t`.

## Intuition
1. Count required characters of `t` in `need[128]`.
2. Expand `right` until `missing == 0` (all chars of `t` covered).
3. Shrink `left` as much as possible while `missing == 0` to record the minimum window!

## C# Solution
```csharp
public class Solution {
    public string MinWindow(string s, string t) {
        if (t.Length > s.Length) return "";
        int[] need = new int[128];
        foreach (char c in t) need[c]++;
        int missing = t.Length, left = 0, bestStart = 0, bestLen = int.MaxValue;

        for (int right = 0; right < s.Length; right++) {
            if (need[s[right]]-- > 0) missing--;
            while (missing == 0) {
                if (right - left + 1 < bestLen) {
                    bestLen = right - left + 1;
                    bestStart = left;
                }
                if (++need[s[left++]] > 0) missing++;
            }
        }
        return bestLen == int.MaxValue ? "" : s.Substring(bestStart, bestLen);
    }
}
```
- **Time:** `O(n + m)` · **Space:** `O(1)` (ASCII 128)
