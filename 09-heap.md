# 09 — Heap (Priority Queue)

> "Top K" or "K closest" or "median of stream" → reach for a **heap**.
> Heaps give you `O(log k)` push/pop, `O(1)` peek of the best element.

## Patterns Covered

1. [Top K Elements](#1-top-k-elements)
2. [K-way Merge](#2-k-way-merge)
3. [Two Heaps (Median, Sliding Median)](#3-two-heaps)
4. [Scheduling / Greedy with Heap](#4-scheduling--greedy-with-heap)
5. [Heap Sort](#5-heap-sort)

---

## Java PriorityQueue Cheatsheet

```java
// PriorityQueue Cheatsheet: Common Java PQ idioms — min-heap default, max-heap, custom comparator
// Time: offer/poll O(log n), peek O(1) | Space: O(n)

// Min-heap (default)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(5); minHeap.offer(1); minHeap.offer(3);
minHeap.peek();   // 1
minHeap.poll();   // 1

// Max-heap (reverse comparator)
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());

// Custom comparator (e.g., by second element of int[])
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);

// Tip: prefer Integer.compare / Long.compare over a-b for safety against overflow.
```

**Operations**:
| Operation | Time |
|-----------|:----:|
| `offer(x)` | O(log n) |
| `poll()`   | O(log n) |
| `peek()`   | O(1)     |
| Build heap from array | O(n) (use `new PriorityQueue<>(List.of(...))`) |

---

## 1. Top K Elements

### Concept

To find the **K largest**, use a **min-heap of size K** — when size exceeds K, pop the smallest.
After processing all elements, the heap holds the K largest, and the top is the **Kth** largest.

(For K smallest → max-heap of size K. The intuition is symmetric.)

```java
// LC 215 - Kth Largest Element in an Array: Find the k-th largest element (not k-th distinct)
// Time: O(n log k) | Space: O(k)
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    for (int n : nums) {
        minHeap.offer(n);
        if (minHeap.size() > k) minHeap.poll();
    }
    return minHeap.peek();
}
```

Time: `O(n log k)`, Space: `O(k)`.

> Quickselect can do `O(n)` average, but the heap version is shorter and often "good enough".

### Example: Top K Frequent Elements (LC 347)

```java
// LC 347 - Top K Frequent Elements: Return the k most frequently occurring elements (any order)
// Time: O(n log k) | Space: O(n + k)
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);

    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);   // min-heap by frequency
    for (var e : freq.entrySet()) {
        pq.offer(new int[]{e.getKey(), e.getValue()});
        if (pq.size() > k) pq.poll();
    }
    int[] res = new int[k];
    for (int i = k - 1; i >= 0; i--) res[i] = pq.poll()[0];
    return res;
}
```

### Example: K Closest Points to Origin (LC 973)

```java
// LC 973 - K Closest Points to Origin: Return the k points with smallest Euclidean distance to (0, 0)
// Time: O(n log k) | Space: O(k)
public int[][] kClosest(int[][] points, int k) {
    // max-heap of distance^2 keep size = k
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> dist(b) - dist(a));
    for (int[] p : points) {
        pq.offer(p);
        if (pq.size() > k) pq.poll();
    }
    return pq.toArray(new int[0][]);
}
private int dist(int[] p) { return p[0]*p[0] + p[1]*p[1]; }
```

**Mnemonic**: *"Bound the heap at K — that's the whole trick."*

### Practice — Top K

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Kth Largest Element in an Array | Medium | Amazon, FB, MSFT | [LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) |
| 2 | Top K Frequent Elements | Medium | Amazon, FB, Salesforce | [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) |
| 3 | Top K Frequent Words | Medium | Amazon, Bloomberg | [LC 692](https://leetcode.com/problems/top-k-frequent-words/) |
| 4 | K Closest Points to Origin | Medium | Amazon, FB, MSFT | [LC 973](https://leetcode.com/problems/k-closest-points-to-origin/) |
| 5 | Sort Characters By Frequency | Medium | Amazon | [LC 451](https://leetcode.com/problems/sort-characters-by-frequency/) |
| 6 | Last Stone Weight | Easy | Amazon | [LC 1046](https://leetcode.com/problems/last-stone-weight/) |
| 7 | Reorganize String | Medium | Amazon, Google, FB | [LC 767](https://leetcode.com/problems/reorganize-string/) |
| 8 | Kth Largest Element in a Stream | Easy | Amazon | [LC 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) |

---

## 2. K-way Merge

### Concept

When you need to merge K sorted streams (lists, arrays, files), use a min-heap of size K
holding the **next** element from each stream.

```java
// LC 23 - Merge K Sorted Lists: Merge k sorted singly-linked lists into one sorted list
// Time: O(N log k) where N = total nodes | Space: O(k)
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
    for (ListNode l : lists) if (l != null) pq.offer(l);

    ListNode dummy = new ListNode(0), tail = dummy;
    while (!pq.isEmpty()) {
        ListNode n = pq.poll();
        tail.next = n;
        tail = n;
        if (n.next != null) pq.offer(n.next);
    }
    return dummy.next;
}
```

### Example: Smallest Range Covering Elements from K Lists (LC 632)

```java
// LC 632 - Smallest Range Covering Elements from K Lists: Find the shortest range [a, b] containing at least one number from each of k sorted lists
// Time: O(N log k) where N = total elements | Space: O(k)
public int[] smallestRange(List<List<Integer>> nums) {
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);  // {val, listIdx, elemIdx}
    int max = Integer.MIN_VALUE;
    for (int i = 0; i < nums.size(); i++) {
        int v = nums.get(i).get(0);
        pq.offer(new int[]{v, i, 0});
        max = Math.max(max, v);
    }
    int[] best = {-100000, 100000};
    while (true) {
        int[] cur = pq.poll();
        if (max - cur[0] < best[1] - best[0]) { best[0] = cur[0]; best[1] = max; }
        if (cur[2] + 1 == nums.get(cur[1]).size()) break;       // some list exhausted
        int next = nums.get(cur[1]).get(cur[2] + 1);
        max = Math.max(max, next);
        pq.offer(new int[]{next, cur[1], cur[2] + 1});
    }
    return best;
}
```

### Practice — K-way Merge

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Merge k Sorted Lists | Hard | Amazon, FB, MSFT | [LC 23](https://leetcode.com/problems/merge-k-sorted-lists/) |
| 2 | Find K Pairs with Smallest Sums | Medium | LinkedIn, Amazon | [LC 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) |
| 3 | Smallest Range Covering Elements from K Lists | Hard | Amazon, Google | [LC 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) |
| 4 | Kth Smallest Element in a Sorted Matrix | Medium | Google | [LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) |
| 5 | Ugly Number II | Medium | Amazon | [LC 264](https://leetcode.com/problems/ugly-number-ii/) |

---

## 3. Two Heaps

### Concept

Maintain a **max-heap** for the smaller half and a **min-heap** for the larger half.
The median is then either:
- The top of the max-heap (if odd total)
- The average of the two tops (if even total)

```java
// LC 295 - Find Median from Data Stream: Support addNum and findMedian on a streaming integer sequence
// Time: addNum O(log n), findMedian O(1) | Space: O(n)
class MedianFinder {
    private final PriorityQueue<Integer> low = new PriorityQueue<>(Comparator.reverseOrder()); // max
    private final PriorityQueue<Integer> high = new PriorityQueue<>();                          // min

    public void addNum(int num) {
        low.offer(num);
        high.offer(low.poll());           // move max of low → high
        if (high.size() > low.size()) low.offer(high.poll());     // re-balance
    }
    public double findMedian() {
        return low.size() > high.size() ? low.peek()
                                        : (low.peek() + high.peek()) / 2.0;
    }
}
```

**Trick**: Always offer to `low`, then move its max to `high`, then rebalance. This sequence
guarantees `low.size() ∈ {high.size(), high.size() + 1}`.

### Practice — Two Heaps

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Find Median from Data Stream | Hard | Amazon, FB, Google | [LC 295](https://leetcode.com/problems/find-median-from-data-stream/) |
| 2 | Sliding Window Median | Hard | Google | [LC 480](https://leetcode.com/problems/sliding-window-median/) |
| 3 | IPO | Hard | Google | [LC 502](https://leetcode.com/problems/ipo/) |

---

## 4. Scheduling / Greedy with Heap

### Concept

When you must repeatedly pick the **best** option among many that change over time, a heap is your
friend. Common in scheduling, task assignment, meeting rooms.

```java
// LC 253 - Meeting Rooms II: Return the minimum number of conference rooms required to host all given intervals
// Time: O(n log n) | Space: O(n)
public int minMeetingRooms(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
    PriorityQueue<Integer> ends = new PriorityQueue<>();
    for (int[] iv : intervals) {
        if (!ends.isEmpty() && ends.peek() <= iv[0]) ends.poll();   // reuse a room
        ends.offer(iv[1]);
    }
    return ends.size();
}
```

**Mnemonic**: *"Heap of end-times = active rooms"*. When the next meeting starts after the earliest
ending one, that room frees up.

### Example: Task Scheduler (LC 621)

```java
// LC 621 - Task Scheduler: Minimum CPU intervals to finish all tasks given that the same task needs n cooldown slots between runs
// Time: O(T log 26) ≈ O(T) where T = tasks.length | Space: O(26)
public int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    for (char c : tasks) freq[c - 'A']++;
    PriorityQueue<Integer> pq = new PriorityQueue<>(Comparator.reverseOrder());
    for (int f : freq) if (f > 0) pq.offer(f);

    int time = 0;
    Queue<int[]> cooldown = new ArrayDeque<>();   // {count, availableTime}
    while (!pq.isEmpty() || !cooldown.isEmpty()) {
        time++;
        if (!pq.isEmpty()) {
            int cnt = pq.poll() - 1;
            if (cnt > 0) cooldown.offer(new int[]{cnt, time + n});
        }
        if (!cooldown.isEmpty() && cooldown.peek()[1] == time) pq.offer(cooldown.poll()[0]);
    }
    return time;
}
```

### Practice — Scheduling

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Meeting Rooms II | Medium | FB, Amazon, MSFT | [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) |
| 2 | Task Scheduler | Medium | Amazon, FB | [LC 621](https://leetcode.com/problems/task-scheduler/) |
| 3 | Reorganize String | Medium | Amazon, Google | [LC 767](https://leetcode.com/problems/reorganize-string/) |
| 4 | Process Tasks Using Servers | Medium | Amazon | [LC 1882](https://leetcode.com/problems/process-tasks-using-servers/) |
| 5 | Single-Threaded CPU | Medium | Salesforce | [LC 1834](https://leetcode.com/problems/single-threaded-cpu/) |
| 6 | Minimum Cost to Connect Sticks | Medium | Amazon | [LC 1167](https://leetcode.com/problems/minimum-cost-to-connect-sticks/) |
| 7 | Minimum Number of Refueling Stops | Hard | Amazon | [LC 871](https://leetcode.com/problems/minimum-number-of-refueling-stops/) |

---

## 5. Heap Sort

Not commonly asked to *implement* in interviews, but you should understand:

```java
// Heap Sort: Build a max-heap then repeatedly extract the max to the end of the array (in place, not stable)
// Time: O(n log n) | Space: O(1)
public void heapSort(int[] a) {
    int n = a.length;
    // 1. build max-heap
    for (int i = n / 2 - 1; i >= 0; i--) siftDown(a, i, n);
    // 2. extract max → place at end
    for (int i = n - 1; i > 0; i--) {
        int t = a[0]; a[0] = a[i]; a[i] = t;
        siftDown(a, 0, i);
    }
}
private void siftDown(int[] a, int i, int n) {
    while (true) {
        int l = 2 * i + 1, r = 2 * i + 2, largest = i;
        if (l < n && a[l] > a[largest]) largest = l;
        if (r < n && a[r] > a[largest]) largest = r;
        if (largest == i) break;
        int t = a[i]; a[i] = a[largest]; a[largest] = t;
        i = largest;
    }
}
```

Time: `O(n log n)`. Space: `O(1)` — in place. Not stable.

---

## Topic Summary

```
"K largest / smallest"               → Heap of size K (min-heap for largest, max-heap for smallest)
"K most frequent"                    → Frequency map + Heap of size K
"Merge K sorted streams"             → Min-Heap with K initial elements, refill on poll
"Median of running stream"           → Two Heaps (max for low half, min for high half)
"Scheduling / pick best each step"   → PriorityQueue (often by deadline / cost / count)
"Find Kth element in sorted matrix"  → Min-heap with row/col indices
```

**Top tips:**
- Use `Integer.compare(a, b)` over `a - b` to avoid integer overflow.
- For tie-breaking with multiple criteria: chain comparators with `Comparator.comparingInt(...).thenComparing(...)`.
- `PriorityQueue` does NOT support `remove(value)` in `O(log n)` — it's `O(n)`. If you need that,
  use a `TreeMap` or a "lazy deletion" pattern.

---

> Next: [`10-graphs.md`](./10-graphs.md) — the densest topic. Pace yourself.
