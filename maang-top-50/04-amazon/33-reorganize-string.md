# 33. Reorganize String

**Asked at:** Amazon, Meta, Google  
**Difficulty:** Medium  
**Pattern:** Greedy + Max-Heap

---

## Problem Statement

Given a string `s`, rearrange the characters so that **no two adjacent characters are the same**. Return any possible rearrangement, or `""` if impossible.

### Example
```text
Input:  s = "aab"  -> Output: "aba"
Input:  s = "aaab" -> Output: ""
```

---

## Explanation While Solving

- **Greedy Insight:** Always place the **most frequent remaining character** next so it doesn't get stranded in a big clump at the end!
- To ensure we never place the same character twice in a row, hold onto the **previously placed** `(char, remainingCount)` in a `prev` variable for one turn before pushing it back into the Max-Heap!
- If at the end `sb.Length != s.Length`, it was impossible -> return `""`.

---

## C# Solution

```csharp
using System.Collections.Generic;
using System.Text;

public class Solution
{
    public string ReorganizeString(string s)
    {
        int[] counts = new int[26];
        foreach (char c in s) counts[c - 'a']++;

        PriorityQueue<(char ch, int count), int> maxHeap = new(
            Comparer<int>.Create((a, b) => b.CompareTo(a))
        );

        for (int i = 0; i < 26; i++)
        {
            if (counts[i] > 0)
            {
                maxHeap.Enqueue(((char)('a' + i), counts[i]), counts[i]);
            }
        }

        StringBuilder sb = new StringBuilder(s.Length);
        (char ch, int count)? prev = null;

        while (maxHeap.Count > 0)
        {
            (char ch, int count) curr = maxHeap.Dequeue();
            sb.Append(curr.ch);
            curr.count--;

            if (prev != null && prev.Value.count > 0)
            {
                maxHeap.Enqueue(prev.Value, prev.Value.count);
            }

            prev = curr.count > 0 ? curr : null;
        }

        return sb.Length == s.Length ? sb.ToString() : "";
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n \log 26) = O(n)$
- **Space Complexity:** $O(26) = O(1)$ auxiliary (excluding output).
