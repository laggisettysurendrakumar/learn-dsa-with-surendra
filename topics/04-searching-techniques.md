# Topic 4: Searching Techniques (Linear Search & Binary Search)

## 1. Plain-English Intuition
- **Linear Search (`O(n)`):** Check every element one by one—works on *any* array (sorted or unsorted).
- **Binary Search (`O(log n)`):** Works on **sorted** arrays (or monotonic answer spaces!). Check the middle element: if target is smaller, discard the right half; if larger, discard the left half.

> **Overflow Bug Trap:** Always write `int mid = left + (right - left) / 2;` instead of `(left + right) / 2` so large integers never overflow!

---

## 2. C# Examples (Beginner → Expert)

### Example 1: Iterative Binary Search (`O(log n)` Time, `O(1)` Space)
```csharp
static int BinarySearch(int[] arr, int target) {
    int left = 0, right = arr.Length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

### Example 2 (Expert): Lower Bound (First Occurrence of `target`)
```csharp
static int FirstOccurrence(int[] arr, int target) {
    int left = 0, right = arr.Length - 1, ans = -1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) {
            ans = mid;
            right = mid - 1; // Keep searching left for an earlier match!
        } else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return ans;
}
```

---

## 3. Practice Problems
1. **Easy:** Find the index of `target` in a sorted array (or where it would be inserted).
2. **Medium:** Search for `target` in a **Rotated Sorted Array** (`[4,5,6,7,0,1,2]`).
   <details><summary><strong>Hint</strong></summary>At least one half (<code>left..mid</code> or <code>mid..right</code>) is always sorted—check which half is sorted and whether <code>target</code> lies inside it.</details>
3. **Hard:** *Binary Search on Answer:* Allocate minimum pages / Koko eating bananas.
