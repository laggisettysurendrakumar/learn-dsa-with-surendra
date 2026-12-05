# 33. Implement Trie (Prefix Tree)

**Difficulty:** Medium  
**Pattern:** Tries / Prefix Trees

---

## Problem Statement

Implement a **Trie (Prefix Tree)** supporting three operations (for lowercase English letters `'a'`–`'z'`):
- `Trie()`: Initializes the trie object.
- `void Insert(string word)`: Inserts `word` into the trie.
- `bool Search(string word)`: Returns `true` if the exact `word` is in the trie.
- `bool StartsWith(string prefix)`: Returns `true` if any inserted word starts with `prefix`.

---

## Intuition: Why Not Just Use a HashSet?

A `HashSet<string>` gives $O(L)$ `Search`, **but** `StartsWith("app")` would require scanning every word in the set!

A **Trie** shares common prefixes across words, like an autocomplete dictionary:
- Each `TrieNode` holds:
  - `TrieNode?[26] Children` (one slot per letter `'a'`..`'z'`, indexed by `c - 'a'`).
  - `bool IsEndOfWord` (marks whether a complete word ends at this node — distinguishing `"app"` from `"apple"`).

---

## Step-by-Step Dry Run

1. `Insert("apple")`: creates path `root -> 'a' -> 'p' -> 'p' -> 'l' -> 'e' (IsEndOfWord = true)`.
2. `Search("app")`: walks `'a' -> 'p' -> 'p'`. Node exists, **but** `IsEndOfWord == false` -> returns `false`.
3. `StartsWith("app")`: walks `'a' -> 'p' -> 'p'`. Node exists -> returns `true`.
4. `Insert("app")`: walks `'a' -> 'p' -> 'p'` and sets `IsEndOfWord = true`. Now `Search("app")` returns `true`.

---

## C# Solution

```csharp
public class Trie
{
    private class TrieNode
    {
        public readonly TrieNode?[] Children = new TrieNode?[26];
        public bool IsEndOfWord;
    }

    private readonly TrieNode _root;

    public Trie()
    {
        _root = new TrieNode();
    }

    public void Insert(string word)
    {
        TrieNode current = _root;
        foreach (char c in word)
        {
            int index = c - 'a';
            current.Children[index] ??= new TrieNode();
            current = current.Children[index]!;
        }
        current.IsEndOfWord = true;
    }

    public bool Search(string word)
    {
        TrieNode? node = FindNode(word);
        return node != null && node.IsEndOfWord;
    }

    public bool StartsWith(string prefix)
    {
        return FindNode(prefix) != null;
    }

    private TrieNode? FindNode(string text)
    {
        TrieNode current = _root;
        foreach (char c in text)
        {
            int index = c - 'a';
            if (current.Children[index] == null)
            {
                return null;
            }
            current = current.Children[index]!;
        }
        return current;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(L)$ for `Insert`, `Search`, and `StartsWith`, where $L$ is the length of the word/prefix.
- **Space Complexity:** $O(N \cdot 26)$ in the worst case where $N$ is the total number of nodes created (shared prefixes save substantial space in practice).

---

## Edge Cases & Interview Tips
- **DRY helper `FindNode`:** Notice how both `Search` and `StartsWith` share the exact same prefix-walking helper!
- **Unicode / arbitrary characters:** If the input isn't restricted to `'a'`–`'z'`, swap `TrieNode?[26]` for `Dictionary<char, TrieNode>`.
