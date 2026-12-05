# 41. Clone Graph

**Difficulty:** Medium  
**Pattern:** Graphs (DFS / BFS with HashMap Clone Registry)

---

## Problem Statement

Given a reference of a node in a **connected undirected graph**, return a **deep copy (clone)** of the graph. Each node contains an integer `val` and a list of its `neighbors`.

### Example
```text
Input:  adjList = [[2,4],[1,3],[2,4],[1,3]]
Output: [[2,4],[1,3],[2,4],[1,3]] (completely new Node objects)
```

---

## Intuition: Avoid Infinite Cycles with a `Dictionary<Node, Node>`

Graphs can have **cycles** (`1 <-> 2`). If you clone `1`, then clone `2`, and `2` tries to clone `1` again, you'll loop forever unless you remember which original nodes have already been cloned!

Keep a **`Dictionary<Node, Node> clones`** mapping `originalNode -> clonedNode`:
1. If `node == null`, return `null`.
2. If `clones.TryGetValue(node, out Node? existingClone)`, return `existingClone` immediately!
3. Otherwise, create `Node copy = new Node(node.val)`, **register it in `clones` BEFORE recursing on neighbors** (critical so cycles find `copy` already in the dictionary!), and then add `Dfs(neighbor)` to `copy.neighbors`.

---

## Step-by-Step Dry Run

Graph `1 -- 2`:
1. `Clone(1)`: not in `clones`. Create `1'`, store `clones[1] = 1'`.
2. Recurse on neighbor `2`: `Clone(2)` not in `clones`. Create `2'`, store `clones[2] = 2'`.
3. `2`'s neighbor is `1`: `clones.TryGetValue(1)` hits! Returns `1'`. So `2'.neighbors.Add(1')`.
4. `Clone(2)` returns `2'` to `1'.neighbors.Add(2')`.
5. Done!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Node
{
    public int val;
    public IList<Node> neighbors;

    public Node(int _val = 0, List<Node>? _neighbors = null)
    {
        val = _val;
        neighbors = _neighbors ?? new List<Node>();
    }
}

public class Solution
{
    public Node? CloneGraph(Node? node)
    {
        if (node == null) return null;

        Dictionary<Node, Node> clones = new Dictionary<Node, Node>();
        return DfsClone(node, clones);
    }

    private Node DfsClone(Node original, Dictionary<Node, Node> clones)
    {
        if (clones.TryGetValue(original, out Node? existing))
        {
            return existing;
        }

        Node copy = new Node(original.val);
        clones[original] = copy; // Register BEFORE recursing to break cycles

        foreach (Node neighbor in original.neighbors)
        {
            copy.neighbors.Add(DfsClone(neighbor, clones));
        }

        return copy;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(V + E)$ — every vertex and edge is processed once.
- **Space Complexity:** $O(V)$ — for the `clones` dictionary and recursion stack.

---

## Edge Cases & Interview Tips
- **Empty graph (`node == null`):** Return `null`.
- **Single node with no neighbors:** Creates one new `Node` with an empty neighbor list.
