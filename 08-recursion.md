# 08 — Recursion & Backtracking

> Recursion is **the engine** behind trees, graphs, DP, and divide-and-conquer.
> Backtracking is recursion plus *undo*, used to enumerate all valid configurations.

## Patterns Covered

1. [Linear Recursion (head/tail)](#1-linear-recursion)
2. [Binary Recursion (recurse twice)](#2-binary-recursion)
3. [Backtracking](#3-backtracking)
   - 3.1 Subsets
   - 3.2 Permutations
   - 3.3 Combinations
   - 3.4 Constraint Satisfaction (N-Queens, Sudoku)
4. [Divide & Conquer](#4-divide--conquer)
5. [Memoization (Top-Down DP — bridge to Chapter 12)](#5-memoization-bridge-to-dp)

---

## The Three Questions Every Recursion Must Answer

1. **Base case** — when do I stop?
2. **Recursive case** — what smaller subproblem do I call?
3. **Combine** — how do I use the subproblem's answer to produce mine?

If you can articulate these three, the code writes itself.

---

## 1. Linear Recursion

Each call makes **at most one** recursive call. Equivalent to a loop, but cleaner for some problems.

```java
// Sum of Array (Linear Recursion): Sum elements by recursing one step at a time
// Time: O(n) | Space: O(n)
public int sum(int[] a, int i) {
    if (i == a.length) return 0;
    return a[i] + sum(a, i + 1);
}
```

```java
// Reverse String (Linear Recursion): Build the reversed string by peeling one character at a time
// Time: O(n^2) (substring copy each call) | Space: O(n)
public String reverse(String s) {
    if (s.isEmpty()) return s;
    return reverse(s.substring(1)) + s.charAt(0);
}
```

**Tail-recursive variant** (Java doesn't optimize, but it's easier to convert to iterative):
```java
// Sum of Array (Tail Recursion): Pass a running accumulator so the recursive call is in tail position
// Time: O(n) | Space: O(n) (Java does not perform TCO)
public int sumTail(int[] a, int i, int acc) {
    if (i == a.length) return acc;
    return sumTail(a, i + 1, acc + a[i]);
}
```

---

## 2. Binary Recursion

Each call makes **two** recursive calls. Classic for trees, divide & conquer, and naive Fibonacci.

```java
// Naive Fibonacci: Compute the n-th Fibonacci number with two recursive calls (always optimize with memoization!)
// Time: O(2^n) | Space: O(n)
public int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

```java
// LC 50 - Pow(x, n): Compute x raised to the integer power n using binary recursion
// Time: O(log n) | Space: O(log n)
public double myPow(double x, long n) {
    if (n < 0) { x = 1 / x; n = -n; }
    if (n == 0) return 1;
    double half = myPow(x, n / 2);
    return (n % 2 == 0) ? half * half : half * half * x;
}
```

**Trick to remember binary recursion**: *"Solve half, combine."* Power, merge sort, quick sort,
tree problems all fit this template.

---

## 3. Backtracking

The universal backtracking template:

```
backtrack(state):
    if  end-condition met: record(state); return
    for  each choice:
        make(choice)        # add to state
        backtrack(new state)
        unmake(choice)      # remove from state
```

### 3.1 Subsets (LC 78)

Pick or skip each element.

```java
// LC 78 - Subsets: Return all possible subsets (the power set) of a distinct integer array
// Time: O(n * 2^n) | Space: O(n) recursion (output is O(n * 2^n))
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    backtrackSubsets(0, nums, new ArrayList<>(), res);
    return res;
}
private void backtrackSubsets(int start, int[] nums, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));               // every node is a valid subset
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);
        backtrackSubsets(i + 1, nums, path, res);
        path.remove(path.size() - 1);             // BACKTRACK
    }
}
```

#### With duplicates (LC 90)

```java
// LC 90 - Subsets II: Return all unique subsets of an integer array that may contain duplicates
// Time: O(n * 2^n) | Space: O(n) recursion
private void backtrackSubsetsDup(int start, int[] nums, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));
    for (int i = start; i < nums.length; i++) {
        if (i > start && nums[i] == nums[i - 1]) continue;    // skip dup at SAME LEVEL
        path.add(nums[i]);
        backtrackSubsetsDup(i + 1, nums, path, res);
        path.remove(path.size() - 1);
    }
}
// Pre-step: Arrays.sort(nums);
```

### 3.2 Permutations (LC 46)

```java
// LC 46 - Permutations: Return every ordering of a distinct integer array
// Time: O(n * n!) | Space: O(n)
public List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    boolean[] used = new boolean[nums.length];
    backtrackPerm(nums, used, new ArrayList<>(), res);
    return res;
}
private void backtrackPerm(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == nums.length) { res.add(new ArrayList<>(path)); return; }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        used[i] = true;
        path.add(nums[i]);
        backtrackPerm(nums, used, path, res);
        path.remove(path.size() - 1);
        used[i] = false;
    }
}
```

#### With duplicates (LC 47) — sort + skip:

```java
// LC 47 - Permutations II: Skip duplicates at the SAME LEVEL when the previous identical element is unused
// Time: O(n * n!) | Space: O(n)
if (used[i] || (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])) continue;
```

### 3.3 Combinations (LC 77, LC 39)

```java
// LC 39 - Combination Sum: Return all unique combinations of candidates that sum to target (each candidate may be reused)
// Time: O(N^(target/min)) worst case | Space: O(target/min)
public List<List<Integer>> combinationSum(int[] candidates, int target) {
    List<List<Integer>> res = new ArrayList<>();
    Arrays.sort(candidates);
    backtrackCombo(0, candidates, target, new ArrayList<>(), res);
    return res;
}
private void backtrackCombo(int start, int[] cand, int rem, List<Integer> path, List<List<Integer>> res) {
    if (rem == 0) { res.add(new ArrayList<>(path)); return; }
    for (int i = start; i < cand.length; i++) {
        if (cand[i] > rem) break;
        path.add(cand[i]);
        backtrackCombo(i, cand, rem - cand[i], path, res);    // i (not i+1) → reuse
        path.remove(path.size() - 1);
    }
}
```

### 3.4 Constraint Satisfaction

#### N-Queens (LC 51)

```java
// LC 51 - N-Queens: Place n queens on an n×n board so no two attack each other; return all distinct configurations
// Time: O(n!) | Space: O(n^2) for the board + O(n) recursion
public List<List<String>> solveNQueens(int n) {
    List<List<String>> res = new ArrayList<>();
    char[][] board = new char[n][n];
    for (char[] row : board) Arrays.fill(row, '.');
    boolean[] cols = new boolean[n], d1 = new boolean[2*n], d2 = new boolean[2*n];
    backtrackQ(0, n, board, cols, d1, d2, res);
    return res;
}
private void backtrackQ(int row, int n, char[][] b,
                        boolean[] cols, boolean[] d1, boolean[] d2,
                        List<List<String>> res) {
    if (row == n) {
        List<String> snap = new ArrayList<>();
        for (char[] r : b) snap.add(new String(r));
        res.add(snap);
        return;
    }
    for (int c = 0; c < n; c++) {
        if (cols[c] || d1[row + c] || d2[row - c + n]) continue;
        b[row][c] = 'Q';
        cols[c] = d1[row + c] = d2[row - c + n] = true;
        backtrackQ(row + 1, n, b, cols, d1, d2, res);
        b[row][c] = '.';
        cols[c] = d1[row + c] = d2[row - c + n] = false;
    }
}
```

**Mnemonic**: *Queens attack along columns and two diagonals* → 3 boolean arrays:
- `cols[c]`
- `d1[row + c]` (top-left → bottom-right diagonals)
- `d2[row - c + n]` (top-right → bottom-left diagonals)

#### Sudoku Solver (LC 37)

```java
// LC 37 - Sudoku Solver: Fill a partially-completed 9×9 board so each row, column, and 3×3 box contains digits 1-9
// Time: O(9^81) worst case | Space: O(81) recursion
public void solveSudoku(char[][] board) { solve(board); }
private boolean solve(char[][] b) {
    for (int r = 0; r < 9; r++) {
        for (int c = 0; c < 9; c++) {
            if (b[r][c] != '.') continue;
            for (char ch = '1'; ch <= '9'; ch++) {
                if (isValid(b, r, c, ch)) {
                    b[r][c] = ch;
                    if (solve(b)) return true;
                    b[r][c] = '.';
                }
            }
            return false;
        }
    }
    return true;
}
private boolean isValid(char[][] b, int r, int c, char ch) {
    int br = (r / 3) * 3, bc = (c / 3) * 3;
    for (int i = 0; i < 9; i++) {
        if (b[r][i] == ch || b[i][c] == ch || b[br + i / 3][bc + i % 3] == ch) return false;
    }
    return true;
}
```

### Practice — Backtracking

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Subsets | Medium | Amazon, FB, Bloomberg | [LC 78](https://leetcode.com/problems/subsets/) |
| 2 | Subsets II (with dups) | Medium | FB, Amazon | [LC 90](https://leetcode.com/problems/subsets-ii/) |
| 3 | Permutations | Medium | Amazon, MSFT, LinkedIn | [LC 46](https://leetcode.com/problems/permutations/) |
| 4 | Permutations II (with dups) | Medium | LinkedIn | [LC 47](https://leetcode.com/problems/permutations-ii/) |
| 5 | Combinations | Medium | Google | [LC 77](https://leetcode.com/problems/combinations/) |
| 6 | Combination Sum | Medium | Amazon, FB | [LC 39](https://leetcode.com/problems/combination-sum/) |
| 7 | Combination Sum II | Medium | Amazon, MSFT | [LC 40](https://leetcode.com/problems/combination-sum-ii/) |
| 8 | Generate Parentheses | Medium | Amazon, MSFT | [LC 22](https://leetcode.com/problems/generate-parentheses/) |
| 9 | Letter Combinations of a Phone Number | Medium | Amazon, FB | [LC 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) |
| 10 | Word Search | Medium | Amazon, MSFT | [LC 79](https://leetcode.com/problems/word-search/) |
| 11 | Palindrome Partitioning | Medium | Amazon, FB | [LC 131](https://leetcode.com/problems/palindrome-partitioning/) |
| 12 | Restore IP Addresses | Medium | MSFT | [LC 93](https://leetcode.com/problems/restore-ip-addresses/) |
| 13 | N-Queens | Hard | Amazon, MSFT | [LC 51](https://leetcode.com/problems/n-queens/) |
| 14 | Sudoku Solver | Hard | Amazon, MSFT | [LC 37](https://leetcode.com/problems/sudoku-solver/) |

---

## 4. Divide & Conquer

Pattern: *Divide the problem in half (or pieces), solve each, combine the answers.*

### Examples
- Merge Sort, Quick Sort
- Binary Search
- Merge K Sorted Lists (using divide & conquer alternative to heap)
- Maximum Subarray (D&C variant exists, but Kadane is simpler)
- `myPow(x, n)` (already shown above)

### Merge Sort Template

```java
// Merge Sort: Recursively split the array in half, sort each half, then merge the two sorted halves
// Time: O(n log n) | Space: O(n)
public void mergeSort(int[] a, int l, int r) {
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

### Practice — Divide & Conquer

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Merge Sort (custom) | — | Foundational | — |
| 2 | Sort an Array | Medium | Amazon | [LC 912](https://leetcode.com/problems/sort-an-array/) |
| 3 | Pow(x, n) | Medium | Amazon, FB | [LC 50](https://leetcode.com/problems/powx-n/) |
| 4 | Kth Largest Element in an Array (Quickselect) | Medium | Amazon, FB | [LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) |
| 5 | Different Ways to Add Parentheses | Medium | FB | [LC 241](https://leetcode.com/problems/different-ways-to-add-parentheses/) |
| 6 | Beautiful Array | Medium | Google | [LC 932](https://leetcode.com/problems/beautiful-array/) |
| 7 | Count of Smaller Numbers After Self | Hard | Google, FB | [LC 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) |
| 8 | Reverse Pairs | Hard | Amazon | [LC 493](https://leetcode.com/problems/reverse-pairs/) |

---

## 5. Memoization (bridge to DP)

When recursion has **overlapping subproblems**, cache the result.

```java
// Fibonacci (Memoized): Compute the n-th Fibonacci number with caching to avoid recomputation
// Time: O(n) | Space: O(n)
private Map<Integer, Long> memo = new HashMap<>();
public long fibMemo(int n) {
    if (n < 2) return n;
    if (memo.containsKey(n)) return memo.get(n);
    long val = fibMemo(n - 1) + fibMemo(n - 2);
    memo.put(n, val);
    return val;
}
```

**This is exactly Top-Down Dynamic Programming.** See [Chapter 12](./12-dynamic-programming.md) for
the full treatment, including bottom-up tabulation.

### Practice — Memoization (intro)

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Climbing Stairs | Easy | Amazon | [LC 70](https://leetcode.com/problems/climbing-stairs/) |
| 2 | Fibonacci Number | Easy | Apple | [LC 509](https://leetcode.com/problems/fibonacci-number/) |
| 3 | Unique Paths | Medium | Amazon, MSFT | [LC 62](https://leetcode.com/problems/unique-paths/) |
| 4 | Word Break (memo) | Medium | Amazon, MSFT, FB | [LC 139](https://leetcode.com/problems/word-break/) |
| 5 | Decode Ways | Medium | FB, Amazon | [LC 91](https://leetcode.com/problems/decode-ways/) |

---

## Topic Summary

```
"Generate ALL ___"             → Backtracking
"Generate UNIQUE ___"          → Sort + skip dups
"Solve same problem on smaller pieces" → Divide & Conquer / Recursion
"Same subproblem appears many times"   → Memoization → DP
"Need ALL paths in a tree/graph"       → DFS recursion + path list + backtrack
```

**Most common backtracking bugs:**
1. Forgetting to **un-do** the change (`path.remove(path.size() - 1)` and resetting `used[i]`).
2. Adding the **same reference** to the result list (use `new ArrayList<>(path)` to snapshot).
3. Not skipping duplicates correctly — sort first, then `if (i > start && a[i] == a[i-1]) continue;`.

---

> Next: [`09-heap.md`](./09-heap.md) — when you only care about the K best things.
