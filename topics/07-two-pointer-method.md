# Topic 7: Two Pointer Method

## 1. Plain-English Intuition
Instead of using a nested loop (`i` and `j`, `O(n²)`), place **two fingers (pointers)** on the array and move them smartly based on a condition—cutting work down to **`O(n)`** and **`O(1)` space**!
- **Opposite Ends (`left = 0, right = n - 1`):** Great for sorted Two Sum, Palindromes, Container With Most Water.
- **Same Direction (`slow` & `fast`):** Great for removing duplicates in-place or finding linked-list cycles.

---

## 2. C# Example: Sorted Two Sum (`O(n)` Time, `O(1)` Space)
```csharp
static (int, int) TwoSumSorted(int[] arr, int target) {
    int l = 0, r = arr.Length - 1;
    while (l < r) {
        int sum = arr[l] + arr[r];
        if (sum == target) return (l, r);
        if (sum < target) l++; // Need a larger sum
        else r--;              // Need a smaller sum
    }
    return (-1, -1);
}
```

---

## 3. Practice Problems
1. **Easy:** Check if a string is a Palindrome ignoring non-alphanumeric characters.
2. **Medium:** **3Sum** — Find all unique triplets `[a, b, c]` summing to `0` (Sort + loop `i` + Two Pointers `l, r`, skipping duplicates).
3. **Hard:** **Trapping Rain Water** in `O(n)` time and `O(1)` space using `leftMax` and `rightMax` pointers.
