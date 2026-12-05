# Topic 29: Balanced Trees (AVL Tree & Red-Black Tree)

## 1. Why Self-Balancing BSTs Matter
A plain Binary Search Tree (BST) gives $O(\log n)$ search/insert/delete **only when balanced**. If you insert sorted data `1, 2, 3, 4, 5`, it degenerates into a linked list with **$O(n)$** height!
Self-balancing BSTs automatically perform **tree rotations** after insertions/deletions to guarantee **$O(\log n)$ height** in the worst case.

---

## 2. AVL Tree (Strict Height Balance)

### Core Rule
For every node, the **Balance Factor** must stay in `{-1, 0, +1}`:
$$\text{BalanceFactor}(node) = \text{height}(node.left) - \text{height}(node.right)$$

### Four Rotation Cases When Imbalanced
1. **Left-Left (LL):** Right rotate `z`.
2. **Right-Right (RR):** Left rotate `z`.
3. **Left-Right (LR):** Left rotate `z.left`, then Right rotate `z`.
4. **Right-Left (RL):** Right rotate `z.right`, then Left rotate `z`.

### C# AVL Insert Example
```csharp
using System;

public class AvlNode
{
    public int Val;
    public int Height = 1;
    public AvlNode? Left;
    public AvlNode? Right;
    public AvlNode(int val) { Val = val; }
}

public class AvlTree
{
    private static int Height(AvlNode? n) => n?.Height ?? 0;
    private static int Balance(AvlNode? n) => n == null ? 0 : Height(n.Left) - Height(n.Right);

    private static AvlNode RotateRight(AvlNode y)
    {
        AvlNode x = y.Left!;
        AvlNode? t2 = x.Right;

        x.Right = y;
        y.Left = t2;

        y.Height = 1 + Math.Max(Height(y.Left), Height(y.Right));
        x.Height = 1 + Math.Max(Height(x.Left), Height(x.Right));
        return x;
    }

    private static AvlNode RotateLeft(AvlNode x)
    {
        AvlNode y = x.Right!;
        AvlNode? t2 = y.Left;

        y.Left = x;
        x.Right = t2;

        x.Height = 1 + Math.Max(Height(x.Left), Height(x.Right));
        y.Height = 1 + Math.Max(Height(y.Left), Height(y.Right));
        return y;
    }

    public AvlNode Insert(AvlNode? node, int key)
    {
        if (node == null) return new AvlNode(key);

        if (key < node.Val) node.Left = Insert(node.Left, key);
        else if (key > node.Val) node.Right = Insert(node.Right, key);
        else return node; // Duplicate keys ignored

        node.Height = 1 + Math.Max(Height(node.Left), Height(node.Right));
        int balance = Balance(node);

        if (balance > 1 && key < node.Left!.Val) return RotateRight(node);            // LL
        if (balance < -1 && key > node.Right!.Val) return RotateLeft(node);            // RR
        if (balance > 1 && key > node.Left!.Val)                                       // LR
        {
            node.Left = RotateLeft(node.Left);
            return RotateRight(node);
        }
        if (balance < -1 && key < node.Right!.Val)                                     // RL
        {
            node.Right = RotateRight(node.Right);
            return RotateLeft(node);
        }

        return node;
    }
}
```

---

## 3. Red-Black Tree (Relaxed Balance, Faster Writes)

### Core Invariants
Every node is colored **Red** or **Black**:
1. Root is **Black**; `null` leaves are **Black**.
2. No two **Red** nodes can be adjacent (a Red node cannot have a Red child).
3. Every path from a node to its descendant `null` leaves has the **same number of Black nodes** (black-height).

This guarantees the longest path is at most **2x** the shortest path, keeping height $\le 2 \log_2(n + 1) = O(\log n)$.

### C# Standard Library Usage
In .NET, **`SortedSet<T>`** and **`SortedDictionary<TKey, TValue>`** are implemented internally as **Red-Black Trees**!

---

## 4. AVL vs. Red-Black Comparison

| Feature | AVL Tree | Red-Black Tree |
| :--- | :--- | :--- |
| **Balance Strictness** | Strict (`\|bf\| <= 1`) | Relaxed (height $\le 2 \log_2(n + 1)$) |
| **Lookup Speed** | Slightly faster (shallower tree) | Very fast ($O(\log n)$) |
| **Insert/Delete Rotations** | Up to $O(\log n)$ rotations on delete | At most **2** rotations on insert, **3** on delete |
| **Best Used When** | Read-heavy / lookup-intensive | Frequent inserts & deletes (`.NET SortedSet`, `SortedDictionary`, Linux CFS) |

---

## 5. Practice Problems
1. **Easy:** Balanced Binary Tree (check if a binary tree is height-balanced).
2. **Easy:** Convert Sorted Array to Height-Balanced BST.
3. **Medium:** Balance a Binary Search Tree (in-order collect + build balanced BST).
