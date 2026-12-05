# Topic 9: Prefix Sum

## 1. Plain-English Intuition
If a user asks 100,000 times: *"What is the sum from index `L` to `R`?"*, looping `L..R` every time is `O(q * n)`.  
**Prefix Sum** precomputes a running total `pre[i]` once in `O(n)`—then **every range sum `sum(L, R)` is answered in `O(1)`**: `pre[R + 1] - pre[L]`!

---

## 2. C# Example: Subarray Sum Equals `k` (`O(n)` Prefix Sum + Dictionary)
```csharp
static int SubarraySum(int[] nums, int k) {
    var prefixCount = new Dictionary<int, int> { [0] = 1 };
    int sum = 0, count = 0;
    foreach (int x in nums) {
        sum += x;
        if (prefixCount.TryGetValue(sum - k, out int freq)) count += freq;
        prefixCount[sum] = prefixCount.GetValueOrDefault(sum, 0) + 1;
    }
    return count;
}
```

---

## 3. Practice Problems
1. **Easy:** Range Sum Query — Immutable (`SumRange(left, right)`).
2. **Medium:** Product of Array Except Self (`prefix` product × `suffix` product without division!).
3. **Hard:** Contiguous Array (equal number of `0`s and `1`s — treat `0` as `-1` and find `sum == 0`!).
