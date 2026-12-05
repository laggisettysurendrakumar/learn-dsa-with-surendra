# 28. Maximum Depth of Binary Tree

**Difficulty:** Easy  
**Pattern:** Trees (DFS Height / BFS Level Count)

---

## Problem Statement

Given the `root` of a binary tree, return its **maximum depth** — the number of nodes along the longest path from the root node down to the farthest leaf node.

### Example
```text
Input:    3
         / \
        9  20
          /  \
         15   7
Output: 3
```

---

## Intuition: Recursive Subproblem

Ask each node: *"What is the tallest branch below me?"*
- An empty tree (`null`) has depth `0`.
- Otherwise, a node's depth is `1 + max(depth(left), depth(right))`.

You can also solve this iteratively with BFS (level-order traversal) by counting how many levels the queue processes.

---

## Step-by-Step Dry Run

1. `MaxDepth(9)`: `1 + max(0, 0) = 1`
2. `MaxDepth(15)`: `1`, `MaxDepth(7)`: `1`
3. `MaxDepth(20)`: `1 + max(1, 1) = 2`
4. `MaxDepth(3)`: `1 + max(1, 2) = 3`

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int MaxDepth(TreeNode? root)
    {
        if (root == null)
        {
            return 0;
        }

        int leftDepth = MaxDepth(root.left);
        int rightDepth = MaxDepth(root.right);

        return 1 + Math.Max(leftDepth, rightDepth);
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — every node is visited once.
- **Space Complexity:** $O(h)$ where $h$ is tree height ($O(\log n)$ balanced, $O(n)$ skewed).

---

## Edge Cases & Interview Tips
- **Empty tree (`root == null`):** Returns `0`.
- **Single node:** Returns `1`.
