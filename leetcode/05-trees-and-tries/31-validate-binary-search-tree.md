# 31. Validate Binary Search Tree

**Difficulty:** Medium  
**Pattern:** Trees (DFS with Min/Max Bounds)

---

## Problem Statement

Given the `root` of a binary tree, determine if it is a valid **Binary Search Tree (BST)**.

A valid BST requires:
- Every node in the **left subtree** has a value **strictly less** than the node's value.
- Every node in the **right subtree** has a value **strictly greater** than the node's value.
- Both left and right subtrees must also be valid BSTs.

### Example (The Classic Trap!)
```text
      5
     / \
    1   4
       / \
      3   6
Output: false (even though 3 < 4 < 6, 3 is in the right subtree of 5!)
```

---

## Intuition: Why Checking Only Direct Children Fails

A beginner mistake is checking `node.left.val < node.val < node.right.val`. As shown in the example above, `3` is valid relative to `4`, **but** `3` is in the right subtree of `5`, so `3` violates `> 5`!

### Optimal: Pass Valid Range `(min, max)` Downward
Every node must stay inside an allowed interval `(minBound, maxBound)`:
- Root starts with `(-infinity, +infinity)` (use `long.MinValue`, `long.MaxValue` in C# to avoid `int.MinValue`/`int.MaxValue` edge-case bugs!).
- When going **left**, update `maxBound = node.val`.
- When going **right**, update `minBound = node.val`.

If `node.val <= minBound || node.val >= maxBound`, return `false`.

---

## Step-by-Step Dry Run

Tree: `5 -> (1, 4)` with `4 -> (3, 6)`
1. `Validate(5, -inf, +inf)` -> ok.
2. `Validate(1, -inf, 5)` -> `1 < 5` -> ok.
3. `Validate(4, 5, +inf)` -> `4 <= 5` -> **FAIL! Return `false`**.

---

## C# Solution

```csharp
public class Solution
{
    public bool IsValidBST(TreeNode? root)
    {
        return Validate(root, long.MinValue, long.MaxValue);
    }

    private bool Validate(TreeNode? node, long minBound, long maxBound)
    {
        if (node == null)
        {
            return true;
        }

        if (node.val <= minBound || node.val >= maxBound)
        {
            return false;
        }

        return Validate(node.left, minBound, node.val)
            && Validate(node.right, node.val, maxBound);
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(n)$ — each node visited once.
- **Space Complexity:** $O(h)$ recursion stack.

---

## Edge Cases & Interview Tips
- **Node values equal to `int.MinValue` or `int.MaxValue`:** Using `long` bounds (or `int?` nullable bounds) prevents false negatives when a node legitimately holds `int.MaxValue`.
- **Alternative:** An **in-order traversal** of a valid BST produces a strictly increasing sequence.
