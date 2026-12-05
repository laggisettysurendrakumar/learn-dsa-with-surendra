# 35. Search Suggestions System

**Asked at:** Amazon (classic OA + onsite!)  
**Difficulty:** Medium  
**Pattern:** Sorting + Two Pointers Narrowing

---

## Problem Statement

Given an array of strings `products` and a string `searchWord`, after each character of `searchWord` is typed, return at most **3** lexicographically minimum products that share the current prefix.

---

## Explanation While Solving

While a Trie works, **Sorting + Two Pointers** is cleaner and faster to code in an interview:
1. Sort `products` lexicographically (`StringComparer.Ordinal`).
2. Maintain a shrinking window `[left, right]` of matching products (`left = 0, right = n - 1`).
3. For each character `c = searchWord[i]` at position `i`:
   - Advance `left` while `products[left]` is too short or `products[left][i] != c`.
   - Retreat `right` while `products[right]` is too short or `products[right][i] != c`.
   - Take up to `min(3, right - left + 1)` items starting at `left`!

---

## C# Solution

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<string>> SuggestedProducts(string[] products, string searchWord)
    {
        Array.Sort(products, StringComparer.Ordinal);
        IList<IList<string>> result = new List<IList<string>>();

        int left = 0, right = products.Length - 1;

        for (int i = 0; i < searchWord.Length; i++)
        {
            char c = searchWord[i];

            while (left <= right && (products[left].Length <= i || products[left][i] != c))
                left++;

            while (left <= right && (products[right].Length <= i || products[right][i] != c))
                right--;

            List<string> suggestions = new List<string>();
            int count = Math.Min(3, right - left + 1);
            for (int k = 0; k < count; k++)
            {
                suggestions.Add(products[left + k]);
            }

            result.Add(suggestions);
        }

        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n \log n + m)$ where $n = \text{products.Length}$ and $m = \text{searchWord.Length}$.
- **Space Complexity:** $O(1)$ auxiliary space (excluding sorting & output).
