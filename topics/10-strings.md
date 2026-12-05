# Topic 10: Strings

## 1. C# String Essentials (`Immutable` vs. `StringBuilder`)
In C#, `string` is **immutable**—doing `s += ch` inside a loop of 10,000 iterations creates 10,000 new strings (`O(n²)`)! Always use **`StringBuilder`** (`O(n)`) when building strings in a loop.

---

## 2. C# Example: Longest Palindromic Substring (`Expand Around Center`, `O(n²)`)
```csharp
static string LongestPalindrome(string s) {
    int start = 0, maxLen = 0;
    void Expand(int l, int r) {
        while (l >= 0 && r < s.Length && s[l] == s[r]) { l--; r++; }
        if (r - l - 1 > maxLen) { start = l + 1; maxLen = r - l - 1; }
    }
    for (int i = 0; i < s.Length; i++) {
        Expand(i, i);     // Odd length
        Expand(i, i + 1); // Even length
    }
    return s.Substring(start, maxLen);
}
```

---

## 3. Practice Problems
1. **Easy:** Reverse words in a string (`"  hello world  " → "world hello"`).
2. **Medium:** String Compression (`['a','a','b','b','c'] → "a2b2c1"`).
3. **Hard:** KMP (Knuth-Morris-Pratt) Substring Search in `O(n + m)` using LPS array.
