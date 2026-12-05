# Topic 5: Sorting Methods (Bubble, Insertion, Merge & Quick Sort)

## 1. Why Learn Sorting Algorithms When `Array.Sort()` Exists?
Understanding sorting teaches **Divide & Conquer**, **Stability** (keeping equal items in original order), and **In-Place memory trade-offs**:

| Algorithm | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| Bubble / Selection | `O(n)` / `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` | Yes / No |
| Insertion Sort | `O(n)` (nearly sorted!) | `O(n²)` | `O(n²)` | `O(1)` | Yes |
| **Merge Sort** | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` | **Yes** |
| **Quick Sort** | `O(n log n)` | `O(n log n)` | `O(n²)` | `O(log n)` | No |

---

## 2. C# Example: Merge Sort (`O(n log n)` Guaranteed, Stable)
```csharp
static void MergeSort(int[] arr, int l, int r) {
    if (l >= r) return;
    int mid = l + (r - l) / 2;
    MergeSort(arr, l, mid);
    MergeSort(arr, mid + 1, r);
    Merge(arr, l, mid, r);
}

static void Merge(int[] arr, int l, int m, int r) {
    int[] temp = new int[r - l + 1];
    int i = l, j = m + 1, k = 0;
    while (i <= m && j <= r)
        temp[k++] = (arr[i] <= arr[j]) ? arr[i++] : arr[j++];
    while (i <= m) temp[k++] = arr[i++];
    while (j <= r) temp[k++] = arr[j++];
    Array.Copy(temp, 0, arr, l, temp.Length);
}
```

---

## 3. Practice Problems
1. **Easy:** Sort an array of `0`s, `1`s, and `2`s in a single pass (*Dutch National Flag* algorithm).
   <details><summary><strong>Hint</strong></summary>Use 3 pointers: <code>low</code>, <code>mid</code>, <code>high</code>.</details>
2. **Medium:** Merge two sorted arrays without extra space, or merge overlapping intervals (`[[1,3],[2,6]] → [[1,6]]`).
3. **Hard:** Count Inversions in an array using Merge Sort in `O(n log n)`.
