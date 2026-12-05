# 24. Binary Tree Right Side View

**Asked at:** Meta, Amazon, Microsoft  
**Difficulty:** Medium  
**Pattern:** Tree BFS (Last Node Per Level)

---

## Problem Statement

Given the `root` of a binary tree, imagine yourself standing on the **right side** of it. Return the values of the nodes you can see ordered from top to bottom.

### Example
```text
Input:    1
        /   \
       2     3
        \     \
         5     4
Output: [1, 3, 4]
```

---

## Explanation While Solving

Run standard **Level-Order BFS** (`Queue<TreeNode>`):
- At each level of `levelSize = queue.Count` nodes, process from left to right.
- The **last node** in that level (`i == levelSize - 1`) is the rightmost visible node — add `node.val` to `result`!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class TreeNode
{
    public int val;
    public TreeNode? left;
    public TreeNode? right;
    public TreeNode(int val = 0) { this.val = val; }
}

public class Solution
{
    public IList<int> RightSideView(TreeNode? root)
    {
        List<int> result = new List<int>();
        if (root == null) return result;

        Queue<TreeNode> queue = new Queue<TreeNode>();
        queue.Enqueue(root);

        while (queue.Count > 0)
        {
            int levelSize = queue.Count;
            for (int i = 0; i < levelSize; i++)
            {
                TreeNode node = queue.Dequeue();
                if (i == levelSize - 1)
                {
                    result.Add(node.val);
                }

                if (node.left != null) queue.Enqueue(node.left);
                if (node.right != null) queue.Enqueue(node.right);
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(n)$
