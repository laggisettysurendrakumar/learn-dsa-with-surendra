# 30. Binary Tree Level Order Traversal

**Difficulty:** Medium  
**Pattern:** Trees (Breadth-First Search / Queue)

---

## Problem Statement

Given the `root` of a binary tree, return the **level order traversal** of its nodes' values (i.e., from left to right, level by level).

### Example
```text
Input:    3
         / \
        9  20
          /  \
         15   7
Output: [[3], [9, 20], [15, 7]]
```

---

## Intuition: Snapshot the Queue Size

A standard BFS uses a `Queue<TreeNode>` to visit nodes level by level.  
How do we know when one level ends and the next begins?

At the start of each `while (queue.Count > 0)` iteration, **`int levelSize = queue.Count`** tells us the exact number of nodes belonging to the current level! We loop `levelSize` times, dequeueing nodes into `currentLevel` and enqueueing their non-null children for the next level.

---

## Step-by-Step Dry Run

1. Queue: `[3]`. `levelSize = 1`. Pop `3`, push `9, 20`. Result: `[[3]]`.
2. Queue: `[9, 20]`. `levelSize = 2`. Pop `9` (no children), pop `20` (push `15, 7`). Result: `[[3], [9, 20]]`.
3. Queue: `[15, 7]`. `levelSize = 2`. Pop `15`, pop `7`. Result: `[[3], [9, 20], [15, 7]]`.

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> LevelOrder(TreeNode? root)
    {
        IList<IList<int>> result = new List<IList<int>>();
        if (root == null)
        {
            return result;
        }

        Queue<TreeNode> queue = new Queue<TreeNode>();
        queue.Enqueue(root);

        while (queue.Count > 0)
        {
            int levelSize = queue.Count;
            List<int> currentLevel = new List<int>(levelSize);

            for (int i = 0; i < levelSize; i++)
            {
                TreeNode node = queue.Dequeue();
                currentLevel.Add(node.val);

                if (node.left != null) queue.Enqueue(node.left);
                if (node.right != null) queue.Enqueue(node.right);
            }

            result.Add(currentLevel);
        }

        return result;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — each node is enqueued and dequeued once.
- **Space Complexity:** $O(n)$ — in the worst case (a full binary tree), the bottom level holds up to $n/2$ nodes in the queue.

---

## Edge Cases & Interview Tips
- **Empty tree:** Return an empty list `[]`, not `[[]]`.
- **Common follow-ups:** Zigzag level order (reverse every odd level) or Right Side View (take the last element of each level).
