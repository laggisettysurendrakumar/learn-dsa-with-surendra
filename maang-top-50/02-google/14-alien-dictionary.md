# 14. Alien Dictionary

**Asked at:** Google, Meta, Amazon  
**Difficulty:** Hard  
**Pattern:** Graphs (Topological Sort / Kahn's Algorithm)

---

## Problem Statement

You are given a list of strings `words` from an alien language, sorted **lexicographically** by the alien alphabet's rules. Derive a valid character order for the alien alphabet, or return `""` if no valid order exists.

### Example
```text
Input:  words = ["wrt", "wrf", "er", "ett", "rftt"]
Output: "wertf"
```

---

## Explanation While Solving

1. **Extract directed edges from adjacent words `(w1, w2)`:**
   - Find the **first index `k`** where `w1[k] != w2[k]`.
   - That tells us **`w1[k] -> w2[k]`** (`w1[k]` comes before `w2[k]`). Break immediately!
   - **Invalid prefix trap:** If `w1` is longer than `w2` and `w1.StartsWith(w2)` (e.g., `["abc", "ab"]`), that's impossible in any dictionary -> return `""` immediately!
2. **Run Kahn's Topological Sort:**
   - Track `inDegree` for every unique character seen across all words.
   - Start BFS with all characters having `inDegree == 0`.
   - If the resulting string length `< totalUniqueChars`, there is a cycle -> return `""`.

---

## C# Solution

```csharp
using System;
using System.Collections.Generic;
using System.Text;

public class Solution
{
    public string AlienOrder(string[] words)
    {
        Dictionary<char, HashSet<char>> graph = new Dictionary<char, HashSet<char>>();
        Dictionary<char, int> inDegree = new Dictionary<char, int>();

        foreach (string word in words)
        {
            foreach (char c in word)
            {
                graph.TryAdd(c, new HashSet<char>());
                inDegree.TryAdd(c, 0);
            }
        }

        for (int i = 0; i < words.Length - 1; i++)
        {
            string w1 = words[i];
            string w2 = words[i + 1];

            if (w1.Length > w2.Length && w1.StartsWith(w2))
            {
                return "";
            }

            int minLen = Math.Min(w1.Length, w2.Length);
            for (int k = 0; k < minLen; k++)
            {
                if (w1[k] != w2[k])
                {
                    if (graph[w1[k]].Add(w2[k]))
                    {
                        inDegree[w2[k]]++;
                    }
                    break;
                }
            }
        }

        Queue<char> ready = new Queue<char>();
        foreach (var kvp in inDegree)
        {
            if (kvp.Value == 0) ready.Enqueue(kvp.Key);
        }

        StringBuilder order = new StringBuilder();
        while (ready.Count > 0)
        {
            char curr = ready.Dequeue();
            order.Append(curr);

            foreach (char next in graph[curr])
            {
                inDegree[next]--;
                if (inDegree[next] == 0) ready.Enqueue(next);
            }
        }

        return order.Length == inDegree.Count ? order.ToString() : "";
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(C)$ where $C$ is the total number of characters across all words (alphabet size $\le 26$ is constant).
- **Space Complexity:** $O(U + E) = O(1)$ for fixed 26-letter alphabet.
