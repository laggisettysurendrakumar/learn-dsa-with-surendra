# Topic 23: Advanced Data Structures (Trie, Segment Tree, Fenwick Tree, Red-Black Tree)

## 1. Plain-English Overview
- **Trie (Prefix Tree):** Tree where each edge is a character (`a`–`z`). Powers **Autocomplete** and **Spellcheckers** in `O(wordLength)`!
- **Segment Tree:** Binary tree over an array supporting **Range Sum/Min/Max Queries** AND **Point/Range Updates** in **`O(log n)`**.
- **Binary Indexed Tree (Fenwick Tree):** Lighter, faster-to-code version of Segment Tree for **Prefix Sum + Point Update** in `O(log n)`.
- **Red-Black Tree:** Self-balancing BST (`SortedDictionary<K, V>` and `SortedSet<T>` in C#!) guaranteeing `O(log n)` worst-case insert/search/delete.

---

## 2. C# Example: Trie (Prefix Tree) for Autocomplete
```csharp
class TrieNode {
    public TrieNode?[] Children = new TrieNode?[26];
    public bool IsEnd;
}

class Trie {
    private readonly TrieNode _root = new();

    public void Insert(string word) {
        var node = _root;
        foreach (char c in word) {
            int idx = c - 'a';
            node.Children[idx] ??= new TrieNode();
            node = node.Children[idx]!;
        }
        node.IsEnd = true;
    }

    public bool StartsWith(string prefix) {
        var node = _root;
        foreach (char c in prefix) {
            node = node.Children[c - 'a'];
            if (node == null) return false;
        }
        return true;
    }
}
```

---

## 3. Practice Problems
1. **Medium:** Implement Trie (`Insert`, `Search`, `StartsWith`).
2. **Medium:** Design Add and Search Words Data Structure (Trie + `.` wildcard DFS).
3. **Hard:** Word Search II (Grid + Trie pruning); Range Sum Query — Mutable (Fenwick / Segment Tree).
