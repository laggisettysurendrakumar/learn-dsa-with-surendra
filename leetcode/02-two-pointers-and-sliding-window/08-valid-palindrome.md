# 08. Valid Palindrome (Easy)

## Problem Summary
Return `true` if string `s` reads the same forward and backward after converting uppercase letters to lowercase and ignoring non-alphanumeric characters.

## Intuition
Use **Two Pointers** (`l = 0`, `r = s.Length - 1`). Skip non-alphanumeric characters with `char.IsLetterOrDigit()`, compare lowercased characters, and move inward.

## C# Solution
```csharp
public class Solution {
    public bool IsPalindrome(string s) {
        int l = 0, r = s.Length - 1;
        while (l < r) {
            while (l < r && !char.IsLetterOrDigit(s[l])) l++;
            while (l < r && !char.IsLetterOrDigit(s[r])) r--;
            if (char.ToLowerInvariant(s[l]) != char.ToLowerInvariant(s[r])) return false;
            l++; r--;
        }
        return true;
    }
}
```
- **Time:** `O(n)` · **Space:** `O(1)`
