# 32. Top K Frequent Words

**Asked at:** Amazon, Google, Microsoft  
**Difficulty:** Medium  
**Pattern:** HashMap + Min-Heap with Custom Tie-Breaker

---

## Problem Statement

Given an array of strings `words` and an integer `k`, return the `k` most frequent strings sorted by **highest frequency first**. If two words have the same frequency, sort by **lexicographical (alphabetical) order**.

---

## Explanation While Solving

To keep the heap at size `k` ($O(n \log k)$ time):
- Count word frequencies in a `Dictionary<string, int>`.
- Use a **Min-Heap of size `k`** where the **"worst"** element sits at the top ready to be evicted:
  - Lower frequency is worse (`a.freq.CompareTo(b.freq)`).
  - On a tie, **alphabetically larger** word is worse (`string.CompareOrdinal(b.word, a.word)` — reversed!).
- Pop all `k` elements and reverse the list so the highest-priority word comes first.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public IList<string> TopKFrequent(string[] words, int k)
    {
        Dictionary<string, int> counts = new Dictionary<string, int>();
        foreach (string w in words)
        {
            counts[w] = counts.GetValueOrDefault(w, 0) + 1;
        }

        var comparer = Comparer<(string word, int freq)>.Create((a, b) =>
        {
            int freqCmp = a.freq.CompareTo(b.freq);
            return freqCmp != 0 ? freqCmp : string.CompareOrdinal(b.word, a.word);
        });

        PriorityQueue<string, (string word, int freq)> minHeap = new(comparer);

        foreach (var kvp in counts)
        {
            minHeap.Enqueue(kvp.Key, (kvp.Key, kvp.Value));
            if (minHeap.Count > k)
            {
                minHeap.Dequeue();
            }
        }

        List<string> result = new List<string>(k);
        while (minHeap.Count > 0)
        {
            result.Add(minHeap.Dequeue());
        }
        result.Reverse();
        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n \log k)$
- **Space Complexity:** $O(n)$ for the frequency dictionary.
