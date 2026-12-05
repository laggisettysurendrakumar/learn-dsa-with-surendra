# 27. Binary Tree Maximum Path Sum

**Asked at:** Meta, Google, Microsoft, Amazon  
**Difficulty:** Hard  
**Pattern:** Tree DFS (Global Best vs. Upward Branch Gain)

---

## Problem Statement

A **path** in a binary tree is a sequence of nodes where each pair of adjacent nodes has an edge. A node can only appear once in the path, and the path does not need to pass through the root. Return the **maximum path sum** of any non-empty path.

---

## Explanation While Solving

At any `node`, there are **two different numbers** to distinguish:
1. **What `node` contributes upward to its parent (`gain`):** Can only take **one** branch (`left` OR `right`), because a path cannot fork upward! Also, if a child branch is negative, ignore it (`Math.Max(0, childGain)`).
   $$\text{return } \text{node.val} + \max(\text{leftGain}, \text{rightGain})$$
2. **A path that turns/peaks AT `node` (uses both left and right):**
   $$\text{archSum} = \text{node.val} + \text{leftGain} + \text{rightGain}$$
   Update `maxSum = Math.Max(maxSum, archSum)`!

---

## C# Solution

```csharp
using System;

public class Solution
{
    private int _maxSum = int.MinValue;

    public int MaxPathSum(TreeNode? root)
    {
        _maxSum = int.MinValue;
        MaxGain(root);
        return _maxSum;
    }

    private int MaxGain(TreeNode? node)
    {
        if (node == null) return 0;

        int leftGain = Math.Max(0, MaxGain(node.left));
        int rightGain = Math.Max(0, MaxGain(node.right));

        int archSum = node.val + leftGain + rightGain;
        _maxSum = Math.Max(_maxSum, archSum);

        return node.val + Math.Max(leftGain, rightGain);
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(h)$
