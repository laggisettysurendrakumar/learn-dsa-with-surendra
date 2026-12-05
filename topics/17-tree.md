# Topic 17: Trees (Binary Tree, BST, DFS & BFS)

## 1. Plain-English Intuition ("Org Chart / Folder Hierarchy")
A **Tree** starts at a `Root` node and branches into `Left` and `Right` children (no cycles!).
- **DFS (Depth-First Search):** Go deep first (`Preorder`, `Inorder` [sorted for BST!], `Postorder`).
- **BFS (Level-Order):** Visit level by level using a `Queue<TreeNode>`.
- **BST (Binary Search Tree):** `Left < Root < Right` → search/insert in `O(log n)` average!

---

## 2. C# Example: Max Depth (DFS) & Level Order (BFS)
```csharp
class TreeNode {
    public int Val;
    public TreeNode? Left, Right;
    public TreeNode(int v = 0) { Val = v; }
}

static int MaxDepth(TreeNode? root) {
    if (root == null) return 0;
    return 1 + Math.Max(MaxDepth(root.Left), MaxDepth(root.Right));
}
```

---

## 3. Practice Problems
1. **Easy:** Invert a Binary Tree; Check if two trees are identical.
2. **Medium:** Validate Binary Search Tree (`min < val < max` bounds); Lowest Common Ancestor (LCA).
3. **Hard:** Serialize and Deserialize a Binary Tree; Binary Tree Maximum Path Sum.
