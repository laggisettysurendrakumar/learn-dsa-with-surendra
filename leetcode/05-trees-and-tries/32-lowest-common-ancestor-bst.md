# 32. Lowest Common Ancestor of a Binary Search Tree

**Difficulty:** Medium  
**Pattern:** Trees (BST Property Navigation)

---

## Problem Statement

Given a Binary Search Tree (BST) and two nodes `p` and `q` in the tree, find their **Lowest Common Ancestor (LCA)** — the lowest node in the tree that has both `p` and `q` as descendants (a node can be a descendant of itself).

### Example
```text
Tree:     6
        /   \
       2     8
      / \   / \
     0   4 7   9
Input: p = 2, q = 8  -> Output: 6
Input: p = 2, q = 4  -> Output: 2
```

---

## Intuition: Use the BST Ordering!

In a general binary tree, finding LCA requires searching both subtrees.  
In a **BST**, values are ordered! At any `current` node:
- If **both** `p.val` and `q.val` are **smaller** than `current.val`, then both `p` and `q` live in the **left** subtree -> move `current = current.left`.
- If **both** `p.val` and `q.val` are **greater** than `current.val`, then both live in the **right** subtree -> move `current = current.right`.
- Otherwise, they **split** here (one is on the left, one is on the right, or one of them equals `current`) -> `current` **is** the Lowest Common Ancestor!

---

## Step-by-Step Dry Run

`p = 2, q = 4`, starting at `current = 6`:
1. Both `2 < 6` and `4 < 6` -> go left to `2`.
2. At `current = 2`: `p.val == 2` (not both `< 2` and not both `> 2`) -> **split point!** Return `2`.

---

## C# Solution

```csharp
public class Solution
{
    public TreeNode? LowestCommonAncestor(TreeNode? root, TreeNode p, TreeNode q)
    {
        TreeNode? current = root;

        while (current != null)
        {
            if (p.val < current.val && q.val < current.val)
            {
                current = current.left;
            }
            else if (p.val > current.val && q.val > current.val)
            {
                current = current.right;
            }
            else
            {
                return current;
            }
        }

        return null;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(h)$ where $h$ is the height of the BST ($O(\log n)$ balanced, $O(n)$ skewed).
- **Space Complexity:** $O(1)$ — iterative loop uses no extra stack space!

---

## Edge Cases & Interview Tips
- **One node is the ancestor of the other:** Handled automatically by the `else` branch.
- **Note the difference:** If the interviewer removes the "BST" constraint (general binary tree), you must use post-order DFS returning non-null matches from left and right subtrees.
