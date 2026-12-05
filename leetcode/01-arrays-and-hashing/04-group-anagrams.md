# 04. Group Anagrams (Medium)

## Problem Summary
Group an array of strings so that all anagrams sit together in sub-lists.

## Intuition
Two words are anagrams if and only if they produce the **same canonical key** when their characters are sorted (e.g., `"eat"` and `"tea"` both become `"aet"`). Map `sortedKey -> List<string>` in a `Dictionary`.

## C# Solution
```csharp
public class Solution {
    public IList<IList<string>> GroupAnagrams(string[] strs) {
        var map = new Dictionary<string, IList<string>>();
        foreach (string s in strs) {
            char[] chars = s.ToCharArray();
            Array.Sort(chars);
            string key = new string(chars);
            if (!map.TryGetValue(key, out var group)) {
                group = new List<string>();
                map[key] = group;
            }
            group.Add(s);
        }
        return new List<IList<string>>(map.Values);
    }
}
```
- **Time:** `O(n · k log k)` · **Space:** `O(n · k)`
