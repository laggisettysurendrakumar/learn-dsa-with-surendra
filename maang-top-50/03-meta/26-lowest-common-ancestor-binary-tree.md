# 26. Lowest Common Ancestor of a Binary Tree

**Asked at:** Meta (top 3 most asked!), Amazon, Microsoft, Apple  
**Difficulty:** Medium  
**Pattern:** Post-Order DFS

---

## Problem Statement

Given a general binary tree (NOT a BST!) and two nodes `p` and `q`, find their **Lowest Common Ancestor (LCA)**.

---

## Explanation While Solving

Without BST ordering, we must search both left and right subtrees using **Post-Order DFS**:
- **Base case:** If `root == null || root == p || root == q`, return `root`.
- Recurse on `left = LowestCommonAncestor(root.left, p, q)` and `right = LowestCommonAncestor(root.right, p, q)`.
- **Three cases:**
  1. If **both** `left != null` and `right != null`: `p` and `q` live in opposite subtrees, so `root` is the LCA -> return `root`!
  2. Otherwise, return whichever side is non-null (`left ?? right`).

---

## C# Solution

```csharp
public class Solution
{
    public TreeNode? LowestCommonAncestor(TreeNode? root, TreeNode p, TreeNode q)
    {
        if (root == null || root == p || root == q)
        {
            return root;
        }

        TreeNode? left = LowestCommonAncestor(root.left, p, q);
        TreeNode? right = LowestCommonAncestor(root.right, p, q);

        if (left != null && right != null)
        {
            return root;
        }

        return left ?? right;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(h)$ recursion stack.
