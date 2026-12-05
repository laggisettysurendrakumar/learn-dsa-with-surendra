# Week 3: Binary Trees

**Difficulty:** Easy  
**Key Concepts:** Traversals (Inorder, Preorder, Postorder)  
**Practice Problems:** Max Depth of Binary Tree, Invert Binary Tree  
**Focus Notes:** Recursion practice

---

## 1. Key Concepts Explained

### Tree Traversals (DFS)
Every recursive tree traversal does the exact same three things — just in a different order:
1. **Pre-Order (`Node -> Left -> Right`):** Process root *before* children (great for copying/serializing a tree).
2. **In-Order (`Left -> Node -> Right`):** Visits a Binary Search Tree (BST) in **sorted ascending order**!
3. **Post-Order (`Left -> Right -> Node`):** Process children *before* root (great for computing subtree heights, deleting nodes, or LCA).

```csharp
public class TreeNode
{
    public int val;
    public TreeNode? left;
    public TreeNode? right;
    public TreeNode(int val = 0, TreeNode? left = null, TreeNode? right = null)
    {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
```

---

## 2. Practice Problems (Detailed Step-by-Step Solutions)

### Problem 1: Maximum Depth of Binary Tree
**Goal:** Return the number of nodes along the longest root-to-leaf path.

#### Explanation While Solving
Ask each node: *"What is the tallest branch under me?"*
- **Base case:** An empty tree (`root == null`) has depth `0`.
- **Recursive step:** `1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right))` (Post-order!).

```csharp
using System;

public class MaxDepthSolution
{
    public int MaxDepth(TreeNode? root)
    {
        if (root == null) return 0;
        return 1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right));
    }
}
```
- **Complexity:** $O(n)$ Time, $O(h)$ Space ($h$ = tree height).

---

### Problem 2: Invert Binary Tree
**Goal:** Mirror a binary tree left-to-right.

#### Explanation While Solving
- **Base case:** If `root == null`, return `null`.
- Swap `root.left` and `root.right`, then recursively invert both subtrees!

```csharp
public class InvertTreeSolution
{
    public TreeNode? InvertTree(TreeNode? root)
    {
        if (root == null) return null;

        (root.left, root.right) = (root.right, root.left);
        InvertTree(root.left);
        InvertTree(root.right);

        return root;
    }
}
```
- **Complexity:** $O(n)$ Time, $O(h)$ Space.

---

## 3. Tips for Remembering the Pattern
- **Pre / In / Post** simply tells you **where `Node` sits**:
  - **Pre** = *Before* children (`N L R`)
  - **In** = *Between* children (`L N R`)
  - **Post** = *After* children (`L R N`)
- **Trust the recursion:** Always write the `if (root == null)` base case first, then assume your function already works on `root.left` and `root.right`.
