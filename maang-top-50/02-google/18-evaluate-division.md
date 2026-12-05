# 18. Evaluate Division

**Asked at:** Google, Meta, Amazon  
**Difficulty:** Medium  
**Pattern:** Weighted Directed Graph (DFS)

---

## Problem Statement

You are given `equations` like `["a", "b"]` with `values` `2.0` meaning `a / b = 2.0`. Given `queries` like `["a", "c"]`, return the answers (or `-1.0` if undetermined).

### Example
```text
equations = [["a","b"],["b","c"]], values = [2.0, 3.0]
queries   = [["a","c"],["b","a"],["a","e"]]
Output:     [6.0, 0.5, -1.0]
```

---

## Explanation While Solving

Model this as a **weighted directed graph**:
- `a / b = 2.0` means:
  - Edge `a -> b` with weight `2.0`
  - Edge `b -> a` with weight `1.0 / 2.0 = 0.5`
- To answer query `(start, target)`:
  - If either variable isn't in the graph -> `-1.0`.
  - If `start == target` -> `1.0`.
  - Run DFS from `start` to `target`, multiplying edge weights along the path, using a `HashSet<string> visited` to avoid cycles!

---

## C# Solution

```csharp
using System.Collections.Generic;

public class Solution
{
    public double[] CalcEquation(IList<IList<string>> equations, double[] values, IList<IList<string>> queries)
    {
        Dictionary<string, List<(string to, double weight)>> graph = new();

        for (int i = 0; i < equations.Count; i++)
        {
            string u = equations[i][0];
            string v = equations[i][1];
            double w = values[i];

            graph.TryAdd(u, new List<(string, double)>());
            graph.TryAdd(v, new List<(string, double)>());
            graph[u].Add((v, w));
            graph[v].Add((u, 1.0 / w));
        }

        double[] results = new double[queries.Count];
        for (int i = 0; i < queries.Count; i++)
        {
            string start = queries[i][0];
            string target = queries[i][1];

            if (!graph.ContainsKey(start) || !graph.ContainsKey(target))
            {
                results[i] = -1.0;
            }
            else if (start == target)
            {
                results[i] = 1.0;
            }
            else
            {
                results[i] = Dfs(graph, start, target, 1.0, new HashSet<string>());
            }
        }

        return results;
    }

    private double Dfs(
        Dictionary<string, List<(string to, double weight)>> graph,
        string curr,
        string target,
        double product,
        HashSet<string> visited)
    {
        if (curr == target) return product;
        visited.Add(curr);

        foreach ((string next, double weight) in graph[curr])
        {
            if (visited.Contains(next)) continue;

            double res = Dfs(graph, next, target, product * weight, visited);
            if (res != -1.0) return res;
        }

        return -1.0;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(Q \cdot (V + E))$ where $Q$ is number of queries.
- **Space Complexity:** $O(V + E)$ for the graph and recursion stack.
