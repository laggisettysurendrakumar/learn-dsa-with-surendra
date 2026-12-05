# 09. Word Ladder

**Asked at:** Microsoft, Amazon, Meta, Google  
**Difficulty:** Hard  
**Pattern:** Graphs (Shortest Path BFS)

---

## Problem Statement

Given `beginWord`, `endWord`, and a dictionary `wordList`, return the **length of the shortest transformation sequence** from `beginWord` to `endWord` such that:
- Only **one letter** can be changed at a time.
- Every transformed word must exist in `wordList`.
Return `0` if no sequence exists.

### Example
```text
Input:  beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]
Output: 5  ("hit" -> "hot" -> "dot" -> "dog" -> "cog")
```

---

## Explanation While Solving

Each word is a **node**, and two words have an **edge** if they differ by 1 letter. Finding the shortest transformation sequence = **shortest path in an unweighted graph** -> **BFS**!

**How to generate neighbors fast?**  
Instead of comparing a word against all $N$ words in `wordList` ($O(N \cdot L)$ per word), mutate each character position `0..L-1` with `'a'..'z'` (`26 * L` candidates) and check `HashSet<string>.Contains(...)` in $O(1)$!  
Remove visited words from the `HashSet` immediately when enqueued so we never revisit them.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public int LadderLength(string beginWord, string endWord, IList<string> wordList)
    {
        HashSet<string> dict = new HashSet<string>(wordList);
        if (!dict.Contains(endWord)) return 0;

        Queue<string> queue = new Queue<string>();
        queue.Enqueue(beginWord);
        dict.Remove(beginWord);

        int length = 1;
        while (queue.Count > 0)
        {
            int levelSize = queue.Count;
            for (int i = 0; i < levelSize; i++)
            {
                string current = queue.Dequeue();
                if (current == endWord) return length;

                char[] chars = current.ToCharArray();
                for (int pos = 0; pos < chars.Length; pos++)
                {
                    char original = chars[pos];
                    for (char c = 'a'; c <= 'z'; c++)
                    {
                        if (c == original) continue;
                        chars[pos] = c;
                        string next = new string(chars);

                        if (dict.Remove(next))
                        {
                            queue.Enqueue(next);
                        }
                    }
                    chars[pos] = original;
                }
            }
            length++;
        }

        return 0;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(N \cdot L^2 \cdot 26)$ where $N = \text{wordList.Count}$ and $L = \text{word.Length}$.
- **Space Complexity:** $O(N \cdot L)$ for the dictionary set and queue.
