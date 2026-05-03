# 05 — Queue / Deque

> Queues power BFS and stream processing. The **Monotonic Deque** is the secret weapon for sliding window max/min.

## Patterns Covered

1. [FIFO Processing (Standard Queue)](#1-fifo-processing)
2. [Level-wise Processing (BFS Layer Trick)](#2-level-wise-processing)
3. [Circular Queue Pattern](#3-circular-queue-pattern)
4. [Deque Based — Monotonic Deque (Sliding Window Max/Min)](#4-monotonic-deque)

---

## Java Queue / Deque Cheatsheet

```java
// Java Queue/Deque Cheatsheet: ArrayDeque-based Queue and Deque API quick reference
// Time: O(1) per op | Space: O(n)
// Queue (FIFO)
Queue<Integer> q = new ArrayDeque<>();   // (or new LinkedList<>(); ArrayDeque is faster)
q.offer(1);   // add to tail
q.poll();     // remove from head, returns null if empty
q.peek();     // look at head

// Deque (double-ended queue)
Deque<Integer> dq = new ArrayDeque<>();
dq.offerFirst(1); dq.offerLast(2);
dq.pollFirst();   dq.pollLast();
dq.peekFirst();   dq.peekLast();

// PriorityQueue == min-heap by default — see Heap chapter
```

**Don't use `java.util.Stack` or `java.util.LinkedList`** in interviews. `ArrayDeque` is the
canonical choice for both stack and queue use cases — it's faster and not synchronized.

---

## 1. FIFO Processing

Standard queue use cases: **BFS**, **task processing**, **streaming**.

### Example: Number of Recent Calls (sliding window queue)

```java
// LC 933 - Number of Recent Calls: Count requests in the last 3000 ms window from a stream of pings
// Time: O(1) amortized per ping | Space: O(W) where W = pings inside the 3000 ms window
class RecentCounter {
    private final Deque<Integer> q = new ArrayDeque<>();
    public int ping(int t) {
        q.offer(t);
        while (q.peek() < t - 3000) q.poll();      // discard expired
        return q.size();
    }
}
```

### Practice — FIFO

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Number of Recent Calls | Easy | Amazon | [LC 933](https://leetcode.com/problems/number-of-recent-calls/) |
| 2 | Implement Queue using Stacks | Easy | MSFT, Bloomberg | [LC 232](https://leetcode.com/problems/implement-queue-using-stacks/) |
| 3 | Design Hit Counter | Medium | Google, Dropbox | [LC 362](https://leetcode.com/problems/design-hit-counter/) |
| 4 | Moving Average from Data Stream | Easy | Google | [LC 346](https://leetcode.com/problems/moving-average-from-data-stream/) |
| 5 | First Unique Character in a Stream | Medium | Amazon | [LC variant](https://leetcode.com/problems/first-unique-number/) |

---

## 2. Level-wise Processing

The most useful BFS trick: **process one level at a time** by snapshotting the queue size at the
start of the loop.

```java
// LC 102 - Binary Tree Level Order Traversal: Return node values level by level from root to leaves
// Time: O(n) | Space: O(n)
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();                      // SNAPSHOT level size
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode n = q.poll();
            level.add(n.val);
            if (n.left  != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        res.add(level);
    }
    return res;
}
```

**Mnemonic**: *"Snapshot `size`, then loop **exactly** that many times — that's one level."*

This trick scales to:
- Right Side View (LC 199): take last node per level
- Average of Levels (LC 637): sum / size
- Zig-zag (LC 103): reverse alternate levels
- Min Depth (LC 111): return level # when first leaf found

### Practice — Level-wise

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Binary Tree Level Order Traversal | Medium | Amazon, MSFT, FB | [LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) |
| 2 | Binary Tree Right Side View | Medium | Amazon, FB | [LC 199](https://leetcode.com/problems/binary-tree-right-side-view/) |
| 3 | Average of Levels in Binary Tree | Easy | FB | [LC 637](https://leetcode.com/problems/average-of-levels-in-binary-tree/) |
| 4 | Binary Tree Zigzag Level Order Traversal | Medium | Amazon, MSFT | [LC 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) |
| 5 | Minimum Depth of Binary Tree | Easy | FB, Amazon | [LC 111](https://leetcode.com/problems/minimum-depth-of-binary-tree/) |
| 6 | Rotting Oranges | Medium | Amazon, MSFT, Salesforce | [LC 994](https://leetcode.com/problems/rotting-oranges/) |
| 7 | Walls and Gates | Medium | Google, FB | [LC 286](https://leetcode.com/problems/walls-and-gates/) |
| 8 | 01 Matrix | Medium | Amazon, Google | [LC 542](https://leetcode.com/problems/01-matrix/) |

---

## 3. Circular Queue Pattern

A fixed-size buffer where `tail` wraps around to `head`. Used for ring buffers, design problems.

```java
// LC 622 - Design Circular Queue: Fixed-capacity FIFO queue backed by an array with wrap-around indices
// Time: O(1) per op | Space: O(k)
class MyCircularQueue {
    private final int[] data;
    private int head = 0, tail = -1, size = 0;

    public MyCircularQueue(int k) { data = new int[k]; }
    public boolean enQueue(int value) {
        if (isFull()) return false;
        tail = (tail + 1) % data.length;
        data[tail] = value;
        size++;
        return true;
    }
    public boolean deQueue() {
        if (isEmpty()) return false;
        head = (head + 1) % data.length;
        size--;
        return true;
    }
    public int Front() { return isEmpty() ? -1 : data[head]; }
    public int Rear()  { return isEmpty() ? -1 : data[tail]; }
    public boolean isEmpty() { return size == 0; }
    public boolean isFull()  { return size == data.length; }
}
```

**Mnemonic**: `idx = (idx + 1) % capacity` is the heart of all circular structures.

### Practice — Circular Queue

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Design Circular Queue | Medium | Amazon | [LC 622](https://leetcode.com/problems/design-circular-queue/) |
| 2 | Design Circular Deque | Medium | Amazon | [LC 641](https://leetcode.com/problems/design-circular-deque/) |
| 3 | Design Snake Game | Medium | Amazon, Google | [LC 353](https://leetcode.com/problems/design-snake-game/) |
| 4 | Logger Rate Limiter | Easy | Google | [LC 359](https://leetcode.com/problems/logger-rate-limiter/) |

---

## 4. Monotonic Deque

### Concept

A deque that maintains a **monotonic order**, allowing `O(1)` access to the **window's max or min**.

For **Sliding Window Maximum**, keep a *decreasing* deque of indices:
- Front of deque = current window max.
- Before pushing index `i`: pop the back while `arr[back] <= arr[i]` (they can never be max again as long as `i` is in the window).
- Pop the front if it has fallen out of the window.

```java
// LC 239 - Sliding Window Maximum: For each window of size k, output the maximum element
// Time: O(n) | Space: O(k)
public int[] maxSlidingWindow(int[] nums, int k) {
    int n = nums.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();      // indices, values decreasing
    for (int i = 0; i < n; i++) {
        // 1) drop out-of-window indices from front
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();
        // 2) maintain decreasing property at the back
        while (!dq.isEmpty() && nums[dq.peekLast()] < nums[i]) dq.pollLast();
        dq.offerLast(i);
        // 3) start recording results once first window is complete
        if (i >= k - 1) res[i - k + 1] = nums[dq.peekFirst()];
    }
    return res;
}
```

**Mnemonic**: *"Bigger guys eat smaller guys at the back; expired guys leave from the front."*

### Variant: Sliding Window Minimum

Same template, but flip the comparison:
```java
while (!dq.isEmpty() && nums[dq.peekLast()] > nums[i]) dq.pollLast();
```

### Variant: Shortest Subarray with Sum at Least K (LC 862)

```java
// LC 862 - Shortest Subarray with Sum at Least K: Find shortest contiguous subarray with sum >= k (allows negatives)
// Time: O(n) | Space: O(n)
public int shortestSubarray(int[] nums, int k) {
    int n = nums.length;
    long[] prefix = new long[n + 1];
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + nums[i];

    Deque<Integer> dq = new ArrayDeque<>();
    int best = Integer.MAX_VALUE;
    for (int j = 0; j <= n; j++) {
        while (!dq.isEmpty() && prefix[j] - prefix[dq.peekFirst()] >= k) {
            best = Math.min(best, j - dq.pollFirst());
        }
        while (!dq.isEmpty() && prefix[dq.peekLast()] >= prefix[j]) dq.pollLast();
        dq.offerLast(j);
    }
    return best == Integer.MAX_VALUE ? -1 : best;
}
```

### Practice — Monotonic Deque

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Sliding Window Maximum | Hard | Amazon, Google, MSFT | [LC 239](https://leetcode.com/problems/sliding-window-maximum/) |
| 2 | Shortest Subarray with Sum at Least K | Hard | Google | [LC 862](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/) |
| 3 | Constrained Subsequence Sum | Hard | Amazon | [LC 1425](https://leetcode.com/problems/constrained-subsequence-sum/) |
| 4 | Jump Game VI | Medium | Bloomberg | [LC 1696](https://leetcode.com/problems/jump-game-vi/) |
| 5 | Maximum of Minimum for Every Window Size | Hard | Google | [GFG](https://www.geeksforgeeks.org/find-the-maximum-of-minimums-for-every-window-size-in-a-given-array/) |
| 6 | Sum of Subarray Minimums | Medium | Amazon | [LC 907](https://leetcode.com/problems/sum-of-subarray-minimums/) |

---

## Topic Summary

```
"BFS / shortest path in unweighted graph"     → Queue
"Process tree level-by-level"                 → Snapshot q.size()
"Sliding window MAX / MIN"                    → Monotonic Deque
"Ring buffer / fixed window of recent events" → Circular Queue
```

**Why Deque is the unsung hero:** Many problems that *look* like Heap (`O(log n)`) can actually be
solved with a Monotonic Deque in `O(1)` amortized — that often makes the difference between TLE and AC.

---

> Next: [`06-linked-list.md`](./06-linked-list.md) — pointer gymnastics with the dummy node trick.
