# Week 8: AVL / Red-Black Trees

**Difficulty:** Hard  
**Key Concepts:** Rotations, Self-Balancing BSTs  
**Practice Problems:** Implement AVL Insertion  
**Focus Notes:** Rare to code from scratch in interviews, but key to understand!

---

## 1. Key Concepts Explained

### Why Self-Balancing Matters
A regular BST can become a skewed chain ($O(n)$ height) when keys are inserted in sorted order.  
- **AVL Tree:** Strictly keeps `|height(left) - height(right)| <= 1` at every node using **4 rotations** (LL, RR, LR, RL).
- **Red-Black Tree:** Uses node colors (Red/Black) to keep longest path $\le 2 \times$ shortest path — fewer rotations on writes! In C#, `SortedSet<T>` and `SortedDictionary<K, V>` use Red-Black Trees under the hood.

---

## 2. Practice Problem: Implement AVL Insertion

#### Explanation While Solving
After normal BST insertion, update `node.Height` on the way back up the recursion and compute `balance = Height(left) - Height(right)`:
- `balance > 1 && key < node.Left.Val` (**LL**): `RotateRight(node)`
- `balance < -1 && key > node.Right.Val` (**RR**): `RotateLeft(node)`
- `balance > 1 && key > node.Left.Val` (**LR**): `node.Left = RotateLeft(node.Left); return RotateRight(node);`
- `balance < -1 && key < node.Right.Val` (**RL**): `node.Right = RotateRight(node.Right); return RotateLeft(node);`

```csharp
using System;

public class AvlNode
{
    public int Val;
    public int Height = 1;
    public AvlNode? Left, Right;
    public AvlNode(int val) { Val = val; }
}

public class AvlInsertion
{
    private static int H(AvlNode? n) => n?.Height ?? 0;
    private static int Balance(AvlNode? n) => n == null ? 0 : H(n.Left) - H(n.Right);

    private static AvlNode RotateRight(AvlNode y)
    {
        AvlNode x = y.Left!;
        y.Left = x.Right;
        x.Right = y;
        y.Height = 1 + Math.Max(H(y.Left), H(y.Right));
        x.Height = 1 + Math.Max(H(x.Left), H(x.Right));
        return x;
    }

    private static AvlNode RotateLeft(AvlNode x)
    {
        AvlNode y = x.Right!;
        x.Right = y.Left;
        y.Left = x;
        x.Height = 1 + Math.Max(H(x.Left), H(x.Right));
        y.Height = 1 + Math.Max(H(y.Left), H(y.Right));
        return y;
    }

    public AvlNode Insert(AvlNode? node, int key)
    {
        if (node == null) return new AvlNode(key);

        if (key < node.Val) node.Left = Insert(node.Left, key);
        else if (key > node.Val) node.Right = Insert(node.Right, key);
        else return node;

        node.Height = 1 + Math.Max(H(node.Left), H(node.Right));
        int bf = Balance(node);

        if (bf > 1 && key < node.Left!.Val) return RotateRight(node);
        if (bf < -1 && key > node.Right!.Val) return RotateLeft(node);
        if (bf > 1 && key > node.Left!.Val) { node.Left = RotateLeft(node.Left); return RotateRight(node); }
        if (bf < -1 && key < node.Right!.Val) { node.Right = RotateRight(node.Right); return RotateLeft(node); }

        return node;
    }
}
```
- **Complexity:** $O(\log n)$ Insert/Search, $O(\log n)$ Stack Space.

---

## 3. Tips for Remembering the Pattern
- **LL $\rightarrow$ Right**, **RR $\rightarrow$ Left**, **LR $\rightarrow$ Left then Right**, **RL $\rightarrow$ Right then Left** (just undo the zigzag!).
- **In interviews:** You almost never code AVL/RB from scratch — use C#'s **`SortedSet<T>`** or **`SortedDictionary<K, V>`** for $O(\log n)$ ordered operations!
