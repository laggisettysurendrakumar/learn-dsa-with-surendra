# 27. Invert Binary Tree

**Difficulty:** Easy  
**Pattern:** Trees (DFS Recursion / BFS)

---

## Problem Statement

Given the `root` of a binary tree, invert the tree (mirror it left-to-right), and return its `root`.

### Example
```text
Input:         4                Output:        4
             /   \                           /   \
            2     7                         7     2
           / \   / \                       / \   / \
          1   3 6   9                     9   6 3   1
```

---

## Intuition: Think Like a Subtree

When you mirror an entire tree, what happens at **every single node**?
Its `left` child and `right` child trade places — **and** each of those subtrees is also mirrored!

That gives us a clean recursive definition:
1. **Base case:** If `root == null`, return `null`.
2. **Swap:** Swap `root.left` and `root.right`.
3. **Recurse:** Invert `root.left` and invert `root.right`.
4. Return `root`.

---

## Step-by-Step Dry Run

Tree: `4 -> (left: 2, right: 7)` where `2 -> (1, 3)` and `7 -> (6, 9)`:
1. At `4`: swap children -> `4 -> (left: 7, right: 2)`.
2. Recurse on `7`: swap children -> `7 -> (9, 6)`. Children `9` and `6` are leaves, so they return as-is.
3. Recurse on `2`: swap children -> `2 -> (3, 1)`. Children `3` and `1` are leaves.
4. Done!

---

## C# Solution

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

public class Solution
{
    public TreeNode? InvertTree(TreeNode? root)
    {
        if (root == null)
        {
            return null;
        }

        // Swap left and right subtrees
        (root.left, root.right) = (root.right, root.left);

        InvertTree(root.left);
        InvertTree(root.right);

        return root;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — we visit every node once.
- **Space Complexity:** $O(h)$ where $h$ is the height of the tree (recursion stack). Worst case (skewed tree): $O(n)$; balanced tree: $O(\log n)$.

---

## Edge Cases & Interview Tips
- **Iterative alternative:** You can also use a `Queue<TreeNode>` (BFS) and swap `left` and `right` as you pop each node. That avoids recursion stack overflow on extremely deep skewed trees.
