# 28. Accounts Merge

**Asked at:** Meta, Google, Amazon  
**Difficulty:** Medium  
**Pattern:** Union-Find (Disjoint Set Union)

---

## Problem Statement

Given a list of `accounts` where `accounts[i] = [name, email1, email2, ...]`, merge two accounts if they share **at least one common email**. Return the merged accounts with emails sorted in ASCII order.

---

## Explanation While Solving

If Account 0 shares an email with Account 1, and Account 1 shares a different email with Account 2, then **all three** belong to the same person (transitive connectivity!). That's a textbook **Union-Find (DSU)** problem:
1. Map every `email -> firstAccountIndex` seen so far in `Dictionary<string, int> emailToAccount`.
2. If an email is already in `emailToAccount`, **`Union(currentAccountIndex, emailToAccount[email])`**.
3. Group all unique emails by their `Find(accountIndex)` root leader.
4. For each group, sort the emails (`StringComparer.Ordinal`) and prepend `accounts[root][0]` (the owner's name).

---

## C# Solution

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<string>> AccountsMerge(IList<IList<string>> accounts)
    {
        int n = accounts.Count;
        int[] parent = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;

        int Find(int x) => parent[x] == x ? x : parent[x] = Find(parent[x]);

        Dictionary<string, int> emailOwner = new Dictionary<string, int>();

        for (int i = 0; i < n; i++)
        {
            for (int j = 1; j < accounts[i].Count; j++)
            {
                string email = accounts[i][j];
                if (emailOwner.TryGetValue(email, out int existingOwner))
                {
                    parent[Find(i)] = Find(existingOwner);
                }
                else
                {
                    emailOwner[email] = i;
                }
            }
        }

        Dictionary<int, List<string>> merged = new Dictionary<int, List<string>>();
        foreach (var kvp in emailOwner)
        {
            int root = Find(kvp.Value);
            if (!merged.ContainsKey(root)) merged[root] = new List<string>();
            merged[root].Add(kvp.Key);
        }

        IList<IList<string>> result = new List<IList<string>>();
        foreach (var kvp in merged)
        {
            kvp.Value.Sort(StringComparer.Ordinal);
            List<string> account = new List<string> { accounts[kvp.Key][0] };
            account.AddRange(kvp.Value);
            result.Add(account);
        }

        return result;
    }
}
```

---

## Complexity Analysis
- **Time Complexity:** $O(N \log N)$ where $N$ is the total number of emails (dominated by sorting).
- **Space Complexity:** $O(N)$
