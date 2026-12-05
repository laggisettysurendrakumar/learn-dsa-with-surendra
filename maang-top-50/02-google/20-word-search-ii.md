# 20. Word Search II

**Asked at:** Google, Meta, Amazon  
**Difficulty:** Hard  
**Pattern:** Trie (Prefix Tree) + Grid Backtracking

---

## Problem Statement

Given an `m x n` `board` of characters and a list of strings `words`, return **all words** from `words` that can be formed on the board (adjacent horizontally/vertically, no cell reused in the same word).

---

## Explanation While Solving

### Why Running "Word Search I" Per Word Times Out
If `words.Length = 30,000`, running DFS separately for every word repeats the exact same board traversals!

### Optimal: Build a Trie of All `words`, Then Walk the Board ONCE!
1. Insert all `words` into a **Trie**, storing the full `Word` string at each end node.
2. Start DFS from every `(r, c)` on `board` along the Trie:
   - If `node.Children[ch - 'a'] == null`, **prune immediately!**
   - If `next.Word != null`, add `next.Word` to `result` and set `next.Word = null` (so we never add duplicates!).
   - Temporarily mark `board[r][c] = '#'` during DFS and restore it on backtrack.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    private class TrieNode
    {
        public readonly TrieNode?[] Children = new TrieNode?[26];
        public string? Word;
    }

    public IList<string> FindWords(char[][] board, string[] words)
    {
        TrieNode root = new TrieNode();
        foreach (string word in words)
        {
            TrieNode curr = root;
            foreach (char c in word)
            {
                int idx = c - 'a';
                curr.Children[idx] ??= new TrieNode();
                curr = curr.Children[idx]!;
            }
            curr.Word = word;
        }

        List<string> result = new List<string>();
        for (int r = 0; r < board.Length; r++)
        {
            for (int c = 0; c < board[0].Length; c++)
            {
                Dfs(board, r, c, root, result);
            }
        }

        return result;
    }

    private void Dfs(char[][] board, int r, int c, TrieNode node, List<string> result)
    {
        if (r < 0 || r >= board.Length || c < 0 || c >= board[0].Length) return;

        char ch = board[r][c];
        if (ch == '#' || node.Children[ch - 'a'] == null) return;

        TrieNode next = node.Children[ch - 'a']!;
        if (next.Word != null)
        {
            result.Add(next.Word);
            next.Word = null; // Deduplicate
        }

        board[r][c] = '#';
        Dfs(board, r + 1, c, next, result);
        Dfs(board, r - 1, c, next, result);
        Dfs(board, r, c + 1, next, result);
        Dfs(board, r, c - 1, next, result);
        board[r][c] = ch;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(m \cdot n \cdot 4 \cdot 3^{L-1})$ where $L$ is max word length, amortized heavily by Trie prefix sharing.
- **Space Complexity:** $O(\text{total characters in words})$ for the Trie.
