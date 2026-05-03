# 15 — Sorting Algorithms

> Sorting is the foundation that makes greedy, binary search, two pointers, and many DP problems tractable.
> Java's built-in sort is **fine** for almost all problems — but interviewers expect you to **understand**
> what's happening underneath and to know **when and why** you'd implement a custom sort.

## Patterns Covered

1. [Java's Built-in Sort (use this 95% of the time)](#1-javas-built-in-sort)
2. [Comparison Sorts](#2-comparison-sorts)
   - 2.1 Bubble Sort
   - 2.2 Selection Sort
   - 2.3 Insertion Sort
   - 2.4 Merge Sort
   - 2.5 Quick Sort
   - 2.6 Heap Sort
3. [Non-Comparison Sorts](#3-non-comparison-sorts)
   - 3.1 Counting Sort
   - 3.2 Radix Sort
   - 3.3 Bucket Sort
4. [Quickselect (Kth element in O(n) average)](#4-quickselect)

---

## Sorting Cheat Table

| Algorithm | Best | Avg | Worst | Space | Stable | Notes |
|-----------|:----:|:---:|:-----:|:-----:|:------:|-------|
| Bubble    | n    | n²  | n²    | 1     | ✅     | Educational only |
| Selection | n²   | n²  | n²    | 1     | ❌     | Few swaps; use if writes are expensive |
| Insertion | n    | n²  | n²    | 1     | ✅     | Great for tiny / nearly-sorted |
| Merge     | n log n | n log n | n log n | n | ✅ | Stable; great for linked lists |
| Quick     | n log n | n log n | n² | log n | ❌ | Fast in practice; in-place |
| Heap      | n log n | n log n | n log n | 1 | ❌ | In-place; not cache-friendly |
| Counting  | n + k | n + k | n + k | k | ✅ | Integer values in known range |
| Radix     | nk   | nk  | nk    | n + k | ✅ | Integers / fixed-length strings |
| Bucket    | n    | n + k | n²  | n + k | ✅ | Uniform distribution |

> `n` = input size, `k` = value range / digits.

---

## 1. Java's Built-in Sort

```java
int[] a = {5, 2, 8, 1};
Arrays.sort(a);                         // dual-pivot Quicksort, in-place, NOT stable

Integer[] b = {5, 2, 8, 1};
Arrays.sort(b);                         // mergesort variant, STABLE

List<Integer> list = new ArrayList<>(List.of(3, 1, 2));
Collections.sort(list);

// Custom comparator
int[][] pairs = {{1,5},{2,3},{4,1}};
Arrays.sort(pairs, (x, y) -> Integer.compare(x[1], y[1]));   // by 2nd element

// Multi-key sort
Arrays.sort(pairs, Comparator.<int[]>comparingInt(x -> x[0]).thenComparingInt(x -> x[1]));
```

**Comparator gotchas:**
- Don't use `(a, b) -> a - b` for `Integer[]` — risks overflow. Use `Integer.compare(a, b)`.
- `Arrays.sort(int[])` is **not stable**. If you need stability, use `Integer[]` (boxed).

---

## 2. Comparison Sorts

### 2.1 Bubble Sort — `O(n²)`

```java
// Bubble Sort: Repeatedly swap adjacent out-of-order elements; simplest comparison sort
// Time: O(n^2) worst/avg, O(n) best with early-exit flag | Space: O(1)
public void bubbleSort(int[] a) {
    int n = a.length;
    for (int i = 0; i < n - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < n - 1 - i; j++) {
            if (a[j] > a[j + 1]) { int t = a[j]; a[j] = a[j + 1]; a[j + 1] = t; swapped = true; }
        }
        if (!swapped) break;        // early exit if already sorted
    }
}
```

### 2.2 Selection Sort — `O(n²)`, fewest swaps

```java
// Selection Sort: Repeatedly pick the minimum of the unsorted suffix; uses the fewest swaps
// Time: O(n^2) | Space: O(1)
public void selectionSort(int[] a) {
    int n = a.length;
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < n; j++) if (a[j] < a[minIdx]) minIdx = j;
        if (minIdx != i) { int t = a[i]; a[i] = a[minIdx]; a[minIdx] = t; }
    }
}
```

### 2.3 Insertion Sort — `O(n²)` worst, `O(n)` best

```java
// Insertion Sort: Grow a sorted prefix by inserting each new element into its correct position
// Time: O(n^2) worst, O(n) best on nearly-sorted input | Space: O(1)
public void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int x = a[i], j = i - 1;
        while (j >= 0 && a[j] > x) { a[j + 1] = a[j]; j--; }
        a[j + 1] = x;
    }
}
```

**When to use insertion sort?** It's the algorithm everyone uses for **tiny arrays** (n ≤ 10) and is what
Java's `Arrays.sort` falls back to as a final pass.

### 2.4 Merge Sort — `O(n log n)`, stable

```java
// Merge Sort: Recursively split, sort halves, and merge; stable and predictable
// Time: O(n log n) | Space: O(n) for the merge buffer
public void mergeSort(int[] a) { mergeSort(a, 0, a.length - 1); }
private void mergeSort(int[] a, int l, int r) {
    if (l >= r) return;
    int m = l + (r - l) / 2;
    mergeSort(a, l, m);
    mergeSort(a, m + 1, r);
    merge(a, l, m, r);
}
private void merge(int[] a, int l, int m, int r) {
    int[] tmp = new int[r - l + 1];
    int i = l, j = m + 1, k = 0;
    while (i <= m && j <= r) tmp[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];
    while (i <= m) tmp[k++] = a[i++];
    while (j <= r) tmp[k++] = a[j++];
    System.arraycopy(tmp, 0, a, l, tmp.length);
}
```

**When to use Merge Sort?**
- Stable sort needed (relative order of equal keys preserved).
- Sorting **linked lists** in `O(n log n)` time.
- External sorting (data doesn't fit in memory).

### 2.5 Quick Sort — `O(n log n)` average, `O(n²)` worst

```java
// Quick Sort: In-place partition-based sort around a (randomized) pivot
// Time: O(n log n) avg, O(n^2) worst | Space: O(log n) recursion
public void quickSort(int[] a) { quickSort(a, 0, a.length - 1); }
private void quickSort(int[] a, int l, int r) {
    if (l >= r) return;
    int p = partition(a, l, r);
    quickSort(a, l, p - 1);
    quickSort(a, p + 1, r);
}
private int partition(int[] a, int l, int r) {
    // Choose random pivot to avoid O(n²) on sorted input
    int randIdx = l + new Random().nextInt(r - l + 1);
    int t = a[randIdx]; a[randIdx] = a[r]; a[r] = t;

    int pivot = a[r], i = l - 1;
    for (int j = l; j < r; j++) {
        if (a[j] <= pivot) {
            i++;
            int tmp = a[i]; a[i] = a[j]; a[j] = tmp;
        }
    }
    int tmp = a[i + 1]; a[i + 1] = a[r]; a[r] = tmp;
    return i + 1;
}
```

**Top tip**: ALWAYS use a randomized pivot. Otherwise an adversarial test can blow up to `O(n²)`.

### 2.6 Heap Sort

(Already covered in [Heap chapter](./09-heap.md#5-heap-sort).)

### Practice — Comparison Sorts (implementation problems)

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Sort an Array (implement) | Medium | Amazon | [LC 912](https://leetcode.com/problems/sort-an-array/) |
| 2 | Sort List (Merge Sort on LL) | Medium | Amazon, FB | [LC 148](https://leetcode.com/problems/sort-list/) |
| 3 | Insertion Sort List | Medium | MSFT | [LC 147](https://leetcode.com/problems/insertion-sort-list/) |
| 4 | Sort Colors (Dutch Flag — quicksort partitioning) | Medium | Amazon, MSFT | [LC 75](https://leetcode.com/problems/sort-colors/) |
| 5 | Custom Sort String | Medium | FB | [LC 791](https://leetcode.com/problems/custom-sort-string/) |
| 6 | Largest Number (custom comparator) | Medium | Amazon | [LC 179](https://leetcode.com/problems/largest-number/) |

---

## 3. Non-Comparison Sorts

These sorts beat the `O(n log n)` lower bound by exploiting structure (small value range).

### 3.1 Counting Sort — `O(n + k)`, stable

```java
// Counting Sort: Sort integers in a small known range by tallying occurrences
// Time: O(n + k) where k = value range | Space: O(n + k)
public int[] countingSort(int[] a) {
    int max = Arrays.stream(a).max().getAsInt();
    int min = Arrays.stream(a).min().getAsInt();
    int range = max - min + 1;
    int[] count = new int[range];
    for (int x : a) count[x - min]++;
    int[] out = new int[a.length];
    int idx = 0;
    for (int v = 0; v < range; v++)
        for (int c = 0; c < count[v]; c++) out[idx++] = v + min;
    return out;
}
```

Use when value range `k` is comparable to `n`. Common for frequency analysis.

### 3.2 Radix Sort — `O(n × d)` where `d` = #digits

Sort numbers digit-by-digit (least significant first), using counting sort as a subroutine.

```java
// Radix Sort: Sort non-negative integers digit-by-digit using counting sort as the stable subroutine
// Time: O(n * d) where d = #digits | Space: O(n + k) for the per-digit counting pass
public void radixSort(int[] a) {
    int max = Arrays.stream(a).max().getAsInt();
    for (int exp = 1; max / exp > 0; exp *= 10) countingByDigit(a, exp);
}
private void countingByDigit(int[] a, int exp) {
    int n = a.length;
    int[] out = new int[n], count = new int[10];
    for (int x : a) count[(x / exp) % 10]++;
    for (int i = 1; i < 10; i++) count[i] += count[i - 1];
    for (int i = n - 1; i >= 0; i--) {
        int d = (a[i] / exp) % 10;
        out[--count[d]] = a[i];
    }
    System.arraycopy(out, 0, a, 0, n);
}
```

### 3.3 Bucket Sort — `O(n)` average for uniform distributions

```java
// Bucket Sort: Distribute values into n buckets by value, sort each bucket, then concatenate
// Time: O(n) avg on uniform distributions, O(n^2) worst | Space: O(n + k)
public void bucketSort(double[] a) {
    int n = a.length;
    List<List<Double>> buckets = new ArrayList<>();
    for (int i = 0; i < n; i++) buckets.add(new ArrayList<>());
    for (double x : a) buckets.get((int)(x * n)).add(x);
    for (List<Double> b : buckets) Collections.sort(b);
    int idx = 0;
    for (List<Double> b : buckets) for (double x : b) a[idx++] = x;
}
```

### Practice — Non-Comparison Sorts

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Sort Colors | Medium | Amazon, MSFT | [LC 75](https://leetcode.com/problems/sort-colors/) |
| 2 | Top K Frequent Elements (bucket sort approach) | Medium | Amazon | [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) |
| 3 | H-Index | Medium | FB | [LC 274](https://leetcode.com/problems/h-index/) |
| 4 | Maximum Gap | Hard | Amazon | [LC 164](https://leetcode.com/problems/maximum-gap/) |

---

## 4. Quickselect

### Concept

Find the **K-th smallest** element in `O(n)` average time, by **only recursing into the side that
contains the answer** (instead of both sides like Quick Sort).

```java
// LC 215 - Kth Largest Element in an Array: Find the k-th largest value using quickselect partitioning
// Time: O(n) average, O(n^2) worst (mitigated by random pivot) | Space: O(1) extra
public int findKthLargest(int[] nums, int k) {
    int target = nums.length - k;
    int l = 0, r = nums.length - 1;
    Random rand = new Random();
    while (l <= r) {
        int randIdx = l + rand.nextInt(r - l + 1);
        int t = nums[randIdx]; nums[randIdx] = nums[r]; nums[r] = t;

        int p = partition(nums, l, r);
        if (p == target) return nums[p];
        else if (p < target) l = p + 1;
        else r = p - 1;
    }
    return -1;
}
private int partition(int[] a, int l, int r) {
    int pivot = a[r], i = l - 1;
    for (int j = l; j < r; j++) {
        if (a[j] <= pivot) {
            i++;
            int t = a[i]; a[i] = a[j]; a[j] = t;
        }
    }
    int t = a[i + 1]; a[i + 1] = a[r]; a[r] = t;
    return i + 1;
}
```

**Mnemonic**: *"Quick Sort, but throw away one side."* Average `O(n)`. Worst `O(n²)` (mitigated with random pivot).

### Practice — Quickselect

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Kth Largest Element in an Array | Medium | Amazon, FB | [LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) |
| 2 | K Closest Points to Origin | Medium | Amazon, FB | [LC 973](https://leetcode.com/problems/k-closest-points-to-origin/) |
| 3 | Wiggle Sort II | Medium | Google | [LC 324](https://leetcode.com/problems/wiggle-sort-ii/) |
| 4 | Top K Frequent Elements | Medium | Amazon | [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) |

---

## Topic Summary

```
"Need stable + general"             → Merge Sort (or Arrays.sort on Integer[])
"Need fast in-place"                → Quick Sort (with random pivot)
"Small range integer values"        → Counting Sort
"Need K-th element only"            → Quickselect (O(n) avg)
"Linked list"                       → Merge Sort (split with slow/fast)
"Custom order"                      → Java built-in + Comparator
"Tiny n (≤ 10)"                     → Insertion Sort
"Streaming top-K"                   → Heap of size K (see Heap chapter)
```

**Top tips:**
- **Memorize the cheat table.** Interviewers love asking "compare merge vs quick", "is X stable?", etc.
- **Comparator overflow**: prefer `Integer.compare(a, b)` over `a - b`. The latter overflows when `a = Integer.MAX_VALUE` and `b` negative.
- For interview questions like "sort by frequency, then by value", use chained `Comparator.thenComparing(...)`.

---

> Next (and last!): [`16-range-structures.md`](./16-range-structures.md) — segment trees and BIT for fast range queries.
