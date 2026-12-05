# 13. Longest Substring Without Repeating Characters (Medium)

## Problem Summary
Find the length of the longest substring in `s` with all unique characters.

## Intuition
Maintain a **Sliding Window** `[left..right]` and a `Dictionary<char, int>` storing each character's last index. When `s[right]` was seen at `prev >= left`, jump `left = prev + 1`!

## C# Solution
```csharp
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        var lastSeen = new Dictionary<char, int>();
        int left = 0, best = 0;
        for (int right = 0; right < s.Length; right++) {
            if (lastSeen.TryGetValue(s[right], out int prev) && prev >= left) {
                left = prev + 1;
            }
            lastSeen[s[right]] = right;
            best = Math.Max(best, right - left + 1);
        }
        return best;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(min(n, m))`
