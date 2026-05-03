# 16 — Range Structures

> Range structures answer **range queries** (sum, min, max, gcd, ...) and support **updates** in
> `O(log n)`. They show up at Google, Citadel, Bloomberg, and any HFT-style company. They're
> rarer at JP Morgan/Salesforce but **knowing them sets you apart**.

## Patterns Covered

1. [Prefix Sum (refresher) — `O(1)` query, `O(n)` rebuild](#1-prefix-sum-refresher)
2. [Fenwick Tree / Binary Indexed Tree (BIT) — `O(log n)` query + update](#2-fenwick-tree--binary-indexed-tree-bit)
3. [Segment Tree — `O(log n)` query + update, supports range update with lazy](#3-segment-tree)
4. [Sparse Table — `O(1)` query, `O(n log n)` build, **immutable**](#4-sparse-table)
5. [Square Root Decomposition (a "poor man's" segment tree)](#5-square-root-decomposition)

---

## When to use what?

| Need | Best structure |
|------|----------------|
| Many range sum queries, **no updates** | Prefix Sum |
| Range sum + point updates | Fenwick (BIT) |
| Range min/max/gcd, point updates | Segment Tree |
| Range min/max queries on **immutable** array | Sparse Table |
| Range update + range query | Segment Tree with **lazy propagation** |
| Easy implementation, looser bound `O(√n)` | Sqrt Decomposition |

---

## 1. Prefix Sum (refresher)

(Already covered in [Arrays chapter](./01-arrays.md#3-prefix-sum). Range query: `O(1)`. Updates require full rebuild: `O(n)`.)

---

## 2. Fenwick Tree / Binary Indexed Tree (BIT)

### Concept

A clever array that uses **binary index trickery** to support:
- **Point update** at index `i`: `O(log n)`
- **Prefix sum** of `[0..i]`: `O(log n)`
- **Range sum** `[l..r]` = `prefix(r) - prefix(l-1)`: `O(log n)`

Significantly less code than a segment tree, but **only works for invertible operations** (sum yes, max no).

```java
// BIT (Fenwick Tree): Supports prefix-sum queries and point updates on an array of invertible values
// Time: O(n) build, O(log n) per point update, O(log n) per prefix/range query | Space: O(n)
class BIT {
    private final int[] tree;
    public BIT(int n) { tree = new int[n + 1]; }            // 1-indexed

    public void update(int i, int delta) {                    // add delta at position i (1-indexed)
        for (++i; i < tree.length; i += i & -i) tree[i] += delta;
    }
    public int prefixSum(int i) {                              // sum [0..i]
        int sum = 0;
        for (++i; i > 0; i -= i & -i) sum += tree[i];
        return sum;
    }
    public int rangeSum(int l, int r) {
        return prefixSum(r) - (l == 0 ? 0 : prefixSum(l - 1));
    }
}
```

**Why does `i & -i` work?** It isolates the lowest set bit of `i`, which is exactly the size of the
range that index `i` is responsible for in a BIT.

### Example: Count of Smaller Numbers After Self (LC 315)

Sweep right-to-left, query `bit.prefixSum(rank(x) - 1)`, then update `rank(x)`.

### Practice — BIT

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Range Sum Query — Mutable | Medium | Google | [LC 307](https://leetcode.com/problems/range-sum-query-mutable/) |
| 2 | Count of Smaller Numbers After Self | Hard | Google, FB | [LC 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) |
| 3 | Reverse Pairs | Hard | Google | [LC 493](https://leetcode.com/problems/reverse-pairs/) |
| 4 | Number of Longest Increasing Subsequence | Medium | FB | [LC 673](https://leetcode.com/problems/number-of-longest-increasing-subsequence/) |
| 5 | Range Sum Query 2D - Mutable | Hard | Google | [LC 308](https://leetcode.com/problems/range-sum-query-2d-mutable/) |

---

## 3. Segment Tree

### Concept

A binary tree where each node represents a **range** and stores some aggregate (sum, min, max...).
Leaves store individual elements. Internal nodes store the combine of their children.

- Build: `O(n)`
- Range query: `O(log n)`
- Point update: `O(log n)`
- With lazy propagation: range update also `O(log n)`

```java
// Range Sum Segment Tree (point update): Supports range-sum queries and single-index updates
// Time: O(n) build, O(log n) per query, O(log n) per point update | Space: O(n)
class SegTree {
    private final int[] tree;
    private final int n;

    public SegTree(int[] arr) {
        n = arr.length;
        tree = new int[4 * n];
        build(arr, 0, 0, n - 1);
    }
    private void build(int[] a, int node, int l, int r) {
        if (l == r) { tree[node] = a[l]; return; }
        int m = (l + r) / 2;
        build(a, 2 * node + 1, l, m);
        build(a, 2 * node + 2, m + 1, r);
        tree[node] = tree[2 * node + 1] + tree[2 * node + 2];
    }
    public void update(int idx, int val) { update(0, 0, n - 1, idx, val); }
    private void update(int node, int l, int r, int idx, int val) {
        if (l == r) { tree[node] = val; return; }
        int m = (l + r) / 2;
        if (idx <= m) update(2 * node + 1, l, m, idx, val);
        else          update(2 * node + 2, m + 1, r, idx, val);
        tree[node] = tree[2 * node + 1] + tree[2 * node + 2];
    }
    public int query(int ql, int qr) { return query(0, 0, n - 1, ql, qr); }
    private int query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;             // no overlap
        if (ql <= l && r <= qr) return tree[node];  // total overlap
        int m = (l + r) / 2;
        return query(2 * node + 1, l, m, ql, qr)
             + query(2 * node + 2, m + 1, r, ql, qr);
    }
}
```

**Mnemonic — three cases per recursion:**
1. **No overlap** → return identity (0 for sum, +∞ for min, etc.)
2. **Total overlap** → return the node's stored value
3. **Partial overlap** → recurse into both children, combine

### Variants

- **Range Min/Max**: replace `+` with `Math.min` / `Math.max`, identity = `MAX_VALUE` / `MIN_VALUE`.
- **Lazy Propagation** (range update + range query): each node also stores a "pending" update; push
  it to children only when needed. Required for problems like *"add `v` to range `[l, r]`, then query sum"*.

### Practice — Segment Tree

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Range Sum Query — Mutable | Medium | Google | [LC 307](https://leetcode.com/problems/range-sum-query-mutable/) |
| 2 | The Skyline Problem | Hard | Amazon, FB | [LC 218](https://leetcode.com/problems/the-skyline-problem/) |
| 3 | Range Module | Hard | Google | [LC 715](https://leetcode.com/problems/range-module/) |
| 4 | Falling Squares | Hard | Google | [LC 699](https://leetcode.com/problems/falling-squares/) |
| 5 | Calendar III | Hard | Google | [LC 732](https://leetcode.com/problems/my-calendar-iii/) |

---

## 4. Sparse Table

### Concept

For **immutable** arrays, range queries on **idempotent** operations (min/max/gcd) can be answered
in `O(1)` after `O(n log n)` preprocessing.

```java
// Sparse Table: Answers idempotent range queries (min/max/gcd) on an IMMUTABLE array in O(1) each
// Time: O(n log n) build, O(1) per query | Space: O(n log n)
class SparseTable {
    private final int[][] st;
    private final int[] log;

    public SparseTable(int[] a) {
        int n = a.length;
        int K = (int)(Math.log(n) / Math.log(2)) + 1;
        st = new int[K + 1][n];
        log = new int[n + 1];
        for (int i = 2; i <= n; i++) log[i] = log[i / 2] + 1;

        System.arraycopy(a, 0, st[0], 0, n);
        for (int k = 1; (1 << k) <= n; k++)
            for (int i = 0; i + (1 << k) <= n; i++)
                st[k][i] = Math.min(st[k - 1][i], st[k - 1][i + (1 << (k - 1))]);
    }
    public int rangeMin(int l, int r) {
        int k = log[r - l + 1];
        return Math.min(st[k][l], st[k][r - (1 << k) + 1]);
    }
}
```

**Mnemonic**: *"Two overlapping power-of-2 windows cover any range — and `min` doesn't care about overlap."*

### Practice — Sparse Table

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Range Min Query (offline) | Foundational | — | — |
| 2 | LCA via Euler Tour + Sparse Table | Hard | — | — |
| 3 | Largest Rectangle in Histogram (RMQ approach) | Hard | Amazon | [LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/) |

---

## 5. Square Root Decomposition

### Concept

Split the array into blocks of size `√n`. Each block stores its aggregate.
- **Update**: change the array AND its block aggregate, `O(1)`.
- **Range query**: scan partial blocks at the ends, jump over full blocks. `O(√n)`.

```java
// SqrtDecomp: Block decomposition of size sqrt(n) supporting range sums with point updates
// Time: O(n) build, O(1) per point update, O(sqrt(n)) per range query | Space: O(n + sqrt(n))
class SqrtDecomp {
    private final int[] a, block;
    private final int blockSize;

    public SqrtDecomp(int[] arr) {
        int n = arr.length;
        a = Arrays.copyOf(arr, n);
        blockSize = (int)Math.ceil(Math.sqrt(n));
        block = new int[(n + blockSize - 1) / blockSize];
        for (int i = 0; i < n; i++) block[i / blockSize] += a[i];
    }
    public void update(int i, int val) {
        block[i / blockSize] += val - a[i];
        a[i] = val;
    }
    public int query(int l, int r) {
        int sum = 0;
        int lb = l / blockSize, rb = r / blockSize;
        if (lb == rb) {
            for (int i = l; i <= r; i++) sum += a[i];
        } else {
            for (int i = l; i < (lb + 1) * blockSize; i++) sum += a[i];
            for (int b = lb + 1; b < rb; b++) sum += block[b];
            for (int i = rb * blockSize; i <= r; i++) sum += a[i];
        }
        return sum;
    }
}
```

**Why use it?** Easier to code than a segment tree, often "good enough" for `n ≤ 10⁵` problems with mild query counts.

---

## Topic Summary

```
"Many sum queries, no updates"        → Prefix Sum (O(1) per query)
"Sum + point update"                  → Fenwick Tree (BIT)
"Min/Max/GCD + updates"               → Segment Tree
"Range UPDATE + range query"          → Segment Tree + Lazy Propagation
"Immutable + idempotent op"           → Sparse Table (O(1) per query)
"Quick to code, n ≤ 10⁵"              → Sqrt Decomposition
```

**Top tips:**
- BIT is significantly less code than a segment tree — prefer it when both work.
- Most "range update + range query" interview problems are HARD (LC Hard tier). If you see one,
  reach for **lazy segment tree** or transform the problem (e.g. *"add v to range"* via two BITs).
- For 2D range queries, you can build a 2D BIT or 2D segment tree. The implementation is just nested
  versions of the 1D structure.

---

## You've reached the end!

Congratulations. If you've made it this far you have:

- ✅ A pattern for every type of array, string, hash, stack, queue, linked list, tree, graph problem.
- ✅ Templates for backtracking, DP, greedy, and bit manipulation.
- ✅ Range-query data structures for the harder problems.
- ✅ A curated list of ~250 LeetCode problems tagged by company.

### Suggested final week before interviews:
1. **Re-read every "Topic Summary"** at the bottom of each chapter.
2. **Speed-solve 2 problems per day**, alternating between topics.
3. **Do 3 mock interviews** (with a friend or LeetCode mock).
4. **Sleep well the night before** — your brain solidifies patterns during sleep.

Best of luck cracking JP Morgan, Microsoft, Amazon, Salesforce, and beyond. You've got this. 🎯

---

> Back to [README](./README.md) | Or open the combined master file: [`MASTER-COMBINED.md`](./MASTER-COMBINED.md).
