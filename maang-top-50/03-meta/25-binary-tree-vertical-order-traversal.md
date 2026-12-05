# 25. Binary Tree Vertical Order Traversal

**Asked at:** Meta (extremely frequent!), Google  
**Difficulty:** Medium  
**Pattern:** BFS + Column Indexing

---

## Problem Statement

Given the `root` of a binary tree, return the **vertical order traversal** of its nodes' values (from top to bottom, column by column from left to right). If two nodes are in the same row and column, order them left-to-right.

---

## Explanation While Solving

Assign every node a horizontal **column coordinate `col`**:
- `root` is at `col = 0`.
- `node.left` is at `col - 1`.
- `node.right` is at `col + 1`.

**Why BFS instead of DFS?**  
Because BFS naturally visits nodes **top-to-bottom** and **left-to-right**, so nodes in the same column are automatically added in exact top-to-bottom, left-to-right order without extra row sorting!  
Track `minCol` and `maxCol` during BFS so we don't even have to sort the dictionary keys ($O(n)$ instead of $O(n \log n)$)!

---

## C# Solution

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> VerticalOrder(TreeNode? root)
    {
        IList<IList<int>> result = new List<IList<int>>();
        if (root == null) return result;

        Dictionary<int, List<int>> columns = new Dictionary<int, List<int>>();
        Queue<(TreeNode node, int col)> queue = new Queue<(TreeNode, int)>();
        queue.Enqueue((root, 0));

        int minCol = 0, maxCol = 0;

        while (queue.Count > 0)
        {
            (TreeNode node, int col) = queue.Dequeue();

            if (!columns.ContainsKey(col))
            {
                columns[col] = new List<int>();
            }
            columns[col].Add(node.val);

            minCol = Math.Min(minCol, col);
            maxCol = Math.Max(maxCol, col);

            if (node.left != null) queue.Enqueue((node.left, col - 1));
            if (node.right != null) queue.Enqueue((node.right, col + 1));
        }

        for (int c = minCol; c <= maxCol; c++)
        {
            result.Add(columns[c]);
        }

        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$ — tracking `minCol..maxCol` avoids sorting keys!
- **Space Complexity:** $O(n)$
