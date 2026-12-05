# Week 7: Tries (Prefix Trees)

**Difficulty:** Hard  
**Key Concepts:** Prefix Trees, $O(L)$ Search & Prefix Pruning  
**Practice Problems:** Implement Trie, Word Search II  

---

## 1. Key Concepts Explained

### Why a Trie?
A **Trie** stores strings character-by-character in a tree so words with common prefixes (`"app"`, `"apple"`, `"apply"`) share the same path.
- `Search(word)` and `StartsWith(prefix)` both run in **$O(L)$** time ($L$ = word length), independent of how many thousands of words are stored!

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Implement Trie (Prefix Tree)
**Goal:** Support `Insert`, `Search`, and `StartsWith` in $O(L)$ time.

```csharp
public class Trie
{
    private class TrieNode
    {
        public readonly TrieNode?[] Children = new TrieNode?[26];
        public bool IsEnd;
    }

    private readonly TrieNode _root = new TrieNode();

    public void Insert(string word)
    {
        TrieNode curr = _root;
        foreach (char c in word)
        {
            int idx = c - 'a';
            curr.Children[idx] ??= new TrieNode();
            curr = curr.Children[idx]!;
        }
        curr.IsEnd = true;
    }

    public bool Search(string word) => Find(word)?.IsEnd == true;

    public bool StartsWith(string prefix) => Find(prefix) != null;

    private TrieNode? Find(string text)
    {
        TrieNode curr = _root;
        foreach (char c in text)
        {
            int idx = c - 'a';
            if (curr.Children[idx] == null) return null;
            curr = curr.Children[idx]!;
        }
        return curr;
    }
}
```
- **Complexity:** $O(L)$ per operation.

---

### Problem 2: Word Search II
**Goal:** Given a 2D `board` of letters and a list `words`, return all words found on the board.

#### Explanation While Solving
- Insert all `words` into a Trie (storing `node.Word = word` at the end node).
- Walk the board **once** with DFS: if `node.Children[board[r][c] - 'a'] == null`, stop immediately (**prefix pruning**)!
- When `next.Word != null`, record it and set `next.Word = null` to avoid duplicates.

```csharp
using System.Collections.Generic;

public class WordSearchIISolution
{
    private class Node
    {
        public readonly Node?[] Children = new Node?[26];
        public string? Word;
    }

    public IList<string> FindWords(char[][] board, string[] words)
    {
        Node root = new Node();
        foreach (string w in words)
        {
            Node curr = root;
            foreach (char c in w)
            {
                int idx = c - 'a';
                curr.Children[idx] ??= new Node();
                curr = curr.Children[idx]!;
            }
            curr.Word = w;
        }

        List<string> result = new List<string>();
        for (int r = 0; r < board.Length; r++)
            for (int c = 0; c < board[0].Length; c++)
                Dfs(board, r, c, root, result);

        return result;
    }

    private void Dfs(char[][] board, int r, int c, Node node, List<string> result)
    {
        if (r < 0 || r >= board.Length || c < 0 || c >= board[0].Length) return;
        char ch = board[r][c];
        if (ch == '#' || node.Children[ch - 'a'] == null) return;

        Node next = node.Children[ch - 'a']!;
        if (next.Word != null)
        {
            result.Add(next.Word);
            next.Word = null;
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

## 3. Tips for Remembering the Pattern
- **"Autocomplete / prefix search / search dictionary of words on a grid"** $\rightarrow$ **Trie**!
- **Always store `IsEnd` (or `Word`)** on the final character's node so `"app"` isn't confused with `"apple"`.
