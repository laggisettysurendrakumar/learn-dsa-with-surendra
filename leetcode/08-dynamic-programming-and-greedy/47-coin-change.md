# 47. Coin Change

**Difficulty:** Medium  
**Pattern:** Dynamic Programming (Unbounded Knapsack / Bottom-Up)

---

## Problem Statement

You are given an integer array `coins` representing coin denominations and an integer `amount`. Return the **fewest number of coins** needed to make up `amount`. If that amount cannot be made, return `-1`. You have an infinite supply of each coin.

### Example
```text
Input:  coins = [1, 2, 5], amount = 11
Output: 3  (5 + 5 + 1)
```

---

## Intuition: Why Greedy Fails & DP Works

A greedy approach ("always pick the largest coin") **fails**! Example: `coins = [1, 3, 4]`, `amount = 6`. Greedy picks `4 + 1 + 1` (3 coins), whereas optimal is `3 + 3` (2 coins)!

### Optimal: Bottom-Up DP (`dp[a] = min coins to form amount a`)
- Initialize `dp[0] = 0` (0 coins needed for amount 0) and all `dp[1..amount] = amount + 1` (acting as "infinity", since even using 1-cent coins takes at most `amount` coins).
- For every target `a` from `1` to `amount`:
  - Try every `coin` in `coins`:
    - If `a - coin >= 0`: `dp[a] = min(dp[a], 1 + dp[a - coin])`.
- If `dp[amount] > amount`, return `-1`; otherwise return `dp[amount]`.

---

## Step-by-Step Dry Run

`coins = [1, 3, 4]`, `amount = 6`:
- `dp[0] = 0`
- `dp[1] = 1` (`1 + dp[0]`)
- `dp[2] = 2` (`1 + dp[1]`)
- `dp[3] = 1` (`1 + dp[0]` using coin `3`)
- `dp[4] = 1` (`1 + dp[0]` using coin `4`)
- `dp[5] = 2` (`1 + dp[4]` or `1 + dp[2]`)
- `dp[6] = min(1+dp[5]=3, 1+dp[3]=2, 1+dp[2]=3) = 2`!

---

## C# Solution

```csharp
using System;

public class Solution
{
    public int CoinChange(int[] coins, int amount)
    {
        int impossible = amount + 1;
        int[] dp = new int[amount + 1];
        Array.Fill(dp, impossible);
        dp[0] = 0;

        for (int a = 1; a <= amount; a++)
        {
            foreach (int coin in coins)
            {
                if (a - coin >= 0)
                {
                    dp[a] = Math.Min(dp[a], 1 + dp[a - coin]);
                }
            }
        }

        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** $O(\text{amount} \times \text{coins.Length})$.
- **Space Complexity:** $O(\text{amount})$ for the `dp` array.

---

## Edge Cases & Interview Tips
- **Never use `int.MaxValue` as infinity** if you do `1 + dp[a - coin]` — it will overflow to `int.MinValue`! Using `amount + 1` avoids overflow completely.
- **`amount = 0`:** Returns `0` immediately.
