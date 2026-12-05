# 29. Same Tree

**Difficulty:** Easy  
**Pattern:** Trees (Simultaneous DFS)

---

## Problem Statement

Given the roots of two binary trees `p` and `q`, return `true` if they are structurally identical and have the same node values; otherwise return `false`.

### Example
```text
Input:  p = [1,2,3], q = [1,2,3]  -> true
Input:  p = [1,2],   q = [1,null,2] -> false
```

---

## Intuition: Lockstep Comparison

Walk both trees at the exact same time (`p` and `q`):
1. If **both** `p` and `q` are `null`, they match at this branch -> return `true`.
2. If **only one** is `null` or `p.val != q.val`, they differ -> return `false`.
3. Otherwise, both `left` subtrees must match **AND** both `right` subtrees must match.

---

## C# Solution

```csharp
public class Solution
{
    public bool IsSameTree(TreeNode? p, TreeNode? q)
    {
        if (p == null && q == null)
        {
            return true;
        }

        if (p == null || q == null || p.val != q.val)
        {
            return false;
        }

        return IsSameTree(p.left, q.left) && IsSameTree(p.right, q.right);
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(\min(n, m))$ — stops immediately on the first mismatch.
- **Space Complexity:** $O(\min(h_1, h_2))$ recursion stack.

---

## Edge Cases & Interview Tips
- **Both `null`:** Returns `true`.
- This exact helper is also the building block for **Subtree of Another Tree**!
