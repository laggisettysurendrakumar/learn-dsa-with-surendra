# 05. Top K Frequent Elements (Medium)

## Problem Summary
Return the `k` most frequently occurring integers from `nums`.

## Intuition: Bucket Sort (`O(n)`)
1. Count each number's frequency using a `Dictionary<int, int>`.
2. Create an array of buckets `List<int>[nums.Length + 1]` where `buckets[freq]` holds all numbers appearing `freq` times.
3. Walk `buckets` from highest frequency down until you collect `k` elements!

## C# Solution
```csharp
public class Solution {
    public int[] TopKFrequent(int[] nums, int k) {
        var freq = new Dictionary<int, int>();
        foreach (int x in nums) freq[x] = freq.GetValueOrDefault(x, 0) + 1;

        var buckets = new List<int>[nums.Length + 1];
        foreach (var (num, count) in freq) {
            buckets[count] ??= new List<int>();
            buckets[count].Add(num);
        }

        var res = new List<int>(k);
        for (int f = buckets.Length - 1; f >= 0 && res.Count < k; f--) {
            if (buckets[f] != null) res.AddRange(buckets[f]);
        }
        return res.Take(k).ToArray();
    }
}
```
- **Time:** `O(n)` · **Space:** `O(n)`
