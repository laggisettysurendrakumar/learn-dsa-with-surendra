# 03. Valid Anagram (Easy)

## Problem Summary
Given two lowercase strings `s` and `t`, return `true` if `t` uses the exact same characters with the exact same frequencies as `s`.

## Intuition
- **Sorting (`O(n log n)`):** Sort both strings and compare.
- **Optimal (`O(n)`):** Use a fixed 26-slot `int[26]` frequency array. Increment for `s[i]`, decrement for `t[i]`. If all 26 counts return to `0`, they are anagrams!

## C# Solution
```csharp
public class Solution {
    public bool IsAnagram(string s, string t) {
        if (s.Length != t.Length) return false;
        int[] counts = new int[26];
        for (int i = 0; i < s.Length; i++) {
            counts[s[i] - 'a']++;
            counts[t[i] - 'a']--;
        }
        foreach (int c in counts) {
            if (c != 0) return false;
        }
        return true;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(1)` (fixed 26 chars)
