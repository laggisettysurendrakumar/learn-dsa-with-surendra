# 08. Serialize and Deserialize Binary Tree

**Asked at:** Microsoft, Meta, Google, Amazon  
**Difficulty:** Hard  
**Pattern:** Tree Pre-Order DFS + Queue Reconstruction

---

## Problem Statement

Design an algorithm to **serialize** a binary tree into a string and **deserialize** that string back into the exact original binary tree structure.

---

## Explanation While Solving

Why isn't a normal pre-order traversal (`1,2,3`) enough? Because `[1,2,null,3]` and `[1,2,3]` could produce ambiguous layouts unless **`null` markers** are included!

### Pre-Order DFS with `"#"` for `null`
1. **Serialize:** Walk pre-order (`root`, `left`, `right`). Append `node.val` or `"#"` if `node == null`, separated by commas (e.g., `"1,2,#,#,3,4,#,#,5,#,#"`).
2. **Deserialize:** Split by `','` into a `Queue<string>` and rebuild recursively in pre-order:
   - Dequeue `token`. If `token == "#"`, return `null`.
   - Create `node = new TreeNode(int.Parse(token))`.
   - `node.left = Build(tokens)`
   - `node.right = Build(tokens)`
   - Return `node`.

---

## C# Solution

```csharp
using System.Collections.Generic;
using System.Text;

public class TreeNode
{
    public int val;
    public TreeNode? left;
    public TreeNode? right;
    public TreeNode(int x) { val = x; }
}

public class Codec
{
    public string serialize(TreeNode? root)
    {
        StringBuilder sb = new StringBuilder();
        SerializeDfs(root, sb);
        return sb.ToString();
    }

    private void SerializeDfs(TreeNode? node, StringBuilder sb)
    {
        if (node == null)
        {
            sb.Append("#,");
            return;
        }

        sb.Append(node.val).Append(',');
        SerializeDfs(node.left, sb);
        SerializeDfs(node.right, sb);
    }

    public TreeNode? deserialize(string data)
    {
        Queue<string> tokens = new Queue<string>(data.Split(',', System.StringSplitOptions.RemoveEmptyEntries));
        return DeserializeDfs(tokens);
    }

    private TreeNode? DeserializeDfs(Queue<string> tokens)
    {
        string token = tokens.Dequeue();
        if (token == "#") return null;

        TreeNode node = new TreeNode(int.Parse(token));
        node.left = DeserializeDfs(tokens);
        node.right = DeserializeDfs(tokens);
        return node;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$ for both `serialize` and `deserialize`.
- **Space Complexity:** $O(n)$ for the serialized string, token queue, and recursion stack.
