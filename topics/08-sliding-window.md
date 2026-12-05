# Topic 8: Sliding Window

## 1. Plain-English Intuition ("Train Window")
Suppose you want the maximum sum of **any `k` consecutive elements**.
- **Naive (`O(n * k)`):** Re-add all `k` elements from scratch at every index.
- **Sliding Window (`O(n)`):** Slide the window 1 step right—just **add the new right element** and **subtract the old left element**!
- **Variable-Size Window:** Expand `right` until a rule breaks, then shrink `left` until valid again (great for *"Longest Substring Without Repeating Characters"*).

---

## 2. C# Example: Longest Substring Without Repeating Characters (`O(n)`)
```csharp
static int LengthOfLongestSubstring(string s) {
    var lastSeen = new Dictionary<char, int>();
    int left = 0, best = 0;
    for (int right = 0; right < s.Length; right++) {
        if (lastSeen.TryGetValue(s[right], out int prev) && prev >= left) {
            left = prev + 1; // Shrink window past duplicate!
        }
        lastSeen[s[right]] = right;
        best = Math.Max(best, right - left + 1);
    }
    return best;
}
```

---

## 3. Practice Problems
1. **Easy:** Maximum sum of a subarray of fixed size `k`.
2. **Medium:** Minimum Size Subarray Sum ≥ `target`.
3. **Hard:** Minimum Window Substring containing all characters of `t`.
